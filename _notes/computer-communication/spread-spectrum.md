---
layout: "note"
title: "확산 스펙트럼"
display_title: "확산 스펙트럼 (Spread Spectrum)"
kind: "concept"
kind_label: "기법"
num: "70"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
aliases: ["Spread Spectrum", "주파수 호핑", "Frequency Hopping", "FHSS", "직접 시퀀스", "Direct Sequence", "DSSS", "칩", "Chip", "칩핑 코드", "Chipping Code", "바커 코드", "Barker Code"]
description: "여럿이 같이 쓰는 주파수에서 한 자리에 세게 몰아 보내면, 같은 자리를 쓰는 사람과 쓰는 내내 부딪힌다. 확산 스펙트럼은 신호를 넓은 주파수에 얇게 펴서 보낸다. 그러면 남과 겹쳐도 잠깐, 조금만 겹치고, 나머지 부분으로 데이터를 되살린다. 펴는 규칙은 보내는 쪽과 받는 쪽만 알고…"
prev_url: "/studies/computer-communication/wireless-lan/"
prev_title: "무선 LAN 구조"
next_url: "/studies/computer-communication/cdma/"
next_title: "CDMA"
math: true
mermaid: false
code_count: 1
code_files: [{"t": "70_spread-spectrum_plot.py", "u": "/studies/computer-communication/code/70_spread-spectrum_plot/", "r": "그림 생성"}]
permalink: "/studies/computer-communication/spread-spectrum/"
---
{% raw %}
<div class="callout callout-summary" markdown="1">
<div class="callout-title callout-title--default" markdown="span">요약</div>

여럿이 같이 쓰는 주파수에서 한 자리에 세게 몰아 보내면, 같은 자리를 쓰는 사람과 쓰는 내내 부딪힌다. 확산 스펙트럼은 신호를 넓은 주파수에 얇게 펴서 보낸다. 그러면 남과 겹쳐도 잠깐, 조금만 겹치고, 나머지 부분으로 데이터를 되살린다. 펴는 규칙은 보내는 쪽과 받는 쪽만 알고 사용자마다 다르다. 대가로 같은 데이터를 보내는 데 훨씬 넓은 주파수 폭을 쓴다.

</div>


## 예시로 보기

와이파이와 블루투스는 누구나 허가 없이 쓰는 2.4 GHz 대역을 같이 쓴다([무선 LAN 구조](/Hongs_Blog/studies/computer-communication/wireless-lan/)). 아무 규칙이 없다고 해 보자. 무전기 두 대가 "8번 채널을 쓰자"고 정하고 그 주파수에 세게, 오래 보낸다. 주변에 8번을 쓰는 사람이 없으면 잘 된다. 그런데 옆 사람이 같은 8번이나 바로 옆 주파수를 쓰기 시작하면, 둘은 쓰는 내내 부딪힌다. 공용 대역에는 "너는 다른 채널로 가라"고 정해 줄 기관도 없다. 운이 좋으면 대성공, 나쁘면 완전 실패다.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/70_spread-spectrum_fig1.svg" alt="그림" width="720" height="240" loading="lazy">

그림의 가로축은 주파수, 세로축은 신호의 세기다. 왼쪽은 내 신호(파랑)를 좁은 띠에 몰아 쓴 경우다. 옆 사람 신호(주황)가 같은 자리에 오면 거의 전부가 겹친다. 오른쪽은 같은 양의 에너지를 넓게 편 경우다. 넓이(에너지)는 왼쪽과 같지만 높이가 낮다. 옆 사람의 좁은 신호와 겹치는 곳은 전체 폭의 작은 부분뿐이다. 겹친 부분은 깨져도 나머지로 데이터를 되살릴 수 있다[^s1].

그래서 공용 대역을 쓰는 기술은 다음을 지켜야 한다.

- 다른 사용자를 오래 방해하지 않는다.
- 한 주파수만 계속 쓰면 겹친 상대와 계속 부딪혀 함께 쓸 수 없다. 그러니 넓은 주파수로 펴서 보낸다.
- 그러면 부딪힘은 잠깐씩만 생기고, 여럿이 동시에 써도 통신이 이어진다.
- 펴는 방법은 사용자마다 다르게 한다. 모두 같은 방법으로 펴면 다시 같은 자리에서 부딪힌다.

