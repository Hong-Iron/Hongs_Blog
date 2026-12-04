---
layout: "note"
title: "브리지와 확장 LAN"
display_title: "브리지와 확장 LAN (Bridges and Extended LANs)"
kind: "concept"
kind_label: "모델"
num: "83"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
aliases: ["Bridge", "Bridges and Extended LANs", "Extended LAN", "확장 LAN", "LAN segment", "LAN 세그먼트", "필터링", "Filtering", "계층-2 연결", "Level-2 connection", "brouter"]
description: "신호를 다시 만들어 넘기기만 하는 리피터로 LAN 두 개를 이으면, 한쪽에서 보낸 신호가 무조건 다른 쪽에도 퍼진다. 브리지는 프레임을 통째로 받아 목적지 주소를 보고, 받을 사람이 건너편에 있을 때만 넘긴다. 그래서 양쪽 LAN이 각자 동시에 일할 수 있고, 보내는 쪽과 받는 쪽…"
prev_url: "/studies/computer-communication/switch-performance/"
prev_title: "스위치 성능"
next_url: "/studies/computer-communication/learning-bridge/"
next_title: "학습 브리지"
math: false
mermaid: false
code_count: 1
code_files: [{"t": "83_bridge-extended-lan_plot.py", "u": "/studies/computer-communication/code/83_bridge-extended-lan_plot/", "r": "그림 생성"}]
permalink: "/studies/computer-communication/bridge-extended-lan/"
---
{% raw %}
<div class="callout callout-summary" markdown="1">
<div class="callout-title callout-title--default" markdown="span">요약</div>

신호를 다시 만들어 넘기기만 하는 리피터로 LAN 두 개를 이으면, 한쪽에서 보낸 신호가 무조건 다른 쪽에도 퍼진다. 브리지는 프레임을 통째로 받아 목적지 주소를 보고, 받을 사람이 건너편에 있을 때만 넘긴다. 그래서 양쪽 LAN이 각자 동시에 일할 수 있고, 보내는 쪽과 받는 쪽은 가운데에 브리지가 있는지조차 모른다. 대신 이더넷과 이더넷처럼 같은 종류의 LAN만 이을 수 있고, 건물 하나를 넘을 만큼 크게 키우기는 어렵다.

</div>


## 예시로 보기

LAN 하나에는 선 길이와 붙일 수 있는 컴퓨터 수에 한계가 있다([이더넷 평가와 확장](/Hongs_Blog/studies/computer-communication/ethernet-evaluation/)). 건물이 커지면 층마다 LAN을 한 토막씩 깔고 토막끼리 잇는다. 이렇게 이은 전체를 확장 LAN(extended LAN)이라 부르고, 한 토막 한 토막을 LAN 세그먼트(LAN segment)라 부른다. LAN을 잇는 일이 워낙 흔해서, 이은 전체를 그냥 LAN이라 부르고 토막을 세그먼트라 불러도 같은 이야기다. 전체를 보느냐 한 토막을 보느냐의 차이일 뿐이다.

토막을 이을 때 따져야 할 것이 하나 더 있다. 같은 층에는 같은 연구실이나 같은 학과 컴퓨터가 모여 있다. 그래서 대부분의 통신은 한 토막 안에서 끝나고, 토막을 건너는 통신은 드물다. 그런데 리피터로 이으면 토막 안에서 끝날 통신도 모든 토막에 다 퍼진다. 컴퓨터가 늘수록 선 하나를 나눠 쓰는 사람이 늘어 느려진다.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/83_bridge-extended-lan_fig2.svg" alt="그림" width="627" height="306" loading="lazy">

왼쪽은 리피터로, 오른쪽은 브리지로 이은 같은 두 LAN이다. 같은 순간에 1이 3에게, 11이 13에게 보낸다. 왼쪽에서는 두 프레임이 LAN A와 LAN B에 모두 실려, 두 LAN이 한 선을 둘이 나눠 쓰는 꼴이 된다. 오른쪽에서는 LAN A에 1→3만, LAN B에 11→13만 실린다. 두 전송이 서로 기다리지 않고 동시에 끝난다[^s1].

