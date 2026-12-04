---
layout: "note"
title: "학습 브리지"
display_title: "학습 브리지 (Learning Bridge)"
kind: "concept"
kind_label: "알고리즘"
num: "84"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
aliases: ["Learning Bridge", "Self-learning", "자가 학습", "포워딩 테이블", "Forwarding Table", "스위치 테이블", "Switch Table", "Flood", "플러딩", "Soft State", "소프트 스테이트", "TTL", "Time To Live"]
description: "브리지가 프레임을 넘길지 버릴지 정하려면 \"이 주소의 컴퓨터는 몇 번 포트 쪽에 있다\"를 적은 표가 필요하다. 학습 브리지는 컴퓨터들에게 아무것도 묻지 않고, 지나가는 프레임의 보낸 사람 주소를 보고 \"이 사람은 이 포트 쪽에 있다\"고 스스로 적는다. 표에 없는 곳으로 가는 프레임…"
prev_url: "/studies/computer-communication/bridge-extended-lan/"
prev_title: "브리지와 확장 LAN"
next_url: "/studies/computer-communication/atm/"
next_title: "ATM"
math: true
mermaid: false
code_count: 2
code_files: [{"t": "84_learning-bridge_impl.py", "u": "/studies/computer-communication/code/84_learning-bridge_impl/", "r": "구현"}, {"t": "84_learning-bridge_plot.py", "u": "/studies/computer-communication/code/84_learning-bridge_plot/", "r": "그림 생성"}]
permalink: "/studies/computer-communication/learning-bridge/"
---
{% raw %}
<div class="callout callout-summary" markdown="1">
<div class="callout-title callout-title--default" markdown="span">요약</div>

브리지가 프레임을 넘길지 버릴지 정하려면 "이 주소의 컴퓨터는 몇 번 포트 쪽에 있다"를 적은 표가 필요하다. 학습 브리지는 컴퓨터들에게 아무것도 묻지 않고, 지나가는 프레임의 보낸 사람 주소를 보고 "이 사람은 이 포트 쪽에 있다"고 스스로 적는다. 표에 없는 곳으로 가는 프레임은 리피터처럼 모든 포트로 내보내고, 표의 각 줄은 한동안 소식이 없으면 저절로 지운다. 단, 브리지와 LAN을 이은 모양에 고리가 없을 때(나무 모양)만 제대로 돈다.

</div>


## 예시로 보기

포트 1 쪽 LAN에 A, B, C가, 포트 2 쪽 LAN에 X, Y, Z가 있다. A가 C에게 보내면 C는 포트 1 쪽에 있으니 포트 2로 넘길 필요가 없다. B가 Y에게 보내면 Y는 포트 2 쪽이니 넘겨야 한다. 이 판단을 하려면 브리지 안에 "A, B, C는 포트 1, X, Y, Z는 포트 2"라는 표(포워딩 테이블)가 있어야 한다.

이 표를 누가 채울까? 관리자가 손으로 넣으면 컴퓨터가 늘거나 옮길 때마다 고쳐야 한다. 브리지가 컴퓨터들에게 "너희 주소를 알려 달라"고 하면, 컴퓨터들이 브리지를 알아채고 무언가를 새로 해야 한다. 브리지는 리피터처럼 조용히, 있는지도 모르게 일하고 싶다.

답은 이더넷 프레임에 있다. 이더넷 프레임 머리말에는 받는 사람 주소와 함께 보낸 사람 주소(발신지 주소)도 들어 있다([MAC 주소와 이더넷 프레임](/Hongs_Blog/studies/computer-communication/ethernet-frame/)). 그리고 이더넷에서는 프레임이 LAN에 붙은 모두에게 일단 닿으니, 브리지도 모든 프레임을 받아 본다. 1번 포트로 들어온 프레임의 보낸 사람이 A라면, A는 1번 포트 쪽에 있다. 이렇게 보낸 사람 주소만 보고 표를 채운다.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/84_learning-bridge_fig1.svg" alt="그림" width="570" height="326" loading="lazy">

