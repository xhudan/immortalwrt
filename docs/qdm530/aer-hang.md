# QDM530 silent resets — the PCIe AER handler hangs on the modem's dead link

**Symptom:** the board resets **silently** and repeatedly — no panic, no oops, `logread`
empty after the reset. It correlates with poor cellular RF: the worse the signal, the
more often it happens. SBL reports a watchdog reset, same as the old boot loop, which
is why the two were confused for a while (that one was
[the external tlmm26 watchdog](bootloop-postmortem.md); this one feeds it fine and
still dies).

**Root cause (proven 2026-10-24 by pstore-ftrace):**

1. The RG520N-EB on `pcie1` **crashes its own PCIe link** whenever it does a subsystem
   restart (SSR) — triggered by poor RF, or by a D3hot power transition.
2. The root port raises a **PCIe AER** interrupt.
3. The kernel AER service walks the bus to find the source:
   `aer_isr -> pci_walk_bus -> find_device_iter`, reading the **config space of every
   device** — including the modem, whose link is now down.
4. That config read is an MMIO to a dead link. It never completes (CmpltTO) and
   **hangs the CPU inside the interrupt handler**.
5. With the CPU stuck in the handler, the external tlmm26 watchdog is not fed for
   >1.5 s. It bites. The board resets, silently, with no path to log anything.

The hanging call chain was captured directly: `aer_isr -> ... -> dw_pcie_rd_other_conf`.

**Fix** — `bootargs-append` in the DTS:

```
pci=noaer pcie_ports=compat
```

- `pci=noaer` disables AER, so nothing walks the bus on a link error.
- `pcie_ports=compat` is needed **as well**: PME is another port service that reads
  config space on an error and can hang in exactly the same way. Compat mode keeps
  every port service out of the way, not just AER.

**A scoped replacement now exists in the tree, unvalidated.**
`0977-PCI-qcom-do-not-claim-aer-and-pme-on-ipq5018.patch` clears
`host->native_aer` and `host->native_pme` in `qcom_pcie_host_init()`, which is what
`portdrv` consults in `get_port_device_capability()`, so the two services are never
instantiated on this host. It has to happen there rather than after
`dw_pcie_host_init()` returns, because that function calls `pci_host_probe()` and
that is what creates and binds the service devices. Gated on an IPQ5018-specific cfg,
since the other SoCs sharing `ops_2_9_0` also disable the completion timeout but have
not been shown to behave the same way on a dead-link transaction.

That is narrower than the command line, which disables AER machine-wide and puts every
port service on every host into compat mode — but it is **not equivalent**, and the
boot arguments stay until it is tested on hardware. `pcie_ports=native` would override
the flags, compat suppresses more than these two, and the remaining services stay
eligible on their own terms. None of them performs the AER source-discovery walk, but
hotplug can enumerate and remove downstream devices, so that wants its own look.

**Why not a bus reset:** a runtime SBR is not available here — the root port's
`reset_subordinate` returns `-ENOTTY`, i.e. no bus-reset method.

## The instrument: ramoops

A `ramoops@4a300000` node carves 1 MiB of DRAM below the firmware reserve
(`tz_apps@4a400000`) for a persistent RAM console plus function trace. A warm watchdog
reset keeps DRAM, so the pre-reset state survives into `/sys/fs/pstore`. It needs
`CONFIG_PSTORE*` and `CONFIG_REED_SOLOMON*` (in `ipq50xx/config-default`).

**It is kept deliberately**, even though it has already done its job. This board resets
silently by design — external WDT, no panic path — so without a persistent console a
future reset leaves no trace at all. The cost is 1 MiB of DRAM.

## Recovering the modem afterwards

`pci=noaer` stops the *host* from dying. It does not bring the *modem* back. That is
left to wwand's recovery ladder: modem reset first, a board reboot as the top rung.

**HW-tested 2026-10-29**, after the modem latched `MHI SYSERR`
(`mhi mhi0: Failed to reset MHI due to syserr state`, probe `-110`):

| Action | Result |
|---|---|
| unbind/rebind `mhi-pci-generic` on `0001:01:00.0` | frees a daemon wedged on the dead link; **does not** clear SYSERR |
| PCI `remove` + `rescan` (full re-enumeration, link retrains at 5 GT/s x1) | **does not** clear SYSERR |
| board `reboot` | **clears it** — all `mhi0_*` channels return, bearer reconnects |

