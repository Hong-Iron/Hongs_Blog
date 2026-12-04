---
layout: "course"
title: "컴퓨터 통신"
display_title: "컴퓨터 통신 로드맵"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
concepts: 98
practices: 14
codes: 148
last_modified_at: "2026-12-05"
date: "2026-12-05"
description: "컴퓨터 통신 공부 노트: 개념 문서, 연습 문제, 코드"
math: true
mermaid: true
permalink: "/studies/computer-communication/"
---
{% raw %}
## 먼저 알아야 할 것
- 따로 필요한 선수 과목은 없다. 통계적 다중화의 계산에 확률통계의 이항분포를 쓴다.
- 신호의 진폭·주파수·파장은 [사인파](/Hongs_Blog/studies/college-math/sinusoid/) (공학수학 대학수학)에서 다룬 양과 같다.

## 연결과 자원 공유

<details class="callout callout-question" markdown="1">
<summary class="callout-title" markdown="span">읽기 전에</summary>

1. 기기 100대를 서로 모두 선으로 직접 이으려면 선이 대략 몇 개 필요할까? → [점대점 링크](/Hongs_Blog/studies/computer-communication/point-to-point-link/)
2. 전화처럼 길을 미리 잡아 두는 방식이 컴퓨터 통신에는 왜 손해일까? → [회선 스위칭](/Hongs_Blog/studies/computer-communication/circuit-switching/)
3. 여러 사람이 선 하나를 나눠 쓸 때, 받는 쪽은 어떤 조각이 누구 것인지 어떻게 알까? → [다중화](/Hongs_Blog/studies/computer-communication/multiplexing/)

</details>


| 번호 | 개념 | 한 줄 | 개념 코드 | 연습 |
|---|---|---|---|---|
| 01 | [점대점 링크](/Hongs_Blog/studies/computer-communication/point-to-point-link/) | 두 기기를 전용선 하나로 바로 잇는 연결. 모두 이으면 선이 $$n(n-1)/2$$개 | [검증](/Hongs_Blog/studies/computer-communication/code/01_point-to-point-link_verify/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/01_point-to-point-link_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/01_point-to-point-link_fig1.svg) | — |
| 02 | [다중 접근 링크](/Hongs_Blog/studies/computer-communication/multiple-access-link/) | 여러 기기가 선 하나를 함께 씀. 동시에 보내면 충돌 | — | — |
| 03 | [스위칭 네트워크](/Hongs_Blog/studies/computer-communication/switched-network/) | 중계 장치(스위치)를 거쳐 잇는 간접 연결 | — | — |
| 04 | [인터네트워크](/Hongs_Blog/studies/computer-communication/internetwork/) | 네트워크들을 라우터로 이은 네트워크들의 네트워크 | — | — |
| 05 | [전송 속도와 대역폭](/Hongs_Blog/studies/computer-communication/rate-and-bandwidth/) | 싣는 시간 $$L/R$$과 선을 건너는 시간은 다르다. 대역폭의 두 뜻, 비트 폭 | [검증](/Hongs_Blog/studies/computer-communication/code/05_rate-and-bandwidth_verify/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/05_rate-and-bandwidth_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/05_rate-and-bandwidth_fig1.svg) | — |
| 06 | [회선 스위칭](/Hongs_Blog/studies/computer-communication/circuit-switching/) | 통신 전에 경로의 용량을 전용으로 잡아 둠. 쉬는 동안 낭비 | [검증](/Hongs_Blog/studies/computer-communication/code/06_circuit-switching_verify/) | — |
| 07 | [버스티 트래픽](/Hongs_Blog/studies/computer-communication/bursty-traffic/) | 짧게 몰리고 오래 쉬는 트래픽. 최대가 평균보다 훨씬 큼 | [검증](/Hongs_Blog/studies/computer-communication/code/07_bursty-traffic_verify/) | — |
| 08 | [패킷 스위칭](/Hongs_Blog/studies/computer-communication/packet-switching/) | 잡아 두지 않고 패킷마다 저장 후 전달. 지연 $$(H+P-1)L/R$$, 버퍼가 넘치면 혼잡 | [검증](/Hongs_Blog/studies/computer-communication/code/08_packet-switching_verify/) | [패킷 스위칭 예제 사다리](/Hongs_Blog/studies/computer-communication/packet-switching-ladder/) |
| 09 | [회선 스위칭과 패킷 스위칭 비교](/Hongs_Blog/studies/computer-communication/contrast--circuit-switching--packet-switching/) | 가르는 질문: 자원을 미리 잡아 두는가 | — | — |
| 10 | [주소 지정](/Hongs_Blog/studies/computer-communication/addressing/) | 상대를 가리키는 이름표. 유니·브로드·멀티캐스트 | — | — |
| 11 | [라우팅](/Hongs_Blog/studies/computer-communication/routing/) | 지정된 상대까지 가는 경로 찾기 | [검증](/Hongs_Blog/studies/computer-communication/code/11_routing_verify/) | — |
| 12 | [다중화](/Hongs_Blog/studies/computer-communication/multiplexing/) | 여러 연결이 링크 하나를 나눠 씀. DEMUX 키가 반드시 있어야 함. 반대 방향은 다채널 분할 | [검증](/Hongs_Blog/studies/computer-communication/code/12_multiplexing_verify/) | — |
| 13 | [시분할 다중화](/Hongs_Blog/studies/computer-communication/time-division-multiplexing/) | 시간 칸을 정해진 순서로 돌아가며 씀. 칸 위치가 키 | [검증](/Hongs_Blog/studies/computer-communication/code/13_time-division-multiplexing_verify/) | — |
| 14 | [주파수 분할 다중화](/Hongs_Blog/studies/computer-communication/frequency-division-multiplexing/) | 주파수 구간을 나눠 동시에 씀. 보호 대역 낭비. DSL이 이 방식 | [검증](/Hongs_Blog/studies/computer-communication/code/14_frequency-division-multiplexing_verify/) | — |
| 15 | [통계적 다중화](/Hongs_Blog/studies/computer-communication/statistical-multiplexing/) | 보낼 것이 있는 입력에만 링크를 줌. 주소 오버헤드 | [검증](/Hongs_Blog/studies/computer-communication/code/15_statistical-multiplexing_verify/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/15_statistical-multiplexing_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/15_statistical-multiplexing_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/15_statistical-multiplexing_fig2.svg) | — |
| 16 | [시분할 다중화와 통계적 다중화 비교](/Hongs_Blog/studies/computer-communication/contrast--tdm--statistical-multiplexing/) | 가르는 질문: 칸을 미리 정해 두는가 | — | — |

떠올려 보기: 노트를 닫고 연결 방식, 스위칭 정책, 다중화 방식 세 가지와, 버스티 트래픽이 스위칭과 다중화에서 각각 어떤 선택을 이끌었는지 써 본다.

## 패킷 스위칭과 네트워크 구조

<details class="callout callout-question" markdown="1">
<summary class="callout-title" markdown="span">읽기 전에</summary>

1. 패킷 스위칭을 하면 링크는 저절로 통계적 다중화가 될까? 둘은 같은 말일까? → [패킷 스위칭과 통계적 다중화 비교](/Hongs_Blog/studies/computer-communication/contrast--packet-switching--statistical-multiplexing/)
2. 편지를 봉투에 넣고 다시 상자에 넣듯, 데이터가 아래층으로 내려갈 때마다 무엇이 붙을까? → [캡슐화](/Hongs_Blog/studies/computer-communication/encapsulation/)
3. 통신의 일을 7층으로 나누면, 중간에 있는 라우터는 몇 층까지 볼까? → [OSI 참조 모델](/Hongs_Blog/studies/computer-communication/osi-reference-model/)

</details>


| 번호 | 개념 | 한 줄 | 개념 코드 | 연습 |
|---|---|---|---|---|
| 17 | [패킷 스위칭과 통계적 다중화 비교](/Hongs_Blog/studies/computer-communication/contrast--packet-switching--statistical-multiplexing/) | 가르는 질문: 링크를 나누는 방법인가, 노드가 넘기는 방법인가 | — | — |
| 18 | [프로세스 간 채널](/Hongs_Blog/studies/computer-communication/process-to-process-channel/) | 호스트 사이 연결을 프로세스 사이 통로로. 망의 장애를 메워야 함 | — | — |
| 19 | [계층화](/Hongs_Blog/studies/computer-communication/layering/) | 아래층을 믿고 위층을 쌓는 추상화. 논리적 통신과 물리적 통신 | — | — |
| 20 | [프로토콜](/Hongs_Blog/studies/computer-communication/protocol/) | 양쪽이 맞춘 약속. 서비스 인터페이스와 동료 인터페이스 | — | — |
| 21 | [프로토콜 그래프](/Hongs_Blog/studies/computer-communication/protocol-graph/) | 프로토콜의 의존 관계 그림. 공유하면 demux key | — | — |
| 22 | [캡슐화](/Hongs_Blog/studies/computer-communication/encapsulation/) | 층마다 헤더를 붙여 내려보내고 떼어 올려보냄 | [검증](/Hongs_Blog/studies/computer-communication/code/22_encapsulation_verify/) | — |
| 23 | [OSI 참조 모델](/Hongs_Blog/studies/computer-communication/osi-reference-model/) | 통신의 일을 나눈 7층 지도. 중간 노드는 아래 3층만 | — | — |

