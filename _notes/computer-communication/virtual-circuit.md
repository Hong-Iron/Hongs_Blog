---
layout: "note"
title: "가상 회선 스위칭"
display_title: "가상 회선 스위칭 (Virtual Circuit Switching)"
kind: "concept"
kind_label: "모델"
num: "79"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
aliases: ["Virtual Circuit Switching", "가상 회선", "virtual circuit", "VC", "VCI", "가상 회선 번호", "virtual circuit identifier", "VC 테이블", "VC table", "연결성", "connection-oriented", "PVC", "SVC", "신호 방식", "signalling"]
description: "전화를 걸 때 번호를 누르고 상대가 받은 뒤에야 말하듯, 데이터를 보내기 전에 목적지까지 길을 한 번 정해 두고 그 길에 번호를 붙인다. 그 뒤 패킷은 긴 주소 대신 짧은 번호만 달고 가고, 스위치는 번호로 표의 칸을 바로 꺼내 내보내니 빠르다. 대신 길을 정하는 데 왕복 한 번을…"
prev_url: "/studies/computer-communication/datagram/"
prev_title: "데이터그램"
next_url: "/studies/computer-communication/vc-vs-datagram/"
next_title: "가상 회선과 데이터그램 비교"
math: true
mermaid: true
code_count: 2
code_files: [{"t": "79_virtual-circuit_impl.py", "u": "/studies/computer-communication/code/79_virtual-circuit_impl/", "r": "구현"}, {"t": "79_virtual-circuit_plot.py", "u": "/studies/computer-communication/code/79_virtual-circuit_plot/", "r": "그림 생성"}]
permalink: "/studies/computer-communication/virtual-circuit/"
---
{% raw %}
<div class="callout callout-summary" markdown="1">
<div class="callout-title callout-title--default" markdown="span">요약</div>

전화를 걸 때 번호를 누르고 상대가 받은 뒤에야 말하듯, 데이터를 보내기 전에 목적지까지 길을 한 번 정해 두고 그 길에 번호를 붙인다. 그 뒤 패킷은 긴 주소 대신 짧은 번호만 달고 가고, 스위치는 번호로 표의 칸을 바로 꺼내 내보내니 빠르다. 대신 길을 정하는 데 왕복 한 번을 기다려야 하고, 중간 스위치나 링크가 고장 나면 정해 둔 길이 통째로 쓸모없어져 처음부터 다시 정해야 한다. 길을 정해도 선을 따로 떼어 두지는 않아서, 여전히 다른 패킷과 선을 나눠 쓰는 패킷 스위칭이다.

</div>


## 예시로 보기

[데이터그램](/Hongs_Blog/studies/computer-communication/datagram/)에서는 A가 B에게 파일을 패킷 1,000개로 나눠 보내면, 길 위의 스위치마다 같은 주소 B를 1,000번 찾는다. 앞 패킷이 어디로 갔는지 이미 아는데도 매번 처음부터 찾는다. 첫 패킷 때 한 번 길을 정해 두고, 뒤따르는 패킷은 그 결과를 다시 쓰면 빨라진다. 이것이 가상 회선의 출발점이다.

순서는 셋이다. 먼저 연결을 맺는다(연결 설정). 다음에 데이터 패킷을 보낸다. 다 보내면 연결을 끊는다(연결 해제).

### 1단계: 연결 설정

A는 B의 완전한 주소를 담은 "연결 요청" 메시지를 보낸다. 이 요청만은 데이터그램처럼 주소를 보고 스위치를 하나씩 건너 B까지 간다. 요청이 지나가는 스위치마다 표에 이 연결을 위한 줄을 하나 만든다.

각 링크에서 이 연결을 가리킬 번호를 하나 정한다. 이 번호를 가상 회선 번호(VCI, Virtual Circuit Identifier)라 부른다. 링크마다 그 링크의 뒤쪽 노드가 "내게 들어오는 이 링크에서 아직 안 쓰는 번호"를 고르고, 그 번호를 답장에 실어 앞 노드에 알린다.