So host-side resets are not enough for a latched modem: only a reboot is. Any automatic
recovery for this failure mode has to be able to reach that rung — wwand ≥ 1.7.2 does
(`vanish_reboot_after`, default 900 s, gated by `failreboot`).

**The vendor firmware cannot do better** (checked 2026-10-29 against the extracted QSDK
rootfs and Quectel's out-of-tree `pcie_mhi`, which is what the vendor loads — not mainline
`mhi-pci-generic`):

- `mhi_qti.c mhi_power_up()`: on finding `MHI_STATE_SYS_ERR` it writes `MHI_STATE_RESET`,
  polls for `timeout_ms`, and if the device is still in SYS_ERR it **returns `-EIO` and
  aborts the power-up** — the same give-up mainline showed us.
- `mhi_status_cb()` for `MHI_CB_SYS_ERROR`: only `pm_runtime_forbid()`. No recovery.
- `mhi_pm_sys_err_worker()`: only `mhi_pm_disable_transition(MHI_PM_SYS_ERR_PROCESS)` — a
  teardown, not a recovery.
- No `esoc` / `subsys_restart` power-cycle path in the driver.

Swapping mainline's controller for Quectel's `pcie_mhi` would not change this outcome:
mainline carries the same primitives, `mhi_force_rddm_mode()` (with the identical
"Triggering SYS_ERR to force RDDM state" string) and `mhi_soc_reset()`.

**Corrected 2026-11-01.** This section previously also claimed there was no userspace
script that resets or re-powers the modem, and told the reader not to look again. Both
were wrong. `/bin/Qlib` in the vendor CPE rootfs -- the `ubi_rootfs` volume of the UBI
image, not the generic QSDK squashfs sitting beside it -- carries a global symbol
`modem_status_task` whose control flow drives four GPIOs the DTB never mentions. See
"The vendor does drive modem GPIOs" below.

### There is no modem power line in the *device tree*

Checked against the **vendor DTB**, extracted from the QSDK kernel volume of the NAND
backup (`model = "Qualcomm Technologies, Inc. IPQ5018/AP-MP03.6-C1"`). Every GPIO the
vendor firmware drives:

| GPIO | vendor property (node) | purpose |
|---|---|---|
| 13 | `gpios` (`gpio_keys/button@2`) | `wlan` button |
| 15 | `perst-gpio` (`pci@a0000000`) | QCN9074 PERST |
| **18** | **`perst-gpio` (`pci@80000000`)** | **modem PERST** |
| 24 | `device-power-gpio` (`usb3@8A00000`) | USB VBUS, not the modem |
| 32 | `reset-gpio` | AW9523 RSTN |
| 38 | `gpios` (`gpio_keys/button@1`) | `wps` button |
| 39 | `phy-reset-gpio` | ethernet PHY reset |

The modem's PCIe node carries **only** `perst-gpio`. No power GPIO, no `supply`
property, and there is no GPIO-controlled regulator anywhere in the vendor DTB.
`device-power-gpio` sits in the USB3/DWC3 node, and this port disables USB anyway (the
combo PHY is committed to PCIe).

Two caveats on this table, both found on 2026-11-01. It was read off the
`AP-MP03.6-C1` DTB, but the FIT embeds two board DTBs and its `configurations`
default selects the other one (`config@sod` -> `AP-MP03.1`); a bootloader can also
select or patch a DTB, so neither is proof of what actually booted. More importantly,
**the absence of a modem power property in a DTB does not mean the board has no such
line** -- the vendor drives four modem GPIOs from userspace with hard-coded numbers,
which is exactly why they appear in no device tree. See the next section.

Within the device tree, though, the modem's PCIe node does carry only `perst-gpio`:
no power GPIO, no `supply` property, no GPIO-controlled regulator. That is why
wwand's `reset_gpio` / `repower_time` found nothing to drive from a DT-derived board
profile, and why `usb_repower` is a no-op on a PCIe/MHI modem. The ladder has nothing
between *"reset the modem over QMI"* (which needs a modem that still answers) and
*"reboot the board"* -- unless the userspace GPIOs below can be made to work.

### The vendor does drive modem GPIOs, from userspace

