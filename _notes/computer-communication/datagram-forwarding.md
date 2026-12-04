---
layout: "note"
title: "데이터그램 포워딩"
display_title: "데이터그램 포워딩 (Datagram Forwarding)"
kind: "concept"
kind_label: "알고리즘"
num: "91"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
aliases: ["Datagram Forwarding", "IP Forwarding", "IP 포워딩", "포워딩 테이블", "Forwarding Table", "다음 홉", "Next Hop", "기본 라우터", "Default Router", "디폴트 라우터"]
description: "편지를 받은 우체국이 주소의 \"시·구\"만 보고 다음에 넘길 우체국을 고르듯, IP 패킷을 받은 기기는 목적지 주소의 네트워크 부분만 보고 다음에 넘길 곳 하나를 고른다. 목적지가 나와 같은 네트워크에 있으면 바로 건네주고, 아니면 표에 적힌 라우터에게 맡긴다. 이 한 걸음을 출발지…"
prev_url: "/studies/computer-communication/ip-address/"
prev_title: "IP 주소와 클래스"
next_url: "/studies/computer-communication/address-change-in-forwarding/"
next_title: "전달 과정에서 바뀌는 주소"
math: true
mermaid: false
code_count: 2
code_files: [{"t": "91_datagram-forwarding_impl.py", "u": "/studies/computer-communication/code/91_datagram-forwarding_impl/", "r": "구현"}, {"t": "91_datagram-forwarding_plot.py", "u": "/studies/computer-communication/code/91_datagram-forwarding_plot/", "r": "그림 생성"}]
permalink: "/studies/computer-communication/datagram-forwarding/"
---
{% raw %}
<div class="callout callout-summary" markdown="1">
<div class="callout-title callout-title--default" markdown="span">요약</div>

편지를 받은 우체국이 주소의 "시·구"만 보고 다음에 넘길 우체국을 고르듯, IP 패킷을 받은 기기는 목적지 주소의 네트워크 부분만 보고 다음에 넘길 곳 하나를 고른다. 목적지가 나와 같은 네트워크에 있으면 바로 건네주고, 아니면 표에 적힌 라우터에게 맡긴다. 이 한 걸음을 출발지의 컴퓨터와 길 위의 라우터가 모두 똑같은 방식으로 되풀이해서 패킷이 끝까지 간다. 단, 각 기기의 표가 서로 맞게 짜여 있어야 하고, 표가 어긋나 패킷이 맴돌면 패킷 안의 남은 수명이 다 닳을 때 버려진다.

</div>


## 예시로 보기

IP는 여러 네트워크 위에 얹혀 있는 층이다. IP끼리는 "H1 → R1 → R2 → R3 → H8"처럼 IP 기기들을 차례로 거쳐 간다고 생각한다. 하지만 실제로 비트를 실어 나르는 것은 그 아래의 이더넷이나 FDDI다. IP는 아래층에 "이것 좀 보내 줘"라고 맡겨야 한다.

맡길 때 데이터만 내려보내면 아래층은 누구에게 보내야 할지 모른다. 같은 H1이라도 H3에게 보낼 때는 H3에게 바로, H8에게 보낼 때는 라우터 R1에게 보내야 한다. 라우터가 여럿이면 목적지 방향에 따라 다른 라우터를 골라야 한다. 그래서 IP는 맡길 때마다 두 가지를 정해서 함께 넘긴다.

1. 다음에 받을 IP 기기. 이것을 다음 홉(next hop)이라고 부른다. 홉(hop)은 "한 번 뛰기"라는 뜻으로, 링크 하나를 건너는 일을 말한다.
2. 그 다음 홉의 아래층 주소. 이더넷이면 MAC 주소다. 아래층은 IP 주소를 알아듣지 못하기 때문이다.

이 문서는 1번을 고르는 방법이다. 2번, 곧 IP 주소에서 MAC 주소를 알아내는 방법은 [ARP](/Hongs_Blog/studies/computer-communication/arp/)가 맡는다.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/91_datagram-forwarding_fig1.svg" alt="그림" width="465" height="308" loading="lazy">

