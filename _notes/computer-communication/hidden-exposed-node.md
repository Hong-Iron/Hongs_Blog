---
layout: "note"
title: "숨은 노드와 노출 노드"
display_title: "숨은 노드와 노출 노드 (Hidden Node, Exposed Node)"
kind: "concept"
kind_label: "모델"
num: "72"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
aliases: ["Hidden Node", "Exposed Node", "Hidden Terminal", "Exposed Terminal", "숨은 터미널", "노출 터미널", "히든 노드", "익스포즈드 노드", "무선 충돌 감지 불가"]
description: "무선 신호는 멀어지거나 벽에 막히면 금방 약해진다. 그래서 같은 공유기 근처에 있어도 서로의 신호가 안 들리는 기기가 생긴다. 두 기기가 서로 못 듣는 채로 같은 상대에게 동시에 보내면 받는 쪽에서 신호가 섞이는데, 보내는 둘은 그 사실을 끝까지 모른다(숨은 노드). 반대로 남의 …"
prev_url: "/studies/computer-communication/cdma/"
prev_title: "CDMA"
next_url: "/studies/computer-communication/csma-ca/"
next_title: "CSMA/CA와 RTS/CTS"
math: true
mermaid: false
code_count: 1
code_files: [{"t": "72_hidden-exposed-node_plot.py", "u": "/studies/computer-communication/code/72_hidden-exposed-node_plot/", "r": "그림 생성"}]
permalink: "/studies/computer-communication/hidden-exposed-node/"
---
{% raw %}
<div class="callout callout-summary" markdown="1">
<div class="callout-title callout-title--default" markdown="span">요약</div>

무선 신호는 멀어지거나 벽에 막히면 금방 약해진다. 그래서 같은 공유기 근처에 있어도 서로의 신호가 안 들리는 기기가 생긴다. 두 기기가 서로 못 듣는 채로 같은 상대에게 동시에 보내면 받는 쪽에서 신호가 섞이는데, 보내는 둘은 그 사실을 끝까지 모른다(숨은 노드). 반대로 남의 신호가 들린다는 이유만으로, 실제로는 아무도 방해하지 않을 전송을 미루는 일도 생긴다(노출 노드). 앞의 문제 때문에 무선에서는 "보내면서 들어 보고 겹치면 멈추는" 유선 이더넷의 방법을 쓸 수 없다.

</div>


## 예시로 보기

유선 이더넷은 두 가지로 공유 선을 나눠 쓴다. 보내기 전에 선이 비었는지 들어 본다(캐리어 감지, CS). 보내는 동안에도 계속 들어서 남의 신호와 겹치면 바로 멈춘다(충돌 감지, CD). 무선 LAN도 공중에 보이지 않는 공유 선이 있다고 생각하면 처지는 같다. 그래서 이더넷의 방법을 그대로 가져오고 싶어진다.

들어 보기(CS)는 무선에서도 그대로 쓴다. 문제는 충돌 감지다. 유선에서는 한 기기가 보낸 신호가 선을 타고 모든 기기에 간다. 그래서 A와 B가 동시에 보내면 A도 B도 겹친 것을 듣는다. 무선에서는 이 전제가 깨진다. 신호 세기는 거리가 멀어질수록 급격히 줄고, 사이에 벽이 있으면 아예 닿지 않을 수도 있다. 사람이 움직이거나 문이 닫히면 들리던 신호가 갑자기 안 들리기도 한다.

네 기기 A, B, C, D가 50 m 간격으로 한 줄에 서 있다고 하자. 각 기기의 신호는 약 68 m 안에서만 들린다. 그러면 이웃끼리만 서로 들린다.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/72_hidden-exposed-node_fig1.svg" alt="그림" width="471" height="433" loading="lazy">

위 칸 (a)가 숨은 노드다. 파란 원은 A의 신호가 닿는 범위이고, 초록 원은 C의 신호가 닿는 범위다. B는 두 원이 겹치는 곳에 있어서 A의 신호와 C의 신호를 모두 받는다. 그런데 파란 원 안에 C가 없고, 초록 원 안에 A가 없다. A가 B에게 보내는 중에 C가 들어 보면 A의 신호가 안 들려 선이 비었다고 판단한다. C도 B에게 보내기 시작하고, B에서 두 신호가 섞인다(별표). A와 C는 보내는 내내 서로의 신호를 못 듣는다. 그래서 둘 다 충돌을 모른 채 프레임을 끝까지 보낸다.

