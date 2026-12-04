---
layout: "note"
title: "CDMA"
display_title: "CDMA (Code Division Multiple Access)"
kind: "concept"
kind_label: "기법"
num: "71"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
aliases: ["CDMA", "Code Division Multiple Access", "코드 분할 다중 접속", "코드 분할 다중화", "Code Division Multiplexing", "칩 코드", "Chip Code", "직교 코드", "Orthogonal Code", "월시 코드", "Walsh Code", "확산 코드"]
description: "시끄러운 파티장에서 여러 쌍이 저마다 다른 언어로 동시에 떠들어도, 각자 자기 언어만 알아듣고 나머지는 웅성거림으로 흘려듣는다. CDMA는 여러 사용자가 시간도 주파수도 나누지 않고 같은 순간 같은 주파수에 한꺼번에 보내되, 사용자마다 다른 짧은 +1·−1 열(코드)을 곱해 신호를…"
prev_url: "/studies/computer-communication/spread-spectrum/"
prev_title: "확산 스펙트럼"
next_url: "/studies/computer-communication/hidden-exposed-node/"
next_title: "숨은 노드와 노출 노드"
math: true
mermaid: false
code_count: 2
code_files: [{"t": "71_cdma_plot.py", "u": "/studies/computer-communication/code/71_cdma_plot/", "r": "그림 생성"}, {"t": "71_cdma_verify.py", "u": "/studies/computer-communication/code/71_cdma_verify/", "r": "검증"}]
permalink: "/studies/computer-communication/cdma/"
---
{% raw %}
<div class="callout callout-summary" markdown="1">
<div class="callout-title callout-title--default" markdown="span">요약</div>

시끄러운 파티장에서 여러 쌍이 저마다 다른 언어로 동시에 떠들어도, 각자 자기 언어만 알아듣고 나머지는 웅성거림으로 흘려듣는다. CDMA는 여러 사용자가 시간도 주파수도 나누지 않고 같은 순간 같은 주파수에 한꺼번에 보내되, 사용자마다 다른 짧은 +1·−1 열(코드)을 곱해 신호를 펴서, 받는 쪽이 자기 코드로 자기 것만 골라내게 한다. 코드끼리 서로 지워지도록 잘 골라야 깨끗이 갈라지고, 모든 사용자의 신호가 같은 박자로 도착해야 한다. 코드가 그렇지 않으면 사용자가 늘수록 남의 신호가 잡음처럼 쌓여 오류가 조금씩 늘어난다.

</div>


## 예시로 보기

여러 휴대폰이 기지국 하나와 동시에 통신하려면 서로의 신호를 구분할 방법이 있어야 한다. 앞에서 두 가지를 봤다. 주파수를 나눠 사용자마다 다른 띠를 주는 방법([주파수 분할 다중화](/Hongs_Blog/studies/computer-communication/frequency-division-multiplexing/))과, 주파수는 다 쓰되 시간을 나눠 차례로 쓰는 방법([시분할 다중화](/Hongs_Blog/studies/computer-communication/time-division-multiplexing/))이다. 시간을 세 칸으로 나누면 세 명만 쓸 수 있다. 네 번째 사람은 자리가 없다.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/71_cdma_fig1.svg" alt="그림" width="718" height="280" loading="lazy">

그림은 시간(가로)과 주파수(세로)를 나눠 쓰는 세 방법이다. 왼쪽 FDMA는 주파수 띠를 셋으로 나눠 사용자 1, 2, 3이 시간 내내 자기 띠만 쓴다. 띠 사이에는 서로 겹치지 않게 비워 둔 틈이 있다. 가운데 TDMA는 시간을 칸으로 나눠 1, 2, 3이 차례로 전체 주파수를 쓴다. 오른쪽 CDMA는 세 사용자가 모두 전체 시간, 전체 주파수를 쓴다. 대신 오른쪽 아래 화살표 방향의 세 번째 축, 코드 축에서 층이 나뉜다. 이름 끝의 MA(multiple access)는 여러 사용자가 한 매체에 접근한다는 뜻이다[^s1].

한꺼번에 보내면 다 섞일 텐데 어떻게 갈라낼까? 칩 4개짜리 작은 예로 따라가 보자[^s2].

