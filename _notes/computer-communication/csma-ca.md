---
layout: "note"
title: "CSMA/CA와 RTS/CTS"
display_title: "CSMA/CA와 RTS/CTS (Collision Avoidance)"
kind: "concept"
kind_label: "모델"
num: "73"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
aliases: ["CSMA/CA", "CSMA-CA", "Collision Avoidance", "충돌 회피", "RTS/CTS", "RTS", "CTS", "Request To Send", "Clear To Send", "NAV", "Network Allocation Vector", "RTS/CTS threshold", "RTS 문턱값", "MAC ACK", "802.11 매체 접근"]
description: "방에 들어가기 전에 노크하고 \"들어오세요\"를 듣는 방식이다. 보내는 쪽은 데이터 앞에 \"보내도 될까요\"라는 아주 짧은 신호를 보내고, 받는 쪽이 \"누구누구 보내세요\"라고 답해야 데이터를 보낸다. 받는 쪽의 답을 들은 주변 기기는 그동안 조용히 한다. 충돌이 아예 없어지지는 않고, …"
prev_url: "/studies/computer-communication/hidden-exposed-node/"
prev_title: "숨은 노드와 노출 노드"
next_url: "/studies/computer-communication/wlan-mobility/"
next_title: "무선 LAN 이동성과 프레임"
math: true
mermaid: true
code_count: 2
code_files: [{"t": "73_csma-ca_plot.py", "u": "/studies/computer-communication/code/73_csma-ca_plot/", "r": "그림 생성"}, {"t": "73_csma-ca_verify.py", "u": "/studies/computer-communication/code/73_csma-ca_verify/", "r": "검증"}]
permalink: "/studies/computer-communication/csma-ca/"
---
{% raw %}
<div class="callout callout-summary" markdown="1">
<div class="callout-title callout-title--default" markdown="span">요약</div>

방에 들어가기 전에 노크하고 "들어오세요"를 듣는 방식이다. 보내는 쪽은 데이터 앞에 "보내도 될까요"라는 아주 짧은 신호를 보내고, 받는 쪽이 "누구누구 보내세요"라고 답해야 데이터를 보낸다. 받는 쪽의 답을 들은 주변 기기는 그동안 조용히 한다. 충돌이 아예 없어지지는 않고, 짧은 노크끼리 부딪히게 바뀌어 한 번 부딪힐 때 버리는 시간이 줄어든다. 노크 자체가 매번 드는 비용이라서, 기기가 적어 거의 안 부딪히거나 데이터가 짧으면 오히려 손해다.

</div>


## 예시로 보기

무선에서는 보내면서 충돌을 들을 수 없다([숨은 노드와 노출 노드](/Hongs_Blog/studies/computer-communication/hidden-exposed-node/)). 아무 대책 없이 이더넷처럼 보내면 어떻게 될까? 두 노트북의 1,500바이트 프레임이 공유기에서 부딪혀도, 둘 다 끝까지 보내고 나서야 실패를 안다. 1,500바이트 두 개가 통째로 버려진다.

그래서 무선 LAN은 데이터를 보내기 전에 받는 쪽과 짧은 신호 두 개를 주고받는다. 보내는 쪽이 보내는 "보내도 될까요?"가 RTS(Request To Send)이고, 받는 쪽이 상대를 지정해 답하는 "○○, 보내세요"가 CTS(Clear To Send)다. RTS를 보내고 CTS까지 받은 기기만 데이터를 보낸다. 데이터를 받은 쪽은 바로 "잘 받았다"(ACK)를 보낸다.

노트북 A와 B가 공유기(AP)에게 거의 같은 순간 보내려는 상황을 시간 순서로 따라간다. 그림의 세 세로줄이 A, AP, B이고, 시간은 위에서 아래로 흐른다. 띠의 두께가 그 신호를 싣는 시간이다.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/73_csma-ca_fig1.svg" alt="그림" width="512" height="530" loading="lazy">