포트 6개짜리 스위치에 컴퓨터가 하나씩 붙어 있고, 표는 처음에 비어 있다. 왼쪽 그림에서 A가 A'에게 보낸다. 스위치는 프레임이 포트 1로 들어왔으니 표에 "A는 포트 1"을 적는다(아래 초록 글씨). A'는 표에 없어서 어디 있는지 모르니, 들어온 포트 1을 뺀 나머지 다섯 포트로 모두 내보낸다(파란 화살표 다섯 개). 이것을 플러딩(flood)이라 부른다. 오른쪽 그림에서 A'가 A에게 답한다. 이번에는 "A'는 포트 4"를 적고, A는 표에 있으니 포트 1 하나로만 보낸다.

표의 줄 끝 숫자 60은 수명(TTL, time to live)이다. 줄을 적은 뒤 60초 동안 그 주소에서 프레임이 다시 오지 않으면 그 줄을 지운다.

## 정의

**입력.** 브리지의 포트 번호들, 줄의 수명 TTL(초), 그리고 차례로 들어오는 프레임. 프레임 하나는 (들어온 시각 now, 보낸 사람 주소 src, 받는 사람 주소 dst, 들어온 포트 p)이다.

**출력.** 프레임마다 내보낼 포트 목록. 빈 목록이면 버린다는 뜻이다.

**상태.** 표 table. 주소 하나에 (포트, 지워질 시각) 한 줄이다.

프레임이 하나 들어올 때마다 브리지는 아래 순서로 움직인다[^s2].

```
receive(src, dst, p, now):
    table에서 지워질 시각 ≤ now 인 줄을 모두 지운다          # 수명이 다한 줄
    table[src] ← (p, now + TTL)                             # 배우기: 새로 적거나 수명을 다시 채운다
    if dst가 방송·그룹 주소 or dst가 table에 없음:
        return (p를 뺀 모든 포트)                            # flood
    q ← table[dst]의 포트
    if q = p: return ( )                                    # filter: 받는 사람이 들어온 쪽에 있다
    else:     return (q)                                    # forward: 그 포트 하나로만
```

### 표를 만드는 원칙

위 규칙은 단순하다. 단순하게 만든 데에는 원칙이 있다.

- **첫째 목적은 연결이고, 성능은 그다음이다.** 브리지는 똑똑한 리피터다. 아흔아홉 번 잘 버리다가 넘겨야 할 프레임을 한 번 버리면 통신이 끊긴다. 그래서 모르면 넘긴다.
- **선의 일부처럼 조용히 일한다.** 컴퓨터들에게 아무것도 요구하지 않고 표를 혼자 만든다.
- **표는 완벽할 필요가 없다. 되도록 간단하게 만든다.** 표의 정보가 불확실하면 넘긴다. 방송 프레임과 그룹 주소(멀티캐스트) 프레임은 따지지 않고 항상 넘긴다.
- **목적에 맞는 만큼만 만든다(과도한 설계 금지).**

그룹 주소를 제대로 처리하려면 어떻게 해야 할까? A, X, Y를 묶어 그룹 G1이라 하면, 브리지는 "G1은 포트 1에도 있고 포트 2에도 있다"를 따로 관리해야 한다. 이것을 하느라 복잡해지면 얻는 것보다 잃는 것이 많다. 그래서 그룹 주소 프레임은 리피터처럼 모두 넘긴다.

컴퓨터가 옮겨 가면 어떻게 될까? 옮길 때 브리지에 알리게 하면 컴퓨터에 부담을 준다. 그 대신 표의 줄에 수명을 두어 잠깐 헛걸음하는 것을 감수한다. 이것이 아래의 소프트 스테이트다.

### 소프트 스테이트: 줄에 수명을 둔다