이 기술은 원래 군사용이다. 적이 내 통신 주파수에 잡음을 쏴 방해(재밍)하면, 넓은 구간을 이리저리 옮겨 다니며 피했다. 지금은 방해할 뜻이 없는 이웃끼리 같은 대역을 나눠 쓰는 데 쓴다. 신호를 어떻게 펴는지는 기술마다 다르다. 대표적인 두 방법이 주파수 호핑과 직접 시퀀스다.

## 주파수 호핑: 채널을 건너뛰며 보낸다

블루투스는 2.4 GHz 대역을 1 MHz짜리 채널 79개로 나눈다. 그리고 아주 짧은 시간마다 채널을 바꿔 가며 보낸다. 7번에 잠깐 있다가 23번, 41번, 3번으로 건너뛰는 식이다. 이 방법을 주파수 호핑(frequency hopping)이라 부른다. 처음 802.11도 이 방법으로 79개의 1 MHz 채널을 썼다.

다음 채널은 어떻게 정할까? 보내는 쪽과 받는 쪽이 같은 난수 생성기(정해진 계산으로 무작위처럼 보이는 수열을 만드는 장치)와 같은 시작값(seed)을 나눠 갖는다. 같은 시작값으로 시작하면 둘은 같은 순서의 채널을 만들어 내므로, 함께 옮겨 다니며 주고받는다. 시작값을 모르는 다른 기기에게는 무작위로 건너뛰는 것처럼 보인다.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/70_spread-spectrum_fig3.svg" alt="그림" width="631" height="263" loading="lazy">

그림은 서로 다른 시작값을 쓰는 블루투스 두 쌍이 24번 건너뛴 모습이다. 가로가 시간, 세로가 채널 번호다. 파란 막대(쌍 1)와 주황 막대(쌍 2)는 대부분 다른 채널에 있다. 맨 오른쪽에서 한 번만 같은 채널에 겹친다. 그 순간의 데이터만 깨지고, 다음 칸에서는 다시 갈라진다. 두 쌍이 79개 채널을 따로따로 고르면 한 칸에서 겹칠 확률은 $$1/79$$, 약 1.3%다[^s2].

한 순간에는 좁은 채널 하나만 쓰지만, 오랜 시간을 놓고 보면 79개 채널을 골고루 쓴다. 시간으로 평균을 내면 그림 1의 오른쪽처럼 에너지가 대역 전체에 얇게 퍼진다.

## 직접 시퀀스: 비트 하나를 칩 여러 개로 늘린다

와이파이(802.11b까지)는 다른 방법을 쓴다. 보낼 비트 하나를 짧은 조각 $$n$$개로 늘려서 보낸다. 이 짧은 조각을 칩(chip)이라 부르고, 비트를 칩으로 늘리는 데 쓰는 약속된 0·1 열을 칩핑 코드(chipping code)라 부른다. 늘리는 규칙은 간단하다. 데이터 비트를 칩 $$n$$개만큼 늘어놓고, 약속한 무작위 칩열과 자리마다 XOR(두 값이 다르면 1, 같으면 0)한다. 이 방법을 직접 시퀀스(direct sequence)라 부른다.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/70_spread-spectrum_fig2.svg" alt="그림" width="713" height="263" loading="lazy">

그림은 데이터 1010을 비트마다 칩 4개로 늘린 예다. 맨 위 파랑이 데이터다. 비트 하나가 칩 4개 폭을 차지한다. 가운데 주황이 보내는 쪽과 받는 쪽이 미리 약속한 칩열 0100 1011 0101 1001이다. 맨 아래 초록이 자리마다 XOR한 결과 1011 1011 1010 1001이고, 이것을 실제로 보낸다. 점선이 비트의 경계다.

왼쪽에서 오른쪽으로 짚어 보자. 첫 비트는 1이다. 1과 XOR하면 칩이 뒤집히니 0100이 1011이 된다. 둘째 비트는 0이다. 0과 XOR하면 그대로이니 1011이 그대로 1011이다. 셋째 비트 1은 0101을 1010으로, 넷째 비트 0은 1001을 그대로 둔다.

받는 쪽은 같은 칩열을 알고 있다. 받은 1011 1011 1010 1001에 같은 칩열을 다시 XOR하면 1111 0000 1111 0000이 나온다. 같은 값을 두 번 XOR하면 원래대로 돌아오기 때문이다. 칩 4개씩 묶어 읽으면 1010이다.