1. *RTS끼리 충돌.* A와 B가 둘 다 매체가 비었다고 보고 RTS를 보낸다. 두 RTS가 AP에서 섞여(주황 별) AP는 아무것도 읽지 못한다. 그래서 AP는 CTS를 보내지 않는다.
2. *충돌을 알아채는 법.* A와 B는 보내면서 충돌을 들을 수 없다. 대신 RTS를 보낸 뒤 정해진 시간 안에 CTS가 안 오면 충돌로 본다. 그림의 "CTS 안 옴" 눈금이 그 시각이다.
3. *물러서기(백오프).* 둘이 곧바로 다시 보내면 또 부딪힌다. 그래서 각자 제비를 뽑아 그만큼 더 기다린다(지수 백오프). 실패가 거듭될수록 제비의 범위를 두 배씩 넓힌다. 그림에서 A는 짧은 수(1칸), B는 긴 수(4칸)를 뽑았다.
4. *다시 노크.* A의 기다림이 먼저 끝나 A가 RTS를 다시 보낸다. 이번에는 B가 조용하니 AP가 제대로 받는다.
5. *CTS가 퍼진다.* AP가 CTS(A)를 보낸다. 무선 신호는 사방으로 퍼지므로 A뿐 아니라 B도 이것을 듣는다. CTS 안에는 "앞으로 얼마 동안 A가 쓴다"는 시간이 적혀 있다. 이 값을 NAV(Network Allocation Vector, 채널 할당 시간)라 부른다.
6. *B는 미룬다.* B는 아직 기다리는 중이었지만, CTS(A)를 듣는 순간 다시 보내려던 계획을 접는다. NAV에 적힌 시간 동안 조용히 한다(노란 막대, defer). 이 동안은 들어 보지 않아도 남이 쓰는 줄 안다.
7. *데이터와 ACK.* A가 데이터를 보내고 AP가 ACK를 보낸다. 데이터가 오가는 동안 B를 포함한 주변 기기가 모두 조용하니 데이터는 부딪히지 않는다.

부딪힌 것은 1단계의 짧은 RTS뿐이다. RTS 없이 바로 보냈다면 같은 순간 데이터 프레임 두 개가 부딪혀 둘 다 끝까지 버려졌을 것이다.

## 정의

**CSMA/CA**(Carrier Sense Multiple Access with Collision Avoidance)는 무선 LAN(802.11)이 공중을 나눠 쓰는 규칙이다. 이름을 풀면 "들어 보고(CS) 여럿이 함께 쓰되(MA), 부딪힘을 미리 피한다(CA)"이다. 이더넷의 들어 보기는 그대로 하고, 보내면서 충돌을 듣는 일(CD)은 RTS/CTS 교환으로 바꿨다.

### 규칙

**보내는 쪽**
1. 보내기 전에 들어 본다. 누군가 보내고 있으면 들어가지 않는다.
2. 매체가 비어도 곧바로 들어가지 않는다. 잠깐 기다리고 무작위 순번을 뽑아 들어간다. 매체가 비자마자 모두 뛰어드는 이더넷의 방식(1-persistent)보다 덜 공격적이다. 이렇게 잠깐 기다리는 사이에 ACK처럼 급한 프레임이 먼저 들어간다[^s1].
3. RTS를 보낸다. 정해진 시간 안에 자기를 지정한 CTS가 오면 데이터를 보낸다. 안 오면 충돌로 보고 지수 백오프 뒤 다시 시도한다.
4. 데이터를 보낸 뒤 ACK를 기다린다. 이 ACK는 랜카드가 받자마자 보내는 링크 수준의 확인(MAC 수준 ACK)이다. 소프트웨어가 하는 [ARQ](/Hongs_Blog/studies/computer-communication/arq-sequence-number/)나 [슬라이딩 윈도우](/Hongs_Blog/studies/computer-communication/sliding-window/)의 ACK와는 따로 오간다.

**받는 쪽**
1. RTS를 제대로 받으면 보낸 쪽을 지정해 CTS를 보낸다. CTS에 NAV를 적는다.
2. 데이터를 받으면 곧바로 ACK를 보낸다. 다른 기기는 ACK가 끝날 때까지 기다린다.

**주변 기기**

| 들은 것 | 할 일 | 이유 | 푸는 문제 |
|---|---|---|---|
| CTS가 들린다 | NAV 동안 조용히 한다 | CTS가 들린다는 것은 내가 받는 쪽과 가깝다는 뜻이다. 내가 보내면 받는 쪽에서 데이터와 섞인다 | 숨은 노드 |
| RTS만 들리고 CTS는 안 들린다 | 보내도 된다 | 받는 쪽의 신호가 내게 안 닿으면, 내 신호도 받는 쪽에 안 닿는다고 본다 | 노출 노드 |

