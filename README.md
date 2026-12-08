# OpenWrt for Xiaomi BE6500 (RN02)

**English** | [한국어](README.ko.md)

> [!TIP]
> **Choosing a router for OpenWrt?** Pick one with official OpenWrt support instead. This port is for people who already own a BE6500.

An unofficial OpenWrt port for the Xiaomi BE6500 (model RN02, mainland China; Qualcomm IPQ5312, 512 MiB RAM, 128 MiB SPI-NAND, QCN6224 5 GHz Wi-Fi, QCA8386 4x 2.5GbE switch). It keeps the stock U-Boot and leaves the stock firmware in the first slot.

**This is a pre-release (test build).** It runs as the author's main router, but it has been tested on one unit and one internet line only. Reports are welcome in the issue tracker.

> [!WARNING]
> - This is unofficial firmware. Installing it may void your warranty, and if a flash goes wrong you may need a UART connection to recover. Use it at your own risk.
> - This is not an official OpenWrt image. It is built on two pull requests that are not merged yet (openwrt/openwrt #23161 and #25902). You cannot switch to an official OpenWrt image with sysupgrade.

## Status

| Feature | Status |
|---|---|
| 3 LAN ports, WAN (DHCP), 2.5 Gbit/s link | Working |
| Wi-Fi 5 GHz (QCN6224, 4x4) | Working (80 MHz tested) |
| Wi-Fi 2.4 GHz (IPQ5312, 2x2) | Working at 20 MHz, **after installing its firmware** (see below) |
| Recovery of the 2.4 GHz radio after a firmware crash | Working (back in about 10 s) |
| Software routing offload | Working, on by default |
| Hardware routing offload (PPE) | **Not supported** |
| Status LED (white, orange), reset button | Working |
| Mesh button, WPS | Not supported (the button does nothing) |
| Stock MAC addresses | Working |
| Switch port counters (`ethtool -S <port>`) | Working |
| LuCI, sysupgrade (keeping settings) | Working |
| Returning to the stock firmware in the other slot | Working |
| 5 GHz 160 MHz and DFS, IPv6, PPPoE, routing above 100 Mbit/s | **Untested** |
| Units with GigaDevice flash | **Untested** (the tested unit has ESMT F50D1G41LB) |

Tested on a single unit, installed from stock firmware 1.0.64 (the newest version in December 2026). The install test was done with the build just before this release, made from the same source; the release image itself was checked with sysupgrade.

### Throughput (software offload, 100 Mbit/s line)

| Test | Result |
|---|---|
| Internet speed test, Wi-Fi client, download | about 94 Mbit/s (line limit) |
| Internet speed test, Wi-Fi client, upload | about 94 Mbit/s (line limit) |
| Routing on faster lines | not measured |

Without hardware offload the CPU does the routing, so the router will be slower than the stock firmware on gigabit and faster lines.

## Downloads

Get the files from [Releases](../../releases).

| File | Use |
|---|---|
| `…-squashfs-factory-rNN.ubi` | first install, from the stock firmware over SSH |
| `…-squashfs-sysupgrade-rNN.bin` | upgrade from OpenWrt (keep settings) |
| `SHA256SUMS` | checksums of the two images |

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

## Installing (no UART, from the stock firmware over SSH)

OpenWrt is written to the second system slot (`rootfs_1`). The first slot keeps the stock firmware. If OpenWrt does not start on its first boot, the router returns to the stock firmware by itself.

1. Get root SSH access to the stock firmware.
   - **Stock 1.0.64:** [xiaomi-be6500-ssh-tool](https://github.com/junkim0215/xiaomi-be6500-ssh-tool). It runs on **Windows only**, opens a temporary root SSH on port 2222 with key login and writes the key `rn02_key` to your home folder. The SSH is gone after a reboot.
   - **Stock 1.0.29, 1.0.42, 1.0.43:** [XMiR-Patcher](https://github.com/openwrt-xiaomi/xmir-patcher) (normal SSH on port 22; leave out the port and key options below). Not tested with this release.

   The commands below are for Windows PowerShell after using the 1.0.64 tool.

   ```
   ssh -p 2222 -i "$HOME\rn02_key" -o UserKnownHostsFile=NUL -o StrictHostKeyChecking=no -o PubkeyAcceptedAlgorithms=+ssh-rsa -o HostkeyAlgorithms=+ssh-rsa root@192.168.31.1
   ```

2. On the router, check the slot. The first command must print `0`, and mtd20 must be `rootfs_1`.

   ```
   nvram get flag_boot_rootfs
   grep rootfs /proc/mtd
   ```

   - **If it prints `1`** (common right after a stock update or a recovery), the stock firmware is running from the second slot. Boot the other slot once, open SSH again and repeat this step:

   ```
   nvram set flag_ota_reboot=1
   nvram set flag_boot_success=1
   nvram set flag_last_success=1
   nvram set flag_try_sys1_failed=0
   nvram set flag_try_sys2_failed=0
   nvram commit
   reboot
   ```

3. Copy the factory image. Run this **on the PC**, not in the router's SSH window. The stock firmware needs `scp -O`.

   ```
   scp -O -P 2222 -i "$HOME\rn02_key" -o UserKnownHostsFile=NUL -o StrictHostKeyChecking=no -o PubkeyAcceptedAlgorithms=+ssh-rsa -o HostkeyAlgorithms=+ssh-rsa openwrt-xiaomi_be6500-squashfs-factory-r27-pre1.ubi root@192.168.31.1:/tmp/factory.ubi
   ```

4. On the router, check the file and write it. The checksum must match `SHA256SUMS`; do not go on if it does not.

   ```
   sha256sum /tmp/factory.ubi
   ubiformat /dev/mtd20 -f /tmp/factory.ubi -s 2048 -O 2048 -y
   ```

5. Boot it once.

   ```
   nvram set flag_ota_reboot=1
   nvram set flag_boot_success=1
   nvram set flag_last_success=0
   nvram set flag_try_sys1_failed=0
   nvram set flag_try_sys2_failed=0
   nvram commit
   reboot
   ```

6. OpenWrt comes up at `192.168.1.1` (user `root`, no password, Wi-Fi off). Connect the PC to port 1, 2 or 3; port 4 is the WAN port. If the PC kept a 192.168.31.x address, renew it. Then set a password and install the 2.4 GHz firmware:

   ```
   ssh root@192.168.1.1
   passwd
   be6500-fetch-2g-fw --reboot
   ```

## Upgrading

From inside OpenWrt, use LuCI → System → Backup / Flash Firmware and upload a `sysupgrade.bin` (keeping settings is fine). Do not use `-F` (force). The factory image is only for the first installation.

## Returning to stock (no UART)

Run the following in OpenWrt; U-Boot then boots the stock firmware that is still in the first slot. Back up your settings first.

```
fw_setenv flag_ota_reboot 1
fw_setenv flag_boot_success 0
fw_setenv flag_last_success 0
reboot
```

OpenWrt stays in the second slot until the stock firmware installs an update there. A stock update overwrites it.

## Recovering with the reset button (no UART)

If nothing boots, U-Boot has a recovery mode that takes a signed stock image over TFTP. It writes the stock firmware to both slots, so OpenWrt is removed.

1. Set the PC to a static IP `192.168.31.100/24` and connect it to a LAN port. Unplug the WAN cable and everything else.
2. Start the Xiaomi repair tool (MIWIFIRepairTool) with a stock image.
3. Hold the reset button, plug in the power and keep holding for at least 5 seconds. Let go as soon as the LED changes.
4. Wait. When the tool has finished, close it and leave the power alone. The stock firmware starts in its factory state; do its first setup over Wi-Fi.

## Hardware notes

- Ports as numbered on the case: 1, 2, 3 = LAN, **4 = WAN**. (The stock firmware detects the WAN port; OpenWrt uses a fixed one.)
- LED: orange while booting, in failsafe and during an upgrade; white when running.
- Reset button: a short press reboots, 5 seconds or longer resets to factory defaults.
- No USB port. Power: 12 V DC, 2 A.
- UART: 4 pads on the PCB, 115200 8N1, **1.8 V** logic (a 3.3 V adapter cannot be used). From the centre of the board: 1.8V, RX, GND, TX. Do not connect the 1.8V pad.

## Known limitations

- Once, right after a reboot, the WAN port received but did not send, so there was no internet. A second reboot fixed it. It has not happened again and the cause is unknown. If you see it, please report it before rebooting if you can (`dmesg`, `ethtool -S eth0`, `ethtool -S wan`).
- The 2.4 GHz radio runs with a low-memory profile, which lowers its client limit. Many clients on 2.4 GHz have not been tested.
- `failed to flush transmit queue, data pkts pending N` appears in the kernel log now and then when a client leaves. No effect has been seen.
- A kernel warning from `clk-rcg2.c` (with a call trace) appears twice during boot. No effect has been seen.
- Firmware crash dumps of the 2.4 GHz radio are switched off.
- Only the official `base`, `luci`, `packages`, `routing`, `telephony` and `video` package feeds work. Kernel modules that are not in the image cannot be installed with `apk add kmod-…`.

## Source and building

The source is in junkim0215/openwrt, branch `be6500`. Each release is built from a tag
(`be6500-rNN`); each release note lists its tag and commit. The release number is the
number of commits on top of the OpenWrt base (`r38677+27` → r27).

```
git clone https://github.com/junkim0215/openwrt.git && cd openwrt
git checkout be6500-rNN    # e.g. be6500-r27-pre1
./scripts/feeds update -a && ./scripts/feeds install -a
cp <diffconfig> .config && make defconfig && make -j$(nproc)
```

## Other devices

- [ipTIME BE5100M](https://github.com/junkim0215/iptime-be5100m-openwrt) (Airoha AN7563)
- [ipTIME BE3600plus](https://github.com/junkim0215/iptime-be3600plus-openwrt) (Airoha AN7563)
- [ipTIME BE5100plus](https://github.com/junkim0215/iptime-be5100plus-openwrt) (MediaTek MT7987, preview until official OpenWrt support)
- [ipTIME BE7200M / BE7208M](https://github.com/junkim0215/iptime-be7200m-openwrt) (MediaTek MT7988D)

## Credits

This port builds on the work of:

- **Til Kaiser**: the IPQ53xx subtarget, openwrt/openwrt#23161
- **Luca C**: the QCA8386 switch driver, openwrt/openwrt#25902
- **Luo Jie** (Qualcomm): the IPQ5332 CMN PLL series and the upstream PPE and QCA8084 drivers
- **JiaY-shi**: the WCSS UserPD boot arguments patch for the IPQ5332 2.4 GHz radio
- The authors of [XMiR-Patcher](https://github.com/openwrt-xiaomi/xmir-patcher)
- The OpenWrt project

This port was written with the help of Claude (Anthropic), and the changes were tested on real hardware.

The documents in this repository are under the MIT licence. The firmware images are made of OpenWrt and Linux components under their own licences, mostly GPL-2.0.

The image also contains binary firmware and board data for Wi-Fi. See the license information of the corresponding OpenWrt packages; the board data comes from the stock firmware.
