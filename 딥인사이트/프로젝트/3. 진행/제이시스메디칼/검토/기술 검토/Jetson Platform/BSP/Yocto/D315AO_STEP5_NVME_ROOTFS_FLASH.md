---
title:
source:
author:
published:
created: 2025-09-07
description:
tags:
---
# D315AO 5단계 가이드 — NVMe SSD에 rootfs 플래시 (initrd-flash) + 파티션별 플래시 (UEFI, 커널 DTB, 커널)

| 항목 | 내용 |
|------|------|
| 작성일 | 2026-12-01 |
| 앞 단계 | [4단계](./D315AO_STEP4_D315_KERNEL_DTB.md) (D315 커널 DTB, eMMC 부팅 확인 — [REPORT-003](../sdk-report/REPORT-003_D315AO_step4_d315_kernel_dtb.md)) |
| 근거 문서 | `meta-tegra/docs/initrd-flashing-support.md`, `meta-tegra/recipes-bsp/tegra-binaries/tegra-helper-scripts/initrd-flash.sh` |
| 빌드 | ✅ 2026-12-01 `build-docker-d315ao-nvme`, `...rootfs-20261201015743.tegraflash.tar.gz` |
| 보드 | ⏳ 아직 플래시하지 않음. **6장(파티션별 플래시)은 모두 보드에서 확인하지 않았다.** 6.0의 파일 위치와 6.4의 명령 구성은 호스트에서 확인했다 |
| 정정 | 2026-12-01 6장 다시 씀: UEFI·커널 DTB·커널 방법 추가, 커널 DTB는 UEFI에 붙는다([ISSUE-015](../sdk-debugging/ISSUE-015_step5_partition_flash_uefi_kernel_missing.md)) |

프롬프트와 변수(`host$`, `ctr$`, `d315#`, `$YROOT`)는 3단계 가이드와 같다.

---

## 0. 무엇이 바뀌나

| 구분 | 4단계 (eMMC) | **5단계 (NVMe)** |
|------|--------------|------------------|
| 빌드 디렉터리 | `build-docker-d315ao` | **`build-docker-d315ao-nvme`** (같은 레이어, `downloads`/`sstate-cache` 공유) |
| 설정 | — | `TNSPEC_BOOTDEV = "nvme0n1p1"` 한 줄 |
| QSPI(부트체인) | MB1~UEFI | 같음 |
| 커널(`/boot/Image`, `A/B_kernel`), rootfs(`APP`) | eMMC | **NVMe** |
| 커널 DTB | UEFI에 붙어 QSPI (`A/B_cpu-bootloader`) | 같음 (6.0) |
| 플래시 도구 | `doflash.sh` (RCM + tegraflash) | **`initrd-flash`** (RCM으로 플래시 전용 커널을 올리고, 보드를 USB 저장장치로 내보내 호스트가 씀) |
| eMMC | rootfs | **지워진다** (`erase-mmc`) |

**왜 initrd-flash인가?** MB1/MB2는 NVMe를 읽고 쓰지 못한다. 그래서 tegraflash는 NVMe에 직접 쓰지 못한다(meta-tegra 문서 Notes). initrd-flash는 다음 순서로 동작한다.
1. 보드에서 리눅스(플래시용 initrd)를 띄운다.
2. 그 리눅스가 NVMe를 USB 대용량 저장장치(gadget)로 내보낸다.
3. 호스트가 `make-sdcard` 로 NVMe 파티션을 쓴다.
4. 동시에 보드는 QSPI 부트 파티션을 쓴다.

**왜 빌드 디렉터리를 나누나?** meta-tegra는 `TNSPEC_BOOTDEV` 를 빌드할 때 정한다. 문서도 "내장/외장 rootfs 전환은 다른 빌드로 하라"고 한다(Comparison with stock L4T). eMMC 빌드(4단계)는 되돌리기용으로 그대로 둔다.

---

## 1. 빌드 (컨테이너)

### 1.1 빌드 디렉터리 만들기 (호스트)

```bash
host$ cd $YROOT
host$ mkdir -p build-docker-d315ao-nvme/conf
host$ cp build-docker-d315ao/conf/{bblayers.conf,local.conf,templateconf.cfg} build-docker-d315ao-nvme/conf/
host$ cat >> build-docker-d315ao-nvme/conf/local.conf <<'EOF'

# ===== [D315AO step5] rootfs on NVMe (initrd-flash) =====
# APP (rootfs) and kernel partitions go to the M.2 NVMe SSD. QSPI keeps the
# boot chain. Flash with ./initrd-flash (not doflash.sh).
TNSPEC_BOOTDEV:d315ao-agx-orin-32gb = "nvme0n1p1"
EOF
```