그림은 네트워크 네 개가 라우터 셋으로 이어진 인터넷이다. 위쪽의 가로선이 네트워크 1(이더넷), 왼쪽 가로선이 네트워크 2(이더넷), 아래쪽 고리가 네트워크 3(FDDI), 오른쪽 R2–R3 사이 선이 네트워크 4(점대점)다. 기기 이름 아래 괄호는 IP 주소를 (네트워크 번호, 호스트 번호)로 줄여 쓴 것이다. 라우터는 붙은 네트워크마다 주소가 하나씩 있다[^s1].

### 포워딩 테이블

"목적지가 나와 같은 네트워크인가?"를 매번 계산하는 대신, 기기마다 표를 하나 둔다. 표의 한 줄은 "목적지 네트워크 번호 → 다음 홉"이다. 다음 홉 칸에 "인터페이스"라고 적혀 있으면 그 네트워크에 직접 붙어 있으니 목적지에게 바로 보내라는 뜻이다. 인터페이스는 기기가 네트워크에 붙는 연결 지점, 곧 랜카드다.

R2의 표는 다음과 같다.

| 목적지 네트워크 | 다음 홉 |
|---|---|
| 1 | R3 |
| 2 | R1 |
| 3 | 인터페이스 1 (FDDI) |
| 4 | 인터페이스 0 (점대점) |

H7 같은 끝단 호스트의 표는 훨씬 짧다. 밖으로 나가는 출구가 R3 하나뿐이기 때문이다.

| 목적지 네트워크 | 다음 홉 |
|---|---|
| 1 | 인터페이스 |
| 그 밖 | R3 |

"그 밖"으로 가는 곳, 곧 표에 따로 적히지 않은 목적지를 모두 맡는 라우터를 기본 라우터(default router)라고 부른다. 호스트마다 기본 라우터가 하나씩 정해져 있다.

## 알고리즘

### 입력과 출력

- 입력: 데이터그램 하나(헤더에 목적지 IP 주소 $$D$$가 있다), 이 기기의 포워딩 테이블 $$T$$.
- 출력: 다음 홉 $$N$$과 그 아래층 주소를 정해 아래층에 맡긴다. 또는 내가 목적지면 위층으로 올린다. 또는 버린다.
- 언제 도나: 출발지에서는 위층이 "보내 줘"라고 할 때, 라우터에서는 아래층에서 데이터그램이 올라올 때다.

### 의사코드

```
FORWARD(datagram, T):
    D ← datagram.목적지주소
    if D가 내 주소 중 하나이면
        위층(datagram.Protocol이 가리키는 것)으로 올린다; 끝
    if 나는 라우터이면                       # 출발지 호스트는 이 두 줄을 건너뛴다
        datagram.TTL ← TTL − 1; TTL이 0이면 버린다; 체크섬을 다시 계산한다
    net ← D의 네트워크 부분                  # 클래스로 자르는 위치를 안다
    entry ← T[net]이 있으면 T[net], 없으면 T[그 밖]   # 없고 기본값도 없으면 버린다
    if entry = 인터페이스 i
        N ← D                                 # 같은 네트워크: 목적지에게 바로
    else
        N ← entry                             # 다른 네트워크: 그 라우터에게
    addr ← N의 아래층 주소 (ARP로 알아낸다)
    인터페이스 i의 아래층에 (datagram, addr)를 맡긴다
```

출발지 호스트와 라우터가 같은 코드를 돌린다는 점이 중요하다. 휴대폰이 핫스팟을 켜면 호스트이면서 라우터가 된다. 이때 다른 IP 코드로 바꿔 끼우지 않는다. 인터넷이 네트워크를 계속 이어 붙여 커질 수 있는 것도 모든 IP 기기가 같은 알고리즘을 쓰기 때문이다.

### 실행 추적: H7 → H8, H7 → H1

H7 → H8은 한 번으로 끝난다. H7은 목적지 (1,8)의 네트워크 부분 1을 꺼내 표에서 찾는다. "인터페이스"가 나오니 다음 홉은 H8 자신이다. H8의 MAC 주소를 붙여 이더넷에 맡기면 H8이 받는다. 이 경우에만 IP 목적지와 프레임 목적지가 둘 다 H8이다.

H7 → H1은 네 번 맡긴다. 아래 표의 한 줄이 기기 하나가 FORWARD를 한 번 돈 것이다. 처음 TTL은 64로 잡았다[^s2].