두 규칙의 기준은 모두 받는 쪽이 보낸 CTS다. 충돌은 받는 쪽에서 일어나니, 받는 쪽이 사방에 뿌린 신호로 "누가 방해할 수 있는 자리에 있는지"를 가린다. 이 판단은 신호가 양방향으로 똑같이 닿는다(내게 들리면 내 신호도 그쪽에 닿는다)는 가정 위에 있다[^s2].

### 상태와 메시지

보내는 쪽 한 대의 흐름은 다음과 같다[^s3].

```mermaid
graph LR
  S0[보낼 프레임 생김] --> S1[들어 보기]
  S1 -->|바쁨| S1
  S1 -->|빔| S2[무작위 백오프]
  S2 -->|남의 CTS를 들음| S7[NAV 동안 조용히]
  S7 --> S1
  S2 -->|기다림 끝| S3[RTS 보냄]
  S3 -->|정한 시간 안에 CTS 안 옴| S4[백오프 범위 두 배]
  S4 --> S1
  S3 -->|내 CTS 받음| S5[데이터 보냄]
  S5 -->|ACK 받음| S6[완료]
  S5 -->|ACK 안 옴| S4
```

### NAV에 적는 시간

CTS에 적힌 시간은 "CTS가 끝난 뒤부터 ACK가 끝날 때까지"다. 데이터와 ACK를 싣는 시간에, 프레임 사이에 두는 짧은 간격 두 번을 더한다. 기호로 쓰면

$$\text{NAV}_\text{CTS} = t_\text{DATA} + t_\text{ACK} + 2\,t_\text{SIFS}$$


이다. $$t_\text{DATA}$$, $$t_\text{ACK}$$는 데이터와 ACK를 싣는 시간이고, $$t_\text{SIFS}$$(티 사이프스)는 받자마자 답할 때 두는 가장 짧은 간격이다. 그림 1의 단위로는 $$6 + 1 + 2 \times 0.4 = 7.8$$칸이라, CTS가 끝난 6.0칸부터 13.8칸까지 B가 조용히 한다. RTS에도 같은 방식으로 "CTS + 데이터 + ACK + 간격 세 번"을 적어서, RTS만 들은 기기도 쓸 수 있다[^s4].

### 보장하는 것과 보장하지 않는 것

**보장하는 것.** 받는 쪽의 CTS를 들을 수 있는 기기가 모두 규칙을 지키고, 신호가 양방향으로 똑같이 닿는다면, 데이터 프레임은 받는 쪽에서 다른 기기의 신호와 섞이지 않는다. 충돌은 RTS를 주고받는 단계로 옮겨 간다[^s2].

**보장하지 않는 것.**
- *충돌이 없어지지는 않는다.* 둘 이상이 거의 동시에 RTS를 보내면 여전히 부딪힌다. 그래서 이름도 "방지"가 아니라 "회피"다.
- *CTS를 못 들은 기기.* CTS가 오갈 때 다른 일로 못 들었거나, CTS가 끝난 뒤 가까이 다가온 기기는 NAV를 모른다. 그 기기가 보내면 데이터가 다시 부딪힐 수 있다[^s2].
- *노출 노드는 반만 풀린다.* B가 A에게 보내는 중에, B의 RTS만 들은 C는 규칙상 D에게 보내도 된다. 그런데 C의 신호는 B에게 닿는다. A가 B에게 보내는 ACK가 B에서 C의 신호와 섞인다. 또 C가 D에게 RTS를 보내면 D의 CTS가 C에 올 때 B의 데이터도 C에 와서 섞인다. 그래서 C는 결국 보내기 어렵다[^s5].
- *신호 세기가 양방향으로 다를 때.* 출력이 다른 기기가 섞여 있으면 "내게 안 들리면 내 신호도 안 닿는다"가 틀릴 수 있다[^s2].

### 실패할 때

| 무엇이 실패하나 | 보내는 쪽이 아는 법 | 처리 |
|---|---|---|
| RTS끼리 충돌 | CTS가 정해진 시간 안에 안 온다 | 지수 백오프 뒤 RTS를 다시 보낸다 |
| 백오프 중 남이 먼저 성공 | 남을 지정한 CTS를 듣는다 | NAV 동안 미루고 다시 경쟁한다 |
| 데이터나 ACK가 깨짐 | ACK가 안 온다 | 백오프 뒤 다시 보낸다[^s3] |