떠올려 보기: 노트를 닫고 계층화, 프로토콜의 두 인터페이스, 프로토콜 그래프, 캡슐화가 서로 어떻게 이어지는지 한 장의 그림으로 그려 본다.

## 인터넷 구조와 성능
전송 속도와 대역폭(05)은 이 묶음에서 다루지만, 맨 앞 '연결과 자원 공유'의 개념들이 먼저 알아야 하는 것이라 앞 번호에 있다.

<details class="callout callout-question" markdown="1">
<summary class="callout-title" markdown="span">읽기 전에</summary>

1. 전송률을 10배로 올리면, 지구 반대편으로 보내는 1바이트 메시지는 얼마나 빨라질까? → [소요시간](/Hongs_Blog/studies/computer-communication/latency/)
2. 파일을 패킷 5,000개로 나눠 스위치를 거쳐 보내면, 스위치는 5,000개를 다 받은 뒤에 보낼까? → [소요시간 분석](/Hongs_Blog/studies/computer-communication/timing-analysis/)
3. 대역폭이 10배인 링크는 같은 프레임을 보낼 때 더 알차게 쓰일까, 더 비어 있을까? → [대역폭-지연 곱](/Hongs_Blog/studies/computer-communication/bandwidth-delay-product/)

</details>


| 번호 | 개념 | 한 줄 | 개념 코드 | 연습 |
|---|---|---|---|---|
| 24 | [인터넷 구조](/Hongs_Blog/studies/computer-communication/internet-architecture/) | IP 하나로 좁은 모래시계. 계층을 엄격히 따르지 않음 | — | — |
| 25 | [소요시간](/Hongs_Blog/studies/computer-communication/latency/) | 전파 + 전송 + 큐잉 (+ 처리). RTT와 지터 | [검증](/Hongs_Blog/studies/computer-communication/code/25_latency_verify/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/25_latency_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/25_latency_fig1.svg) | — |
| 26 | [소요시간 분석](/Hongs_Blog/studies/computer-communication/timing-analysis/) | 시간 흐름 그림으로 회선·패킷의 소요시간 계산. 패킷은 파이프라인으로 겹침 | [검증](/Hongs_Blog/studies/computer-communication/code/26_timing-analysis_verify/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/26_timing-analysis_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/26_timing-analysis_fig1.svg) | [소요시간 분석 예제 사다리](/Hongs_Blog/studies/computer-communication/timing-analysis-ladder/) |
| 27 | [처리량](/Hongs_Blog/studies/computer-communication/throughput/) | 실제로 낸 속도 = 크기 ÷ 전송 완료 시간. 작은 메시지는 소요시간이 지배 | [검증](/Hongs_Blog/studies/computer-communication/code/27_throughput_verify/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/27_throughput_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/27_throughput_fig1.svg) | — |
| 28 | [대역폭-지연 곱](/Hongs_Blog/studies/computer-communication/bandwidth-delay-product/) | 파이프의 부피 = 대역폭 × 지연. 빠른 링크일수록 채우기 어려움 | [검증](/Hongs_Blog/studies/computer-communication/code/28_bandwidth-delay-product_verify/) | — |

떠올려 보기: 노트를 닫고 소요시간의 네 항을 쓰고, 회선과 패킷의 시간 흐름 그림을 그린 뒤, 처리량과 대역폭-지연 곱이 소요시간과 어떻게 이어지는지 써 본다.

## 데이터 링크 네트워크: 링크의 실체

<details class="callout callout-question" markdown="1">
<summary class="callout-title" markdown="span">읽기 전에</summary>

1. 광케이블 속의 빛은 왜 밖으로 새지 않을까? → [유선 링크](/Hongs_Blog/studies/computer-communication/wired-links/)
2. 전화선 하나로 통화와 인터넷을 동시에 쓸 수 있는 이유는? → [가입자 선로](/Hongs_Blog/studies/computer-communication/last-mile-links/)
3. 휴대폰 기지국이 맡는 구역은 왜 세대가 올라갈수록 작아질까? → [이동통신](/Hongs_Blog/studies/computer-communication/cellular-networks/)

</details>


| 번호 | 개념 | 한 줄 | 개념 코드 | 연습 |
|---|---|---|---|---|
| 29 | [데이터 링크 계층](/Hongs_Blog/studies/computer-communication/data-link-layer/) | 링크 하나로 이은 두 노드의 프레임 교환. 비트 교환·프레이밍·오류 검출 | — | — |
| 30 | [노드](/Hongs_Blog/studies/computer-communication/node-hardware/) | 링크 끝의 컴퓨터. 유한한 버퍼, 오늘날의 병목 | — | — |
| 31 | [신호와 변조](/Hongs_Blog/studies/computer-communication/signal-and-modulation/) | 데이터를 신호로 바꾸고 되돌림(모뎀). 저주파는 멀리, 고주파는 빠르게 | [검증](/Hongs_Blog/studies/computer-communication/code/31_signal-and-modulation_verify/) | — |
| 32 | [유선 링크](/Hongs_Blog/studies/computer-communication/wired-links/) | UTP·동축·광케이블의 거리와 속도. 전반사, 멀티모드와 싱글모드 | [검증](/Hongs_Blog/studies/computer-communication/code/32_wired-links_verify/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/32_wired-links_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/32_wired-links_fig1.svg) | — |
| 33 | [가입자 선로](/Hongs_Blog/studies/computer-communication/last-mile-links/) | 집과 인터넷 회사 사이의 마지막 링크. DSL은 전화선에 FDM | — | — |
| 34 | [무선 링크](/Hongs_Blog/studies/computer-communication/wireless-links/) | 선 없이 이동성과 즉시성. 간섭·다중 경로·라이선스 | [검증](/Hongs_Blog/studies/computer-communication/code/34_wireless-links_verify/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/34_wireless-links_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/34_wireless-links_fig1.svg) | — |
| 35 | [이동통신](/Hongs_Blog/studies/computer-communication/cellular-networks/) | 셀과 기지국. 핸드오프, 공간 분할로 주파수 재사용 | — | — |
| 36 | [위성통신](/Hongs_Blog/studies/computer-communication/satellite-systems/) | 높이 띄울수록 넓게, 늦게. 휴대 기기의 양방향 통신은 저궤도 | [검증](/Hongs_Blog/studies/computer-communication/code/36_satellite-systems_verify/) | — |

떠올려 보기: 노트를 닫고 점대점 링크 위에서 할 일 세 가지와, 유선·가입자 선로·무선·이동통신·위성을 거리와 속도 기준으로 비교하는 표를 만들어 본다.

## 데이터 링크 네트워크: 인코딩

<details class="callout callout-question" markdown="1">
<summary class="callout-title" markdown="span">읽기 전에</summary>

1. 멀리 보내느라 약해진 신호를 중간에서 그냥 크게 키우면 무엇이 문제일까? → [디지털 전송](/Hongs_Blog/studies/computer-communication/digital-transmission/)
2. 0만 계속 보내면 받는 쪽은 0이 몇 개 왔는지 어떻게 셀까? → [NRZ와 클럭 복구](/Hongs_Blog/studies/computer-communication/nrz-clock-recovery/)
3. 데이터 신호 안에 시계 박자를 함께 실어 보낼 수 있을까? → [NRZI와 맨체스터](/Hongs_Blog/studies/computer-communication/nrzi-manchester/)

</details>


