---
layout: "note"
title: "매체 접근 제어 방식 비교"
display_title: "매체 접근 제어 방식 비교 (CSMA/CD, 토큰 패싱, CSMA/CA)"
kind: "concept"
kind_label: "비교"
num: "75"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
aliases: ["MAC 비교", "매체접근제어 비교", "CSMA/CD vs Token Passing vs CSMA/CA", "이더넷 토큰링 무선 LAN 비교", "경쟁 방식과 제어 방식", "충돌 확률과 충돌 비용"]
description: "여러 기기가 선 하나(또는 공중)를 나눠 쓸 때 누가 언제 보낼지 정하는 세 방법은, 부딪힘(충돌)을 어떻게 다루느냐로 갈린다. 유선 이더넷은 비었으면 일단 들어가고, 부딪히면 바로 알아채고 멈춰 손해를 줄인다. 토큰링은 \"보낼 권리\"를 적은 표(토큰)를 차례로 돌려 부딪힘을 아예…"
prev_url: "/studies/computer-communication/wlan-mobility/"
prev_title: "무선 LAN 이동성과 프레임"
next_url: "/studies/computer-communication/network-adapter/"
next_title: "네트워크 어댑터"
math: false
mermaid: false
code_count: 1
code_files: [{"t": "75_mac-protocols-compared_verify.py", "u": "/studies/computer-communication/code/75_mac-protocols-compared_verify/", "r": "검증"}]
permalink: "/studies/computer-communication/mac-protocols-compared/"
---
{% raw %}
<div class="callout callout-summary" markdown="1">
<div class="callout-title callout-title--default" markdown="span">요약</div>

여러 기기가 선 하나(또는 공중)를 나눠 쓸 때 누가 언제 보낼지 정하는 세 방법은, 부딪힘(충돌)을 어떻게 다루느냐로 갈린다. 유선 이더넷은 비었으면 일단 들어가고, 부딪히면 바로 알아채고 멈춰 손해를 줄인다. 토큰링은 "보낼 권리"를 적은 표(토큰)를 차례로 돌려 부딪힘을 아예 없애는 대신, 한산할 때도 표가 올 때까지 기다린다. 무선 LAN은 부딪혀도 알아챌 수 없어서, 짧은 신호로 먼저 자리를 잡아 부딪혀도 짧은 신호끼리 부딪히게 한다. 어느 쪽이 나은지는 기기와 데이터가 얼마나 몰리는지(부하)와 매체가 유선인지 무선인지로 정해진다.

</div>


## 어느 쪽일까

<details markdown="1"><summary markdown="span">1. 사무실 케이블 LAN에 PC가 20대 있다. 대부분 시간은 한산하고, 가끔 몇 대가 짧게 보낸다.</summary>


**CSMA/CD(이더넷).** 한산하면 부딪힐 일이 드물다. 비었을 때 곧바로 들어가니 기다리는 시간이 거의 없다. 토큰 패싱은 보낼 것이 없는 기기를 거쳐 표가 돌아올 때까지 기다려야 해서 이런 환경에서는 손해다. 케이블이라 충돌 감지도 된다.

</details>

<details markdown="1"><summary markdown="span">2. 기계 50대가 늘 보낼 데이터를 잔뜩 쌓아 두고, 모두가 자기 차례를 공평하게 얻어야 하는 유선망이다.</summary>


**토큰 패싱.** 부하가 높으면 CSMA/CD는 충돌이 잦아져 선의 상당 부분을 충돌과 물러서기에 쓴다. 토큰 패싱은 충돌이 없고, 표가 한 바퀴씩 돌아 모두가 차례대로(라운드 로빈) 쓴다. 표를 쥐고 있을 수 있는 시간에 상한이 있어서 한 기기가 독차지하지도 못한다.

</details>

<details markdown="1"><summary markdown="span">3. 강의실 무선 공유기 하나에 노트북 100대가 붙어 있고, 벽과 거리 때문에 서로 안 들리는 노트북이 많다.</summary>


**CSMA/CA, RTS/CTS를 켠다(문턱을 낮춘다).** 무선이라 보내면서 충돌을 들을 수 없으니 CSMA/CD는 처음부터 안 된다. 서로 안 들리는 노트북(숨은 노드)이 많으니, 공유기가 사방에 뿌리는 CTS로 자리를 잡는 편이 낫다. 기기가 많아 충돌이 잦으니 짧은 RTS에서 부딪히게 하는 이득이 크다.

</details>

<details markdown="1"><summary markdown="span">4. 집에서 무선으로 휴대폰 한 대만 공유기에 붙어 있다.</summary>


