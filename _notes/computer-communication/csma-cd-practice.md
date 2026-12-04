---
layout: "note"
title: "CSMA/CD 계산 연습"
display_title: "CSMA/CD 계산 연습"
kind: "practice"
kind_label: "연습"
num: "66"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
description: "사용 개념: CSMA/CD, MAC 주소와 이더넷 프레임, 소요시간"
prev_url: "/studies/computer-communication/sliding-window-check/"
prev_title: "슬라이딩 윈도우 동작 점검 연습"
next_url: "/studies/computer-communication/cdma-ladder/"
next_title: "CDMA 예제 사다리"
math: true
mermaid: false
code_count: 4
code_files: [{"t": "66_csma-cd-practice_p3.py", "u": "/studies/computer-communication/code/66_csma-cd-practice_p3/", "r": "문제 3 풀이"}, {"t": "66_csma-cd-practice_p5.py", "u": "/studies/computer-communication/code/66_csma-cd-practice_p5/", "r": "문제 5 풀이"}, {"t": "66_csma-cd-practice_p6.py", "u": "/studies/computer-communication/code/66_csma-cd-practice_p6/", "r": "문제 6 풀이"}, {"t": "66_csma-cd-practice_plot.py", "u": "/studies/computer-communication/code/66_csma-cd-practice_plot/", "r": "그림 생성"}]
permalink: "/studies/computer-communication/csma-cd-practice/"
---
{% raw %}
사용 개념: [CSMA/CD](/Hongs_Blog/studies/computer-communication/csma-cd/), [MAC 주소와 이더넷 프레임](/Hongs_Blog/studies/computer-communication/ethernet-frame/), [소요시간](/Hongs_Blog/studies/computer-communication/latency/)

CSMA/CD 계산은 거의 다 세 가지 시간을 맞대어 보는 일이다.

- **전파 시간:** 신호가 선의 한쪽 끝에서 다른 쪽 끝까지 가는 시간. 거리 ÷ 신호 속도다.
- **싣는 시간:** 프레임의 비트를 모두 선에 내보내는 시간. 비트 수 ÷ 전송률이다.
- **백오프 시간:** 충돌 뒤 기다리는 시간. 고른 수 $$k$$ × 51.2 μs다.

문제를 읽으면 먼저 "누가 언제 무엇을 알게 되나"를 시간축 위에 적는다. 따로 말이 없으면 신호 속도는 $$2 \times 10^8$$ m/s(빛의 3분의 2쯤), 잼 신호는 32비트로 잡고, 중계기 지연은 무시한다[^s1].

## 문제 1 · 최소 프레임과 네트워크 길이

(가) 100 Mbps 이더넷에서 가장 먼 두 랜카드 사이가 200 m다. 충돌을 놓치지 않으려면 프레임은 적어도 몇 비트(몇 바이트)여야 하나?
(나) 1 Gbps 이더넷이 최소 프레임 512비트를 그대로 쓰면, 가장 먼 두 랜카드 사이는 몇 m까지 될까?
(다) (나)에서 최소 프레임을 4,096비트로 늘리면 몇 m까지 될까?

풀이 전략: 보내는 쪽이 충돌을 들으려면 최악의 경우 왕복 시간 동안 계속 보내고 있어야 한다. 그래서 "싣는 시간 ≥ 왕복 시간"을 세우고, 모르는 쪽(비트 수 또는 거리)에 대해 푼다. 식으로는 $$L \ge 2d \cdot R$$이다. $$L$$은 최소 프레임 비트 수, $$d$$는 편도 전파 시간, $$R$$은 전송률이다.

<details class="answer-fold" markdown="1"><summary markdown="span">답</summary>

