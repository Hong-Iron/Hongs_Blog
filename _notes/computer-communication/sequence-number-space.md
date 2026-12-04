---
layout: "note"
title: "순서 번호 공간"
display_title: "순서 번호 공간 (Sequence Number Space)"
kind: "concept"
kind_label: "기법"
num: "61"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
aliases: ["Sequence Number Space", "순서번호공간", "순서 번호 필드", "MaxSeqNum", "순서 번호 순환", "Sequence Number Wraparound"]
description: "프레임에 붙이는 번호는 정해진 칸에 적으므로 0부터 어느 수까지 쓰고 나면 다시 0으로 돌아온다. 돌아오는 것 자체는 괜찮지만, 받는 쪽이 같은 번호를 단 옛 프레임과 새 프레임을 헷갈리면 옛 데이터를 새것으로 받아 버린다. 받는 쪽이 순서가 어긋난 프레임을 버린다면 번호 가짓수가…"
prev_url: "/studies/computer-communication/sliding-window-algorithm/"
prev_title: "슬라이딩 윈도우 세부 알고리즘"
next_url: "/studies/computer-communication/sliding-window-implementation/"
next_title: "슬라이딩 윈도우 구현"
math: true
mermaid: false
code_count: 2
code_files: [{"t": "61_sequence-number-space_plot.py", "u": "/studies/computer-communication/code/61_sequence-number-space_plot/", "r": "그림 생성"}, {"t": "61_sequence-number-space_verify.py", "u": "/studies/computer-communication/code/61_sequence-number-space_verify/", "r": "검증"}]
permalink: "/studies/computer-communication/sequence-number-space/"
---
{% raw %}
<div class="callout callout-summary" markdown="1">
<div class="callout-title callout-title--default" markdown="span">요약</div>

프레임에 붙이는 번호는 정해진 칸에 적으므로 0부터 어느 수까지 쓰고 나면 다시 0으로 돌아온다. 돌아오는 것 자체는 괜찮지만, 받는 쪽이 같은 번호를 단 옛 프레임과 새 프레임을 헷갈리면 옛 데이터를 새것으로 받아 버린다. 받는 쪽이 순서가 어긋난 프레임을 버린다면 번호 가짓수가 한 번에 보낼 수 있는 개수보다 하나만 많아도 안전하다. 순서가 어긋난 프레임도 한 번에 보내는 개수만큼 받아 둔다면, 번호 가짓수가 그 개수의 두 배는 되어야 안전하다(둘 다 프레임이 보낸 순서대로 도착하는 선에서 맞는 이야기다).

</div>


## 예시로 보기

번호가 없으면 오류를 복구할 수 없다([ARQ와 순서 번호](/Hongs_Blog/studies/computer-communication/arq-sequence-number/)). 데이터는 건드리지 않으므로, 번호는 데이터 앞에 붙는 머리말(헤더)의 한 칸에 적는다. 헤더는 데이터가 아닌 덧붙인 짐이라 칸을 넉넉히 잡을 수 없다. 칸이 4비트면 적을 수 있는 번호는 0000부터 1111까지, 곧 0~15의 16개다. 그다음 프레임은 다시 0번을 단다. 이렇게 번호가 돌아가는 범위(위 예에서는 0~15)를 **순서 번호 공간**이라 부른다.

번호가 돌아오면 무엇이 곤란할까? 확인을 기다리는 프레임들 사이에 같은 번호가 둘 있으면, 어느 프레임이 사라졌는지 가릴 수 없다. 그래서 번호 가짓수는 한 번에 보낼 수 있는 개수(송신 창 크기 SWS)보다 커야 한다. 그러면 충분할까?

번호가 0~3의 4개이고 창 크기가 3이라 하자. 4 > 3이니 위 조건은 맞다. 받는 쪽은 순서가 어긋난 프레임도 저장해 둔다(받는 창 크기 3). 두 가지 경우를 나란히 놓는다.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/61_sequence-number-space_fig1.svg" alt="그림" width="585" height="360" loading="lazy">