Established 2026-11-01 by disassembling `/bin/Qlib` out of the vendor CPE rootfs --
the `ubi_rootfs` volume inside the UBI image, **not** the generic QSDK squashfs in the
neighbouring partition, which is a different build entirely (QCA9984 firmware,
`qmi_wwan_q`). Verified twice, independently.

`modem_status_task` is a real global symbol (492 bytes). Inside its retry loop, after
its PCI-enumeration check keeps failing, it calls two GPIO routines and only reaches
`reboot` once the retry counter passes 5:

    0x11238:  GPIO29 = 1, GPIO27 = 1, GPIO28 = 1
    (sleep 3 s)
    0x112a0:  GPIO27 = 0 -> 3 ms -> GPIO28 = 0 -> 70 ms
              -> GPIO27 = 1 -> 800 ms -> GPIO27 = 0
    (then re-export GPIO23 as an input and read it)

GPIO23 is consumed as modem status by a routine a diagnostic names
`get_modem_status`. The delay immediates are `movw`/`movt` pairs: 3000, 70000 and
800000 microseconds.

What this does **not** establish: that GPIO27 is PWRKEY, GPIO28 is RESET_N, or GPIO29
switches power. The shape is a conventional Quectel power sequence -- an 800 ms pulse
matches PWRKEY's >=500 ms requirement -- but the pin identities are inference, and
nothing here proves the sequence recovers a wedged modem.

A trap worth recording, because it produced a wrong conclusion first: these routines
sit at addresses a disassembler labels `led_loop+0x4xx`, and the generic
`/sys/class/gpio` helper strings genuinely do belong to LED code. `led_loop` is 880
bytes and ends at `0x11150`; the GPIO routines start at `0x11238`. **The disassembler
reuses the nearest surviving symbol for unnamed functions**, and string order in a
stripped binary is not execution order. Both of those misled the first reading.

On this port the four pins are unclaimed (the DTS takes 13, 15, 18, 26, 38) and the
bootloader leaves them as outputs at `29=1, 27=0, 28=0` with `23` reading high --
which is exactly the state the vendor's sequence ends in. Numbering differs: the
vendor's 4.4 kernel based its gpiochip at 0, while this one bases at 512, so vendor
`gpio27` is `539` in sysfs here.

#### Replaying the sequence turned the modem OFF, and did not bring it back

HW, 2026-11 (after the 2026-11-01 runs below). The sequence was replayed from the shell
against a live modem. It did not power-cycle it: `GPIO23` went from 1 to 0 and **stayed**
there, the board dropped its connection mid-attempt (`Connection reset by peer`), and the
modem was absent afterwards. What brought it back was a **board reboot** — which is also
what re-initialises these pins to the bootloader's `29=1, 27=0, 28=0`.

So the half that is demonstrated is the OFF half. That is consistent with the
disassembly rather than surprising: the sequence *ends* at `27=0`, so a replay that stops
there leaves PWRKEY unasserted.

The most likely reason a shell replay cannot reproduce the vendor's result is **timing**.
The vendor's gaps are 3 ms and 70 ms; busybox `sleep` in this image cannot express them —
`FLOAT_DURATION` is off (`# CONFIG_BUSYBOX_DEFAULT_FLOAT_DURATION is not set`), and with
it off `libbb` makes `duration_t` an `unsigned` and `sleep_for_duration()` a plain
`sleep()`, i.e. whole seconds only. The replay therefore used 1 s gaps where the vendor
uses milliseconds. That is an explanation, not a finding: nothing here tested a
correctly-timed replay, so whether the sequence can power the modem back ON is still
**open**. Doing it properly needs sub-millisecond gaps from C or a kernel driver, not
`sleep`.

### Three ways to recover the modem were tried on hardware. All three failed.

The wedge this port keeps hitting leaves the modem unusable with no reset that
works, so the recovery question was chased to the end. Recording the dead ends
because each one looked right until it was tested.

A further approach is carried in the tree and has **never been executed** — see
*"Unvalidated follow-up"* at the end. It is not a fourth data point and not a recovery
procedure; it is recorded so that nobody reads the three measured failures below as the
final word, and so the attempt is not rediscovered from scratch.