브리지는 목적지 주소를 보고 넘길지(포워드, forward) 버릴지(필터링, filtering) 정한다. 스테이션 1~10이 LAN A에, 11~20이 LAN B에 있다고 하자. 브리지는 LAN A에서 주소 11~20으로 가는 프레임만 받아 LAN B에 다시 내보내고, LAN B에서는 주소 1~10으로 가는 프레임만 LAN A로 넘긴다. 1이 10에게 보내는 동안 11은 12에게 보낼 수 있다. 가끔 1이 20에게 보낼 때만 브리지가 프레임을 건너편으로 넘긴다.

## 브리지가 하는 일

넘길지 버릴지 정하려면 프레임 머리말의 목적지 주소를 읽어야 한다. 그러려면 신호에서 비트를 뽑아 프레임 하나를 끝까지 받아야 한다. 프레임을 받아 주소를 읽는 것은 2계층([데이터 링크 계층](/Hongs_Blog/studies/computer-communication/data-link-layer/))의 일이다. 비트를 받자마자 다시 내보내는 리피터는 1계층 장치이고, 브리지는 2계층 장치다.

"프레임을 받는다(accept)"는 말은 곧 메모리에 일단 쌓아 둔다는 뜻이다. 쌓아 둔 뒤 넘길지 버릴지 정하니, 브리지의 속은 쌓았다가 넘기는(store-and-forward) [패킷 스위치](/Hongs_Blog/studies/computer-communication/packet-switching/)와 같다. 리피터와 근본부터 다른 점이 이것이다.

프레임을 버려 LAN을 나누면 성능이 좋아진다. 그렇다면 둘로 나눌 것 없이 넷으로 나누면 더 좋다. 브리지에 포트를 여러 개 달아 토막마다 하나씩 이으면, 서로 건너지 않는 통신은 모두 동시에 흐른다. 끝까지 나눠 포트 하나에 컴퓨터 하나만 붙이면 그것이 LAN 스위치다. LAN 스위치가 프레임을 넘길 곳을 정하는 방법은 [학습 브리지](/Hongs_Blog/studies/computer-communication/learning-bridge/)에서 다룬다.

## 2계층에서 잇는다는 것

브리지는 프레임에 머리말을 하나도 붙이지 않고, 원래 머리말을 고치지도 않는다. 네트워크 계층 주소(IP 주소 같은 것)도 갖지 않는다.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/83_bridge-extended-lan_fig1.svg" alt="그림" width="600" height="389" loading="lazy">

위쪽은 보내는 스테이션에서 브리지를 거쳐 받는 스테이션까지 프레임이 지나는 여덟 순간(t1~t8)이고, 아래쪽은 그 순간의 프레임 모양이다. 왼쪽 스테이션은 내려가며 LLC 머리말과 MAC 머리말·꼬리말을 붙인다(t1→t3). 브리지는 MAC 층까지만 올라갔다 다시 내려간다. 맨 아래 줄을 보면 브리지에 들어가기 전(t4)과 나온 뒤(t5)의 프레임이 똑같다. 오른쪽 스테이션은 같은 머리말을 거꾸로 떼어 낸다(t6→t8)[^s2].

받는 쪽이 받은 프레임은 브리지가 아니라 리피터를 거쳤어도, 아예 선 하나로 바로 이어졌어도 똑같다. 그래서 보내는 쪽과 받는 쪽은 가운데에 무엇이 있었는지 가려낼 수 없다. 밖에서 보면 브리지는 포트가 여럿 달린 상자, 곧 [노드](/Hongs_Blog/studies/computer-communication/node-hardware/)다. 하지만 네트워크 계층에서 보면 브리지는 보이지 않는다(invisible). 선(링크)의 한 부분일 뿐이다. 그래서 브리지로 이은 확장 LAN 전체는 네트워크 두 개가 아니라 네트워크 하나다.

머리말을 새로 쓰지 않으니 양쪽 LAN은 같은 2계층 방식을 써야 한다. 이더넷이면 반대편도 이더넷이다. 1계층은 달라도 된다. 한쪽이 100 Mbps, 다른 쪽이 10 Mbps여도, 브리지가 프레임을 메모리에 받아 두었다가 느린 쪽 속도에 맞춰 다시 내보내기 때문이다.