왼쪽 (가)는 F0, F1, F2가 모두 닿았지만 ACK 셋이 모두 사라진 경우다. 보내는 쪽은 F0의 타이머가 끝나 옛 F0을 다시 보낸다. 오른쪽 (나)는 ACK가 모두 닿은 경우다. 보내는 쪽은 창이 열려 F3을 보내고(사라짐), 이어서 새 프레임을 보낸다. 새 프레임은 실제로 4번째(0부터 셀 때)인데, 번호가 돌아와 다시 0번을 단다. 받는 쪽 창은 F2를 받은 뒤 3, 0, 1이다. 받는 쪽이 본 것은 두 경우 모두 "0, 1, 2를 받고 ACK를 셋 보낸 뒤 번호 0이 왔다"로 똑같다. 받는 쪽은 하늘에서 내려다볼 수 없고 자기가 받은 프레임만으로 판단한다. (나)에서 받아야 맞으니 (가)에서도 받는다. 그래서 (가)는 옛 F0을 새 데이터로 받아 버린다[^s1].

번호 공간을 0~7의 8개로 넓히면 (나)의 새 프레임은 4번을 단다. 0번이 너무 일찍 다시 나타나지 않으므로 받는 쪽이 헷갈릴 일이 없다.

같은 일이 3비트 번호(0~7)에서도 일어난다. 창을 보내는 쪽 7, 받는 쪽 7로 잡고 프레임 0~6을 보낸다. 모두 닿았지만 ACK가 모두 사라진다. 보내는 쪽은 0~6을 다시 보낸다. 받는 쪽은 7, 0, 1, …, 5를 기다리고 있으므로, 다시 온 0~5를 새 프레임으로 받는다.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/61_sequence-number-space_fig2.svg" alt="그림" width="531" height="357" loading="lazy">

두 원은 번호 0~7을 시계 방향으로 놓은 것이다. 바깥 초록 고리는 받는 쪽이 지금 받아 줄 번호(받는 창)이고, 안쪽 파란 고리는 보내는 쪽이 아직 확인을 못 받아 다시 보낼 수 있는 번호다. 왼쪽(창 7)은 두 고리가 0~5에서 겹친다. 겹친 번호의 옛 프레임은 모두 새것으로 받힌다. 오른쪽(창 4)은 받는 창이 4~7, 다시 올 수 있는 번호가 0~3이라 겹치지 않는다. 창이 번호 공간의 절반이면 보내는 쪽과 받는 쪽이 번호 원의 반쪽씩을 나눠 쓴다[^s1].

## 정의

**순서 번호 공간**은 헤더의 번호 칸에 적을 수 있는 번호의 범위다. 번호 칸이 $$k$$비트면 번호는 $$0, 1, \dots, 2^k - 1$$이고, 가짓수는 $$N = 2^k$$개다. 보내는 쪽의 $$i$$번째 프레임($$i = 0, 1, 2, \dots$$, 끝없이 세는 실제 번호)은 헤더에 $$i \bmod N$$($$i$$를 $$N$$으로 나눈 나머지)을 단다.

<div class="callout callout-theorem" markdown="1">
<div class="callout-title" markdown="span">번호를 돌려 써도 안전한 조건</div>

링크가 프레임의 순서를 바꾸지 않을 때(프레임과 ACK는 사라질 수 있다), 보내는 쪽 창 크기 SWS와 받는 쪽 창 크기 RWS가

$$\text{SWS} + \text{RWS} \le N$$

이면, 받는 쪽은 옛 프레임을 새 프레임으로 받는 일이 없다. 거꾸로 $$\text{SWS} + \text{RWS} > N$$이면 그런 일이 일어나는 사건 순서가 있다. 곧 이 조건은 필요충분조건이다[^s2].

</div>


식은 "보내는 쪽이 아직 다시 보낼 수 있는 번호 SWS개와, 받는 쪽이 받아 줄 번호 RWS개가 번호 원 위에서 서로 겹치지 않을 만큼 원이 커야 한다"는 뜻이다. 앞의 3비트 예에 대입하면 $$7 + 7 = 14 > 8$$이라 깨지고, 창을 4로 줄이면 $$4 + 4 = 8 \le 8$$이라 안전하다.

받는 쪽이 어떻게 동작하느냐에 따라 RWS가 정해지므로 조건이 두 모양으로 나뉜다.

| 받는 쪽 | RWS | 조건 | 3비트($$N = 8$$)의 최대 창 |
|---|---|---|---|
| 순서가 어긋난 프레임을 버린다(기본 [Go-Back-N](/Hongs_Blog/studies/computer-communication/go-back-n/)) | 1 | $$\text{SWS} \le N - 1$$, 곧 $$N > \text{SWS}$$ | 7 |
| 창 크기만큼 받아 둔다([Selective Repeat](/Hongs_Blog/studies/computer-communication/selective-repeat/), SWS = RWS) | SWS | $$\text{SWS} \le N/2$$ | 4 |
| 일부만 받아 둔다(저장하는 Go-Back-N, RWS < SWS) | RWS | $$\text{SWS} \le N - \text{RWS}$$ | 예: RWS 2면 6 |