| 맡기는 기기 | 표에서 찾은 줄 | 다음 홉 | 지나는 네트워크 | 프레임 출발지 → 목적지 | IP 출발지 → 목적지 | 선 위의 TTL |
|---|---|---|---|---|---|---|
| H7 | 그 밖 → R3 | R3 | 1 (이더넷) | H7 MAC → R3 MAC | (1,7) → (2,1) | 64 |
| R3 | 2 → R2 | R2 | 4 (점대점) | 주소 없음 | (1,7) → (2,1) | 63 |
| R2 | 2 → R1 | R1 | 3 (FDDI) | R2 MAC → R1 MAC | (1,7) → (2,1) | 62 |
| R1 | 2 → 인터페이스 | H1 | 2 (이더넷) | R1 MAC → H1 MAC | (1,7) → (2,1) | 61 |

표를 세로로 읽으면 두 가지가 보인다. 프레임의 주소 칸은 줄마다 바뀐다. IP 주소 칸은 처음부터 끝까지 그대로다. 이 차이는 [전달 과정에서 바뀌는 주소](/Hongs_Blog/studies/computer-communication/address-change-in-forwarding/)에서 더 자세히 다룬다.

R3 → R2 줄의 프레임 주소가 비어 있는 까닭은 네트워크 4가 두 기기만 잇는 점대점 링크라서다. 선 건너편에 받을 기기가 하나뿐이라 누구에게 보내는지 적을 필요가 없다[^s3].

<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: H7→H8과 H7→H1의 홉별 다음 홉·네트워크·프레임 주소·TTL, IP 주소가 끝까지 그대로인 것, 카드 C1·C5의 답, 호스트 여덟 대의 모든 쌍(56쌍)이 목적지에 닿고 거치는 홉 수가 가장 짧은 경로와 같은 것을 실행으로 확인했다(실험) — [91_datagram-forwarding_impl.py](/Hongs_Blog/studies/computer-communication/code/91_datagram-forwarding_impl/). 그림은 [91_datagram-forwarding_plot.py](/Hongs_Blog/studies/computer-communication/code/91_datagram-forwarding_plot/)가 그렸다.</div>

</div>


## 정확성

FORWARD 한 번은 한 걸음만 책임진다. 패킷이 끝까지 가는 것은 기기들의 걸음이 이어진 결과다. 그래서 정확성은 "한 걸음이 맞다"와 "걸음이 이어지면 끝난다" 둘로 나눠 본다[^s4].

**전제.** 표가 서로 맞게 짜여 있다. 정확히는, 목적지 네트워크 $$n$$마다 각 기기에서 $$n$$까지 남은 라우터 수 $$d(\cdot)$$를 정할 수 있고, 표가 가리키는 다음 홉 $$N$$은 언제나 나와 같은 네트워크에 붙어 있으면서 $$d(N) < d(\text{나})$$다. 표를 이렇게 채우는 일은 라우팅이 맡는다([라우팅](/Hongs_Blog/studies/computer-communication/routing/)).

**한 걸음 동안 계속 맞는 것.** 다음 세 가지는 FORWARD가 돌기 전과 뒤에 모두 맞다.

1. 데이터그램의 IP 출발지·목적지 주소는 출발지가 쓴 값 그대로다. FORWARD는 이 칸을 읽기만 한다.
2. 지금 데이터그램을 가진 기기는 IP 기기(출발지, 라우터, 목적지 중 하나)다. 아래층에 맡길 때 받는 쪽을 다음 홉으로 지정하기 때문이다.
3. 선 위의 TTL은 "처음 값 − 지금까지 거친 라우터 수"다. 라우터만 1씩 줄이기 때문이다.

<details markdown="1"><summary markdown="span">증명 스케치 펼치기</summary>


