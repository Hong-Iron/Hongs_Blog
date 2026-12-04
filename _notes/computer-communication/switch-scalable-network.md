---
layout: "note"
title: "스위치와 확장성 있는 네트워크"
display_title: "스위치와 확장성 있는 네트워크 (Scalable Network)"
kind: "concept"
kind_label: "모델"
num: "77"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
aliases: ["Scalable Network", "Switch", "패킷 스위치", "packet switch", "입력 포트", "input port", "출력 포트", "output port", "스타 구성", "star topology"]
description: "컴퓨터 여러 대가 선 하나를 나눠 쓰면 한 대가 늘 때마다 모두의 몫이 줄어든다. 대신 컴퓨터마다 자기 선을 중계 상자(스위치)에 꽂으면, 새 컴퓨터를 붙여도 원래 있던 컴퓨터는 자기 선을 그대로 쓴다. 스위치끼리도 이어 붙일 수 있어서 멀리, 많이 넓혀 갈 수 있다. 단, 스위치…"
prev_url: "/studies/computer-communication/network-adapter/"
prev_title: "네트워크 어댑터"
next_url: "/studies/computer-communication/datagram/"
next_title: "데이터그램"
math: true
mermaid: false
code_count: 1
code_files: [{"t": "77_switch-scalable-network_plot.py", "u": "/studies/computer-communication/code/77_switch-scalable-network_plot/", "r": "그림 생성"}]
permalink: "/studies/computer-communication/switch-scalable-network/"
---
{% raw %}
<div class="callout callout-summary" markdown="1">
<div class="callout-title callout-title--default" markdown="span">요약</div>

컴퓨터 여러 대가 선 하나를 나눠 쓰면 한 대가 늘 때마다 모두의 몫이 줄어든다. 대신 컴퓨터마다 자기 선을 중계 상자(스위치)에 꽂으면, 새 컴퓨터를 붙여도 원래 있던 컴퓨터는 자기 선을 그대로 쓴다. 스위치끼리도 이어 붙일 수 있어서 멀리, 많이 넓혀 갈 수 있다. 단, 스위치 상자가 한꺼번에 넘길 수 있는 양에 한도가 있어서 그 안에서만 그렇다.

</div>


## 예시로 보기

[다중 접근 링크](/Hongs_Blog/studies/computer-communication/multiple-access-link/)처럼 컴퓨터들이 100 Mbps짜리 선 하나를 같이 쓴다고 하자. 모두가 동시에 보내면 선은 한 번에 한 대의 신호만 실을 수 있으니, $$n$$대가 시간을 나눠 쓴다. 한 대의 몫은 많아야 $$100/n$$ Mbps다. 4대면 25 Mbps, 16대면 6.25 Mbps다. 누가 새로 들어올 때마다 기존 컴퓨터가 느려진다.

이번에는 컴퓨터마다 100 Mbps 선 하나를 스위치에 꽂는다. 스위치는 들어온 데이터를 받는 쪽 컴퓨터의 선으로만 내보낸다. A가 B에게, C가 D에게 보내는 일이 서로 다른 선에서 동시에 일어난다. 그래서 컴퓨터마다 자기 선의 100 Mbps를 다 쓴다.

어? 그럼 스위치에는 몇 대든 붙여도 될까? 아니다. 모든 데이터가 스위치 안을 지나가므로, 스위치가 1초에 넘길 수 있는 총량이 한도가 된다. 스위치가 모두 합쳐 400 Mbps까지 넘긴다면, 4대가 동시에 100 Mbps씩 보낼 때 이미 꽉 찬다. 다섯 번째부터는 모두의 몫이 $$400/n$$으로 줄어든다[^s1].

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/77_switch-scalable-network_fig2.svg" alt="그림" width="592" height="332" loading="lazy">