### 충돌 정책: 확률을 줄이나, 한 번의 비용을 줄이나

충돌로 버리는 시간의 합은 두 가지로 정해진다. 얼마나 자주 부딪히느냐(충돌 확률)와 한 번 부딪힐 때 얼마나 버리느냐(충돌 한 번의 비용)다. 대략 둘을 곱한 것이 총비용이다.

$$\text{충돌로 버리는 시간} \approx \text{충돌 확률} \times \text{충돌 한 번의 비용}$$


RTS/CTS는 이 중 무엇을 줄일까? "회피"라는 이름 때문에 확률을 줄인다고 생각하기 쉽다. 하지만 여러 기기가 동시에 보내려 하는 일은 RTS를 써도 똑같이 생긴다. 그 동시 시도가 RTS에서 부딪히게 될 뿐이다. 그래서 RTS/CTS가 줄이는 것은 **충돌 한 번의 비용**이다. 긴 데이터에서 날 충돌을 짧은 RTS에서 나게 바꾼다.

크기를 숫자로 보면, 802.11의 RTS는 20바이트다. 1,500바이트 데이터가 부딪히는 대신 20바이트가 부딪히니 한 번에 버리는 양이 75분의 1이 된다[^s4]. 확률을 낮추는 일은 따로 한다. 충돌 뒤 지수 백오프로 다음 시도를 흩어 놓는 것, 매체가 비어도 곧바로 뛰어들지 않는 것이 확률을 낮춘다.

### RTS/CTS를 쓸지 말지: 문턱 길이

RTS/CTS 교환은 충돌이 나든 안 나든 매번 치르는 비용(MAC 오버헤드)이다. 미리 투자하는 셈이라, 투자할 만한지는 얼마나 자주 덕을 보느냐에 달렸다.

- 기기가 한두 대뿐이면 충돌이 드물다. 매번 노크하는 시간만 늘어난다.
- 데이터가 짧아서 RTS와 길이가 비슷하면, 데이터에서 부딪혀도 손해가 RTS에서 부딪힐 때와 별 차이가 없다.

그래서 공유기에는 길이 기준을 정하는 설정(RTS/CTS threshold, RTS 문턱값)이 있다. 데이터가 이 길이보다 짧으면 RTS/CTS를 건너뛰고 바로 보내고, 길면 RTS/CTS를 한다. 학교나 지하철처럼 기기가 많은 곳은 문턱을 낮춰 거의 늘 RTS/CTS를 쓰게 하고, 기기가 몇 대 없는 집은 문턱을 1,500바이트 이상으로 높여 사실상 쓰지 않게 한다.

문턱을 어디쯤 둘지는 단순한 모형으로 계산할 수 있다. 한 번 보낼 때마다 확률 $$p$$(0 이상 1 미만)로 부딪히고, 부딪힌 것은 끝까지 다 보낸 뒤에야 안다고 하자. 데이터는 $$L$$바이트, RTS는 $$r = 20$$, CTS는 $$c = 14$$, ACK는 $$a = 14$$바이트다. 시간은 "1바이트를 싣는 시간"을 단위로 센다. 프레임 사이 간격과 백오프로 기다리는 시간은 뺀다[^s6].

성공할 때까지 보내는 횟수의 평균은 $$1/(1-p)$$번이다. 예를 들어 $$p = 0.2$$면 평균 1.25번 보낸다. 그러면 프레임 하나를 보내는 데 드는 평균 시간은 다음과 같다.

$$E_\text{그냥} = \frac{L}{1-p} + a, \qquad E_\text{RTS} = \frac{r}{1-p} + c + L + a$$


왼쪽은 데이터가 부딪힐 때마다 데이터를 통째로 다시 보내는 경우다. 오른쪽은 RTS만 부딪히고, CTS·데이터·ACK는 한 번씩 가는 경우다. 두 값이 같아지는 데이터 길이가 문턱이다.

$$L^* = \frac{r + c\,(1-p)}{p}$$