| 번호  | 개념                                                   | 한 줄                                                  | 개념 코드                                                                                                                                                                                                                                              | 연습                                                                                                               |
| --- | ---------------------------------------------------- | ---------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| 37  | [디지털 전송](/Hongs_Blog/studies/computer-communication/digital-transmission/)             | 중계할 때 신호를 키우지 않고 0과 1을 되살려 다시 만듦(리피터). 잡음이 쌓이지 않음    | [그림 코드](/Hongs_Blog/studies/computer-communication/code/37_digital-transmission_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/37_digital-transmission_fig1.svg)                                                                                                                       | —                                                                                                                |
| 38  | [PCM](/Hongs_Blog/studies/computer-communication/pcm/)                   | 값을 재고(표본화) 반올림해(양자화) 2진수로. 4 kHz 음성 → 64 kbps        | [검증](/Hongs_Blog/studies/computer-communication/code/38_pcm_verify/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/38_pcm_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/38_pcm_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/38_pcm_fig2.svg)                                                             | —                                                                                                                |
| 39  | [진폭·주파수·위상 변조](/Hongs_Blog/studies/computer-communication/digital-modulation/) | 반송파의 높이·빠르기·시작 시점을 비트에 따라 바꿈. 심볼이 $$M$$가지면 $$\lg M$$비트   | [검증](/Hongs_Blog/studies/computer-communication/code/39_digital-modulation_verify/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/39_digital-modulation_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/39_digital-modulation_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/39_digital-modulation_fig2.svg) | —                                                                                                                |
| 40  | [NRZ와 클럭 복구](/Hongs_Blog/studies/computer-communication/nrz-clock-recovery/)     | 1은 높게, 0은 낮게. 같은 값이 이어지면 받는 쪽이 박자를 잃음      | [검증](/Hongs_Blog/studies/computer-communication/code/40_nrz-clock-recovery_verify/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/40_nrz-clock-recovery_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/40_nrz-clock-recovery_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/40_nrz-clock-recovery_fig2.svg) · [그림3](/Hongs_Blog/assets/notes/computer-communication/40_nrz-clock-recovery_fig3.svg) | [클럭 어긋남 계산 연습](/Hongs_Blog/studies/computer-communication/clock-drift-practice/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/40_clock-drift-practice_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/40_clock-drift-practice_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/40_clock-drift-practice_fig2.svg) · [그림3](/Hongs_Blog/assets/notes/computer-communication/40_clock-drift-practice_fig3.svg) · [그림4](/Hongs_Blog/assets/notes/computer-communication/40_clock-drift-practice_fig4.svg) |
| 41  | [NRZI와 맨체스터](/Hongs_Blog/studies/computer-communication/nrzi-manchester/)     | 1마다 뒤집기 / 비트마다 한가운데서 전이(데이터 ⊕ 클럭), 효율 50%  | [구현](/Hongs_Blog/studies/computer-communication/code/41_nrzi-manchester_impl/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/41_nrzi-manchester_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/41_nrzi-manchester_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/41_nrzi-manchester_fig2.svg) · [그림3](/Hongs_Blog/assets/notes/computer-communication/41_nrzi-manchester_fig3.svg) | —                                                                                                                |
| 42  | [4B/5B](/Hongs_Blog/studies/computer-communication/4b5b/)                | 4비트를 5비트 부호로 바꿔 0은 최대 3개, NRZI로 보냄. 효율 80% | [검증](/Hongs_Blog/studies/computer-communication/code/42_4b5b_verify/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/42_4b5b_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/42_4b5b_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/42_4b5b_fig2.svg) | —                                                                                                                |
| 43  | [인코딩 방식 비교](/Hongs_Blog/studies/computer-communication/contrast--line-coding/)       | 가르는 질문: 어떤 비트열에서 평평해지나, 효율은 얼마인가                     | [그림 코드](/Hongs_Blog/studies/computer-communication/code/43_contrast--line-coding_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/43_contrast--line-coding_fig1.svg) | [인코딩 예제 사다리](/Hongs_Blog/studies/computer-communication/line-coding-ladder/) · [문제 4 코드](/Hongs_Blog/studies/computer-communication/code/43_line-coding-ladder_p4/) · [사다리 그림 코드](/Hongs_Blog/studies/computer-communication/code/43_line-coding-ladder_plot/) · [사다리 그림1](/Hongs_Blog/assets/notes/computer-communication/43_line-coding-ladder_fig1.svg) · [사다리 그림2](/Hongs_Blog/assets/notes/computer-communication/43_line-coding-ladder_fig2.svg) · [사다리 그림3](/Hongs_Blog/assets/notes/computer-communication/43_line-coding-ladder_fig3.svg) · [사다리 그림4](/Hongs_Blog/assets/notes/computer-communication/43_line-coding-ladder_fig4.svg) · [사다리 그림5](/Hongs_Blog/assets/notes/computer-communication/43_line-coding-ladder_fig5.svg) · [사다리 그림6](/Hongs_Blog/assets/notes/computer-communication/43_line-coding-ladder_fig6.svg) |

떠올려 보기: 노트를 닫고 같은 비트열 하나를 NRZ, NRZI, 맨체스터, 4B/5B + NRZI로 그린 뒤, 각각 어떤 비트열에서 박자를 잃는지와 효율을 한 표로 정리해 본다.

## 데이터 링크 네트워크: 프레이밍과 오류 제어

<details class="callout callout-question" markdown="1">
<summary class="callout-title" markdown="span">읽기 전에</summary>

1. 프레임 끝을 "ETX" 글자로 표시하면, 본문에 ETX가 우연히 들어 있을 때 어떻게 될까? → [바이트 중심 프레이밍](/Hongs_Blog/studies/computer-communication/byte-framing/)
2. 덧셈 대신 나눗셈의 나머지로 오류를 검사하면 무엇이 좋을까? → [CRC](/Hongs_Blog/studies/computer-communication/crc/)
3. 받았다는 응답(ACK)이 사라지면 보내는 쪽과 받는 쪽에 무슨 일이 생길까? → [ARQ와 순서 번호](/Hongs_Blog/studies/computer-communication/arq-sequence-number/)

</details>


| 번호 | 개념 | 한 줄 | 개념 코드 | 연습 |
|---|---|---|---|---|
| 44 | [바이트 중심 프레이밍](/Hongs_Blog/studies/computer-communication/byte-framing/) | 끝을 보초 글자(ETX)로 표시하고 본문의 같은 글자 앞엔 DLE, 또는 앞에 길이를 적기 | [구현](/Hongs_Blog/studies/computer-communication/code/44_framing_impl/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/44_byte-framing_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/44_byte-framing_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/44_byte-framing_fig2.svg) · [그림3](/Hongs_Blog/assets/notes/computer-communication/44_byte-framing_fig3.svg) · [그림4](/Hongs_Blog/assets/notes/computer-communication/44_byte-framing_fig4.svg) | — |
| 45 | [비트 채우기](/Hongs_Blog/studies/computer-communication/bit-stuffing/) | 깃발 01111110, 1이 다섯 개면 0을 끼워 본문에 깃발이 안 생김 | [구현](/Hongs_Blog/studies/computer-communication/code/45_bit-stuffing_impl/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/45_bit-stuffing_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/45_bit-stuffing_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/45_bit-stuffing_fig2.svg) | — |
| 46 | [프레이밍 방식 비교](/Hongs_Blog/studies/computer-communication/framing-compared/) | 가르는 질문: 데이터를 글자로 보나 비트로 보나, 끝 표시가 깨지면 어떻게 되나 | [그림 코드](/Hongs_Blog/studies/computer-communication/code/46_framing-compared_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/46_framing-compared_fig1.svg) | — |
| 47 | [오류 검출 코드](/Hongs_Blog/studies/computer-communication/error-detecting-code/) | 데이터로 계산한 짧은 값을 붙여 받는 쪽이 다시 계산해 비교. 완벽하진 않다 | [검증](/Hongs_Blog/studies/computer-communication/code/47_error-detection_verify/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/47_error-detecting-code_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/47_error-detecting-code_fig1.svg) | — |
| 48 | [2차원 패리티](/Hongs_Blog/studies/computer-communication/two-dimensional-parity/) | 줄과 칸에 패리티. 1~3비트 오류 검출, 1비트는 위치까지 찾아 고침 | [구현](/Hongs_Blog/studies/computer-communication/code/48_two-dimensional-parity_impl/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/48_two-dimensional-parity_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/48_two-dimensional-parity_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/48_two-dimensional-parity_fig2.svg) · [그림3](/Hongs_Blog/assets/notes/computer-communication/48_two-dimensional-parity_fig3.svg) | — |
| 49 | [인터넷 체크섬](/Hongs_Blog/studies/computer-communication/internet-checksum/) | 16비트씩 1의 보수로 더해 뒤집기. 빠르지만 순서 바뀜·상쇄는 놓침 | [구현](/Hongs_Blog/studies/computer-communication/code/49_internet-checksum_impl/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/49_internet-checksum_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/49_internet-checksum_fig1.svg) | — |
| 50 | [CRC](/Hongs_Blog/studies/computer-communication/crc/) | 프레임 전체가 젯수로 나누어떨어지게 꼬리를 붙임. XOR 나눗셈, 하드웨어, CRC-32 | [구현](/Hongs_Blog/studies/computer-communication/code/50_crc_impl/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/50_crc_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/50_crc_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/50_crc_fig2.svg) · [그림3](/Hongs_Blog/assets/notes/computer-communication/50_crc_fig3.svg) | [CRC 예제 사다리](/Hongs_Blog/studies/computer-communication/crc-ladder/) · [문제 4 코드](/Hongs_Blog/studies/computer-communication/code/50_crc-ladder_p4/) · [사다리 그림 코드](/Hongs_Blog/studies/computer-communication/code/50_crc-ladder_plot/) · [사다리 그림1](/Hongs_Blog/assets/notes/computer-communication/50_crc-ladder_fig1.svg) · [사다리 그림2](/Hongs_Blog/assets/notes/computer-communication/50_crc-ladder_fig2.svg) · [사다리 그림3](/Hongs_Blog/assets/notes/computer-communication/50_crc-ladder_fig3.svg) |
| 51 | [오류 검출 방식 비교](/Hongs_Blog/studies/computer-communication/error-detection-compared/) | 가르는 질문: 무엇으로 계산하나(세기·더하기·XOR 나누기), 무엇을 놓치나 | [검증](/Hongs_Blog/studies/computer-communication/code/51_error-detection-compared_verify/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/51_error-detection-compared_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/51_error-detection-compared_fig1.svg) | — |
| 52 | [오류 복구와 FEC](/Hongs_Blog/studies/computer-communication/error-recovery-fec/) | 받는 쪽이 고치기(FEC) 대 다시 받기(ARQ). 실시간이면 FEC | — | — |
| 53 | [ARQ와 순서 번호](/Hongs_Blog/studies/computer-communication/arq-sequence-number/) | ACK·타임아웃·재전송. ACK가 사라지면 중복이 생겨 번호로 구별 | [구현](/Hongs_Blog/studies/computer-communication/code/53_arq_impl/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/53_arq-sequence-number_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/53_arq-sequence-number_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/53_arq-sequence-number_fig2.svg) | — |