**1. Re-bind the PCIe host controller from the kernel ("Fix A").**
PERST# (GPIO 18) is the only modem control line *in the device tree* -- see
"The vendor does drive modem GPIOs" for the four the vendor drives from userspace
instead -- and `pcie-qcom` drives it in
`qcom_ep_reset_{assert,deassert}()` around its probe. No userspace path reaches
it: the GPIO is claimed by the driver, `qcom-pcie` sets `suppress_bind_attrs` so
`/sys/bus/platform/drivers/qcom-pcie/` has no `bind`/`unbind`, runtime PM is
pinned active by a `pm_runtime_get_sync()` with no matching put, and there is
neither an FLR knob nor a secondary-bus-reset method (`reset_subordinate` ->
`-ENOTTY`). From kernel code it *is* reachable, because that flag hides the
sysfs attributes and not the capability, so `device_release_driver()` +
`device_attach()` on the host bridge's parent re-runs host deinit/init.

Deliberately triggered (`AT+CFUN=1,1` crashes the modem's PCIe link, so
`health_check` reads the vendor ID back as 0xffff) the chain fired exactly as
designed, and then made things worse:

```
mhi-pci-generic 0001:01:00.0: Device died
mhi-pci-generic 0001:01:00.0: Recovery failed: -25
recovery: re-binding PCIe host 80000000.pcie to re-assert PERST# (no reboot)
qcom-pcie 80000000.pcie: Unbalanced pm_runtime_enable!
qcom-pcie 80000000.pcie: Phy link never came up
qcom-pcie 80000000.pcie: probe with driver qcom-pcie failed with error -28
```

The controller was left unbound and the modem could not return until a reboot.
Without the re-bind the controller stays bound and the modem has time to
re-enumerate on its own -- the re-probe gave the link one second (549.0 ->
550.0) while a modem restarting needs 20-30. And the deeper reason is not the
timing: **`qcom-pcie` has no `.remove` callback at all** and never calls
`pm_runtime_disable()`, which is what `suppress_bind_attrs` is saying. The
teardown leaves runtime PM unbalanced, `dw_pcie_host_deinit()` unrun and the old
PCI bus in place. Upstream is adding `shutdown()` to this driver, not
`remove()`, and is not dropping `suppress_bind_attrs`.

**2. A PCI device-specific reset for 17cb:0308.**
The SDX6x has a hardware reset -- the MHI SoC reset request at BAR0 + 0xb0 --
and a pending upstream series registers it in `pci_dev_reset_methods[]`, which
would make `pci_try_reset_function()` succeed so rung 1 is never reached. It was
backported (modem entry only; the series' WLAN entries are 17cb:1103/1107 while
this board carries a QCN9074, 17cb:1104, which already has a working reset).

It registers and executes correctly. `/sys/bus/pci/devices/0001:01:00.0/reset`
appeared, and writing to it drove a clean teardown:

```
mhi-pci-generic 0001:01:00.0: reset
wwan wwan0: port wwan0qcdm0 disconnected   (and mbim0, qmi0, at0)
```

Then the console stops. No `.reset_done`, no MHI power-on, UBIFS needing
recovery on the next boot and **no new pstore panic record** -- a watchdog bite,
not a panic. The reset write is not the problem: the console ran for two more
seconds, through the quirk's `msleep(2000)`. The stall is in what follows, when
the driver re-initialises MHI and does MMIO to a modem whose link is still down.
Upstream tested the quirk on x86 desktops, where the host bridge synthesises an
all-ones response instead of hanging.

**3. Enabling PCIe completion timeouts. Do not.**
The root port has the capability -- `DevCap2 = 0x00001c1f` advertises all four
ranges -- but `pcie-qcom` disables it: `qcom_pcie_post_init_2_9_0()` (the config
`qcom,pcie-ipq5018` selects) writes `PCI_EXP_DEVCTL2_COMP_TMOUT_DIS`, and the
root port reads back `DevCtl2 = 0x0410`. That is deliberate. On ARM64 Qualcomm
parts a completion timeout does not synthesise an all-ones response the way x86
root complexes do; it asserts **SError** -- asynchronous and unrecoverable --
plus a storm of Completion Timeout AERs. Turning it on trades a hang the
watchdog recovers from for a panic, and gains nothing.

### The common root cause

All three are the same failure in different clothes: **an access to a downed
PCIe link never completes, and this SoC has no timeout to end it.** The AER
handler hit it from an interrupt, the re-bind hit it during host re-probe, the
quirk hit it during post-reset re-init. And because the external tlmm26 watchdog
bites at ~1.5 s -- a hardware property of the supervisor chip, not a software
setting; `hw_margin_ms` only controls how often the kernel feeds it -- any such
stall becomes a silent board reset.

