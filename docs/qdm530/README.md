# Unbranded QDM530 5G CPE (IPQ5018 / AP-MP03.6-C1) — porting reference

A research reference for bringing an unbranded whitelabel 5G CPE (silkscreen
`QDM530-GL`, Qualcomm IPQ5018 + Quectel RG520N-EB modem) up on mainline
ImmortalWrt/OpenWrt. It sold with a vendor QSDK build (OpenWrt Chaos Calmer 15.05.1,
kernel 4.4.60). This document is the "what is this board and where does the port
stand" note for anyone doing the same kind of work — in the spirit of the community
write-ups for boards like the GL-B3000 and the Cudy P5.

> The device carries no vendor MAC in hardware; all MAC/SSID values below are shown as
> generic placeholders. No device serial numbers, IMEI/IMSI/ICCID or other
> per-unit identifiers are included.

## Board identity

| Field | Value |
|---|---|
| SoC | Qualcomm IPQ5018 (dual Cortex-A53 @ ~1.0 GHz, ARM64) |
| Board / RDP | `AP-MP03.6-C1` — Qualcomm RDP434 lineage (GL-B3000 is the mp03.5-c1 sibling) |
| DT compatible | `qcom,ipq5018-mp03.6-c1`, `qcom,ipq5018` (this port: `unbranded,qdm530`) |
| Vendor firmware | OpenWrt Chaos Calmer 15.05.1, kernel 4.4.60 (32-bit armv7 userland, QSDK) |
| ImmortalWrt device | `unbranded_qdm530` (target `qualcommax/ipq50xx`) |

## Hardware

| Component | Detail |
|---|---|
| RAM | ~400 MiB usable (`MemTotal` ~411 MiB; boot log reserves 0x40000000–0x41000000 = 16 MiB) |
| Flash | 1× SPI-NAND 128 MiB (GigaDevice F50D1G41LB, `0xc8 0x11`), SLC, 128 KiB erase, 2048 B page — same architecture as GL-B3000 |
| Ethernet | 2 ports: **lan1** = IPQ5018 internal 1G GE PHY, **lan2** = Realtek RTL8221B 2.5G PHY (both LAN by default; this is a CPE, WAN is cellular. Either port can be made an ethernet WAN instead, see `ethernet-wan.md`) |
| Wi-Fi | Dual-band, no 6 GHz: 2.4 GHz IPQ5018 built-in + 5 GHz QCN9074 companion. Mainline `ath11k`. |
| Modem | Quectel RG520N-EB (5G NR / LTE) on PCIe1/MHI (`17cb:0308`); USB host is disabled (the combo PCIe/USB3 PHY is committed to pcie1), so the USB AT/DIAG ports are unavailable |
| GPIO/LED | AW9523B I2C expander @ `0x5b` on `78b7000.i2c`; drives the 4 front LEDs (three RGB, one green/blue) in constant-current mode via `leds-aw9523` (see `leds.md`) |
| Console | UART `ttyMSM0` @ 115200 (`78af000.serial`), pins GPIO20/21 (`blsp0_uart0`) |
| Front port | RJ12 6-pin serial console (IPQ5018 `ttyMSM0`), **not** an ethernet port — plug-and-play with a RJ12-to-USB console cable (RJ12 pinout not characterized; see `uart-console.md`) |
| Antennas | 6× u.FL Wi-Fi (more 5 GHz chains than 2.4 GHz), cellular N78 + ANT1–4 |
| Other | USB Type-C — wired to the **modem's** USB-device port, which is how `adb` into the SDX65 works (`modem-modes.md`). An earlier note here said it goes to the IPQ5018 host controller; that was wrong and is superseded. SIM slot |

## Boot, console and recovery