**왜?** 4단계 `local.conf` 를 그대로 가져와 이미지 내용을 같게 한다. 차이가 rootfs 위치 하나여야 문제가 생겼을 때 원인을 좁힐 수 있다. override(`:d315ao-agx-orin-32gb`)는 meta-tegra 문서의 형식을 따랐다.

### 1.2 빌드

```bash
ctr$ cd $YROOT && source poky/oe-init-build-env build-docker-d315ao-nvme
ctr$ bitbake-getvar --value TNSPEC_BOOTDEV | tail -1        # nvme0n1p1
ctr$ bitbake core-image-base
```

2026-12-01 결과: 성공. 8077개 태스크 중 7517개를 sstate에서 재사용했다.

### 1.3 패키지 확인 (호스트)

```bash
host$ D=$YROOT/build-docker-d315ao-nvme/tmp/deploy/images/d315ao-agx-orin-32gb
host$ mkdir -p $YROOT/flash/d315ao-step5-nvme && cd $YROOT/flash/d315ao-step5-nvme
host$ ls -A                                                   # 비어 있어야 한다
host$ tar -xf $D/core-image-base-d315ao-agx-orin-32gb.rootfs.tegraflash.tar.gz
host$ cat .env.initrd-flash | grep -E 'BOOTDEV|ROOTFS_DEVICE|DTBFILE|EXTERNAL_ROOTFS_DRIVE|NO_INTERNAL_STORAGE'
host$ ls initrd-flash initrd-flash.img external-flash.xml.in doexternal.sh
```

기대 (2026-12-01 확인):

```
BOOTDEV="nvme0n1p1"
ROOTFS_DEVICE="nvme0n1"
DTBFILE="tegra234-p3737-0000+p3701-0004-nv-d315.dtb"
EXTERNAL_ROOTFS_DRIVE=1
NO_INTERNAL_STORAGE=0          ← eMMC가 있으므로 initrd-flash가 eMMC를 지운다
```

---

## 2. 파티션 지도 (이 패키지 기준)

```bash
host$ ./nvflashxmlparse -t rootfs external-flash.xml.in | sed 's/;partguid.*//'   # NVMe
host$ ./nvflashxmlparse -t boot   flash.xml.in          | sed 's/;partguid.*//'   # QSPI
```

### 2.1 NVMe (`external-flash.xml.in`, 512바이트 섹터)

| # | 이름 | 크기 | 내용(레이아웃의 파일) |
|---|------|------|------|
| 1 | `APP` | 28 GiB → **디스크 끝까지** (`partfilltoend=1`) | rootfs `core-image-base.ext4` |
| 2 / 5 | `A_kernel` / `B_kernel` | 128 MiB | `boot.img` (커널 + initrd). 실제 부팅은 `APP` 의 `/boot/Image` 를 쓴다(6.0) |
| 3 / 6 | `A_kernel-dtb` / `B_kernel-dtb` | 768 KiB | `kernel_tegra234-p3737-0000+p3701-0004-nv-d315.dtb` (**이 빌드에서는 부팅에 쓰이지 않음**, 6.0) |
| 4 / 7 | `A_reserved_on_user` / `B_...` | 32 MiB | — |
| 8, 9 | `recovery`, `recovery-dtb` | 80 MiB, 512 KiB | — |
| 10 | `esp` | 64 MiB | `esp.img` (L4TLauncher, EFI 시스템 파티션) |
| 11~13 | `recovery_alt`, `recovery-dtb_alt`, `esp_alt` | | — |
| 14 | `UDA` | 400 MiB | — |
| 15 | `reserved` | 약 480 MiB | — |

### 2.2 QSPI (`flash.xml.in` 의 boot 장치)

부트체인 A/B(`A_mb1`, `A_MB1_BCT`, `A_MEM_BCT`, `A_mb2`, `A_bpmp-fw`, `A_bpmp-fw-dtb`, `A_cpu-bootloader`(UEFI), `A_secure-os`, … 그리고 `B_*`)와 `uefi_variables`, `BCT` 등 60개다. 3단계의 D315 pinmux는 `A/B_MB1_BCT` 에 들어간다. 부팅 순서(`L4TConfiguration.dtbo`)와 **커널 DTB**는 `A/B_cpu-bootloader`(UEFI)에 붙어 들어간다(6.0).

**왜 이 표가 필요한가?** 6장(파티션별 플래시)은 "어떤 파일이 어느 장치의 어느 파티션에 들어가는가"를 알아야 한다. **레이아웃에 파일이 없는 파티션**(`MB1_BCT`, `MEM_BCT`, `BCT`)은 플래시 도구가 그때 만든다. 그래서 파일 하나로 따로 쓸 수 없다.

---

## 3. 호스트 준비 (처음 한 번)

