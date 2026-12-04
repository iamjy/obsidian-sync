---
title:
source:
author:
published:
created: 2025-09-07
description:
tags:
---
# D315AO 4단계 가이드 — 커널 DTB를 AVerMedia D315 DTB로 교체 (바이너리 방식)

| 항목   | 내용                                                                                                                        |
| ---- | ------------------------------------------------------------------------------------------------------------------------- |
| 작성일  | 2026-11-26                                                                                                                |
| 앞 단계 | [3단계](./D315AO_STEP3_CUSTOM_LAYER_PINMUX.md) (MB1 pinmux/GPIO), [1↔3단계 비교](./D315AO_STEP1_VS_STEP3_COMPARE.md) (94/94 일치) |
| 방식   | **B: AVerMedia BSP의 컴파일된 DTB를 레이어에 그대로 넣는다.** DTS 소스(A)는 AVerMedia에 따로 요청한다                                               |
| 빌드   | ✅ 2026-11-26 `bitbake core-image-base` 성공 (11분), `...rootfs-20261126070810.tegraflash.tar.gz`                             |
| 보드   | ⏳ 아직 플래시하지 않음                                                                                                             |

프롬프트와 변수(`host$`, `ctr$`, `d315#`, `$YROOT`, `$BSP`)는 3단계 가이드와 같다.

---

## 0. 범위

### 0.1 바꾸는 것 / 바꾸지 않는 것

| 바꾸는 것                                                                                        | 바꾸지 않는 것                                                           |
| -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| 커널 DTB: `tegra234-p3737-0000+p3701-0004-nv.dtb`(개발킷) → **`...-0004-nv-d315.dtb`(AVerMedia)** | MB1 pinmux/GPIO, nvpmodel, UEFI 부팅 순서(3단계 그대로), 커널, 모듈, rootfs 패키지 |

→ 3단계와의 차이는 커널 DTB 하나다. 결과가 달라지면 DTB 때문이다.

### 0.2 DTB 파일과 호환성 (호스트에서 확인함)

- **파일:** `AVERMEDIA_JETPACK-R1.4.0.6.2.2_desktop.tar.gz` 의 `Linux_for_Tegra/kernel/dtb/tegra234-p3737-0000+p3701-0004-nv-d315.dtb` (2026-03-19, 253,160 바이트, sha256 `53246c9b27d7b413…`). `$BSP/kernel/dtb/` 와 데스크톱 BSP의 사본 모두 같은 해시다.
- **버전:** AVerMedia BSP는 R36.5.0, meta-tegra는 R36.5.2다. NVIDIA 순정 R36.5.0 tarball에서 꺼낸 개발킷 DTB와 meta-tegra가 만든 개발킷 DTB를 `dtc -s` 로 풀어 비교했더니 **차이가 0줄**이었다. 그래서 D315 DTB도 지금 커널·OOT 모듈과 같은 기준에서 만들어진 것으로 본다.
- **한계:** 소스가 없어서 고칠 수 없다. 아래 표가 바뀐 내용의 전부이지만 **왜** 바꿨는지는 알 수 없다(회로도 없음).

### 0.3 개발킷 DTB → D315 DTB 실제 차이

`dtc -s` 로 푼 두 파일을 노드별로 비교했고, phandle 번호만 다른 줄은 뺐다.

| 노드                            | 변경                                                                                            | 예상 효과                                                          |
| ----------------------------- | --------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| `/` `model`                   | `NVIDIA Jetson AGX Orin 32GB - AVerMedia D315`                                                | 판별용                                                            |
| `i2c@c240000/typec@8`         | **삭제** (Cypress Type-C 컨트롤러)                                                                  | `padctl` 이 `connector@0` 을 기다리지 않음 → **USB 호스트 동작**(ISSUE-009) |
| `padctl@3520000/ports/usb2-0` | `mode`: `otg` → `peripheral`, `connector`(usb-b) 추가. `usb2-0/1`, `usb3-0/1` 의 `port` 하위 노드 삭제 | USB2-0은 장치 모드(리커버리/플래시 포트로 추정)                                 |
| `usb@3550000` (장치 컨트롤러)       | `phys`: `usb2-0, usb3-0` → `usb2-0`                                                           |                                                                |
| `pcie@14100000` (C1, I210)    | `nvidia,max-speed = <2>` 추가                                                                   | C1이 Gen2로 제한                                                   |
| `serial@3140000` (UARTE)      | `disabled` → `okay`, `nvidia,tegra194-hsuart`, DMA 제거, `aliases/serial4`                      | UART 장치가 하나 더 생김 (3단계 pinmux의 `uart5` → `uarte` 와 짝)           |
| `i2c@31e0000`                 | `audio-codec@1c`(RT5640) 삭제, `tlv320aic3101@18` 추가. `/sound` routing/widgets 변경               | 오디오 코덱 교체                                                      |
| `display@13800000`            | `os_gpio_hotplug_a` 추가                                                                        | DP 핫플러그 GPIO                                                   |

