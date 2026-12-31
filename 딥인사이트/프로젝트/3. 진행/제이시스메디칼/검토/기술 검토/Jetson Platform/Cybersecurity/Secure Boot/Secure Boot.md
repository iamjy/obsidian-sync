---
title:
source:
author:
published:
created: 2025-09-07
description:
tags:
---
- Gemini의 응답 요약 : `dm-verity`는 읽기 전용 블록 디바이스의 무결성을 <font color="#de7802">머클 트리(Merkle Tree)</font>로 실시간 검증하는 리눅스 커널 기능이며, Jetson NVMe 환경에서는 Secure Boot(`initrd` 서명)·A/B 롤백 연계 및 알려진 `tegra-se-sha256` 버그 회피가 핵심입니다.

---

`dm-verity`(Device-Mapper Verity)는 리눅스 커널의 Device-Mapper 프레임워크를 이용해 **블록 디바이스의 무결성(변조 여부)을 읽기 시점에 실시간으로 검증**하는 기능입니다. 디스크 내용을 숨기는 암호화(`dm-crypt`/LUKS)와 달리, **파일시스템이 단 1비트라도 변조되거나 손상되었을 때 이를 즉시 탐지하고 차단**하는 것이 목적입니다.

---

커널이 NVMe에서 특정 4KB 블록을 읽을 때마다, 해당 블록부터 Root Hash까지의 경로만 실시간 검증(On-the-fly)합니다. 덕분에 수십 GB 크기의 NVMe RootFS라도 부팅 지연이 매우 적으며, 한 번 검증된 블록은 페이지 캐시에 유지됩니다.

---

세 보드 모두 <font color="#de7802">/dev/mapper/control</font>이 있고 <font color="#de7802">device-mapper</font>가 <font color="#de7802">/proc/devices</font>에 등록되어 있습니다.

---

❯ 암호화 가속기 모듈의 우선 순위를 조정하는게 좋을까? 아님 tegra-se를 아예 비활성화하는게 나을까?

질문부터 답하겠습니다. 결론은 우선순위를 조정하는 것보다 tegra-se를 비활성화하는 쪽이 낫습니다. 이유는 이렇습니다.

- 우선순위 조정은 이 커널에서는 못 합니다.
  - 우선순위 300은 드라이버가 등록할 때 코드에 박혀 있습니다. 모듈 인자나 /sys로 바꿀 수 없습니다.
  - 실행 중에 바꾸는 길(crypto_user 넷링크)은 <font color="#de7802">CONFIG_CRYPTO_USER</font>가 꺼져 있어서 없습니다. 보드 /proc/config.gz에서 이 줄이 안 나왔습니다.
  - 고치려면 드라이버 소스를 패치해 빌드해야 하는데, 이는 NVIDIA 모듈을 직접 유지보수하는 비용입니다.
- <font color="#c00000">우선순위를 낮춰도 위험은 남습니다. 이 드라이버는 해시 결과 자체가 틀립니다(ISSUE-050)</font>. 낮춰서 sha256-ce가 먼저 선택되더라도 드라이버가 올라와 있으면 이름으로 지정하는 사용자가 쓸 가능성이 남습니다. 지금 이미지에서는 쓰는 곳이 없었지만(사용 수 0, 참조 0) 앞으로 추가될 기능이 같은 오류를 만날 수 있습니다.
- 비활성화 방식은 세 가지가 있고 권장 순서는 다음과 같습니다.
  a. 디바이스 트리 노드 비활성(권장).
     - /bus@0/host1x@13e00000/crypto@15820000(aes)과 crypto@15840000(hash) 두 노드를 끕니다. 이미지에 이미 D315AO_KERNEL_DTB_DISABLE 메커니즘이 있어서 새 코드를 만들지 않아도 됩니다. 드라이버가 아예 붙지 않아 모듈이 로드돼도 알고리즘이 등록되지 않습니다.
     - 단 이 노드를 끈 시험은 아직 하지 않았고, OP-TEE 같은 다른 구성요소가 같은 SE 하드웨어를 쓰는지도 확인하지 않았습니다.
  b. modprobe.d에 install tegra_se /bin/false. 가장 작고 되돌리기 쉽지만, 모듈이 장치 트리 modalias로 자동 로드되는 경로와 initrd 시점을 확인해야 합니다.
  c. 커널 설정 CONFIG_CRYPTO_DEV_TEGRA 끄기. 확실하지만 커널 레시피를 바꿔야 하고 다른 기능 영향 조사가 필요합니다.

---

<font color="#c00000">CE가 느린 것이 아니라, CPU 클럭이 낮고 한 코어의 CE 속도가 NVMe 속도보다 낮은 것이 원인입니다</font>. 비CE(소프트웨어)와의 차이는 같은 CPU의 순수 해시 속도로는 측정했지만, 커널 verity에서의 직접 측정은 못 했습니다.

---

![[Pasted image 20261231161431.png]]

설계에 주는 결론

1. verity 열기를 얹기 좋은 구조입니다. initrd가 슬롯을 이미 읽으므로, 루트 장치가 정해진 직후 마운트 전에 veritysetup open을 넣고 /dev/mapper/…를 마운트하면 됩니다.
2. initrd에 veritysetup과 라이브러리를 넣어야 합니다. S0에서 만든 cryptsetup 패키지를 쓰면 됩니다. initrd에는 udev가 없어서 ISSUE-049(dm용 udev 규칙이 없어 veritysetup open이 멈춤)와 같은 문제를 피하는 처리가 필요합니다.
3. 빌드 순서 문제가 새로 드러났습니다. <font color="#de7802">boot.img는 rootfs 이미지보다 먼저 만들어지는데, 루트 해시는 rootfs 이미지와 해시 트리가 완성돼야 알 수 있습니다. 그래서 rootfs 완성 뒤에 루트 해시를 계산하고 boot.img를 다시 만들어 서명하는 후처리 단계가 필요합니다</font>. 이 BSP에는 없고 S5a에서 만들어야 합니다.
4. A/B 짝 맞추기: 지금은 같은 이미지가 두 슬롯에 들어가므로 두 boot.img가 같아도 됩니다. <font color="#de7802">OTA로 한쪽만 바꿀 때는 그 슬롯의 boot.img도 새 루트 해시로 다시 써야 합니다</font>.

---

