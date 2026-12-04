---
layout: "note"
title: "프로토콜 계층의 실체"
display_title: "프로토콜 계층의 실체"
kind: "concept"
kind_label: "모델"
num: "63"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
aliases: ["Protocol Layer Entities", "프로토콜 계층/개체/인터페이스의 실체", "서비스 인터페이스의 실체", "동료 인터페이스의 실체", "Service Interface", "Peer-to-Peer Interface", "High-level Object", "Protocol Object"]
description: "계층 그림의 상자와 선은 실제 코드에서 손에 잡히는 것이 된다. 같은 컴퓨터의 위아래 층이 서로 일을 시키는 창구는 함수의 이름과 인자이고, 다른 컴퓨터의 같은 층과 맞춘 약속은 헤더의 형식이다. 슬라이딩 윈도우 프로토콜에서 아래 층은 네트워크 카드이고, 위 층은 아직 배우지 않은…"
prev_url: "/studies/computer-communication/sliding-window-implementation/"
prev_title: "슬라이딩 윈도우 구현"
next_url: "/studies/computer-communication/ethernet-physical/"
next_title: "이더넷 물리 구성"
math: false
mermaid: true
code_count: 0
permalink: "/studies/computer-communication/protocol-layer-entities/"
---
{% raw %}
<div class="callout callout-summary" markdown="1">
<div class="callout-title callout-title--default" markdown="span">요약</div>

계층 그림의 상자와 선은 실제 코드에서 손에 잡히는 것이 된다. 같은 컴퓨터의 위아래 층이 서로 일을 시키는 창구는 함수의 이름과 인자이고, 다른 컴퓨터의 같은 층과 맞춘 약속은 헤더의 형식이다. 슬라이딩 윈도우 프로토콜에서 아래 층은 네트워크 카드이고, 위 층은 아직 배우지 않은 어떤 프로토콜이다. 창구 함수는 그 함수를 받아 주는 쪽이 정해 두고, 부르는 쪽은 그 약속대로 부르기만 한다.

</div>


## 예시로 보기

[프로토콜](/Hongs_Blog/studies/computer-communication/protocol/)에서 배운 계층 그림은 두 호스트에 프로토콜 상자를 하나씩 두고, 위아래 선을 서비스 인터페이스, 가로선을 동료 인터페이스라고 불렀다. 그림만 보면 "그래서 인터페이스가 실제로 뭔데?"가 남는다. [슬라이딩 윈도우 구현](/Hongs_Blog/studies/computer-communication/sliding-window-implementation/)을 처음부터 끝까지 본 지금은 각 상자와 선을 코드의 무엇으로 바꿔 말할 수 있다.

```mermaid
flowchart TB
  subgraph H1["호스트 1"]
    direction TB
    U1["위 층: 어떤 상위 프로토콜"] -->|"sendSWP(state, frame)"| S1["SWP"]
    S1 -->|"send(LINK, frame)"| L1["아래 층: NIC와 드라이버"]
  end
  subgraph H2["호스트 2"]
    direction TB
    L2["아래 층: NIC와 드라이버"] -->|"deliverSWP(state, frame)"| S2["SWP"]
    S2 -->|"deliver(HLP, msg)"| U2["위 층: 어떤 상위 프로토콜"]
  end
  S1 <-.->|"헤더 형식: SeqNum, AckNum, Flags"| S2
  L1 ==>|"실제 신호"| L2
```

그림에서 호스트 1의 위 층이 데이터를 보내고, 호스트 2의 위 층이 받는다. 세로 화살표에 적힌 것이 서비스 인터페이스의 실체인 함수 호출이고, 두 SWP 사이의 점선이 동료 인터페이스의 실체인 헤더 형식이다. 실제로 선을 타고 건너가는 것은 맨 아래 굵은 화살표 하나뿐이다. SWP끼리는 헤더를 통해서만 말한다[^s1].

| 그림의 요소 | SWP에서의 실체 |
|---|---|
| 아래 층(Low-level) | 프레임 하나하나를 보내고 받는 NIC(네트워크 어댑터)와 그 드라이버. CRC도 여기서 처리한다 |
| 위 층(High-level) | SWP에게 "보내 줘"라고 시키는 상위 프로토콜. 아직 배우지 않았으므로 "있다"고만 둔다 |
| 서비스 인터페이스 | 위 층이 SWP를 부르는 `sendSWP(SwpState *state, Msg *frame)`, 아래 층이 SWP를 부르는 `deliverSWP(SwpState *state, Msg *frame)`. SWP가 위·아래 층을 부르는 `send(LINK, …)`, `deliver(HLP, …)` |
| 동료 인터페이스 | SWP 헤더의 형식: 순서 번호, ACK 번호, 플래그 세 칸(`SwpHdr` 구조체) |

## 정의

**서비스 인터페이스의 실체**는 한 계층이 자기를 부를 사람에게 정해 둔 진입점이다. 진입점은 함수 이름과 인자의 형식이고, API와 같은 개념이다. 보낼 데이터는 인자로 들어온다. `sendSWP`의 `frame`이 위 층이 넘긴 데이터다.

진입점은 불리는 쪽이 정의한다. 그래서 같은 SWP 코드 안에서도 창구마다 주인이 다르다.

| 창구 | 누가 부르나 | 누가 정하나 |
|---|---|---|
| `sendSWP` | 위 층 | SWP |
| `deliverSWP` | 아래 층 | SWP |
| `send(LINK, …)` | SWP | 아래 층 |
| `deliver(HLP, …)` | SWP | 위 층 |