떠올려 보기: 노트를 닫고 프레이밍 세 방법을 "끝을 아는 방법, 겹침을 피하는 방법"으로, 오류 검출 세 방법을 "계산, 놓치는 오류, 쓰는 계층"으로 표를 그리고, ACK가 사라진 경우의 정지 대기 ARQ를 시간 그림으로 그려 본다.

## 데이터 링크 네트워크: 정지 대기 분석과 슬라이딩 윈도우

<details class="callout callout-question" markdown="1">
<summary class="callout-title" markdown="span">읽기 전에</summary>

1. 1.5 Mbps 링크로 1 KB 프레임을 정지 대기로 보내면(왕복 45 ms), 선은 시간의 몇 %나 일할까? → [정지 대기 사용률](/Hongs_Blog/studies/computer-communication/stop-and-wait-utilization/)
2. 여러 프레임을 띄워 두었는데 중간의 하나가 사라지면, 그 뒤에 잘 도착한 프레임도 다시 보내야 할까? → [Go-Back-N](/Hongs_Blog/studies/computer-communication/go-back-n/)
3. 보내는 쪽과 받는 쪽이 각자 숫자 세 개만 기억한다면 무엇을 기억해야 할까? → [슬라이딩 윈도우 세부 알고리즘](/Hongs_Blog/studies/computer-communication/sliding-window-algorithm/)

</details>


| 번호 | 개념 | 한 줄 | 개념 코드 | 연습 |
|---|---|---|---|---|
| 54 | [정지 대기 사용률](/Hongs_Blog/studies/computer-communication/stop-and-wait-utilization/) | 일한 시간 ÷ 반복 구간 = $$t_\text{frame} / (t_\text{frame} + 2t_\text{prop})$$. ACK는 마지막 비트가 닿을 때 | [그림 코드](/Hongs_Blog/studies/computer-communication/code/54_stop-and-wait-utilization_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/54_stop-and-wait-utilization_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/54_stop-and-wait-utilization_fig2.svg) | — |
| 55 | [슬라이딩 윈도우](/Hongs_Blog/studies/computer-communication/sliding-window/) | ACK 전에 창 크기만큼 연달아 보냄. 창(보낼 범위)과 버퍼(보관한 사본)는 다르다 | [그림 코드](/Hongs_Blog/studies/computer-communication/code/55_sliding-window_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/55_sliding-window_fig1.svg) | — |
| 56 | [슬라이딩 윈도우 사용률](/Hongs_Blog/studies/computer-communication/sliding-window-utilization/) | $$\min(1, N t_\text{frame} / (t_\text{frame} + 2t_\text{prop}))$$, 쉬지 않으려면 $$N \ge 1 + 2t_\text{prop} / t_\text{frame}$$ | [그림 코드](/Hongs_Blog/studies/computer-communication/code/56_sliding-window-utilization_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/56_sliding-window-utilization_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/56_sliding-window-utilization_fig2.svg) | [링크 사용률 예제 사다리](/Hongs_Blog/studies/computer-communication/utilization-ladder/) · [문제 4 코드](/Hongs_Blog/studies/computer-communication/code/56_utilization-ladder_p4/) · [사다리 그림 코드](/Hongs_Blog/studies/computer-communication/code/56_utilization-ladder_plot/) · [사다리 그림1](/Hongs_Blog/assets/notes/computer-communication/56_utilization-ladder_fig1.svg) |
| 57 | [Go-Back-N](/Hongs_Blog/studies/computer-communication/go-back-n/) | 오류 난 곳부터 다시. 누적 ACK n+1, 수신·송신 옵션 어느 조합이든 연동 | [구현](/Hongs_Blog/studies/computer-communication/code/57_go-back-n_impl/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/57_go-back-n_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/57_go-back-n_fig1.svg) | — |
| 58 | [Selective Repeat](/Hongs_Blog/studies/computer-communication/selective-repeat/) | 오류 난 것만 다시. 수신 버퍼와 개별 ACK가 필수 | [구현](/Hongs_Blog/studies/computer-communication/code/58_selective-repeat_impl/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/58_selective-repeat_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/58_selective-repeat_fig1.svg) | — |
| 59 | [Go-Back-N과 Selective Repeat 비교](/Hongs_Blog/studies/computer-communication/gbn-sr-compared/) | 가르는 질문: ACK가 "여기까지"를 말하나, "이것"을 말하나 | [그림 코드](/Hongs_Blog/studies/computer-communication/code/59_gbn-sr-compared_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/59_gbn-sr-compared_fig1.svg) | — |
| 60 | [슬라이딩 윈도우 세부 알고리즘](/Hongs_Blog/studies/computer-communication/sliding-window-algorithm/) | 송신 SWS·LAR·LFS, 수신 RWS·NFE·LFA와 두 항등식, 사건마다 정해진 동작 | [구현](/Hongs_Blog/studies/computer-communication/code/60_sliding-window-algorithm_impl/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/60_sliding-window-algorithm_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/60_sliding-window-algorithm_fig1.svg) | [슬라이딩 윈도우 동작 점검 연습](/Hongs_Blog/studies/computer-communication/sliding-window-check/) · [연습 그림 코드](/Hongs_Blog/studies/computer-communication/code/60_sliding-window-check_plot/) · [연습 그림1](/Hongs_Blog/assets/notes/computer-communication/60_sliding-window-check_fig1.svg) · [연습 그림2](/Hongs_Blog/assets/notes/computer-communication/60_sliding-window-check_fig2.svg) · [연습 그림3](/Hongs_Blog/assets/notes/computer-communication/60_sliding-window-check_fig3.svg) |

떠올려 보기: 노트를 닫고 정지 대기와 창 크기 N의 시간 진행 그림을 그려 두 사용률 식을 이끌어 낸 뒤, 같은 손실에서 Go-Back-N과 Selective Repeat이 무엇을 다시 보내는지, 송신·수신 쪽 변수 여섯 개와 항등식 두 개를 써 본다.

## 슬라이딩 윈도우 구현과 이더넷

<details class="callout callout-question" markdown="1">
<summary class="callout-title" markdown="span">읽기 전에</summary>

1. 순서 번호가 0~7 여덟 개뿐이면 창을 7로 잡아도 될까? → [순서 번호 공간](/Hongs_Blog/studies/computer-communication/sequence-number-space/)
2. 이더넷에서 두 컴퓨터가 동시에 보내기 시작하면, 각자 그 사실을 어떻게 알아챌까? → [CSMA/CD](/Hongs_Blog/studies/computer-communication/csma-cd/)
3. 랜카드는 선 위를 지나는 모든 프레임 가운데 무엇을 골라 받을까? → [MAC 주소와 이더넷 프레임](/Hongs_Blog/studies/computer-communication/ethernet-frame/)

</details>