- **Serial console** (`ttyMSM0` @ 115200 8N1) is the prerequisite for any first
  flash. It is exposed on the front **RJ12** port (plug-and-play with a RJ12-to-USB
  console cable) and also on unlabelled PCB pads; the modem module has its own
  separate console UART on other pads. How to connect — the cable route, a bare
  USB-TTL/MCU adapter via a logic-level converter, the terminal command, and the
  (uncharacterized) RJ12-pinout caveat — is in **`uart-console.md`**.
- **A/B dual-boot.** ImmortalWrt installs to the inactive rootfs slot, leaving the vendor
  firmware intact in the other slot. Switch between them without UART: `bootslot switch`
  from ImmortalWrt, or the `/proc/boot_info` flip from the vendor side — the vendor→ImmortalWrt
  direction **must also `fw_setenv sys_upgrade 0; sys_recovery 0`**, or the OEM bootloader
  mirrors the active slot over the other and wipes it. See **`boot-slots.md`**.
  To put the vendor firmware back into one slot (from an MTD backup), see
  **`restore-vendor.md`** (`tools/restore-vendor.sh`).
- **U-Boot** stops at a password prompt (`passwd_abort`). The password is `quectel`
  (found in the APPSBL binary). Flooding it catches the prompt reliably.
- **U-Boot environment** ships a TFTP recovery config: `ipaddr=192.168.10.10`,
  `serverip=192.168.10.19`, `bootcmd=bootipq`, `bootdelay=5`, `machid=8040003`.
  A host at `192.168.10.19` serving the image over TFTP can RAM-boot or reflash.
  See `tools/tftp-recovery-setup.sh <interface>` (run it with no argument to list
  candidates — it will not guess, since it flushes addresses on whatever it is given).
- **A/B slots** exist for every critical partition (`rootfs`/`rootfs_1`,
  `APPSBL`/`APPSBL_1`, `QSEE`/`QSEE_1`, `BOOTCONFIG`/`BOOTCONFIG1`). Writing the
  factory image to *both* rootfs slots boots it regardless of the BOOTCONFIG-selected
  slot, without editing BOOTCONFIG. Slot selection lives in the `BOOTCONFIG`/
  `BOOTCONFIG1` MTD structs (an `echo` to `/proc` does not persist it).
- **External GPIO watchdog gotcha:** the board resets at ~1.5 s unless an external
  watchdog on **TLMM GPIO 26** is fed. This is the single biggest bring-up trap on
  this board — see `bootloop-postmortem.md`.

### NAND partition layout (physical, from `/proc/mtd`)

```
mtd0  0:SBL1        mtd5  0:QSEE_1      mtd10 0:APPSBLENV   mtd15 rootfs
mtd1  0:MIBIB       mtd6  0:DEVCFG      mtd11 0:APPSBL      mtd16 rootfs_1
mtd2  0:BOOTCONFIG  mtd7  0:DEVCFG_1    mtd12 0:APPSBL_1    mtd17 usr_config
mtd3  0:BOOTCONFIG1 mtd8  0:CDT         mtd13 0:ART         mtd18 usr_factory
mtd4  0:QSEE        mtd9  0:CDT_1       mtd14 0:TRAINING
```
`rootfs`/`rootfs_1` are the two ~52 MiB UBI slots; a UBI attached to one exposes the
`kernel`, `wifi_fw`, `bt_fw`, `ubi_rootfs`, `rootfs_data` volumes.

## Port status