```bash
host$ which sgdisk udisksctl bmaptool                         # 셋 다 있음 (2026-12-01 확인)
host$ gsettings get org.gnome.desktop.media-handling automount        # 지금 true
host$ gsettings set org.gnome.desktop.media-handling automount false
host$ gsettings set org.gnome.desktop.media-handling automount-open false
host$ sudo usermod -aG disk $USER                             # 다시 로그인해야 적용된다
host$ id -nG | tr ' ' '\n' | grep -x disk
# Jetson USB 장치 권한 (ISSUE-016): 없으면 sudo 없는 실행이 Step 1에서 "ERR: could not retrieve chip ID"
# 2026-12-01 실제로는 `sudo ./initrd-flash` 로 통과했다(5장). 아래 udev 규칙은 sudo 없이 실행하고 싶을 때만
host$ echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="0955", MODE="0664", GROUP="plugdev"' | sudo tee /etc/udev/rules.d/99-jetson-plugdev.rules
host$ sudo udevadm control --reload-rules && sudo udevadm trigger --subsystem-match=usb --attr-match=idVendor=0955
host$ id -nG | tr ' ' '\n' | grep -x plugdev                  # 이미 있음 (2026-12-01 확인)
host$ stat -c '%U:%G %a %n' $(lsusb -d 0955: | awk '{printf "/dev/bus/usb/%s/%s\n",$2,substr($4,1,3)}')   # 리커버리 모드에서: root:plugdev 664
# 보드가 내보내는 USB 저장장치 자동 마운트 금지 (ISSUE-017) — 필수
host$ printf '%s\n' '# Jetson initrd-flash USB storage gadget (flashpkg, nvme0n1): no auto-mount' 'SUBSYSTEM=="block", ENV{ID_VENDOR_ID}=="1d6b", ENV{UDISKS_AUTO}="0"' | sudo tee /etc/udev/rules.d/99-jetson-initrd-flash-noauto.rules
host$ sudo udevadm control --reload-rules
```

**자동 마운트 금지 규칙은 왜 필요한가?** 위 `gsettings` 로 GNOME 자동 마운트를 끄고 Double Commander도 껐다. 그런데도 보드가 내보낸 장치가 사용자(uid 1000) 이름으로 마운트되어 initrd-flash가 두 번 실패했다(ISSUE-017). 보드의 USB 저장장치 gadget은 `ID_VENDOR_ID=1d6b`(Linux Foundation, 장치 이름 `flashpkg`)로 붙는다. udisks 클라이언트는 `UDISKS_AUTO=0` 인 장치를 자동으로 마운트하지 않는다. 스크립트가 직접 하는 `udisksctl mount` 는 영향을 받지 않는다.

**왜?**
- `initrd-flash` 는 `sudo` 없이 실행한다. Step 1에서 `tegrarcm_v2 --uid` 로 보드의 chip ID를 읽는데, 이때 일반 사용자가 USB 장치 파일을 열 수 있어야 한다. 규칙이 없으면 장치 파일이 `root:root 664` 라 열지 못한다. 1~4단계는 `sudo ./doflash.sh` 라서 이 문제가 없었다. 규칙은 NVIDIA vendor(0955) 전체에 적용한다. 그래서 RCM 부팅 뒤 플래시용 커널이 다른 product ID로 다시 붙어도 같은 권한이 적용된다(meta-tegra `Flashing-the-Jetson-Dev-Kit.md` "Avoiding sudo", plugdev 그룹).
- initrd-flash 도중 보드가 USB 저장장치로 여러 번 붙었다 떨어진다. 데스크톱이 자동으로 마운트하면 스크립트의 마운트·쓰기가 실패한다(meta-tegra 문서 Prerequisites, Ubuntu 24.04는 `gsettings` 두 개).
- `disk` 그룹이 있어야 `/dev/sdX` 를 sudo 없이 쓸 수 있다. `bmaptool` 은 스크립트가 알아서 `sudo` 로 실행한다.
- 문서의 polkit 설정(`.pkla`)은 22.04 형식이다. 24.04에서는 인증 창이 뜨면 승인한다. **24.04용 polkit 규칙은 확인하지 않았다.**

---

## 4. SSD 준비 — ⚠ SSD의 내용이 모두 지워진다

**지금 SSD에는 AVerMedia JetPack이 설치돼 있다**(ISSUE-014). 2026-12-01 사용자 결정: **백업 없이 지운다.** 다른 SSD에 쓸 때 필요하면 먼저 백업한다(예: M.2 USB 케이스에 넣어 `sudo dd if=/dev/sdX of=jetpack-ssd.img bs=4M status=progress`).

