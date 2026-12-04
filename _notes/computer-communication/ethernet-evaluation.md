---
layout: "note"
title: "이더넷 평가와 확장"
display_title: "이더넷 평가와 확장 (Ethernet in Practice)"
kind: "concept"
kind_label: "모델"
num: "67"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
aliases: ["CSMA/CD 평가", "이더넷 사용 경험", "Ethernet Experience", "Fast Ethernet", "패스트 이더넷", "Gigabit Ethernet", "기가비트 이더넷", "Switched Ethernet", "스위치 이더넷", "LAN Switch", "랜 스위치", "충돌 도메인", "Collision Domain", "Bimodal", "공평성", "Fairness"]
description: "CSMA/CD는 신호등 없는 교차로라서, 한산할 때는 기다림 없이 빠르고 붐비면 부딪힘만 늘어난다. 실제로 써 보니 선이 30% 넘게 바빠지면 성능이 크게 떨어졌다. 그래서 이더넷은 두 방향으로 자랐다. 하나는 신호를 더 빠르게 보내는 것(10 Mbps에서 10 Gbps까지)이고,…"
prev_url: "/studies/computer-communication/csma-cd/"
prev_title: "CSMA/CD"
next_url: "/studies/computer-communication/token-ring/"
next_title: "토큰링과 FDDI"
math: true
mermaid: false
code_count: 1
code_files: [{"t": "67_ethernet-evaluation_plot.py", "u": "/studies/computer-communication/code/67_ethernet-evaluation_plot/", "r": "그림 생성"}]
permalink: "/studies/computer-communication/ethernet-evaluation/"
---
{% raw %}
<div class="callout callout-summary" markdown="1">
<div class="callout-title callout-title--default" markdown="span">요약</div>

CSMA/CD는 신호등 없는 교차로라서, 한산할 때는 기다림 없이 빠르고 붐비면 부딪힘만 늘어난다. 실제로 써 보니 선이 30% 넘게 바빠지면 성능이 크게 떨어졌다. 그래서 이더넷은 두 방향으로 자랐다. 하나는 신호를 더 빠르게 보내는 것(10 Mbps에서 10 Gbps까지)이고, 다른 하나는 네트워크를 잘게 쪼개 조각마다 한산하게 만드는 것(브리지와 스위치)이다.

</div>


## 예시로 보기

CSMA/CD의 절차를 외우는 것만으로는 부족하다. 왜 이렇게 정했는지, 언제 좋고 언제 나쁜지 알아야 교차로 관리나 공유 자원 나누기처럼 비슷한 문제에 가져다 쓸 수 있다. 그러려면 "좋다"를 무엇으로 잴지부터 정해야 한다.

### 무엇으로 평가하나

- **공평함(fairness).** 선에 붙은 모든 컴퓨터가 고르게 기회를 얻나? 성능보다 먼저 지켜야 한다. 선착순이나 돌아가며 순서를 주는 방식(라운드 로빈)이 공평하다고 본다.
- **처리량.** 오래 보면 선이 실제로 얼마나 많은 데이터를 실어 나르나? 10 Mbps 선이라도 충돌과 기다림을 빼면 실제로는 그보다 적게 나른다([처리량](/Hongs_Blog/studies/computer-communication/throughput/)).
- **소요시간.** 한 컴퓨터가 보내려고 마음먹은 때부터 다 보낼 때까지 몇 초가 걸리나? 기다리는 시간이 모두 들어간다([소요시간](/Hongs_Blog/studies/computer-communication/latency/)).

셋은 함께 좋아지지 않는다. 한 번 선을 잡은 컴퓨터가 오래 쓰게 하면 경쟁하는 횟수가 줄어 처리량은 오르지만, 다른 컴퓨터는 오래 기다린다.

### 충돌의 비용을 나눠 보기

경쟁 방식에서 충돌은 피할 수 없다. 충돌로 잃는 시간은 두 가지의 곱이다.