아래 칸 (b)가 노출 노드다. 이번에는 B가 A에게, C가 D에게 보내려 한다. A에는 C의 신호가 닿지 않고, D에는 B의 신호가 닿지 않는다. 그러니 둘이 동시에 보내도 받는 A와 D는 각자 한 신호만 받는다. 동시에 보내도 아무 문제가 없다. 그런데 B가 먼저 보내기 시작하면, C는 들어 볼 때 B의 신호를 듣는다. C는 선이 바쁘다고 판단해 기다린다. B의 신호는 C의 전송과 아무 상관이 없는데, 그 신호에 C가 드러나 있어서(노출되어) 보낼 기회를 놓친다.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/72_hidden-exposed-node_fig2.svg" alt="그림" width="624" height="340" loading="lazy">

같은 상황을 신호 세기로 보면 이렇다. 가로축은 위치, 세로축은 받는 세기다(1 m 거리에서 받는 세기를 0 dB로 두었다. dB는 10배마다 10씩 줄어드는 눈금이다). 파란 선은 A가 보낸 신호, 초록 선은 C가 보낸 신호이고, 둘 다 자기 자리에서 멀어질수록 급히 떨어진다. 가운데 B에서는 두 선이 모두 -51 dB로 주황 점선(들리는 기준, -55 dB)보다 위에 있다. B는 둘을 다 받아서 섞인다. 왼쪽 끝 A에서 초록 선은 -60 dB로 기준 아래다. A는 C의 신호를 듣지 못한다[^s1].

이 그림은 보내는 기기가 남의 신호를 알아채기 어려운 이유도 보여 준다. A 바로 곁에서 A 자신의 신호는 0 dB이고, C의 신호는 -60 dB다. 60 dB 차이는 세기로 100만 배다. 귀에 대고 소리치는 사람 옆에서 멀리 있는 사람의 속삭임을 듣는 것과 같다. 그래서 무선 기기가 보내면서 남의 신호를 들으려면 회로가 복잡하고 비싸다. 회로를 만들어도 숨은 노드의 충돌은 원래 보낸 쪽에 닿지 않으니 들을 방법이 없다[^s1].

### 핵심은 "어디서 겹치느냐"

충돌은 받는 쪽에서 일어난다. 그런데 들어 보기와 충돌 감지는 보내는 쪽에서 한다. 유선에서는 모든 기기가 같은 신호를 들으니 두 곳의 사정이 같다. 무선에서는 두 곳의 사정이 다를 수 있고, 다른 경우가 바로 숨은 노드와 노출 노드다.

| | 받는 쪽에서 신호가 겹친다 | 받는 쪽에서 겹치지 않는다 |
|---|---|---|
| **보내는 쪽에서 남의 신호가 들린다** | 들어 보기가 잘 막아 준다 (유선과 같다) | 노출 노드: 괜히 기다린다 |
| **보내는 쪽에서 남의 신호가 안 들린다** | 숨은 노드: 충돌이 나는데 모른다 | 문제없다. 동시에 보내도 된다 |

두 문제의 무게는 다르다. 숨은 노드는 실제로 충돌이 나는데 아무도 모르고 프레임을 끝까지 보낸다. 1,500바이트를 보냈다면 1,500바이트가 통째로 버려진다. 노출 노드는 충돌이 없고 선을 덜 쓸 뿐이다. 그래서 충돌 감지를 포기하게 만드는 진짜 이유는 숨은 노드다.

## 정의

**숨은 노드**는 받는 쪽에는 신호가 닿지만 보내는 쪽에는 신호가 닿지 않는 제3의 기기다. 보내는 쪽에서 보면 그 기기가 숨어 있다. 둘이 동시에 보내면 받는 쪽에서 충돌이 나고, 두 송신자 모두 그 충돌을 감지하지 못한다.

**노출 노드**는 다른 기기의 전송이 들리지만, 자기가 동시에 보내도 그 전송을 받는 쪽에 아무 해가 없는 기기다. 들어 보기에 걸려 보낼 수 있는 때에 보내지 못한다.