PCIe 컨트롤러 status와 regulator는 두 DTB가 같다(REPORT-002 5장). **NVMe(C4)에 관한 변경은 없다.**

---

## 1. 레이어 변경 (호스트)

현재 레이어(3단계)는 `flash/meta-avermedia-step3-20261126.tar.gz` 로 백업해 두었다.

### 1.1 DTB 파일

```bash
host$ L=$YROOT/meta-avermedia/recipes-kernel/nvidia-kernel-oot
host$ mkdir -p $L/nvidia-kernel-oot
host$ install -m 0644 $BSP/kernel/dtb/tegra234-p3737-0000+p3701-0004-nv-d315.dtb $L/nvidia-kernel-oot/
host$ sha256sum $L/nvidia-kernel-oot/*.dtb | cut -c1-16        # 53246c9b27d7b413
```

### 1.2 `recipes-kernel/nvidia-kernel-oot/nvidia-kernel-oot_%.bbappend`

```bash
host$ cat > "$L/nvidia-kernel-oot_%.bbappend" <<'EOF'
# Add the AVerMedia D315 kernel DTB (prebuilt binary) to /boot/devicetree.
# Source: AVERMEDIA_JETPACK-R1.4.0.6.2.2_desktop.tar.gz
#   Linux_for_Tegra/kernel/dtb/tegra234-p3737-0000+p3701-0004-nv-d315.dtb
# The file is read directly from the layer (not via SRC_URI), and
# do_install[file-checksums] reruns do_install when the file changes.
# nvidia-kernel-oot-dtb deploys /boot/devicetree, and the tegraflash image
# takes KERNEL_DEVICETREE from it.
D315AO_KERNEL_DTB_DIR := "${THISDIR}/${BPN}"
D315AO_KERNEL_DTB ??= ""

do_install:append:d315ao() {
    if [ -n "${D315AO_KERNEL_DTB}" ]; then
        install -m 0644 ${D315AO_KERNEL_DTB_DIR}/${D315AO_KERNEL_DTB} ${D}/boot/devicetree/
    fi
}
do_install[file-checksums] += "${@'${D315AO_KERNEL_DTB_DIR}/${D315AO_KERNEL_DTB}:True' if d.getVar('D315AO_KERNEL_DTB') else ''}"
EOF
```

**왜 이 레시피에 넣나?** meta-tegra에서 커널 DTB가 이미지까지 가는 길은 하나다(meta-tegra 소스로 확인).

1. `nvidia-kernel-oot` 의 `do_install` 이 DTB를 모두 `/boot/devicetree` 에 설치한다. `SYSROOT_DIRS` 에 들어 있다.
2. `nvidia-kernel-oot-dtb`(`virtual/dtb`)가 sysroot의 `/boot/devicetree` 에서 `KERNEL_DEVICETREE` 를 찾아 deploy한다. 없으면 `bbfatal "Not found"`.
3. 이미지(`image_types_tegra.bbclass`)는 `EXTERNAL_KERNEL_DEVICETREE = ${RECIPE_SYSROOT}/boot/devicetree` 에서 `KERNEL_DEVICETREE` 를 tegraflash 패키지로 복사한다(`copy_dtbs`). 이 파일이 `DTBFILE` 로 `doflash.sh` 에 들어간다.

그래서 1번 자리에 파일을 하나 더 넣으면 2, 3은 그대로 동작한다. 나머지도 이렇게 정했다.
- **`SRC_URI` 를 쓰지 않는 이유:** 3단계 `tegra-bootfiles` bbappend처럼 레이어에서 바로 읽는다. 파일이 바뀌면 `file-checksums` 로 `do_install` 이 다시 돈다.
- **`:d315ao` override를 쓰는 이유:** 다른 MACHINE에는 영향을 주지 않는다.
- **`D315AO_KERNEL_DTB` 가 비어 있으면 아무것도 하지 않는다.** 64GB(SKU 0005) MACHINE을 추가할 때 이름만 바꾸면 된다.