1. *비트를 +1과 −1로 바꾼다.* 0은 +1, 1은 −1로 쓴다. 이렇게 바꾸면 [확산 스펙트럼](/Hongs_Blog/studies/computer-communication/spread-spectrum/)의 XOR이 곱셈이 된다. 0 XOR 1 = 1이고 $$(+1) \times (-1) = -1$$이다.
2. *사용자마다 코드를 준다.* A의 코드는 $$(+1, -1, +1, -1)$$, B의 코드는 $$(+1, +1, -1, -1)$$이다. 칩 4개짜리 ±1 열이다.
3. *데이터에 코드를 곱해 보낸다.* A는 첫 비트로 +1, 둘째 비트로 −1을 보낸다. 그래서 첫 비트 시간에는 코드 그대로 $$(+1, -1, +1, -1)$$, 둘째 비트 시간에는 부호를 뒤집은 $$(-1, +1, -1, +1)$$을 보낸다. B는 +1, +1을 보내니 자기 코드를 두 번 그대로 보낸다.
4. *공중에서 더해진다.* 같은 순간의 칩끼리 더해진 신호 $$Z$$가 기지국에 온다. 첫 비트 시간은 $$(+1+1, -1+1, +1-1, -1-1) = (2, 0, 0, -2)$$, 둘째 비트 시간은 $$(-1+1, +1+1, -1-1, +1-1) = (0, 2, -2, 0)$$이다. 이 신호만 보면 A가 무엇을 보냈는지 알 수 없다.
5. *A의 코드를 곱해 더한다.* 기지국은 $$Z$$의 칩마다 A의 코드를 곱하고 4칩을 더한다. 첫 비트 시간은 $$2 \cdot 1 + 0 \cdot (-1) + 0 \cdot 1 + (-2) \cdot (-1) = 4$$이다. 칩 수 4로 나누면 +1이다. 둘째 비트 시간은 $$0 - 2 - 2 + 0 = -4$$, 나누면 −1이다. A가 보낸 +1, −1이 그대로 나왔다.
6. *B의 코드로도 해 본다.* 첫 비트 시간은 $$2 + 0 + 0 + 2 = 4$$, 둘째도 $$0 + 2 + 2 + 0 = 4$$라 +1, +1이다. B가 보낸 그대로다.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/71_cdma_fig2.svg" alt="그림" width="713" height="405" loading="lazy">

그림은 위 계산을 칩 단위 파형으로 그린 것이다. 위에서부터 A가 보내는 칩(파랑), B가 보내는 칩(주황), 공중에서 더해진 신호 $$Z$$(보라), $$Z$$에 A의 코드를 칩마다 곱한 결과(초록)다. 점선 왼쪽이 첫 비트 시간, 오른쪽이 둘째 비트 시간이다. 보라 줄의 +2, 0, 0, −2는 A의 데이터처럼 보이지 않는다. 초록 줄에서 첫 비트 시간의 칩을 더하면 +4, 둘째는 −4다. 이 부호가 A의 데이터다[^s1].

왜 B의 신호가 사라졌을까? 5단계에서 B의 몫만 따로 떼어 보면, B의 코드와 A의 코드를 칩마다 곱해 더한 값 $$1 \cdot 1 + 1 \cdot (-1) + (-1) \cdot 1 + (-1) \cdot (-1) = 0$$이 B의 데이터에 곱해진다. 두 코드가 서로를 지워 없앤다. 아무 사용자의 것도 아닌 코드 $$(+1, -1, -1, +1)$$로 해 보면 첫 비트 시간도 $$2 + 0 + 0 - 2 = 0$$, 둘째도 $$0 - 2 + 2 + 0 = 0$$이라 아무것도 나오지 않는다[^s2].

파티장 비유는 한 군데가 틀어진다. 사람은 다른 언어를 대충 흘려듣지만, CDMA의 코드는 아무거나 다르기만 해서는 안 되고 위처럼 서로 지워지게 수학적으로 골라야 한다. 또 한 사람이 유난히 크게 떠들면 코드가 완벽하지 않은 한 남의 말을 덮는다(아래 '자주 하는 오해')[^s2].

## 정의

### 보내기와 받기

사용자마다 길이 $$M$$짜리 ±1 열(코드, 칩 코드)을 하나씩 준다. 사용자는 비트 하나를 보낼 때 그 비트 값(+1 또는 −1)에 자기 코드를 곱한 칩 $$M$$개를 보낸다. 같은 순간에 보낸 칩들은 공중에서 더해진다. 받는 쪽은 받은 칩 $$M$$개에 원하는 사용자의 코드를 칩마다 곱해 더하고, $$M$$으로 나눈다. 칩마다 곱해 더하는 계산을 내적이라 부른다[^s3].