**파티션 표를 먼저 지운다.** meta-tegra 문서의 Known issues에 다음 내용이 있다. "AGX Orin에서 NVMe에 OS가 있으면 initrd-flash용 커널의 RCM 부팅 대신 NVMe의 OS가 부팅된다. 리커버리에 넣기 전에 `sgdisk /dev/nvme0n1 --clear` 로 지워라."

지우는 방법은 두 가지다.

| 방법 | 순서 |
|------|------|
| **보드에서** (권장) | ① SSD를 꽂고 부팅하면 SSD의 JetPack이 올라온다(NVMe 우선). ② `sudo sgdisk /dev/nvme0n1 --clear` ③ `sudo poweroff` |
| 호스트에서 | M.2 USB 케이스에 SSD를 넣고 `lsblk` 로 장치를 확인한 뒤 `sudo sgdisk /dev/sdX --clear`. **장치 이름을 반드시 확인한다** |

```bash
d315# lsblk -d -o NAME,SIZE,MODEL | grep nvme            # nvme0n1 915G Samsung ... 인지 확인
d315# sudo sgdisk /dev/nvme0n1 --clear
d315# sudo sgdisk -p /dev/nvme0n1 | tail -3              # 파티션 0개
d315# sudo poweroff
```

**왜 보드에서 하나?** 장치 이름이 `nvme0n1` 로 하나뿐이라 호스트 디스크를 잘못 지울 위험이 없다. 실행 중인 시스템의 디스크지만 파티션 표만 지우고 바로 끈다.

## 5. 전체 플래시 (QSPI + NVMe)

1. SSD를 꽂은 채로 리커버리 모드에 넣는다. USB 저장장치는 뺀다.
2. 플래시한다.

```bash
host$ cd $YROOT/flash/d315ao-step5-nvme
host$ lsusb -d 0955:
host$ cat /etc/udev/rules.d/99-jetson-initrd-flash-noauto.rules   # 3장(ISSUE-017): 자동 마운트 금지 규칙이 있어야 한다
host$ findmnt -rn -o SOURCE,TARGET | grep -E '^/dev/sd[b-z]'  # 보드 장치(sdX)가 마운트돼 있지 않아야 한다
host$ sudo ./initrd-flash 2>&1 | tee initrd-flash-$(date +%m%d).log   # sudo (ISSUE-016)
```

기대 단계(스크립트 `step_banner`):

```
== Step 1: Signing binaries ==
== Step 2: Boot Jetson via RCM ==
== Step 3: Sending flash sequence commands ==
Waiting for USB storage device flashpkg from ...[/dev/sdX]
== Step 4: Writing partitions on external storage device ==
Waiting for USB storage device nvme0n1 from ...[/dev/sdY]
== Step 5: Waiting for final status from device ==
Final status: SUCCESS          (실패면 FAILED — init-flash.sh가 /flashpkg/status에 쓴다)
Successfully finished at ...
```

끝나면 보드가 스스로 재부팅한다. 보드 쪽 로그는 `device-logs-<날짜>/`, 호스트 로그는 `log.initrd-flash.<날짜>` 에 남는다.

**왜?**
- 보드에 보내는 명령 순서는 `generate_flash_package` 가 만든다: `bootloader` → `extra-pre-wipe` → `erase-mmc` → `export-devices nvme0n1` → `extra` → `reboot`.
- `bootloader` 는 QSPI를 쓴다(`bootloader_staging/partitions.conf`). `export-devices` 는 NVMe를 호스트로 내보낸다.

**주의 — USB 장치 모드:** meta-tegra 문서는 커널 DTB의 `usb2-0` 이 `otg` 여야 한다고 적는다. D315 DTB는 **`peripheral`** 이다(REPORT-003). 플래시용 커널은 USB 장치 컨트롤러(`3550000.usb`)로 gadget을 만든다. 4단계에서 이 컨트롤러가 정상으로 올라왔으므로 동작할 것으로 보지만, **Step 3에서 `flashpkg` 장치가 나타나지 않으면 이것을 먼저 의심한다**(7장).

## 6. 파티션별 플래시 (UEFI, 커널 DTB, 커널, rootfs)

> **2026-12-01 정정 ([ISSUE-015](../sdk-debugging/ISSUE-015_step5_partition_flash_uefi_kernel_missing.md)):** 처음 판의 6장은 rootfs 위주였다. UEFI는 `write` 명령 하나만 있었고, 커널은 따로 다루지 않았다. 커널 DTB는 `A/B_kernel-dtb` 에 `dd` 하라고 적었다(옛 D). 확인해 보니 **이 빌드는 그 파티션을 부팅에 쓰지 않는다.** 커널 DTB는 UEFI 이미지에 붙어 QSPI에 들어간다(6.0). 그래서 6장을 다시 썼다.

### 6.0 부팅에 실제로 쓰이는 위치 (호스트에서 확인, 2026-12-01)