| 번호 | 개념 | 한 줄 | 개념 코드 | 연습 |
|---|---|---|---|---|
| 61 | [순서 번호 공간](/Hongs_Blog/studies/computer-communication/sequence-number-space/) | 번호를 돌려 쓸 때 SWS + RWS ≤ 번호 개수. Selective Repeat이면 창은 번호 개수의 반 이하 | [검증](/Hongs_Blog/studies/computer-communication/code/61_sequence-number-space_verify/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/61_sequence-number-space_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/61_sequence-number-space_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/61_sequence-number-space_fig2.svg) | — |
| 62 | [슬라이딩 윈도우 구현](/Hongs_Blog/studies/computer-communication/sliding-window-implementation/) | 창을 변수 몇 개와 원형 큐로 구현하고, 일은 sendSWP·deliverSWP 두 함수가 나눈다 | [구현](/Hongs_Blog/studies/computer-communication/code/62_sliding-window-implementation_impl/) | — |
| 63 | [프로토콜 계층의 실체](/Hongs_Blog/studies/computer-communication/protocol-layer-entities/) | 서비스 인터페이스는 함수 이름과 인자, 동료 인터페이스는 헤더 형식, 아래 층은 랜카드 | — | — |
| 64 | [이더넷 물리 구성](/Hongs_Blog/studies/computer-communication/ethernet-physical/) | 세그먼트·중계기·허브로 이은 트리 모양 버스. 고리는 안 된다 | [그림 코드](/Hongs_Blog/studies/computer-communication/code/64_ethernet-physical_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/64_ethernet-physical_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/64_ethernet-physical_fig2.svg) | — |
| 65 | [MAC 주소와 이더넷 프레임](/Hongs_Blog/studies/computer-communication/ethernet-frame/) | 48비트 주소와 64~1518바이트 프레임, 랜카드가 받는 규칙 | [구현](/Hongs_Blog/studies/computer-communication/code/65_ethernet-frame_impl/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/65_ethernet-frame_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/65_ethernet-frame_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/65_ethernet-frame_fig2.svg) | — |
| 66 | [CSMA/CD](/Hongs_Blog/studies/computer-communication/csma-cd/) | 듣고 보내고, 부딪히면 멈추고, 지수적으로 물러나기. 최소 프레임 512비트 | [구현](/Hongs_Blog/studies/computer-communication/code/66_csma-cd_impl/) · [검증](/Hongs_Blog/studies/computer-communication/code/66_csma-cd_verify/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/66_csma-cd_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/66_csma-cd_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/66_csma-cd_fig2.svg) · [그림3](/Hongs_Blog/assets/notes/computer-communication/66_csma-cd_fig3.svg) | [CSMA-CD 계산 연습](/Hongs_Blog/studies/computer-communication/csma-cd-practice/) · [문제 3 코드](/Hongs_Blog/studies/computer-communication/code/66_csma-cd-practice_p3/) · [문제 5 코드](/Hongs_Blog/studies/computer-communication/code/66_csma-cd-practice_p5/) · [문제 6 코드](/Hongs_Blog/studies/computer-communication/code/66_csma-cd-practice_p6/) · [연습 그림 코드](/Hongs_Blog/studies/computer-communication/code/66_csma-cd-practice_plot/) · [연습 그림1](/Hongs_Blog/assets/notes/computer-communication/66_csma-cd-practice_fig1.svg) |

떠올려 보기: 노트를 닫고 번호 공간과 창 크기의 조건, 이더넷 프레임의 칸, 충돌이 났을 때 CSMA/CD가 하는 일을 순서대로 써 본다.

## 이더넷 평가, 토큰링과 무선 LAN

<details class="callout callout-question" markdown="1">
<summary class="callout-title" markdown="span">읽기 전에</summary>

1. 컴퓨터가 많아 붐빌 때, 먼저 말하는 쪽이 이기는 방식과 차례대로 말하는 방식 중 무엇이 나을까? → [토큰링과 FDDI](/Hongs_Blog/studies/computer-communication/token-ring/)
2. 여러 사람이 같은 시간, 같은 주파수로 동시에 보내도 받는 쪽이 각자의 데이터를 가를 수 있을까? → [CDMA](/Hongs_Blog/studies/computer-communication/cdma/)
3. 무선에서는 보내기 전에 들어 보고 비어 있었는데도 왜 충돌이 날까? → [숨은 노드와 노출 노드](/Hongs_Blog/studies/computer-communication/hidden-exposed-node/)

</details>


| 번호 | 개념 | 한 줄 | 개념 코드 | 연습 |
|---|---|---|---|---|
| 67 | [이더넷 평가와 확장](/Hongs_Blog/studies/computer-communication/ethernet-evaluation/) | 한산할 때 강한 방식. 빨라지고 잘게 쪼개지며 자랐다 | [그림 코드](/Hongs_Blog/studies/computer-communication/code/67_ethernet-evaluation_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/67_ethernet-evaluation_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/67_ethernet-evaluation_fig2.svg) | — |
| 68 | [토큰링과 FDDI](/Hongs_Blog/studies/computer-communication/token-ring/) | 토큰 하나를 돌려 쥔 지국만 보내는 충돌 없는 링 | [검증](/Hongs_Blog/studies/computer-communication/code/68_token-ring_verify/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/68_token-ring_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/68_token-ring_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/68_token-ring_fig2.svg) | — |
| 69 | [무선 LAN 구조](/Hongs_Blog/studies/computer-communication/wireless-lan/) | AP 중심 BSS. 같은 BSS 안에서도 AP를 거치는 공용 대역 와이파이 | [그림 코드](/Hongs_Blog/studies/computer-communication/code/69_wireless-lan_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/69_wireless-lan_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/69_wireless-lan_fig2.svg) | — |
| 70 | [확산 스펙트럼](/Hongs_Blog/studies/computer-communication/spread-spectrum/) | 신호를 넓게 펴서 공용 대역의 간섭을 줄이기(호핑, 직접 시퀀스) | [그림 코드](/Hongs_Blog/studies/computer-communication/code/70_spread-spectrum_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/70_spread-spectrum_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/70_spread-spectrum_fig2.svg) · [그림3](/Hongs_Blog/assets/notes/computer-communication/70_spread-spectrum_fig3.svg) | — |
| 71 | [CDMA](/Hongs_Blog/studies/computer-communication/cdma/) | 같은 시간·같은 주파수에서 직교 코드와의 내적으로 사용자를 가르기 | [검증](/Hongs_Blog/studies/computer-communication/code/71_cdma_verify/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/71_cdma_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/71_cdma_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/71_cdma_fig2.svg) · [그림3](/Hongs_Blog/assets/notes/computer-communication/71_cdma_fig3.svg) | [CDMA 예제 사다리](/Hongs_Blog/studies/computer-communication/cdma-ladder/) · [문제 4 코드](/Hongs_Blog/studies/computer-communication/code/71_cdma-ladder_p4/) |
| 72 | [숨은 노드와 노출 노드](/Hongs_Blog/studies/computer-communication/hidden-exposed-node/) | 충돌은 받는 쪽에서 나는데 비었는지는 보내는 쪽이 판단해서 생기는 두 문제 | [그림 코드](/Hongs_Blog/studies/computer-communication/code/72_hidden-exposed-node_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/72_hidden-exposed-node_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/72_hidden-exposed-node_fig2.svg) | — |
| 73 | [CSMA/CA와 RTS/CTS](/Hongs_Blog/studies/computer-communication/csma-ca/) | RTS/CTS로 받는 쪽 주변을 미리 조용히 시켜 충돌 한 번의 비용을 줄인다 | [검증](/Hongs_Blog/studies/computer-communication/code/73_csma-ca_verify/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/73_csma-ca_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/73_csma-ca_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/73_csma-ca_fig2.svg) | — |

떠올려 보기: 노트를 닫고 이더넷·토큰링·무선 LAN이 선을 나눠 쓰는 규칙을 하나씩 쓰고, CDMA 수신식과 숨은 노드 그림을 그려 본다.

## 무선 LAN 마무리, 네트워크 어댑터와 스위칭

<details class="callout callout-question" markdown="1">
<summary class="callout-title" markdown="span">읽기 전에</summary>

1. 같은 공유기에 붙은 두 노트북이 주고받는 프레임에는 주소가 몇 개 적힐까? → [무선 LAN 이동성과 프레임](/Hongs_Blog/studies/computer-communication/wlan-mobility/)
2. 스위치가 패킷마다 주소를 찾는 대신 미리 번호를 정해 두면 무엇을 얻고 무엇을 잃을까? → [가상 회선과 데이터그램 비교](/Hongs_Blog/studies/computer-communication/vc-vs-datagram/)
3. 보통 컴퓨터로 스위치를 만들면 64바이트 패킷과 1500바이트 패킷 중 어느 쪽에서 먼저 한계에 닿을까? → [스위치 성능](/Hongs_Blog/studies/computer-communication/switch-performance/)

</details>