$$\text{충돌로 잃는 총시간} = \text{충돌이 일어나는 횟수} \times \text{충돌 한 번에 잃는 시간}$$


예를 들어 1초에 충돌이 100번 나고 한 번에 50 μs를 잃으면 $$100 \times 50 = 5{,}000$$ μs, 1초 중 0.5%를 잃는다. 줄이는 길도 둘이다. 신호등은 횟수를 0으로 만든다. CSMA/CD는 두 장치를 나눠 쓴다.

- **CD는 한 번의 손해를 줄인다.** 충돌을 알아채면 보내기를 끊는다. 1500바이트를 다 보내는 대신 64바이트쯤에서 끊으니, 나머지 1400여 바이트 분량의 시간을 아낀다. 충돌 횟수는 그대로다.
- **지수 백오프는 횟수를 줄인다.** 충돌한 뒤에는 다음 칸에 들어갈 확률을 $$1/2$$, $$1/4$$, …로 낮춘다. 충돌 뒤의 이더넷은 1-persistent가 아니라, $$p$$를 줄여 가는 p-persistent에 가깝다.

평소의 1-persistent는 늘 좋은 선택이 아니다. 선이 빌 때 기다리는 컴퓨터가 대개 하나뿐인 한산한 환경에서만 좋다. 그래서 CSMA/CD는 부하가 낮은 환경에 맞는 방식이다. 부하가 높으면 순서를 정해 주는 제어 방식이 낫다([토큰링과 FDDI](/Hongs_Blog/studies/computer-communication/token-ring/), [매체 접근 제어 방식 비교](/Hongs_Blog/studies/computer-communication/mac-protocols-compared/)).

### 실제로 써 보니

1970년대에 설계한 환경과 실제로 쓰인 환경은 달랐다. 수십 년 동안 써 보며 관찰한 것과 그에 따른 권장 사항은 다음과 같다.

| 관찰 | 뜻 |
|---|---|
| 한 LAN의 호스트는 10~200개 | 1,024개까지 붙일 수 있지만 그렇게 쓰지 않는다. 많이 붙이면 느려진다는 것을 겪고 네트워크를 쪼갰다. 요즘은 수십 개 이하가 흔하다 |
| 길이는 1,500 m보다 짧다 | 실제 왕복 시간은 51.2 μs보다 5 μs에 가깝다. 꼬임선 한 가닥은 100 m 이하다 |
| 프레임 길이는 두 봉우리(bimodal) | 1500바이트 가까운 긴 프레임과 80바이트쯤의 짧은 프레임이 대부분이고, 중간 길이는 드물다 |
| 위층의 흐름 제어와 컴퓨터 성능이 부하를 묶어 둔다 | 컴퓨터가 데이터를 무한정 쏟아내지 못해 선이 쉽게 붐비지 않는다 |

권장 사항은 셋이다.

- **과부하를 피한다.** 선이 30% 넘게 바빠지면 충돌이 급격히 늘어 성능이 뚝 떨어진다. 10 Mbps 선이면 모든 컴퓨터가 합쳐 3 Mbps를 넘게 쓰려 하면 안 된다.
- **랜카드의 제어기를 규칙대로 만든다.** 모두가 같은 규칙을 지킨다는 가정 위에서만 CSMA/CD가 맞게 돌아간다.
- **큰 프레임을 쓴다.** 경쟁 한 번에 드는 시간은 프레임 길이와 상관없이 비슷하다. 프레임이 길수록 그 비용이 쓸모 있는 전송 시간에 비해 작아진다(아래 그림 2).

두 봉우리 분포는 왜 중요할까? 64와 1500의 중간인 750바이트쯤에 맞춰 무언가를 최적화하면 거의 쓰이지 않는 길이를 위해 애쓴 셈이다. 실제로 자주 나오는 긴 프레임과 짧은 프레임에 맞춰야 효과가 난다. 자주 쓰는 데이터를 빠른 메모리에 두는 캐시처럼, 컴퓨터 성능은 무엇이 자주 일어나는지를 따라 다듬는다.