첫 줄이 "번호 가짓수가 창 크기보다 커야 한다"는 처음의 조건이다. 그 조건은 받는 쪽이 순서가 어긋난 프레임을 버릴 때만 충분하다. 이름이 Go-Back-N이라도 받는 쪽이 순서가 어긋난 프레임을 저장하면 RWS가 1보다 크므로 셋째 줄을 따라야 한다[^s2].

SWS = RWS일 때의 규칙은 흔히 다음과 같이 쓴다.

$$\text{SWS} < \frac{\text{MaxSeqNum} + 1}{2}$$


여기서 MaxSeqNum은 쓸 수 있는 번호의 개수 $$N$$이다[^s3]. 3비트면 $$\text{SWS} < 4.5$$, 곧 SWS는 4까지다. 이것은 위 표의 둘째 줄 $$\text{SWS} \le N/2$$와 같은 답이다. $$N$$이 짝수라 $$\text{SWS} < (N+1)/2$$와 $$\text{SWS} \le N/2$$가 같은 정수를 고르기 때문이다. 직관으로 말하면 번호는 번호 공간의 절반 안을 오가며 돈다.


## 증명

받는 쪽에 닿을 수 있는 프레임의 실제 번호가 좁은 구간 안에 있다는 것을 먼저 보이고, 그 구간 안에서 번호가 겹치지 않을 조건을 센다. 반대 방향은 반례를 직접 만든다.

<details markdown="1"><summary markdown="span">증명 펼치기</summary>


**기호.** 실제 번호(끝없이 세는 번호)를 $$a$$, 받는 쪽의 NFE(다음에 기다리는 실제 번호)를 $$r$$이라 한다. 받는 창은 $$r, r+1, \dots, r + \text{RWS} - 1$$이다. 받는 쪽은 헤더의 $$a \bmod N$$만 보고, 창 안의 번호 중 나머지가 같은 것을 그 프레임의 번호로 믿는다. 보내는 쪽의 LAR(아직 확인 안 된 첫 프레임)을 $$L$$이라 한다. 보낸 프레임은 언제나 $$L \le a \le L + \text{SWS} - 1$$이다([송신 쪽 항등식](/Hongs_Blog/studies/computer-communication/sliding-window-algorithm/)). 앞서 온 프레임은 모두 바르게 알아봤다고 하고, 다음 프레임 하나를 본다(수학적 귀납법).

**1단계: 닿는 프레임의 범위.** 받는 쪽의 NFE가 $$r$$일 때 닿는 프레임은 $$r - \text{SWS} \le a \le r + \text{SWS} - 1$$이다.
- 위쪽: 그 프레임을 보낸 순간 보내는 쪽의 $$L$$은 받는 쪽이 보낸 ACK 값이다. ACK 값은 그때의 NFE이고 NFE는 줄지 않으므로 $$L \le r$$이다. 그래서 $$a \le L + \text{SWS} - 1 \le r + \text{SWS} - 1$$.
- 아래쪽: 링크가 순서를 바꾸지 않으므로, 이 프레임보다 먼저 닿은 프레임은 모두 이 프레임보다 먼저 보낸 것이다. 그 순간까지 보낸 가장 큰 번호는 $$L + \text{SWS} - 1 \le a + \text{SWS} - 1$$이다($$a \ge L$$이므로). NFE는 받은 가장 큰 번호보다 많아야 1 크므로 $$r \le a + \text{SWS}$$, 곧 $$a \ge r - \text{SWS}$$.

**2단계: 겹치지 않을 조건.** 받는 쪽이 틀리는 경우는 $$a$$가 창 밖인데 창 안의 어떤 $$b$$와 나머지가 같을 때, 곧 $$b - a$$가 0이 아닌 $$N$$의 배수일 때다.
- $$a$$가 창보다 앞($$r - \text{SWS} \le a \le r - 1$$): $$1 \le b - a \le \text{SWS} + \text{RWS} - 1$$이다. $$\text{SWS} + \text{RWS} \le N$$이면 $$b - a \le N - 1$$이라 $$N$$의 배수가 될 수 없다.
- $$a$$가 창보다 뒤($$r + \text{RWS} \le a \le r + \text{SWS} - 1$$): $$1 \le a - b \le \text{SWS} - 1 \le N - 2$$라 역시 $$N$$의 배수가 될 수 없다($$\text{RWS} \ge 1$$이므로 $$\text{SWS} \le N - 1$$).