기호로 쓰면 사용자 $$i$$의 코드는 $$\mathbf{c}_i = (c_{i,1}, \dots, c_{i,M})$$, $$c_{i,m} \in \{+1, -1\}$$이다($$m$$번째 칩 값이 +1 또는 −1이라는 뜻). 한 비트 시간에 사용자 $$i$$가 보내는 값을 $$d_i \in \{+1, -1\}$$이라 하고, 그 시간에 보내지 않으면 $$d_i = 0$$으로 둔다.

$$\mathbf{Z} = \sum_{i} d_i\,\mathbf{c}_i \qquad\qquad \hat{d}_A = \frac{\mathbf{Z} \cdot \mathbf{c}_A}{M} = \frac{1}{M}\sum_{m=1}^{M} Z_m\, c_{A,m}$$


- $$\mathbf{Z}$$: 받는 쪽에 도착한 칩 $$M$$개. 모든 사용자의 칩을 자리마다 더한 것
- $$\hat{d}_A$$(디 햇 A): 받는 쪽이 A의 데이터라고 읽은 값. 부호로 비트를 정한다
- $$\mathbf{Z} \cdot \mathbf{c}_A$$: 내적. 자리마다 곱해 모두 더한 값

왼쪽 식은 "모두의 칩이 더해진다", 오른쪽 식은 "받은 것과 A의 코드를 칩마다 곱해 더하고 칩 수로 나눈다"로 읽는다. 위 예의 첫 비트 시간에 넣으면 $$\mathbf{Z} = (2, 0, 0, -2)$$, $$\mathbf{Z} \cdot \mathbf{c}_A = 4$$, $$\hat{d}_A = 4/4 = +1$$이다.

### 서로 지워지는 코드: 직교

두 코드를 칩마다 곱해 더한 값이 0이면 두 코드가 직교한다고 부른다. 화살표 두 개가 직각을 이루면 내적이 0인 것과 같은 말이다([내적과 노름](/Hongs_Blog/studies/linear-algebra/dot-product/)). 자기 자신과의 내적은 칩마다 $$(\pm 1)^2 = 1$$이라 늘 $$M$$이다.

$$\mathbf{c}_i \cdot \mathbf{c}_j = \begin{cases} M & (i = j) \\ 0 & (i \ne j) \end{cases}$$


<div class="callout callout-theorem" markdown="1">
<div class="callout-title" markdown="span">직교 코드면 정확히 갈라진다</div>

모든 사용자의 코드가 서로 직교하고 모든 사용자의 칩 시점이 맞으면, 받는 쪽은 각 사용자의 데이터를 정확히 되찾는다. $$\hat{d}_A = d_A$$이다.

</div>


증명 전략: 받은 신호를 사용자별 몫으로 나눠 내적하면, A의 몫만 남고 나머지는 직교성 때문에 0이 된다.

<details markdown="1"><summary markdown="span">증명 펼치기</summary>


1. $$\mathbf{Z} \cdot \mathbf{c}_A = \left(\sum_i d_i \mathbf{c}_i\right) \cdot \mathbf{c}_A$$ (받은 신호의 정의)
2. $$= \sum_i d_i \,(\mathbf{c}_i \cdot \mathbf{c}_A)$$ (내적은 덧셈과 상수배에 대해 나눠 계산할 수 있다)
3. $$= d_A\,(\mathbf{c}_A \cdot \mathbf{c}_A) + \sum_{i \ne A} d_i \cdot 0$$ (직교 조건)
4. $$= d_A M$$ (자기 자신과의 내적은 $$M$$)
5. 그래서 $$\hat{d}_A = d_A M / M = d_A$$다.

2단계에서 "칩 시점이 맞는다"는 가정을 썼다. 모든 사용자의 $$m$$번째 칩이 같은 순간에 도착해야 $$\mathbf{Z}$$의 $$m$$번째 자리가 $$\sum_i d_i c_{i,m}$$이 된다. 3단계에서 직교 조건을 썼다. 사용자마다 신호 세기가 달라 $$d_i$$ 대신 $$a_i d_i$$($$a_i > 0$$은 세기)가 들어가도 3단계에서 0이 되는 것은 그대로다. 그래서 직교 코드에서는 세기 차이가 문제가 되지 않는다.