표의 줄처럼 브리지가 기억하는 정보를 상태 정보라 부른다. 한 번 적은 줄을 계속 믿으면(상태 유지, stateful) 빨리 결정할 수 있지만, 상황이 바뀌면 틀린 줄이 남는다. 아무것도 기억하지 않으면(상태 없음, stateless) 바뀐 상황에 흔들리지 않지만 매번 모두에게 보내야 한다. 그 중간이 줄마다 수명을 두는 방식(소프트 스테이트, soft state)이다([가상 회선과 데이터그램 비교](/Hongs_Blog/studies/computer-communication/vc-vs-datagram/)).

포트 2 쪽에 있던 노트북 Z가 10초에 포트 1 쪽 LAN으로 옮겨 간다고 하자. 수명은 60초다. [구현 코드](/Hongs_Blog/studies/computer-communication/code/84_learning-bridge_impl/)로 돌린 결과는 다음과 같다[^s3].

| 시각(초) | 프레임 | 들어온 포트 | 브리지의 판단 | 내보낸 포트 | Z가 받았나 | 처리 뒤 표 |
|---|---|---|---|---|---|---|
| 0 | Z→X | 2 | X를 모름: flood | 1 | (X가 받음) | Z:2(60초까지) |
| 5 | X→Z | 2 | Z는 포트 2, 들어온 쪽: filter | 없음 | 받음 | X:2, Z:2(60초까지) |
| 20 | X→Z | 2 | Z는 포트 2: filter | 없음 | 못 받음 | X:2, Z:2(60초까지) |
| 40 | X→Z | 2 | Z는 포트 2: filter | 없음 | 못 받음 | X:2, Z:2(60초까지) |
| 70 | X→Z | 2 | 60초에 Z 줄이 지워짐, Z를 모름: flood | 1 | 받음 | X:2 |
| 75 | Z→X | 1 | Z:1을 새로 배움, X는 포트 2: forward | 2 | (X가 받음) | X:2, Z:1 |

20초와 40초에 Z는 X의 프레임을 받지 못한다. 표가 아직 "Z는 포트 2"라고 믿고 있어서다. 60초가 되면 Z의 줄이 스스로 지워지고, 그 뒤로는 flood로 Z에게 닿는다. Z가 옮긴 뒤 한 번이라도 보내면(75초) 바른 줄이 바로 생긴다. 불통은 길어야 수명 하나만큼이다. 바뀐 상황에 저절로 맞춰지는 대신, 줄을 계속 새로 채우는 부담과 가끔 생기는 헛걸음을 감수한다.

### 실행 추적

포트 6개짜리 스위치에 A, B, C, A', B', C'가 포트 1~6에 하나씩 붙어 있다. 수명은 60초다. 위 그림의 두 단계 뒤로 이어지는 실행이다[^s3].

| 시각(초) | 프레임 | 들어온 포트 | 판단 | 내보낸 포트 | 처리 뒤 표 (주소:포트(지워질 시각)) |
|---|---|---|---|---|---|
| 0 | A→A' | 1 | A'를 모름: flood | 2, 3, 4, 5, 6 | A:1(60) |
| 1 | A'→A | 4 | forward | 1 | A:1(60), A':4(61) |
| 2 | B→A' | 2 | forward | 4 | A:1(60), A':4(61), B:2(62) |
| 3 | C→B' | 3 | B'를 모름: flood | 1, 2, 4, 5, 6 | 위 + C:3(63) |
| 4 | B'→방송 | 5 | 방송: 항상 flood | 1, 2, 3, 4, 6 | 위 + B':5(64) |
| 5 | C→B' | 3 | forward | 5 | C:3(65)로 수명을 다시 채움 |
| 70 | A→A' | 1 | 60초가 지나 모든 줄이 지워짐: flood | 2, 3, 4, 5, 6 | A:1(130) |

방송 프레임(4초)의 보낸 사람 B'도 표에 적힌다. 받는 사람 주소가 방송이어도 보낸 사람은 한 컴퓨터이기 때문이다.

### 정확성