### The actual fix — upstream's, and what this tree now carries

Upstream's **outbound blocker** for `pcie-qcom`: on the link-down interrupt the
driver sets `OUTBOUND_BLOCKER_EN` (bit 26 of `PARF_SYS_CTRL`) over the whole PCIe
address space, so the hardware terminates these accesses locally instead of
letting them hang. The range registers (`PARF_BLOCK_SLV_AXI_*`, `PARF_ECAM_BASE`)
are programmed once per host init, leaving the interrupt path a single register
write. It is installed from the `post_init` hooks of IP revisions 2.3.3, 2.7.0 and
**2.9.0, which is this board** — `qcom,pcie-ipq5018` maps to `cfg_2_9_0_ipq5018`,
and `ipq5018.dtsi` already declares the `global` interrupt the arming depends on.

**Release status, checked 2026-11-29** (mainline was 7.4-rc4; the earlier note here
said "v6.20 at the earliest", written before the series had landed anywhere):

| piece | mainline commit | first release |
|---|---|---|
| `PCI/ERR`: `pci_host_bridge::reset_root_port()` | `3fc686d550f6` | v7.3 |
| `PCI: host-common`: `pci_host_handle_link_down()` | `4c99bace4f4e` | v7.3 |
| `PCI: qcom`: implement it, drive it from the global IRQ | `4d88cb82a6d9` | v7.3 |
| `PCI: qcom`: the outbound blocker | `967a73293ae5` | v7.4 |
| `PCI: qcom`: ignore `-ENODEV` after the reset | `bea2ff3b9de1` | v7.4 |

This tree is on 6.18.60 and carries all five as **patches 0983–0987**, backported
rather than waiting for a kernel bump: the core touch points all exist in 6.18.60,
and each adaptation is recorded in the patch it belongs to (0984 lands the new
functions in a `pci-host-common.c` whose signatures differ; 0985 introduces the
`PARF_INT_ALL_*` / `PARF_STATUS` / flush-bit definitions this version lacks
entirely; 0986 drops one `#include` hunk that is already satisfied). They build;
**none of this is hardware-tested**, so nothing below has been observed on the
board.

What the backport changes in behaviour, and why it needs its own flash: link-down
recovery becomes **automatic**. Today a modem subsystem restart drops the link and
nothing happens; with 0983–0987 the global IRQ arms the blocker, then
`pci_host_handle_link_down()` runs `pcie_do_recovery()` and the Root Port reset
(flush, `host_deinit`, `host_init`, `setup_rc`, link start, link wait).

Order for the first board run, and it has not changed:

1. the blocker is what makes the rest survivable — do not take 0985 without 0986;
2. **keep the AER/PME suppression** (patch 0977, and the `pci=noaer` bootargs it
   replaced): the blocker is best-effort by its author's own account, with a race
   window between link-down and activation, and on this board a stall in that
   window is a reboot rather than a logged error. The two are complementary;
3. read back `PARF_SYS_CTRL` after a link-down and check bit 26 is set. Nothing
   here has established that IPQ5018's PARF actually implements these registers —
   mainline's gating says revision 2.9.0 does, which is not the same as having
   read it on this silicon;
4. only then re-evaluate the 17cb:0308 reset quirk, which may well be safe once
   post-reset MMIO is terminated rather than hanging.

The local link-recovery hook (patch 0978) is the same mechanism arrived at
independently and is **superseded** by `reset_root_port()`; it stays in the tree,
default-off, only until the backported path has a verdict on hardware.

### Unvalidated follow-up — not a recovery procedure

The sysfs recovery operation is disabled by default. It returns `-EOPNOTSUPP`
unless the operator opts in through `mhi-pci-generic`'s
`experimental_host_recovery` parameter (writable at runtime, so a controlled
experiment needs no reboot). That is containment of an experimental interface,
not isolation from generic PCI config access, external resets or system PM. Keep
it off in normal service.