</details>

### 직교 코드는 몇 개까지 만들 수 있나

칩 $$M$$개짜리 코드 가운데 서로 직교하는 것은 많아야 $$M$$개다. 서로 직교하는 0 아닌 벡터들은 서로 독립(어느 것도 나머지의 조합으로 만들 수 없음)이고, 길이 $$M$$짜리 벡터는 서로 독립인 것이 $$M$$개를 넘을 수 없기 때문이다([선형독립](/Hongs_Blog/studies/linear-algebra/linear-independence/))[^s4].

$$M$$이 2의 거듭제곱이면 정확히 $$M$$개를 만드는 방법이 있다. 1칸짜리 표 $$H_1 = (+1)$$에서 시작해, 표를 네 칸으로 복사하되 오른쪽 아래만 부호를 뒤집는다.

$$H_{2M} = \begin{pmatrix} H_M & H_M \\ H_M & -H_M \end{pmatrix}$$


이렇게 만든 표의 가로줄들을 월시(Walsh) 코드라 부른다. 예를 들어 $$H_4$$의 줄은 $$(+1,+1,+1,+1)$$, $$(+1,-1,+1,-1)$$, $$(+1,+1,-1,-1)$$, $$(+1,-1,-1,+1)$$이다. 위 예의 A, B 코드와 "아무의 것도 아닌" 코드가 여기서 나왔다. 아무 두 줄을 골라 내적해도 0이다[^s4].

## 스스로 설명해 보기

1. "$$\sum_i d_i \mathbf{c}_i \cdot \mathbf{c}_A = \sum_i d_i (\mathbf{c}_i \cdot \mathbf{c}_A)$$"
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   내적은 자리마다 곱해 더하는 계산이라, 더한 뒤 곱하든 곱한 뒤 더하든 같다(분배법칙). 상수 $$d_i$$는 밖으로 나온다.
   </details>
2. "다른 사용자의 몫이 0이 된다"
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   코드끼리 직교하면 $$\mathbf{c}_i \cdot \mathbf{c}_A = 0$$이라, $$d_i$$가 무엇이든(세기가 얼마든) 곱이 0이다.
   </details>
3. "$$M$$으로 나눈다"
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   A의 몫은 $$d_A (\mathbf{c}_A \cdot \mathbf{c}_A) = d_A M$$이다. 칩이 ±1이라 제곱이 1이고 $$M$$개를 더해 $$M$$이 된다. 나눠야 원래 값 ±1이 나온다. 부호만 볼 때는 나누지 않아도 된다.
   </details>

- 이 방법의 핵심 아이디어는?
  <details class="inline-fold" markdown="1"><summary markdown="span">답</summary>
  섞인 신호에서 원하는 성분을, 그 성분의 방향(코드)과 내적해서 꺼낸다. 다른 성분들이 그 방향과 직각이면 내적에서 모두 사라진다.
  </details>
- 같은 방법을 쓸 수 있는 다른 상황은?
  <details class="inline-fold" markdown="1"><summary markdown="span">답</summary>
  선형대수에서 직교 기저에 대한 좌표를 내적으로 구하는 것, 신호 및 시스템에서 푸리에 급수의 계수를 신호와 복소지수의 내적으로 구하는 것([이산 시간 푸리에 급수](/Hongs_Blog/studies/signals-and-systems/dt-fourier-series/)). 모두 "직교하는 기준들로 섞인 것을 성분별로 꺼낸다"는 같은 구조다.
  </details>

## 칩 6개짜리 파형 예

칩 6개짜리 무작위 열(키)을 쓰는 예를 파형으로 따라가 보자. A는 1101, B는 0100을 보낸다. 각자 자기 키와 XOR한 칩을 보내고, 두 신호가 더해진 A+B가 도착한다. 받는 쪽은 A+B에 A의 키를 곱하고(그림의 (A+B)×A), 비트 시간마다 더해 쌓는다(적분기 출력). 쌓인 값이 0보다 큰지 작은지로 비트를 정한다(비교기 출력).

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/71_cdma_fig3.svg" alt="그림" width="705" height="433" loading="lazy">