## 브리지와 LAN 스위치의 한계

LAN 스위치는 빠르고 값도 싸다. 그렇다면 온 세상을 LAN 스위치로 이으면 어떨까? 그렇게는 쓰지 못한다.

- **크게 키울 수 없다(확장성 부족).** 브리지는 LAN을 넓히는 용도에 맞춰, 조금이라도 복잡한 경우는 손해를 보더라도 단순하게 처리하도록 만들었다. 넘길 곳을 스스로 배우는 방식은 확장 LAN 안의 모든 컴퓨터 주소를 표에 담아야 하고, 모르는 주소는 모든 포트로 내보낸다[^s3]. 모두에게 보내는 프레임(방송, broadcast)은 브리지가 늘 모든 포트로 넘기므로, LAN을 아무리 잘게 나눠도 확장 LAN 전체에 퍼진다[^s3].
- **종류가 다른 LAN은 잇지 못한다(이질성 불허).** 앞 절에서 본 대로 머리말을 바꾸지 않으니, 서로 다른 2계층 방식의 LAN을 잇지 못한다.
- **보이지 않는다는 점을 조심한다(투명성).** 브리지는 실제로는 프레임을 쌓았다 넘기는 장치인데, 양 끝에서는 없는 것처럼 보인다. 브리지가 있다고 가정하고 무엇을 만들거나, 반대로 없다고 가정하고 시스템을 짜지 않는 편이 좋다.

그래서 브리지와 LAN 스위치는 학교 하나, 건물 하나, 집 하나 안에서 쓴다. 정리하면 이것은 2계층 스위치다. 겉으로 연결된 모양과 속의 동작은 패킷 스위치이고, 일은 2계층에서만 한다. 그래서 이은 전체를 선 하나로 여길 수 있다.

LAN 스위치와 라우터는 속에서 하는 일(쌓았다 넘기기)이 같다. 그래서 같은 하드웨어에 소프트웨어만 바꿔, 2계층 스위치로도 돌리고 3계층 라우터로도 돌리는 장비가 많다. 이런 장비를 brouter(bridge + router)라고 부른다. 집집마다 있는 공유기가 그 예로, 안에 LAN 스위치와 라우터가 함께 들어 있다. 라우터는 [인터넷과 IP 서비스 모델](/Hongs_Blog/studies/computer-communication/internet-service-model/)에서, 세 장치의 차이는 [리피터·브리지·라우터 비교](/Hongs_Blog/studies/computer-communication/repeater-bridge-router/)에서 다룬다.

<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 그림 2의 두 LAN에 실리는 프레임(리피터는 두 LAN 모두 2개, 브리지는 1개씩), 그림 1에서 t3~t6 프레임이 같음, 카드 C2의 답 — [83_bridge-extended-lan_plot.py](/Hongs_Blog/studies/computer-communication/code/83_bridge-extended-lan_plot/)</div>

</div>


## 연결

- 선수: [MAC 주소와 이더넷 프레임](/Hongs_Blog/studies/computer-communication/ethernet-frame/)(브리지가 읽는 목적지 주소), [이더넷 평가와 확장](/Hongs_Blog/studies/computer-communication/ethernet-evaluation/)(LAN을 늘리는 이유), [스위치와 확장성 있는 네트워크](/Hongs_Blog/studies/computer-communication/switch-scalable-network/)(쌓았다 넘기는 스위치)
- 이어서: [학습 브리지](/Hongs_Blog/studies/computer-communication/learning-bridge/)(넘길 곳을 스스로 배우기)
- 비교: [리피터·브리지·라우터 비교](/Hongs_Blog/studies/computer-communication/repeater-bridge-router/)

## 자주 하는 오해

<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"브리지는 포트가 있는 장치이니, 브리지로 이은 두 LAN은 서로 다른 네트워크다"</div>

