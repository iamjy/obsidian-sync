---
title:
source:
author:
published:
created: 2025-09-07
description:
tags:
---
# D315AO 1단계 ↔ 3단계 로그 비교 — 빠른 절차

| 항목 | 내용 |
|------|------|
| 작성일 | 2026-11-26 |
| 목적 | 같은 보드에 **1단계 이미지**(meta-tegra 개발킷 MACHINE)와 **3단계 이미지**(`meta-avermedia`, D315 MB1 pinmux/GPIO)를 차례로 굽고, **같은 명령**으로 받은 로그를 비교해 "D315 pinmux 때문에 바뀐 것"만 골라낸다 |
| 관계 | 원래 계획의 **2단계(차이 기록)** 를 제대로 다시 하는 절차다. 3단계 가이드 0.4 / 6.3 / 6.5를 대신한다 |
| 관련 | [ISSUE-007](../sdk-debugging/ISSUE-007_step1_baseline_logs_from_nvme_os.md), [ISSUE-008](../sdk-debugging/ISSUE-008_step3_gpio_debugfs_no_direction.md), [ISSUE-011](../sdk-debugging/ISSUE-011_gpio_sysfs_export_not_in_kernel.md) |

프롬프트: `host$` = 호스트, `d315#` = 보드 root(시리얼 콘솔).

---

## 0. 한눈에 보기

```
[A] 준비 ── SSD·USB 저장장치 빼기
[B] 1단계 굽기 ── flash/d315ao-step1-emmc  (기존 패키지 그대로)
[C] 로그 받기 ── T=step1  (보드 → 호스트)
[D] 3단계 굽기 ── flash/d315ao-step3b-bootorder  (부팅 순서 포함한 새 패키지)
[E] 로그 받기 ── T=step3
[F] 비교 ── 호스트에서 스크립트 1개 + diff 몇 개
[G] (선택) 부팅 순서 확인 ── USB 꽂고 재부팅
```

| 단계 | 바뀌는 것 | 바뀌지 않는 것 |
|------|-----------|----------------|
| 1단계 | — (기준) | |
| 3단계 | MB1 pinmux/GPIO, `nvpmodel.conf`, UEFI 부팅 순서 | 커널, 커널 DTB(개발킷), rootfs 패키지 |

→ 두 로그의 차이는 거의 전부 **MB1 pinmux/GPIO** 때문이어야 한다.

---

## A. 준비

1. **M.2 SSD와 USB 저장장치를 뺀다.**
2. 시리얼 콘솔(로그 저장)을 연다. 연결·리커버리 진입은 1단계 가이드 5장, 6.3, 6.4와 같다.

```bash
host$ export YROOT=/home/louis/work/project/jeisys-medical/aicamsys-medspa-js/sdk/AVerMedia/Yocto/scarthgap
```

**왜?**
- 1단계 이미지의 부팅 순서는 L4T 기본값인 `usb,nvme,emmc` 다. SSD(JetPack 설치됨)나 USB 저장장치가 있으면 그쪽으로 부팅해서 **다른 시스템의 로그**를 받게 된다(ISSUE-007에서 실제로 일어남).
- 3단계 이미지는 `nvme,emmc,usb` 라서 SSD가 있으면 역시 SSD로 부팅한다.

## B. 1단계 굽기

```bash
host$ cd $YROOT/flash/d315ao-step1-emmc
host$ head -2 doflash.sh | tail -1 | cut -c1-35          # MACHINE=p3737-0000-p3701-0004 확인
host$ lsusb -d 0955:                                      # 리커버리 모드 보드
host$ sudo ./doflash.sh 2>&1 | tee doflash-$(date +%m%d).log
host$ grep -n 'Flashing completed' doflash-$(date +%m%d).log
```

**왜?**
- 11-19에 1단계를 구운 패키지를 그대로 쓴다. 다시 빌드하지 않으므로 REPORT-001과 같은 이미지다.
- 로그 파일 이름에 날짜를 붙인다. 11-19의 `doflash.log` 를 덮어쓰지 않기 위해서다.

## C. 로그 받기 (1단계)

**C-1. 부팅 시스템 확인 — 다르면 멈춘다.**

```bash
d315# hostname; findmnt -n -o SOURCE /; uname -r; id -u; cat /proc/device-tree/model; echo
```

| 항목 | 1단계 기대값 | 3단계 기대값 |
|------|-------------|-------------|
| `hostname` | `p3737-0000-p3701-0004` | `d315ao-agx-orin-32gb` |
| rootfs | `/dev/mmcblk0p1` | `/dev/mmcblk0p1` |
| `uname -r` | `5.15.199-l4t-r36.5...` | 같음 |
| `id -u` | `0` | `0` |
| model | `NVIDIA Jetson AGX Orin Developer Kit` | 같음 (커널 DTB가 같다) |

