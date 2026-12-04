---
layout: "note"
title: "스위치 성능"
display_title: "스위치 성능 (Switch Performance)"
kind: "concept"
kind_label: "기법"
num: "82"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
aliases: ["Switch Performance", "총 대역폭", "aggregate bandwidth", "초당 패킷 수", "pps", "packets per second", "I/O 버스 병목"]
description: "범용 컴퓨터로 만든 스위치는 두 군데에서 막힌다. 하나는 모든 패킷이 두 번씩 지나가는 컴퓨터 안의 통로(I/O 버스)라서, 스위치가 넘기는 총량은 이 통로 속도의 절반을 넘지 못한다. 다른 하나는 CPU가 1초에 처리할 수 있는 패킷 개수다. 긴 패킷이 많으면 통로가, 짧은 패킷…"
prev_url: "/studies/computer-communication/source-routing/"
prev_title: "소스 라우팅"
next_url: "/studies/computer-communication/bridge-extended-lan/"
next_title: "브리지와 확장 LAN"
math: true
mermaid: false
code_count: 2
code_files: [{"t": "82_switch-performance_plot.py", "u": "/studies/computer-communication/code/82_switch-performance_plot/", "r": "그림 생성"}, {"t": "82_switch-performance_verify.py", "u": "/studies/computer-communication/code/82_switch-performance_verify/", "r": "검증"}]
permalink: "/studies/computer-communication/switch-performance/"
---
{% raw %}
<div class="callout callout-summary" markdown="1">
<div class="callout-title callout-title--default" markdown="span">요약</div>

범용 컴퓨터로 만든 스위치는 두 군데에서 막힌다. 하나는 모든 패킷이 두 번씩 지나가는 컴퓨터 안의 통로(I/O 버스)라서, 스위치가 넘기는 총량은 이 통로 속도의 절반을 넘지 못한다. 다른 하나는 CPU가 1초에 처리할 수 있는 패킷 개수다. 긴 패킷이 많으면 통로가, 짧은 패킷이 많으면 개수가 먼저 한계가 되므로, 포트 속도만 보고 성능을 어림하면 틀린다.

</div>


## 예시로 보기

100 Mbps 포트가 16개 달린 스위치를 샀다고 하자. 포트들이 모두 서로 다른 상대에게 동시에 보내면 이론상 $$100 \times 16 = 1{,}600$$ Mbps, 곧 1.6 Gbps가 스위치를 지난다. 그런데 이 스위치가 정말 1.6 Gbps를 넘길 수 있을까? 스위치 안을 들여다봐야 답할 수 있다.

[스위치와 확장성 있는 네트워크](/Hongs_Blog/studies/computer-communication/switch-scalable-network/)의 그림 1처럼, 패킷은 인터페이스에서 버스를 타고 메모리에 저장되고, CPU가 출력 포트를 정한 뒤, 다시 버스를 타고 출력 인터페이스로 나간다. 패킷 하나가 버스를 두 번 지나고, 메모리에도 쓰기 한 번, 읽기 한 번으로 두 번 닿는다.

### 첫째 한계: 버스

버스를 두 번 지나므로, 스위치가 1.6 Gbps를 넘기려면 버스는 그 두 배인 3.2 Gbps를 실어 날라야 한다. 거꾸로 말하면 스위치를 지나는 총량(총 대역폭, aggregate bandwidth)은 버스 대역폭의 절반이다.

예를 들어 버스가 800 Mbps면 총 대역폭은 400 Mbps다. 100 Mbps 포트로 치면 4개 분량이다. 포트를 16개 달아도 동시에 꽉 차게 쓸 수 있는 것은 4개뿐이다. 이 400 Mbps를 모든 포트의 호스트가 나눠 쓴다.

메모리도 두 번씩 닿으니 메모리 속도도 같은 한계를 만든다. 보통의 PC 수준 컴퓨터에서는 버스가 메모리보다 느려서 버스가 먼저 한계가 된다. 버스를 특수하게 빠르게 만들면 그다음에는 메모리가 한계가 될 수 있다.

### 둘째 한계: 초당 패킷 수

패킷이 들어오고 나갈 때마다 인터페이스는 CPU에게 "일이 생겼다"고 알린다(인터럽트). CPU는 하던 일을 저장해 두고, 패킷을 처리하고, 다시 원래 일로 돌아온다. 이 전환에 시간이 들어서 CPU가 1초에 처리할 수 있는 패킷 개수에 한도가 생긴다. 이 개수를 pps(packets per second, 초당 패킷 수)라 부른다.

범용 컴퓨터는 초당 15,000~100,000개쯤을 처리한다. 이 개수가 비트로 얼마인지는 패킷 길이에 달려 있다. 처리량은 "초당 패킷 수 × 패킷 하나의 비트 수"다.

1. *64바이트 패킷의 비트 수:* $$64 \times 8 = 512$$비트.
2. *초당 100,000개면:* $$100{,}000 \times 512 = 51{,}200{,}000$$비트, 곧 51.2 Mbps.
3. *초당 15,000개면:* $$15{,}000 \times 512 = 7{,}680{,}000$$비트, 곧 7.68 Mbps.