가로축은 동시에 보내는 컴퓨터 수, 세로축은 한 대의 몫이다. 주황 선(선 하나를 나눠 씀)은 왼쪽 끝 100에서 바로 떨어진다. 파란 선(스위치)은 4대까지 100에 머물다가, 점선 오른쪽부터 줄어든다. 4대를 넘으면 두 선의 비는 늘 4배(= 400 ÷ 100)이고, 16대에서는 25와 6.25다. 모든 컴퓨터가 동시에 쉬지 않고 보내고, 받는 쪽이 서로 다르다고 가정한 그림이다. 선을 나눠 쓰는 쪽은 충돌 같은 손실을 빼고 그린 값이라 실제로는 더 낮다[^s1].

## 스위치가 하는 일

스위치는 선이 여러 개 꽂히는 상자다. 스위치 쪽에서 보면 선이 꽂히는 자리 하나하나가 포트(port)다. 선 하나는 양방향으로 데이터를 실어 나르지만, 스위치를 그릴 때는 들어오는 쪽과 나가는 쪽을 나눠서 그린다. 데이터가 들어오는 자리를 입력 포트, 나가는 자리를 출력 포트라 부른다.

스위치가 하는 일은 한 줄이다. 입력 포트로 들어온 패킷의 머리말(헤더)에서 목적지 주소를 읽고, 그 목적지 쪽 출력 포트로 내보낸다. 이 일을 통틀어 포워딩(forwarding)이라 부른다.

스위치마다 컴퓨터 몇 대와 다른 스위치 몇 대가 꽂힌다. 스위치 하나를 가운데 두고 선들이 별 모양으로 뻗어 나가서, 이런 모양을 스타 구성(star topology)이라 부른다. 스위치의 포트 수는 정해져 있지만, 스위치끼리 이어 붙이면 컴퓨터 수와 거리를 얼마든지 늘릴 수 있다[^s2].

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/77_switch-scalable-network_fig1.svg" alt="그림" width="587" height="231" loading="lazy">

왼쪽은 포트만 보는 그림이다. 세 입력 포트에 T3, T3, STS-1이라는 종류의 선이 들어오고, 위쪽 T3로 들어온 패킷(주황 화살표)이 아래쪽 STS-1 출력 포트로 나간다. T3와 STS-1은 각각 약 45 Mbps, 약 52 Mbps의 장거리 전용선 규격이다. 스위치는 속도가 서로 다른 선도 함께 꽂을 수 있다[^s2].

오른쪽은 같은 스위치를 범용 컴퓨터로 만든 모습이다. 스위치도 결국 CPU, 메모리, 그리고 둘을 랜카드(인터페이스)와 잇는 I/O 버스로 된 컴퓨터다. 패킷은 세 단계를 거친다.

1. 파란 화살표: 인터페이스 1로 들어온 패킷이 버스를 타고 메모리에 통째로 저장된다(store).
2. 보라 화살표: CPU가 메모리에 있는 헤더의 목적지 주소를 읽고 어느 출력 포트로 보낼지 정한다.
3. 주황 화살표: 메모리의 패킷이 다시 버스를 타고 인터페이스 2로 나간다(forward).

이 순서가 [패킷 스위칭](/Hongs_Blog/studies/computer-communication/packet-switching/)의 저장 후 전달(store-and-forward)이 스위치 안에서 일어나는 모습이다. 패킷 하나가 버스를 두 번 지난다는 점이 스위치가 얼마나 빨리 일할 수 있는지를 정한다([스위치 성능](/Hongs_Blog/studies/computer-communication/switch-performance/)).

어느 그림을 써야 할까? "패킷이 어디로 가나"만 따질 때는 왼쪽 그림으로 충분하다. 스위치가 초당 얼마나 넘길 수 있는지 따질 때는 오른쪽 그림이 필요하다.

### 2계층과 3계층이 나눠 하는 일

출발지 S에서 목적지 D까지 가는 길에 스위치가 셋 있으면, 데이터는 선 네 개를 차례로 건넌다. 선 하나를 건너는 일은 이미 배운 [데이터 링크 계층](/Hongs_Blog/studies/computer-communication/data-link-layer/)(2계층)이 한다. 프레임 나누기, 오류 검출, 재전송이 모두 여기에 들어간다. 3계층(네트워크 계층)이 새로 하는 일은 스위치마다 "다음에 어느 선으로 보낼까"를 정하는 것 하나다.