| 구성요소 | 부팅에 쓰이는 곳 | 그 안의 내용 | 빌드 산출물(deploy) |
|---------|------------------|--------------|---------------------|
| **UEFI** | QSPI `A/B_cpu-bootloader` | `uefi_t23x_general.bin` + **커널 DTB(D315)** + `L4TConfiguration.dtbo`(부팅 순서). 플래시할 때 tegraflash가 붙이고 서명한다(`uefi_t23x_general_with_dtb_aligned_blob_w_bin_sigheader.bin.encrypt`) | `uefi_t23x_general.bin`, `L4TConfiguration.dtbo`, D315 DTB |
| 부트체인(MB1 pinmux/GPIO 등) | QSPI `A/B_MB1_BCT` 외 | 플래시할 때 생성 | 3단계 dtsi |
| DCE 펌웨어 | QSPI `A/B_dce-fw` | DCE 펌웨어 + 커널 DTB | |
| **커널 + initrd** | NVMe `APP` 의 **`/boot/Image`, `/boot/initrd`** (`/boot/extlinux/extlinux.conf` 가 가리킴) | — | `Image`, `tegra-minimal-initramfs-d315ao-agx-orin-32gb.cpio.gz` |
| (대체 경로) 커널 | NVMe `A/B_kernel` | `boot.img` (Android boot image: 위와 같은 Image + initrd) | `boot.img` (패키지 안) |
| (쓰이지 않음) | NVMe `A/B_kernel-dtb` | `kernel_…-nv-d315.dtb` | |

호스트에서 확인한 내용:

- rootfs의 `/boot/Image` 와 `/boot/initrd` 는 deploy의 `Image`, `tegra-minimal-initramfs-…cpio.gz` 와 sha256이 같다.
- 서명된 UEFI에는 `AVerMedia D315`(커널 DTB의 model)와 `nvme,emmc,usb,sd,ufs`(부팅 순서)가 들어 있다. 원본 `uefi_t23x_general.bin` 에는 둘 다 없다.

직접 확인하는 명령은 다음과 같다. **패키지 사본에서 실행한다.** 플래시 디렉터리에서 실행하면 `signed/` 등 파일이 생겨 섞인다.

```bash
host$ mkdir -p $YROOT/flash/d315ao-step5-check && cd $YROOT/flash/d315ao-step5-check && tar -xf $D/core-image-base-d315ao-agx-orin-32gb.rootfs.tegraflash.tar.gz
host$ debugfs -R 'cat /boot/extlinux/extlinux.conf' core-image-base.ext4 2>/dev/null | grep -E 'LINUX|INITRD|FDT'
host$ BOARDID=3701 FAB=TS4 BOARDSKU=0004 BOARDREV=C.0 CHIPREV=0 ./doflash.sh --no-flash --sign > sign.log 2>&1; echo rc=$?    # 서명만(보드 불필요)
host$ grep -E 'cpu-bootloader|dce-fw' flash.idx | cut -d, -f2,5
host$ grep -a -c 'AVerMedia D315' signed/uefi_t23x_general_with_dtb_aligned_blob_w_bin_sigheader.bin.encrypt
```

기대 결과:

- extlinux: `LINUX /boot/Image`, `INITRD /boot/initrd` 가 있고 `FDT` 줄은 없다.
- `rc=0`
- `A/B_cpu-bootloader` 의 파일은 `uefi_t23x_general_with_dtb_aligned_blob_w_bin_sigheader.bin.encrypt` 이다.
- `grep -c` 결과는 `1` 이다.

**왜 이렇게 되나?**

- meta-tegra 기본값이 `UBOOT_EXTLINUX = "1"` 이다(`conf/machine/include/tegra-common.inc:79`). 그래서 L4TLauncher(ESP의 EFI 앱)가 rootfs의 `extlinux.conf` 를 읽고 `/boot/Image` 로 부팅한다.
- `UBOOT_EXTLINUX_FDT ??= ""` 라서 extlinux에 `FDT` 줄이 없다. meta-tegra 문서(`docs/extlinux.conf-support.md`)는 이 경우를 이렇게 설명한다. "`kernel-dtb` 파티션은 무시되고, 커널 DTB는 **UEFI 이미지에 붙은 DTB**를 쓴다. 그래서 tegraflash나 capsule로 UEFI를 바꿀 때만 바뀐다."
- 붙이는 과정은 다음과 같다.
  1. `tegra-flash-helper.sh` 가 `--bldtb $TBCDTB_FILE --concat_cpubl_bldtb --cpubl uefi_t23x_general.bin` 을 넘긴다. `TBCDTB_FILE` 은 `flashvars` 의 `@DTBFILE@` 로 D315 DTB다.
  2. `tegraflash_internal.py` 의 `concatenate_cpubl_bldtb()` 가 UEFI 뒤에 DTB를 붙인다.
  3. `tegraflash_concat_overlay_dtb()` 가 `L4TConfiguration.dtbo` 를 덧붙인다.