```mermaid
sequenceDiagram
  participant A
  participant S1
  participant S2
  participant S3
  participant B
  A->>S1: 연결 요청 (목적지 B)
  S1->>S2: 연결 요청 (목적지 B)
  S2->>S3: 연결 요청 (목적지 B)
  S3->>B: 연결 요청 (목적지 B)
  B->>S3: 수락, S3-B 링크는 4번
  S3->>S2: 수락, S2-S3 링크는 7번
  S2->>S1: 수락, S1-S2 링크는 11번
  S1->>A: 수락, A-S1 링크는 5번
  A->>S1: 데이터 (VCI 5)
  S1->>S2: 데이터 (VCI 11)
  S2->>S3: 데이터 (VCI 7)
  S3->>B: 데이터 (VCI 4)
  A->>S1: 해제
  S1->>S2: 해제
  S2->>S3: 해제
  S3->>B: 해제
```

요청은 왼쪽에서 오른쪽으로 가고, 수락은 B에서 A로 돌아온다. 수락이 지나갈 때마다 앞 노드는 뒤 노드가 고른 번호를 받아 자기 표의 "나갈 VCI" 칸을 채운다. A에게 수락이 닿으면 연결이 열린다. 데이터를 보내기 전에 이 왕복 한 번(RTT)을 기다려야 한다.

### 2단계: 데이터 보내기

연결이 열리면 데이터 패킷에는 주소 대신 VCI만 적는다.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/79_virtual-circuit_fig1.svg" alt="그림" width="585" height="332" loading="lazy">

주황 점선을 왼쪽 위에서 오른쪽 아래로 따라간다. A가 보낸 패킷은 헤더에 5를 달고 S1의 2번 포트로 들어온다. 오른쪽 맨 위의 S1 표에서 "들어온 포트 2, VCI 5" 줄을 꺼내면 "나갈 포트 1, 나갈 VCI 11"이다. S1은 헤더의 5를 11로 바꿔 적고 1번 포트로 내보낸다.

S2는 "들어온 포트 3, VCI 11" 줄에서 "0번 포트, 7"을 꺼내 7로 바꿔 내보낸다. S3는 "0번, 7"에서 "3번, 4"를 꺼내 4로 바꿔 B에게 보낸다. 같은 연결인데 링크마다 번호가 5 → 11 → 7 → 4로 바뀐다.

| 링크 | 헤더의 VCI | 이 패킷을 받은 노드가 쓰는 표의 줄 |
|---|---|---|
| A → S1 | 5 | S1: (들어온 포트 2, VCI 5) → (나갈 포트 1, VCI 11) |
| S1 → S2 | 11 | S2: (3, 11) → (0, 7) |
| S2 → S3 | 7 | S3: (0, 7) → (3, 4) |
| S3 → B | 4 | B에 도착 |

<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 연결 설정으로 표 세 줄이 생기고 패킷이 5, 11, 7, 4를 달고 B에 닿음, 카드 C2의 C → B 회선, 같은 링크에서 이미 쓰는 번호를 거절함, 해제 뒤 패킷이 버려짐, 해제 없이 남은 줄과 시간이 지나면 사라지는 줄 — [79_virtual-circuit_impl.py](/Hongs_Blog/studies/computer-communication/code/79_virtual-circuit_impl/). 그림의 값 — [79_virtual-circuit_plot.py](/Hongs_Blog/studies/computer-communication/code/79_virtual-circuit_plot/)</div>

</div>


### 3단계: 연결 해제

A가 "해제" 메시지를 보내면 스위치마다 그 연결의 줄을 지우고 다음 스위치로 해제를 넘긴다. 줄을 지우면 그 링크에서 쓰던 번호도 다시 쓸 수 있게 된다.

## 왜 빠르고, 왜 번호가 바뀌는가

데이터그램 스위치는 패킷마다 "B가 어느 줄에 있나"를 표 전체에서 찾는다. 가상 회선 스위치는 VCI를 표의 칸 번호로 쓴다. 들어온 포트마다 VCI를 칸 번호로 하는 배열을 하나 두면, 패킷의 VCI가 5일 때 5번 칸을 바로 꺼내면 된다. 찾는 일이 없어 하드웨어로도 쉽게 만든다[^s2].

그럼 처음 정한 5를 끝까지 쓰면 더 간단하지 않을까? A와 S1은 5를 골랐지만, S2와 S3에서는 5가 이미 다른 연결의 번호일 수 있다. 경로 위 모든 스위치가 비어 있는 번호를 하나 찾아 합의하려면 메시지를 여러 번 주고받아야 한다. 그래서 링크마다 그 링크에서만 겹치지 않는 번호를 따로 정하고, 스위치가 내보낼 때 번호를 바꿔 적는다. 번호를 맞추는 일이 링크 하나 안의 일로 줄어든다.

