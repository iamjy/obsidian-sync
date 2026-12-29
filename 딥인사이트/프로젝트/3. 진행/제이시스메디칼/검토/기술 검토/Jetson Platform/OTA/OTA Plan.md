# OTA 계획 — RAUC와 SWUpdate 비교, hawkBit 서버

| 항목  | 내용                                                                          |
| --- | --------------------------------------------------------------------------- |
| 작성일 | 2026-12-18                                                                  |
| 상태  | **계획 단계. 구현·시험은 시작하지 않았다.** 이 저장소에는 `meta-rauc`, `meta-swupdate`가 없다(검색 확인) |
| 대상  | D315AO(AGX Orin 32GB·64GB), D133S(Orin NX 16GB·Nano 8GB). D131S는 보류         |
| 후보  | RAUC, SWUpdate. 서버는 개발 PC의 hawkBit                                          |

## 1. 요구사항

| # | 요구 | 단계 |
|---|------|------|
| R1 | 갱신 대상: rootfs, Linux 커널, QSPI-NOR 부트 펌웨어 | 3, 4 |
| R2 | 전체(Full) 갱신과 차분(Delta) 갱신 | Full 3, Delta 4 |
| R3 | rootfs 읽기 전용(OverlayFS), 데이터 파티션 분리, rootfs A/B | 3 |
| R4 | USB 메모리로 오프라인 갱신 | 3 |
| R5 | 패키지 서명, Secure Boot **필수**. 지금은 준비가 안 되어 마지막에 한다 | 5 |

R5를 뒤로 미루는 대신, **사이버보안 절차 없이 다운로드 경로부터 확인**한다(사용자 결정, 2026-12-17). 서명 없는 경로는 시험실 안에서만 쓰고 제품에는 넣지 않는다.

## 2. 이 저장소에서 확인한 사실