그래서 $$\text{SWS} + \text{RWS} \le N$$이면 받는 쪽은 언제나 바르게 알아본다.

**보내는 쪽의 ACK.** 보내는 쪽에 닿는 누적 ACK 값 $$v$$는 $$L \le v \le L + \text{SWS}$$이다(ACK 값은 줄지 않고 순서대로 닿으며, 보낸 것보다 많이 확인할 수 없다). 값이 $$\text{SWS} + 1 \le N$$가지라 나머지가 겹치지 않는다.

**반대 방향(반례).** $$\text{SWS} + \text{RWS} > N$$이라 하자. 보내는 쪽이 $$0, 1, \dots, \text{SWS} - 1$$을 보내고, 모두 닿고, ACK가 모두 사라진다. 받는 창은 $$\text{SWS}, \dots, \text{SWS} + \text{RWS} - 1$$이고, $$\text{SWS} + \text{RWS} - 1 \ge N$$이라 이 창에 실제 번호 $$N$$이 들어 있다. 보내는 쪽이 타이머가 끝나 프레임 0을 다시 보내면 헤더 번호는 $$0 = N \bmod N$$이다. 받는 쪽은 이 옛 프레임을 실제 번호 $$N$$의 새 프레임으로 받는다.

</details>

<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 번호 2~6개, 모든 SWS·RWS 조합에서 모든 사건 순서(보내기, 다시 보내기, 도착, 분실)를 빠짐없이 따라가 "오류가 있다 ⇔ SWS + RWS > N"을 확인했다. 3비트의 대표 경우(창 7은 오류, 창 4는 안전, 7과 1은 안전, 6과 3은 오류), 4비트 카드의 경계값, 그림 1과 같은 경우(번호 4개, 창 3)의 반례, $$(N+1)/2$$ 규칙의 최대 창이 1~8비트 모두 $$N/2$$임도 확인했다 — [61_sequence-number-space_verify.py](/Hongs_Blog/studies/computer-communication/code/61_sequence-number-space_verify/). 그림의 값은 [61_sequence-number-space_plot.py](/Hongs_Blog/studies/computer-communication/code/61_sequence-number-space_plot/)가 확인한다. 조건 자체는 위 증명으로 보였고, 전수 검사는 작은 경우를 실험으로 확인한 것이다.</div>

</div>


## 스스로 설명해 보기

1. "닿는 프레임은 $$a \ge r - \text{SWS}$$이다"
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   링크가 순서를 바꾸지 않아, 이 프레임보다 먼저 닿은 것은 모두 먼저 보낸 것이다. 이 프레임을 보낼 때 보낸 번호는 $$a + \text{SWS} - 1$$을 넘지 못했다(창이 $$a$$ 이상에서 시작하므로). 그러니 NFE는 $$a + \text{SWS}$$를 넘지 못한다.
   </details>
2. "$$\text{SWS} + \text{RWS} \le N$$이면 창보다 앞의 옛 프레임은 창 안의 번호와 겹치지 않는다"
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   옛 프레임과 창 안의 번호는 실제 번호로 많아야 $$\text{SWS} + \text{RWS} - 1 \le N - 1$$만큼 떨어져 있다. 나머지가 같으려면 정확히 $$N$$의 배수만큼 떨어져야 하므로 겹칠 수 없다.
   </details>
3. "받는 쪽이 순서가 어긋난 프레임을 버리면 $$N > \text{SWS}$$로 충분하다"
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   버리면 받는 창은 NFE 한 칸뿐이라 RWS = 1이다. $$\text{SWS} + 1 \le N$$이 곧 $$N > \text{SWS}$$다.
   </details>

- 핵심 아이디어는?
  <details class="inline-fold" markdown="1"><summary markdown="span">답</summary>
  받는 쪽에 닿을 수 있는 실제 번호가 NFE 앞뒤로 좁은 구간에 갇혀 있다는 것을 보이고, 그 구간이 번호 원을 한 바퀴 넘지 않게 원을 크게 잡는다.
  </details>