| 번호 | 개념 | 한 줄 | 개념 코드 | 연습 |
|---|---|---|---|---|
| 74 | [무선 LAN 이동성과 프레임](/Hongs_Blog/studies/computer-communication/wlan-mobility/) | 공유기를 찾아 가입하고 옮겨 다니는 법과, 주소 칸이 셋인 802.11 프레임 | [그림 코드](/Hongs_Blog/studies/computer-communication/code/74_wlan-mobility_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/74_wlan-mobility_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/74_wlan-mobility_fig2.svg) | — |
| 75 | [매체 접근 제어 방식 비교](/Hongs_Blog/studies/computer-communication/mac-protocols-compared/) | CSMA/CD·토큰 패싱·CSMA/CA를 충돌 확률과 충돌 비용으로 가른다 | [검증](/Hongs_Blog/studies/computer-communication/code/75_mac-protocols-compared_verify/) | — |
| 76 | [네트워크 어댑터](/Hongs_Blog/studies/computer-communication/network-adapter/) | 링크 계층 일을 하드웨어로 하는 카드. CPU는 CSR로 명령하고 데이터는 DMA나 PIO로 옮긴다 | [구현](/Hongs_Blog/studies/computer-communication/code/76_network-adapter_impl/) | — |
| 77 | [스위치와 확장성 있는 네트워크](/Hongs_Blog/studies/computer-communication/switch-scalable-network/) | 컴퓨터마다 자기 선을 스위치에 꽂아, 스위치 용량 안에서 느려지지 않고 넓히기 | [그림 코드](/Hongs_Blog/studies/computer-communication/code/77_switch-scalable-network_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/77_switch-scalable-network_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/77_switch-scalable-network_fig2.svg) | — |
| 78 | [데이터그램](/Hongs_Blog/studies/computer-communication/datagram/) | 패킷마다 완전한 주소를 달고 스위치가 매번 표를 찾는 비연결 방식 | [그림 코드](/Hongs_Blog/studies/computer-communication/code/78_datagram_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/78_datagram_fig1.svg) | — |
| 79 | [가상 회선 스위칭](/Hongs_Blog/studies/computer-communication/virtual-circuit/) | 먼저 길을 정해 번호를 붙이고, 링크마다 번호를 바꿔 적으며 바로 꺼내 보내기 | [구현](/Hongs_Blog/studies/computer-communication/code/79_virtual-circuit_impl/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/79_virtual-circuit_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/79_virtual-circuit_fig1.svg) | — |
| 80 | [가상 회선과 데이터그램 비교](/Hongs_Blog/studies/computer-communication/vc-vs-datagram/) | 상태에 기대는 가상 회선과 기대지 않는 데이터그램. 고장 극복이 승부처 | — | — |
| 81 | [소스 라우팅](/Hongs_Blog/studies/computer-communication/source-routing/) | 보내는 쪽이 지날 포트 번호를 헤더에 다 적는 방식(회전·제거·포인터) | [구현](/Hongs_Blog/studies/computer-communication/code/81_source-routing_impl/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/81_source-routing_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/81_source-routing_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/81_source-routing_fig2.svg) | — |
| 82 | [스위치 성능](/Hongs_Blog/studies/computer-communication/switch-performance/) | 처리량은 버스 대역폭의 절반과 pps×패킷 길이 중 작은 쪽 | [검증](/Hongs_Blog/studies/computer-communication/code/82_switch-performance_verify/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/82_switch-performance_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/82_switch-performance_fig1.svg) | — |

떠올려 보기: 노트를 닫고 데이터그램·가상 회선·소스 라우팅이 스위치 표를 어떻게 쓰는지 한 줄씩 쓰고, 셋을 고장 극복으로 비교해 본다.

## 브리지, ATM과 인터넷

<details class="callout callout-question" markdown="1">
<summary class="callout-title" markdown="span">읽기 전에</summary>

1. 브리지는 아무도 가르쳐 주지 않는데 누가 어느 쪽에 있는지 어떻게 알게 될까? → [학습 브리지](/Hongs_Blog/studies/computer-communication/learning-bridge/)
2. 서로 다른 네트워크 100개를 이으려면 번역기를 몇 개 만들어야 할까? → [인터넷과 IP 서비스 모델](/Hongs_Blog/studies/computer-communication/internet-service-model/)
3. IP 헤더에서 라우터를 지날 때마다 1씩 줄어드는 칸은 왜 필요할까? → [IP 패킷 헤더](/Hongs_Blog/studies/computer-communication/ip-header/)

</details>


| 번호 | 개념 | 한 줄 | 개념 코드 | 연습 |
|---|---|---|---|---|
| 83 | [브리지와 확장 LAN](/Hongs_Blog/studies/computer-communication/bridge-extended-lan/) | LAN끼리 2계층에서 잇고, 필요한 쪽으로만 프레임을 넘기는 장치 | [그림 코드](/Hongs_Blog/studies/computer-communication/code/83_bridge-extended-lan_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/83_bridge-extended-lan_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/83_bridge-extended-lan_fig2.svg) | — |
| 84 | [학습 브리지](/Hongs_Blog/studies/computer-communication/learning-bridge/) | 보낸 쪽 주소로 표를 배우고, 모르면 모든 쪽으로 보낸다 | [구현](/Hongs_Blog/studies/computer-communication/code/84_learning-bridge_impl/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/84_learning-bridge_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/84_learning-bridge_fig1.svg) | [학습 브리지 추적 연습](/Hongs_Blog/studies/computer-communication/learning-bridge-practice/) · [문제 1 코드](/Hongs_Blog/studies/computer-communication/code/84_learning-bridge-practice_p1/) · [문제 2 코드](/Hongs_Blog/studies/computer-communication/code/84_learning-bridge-practice_p2/) · [문제 3 코드](/Hongs_Blog/studies/computer-communication/code/84_learning-bridge-practice_p3/) · [문제 4 코드](/Hongs_Blog/studies/computer-communication/code/84_learning-bridge-practice_p4/) · [연습 그림 코드](/Hongs_Blog/studies/computer-communication/code/84_learning-bridge-practice_plot/) · [연습 그림1](/Hongs_Blog/assets/notes/computer-communication/84_learning-bridge-practice_fig1.svg) · [연습 그림2](/Hongs_Blog/assets/notes/computer-communication/84_learning-bridge-practice_fig2.svg) |
| 85 | [ATM](/Hongs_Blog/studies/computer-communication/atm/) | 53바이트 셀, 길을 미리 맺는 방식을 끝까지 민 전화 회사의 패킷망 | [검증](/Hongs_Blog/studies/computer-communication/code/85_atm_verify/) | — |
| 86 | [인터넷과 IP 서비스 모델](/Hongs_Blog/studies/computer-communication/internet-service-model/) | 네트워크 경계에서만 IP 한 가지 약속을 쓰고, 전달은 최선 노력만 한다 | [검증](/Hongs_Blog/studies/computer-communication/code/86_internet-service-model_verify/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/86_internet-service-model_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/86_internet-service-model_fig1.svg) | — |
| 87 | [리피터·브리지·라우터 비교](/Hongs_Blog/studies/computer-communication/repeater-bridge-router/) | 어느 층까지 올라가 다시 만드느냐가 양쪽이 달라도 되는 층을 정한다 | [그림 코드](/Hongs_Blog/studies/computer-communication/code/87_repeater-bridge-router_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/87_repeater-bridge-router_fig1.svg) | — |
| 88 | [IP 패킷 헤더](/Hongs_Blog/studies/computer-communication/ip-header/) | 모든 IP 패킷 앞에 붙는 20바이트 칸 배치와 칸마다의 뜻 | [구현](/Hongs_Blog/studies/computer-communication/code/88_ip-header_impl/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/88_ip-header_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/88_ip-header_fig1.svg) | — |

떠올려 보기: 노트를 닫고 리피터·브리지·라우터가 각각 몇 층까지 올라가는지 그리고, 학습 브리지 표가 채워지는 과정과 IP 헤더의 칸을 써 본다.

## 단편화, IP 주소와 포워딩, ARP·DHCP

<details class="callout callout-question" markdown="1">
<summary class="callout-title" markdown="span">읽기 전에</summary>

1. 4,000바이트 패킷이 1,500바이트까지만 싣는 링크를 만나면 어디서 다시 붙일까? → [단편화와 재조립](/Hongs_Blog/studies/computer-communication/fragmentation/)
2. 패킷이 라우터 셋을 지나는 동안 IP 주소와 MAC 주소 중 무엇이 바뀔까? → [전달 과정에서 바뀌는 주소](/Hongs_Blog/studies/computer-communication/address-change-in-forwarding/)
3. 막 켠 노트북은 자기 IP 주소를 어떻게 얻을까? → [DHCP](/Hongs_Blog/studies/computer-communication/dhcp/)

</details>