**C-2. 수집 (1단계와 3단계에서 똑같이 쓴다. 첫 줄의 `T` 만 바꾼다).**

```bash
d315# T=step1
d315# mkdir -p ./$T && cd ./$T
d315# mount | grep -q ' /sys/kernel/debug ' || mount -t debugfs none /sys/kernel/debug
d315# { hostname; findmnt -n -o SOURCE /; uname -r; tr -d '\0' < /proc/device-tree/model; echo; } > sys.txt
d315# dmesg > dmesg.txt; systemctl --failed > failed.txt
d315# lspci -nn > lspci-nn.txt 2>&1; lspci -vv > lspci.txt 2>&1
d315# lsusb -t > lsusb-t.txt 2>&1; ls /sys/bus/usb/devices/ > usb-devices.txt 2>&1
d315# ip link > link.txt 2>&1
d315# cat /sys/kernel/debug/gpio > gpio.txt 2>&1
d315# bash -c 'for f in /sys/kernel/debug/pinctrl/*/pinconf-groups; do echo "## $f"; cat $f; done > pinconf.txt 2>&1'
d315# cat /sys/kernel/debug/devices_deferred > deferred.txt 2>&1
d315# { nvpmodel -q; nproc; df -h /; } > power.txt 2>&1
d315# wc -l *.txt
```

`wc -l` 에서 **`pinconf.txt` 가 수백 줄 이상**이어야 한다. 0~2줄이면 내용을 보고 멈춘다(`cat pinconf.txt`).

**왜?**
- **`pinconf.txt` 가 이 비교의 핵심이다.** Tegra pinctrl 드라이버는 이 파일에서 핀 그룹마다 `pull`, `tristate`, `enable-input`, `function` 등을 **레지스터에서 읽어** 보여 준다(`drivers/pinctrl/tegra/pinctrl-tegra.c` `tegra_pinconf_group_dbg_show`). 그래서 MB1이 설정한 pinmux가 그대로 보인다. 개발킷 커널 DTB가 이 핀들을 다시 설정하는 노드는 모두 `disabled` 상태다(PCIe EP, `ethernet@2310000`).
- `gpio.txt` 는 커널이 쓰는 13줄만 값이 나온다(ISSUE-008). 비교는 하지만 MB1 핀은 이 파일로는 볼 수 없다.
- 3단계 가이드 6.3의 sysfs export는 **이 커널에서는 쓸 수 없다**(`CONFIG_GPIO_SYSFS` 꺼짐, ISSUE-011). 그래서 빠졌다.
- `ip -br` 은 BusyBox `ip` 에 없다(ISSUE-010). `lspci -nn` 은 `diff` 하기 좋은 짧은 출력이다.
- `deferred.txt`, `usb-devices.txt` 는 USB 호스트 문제(ISSUE-009)의 기준이다. 4단계(D315 DTB)에서 다시 비교한다.

**C-3. 호스트로 가져온다.**

```bash
host$ mkdir -p $YROOT/flash/d315ao-compare && cd $YROOT/flash/d315ao-compare
host$ scp -r root@<D315AO_IP>:/root/step1 .
host$ ls step1 | wc -l                                   # 12
```

**왜?** 예전 `flash/d315ao-step1-logs/` 와 섞이지 않도록 새 디렉터리에 받는다. 예전 로그에는 NVMe OS에서 받은 파일이 섞여 있다(ISSUE-007).

## D. 3단계 굽기 (부팅 순서 포함한 새 패키지)

```bash
host$ M=d315ao-agx-orin-32gb
host$ P=$YROOT/build-docker-d315ao/tmp/deploy/images/$M/core-image-base-$M.rootfs.tegraflash.tar.gz
host$ readlink $P                                          # ...-20261126042414.tegraflash.tar.gz
host$ mkdir -p $YROOT/flash/d315ao-step3b-bootorder && cd $YROOT/flash/d315ao-step3b-bootorder
host$ ls -A                                                # 비어 있어야 한다
host$ tar -xf $P
host$ fdtget -t s L4TConfiguration.dtbo /fragment@0/__overlay__/firmware/uefi/variables/gNVIDIATokenSpaceGuid/DefaultBootPriority data
host$ ./tegrarcm_v2 2>&1 | grep -m1 '^Usage: tegrarcm_v2' || echo "tegrarcm_v2 NG"
host$ lsusb -d 0955:
host$ sudo ./doflash.sh 2>&1 | tee doflash.log
host$ grep -n 'Board ID(' doflash.log; grep -c 'pinmux-d315ao' doflash.log; grep -n 'Flashing completed' doflash.log
```