데이터가 $$L^*$$보다 길면 RTS/CTS가 이득이고, 짧으면 손해다. $$p = 0.05$$를 넣으면 $$L^* = (20 + 14 \times 0.95) / 0.05 = 33.3 / 0.05 \approx 666$$바이트다.

<details markdown="1"><summary markdown="span">유도 과정</summary>


1. *평균 횟수.* 한 번에 성공할 확률이 $$1-p$$이면, 성공할 때까지 보내는 횟수의 평균은 $$1/(1-p)$$다(기하분포의 평균).
2. *두 식을 같게 놓는다.* $$\dfrac{L}{1-p} + a = \dfrac{r}{1-p} + c + L + a$$
3. *$$a$$를 지우고 $$L$$을 한쪽으로.* $$L\left(\dfrac{1}{1-p} - 1\right) = \dfrac{r}{1-p} + c$$
4. *괄호를 정리.* $$\dfrac{1}{1-p} - 1 = \dfrac{p}{1-p}$$이므로 $$L \cdot \dfrac{p}{1-p} = \dfrac{r}{1-p} + c$$
5. *양변에 $$(1-p)$$를 곱하고 $$p$$로 나눈다.* $$L^* = \dfrac{r + c(1-p)}{p}$$

</details>

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/73_csma-ca_fig2.svg" alt="그림" width="641" height="353" loading="lazy">

가로축은 데이터 길이, 세로축은 RTS/CTS를 써서 프레임 하나당 아끼는 시간이다. 0보다 위면 이득, 아래면 손해다. 주황 선(충돌 확률 0.2)은 156바이트에서 0을 넘고, 파란 선(0.05)은 666바이트에서 넘는다. 초록 선(0.01)은 가장 긴 프레임 2,312바이트까지 가도 0 아래라 늘 손해다. 충돌이 드물수록 문턱이 길어지고, 충돌이 아주 드물면 RTS/CTS를 끄는 편이 낫다[^s6].

<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 프레임 하나당 평균 시간 식을 몬테카를로 실험(길이 4가지 × 충돌 확률 4가지, 각 4만 번)과 비교해 2% 안에서 일치, 문턱 길이 156·666·3386바이트와 카드 C4의 326바이트, 숨은 노드에서 C가 조용히 하고 노출 노드에서 C가 허락받지만 ACK와 CTS에서 다시 부딪힘 — [73_csma-ca_verify.py](/Hongs_Blog/studies/computer-communication/code/73_csma-ca_verify/). 그림 1의 시간표와 카드 C3의 순서 — [73_csma-ca_plot.py](/Hongs_Blog/studies/computer-communication/code/73_csma-ca_plot/). 문턱 식은 위 유도로 보였고, 숫자는 실험으로 확인했다.</div>

</div>


## 스스로 설명해 보기

1. "CTS를 들은 기기는 조용히 해야 한다"
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   CTS는 받는 쪽이 보낸다. 내게 CTS가 들리면 나와 받는 쪽은 서로 신호가 닿는 거리에 있다(양방향 가정). 그러면 내가 보내는 신호도 받는 쪽에 닿아, 받는 쪽에서 데이터와 섞인다.
   </details>
2. "RTS만 들리고 CTS가 안 들리면 보내도 된다"
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   CTS가 안 들린다는 것은 받는 쪽의 신호가 내게 닿지 않는다는 뜻이다. 양방향 가정으로 내 신호도 받는 쪽에 닿지 않는다. 충돌은 받는 쪽에서만 문제가 되니 내가 보내도 그 전송을 해치지 않는다.
   </details>
3. "RTS/CTS는 충돌 한 번의 비용을 줄인다"
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   동시에 보내려는 기기가 몇이냐는 RTS 유무와 상관없다. RTS를 쓰면 그 동시 시도가 짧은 RTS에서 부딪힐 뿐이다. 버리는 양이 데이터 길이에서 RTS 길이로 줄어든다.
   </details>
4. "$$L^* = (r + c(1-p))/p$$보다 길면 RTS/CTS가 이득"
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   RTS를 안 쓰면 데이터를 평균 $$1/(1-p)$$번 보낸다. 쓰면 데이터는 한 번, 대신 RTS를 평균 $$1/(1-p)$$번과 CTS를 한 번 보낸다. 데이터가 길수록 앞쪽의 낭비 $$L \cdot p/(1-p)$$가 커지고, 이것이 뒤쪽의 고정 비용을 넘는 길이가 $$L^*$$다.
   </details>