VCI는 링크 하나 안에서만 뜻이 있다. 그래서 같은 스위치에 VCI 5가 두 줄 있을 수 있다. 하나는 2번 포트(A 쪽)로 들어온 5, 다른 하나는 3번 포트(C 쪽)로 들어온 5다. 스위치가 두 패킷을 구별하려면 표의 열쇠가 VCI 하나가 아니라 (들어온 포트, VCI)여야 한다. 들어온 포트 칸을 빼고 세 칸(VCI, 나갈 포트, 다음 VCI)으로만 그리는 표는 한 스위치 안에서 VCI가 겹치지 않을 때만 맞다[^s2].

### 표를 채우는 두 가지 방법

위처럼 연결 요청 메시지로 표를 채우는 방법을 신호 방식(signalling)이라 부르고, 이렇게 만든 회선을 SVC(switched virtual circuit)라 부른다. 다른 방법은 네트워크 관리자가 각 스위치의 표를 손으로 미리 채워 두는 것이다. 이것을 영구 가상 회선(PVC, permanent virtual circuit)이라 부른다. PVC는 설정 왕복이 없지만, 관리자가 지울 때까지 남아 있어서 자주 바뀌는 연결에는 맞지 않는다[^s3].

## 정의

<div class="callout callout-definition" markdown="1">
<div class="callout-title" markdown="span">가상 회선 스위칭</div>

데이터를 보내기 전에 연결 설정으로 목적지까지의 경로를 정하고, 경로 위 스위치마다 그 연결의 줄을 표에 만든 뒤, 데이터 패킷은 링크마다 정해진 짧은 번호(VCI)만 달고 그 경로를 따라가는 패킷 스위칭 방식이다. 다 쓰면 연결을 해제해 줄을 지운다.

기호로 쓰면, 스위치 $$s$$의 VC 테이블은

$$V_s : (\text{들어온 포트 } p,\ \text{들어온 VCI } v) \mapsto (\text{나갈 포트 } p',\ \text{나갈 VCI } v')$$

이다. 헤더에 $$v$$를 단 패킷이 포트 $$p$$로 들어오면, 스위치는 헤더의 $$v$$를 $$v'$$로 바꿔 적고 포트 $$p'$$로 내보낸다.

</div>


연결 하나가 지나는 링크를 차례로 $$\ell_0, \ell_1, \dots, \ell_k$$($$\ell$$은 "엘"로 읽는다)라 하고, 링크 $$\ell_i$$에서 쓰는 VCI를 $$v_i$$라 하자. 연결이 제대로 열려 있으면 두 가지가 늘 맞다[^s2].

1. 경로 위 $$i$$번째 스위치의 줄은 $$(\ell_{i-1}\text{의 포트}, v_{i-1}) \mapsto (\ell_i\text{의 포트}, v_i)$$다. 앞 스위치가 적어 보낸 번호가 곧 뒤 스위치가 찾는 번호다.
2. 같은 링크, 같은 방향에서 열려 있는 두 연결은 VCI가 다르다. 다른 링크끼리는 같은 번호를 써도 된다.

위 예에서 $$v_0, v_1, v_2, v_3 = 5, 11, 7, 4$$다. S2의 줄 $$(3, 11) \mapsto (0, 7)$$의 11은 S1이 적어 보낸 $$v_1$$이고, 7은 S3가 찾을 $$v_2$$다.

## 보장하는 것과 보장하지 않는 것

| 보장하는 것 | 보장하지 않는 것 |
|---|---|
| 한 연결의 패킷은 모두 같은 경로를 따라간다 | 대역폭과 지연. 선은 다른 연결과 나눠 쓴다 |
| 같은 경로를 가므로 보낸 순서대로 도착한다[^s4] | 고장 뒤의 전달. 경로 위 링크·스위치가 고장 나면 그 연결은 끊긴다 |
| 데이터 패킷의 헤더가 짧고, 스위치는 찾지 않고 바로 꺼낸다 | 첫 데이터를 바로 보내는 것. 설정 왕복을 기다린다 |
| 설정할 때 받는 쪽이 살아 있고 경로가 있는지 확인된다[^s4] | 버퍼 넘침이 없다는 것. 자원을 예약하지 않으면 혼잡하면 버려진다[^s4] |

연결 설정 때 스위치마다 버퍼나 대역폭을 미리 잡아 둘 수도 있다(자원 예약). 데이터그램에는 이런 단계가 없어서 이 여지가 없다. 다만 예약하지 않은 가상 회선은 패킷 스위칭이라 성능을 약속하지 못한다. 예약은 약속이 아니라 성능을 높일 기회일 뿐이다.

