---
layout: "note"
title: "데이터그램"
display_title: "데이터그램 (Datagram)"
kind: "concept"
kind_label: "모델"
num: "78"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
aliases: ["Datagram", "데이터그램 방식", "비연결성", "connectionless", "비연결형", "포워딩 테이블", "forwarding table", "라우팅 테이블", "routing table"]
description: "편지처럼 패킷마다 받는 사람의 완전한 주소를 적어 보내고, 스위치는 패킷이 올 때마다 그 주소를 표에서 찾아 갈 방향을 정한다. 미리 길을 닦는 준비가 없어서 보낼 것이 생기면 바로 보낼 수 있고, 중간 길이 끊겨도 주소가 있으니 다른 길로 돌아간다. 대신 같은 곳으로 가는 패킷이…"
prev_url: "/studies/computer-communication/switch-scalable-network/"
prev_title: "스위치와 확장성 있는 네트워크"
next_url: "/studies/computer-communication/virtual-circuit/"
next_title: "가상 회선 스위칭"
math: true
mermaid: false
code_count: 1
code_files: [{"t": "78_datagram_plot.py", "u": "/studies/computer-communication/code/78_datagram_plot/", "r": "그림 생성"}]
permalink: "/studies/computer-communication/datagram/"
---
{% raw %}
<div class="callout callout-summary" markdown="1">
<div class="callout-title callout-title--default" markdown="span">요약</div>

편지처럼 패킷마다 받는 사람의 완전한 주소를 적어 보내고, 스위치는 패킷이 올 때마다 그 주소를 표에서 찾아 갈 방향을 정한다. 미리 길을 닦는 준비가 없어서 보낼 것이 생기면 바로 보낼 수 있고, 중간 길이 끊겨도 주소가 있으니 다른 길로 돌아간다. 대신 같은 곳으로 가는 패킷이 줄줄이 와도 매번 처음부터 표를 찾고, 패킷이 다른 길로 가면 순서가 뒤바뀔 수 있다.

</div>


## 예시로 보기

스위치는 들어온 패킷을 어느 출력 포트로 내보낼지 정해야 한다([스위치와 확장성 있는 네트워크](/Hongs_Blog/studies/computer-communication/switch-scalable-network/)). 패킷에 아무 정보도 없으면 스위치는 정할 수가 없다. 가장 단순한 방법은 패킷 머리말(헤더)에 목적지 주소를 통째로 적는 것이다.

호스트 A가 호스트 B에게 패킷을 보낸다. 헤더에는 목적지 주소 "B"만 적혀 있다.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/78_datagram_fig1.svg" alt="그림" width="585" height="353" loading="lazy">

그림은 스위치 3개(S1, S2, S3)와 호스트 8개(A~H)로 된 네트워크다. 스위치 옆의 작은 숫자가 포트 번호다. 주황 점선을 따라가 보면 다음과 같다.

1. A의 패킷이 S1에 들어온다. S1은 헤더의 B를 보고 자기 표에서 "B → 1번 포트"를 찾아 1번 포트로 내보낸다.
2. 패킷이 S2의 3번 포트로 들어온다. S2도 똑같이 B를 찾는다. 오른쪽 표에서 B의 줄은 0번 포트다. 그래서 0번으로 내보낸다.
3. S3도 B를 찾아 3번 포트로 내보내고, 패킷은 B에 닿는다.

세 스위치가 한 일은 똑같다. 주소를 읽고, 표에서 찾고, 그 포트로 내보낸다. 오른쪽 표는 S2가 가진 표 전체다. 목적지마다 한 줄씩 있고, 각 줄은 "이 주소로 가는 패킷은 이 포트로"라고 적혀 있다. 이 표를 포워딩 테이블(forwarding table)이라 부른다[^s1].

A가 B에게 패킷을 네 개 보내면 2, 3, 4번 패킷도 1번과 똑같이, 하지만 따로따로 처리된다. S1은 2번 패킷이 와도 "아까 B는 1번 포트였지"를 떠올리지 않는다. 다시 표를 찾는다. 패킷을 하나씩 따로 다룬다는 말이 이것이다.