- 이 방법의 핵심 아이디어는?
  <details class="inline-fold" markdown="1"><summary markdown="span">답</summary>
  충돌이 일어나는 곳(받는 쪽)이 직접 "지금 누가 쓴다"를 사방에 알리게 하고, 피할 수 없는 충돌은 가장 짧은 프레임에서 나게 한다.
  </details>
- 같은 생각을 쓰는 다른 경우는?
  <details class="inline-fold" markdown="1"><summary markdown="span">답</summary>
  비싼 일을 하기 전에 싼 확인을 먼저 주고받는 경우. 예를 들어 큰 파일을 보내기 전에 받는 쪽에 자리가 있는지 짧게 묻는 것, 받는 쪽이 받을 수 있는 양을 정해 알려 주는 흐름 제어가 같은 모양이다.
  </details>

## 예제

**예제 1 · 충돌 한 번의 비용.** 1,500바이트 데이터를 보내려는 기기 둘이 동시에 시작했다[^s4].

1. *RTS 없이:* 두 데이터가 부딪힌다. 둘 다 끝까지 보낸 뒤 ACK가 안 와서 안다. 버린 양은 각자 1,500바이트다.
2. *RTS/CTS로:* 두 RTS가 부딪힌다. 버린 양은 각자 20바이트에 CTS를 기다린 시간이다.
3. *비교:* 한 번 부딪힐 때 버리는 양이 1,500 대 20, 75배 차이다.

**예제 2 · 문턱 정하기.** 충돌 확률 $$p = 0.2$$인 붐비는 강의실에서 200바이트 데이터는 RTS/CTS를 써야 하나[^s6]?

1. *문턱 계산:* $$L^* = (20 + 14 \times 0.8) / 0.2 = 31.2 / 0.2 = 156$$바이트.
2. *비교:* 200 > 156이라 쓰는 편이 낫다.
3. *확인:* 그냥 보내면 $$200 / 0.8 + 14 = 264$$, RTS/CTS면 $$20 / 0.8 + 14 + 200 + 14 = 253$$. 11바이트 분량을 아낀다.

**경계 사례.** 충돌 확률이 0에 가까우면 $$L^*$$이 끝없이 커져 RTS/CTS는 늘 손해다. 충돌 확률이 1에 가까우면 $$L^*$$은 $$r = 20$$바이트에 가까워진다. RTS보다 긴 데이터는 모두 RTS/CTS가 이득이다[^s6].

**가정을 빼면.** 신호가 양방향으로 똑같이 닿는다는 가정을 빼면 "CTS가 안 들리면 보내도 된다"가 틀린다. 출력이 센 기기 C가 받는 쪽 B의 약한 CTS는 못 듣는데, C의 센 신호는 B에 닿는 경우다. C는 규칙대로 보내고, B에서 데이터가 부딪힌다[^s2].

## 활용

- **공유기 설정.** 공유기의 고급 무선 설정에 RTS 문턱값 항목이 있다. 기기가 많고 숨은 노드가 많은 곳은 낮추고, 기기가 적은 곳은 높여 사실상 끈다. 흔한 기본값은 가장 긴 프레임보다 큰 2,347바이트라서 RTS/CTS가 꺼져 있는 셈이다[^s7].
- **ACK가 두 겹이다.** 무선 LAN은 프레임마다 랜카드가 MAC 수준 ACK를 보낸다. 그 위에서 소프트웨어의 오류 복구(ARQ, TCP)가 또 자기 ACK를 쓴다. 무선 신호가 유선보다 자주 깨지기 때문에 링크에서 한 번 더 확인한다.
- **흔한 실수.** RTS/CTS가 충돌을 "방지"한다고 쓰는 것(RTS끼리는 여전히 부딪힌다). CTS 대신 RTS를 기준으로 조용히 할지 정하는 것(숨은 노드는 RTS를 못 듣는다). MAC 수준 ACK를 슬라이딩 윈도우의 ACK와 같은 것으로 보는 것[^s3].

## 연결