그림은 위에서 아래로 이 과정을 따라간다. 여기서는 1을 위(+1), 0을 아래(−1)로 그렸다. 맨 위 글씨가 비트 시간마다 A와 B가 보낸 비트다. 파랑과 주황이 두 사용자가 키와 XOR해 보낸 칩, 보라가 둘이 더해진 신호, 회색이 받는 쪽이 아는 A의 키, 초록이 보라와 회색을 칩마다 곱한 값이다. 노랑 선은 초록 값을 비트 시간 안에서 왼쪽부터 더해 간 합이고, 끝값이 −8, −6, +8, −4다. 맨 아래 숫자가 그 부호로 정한 비트다[^s1].

비교기 출력은 0010으로, 보낸 1101과 정반대다. 이것은 오류가 아니다. 파형을 1은 위(+1), 0은 아래(−1)로 그리면, XOR한 결과의 부호는 두 값을 곱한 것의 반대가 된다. 그래서 키를 곱해 더한 값의 부호도 뒤집혀 나온다. 뒤집으면 1101이다. 앞의 예처럼 0을 +1, 1을 −1로 쓰면 뒤집을 필요가 없다.

이 예의 키는 무작위라 서로 직교하지 않는다. 그래서 B의 몫이 0으로 사라지지 않는다. 비트 시간마다 B가 남긴 몫은 −2, 0, +2, +2다. 그래도 A의 몫이 ±6이라 합의 부호는 A의 데이터를 따른다. 키를 모르는 수신기가 엉뚱한 키로 같은 계산을 하면 0 근처에서 오르내리는 값만 얻는다. "틀린 키는 잡음 같은 출력을 낸다(Wrong Key yields noisy output)"는 말이 이것이다.

<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 두 사용자 예의 $$\mathbf{Z} = (2,0,0,-2,0,2,-2,0)$$과 복원값, 아무의 것도 아닌 코드로 0, 월시 코드 길이 4·8·16·64에서 무작위 데이터 전부 복원, 4칩 ±1 코드 중 서로 직교하는 것이 최대 4개(전수 탐색), 직교하지 않는 코드의 반례, 세기가 달라도 직교 코드는 간섭 없음, 칩이 한 칸 어긋나면 직교가 깨짐, 무작위 코드에서 사용자 수에 따른 오류율, 6칩 파형 예의 비교기 출력 0010과 B의 몫 −2·0·2·2 — [71_cdma_verify.py](/Hongs_Blog/studies/computer-communication/code/71_cdma_verify/). 그림 2·3의 값 — [71_cdma_plot.py](/Hongs_Blog/studies/computer-communication/code/71_cdma_plot/). 정확히 갈라진다는 정리는 위의 증명으로 보였고, 나머지는 실험으로 확인했다.</div>

</div>


## 예제

**예제 1 · 세 사용자.** 칩 4개짜리 코드 $$\mathbf{c}_A = (+1,-1,+1,-1)$$, $$\mathbf{c}_B = (+1,+1,-1,-1)$$, $$\mathbf{c}_C = (+1,-1,-1,+1)$$이다. A는 +1, B는 −1, C는 +1을 보낸다[^s6].

1. *곱해서 펴기:* A는 $$(1,-1,1,-1)$$, B는 $$(-1,-1,1,1)$$, C는 $$(1,-1,-1,1)$$을 보낸다.
2. *더하기:* $$\mathbf{Z} = (1-1+1,\ -1-1-1,\ 1+1-1,\ -1+1+1) = (1, -3, 1, 1)$$.
3. *A 꺼내기:* $$\mathbf{Z} \cdot \mathbf{c}_A = 1 + 3 + 1 - 1 = 4$$, 나누면 +1.
4. *C 꺼내기:* $$\mathbf{Z} \cdot \mathbf{c}_C = 1 + 3 - 1 + 1 = 4$$, 나누면 +1.

**예제 2 · 직교하지 않는 코드(반례).** 코드를 $$(+1,+1,+1,+1)$$, $$(+1,+1,+1,-1)$$, $$(+1,+1,-1,+1)$$로 고르면, 셋은 서로 다르지만 첫째와 둘째의 내적이 $$1+1+1-1 = 2$$로 0이 아니다. A가 +1, B가 −1, C가 −1을 보내면 $$\mathbf{Z} = (-1, -1, 1, 1)$$이고 A의 코드로 꺼낸 값은 $$(-1-1+1+1)/4 = 0$$이다. A가 +1을 보냈는데 받는 쪽은 +1인지 −1인지 정할 수 없다. 직교 가정을 빼면 정리가 깨진다[^s6].

