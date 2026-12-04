---
layout: "note"
title: "리피터·브리지·라우터 비교"
display_title: "리피터·브리지·라우터 비교"
kind: "concept"
kind_label: "비교"
num: "87"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
aliases: ["Repeater vs Bridge vs Router", "리피터", "Repeater", "브리지", "Bridge", "라우터", "Router", "계층 1 연결", "계층 2 연결", "계층 3 연결"]
description: "세 장치는 모두 두 네트워크 사이에 서서 데이터를 건네준다. 다른 점은 받은 것을 얼마나 깊이 뜯어보느냐다. 리피터는 전기 신호만 되살려 그대로 내보내고, 브리지는 프레임을 끝까지 받아 주소를 본 뒤 보낼지 말지 정하며, 라우터는 네트워크의 봉투까지 모두 벗겨 IP 주소를 보고 새…"
prev_url: "/studies/computer-communication/internet-service-model/"
prev_title: "인터넷과 IP 서비스 모델"
next_url: "/studies/computer-communication/ip-header/"
next_title: "IP 패킷 헤더"
math: false
mermaid: false
code_count: 1
code_files: [{"t": "87_repeater-bridge-router_plot.py", "u": "/studies/computer-communication/code/87_repeater-bridge-router_plot/", "r": "그림 생성"}]
permalink: "/studies/computer-communication/repeater-bridge-router/"
---
{% raw %}
<div class="callout callout-summary" markdown="1">
<div class="callout-title callout-title--default" markdown="span">요약</div>

세 장치는 모두 두 네트워크 사이에 서서 데이터를 건네준다. 다른 점은 받은 것을 얼마나 깊이 뜯어보느냐다. 리피터는 전기 신호만 되살려 그대로 내보내고, 브리지는 프레임을 끝까지 받아 주소를 본 뒤 보낼지 말지 정하며, 라우터는 네트워크의 봉투까지 모두 벗겨 IP 주소를 보고 새 봉투에 담아 보낸다. 깊이 뜯어볼수록 양쪽 네트워크가 서로 달라도 되지만, 그만큼 장치가 할 일이 많아진다.

</div>


## 어느 쪽일까

같은 건물의 두 LAN을 잇거나, 서로 다른 네트워크를 이어야 하는 상황이다. 리피터, 브리지, 라우터 가운데 무엇이 맞는지, 나머지는 왜 안 되는지 먼저 답해 본다.

1. 같은 10 Mbps 이더넷인데, 선이 너무 길어 끝에서 신호가 약해진다. 신호만 다시 살려 선을 더 늘리고 싶다.
<details markdown="1"><summary markdown="span">답</summary>


리피터. 양쪽이 같은 이더넷이고 속도도 같으니 신호를 되살려 내보내기만 하면 된다. 브리지나 라우터도 잇기는 하지만, 프레임을 받아 저장했다가 내보내느라 할 일이 더 많다.

</details>

{: start="2"}
2. 한쪽은 100 Mbps 이더넷, 다른 쪽은 10 Mbps 이더넷이다. 한 네트워크처럼 묶고 싶다.
<details markdown="1"><summary markdown="span">답</summary>


브리지. 프레임을 통째로 받아 메모리에 두었다가 10 Mbps 쪽 선이 빌 때 내보내므로, 속도 차이를 버퍼가 받아 준다. 리피터는 들어온 신호를 그 자리에서 되살려 보내므로 양쪽 속도가 같아야 한다.

</details>

{: start="3"}
3. 한쪽은 이더넷, 다른 쪽은 FDDI 링이다. 프레임 모양과 주소 쓰는 법이 다르다.
<details markdown="1"><summary markdown="span">답</summary>


라우터. 브리지는 프레임을 손대지 않고 넘기므로 양쪽 MAC이 같아야 한다. 라우터는 이더넷 머리말을 모두 떼고 IP 머리말만 본 뒤 FDDI 머리말을 새로 붙인다.

