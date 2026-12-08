# 샤오미 BE6500 (RN02) OpenWrt

샤오미 BE6500(모델 RN02, 퀄컴 IPQ5312, 중국 내수용)을 위한 비공식 OpenWrt 빌드입니다.

**상태: 시험판(pre-release).** 제작자가 메인 공유기로 쓰고 있지만, 기기 한 대와 인터넷 회선 한 곳에서만 시험했습니다. 설치하기 전에 "알려진 문제"와 "시험하지 않은 것"을 읽어 주세요. 문제 보고는 이슈로 부탁합니다.

공식 OpenWrt 이미지가 아닙니다. 아직 병합되지 않은 PR 두 개(openwrt/openwrt #23161, #25902) 위에서 만든 빌드라, sysupgrade로 공식 이미지로 넘어갈 수 없습니다.

[English README](README.md)

## 하드웨어

| | |
|---|---|
| SoC | 퀄컴 IPQ5312, Cortex-A53 4코어 1.1 GHz |
| RAM | 512 MiB DDR3L |
| 플래시 | 128 MiB SPI-NAND (시험한 기기는 ESMT F50D1G41LB. GigaDevice 플래시가 들어간 기기도 있다고 하나 시험하지 못함) |
| 2.4 GHz | IPQ5312 내장, 2x2, 802.11b/g/n/ax/be |
| 5 GHz | QCN6224 (PCIe), 4x4, 802.11a/n/ac/ax/be |
| 이더넷 | QCA8386 스위치, 2.5GbE 4포트 |
| 버튼 | Reset, Mesh |
| LED | 상태 LED 1개 (흰색, 주황색) |
| USB | 없음 |
| 전원 | 12 V DC, 2 A |
| UART | 기판의 패드 4개, 115200 8N1, 신호 전압 **1.8 V**. 기판 중앙에서부터 1.8V, RX, GND, TX. 1.8V 패드는 연결하지 않습니다. |

## 되는 것

- 이더넷: WAN과 LAN 3포트, 2.5 Gbit/s, 소프트웨어 플로 오프로딩
- 5 GHz AP (80 MHz에서 시험)
- 2.4 GHz AP, 20 MHz. **펌웨어를 설치한 뒤** 동작합니다(아래 참고)
- 2.4 GHz 펌웨어가 죽으면 자동 복구 (약 10초 뒤 라디오가 돌아옴)
- 상태 LED, reset 버튼
- `ethtool -S <포트>`로 스위치 포트 카운터 보기
- sysupgrade (설정 유지, 초기화 모두)
- 순정 펌웨어가 다른 슬롯에 그대로 남아 있어 다시 부팅할 수 있음

## 안 되는 것

- **하드웨어 플로 오프로딩(PPE).** 라우팅을 CPU가 처리합니다. 100 Mbit/s 회선에서는 회선 속도가 그대로 나오며, 더 빠른 회선에서의 한계는 측정하지 못했습니다.
- 2.4 GHz에서 20 MHz보다 넓은 채널 폭
- WPS. Mesh 버튼은 눌러도 아무 동작이 없습니다.
- 2.4 GHz 라디오의 펌웨어 크래시 덤프 (꺼 둠)

## 시험하지 않은 것

- 100 Mbit/s를 넘는 라우팅 처리량
- 5 GHz 160 MHz, DFS 채널
- 2.4 GHz에 많은 기기가 붙는 경우. 저메모리 프로파일로 동작해 접속 한도가 낮아져 있습니다.
- GigaDevice 플래시가 들어간 기기
- PPPoE 등 DHCP 이외의 WAN 방식
- 이 릴리스를 1.0.64보다 오래된 순정에서 설치하는 것 (이전 빌드는 1.0.29에서 설치해 봄)

## 알려진 문제

- 재부팅 직후 WAN 포트가 수신만 하고 송신하지 않아 인터넷이 안 된 일이 한 번 있었습니다. 다시 재부팅하니 해결됐고, 그 뒤로는 나오지 않았으며 원인은 모릅니다. 겪으시면 가능하면 재부팅하기 전에 `dmesg`, `ethtool -S eth0`, `ethtool -S wan` 출력을 보고해 주세요.
- 기기가 접속을 끊을 때 커널 로그에 `failed to flush transmit queue, data pkts pending N`이 가끔 찍힙니다. 영향은 확인되지 않았습니다.
- 부팅 중 `clk-rcg2.c` 커널 경고(call trace 포함)가 두 번 나옵니다. 영향은 확인되지 않았습니다.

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

## 포트, LED, 버튼

- 케이스에 적힌 번호 기준으로 1, 2, 3번이 LAN, **4번이 WAN**입니다. (순정은 WAN 포트를 자동으로 찾지만 OpenWrt는 고정입니다.)
- LED: 부팅 중, failsafe, 업그레이드 중에는 주황색, 동작 중에는 흰색
- Reset 버튼: 짧게 누르면 재부팅, 5초 이상 누르면 공장 초기화
- 기본 주소 192.168.1.1, 사용자 `root`, 비밀번호 없음. Wi-Fi는 직접 켜기 전까지 꺼져 있습니다.

## 설치

OpenWrt는 두 번째 시스템 슬롯(`rootfs_1`)에 기록됩니다. 첫 번째 슬롯에는 순정 펌웨어가 그대로 남습니다. OpenWrt가 첫 부팅에 실패하면 공유기가 스스로 순정으로 돌아갑니다.

순정 1.0.64(2026년 12월 기준 최신)에서 설치를 시험했습니다. 그 시험은 이 릴리스 바로 전의, 같은 소스로 만든 빌드로 했고, 릴리스 이미지 자체는 sysupgrade로 확인했습니다.

**순정 1.0.64에서 설치하려면 Windows PC가 필요합니다.** 그 버전용 SSH 도구가 Windows 전용이기 때문입니다.

### 1. 순정 펌웨어에 SSH 열기

- **순정 1.0.64:** [xiaomi-be6500-ssh-tool](https://github.com/junkim0215/xiaomi-be6500-ssh-tool) (Windows). 키 인증 방식의 임시 root SSH를 **포트 2222**에 열고, 키 파일 `rn02_key`를 홈 폴더에 만들어 줍니다. 재부팅하면 SSH는 사라집니다.
- **순정 1.0.29, 1.0.42, 1.0.43:** [XMiR-Patcher](https://github.com/openwrt-xiaomi/xmir-patcher) (포트 22의 일반 SSH. 아래 명령에서 포트와 키 옵션은 빼면 됩니다.)

아래 명령은 1.0.64 도구를 쓴 뒤 Windows PowerShell에서 입력하는 기준입니다.

```
ssh -p 2222 -i "$HOME\rn02_key" -o UserKnownHostsFile=NUL -o StrictHostKeyChecking=no -o PubkeyAcceptedAlgorithms=+ssh-rsa -o HostkeyAlgorithms=+ssh-rsa root@192.168.31.1
```

### 2. 슬롯 확인

공유기에서:

```
nvram get flag_boot_rootfs
grep rootfs /proc/mtd
```

첫 명령은 `0`이 나와야 하고, mtd20이 `rootfs_1`이어야 합니다.

`1`이 나오면(순정 업데이트나 복구 직후에 흔함) 다른 슬롯으로 한 번 부팅한 뒤 SSH를 다시 엽니다.

```
nvram set flag_ota_reboot=1
nvram set flag_boot_success=1
nvram set flag_last_success=1
nvram set flag_try_sys1_failed=0
nvram set flag_try_sys2_failed=0
nvram commit
reboot
```

### 3. factory 이미지 복사

공유기의 SSH 창이 아니라 **PC에서** 실행합니다. 순정 펌웨어에는 `scp -O`가 필요합니다.

```
scp -O -P 2222 -i "$HOME\rn02_key" -o UserKnownHostsFile=NUL -o StrictHostKeyChecking=no -o PubkeyAcceptedAlgorithms=+ssh-rsa -o HostkeyAlgorithms=+ssh-rsa openwrt-xiaomi_be6500-squashfs-factory-r27-pre1.ubi root@192.168.31.1:/tmp/factory.ubi
```

### 4. 확인하고 기록

공유기에서. 체크섬이 `SHA256SUMS`와 같아야 하며, 다르면 진행하지 않습니다.

```
sha256sum /tmp/factory.ubi
ubiformat /dev/mtd20 -f /tmp/factory.ubi -s 2048 -O 2048 -y
```

### 5. 한 번 부팅

```
nvram set flag_ota_reboot=1
nvram set flag_boot_success=1
nvram set flag_last_success=0
nvram set flag_try_sys1_failed=0
nvram set flag_try_sys2_failed=0
nvram commit
reboot
```

### 6. OpenWrt에서 처음 할 일

OpenWrt는 192.168.1.1에서 뜹니다. PC는 1, 2, 3번 포트 중 하나에 연결합니다. PC가 192.168.31.x 주소를 그대로 갖고 있으면 새로 받습니다(`ipconfig /release`, `ipconfig /renew`).

```
ssh root@192.168.1.1
passwd
be6500-fetch-2g-fw --reboot
```

그다음 LuCI(네트워크 → 무선)에서 Wi-Fi를 켭니다.

이후의 업데이트는 `sysupgrade` 이미지를 LuCI나 `sysupgrade` 명령으로 올립니다. factory 이미지는 첫 설치에만 씁니다.

## 순정 펌웨어로 돌아가기

OpenWrt에서, 첫 번째 슬롯에 남아 있는 순정을 부팅합니다.

```
fw_setenv flag_ota_reboot 1
fw_setenv flag_boot_success 0
fw_setenv flag_last_success 0
reboot
```

OpenWrt는 순정이 업데이트를 설치하기 전까지 두 번째 슬롯에 남아 있습니다. 순정 업데이트는 그 자리를 덮어씁니다.

## 복구

아무것도 부팅되지 않을 때, U-Boot의 복구 모드가 서명된 순정 이미지를 TFTP로 받아 설치합니다. 두 슬롯 모두에 순정을 쓰므로 OpenWrt는 지워집니다.

1. PC를 192.168.31.100/24로 설정하고 LAN 포트에 연결합니다. WAN 케이블과 다른 기기는 모두 뽑습니다.
2. 샤오미 복구 도구(MIWIFIRepairTool)를 순정 이미지와 함께 실행합니다.
3. Reset 버튼을 누른 채 전원을 꽂고 5초 이상 계속 누릅니다. LED가 바뀌면 바로 손을 뗍니다.
4. 기다립니다. 도구가 끝나면 닫고, 전원은 건드리지 않습니다. 순정이 공장 상태로 시작하며, 초기 설정은 Wi-Fi로 합니다.

## 소스에서 빌드

소스: [junkim0215/openwrt](https://github.com/junkim0215/openwrt), 브랜치 `be6500`, 태그 `be6500-r27-pre1`. 릴리스마다 `diffconfig`, `feeds.conf.default`, `feeds.buildinfo`가 첨부돼 있습니다.

릴리스 번호는 OpenWrt 베이스 위에 쌓인 커밋 수입니다(`r38677+27` → r27).

이 빌드는 아직 OpenWrt에 병합되지 않은 다른 분들의 작업에 기대고 있습니다.

- openwrt/openwrt #23161, IPQ53xx 서브타깃 (Til Kaiser)
- openwrt/openwrt #25902, QCA8386 스위치 드라이버 (Luca C)
- 커널 메일링 리스트의 IPQ5332 CMN PLL, WCSS remoteproc 패치

## 라이선스

이 저장소의 문서는 MIT 라이선스입니다. 펌웨어 이미지는 OpenWrt와 리눅스의 구성 요소로 이루어져 있으며 각자의 라이선스(대부분 GPL-2.0)를 따릅니다. 이미지에 든 Wi-Fi 보드 데이터는 순정 펌웨어에서 가져온 것입니다.

## 감사

위 PR의 작성자들과 XMiR-Patcher의 작성자에게 감사드립니다.
