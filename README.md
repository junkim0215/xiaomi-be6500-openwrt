# OpenWrt for Xiaomi BE6500 (RN02)

**English** | [한국어](README.ko.md)

> [!TIP]
> **Choosing a router for OpenWrt?** Pick one with official OpenWrt support instead. This port is for people who already own a BE6500.

Unofficial OpenWrt build for the Xiaomi BE6500 (model RN02, Qualcomm IPQ5312, mainland China).

**Status: pre-release (test build).** It has been running as the author's main router, but it has been tested on one unit and one internet line only. Read "Known issues" and "Not tested" before installing. Reports are welcome in the issue tracker.

> [!WARNING]
> - This is unofficial firmware. Installing it may void your warranty, and if a flash goes wrong you may need a UART connection to recover. Use it at your own risk.
> - This is not an official OpenWrt image. It is built on two pull requests that are not merged yet (openwrt/openwrt #23161 and #25902). You cannot switch to an official OpenWrt image with sysupgrade.

## Hardware

| | |
|---|---|
| SoC | Qualcomm IPQ5312, 4x Cortex-A53 1.1 GHz |
| RAM | 512 MiB DDR3L |
| Flash | 128 MiB SPI-NAND (ESMT F50D1G41LB on the tested unit; other units are reported with GigaDevice flash, not tested) |
| 2.4 GHz | IPQ5312 (built in), 2x2, 802.11b/g/n/ax/be |
| 5 GHz | QCN6224 (PCIe), 4x4, 802.11a/n/ac/ax/be |
| Ethernet | QCA8386 switch, 4x 2.5GbE |
| Buttons | Reset, Mesh |
| LED | one status LED, white and orange |
| USB | none |
| Power | 12 V DC, 2 A |
| UART | 4 pads on the PCB, 115200 8N1, **1.8 V** logic. From the centre of the board: 1.8V, RX, GND, TX. Do not connect the 1.8V pad. |

## What works

- Ethernet: WAN and three LAN ports at 2.5 Gbit/s, software flow offloading
- 5 GHz access point (80 MHz tested)
- 2.4 GHz access point, 20 MHz, **after installing its firmware** (see below)
- Automatic recovery when the 2.4 GHz firmware crashes (the radio comes back in about 10 seconds)
- Status LED, reset button
- Switch port counters with `ethtool -S <port>`
- sysupgrade, with or without keeping settings
- The stock firmware stays installed in the other slot and can be booted again

## What does not work

- **Hardware flow offloading (PPE).** Routing is done by the CPU. On a 100 Mbit/s line the router reaches the line speed; the limit on faster lines has not been measured.
- 2.4 GHz wider than 20 MHz
- WPS. The Mesh button does nothing.
- Firmware crash dumps of the 2.4 GHz radio (switched off)

## Not tested

- Routing throughput above 100 Mbit/s
- 5 GHz at 160 MHz, DFS channels
- Many clients on 2.4 GHz. The radio runs with a low-memory profile that lowers the client limit.
- Units with GigaDevice flash
- PPPoE and other WAN types than DHCP
- Installing from stock firmware older than 1.0.64 with this release (earlier builds were installed from 1.0.29)

## Known issues

- Once, right after a reboot, the WAN port received but did not send, so there was no internet. A second reboot fixed it. It has not happened again and the cause is unknown. If you see it, please report it before rebooting if you can (`dmesg`, `ethtool -S eth0`, `ethtool -S wan`).
- `failed to flush transmit queue, data pkts pending N` appears in the kernel log now and then when a client leaves. No effect has been seen.
- A kernel warning from `clk-rcg2.c` (with a call trace) appears twice during boot. No effect has been seen.

## 2.4 GHz firmware

The 2.4 GHz radio needs a Qualcomm firmware that may not be redistributed, so it is **not in the image**. Without it the router works normally, with 5 GHz and Ethernet only.

To install it, connect the router to the internet and run this once over SSH:

```
be6500-fetch-2g-fw --reboot
```

The tool downloads 9 MB of the official GL.iNet GL-BE9300 firmware (4.10.3), takes the Wi-Fi firmware out of it (WLAN.WBE.1.4-01734), checks every file against a known SHA-256 and installs it. Nothing is installed if a check fails. It takes a few seconds. After the reboot the 2.4 GHz radio appears in the wireless settings (switched off, like the 5 GHz one).

- `be6500-fetch-2g-fw --check` shows the state.
- A message at SSH login reminds you while the firmware is missing.

| Action | 2.4 GHz firmware |
|---|---|
| sysupgrade, keeping settings | kept |
| sysupgrade without keeping settings (`-n`) | removed, run the tool again |
| factory reset | removed, run the tool again |

## Ports, LED, buttons

- Ports as numbered on the case: 1, 2, 3 = LAN, **4 = WAN**. (The stock firmware detects the WAN port; OpenWrt uses a fixed one.)
- LED: orange while booting, in failsafe and during an upgrade; white when running.
- Reset button: a short press reboots, 5 seconds or longer resets to factory defaults.
- Default address 192.168.1.1, user `root`, no password. Wi-Fi is off until you turn it on.

## Installation

OpenWrt is written to the second system slot (`rootfs_1`). The first slot keeps the stock firmware. If OpenWrt does not start on its first boot, the router returns to the stock firmware by itself.

Tested from stock 1.0.64, the newest version in December 2026. That test was done with the build just before this release, made from the same source; the release image itself was checked with sysupgrade.

**From stock 1.0.64 you need a Windows PC**, because the SSH tool for that version runs on Windows only.

### 1. Get SSH access to the stock firmware

- **Stock 1.0.64:** [xiaomi-be6500-ssh-tool](https://github.com/junkim0215/xiaomi-be6500-ssh-tool) (Windows). It opens a temporary root SSH on **port 2222** with key login and writes the key `rn02_key` to your home folder. The SSH is gone after a reboot.
- **Stock 1.0.29, 1.0.42, 1.0.43:** [XMiR-Patcher](https://github.com/openwrt-xiaomi/xmir-patcher) (normal SSH on port 22; leave out the port and key options below).

The commands below are for Windows PowerShell after using the 1.0.64 tool.

```
ssh -p 2222 -i "$HOME\rn02_key" -o UserKnownHostsFile=NUL -o StrictHostKeyChecking=no -o PubkeyAcceptedAlgorithms=+ssh-rsa -o HostkeyAlgorithms=+ssh-rsa root@192.168.31.1
```

### 2. Check the slot

On the router:

```
nvram get flag_boot_rootfs
grep rootfs /proc/mtd
```

The first command must print `0`, and mtd20 must be `rootfs_1`.

If it prints `1` (common right after a stock update or a recovery), boot the other slot once and open SSH again:

```
nvram set flag_ota_reboot=1
nvram set flag_boot_success=1
nvram set flag_last_success=1
nvram set flag_try_sys1_failed=0
nvram set flag_try_sys2_failed=0
nvram commit
reboot
```

### 3. Copy the factory image

Run this **on the PC**, not in the router's SSH window. The stock firmware needs `scp -O`.

```
scp -O -P 2222 -i "$HOME\rn02_key" -o UserKnownHostsFile=NUL -o StrictHostKeyChecking=no -o PubkeyAcceptedAlgorithms=+ssh-rsa -o HostkeyAlgorithms=+ssh-rsa openwrt-xiaomi_be6500-squashfs-factory-r27-pre1.ubi root@192.168.31.1:/tmp/factory.ubi
```

### 4. Check and write it

On the router. The checksum must match `SHA256SUMS`; do not go on if it does not.

```
sha256sum /tmp/factory.ubi
ubiformat /dev/mtd20 -f /tmp/factory.ubi -s 2048 -O 2048 -y
```

### 5. Boot it once

```
nvram set flag_ota_reboot=1
nvram set flag_boot_success=1
nvram set flag_last_success=0
nvram set flag_try_sys1_failed=0
nvram set flag_try_sys2_failed=0
nvram commit
reboot
```

### 6. First steps in OpenWrt

OpenWrt comes up at 192.168.1.1. Connect the PC to port 1, 2 or 3. If the PC kept a 192.168.31.x address, renew it (`ipconfig /release`, `ipconfig /renew`).

```
ssh root@192.168.1.1
passwd
be6500-fetch-2g-fw --reboot
```

Then turn on Wi-Fi in LuCI (Network → Wireless).

Later updates: use the `sysupgrade` image, in LuCI or with `sysupgrade`. The factory image is only for the first installation.

## Going back to the stock firmware

From OpenWrt, boot the stock firmware that is still in the first slot:

```
fw_setenv flag_ota_reboot 1
fw_setenv flag_boot_success 0
fw_setenv flag_last_success 0
reboot
```

OpenWrt stays in the second slot until the stock firmware installs an update there. A stock update overwrites it.

## Recovery

If nothing boots, U-Boot has a recovery mode that takes a signed stock image over TFTP. It writes the stock firmware to both slots, so OpenWrt is removed.

1. Set the PC to 192.168.31.100/24 and connect it to a LAN port. Unplug the WAN cable and everything else.
2. Start the Xiaomi repair tool (MIWIFIRepairTool) with a stock image.
3. Hold the reset button, plug in the power and keep holding for at least 5 seconds. Let go as soon as the LED changes.
4. Wait. When the tool has finished, close it and leave the power alone. The stock firmware starts in its factory state; do its first setup over Wi-Fi.

## Building from source

Source: [junkim0215/openwrt](https://github.com/junkim0215/openwrt), branch `be6500`, tag `be6500-r27-pre1`. Each release carries `diffconfig`, `feeds.conf.default` and `feeds.buildinfo`.

The release number is the number of commits on top of the OpenWrt base (`r38677+27` → r27).

The build depends on work by others that is not merged into OpenWrt yet:

- openwrt/openwrt #23161, IPQ53xx subtarget (Til Kaiser)
- openwrt/openwrt #25902, QCA8386 switch driver (Luca C)
- IPQ5332 CMN PLL and WCSS remoteproc patches from the kernel mailing lists

## Licence

The documents in this repository are under the MIT licence. The firmware images are made of OpenWrt and Linux components under their own licences, mostly GPL-2.0. The Wi-Fi board data in the image comes from the stock firmware.

## Thanks

To the authors of the pull requests above and of XMiR-Patcher.