</details>

{: start="4"}
4. 두 층의 LAN이 같은 이더넷이다. 한 층 안에서만 오가는 프레임이 다른 층까지 퍼져 그쪽 선을 붐비게 하는 것을 막고 싶다.
<details markdown="1"><summary markdown="span">답</summary>


브리지. 목적지가 같은 쪽에 있으면 건너보내지 않는다(필터링). 리피터는 모든 신호를 그대로 반대편에 내보내니 붐빔이 그대로 퍼진다. 라우터도 막을 수는 있지만, 같은 이더넷끼리 잇는 데 IP까지 올라갈 필요는 없다.

</details>

## 결정적 차이

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/87_repeater-bridge-router_fig1.svg" alt="그림" width="601" height="492" loading="lazy">

세 줄 모두 왼쪽 끝이 스테이션 A, 오른쪽 끝이 스테이션 B, 가운데가 잇는 장치다. 아래에서 위로 읽으면 층이 올라간다. 파란 칸과 주황 칸은 네트워크 1과 네트워크 2가 따로 가져도 되는 층이고, 회색 칸은 양쪽이 같아야 하는 층이다. 아래 줄의 리피터는 맨 아래 물리층에서 바로 꺾여 나가므로 달라도 되는 층이 없다. 가운데 줄의 브리지는 링크층까지 올라가므로 물리층만 달라도 된다. 위 줄의 라우터는 기존 망 계층 위의 IP까지 올라가므로 물리, 링크, 망이 모두 달라도 된다[^s1].

<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 장치마다 양쪽이 달라도 되는 층(리피터 없음, 브리지 1층, 라우터 1~3층)과 올라가는 층의 순서 — [87_repeater-bridge-router_plot.py](/Hongs_Blog/studies/computer-communication/code/87_repeater-bridge-router_plot/)</div>

</div>


| | 리피터 | 브리지 | 라우터 |
|---|---|---|---|
| 잇는 층 | 1계층(물리) | 2계층(링크) | 3계층 위(IP) |
| 받아서 보는 것 | 전기 신호 | 프레임의 MAC 주소 | IP 머리말의 목적지 IP 주소 |
| 양쪽이 달라도 되는 것 | 없음(속도까지 같아야 한다) | 물리층(예: 100 Mbps와 10 Mbps) | 물리, 링크, 망 모두 |
| 머리말을 바꾸나 | 아니다 | 아니다. 프레임을 그대로 넘긴다 | 아래층 머리말을 떼고 새로 붙인다 |
| 다 받고 나서 보내나 | 아니다. 신호를 받는 대로 내보낸다 | 프레임을 다 받아 저장한 뒤 보낸다 | 패킷을 다 받아 저장한 뒤 보낸다 |
| 이어진 결과 | 하나의 더 긴 LAN | 하나의 확장 LAN(한 네트워크) | 여러 네트워크가 이어진 인터넷 |

가장 중요한 줄은 "양쪽이 달라도 되는 것"이다. 장치가 어느 층까지 올라가서 받은 것을 다시 만들어 보내느냐가 그 아래 층의 자유를 정한다. 리피터는 신호를 다시 만들기만 하니 신호가 같아야 한다. 브리지는 프레임을 받아 다시 신호로 만들어 보내니, 신호(물리층)는 새로 시작한다. 라우터는 IP 패킷만 남기고 모두 다시 만드니, IP 아래의 모든 층이 새로 시작한다.

브리지는 신호를 되살려 보내는 일에 "주소를 보고 필요한 쪽으로만 보낸다"를 더한 장치라서, 똑똑한 리피터라고도 부른다. 하지만 브리지는 프레임을 바꾸지 않으므로 양쪽의 MAC 방식이 같아야 한다. 이더넷과 FDDI처럼 다른 네트워크를 잇지 못하는 것이 브리지의 한계이고, 그 자리를 라우터가 채운다([브리지와 확장 LAN](/Hongs_Blog/studies/computer-communication/bridge-extended-lan/)).