## 실패 시나리오

```mermaid
graph LR
  N[줄 없음] -->|연결 요청 통과| U[사용 중]
  U -->|해제 메시지| N
  U -->|경로 위 고장| D[끊긴 줄]
  U -->|해제 없이 종료| G[쓰레기 줄]
  D -->|타임아웃 또는 관리| N
  G -->|타임아웃 또는 관리| N
```

스위치 표의 한 줄이 겪는 일이다. 정상이면 연결 요청으로 생기고 해제 메시지로 지워진다. 나머지 두 길이 문제다[^s5].

- **경로 위 고장.** S2–S3 링크가 끊기면 S1과 S2의 줄은 그대로 남아 있지만, 그 줄을 따라간 패킷은 B에 닿지 못한다. 데이터그램과 달리 패킷에 주소가 없어서 다른 길로 돌아갈 수도 없다. A는 이 연결을 버리고 연결 설정부터 다시 해야 한다.
- **해제 없이 끝남.** 사용자가 응답이 느리다고 앱을 강제로 끄면, 해제 메시지가 나가지 않는다. 그 연결의 줄은 스위치마다 남아 쓰레기가 되고, 그 링크의 번호도 묶여 있다.
- **처리.** 줄에 유효 기간을 달아 두면 된다. 패킷이나 갱신 메시지가 일정 시간 오지 않으면 줄이 저절로 사라진다. 이렇게 유효 기간이 있는 상태를 소프트 상태(soft state)라 부른다. 자세한 비교는 [가상 회선과 데이터그램 비교](/Hongs_Blog/studies/computer-communication/vc-vs-datagram/)에 있다[^s5].

인터넷처럼 스위치가 수백만 대이고 링크가 수억 개인 곳에서는 지금 이 순간에도 어딘가가 고장 나 있다. 고장이 드문 일이 아니라 늘 있는 일이어서, 고장에 약하다는 점이 가상 회선의 가장 큰 약점이다.

## 스스로 설명해 보기

1. "S2는 VCI 11로 들어온 패킷을 0번 포트로 보낸다"
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   연결 설정 때 S2가 S1–S2 링크의 번호로 11을 골라 S1에 알렸고, S3가 고른 7을 받아 줄 (3, 11) → (0, 7)을 만들었다. 데이터 패킷이 오면 이 줄을 꺼낸다.
   </details>
2. "S1은 헤더의 5를 11로 바꿔 적는다"
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   VCI는 링크 하나에서만 뜻이 있다. S2는 S1–S2 링크의 번호인 11로 줄을 찾으므로, S1이 그 링크의 번호로 바꿔 보내야 한다.
   </details>
3. "표의 열쇠에 들어온 포트가 있어야 한다"
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   번호는 링크마다 따로 정하므로, 서로 다른 입력 링크에서 같은 번호가 올 수 있다. 포트까지 봐야 두 연결을 구별한다.
   </details>

- 이 방식의 핵심 아이디어는?
  <details class="inline-fold" markdown="1"><summary markdown="span">답</summary>
  연결 설정에 한 번 시간을 들여 길과 표를 만들어 두고(먼저 투자), 뒤따르는 많은 패킷이 그 결과를 다시 써서 헤더와 처리 시간을 아낀다.
  </details>
- 같은 아이디어를 쓰는 다른 상황은?
  <details class="inline-fold" markdown="1"><summary markdown="span">답</summary>
  운영체제가 파일을 처음 열 때 경로를 해석해 파일 번호(파일 디스크립터)를 주고, 그 뒤 읽기·쓰기는 번호만으로 하는 것. 번호는 프로세스마다 따로 정해져서, 다른 프로세스에서 같은 번호가 다른 파일을 가리키는 점도 VCI와 같다.
  </details>

## 예제

**예제 1 · 번호가 겹칠 때.** A → B 회선(링크마다 5, 11, 7, 4)이 열려 있다. 이제 E가 H에게 회선을 연다. 경로는 E → S2 → S3 → H다[^s6].