기대: `fdtget` → `nvme,emmc,usb,sd,ufs` / `Board ID(3701) version(500) sku(0004) revision(L.0)` / `pinmux-d315ao` 1 이상 / `Flashing completed`.

> **2026-11-26 실행 기록:** 실제로는 기존 `flash/d315ao-step3-pinmux`(11-25 패키지, `usb,nvme,emmc,sd,ufs`)로 구웠다(`doflash-1126.log`). pinmux/GPIO는 새 패키지와 같으므로 F의 비교 결과는 그대로 유효하다. **부팅 순서(G)는 이 패키지로는 확인할 수 없다.**

**왜?**
- 기존 `flash/d315ao-step3-pinmux` 는 **11-25 패키지**라 부팅 순서가 아직 `usb,nvme,emmc,sd,ufs` 다(호스트에서 `fdtget` 으로 확인). 그래서 새 디렉터리에 푼다.
- `tegrarcm_v2` 는 `Usage:` 한 줄이 나오면 정상이다(ISSUE-004).

## E. 로그 받기 (3단계)

C-1 → C-2를 **`T=step3`** 로 바꿔 그대로 실행한다. C-1은 3단계 기대값 열과 비교한다.

```bash
d315# systemctl status nvpmodel --no-pager | head -3       # active (exited)
host$ cd $YROOT/flash/d315ao-compare && scp -r root@<D315AO_IP>:/root/step3 .
```

## F. 비교 (호스트)

```bash
host$ cd $YROOT/flash/d315ao-compare
host$ STOCK=$YROOT/build-docker-agx-orin-emmc/tmp/work-shared/L4T-tegra-36.5.2-r0/Linux_for_Tegra/bootloader/generic/BCT/tegra234-mb1-bct-pinmux-p3701-0000-a04.dtsi
host$ D315=$YROOT/meta-avermedia/recipes-bsp/tegra-binaries/tegra-bootfiles/tegra234-mb1-bct-pinmux-d315ao.dtsi
```

**F-1. pinmux — 핵심 판정**

```bash
host$ STOCK_GPIO=$YROOT/build-docker-agx-orin-emmc/tmp/work-shared/L4T-tegra-36.5.2-r0/Linux_for_Tegra/bootloader/tegra234-mb1-bct-gpio-p3701-0000-a04.dtsi
host$ D315_GPIO=$YROOT/meta-avermedia/recipes-bsp/tegra-binaries/tegra-bootfiles/tegra234-mb1-bct-gpio-d315ao.dtsi
host$ python3 -I $YROOT/sdk-tools/pinconf_compare.py step1/pinconf.txt step3/pinconf.txt $STOCK $D315 $STOCK_GPIO $D315_GPIO | tee pinconf-result.txt
```

기대 출력 (**2026-11-26 보드에서 확인**. [ISSUE-012](../sdk-debugging/ISSUE-012_pinconf_compare_false_unexpected.md)에서 스크립트를 고친 뒤 결과):

```
expected changes : 94
  seen (OK)      : 94
  not seen       : 0
  other value    : 0
unexpected change: 0
pins not in dump : 0
```

| 결과 | 뜻 | 다음 |
|------|----|------|
| 94개 모두 OK, 나머지 0 | **D315 MB1 pinmux와 GPIO 목록이 그대로 적용됐다.** 3단계 통과 기준 5번 ✅ (2026-11-26 이 결과) | REPORT-002에 기록 |
| `not seen` 이 94 | 두 dump가 같다. 같은 이미지를 두 번 받았거나 MB1이 바뀌지 않았다 | `sys.txt` 의 hostname부터 확인 |
| `not seen` / `other value` 가 일부 | 그 핀을 다른 무엇(커널 드라이버 등)이 다시 설정했다 | 줄마다 핀 이름을 기록 → 이슈로 |
| `unexpected change` 가 있다 | dtsi가 바꾸지 않은 핀이 바뀌었다. 개발킷 dtsi에 없는 속성이거나 동작 중 바뀌는 값이다 | 줄을 그대로 기록 → 이슈로 |
| `pins not in dump` 가 있다 | 커널 pinctrl에 그 이름의 그룹이 없다(이름 차이) | 핀 이름을 기록 |

**왜?** 스크립트는 순정 dtsi와 D315 dtsi에서 **바뀌어야 할 핀과 값**을 계산한다. pinmux dtsi에서 43개 핀의 속성 81개(function/pull/tristate/enable-input)가 나온다. GPIO dtsi에서는 GPIO 목록에 들어가거나 빠진 13개 핀의 `gpio-mode`(SFIO/GPIO 선택 비트, 1 = SFIO)가 나온다. 그다음 보드의 1단계→3단계 차이와 하나씩 맞춰 본다. 값 변환은 `pinctrl-tegra.h` 를 따른다: `PULL_NONE/DOWN/UP = 0/1/2`, `ENABLE/DISABLE = 1/0`. `diff` 를 눈으로 읽지 않아도 된다.