| Area | Status | Notes |
|---|---|---|
| Boot to userspace | ✅ | persistent NAND boot, ubifs overlay, shell + SSH |
| Ethernet lan1 (1 G) | ✅ | IPQ5018 internal GE PHY |
| Ethernet lan2 (2.5 G) | ✅ | RTL8221B; native 2.5G peer + 1G rate-matching + hot-plug |
| Wi-Fi 2.4 GHz | ✅ | `ath11k`, broadcasting |
| Wi-Fi 5 GHz | ✅ | QCN9074 at **160 MHz** (ch36 / HE160, 23 dBm — matches vendor), seeded via an ieee80211 hotplug when unset. `board_id` reads 0xff and `0:ART` is all 0xFF; what was measured is that the regulatory **country** governs the available width on this firmware — `country=CN` gave the wider channels where `ID`/world gave 20 MHz. Non-DFS alt: ch149 / HE80 (33 dBm). See `wifi-5ghz-regulatory.md` |
| Modem WAN — PCIe1/MHI | ✅ | RG520N-EB `17cb:0308`; link trains, WAN auto-seeded + dialed by wwand over QMI-over-QRTR (rmnet/QMAP), IPv4 + IPv6 dual-stack (endpoint/QMAP auto-derived). Sustained-DL stable in testing: the IP_HW0 ring is 512 and `mhi_net` refills it in-line (patches 0973/0974), which replenishes at the rate the device drains rather than guaranteeing the ring never empties — see `downlink-stall.md` |
| Modem — USB | ❌ | USB host disabled: the combo PCIe/USB3 PHY is given to pcie1, and dwc3 as configured here did not come up without the SS PHY (a USB2-only setup was never attempted) — so no USB AT/DIAG ports |
| Front-panel LEDs | ✅ | 4 RGB LEDs on the AW9523B via `leds-aw9523` (`/sys/class/leds`): power, wan (netdev), mobile/signal + status (daemon). See `leds.md` |
| Watchdog | ✅ | external GPIO WDT on tlmm 26 fed via `gpio-watchdog` |
| Thermal (tsens) | ➖ off | `&tsens` disabled. The probe Oopsed (`__init`-after-free), which patch 0979 fixes; it stays off because nothing here has established the calibration data is readable — the vendor firmware logged `tsens calibration failed`, which is not a reading of the OTP. See *Open issues* |

## Modem

The RG520N-EB is driven over **PCIe/MHI**, which carries the WAN; its USB
interface is kept only as a control/diagnostic side channel.

- **PCIe1 / MHI (working WAN).** The controller is `pcie1` (base `0x80000000`,
  1-lane, PHY block at `0x7e000`). The link trains and the modem enumerates
  (`[17cb:0308]`, MHI mission mode). Two fixes made it work: the long "Phy link
  never came up" failure was a **PERST# GPIO polarity** bug (GPIO18 is
  `ACTIVE_LOW`), and the shared **combo PCIe/USB3 PHY** must be left to PCIe by
  disabling `usbphy1` (USB3) — otherwise the TCSR mux hands the PHY to USB and it
  reads all-zero. The modem's QMI has no cdc-wdm node — it lives on the **QRTR**
  bus (`mhi0_IPCR` via `qcom_mhi_qrtr`) — so the WAN is dialed by **wwand**
  through a QMI-over-QRTR transport (`option device 'qrtr'`), with data on
  rmnet/QMAP (`wwand0@mhi_hwip0`, mux_id 1). Seeded on first boot by
  `base-files/etc/uci-defaults/26_wwand-modem`; set a carrier APN there or in the
  wwand LuCI UI if the SIM needs one. See `pcie1-modem-combo-phy.md`, and
  `modem-wan-troubleshooting.md` for WAN faults (RX=0 / modem stuck in MBIM,
  `DEVICE_CLAIM_FAILED`, carrier IPv6 refusal, "No Service").
- **USB (disabled on the board).** The combo PCIe/USB3 PHY is committed to pcie1
  (above), so the USB3 PHY stays off; dwc3 as configured here then failed to
  register (`dwc3-qcom: failed to register DWC3 Core`), and no USB2-only configuration was
  attempted, so whether one is possible is untested rather than ruled out. Hence the
  SoC USB host controller is disabled in the DTS. Consequence on the board: the modem's
  USB AT/DIAG ports (`2c7c:0801`) do not enumerate and there is no USB-tethering WAN; AT
  where needed goes over QMI instead. Running USB and pcie1 together would need the
  vendor's TCSR-mux arrangement, which is not implemented here.

  This does **not** cut the modem off from USB: the modem's own USB-device port is wired
  out to the board's Type-C connector, so AT/DIAG and `adb` into the modem's internal
  Linux are reachable any time by plugging the Type-C into a laptop with a data cable —
  and with the board's own USB host disabled there is no contention for that port, so it
  enumerates on the laptop cleanly. The WAN (PCIe/MHI) is unaffected by this.