버스가 400 Mbps까지 넘길 수 있어도, 짧은 패킷만 오면 이 스위치는 많아야 51.2 Mbps밖에 못 넘긴다. 같은 100,000개라도 1,500바이트 패킷이면 $$100{,}000 \times 12{,}000 = 1.2$$ Gbps라서 이번에는 버스 400 Mbps가 먼저 막힌다. 1,500바이트는 64바이트의 약 23배다.


<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/82_switch-performance_fig1.svg" alt="그림" width="610" height="376" loading="lazy">

가로축은 패킷 길이, 세로축은 스위치를 지나는 총 처리량이다. 파란 선(초당 100,000개)은 왼쪽 64바이트의 51.2 Mbps에서 곧게 올라가다가, 500바이트에서 주황 점선(버스 한계 400 Mbps)에 닿는다. 그 오른쪽은 패킷이 아무리 길어도 400 Mbps에 머문다. 점선으로 이어진 부분은 버스가 없다면 낼 수 있었던 값이다. 초록 선(초당 15,000개)은 1,500바이트에서도 180 Mbps라서 끝까지 개수가 한계다.

## 정의

<div class="callout callout-definition" markdown="1">
<div class="callout-title" markdown="span">범용 컴퓨터 스위치의 처리량 한계</div>

패킷이 I/O 버스를 두 번 지나고, CPU가 초당 정해진 개수의 패킷만 처리하는 스위치에서, 스위치를 지나는 총 처리량은 버스 대역폭의 절반과 "초당 패킷 수 × 패킷 길이" 가운데 작은 쪽을 넘지 못한다.

기호로 쓰면

$$X \le \min\left(\frac{B}{2},\ P \cdot L\right)$$

- $$X$$: 스위치를 지나는 총 처리량(초당 비트 수)
- $$B$$: I/O 버스 대역폭(초당 비트 수)
- $$P$$: CPU가 1초에 처리하는 패킷 수(pps)
- $$L$$: 패킷 하나의 길이(비트). 길이가 섞여 있으면 패킷 개수로 낸 평균 길이를 쓴다.

</div>


두 한계가 같아지는 패킷 길이는 $$L^* = B / (2P)$$다. 패킷이 이보다 짧으면 개수가, 길면 버스가 한계다. 800 Mbps 버스, 초당 100,000개면 $$L^* = 400{,}000{,}000 \div 100{,}000 = 4{,}000$$비트, 곧 500바이트다. 초당 15,000개면 약 3,333바이트라서, 이더넷 패킷 최대 길이 1,500바이트 안에서는 늘 개수가 한계다.

<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 800 Mbps → 400 Mbps → 100 Mbps 포트 4개, 16포트 1.6 Gbps에 버스 3.2 Gbps, 7.68·51.2 Mbps, 1,500바이트에서 1.2 Gbps와 버스 한계, 갈림점 500바이트와 3,333바이트, 예제와 카드의 값 — [82_switch-performance_verify.py](/Hongs_Blog/studies/computer-communication/code/82_switch-performance_verify/). 그림 — [82_switch-performance_plot.py](/Hongs_Blog/studies/computer-communication/code/82_switch-performance_plot/)</div>

</div>


## 예제

**예제 · 길이가 섞인 트래픽.** 버스 2 Gbps, 초당 200,000개를 처리하는 스위치에 64바이트 패킷과 1,500바이트 패킷이 개수로 반반 온다. 최대 처리량은[^s2]?

1. *평균 길이:* 패킷 개수로 평균을 낸다. $$(64 + 1{,}500) \div 2 = 782$$바이트 $$= 6{,}256$$비트.
2. *개수 한계:* $$200{,}000 \times 6{,}256 = 1{,}251{,}200{,}000$$비트/초, 약 1.25 Gbps.
3. *버스 한계:* $$2 \div 2 = 1$$ Gbps.
4. *작은 쪽:* 1 Gbps. 이 섞임에서는 버스가 한계다.

같은 스위치에 64바이트만 오면 $$200{,}000 \times 512 = 102.4$$ Mbps라서 처리량이 10분의 1로 떨어진다. 평균만 보고 어림하면 짧은 패킷이 몰리는 순간을 놓친다.

## 활용