**예제 3 · 칩 시점이 어긋나면(반례).** B의 칩이 한 칸 늦게 도착해 B의 코드가 $$(+1,+1,-1,-1)$$ 대신 $$(-1,+1,+1,-1)$$처럼 받아진다고 하자. 이것은 C의 코드에 −1을 곱한 것과 같아, C의 코드와의 내적이 −4다. C의 수신기는 B를 C로 착각해 엉뚱한 값을 읽는다. 그래서 CDMA는 칩 시점을 맞추는 일(동기화)이 꼭 필요하다[^s6].

**경계 사례.** 아무도 보내지 않으면 $$\mathbf{Z}$$가 모두 0이라 모든 수신기가 0을 읽는다. 사용자가 한 명이면 CDMA는 확산 스펙트럼의 직접 시퀀스와 같다.

## 활용

- **이동통신.** 한국의 2세대 휴대폰(IS-95)과 3세대 W-CDMA가 CDMA를 썼다([이동통신](/Hongs_Blog/studies/computer-communication/cellular-networks/)). GPS 위성들도 같은 주파수에 저마다 다른 코드로 신호를 보낸다[^s7].
- **사용자 수.** 시간을 칸으로 나누는 방식은 칸 수만큼만 받는다. 코드를 잘 설계하면 그보다 많은 사용자가 같이 써도 구분된다. 그래서 같은 주파수로 더 많은 사용자를 받을 수 있어 CDMA가 주목받았다. 다만 서로 직교하는 코드만 쓰면 칩 $$M$$개로 $$M$$명이 한계라, 같은 칩 속도의 시분할과 같다. 그 이상은 직교하지 않는 코드를 쓰고, 사용자가 늘수록 오류가 조금씩 느는 것을 받아들인다. 칩 64개 무작위 코드로 실험하면 사용자 16명일 때 비트 오류가 약 2%, 64명일 때 약 16%다. 실제 시스템은 오류 정정 부호, 말하지 않는 사용자의 몫을 다른 사용자가 쓰는 효과, 이웃 셀이 같은 주파수를 다시 쓰는 효과로 용량을 늘린다[^s7].
- **세기 맞추기.** 직교하지 않는 코드에서는 가까운 휴대폰의 강한 신호가 먼 휴대폰의 약한 신호를 덮는다(멀고 가까움 문제). 그래서 기지국은 휴대폰마다 보내는 세기를 계속 조절해 도착하는 세기를 맞춘다[^s7].
- **흔한 실수.** 비트를 ±1로 바꾸는 규칙을 섞는 것(결과가 통째로 뒤집힌다). 내적한 뒤 칩 수로 나누는 것을 잊는 것. 다른 사용자의 코드와 섞여 들어온 신호에서 XOR로 바로 되돌리려는 것(더해진 신호는 0·1이 아니라 −2, 0, 2 같은 값이다).
- 연습: [CDMA 예제 사다리](/Hongs_Blog/studies/computer-communication/cdma-ladder/)

## 연결

- 선수: [확산 스펙트럼](/Hongs_Blog/studies/computer-communication/spread-spectrum/)(직접 시퀀스, 칩), [시분할 다중화](/Hongs_Blog/studies/computer-communication/time-division-multiplexing/), [주파수 분할 다중화](/Hongs_Blog/studies/computer-communication/frequency-division-multiplexing/)
- 관련: [다중화](/Hongs_Blog/studies/computer-communication/multiplexing/)(시간·주파수·코드로 나누는 축), [이동통신](/Hongs_Blog/studies/computer-communication/cellular-networks/)(W-CDMA)
- 다른 과목: 받는 쪽의 $$\hat{d}_A = (\mathbf{Z} \cdot \mathbf{c}_A) / (\mathbf{c}_A \cdot \mathbf{c}_A)$$는 선형대수에서 벡터 $$\mathbf{Z}$$를 $$\mathbf{c}_A$$ 방향으로 내린 그림자(직교 사영)의 길이 비율 $$\hat{x} = (\mathbf{a} \cdot \mathbf{b}) / (\mathbf{a} \cdot \mathbf{a})$$와 같은 식이다([직교성과 직교 사영](/Hongs_Blog/studies/linear-algebra/orthogonal-projection/)). 직교 코드가 $$M$$개를 넘지 못하는 까닭은 [선형독립](/Hongs_Blog/studies/linear-algebra/linear-independence/)이다. 신호 및 시스템의 [이산 시간 푸리에 급수](/Hongs_Blog/studies/signals-and-systems/dt-fourier-series/)도 서로 직교하는 복소지수와의 내적으로 계수를 꺼낸다.