1. *경로와 포트 찾기:* E는 S2의 2번 포트에 붙어 있다. S2는 0번 포트로 S3에 보내고, S3는 2번 포트로 H에 보낸다.
2. *E–S2 링크:* 뒤 노드 S2가 3을 고른다. 이 링크에는 다른 연결이 없어서 아무 번호나 된다.
3. *S2–S3 링크:* 뒤 노드 S3가 7을 고르려 한다. 그런데 이 링크에서 A → B 회선이 이미 7을 쓰고 있다. 7을 다시 쓰면 S3가 두 연결을 구별하지 못하므로 고를 수 없다. 8을 고른다.
4. *S3–H 링크:* H가 2를 고른다.
5. *표에 생기는 줄:* S2에 (2, 3) → (0, 8), S3에 (0, 8) → (2, 2).

E–S2 링크에서 3을 고르든 7을 고르든 A → B 회선과는 상관없다. 다른 링크이기 때문이다.

**경계 사례.** 경로에 스위치가 하나뿐이면 표의 줄도 하나이고, 번호는 두 번(호스트–스위치, 스위치–호스트) 정한다. PVC는 설정 왕복이 0이지만, 관리자가 미리 모든 스위치의 줄을 맞게 채워 둬야 한다[^s3].

**가정을 빼면.** "경로 위 장치가 고장 나지 않는다"를 빼면 위 실패 시나리오가 생긴다. "연결은 늘 해제 메시지로 끝난다"를 빼면 쓰레기 줄이 쌓인다. 두 가정은 큰 네트워크에서 자주 깨진다.

## 활용

- 실제 예는 ATM 스위치(셀 스위치)다. 한때 통신망에서 비중이 컸지만 인터넷이 데이터그램을 택하면서 지금은 다른 용도로 조금 쓰인다([ATM](/Hongs_Blog/studies/computer-communication/atm/)).
- 흔한 실수: 경로 전체에서 VCI가 하나라고 생각해 모든 링크에 같은 번호를 적는 것. 표의 열쇠에서 들어온 포트를 빼먹는 것. 설정 단계의 패킷에도 VCI만 있다고 생각하는 것(연결 요청에는 완전한 주소가 들어 있다)[^s2].
- 구현: [79_virtual-circuit_impl.py](/Hongs_Blog/studies/computer-communication/code/79_virtual-circuit_impl/)가 연결 설정, 번호 바꿔 적기, 해제, 유효 기간이 있는 줄을 흉내 낸다.

## 연결

- 선수: [스위치와 확장성 있는 네트워크](/Hongs_Blog/studies/computer-communication/switch-scalable-network/), [데이터그램](/Hongs_Blog/studies/computer-communication/datagram/)(연결 요청은 주소로 간다)
- 이름이 비슷한 [회선 스위칭](/Hongs_Blog/studies/computer-communication/circuit-switching/)과 다르다. 회선 스위칭은 선의 용량을 떼어 고정으로 준다. 가상 회선은 길만 정하고 선은 나눠 쓴다([회선 스위칭과 패킷 스위칭 비교](/Hongs_Blog/studies/computer-communication/contrast--circuit-switching--packet-switching/)).
- 비교: [가상 회선과 데이터그램 비교](/Hongs_Blog/studies/computer-communication/vc-vs-datagram/)

## 자주 하는 오해

<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"가상 회선은 회선 스위칭처럼 대역폭을 떼어 둔다"</div>

틀렸다. 이름에 '회선'이 있고 연결 설정도 있어서 회선 스위칭과 같아 보인다. 실제로 가상 회선이 미리 정하는 것은 길과 표의 줄뿐이다. 패킷은 여전히 다른 연결의 패킷과 섞여 같은 선을 나눠 쓴다. 그래서 '가상'이 붙는다. 설정 때 자원을 예약할 수는 있지만 필수가 아니고, 예약하지 않으면 혼잡할 때 지연되거나 버려진다. 가상 회선과 데이터그램은 둘 다 패킷 스위칭 안의 두 갈래다.

</div>


<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"VCI는 연결마다 하나의 번호다"</div>

틀렸다. 연결 하나가 링크마다 다른 번호를 가진다. 위 예에서 A → B 회선은 5, 11, 7, 4 네 개의 번호를 쓴다. 번호를 경로 전체에서 하나로 맞추려면 모든 스위치가 합의해야 해서 오히려 복잡하다. 그래서 스위치가 내보낼 때마다 다음 링크의 번호로 바꿔 적는다.

</div>


## 확인 문제

<details markdown="1"><summary markdown="span"><b>C1</b> 가상 회선 방식의 세 단계를 쓰고, 연결 요청 패킷과 데이터 패킷의 헤더에 각각 무엇이 들어가는지 쓰라.</summary>