### 왜 넓게 퍼지나

비트 하나를 칩 $$n$$개로 늘리면 같은 시간에 $$n$$배 많은 조각을 보내야 한다. 신호가 $$n$$배 빨리 바뀌니, 차지하는 주파수 폭도 약 $$n$$배 넓어진다. 한 차선으로 가던 차를 $$n$$차선에 펴서 보내는 셈이다.

$$R_\text{chip} = n \times R_\text{bit}$$


- $$R_\text{chip}$$: 칩 속도(초당 칩 수), $$R_\text{bit}$$: 데이터 비트 속도, $$n$$: 비트 하나당 칩 수

802.11은 비트 하나를 칩 11개로 늘린다. 1 Mbps면 초당 1,100만 칩이다. 와이파이 채널 하나가 약 22 MHz로 넓은 까닭이 이것이다[^s4].

### 일부가 깨져도 되살린다

칩 몇 개가 다른 기기의 신호와 부딪혀 깨지면 어떻게 될까? 받는 쪽은 칩 $$n$$개를 XOR로 되돌린 뒤, 0과 1 중 많이 나온 쪽으로 비트를 정한다. 칩 4개 중 하나가 깨져 0이 0010으로 돌아와도, 0이 셋이라 0으로 읽는다. 802.11의 11칩 코드(바커 코드)라면 칩 5개까지 깨져도 맞게 읽는다. 11개 중 6개 이상이 맞으면 다수결이 이기기 때문이다. 이렇게 같은 정보를 여러 칩에 겹쳐 실어(중복) 보내기 때문에 일부가 깨져도 통신이 이어진다[^s4].

## 두 방법 비교

| | 주파수 호핑 | 직접 시퀀스 |
|---|---|---|
| 어떻게 펴나 | 시간마다 다른 좁은 채널로 옮긴다 | 비트를 칩 $$n$$개로 늘려 넓은 폭을 한꺼번에 쓴다 |
| 한 순간에 쓰는 폭 | 좁은 채널 하나(1 MHz) | 넓은 폭 전체(약 22 MHz) |
| 약속하는 것 | 난수 생성기와 시작값 | 칩핑 코드 |
| 남과 겹치면 | 그 칸의 데이터가 깨지고 다음 칸에서 벗어난다 | 깨진 칩이 소수면 다수결로 되살린다 |
| 쓰는 곳 | 블루투스, 처음 802.11 | 802.11b까지의 와이파이 |

같은 "펴서 보낸다"는 생각을 하나는 시간 축으로, 하나는 칩으로 한다.

<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: XOR 결과 1011101110101001과 되돌린 1111000011110000, 0·1을 +1·−1로 바꾸면 XOR이 곱셈과 같음, 바커 11칩은 칩 $$f$$개가 깨지면 합이 $$11 - 2f$$라 5개까지 견딤, 79채널 호핑의 겹침 확률 1/79(20만 번 실험에서 0.0129), 그림 1의 두 신호 넓이가 같음, 카드 C1의 값 — [70_spread-spectrum_plot.py](/Hongs_Blog/studies/computer-communication/code/70_spread-spectrum_plot/)</div>

</div>


## 활용

- **공용 대역을 쓰는 모든 무선 기술.** 통신 회사가 아니라면 비싼 주파수를 살 수 없어 공용 대역을 쓸 수밖에 없다. 그러려면 공용 대역의 기술적 요구를 지켜야 하고, 그 바탕이 확산 스펙트럼이다.
- **여러 사용자를 코드로 가르기.** 직접 시퀀스에서 사용자마다 다른 칩핑 코드를 주면, 같은 시간, 같은 주파수에 여럿이 보내도 받는 쪽이 자기 것만 골라낸다. 이것이 [CDMA](/Hongs_Blog/studies/computer-communication/cdma/)다.
- **흔한 실수.** 확산 스펙트럼이 간섭을 없앤다고 생각하는 것(간섭은 생기지만 잠깐, 일부에만 생긴다). 주파수 호핑이 한 순간에도 넓은 폭을 쓴다고 생각하는 것.

## 연결