| 사실                                                                                                                                                                              | 근거                                                              |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| `meta-rauc`, `meta-swupdate`, hawkBit 관련 레시피·문서가 없다                                                                                                                             | `meta-avermedia`, `sdk-*`, `meta-tegra`, `meta-openembedded` 검색 |
| meta-tegra가 rootfs A/B를 지원한다: `USE_REDUNDANT_FLASH_LAYOUT = "1"`                                                                                                                | `meta-tegra/docs/Redundant-Rootfs-A-B-Partition-Support.md`     |
| A/B를 켜면 rootfs 파티션 크기(`ROOTFSPART_SIZE`)가 **절반**이 된다                                                                                                                            | 같은 문서                                                           |
| UEFI 캡슐 갱신과 A/B를 함께 쓰면 rootfs, 커널, DTB가 부트 슬롯과 같이 바뀐다. 갱신 도구(swupdate, rauc, mender 등)는 커널·DTB·rootfs 파티션을 쓸 수 있어야 한다                                                           | 같은 문서                                                           |
| 캡슐에는 하위 버전 거부(`LowestSupportedVersion`)가 있다. `TEGRA_UEFI_LOWEST_SUPPORTED_VERSION`으로 풀 수 있다                                                                                     | `docs/UEFI-Capsule-Update.md`                                   |
| 캡슐 레시피(`tegra-uefi-capsules`)가 부트 펌웨어(BUP) 캡슐을 만든다                                                                                                                              | `recipes-bsp/uefi/tegra-uefi-capsules_36.5.0.bb`                |
| **P3768 캐리어의 Orin NX 16GB는 NVIDIA의 A/B 레이아웃이 없다** (`flash_l4t_external.xml` 사용, `HAS_REDUNDANT_PARTITION_LAYOUT_EXTERNAL = "0"`). 직접 만든 레이아웃이 필요하고 알려진 문제(discussion #1286)가 있다 | 같은 문서 "Limitations"                                             |
| rootfs는 첫 부팅에 NVMe 전체(893G)로 자동 확장된다                                                                                                                                            | ISSUE-018. A/B와 데이터 분리에는 고정 크기 레이아웃이 필요하다                       |

## 3. 가장 큰 변수

1. **D133S(Orin NX)에서 A/B를 쓰려면 파티션 레이아웃을 직접 만들어야 한다.** AGX Orin(D315AO)의 NVMe 레이아웃에 A/B가 있는지는 **아직 확인하지 않았다**(meta-tegra 문서에는 AGX 항목이 없다). 시험 보드를 정하기 전에 확인한다.
2. **디스크 배치를 먼저 정해야 한다.** rootfs A, rootfs B, 데이터(읽고 쓰기), OverlayFS 상위 계층의 크기. 지금의 "첫 부팅에 전체 확장"은 쓸 수 없다.
3. **Delta는 둘 다 검증 전이다.** 후보별로 지원 방식과 Tegra에서의 동작을 시험으로 확인한다.
4. **QSPI 부트 펌웨어는 캡슐 방식이고 Full만 가능하다.** Delta 대상은 rootfs(와 커널)로 한정된다. 전원 차단 시험은 QSPI 쪽이 가장 위험하다.
5. **서명은 RAUC에서 끌 수 없다**(알려진 동작, 이 저장소에서는 미검증). RAUC로 가면 처음부터 개발용 키가 필요하다.

## 4. 비교 기준

각 항목을 시험으로 채운다. "확인 방법"을 지키고 결과 칸에는 실제로 본 것만 적는다.

| 기준 | 확인 방법 | RAUC | SWUpdate |
|------|-----------|------|----------|
| Yocto 레이어가 scarthgap에서 빌드되는가 | 레이어 추가 후 이미지 빌드 | | |
| Tegra 슬롯 전환(`nvbootctrl`/UEFI)과 연결하는 비용 | 부트 슬롯 전환 시험 | | |
| hawkBit 연동 방식과 설정량 | PC hawkBit에서 장치 등록, 배포 | | |
| 갱신 대상 쓰기: rootfs, 커널, DTB, QSPI | 대상별 갱신 후 부팅 | | |
| Full 갱신 소요 시간과 패키지 크기 | 같은 이미지로 측정 | | |
| Delta 지원과 크기 | rootfs 일부 변경 후 차분 크기 측정 | | |
| 전원 차단 복구 | 쓰는 도중 전원 차단 후 부팅 | | |
| USB 오프라인 갱신 | USB 연결만으로 갱신 | | |
| OverlayFS 읽기 전용 rootfs와의 궁합 | 읽기 전용 상태에서 갱신 | | |
| 서명 적용 비용(5단계) | 서명 켜고 갱신 | | |

참고로 알려진 차이(일반 지식, **이 저장소에서 검증하지 않았다**): RAUC는 서명이 항상 있는 단일 번들 방식이고 hawkBit은 별도 클라이언트로 연결한다. SWUpdate는 설명 파일 방식으로 hawkBit 연동(suricatta)이 내장이고 서명은 선택이다. Delta는 두 도구가 서로 다른 방식을 쓴다고 알려져 있어 시험으로 확인한다.

## 5. 단계

| 단계 | 내용 | 끝났다고 보는 기준 |
|------|------|--------------------|
| 0 | 시험 보드 결정, 디스크 배치 확정, 후보 레이어 추가 가능 여부 확인 | 보드와 파티션 크기가 문서에 적힘 |
| 1 | PC에 hawkBit 설치, 보드가 서버에서 파일을 **내려받는 경로** 확인(서명·Secure Boot 없음) | 보드가 hawkBit 배포를 받아 파일을 저장 |
| 2 | 중단 후 이어받기: 받는 도중 네트워크·전원을 끊고 다시 받는다 | 이어받기 성공, 깨진 파일은 거부 |
| 3 | rootfs A/B Full 갱신 + 데이터 분리 + OverlayFS + USB 오프라인. 갱신 실패 시 이전 슬롯 복귀 | 두 후보 모두 갱신·복귀·USB 성공 |
| 4 | Delta 갱신, QSPI 캡슐 갱신, 갱신 중 전원 차단 | Delta 크기와 시간 측정, 전원 차단 후 부팅 |
| 5 | 패키지 서명, Secure Boot | 서명 없는 패키지는 거부, 부팅 체인 검증 |

한 단계가 끝날 때마다 `sdk-report/REPORT-xxx`에 결과를, 문제는 `sdk-debugging`에, 결정은 `DECISIONS.md`에 적는다.

## 6. 시험 환경

- **서버:** 개발 PC의 hawkBit(Docker). 보드가 접속할 시험실 네트워크 주소에만 연다. 인터넷에는 열지 않는다. 시험 중 접속 정보는 이 문서와 저장소에 적지 않는다.
- **보드:** 1~2단계는 어느 보드든 된다. 3단계 이후는 A/B 레이아웃이 있는 쪽이 먼저다. 후보는 AGX Orin 64GB 또는 Nano이고, 0단계에서 확인한 뒤 정한다.
- **NVMe 사용 시험:** 파티션 쓰기를 많이 하므로 시험용 SSD를 따로 쓴다.

## 7. 정해야 할 것 (사용자 결정)

1. 시험 보드와 파티션 크기(rootfs A·B, 데이터, OverlayFS).
2. D133S(NX)에 A/B 레이아웃을 직접 만들 것인지, AGX를 먼저 할 것인지.
3. Delta를 요구하는 대상 범위(rootfs만인지 커널 포함인지).
4. 서명 키 보관 방법(5단계 전에).