| 번호 | 개념 | 한 줄 | 개념 코드 | 연습 |
|---|---|---|---|---|
| 89 | [단편화와 재조립](/Hongs_Blog/studies/computer-communication/fragmentation/) | 큰 데이터그램을 MTU에 맞게 자르고 목적지에서만 다시 붙인다. 위치는 8바이트 단위 | [검증](/Hongs_Blog/studies/computer-communication/code/89_fragmentation_verify/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/89_fragmentation_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/89_fragmentation_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/89_fragmentation_fig2.svg) | [단편화 예제 사다리](/Hongs_Blog/studies/computer-communication/fragmentation-ladder/) · [문제 4 코드](/Hongs_Blog/studies/computer-communication/code/89_fragmentation-ladder_p4/) |
| 90 | [IP 주소와 클래스](/Hongs_Blog/studies/computer-communication/ip-address/) | 네트워크+호스트로 나뉜 32비트 전역 주소와 A·B·C 클래스 | [검증](/Hongs_Blog/studies/computer-communication/code/90_ip-address_verify/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/90_ip-address_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/90_ip-address_fig1.svg) | — |
| 91 | [데이터그램 포워딩](/Hongs_Blog/studies/computer-communication/datagram-forwarding/) | 목적지 네트워크로 표를 찾아 직접 또는 다음 홉 라우터에게 맡긴다 | [구현](/Hongs_Blog/studies/computer-communication/code/91_datagram-forwarding_impl/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/91_datagram-forwarding_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/91_datagram-forwarding_fig1.svg) | — |
| 92 | [전달 과정에서 바뀌는 주소](/Hongs_Blog/studies/computer-communication/address-change-in-forwarding/) | IP 주소는 끝까지 그대로, MAC 주소는 홉마다 바뀌고 헤더는 TTL·체크섬만 바뀐다 | [검증](/Hongs_Blog/studies/computer-communication/code/92_address-change-in-forwarding_verify/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/92_address-change-in-forwarding_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/92_address-change-in-forwarding_fig1.svg) | [패킷 전달 추적 연습](/Hongs_Blog/studies/computer-communication/forwarding-trace-practice/) · [문제 4 코드](/Hongs_Blog/studies/computer-communication/code/92_forwarding-trace-practice_p4/) · [연습 그림 코드](/Hongs_Blog/studies/computer-communication/code/92_forwarding-trace-practice_plot/) · [연습 그림1](/Hongs_Blog/assets/notes/computer-communication/92_forwarding-trace-practice_fig1.svg) |
| 93 | [ARP](/Hongs_Blog/studies/computer-communication/arp/) | 다음 홉의 IP 주소로 MAC을 방송으로 묻고, 답을 만료 시간 있는 표에 적는다 | [구현](/Hongs_Blog/studies/computer-communication/code/93_arp_impl/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/93_arp_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/93_arp_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/93_arp_fig2.svg) | — |
| 94 | [DHCP](/Hongs_Blog/studies/computer-communication/dhcp/) | 새 컴퓨터가 방송으로 요청하면 서버가 주소·라우터·DNS를 정해진 시간 동안 빌려준다 | [구현](/Hongs_Blog/studies/computer-communication/code/94_dhcp_impl/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/94_dhcp_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/94_dhcp_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/94_dhcp_fig2.svg) | — |

떠올려 보기: 노트를 닫고 A에서 라우터 둘을 거쳐 B로 가는 패킷의 홉마다 IP 주소, MAC 주소, TTL을 표로 채우고, 그 MAC 주소를 ARP로 얻는 순서를 써 본다.

## ICMP, 서브넷팅, CIDR, NAT

<details class="callout callout-question" markdown="1">
<summary class="callout-title" markdown="span">읽기 전에</summary>

1. 라우터가 패킷을 버리면 보낸 사람은 그 사실을 어떻게 알까? → [ICMP](/Hongs_Blog/studies/computer-communication/icmp/)
2. 학교가 받은 B 클래스 주소 하나를 학과 여러 곳에 나눠 주려면 어떻게 할까? → [서브넷팅](/Hongs_Blog/studies/computer-communication/subnetting/)
3. 집 공유기 아래 기기 다섯 대가 공인 IP 하나로 인터넷을 쓰는 방법은? → [NAT와 공유기](/Hongs_Blog/studies/computer-communication/nat/)

</details>


| 번호 | 개념 | 한 줄 | 개념 코드 | 연습 |
|---|---|---|---|---|
| 95 | [ICMP](/Hongs_Blog/studies/computer-communication/icmp/) | IP 패킷을 버린 노드가 출발지에게 이유를 알리는 제어 메시지(ping·traceroute) | [구현](/Hongs_Blog/studies/computer-communication/code/95_icmp_impl/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/95_icmp_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/95_icmp_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/95_icmp_fig2.svg) | — |
| 96 | [서브넷팅](/Hongs_Blog/studies/computer-communication/subnetting/) | 받은 주소의 호스트 부분을 마스크로 잘라 사이트 안에서 나눠 쓰기. 밖에서는 안 보인다 | [검증](/Hongs_Blog/studies/computer-communication/code/96_subnetting_verify/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/96_subnetting_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/96_subnetting_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/96_subnetting_fig2.svg) | — |
| 97 | [CIDR](/Hongs_Blog/studies/computer-communication/cidr/) | 2의 거듭제곱 연속 블록을 접두사 한 줄로 적고 병합해 주소와 표를 함께 아끼기 | [구현](/Hongs_Blog/studies/computer-communication/code/97_cidr_impl/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/97_cidr_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/97_cidr_fig1.svg) · [그림2](/Hongs_Blog/assets/notes/computer-communication/97_cidr_fig2.svg) | [서브넷·CIDR 포워딩 예제 사다리](/Hongs_Blog/studies/computer-communication/subnet-cidr-ladder/) · [문제 4 코드](/Hongs_Blog/studies/computer-communication/code/97_subnet-cidr-ladder_p4/) |
| 98 | [NAT와 공유기](/Hongs_Blog/studies/computer-communication/nat/) | 공유기가 (주소, 포트)를 바꾸고 표에 적어 공인 주소 하나를 여럿이 쓰게 한다 | [구현](/Hongs_Blog/studies/computer-communication/code/98_nat_impl/) · [그림 코드](/Hongs_Blog/studies/computer-communication/code/98_nat_plot/) · [그림1](/Hongs_Blog/assets/notes/computer-communication/98_nat_fig1.svg) | — |

떠올려 보기: 노트를 닫고 서브넷 마스크로 포워딩 표를 찾는 순서와 최장 접두사 일치를 쓰고, NAT 표가 바깥으로 나가는 패킷과 돌아오는 패킷을 어떻게 바꾸는지 그려 본다.

## 아직 배우지 않은 자료
- SWP 평가, 동시 논리 채널, VPN, IPv6, Mobile IP는 아직 정리하지 않았다.

## 다른 과목과의 연결
- [PCM](/Hongs_Blog/studies/computer-communication/pcm/) ↔ [표본화와 양자화](/Hongs_Blog/studies/signals-and-systems/sampling-quantization/) (3-1학기 신호 및 시스템): 같은 두 단계(재기, 반올림). 통신은 음성의 64 kbps로, 신호 및 시스템은 사진의 화소와 밝기 단계로 보인다
- [진폭·주파수·위상 변조](/Hongs_Blog/studies/computer-communication/digital-modulation/) ↔ [곱셈 성질과 진폭 변조](/Hongs_Blog/studies/signals-and-systems/multiplication-modulation/) (3-1학기 신호 및 시스템): 반송파를 곱하면 신호가 반송파 주파수 자리로 옮겨 간다
- [CRC](/Hongs_Blog/studies/computer-communication/crc/) ↔ [나눗셈과 합동](/Hongs_Blog/studies/discrete-math/modular-arithmetic/) (공학수학 이산수학): 나머지로 확인하는 같은 생각. CRC는 자리올림 없는 XOR 나눗셈이라 하드웨어로 거의 공짜다
- [NRZI와 맨체스터](/Hongs_Blog/studies/computer-communication/nrzi-manchester/) ↔ [명제와 논리 연산](/Hongs_Blog/studies/discrete-math/propositional-logic/) (공학수학 이산수학): 맨체스터 = 데이터 ⊕ 클럭, 같은 값을 두 번 XOR하면 사라진다
- [신호와 변조](/Hongs_Blog/studies/computer-communication/signal-and-modulation/) ↔ [파동과 빛](/Hongs_Blog/studies/human-interface-media/wave-and-light/) (4-1학기 휴먼 인터페이스 미디어): 같은 전자기파 스펙트럼의 다른 구간. 통신은 전파와 적외선을, 눈은 가시광을 쓴다
- [주파수 분할 다중화](/Hongs_Blog/studies/computer-communication/frequency-division-multiplexing/) ↔ [삼각함수 항등식](/Hongs_Blog/studies/college-math/trig-identities/), [푸리에 변환과 합성곱](/Hongs_Blog/studies/calculus/fourier-transform/) (공학수학): 반송파를 곱하면 신호가 다른 주파수 자리로 옮겨진다
- [점대점 링크](/Hongs_Blog/studies/computer-communication/point-to-point-link/) ↔ [거듭제곱함수와 지수함수 비교](/Hongs_Blog/studies/college-math/power-vs-exponential/) (공학수학 대학수학): 완전 연결의 링크 수 $$n(n-1)/2$$는 거듭제곱 증가
- [CDMA](/Hongs_Blog/studies/computer-communication/cdma/) ↔ [직교성과 직교 사영](/Hongs_Blog/studies/linear-algebra/orthogonal-projection/) (공학수학 선형대수학): 받은 신호를 코드와 내적해 나누는 수신식은 직교 기저에 대한 사영 계수와 같다. 코드가 기저, 받은 신호가 벡터, 사용자 데이터가 좌표다