(가)
1. *편도 시간:* $$200 \div (2 \times 10^8) = 1$$ μs.
2. *왕복 시간:* 2 μs.
3. *그동안 내보내는 비트:* $$2 \times 10^{-6} \times 10^8 = 200$$비트, 25바이트다.<br>
(나)
1. *싣는 시간:* $$512 \div 10^9 = 0.512$$ μs. 이것이 왕복 시간의 상한이다.
2. *편도 시간:* 0.256 μs.
3. *거리:* $$0.256 \times 10^{-6} \times 2 \times 10^8 = 51.2$$ m. 방 하나를 겨우 잇는 길이다.<br>
(다) 비트 수가 8배라 싣는 시간도 4.096 μs로 8배다. 거리도 8배인 409.6 m다.<br>
흔한 실수: 왕복이 아니라 편도 시간으로 계산해 거리를 두 배로 잡는 것. 충돌 소식은 상대에게 갔다가 되돌아와야 들린다.

</details>


변형: 10 Mbps에서 512비트면 순수 전파만으로는 몇 m까지 될까? 실제 규격이 2,500 m인 까닭은?

<details class="answer-fold" markdown="1"><summary markdown="span">답</summary>

$$51.2 \div 2 = 25.6$$ μs 동안 신호는 $$25.6 \times 10^{-6} \times 2 \times 10^8 = 5{,}120$$ m를 간다. 실제로는 중계기 4개와 랜카드가 신호를 처리하는 시간, 잼을 보내는 시간까지 51.2 μs 안에 들어가야 해서 2,500 m로 짧게 정했다.

</details>


<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 문제 1의 200비트, 51.2 m, 409.6 m, 5,120 m — [66_csma-cd-practice_plot.py](/Hongs_Blog/studies/computer-communication/code/66_csma-cd-practice_plot/)</div>

</div>


## 문제 2 · 충돌을 아는 시각

길이 1 km 버스의 양 끝에 A와 B가 있다(10 Mbps). A가 0 μs에 보내기 시작한다. B는 4 μs에 선이 비었다고 듣고 보내기 시작한다.

(가) B가 충돌을 아는 시각과, 그때까지 B가 보낸 비트 수는?
(나) A가 충돌을 아는 시각과, 그때까지 A가 보낸 비트 수는?
(다) A의 프레임이 72비트뿐이었다면 어떻게 되나?

풀이 전략: 각자 "상대의 첫 비트가 내 자리에 닿는 순간" 충돌을 안다. 상대가 보내기 시작한 시각에 편도 시간을 더하면 된다.

<details class="answer-fold" markdown="1"><summary markdown="span">답</summary>

1. *편도 시간:* $$1000 \div (2 \times 10^8) = 5$$ μs.
2. *B가 아는 때:* A의 첫 비트가 B에 닿는 5 μs. B는 4~5 μs의 1 μs 동안 10비트를 보냈다.
3. *A가 아는 때:* B의 첫 비트가 A에 닿는 $$4 + 5 = 9$$ μs. A는 9 μs 동안 90비트를 보냈다.
4. *72비트 프레임:* A는 7.2 μs에 이미 다 보냈다. 9 μs에 B의 신호가 와도 A는 더 이상 듣고 있지 않다. A는 충돌을 모르고 성공한 줄 안다. 이 버스에는 왕복 10 μs 동안 보낼 100비트 이상의 프레임이 필요하다.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/66_csma-cd-practice_fig1.svg" alt="그림" width="572" height="330" loading="lazy">

가로는 선 위의 위치, 세로는 시간이고 아래로 갈수록 나중이다. 파란 선은 0 μs에 A를 떠난 첫 비트가 5 μs에 B에 닿는 길이다. 주황 선은 4 μs에 B를 떠난 첫 비트가 9 μs에 A에 닿는 길이다. 왼쪽 아래의 초록 눈금(7.2 μs)이 파란 점(9 μs)보다 위에 있으면, A는 충돌 소식이 오기 전에 보내기를 끝낸 것이다[^s2].

</details>


변형: B가 4 μs 대신 0 μs에 보내기 시작하면, 두 랜카드가 충돌을 아는 시각은? 어느 경우가 A에게 최악인가?

<details class="answer-fold" markdown="1"><summary markdown="span">답</summary>