## 둘 다 아닐 때

- **네트워크 안의 스위치.** X.25나 ATM 네트워크 안의 스위치는 네트워크와 네트워크를 잇지 않는다. 한 네트워크 안에서 자기 네트워크의 머리말만 보고 다음 스위치로 넘긴다. 위 표의 어디에도 들어가지 않고, IP도 없다([인터넷과 IP 서비스 모델](/Hongs_Blog/studies/computer-communication/internet-service-model/)).
- **집의 공유기.** 한 상자 안에 라우터와, 포트 여러 개짜리 브리지인 LAN 스위치가 함께 들어 있다. 집 안 컴퓨터끼리는 LAN 스위치가 잇고, 집 밖 인터넷으로 나갈 때는 라우터가 잇는다. 장치 하나가 두 층에서 따로 일하는 경우다([NAT와 공유기](/Hongs_Blog/studies/computer-communication/nat/))[^s2].

## 확인 문제

<details markdown="1"><summary markdown="span"><b>C1</b> 서로 다른 두 네트워크를 이을 때, 아래 각 경우에 리피터·브리지·라우터 가운데 쓸 수 있는 것을 모두 쓰라. (가) 둘 다 10 Mbps 이더넷 (나) 100 Mbps 이더넷과 10 Mbps 이더넷 (다) 이더넷과 점대점 전용선(PPP)</summary>


**답:** (가) 셋 다 쓸 수 있다. (나) 브리지, 라우터. (다) 라우터만.<br>
**이유:** 달라도 되는 층이 리피터는 없음, 브리지는 물리층, 라우터는 물리·링크·망이다. (나)는 물리층(속도)만 다르고, (다)는 링크층의 프레임 방식까지 다르다.<br>
**흔한 오답:** (가)에 리피터만 쓰는 것. 더 높은 층의 장치는 아래 층이 같을 때도 잇는다. 할 일이 많을 뿐이다.

</details>

<details markdown="1"><summary markdown="span"><b>C2</b> 브리지는 양쪽 물리층의 속도가 달라도 되는데 리피터는 왜 같아야 하나?</summary>


**답:** 브리지는 프레임을 끝까지 받아 메모리에 저장한 뒤, 나갈 쪽 선을 다시 잡아 그 선의 속도로 내보낸다. 저장해 두는 버퍼가 속도 차이를 받아 준다. 리피터는 들어오는 신호에서 비트를 읽는 대로 바로 신호로 되살려 내보낸다. 저장해 둘 곳이 없으니 들어오는 속도와 나가는 속도가 같아야 한다.

</details>

<details markdown="1"><summary markdown="span"><b>C3</b> 이더넷의 A가 라우터 R을 거쳐 FDDI의 B에게 보낸다. 같은 그림에서 R 자리에 브리지를 두었다고 하자. (가) R을 지난 뒤 프레임의 머리말은 R에 들어오기 전과 같은가? (나) 브리지를 두면 왜 B가 받지 못하나?</summary>


**답:** (가) 다르다. R은 이더넷 머리말과 꼬리말을 떼고 IP 패킷만 남긴 뒤 FDDI 머리말을 새로 붙인다. IP 머리말 안쪽만 그대로다. (나) 브리지는 이더넷 프레임을 바꾸지 않고 FDDI 쪽으로 내보내려 한다. FDDI 쪽 장치는 이더넷 프레임 모양을 읽지 못한다. 브리지는 양쪽 MAC 방식이 같을 때만 쓸 수 있다.

</details>

[^s1]: 장치마다 달라도 되는 층(리피터 없음, 브리지 1층, 라우터 1~3층)을 같은 코드에서 확인한다.
[^s2]: 브리지와 LAN 스위치의 관계([브리지와 확장 LAN](/Hongs_Blog/studies/computer-communication/bridge-extended-lan/))와 공유기 문서를 이은 것이다.
{% endraw %}