- `A/B_kernel` 은 L4TLauncher가 `extlinux.conf` 를 읽지 못할 때 쓰는 대체 경로다. 이 설명은 NVIDIA L4TLauncher 동작에 따른 것이고, **보드에서는 확인하지 않았다.**

### 6.1 무엇을 바꿨을 때 어떤 방법을 쓰나

| 바꾼 것 | 방법 | 쓰는 곳 | 확인 상태 |
|---------|------|---------|-----------|
| **UEFI, 부팅 순서, 커널 DTB**, MB1 pinmux 등 부트체인 | **C. `./doflash.sh --spi-only`** (6.4) | QSPI 전체(61개). NVMe·eMMC는 건드리지 않음 | meta-tegra 공식 옵션. 호스트 dry-run ✅, 보드 미확인 |
| **커널(Image + initrd)** | **D. 보드에서 `/boot` 파일 교체** (6.5) | NVMe `APP` 의 `/boot` | 보드 미확인 |
| rootfs (커널 포함) | A. `./initrd-flash --skip-bootloader` (6.2) | NVMe 전체 | ✅ 보드 확인 (2026-12-01, ISSUE-018) |
| rootfs, SSD를 호스트에 연결할 수 있을 때 | B. `./doexternal.sh /dev/sdX` (6.3) | NVMe 전체 | 미확인 |
| 여러 가지 / 확실하지 않음 | 5장 전체 플래시 | QSPI + NVMe | |

**새 빌드의 파일은 어디서 가져오나?**

- C와 A/B는 **새 tegraflash 패키지를 새 디렉터리에 풀어** 그 디렉터리에서 실행한다. `bitbake core-image-base` 를 한 뒤 1.3과 같은 방법으로 푼다. UEFI·DTB 결합과 서명은 플래시할 때 하므로, 패키지 안의 원본 파일만 새것이면 된다.
- D는 deploy 디렉터리의 `Image` 와 `tegra-minimal-initramfs-…cpio.gz` 를 쓴다.

### 6.2 A — NVMe만 다시 쓰기

```bash
d315# sgdisk /dev/nvme0n1 --clear && poweroff                 # 4장과 같은 이유(Known issues)
host$ ./initrd-flash --skip-bootloader 2>&1 | tee initrd-flash-skipbl-$(date +%m%d).log
```

**왜?** `--skip-bootloader` 는 명령 순서에서 `bootloader` 만 뺀다(`initrd-flash.sh:379`). meta-tegra 문서는 "지금 빌드와 같은 부트 파티션을 이미 한 번 쓴 경우에만 쓰라"고 한다. MB1 pinmux, UEFI, 부팅 순서, 커널 DTB를 바꾼 빌드라면 A와 C를 함께 쓰거나 5장(전체)을 쓴다.

### 6.3 B — 호스트에서 SSD에 직접

```bash
host$ lsblk -d -o NAME,SIZE,MODEL,TRAN                       # USB 케이스의 SSD가 sdX인지 확인
host$ ./doexternal.sh /dev/sdX
```

**왜?** `doexternal.sh` 는 `tegra-flash-helper.sh --sdcard --external-device external-flash.xml.in ...` 를 부른다. 그래서 2.1의 NVMe 레이아웃 전체를 그 블록 장치에 쓴다. SD카드 이미지를 만드는 경로와 같다. QSPI는 건드리지 않으므로 **부트체인이 이미 5장으로 한 번 쓰여 있어야 한다.** 장치 이름을 잘못 주면 호스트 디스크를 덮어쓴다.

### 6.4 C — UEFI · 커널 DTB · 부트체인: `--spi-only`

1. 보드를 리커버리 모드에 넣는다. SSD는 꽂아 둔 채로 둔다.
2. 플래시한다.

```bash
host$ cd <새 패키지를 푼 디렉터리>                        # 예: $YROOT/flash/d315ao-step5-nvme
host$ lsusb -d 0955:
host$ ./doflash.sh --spi-only 2>&1 | tee doflash-spi-$(date +%m%d).log
host$ grep -E 'Kernel DTB used|Flashing completed|sku\(' doflash-spi-*.log
```

보드 확인(재부팅 후):

```bash
d315# tr -d '\0' < /proc/device-tree/model; echo             # 커널 DTB가 바뀌었는지
d315# findmnt -n -o SOURCE /                                 # 여전히 /dev/nvme0n1p1 (NVMe를 건드리지 않음)
```

**왜 이 방법인가?**