틀렸다. 브리지는 실제로 포트가 여럿 달린 상자이고 속에서 프레임을 쌓았다 넘기니, 라우터처럼 네트워크를 나누는 장치로 보이기 쉽다. 하지만 브리지는 네트워크 계층 주소가 없고 프레임을 하나도 고치지 않는다. 받는 쪽이 받은 프레임은 리피터를 거쳤을 때와 같다(위 그림 1의 t4와 t5). 그래서 네트워크 계층에서는 브리지가 선의 일부이고, 확장 LAN 전체가 네트워크 하나다.

</div>


## 확인 문제

<details markdown="1"><summary markdown="span"><b>C1</b> 리피터는 비트를 받자마자 내보낸다. 브리지는 왜 프레임 하나를 끝까지 받은 뒤에야 내보낼 수 있나? 이 차이 때문에 브리지가 리피터와 달리 할 수 있게 되는 일 두 가지는?</summary>


**답:** 넘길지 버릴지 정하려면 머리말의 목적지 주소를 읽어야 하고, 그러려면 비트를 모아 프레임을 완성해야 한다(2계층 일). 그 결과 (1) 건너편에 받을 사람이 없는 프레임을 버려 양쪽 LAN이 동시에 일할 수 있고, (2) 프레임을 메모리에 쌓아 두므로 양쪽 LAN의 1계층 속도가 달라도 된다.<br>
**흔한 오답:** "주소를 보면 된다"에서 멈추는 것. 주소를 보려면 프레임을 받아 쌓아야 하고, 그래서 브리지의 속은 쌓았다 넘기는 패킷 스위치가 된다는 점까지 이어야 한다.

</details>

<details markdown="1"><summary markdown="span"><b>C2</b> 스테이션 1~10은 LAN A에, 11~20은 LAN B에 있고 브리지가 둘을 잇는다. 같은 순간에 2→7, 12→15, 3→18이 출발한다. LAN A와 LAN B에는 각각 어떤 프레임이 실리나? 브리지 대신 리피터였다면?</summary>


**답:** 브리지: LAN A에 2→7과 3→18, LAN B에 12→15와 3→18. 리피터: 세 프레임이 두 LAN 모두에 실린다.<br>
**이유:** 브리지는 목적지가 건너편인 3→18만 넘기고, 2→7과 12→15는 자기 LAN 안에서 끝나니 버린다. 그래도 LAN B에서는 12→15와 넘어온 3→18이 한 선을 나눠 써야 한다.

</details>

<details markdown="1"><summary markdown="span"><b>C3</b> 컴퓨터 B가 A에게서 프레임을 받았다. 그 프레임만 보고, A와 B 사이에 브리지가 있었는지 리피터가 있었는지 가려낼 수 있나? 그렇게 되는 까닭은?</summary>


**답:** 가려낼 수 없다. 브리지는 머리말을 붙이지도 고치지도 않아, 리피터를 거쳤거나 선으로 바로 이어졌을 때와 프레임이 똑같다.<br>
**덧붙임:** 라우터를 거쳤다면 다르다. 라우터는 3계층에서 이어서, 받은 프레임의 2계층 머리말을 떼고 새 머리말을 붙여 내보낸다[^s4].

</details>

[^s1]: 리피터와 브리지의 차이를 한 장면으로 보이려고 [83_bridge-extended-lan_plot.py](/Hongs_Blog/studies/computer-communication/code/83_bridge-extended-lan_plot/)로 그렸고, 각 LAN에 실리는 프레임을 같은 코드로 계산해 확인했다.
[^s2]: 순간마다의 프레임 모양을 같은 코드로 확인했다.
[^s3]: 표에 모든 주소를 담아야 하고 모르는 주소와 방송 프레임은 모든 포트로 내보낸다는 풀이는 [학습 브리지](/Hongs_Blog/studies/computer-communication/learning-bridge/)의 규칙과 Peterson & Davie, *Computer Networks: A Systems Approach*의 브리지와 LAN 스위치 절("Limitations of Bridges")에 따른 것이다.
[^s4]: 라우터가 2계층 머리말을 새로 붙인다는 점은 [인터넷과 IP 서비스 모델](/Hongs_Blog/studies/computer-communication/internet-service-model/)의 봉투 씌우고 벗기기에서 나온다.
{% endraw %}