- 선수: [숨은 노드와 노출 노드](/Hongs_Blog/studies/computer-communication/hidden-exposed-node/)(왜 충돌 감지를 못 쓰나), [CSMA/CD](/Hongs_Blog/studies/computer-communication/csma-cd/)(들어 보기와 지수 백오프)
- 관련: [무선 LAN 구조](/Hongs_Blog/studies/computer-communication/wireless-lan/)(공유기 중심의 BSS), [ARQ와 순서 번호](/Hongs_Blog/studies/computer-communication/arq-sequence-number/)(소프트웨어 수준의 ACK)
- 다음: CTS의 NAV는 [802.11 프레임](/Hongs_Blog/studies/computer-communication/wlan-mobility/)의 Duration 칸에 들어간다. 이더넷·토큰링과의 비교는 [매체 접근 제어 방식 비교](/Hongs_Blog/studies/computer-communication/mac-protocols-compared/)에 있다.

## 자주 하는 오해

<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"충돌 회피(CA)니까 RTS/CTS는 충돌 확률을 낮춘다"</div>

틀렸다. 이름이 "회피"라서 부딪히는 횟수를 줄이는 방법처럼 들린다. 실제로 여러 기기가 같은 때 보내려 하는 일은 RTS를 써도 줄지 않고, 그 시도가 데이터 대신 RTS에서 부딪힐 뿐이다. 줄어드는 것은 한 번 부딪힐 때 버리는 양이다. 1,500바이트 데이터 대신 20바이트 RTS가 부딪혀 75분의 1이 된다. 확률을 낮추는 일은 충돌 뒤의 지수 백오프가 한다.

</div>


<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"RTS/CTS를 쓰면 무선에서도 충돌이 없다"</div>

틀렸다. 데이터가 오가는 동안은 주변이 조용하지만, 거의 동시에 보낸 RTS끼리는 부딪힌다. 보내는 쪽은 이 충돌도 직접 듣지 못하고, CTS가 안 오는 것으로 짐작한다. 그림 1의 첫 줄이 그 경우다.

</div>


<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"RTS/CTS는 늘 켜 두는 편이 안전하다"</div>

틀렸다. 노크는 충돌이 없어도 매번 드는 비용이다. 충돌 확률이 1%인 집에서는 가장 긴 2,312바이트 프레임도 문턱 3,386바이트보다 짧아서, RTS/CTS를 쓰면 프레임마다 손해다(그림 2의 초록 선)[^s6].

</div>


## 확인 문제

<details markdown="1"><summary markdown="span"><b>C1</b> RTS/CTS 교환에서 주변 기기가 지키는 규칙 두 가지를 쓰고, 각각 숨은 노드와 노출 노드 중 무엇을 푸는지 쓰라.</summary>


**답:** CTS를 들으면 CTS에 적힌 시간(NAV) 동안 조용히 한다. 이것이 숨은 노드를 푼다. RTS만 들리고 CTS가 안 들리면 보내도 된다. 이것이 노출 노드를 푼다.<br>
**이유:** 둘 다 받는 쪽이 보낸 CTS가 기준이다. 충돌은 받는 쪽에서 나기 때문이다. 숨은 노드는 보내는 쪽의 RTS를 못 듣지만 받는 쪽의 CTS는 듣는다.

</details>

<details markdown="1"><summary markdown="span"><b>C2</b> RTS/CTS가 줄이는 것은 충돌 확률인가, 충돌 한 번의 비용인가? 이유와 함께 쓰고, 나머지 하나는 무엇이 줄이는지 쓰라.</summary>


**답:** 충돌 한 번의 비용이다. 동시에 보내려는 시도는 그대로이고, 그 시도가 긴 데이터 대신 짧은 RTS에서 부딪히게 바뀐다. 확률은 충돌 뒤의 지수 백오프(그리고 매체가 비어도 곧장 뛰어들지 않는 것)가 줄인다.<br>
**흔한 오답:** "회피니까 확률을 줄인다." 이름만 보고 판단한 답이다.

</details>

<details markdown="1"><summary markdown="span"><b>C3</b> A와 B가 AP에게 동시에 RTS를 보내 부딪혔다. CTS를 기다린 뒤 A는 백오프 4칸, B는 1칸을 뽑았다(프레임 길이와 기다리는 시간은 그림 1과 같다). 이후 공중에 오가는 프레임을 순서대로 쓰고, 그동안 A가 무엇을 하는지 쓰라.</summary>