브리지와 LAN을 이은 모양이 나무(고리 없음)이고 컴퓨터가 옮기지 않으면, 받는 사람이 한 명인 프레임은 받는 사람에게 정확히 한 번, 방송 프레임은 보낸 사람 말고 모두에게 한 번씩 닿는다. 프레임이 끝없이 돌지도 않는다. [증명 스케치]

<details markdown="1"><summary markdown="span">증명 펼치기</summary>


**표에 대한 불변식.** "어느 브리지의 표에 a의 줄이 포트 p로 있으면, a는 그 브리지의 포트 p 쪽 가지에 있다."

- *초기화.* 표가 비어 있으니 맞다.
- *유지.* 줄을 쓰는 것은 보낸 사람이 a인 프레임이 포트 p로 들어올 때뿐이다. 나무에서는 a에서 브리지까지 가는 길이 하나뿐이라, a의 프레임은 언제나 같은 포트로 들어온다. 그러니 새로 쓴 줄도 맞다. 줄을 지우는 것은 불변식을 깨지 않는다.

**전달.** 프레임이 브리지에 닿았을 때 세 경우다.

- *forward.* 불변식에 따라 받는 사람이 그 포트 쪽에 있으니, 그쪽으로 한 걸음 다가간다.
- *flood.* 들어온 포트만 빼고 모두 보내니, 받는 사람이 어느 가지에 있든 그 가지로 간다.
- *filter.* 받는 사람이 들어온 쪽 가지에 있다. 보낸 사람도 그쪽에서 왔다. 나무에서 같은 가지에 있는 두 점을 잇는 길은 이 브리지를 지나지 않으니, 버려도 프레임은 그 길을 따라 받는 사람에게 간다.

**끝남과 한 번.** 브리지는 들어온 포트로 프레임을 되돌려 보내지 않는다. 나무에는 고리가 없으니 프레임은 같은 LAN에 두 번 올라가지 않는다. LAN 수가 유한하니 전달은 끝나고, 받는 사람이 붙은 LAN에도 한 번만 올라간다.

</details>

나무 모양이라는 가정이 빠지면 무너진다. LAN 1과 LAN 2를 브리지 두 대가 나란히 이으면, 방송 프레임 하나가 두 브리지를 번갈아 건너며 끝없이 돈다. 두 브리지의 표에서 보낸 사람의 줄도 포트 1과 포트 2 사이를 계속 오간다. 그래서 브리지로 이은 LAN에는 고리를 만들지 않는다.

<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 위 두 추적 표와 그림의 두 단계, 카드 C2, 무작위 나무 모양 확장 LAN 300개(LAN 2~9개, 브리지 여러 대)에서 프레임 12,000개가 모두 받는 사람에게 정확히 한 번(방송은 모두에게 한 번) 닿고 같은 LAN에 두 번 실리지 않음, 모두가 한 번씩 말한 뒤에는 유니캐스트가 두 LAN 사이의 경로에만 실림, 고리에서는 방송이 끝없이 돎 — [84_learning-bridge_impl.py](/Hongs_Blog/studies/computer-communication/code/84_learning-bridge_impl/), [84_learning-bridge_plot.py](/Hongs_Blog/studies/computer-communication/code/84_learning-bridge_plot/). 불변식은 위 논증으로 보였고, 전달 성질은 실험으로 확인했다.</div>

</div>


### 비용

- **프레임 하나당 시간.** 표를 해시 테이블로 두면 찾기와 쓰기가 평균 $$O(1)$$이다. flood는 포트가 $$k$$개일 때 $$k-1$$개 포트로 내보내므로 $$O(k)$$다. 위 코드는 프레임마다 표 전체를 훑어 오래된 줄을 지우지만($$O(n)$$, $$n$$은 표의 줄 수), 실제로는 줄마다 시계를 두거나 주기적으로 한 번에 지운다[^s5].
- **공간.** 확장 LAN 안에서 최근 수명 동안 한 번이라도 보낸 컴퓨터 수만큼 줄이 필요하다. 컴퓨터가 늘면 표도 그만큼 커진다. 이것이 학습 브리지를 아주 크게 키우기 어려운 까닭 중 하나다([브리지와 확장 LAN](/Hongs_Blog/studies/computer-communication/bridge-extended-lan/)).