## Open issues

- **No SoC thermal sensor (tsens).** `&tsens` is disabled because the probe Oopses:
  `init_common()` and the per-SoC `.init` callbacks are `__init` but are reached from
  `tsens_probe()` after the init sections are freed. Patch 0979 removes those annotations,
  so the crash is fixed in the tree — the node stays off for a **separate** reason, which is
  that nothing here has established the calibration data is readable.

  What is known: the vendor firmware logged `tsens calibration failed`. What that does *not*
  establish, and earlier text here asserted anyway: that the fuses are unprogrammed, that
  this is a hardware limitation rather than a software one, or that a fixed probe would only
  yield useless readings. A calibration failure in one firmware is not a reading of the OTP,
  and the one attempt to read SoC fuse nvmem directly rebooted the board. Enabling the node
  and seeing what it reports is the open work (B4), and it needs the board.

  Unchanged either way: the modem carries its own thermal mitigation, which does not protect
  the AP SoC, and the SoC is a low-power dual-A53 @1 GHz.
- **Wi-Fi + modem coexistence.** `pcie0` (5 GHz Wi-Fi) and `pcie1` (modem) are both
  enabled; watch for the reported xHCI↔MHI IRQ interaction under simultaneous
  Wi-Fi + modem load.

## Building

This board is `unbranded_qdm530` in `target/linux/qualcommax/ipq50xx`. The modem
stack is **wwand** (daemon + LuCI UI), from the wwand feed already listed in
`feeds.conf.default` (`ddimension/openwrt-repo`):

```sh
./scripts/feeds update -a && ./scripts/feeds install -a
# seed config from the provided diffconfig, then expand
cp qdm530.diffconfig .config && make defconfig
make -j"$(nproc)"
```

See **`build-and-flash.md`** for the full recipe. The QMI-over-QRTR transport is upstream
now (wwand >= 1.7.0_pre7 via the `ddimension/openwrt-repo` feed), so no feed override is
needed — it covers the sanity-checks and the first-flash / sysupgrade steps.

> **Do not bundle `mwan3` (nor `luci-app-mwan3`).** This is a single-WAN cellular
> CPE; with only one uplink, `mwan3track` has nothing to fail over to, so a normal
> brief cellular blip makes it mark the WAN "offline" and **pull the default route**,
> blackholing every client until its ping score recovers — the "connected but no
> internet" symptom. The modem link itself stays healthy throughout (`ping -I wwand0`
> keeps working); `netifd`+`wwand` already handle reconnection. Keep it out of the
> build config.

Key in-tree pieces:

- `target/linux/qualcommax/dts/ipq5018-qdm530.dts`
- `target/linux/qualcommax/image/ipq50xx.mk` (`unbranded_qdm530` device)
- `target/linux/qualcommax/config-6.18`
- `target/linux/qualcommax/ipq50xx/base-files/etc/board.d/02_network`
- `target/linux/qualcommax/ipq50xx/base-files/etc/uci-defaults/` (MAC gen, wireless
  country, `26_wwand-modem` cellular-WAN seed, `28_enable-modem-leds`)
- `target/linux/qualcommax/ipq50xx/base-files/etc/board.d/01_leds` + `usr/sbin/`
  `qdm530-modem-leds` + `etc/init.d/qdm530-modem-leds` (front-panel LEDs — see `leds.md`)
- `target/linux/qualcommax/ipq50xx/base-files/usr/sbin/bootslot` (A/B slot switch from
  ImmortalWrt — see `boot-slots.md`)