- 이 방법을 쓸 수 있는 다른 상황은?
  <details class="inline-fold" markdown="1"><summary markdown="span">답</summary>
  정해진 칸에 돌려 쓰는 번호나 시각을 비교하는 모든 곳. 예: 몇 비트짜리 카운터가 넘쳐 0으로 돌아와도 두 값의 차이가 공간의 절반보다 작다는 것이 보장되면 어느 쪽이 나중인지 가릴 수 있다.
  </details>

## 예제

**문제 1.** 번호 칸이 4비트다. Selective Repeat(SWS = RWS)으로 쓸 수 있는 가장 큰 창은?
- *번호 개수를 센다.* $$N = 2^4 = 16$$.
- *받는 쪽 동작으로 RWS를 정한다.* Selective Repeat이라 RWS = SWS.
- *조건에 넣는다.* $$2 \cdot \text{SWS} \le 16$$이라 SWS ≤ 8. $$(\text{MaxSeqNum}+1)/2$$ 규칙으로도 $$\text{SWS} < 17/2 = 8.5$$라 8이다.

**문제 2.** 3비트 번호, 보내는 창 6, 받는 창 3은 안전한가? 아니면 깨지는 사건 순서를 만들라.
- *조건을 본다.* $$6 + 3 = 9 > 8$$이라 깨진다.
- *반례를 만든다.* 0~5를 보내고 모두 닿고 ACK가 모두 사라진다. 받는 창은 6, 7, 0이다(실제 번호 6, 7, 8).
- *옛 프레임을 다시 보낸다.* 0을 다시 보내면 받는 쪽은 실제 8번째 프레임으로 받는다.

**경계 사례.**
- $$N = \text{SWS} + \text{RWS}$$에서 딱 맞게 안전하다. 3비트, 창 4와 4가 그렇다(그림 2 오른쪽).
- SWS = $$N$$이면 받는 쪽이 버리기만 해도 깨진다. 3비트, 창 8, 받는 창 1이면 0~7을 받고 ACK가 사라진 뒤 다시 온 0을 새 8번째로 받는다[^s4].

**가정을 뺐을 때.** 링크가 순서를 바꾸면(아주 늦게 도착하는 옛 프레임이 있으면) 1단계의 아래쪽 범위가 깨진다. 옛 프레임이 얼마나 늦게 올지 한계가 없으면 어떤 $$N$$도 충분하지 않다. 이 조건은 프레임이 보낸 순서대로 닿는 점대점 링크를 위한 것이다[^s4].

## 활용

- **헤더 칸 정하기.** 쓰고 싶은 창 크기가 정해지면 번호 칸은 받는 쪽 동작에 맞춰 잡는다. 슬라이딩 윈도우 구현 코드는 번호를 1바이트(0~255, 256개)에 담고 "창은 128까지"라고 적는다. $$256 / 2 = 128$$이 위 규칙 그대로다([슬라이딩 윈도우 구현](/Hongs_Blog/studies/computer-communication/sliding-window-implementation/)).
- **넉넉히 잡기.** 요즘은 대역폭이 커서 헤더를 아끼기보다, 나중에 기능을 늘릴 것까지 생각해 번호 칸을 넉넉히 잡는 추세다. 핵심은 "창 크기보다 크기만 하면 된다"가 아니라 "번호가 너무 빨리 돌아오지 않게 넉넉히"다.
- **문제에서 알아보는 신호.** "순서 번호 필드가 $$k$$비트", "최대 창 크기", "ACK를 모두 잃어버림", "옛 프레임을 새것으로" 같은 말이 나오면 먼저 받는 쪽이 순서가 어긋난 프레임을 저장하는지 보고 RWS를 정한다.
- **흔한 실수.** 받는 쪽 동작을 보지 않고 $$N > \text{SWS}$$만 확인하는 것. 비트 수 $$k$$와 번호 개수 $$2^k$$를 섞는 것. MaxSeqNum을 가장 큰 번호(3비트면 7)로 읽어 창을 3으로 잡는 것(안전하지만 한 칸을 버린다)[^s3].

## 연결