**답:** 연결 설정 → 데이터 전송 → 연결 해제. 연결 요청에는 목적지의 완전한 주소가, 데이터 패킷에는 그 링크의 VCI만 들어간다.<br>
**흔한 오답:** 해제를 빼는 것. 해제를 안 하면 스위치 표에 줄이 쓰레기로 남는다.

</details>

<details markdown="1"><summary markdown="span"><b>C2</b> 그림의 네트워크에서 A → B 회선이 열려 있다. 이제 C가 B에게 회선을 연다(경로 C → S1 → S2 → S3 → B). 링크마다 뒤 노드가 고른 번호는 S1이 5, S2가 12, S3가 9, B가 6이다. S1, S2, S3에 새로 생기는 줄과, 데이터 패킷이 각 링크에서 다는 VCI를 쓰라.</summary>


**답:** S1: (3, 5) → (1, 12). S2: (3, 12) → (0, 9). S3: (0, 9) → (3, 6). 패킷의 VCI는 C → S1에서 5, S1 → S2에서 12, S2 → S3에서 9, S3 → B에서 6.<br>
**이유:** C는 S1의 3번 포트에 붙어 있다. S1의 표에는 이제 VCI 5가 두 줄((2, 5)와 (3, 5)) 있지만, 들어온 포트가 달라 구별된다.<br>
**흔한 오답:** S1–S2 링크에서 11을 다시 쓰는 것. 그 링크의 11은 A → B가 쓰고 있다.

</details>

<details markdown="1"><summary markdown="span"><b>C3</b> 표의 열쇠를 VCI 하나로만 두면 C2의 상황에서 무엇이 곤란한가? 그래도 VCI를 링크마다 따로 정하는 이유는?</summary>


**답:** S1에 A 쪽에서 온 5와 C 쪽에서 온 5가 모두 있어서, 열쇠가 5뿐이면 두 줄이 한 칸에 겹친다. S1은 패킷을 S2로 보낼 때 11을 달지 12를 달지 정하지 못한다. 그래도 링크마다 따로 정하는 까닭은, 경로 전체에서 한 번호로 맞추려면 모든 스위치가 비어 있는 번호에 합의해야 해서 설정이 훨씬 복잡해지기 때문이다. 들어온 포트를 열쇠에 넣으면 링크 단위 번호로 충분하다.

</details>

<details markdown="1"><summary markdown="span"><b>C4</b> A → B 가상 회선을 쓰는 도중 S2–S3 링크가 끊겼고, 마침 S2에서 S3로 가는 다른 길이 하나 더 있다. 데이터그램이었다면 어떻게 되었을지와 비교해, 가상 회선에서 그 뒤 패킷이 어떻게 되는지 쓰라.</summary>


**답:** 가상 회선에서는 S2의 줄 (3, 11) → (0, 7)이 끊긴 링크를 가리키고, 패킷에는 주소 없이 VCI만 있으므로 다른 길로 돌아갈 수 없다. 패킷은 B에 닿지 못하고, A는 연결 설정부터 다시 해야 한다. 데이터그램이었다면 패킷마다 주소 B가 있으므로 표가 새 길로 고쳐지는 대로 돌아가서 닿는다.<br>
**이유:** 가상 회선은 설정 때 만든 상태(표의 줄)에 기대고, 데이터그램은 아무 상태에도 기대지 않는다.

</details>

[^s2]: Peterson & Davie 3.1.2절의 VC 표는 들어온 인터페이스, 들어온 VCI, 나갈 인터페이스, 나갈 VCI의 네 칸이다. 같은 스위치에 VCI 5가 두 줄 생기는 경우는 [79_virtual-circuit_impl.py](/Hongs_Blog/studies/computer-communication/code/79_virtual-circuit_impl/)로 확인했다.
[^s3]: Peterson & Davie 3.1.2절의 내용이다.
[^s4]: Peterson & Davie 3.1.2절의 가상 회선 특성 정리를 따랐다.
[^s5]: 유효 기간이 지나면 줄이 사라지는 동작은 [79_virtual-circuit_impl.py](/Hongs_Blog/studies/computer-communication/code/79_virtual-circuit_impl/)로 확인했다.
[^s6]: 예제 1과 C2의 표와 번호는 [79_virtual-circuit_impl.py](/Hongs_Blog/studies/computer-communication/code/79_virtual-circuit_impl/)로 확인했다.
{% endraw %}