SWP를 짜는 사람은 위로 올려 줄 때 위 층이 정한 `deliver`를, 아래로 내려보낼 때 아래 층이 정한 `send`를 약속대로 부르기만 하면 된다.

**동료 인터페이스의 실체**는 상대 호스트의 같은 계층과 맞춘 약속의 문법, 곧 헤더의 형식이다. SWP에서는 `SeqNum`, `AckNum`, `Flags` 세 칸을 이 순서로 놓은 구조체다. 보내는 쪽이 이 순서로 써넣고 받는 쪽이 같은 순서로 읽어야 대화가 된다.

모든 프로토콜 코드는 두 종류의 일을 한다. 하나는 어느 계층이든 하는 일로, 내려보낼 때 헤더를 붙이고 올려보낼 때 헤더를 떼어 읽는 것이다([캡슐화](/Hongs_Blog/studies/computer-communication/encapsulation/)). 다른 하나는 그 계층만의 일이다. SWP라면 순서 번호를 붙이고, 사본을 두고, 타이머를 걸고, ACK를 보내는 오류 복구다.

<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 위 표의 네 창구와 헤더 세 칸이 실제로 이 역할을 하는지, 두 호스트를 한 프로그램에서 돌려 확인했다. 위 층은 `sendSWP`만 부르고, 아래 층은 `deliverSWP`만 부르며, 두 SWP는 헤더 3바이트로만 정보를 주고받는다 — [62_sliding-window-implementation_impl.c](/Hongs_Blog/studies/computer-communication/code/62_sliding-window-implementation_impl/)</div>

</div>


## 연결

- 선수: [프로토콜](/Hongs_Blog/studies/computer-communication/protocol/)(서비스 인터페이스와 동료 인터페이스의 정의), [슬라이딩 윈도우 구현](/Hongs_Blog/studies/computer-communication/sliding-window-implementation/)(여기서 가리키는 함수와 헤더)
- 관련: [계층화](/Hongs_Blog/studies/computer-communication/layering/), [캡슐화](/Hongs_Blog/studies/computer-communication/encapsulation/), [데이터 링크 계층](/Hongs_Blog/studies/computer-communication/data-link-layer/)(SWP가 속한 층)
- 다른 과목: 서비스 인터페이스는 소프트웨어 공학의 API, 운영체제의 시스템 호출과 같은 생각이다. 쓰는 쪽은 이름과 인자만 알고 안쪽 구현은 모른다.

## 자주 하는 오해

<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"동료 인터페이스는 두 SWP 사이에 놓인 실제 연결이다"</div>

틀렸다. 그림에서 두 SWP 상자를 가로선이 잇고 있어서 그렇게 보인다. 하지만 SWP끼리 직접 오가는 선은 없다. 호스트 1의 SWP는 헤더를 붙인 프레임을 자기 아래 층에 넘길 뿐이고, 실제로 건너가는 것은 아래 층의 신호다. 가로선이 뜻하는 것은 "양쪽이 같은 헤더 형식으로 써넣고 읽는다"는 약속이다. 그래서 동료 인터페이스의 실체는 헤더 형식이다.

</div>


## 확인 문제

<details markdown="1"><summary markdown="span"><b>C1</b> 슬라이딩 윈도우 프로토콜을 기준으로 위 층, 아래 층, 서비스 인터페이스, 동료 인터페이스의 실체를 각각 쓰라.</summary>


**답:** 아래 층은 NIC(와 드라이버), 위 층은 SWP를 부르는 상위 프로토콜(아직 정해지지 않음), 서비스 인터페이스는 `sendSWP(state, frame)`·`deliverSWP(state, frame)` 같은 함수 이름과 인자, 동료 인터페이스는 SWP 헤더의 형식(순서 번호, ACK 번호, 플래그).<br>
**흔한 오답:** 동료 인터페이스를 "링크"나 "케이블"이라고 쓰는 것. 링크는 아래 층의 일이다.

</details>

<details markdown="1"><summary markdown="span"><b>C2</b> `sendSWP`와 `send(LINK, frame)`은 둘 다 "보내기"다. 각각 누가 부르고 누가 정의하나? SWP를 새로 짜는 사람이 두 함수 중 직접 만들어야 하는 것은?</summary>


**답:** `sendSWP`는 위 층이 부르고 SWP가 정의한다. `send(LINK, frame)`은 SWP가 부르고 아래 층이 정의한다. SWP를 짜는 사람이 만드는 것은 `sendSWP`이고, `send`는 아래 층의 약속대로 부르기만 한다.<br>
**이유:** 진입점은 불리는 쪽이 정해 둔다.

</details>

<details markdown="1"><summary markdown="span"><b>C3</b> SWP 헤더에 2바이트짜리 칸을 하나 더 넣기로 했다. 호스트 1의 SWP만 고치면 안 되는 이유는? 같은 호스트의 위 층 코드는 고쳐야 하나?</summary>


**답:** 헤더 형식이 동료 인터페이스, 곧 상대 SWP와 맞춘 약속이라 호스트 2의 SWP도 같은 형식으로 읽도록 고쳐야 한다. 한쪽만 고치면 상대가 칸을 잘못 읽는다. 위 층은 `sendSWP`의 이름과 인자(서비스 인터페이스)가 그대로라면 고치지 않아도 된다.

</details>

[^s1]: 위·아래 층이 정의하는 `send(LINK, …)`, `deliver(HLP, …)`를 표에 넣은 것과 "실제로 건너가는 것은 아래 층의 신호뿐"이라는 설명은 계층화의 원리로 보탰다.
{% endraw %}
