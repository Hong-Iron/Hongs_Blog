---
layout: "note"
title: "학습 브리지 추적 연습"
display_title: "학습 브리지 추적 연습"
kind: "practice"
kind_label: "연습"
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
description: "사용 개념: 학습 브리지, 브리지와 확장 LAN"
prev_url: "/studies/computer-communication/cdma-ladder/"
prev_title: "CDMA 예제 사다리"
next_url: "/studies/computer-communication/fragmentation-ladder/"
next_title: "단편화 예제 사다리"
math: false
mermaid: false
code_count: 5
code_files: [{"t": "84_learning-bridge-practice_p1.py", "u": "/studies/computer-communication/code/84_learning-bridge-practice_p1/", "r": "문제 1 풀이"}, {"t": "84_learning-bridge-practice_p2.py", "u": "/studies/computer-communication/code/84_learning-bridge-practice_p2/", "r": "문제 2 풀이"}, {"t": "84_learning-bridge-practice_p3.py", "u": "/studies/computer-communication/code/84_learning-bridge-practice_p3/", "r": "문제 3 풀이"}, {"t": "84_learning-bridge-practice_p4.py", "u": "/studies/computer-communication/code/84_learning-bridge-practice_p4/", "r": "문제 4 풀이"}, {"t": "84_learning-bridge-practice_plot.py", "u": "/studies/computer-communication/code/84_learning-bridge-practice_plot/", "r": "그림 생성"}]
permalink: "/studies/computer-communication/learning-bridge-practice/"
---
{% raw %}
사용 개념: [학습 브리지](/Hongs_Blog/studies/computer-communication/learning-bridge/), [브리지와 확장 LAN](/Hongs_Blog/studies/computer-communication/bridge-extended-lan/)

표가 바뀌는 과정을 따라가는 문제는 프레임 하나마다 같은 순서를 되풀이한다. ① 수명이 다한 줄 지우기 ② 보낸 사람을 들어온 포트로 적기 ③ 받는 사람을 표에서 찾아 flood·filter·forward 중 하나 고르기 ④ 내보낸 포트와 프레임이 실린 LAN 적기. 표를 그릴 때는 프레임을 처리한 **뒤**의 표를 적는다고 미리 밝혀 둔다.

풀이 전략은 두 가지다. 첫째, 받는 사람 주소로는 표를 찾기만 하고, 적는 것은 늘 보낸 사람 주소다. 둘째, filter가 나오는 자리는 "받는 사람이 들어온 포트 쪽에 있다고 표가 말할 때"뿐이다. 한 포트 뒤에 여러 컴퓨터가 있는 LAN이나 허브가 있으면 filter가 나올 수 있다.

## 문제 1 · 포트 2개 브리지

포트 1 쪽 LAN에 A, B, C가, 포트 2 쪽 LAN에 X, Y, Z가 있다. 표는 비어 있고 수명은 60초다. 아래 프레임이 0초부터 1초 간격으로 들어온다.

1. A→C
2. C→A
3. X→A
4. A→X
5. Y→방송
6. B→Y

(가) 프레임마다 브리지의 판단과 내보낸 포트를 쓰라. (나) 마지막 표를 쓰라. (다) 받는 사람이 같은 LAN에 있는데도 건너편 LAN에 실린 프레임은 몇 번째인가?

<details class="answer-fold" markdown="1"><summary markdown="span">답</summary>

(가)
1. A:1을 적는다. C를 모르니 flood, 포트 2로 내보낸다.
2. C:1을 적는다. A는 포트 1인데 들어온 포트도 1이라 filter.
3. X:2를 적는다. A는 포트 1이라 forward, 포트 1.
4. A:1의 수명을 다시 채운다. X는 포트 2라 forward, 포트 2.
5. Y:2를 적는다. 방송이라 flood, 포트 1.
6. B:1을 적는다. Y는 포트 2라 forward, 포트 2.<br>
(나) A:1, B:1, C:1, X:2, Y:2. Z는 한 번도 보내지 않아 표에 없다.<br>
(다) 1번 하나다. 처음에는 C의 위치를 몰라서 넘겼다. C가 한 번 보낸 뒤로는 같은 LAN 안의 C로 가는 프레임을 넘기지 않는다.<br>
확인: [84_learning-bridge-practice_p1.py](/Hongs_Blog/studies/computer-communication/code/84_learning-bridge-practice_p1/)

</details>


변형: 7번으로 X→Z가 오면 브리지는 어떻게 하나?

<details class="answer-fold" markdown="1"><summary markdown="span">답</summary>

