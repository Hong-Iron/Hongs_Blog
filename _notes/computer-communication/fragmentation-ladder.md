---
layout: "note"
title: "단편화 예제 사다리"
display_title: "단편화 예제 사다리"
kind: "practice"
kind_label: "연습"
num: "89"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
description: "사용 개념: 단편화와 재조립, IP 패킷 헤더"
prev_url: "/studies/computer-communication/learning-bridge-practice/"
prev_title: "학습 브리지 추적 연습"
next_url: "/studies/computer-communication/forwarding-trace-practice/"
next_title: "패킷 전달 추적 연습"
math: true
mermaid: false
code_count: 1
code_files: [{"t": "89_fragmentation-ladder_p4.py", "u": "/studies/computer-communication/code/89_fragmentation-ladder_p4/", "r": "문제 4 풀이"}]
permalink: "/studies/computer-communication/fragmentation-ladder/"
---
{% raw %}
사용 개념: [단편화와 재조립](/Hongs_Blog/studies/computer-communication/fragmentation/), [IP 패킷 헤더](/Hongs_Blog/studies/computer-communication/ip-header/)

"이 데이터그램이 MTU가 작은 링크를 만나면 어떻게 잘리나"는 네 하위목표의 되풀이다. ① 조각당 데이터 $$r$$ 구하기 ② 데이터 나누기 ③ Offset 칸 채우기 ④ MF와 Total Length 채우기[^s1].

하위목표마다 무엇을 보고 판단하는지는 다음과 같다[^s1].

- **① $$r$$.** MTU에서 헤더 20바이트를 빼고, 8의 배수로 내린다. $$r = \lfloor (M - 20)/8 \rfloor \times 8$$. 문제에 Total Length가 주어지면 데이터는 거기서 20을 뺀 값이다.
- **② 나누기.** 데이터를 앞에서부터 $$r$$씩 자르고, 남은 것을 마지막 조각에 싣는다.
- **③ Offset.** 조각이 원래 데이터의 몇 번째 바이트부터인지를 8로 나눈다. 이미 조각인 것을 다시 자르면 그 조각의 원래 Offset에 더한다.
- **④ MF와 Total Length.** 마지막 조각만 원래 MF를 물려받고 나머지는 1이다. Total Length는 조각의 데이터에 20을 더한다.

## 문제 1 · 완전한 풀이

Total Length 4,000바이트(옵션 없는 헤더)인 데이터그램이 MTU 1,500인 이더넷을 만난다. 조각마다 데이터, Offset 칸, MF, Total Length를 구하라.

1. *$$r$$:* 데이터는 $$4{,}000 - 20 = 3{,}980$$바이트. $$1{,}500 - 20 = 1{,}480$$이고 $$1{,}480 / 8 = 185$$로 나누어떨어지니 $$r = 1{,}480$$이다.
2. *나누기:* $$3{,}980 = 1{,}480 + 1{,}480 + 1{,}020$$. 조각 셋이다.
3. *Offset:* 바이트 위치 0, 1,480, 2,960을 8로 나누면 0, 185, 370이다.
4. *MF와 Total Length:*

| 조각 | 데이터 | Offset 칸 | MF | Total Length |
|---|---|---|---|---|
| 1 | 1,480 | 0 | 1 | 1,500 |
| 2 | 1,480 | 185 | 1 | 1,500 |
| 3 | 1,020 | 370 | 0 | 1,040 |

세 조각 모두 Ident는 원래 값 그대로다. 받는 쪽은 MF = 0인 조각 3에서 원래 데이터 길이 $$370 \times 8 + 1{,}020 = 3{,}980$$을 안다.

<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증 — [89_fragmentation-ladder_p4.py](/Hongs_Blog/studies/computer-communication/code/89_fragmentation-ladder_p4/)</div>

</div>


## 문제 2 · 마지막 하위목표만 빈칸

Total Length 2,400바이트인 데이터그램이 MTU 1,000인 링크를 만난다.

1. *$$r$$:* 데이터는 2,380바이트. $$1{,}000 - 20 = 980$$인데 $$980 / 8 = 122.5$$라 8의 배수가 아니다. 내려서 $$r = 976$$이다.
2. *나누기:* $$2{,}380 = 976 + 976 + 428$$.
3. *Offset:* 바이트 0, 976, 1,952를 8로 나누면 0, 122, 244다.
4. *MF와 Total Length:* ______