- `package/kernel/leds-aw9523/` (AW9523B constant-current LED driver, `kmod-leds-aw9523`)
- `target/linux/qualcommax/patches-6.18/0971–0981` — eleven local kernel patches:
  - `0980` SPI-NAND ECC context cleanup — **not ours**, the 2/2 of upstream
    `8d6911645478`; its 1/2 (`f94c9b68bb5f`, the publication fix we carried as `0970`)
    reached 6.18 stable and is now in the baseline, so that patch is gone. Drop `0980`
    too once the cleanup follows it into the kernel here
  - `0971` UNIPHY refclk (a workaround; no native consumer exists for a per-PHY clock
    before PHY discovery), `0972` GMAC1 2500BASEX-only on a DT-pinned port
  - `0973` + `0974` the sustained-DL stall (`downlink-stall.md`), `0981` the refill
    gate and work drain that the in-line refill made necessary
  - `0975` the modem's DUN/AT channel (`modem-modes.md`)
  - `0976` a `qcom-pcie` PHY refcount underflow on the error unwind (upstream candidate),
    `0977` per-host AER/PME suppression (`aer-hang.md`, not yet validated),
    `0978` the host-side link-recovery hook (**an experiment, never run**)
  - `0979` tsens `__init`-after-free (upstream candidate; `&tsens` stays disabled
    because the crash fix does not answer the calibration question)
- `package/firmware/ipq-wifi-qdm530/` (board data for `ath11k`)

## References

- GL-B3000 (mp03.5-c1) thread: https://forum.openwrt.org/t/ipq5018-glinet-b3000-info/210771
- IPQ5018 mp03.5-c1 help thread: https://forum.openwrt.org/t/requesting-help-for-ipq5018-mg03-5-c1/188964
- Unbranded IPQ5018 (SmartInc S3000AX): https://forum.openwrt.org/t/adding-support-for-unbranded-ipq5018/251164
- NSS offload on 6.18 for GL-B3000: https://forum.openwrt.org/t/ipq5018-nss-offload-on-kernel-6-18-with-the-upstream-ethernet-stack-gl-b3000/253014
- ImmortalWrt ipq50xx images: https://downloads.immortalwrt.org/snapshots/targets/qualcommax/ipq50xx/
- wwand modem stack: https://github.com/ddimension/wwand

See `build-and-flash.md` for the build/flash recipe, `uart-console.md` for getting into the
serial console (cable + DIY adapter routes), `boot-slots.md` for switching between the
ImmortalWrt and vendor A/B slots (`bootslot` / `/proc/boot_info`), `restore-vendor.md` for
putting the vendor firmware back into one slot from an MTD backup, `leds.md` for the
front-panel LED mapping and driver, `modem-modes.md` for reaching/tuning the modem (adb, AT,
band lock, EP vs default mode), `ethernet-wan.md` for taking the internet in on lan1 or
lan2 from an upstream router instead of the modem, `bootloop-postmortem.md` for the
watchdog debugging story,
`pcie1-modem-combo-phy.md` for the modem-over-PCIe bring-up (the PERST-polarity fix that
made it train, the combo-PHY/USB3 mux caveat, and the QMI-over-QRTR WAN path),
`downlink-stall.md` for the sustained-DL stall fix (MHI ring starvation → patches 0973/0974),
`aer-hang.md` for the silent resets that track poor RF (the PCIe AER handler hanging on the
modem's dead link → `pci=noaer pcie_ports=compat`, and the ramoops console that proved it), and
`tools/` for helper scripts (`uart-console.sh` to open the serial console / catch U-Boot on
a bootloop; `tftp-recovery-setup.sh` for the UART/TFTP recovery host; `slot-install.sh` +
`slot-install-push.sh` for the automated non-UART A/B slot install; `restore-vendor.sh` to
put the vendor firmware back into one slot from an MTD backup — see `restore-vendor.md`).