## 자주 하는 오해

<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"여러 신호가 공중에서 더해지면 섞여서 원래 데이터를 꺼낼 수 없다"</div>

틀렸다. 더해진 $$\mathbf{Z} = (2, 0, 0, -2)$$만 보면 그렇게 보인다. 하지만 더하기는 정보를 지우지 않는다. 코드끼리 직교하면, 받은 신호에 A의 코드를 곱해 더할 때 A의 몫만 남고 다른 사용자의 몫은 정확히 0이 된다. 위 예에서 A의 +1, −1과 B의 +1, +1이 모두 그대로 나왔다.

</div>


<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"사용자마다 코드가 서로 다르기만 하면 된다"</div>

틀렸다. 서로 다른 코드라도 내적이 0이 아니면 남의 몫이 남는다. $$(+1,+1,+1,+1)$$, $$(+1,+1,+1,-1)$$, $$(+1,+1,-1,+1)$$은 모두 다르지만, A가 +1을 보냈을 때 A의 수신기가 0을 읽어 판정할 수 없다(예제 2). 첫째와 둘째 코드를 쓰는 두 사용자뿐이어도, A가 B보다 세 배 세게 들어오면, B가 −1을 보냈는데 B의 수신기가 +0.5를 읽어 +1로 잘못 판정한다. 코드는 서로 직교하게, 또는 내적이 작도록 골라야 한다.

</div>


<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"CDMA는 사용자를 얼마든지 늘릴 수 있다"</div>

틀렸다. 칩 $$M$$개짜리 코드 가운데 서로 직교하는 것은 많아야 $$M$$개라, 깨끗이 가를 수 있는 사용자는 $$M$$명이다. 그보다 많으면 직교하지 않는 코드를 써야 하고, 남의 신호가 잡음처럼 쌓여 오류가 는다. 칩 64개 무작위 코드에서 사용자 4명이면 오류가 거의 없지만 128명이면 약 24%다. 한계가 딱 끊기지 않고 서서히 나빠질 뿐이다.

</div>


## 확인 문제

<details markdown="1"><summary markdown="span"><b>C1</b> CDMA에서 사용자 $$i$$가 보내는 칩, 받는 쪽에 도착하는 신호, 받는 쪽이 A의 데이터를 꺼내는 식을 쓰라.</summary>


**답:** 사용자 $$i$$는 $$d_i \mathbf{c}_i$$를 보낸다($$d_i$$는 ±1, $$\mathbf{c}_i$$는 칩 $$M$$개짜리 ±1 코드). 도착 신호는 $$\mathbf{Z} = \sum_i d_i \mathbf{c}_i$$. A의 데이터는 $$\hat{d}_A = (\mathbf{Z} \cdot \mathbf{c}_A) / M$$이고 그 부호로 비트를 정한다.<br>
**흔한 오답:** 받는 쪽이 $$\mathbf{Z}$$와 A의 코드를 XOR한다고 쓰는 것. $$\mathbf{Z}$$는 −2, 0, 2 같은 값이라 XOR할 수 없고, 칩마다 곱해 더해야 한다.

</details>

<details markdown="1"><summary markdown="span"><b>C2</b> 코드가 $$\mathbf{c}_A = (+1,-1,+1,-1)$$, $$\mathbf{c}_B = (+1,+1,-1,-1)$$, $$\mathbf{c}_C = (+1,-1,-1,+1)$$이다. 받은 신호가 $$\mathbf{Z} = (1, -3, 1, 1)$$일 때 B가 보낸 값은?</summary>


**답:** −1.<br>
**풀이:** $$\mathbf{Z} \cdot \mathbf{c}_B = 1 \cdot 1 + (-3) \cdot 1 + 1 \cdot (-1) + 1 \cdot (-1) = -4$$, 칩 수 4로 나누면 −1이다. 0을 +1, 1을 −1로 쓰기로 했다면 비트 1이다.

</details>

<details markdown="1"><summary markdown="span"><b>C3</b> 증명에서 "$$\sum_i d_i (\mathbf{c}_i \cdot \mathbf{c}_A) = d_A M$$"이 되는 데 쓰인 가정 두 가지는?</summary>