우편에 빗대면 편지가 패킷, 우체국이 스위치, 편지 봉투의 주소가 헤더의 목적지 주소다. 편지를 보내기 전에 "보내도 되나요?" 하고 미리 묻지 않는 것처럼, 데이터그램도 연결을 미리 맺지 않고 바로 보낸다. 우편과 다른 점도 있다. 우체국은 같은 동네로 가는 편지를 모아 한 번에 분류하지만, 데이터그램 스위치는 패킷마다 따로 찾는다.

## 정의

<div class="callout callout-definition" markdown="1">
<div class="callout-title" markdown="span">데이터그램 방식</div>

패킷마다 목적지의 완전한 주소를 헤더에 담고, 스위치마다 그 주소로 자기 포워딩 테이블을 찾아 출력 포트를 정하는 패킷 스위칭 방식이다. 보내기 전에 연결을 맺는 단계가 없고, 각 패킷은 앞뒤 패킷과 상관없이 따로 처리된다.

기호로 쓰면, 스위치 $$s$$의 포워딩 테이블은 주소에서 포트로 가는 함수

$$T_s : \text{목적지 주소} \to \text{출력 포트 번호}$$

이고, 목적지 주소가 $$d$$인 패킷이 오면 스위치 $$s$$는 포트 $$T_s(d)$$로 내보낸다. 위 예에서 $$T_{S1}(B) = 1$$, $$T_{S2}(B) = 0$$, $$T_{S3}(B) = 3$$이다.

</div>


연결을 맺지 않는다는 성질을 비연결성(connectionless)이라 부른다. 이 말은 네트워크 계층에만 쓰는 말이 아니다. 상대가 받을 준비가 됐는지 묻지 않고 바로 메시지를 보내는 메신저 앱도 비연결성 응용이라 부른다. 네트워크 계층(3계층)의 비연결성 방식이 데이터그램이다.

<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: A → B의 포트 1, 0, 3, 그림의 S2 표, 카드 C1의 S3 표, S1 표(모든 목적지에 대해 경로 탐색으로 다시 계산) — [78_datagram_plot.py](/Hongs_Blog/studies/computer-communication/code/78_datagram_plot/)</div>

</div>


## 보장하는 것과 보장하지 않는 것

| 보장하는 것 | 보장하지 않는 것 |
|---|---|
| 연결 설정을 기다리지 않고 바로 보낸다 | 패킷이 목적지에 닿는다는 것. 보내는 쪽은 네트워크가 패킷을 전할 수 있는지, 받는 쪽이 켜져 있는지도 모른다 |
| 링크나 스위치가 고장 나도, 다른 길이 있으면 표만 고쳐 돌아간다 | 보낸 순서대로 도착한다는 것[^s3] |
| 스위치는 지금 오가는 대화에 대해 아무것도 기억하지 않는다 | 속도와 지연. 자원을 미리 잡아 둘 단계가 없다 |

고장에 강한 까닭은 스위치가 아무것도 기억하지 않기 때문이다. 패킷마다 완전한 주소를 들고 다니므로, 길이 끊긴 뒤 들어온 패킷은 바뀐 표를 따라 새 길로 간다. 우편에서 도로가 막히거나 집배원이 바뀌어도 주소만 있으면 편지가 닿는 것과 같다.

그럼 순서는 왜 뒤바뀔까? [라우팅](/Hongs_Blog/studies/computer-communication/routing/)에서 본 S1–S2–S3와 S1–S4–S3처럼 길이 둘인 네트워크를 생각한다. 1번 패킷이 S2 쪽으로 간 뒤 S1의 표가 S4 쪽으로 바뀌면, 2번 패킷은 다른 길로 간다. S4 쪽 길이 덜 붐비면 2번이 1번보다 먼저 닿는다. 순서를 되돌리는 일은 받는 쪽의 윗계층이 맡는다[^s3].

## 활용

