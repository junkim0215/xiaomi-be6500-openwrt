# OpenWrt for BE6500 (RN02)

[English](README.md) | **한국어**

> [!TIP]
> **OpenWrt용 공유기를 고르는 중이신가요?** 공식 OpenWrt 지원 기기를 고르세요. 이 포트는 이미 BE6500을 갖고 있는 분을 위한 것입니다.

샤오미 BE6500(모델 RN02, 중국 내수용. 퀄컴 IPQ5312, RAM 512 MiB, SPI-NAND 128 MiB, QCN6224 5 GHz Wi-Fi, QCA8386 2.5GbE 4포트 스위치)을 위한 비공식 OpenWrt 포트입니다. 순정 U-Boot를 그대로 쓰고, 순정 펌웨어를 첫 번째 슬롯에 남겨 둡니다.

**시험판(pre-release)입니다.** 제작자가 메인 공유기로 쓰고 있지만, 기기 한 대와 인터넷 회선 한 곳에서만 시험했습니다. 문제 보고는 이슈로 부탁합니다.

> [!WARNING]
> - 비공식 펌웨어입니다. 설치하면 보증을 받지 못할 수 있고, 플래싱이 잘못되면 복구에 UART 연결이 필요할 수 있습니다. 사용에 따른 책임은 본인에게 있습니다.
> - 공식 OpenWrt 이미지가 아닙니다. 아직 병합되지 않은 PR 두 개(openwrt/openwrt #23161, #25902) 위에서 만든 빌드라, sysupgrade로 공식 이미지로 넘어갈 수 없습니다.

## 지원 현황

| 기능 | 상태 |
|---|---|
| LAN 3포트, WAN (DHCP), 2.5 Gbit/s 링크 | 동작 |
| Wi-Fi 5 GHz (QCN6224, 4x4) | 동작 (80 MHz에서 시험) |
| Wi-Fi 2.4 GHz (IPQ5312, 2x2) | 20 MHz로 동작. **펌웨어를 설치한 뒤** (아래 참고) |
| 2.4 GHz 펌웨어 크래시 뒤 라디오 복구 | 동작 (약 10초 뒤 복귀) |
| 소프트웨어 라우팅 오프로드 | 동작, 기본 꺼짐 |
| 하드웨어 라우팅 오프로드 (PPE) | 유선 IPv4 NAT에서 동작, **기본 꺼짐** (아래 참고) |
| 태그 WAN (`wan.N`) | 동작, 태그 WAN 하나까지 하드웨어 오프로드 (아래 참고) |
| 브리지 VLAN 필터링 (포트별 VLAN) | r123부터 동작 (아래 참고) |
| WireGuard | r123부터 포함 |
| 패킷 스티어링 | 기본 켜짐 (모든 코어) |
| 상태 LED (흰색, 주황색), reset 버튼 | 동작 |
| Mesh 버튼, WPS | 미지원 (버튼을 눌러도 동작 없음) |
| 순정 MAC 주소 | 동작 |
| 스위치 포트 카운터 (`ethtool -S <포트>`) | 동작 |
| LuCI, sysupgrade (설정 유지) | 동작 |
| 다른 슬롯의 순정 펌웨어로 돌아가기 | 동작 |
| 5 GHz 160 MHz와 DFS | 채널 116에서 동작(사용자 보고). 레이더 감지 시 동작은 미시험 |
| IPv6, PPPoE | **미시험** |
| GigaDevice 플래시가 들어간 기기 | r120에서 동작(사용자 보고). r123은 해당 기기에서 아직 미확인. r102-pre1까지는 부팅되지 않습니다 |

사용자 보고라고 적은 것 외에는 제작자의 기기(ESMT 플래시)에서 시험했습니다. 순정 펌웨어 1.0.64(2026년 12월 기준 최신)에서 설치하는 과정은 r27 빌드로 시험했고, 순정 1.0.29에서 r120을 설치한 사용자 보고가 있습니다. r123 이미지 자체는 sysupgrade로 확인했습니다.

### 처리량

유선 IPv4 NAT, iperf3. 클라이언트는 LAN 포트, 서버는 WAN 쪽에 두었고 둘 다 2.5 Gbit/s 링크입니다. 따로 적지 않은 값은 r123에서 측정했습니다.

| 시험 | 하드웨어 오프로드 | 소프트웨어, 연결 4개 | 소프트웨어, 연결 1개 |
|---|---|---|---|
| 업로드 (LAN → WAN) | 약 2.3 Gbit/s, CPU 1 % 미만 | 약 2.2 Gbit/s | 약 1.4 Gbit/s |
| 다운로드 (WAN → LAN) | 약 2.3 Gbit/s, CPU 1 % 미만 | 약 2.3 Gbit/s | 0.8~1.25 Gbit/s |
| 업로드, 태그 WAN (`wan.10`) | 약 2.3 Gbit/s | 측정하지 않음 | 측정하지 않음 |
| 다운로드, 태그 WAN (`wan.10`) | 약 2.0 Gbit/s (r120) | 측정하지 않음 | 측정하지 않음 |
| WAN 쪽에서 들어오는 포트 포워딩 | 약 2.3 Gbit/s | 측정하지 않음 | 측정하지 않음 |

소프트웨어 경로에서는 연결 하나를 CPU 코어 하나가 처리하므로, 연결 하나의 속도는 잴 때마다 달라집니다.

Wi-Fi 기기의 트래픽은 항상 CPU가 라우팅합니다. 5 GHz 80 MHz에서 2x2 기기로 측정한 속도는 다운로드 약 870 Mbit/s, 업로드 약 1.0 Gbit/s입니다.

## 하드웨어 플로 오프로딩

유선 IPv4 NAT 트래픽(TCP와 UDP, 양방향, 포트 포워딩 포함)을 CPU 대신 SoC의 패킷 엔진(PPE)이 전달할 수 있습니다.

- **기본은 꺼짐**입니다. 켜려면 LuCI → 네트워크 → 방화벽에서 *소프트웨어 플로 오프로딩*을 체크하고, 이어서 *하드웨어 플로 오프로딩*을 체크한 뒤 저장합니다. 재부팅은 필요 없습니다. 끌 때도 같은 곳에서 끕니다.
- Wi-Fi 트래픽과 IPv6는 가속되지 않습니다. 이전처럼 소프트웨어 경로로 처리됩니다.
- 태그 WAN(`wan.N`, WAN 포트에 VLAN 태그가 필요한 통신사용)은 양방향 모두 가속됩니다. 가속되는 것은 하나뿐입니다. 기본 경로가 걸린 것, 없으면 VLAN 번호가 가장 낮은 것입니다. 나머지 `wan.N`은 소프트웨어 경로로 처리됩니다.
- 가속되지 않고 소프트웨어 경로로 가는 것: PPPoE, 자기 MAC 주소를 따로 가진 `wan.N`(다운로드 방향만), VLAN 태그를 붙여 보내는 LAN 기기.
- 브리지 VLAN 필터링을 켜면 가속되는 범위가 줄어듭니다(다음 절 참고).
- SQM과 함께 쓰지 마세요. 가속된 트래픽은 CPU를 지나지 않아 속도 제어가 걸리지 않습니다.
- SSH에서 `be6500-offload-status`를 실행하면 현재 상태를 볼 수 있습니다.
- 보호 장치: 하드웨어 오프로딩을 켠 부팅이 3분을 넘기지 못하면, 다음 부팅은 모든 트래픽을 소프트웨어로 처리합니다. 그다음 부팅에서 다시 켜집니다.

오프로드 엔진은 Kamil Bienkiewicz의 GL-BE9300 포트에서 가져와 이 기기에 맞게 고친 것입니다(감사 참고).

## LAN 포트의 VLAN

r123부터 `br-lan`의 VLAN 필터링을 지원합니다. 태그 없는 포트와 태그 포트, 포트마다 다른 VLAN, VLAN별 DHCP, Wi-Fi를 VLAN에 넣기가 됩니다. LuCI(네트워크 → 인터페이스 → 장치 → `br-lan` → 브리지 VLAN 필터링)나 SSH에서 설정합니다.

예: 1, 2번 포트는 집 네트워크로 두고, 3번 포트는 인터넷만 되고 집 네트워크에는 닿지 않는 게스트 네트워크(VLAN 10)로 만듭니다. PC는 1번이나 2번 포트에 꽂아 두세요.

```
uci set network.vlan_home=bridge-vlan
uci set network.vlan_home.device='br-lan'
uci set network.vlan_home.vlan='1'
uci add_list network.vlan_home.ports='lan1:u*'
uci add_list network.vlan_home.ports='lan2:u*'
uci set network.lan.device='br-lan.1'

uci set network.vlan_guest=bridge-vlan
uci set network.vlan_guest.device='br-lan'
uci set network.vlan_guest.vlan='10'
uci add_list network.vlan_guest.ports='lan3:u*'
uci set network.guest=interface
uci set network.guest.proto='static'
uci set network.guest.device='br-lan.10'
uci set network.guest.ipaddr='192.168.10.1'
uci set network.guest.netmask='255.255.255.0'

uci set dhcp.guest=dhcp
uci set dhcp.guest.interface='guest'
uci set dhcp.guest.dhcpv4='server'
uci set dhcp.guest.start='100'
uci set dhcp.guest.limit='100'
uci set dhcp.guest.leasetime='12h'

uci set firewall.guest=zone
uci set firewall.guest.name='guest'
uci set firewall.guest.network='guest'
uci set firewall.guest.input='ACCEPT'
uci set firewall.guest.output='ACCEPT'
uci set firewall.guest.forward='REJECT'
uci set firewall.guest_wan=forwarding
uci set firewall.guest_wan.src='guest'
uci set firewall.guest_wan.dest='wan'

uci commit
reboot
```

- 주소는 `br-lan` 자체가 아니라 VLAN 장치(`br-lan.1`, `br-lan.10`)에 두세요. VLAN 필터링을 켜면 `br-lan` 자체에 둔 주소에는 LAN 포트에서 접속할 수 없습니다.
- `dhcpv4='server'` 줄이 꼭 필요합니다. 없으면 그 VLAN에서 주소를 나눠 주지 않습니다.
- `input='ACCEPT'`이면 게스트가 공유기 관리 화면을 열 수 있습니다. 막으려면 `REJECT`로 바꾸고 DHCP와 DNS를 허용하는 규칙을 추가하세요.
- VLAN 번호 3072 이상은 쓸 수 없습니다.

VLAN 필터링을 켰을 때의 처리 경로입니다.

| 트래픽 | 경로 |
|---|---|
| 태그 없는 포트의 업로드 | 하드웨어(켰을 때), 약 2.3 Gbit/s |
| 다운로드 | CPU. 연결 4개 약 2.0 Gbit/s, 1개 0.8~1.25 Gbit/s |
| VLAN 사이 | CPU. 연결 4개 1.5~2.1 Gbit/s |
| 태그 포트 | CPU |

**실험 기능, 기본 꺼짐:** 태그 없는 포트로 가는 다운로드도 하드웨어로 보낼 수 있습니다(약 2.3 Gbit/s). 다음 재부팅까지 켜 보려면:

```
echo 1 > /sys/module/qcom_ppe/parameters/bridge_vlan_untagged
```

- 계속 쓰려면 같은 줄을 `/etc/rc.local`의 `exit 0` 위에 넣습니다.
- 그 포트의 PVID가 해당 VLAN일 때만 가속됩니다.
- 하드웨어로 가는 흐름은 브리지 방화벽 규칙(`nft` bridge family, `br_netfilter`)을 거치지 않습니다. 이 규칙이나 브리지의 STP, VLAN별 포트 상태를 쓴다면 켜지 마세요.

## 다운로드

파일은 [Releases](../../releases)에서 받습니다.

| 파일 | 용도 |
|---|---|
| `…-squashfs-factory-rNN.ubi` | 첫 설치용. 순정 펌웨어에서 SSH로 기록 |
| `…-squashfs-sysupgrade-rNN.bin` | OpenWrt에서 업그레이드 (설정 유지) |
| `SHA256SUMS` | 두 이미지의 체크섬 |

## 2.4 GHz 펌웨어

2.4 GHz 라디오에는 재배포할 수 없는 퀄컴 펌웨어가 필요해서 **이미지에 넣지 않았습니다.** 펌웨어가 없어도 공유기는 5 GHz와 유선으로 정상 동작합니다.

설치하려면 공유기를 인터넷에 연결하고 SSH에서 한 번만 실행합니다.

```
be6500-fetch-2g-fw --reboot
```

이 도구는 GL.iNet GL-BE9300 공식 펌웨어(4.10.3)에서 9 MB를 받아 Wi-Fi 펌웨어(WLAN.WBE.1.4-01734)를 꺼내고, 파일마다 SHA-256을 대조한 뒤 설치합니다. 하나라도 맞지 않으면 아무것도 설치하지 않습니다. 몇 초면 끝납니다. 재부팅하면 2.4 GHz 라디오가 무선 설정에 나타납니다(5 GHz처럼 꺼진 상태).

- `be6500-fetch-2g-fw --check`로 상태를 볼 수 있습니다.
- 펌웨어가 없는 동안에는 SSH 로그인 때 안내가 표시됩니다.

| 동작 | 2.4 GHz 펌웨어 |
|---|---|
| sysupgrade, 설정 유지 | 유지됨 |
| sysupgrade, 설정 초기화(`-n`) | 지워짐. 도구를 다시 실행 |
| 공장 초기화 | 지워짐. 도구를 다시 실행 |

## 설치 (UART 없이, 순정 펌웨어에서 SSH로)

OpenWrt는 두 번째 시스템 슬롯(`rootfs_1`)에 기록됩니다. 첫 번째 슬롯에는 순정 펌웨어가 그대로 남습니다. OpenWrt가 첫 부팅에 실패하면 공유기가 스스로 순정으로 돌아갑니다.

1. 순정 펌웨어에 root SSH를 엽니다.
   - **순정 1.0.64:** [xiaomi-be6500-ssh-tool](https://github.com/junkim0215/xiaomi-be6500-ssh-tool). **Windows 전용**이며, 키 인증 방식의 임시 root SSH를 포트 2222에 열고 키 파일 `rn02_key`를 홈 폴더에 만들어 줍니다. 재부팅하면 SSH는 사라집니다.
   - **순정 1.0.29, 1.0.42, 1.0.43:** [XMiR-Patcher](https://github.com/openwrt-xiaomi/xmir-patcher) (포트 22의 일반 SSH. 아래 명령에서 포트와 키 옵션은 빼면 됩니다). 1.0.29에서 이 방법으로 r120-pre1을 설치한 사용자 보고가 있습니다.

   아래 명령은 1.0.64 도구를 쓴 뒤 Windows PowerShell에서 입력하는 기준입니다.

   ```
   ssh -p 2222 -i "$HOME\rn02_key" -o UserKnownHostsFile=NUL -o StrictHostKeyChecking=no -o PubkeyAcceptedAlgorithms=+ssh-rsa -o HostkeyAlgorithms=+ssh-rsa root@192.168.31.1
   ```

2. 공유기에서 슬롯을 확인합니다. 첫 명령은 `0`이 나와야 하고, mtd20이 `rootfs_1`이어야 합니다.

   ```
   nvram get flag_boot_rootfs
   grep rootfs /proc/mtd
   ```

   - **`1`이 나오면**(순정 업데이트나 복구 직후에 흔함) 순정이 두 번째 슬롯에서 돌고 있는 것입니다. 다른 슬롯으로 한 번 부팅하고 SSH를 다시 연 뒤 이 단계를 반복합니다.

   ```
   nvram set flag_ota_reboot=1
   nvram set flag_boot_success=1
   nvram set flag_last_success=1
   nvram set flag_try_sys1_failed=0
   nvram set flag_try_sys2_failed=0
   nvram commit
   reboot
   ```

3. factory 이미지를 복사합니다. 공유기의 SSH 창이 아니라 **PC에서** 실행합니다. 순정 펌웨어에는 `scp -O`가 필요합니다.

   ```
   scp -O -P 2222 -i "$HOME\rn02_key" -o UserKnownHostsFile=NUL -o StrictHostKeyChecking=no -o PubkeyAcceptedAlgorithms=+ssh-rsa -o HostkeyAlgorithms=+ssh-rsa openwrt-xiaomi_be6500-squashfs-factory-r123-pre1.ubi root@192.168.31.1:/tmp/factory.ubi
   ```

4. 공유기에서 파일을 확인하고 기록합니다. 체크섬이 `SHA256SUMS`와 같아야 하며, 다르면 진행하지 않습니다.

   ```
   sha256sum /tmp/factory.ubi
   ubiformat /dev/mtd20 -f /tmp/factory.ubi -s 2048 -O 2048 -y
   ```

5. 한 번 부팅합니다.

   ```
   nvram set flag_ota_reboot=1
   nvram set flag_boot_success=1
   nvram set flag_last_success=0
   nvram set flag_try_sys1_failed=0
   nvram set flag_try_sys2_failed=0
   nvram commit
   reboot
   ```

6. OpenWrt는 `192.168.1.1`에서 뜹니다(사용자 `root`, 비밀번호 없음, Wi-Fi 꺼짐). PC는 1, 2, 3번 포트 중 하나에 연결합니다. 4번은 WAN 포트입니다. PC가 192.168.31.x 주소를 그대로 갖고 있으면 새로 받습니다. 그다음 비밀번호를 정하고 2.4 GHz 펌웨어를 설치합니다.

   ```
   ssh root@192.168.1.1
   passwd
   be6500-fetch-2g-fw --reboot
   ```

## 업그레이드

OpenWrt 안에서 LuCI → 시스템 → 백업 / 펌웨어 플래시에 `sysupgrade.bin`을 올립니다(설정 유지 가능). `-F`(강제)는 쓰지 않습니다. factory 이미지는 첫 설치에만 씁니다.

## 순정으로 돌아가기 (UART 없이)

OpenWrt에서 아래를 실행하면, U-Boot가 첫 번째 슬롯에 남아 있는 순정 펌웨어를 부팅합니다. 먼저 설정을 백업해 두세요.

```
fw_setenv flag_ota_reboot 1
fw_setenv flag_boot_success 0
fw_setenv flag_last_success 0
reboot
```

OpenWrt는 순정이 업데이트를 설치하기 전까지 두 번째 슬롯에 남아 있습니다. 순정 업데이트는 그 자리를 덮어씁니다.

## reset 버튼으로 복구 (UART 없이)

아무것도 부팅되지 않을 때, U-Boot의 복구 모드가 서명된 순정 이미지를 TFTP로 받아 설치합니다. 두 슬롯 모두에 순정을 쓰므로 OpenWrt는 지워집니다.

1. PC를 고정 IP `192.168.31.100/24`로 설정하고 LAN 포트에 연결합니다. WAN 케이블과 다른 기기는 모두 뽑습니다.
2. 샤오미 복구 도구(MIWIFIRepairTool)를 순정 이미지와 함께 실행합니다.
3. Reset 버튼을 누른 채 전원을 꽂고 5초 이상 계속 누릅니다. LED가 바뀌면 바로 손을 뗍니다.
4. 기다립니다. 도구가 끝나면 닫고, 전원은 건드리지 않습니다. 순정이 공장 상태로 시작하며, 초기 설정은 Wi-Fi로 합니다.

## 하드웨어 참고

- 케이스에 적힌 번호 기준으로 1, 2, 3번이 LAN, **4번이 WAN**입니다. (순정은 WAN 포트를 자동으로 찾지만 OpenWrt는 고정입니다.)
- LED: 부팅 중, failsafe, 업그레이드 중에는 주황색, 동작 중에는 흰색
- Reset 버튼: 짧게 누르면 재부팅, 5초 이상 누르면 공장 초기화
- USB 포트 없음. 전원 12 V DC, 2 A
- UART: 기판의 패드 4개, 115200 8N1, 신호 전압 **1.8 V** (3.3 V 어댑터는 쓸 수 없음). 기판 중앙에서부터 1.8V, RX, GND, TX. 1.8V 패드는 연결하지 않습니다.

## 알려진 제한

- 브리지 VLAN 필터링을 켜면 하드웨어 오프로딩을 켰더라도 다운로드와 태그 트래픽은 기본적으로 CPU가 처리합니다("LAN 포트의 VLAN" 참고).
- r102부터 스위치가 802.1Q 기반 DSA 태그(`tag_8021q`)를 쓰고, r120부터는 태그 WAN 프레임이 지나가도록 QinQ 모드로 동작합니다. 포트 이름은 그대로입니다. VLAN 번호 3072 이상은 내부에서 씁니다.
- PPPoE와 IPv6는 태그 WAN 유무와 관계없이 시험하지 못했습니다. 소프트웨어 경로로 동작할 것으로 봅니다.
- 하드웨어 오프로딩을 켠 채 돌려 본 시간은 며칠이 아니라 몇 시간입니다.
- 2.5 Gbit/s에서 스트림 4개로 업로드할 때 하드웨어 오프로딩 상태에서 TCP 재전송이 보였습니다. 원인은 아직 살펴보지 않았습니다.
- r27까지는 부팅 뒤 유선 포트가 수신만 하고 송신하지 않는 일이 가끔 있었고, 주로 설치 직후 첫 부팅에서 나왔습니다. 원인(SoC의 PCS 어댑터가 포트 클록 설정보다 먼저 리셋됨)을 찾아 r102에서 고쳤습니다. 스위치 드라이버가 링크가 올라온 5초 뒤에 한 번 검사해, 오류가 보이면 어댑터를 리셋합니다. 그래도 유선 포트가 송신하지 않으면, 가능하면 재부팅하기 전에 `dmesg`, `ethtool -S eth0`, `ethtool -S wan` 출력을 보고해 주세요.
- 2.4 GHz 라디오는 저메모리 프로파일로 동작해 접속 한도가 낮아져 있습니다. 2.4 GHz에 많은 기기가 붙는 경우는 시험하지 않았습니다.
- 기기가 접속을 끊을 때 커널 로그에 `failed to flush transmit queue, data pkts pending N`이 가끔 찍힙니다. 영향은 확인되지 않았습니다.
- 부팅 중 `clk-rcg2.c` 커널 경고(call trace 포함)가 두 번 나옵니다. 영향은 확인되지 않았습니다.
- 2.4 GHz 라디오의 펌웨어 크래시 덤프는 꺼 두었습니다.
- 공식 `base`, `luci`, `packages`, `routing`, `telephony`, `video` 패키지 피드만 쓸 수 있습니다. 이미지에 없는 커널 모듈은 `apk add kmod-…`로 설치할 수 없습니다. WireGuard와 `kmod-tun`(OpenVPN, Tailscale에 필요)은 이미지에 들어 있습니다. OpenVPN과 Tailscale 자체는 들어 있지 않으며, Tailscale은 남는 공간(약 18 MB)에 들어가지 않을 수 있습니다.

## 소스와 빌드

소스는 junkim0215/openwrt에 있습니다. r27까지는 `be6500` 브랜치, r102와 r120은 `be6500-hwoffload` 브랜치, r123은 더 새로운 OpenWrt 베이스로 옮긴 `be6500-r123` 브랜치입니다. 릴리스마다 태그(`be6500-rNN-pre1`)에서 빌드하며, 릴리스 노트에 태그와 커밋이 적혀 있습니다. 릴리스 번호는 OpenWrt 베이스 위에 쌓인 커밋 수입니다(`r39719+123` → r123).

```
git clone https://github.com/junkim0215/openwrt.git && cd openwrt
git checkout be6500-rNN-pre1    # 예: be6500-r123-pre1
./scripts/feeds update -a && ./scripts/feeds install -a
cp <diffconfig> .config && make defconfig && make -j$(nproc)
```

## 다른 기기

- [ipTIME BE5100M](https://github.com/junkim0215/iptime-be5100m-openwrt) (Airoha AN7563)
- [ipTIME BE3600plus](https://github.com/junkim0215/iptime-be3600plus-openwrt) (Airoha AN7563)
- [ipTIME BE5100plus](https://github.com/junkim0215/iptime-be5100plus-openwrt) (MediaTek MT7987, 공식 OpenWrt 지원 전까지의 미리보기)
- [ipTIME BE7200M / BE7208M](https://github.com/junkim0215/iptime-be7200m-openwrt) (MediaTek MT7988D)

## 감사

이 포트는 다음 분들의 작업 위에 만들어졌습니다.

- **Til Kaiser**: IPQ53xx 서브타깃, openwrt/openwrt#23161
- **Luca C**: QCA8386 스위치 드라이버, openwrt/openwrt#25902
- **Luo Jie** (Qualcomm): IPQ5332 CMN PLL 시리즈와 업스트림 PPE, QCA8084 드라이버
- **Kamil Bienkiewicz**: PPE 플로 오프로드 엔진, [perceival/openwrt-flint3](https://github.com/perceival/openwrt-flint3)
- **JiaY-shi**: IPQ5332 2.4 GHz 라디오용 WCSS UserPD 부트 인자 패치
- [XMiR-Patcher](https://github.com/openwrt-xiaomi/xmir-patcher)의 작성자들
- OpenWrt 프로젝트

이 포트는 Claude(Anthropic)의 도움을 받아 작성했으며, 변경 사항은 실제 기기에서 시험했습니다.

이 저장소의 문서는 MIT 라이선스입니다. 펌웨어 이미지는 OpenWrt와 리눅스의 구성 요소로 이루어져 있으며 각자의 라이선스(대부분 GPL-2.0)를 따릅니다.

이미지에는 Wi-Fi용 바이너리 펌웨어와 보드 데이터도 들어 있습니다. 해당 OpenWrt 패키지의 라이선스 정보를 참고하세요. 보드 데이터는 순정 펌웨어에서 가져온 것입니다.