**답:** (1) 다른 사용자의 코드가 A의 코드와 직교한다($$i \ne A$$면 $$\mathbf{c}_i \cdot \mathbf{c}_A = 0$$). (2) 칩 값이 ±1이라 $$\mathbf{c}_A \cdot \mathbf{c}_A = M$$이다. 그 앞 단계에서 모든 사용자의 칩 시점이 맞는다는 가정도 쓴다.<br>
**이유:** (1)이 없으면 남의 몫 $$d_i (\mathbf{c}_i \cdot \mathbf{c}_A)$$가 남는다(예제 2). 칩이 ±1이 아니면 $$M$$으로 나눠도 ±1이 나오지 않는다.

</details>

<details markdown="1"><summary markdown="span"><b>C4</b> 칩 2개짜리 코드 두 개로, 두 사용자가 동시에 보내면 한 사용자의 데이터를 판정할 수 없게 되는 예를 만들라.</summary>


**답:** 예: $$\mathbf{c}_A = (+1, +1)$$, $$\mathbf{c}_B = (-1, -1)$$이고 A와 B가 모두 +1을 보낸다. $$\mathbf{Z} = (1-1,\ 1-1) = (0, 0)$$이라 A의 코드로 꺼낸 값이 $$0/2 = 0$$이다. 두 코드는 서로 다르지만 판정할 수 없다. $$\mathbf{c}_A = (+1,+1)$$, $$\mathbf{c}_B = (+1,-1)$$처럼 직교하게 고르면 이런 일이 없다.<br>
**이유:** 두 코드의 내적이 0이 아니면(여기서는 −2) B의 몫이 A의 몫을 지울 수 있다.

</details>

<details markdown="1"><summary markdown="span"><b>C5</b> 그림 3에서 첫 비트 시간의 A+B는 $$(-2, 2, 0, 0, -2, 2)$$이고 A의 키는 $$(+1, -1, -1, +1, +1, -1)$$이다(1을 +1로 그림). 노랑 선의 끝값 −8이 식 $$\sum_{m=1}^{6} Z_m c_{A,m}$$과 같음을 보이고, 이 −8을 A의 몫과 B의 몫으로 나누라.</summary>


**답:** 칩마다 곱하면 $$(-2, -2, 0, 0, -2, -2)$$이고 더하면 −8이다. 초록 줄이 칩마다 곱한 값, 노랑 선이 그것을 왼쪽부터 더해 간 합이라 끝값이 식의 값이다. A의 몫은 −6, B의 몫은 −2다.<br>
**이유:** A의 칩은 키와 XOR한 값이라, 1을 +1로 그리면 A의 칩에 키를 곱한 값이 칩마다 같은 부호(A가 1을 보냈으니 −1)가 되어 6칩 합이 −6이다. 남은 −2는 B의 칩과 A의 키를 곱해 더한 값이다. 무작위 키라 0이 아니지만 6보다 작아 부호를 바꾸지 못한다.

</details>

[^s1]: 그림 1의 코드 축 화살표는 보탠 것이다. 셋 다 [71_cdma_plot.py](/Hongs_Blog/studies/computer-communication/code/71_cdma_plot/)가 그렸고, 그림 2와 그림 3의 값(쌓은 합 −8, −6, +8, −4와 판정 0010)을 같은 코드로 확인했다.
[^s2]: 계산 방식은 Kurose & Ross, *Computer Networking: A Top-Down Approach*, 7장의 CDMA 절(데이터 ±1과 코드를 곱해 보내고, 받은 신호와 코드의 곱을 칩 수로 나눠 꺼냄)을 따랐다.
[^s3]: Kurose & Ross 7장의 식을 바탕으로 했다.
[^s4]: 월시-아다마르 행렬은 표준 구성이며, 길이 4·8·16·64에서 행끼리 직교하는 것과 4칩에서 최대 4개인 것을 검증 코드로 확인했다.
[^s6]: 모두 검증 코드로 확인했다.
[^s7]: 오류율은 검증 코드의 실험값이다(오류 정정 없이, 세기가 같다고 가정). 용량을 늘리는 효과는 Gilhousen 외, "On the capacity of a cellular CDMA system", IEEE Transactions on Vehicular Technology, 1991을 따랐다.
{% endraw %}
