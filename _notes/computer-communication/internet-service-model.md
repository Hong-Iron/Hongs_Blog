---
layout: "note"
title: "인터넷과 IP 서비스 모델"
display_title: "인터넷과 IP 서비스 모델 (Internet Service Model)"
kind: "concept"
kind_label: "모델"
num: "86"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
aliases: ["Internet Service Model", "IP Service Model", "IP", "Internet Protocol", "인터네트워킹", "Internetworking", "최선 노력 전달", "Best-effort Delivery", "전역 주소 체계", "Global Addressing Scheme", "네트워크의 연속", "Concatenation of Networks", "라우터", "Router"]
description: "나라마다 우편 제도가 달라도 국제 우편이 오가는 것은, 주소를 한 가지 양식으로 쓰게 하고 나라 사이의 국제우체국에서만 그 양식을 보기 때문이다. 인터넷도 같다. 이더넷, 전용선처럼 제각각인 네트워크는 그대로 두고 그 위에 한 가지 약속(IP)을 얹어, 양 끝 컴퓨터와 네트워크가 …"
prev_url: "/studies/computer-communication/atm/"
prev_title: "ATM"
next_url: "/studies/computer-communication/repeater-bridge-router/"
next_title: "리피터·브리지·라우터 비교"
math: true
mermaid: true
code_count: 2
code_files: [{"t": "86_internet-service-model_plot.py", "u": "/studies/computer-communication/code/86_internet-service-model_plot/", "r": "그림 생성"}, {"t": "86_internet-service-model_verify.py", "u": "/studies/computer-communication/code/86_internet-service-model_verify/", "r": "검증"}]
permalink: "/studies/computer-communication/internet-service-model/"
---
{% raw %}
<div class="callout callout-summary" markdown="1">
<div class="callout-title callout-title--default" markdown="span">요약</div>

나라마다 우편 제도가 달라도 국제 우편이 오가는 것은, 주소를 한 가지 양식으로 쓰게 하고 나라 사이의 국제우체국에서만 그 양식을 보기 때문이다. 인터넷도 같다. 이더넷, 전용선처럼 제각각인 네트워크는 그대로 두고 그 위에 한 가지 약속(IP)을 얹어, 양 끝 컴퓨터와 네트워크가 맞닿는 곳의 장치(라우터)에서만 쓴다. 덕분에 어떤 네트워크든 쉽게 붙는다. 대신 IP는 패킷이 꼭 닿는다고 약속하지 않는다. 잃거나, 순서가 바뀌거나, 겹치거나, 한참 늦게 올 수 있고, 믿을 만한 전달은 그 위의 TCP가 맡는다.

</div>


## 예시로 보기

이더넷 둘, FDDI 링 하나, 점대점 전용선 하나가 이어진 [인터네트워크](/Hongs_Blog/studies/computer-communication/internetwork/)가 있다. H1(이더넷)이 H8(다른 이더넷)에게 보내려면 FDDI와 전용선을 건너야 한다. 네 네트워크는 프레임 모양도, 주소 쓰는 법도 다르다. 말이 다른 사람끼리 이야기해야 하는 상황이다.

말이 다른 사람들이 국제회의를 한다면 방법은 둘이다. 통역사를 두거나(번역), 회의 언어를 하나 정해 모두 그 말을 쓰는 것(표준)이다. 네트워크가 몇 개 안 되고 서로 잇는 일이 가끔이라면 번역이 간단하다. 하지만 인터넷을 만든 사람들은 서로 다른 네트워크를 잇는 일이 특별한 경우가 아니라 늘 있는 일이라고 보았다.

네트워크 종류가 $$n$$개일 때 두 종류마다 번역기를 하나씩 두면 번역기가 $$\binom{n}{2} = n(n-1)/2$$개 필요하다. 종류가 10개면 45개다. 11번째 기술이 나오면 기존 10개와 각각 통하는 번역기 10개를 새로 만들어야 한다. 표준을 정하면 종류마다 표준과 통하는 모듈 하나씩, 10개면 된다. 새 기술은 표준 하나만 맞추면 모든 네트워크와 통한다.