- **처음:** 출발지가 헤더를 채운 직후에는 1, 2, 3이 모두 맞다. 거친 라우터가 0개이고 TTL은 처음 값이다.
- **한 걸음:** FORWARD는 주소 칸을 고치지 않으므로 1이 그대로다. 다음 홉은 표에서 나온 라우터이거나 목적지 자신이므로 2가 그대로다. 받은 쪽이 라우터면 TTL을 1 줄이므로 3이 그대로다.
- **끝 (표가 맞을 때):** 걸음마다 $$d$$가 1 이상 줄고, $$d$$는 0 이상의 정수다. 그래서 유한 번 안에 $$d = 0$$인 기기, 곧 목적지 네트워크에 붙은 기기에 닿는다. 그 기기의 표에는 목적지 네트워크가 "인터페이스"로 있으므로 목적지에게 바로 건넨다. 1에 따라 목적지 주소가 처음 그대로이니, 받은 기기는 그것이 자기 주소임을 알아보고 위층으로 올린다.
- **끝 (표가 틀렸을 때):** 표가 고리를 만들어도 3에 따라 TTL이 라우터마다 1씩 줄어든다. TTL은 처음 값 이하의 자연수이므로 많아야 처음 값만큼의 라우터를 지나고 버려진다. 버려지는 것까지만 보장되고, 전달은 보장되지 않는다.

이 논증은 증명 스케치다. 표가 전달 도중에 바뀌는 경우와 패킷이 사라지는 경우는 다루지 않는다.

</details>

### 스스로 설명해 보기

1. "목적지 주소의 네트워크 부분만 보고 다음 홉을 고른다."
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   IP 주소는 계층적이라 같은 네트워크의 기기는 네트워크 부분이 모두 같다([IP 주소와 클래스](/Hongs_Blog/studies/computer-communication/ip-address/)). 그래서 같은 네트워크의 기기들은 같은 방향으로 보내면 되고, 표에는 네트워크마다 한 줄만 있으면 된다.
   </details>
2. "entry가 인터페이스면 다음 홉은 D 자신이다."
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   인터페이스 줄은 그 네트워크에 직접 붙어 있다는 뜻이다. 목적지도 그 네트워크에 붙어 있으므로 라우터를 거치지 않고 아래층만으로 닿는다.
   </details>
3. "addr는 D가 아니라 N의 아래층 주소다."
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   아래층 네트워크는 자기 네트워크 안에서만 보낼 수 있다. 목적지가 다른 네트워크에 있으면 아래층은 거기까지 닿지 못한다. 그래서 같은 네트워크 안에 있는 다음 홉에게 보낸다.
   </details>
- 이 알고리즘의 핵심 아이디어는?
  <details class="inline-fold" markdown="1"><summary markdown="span">답</summary>
  전체 경로를 아무도 알 필요가 없다. 각 기기는 "목적지 네트워크 → 다음 한 걸음"만 알고, 그 한 걸음을 모두가 같은 규칙으로 되풀이한다.
  </details>
- 같은 생각을 쓰는 다른 곳은?
  <details class="inline-fold" markdown="1"><summary markdown="span">답</summary>
  [학습 브리지](/Hongs_Blog/studies/computer-communication/learning-bridge/)도 표에서 목적지를 찾아 나갈 포트 하나를 고른다. 다만 브리지의 표는 MAC 주소마다 한 줄이고 오가는 프레임을 보며 스스로 채운다. IP 표는 네트워크마다 한 줄이고 라우팅이 채운다.
  </details>

## 활용

- **시간.** 한 번 돌 때 일의 대부분은 표 찾기다. 네트워크 번호를 열쇠로 하는 해시 표라면 평균 $$O(1)$$, 줄을 처음부터 훑으면 표의 줄 수 $$\vert T\vert $$에 비례하는 $$O(\vert T\vert )$$다. 전체로는 거치는 라우터 수만큼 되풀이되고, 그 수는 처음 TTL을 넘지 않는다[^s5].
- **공간.** 표의 줄 수는 기기 수가 아니라 네트워크 수에 비례한다. 끝단 호스트는 두 줄이면 된다. 이것이 계층적 주소를 쓰는 이득이다.
- **실제 라우터.** 지금의 인터넷은 클래스 대신 [CIDR](/Hongs_Blog/studies/computer-communication/cidr/)을 써서 네트워크 부분의 길이가 줄마다 다르다. 그래서 표에서 "목적지와 앞부분이 가장 길게 일치하는 줄"을 찾는다. 기본 라우터는 길이 0인 줄(0.0.0.0/0)이 된다[^s5].
- **흔한 실수.**
  - 라우터에게 보내려고 IP 목적지를 라우터 주소로 바꾼다. 아래 '자주 하는 오해'를 본다.
  - 다음 홉의 IP 주소만 아래층에 넘긴다. 아래층은 MAC 주소가 있어야 보낼 수 있다.
  - "같은 네트워크인지"를 목적지 주소 전체로 비교한다. 네트워크 부분만 비교해야 한다.