X의 수명을 다시 채운다. Z는 한 번도 보내지 않아 표에 없으니 flood, 포트 1로 내보낸다. Z가 같은 LAN에 있는데도 프레임이 건너간다. Z가 한 번 보내기 전까지는 이런 헛걸음이 되풀이된다.

</details>


## 문제 2 · 허브가 섞인 스위치

포트 4개짜리 스위치의 포트 1에는 허브가 붙고, 허브에 A와 B가 함께 이어져 있다. 포트 2, 3, 4에는 C, D, E가 하나씩 붙어 있다. 허브는 받은 신호를 모든 선으로 그대로 내보낸다.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/84_learning-bridge-practice_fig1.svg" alt="그림" width="495" height="285" loading="lazy">

왼쪽 허브 뒤의 A와 B는 스위치에서 보면 둘 다 포트 1 쪽에 있다. 오른쪽 C, D, E는 포트 2, 3, 4에 하나씩 있다[^s2].

표가 빈 상태에서 A→B, B→A, C→A, A→D, E→C, D→E가 차례로 들어온다. 프레임마다 판단과 내보낸 포트를 쓰고, flood가 몇 번 일어나는지 세라.

<details class="answer-fold" markdown="1"><summary markdown="span">답</summary>

1. A→B: A:1. B를 모르니 flood, 포트 2, 3, 4. B는 허브를 통해 이미 받았다.
2. B→A: B:1. A는 포트 1, 들어온 포트도 1이라 filter. A는 허브를 통해 받는다.
3. C→A: C:2. A는 포트 1이라 forward, 포트 1.
4. A→D: A:1의 수명을 다시 채운다. D를 모르니 flood, 포트 2, 3, 4.
5. E→C: E:4. C는 포트 2라 forward, 포트 2.
6. D→E: D:3. E는 포트 4라 forward, 포트 4.<br>
flood는 1번과 4번, 두 번이다. 마지막 표는 A:1, B:1, C:2, D:3, E:4다.<br>
흔한 실수: 4번에서 A를 이미 아니까 forward라고 쓰는 것. 판단은 받는 사람 D로 하고, D는 아직 한 번도 보내지 않았다.<br>
확인: [84_learning-bridge-practice_p2.py](/Hongs_Blog/studies/computer-communication/code/84_learning-bridge-practice_p2/)

</details>


## 문제 3 · 노트북이 옮겨 갈 때

포트 2개 브리지, 수명 60초. 포트 1 쪽 LAN에 A가, 포트 2 쪽 LAN에 X와 Z가 있다. 노트북 Z는 40초에 포트 1 쪽 LAN으로 옮긴다. 표는 처음에 비어 있다.

| 시각(초) | 프레임 |
|---|---|
| 0 | Z→X |
| 30 | X→Z |
| 50 | X→Z |
| 80 | X→Z |
| 85 | Z→A |
| 90 | X→Z |

(가) 각 프레임에서 브리지의 판단과, X가 보낸 프레임을 Z가 받는지 쓰라. (나) Z가 옮긴 뒤 X의 프레임이 Z에게 처음 닿는 시각과 그 까닭은? (다) 변형: Z가 옮기자마자 55초에 A에게 한 번 보냈다면, 58초에 X가 Z에게 보낸 프레임은 어떻게 되나?

<details class="answer-fold" markdown="1"><summary markdown="span">답</summary>

(가)
- 0초 Z→X: Z:2(60초에 지움). X를 모르니 flood, 포트 1. X는 같은 LAN이라 받는다.
- 30초 X→Z: X:2. Z는 포트 2, 들어온 쪽이라 filter. Z는 아직 옮기기 전이라 같은 LAN에서 받는다.
- 50초 X→Z: Z의 줄이 아직 있어 filter. Z는 이미 옮겨서 받지 못한다.
- 80초 X→Z: 60초에 Z의 줄이 지워졌다. Z를 모르니 flood, 포트 1. Z가 받는다.
- 85초 Z→A: Z:1을 새로 적는다. A는 한 번도 보내지 않아 모르니 flood, 포트 2.
- 90초 X→Z: Z는 포트 1이라 forward. Z가 받는다.<br>
(나) 80초. Z의 줄은 Z가 마지막으로 보낸 0초에 수명을 채운 것이라 60초에 지워진다. 30초의 X→Z는 X의 줄만 새로 채우고 Z의 줄은 채우지 않는다. 그래서 60초 이후 첫 프레임인 80초에 flood로 닿는다.<br>
(다) 55초의 Z→A가 Z:1을 새로 적으므로, 58초의 X→Z는 포트 1로 forward되어 Z가 받는다. 옮긴 컴퓨터가 한 번만 말하면 표가 바로 바로잡힌다.<br>
흔한 실수: 30초의 X→Z가 Z의 수명을 늘린다고 보는 것. 수명을 채우는 것은 그 주소가 **보낸** 프레임뿐이다.<br>
확인: [84_learning-bridge-practice_p3.py](/Hongs_Blog/studies/computer-communication/code/84_learning-bridge-practice_p3/)