둘 다 상대의 첫 비트가 닿는 5 μs에 안다. B가 늦게 시작할수록 B의 신호가 A에 늦게 닿는다. 그래서 A의 신호가 B에 닿기 직전(5 μs 직전)에 B가 보낼 때가 최악이다. 그때 A는 거의 왕복 10 μs를 기다려야 충돌을 안다.

</details>


<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 5 μs와 10비트, 9 μs와 90비트, 72비트 프레임이 7.2 μs에 끝나 9 μs보다 이르다는 것, 필요한 최소 100비트 — [66_csma-cd-practice_plot.py](/Hongs_Blog/studies/computer-communication/code/66_csma-cd-practice_plot/)</div>

</div>


## 문제 3 · 백오프 대기 범위

(가) 세 번째 충돌 뒤 랜카드가 고를 수 있는 $$k$$는 무엇이고, 가장 오래 기다리면 몇 μs인가?
(나) 열두 번째 충돌 뒤라면?
(다) 두 랜카드만 경쟁한다. 첫 충돌 뒤 다시 부딪히고, 그 뒤에 또 부딪혀 세 번째 충돌에 이를 확률은?

풀이 전략: $$n$$번째 충돌 뒤에는 $$k$$를 0부터 $$2^n - 1$$까지에서 하나 고른다. $$n$$이 10을 넘으면 범위는 0~1023에서 더 넓어지지 않는다. 두 랜카드가 같은 $$k$$를 고를 때만 다시 부딪힌다고 본다(다른 $$k$$를 고르면 먼저 깬 쪽이 보내고, 늦은 쪽은 캐리어를 듣고 기다린다).

<details class="answer-fold" markdown="1"><summary markdown="span">답</summary>

(가) $$k \in \{0, 1, \dots, 7\}$$. 가장 오래 기다리면 $$7 \times 51.2 = 358.4$$ μs.<br>
(나) $$\min(12, 10) = 10$$이라 $$k \in \{0, \dots, 1023\}$$. 가장 오래 기다리면 $$1023 \times 51.2 = 52{,}377.6$$ μs, 약 0.05초다.<br>
(다)
1. *첫 충돌 뒤:* 둘 다 $$\{0, 1\}$$에서 고른다. 4가지 짝 중 같은 것은 (0,0), (1,1)의 2가지라 확률 $$1/2$$.
2. *둘째 충돌 뒤:* 둘 다 $$\{0, 1, 2, 3\}$$에서 고른다. 16가지 중 같은 것은 4가지라 $$1/4$$.
3. *곱하기:* 두 번 연달아 일어나야 하니 $$1/2 \times 1/4 = 1/8$$이다. 여덟 번 중 한 번꼴이다.<br>
흔한 실수: (나)에서 $$2^{12} - 1 = 4095$$를 쓰는 것. 범위는 10번째 충돌에서 멈춘다.

</details>


변형: 네 번째 충돌까지 갈 확률은?

<details class="answer-fold" markdown="1"><summary markdown="span">답</summary>

세 번째 충돌 뒤 $$\{0, \dots, 7\}$$에서 같은 수를 고를 확률 $$1/8$$을 한 번 더 곱해 $$1/8 \times 1/8 = 1/64$$이다. 충돌할수록 다시 부딪힐 확률이 빠르게 줄어든다.

</details>


<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 모든 $$k$$ 짝을 세어 $$1/2$$, $$1/4$$, $$1/8$$, $$1/64$$를 확인, 358.4 μs와 52,377.6 μs — [66_csma-cd-practice_p3.py](/Hongs_Blog/studies/computer-communication/code/66_csma-cd-practice_p3/)</div>

</div>


## 문제 4 · 충돌 감지로 아끼는 시간

10 Mbps 이더넷에서 충돌이 한 번 났다. 충돌 감지(CD)가 없으면 랜카드는 프레임을 끝까지 보낸다. CD가 있으면 늦어도 51.2 μs 안에 알아채고 잼 32비트를 보낸 뒤 멈춘다.