- 선수: [ARQ와 순서 번호](/Hongs_Blog/studies/computer-communication/arq-sequence-number/)(번호가 왜 필요한가), [슬라이딩 윈도우](/Hongs_Blog/studies/computer-communication/sliding-window/), [Go-Back-N](/Hongs_Blog/studies/computer-communication/go-back-n/), [Selective Repeat](/Hongs_Blog/studies/computer-communication/selective-repeat/)(받는 쪽 동작이 조건을 바꾼다)
- 관련: [슬라이딩 윈도우 세부 알고리즘](/Hongs_Blog/studies/computer-communication/sliding-window-algorithm/)(SWS, RWS, NFE의 뜻), [Go-Back-N과 Selective Repeat 비교](/Hongs_Blog/studies/computer-communication/gbn-sr-compared/)(필요한 번호 공간의 차이), [슬라이딩 윈도우 구현](/Hongs_Blog/studies/computer-communication/sliding-window-implementation/)(1바이트 번호와 원형 큐)

## 자주 하는 오해

<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"번호 가짓수가 창 크기보다 크기만 하면 안전하다"</div>

받는 쪽이 순서가 어긋난 프레임을 받아 두면 틀렸다. 확인을 기다리는 프레임끼리 번호가 겹치지 않으니 그럴듯해 보인다. 하지만 받는 쪽은 이미 창을 앞으로 옮겼는데 보내는 쪽은 ACK를 못 받아 옛 프레임을 다시 보낼 수 있다. 그러면 옛 번호와 받는 창이 겹친다. 번호 4개, 창 3에서 실제로 옛 0번을 새 4번째로 받는 사건 순서가 있다(그림 1). 받는 쪽이 받아 둘 칸 수까지 더해 $$\text{SWS} + \text{RWS} \le N$$을 확인한다.

</div>


<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"Go-Back-N이면 언제나 번호가 창보다 하나만 많으면 된다"</div>

받는 쪽이 순서가 어긋난 프레임을 버릴 때만 맞다. Go-Back-N에서도 받는 쪽이 순서가 어긋난 프레임을 저장해 둘 수 있다([세부 알고리즘](/Hongs_Blog/studies/computer-communication/sliding-window-algorithm/)의 받는 쪽). 그러면 RWS가 1보다 커서 조건이 $$\text{SWS} \le N - \text{RWS}$$로 바뀐다. 4비트, 받는 창 4면 SWS는 15가 아니라 12까지다. 정책 이름이 아니라 받는 창 크기를 보고 판단한다[^s2].

</div>


## 확인 문제

<details markdown="1"><summary markdown="span"><b>C1</b> 번호 공간 크기 N, 보내는 창 SWS, 받는 창 RWS 사이의 안전 조건을 쓰고, 받는 쪽이 순서가 어긋난 프레임을 버릴 때와 Selective Repeat일 때 각각 어떻게 바뀌는지 쓰라.</summary>


**답:** $$\text{SWS} + \text{RWS} \le N$$. 버리면 RWS = 1이라 $$\text{SWS} \le N - 1$$($$N > \text{SWS}$$). Selective Repeat은 RWS = SWS라 $$\text{SWS} \le N/2$$.<br>
**이유:** 보내는 쪽이 다시 보낼 수 있는 번호와 받는 쪽이 받아 줄 번호가 번호 원에서 겹치지 않아야 한다. 조건은 링크가 순서를 바꾸지 않을 때의 것이다.

</details>

<details markdown="1"><summary markdown="span"><b>C2</b> 번호 칸이 4비트다. (a) 받는 쪽이 순서가 어긋난 프레임을 버리는 Go-Back-N, (b) Selective Repeat(SWS = RWS), (c) 받는 쪽이 4칸까지 받아 두는 Go-Back-N에서 쓸 수 있는 가장 큰 SWS는?</summary>


**답:** (a) 15, (b) 8, (c) 12.<br>
**이유:** $$N = 16$$. (a) $$\text{SWS} + 1 \le 16$$. (b) $$2\,\text{SWS} \le 16$$. (c) $$\text{SWS} + 4 \le 16$$. 하나씩 더 늘리면(16, 9, 13) 검증 코드에서 반례가 나온다.<br>
**흔한 오답:** (a)를 16으로 답하는 것. 확인을 기다리는 16개가 0~15를 모두 쓰면, ACK가 사라졌을 때 다시 온 0을 새 16번째로 받는다.

</details>

<details markdown="1"><summary markdown="span"><b>C3</b> 3비트 번호에서 보내는 창 5, 받는 창 5로 운영한다. 받는 쪽이 옛 프레임을 새것으로 받는 사건 순서를 하나 만들라.</summary>