## 스스로 설명해 보기

1. "1번 포트로 들어온 프레임의 보낸 사람이 A면, A는 1번 포트 쪽에 있다"
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   이더넷 프레임은 보낸 사람 주소를 담고, 브리지는 모든 프레임을 받아 본다. 나무 모양에서는 A에서 브리지까지 가는 길이 하나뿐이라 A의 프레임은 언제나 같은 포트로 들어온다.
   </details>
2. "받는 사람이 들어온 쪽에 있으면 버려도 된다"
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   받는 사람과 보낸 사람이 모두 들어온 포트 쪽 가지에 있다. 나무에서 둘을 잇는 길은 이 브리지를 지나지 않으므로, 프레임은 이 브리지 없이도 받는 사람에게 간다.
   </details>
3. "Z가 옮긴 뒤 불통은 길어야 수명 하나만큼이다"
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   Z의 줄은 Z가 마지막으로 보낸 시각에 수명을 채웠다. Z가 옮긴 뒤로는 옛 포트에서 Z의 프레임이 오지 않으니 줄을 다시 채울 일이 없다. 그 시각부터 수명이 지나면 줄이 지워지고 flood로 Z에게 닿는다.
   </details>

- 핵심 아이디어는?
  <details class="inline-fold" markdown="1"><summary markdown="span">답</summary>
  누가 어디 있는지 묻지 않고, 원래 오가는 프레임에 이미 실린 정보(보낸 사람 주소)를 엿들어 배운다. 모르거나 불확실하면 손해를 감수하고 모두에게 보낸다.
  </details>
- 같은 방법을 쓸 수 있는 다른 상황은?
  <details class="inline-fold" markdown="1"><summary markdown="span">답</summary>
  정보를 시한부로 두고 새 소식이 오면 다시 채우는 방식은 통신 곳곳에 쓰인다. 예를 들어 IP 주소에 맞는 MAC 주소를 잠시 기억해 두는 [ARP](/Hongs_Blog/studies/computer-communication/arp/)의 표도 줄마다 수명을 둔다[^s6].
  </details>

## 활용

- **실제 쓰임.** 오늘날의 이더넷 스위치가 이 방법으로 넘길 포트를 정한다. 포트마다 컴퓨터를 하나만 붙인 브리지가 LAN 스위치다. 집의 공유기 안에도 LAN 스위치가 들어 있다. 표준(IEEE 802.1D)이 정한 줄 수명의 기본값은 300초다[^s5].
- **고리 막기.** 선 하나가 끊겨도 통하도록 브리지를 여러 길로 이어 두고 싶을 때가 있다. 그러면 고리가 생기므로, 브리지끼리 의논해 일부 포트를 꺼서 나무 모양만 남기는 알고리즘(spanning tree)을 함께 쓴다. 이것은 이 과목의 범위 밖이다[^s5].
- **흔한 실수.** 받는 사람 주소로 표를 배운다고 쓰는 것. 표에 없는 주소의 프레임을 버린다고 쓰는 것. 방송 프레임이라 보낸 사람을 배우지 않는다고 쓰는 것. 수명이 다한 줄을 지운 뒤 판단해야 하는데 순서를 거꾸로 하는 것.
- **연습.** [학습 브리지 추적 연습](/Hongs_Blog/studies/computer-communication/learning-bridge-practice/)

## 연결