그래서 IP는 표준 쪽을 골랐다. 다만 전화 회사들처럼 네트워크 기술 자체를 하나로 통일하지 않았다. 있는 네트워크는 그대로 두고, 그 위에 표준을 하나 얹었다.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/86_internet-service-model_fig1.svg" alt="그림" width="600" height="433" loading="lazy">

위쪽은 네 네트워크와 그 사이를 잇는 라우터 R1~R3이다. 아래쪽은 H1이 H8에게 보낼 때 거치는 장치의 층이다. 왼쪽 H1부터 오른쪽 H8까지 보라색 IP 칸이 모든 장치에 있다. 그 아래 칸은 장치마다 다르다. R1은 왼쪽이 이더넷, 오른쪽이 FDDI이고, R2는 FDDI와 PPP(전용선), R3은 PPP와 이더넷이다. 같은 색 선으로 이어진 이웃끼리만 아래 칸이 같다[^s2].

## 네트워크 계층 위에서 표준을 정한다

IP의 해법을 한 줄로 쓰면 "라우터 지점에서, 네트워크 계층 위에서 표준화"다.

- **라우터 지점에서.** 라우터는 네트워크와 네트워크가 맞닿는 곳에 있다. IP는 통신의 출발점과 도착점인 호스트, 그리고 네트워크 경계의 라우터에만 있다. 그 사이 네트워크 안에서는 IP가 아무 일도 하지 않는다.
- **네트워크 계층 위에서.** 이더넷이든 FDDI든 실제로 프레임을 나르는 네트워크는 손대지 않고 그대로 쓴다. IP는 이 네트워크 하나하나를 속을 들여다보지 않는 선 하나(링크)로 여긴다. 그림에서 이더넷은 2계층으로 배웠지만, IP에서 보면 2계층과 3계층을 합친 "네트워크 하나"다.

IP는 기존 3계층 위, 4계층(TCP) 아래에 있다. 계층 번호로 억지로 쓰면 3.1층쯤이다. 4계층 쪽으로 가는 것이 아니다. 하는 일은 여전히 네트워크 계층의 일이고, 다만 기존 3계층 위에 한 층 더 올라앉았다.

### 봉투를 씌우고 벗기며 간다

국제 우편으로 다시 보자. 한국에서 보낼 때는 국제 양식으로 적은 편지를 한국 봉투에 넣어 국제우체국까지 보낸다. 국제우체국은 한국 봉투를 뜯어 국제 양식 주소를 보고, 미국으로 가야 하니 미국 봉투에 넣어 보낸다. 미국 우편 제도는 미국 봉투만 보고 나르고, 속의 국제 양식은 볼 필요가 없다.

프로토콜 층으로는 이것이 [캡슐화](/Hongs_Blog/studies/computer-communication/encapsulation/)다. 라우터는 받은 프레임을 위로 올리며 다 쓴 아래층 머리말(봉투)을 떼고, IP 머리말을 보고 다음 방향을 정한 뒤, 다음 네트워크의 머리말을 새로 붙여 내려보낸다. 국제 양식이 IP 머리말이고, 나라별 봉투가 네트워크마다 붙는 2·3계층 머리말이다.

LAN 1의 A가 X.25라는 장거리 패킷 네트워크를 건너 LAN 2의 B에게 보내는 예다. A와 라우터 X 사이는 LAN 1, X와 라우터 Y 사이는 X.25 네트워크(안에 스위치 L, M, N), Y와 B 사이는 LAN 2다. t1~t16은 메시지가 층의 경계를 지나는 순간이다.