- `--spi-only` 는 `tegra-flash-helper.sh` 에서 `nvflashxmlparse --extract -t boot` 로 레이아웃의 **QSPI 장치만** 남기고 `flash;reboot` 를 실행한다.
- 호스트 dry-run(`--spi-only --no-flash`, 보드 ID 환경변수 지정)으로 확인한 결과는 다음과 같다.
  - `flash.xml` 의 장치는 `spi` 1개뿐이고 파티션은 61개다.
  - `A_cpu-bootloader`, `A_MB1_BCT`, `A_dce-fw` 가 들어 있다.
  - 명령은 `--cmd "flash;reboot"` 다.
- meta-tegra 문서(`Flashing-the-Jetson-Dev-Kit.md`)는 이 옵션을 "SD카드 개발킷에서 SPI의 부트 파티션만 쓸 때" 쓰라고 소개한다. NVMe rootfs인 이 보드도 같은 구조다. 부트체인은 QSPI에, rootfs는 외장 장치에 있다.
- 커널 DTB는 UEFI에 붙는다(6.0). 그래서 **커널 DTB만 바꿨어도 이 방법을 쓴다.** `MB1_BCT`, `MEM_BCT`, `BCT` 처럼 플래시할 때 생성되는 파티션도 함께 다시 만들어진다.
- 옛 C(`write <파티션> <파일>`)보다 이 방법이 낫다. A/B 슬롯과 서명된 파일 이름을 직접 맞출 필요가 없다.
- SSD는 꽂아 둬도 된다. meta-tegra Known issues("NVMe의 OS가 대신 부팅된다")는 리눅스 커널을 RCM으로 올리는 initrd-flash 이야기다. 4단계에서도 SSD에 JetPack이 있는 상태로 `doflash.sh` 가 성공했다(ISSUE-014).

**주의:**

- 보드에서 확인하지 않았다.
- QSPI가 실패해도 리커버리(RCM)는 BootROM 기능이라 남는다. 그래서 5장이나 이 방법으로 다시 쓸 수 있다.

### 6.5 D — 커널(Image + initrd): 보드에서 `/boot` 교체

```bash
host$ D=$YROOT/build-docker-d315ao-nvme/tmp/deploy/images/d315ao-agx-orin-32gb
host$ strings $D/Image | grep -m1 '^Linux version'          # 새 커널의 버전과 빌드 시각
host$ scp $D/Image root@<D315AO_IP>:/boot/Image.new
host$ scp $D/tegra-minimal-initramfs-d315ao-agx-orin-32gb.cpio.gz root@<D315AO_IP>:/boot/initrd.new
d315# cd /boot && cp Image Image.bak && cp initrd initrd.bak
d315# mv Image.new Image && mv initrd.new initrd && sync && reboot
d315# uname -rv                                              # 재부팅 후: 위 'Linux version' 과 같은지
```

**왜?**

- 6.0에서 본 대로 커널과 initrd는 rootfs의 `/boot` 에서 읽는다. 그래서 파일만 바꾸면 된다. 리커버리 모드도 플래시도 필요 없다.
- `.new` 로 받은 뒤 `mv` 하는 이유가 있다. 전송이 중간에 끊겨도 부팅 파일이 반쯤 쓰인 상태로 남지 않는다.
- `.bak` 을 남기는 이유는 되돌리기 위해서다. 새 커널로 부팅하지 못하면 다음 중 하나로 되돌린다.
  - L4TLauncher가 `A/B_kernel`(`boot.img`, 옛 커널)로 넘어가는지 본다(⚠ 미확인).
  - 6.2(A)로 NVMe를 다시 쓴다.
- initrd도 함께 바꾸는 이유가 있다. initrd 안에 커널 모듈 8개가 들어 있다(`cpio -it | grep -c .ko`). 그래서 커널과 버전이 맞아야 한다.

**제한:**

- **커널 버전 문자열(`uname -r`)이나 모듈이 바뀐 빌드라면** rootfs의 `/lib/modules/<버전>`(지금 48개 패키지)도 바뀌어야 한다. 이때는 D가 아니라 6.2(A)로 rootfs 전체를 쓴다. D는 같은 버전에서 커널 코드나 설정만 고친 경우에 맞다.
- 이 방법은 `A/B_kernel`(`boot.img`)을 바꾸지 않는다. 대체 경로까지 맞추려면 A나 5장을 쓴다.
- 보드에서 확인하지 않았다.

### 6.6 쓰지 않는 방법 (처음 판에서 바꿈)