**답:** RTS(B) → CTS(B) → DATA(B) → ACK(B). A는 아직 기다리는 중에 CTS(B)를 듣고, 다시 보내려던 계획을 접은 채 ACK(B)가 끝날 때까지 조용히 한다.<br>
**이유:** 짧은 수를 뽑은 B가 먼저 다시 노크한다. A의 기다림은 CTS(B)가 끝난 뒤에 끝나므로, 그 전에 CTS(B)를 들어 NAV를 따른다.

</details>

<details markdown="1"><summary markdown="span"><b>C4</b> 충돌 확률 $$p = 0.1$$이고 RTS 20바이트, CTS 14바이트일 때 RTS/CTS 문턱 길이는? 1,500바이트와 200바이트 데이터에는 각각 RTS/CTS를 쓰는 편이 나은가?</summary>


**답:** $$L^* = (20 + 14 \times 0.9) / 0.1 = 32.6 / 0.1 = 326$$바이트. 1,500바이트는 쓰는 편이 낫고(프레임당 약 130바이트 분량 이득), 200바이트는 안 쓰는 편이 낫다(약 14바이트 분량 손해).<br>
**풀이:** 1,500바이트: 그냥 $$1500/0.9 + 14 \approx 1680.7$$, RTS/CTS $$20/0.9 + 14 + 1500 + 14 \approx 1550.2$$. 200바이트: 그냥 $$200/0.9 + 14 \approx 236.2$$, RTS/CTS $$\approx 250.2$$.

</details>

<details markdown="1"><summary markdown="span"><b>C5</b> A, B, C, D가 한 줄에 있고 이웃끼리만 들린다. B가 A에게 보내는 중이고, C는 B의 RTS만 듣고 A의 CTS는 못 들었다. 규칙상 C는 D에게 보내도 된다. 그래도 일이 틀어지는 곳을 두 군데 들라.</summary>


**답:** (1) A가 B에게 보내는 ACK가 B에서 C의 신호와 섞인다. B는 A와 C 모두의 이웃이다. (2) C가 D에게 RTS를 보내면 D의 CTS가 C에 오는데, 그때 B의 데이터도 C에 와서 섞인다. 그래서 C는 CTS를 못 받는다.<br>
**이유:** 노출 노드 규칙은 "C의 신호가 A에 안 닿는다"만 본다. 데이터가 반대 방향(ACK)으로도 오가고, C 자신도 받는 쪽이 된다는 점을 놓친다.

</details>

[^s1]: 802.11은 ACK·CTS 앞에 가장 짧은 간격(SIFS), 새 데이터 앞에 더 긴 간격(DIFS)을 두어 ACK가 먼저 들어가게 한다(IEEE 802.11 DCF, Kurose & Ross *Computer Networking* 7.3.2절).
[^s2]: 숨은 노드·노출 노드 분석의 표준 가정(Peterson & Davie, *Computer Networks* 2.7절 무선 LAN)을 바탕으로 정리했다.
[^s3]: 802.11 DCF의 동작(Kurose & Ross 7.3.2절)에 맞춰 그렸다.
[^s4]: NAV 식과 RTS의 Duration(CTS + 데이터 + ACK + SIFS 세 번)은 IEEE 802.11 표준의 Duration 칸 규칙이다. RTS 20바이트, CTS·ACK 14바이트는 802.11 제어 프레임 길이다. 그림 1의 NAV 7.8칸은 [73_csma-ca_plot.py](/Hongs_Blog/studies/computer-communication/code/73_csma-ca_plot/)의 시간 단위(DATA 6, ACK 1, 간격 0.4)로 계산했다.
[^s5]: 이 문서는 규칙의 취지를 그대로 쓰고, MAC 수준 ACK까지 넣었을 때의 한계를 덧붙였다. [73_csma-ca_verify.py](/Hongs_Blog/studies/computer-communication/code/73_csma-ca_verify/)가 A-B-C-D 배치로 확인한다.
[^s6]: 간격·백오프 시간을 뺀 단순 모형이라 실제 문턱값과 다르다.
[^s7]: 공유기 RTS 문턱값의 흔한 기본값 2,347바이트는 여러 공유기 설명서에 나오는 값이다(802.11 프레임 본문 최대 2,312바이트보다 커서 RTS/CTS가 쓰이지 않는다). 제조사마다 다를 수 있다.
{% endraw %}