(가) 1500바이트 데이터 프레임일 때, CD가 있을 때와 없을 때 선을 헛되이 쓰는 최대 시간을 비교하라.
(나) 64바이트짜리 가장 짧은 프레임일 때는?

풀이 전략: CD가 없으면 손해는 싣는 시간 전체다. CD가 있으면 손해의 상한은 "알아채는 데 걸리는 최대 시간 + 잼 시간"이다. 둘 중 작은 쪽이 실제 손해다.

<details class="answer-fold" markdown="1"><summary markdown="span">답</summary>

(가)
1. *CD 없음:* $$1500 \times 8 \div 10^7 = 1{,}200$$ μs.
2. *CD 있음:* $$51.2 + 32 \div 10^7 \times 10^6 = 51.2 + 3.2 = 54.4$$ μs.
3. *비교:* 약 22분의 1이고, 1,145.6 μs를 아낀다.<br>
(나) 64바이트는 $$512 \div 10^7 = 51.2$$ μs면 다 나간다. CD가 없어도 손해는 51.2 μs다. 이 경우 CD로 아낄 것이 거의 없다. CD의 이득은 프레임이 길수록 커진다.

</details>


변형: CD는 충돌이 일어나는 횟수를 줄이나?

<details class="answer-fold" markdown="1"><summary markdown="span">답</summary>

아니다. CD는 충돌이 일어난 뒤에야 작동한다. 줄이는 것은 충돌 한 번의 손해다. 충돌 횟수를 줄이는 것은 지수 백오프다.

</details>


<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 1,200 μs, 54.4 μs, 약 22.1배, 64바이트의 51.2 μs — [66_csma-cd-practice_plot.py](/Hongs_Blog/studies/computer-communication/code/66_csma-cd-practice_plot/)</div>

</div>


## 문제 5 · 포기하기까지 기다리는 시간

랜카드는 16번 시도해서 모두 충돌하면 포기한다. 1~15번째 충돌 뒤마다 백오프한다. 매번 가장 큰 $$k$$를 고른다면, 포기하기까지 백오프로만 기다리는 시간은 모두 몇 μs인가? $$k$$를 고르게 무작위로 뽑을 때의 평균은?

풀이 전략: 충돌 횟수별 최대 $$k$$를 표로 적고 더한다. 10번째까지는 $$2^n - 1$$이 두 배씩 자라고, 11번째부터는 1023에 머문다[^s3].

<details class="answer-fold" markdown="1"><summary markdown="span">답</summary>

1. *1~10번째:* $$(2-1) + (4-1) + \dots + (1024-1) = (2 + 4 + \dots + 1024) - 10 = 2046 - 10 = 2036$$칸.
2. *11~15번째:* $$5 \times 1023 = 5115$$칸.
3. *합:* $$2036 + 5115 = 7151$$칸. 시간으로는 $$7151 \times 51.2 = 366{,}131.2$$ μs, 약 0.37초다.
4. *평균:* $$\{0, \dots, m-1\}$$에서 고르게 뽑으면 평균은 $$(m-1)/2$$다. 그래서 평균 합은 최대 합의 절반인 3,575.5칸, 183,065.6 μs다.

</details>


변형: 범위를 1024에서 멈추지 않고 계속 두 배로 늘린다면, 15번째 충돌 뒤 한 번의 최대 대기는?

<details class="answer-fold" markdown="1"><summary markdown="span">답</summary>

$$(2^{15} - 1) \times 51.2 = 32{,}767 \times 51.2 = 1{,}677{,}670.4$$ μs, 약 1.7초다. 한 번 기다리는 데만 1초가 넘게 걸린다. 범위에 상한을 두는 까닭이다.

</details>


<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 2036, 5115, 7151칸, 366,131.2 μs, 평균 183,065.6 μs, 변형 1,677,670.4 μs — [66_csma-cd-practice_p5.py](/Hongs_Blog/studies/computer-communication/code/66_csma-cd-practice_p5/)</div>

</div>


## 문제 6 · 셋이 겨루는 칸 추적