| 순간 | 지나는 곳 | 메시지 모양 |
|---|---|---|
| t1, t6, t7, t10, t11, t16 | IP 바로 아래(A, X, Y, B) | IP-H, TCP-H, DATA |
| t2, t5 | LAN 1의 LLC 아래 | LLC1-H, IP-H, TCP-H, DATA |
| t3, t4 | LAN 1의 선 위 | MAC1-H, LLC1-H, IP-H, TCP-H, DATA, MAC1-T |
| t8, t9 | X.25 3계층 아래 | P-H, IP-H, TCP-H, DATA |
| t12, t15 | LAN 2의 LLC 아래 | LLC2-H, IP-H, TCP-H, DATA |
| t13, t14 | LAN 2의 선 위 | MAC2-H, LLC2-H, IP-H, TCP-H, DATA, MAC2-T |

여기서 -H는 머리말(header), -T는 꼬리말(trailer)이다. P-H는 X.25 네트워크의 패킷 머리말이다. 라우터 X에서 LAN 1의 머리말(MAC1, LLC1)이 떨어지고(t4→t6), X.25 머리말(P-H)이 새로 붙는다(t7→t8). 모든 순간에 변하지 않고 끝까지 가는 것은 IP-H 안쪽뿐이다.

<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 위 표 여섯 줄을 "내려가며 층마다 머리말을 붙이고 올라가며 뗀다"는 규칙으로 t1~t16마다 계산해 모두 같음, 네트워크 종류 2~10개에서 번역기 수와 표준 모듈 수, 그림의 경로 — [86_internet-service-model_verify.py](/Hongs_Blog/studies/computer-communication/code/86_internet-service-model_verify/), [86_internet-service-model_plot.py](/Hongs_Blog/studies/computer-communication/code/86_internet-service-model_plot/)</div>

</div>


X.25 네트워크 안의 스위치 N에는 어떤 층이 있을까? N은 X.25 네트워크의 일부이니 양쪽으로 X.25의 1, 2, 3계층을 갖는다. 그 위에 IP는 반드시 **없어야** 한다. IP는 네트워크 안을 선으로 여기고 관여하지 않기 때문이다. IP는 네트워크의 경계, 곧 다 쓴 봉투를 떼고 새 봉투를 붙여야 하는 곳에만 있다.

### 이렇게 정하면 생기는 일

- **양쪽 네트워크가 달라도 된다.** 라우터는 올라가며 한쪽 머리말을 모두 떼고 내려가며 다른 쪽 머리말을 새로 붙인다. 그래서 왼쪽과 오른쪽 네트워크의 프로토콜이 1~3계층까지 모두 달라도 패킷이 지나간다.
- **아래 네트워크에 맡길 때 다음 목적지를 정해 줘야 한다.** 실제로 나르는 것은 아래 네트워크다. IP는 "알아서 보내라"가 아니라 "다음 라우터 R2에게 보내라"처럼 그 네트워크 안의 주소를 정해 넘겨야 한다. 그 방법은 [데이터그램 포워딩](/Hongs_Blog/studies/computer-communication/datagram-forwarding/)과 [ARP](/Hongs_Blog/studies/computer-communication/arp/)에서 다룬다.
- **전체 서비스 수준은 IP가 정한다.** 4계층 이상에서는 실제 네트워크가 보이지 않고 IP만 보인다. 아래 네트워크가 아무리 많은 서비스를 해 줘도 IP가 그것을 쓰지 않으면 위에서는 쓸 수 없다. 한국 우체국에 특급 등기가 있어도, 국제 우편이 세 가지 서비스만 하면 국제 우편으로는 그 셋만 쓸 수 있다.

## IP 서비스 모델

IP 입장에서 인터넷은 IP가 사는 노드(호스트와 라우터)와, 실제로는 네트워크이지만 선으로 여기는 논리적 링크로 이루어진 네트워크다. 네트워크라면 상대를 가리킬 주소, 나르는 방식, 서비스 수준이 있어야 한다. IP는 세 가지를 이렇게 정했다.