### 1.3 MACHINE conf (`conf/machine/d315ao-agx-orin-32gb.conf` 끝에 추가)

```bash
host$ cat >> $YROOT/meta-avermedia/conf/machine/d315ao-agx-orin-32gb.conf <<'EOF'

# Kernel DTB: AVerMedia D315 build for SKU 0004 (prebuilt, from the BSP).
# Installed by recipes-kernel/nvidia-kernel-oot/nvidia-kernel-oot_%.bbappend.
D315AO_KERNEL_DTB = "tegra234-p3737-0000+p3701-0004-nv-d315.dtb"
KERNEL_DEVICETREE = "${D315AO_KERNEL_DTB}"
EOF
```

(`#@DESCRIPTION` 줄도 `(MB1 pinmux/GPIO, D315 kernel DTB)` 로 고쳤다.)

**왜 `.inc` 가 아니라 MACHINE conf에 넣나?** DTB 이름에 SKU(`0004`)가 들어 있다. 64GB 모듈은 `...-0005-nv-d315.dtb` 다.

## 2. 빌드 확인 (컨테이너)

```bash
ctr$ cd $YROOT && source poky/oe-init-build-env build-docker-d315ao
ctr$ bitbake-getvar --value KERNEL_DEVICETREE | tail -1
ctr$ bitbake-layers show-appends nvidia-kernel-oot | tail -1
ctr$ bitbake core-image-base
```

기대: `tegra234-p3737-0000+p3701-0004-nv-d315.dtb`, bbappend 경로 1줄, 빌드 성공.

```bash
host$ D=$YROOT/build-docker-d315ao/tmp/deploy/images/d315ao-agx-orin-32gb
host$ sha256sum $D/devicetree/tegra234-p3737-0000+p3701-0004-nv-d315.dtb | cut -c1-16
host$ readlink $D/core-image-base-d315ao-agx-orin-32gb.rootfs.tegraflash.tar.gz
host$ tar -tzf $D/core-image-base-d315ao-agx-orin-32gb.rootfs.tegraflash.tar.gz | grep -E 'p3701-0004-nv.*\.dtb$'
```

2026-11-26 결과:

```
53246c9b27d7b413
core-image-base-d315ao-agx-orin-32gb.rootfs-20261126070810.tegraflash.tar.gz
tegra234-p3737-0000+p3701-0004-nv-d315.dtb          ← 개발킷 DTB는 패키지에 없다
```

**왜?** deploy된 DTB 해시가 BSP 원본과 같아야 바이너리가 바뀌지 않고 들어간 것이다. 패키지 안에 D315 DTB만 있어야 플래시가 그 파일을 쓴다.

## 3. 플래시 (호스트)

**SSD와 USB 저장장치를 뺀 상태로** 한다. 부팅 순서가 `nvme,emmc,usb` 라서 SSD가 있으면 SSD로 부팅한다.

```bash
host$ mkdir -p $YROOT/flash/d315ao-step4-dtb && cd $YROOT/flash/d315ao-step4-dtb
host$ ls -A                                                   # 비어 있어야 한다
host$ tar -xf $D/core-image-base-d315ao-agx-orin-32gb.rootfs.tegraflash.tar.gz
host$ sed -n 2p doflash.sh | grep -o 'tegra234-p3737-0000+p3701-0004-nv[^ ]*'
host$ fdtget -t s L4TConfiguration.dtbo /fragment@0/__overlay__/firmware/uefi/variables/gNVIDIATokenSpaceGuid/DefaultBootPriority data
host$ ./tegrarcm_v2 2>&1 | grep -m1 '^Usage: tegrarcm_v2' || echo "tegrarcm_v2 NG"
host$ lsusb -d 0955:
host$ sudo ./doflash.sh 2>&1 | tee doflash.log
host$ grep -n 'Board ID(' doflash.log; grep -c 'pinmux-d315ao' doflash.log; grep -m1 'Kernel DTB used' doflash.log; grep -n 'Flashing completed' doflash.log
```

기대 (`doflash.sh`, `fdtget` 은 2026-11-26 호스트에서 확인함):
- `doflash.sh` 의 DTB가 `tegra234-p3737-0000+p3701-0004-nv-d315.dtb`
- `fdtget` → `nvme,emmc,usb,sd,ufs`
- `sku(0004)`, `pinmux-d315ao` 1 이상, `Kernel DTB used: kernel_tegra234-p3737-0000+p3701-0004-nv-d315.dtb`, `Flashing completed`
  (3단계 로그의 같은 줄은 `kernel_tegra234-p3737-0000+p3701-0004-nv.dtb` 였다. `tegra-flash-helper.sh` 가 `kernel_` 을 붙인 사본을 `kernel_dtb` 파티션에 쓴다)