- **구현.** [91_datagram-forwarding_impl.py](/Hongs_Blog/studies/computer-communication/code/91_datagram-forwarding_impl/)는 그림의 토폴로지와 모든 기기의 표를 담고, 홉마다 주소와 TTL을 기록한다. 직접 추적해 보려면 [패킷 전달 추적 연습](/Hongs_Blog/studies/computer-communication/forwarding-trace-practice/)을 푼다.

## 연결

- 선수: [IP 주소와 클래스](/Hongs_Blog/studies/computer-communication/ip-address/)(네트워크 부분을 꺼내는 법), [IP 패킷 헤더](/Hongs_Blog/studies/computer-communication/ip-header/)(목적지 주소와 TTL 칸), [데이터그램](/Hongs_Blog/studies/computer-communication/datagram/)(스위치마다 표를 보고 따로 보내는 방식), [캡슐화](/Hongs_Blog/studies/computer-communication/encapsulation/)(아래층에 맡기면 헤더가 씌워짐).
- 이어서: 다음 홉의 MAC 주소를 얻는 [ARP](/Hongs_Blog/studies/computer-communication/arp/), 표를 채우는 [라우팅](/Hongs_Blog/studies/computer-communication/routing/), 네트워크 부분을 더 잘게 나누는 [서브넷팅](/Hongs_Blog/studies/computer-communication/subnetting/).
- 비교: [학습 브리지](/Hongs_Blog/studies/computer-communication/learning-bridge/)의 표 찾기, [가상 회선 스위칭](/Hongs_Blog/studies/computer-communication/virtual-circuit/)의 회선 번호 찾기.

## 자주 하는 오해

<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"H7이 H1에게 보낼 때 R3를 거쳐야 하니, IP 목적지 주소를 R3로 바꿔서 보낸다."</div>

틀렸다. IP 목적지는 끝까지 H1이다. R3를 가리키는 것은 바깥에 씌운 이더넷 프레임의 목적지 MAC 주소뿐이다. 그럴듯해 보이는 까닭은 "다음 홉은 R3"라는 말과 "목적지"라는 말이 섞이기 때문이다. 실제로 IP 목적지를 R3로 바꾸면, R3는 그 데이터그램을 자기에게 온 것으로 보고 위층으로 올려 버린다. H1의 주소는 어디에도 남지 않으니 R3도 더는 보낼 곳을 모른다. 편지로 치면 속 봉투의 받는 사람은 그대로 두고, 우체국마다 바깥 봉투만 새로 씌우는 것이다. 확인하려면 실행 추적 표의 IP 칸과 프레임 칸을 세로로 비교한다.

</div>


<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"라우터와 호스트는 포워딩하는 방식이 다르다."</div>

틀렸다. 둘 다 같은 FORWARD를 돌린다. 호스트는 표가 두 줄(내 네트워크, 그 밖)로 짧을 뿐이다. 다른 점은 호스트가 남의 데이터그램을 넘겨주지 않는다는 것과, 출발지일 때는 TTL을 줄이지 않는다는 것 정도다[^s6].

</div>


## 확인 문제

<details markdown="1"><summary markdown="span"><b>C1</b> 그림의 인터넷에서 H8이 H5에게 데이터그램을 보낸다(처음 TTL 64). 맡기는 기기마다 다음 홉, 지나는 네트워크, 프레임 목적지, 선 위의 TTL을 적어라.</summary>


**답:**

| 맡기는 기기 | 다음 홉 | 네트워크 | 프레임 목적지 | TTL |
|---|---|---|---|---|
| H8 | R3 (기본 라우터) | 1 | R3 MAC | 64 |
| R3 | R2 (표: 3 → R2) | 4 | 없음(점대점) | 63 |
| R2 | H5 (표: 3 → 인터페이스) | 3 | H5 MAC | 62 |

**흔한 오답:** R2에서 다시 R1로 보내는 것. R2는 네트워크 3에 직접 붙어 있어 H5에게 바로 건넨다. IP 목적지는 세 줄 모두 H5 (3,5)다.

</details>