1. **전역 주소 체계(global addressing scheme).** 세상의 모든 호스트를 하나로 가리킬 수 있는 자기만의 주소를 둔다. 32비트 IP 주소다([IP 주소와 클래스](/Hongs_Blog/studies/computer-communication/ip-address/)).
2. **연결 없이 보낸다(비연결성).** 길을 미리 맺지 않고 패킷마다 따로 보내는 [데이터그램](/Hongs_Blog/studies/computer-communication/datagram/) 방식이다.
3. **최선 노력 전달(best-effort delivery).** 할 수 있는 만큼 보내 주지만 아무것도 약속하지 않는다(신뢰성 없는 서비스).

여기에 더해, 네트워크마다 실어 나를 수 있는 패킷 크기가 다르니 큰 패킷을 잘라 보내고 다시 맞추는 기능(단편화와 재조립)이 있다. 핵심은 아니지만 꼭 있어야 하는 기능이다([단편화와 재조립](/Hongs_Blog/studies/computer-communication/fragmentation/)).

### 보장하는 것과 보장하지 않는 것

| | IP가 하는 것 | IP가 약속하지 않는 것 |
|---|---|---|
| 주소 | 모든 호스트를 하나의 전역 주소로 가리킨다 | |
| 전달 | 패킷마다 목적지를 보고 할 수 있는 만큼 보낸다 | 패킷이 닿는 것(잃을 수 있다) |
| 순서 | | 보낸 순서대로 닿는 것(뒤바뀔 수 있다) |
| 횟수 | | 한 번만 닿는 것(겹쳐 올 수 있다) |
| 시간 | | 정해진 시간 안에 닿는 것(한참 늦을 수 있다) |

이 네 가지가 실제로 어떻게 생기는지 한 예로 보자. H1이 P1, P2, P3, P4를 차례로 보낸다[^s3].

```mermaid
sequenceDiagram
  participant H1
  participant R as 라우터들
  participant H8
  H1->>R: P1
  H1->>R: P2
  H1->>R: P3
  H1->>R: P4
  Note over R: P1은 붐비는 길로, P2는 한가한 길로 간다
  R->>H8: P2
  R->>H8: P1
  Note over R: P3은 버퍼가 넘쳐 버려진다
  Note over R: P4를 받았다는 확인이 늦어 위층이 P4를 다시 보낸다
  H1->>R: P4 다시 보냄
  R->>H8: P4 다시 보낸 것
  R->>H8: P4 먼저 보낸 것이 한참 늦게 도착
```

위에서부터 읽으면, 데이터그램은 패킷마다 따로 길을 고르니 P2가 P1을 앞지른다(순서 뒤바뀜). 라우터의 버퍼가 꽉 차면 P3은 그냥 버려진다(상실). 먼저 보낸 P4가 늦어지는 사이 위층(TCP)이 같은 내용을 다시 보내면, 두 P4가 모두 닿는다(중복, 그리고 한참 늦은 도착). 잃어버리기만 하면 다시 보내면 되지만, 한참 늦게 온 옛 패킷은 이미 복구를 마친 받는 쪽을 헷갈리게 한다[^s3].

### 왜 이렇게 낮게 잡았나

IP의 첫째 목표는 세상의 어떤 네트워크든 잇는 것이다. IP가 "패킷을 잃지 않는다", "순서를 지킨다" 같은 높은 수준을 약속하면, 그 약속을 실제로 지키는 것은 아래 네트워크들이다. 그만큼 아래 네트워크가 갖춰야 할 기능이 많아지고, 기능이 모자란 네트워크는 인터넷에 붙지 못한다.

국제 우편도 같다. 어떤 나라는 익일 배송과 등기가 있고, 어떤 나라는 없다. 국제 우편의 수준을 높이 잡으면 그것을 못 하는 나라와는 우편이 오가지 못한다. 그래서 모든 나라가 할 수 있는 공통분모로 낮게 잡는다. IP도 일부러 수준을 낮춰, 단순한 네트워크도 "최선 노력쯤은 할 수 있다"며 인터넷에 붙게 했다.