이 갈림길 장치를 부르는 이름이 여럿이다. 전통적인 통신에서는 스위치 또는 교환기라 부르고, 인터넷에서는 라우터(router)라 부른다. 하는 일은 같다. 모두 [노드](/Hongs_Blog/studies/computer-communication/node-hardware/)의 한 종류다.

### 출력 포트를 정하는 세 가지 방법

출력 포트를 무엇을 보고 정하느냐에 따라 방법이 셋이다.

| 방법 | 패킷 헤더에 적힌 것 | 스위치가 하는 일 |
|---|---|---|
| [데이터그램](/Hongs_Blog/studies/computer-communication/datagram/) | 목적지의 완전한 주소 | 패킷마다 표에서 주소를 찾는다 |
| [가상 회선](/Hongs_Blog/studies/computer-communication/virtual-circuit/) | 미리 만든 길의 번호 | 번호로 표의 칸을 바로 꺼낸다 |
| [소스 라우팅](/Hongs_Blog/studies/computer-communication/source-routing/) | 지날 포트 번호의 목록 | 적힌 번호대로 내보낸다 |

## 정의

<div class="callout callout-definition" markdown="1">
<div class="callout-title" markdown="span">패킷 스위치</div>

패킷 스위치는 입력 포트와 출력 포트를 여럿 가진 장치다. 입력 포트로 들어온 패킷을 저장한 뒤, 헤더에 적힌 정보로 출력 포트 하나를 골라 내보낸다.

기호로 쓰면, 포트가 $$k$$개인 스위치에서 포트 $$i$$의 전송률을 $$R_i$$(초당 비트 수), 스위치가 1초에 넘길 수 있는 총량을 $$C$$라 하자. 어느 순간이든 스위치를 지나는 트래픽의 합은

$$\sum_{i=1}^{k} r_i \le \min\Big(C,\ \sum_{i=1}^{k} R_i\Big)$$

를 넘지 못한다. $$r_i$$는 포트 $$i$$로 실제 나가는 전송률이다.

</div>


이 식은 "스위치를 지나는 총량은 스위치 한도와 포트들 합 중 작은 쪽을 넘지 못한다"고 읽는다. 위 예에서 100 Mbps 포트 16개면 포트 합은 1,600 Mbps지만 $$C = 400$$이라 총량은 400 Mbps까지다. 그래서 16대가 동시에 보내면 한 대에 25 Mbps씩이다[^s1].

<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 그림 2의 몫(4대까지 100 Mbps, 5대 80, 8대 50, 16대 25와 6.25, 4대 이상에서 늘 4배), 총량이 400 Mbps를 넘지 않음 — [77_switch-scalable-network_plot.py](/Hongs_Blog/studies/computer-communication/code/77_switch-scalable-network_plot/)</div>

</div>


## 활용

- 건물 안 이더넷은 예전에는 선 하나를 나눠 썼지만, 지금은 컴퓨터마다 선 하나를 스위치에 꽂는 구성이 보통이다. 이 스위치(LAN 스위치)도 안에서는 저장 후 전달을 하는 패킷 스위치다([브리지와 확장 LAN](/Hongs_Blog/studies/computer-communication/bridge-extended-lan/)).
- 인터넷의 라우터는 데이터그램 방식으로 출력 포트를 정하는 스위치다.
- 스위치 하나에 포트가 많아지면, 범용 컴퓨터의 버스가 먼저 막힌다. 그래서 큰 스위치는 전용 하드웨어로 만든다([스위치 성능](/Hongs_Blog/studies/computer-communication/switch-performance/)).

## 연결

