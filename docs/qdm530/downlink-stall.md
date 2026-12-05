# QDM530 — downlink stall under sustained load (MHI ring starvation) and its fix

A hunt that looked like a modem/firmware dead end but turned out to be a host-side
MHI RX-ring starvation bug, fixed with two small in-tree kernel patches. No
out-of-tree vendor driver and no auto-reset watchdog. "Zero added latency" was claimed
here and never measured; what was measured is throughput and stall behaviour, below.

## Symptom

On the RG520N-EB (PCIe/MHI, driven by `mhi_net` + rmnet/QMAP + wwand), under
**sustained downlink** (repeated speedtests, large downloads, even a busy media
feed), the WAN would wedge:

- `wwand0`/`mhi_hwip0` **rx_packets freeze** mid-transfer; `tx_packets` keep rising.
- `ifstatus wan` stays `"up": true`, registration fine, `logread` silent — no error.
- Internet is dead until a **modem reset or reboot** (`ifup wan` and `wwandctl
  reset` did *not* recover a hard wedge).

It reproduced on both boards and across two operators (XL, Smartfren); the same SIM
in a phone was fine. So it was the RG520N-in-the-router datapath, not the SIM or network.

## What it was NOT (eliminated, HW-tested)

operator · SIM · band lock · kernel version (6.18.44 == .54) · QMAP version (v1 and
v5 both stalled) · WDA endpoint / "mode EP" · MRU (32768 only *delayed* it) ·
`coherent_pool`/`swiotlb` (already set) · PCIe ASPM / `pcie_port_pm` (no AER/CmpltTO
here) · MHI M-state runtime PM (forcing M0 via `device_wake` didn't help) · IRQ
moderation (set to 0, still stalled) · QMAP in-band flow-control commands (mainline
rmnet handles them identically to the vendor).

## The misleading debugfs picture

Captured at a stall from `/sys/kernel/debug/mhi/mhi0/`:

- `IP_HW0(101)` DL channel: `wp` ~56 elements **ahead of** `rp`, and the doorbell
  `db >= wp` — i.e. the host *had* queued RX buffers and *had* rung the doorbell.
- Its event ring (ev5): `rp` caught up to `wp` (empty), and **IRQ 45 frozen** — the
  device posted no more DL completion events. Device still in `M0` (not crashed).

Read naively this says "the modem ignores buffers it was given" → a firmware dead
end. That reading was wrong.

## Root cause: RX ring starvation. The modem-side mechanism is a hypothesis

Two mainline defaults combine badly on this hardware:

1. **The DL ring is tiny.** `mhi_pci_generic`'s generic `modem_qcom_v1` config gives
   `IP_HW0` only **128** descriptors (`MHI_CHANNEL_CONFIG_HW_DL(101, "IP_HW0", 128, 5)`).
2. **`mhi_net` refills lazily.** `mhi_net_dl_callback()` only kicks a refill once the
   ring has already drained to half (`free_desc_count >= rx_queue_sz / 2`), and it
   does so via `schedule_delayed_work()` on `system_wq`.

On the IPQ5018 (dual Cortex-A53 @ 1 GHz) busy with 5G NAT/routing/Wi-Fi, the kworker
scheduling latency is several ms. Under sustained DL the modem drains the remaining
~64 buffers (≈96 KB at MTU 1500) in a few ms — *before* the worker runs. The ring
hits empty, and the modem then stops advancing: it reads no more buffers and posts no
more events, and does not resume on its own.

**That last part is where the evidence ends.** What was observed is the ring state (`wp`
versus `rp` in debugfs), the stall, and that enlarging the ring plus refilling in-line
removes it. The explanation usually given for it — that the SDX6x hardware DL path (IPA)
deadlocks on descriptor starvation and that the modem firmware has no internal watchdog
to recover it — is a plausible reading of those observations, not something measured from
the modem side. It is written here as the working hypothesis it is; the fix stands on the
host-side behaviour either way.

What the debugfs snapshot shows: `wp > rp` with the doorbell rung, `rp` frozen, and
IRQ 45 silent. That is a ring with buffers posted that the device is not consuming. It
fits a refill that arrived after the device had already stopped, which is the reading
above — but the snapshot is a single sample after the fact and does not time the two
events against each other.

Corroboration: the earlier `mru=32768` experiment *reduced* (but didn't cure) the
stall — bigger buffers make the 128-slot ring hold more bytes, so it drains slower.
And Qualcomm's own vendor `pcie_mhi` driver, plus mainline's other SDX6x profiles,
use **512**, not 128.

## The fix (two patches)

**`0973-bus-mhi-pci_generic-sdx-ip_hw0-ring-512.patch`** — enlarge the `IP_HW0`
UL/DL rings in `modem_qcom_v1` from 128 to **512** descriptors (512 × 16-byte TRE =
8 KiB of ring; trivial DMA memory). Matches the vendor's
`NUM_MHI_IPA_IN/OUT_RING_ELEMENTS = 512` and mainline's other SDX6x modem profiles.
The dedicated HW DL event ring (2048) already satisfies "event ≥ 2× channel".

**`0974-net-mhi_net-direct-inline-rx-refill.patch`** — refill the DL ring **in-line**
from `mhi_net_dl_callback()`: for each buffer the device just consumed, hand one back
immediately (`netdev_alloc_skb()` + `mhi_queue_skb()`), so the ring is replenished at
the rate it is drained rather than whenever a worker next runs. The `delayed_work` is
kept as the fallback for a real allocation/queue failure (memory pressure) — what the
vendor driver does. Refilling from the receive path rather than a workqueue is a
common pattern among Linux NIC drivers, though not a universal one; drivers use
several refill designs, and the argument here rests on this device's behaviour rather
than on convention.

**Why in-line refill is safe here:** the MHI host drops `mhi_chan->lock` around the
transfer callback — in `drivers/bus/mhi/host/main.c:parse_xfer_event()` the DL path is
`read_unlock_bh(&mhi_chan->lock)` → `mhi_chan->xfer_cb(...)` → `read_lock_bh(...)` — and
the callback runs in softirq/bh context. So `mhi_queue_skb()` (which takes the pm/chan
locks itself) can be called directly from the callback without deadlock. Verified in
the 6.18.54 source.

Ring size alone narrows the window; the in-line refill narrows it much further, but
does **not** close it: an allocation failure still falls back to the work, and a device
can still outrun the host. Both together are belt-and-braces, not a guarantee.

**0981: the teardown drain, and why it needs no lock.** `mhi_ndo_stop()` cancels
the refill work, but a DL completion arriving after that cancellation can re-arm
it, and `mhi_net_dellink()` would then `free_netdev()` with the work pending -
`mhi_net_rx_refill_work()` reaches `ndev` and `mdev` through the netdev private
area, so that is a use-after-free. The patch gates both refill paths on
`netif_running()` and drains the work once more after
`mhi_unprepare_from_transfer()`.

Two review rounds proposed adding a reader/writer lock, then RCU, to protect the
`driver_data` lookup against teardown. Neither is needed, and the reason is a
lock one level up from the one both arguments reasoned about:

`mhi_chan->xfer_cb` has three call sites in the host core, and all three are
accounted for:

| call site | what accounts for it |
|---|---|
| `parse_xfer_event()` | runs under `mhi_event->lock`, which `mhi_ev_task()` holds **across** `process_event()`; rechecks `ch_state != MHI_CH_STATE_ENABLED` under `read_lock_bh()` first |
| `parse_rsc_event()` | same tasklet, same lock, same recheck |
| `mhi_reset_data_chan()` | returns outstanding buffers with `-ENOTCONN` **synchronously inside** the unprepare, so it finishes before it returns; mhi_net's handler frees the skb and returns early for that status |
| in-flight callback waited for | `mhi_unprepare_channel()` → `mhi_reset_chan()` → `mhi_mark_stale_events()` takes the **same** `mhi_event->lock` |
| new callbacks blocked | `ch_state = MHI_CH_STATE_DISABLED` set under `write_lock_irq()` before that |

So after `mhi_unprepare_from_transfer()` returns, no data callback can run on
these channels and nothing can re-arm the work behind the drain. `mhi_chan->lock`
*is* released before the callback in `parse_xfer_event()` - that is true, and it
is what misled both rounds; it is simply not the lock that matters here.

The reason to carry no driver-side lock is that the core's synchronisation is
sufficient. A reader/writer lock would also add a shared-lock acquire to every rx
and tx completion, which is not free - but its cost on this SoC was never
measured, so that is a secondary argument, not the one doing the work.

Still unvalidated on hardware: only the allocation/queue failure branch reaches
the dangerous path, so no ordinary refill test exercises it. That wants fault
injection on that branch concurrent with close and removal, and the historical
soak below does not validate it.

## Verification

Built on kernel 6.18.54 + wwand 1.7.0_pre7, flashed, heavy sustained download:

- `IP_HW0(101)` ring length confirmed `0x2000` (= 512 descriptors).
- **rx climbed 733,879 packets in ~5 min, `freeze_terlama = 0 s`** — zero stall under
  load that previously wedged at ~30–43 k packets.
- `loadavg 0.08` during the run, IRQ 45 ~143/s, internet stayed up throughout. That is a
  healthy load figure, not a comparison: no before/after CPU measurement was taken, so it
  does not establish that in-line refill is cheaper than the old kworker.
- Followed by a **6-hour soak / endurance run** (sustained + idle→burst): stable, no
  stall.

## 2026-11-29: the ring alone was enough — 0974 and 0982 dropped

Three images were run on the board on the same SIM and cell, same load script (6
sequential 103 MiB fetches from one host, RX sampled every 10 s, each fetch's exit
code recorded so a refused download can never be read as a stall — it was, twice,
before the harness was fixed):

| image | patches on `mhi_net` / IP_HW0 | result |
|---|---|---|
| A | ring 512 + in-line refill (`0973`+`0974`+`0981`) | 197 MB, 0 freeze |
| B | ring 512 + burst mode OFF, stock refill (`0973`+`0982`) | 648 MB, `max_freeze_run=0s` |
| C | **ring 512 only** (`0973`), stock refill, burst mode on | **648 MB, `max_freeze_run=0s`** |

Image C is the one that settles it. `rx_err`/`rx_drop`/`rx_fifo` all 0, loadavg 0.24,
ping unaffected after, and **450,768 rmnet packets** in the run — an order of magnitude
past the 30–43 k packets where this used to wedge, at ~2.0 k packets/s against the
~2.4 k packets/s of the original 733,879-packet validation above. The two runs are
therefore comparable in rate, not a light test versus a heavy one.

So the in-line refill is **not required** on this board, and neither is disabling
doorbell burst mode. `0974`, `0981` (its hunk only applies on top of `0974`) and `0982`
were removed from the series; the fix is the two-line ring change in `0973`.

What this does NOT say: that `0974` is wrong, or that the refill latency it removes is
imaginary — the original wedge was real and the mechanism in it is sound. It says the
512-descriptor ring absorbs the worker's scheduling latency at the rates this board has
ever been measured at (~25–35 Mbps on both occasions). A link that delivered several
times that could drain the deeper ring inside one worker delay too; nothing here has
tested that regime, and neither did the original run. If a faster cell ever becomes
available, this is the measurement to repeat — `0974` is recoverable from git history.

Both run and verified on burst mode enabled (`MHI_DB_BRST_ENABLE` +
`doorbell_mode_switch`), with QMAP aggregation at ~13 rmnet packets per MHI transfer.
The doorbell-mode wedge an upstream report describes for the RM500Q-AE (carried in this
tree as `generic/pending-6.18/936`) was therefore never reproduced here, and `0982` was
retired as an experiment that answered its question: not this board's problem.

## Scope / upstreaming notes

- `0974` is no longer in the tree (dropped 2026-11-29, above); while it was, it lived
  under `target/linux/qualcommax/patches-6.18/`, so it only affected this target's MHI
  modems. The mechanism it removes is real, and `drivers/net/mhi_net.c` is still where it
  would belong if a faster link ever reproduces the stall above a 512-descriptor ring.
- `0973` edits the shared `modem_qcom_v1` channel config, which the sdx55m/sdx24 profiles
  in `pci_generic.c` use as well. Building only this board does **not** limit the patch's
  scope — it is a target patch, so every build of this target carries it, and any modem
  falling through to that shared profile gets the larger ring. That has not caused trouble
  (512 matches the vendor's own `NUM_MHI_IPA_IN/OUT_RING_ELEMENTS` and mainline's other
  SDX6x profiles), but "only one board is built here" is not the reason.
- **Upstream took the shared change.** `0973` was sent on 2026-11-29 and applied by
  Manivannan Sadhasivam on 2026-12-03 as commit
  `cc3a63ee69b35a0d81bad731c56557c083403856` in the MHI tree (accepted and in
  linux-next), so it is v7.5 material. The advice that used to stand here - give the
  RG520N/QDM530 its own `mhi_pci_dev_info` rather than touch the shared profile - is
  superseded by that: the submission disclosed that `mhi_qcom_sdx24/55/65/75_info` all
  share the table and that every modem behind them gets the deeper ring, and it was
  taken on that basis. It carries no `Fixes:` tag and no `Cc: stable`, so it will not
  reach 6.18.y on its own; the local patch stays until this target moves to a kernel
  that has it.

See `pcie1-modem-combo-phy.md` for how the modem is brought up on PCIe1/MHI in the
first place, and `README.md` for the port status table.