**왜?** `doflash.sh` 에 들어간 DTB 이름이 `A_kernel-dtb`/`B_kernel-dtb` 파티션에 쓰이는 파일이다. UEFI는 이 파티션의 DTB로 커널을 부팅한다. meta-tegra는 기본으로 extlinux에 `FDT` 를 넣지 않는다(`l4t-extlinux-config.bbclass`: `UBOOT_EXTLINUX_FDT ??= ""`).

## 4. 보드 검증

### 4.1 부팅과 DTB

```bash
d315# hostname; findmnt -n -o SOURCE /; uname -r; tr -d '\0' < /proc/device-tree/model; echo
d315# systemctl --failed; nvpmodel -q
```

기대: `d315ao-agx-orin-32gb` / `/dev/mmcblk0p1` / `5.15.199-l4t-r36.5...` / **`NVIDIA Jetson AGX Orin 32GB - AVerMedia D315`** / nvpmodel `MODE_30W`.

**왜?** model 문자열이 D315 DTB로 부팅됐다는 직접 증거다. 개발킷 문자열이면 UEFI가 다른 DTB를 썼다는 뜻이다(7장).

### 4.2 로그 수집 — 3단계와 비교

[비교 가이드](./D315AO_STEP1_VS_STEP3_COMPARE.md) C-2 블록을 **`T=step4`** 로 실행한다. 호스트의 `flash/d315ao-compare/` 에 받는다.

```bash
host$ cd $YROOT/flash/d315ao-compare && scp -r root@<D315AO_IP>:/root/step4 .
host$ diff step3/pinconf.txt step4/pinconf.txt > /dev/null && echo "pinconf: same" || diff step3/pinconf.txt step4/pinconf.txt | head -40
host$ for f in gpio lspci-nn link usb-devices; do echo "== $f"; diff step3/$f.txt step4/$f.txt; done
host$ diff <(sort step3/deferred.txt) <(sort step4/deferred.txt)
host$ grep -oE '141[0-9a-f]0000\.pcie: (PCIe link is not up|Phy link never came up|.*Link up.*)' step4/dmesg.txt | sort -u
```

| 항목 | 기대 | 근거 |
|------|------|------|
| `pinconf` | 거의 같다. 다르다면 D315 DTB의 장치가 핀을 다시 설정한 것이다(예: UARTE, 오디오 I2S) | MB1 pinmux는 그대로 |
| `deferred` | `3520000.padctl ... connector@0` 과 `3550000/3610000.usb ... not ready` 가 **사라진다** | `typec@8` 삭제 |
| `usb-devices`, `lsusb-t` | **비어 있지 않다**(루트 허브 `usb1`, `usb2` 등) | xHCI(`3610000`) probe |
| `gpio` | 다를 수 있다(Type-C, 오디오, DP 핫플러그 관련 줄) | DTB 장치 변경 |
| PCIe | C1 `Link up`(Gen2), C4·C5는 SSD가 없으면 `never came up` | C4 관련 변경 없음 |

### 4.3 장치별 확인

```bash
d315# lsusb -t
d315# dmesg | grep -iE 'xusb|xhci|ucsi|typec' | head -20
d315# dmesg | grep -E '3140000|ttyTHS' ; ls /dev/ttyTHS* 2>/dev/null
d315# lspci -vv -s 0001:00:00.0 2>/dev/null | grep -E 'LnkCap|LnkSta'
d315# cat /proc/asound/cards 2>/dev/null; dmesg | grep -iE 'tlv320|aic3' | head
```

| 확인 | 기대 | 판정 기준 |
|------|------|-----------|
| USB 호스트 | `lsusb -t` 에 루트 허브. 장치를 꽂으면 보인다. `ucsi_ccg ... -121` 이 사라진다 | ISSUE-009 해결 여부 |
| UARTE | `3140000.serial` 이 등록되고 `ttyTHS` 장치가 하나 늘어난다 | 기록만 (번호는 보드에서 확인) |
| C1 | `LnkSta` 속도가 `5GT/s` 이하 | `max-speed = 2` 적용 |
| 오디오 | `tlv320aic3101` probe 메시지(코덱이 실제로 있으면) | 기록만 |