**CSMA/CA, RTS/CTS는 끈다(문턱을 높인다).** 여전히 무선이라 CSMA/CD는 쓸 수 없다. 하지만 부딪힐 상대가 거의 없으니 매번 노크하는 시간만 낭비다. 들어 보고 무작위로 기다렸다 바로 보내는 기본 동작만 쓴다.

</details>

## 결정적 차이

충돌로 버리는 시간의 합은 대략 "충돌이 얼마나 자주 나는가(확률)"와 "한 번 날 때 얼마나 버리는가(한 번의 비용)"의 곱이다. 세 방식은 이 두 값 중 어디를 얼마나 줄이느냐가 다르다. 아래 표를 보기 전에 빈 표를 만들어 세 칸을 직접 채워 보면 좋다. 이 비교는 각자 스스로 정리해야 자기 것이 된다.

| | CSMA/CD (이더넷) | 토큰 패싱 (토큰링, FDDI) | CSMA/CA (무선 LAN) |
|---|---|---|---|
| 충돌에 대비하는 방법 | 일단 들어가고, 부딪히면 처리한다(경쟁 방식) | 차례를 정해 부딪힘을 막는다(제어 방식, 신호등) | 짧은 신호로 먼저 자리를 잡는다(중간) |
| 정상일 때 충돌 확률 | 있다. 부하가 높을수록 커진다 | 0 | 있다. 단 RTS끼리만 부딪힌다 |
| 충돌 한 번의 비용 | 작다. 보내면서 듣다가 최악이라도 64바이트 안에 멈춘다 | 없다 | 작다. RTS 20바이트와 CTS를 기다린 시간 |
| 확률을 낮추는 장치 | 충돌 뒤 지수 백오프 | 차례(토큰) 자체 | 비어도 바로 안 들어가는 무작위 대기, 충돌 뒤 지수 백오프 |
| 비용을 낮추는 장치 | 충돌 감지(CD)와 즉시 멈춤 | 필요 없음 | RTS/CTS(데이터 충돌을 RTS 충돌로 바꿈) |
| 늘 드는 비용(MAC 오버헤드) | 거의 없다. 들어 보기만 한다 | 표를 계속 돌리고, 한산해도 표를 기다린다 | RTS·CTS·ACK 교환과 대기 간격 |
| 잘 맞는 환경 | 낮은 부하 | 높은 부하, 공평함이 중요할 때 | 무선. 기기가 많으면 RTS/CTS를 켠다 |
| 덤으로 할 수 있는 일 | 거의 없다(사전 약속이 없으니) | 우선순위, 예약 | NAV로 채널 예약, 절전 |
| 복잡도와 그 뒤 | 단순하다. 50년 동안 속도를 올리며 확장했다 | 복잡하다. 랜카드가 비싸고 지금은 거의 안 쓴다 | 복잡하다. 초기 랜카드가 비쌌다 |



충돌 한 번에 버리는 양을 같은 단위로 놓으면 차이가 잘 보인다. 1,500바이트 데이터가 부딪힐 때, 충돌 감지가 없으면 1,500바이트를 다 버린다. CSMA/CD는 10 Mbps에서 최악이라도 51.2 μs, 곧 512비트(64바이트)를 보내는 동안 알아채고 멈춘다. 약 23분의 1이다. RTS/CTS는 20바이트 RTS만 부딪히니 75분의 1이다. 토큰 패싱은 0이다[^s1].

그렇다면 버리는 양이 0인 토큰 패싱이 늘 이길까? 아니다. 토큰 패싱은 충돌 대신 기다림을 치른다. 기기 A, B, C, D 중 A만 보낼 것이 있어도, A는 보낸 뒤 표가 B, C, D를 거쳐 돌아올 때까지 기다린다. 한산할 때는 비었으면 바로 들어가는 CSMA/CD가 빠르고, 붐빌 때는 충돌이 없는 토큰 패싱이 낫다. 결국 고르는 기준은 실제 환경에서 무엇이 얼마나 자주 일어나느냐(빈도)다. 자주 일어나는 경우에 드는 비용을 최소로 하고, 드문 경우는 비싸게 처리해도 괜찮다.

단순함도 무시할 수 없다. 기능이 많은 토큰링은 프로토콜이 복잡해 랜카드 값이 비쌌다. 고칠 곳이 많으니 넓혀 가기도 어렵다. 이더넷은 단순해서, 호환을 지키며 속도와 구조를 계속 바꿔 50년 가까이 쓰이고 있다.

<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 충돌 한 번에 버리는 양(CSMA/CD 64바이트, RTS 20바이트, 충돌 감지 없음 1,500바이트)과 그 비(약 23배, 75배) — [75_mac-protocols-compared_verify.py](/Hongs_Blog/studies/computer-communication/code/75_mac-protocols-compared_verify/)</div>

</div>


## 셋 다 아닐 때