- 선수: [무선 LAN 구조](/Hongs_Blog/studies/computer-communication/wireless-lan/)(공용 대역과 채널), [주파수 분할 다중화](/Hongs_Blog/studies/computer-communication/frequency-division-multiplexing/)(주파수를 나눠 쓰기)
- 관련: [전송 속도와 대역폭](/Hongs_Blog/studies/computer-communication/rate-and-bandwidth/)(빨리 바뀌는 신호일수록 넓은 폭이 필요하다), [무선 링크](/Hongs_Blog/studies/computer-communication/wireless-links/)
- 다음: [CDMA](/Hongs_Blog/studies/computer-communication/cdma/)(직접 시퀀스로 여러 사용자를 가르기)

## 확인 문제

<details markdown="1"><summary markdown="span"><b>C1</b> 비트마다 칩 4개를 쓰는 직접 시퀀스다. 약속한 칩열이 1100 1010이고 데이터가 01이다. 실제로 보내는 칩열은? 받는 쪽은 어떻게 데이터를 되찾나?</summary>


**답:** 1100 0101.<br>
**풀이:** 첫 비트 0은 칩을 그대로 두니 1100. 둘째 비트 1은 칩을 뒤집으니 1010이 0101이 된다. 받는 쪽은 받은 1100 0101에 같은 칩열 1100 1010을 다시 XOR해 0000 1111을 얻고, 4개씩 묶어 0, 1로 읽는다.<br>
**흔한 오답:** 칩열 전체를 데이터와 한 번만 XOR하려는 것. 데이터 비트 하나를 칩 4개만큼 늘어놓은 뒤 자리마다 XOR한다.

</details>

<details markdown="1"><summary markdown="span"><b>C2</b> 한 주파수에 몰아 보낼 때는 겹치면 "계속" 통신이 안 되는데, 넓게 펴서 보내면 겹쳐도 "잠깐"만 문제가 되는 이유는?</summary>


**답:** 몰아 보내면 내 신호 전체가 한 자리에 있어, 상대가 그 자리를 쓰는 동안 내 신호가 통째로 겹친다. 펴서 보내면 겹치는 곳이 전체의 일부뿐이다. 주파수 호핑에서는 겹친 칸만 깨지고 다음 칸에서 벗어나며, 직접 시퀀스에서는 깨진 칩이 소수라 나머지 칩의 다수결로 비트를 되살린다.

</details>

<details markdown="1"><summary markdown="span"><b>C3</b> 블루투스와 802.11b 와이파이는 둘 다 확산 스펙트럼을 쓴다. 어느 한 순간에 주파수를 쓰는 모습은 어떻게 다른가?</summary>


**답:** 블루투스(주파수 호핑)는 한 순간에 1 MHz짜리 좁은 채널 하나만 쓰고, 시간이 지나며 채널을 옮긴다. 802.11b(직접 시퀀스)는 비트를 칩 11개로 늘려 매 순간 약 22 MHz의 넓은 폭을 한꺼번에 쓴다.<br>
**흔한 오답:** "둘 다 늘 넓은 폭을 쓴다." 호핑은 오랜 시간을 평균 냈을 때만 넓게 퍼진다.

</details>

[^s1]: [70_spread-spectrum_plot.py](/Hongs_Blog/studies/computer-communication/code/70_spread-spectrum_plot/)가 그렸고, 두 신호의 넓이가 같음을 같은 코드로 확인했다. 실제 스펙트럼 모양이 아니라 넓이와 높이의 관계만 보이는 그림이다.
[^s2]: 두 쌍이 각자 독립으로 채널을 고른다고 가정한 계산이다(실제 블루투스의 호핑 순서는 표준이 정한 계산을 따른다). [70_spread-spectrum_plot.py](/Hongs_Blog/studies/computer-communication/code/70_spread-spectrum_plot/)가 그리고 실험으로 확인했다.
[^s4]: 802.11의 1·2 Mbps 직접 시퀀스가 11칩 바커 코드(+1 −1 +1 +1 −1 +1 +1 +1 −1 −1 −1)를 쓰는 것은 IEEE 802.11 표준을 따랐다. 실제 수신기는 다수결 대신 받은 칩과 코드를 곱해 더하는 방법(상관)을 쓰는데, 칩이 0·1일 때 두 방법은 같은 결과를 낸다.
{% endraw %}
