---
title:
source:
author:
published:
created: 2025-09-07
description:
tags:
---
GICv2m은 PCIe 장치가 보낸 MSI를 개별 GIC SPI로 연결하는 역할을 합니다. 목적은 CPU0에 몰렸던 NVMe 완료 인터럽트를 벡터별로 다른 CPU에 배치할 수 있게 하는 것입니다.

### 2. 배경 지식: MSI, SPI, CPU affinity는 서로 다른 개념

- MSI/MSI-X는 PCIe 장치가 인터럽트를 알리는 방법입니다. 장치가 전용 핀을 올리는 대신, 지정된 주소에 지정된 값을 쓰면 그 쓰기가 인터럽트 신호로 해석됩니다. MSI-X는 장치가 여러 벡터를 독립적으로 설정할 수 있게 합니다. NVMe는 제출 큐에 들어온 명령을 처리하고 완료 큐에 결과를 남깁니다. MSI-X는 CPU에 그 완료를 알리는 수단이지, 완료 데이터 자체가 아닙니다.
- SPI는 GIC에서의 하드웨어 인터럽트 유형입니다. 여기서 SPI는 _Shared Peripheral Interrupt_이며, 직렬 통신의 SPI 버스와 무관합니다. GICv2m은 할당된 MSI 벡터를 개별 SPI에 연결합니다. 이 SPI의 하드웨어 번호와 Linux가 표시하는 IRQ 번호도 같은 번호 체계가 아닙니다.
- IRQ affinity는 그 인터럽트를 어느 CPU가 처리할지에 관한 속성입니다. 기존 DesignWare 드라이버도 Linux에 여러 MSI 벡터를 보여 줄 수 있지만, 이 커널의 기본 경로에서는 컨트롤러의 하나의 상위 MSI IRQ로 받은 뒤 소프트웨어가 벡터를 나눕니다. `dw_pci_msi_set_affinity()`는 벡터별 요청에 `-EINVAL`을 반환합니다. 반면 GICv2m은 벡터별 affinity 요청을 부모 GIC에 위임합니다. 즉, 벡터가 여러 개 보이는 것과 그 벡터들을 CPU별로 라우팅할 수 있는 것은 다릅니다.
