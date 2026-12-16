---
title:
source:
author:
published:
created: 2025-09-07
description:
tags:
---
현재 상태

- 프로젝트 문서와 레이어에서 기존 RAUC, SWUpdate, hawkBit 작업은 찾지 못했습니다(OTA 언급만 있습니다).
- 부트 펌웨어(QSPI)는 이미 A/B입니다. rootfs는 APP 하나뿐입니다.
- meta-tegra에서 USE_REDUNDANT_FLASH_LAYOUT = "1"로 rootfs A/B를 켤 수 있습니다. 슬롯 크기가 절반이 되고(NX는 약 59GB → 29.5GB) 다시 플래시해야 합니다.

1. 요구사항 확정: 업데이트 대상(rootfs, 부트 펌웨어, 앱), 보존할 데이터, 서명, 오프라인 USB 업데이트 여부
	1. 대상: rootfs, 리눅스 커널, QSPI-NOR 영역 부트 펌웨어
	2. 방식: Full update와 delta update ( 증분 업데이트 ) 두 가지 다 지원
	3. 파티션 구성: - OverlayFS 기반의 Read-Only Rootfs​, 데이터 파티션 격리, Rootfs A/B 파티션 구조
	4. 여기서 말하는 '서명'은 무슨 요구사항을 말하는 거야?
	5. 오프라인 usb 업데이트 필요함.
2. rootfs A/B 이미지 빌드, 데이터 보존 영역 결정
3. PC에 hawkBit 설치(Docker)
4. SWUpdate 통합(hawkBit 연동 suricatta 내장)
5. RAUC 통합(rauc-hawkbit-updater 별도)