</details>


## 문제 4 · 브리지 두 대

LAN1, LAN2, LAN3을 브리지 B1과 B2가 일렬로 잇는다. A는 LAN1, B는 LAN2, C는 LAN3에 있다. 각 브리지에서 왼쪽이 포트 1, 오른쪽이 포트 2다.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/84_learning-bridge-practice_fig2.svg" alt="그림" width="555" height="211" loading="lazy">

왼쪽부터 LAN1, B1, LAN2, B2, LAN3 순서로 이어져 있고, 컴퓨터는 LAN마다 하나씩이다[^s2].

두 표가 빈 상태에서 A→C, C→A, B→A, A→B가 차례로 간다. 프레임마다 각 브리지의 판단, 프레임이 실린 LAN을 쓰고, 마지막 두 표를 쓰라.

<details class="answer-fold" markdown="1"><summary markdown="span">답</summary>

1. A→C: LAN1에 실림. B1은 A:1을 적고 C를 몰라 flood → LAN2. B2는 A:1을 적고 C를 몰라 flood → LAN3. 실린 LAN: LAN1, LAN2, LAN3.
2. C→A: LAN3에 실림. B2는 C:2를 적고 A:1이라 forward → LAN2. B1은 C:2를 적고 A:1이라 forward → LAN1. 실린 LAN: LAN3, LAN2, LAN1.
3. B→A: LAN2에 실림. B1은 B:2를 적고 A:1이라 forward → LAN1. B2는 B:1을 적고, A:1이 들어온 포트와 같아 filter. 실린 LAN: LAN2, LAN1.
4. A→B: LAN1에 실림. B1은 A의 수명을 채우고 B:2라 forward → LAN2. B2는 A의 수명을 채우고, B:1이 들어온 포트와 같아 filter. 실린 LAN: LAN1, LAN2.<br>
마지막 표는 B1이 A:1, B:2, C:2이고, B2가 A:1, B:1, C:2다.<br>
B2의 표에서 A는 두 LAN 건너에 있는데도 "포트 1"이다. 표는 정확한 위치가 아니라 "어느 포트 쪽으로 가면 있다"만 적는다.<br>
확인: [84_learning-bridge-practice_p4.py](/Hongs_Blog/studies/computer-communication/code/84_learning-bridge-practice_p4/)

</details>


변형: 브리지 B3을 더 두어 LAN3과 LAN1을 바로 이으면, A가 보낸 방송 프레임은 어떻게 되나?

<details class="answer-fold" markdown="1"><summary markdown="span">답</summary>

고리가 생긴다. A의 방송을 B1과 B3이 모두 넘기고, 각 브리지는 받은 방송을 들어온 포트만 빼고 계속 넘긴다. 프레임이 LAN1 → LAN2 → LAN3 → LAN1로 끝없이 돌고, B와 C는 같은 방송을 여러 번 받는다. 검증 코드에서는 방송 한 번에 프레임이 상한 60번까지 실렸고 B와 C가 합쳐 40번 받았다. 학습 브리지는 나무 모양에서만 맞게 돈다.

</details>


<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증 — [p1](/Hongs_Blog/studies/computer-communication/code/84_learning-bridge-practice_p1/), [p2](/Hongs_Blog/studies/computer-communication/code/84_learning-bridge-practice_p2/), [p3](/Hongs_Blog/studies/computer-communication/code/84_learning-bridge-practice_p3/), [p4](/Hongs_Blog/studies/computer-communication/code/84_learning-bridge-practice_p4/), 그림 [84_learning-bridge-practice_plot.py](/Hongs_Blog/studies/computer-communication/code/84_learning-bridge-practice_plot/)</div>

</div>


[^s2]: 두 그림은 문제의 연결 모양만 그린 것으로, [84_learning-bridge-practice_plot.py](/Hongs_Blog/studies/computer-communication/code/84_learning-bridge-practice_plot/)가 만든다.
{% endraw %}