**답:** 0~4를 보내고 모두 닿는다. 받는 쪽은 NFE = 5, 받는 창은 5, 6, 7, 0, 1(실제 번호 5~9)이다. ACK가 모두 사라진다. 보내는 쪽이 타이머가 끝나 0을 다시 보낸다. 받는 쪽은 번호 0을 창 안의 실제 8번째 프레임으로 받는다.<br>
**이유:** $$5 + 5 = 10 > 8$$이라 받는 창이 번호 원을 한 바퀴 넘어 0과 1을 다시 덮는다. 0~3만 보내고 0을 다시 보내도 받는 창 4, 5, 6, 7, 0에 0이 들어 있어 같은 일이 생긴다(검증 코드가 찾은 가장 짧은 반례).

</details>

<details markdown="1"><summary markdown="span"><b>C4</b> 받는 쪽이 순서가 어긋난 프레임을 그냥 버린다면 그림 1의 (가)에서 무슨 일이 일어나는가? 이 차이로 "번호가 창보다 하나 많으면 충분하다"가 언제 맞는지 설명하라.</summary>


**답:** F2까지 받은 받는 쪽은 번호 3만 기다린다. 번호 0이 오면 기다리던 번호가 아니라 버리고, 옛 F0을 새것으로 받지 않는다. 받는 쪽이 한 칸(RWS = 1)만 받아 주면 받아 줄 번호가 하나뿐이라, 보내는 쪽이 다시 보낼 수 있는 SWS개 번호와 겹치지 않으려면 $$\text{SWS} + 1 \le N$$이면 된다.<br>
**흔한 오답:** "버리면 데이터를 잃는다." 버린 프레임은 보내는 쪽이 다시 보내므로 잃지 않는다. 대가는 다시 보내는 양이 늘어나는 것이다.

</details>

<details markdown="1"><summary markdown="span"><b>C5</b> 3비트 번호, SWS = RWS. 규칙 SWS < (MaxSeqNum + 1)/2에 MaxSeqNum = 8을 넣은 답과 7을 넣은 답은 각각 무엇이고, 어느 쪽이 안전한 최대 창인가?</summary>


**답:** 8을 넣으면 SWS < 4.5라 4, 7을 넣으면 SWS < 4라 3. 안전한 최대 창은 4다. MaxSeqNum은 번호의 개수(8)다.<br>
**이유:** 창 4와 4는 $$4 + 4 = 8 \le 8$$로 안전하고, 창 5는 반례가 있다. 7을 넣은 3도 안전하지만 한 칸을 덜 쓴다.

</details>

<details markdown="1"><summary markdown="span"><b>C6</b> 증명 1단계에서 "닿는 프레임의 실제 번호는 NFE − SWS 이상이다"는 어떤 가정에서 나오는가? 그 가정이 깨지면 어떻게 되는가?</summary>


**답:** 링크가 프레임 순서를 바꾸지 않는다는 가정이다. 그래서 이 프레임보다 먼저 닿은 프레임은 모두 이 프레임보다 먼저 보낸 것이고, 그때 보낸 번호는 이 프레임 번호 + SWS − 1을 넘지 못한다. 가정이 깨져 옛 프레임이 한없이 늦게 올 수 있으면 아래쪽 범위가 없어져 어떤 번호 공간도 충분하지 않다.

</details>

[^s1]: [61_sequence-number-space_plot.py](/Hongs_Blog/studies/computer-communication/code/61_sequence-number-space_plot/)가 그렸다. (가)에서 받는 쪽은 번호 0을 4번째로 믿고 3번째(번호 3)가 비어 있으므로 저장만 하고 ACK를 보내지 않는다.
[^s2]: 이 조건은 표준 교재(Peterson & Davie, *Computer Networks: A Systems Approach*, 2.5.2절; Kurose & Ross, *Computer Networking*, 3.4절의 Selective Repeat 창 크기 문제)의 결론을 받는 창 크기로 일반화한 것이다. 검증 코드는 누적 ACK 모형으로 전수 검사했다. Selective Repeat의 개별 ACK에서도 받는 쪽 논증(1·2단계)은 같다.
[^s3]: MaxSeqNum을 번호의 개수로 읽은 것은 Peterson & Davie 2.5.2절이 MaxSeqNum을 쓸 수 있는 번호의 개수로 두는 데 따랐다 [확인필요].
[^s4]: 숫자는 검증 코드로 확인했다.
{% endraw %}