기호로 쓰면 "x가 보낸 신호가 y에게 들린다"를 $$h(x, y)$$로 쓴다($$h$$는 hear의 머리글자다). 무선에서는 $$h$$가 거리, 벽, 시간에 따라 바뀐다.

- A가 B에게 보내는 중일 때, C가 A에게 **숨은 노드**라는 것은 $$h(C, B) \land \lnot h(C, A)$$이다. 읽으면 "C의 신호가 받는 B에는 닿고, 보내는 A에는 닿지 않는다"이다. 이때 C가 들어 보면 A가 안 들려($$\lnot h(A, C)$$인 경우) 보내기 시작한다. 그러면 B에서 충돌이 나는데 A는 C를 못 들어 모른다.
- B가 A에게 보내는 중일 때, D에게 보내려는 C가 **노출 노드**라는 것은 $$h(B, C) \land \lnot h(C, A) \land \lnot h(B, D)$$이다. 첫 항은 "C가 B의 신호를 들어 들어 보기를 통과하지 못한다", 나머지 두 항은 "동시에 보내도 A와 D는 각자 한 신호만 받는다"이다.

위 예에 넣으면, 이웃끼리만 들리므로 $$h(C, B)$$는 참, $$h(C, A)$$는 거짓이라 C는 A에게 숨은 노드다. 또 $$h(B, C)$$는 참, $$h(C, A)$$와 $$h(B, D)$$는 거짓이라 C는 B의 전송에 노출된 노드다. 같은 C가 상황에 따라 두 역할을 다 한다.

<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 한 줄 배치(간격 50 m, 들리는 거리 68 m)에서 숨은 노드는 들어 보기를 통과하고 B에서 충돌, A와 C 모두 감지 못 함. 노출 노드는 들어 보기에 걸리지만 동시에 보내도 A와 D에서 겹치지 않음. 그림 2의 -51 dB, -60 dB, 100만 배, 카드 C3의 경우 — [72_hidden-exposed-node_plot.py](/Hongs_Blog/studies/computer-communication/code/72_hidden-exposed-node_plot/)</div>

</div>


## 활용

- **무선 LAN이 충돌 감지 대신 쓰는 것.** 들어 보기는 그대로 하고, 충돌 감지는 버린다. 대신 보내기 전에 받는 쪽과 짧은 신호를 주고받아 자리를 잡는다. 이 방법이 [CSMA/CA와 RTS/CTS](/Hongs_Blog/studies/computer-communication/csma-ca/)다.
- **어디서 자주 생기나.** 공유기 하나를 가운데 두고 방 양쪽 끝에 노트북이 있는 집, 벽이 많은 사무실이 전형적이다. 두 노트북은 공유기와는 잘 통하지만 서로는 못 듣는다. 공유기가 받는 쪽인 경우가 많아서 숨은 노드가 흔하다.
- **흔한 실수.** 충돌을 "보내는 쪽에서 들리는 것"으로 판단하는 것. 충돌 여부는 받는 쪽에서 신호가 둘 이상 겹치는지로 판단한다. 숨은 노드 문제를 풀 때는 원을 그리고 받는 쪽이 어느 원 안에 있는지부터 본다.

## 연결

- 선수: [CSMA/CD](/Hongs_Blog/studies/computer-communication/csma-cd/)(들어 보기와 충돌 감지), [무선 LAN 구조](/Hongs_Blog/studies/computer-communication/wireless-lan/)(공유기 중심의 BSS)
- 관련: [무선 링크](/Hongs_Blog/studies/computer-communication/wireless-links/)(신호가 퍼지고 약해지는 성질), [다중 접근 링크](/Hongs_Blog/studies/computer-communication/multiple-access-link/)
- 다음: [CSMA/CA와 RTS/CTS](/Hongs_Blog/studies/computer-communication/csma-ca/)가 두 문제를 받는 쪽 기준으로 다시 푼다. 세 가지 매체 접근 방식의 비교는 [매체 접근 제어 방식 비교](/Hongs_Blog/studies/computer-communication/mac-protocols-compared/)에 있다.

## 자주 하는 오해

<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"같은 공유기에 붙은 기기끼리는 서로의 신호가 다 들린다"</div>