위층은 불안하지 않을까? 그 자리를 4계층의 TCP가 메운다. TCP는 IP의 믿을 수 없는 서비스 위에서, 잃은 것은 다시 보내고 순서를 맞춰, 응용 프로그램이 믿고 쓸 수 있는 전달로 끌어올린다. IP는 잇는 일에 집중하고, 믿을 만한 전달은 TCP가 맡도록 일을 나눈 것이다. 이 과목에서 TCP는 다루지 않는다.

## 스스로 설명해 보기

1. "라우터 X는 LAN 1의 머리말을 떼고 X.25 머리말을 붙인다"
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   LAN 1의 머리말은 A에서 X까지 LAN 1 안을 지나는 데 쓰는 봉투라, X에 닿으면 할 일을 다 했다. 다음 구간은 X.25 네트워크이므로 그 네트워크가 읽을 머리말이 필요하다. IP-H는 끝까지 필요하니 그대로 둔다.
   </details>
2. "망 안의 스위치 N에는 IP가 없어야 한다"
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   IP는 네트워크를 속을 보지 않는 선으로 여기기로 했다. N은 그 선의 안쪽이다. N은 X.25 머리말(P-H)만 보고 다음 스위치로 넘기면 되고, 봉투를 바꿔야 하는 곳은 네트워크의 경계(라우터)뿐이다.
   </details>
3. "IP 서비스 수준을 높이면 인터넷에 붙을 수 있는 네트워크가 줄어든다"
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   IP의 약속을 실제로 지키는 것은 아래 네트워크다. 약속이 높을수록 아래 네트워크가 갖춰야 할 기능이 늘고, 그 기능이 없는 네트워크는 IP를 떠받치지 못한다.
   </details>

- 핵심 아이디어는?
  <details class="inline-fold" markdown="1"><summary markdown="span">답</summary>
  통일할 것(주소 양식, 최소한의 전달 약속)과 내버려 둘 것(각 네트워크의 기술)을 나누고, 통일은 경계에서만, 가장 낮은 공통분모로 한다.
  </details>
- 같은 방법을 쓸 수 있는 다른 상황은?
  <details class="inline-fold" markdown="1"><summary markdown="span">답</summary>
  국제 우편, 서로 다른 기기를 USB 하나로 잇는 것처럼, 제각각인 것들을 그대로 둔 채 맞닿는 곳에서만 한 가지 약속을 지키게 하는 경우다.
  </details>

## 활용

- **실제 쓰임.** 오늘날 인터넷의 모든 패킷은 이 모델 위에서 간다. 집의 공유기, 학교의 라우터가 네트워크 경계에서 IP를 처리한다. 휴대폰 핫스팟을 켜면 휴대폰이 네트워크를 하나 더 붙이는 장치가 된다. 사용자가 네트워크를 이어 붙이는 일이 평범해진 것은 인터넷이 처음부터 공급자와 사용자의 경계를 두지 않았기 때문이다.
- **IP 머리말.** 전역 주소, 단편화, 수명 같은 IP의 약속은 모두 패킷 머리말의 칸으로 나타난다([IP 패킷 헤더](/Hongs_Blog/studies/computer-communication/ip-header/)).
- **흔한 실수.** 망 안의 모든 스위치에 IP를 그리는 것. IP를 4계층이라고 쓰는 것. 최선 노력을 "최선을 다해 보장한다"로 읽는 것. 라우터를 지나도 2계층 머리말이 그대로라고 쓰는 것(그것은 [브리지](/Hongs_Blog/studies/computer-communication/bridge-extended-lan/)다).

## 연결