- **이 계산을 알아보는 신호.** "버스가 몇 Mbps일 때 몇 Mbps 포트를 몇 개 지원하나", "pps가 얼마일 때 64바이트 패킷이면 몇 Mbps인가"처럼 스위치 내부 구조와 패킷 길이가 함께 나오는 문제다. 두 한계를 따로 구하고 작은 쪽을 고른다.
- **큰 스위치.** 포트가 4~8개인 작은 스위치는 보통 컴퓨터의 버스로 충분하다. 32개, 64개로 늘면 버스가 심하게 막혀서 버스를 특수하게 만든다. 그러면 다음에는 메모리가 한계가 될 수 있다. 한 부분만 보고 단정하지 말고 전체 경로를 따져야 한다. 아주 큰 스위치는 범용 컴퓨터 대신 전용 하드웨어로 만든다[^s3].
- **흔한 실수.** pps에 패킷 길이 하나만 곱해 성능을 단정하는 것. 실제 트래픽에는 짧은 패킷과 긴 패킷이 섞여 있어서, 짧은 패킷이 많은 환경에서는 대역폭보다 초당 패킷 수가 더 중요해진다. 버스를 한 번만 지난다고 보고 총 대역폭을 버스 대역폭과 같게 잡는 것도 흔하다.

## 연결

- 선수: [스위치와 확장성 있는 네트워크](/Hongs_Blog/studies/computer-communication/switch-scalable-network/)(스위치 안에서 패킷이 지나는 길), [처리량](/Hongs_Blog/studies/computer-communication/throughput/)
- 인터페이스가 패킷을 메모리로 옮기고 CPU에 알리는 방법: [네트워크 어댑터](/Hongs_Blog/studies/computer-communication/network-adapter/)
- 다른 과목: 인터럽트 처리 비용과 버스·메모리 대역폭은 컴퓨터 구조와 운영체제에서 배운 내용 그대로다.

## 자주 하는 오해

<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"포트 16개짜리 100 Mbps 스위치는 1.6 Gbps를 넘긴다"</div>

틀렸다. 포트 속도를 더한 값은 포트 쪽 선이 낼 수 있는 최대일 뿐이다. 범용 컴퓨터로 만든 스위치에서는 패킷이 버스를 두 번 지나서, 800 Mbps 버스라면 총 400 Mbps, 포트 4개 분량만 넘긴다. 짧은 패킷이 많으면 CPU가 초당 처리하는 개수에 먼저 걸려 그보다도 훨씬 적다. 64바이트 패킷에 초당 100,000개면 51.2 Mbps다.

</div>


## 확인 문제

<details markdown="1"><summary markdown="span"><b>C1</b> 범용 컴퓨터로 만든 스위치의 총 대역폭이 I/O 버스 대역폭의 절반인 이유를 스위치 안에서 패킷이 지나는 길로 설명하라.</summary>


**답:** 패킷은 입력 인터페이스에서 버스를 타고 메모리에 저장되고(1번), CPU가 출력 포트를 정한 뒤 메모리에서 버스를 타고 출력 인터페이스로 나간다(2번). 스위치를 지나는 1비트마다 버스는 2비트를 실어 날라야 하므로 총량은 버스의 절반이다.<br>
**흔한 오답:** "들어오는 쪽과 나가는 쪽이 버스를 반씩 나눠 쓰니까"라고만 쓰는 것. 핵심은 같은 패킷이 버스를 두 번 지난다는 것이다.

</details>

<details markdown="1"><summary markdown="span"><b>C2</b> 1 Gbps 포트 8개가 모두 동시에 꽉 차게 일하도록 스위치를 만들려 한다. 평균 패킷 길이가 250바이트라면 I/O 버스 대역폭과 CPU의 초당 패킷 처리 수는 각각 얼마 이상이어야 하나?</summary>


**답:** 버스 16 Gbps 이상, 초당 4,000,000개 이상.<br>
**풀이:** 총량은 $$8 \times 1 = 8$$ Gbps. 버스는 두 번 지나므로 $$2 \times 8 = 16$$ Gbps. 패킷 하나는 $$250 \times 8 = 2{,}000$$비트이므로 $$8 \times 10^9 \div 2{,}000 = 4{,}000{,}000$$개.

</details>

<details markdown="1"><summary markdown="span"><b>C3</b> 버스 2 Gbps, 초당 200,000개를 처리하는 스위치가 있다. (가) 1,500바이트 패킷만 올 때와 (나) 64바이트 패킷만 올 때, 각각 무엇이 한계이고 최대 처리량은 얼마인가?</summary>


**답:** (가) 버스가 한계, 1 Gbps. 개수로는 $$200{,}000 \times 12{,}000 = 2.4$$ Gbps까지 되지만 버스 절반이 1 Gbps다. (나) 개수가 한계, $$200{,}000 \times 512 = 102.4$$ Mbps. 버스 1 Gbps에 한참 못 미친다.<br>
**이유:** 갈림점은 $$B/(2P) = 10^9 \div 200{,}000 = 5{,}000$$비트, 곧 625바이트다. 이보다 길면 버스, 짧으면 개수가 한계다.

</details>

[^s2]: 모두 [82_switch-performance_verify.py](/Hongs_Blog/studies/computer-communication/code/82_switch-performance_verify/)로 확인했다. C3의 갈림점 625바이트는 $$10^9 / 200{,}000 / 8$$이다.
[^s3]: 큰 스위치를 전용 하드웨어(스위칭 패브릭)로 만든다는 설명은 Peterson & Davie, *Computer Networks: A Systems Approach*, 3.4절의 내용이다.
{% endraw %}
