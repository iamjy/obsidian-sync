---
title:
source:
author:
published:
created: 2025-09-07
description:
tags:
---
32GB 보드에서 NVIDIA libwebrtc가 NVENC로 인코딩했고, SRTP는 AES-256-GCM으로 협상됐습니다. 다만 연결을 닫을 때 앱이 죽는 문제가 새로 나왔습니다. "30~45초 뒤 멈춤" 확인용 1시간 시험은 지금 보드에서 돌고 있습니다.

보드 시험 결과 (1280x720, 30 fps, 4 Mbps)

[PASS] NVENC used               encoder NvEnc (인코드 호출 1.0~1.1 ms)
[PASS] SRTP AES-GCM negotiated  AEAD_AES_256_GCM
[PASS] frames received          901 보냄 / 897 받음, 막대 코드 판독 실패 0
[PASS] no stall >= 5 s          60초 시험에서 30~45초 구간을 넘김
[FAIL] clean teardown           두 번째 PeerConnection::Close()에서 SIGSEGV

새로 확인한 것

1. GCM은 설정 하나를 더 꺼야 협상됩니다. 처음에는 GCM을 켰는데도 AES_CM_128_HMAC_SHA1_80으로 협상됐습니다. libwebrtc가 CM 방식을 GCM보다 앞에 두기 때문입니다.
   - 장치 쪽에서 CM을 빼면(enable_aes128_sha1_80_crypto_cipher=false, 시험 앱 기본값 -c gcm) AEAD_AES_256_GCM으로 협상됩니다.
   - 이렇게 하면 상대가 GCM을 지원하지 않을 때 연결이 실패합니다. 그래서 iPad Safari에서 꼭 확인해야 합니다.
   - DTLS 핸드셰이크 자체는 DTLS 1.2 / AES_128_GCM_SHA256입니다. SRTP는 256이지만, 그림의 "AES-256-GCM"이 핸드셰이크까지 포함하는지는 정해야 할 점입니다.
2. 연결을 닫을 때 앱이 죽습니다.
   - 송신 쪽을 먼저 닫으면, 수신 쪽 Close()에서 network 스레드가 LegacyStatsCollector::ExtractSessionInfo_n 안에서 SIGSEGV로 죽습니다.
   - 수신 쪽을 먼저 닫으면 죽지는 않고 멈춥니다.
   - 실제 제품에서는 Tablet 연결이 끊기거나 다시 연결될 때 같은 경로를 탑니다. 그래서 이 방안을 쓸지 판단하는 중요한 기준입니다.
   - 원인은 아직 모릅니다. NVIDIA 빌드 문제인지, 제가 빌드한 libc++와의 ABI 차이인지 가려야 합니다.
   - 시험 앱은 결과를 먼저 출력한 뒤, 이 실패를 종료 코드 3과 [FAIL]로 남기도록 고쳤습니다.
3. 루프백 종단 지연이 큽니다(목적 C의 첫 조사 대상). p50 116~148 ms, p99 126~156 ms입니다.
   - jitter buffer가 42~45 ms, 디코드가 1.9 ms를 차지합니다.
   - 나머지 70~100 ms는 아직 어디서 생기는지 모릅니다. NVENC 내부 버퍼일 가능성을 의심하고 있습니다.
   - 수신 쪽에서 1초마다 IDR 키프레임이 들어오는 것도 보였습니다. NVENC 기본 IDR 간격 때문으로 추정합니다.
4. 이미지에서 필요한 조치: NVIDIA 인코더는 libnvbufsurface.so를 JetPack 경로에서 찾습니다. 그래서 보드에 /usr/lib/aarch64-linux-gnu/tegra/libnvbufsurface.so 링크를 만들었습니다. 나중에 Yocto 레시피가 이 링크를 만들게 해야 합니다.

다음 순서 (권장)

1. 1시간 시험 결과를 확인합니다. 19:41에 시작해서 20:41쯤 끝나고, 로그는 보드의 /root/hv/run-1h-1207-1941.log입니다.
2. 종료 시 죽는 원인을 가립니다. 핵심 질문은 NVIDIA 바이너리 문제인지, 우리 빌드 환경 문제인지입니다.
3. 지연 70~100 ms가 생기는 구간을 나눠서 잽니다.
4. 이후 passthrough 시험과 iPad Safari 수신 시험으로 넘어갑니다.

기록:
- apps/.../docs/ARCHITECTURE.md §5.1에 보드 결과 표를 추가했습니다.
- sdk-report/DECISIONS.md 틀렸던 추정 표에 "GCM을 켜면 GCM으로 협상된다"는 제 이전 설명이 틀렸다는 행을 추가했습니다.
- 보드에 만든 것: /root/hv/hv-webrtc-probe, 위 libnvbufsurface.so 링크

![[Pasted image 20261208110626.png]]

---

SPS/PPS 보정은 상대와 관계없이 항상 켜 두는 것이 맞습니다. 태블릿 같은 상대는 디코더가 또 다를 수 있습니다.

---

보드 테스트에서 mTLS 7/7 통과와 두 암호 라이브러리가 ARMv8 암호 명령을 사용함(끄면 15~22배 느려짐)을 확인.

mTLS 채널도 확인됐습니다(CPU 암호 명령 켜짐 491~578 MB/s, 꺼짐 63 MB/s).

---

이제 영상은 mTLS를 통과한 Tablet에만 열리고, 영상 DTLS는 장치 인증서를 씁니다. 32GB 보드와 PC Chrome으로 확인했습니다.

---

1. DTLS 1.3: 새 스펙은 1.3을 요구하는데 지금 스택은 1.2까지만 지원합니다. 검증은 1.2로 이어 가고 1.3은 별도로 조사하기를 권합니다.

---