틀렸다. 둘 다 공유기와 통하니 서로도 통할 것 같아 보인다. 실제로는 공유기가 가운데 있으면 두 기기 사이의 거리가 각자와 공유기 사이의 거리보다 두 배까지 길다. 위 예에서 A와 C는 각자 B와 50 m라 잘 들리지만, 서로는 100 m라 들리지 않는다. 사이에 벽이 있으면 더 가까워도 안 들린다. 원 두 개를 그려 보면 바로 확인된다.

</div>


<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"노출 노드도 충돌이 나는 문제다"</div>

틀렸다. 이름이 숨은 노드와 짝을 이루니 같은 종류의 문제로 보이기 쉽다. 노출 노드에서는 충돌이 일어나지 않는다. 남의 신호가 들려 보낼 수 있는 때를 놓칠 뿐이라, 손해는 선을 덜 쓰는 것이다. 충돌이 나면서도 모르고 프레임을 통째로 버리는 숨은 노드가 훨씬 큰 문제다.

</div>


## 확인 문제

<details markdown="1"><summary markdown="span"><b>C1</b> 숨은 노드와 노출 노드를 각각 "누구의 신호가 누구에게 들리는가"로 설명하고, 각각 어떤 손해가 생기는지 쓰라.</summary>


**답:** 숨은 노드는 제3의 기기의 신호가 받는 쪽에는 닿지만 보내는 쪽에는 닿지 않는 경우다. 받는 쪽에서 충돌이 나는데 보내는 쪽들이 모르고 프레임을 끝까지 보내 통째로 버린다. 노출 노드는 다른 전송의 신호가 들리지만, 자기가 동시에 보내도 그 전송의 받는 쪽에 닿지 않는 경우다. 들어 보기에 걸려 보낼 수 있는 때를 놓친다.<br>
**이유:** 충돌은 받는 쪽에서 일어나는데 판단은 보내는 쪽에서 하기 때문에, 두 곳의 사정이 어긋나는 두 경우가 생긴다.

</details>

<details markdown="1"><summary markdown="span"><b>C2</b> 무선 LAN은 들어 보기(CS)는 이더넷처럼 하면서 충돌 감지(CD)는 하지 않는다. 왜 CS는 되고 CD는 안 되는가?</summary>


**답:** CS는 "내게 남의 신호가 들리면 기다린다"라서, 들리는 범위 안의 충돌은 막아 준다. CD는 보내는 쪽이 충돌을 들을 수 있어야 하는데, 숨은 노드의 신호는 보내는 쪽에 닿지 않으니 충돌이 나도 들을 방법이 없다. 게다가 자기 신호가 남의 신호보다 수십만 배 이상 세서 보내면서 듣는 회로가 비싸다.<br>
**흔한 오답:** "무선은 CD 회로가 비싸서"만 쓰는 것. 회로를 만들어도 숨은 노드의 충돌은 감지할 수 없다는 것이 결정적 이유다.

</details>

<details markdown="1"><summary markdown="span"><b>C3</b> P, Q, R, S가 한 줄에 같은 간격으로 있고 이웃끼리만 서로 들린다. P가 Q에게 보내는 중에 R이 S에게 보내려고 들어 본다. R은 보내는가? 보내면 어디서 무슨 일이 생기는가? 이것은 숨은 노드인가, 노출 노드인가?</summary>


**답:** R에게 P의 신호가 안 들려서 R은 선이 비었다고 보고 보낸다. R의 신호는 이웃인 Q에도 닿으므로 Q에서 P의 프레임과 섞여 충돌이 난다. S는 R의 신호만 받아 문제없다. P와 R은 서로 못 들어 충돌을 모른다. R은 P에게 숨은 노드다.<br>
**흔한 오답:** "R은 Q가 아닌 S에게 보내니 상관없다(노출 노드)." 노출 노드인지는 R의 신호가 다른 전송의 받는 쪽(Q)에 닿는지로 가린다. R의 목적지와는 상관없이 Q에 닿으면 충돌이다.

</details>

[^s1]: 실제 실내에서 줄어드는 빠르기는 환경에 따라 대략 거리의 2~4제곱 사이다(Kurose & Ross, *Computer Networking* 7장 무선 링크의 경로 손실). [72_hidden-exposed-node_plot.py](/Hongs_Blog/studies/computer-communication/code/72_hidden-exposed-node_plot/)가 그렸다.
{% endraw %}