### 왕복 51.2 μs와 5.12 μs

실제 네트워크가 짧아 왕복이 5 μs쯤이라면 51.2 μs는 지나치게 넉넉하다. 그렇다고 10 Mbps 이더넷의 슬롯 시간이 바뀐 것은 아니다. 슬롯 시간은 규격에서 512비트 시간으로 정해져 있다. 10 Mbps에서는 51.2 μs이고, 100 Mbps에서는 같은 512비트가 10배 빨리 나가 5.12 μs다. 100 Mbps 이더넷은 슬롯 시간이 10분의 1로 줄었으니, 충돌을 알아채려면 네트워크도 그만큼 짧아야 한다. 실제 LAN이 이미 짧아져 있었기에 가능했다[^s1].

## 두 방향의 확장

### 빠르게

신호 기술과 케이블이 좋아지며 속도를 올렸다. 100 Mbps(Fast Ethernet), 1 Gbps(Gigabit Ethernet), 이어서 10 Gbps가 나왔다. 선이 짧을수록 신호가 덜 망가져 더 높은 주파수를 쓸 수 있다. 실제 LAN이 100 m 안쪽으로 짧아진 것이 속도를 올리는 데 도움이 되었다. 랜 케이블도 카테고리 5에서 6, 7로 좋아졌다.

1 Gbps에서 512비트는 0.512 μs 만에 나간다. 신호가 이 동안 갈 수 있는 거리는 너무 짧다. 그래서 1 Gbps 이더넷이 충돌이 있는 공유 방식(반이중)으로 동작할 때는 슬롯을 4,096비트(512바이트)로 늘리고, 짧은 프레임 뒤에 특수 신호를 덧붙여 512바이트 시간만큼 선을 붙잡게 했다(carrier extension)[^s2].

### 쪼개서

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/67_ethernet-evaluation_fig1.svg" alt="그림" width="699" height="410" loading="lazy">

그림 위는 세그먼트 두 개를 중계기로 이은 모습이다. 왼쪽에서 A가 B에게 보내면, 중계기는 받은 비트를 그대로 오른쪽으로 다시 낸다. 오른쪽 선도 파랗게 바빠지고, C는 D에게 보낼 것이 있어도 캐리어를 듣고 기다린다. 아래는 같은 자리에 브리지를 둔 모습이다. 브리지는 A가 B에게 보낸 프레임이 오른쪽으로 갈 필요가 없음을 알고 넘기지 않는다(걸러 내기, filtering). 오른쪽 선이 비어 C는 D에게 동시에 보낸다[^s3].

브리지로 나눈 조각은 서로 충돌하지 않는다. 충돌이 퍼지는 범위(충돌 도메인)가 조각마다 나뉜다. 컴퓨터 스무 대가 한 선을 다투던 것이 열 대씩 두 선을 다투게 되면, 조각마다 부하가 낮아져 CSMA/CD가 원래 가정한 한산한 환경으로 돌아간다. 그래서 성능이 크게 오른다.

이 생각을 끝까지 밀면 다음과 같다.

1. 포트가 여러 개인 브리지로 네트워크를 더 잘게 쪼갠다. 이것이 LAN 스위치다.
2. 스위치의 포트 하나에 컴퓨터 하나만 꽂는다. 그 선에서 다툴 상대가 없어 충돌이 사라지고, 컴퓨터마다 선의 대역폭을 혼자 쓴다(스위치 이더넷).
3. 안에 버스만 있던 초기 허브(더미 허브)는 사라지고, 오늘 "허브"라고 부르는 상자는 대부분 스위칭 허브, 곧 스위치다.