| 처음 판 | 왜 바꿨나 |
|---------|-----------|
| 옛 C `./doflash.sh -c "write A_cpu-bootloader uefi_t23x_general_with_dtb.bin; ..."` | `uefi_t23x_general_with_dtb.bin` 은 패키지에 없다. 플래시할 때 만들어지고 서명된다. 실제로 쓰이는 파일은 `…_with_dtb_aligned_blob_w_bin_sigheader.bin.encrypt` 다. 6.4(C, `--spi-only`)가 이 과정을 공식 경로로 처리한다 |
| 옛 D `dd … of=/dev/disk/by-partlabel/A_kernel-dtb` | `A/B_kernel-dtb` 는 이 빌드에서 부팅에 쓰이지 않는다(6.0). 써도 커널 DTB가 바뀌지 않는다 |

## 7. 보드 검증

```bash
d315# hostname; findmnt -n -o SOURCE /; uname -r; tr -d '\0' < /proc/device-tree/model; echo
d315# lsblk -o NAME,SIZE,PARTLABEL /dev/nvme0n1 /dev/mmcblk0
d315# dmesg | grep -E '14160000.pcie|nvme' | head
d315# systemctl --failed; nvpmodel -q; lsusb -t
d315# df -h /
```

| 항목 | 기대 |
|------|------|
| rootfs | **`/dev/nvme0n1p1`**, hostname `d315ao-agx-orin-32gb`, 커널 `5.15.199-l4t-r36.5...` |
| model | `NVIDIA Jetson AGX Orin 32GB - AVerMedia D315` |
| C4 | `14160000.pcie: Link up`, `nvme0n1` 이 보인다 |
| `df -h /` | 2026-12-01 결과: **27G** (파티션은 약 952G, ext4는 이미지 크기 28 GiB 그대로). 이미지에 `resize2fs` 가 없으므로 `/usr/lib/systemd/systemd-growfs /` 로 늘린다([ISSUE-018](../sdk-debugging/ISSUE-018_step5_rootfs_not_grown_27g.md)). **20261201051647 이후 패키지**는 fstab의 `x-systemd.growfs` 로 첫 부팅 때 자동으로 늘어난다 → ✅ 2026-12-01 **893G** (952.4 GiB에서 inode table 6.25%를 뺀 값, ISSUE-018 5장) |
| eMMC | 지워져 있다(파티션 없음 또는 빈 파티션) |
| 나머지 | 4단계와 같다(USB 호스트, `MODE_30W`) |

**왜?** C4 `Link up` 과 NVMe rootfs 부팅이 함께 되면 "D315 pinmux + D315 DTB" 조합에서 NVMe가 동작한다는 판정이 된다(ISSUE-006에서 남은 확인).

## 8. 트러블슈팅

| 증상 | 확인 |
|------|------|
| Step 2 후 NVMe의 옛 OS가 부팅됨 | 4장의 `sgdisk --clear` 를 하지 않았다. 다시 지우고 리커버리부터 |
| Step 3 `Waiting for USB storage device flashpkg` 에서 멈춤 | 시리얼 콘솔에서 플래시용 커널이 떴는지 본다. 떴는데 gadget이 안 보이면 D315 DTB의 USB2-0 `peripheral` 모드를 의심한다(5장 주의). 호스트 `dmesg -w` 로 USB 장치가 붙는지 본다 |
| 쓰기 중 "mount"/"busy" 오류, `ERR: partprobe failed`, `Device /dev/sdX10 is mounted`, `AlreadyMounted` / `could not mount USB storage` | 보드 장치가 자동 마운트됐다. 3장의 **자동 마운트 금지 udev 규칙**을 확인한다(ISSUE-017). 재시도 전 처리는 ISSUE-017 3장 |
| `Final status` 가 실패 | `device-logs-<날짜>/` 의 보드 로그를 보존하고 기록 |
| 커널 DTB를 바꿨는데 `/proc/device-tree/model` 등이 그대로 | `A/B_kernel-dtb` 나 rootfs만 썼다. 커널 DTB는 UEFI(QSPI)에 붙는다. 6.4(`--spi-only`)로 쓴다 |
| 6.5(커널 교체) 후 부팅하지 못함 | 시리얼 콘솔에서 L4TLauncher 메시지를 본다. 6.2(A)로 NVMe를 다시 쓰면 `/boot` 가 빌드 상태로 돌아간다 |

## 9. 되돌리기

| 상태           | 방법                                                                                                                                                                                       |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| eMMC 부팅(4단계) | **먼저 NVMe를 부팅할 수 없게 만든다**(`sgdisk /dev/nvme0n1 --clear` 또는 SSD 제거). 부팅 순서가 `nvme,emmc` 라서 NVMe가 살아 있으면 eMMC를 구워도 NVMe로 부팅한다. 그다음 `cd $YROOT/flash/d315ao-step4-dtb && sudo ./doflash.sh` |
| 3단계 / 1단계    | 같은 방법으로 `d315ao-step3-pinmux`, `d315ao-step1-emmc`                                                                                                                                       |