With the parameter off **and no recovery having been accepted since probe**, every
path this patch adds is inert. The parameter gates the acceptance of new
requests; it does not unwind state a previous recovery left behind - clearing it
back to false after a failed recovery does not clear `MHI_PCI_DEV_QUIESCED` or
`->relink_hw_off`, and a device parked that way stays parked until a successful
recovery or a reboot. The chain below is what makes the gate meaningful on a
board that has never asked for a recovery, which is the normal case:
`set_bit(MHI_PCI_DEV_QUIESCED)` happens only inside
`link_recovery_store()`, after the parameter check; `qcom_pcie_relink()` is
reached only from `qcom_pcie_link_recover()`, which is reached only through
`bridge->link_recover()`, which only that store calls; `->relink_hw_off` is set
only inside the relink; and the new branches in `health_check()` and
`mhi_pci_remove()` test a bit that is therefore never set. The hook itself stays
published unconditionally - offering the capability is its point, and it is inert
until something calls it.

**An alternative built only from standard sysfs - a hypothesis, NOT a ready
procedure.** What recovered the modem on 2026-11-01 was the vendor's GPIO
power-cycle sequence, with `link_recovery` as the second half. The table above
records that plain PCI `remove` + `rescan` already retrains the link ("link
retrains at 5 GT/s x1") but did not clear SYSERR. The GPIO power cycle is the
step that plausibly clears it - plausibly, because the only observation is that
GPIO-plus-link-recovery recovered the modem, and the contribution of each step
was never isolated. Both attributes are standard mainline sysfs
(`dev_rescan_store`, `remove`, `bus_rescan_store` in `drivers/pci/pci-sysfs.c`),
present in this kernel without `CONFIG_HOTPLUG_PCI`. So a recovery with no
custom kernel code is conceivable.

**It does not retire the dead-link hazard, and an earlier version of this
section wrongly said it did.** `remove` is not a passive teardown and `rescan` is
not a passive scan; both reach downstream config space:

| path | access |
|---|---|
| `pci-driver.c:pci_device_remove()` | `pm_runtime_get_sync()` first - on a suspended device that is an MHI runtime resume, which enables the device and sets master over PCI |
| `pci_generic.c:mhi_pci_remove()` → `mhi_power_down(..., true)` | graceful shutdown can reach `mhi_pm_disable_transition()`, which resets and polls MHI registers |
| `devres.c:pcim_disable_device()` → `pci.c:do_pci_disable_device()` | reads `PCI_COMMAND` on the endpoint and writes it back if bus-mastering is set (pci.c:2184) |
| `probe.c:pci_cfg_space_size_ext()` | reads at offset 0x100 during enumeration - the same extended-config region that hung this board |

Ordinary (non-extended) config access downstream is equally unsafe on a dead
link, so "only extended config is dangerous" is not a defence either. And doing
the power cycle FIRST leaves the driver bound while the hardware disappears, so
the health-check timer, PM, or any other work can reach it before `remove` even
starts. That `remove` once completed and freed a wedged daemon proves it for
that one state, not for every link-down state.

A more defensible ordering to investigate - still requiring an audit of what
enumeration touches, and still no proof it recovers a wedged modem - is
`remove` while the endpoint is still responsive, then the power cycle, then wait
for the local link, then `rescan`. Note also that power-cycling the modem has
itself left it gone until mains power was pulled. Do not run this as a procedure
on the basis of the hypothesis alone.

`0978-PCI-add-a-host-bridge-link-recovery-hook.patch` adds a `->link_recover` hook to
`struct pci_host_bridge`, implements it in `pcie-qcom` as a deinit/PERST/init/setup_rc/
start_link cycle that touches only SoC-local resources, and drives it from
`mhi-pci-generic` as one operation behind a single sysfs write: quiesce MHI, cycle the
link, restore the endpoint.

It exists because each earlier attempt had half of it right. The host re-bind cycled
PERST# but left `qcom-pcie` unbound for good; the reset quirk got as far as delivering
its reset — `mhi-pci-generic 0001:01:00.0: reset` in the log, followed by the MHI ports
detaching cleanly — and then stalled re-initialising an endpoint across a link that was
not up yet. Note what that does *not* show: whether the SYSERR was actually cleared. The
device was gone before anything could read it, so "the quirk cleared SYSERR" is an
inference from the reset having been delivered, not an observation.

**What is established:** it compiles, the implementation is what the paragraphs above
describe, and it survived several review rounds against the MHI and PCI source.

**What is not:** anything about recovery by THIS revision. The hook has been run on
hardware three times, on 2026-11-01 and all on the pre-containment revision: twice it
reported `link up` and `link recovery complete`, each time paired with a replay of the
vendor GPIO sequence, and once it timed out cleanly with `-ETIMEDOUT` without hanging the
host. Those runs are described earlier in this document and are not invalidated — but they
say nothing about the current revision, which has the opt-in gate and has not been
flashed. Nor do they isolate what did the work, and the ambiguity is worse than it first
looked: those two successes were read as "the hook recovered a link that a modem power
cycle had refreshed", but the later replay above shows a shell replay of that sequence
turning the modem **off** and keeping it off. So it is not established that a power cycle
is what preceded those two successes, and the hook's own contribution remains unmeasured
in either direction. And the second wedge mode — link up
with MHI SYSERR latched while `health_check` still reads a valid vendor ID — has never
been addressed by it at all.

Until then the modem's recovery is wwand's ladder reaching its reboot rung, and the
change that has made the most practical difference is not a kernel patch at all: the
band-lock fix took RSRP from -113 to -93 dBm. The wedges have been much rarer since.
That is correlation over one configuration change on one unit, though — a 20 dB
improvement plausibly reduces whatever RF condition precedes an SSR, but nothing here
established the mechanism or that it removes the cause.

### The vendor has no *driver-level* recovery in the paths inspected

Not a statement about the vendor stack as a whole — these are the paths that were read.
Checked against the extracted QSDK rootfs, Quectel's out-of-tree `pcie_mhi`
(what the vendor loads instead of mainline `mhi-pci-generic`), and the vendor
kernel itself (LZMA inside the FIT in the `kernel` UBI volume):

- `mhi_qti.c mhi_power_up()`: on `MHI_STATE_SYS_ERR` it writes
  `MHI_STATE_RESET`, polls for `timeout_ms`, and if the device is still in
  SYS_ERR **returns `-EIO` and aborts** -- the same give-up mainline showed us.
- `mhi_status_cb()` for `MHI_CB_SYS_ERROR`: only `pm_runtime_forbid()`.
- `mhi_pm_sys_err_worker()`: only `mhi_pm_disable_transition()` -- a teardown.
- the endpoint's QSDK PCIe integration (`QCOM_AP_AND_EFUSE_PCIE_SLEEP`)
  registers for `MSM_PCIE_EVENT_WAKEUP` only and calls
  `msm_pcie_pm_control(SUSPEND/RESUME)`: power management, never recovery.
- the vendor kernel does carry a debugfs menu with `enumerate: de-assert PERST,
  enumerate PCIe` / `linkdown: bring down PCIe link`, but it belongs to **cnss2
  (WLAN)**, not the modem -- its neighbours are `cnss/dev_boot`,
  `cnss/reg_read`, `WLAN_EN`.
- no userspace script in the vendor rootfs resets, re-powers or refreshes it.

Structurally the vendor could not fix it anyway: in this failure the PCIe link
stays up (it trains at 5 GT/s x1 while MHI is dead), so no PCIe-layer mechanism
has an event to react to, and the MHI layer -- the only one that knows -- never
signals the PCIe layer.

One thing the vendor exposes that mainline does not:
`mhi_debugfs_trigger_reset` (plus `_m0`/`_m3`). It drives the same MHI reset
that gives up under SYS_ERR, so it is a manual handle on a known-insufficient
mechanism.

### Reproducing the wedge on purpose

`AT+CFUN=1,1` through `/dev/wwan0at0` (patch 0975's channel) crashes the modem's
PCIe link reliably, which is what `health_check` detects -- it reads the PCI
vendor ID and only treats 0xffff/0 as death, so it catches a **link** loss and
not an MHI-level wedge. That is why `Device died` never appeared during the
40-hour freeze on 28 Oct, when MHI was dead but the link was up.

Do not use `AT+QPOWD`: it powers the modem down and it does not come back
without a power cycle.

## Related

- `patches-6.18/0973-bus-mhi-pci_generic-sdx-ip_hw0-ring-512.patch`,
  `0974-net-mhi_net-direct-inline-rx-refill.patch` — see [downlink-stall.md](downlink-stall.md)
- `patches-6.18/0975-bus-mhi-pci_generic-sdx-add-dun-at-channel.patch` — see [modem-modes.md](modem-modes.md)
- [bootloop-postmortem.md](bootloop-postmortem.md) — the *other* watchdog reset, fixed much earlier