- 선수: [브리지와 확장 LAN](/Hongs_Blog/studies/computer-communication/bridge-extended-lan/), [가상 회선과 데이터그램 비교](/Hongs_Blog/studies/computer-communication/vc-vs-datagram/)(상태 정보와 소프트 스테이트), [MAC 주소와 이더넷 프레임](/Hongs_Blog/studies/computer-communication/ethernet-frame/)(보낸 사람 주소)
- 관련: [데이터그램](/Hongs_Blog/studies/computer-communication/datagram/)(표를 보고 프레임마다 따로 넘김), [슬라이딩 윈도우](/Hongs_Blog/studies/computer-communication/sliding-window/)(첫째 목적을 잊지 않는다는 같은 설계 원칙)
- 비교: [리피터·브리지·라우터 비교](/Hongs_Blog/studies/computer-communication/repeater-bridge-router/)

첫째 목적을 붙드는 원칙은 [슬라이딩 윈도우](/Hongs_Blog/studies/computer-communication/sliding-window/)에도 나온다. 슬라이딩 윈도우의 첫째 목적은 오류 제어인데, 성능을 높이려고 여러 프레임을 띄우다 보면 오류 제어를 놓치기 쉽다. 브리지도 성능(버리기)에 매달리다 연결(넘기기)을 놓치면 안 된다.

## 자주 하는 오해

<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"브리지는 받는 사람 주소를 보고 표를 배운다"</div>

틀렸다. 받는 사람 주소로 하는 일은 표를 찾아보는 것이고, 표에 적는 것은 보낸 사람 주소다. 받는 사람 주소는 그 사람이 어느 쪽에 있는지 알려 주지 않는다. 프레임이 들어온 포트는 보낸 사람이 있는 쪽이다. 위 실행 추적에서 0초의 A→A'가 표에 남긴 것은 A:1이고, A'의 줄은 A'가 직접 보낸 1초에야 생긴다.

</div>


<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"표에 없는 주소로 가는 프레임은 버린다"</div>

틀렸다. 표는 아는 것만 적은 불완전한 목록이라, 표에 없다고 그 컴퓨터가 없는 것은 아니다. 버리면 처음 통신하는 모든 프레임이 끊긴다. 브리지의 첫째 목적은 연결이므로, 모르면 들어온 포트만 빼고 모두 보낸다(flood). 버리는 것은 받는 사람이 들어온 쪽에 있다고 표가 말할 때뿐이다.

</div>


<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"브리지를 두 길로 이어 두면 하나가 끊겨도 통하니 더 튼튼하다"</div>

학습 브리지만 쓰면 틀렸다. 고리가 생기면 방송 프레임이 끝없이 돌고, 같은 보낸 사람의 프레임이 양쪽 포트로 들어와 표가 계속 뒤집힌다. 검증 코드에서 LAN 두 개를 브리지 두 대로 나란히 이으면 방송 한 번에 프레임이 상한 200번까지 돌았다. 두 길을 두려면 고리를 끊는 spanning tree를 함께 써야 한다.

</div>


## 확인 문제

<details markdown="1"><summary markdown="span"><b>C1</b> 프레임 하나가 포트 p로 들어오면 학습 브리지가 하는 일을 순서대로 쓰라. 받는 사람 주소에 따라 갈리는 경우를 모두 포함하라.</summary>


**답:** ① 수명이 다한 줄을 지운다. ② 보낸 사람 주소의 줄을 포트 p로 적거나 수명을 다시 채운다. ③ 받는 사람이 방송·그룹 주소이거나 표에 없으면 p를 뺀 모든 포트로 보낸다(flood). ④ 표에 있고 그 포트가 p면 버린다(filter). ⑤ 다른 포트 q면 q로만 보낸다(forward).<br>
**흔한 오답:** 그룹 주소를 표에서 찾는다고 쓰는 것. 그룹 주소는 따지지 않고 항상 넘긴다.

</details>

<details markdown="1"><summary markdown="span"><b>C2</b> 포트 3개짜리 브리지. 포트 1 쪽 LAN에 A와 B가 함께 있고, 포트 2에 C, 포트 3에 D가 있다. 표는 비어 있다. A→C, C→A, B→A, D→B가 차례로 들어온다. 각 프레임의 판단(flood·forward·filter)과 내보낸 포트, 마지막 표를 쓰라.</summary>