컴퓨터 하나가 스위치 포트에 혼자 이어지고 보내는 선과 받는 선이 따로 있으면(전이중), 충돌이 생길 수 없어 CSMA/CD를 아예 끈다[^s4]. 스위치가 어디로 보낼지 배우는 방법은 [학습 브리지](/Hongs_Blog/studies/computer-communication/learning-bridge/)와 [스위치와 확장성 있는 네트워크](/Hongs_Blog/studies/computer-communication/switch-scalable-network/)에서 다룬다.

### 큰 프레임이 효율을 높이는 까닭

보낼 것이 늘 있는 컴퓨터가 아주 많을 때, CSMA/CD가 선을 쓸모 있게 쓰는 비율(효율)은 다음 근사식으로 어림할 수 있다[^s5].

$$\text{효율} \approx \frac{1}{1 + 5a}, \qquad a = \frac{d_\text{prop}}{d_\text{trans}}$$


- $$d_\text{prop}$$: 가장 먼 두 컴퓨터 사이의 편도 전파 시간
- $$d_\text{trans}$$: 가장 긴 프레임 하나를 싣는 시간

식은 "전파 시간이 싣는 시간에 비해 짧을수록 효율이 1에 가깝다"고 읽는다. 10 Mbps에서 $$d_\text{prop} = 25.6$$ μs로 잡아 보자. 1500바이트 프레임은 싣는 데 1,200 μs라 $$a \approx 0.021$$이고 효율은 $$1 / 1.107 \approx 90\%$$다. 64바이트 프레임은 51.2 μs라 $$a = 0.5$$이고 효율은 $$1 / 3.5 \approx 29\%$$다.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/67_ethernet-evaluation_fig2.svg" alt="그림" width="720" height="335" loading="lazy">

그림은 프레임 길이(가로)에 따른 효율(세로)이다. 파란 곡선이 왕복 51.2 μs인 최악의 네트워크, 초록 곡선이 왕복 약 5 μs인 짧은 LAN이다. 파란 곡선은 64바이트의 29%에서 1500바이트의 90%까지 오른다. 초록 곡선은 짧은 프레임에서도 80%를 넘는다. 큰 프레임을 쓰라는 권장과, 네트워크를 짧게 쪼개라는 방향이 모두 그림에 보인다[^s5].

<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 근사식의 값(1500바이트 90.4%, 64바이트 28.6%, 짧은 LAN의 64바이트 80.4%), 10 Mbps의 30% = 3 Mbps, 512비트의 100 Mbps·1 Gbps 시간, 중계기와 브리지에서 오른쪽 세그먼트의 상태 — [67_ethernet-evaluation_plot.py](/Hongs_Blog/studies/computer-communication/code/67_ethernet-evaluation_plot/). 근사식 자체는 교재의 결과를 가져왔고 이 문서에서 유도하지 않았다.</div>

</div>


## 활용

- **오늘의 유선 LAN.** 학교 PC실이나 집 공유기의 랜 포트는 스위치다. 컴퓨터마다 포트를 따로 써 서로 충돌하지 않는다. 그래도 프레임 형식과 64~1518바이트 크기는 1970년대 이더넷과 같아, 옛 장비와 새 장비가 함께 돈다[^s4].
- **설계 원칙으로.** "한산할 때는 경쟁, 붐비면 순서 정하기", "충돌의 비용 = 횟수 × 한 번의 손해", "자주 일어나는 경우에 맞춰 다듬기"는 메모리 버스, 무선 접속, 잠금 경쟁처럼 자원을 나눠 쓰는 다른 문제에도 그대로 쓴다.
- **흔한 실수.** CD가 충돌 횟수를 줄인다고 답하는 것. 30%를 "이더넷의 최대 효율이 30%"로 읽는 것(30%를 넘기지 말라는 부하의 상한이다). 프레임 길이가 고르게 분포한다고 보고 평균에 맞춰 계산하는 것.

## 연결