`lspci -s` 의 버스 번호는 3단계 `lspci-nn.txt` 에서 C1 쪽 루트 포트를 보고 맞춘다. **이 절의 명령과 기대 출력은 보드에서 아직 확인하지 않았다.**

### 4.4 부팅 순서 (3단계에서 남은 확인)

부팅 가능한 USB 저장장치를 꽂고 `reboot` 한다.

```bash
d315# hostname; findmnt -n -o SOURCE /        # d315ao-agx-orin-32gb, /dev/mmcblk0p1
```

**왜 4단계에서 하나?** 이번 패키지에는 3단계 레이어의 부팅 순서 변경이 처음으로 들어 있다. 3단계 비교에 쓴 패키지는 11-25판이었다(REPORT-002 7장). L4T 기본값이라면 USB로 부팅해야 하고, eMMC로 부팅하면 `nvme,emmc,usb` 가 적용된 것이다. 4.2에서 USB 호스트가 살아 있어야 이 확인이 의미가 있다.

### 4.5 NVMe (선택 — SSD 준비가 필요)

부팅 순서가 NVMe 우선이라, JetPack이 설치된 SSD를 꽂으면 SSD로 부팅한다. 둘 중 하나를 고른다.

| 방법 | 할 일 | 비용 |
|------|-------|------|
| **빈 SSD** | 부팅 파티션이 없는 SSD를 꽂는다. UEFI가 NVMe에서 부팅할 것을 못 찾고 eMMC로 넘어간다 | 다시 빌드 없음 |
| **시험용 부팅 순서** | `build-docker-d315ao/conf/local.conf` 에 `D315AO_UEFI_BOOT_PRIORITY = "emmc,nvme,usb,sd,ufs"` 를 넣고 다시 빌드·플래시 | `edk2-firmware-tegra` deploy와 이미지만 다시 만든다 |

```bash
d315# lspci -nn; ls /sys/class/nvme/; lsblk -d -o NAME,SIZE,MODEL | grep -i nvme
d315# dmesg | grep -E '14160000.pcie|nvme'
```

**왜?** D315 DTB에도 C4에 관한 변경은 없다. 그래서 SSD를 꽂았을 때 C4 `Link up` 이 되는지가 "D315 pinmux + D315 DTB" 조합의 NVMe 판정이다(ISSUE-006). 11-24 NVMe OS에서는 같은 SSD가 C4로 인식됐다(ISSUE-007).

## 5. 통과 기준

1. 빌드 성공, 패키지에 D315 DTB만 있다 — ✅ 2026-11-26
2. `Flashing completed`, eMMC 부팅, model이 `... AVerMedia D315`
3. `nvpmodel` 정상(3단계와 같음), `pinconf` 가 3단계와 같거나 차이가 DTB 장치로 설명된다
4. USB 호스트가 동작한다(ISSUE-009). 동작하지 않으면 `deferred.txt` 를 기록하고 원인을 찾는다
5. 부팅 순서: USB를 꽂아도 eMMC로 부팅된다(4.4)
6. NVMe 결과를 기록한다(4.5, SSD를 준비한 경우)

## 6. 되돌리기

| 상태 | 방법 |
|------|------|
| 3단계 이미지 | `cd $YROOT/flash/d315ao-step3-pinmux && sudo ./doflash.sh` (11-25판, 개발킷 DTB) |
| 1단계 이미지 | `cd $YROOT/flash/d315ao-step1-emmc && sudo ./doflash.sh` |
| 레이어 | `D315AO_KERNEL_DTB`, `KERNEL_DEVICETREE` 두 줄을 지우면 개발킷 DTB로 돌아간다. 전체는 `flash/meta-avermedia-step3-20261126.tar.gz` |

## 7. 트러블슈팅

| 증상             | 확인                                                                                 |
| -------------- | ---------------------------------------------------------------------------------- |
| model이 개발킷 문자열 | `doflash.log` 의 `Kernel DTB used:` 줄, `doflash.sh` 2번째 줄의 DTB 이름                   |
| 부팅 중 멈춤        | 시리얼 로그 전체 저장. 3단계 패키지로 되돌려 보드 문제가 아님을 먼저 확인(6장)                                    |
| USB가 여전히 없음    | `cat /sys/kernel/debug/devices_deferred`, `dmesg \| grep -iE 'xusb\|padctl\|vbus'` |