시간을 51.2 μs짜리 칸으로 나눈다. 칸이 시작될 때 선이 비어 있으면 보낼 것이 있는 랜카드가 모두 보낸다. 둘 이상이면 충돌이고, 충돌과 잼이 그 칸을 쓴다. $$k$$칸 백오프는 충돌한 칸 다음부터 센다. 선이 바쁘면 비는 칸에 곧바로 보낸다. 프레임 하나는 2칸을 차지한다[^s4].

A, B, C가 모두 칸 0에 보낼 프레임이 생긴다. 고르는 $$k$$는 다음과 같다.

| 랜카드 | 첫 충돌 뒤 | 둘째 충돌 뒤 |
|---|---|---|
| A | 1 | 3 |
| B | 0 | — |
| C | 1 | 1 |

(가) 칸 0과 칸 1에서 무슨 일이 일어나나?
(나) A와 C는 언제 다시 부딪히나?
(다) 세 랜카드가 각각 몇 칸부터 몇 칸까지 선을 쓰나? 선이 아무도 안 쓰고 비는 칸은?

풀이 전략: 칸마다 "준비된 랜카드 목록"을 적고, 한 명이면 성공, 둘 이상이면 충돌로 처리한다. 백오프한 랜카드가 준비되는 칸은 "충돌한 칸 + 1 + $$k$$"다. 준비된 칸에 선이 바쁘면 비는 칸까지 미룬다.

<details class="answer-fold" markdown="1"><summary markdown="span">답</summary>

1. *칸 0:* 셋 다 보내 충돌한다. A, C는 $$k = 1$$로 칸 2에, B는 $$k = 0$$으로 칸 1에 준비된다.
2. *칸 1:* B 혼자라 성공. B는 칸 1~2를 쓰고 칸 3에 끝난다.
3. *칸 2:* A, C가 준비되지만 선이 바쁘다. 비는 칸 3까지 기다린다.
4. *칸 3:* A와 C가 함께 들어가 두 번째 충돌이 난다. 기다리던 둘이 1-persistent로 같은 칸에 들어가니 반드시 부딪힌다.
5. *둘째 백오프:* C는 $$k = 1$$로 칸 5, A는 $$k = 3$$으로 칸 7에 준비된다.
6. *칸 4:* 아무도 준비되지 않아 선이 빈다.
7. *칸 5~8:* C가 칸 5~6, A가 칸 7~8을 쓴다.<br>
정리: B는 칸 1~2, C는 칸 5~6, A는 칸 7~8. 빈 칸은 칸 4 하나다. 칸 0부터 차례로 적으면 충돌(ABC), B, B, 충돌(AC), 빔, C, C, A, A다.

</details>


변형: 둘째 충돌 뒤 A도 $$k = 1$$을 고르면?

<details class="answer-fold" markdown="1"><summary markdown="span">답</summary>

A와 C가 둘 다 칸 5에 준비되어 세 번째로 충돌한다. 이제 둘은 $$\{0, \dots, 7\}$$에서 다시 고른다.

</details>


<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 칸 단위 시뮬레이터로 추적과 변형을 재현 — [66_csma-cd-practice_p6.py](/Hongs_Blog/studies/computer-communication/code/66_csma-cd-practice_p6/)</div>

</div>


[^s1]: 신호 속도 $$2 \times 10^8$$ m/s와 잼 32비트는 Peterson & Davie, *Computer Networks: A Systems Approach*, 2.6절에 따른다.
[^s2]: [66_csma-cd-practice_plot.py](/Hongs_Blog/studies/computer-communication/code/66_csma-cd-practice_plot/)가 그렸다.
[^s3]: IEEE 802.3과 Peterson & Davie 2.6절에 따른다.
[^s4]: 칸 단위 모형은 [CSMA/CD](/Hongs_Blog/studies/computer-communication/csma-cd/) 문서의 실행 추적과 같은 단순화다. 실제 이더넷에서 백오프는 잼을 보낸 뒤부터 센다.
{% endraw %}