- 선수: [스위칭 네트워크](/Hongs_Blog/studies/computer-communication/switched-network/)(중간을 거쳐 잇는 까닭과 선 개수), [패킷 스위칭](/Hongs_Blog/studies/computer-communication/packet-switching/)(저장 후 전달의 지연)
- 비교: [다중 접근 링크](/Hongs_Blog/studies/computer-communication/multiple-access-link/)는 선 하나를 나눠 써서 컴퓨터가 늘면 모두 느려진다.
- 다음: 출력 포트를 정하는 세 방법 [데이터그램](/Hongs_Blog/studies/computer-communication/datagram/), [가상 회선 스위칭](/Hongs_Blog/studies/computer-communication/virtual-circuit/), [소스 라우팅](/Hongs_Blog/studies/computer-communication/source-routing/)과 [스위치 성능](/Hongs_Blog/studies/computer-communication/switch-performance/)
- 스위치 안의 랜카드: [네트워크 어댑터](/Hongs_Blog/studies/computer-communication/network-adapter/)

## 자주 하는 오해

<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"스위치를 쓰면 컴퓨터를 몇 대 붙여도 기존 컴퓨터는 느려지지 않는다"</div>

틀렸다. 컴퓨터마다 자기 선이 있으니 그럴듯해 보인다. 하지만 모든 패킷이 스위치 안의 같은 버스와 메모리를 지나간다. 스위치 전체가 400 Mbps까지 넘긴다면, 100 Mbps로 보내는 컴퓨터가 4대일 때 이미 꽉 찬다. 8대가 동시에 보내면 한 대에 50 Mbps로 줄어든다. 기존 컴퓨터가 느려지지 않는 것은 스위치 용량의 한도 안에서만이다.

</div>


## 확인 문제

<details markdown="1"><summary markdown="span"><b>C1</b> 스위치로 간접 연결한 네트워크가 확장성이 있다고 하는 이유 세 가지와, 그중 하나에 붙는 조건을 쓰라.</summary>


**답:** ① 지리적으로 넓게 넓힐 수 있다. ② 많은 수의 호스트를 붙일 수 있다. ③ 새 호스트를 붙여도 기존 호스트의 성능이 떨어지지 않는다. ③에는 "스위치 용량의 한도 안에서만"이라는 조건이 붙는다.<br>
**흔한 오답:** 조건을 빼고 ③만 외우는 것. 스위치도 한꺼번에 넘길 수 있는 양에 한도가 있다.

</details>

<details markdown="1"><summary markdown="span"><b>C2</b> 선 하나를 나눠 쓰는 네트워크에서는 컴퓨터를 하나 붙이면 모두가 느려지는데, 스위치 네트워크에서는 (한도 안에서) 그렇지 않은 이유는?</summary>


**답:** 선을 나눠 쓰면 한 번에 한 컴퓨터만 보낼 수 있어서, 컴퓨터가 늘수록 각자 차례가 드물어진다. 스위치에서는 컴퓨터마다 자기 선이 있고, 스위치가 패킷을 받는 쪽 선으로만 내보낸다. 그래서 서로 다른 쌍의 통신이 동시에 일어나고, 새 컴퓨터는 자기 선만 더한다.

</details>

<details markdown="1"><summary markdown="span"><b>C3</b> 포트마다 100 Mbps이고 스위치 전체가 1초에 600 Mbps까지 넘기는 스위치에 컴퓨터 10대가 꽂혀 있다. 10대가 모두 동시에 서로 다른 상대에게 쉬지 않고 보내면 한 대의 몫은? 몇 대까지는 100 Mbps를 다 쓰는가?</summary>


**답:** 한 대에 60 Mbps(600 ÷ 10). 6대까지는 100 Mbps를 다 쓴다(6 × 100 = 600).<br>
**흔한 오답:** 100 Mbps. 포트 속도만 보고 스위치 전체 한도를 빼먹었다.

</details>

[^s1]: 스위치 전체 400 Mbps는 같은 장의 스위치 성능 예(800 Mbps 버스의 절반)를 가져다 쓴 값이다. 모든 컴퓨터가 동시에 보내고 받는 쪽이 서로 다르다는 가정, 충돌·오버헤드는 무시한다는 가정을 두었다. 그림과 값은 [77_switch-scalable-network_plot.py](/Hongs_Blog/studies/computer-communication/code/77_switch-scalable-network_plot/)가 만들고 확인했다.
[^s2]: Peterson & Davie, *Computer Networks: A Systems Approach*, 3.1절과 2장의 링크 종류 표를 따랐다.
{% endraw %}