## 흐름
```mermaid
graph LR
  n01["01 점대점 링크"]
  n02["02 다중 접근 링크"]
  n03["03 스위칭 네트워크"]
  n04["04 인터네트워크"]
  n05["05 전송 속도와 대역폭"]
  n06["06 회선 스위칭"]
  n07["07 버스티 트래픽"]
  n08["08 패킷 스위칭"]
  n09["09 회선 스위칭과 패킷 스위칭 비교"]
  n10["10 주소 지정"]
  n11["11 라우팅"]
  n12["12 다중화"]
  n13["13 시분할 다중화"]
  n14["14 주파수 분할 다중화"]
  n15["15 통계적 다중화"]
  n16["16 시분할 다중화와 통계적 다중화 비교"]
  n17["17 패킷 스위칭과 통계적 다중화 비교"]
  n18["18 프로세스 간 채널"]
  n19["19 계층화"]
  n20["20 프로토콜"]
  n21["21 프로토콜 그래프"]
  n22["22 캡슐화"]
  n23["23 OSI 참조 모델"]
  n24["24 인터넷 구조"]
  n25["25 소요시간"]
  n26["26 소요시간 분석"]
  n27["27 처리량"]
  n28["28 대역폭-지연 곱"]
  n29["29 데이터 링크 계층"]
  n30["30 노드"]
  n31["31 신호와 변조"]
  n32["32 유선 링크"]
  n33["33 가입자 선로"]
  n34["34 무선 링크"]
  n35["35 이동통신"]
  n36["36 위성통신"]
  n37["37 디지털 전송"]
  n38["38 PCM"]
  n39["39 진폭·주파수·위상 변조"]
  n40["40 NRZ와 클럭 복구"]
  n41["41 NRZI와 맨체스터"]
  n42["42 4B/5B"]
  n43["43 인코딩 방식 비교"]
  n01 --> n02
  n01 --> n03
  n03 --> n04
  n01 --> n05
  n03 --> n06
  n05 --> n06
  n05 --> n07
  n03 --> n08
  n05 --> n08
  n07 --> n08
  n06 --> n09
  n08 --> n09
  n03 --> n10
  n03 --> n11
  n10 --> n11
  n01 --> n12
  n05 --> n12
  n12 --> n13
  n05 --> n13
  n12 --> n14
  n05 --> n14
  n07 --> n15
  n10 --> n15
  n13 --> n15
  n13 --> n16
  n15 --> n16
  n08 --> n17
  n15 --> n17
  n04 --> n18
  n18 --> n19
  n19 --> n20
  n20 --> n21
  n12 --> n21
  n21 --> n22
  n19 --> n23
  n20 --> n23
  n23 --> n24
  n21 --> n24
  n05 --> n25
  n08 --> n25
  n25 --> n26
  n06 --> n26
  n08 --> n26
  n26 --> n27
  n05 --> n27
  n25 --> n28
  n05 --> n28
  n23 --> n29
  n01 --> n29
  n03 --> n30
  n08 --> n30
  n29 --> n31
  n05 --> n31
  n31 --> n32
  n32 --> n33
  n14 --> n33
  n31 --> n34
  n34 --> n35
  n12 --> n35
  n34 --> n36
  n25 --> n36
  n31 --> n37
  n37 --> n38
  n31 --> n39
  n37 --> n39
  n37 --> n40
  n05 --> n40
  n40 --> n41
  n41 --> n42
  n40 --> n43
  n41 --> n43
  n42 --> n43
  n44["44 바이트 중심 프레이밍"]
  n45["45 비트 채우기"]
  n46["46 프레이밍 방식 비교"]
  n47["47 오류 검출 코드"]
  n48["48 2차원 패리티"]
  n49["49 인터넷 체크섬"]
  n50["50 CRC"]
  n51["51 오류 검출 방식 비교"]
  n52["52 오류 복구와 FEC"]
  n53["53 ARQ와 순서 번호"]
  n29 --> n44
  n42 --> n44
  n22 --> n44
  n44 --> n45
  n44 --> n46
  n45 --> n46
  n44 --> n47
  n47 --> n48
  n47 --> n49
  n47 --> n50
  n48 --> n51
  n49 --> n51
  n50 --> n51
  n48 --> n52
  n52 --> n53
  n50 --> n53
  n54["54 정지 대기 사용률"]
  n55["55 슬라이딩 윈도우"]
  n56["56 슬라이딩 윈도우 사용률"]
  n57["57 Go-Back-N"]
  n58["58 Selective Repeat"]
  n59["59 Go-Back-N과 Selective Repeat 비교"]
  n60["60 슬라이딩 윈도우 세부 알고리즘"]
  n53 --> n54
  n25 --> n54
  n54 --> n55
  n53 --> n55
  n55 --> n56
  n54 --> n56
  n55 --> n57
  n53 --> n57
  n55 --> n58
  n57 --> n58
  n57 --> n59
  n58 --> n59
  n57 --> n60
  n55 --> n60
  n61["61 순서 번호 공간"]
  n62["62 슬라이딩 윈도우 구현"]
  n63["63 프로토콜 계층의 실체"]
  n64["64 이더넷 물리 구성"]
  n65["65 MAC 주소와 이더넷 프레임"]
  n66["66 CSMA/CD"]
  n67["67 이더넷 평가와 확장"]
  n68["68 토큰링과 FDDI"]
  n69["69 무선 LAN 구조"]
  n70["70 확산 스펙트럼"]
  n71["71 CDMA"]
  n72["72 숨은 노드와 노출 노드"]
  n73["73 CSMA/CA와 RTS/CTS"]
  n74["74 무선 LAN 이동성과 프레임"]
  n75["75 매체 접근 제어 방식 비교"]
  n76["76 네트워크 어댑터"]
  n77["77 스위치와 확장성 있는 네트워크"]
  n78["78 데이터그램"]
  n79["79 가상 회선 스위칭"]
  n80["80 가상 회선과 데이터그램 비교"]
  n81["81 소스 라우팅"]
  n82["82 스위치 성능"]
  n83["83 브리지와 확장 LAN"]
  n84["84 학습 브리지"]
  n85["85 ATM"]
  n86["86 인터넷과 IP 서비스 모델"]
  n87["87 리피터·브리지·라우터 비교"]
  n88["88 IP 패킷 헤더"]
  n89["89 단편화와 재조립"]
  n90["90 IP 주소와 클래스"]
  n91["91 데이터그램 포워딩"]
  n92["92 전달 과정에서 바뀌는 주소"]
  n93["93 ARP"]
  n94["94 DHCP"]
  n95["95 ICMP"]
  n96["96 서브넷팅"]
  n97["97 CIDR"]
  n98["98 NAT와 공유기"]
  n53 --> n61
  n55 --> n61
  n57 --> n61
  n58 --> n61
  n60 --> n62
  n61 --> n62
  n22 --> n62
  n20 --> n63
  n62 --> n63
  n02 --> n64
  n32 --> n64
  n64 --> n65
  n10 --> n65
  n50 --> n65
  n64 --> n66
  n65 --> n66
  n25 --> n66
  n66 --> n67
  n27 --> n67
  n02 --> n68
  n66 --> n68
  n34 --> n69
  n02 --> n69
  n69 --> n70
  n14 --> n70
  n70 --> n71
  n13 --> n71
  n14 --> n71
  n66 --> n72
  n69 --> n72
  n72 --> n73
  n66 --> n73
  n69 --> n74
  n73 --> n74
  n66 --> n75
  n68 --> n75
  n73 --> n75
  n30 --> n76
  n29 --> n76
  n03 --> n77
  n08 --> n77
  n77 --> n78
  n11 --> n78
  n77 --> n79
  n78 --> n79
  n78 --> n80
  n79 --> n80
  n77 --> n81
  n78 --> n81
  n77 --> n82
  n27 --> n82
  n65 --> n83
  n67 --> n83
  n77 --> n83
  n83 --> n84
  n80 --> n84
  n65 --> n84
  n79 --> n85
  n13 --> n85
  n38 --> n85
  n04 --> n86
  n22 --> n86
  n78 --> n86
  n83 --> n86
  n23 --> n87
  n83 --> n87
  n86 --> n87
  n86 --> n88
  n49 --> n88
  n22 --> n88
  n88 --> n89
  n86 --> n89
  n10 --> n90
  n86 --> n90
  n90 --> n91
  n88 --> n91
  n78 --> n91
  n22 --> n91
  n91 --> n92
  n65 --> n92
  n22 --> n92
  n88 --> n92
  n91 --> n93
  n65 --> n93
  n90 --> n94
  n93 --> n94
  n88 --> n95
  n86 --> n95
  n90 --> n96
  n91 --> n96
  n96 --> n97
  n90 --> n97
  n94 --> n98
  n91 --> n98
  n90 --> n98
```
{% endraw %}