- 선수: [CSMA/CD](/Hongs_Blog/studies/computer-communication/csma-cd/), [처리량](/Hongs_Blog/studies/computer-communication/throughput/)
- 관련: [토큰링과 FDDI](/Hongs_Blog/studies/computer-communication/token-ring/)(부하가 높을 때 유리한 제어 방식), [매체 접근 제어 방식 비교](/Hongs_Blog/studies/computer-communication/mac-protocols-compared/)
- 다음: [브리지와 확장 LAN](/Hongs_Blog/studies/computer-communication/bridge-extended-lan/)(중계기 대신 브리지로 잇기), [스위치와 확장성 있는 네트워크](/Hongs_Blog/studies/computer-communication/switch-scalable-network/), [리피터·브리지·라우터 비교](/Hongs_Blog/studies/computer-communication/repeater-bridge-router/)

## 확인 문제

<details markdown="1"><summary markdown="span"><b>C1</b> 매체 접근 제어 방식을 평가하는 지표 세 가지를 쓰고, 그중 무엇을 가장 먼저 지켜야 하는지 쓰라.</summary>


**답:** 공평함, 처리량, 소요시간. 공평함이 먼저다.<br>
**이유:** 선을 같이 쓰는 컴퓨터 중 누군가 계속 밀려나면 성능이 좋아도 쓸 수 없다. 처리량과 소요시간은 서로 부딪히기도 한다(한 번 잡으면 오래 쓰게 하면 처리량은 오르지만 다른 컴퓨터는 오래 기다린다).

</details>

<details markdown="1"><summary markdown="span"><b>C2</b> 충돌로 잃는 총시간을 두 가지의 곱으로 나눌 때, CSMA/CD의 충돌 감지(CD)와 지수 백오프는 각각 어느 쪽을 줄이나?</summary>


**답:** 총시간 = 충돌 횟수 × 충돌 한 번의 손해. CD는 충돌 한 번의 손해를 줄이고, 지수 백오프는 충돌 횟수(확률)를 줄인다.<br>
**흔한 오답:** "CD가 충돌을 줄인다." CD는 충돌이 일어난 뒤에야 작동하므로 충돌 자체를 막지 못한다. 일찍 끊어 1500바이트 대신 64바이트쯤만 버리게 한다.

</details>

<details markdown="1"><summary markdown="span"><b>C3</b> 두 세그먼트를 잇던 중계기를 브리지로 바꾸면 이더넷 성능이 크게 좋아진다. 왜인가?</summary>


**답:** 중계기는 모든 비트를 반대쪽으로 다시 내서, 한쪽 안의 통신도 다른 쪽 선을 바쁘게 만든다. 브리지는 반대쪽으로 갈 필요가 없는 프레임을 넘기지 않아, 두 세그먼트가 따로 동시에 쓰인다. 충돌이 퍼지는 범위가 나뉘어 조각마다 부하가 낮아지고, CSMA/CD가 잘 동작하는 한산한 환경이 된다.<br>
**흔한 오답:** "브리지가 신호를 더 빠르게 보내서." 속도는 그대로다. 나아지는 것은 다툼이 줄어서다.

</details>

[^s1]: 슬롯 시간이 규격에서 512비트 시간으로 정해져 10 Mbps에서 51.2 μs, 100 Mbps에서 5.12 μs라는 설명은 IEEE 802.3에 따른다.
[^s2]: IEEE 802.3z(1998)의 규칙이다.
[^s3]: [67_ethernet-evaluation_plot.py](/Hongs_Blog/studies/computer-communication/code/67_ethernet-evaluation_plot/)가 그렸다.
[^s4]: IEEE 802.3x(1997)의 전이중 동작과 Peterson & Davie, *Computer Networks: A Systems Approach*, 2.6절에 따른다.
[^s5]: Kurose & Ross, *Computer Networking: A Top-Down Approach*, 6장(링크 계층)의 CSMA/CD 효율식이며, 보낼 프레임이 늘 있는 노드가 아주 많을 때의 근사다. 수치는 [67_ethernet-evaluation_plot.py](/Hongs_Blog/studies/computer-communication/code/67_ethernet-evaluation_plot/)로 계산했다.
{% endraw %}
