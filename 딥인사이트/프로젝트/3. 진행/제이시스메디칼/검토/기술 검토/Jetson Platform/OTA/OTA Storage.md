---
title:
source:
author:
published:
created: 2025-09-07
description:
tags:
---
그런데 왜 OverlayFS를 겹치나

읽기 전용 rootfs만 쓰면 /etc, /var, /home처럼 앱과 시스템이 쓰는 경로가 오류를 냅니다. OverlayFS는 읽기 전용 rootfs(lower) 위에 쓰기 계층(upper)을 겹쳐, 프로그램에는 쓰기가 되는 것처럼 보이게 합니다. 변경분은 upper에만 쌓이고 rootfs는 그대로입니다. upper를 지우면 출고 상태로 돌아갑니다.

upper를 어디에 두느냐가 다음 선택입니다.
- data 파티션: 재부팅 뒤에도 변경이 남습니다. <font color="#de7802">대신 OTA 뒤에 옛 upper가 새 이미지의 설정을 가릴 수 있어서, OTA 때 upper를 비울지 남길지 정책이 필요합니다.</font> 일반적인 주의이고 이 보드에서 확인한 것은 아닙니다.
- tmpfs(메모리): 재부팅하면 사라집니다. 가장 단순하고 안전하지만 남겨야 할 설정과 로그는 따로 data로 보내야 합니다.

---