**답:**
- A→C: 포트 1로 들어옴, A:1을 배움. C를 모름: flood, 포트 2, 3.
- C→A: C:2를 배움. A는 포트 1: forward, 포트 1.
- B→A: B:1을 배움. A는 포트 1인데 들어온 포트도 1: filter, 내보내지 않음. A는 같은 LAN에서 이미 받았다.
- D→B: D:3을 배움. B는 포트 1: forward, 포트 1.
- 마지막 표: A:1, B:1, C:2, D:3.

**흔한 오답:** B→A를 포트 1로 forward한다고 쓰는 것. 들어온 포트로는 되돌려 보내지 않는다.<br>
**확인:** [84_learning-bridge_impl.py](/Hongs_Blog/studies/computer-communication/code/84_learning-bridge_impl/)의 카드 C2 실행.

</details>

<details markdown="1"><summary markdown="span"><b>C3</b> 위 의사코드 receive가 하는 일을 한 문장으로 쓰라.</summary>


**답:** 보낸 사람이 들어온 포트 쪽에 있다고 시한부로 적어 두고, 받는 사람의 위치를 알면 그쪽으로만 보내거나(같은 쪽이면 버리고), 모르거나 모두에게 가는 프레임이면 들어온 포트만 빼고 다 보낸다.

</details>

<details markdown="1"><summary markdown="span"><b>C4</b> 포트 2 쪽에 있던 Z가 포트 1 쪽 LAN으로 옮겼는데, 같은 포트 2 쪽의 X가 Z에게 보낸 프레임이 한동안 Z에게 닿지 않는다. 왜 그런가? 줄에 수명을 두는 방식이 이 문제를 어떻게 풀며, 대신 무엇을 감수하나?</summary>


**답:** 표에 남은 "Z는 포트 2" 줄 때문에, 브리지는 받는 사람이 들어온 쪽에 있다고 보고 X의 프레임을 버린다. 수명을 두면 Z가 옛 쪽에서 더 보내지 않으니 줄이 수명 뒤에 지워지고, 그 뒤로는 flood로 Z에게 닿는다. Z가 새 쪽에서 한 번 보내면 바른 줄이 바로 생긴다. 대신 줄을 계속 새로 채우는 부담과, 수명 동안의 헛걸음을 감수한다. 컴퓨터에게 "옮길 때 알려라"를 요구하지 않으려는 선택이다.

</details>

<details markdown="1"><summary markdown="span"><b>C5</b> "학습 브리지는 어떤 모양으로 이어도 프레임을 한 번씩 정확히 전달한다"가 틀렸음을 보이는 가장 작은 예를 만들라.</summary>


**답:** LAN 1과 LAN 2를 브리지 B1, B2 두 대가 나란히 잇고, LAN 1의 a가 방송 프레임을 보낸다. B1과 B2가 각각 LAN 2로 넘기고, LAN 2에 올라간 두 프레임을 서로 상대 브리지가 받아 다시 LAN 1로 넘긴다. 이것이 끝없이 되풀이된다. 두 브리지의 표에서 a의 줄도 포트 1과 2 사이를 오간다.<br>
**이유:** 정확성 논증은 "두 점을 잇는 길이 하나뿐"인 나무 모양에 기댄다. 고리가 있으면 이 가정이 깨진다.

</details>

[^s2]: 같은 시각에 지워질 시각이 된 줄은 먼저 지운다고 정했다.
[^s3]: 표의 값은 [84_learning-bridge_impl.py](/Hongs_Blog/studies/computer-communication/code/84_learning-bridge_impl/)의 출력이다.
[^s5]: 근거는 IEEE 802.1D 표준과 Peterson & Davie, *Computer Networks: A Systems Approach*의 브리지 절(spanning tree algorithm)이다.
[^s6]: ARP 표의 수명은 [ARP](/Hongs_Blog/studies/computer-communication/arp/) 문서와 Peterson & Davie의 ARP 설명에 따른 연결이다.
{% endraw %}