- 인터넷의 IP가 데이터그램 방식이다. 인터넷의 라우터가 데이터그램 스위치의 대표 예다. 인터넷 주소와 라우터의 포워딩은 [인터넷과 IP 서비스 모델](/Hongs_Blog/studies/computer-communication/internet-service-model/)과 [데이터그램 포워딩](/Hongs_Blog/studies/computer-communication/datagram-forwarding/)에서 이어진다.
- 포워딩 테이블은 전 세계 주소를 다뤄야 해서 아주 커질 수 있다. 줄 수를 줄이는 방법(주소를 묶어 한 줄로 적기)은 [CIDR](/Hongs_Blog/studies/computer-communication/cidr/)에서 다룬다.
- 흔한 실수: 포워딩 테이블에 "목적지 → 다음 스위치 이름"이나 경로 전체를 적는 것. 스위치가 직접 정하는 것은 자기의 출력 포트 하나다. 경로 전체는 스위치마다의 선택이 이어져 생긴다[^s1].

## 연결

- 선수: [스위치와 확장성 있는 네트워크](/Hongs_Blog/studies/computer-communication/switch-scalable-network/), [라우팅](/Hongs_Blog/studies/computer-communication/routing/)(표를 만드는 일과 표대로 보내는 일의 구분)
- 다른 방법: 연결을 먼저 맺는 [가상 회선 스위칭](/Hongs_Blog/studies/computer-communication/virtual-circuit/), 보내는 쪽이 길을 다 적는 [소스 라우팅](/Hongs_Blog/studies/computer-communication/source-routing/)
- 비교: [가상 회선과 데이터그램 비교](/Hongs_Blog/studies/computer-communication/vc-vs-datagram/)

## 확인 문제

<details markdown="1"><summary markdown="span"><b>C1</b> 그림의 네트워크에서 S3의 포워딩 테이블을 목적지 A~H 전부에 대해 채워라.</summary>


**답:** A 0, B 3, C 0, D 0, E 0, F 0, G 1, H 2.<br>
**이유:** S3에 바로 붙은 B, G, H는 각자의 포트(3, 1, 2)로 보낸다. 나머지 다섯은 모두 S2 쪽에 있으므로 S2와 이어진 0번 포트 하나로 보낸다. 표의 줄은 목적지마다 있지만, 포트 칸에는 같은 번호가 여러 번 나올 수 있다.

</details>

<details markdown="1"><summary markdown="span"><b>C2</b> 데이터그램 네트워크에서는 중간 링크가 끊겨도 (다른 길이 있으면) 그 뒤에 보낸 패킷이 목적지에 닿는다. 무엇 덕분인가?</summary>


**답:** 패킷마다 목적지의 완전한 주소를 들고 있고, 스위치는 이전 패킷에 대해 아무것도 기억하지 않기 때문이다. 표가 새 길로 고쳐지면, 그 뒤 패킷은 주소로 표를 다시 찾아 새 길로 간다.<br>
**흔한 오답:** "스위치가 미리 여러 길을 예약해 둬서". 데이터그램은 아무것도 미리 잡아 두지 않는다.

</details>

<details markdown="1"><summary markdown="span"><b>C3</b> "같은 목적지로 가는 데이터그램은 항상 보낸 순서대로 도착한다"가 틀렸음을 보이는 상황을 하나 들라.</summary>


**답:** S1에서 S3로 가는 길이 S2를 거치는 길과 S4를 거치는 길 둘이다. 1번 패킷이 S2 쪽으로 간 직후 S1의 표가 S4 쪽으로 바뀐다. 2번 패킷은 S4 쪽으로 가고, 그쪽이 덜 붐비거나 짧으면 2번이 먼저 도착한다.<br>
**이유:** 패킷을 따로따로 처리하므로 같은 목적지라도 같은 길로 간다는 보장이 없다.

</details>

[^s1]: 표 값은 [78_datagram_plot.py](/Hongs_Blog/studies/computer-communication/code/78_datagram_plot/)가 경로 탐색으로 계산했다. 교재(Peterson & Davie, *Computer Networks: A Systems Approach*, 3.1.1절과 3.3절)는 라우팅 알고리즘이 만드는 표를 라우팅 테이블, 패킷을 보낼 때 찾는 표를 포워딩 테이블로 나눠 부른다.
[^s3]: Peterson & Davie, 3.1.1절의 데이터그램 특성(패킷이 순서 없이, 또는 아예 도착하지 않을 수 있음)을 따랐다.
{% endraw %}