**F-2. 나머지 — 차이가 없어야 정상인 것과 있어야 정상인 것**

```bash
host$ diff -a step1/sys.txt step3/sys.txt
host$ diff step1/gpio.txt step3/gpio.txt && echo "gpio: same"
host$ diff step1/lspci-nn.txt step3/lspci-nn.txt && echo "lspci: same"
host$ for t in step1 step3; do grep -oE '141[0-9a-f]0000\.pcie: (PCIe link is not up|Phy link never came up|.*Link up.*)' $t/dmesg.txt | sort -u > $t/pcie-link.txt; done; diff step1/pcie-link.txt step3/pcie-link.txt && echo "pcie link: same"
host$ diff step1/failed.txt step3/failed.txt
host$ diff step1/link.txt step3/link.txt
host$ diff <(sort step1/deferred.txt) <(sort step3/deferred.txt) && echo "deferred: same"
host$ diff step1/usb-devices.txt step3/usb-devices.txt && echo "usb: same"
host$ cat step1/power.txt step3/power.txt
```

| 항목 | 기대 | 다르면 |
|------|------|--------|
| `sys.txt` | hostname만 다르다 | 다른 시스템으로 부팅했다 → C-1부터 다시 |
| `gpio.txt` | 같다 (11-26 확인: 같음) | 커널이 쓰는 핀이 영향을 받았다 → 기록 |
| `lspci-nn.txt`, `pcie-link.txt` | 같다 (SSD 없음, 커널 DTB 같음) | **pinmux가 PCIe에 영향을 준 증거.** 특히 C1/C4/C5 줄 |
| `failed.txt` | 1단계에만 `nvpmodel.service` (ISSUE-002). `wait-online` 은 I210 케이블에 따라 다르다 | 기록 |
| `link.txt` | 같다(상태 `UP/DOWN` 은 케이블에 따라 다르다) | 기록 |
| `deferred.txt`, `usb-devices.txt` | 같다 (USB 호스트 없음은 커널 DTB 때문, ISSUE-009) | 기록 |
| `power.txt` | 1단계: nvpmodel 오류, 3단계: `MODE_30W`, `nproc` 8 | — |

**F-3. 결과 정리**

`pinconf-result.txt` 와 위 `diff` 출력을 REPORT-002(또는 새 REPORT)에 붙인다. 3단계 통과 기준 5번(GPIO/pinmux)을 판정한다.

## G. (선택) 부팅 순서 확인 — 3단계 가이드 6.4.1

3단계 이미지에서 **부팅 가능한 USB 저장장치**를 꽂고 재부팅한다.

```bash
d315# hostname; findmnt -n -o SOURCE /        # d315ao-agx-orin-32gb, /dev/mmcblk0p1
```

**왜?** L4T 기본값이라면 USB로 부팅해야 한다. eMMC로 부팅하면 `nvme,emmc,usb` 가 적용된 것이다. 재부팅 확인도 겸한다(REPORT-001에서 남은 항목).

---

## 확인한 것 / 확인하지 못한 것

| 내용 | 상태 |
|------|------|
| `pinconf-groups` 가 function, pull, tristate, enable-input을 레지스터에서 읽는다 | 커널 소스로 확인 (`pinctrl-tegra.c:632`) |
| 출력 형식 `N (group): \n\tkey=val` | 커널 소스로 확인 (`pinconf.c:358`) |
| `pinconf_compare.py` | 가짜 dump로 시험한 뒤 **2026-11-26 보드 dump로 94/94 확인**. 첫 판은 예상 밖 61건이 나와 고쳤다(ISSUE-012) |
| 커널 DTB가 바뀐 핀을 다시 설정하지 않는다 | DTB에서 확인. 겹치는 핀(`pex_l7_rst_n_pag1`, `pex_l10_rst_n_pag7`, `eqos_rd0_pe6`, `eqos_rd2_pf0`)을 쓰는 노드는 모두 `disabled` |
| 보드에 `/sys/kernel/debug/pinctrl/*/pinconf-groups` 가 실제로 있다 | ✅ 2026-11-26: `2430000.pinmux`, `c300000.pinmux`, `c360000.pmc` 세 개, 합계 2740줄 |
| GPIO **출력값**(High/Low) | **볼 수 없다.** 이미지에 GPIO 도구(libgpiod, `devmem`)가 없고 sysfs도 꺼져 있다(ISSUE-011). pinconf의 `tristate=0, enable-input=0` 으로 "출력으로 구동 중"까지만 판정한다 |