<details class="answer-fold" markdown="1"><summary markdown="span">답</summary>

조각 1은 MF 1, Total Length 996. 조각 2는 MF 1, Total Length 996. 조각 3은 MF 0, Total Length 448이다.<br>
980을 그대로 쓰면 둘째 조각이 바이트 980부터인데, $$980/8 = 122.5$$라 Offset 칸에 적을 수 없다. 그래서 조각이 MTU를 4바이트 덜 채운다.

</details>


## 문제 3 · 하위목표 절반이 빈칸

문제 1의 두 번째 조각(데이터 1,480바이트, Offset 185, MF 1)이 다른 경로에서 MTU 576인 링크를 만난다. 다시 잘린 조각들의 값을 구하라.

1. *$$r$$:* ______
2. *나누기:* $$1{,}480 = 552 + 552 + 376$$.
3. *Offset:* ______
4. *MF와 Total Length:* MF는 세 조각 모두 1이다. 이 조각의 원래 MF가 1이었기 때문이다(뒤에 문제 1의 조각 3이 남아 있다). Total Length는 572, 572, 396이다.

<details class="answer-fold" markdown="1"><summary markdown="span">답</summary>

① $$576 - 20 = 556$$, $$556/8 = 69.5$$라 내려서 $$r = 552$$다.<br>
③ 원래 Offset 185에서 시작한다. $$185$$, $$185 + 552/8 = 185 + 69 = 254$$, $$254 + 69 = 323$$이다. 바이트로는 1,480, 2,032, 2,584다.<br>
흔한 실수는 Offset을 0, 69, 138로 다시 0부터 세는 것과, 마지막 조각의 MF를 0으로 적는 것이다. 둘 다 받는 쪽이 원래 데이터의 제자리와 끝을 잘못 알게 만든다.

</details>


## 문제 4 · 독립 문제

목적지 호스트에 Ident가 같은 조각 넷이 이 순서로 도착했다. 각 조각을 (Offset 칸, MF, Total Length)로 적는다.

(0, 1, 1,500), (370, 0, 1,040), (254, 1, 572), (185, 1, 572)

(가) 원래 데이터그램의 데이터 길이와 Total Length는?
(나) 지금 재조립할 수 있나? 없다면 바이트 몇부터 몇까지가 비었고, 빠진 조각의 Offset 칸과 데이터 크기는?
(다) 이어서 (323, 1, 396)이 도착하면?
(라) 이 조각들이 지나온 경로에 대해 무엇을 짐작할 수 있나?

<details class="answer-fold" markdown="1"><summary markdown="span">답</summary>

(가) MF = 0인 조각이 끝을 알려 준다. 데이터 $$1{,}040 - 20 = 1{,}020$$바이트가 바이트 $$370 \times 8 = 2{,}960$$부터이니, 원래 데이터는 $$2{,}960 + 1{,}020 = 3{,}980$$바이트, Total Length는 4,000이다.<br>
(나) 할 수 없다. 덮인 곳은 0~1,479, 1,480~2,031, 2,032~2,583, 2,960~3,979다. 바이트 2,584~2,959가 비었다. 빠진 조각은 Offset $$2{,}584/8 = 323$$, 데이터 $$2{,}960 - 2{,}584 = 376$$바이트다.<br>
(다) 빈 곳이 메워져 3,980바이트를 원래대로 맞춘다. 조각 데이터의 합 $$1{,}480 + 552 + 552 + 376 + 1{,}020 = 3{,}980$$과도 맞는다.<br>
(라) Offset 185~370 사이가 552바이트 조각 셋으로 나뉜 것을 보면, 데이터그램은 먼저 MTU 1,500 링크에서 셋으로 잘렸고, 그 가운데 두 번째 조각만 MTU 576 근처의 링크를 지나며 다시 잘렸다. 조각마다 다른 길을 갔을 수 있다. 재조립을 목적지에서 하기 때문에 이런 경우에도 문제없이 붙는다.

</details>


[^s1]: 모든 답의 수치는 [89_fragmentation-ladder_p4.py](/Hongs_Blog/studies/computer-communication/code/89_fragmentation-ladder_p4/)로 확인했다.
{% endraw %}