<details markdown="1"><summary markdown="span"><b>C2</b> 의사코드 FORWARD가 하는 일을 쉬운 말로 한 문장에 써라.</summary>


**답:** 받은 데이터그램의 목적지 네트워크를 표에서 찾아, 같은 네트워크면 목적지에게 바로, 아니면 표가 가리키는 라우터에게 그 기기의 아래층 주소를 붙여 아래층에 맡긴다.<br>
**흔한 오답:** "목적지까지의 경로를 찾는다." FORWARD는 경로 전체를 모르고 다음 한 걸음만 정한다.

</details>

<details markdown="1"><summary markdown="span"><b>C3</b> 포워딩 테이블이 호스트 하나하나가 아니라 목적지 네트워크마다 한 줄인 이유는 무엇이고, 그것이 가능한 이유는 무엇인가?</summary>


**답:** 이유는 표 크기다. 인터넷의 기기는 수십억 대라 기기마다 한 줄이면 표가 감당할 수 없이 커진다. 가능한 이유는 IP 주소가 계층적이라 같은 네트워크의 기기는 네트워크 부분이 같기 때문이다. 같은 네트워크로 가는 데이터그램은 모두 같은 다음 홉으로 보내면 된다.<br>
**흔한 오답:** "라우터가 호스트를 몰라도 되니까"만 쓰고, 왜 몰라도 되는지(계층적 주소)를 빠뜨리는 것.

</details>

<details markdown="1"><summary markdown="span"><b>C4</b> H7이 H1에게 보내면서 IP 목적지 주소를 R3의 주소 (1,R3)로 바꿔 보냈다고 하자. 무슨 일이 생기는가?</summary>


**답:** R3는 목적지가 자기 주소인 것을 보고 데이터그램을 자기 위층으로 올린다. H1의 주소는 데이터그램 어디에도 남아 있지 않아서 R3도 그 뒤 누구도 H1에게 보낼 방법이 없다. 데이터그램은 H1에 닿지 못한다.<br>
**이유:** 다음 홉은 IP 목적지가 아니라 프레임 목적지(MAC 주소)로만 나타낸다. IP 목적지는 길 위의 모든 라우터가 다음 홉을 고르는 데 쓰는 정보라 끝까지 그대로여야 한다.

</details>

<details markdown="1"><summary markdown="span"><b>C5</b> R2의 표에서 "2 → R1"이 실수로 "2 → R3"가 되었다. H7이 처음 TTL 8로 H1에게 보내면 데이터그램은 어떻게 되는가? 선을 몇 번 건너고, 어느 기기가 버리는가?</summary>


**답:** H7 → R3 → R2 → R3 → R2 …로 R2와 R3 사이를 오간다. 선을 8번 건넌 뒤, 8번째로 받은 R2가 TTL을 1에서 0으로 줄이고 버린다. H1에는 닿지 않는다.<br>
**이유:** R3는 네트워크 2를 R2로, 고장 난 R2는 다시 R3로 보내 고리가 생긴다. 라우터마다 TTL을 1씩 줄이므로 H7이 보낸 8은 R3에서 7, R2에서 6, …, 여덟 번째 수신자인 R2에서 0이 된다. TTL이 없다면 이 데이터그램은 영원히 돈다.

</details>

[^s1]: 네트워크 3에 붙은 호스트 H4~H6은 라우터가 둘(R1, R2)이라, 구현에서는 "2 → R1, 그 밖 → R2"로 표를 정했다.
[^s2]: 홉마다 줄어드는 모습을 보이려고 넣었다. 64는 리눅스 등이 흔히 쓰는 처음 값이다[확인필요].
[^s3]: 점대점 링크의 PPP 프레임에는 받는 쪽을 가리키는 주소가 없고, 주소 칸은 늘 0xFF로 고정이다(RFC 1662).
[^s4]: TTL을 줄이는 줄은 [IP 패킷 헤더](/Hongs_Blog/studies/computer-communication/ip-header/)의 TTL 설명을 따랐다(RFC 791). 의사코드는 단편화를 생략했다.
[^s5]: CIDR에서의 표 찾기는 RFC 4632를 따랐다.
[^s6]: 출발지가 TTL을 줄이지 않는 것은 RFC 791과 RFC 1812(라우터 요구 사항)를 따랐다.
{% endraw %}