- 선수: [인터네트워크](/Hongs_Blog/studies/computer-communication/internetwork/), [캡슐화](/Hongs_Blog/studies/computer-communication/encapsulation/)(봉투 씌우고 벗기기), [데이터그램](/Hongs_Blog/studies/computer-communication/datagram/)(비연결 전달), [브리지와 확장 LAN](/Hongs_Blog/studies/computer-communication/bridge-extended-lan/)(2계층에서 잇는 쪽)
- 관련: [인터넷 구조](/Hongs_Blog/studies/computer-communication/internet-architecture/)(가운데가 IP 하나로 좁은 모래시계), [OSI 참조 모델](/Hongs_Blog/studies/computer-communication/osi-reference-model/)(네트워크를 잇는 층이 따로 없다), [ATM](/Hongs_Blog/studies/computer-communication/atm/)(IP를 대신하려다 IP 아래로 간 네트워크)
- 이어서: [IP 패킷 헤더](/Hongs_Blog/studies/computer-communication/ip-header/), [단편화와 재조립](/Hongs_Blog/studies/computer-communication/fragmentation/), [IP 주소와 클래스](/Hongs_Blog/studies/computer-communication/ip-address/), [데이터그램 포워딩](/Hongs_Blog/studies/computer-communication/datagram-forwarding/)
- 비교: [리피터·브리지·라우터 비교](/Hongs_Blog/studies/computer-communication/repeater-bridge-router/)

OSI 7계층 모델에는 서로 다른 네트워크를 잇는 일을 맡는 자리가 따로 없다. 만들 당시에는 네트워크를 잇는 것을 특수한 경우로 보아 그때그때 따로 풀면 된다고 여겼다. 인터넷은 처음부터 그것을 기본으로 보았다.

## 자주 하는 오해

<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"IP는 네트워크 계층 위에 있으니 4계층이다"</div>

틀렸다. "네트워크 계층 위"라는 말 때문에 4계층으로 올라간다고 읽기 쉽다. 하지만 IP가 하는 일은 패킷을 목적지 네트워크까지 옮기는 네트워크 계층의 일이고, 4계층(TCP)은 그 위에 따로 있다. IP가 올라앉은 것은 기존 네트워크들의 3계층 위다. 위 그림에서 IP 칸은 TCP 칸 아래, 네트워크 칸(ETH, FDDI, PPP) 위에 있다. 억지로 번호를 붙이면 3.1층이다.

</div>


<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"패킷이 지나는 모든 스위치와 노드에 IP가 있다"</div>

틀렸다. 패킷이 여러 장치를 거쳐 가니 모두 IP를 거친다고 그리기 쉽다. IP는 양 끝 호스트와 네트워크 경계의 라우터에만 있다. 위 표에서 X.25 네트워크 안을 지나는 t8과 t9 사이에는 메시지 모양이 바뀌지 않는다. 망 안의 스위치는 P-H만 보고 넘기기 때문이다.

</div>


<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"최선 노력 전달이니 IP는 가능한 한 패킷이 닿도록 보장해 준다"</div>

틀렸다. "최선"이라는 말이 대단해 보이지만, 영어 best-effort는 "해 볼 수 있는 만큼 해 보되 아무것도 약속하지 않는다"는 뜻이다. IP는 패킷을 잃어도 다시 보내지 않고, 순서를 맞추지 않고, 겹친 것을 걸러 내지 않는다. 이것들은 모두 TCP의 몫이다.

</div>


## 확인 문제

<details markdown="1"><summary markdown="span"><b>C1</b> IP 서비스 모델의 세 요소를 쓰고, 최선 노력 전달에서 일어날 수 있는 일 네 가지를 쓰라.</summary>


**답:** 전역 주소 체계, 비연결성(데이터그램 방식), 최선 노력 전달(신뢰성 없는 서비스). 일어날 수 있는 일: 패킷 상실, 순서 뒤바뀜, 중복, 오랜 지연. (덧붙여 단편화와 재조립 기능이 있다.)

</details>

<details markdown="1"><summary markdown="span"><b>C2</b> LAN 1의 A가 라우터 X, X.25 네트워크(스위치 L, M, N), 라우터 Y를 거쳐 LAN 2의 B에게 보낸다. A, X, N, B의 프로토콜 층을 각각 위에서부터 쓰라.</summary>


