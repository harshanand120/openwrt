# OpenWrt on the Genexis Earth-1000 / Earth-1000R (GPON ONU)

**Experimental.** It runs on one unit, on one Airtel India line with a Huawei OLT.
A bad flash can brick the ONU, and a misbehaving ONU can disturb other customers on
the same fibre. Use it at your own risk, and only on a line you are allowed to use.
This project is not affiliated with Genexis, Realtek or any ISP.

This branch turns the ONU into a transparent bridge: the VLANs your ISP provisions (up to
4) pass tagged between the fibre and the LAN port, and your own router does the rest.

Your router must use the ISP's own VLAN tags. The ISP's tagging rules for the LAN port
(OMCI ME 171), which can add, change or drop tags, are received but not applied.

## Hardware

| | |
|---|---|
| SoC | Realtek RTL9602C |
| RAM / flash | 32 MB / 16 MB SPI-NOR, two firmware banks |
| Laser driver | RTL8290B, calibrated from the unit's own `config` partition |
| Ports | 1x gigabit LAN, GPON; no Wi-Fi |
| Console | 115200 8N1 |

## Status

| Works on the test unit | Not tested yet |
|---|---|
| Registration with the OLT (O5) and OMCI provisioning | Fibre unplugged for more than about 25 s |
| VLANs 100 and 660 on one T-CONT, GEM encryption | Recovery from a kernel freeze (watchdog) |
| Hardware forwarding, about 940 Mbit/s | Many cold starts |
| Recovery from software reconnects and a short fibre unplug | Other OLT vendors and other ISPs |
| PON, LOS, LAN and power LEDs | Reset button (not wired up) |
| Received and sent light within 0.1 dB of the vendor firmware | This branch's rootfs image as a whole |
| Serial number, VLAN list and forwarding set over `uci` | |

The test unit runs this branch's kernel and its serial and bridge files on top of an older rootfs build.

Performance counters (OMCI MEs 24, 52, 89, 267, 296, 312, 334) are answered
"attribute failed" rather than with invented numbers. Firmware updates and reboots
ordered by the OLT are acknowledged but not carried out.

## Build

```sh
./scripts/feeds update -a && ./scripts/feeds install -a
make defconfig_RTL9602C_GENEXIS_EARTH1000
make -j$(nproc)
```

This gives a `squashfs-kernel.bin` and a `squashfs-rootfs.bin`. No ready-made images are
published.

## Before you flash

1. **Back up all of the flash** and check the copy. The `config` partition holds your
   unit's identity and laser calibration, which cannot be downloaded anywhere. Keep the
   backup private.
2. **Have a working serial console.** It is the way back if a boot fails.
3. **Try it from RAM first**, with the fibre unplugged and `luna_gpon.gpon_hold=1`, which
   stops the ONU from transmitting.
4. **Leave the vendor firmware in the other bank** and keep it as the default.

| Partition | Offset | Size | |
|---|---|---|---|
| k0 | 0x080000 | 3 MiB | bank 0 kernel |
| r0 | 0x380000 | 4864 KiB | bank 0 rootfs |
| k1 | 0x840000 | 3 MiB | bank 1 kernel |
| r1 | 0xb40000 | 4864 KiB | bank 1 rootfs |

These are the test unit's offsets; check your own `/proc/mtd`. Never write the boot, env or
config areas. The environment copies and the laser calibration share one erase block, so do
not write U-Boot variables from OpenWrt.

U-Boot starts the bank in `sw_commit`. Setting `sw_tryactive` starts a bank once and then
goes back to `sw_commit`, so a restart or power cut brings the vendor firmware back.

## First login

The box is at `192.168.1.1` on the LAN port, untagged. **Root has no password and telnet is
on, so set a password straight away.**

The ONU uses its own serial (`HW_SERIAL_NO` in the `config` partition, or `GPON_SN` if that is
empty). If your ISP knows the line by another serial, including one you wrote to `GPON_SN` in
the vendor firmware, set it **before** connecting the fibre. Two ONUs with the same serial must
never be on the fibre together.

```sh
uci set gpon.identity.sn='XXXX12345678'
uci commit gpon
reboot
```

Some ISPs check the software version an ONU reports. By default this is OpenWrt's version.
To set another value:

```sh
uci set gpon.identity.sw_ver1='VERSION'
uci set gpon.identity.sw_ver2='VERSION'
uci commit gpon
reboot
```

The bridge is set in `/etc/config/gpon`:

```sh
uci add_list gpon.bridge.vlan='100'     # carry only the VLANs listed
uci add_list gpon.bridge.vlan='660'
uci set gpon.bridge.hw_forward='1'      # 1: in the switch, 0: through the CPU
uci commit gpon
reboot
```

With no list, which is the default, every VLAN the OLT provisions passes. With a list, only
those pass, and only if the OLT has provisioned them too. `hw_forward='0'` needs a list. The
list is applied at boot, to `/etc/config/network` and to the switch. With `hw_forward='1'`, the
switch also keeps VLANs that are not listed off the LAN port.

## Changes from upstream

See `git log b303450..genexis-earth-1000`. The fixes that may help other boards are the signed
RX power offset, no laser seed reload on reconnect, the 802.1p mapper lookup, encrypted GEM
ports, shared T-CONTs and the PM counter layouts. The bridge defaults affect every taroko
board built from this branch.

## Credits

- **Herman Brule / Confiared**, [alphaonex86/openwrt](https://github.com/alphaonex86/openwrt):
  the GPON ONU port that this branch is based on, including the drivers
- **[OpenWrt](https://openwrt.org)** and its contributors
- **[AliLostInTheDark/openwrt-rtkpon](https://github.com/AliLostInTheDark/openwrt-rtkpon)**:
  used to cross-check GEM encryption
- Genexis Earth-1000 support and fixes: [harshanand120](https://github.com/harshanand120),
  written with Claude

Some hardware facts, field sizes and behaviour were learned by studying the vendor firmware
on the test unit. No vendor code, firmware or calibration data from it is included.

Licensed under GPL-2.0, like OpenWrt. Each file keeps its own licence header.