- **선을 아예 나눠 쓰지 않는다.** 스위치에 기기마다 전용 선을 꽂으면(스위치 이더넷) 각 기기가 선 하나를 혼자 쓴다. 보내는 선과 받는 선이 따로 있으면(전이중) 충돌 자체가 없어 매체 접근 제어가 할 일이 거의 없다([이더넷 평가와 확장](/Hongs_Blog/studies/computer-communication/ethernet-evaluation/))[^s2].
- **미리 정해 나눈다.** 기기 수가 고정되어 있고 꾸준히 보내는 전화 같은 경우는 시간, 주파수, 부호로 미리 몫을 나누는 편이 낫다([시분할 다중화](/Hongs_Blog/studies/computer-communication/time-division-multiplexing/), [주파수 분할 다중화](/Hongs_Blog/studies/computer-communication/frequency-division-multiplexing/), [CDMA](/Hongs_Blog/studies/computer-communication/cdma/))[^s2].
- **가운데서 하나씩 묻는다.** 중앙의 한 기기가 다른 기기들에게 차례로 "보낼 것 있니?"라고 묻는 방식(폴링)도 있다. 802.11에도 공유기가 이렇게 묻는 선택 모드(PCF)가 있어서, 802.11 프레임의 세부 종류에 CF-Poll이 들어 있다. 다만 실제 제품에서는 거의 쓰이지 않는다[^s3].

## 확인 문제

<details markdown="1"><summary markdown="span"><b>C1</b> CSMA/CD, 토큰 패싱, CSMA/CA 각각에서 "충돌 확률을 낮추는 장치"와 "충돌 한 번의 비용을 낮추는 장치"를 쓰라(없으면 없다고 쓴다).</summary>


**답:** CSMA/CD: 확률은 충돌 뒤 지수 백오프, 비용은 충돌 감지와 즉시 멈춤. 토큰 패싱: 확률은 차례(토큰)로 0이 되고, 비용을 낮출 장치는 필요 없다. CSMA/CA: 확률은 무작위 대기와 충돌 뒤 지수 백오프, 비용은 RTS/CTS.<br>
**흔한 오답:** CD와 RTS/CTS를 확률을 낮추는 장치로 쓰는 것. 둘 다 동시에 보내려는 시도 자체는 줄이지 못하고, 한 번 부딪힐 때 버리는 양만 줄인다.

</details>

<details markdown="1"><summary markdown="span"><b>C2</b> 토큰 패싱은 충돌이 없는데도 한산한 LAN에서는 CSMA/CD보다 느리다. 왜인가? 붐빌 때는 왜 거꾸로 되는가?</summary>


**답:** 한산할 때는 보낼 기기가 하나뿐이어도 표가 다른 기기를 다 거쳐 돌아올 때까지 기다려야 한다. CSMA/CD는 비었으면 바로 보낸다. 붐빌 때는 CSMA/CD에서 충돌과 물러서기가 잦아 선을 낭비하지만, 토큰 패싱은 충돌 없이 차례대로 모두 보낸다.<br>
**이유:** 토큰 패싱은 충돌 비용을 "표를 기다리는 시간"으로 바꿔 미리 낸다. 그 비용은 부하와 상관없이 늘 든다.

</details>

<details markdown="1"><summary markdown="span"><b>C3</b> 무선 LAN이 이더넷의 CSMA/CD를 그대로 쓰지 못하는 이유와, 대신 RTS/CTS를 늘 켜 두지도 않는 이유를 각각 한 문장으로 쓰라.</summary>


**답:** 무선에서는 서로 안 들리는 기기(숨은 노드) 때문에 보내는 쪽이 충돌을 들을 수 없어 CD가 안 된다. RTS/CTS는 충돌이 없어도 매번 드는 비용이라, 기기가 적거나 데이터가 짧으면 아끼는 것보다 쓰는 것이 많다.<br>
**흔한 오답:** "무선은 CD 회로가 비싸서"만 쓰는 것. 회로를 만들어도 숨은 노드의 충돌은 들리지 않는다.

</details>

[^s1]: 64바이트는 51.2 μs × 10 Mbps에서, 20바이트는 802.11 RTS 프레임 길이에서 왔다. 충돌 뒤의 잼 신호와 CTS를 기다리는 시간은 넣지 않았다.
[^s2]: '셋 다 아닐 때'의 첫 두 경우는 이 비교 문서의 범위 밖에서 가져왔다. 전이중이면 충돌이 없다는 점은 Peterson & Davie, *Computer Networks* 2.6절(이더넷)의 설명이다.
[^s3]: PCF가 선택 사항이고 제품에서 거의 쓰이지 않는다는 점은 Kurose & Ross, *Computer Networking* 7.3절의 설명이다.
{% endraw %}