**답:**
- A: TCP / IP / LLC / MAC / 물리 (LAN 1)
- X: IP 하나 아래에 왼쪽은 LLC / MAC / 물리 (LAN 1), 오른쪽은 X.25 3계층 / X.25 2계층 / 물리
- N: 양쪽 모두 X.25 3계층 / 2계층 / 1계층. IP는 없다.
- B: TCP / IP / LLC / MAC / 물리 (LAN 2)

**흔한 오답:** N 위에 IP를 그리는 것. IP는 네트워크 안을 선으로 여기고 경계에만 있다.<br>
**확인:** [86_internet-service-model_verify.py](/Hongs_Blog/studies/computer-communication/code/86_internet-service-model_verify/)가 이 층 배치로 t1~t16의 메시지 모양을 계산해 본문 표와 맞춰 보았다.

</details>

<details markdown="1"><summary markdown="span"><b>C3</b> IP는 왜 패킷 전달을 보장하지 않는 낮은 서비스 수준을 골랐나? 그렇게 해도 응용 프로그램이 믿고 쓸 수 있는 까닭은?</summary>


**답:** IP의 약속을 실제로 지키는 것은 아래 네트워크들이다. 약속을 높이면 그것을 못 지키는 단순한 네트워크는 인터넷에 붙지 못한다. 어떤 네트워크든 잇는 것이 첫째 목표라 모든 네트워크가 할 수 있는 공통분모로 낮췄다. 믿을 만한 전달은 4계층의 TCP가 잃은 것을 다시 보내고 순서를 맞춰 만들어 준다.

</details>

<details markdown="1"><summary markdown="span"><b>C4</b> 서로 다른 네트워크를 잇는 방법으로 "두 네트워크 사이마다 번역기를 둔다"와 "IP처럼 표준을 하나 얹는다"가 있다. 네트워크 종류가 10개일 때 각각 몇 개의 모듈이 필요하고, 새 기술이 하나 나오면 몇 개를 더 만들어야 하나? IP가 네트워크 계층 자체가 아니라 그 위에서 표준을 정한 것은 무엇을 얻기 위해서인가?</summary>


**답:** 번역은 $$\binom{10}{2} = 45$$개, 새 기술이 나오면 10개를 더. 표준은 10개, 새 기술이 나오면 1개를 더. 네트워크 계층 위에서 정하면 지금 있는 네트워크와 앞으로 나올 네트워크를 고치지 않고 그대로 쓸 수 있다. 네트워크 계층 자체를 하나로 통일하면 모두가 그 기술로 바꿔야 한다.<br>
**확인:** [86_internet-service-model_verify.py](/Hongs_Blog/studies/computer-communication/code/86_internet-service-model_verify/)

</details>

<details markdown="1"><summary markdown="span"><b>C5</b> 위 그림의 인터넷에서 FDDI에 붙은 H4가 Network 1의 H7에게 보낸다. IP가 패킷을 처리하는 장치를 차례로 쓰고, 패킷이 실려 가는 네트워크 종류를 차례로 쓰라.</summary>


**답:** H4 → R2 → R3 → H7. 실려 가는 네트워크는 FDDI → PPP(점대점) → 이더넷이다. R1은 지나지 않는다. H4와 R2가 같은 FDDI에 붙어 있기 때문이다.<br>
**확인:** [86_internet-service-model_plot.py](/Hongs_Blog/studies/computer-communication/code/86_internet-service-model_plot/)의 경로 계산.

</details>

[^s2]: 경로와 네트워크 종류를 같은 코드로 계산했다.
[^s3]: 데이터그램이 패킷마다 따로 길을 고른다는 것([데이터그램](/Hongs_Blog/studies/computer-communication/datagram/))과 라우터 버퍼가 유한하다는 것([노드](/Hongs_Blog/studies/computer-communication/node-hardware/))에서 나온 예다.
{% endraw %}
