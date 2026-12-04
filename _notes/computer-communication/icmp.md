---
layout: "note"
title: "ICMP"
display_title: "ICMP (Internet Control Message Protocol)"
kind: "concept"
kind_label: "모델"
num: "95"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
aliases: ["Internet Control Message Protocol", "인터넷 제어 메시지 프로토콜", "에코", "Echo", "Echo Request", "Echo Reply", "ping", "traceroute", "tracert", "리다이렉트", "Redirect", "목적지 도달 불가", "Destination Unreachable", "TTL 초과", "Time Exceeded"]
description: "IP 패킷이 가다가 버려지면, 그 패킷을 버린 라우터가 처음 보낸 사람에게 \"이런 이유로 버렸다\"는 쪽지를 보낸다. 사람이 \"저기까지 길이 살아 있니?\" 하고 확인할 때도 같은 쪽지를 쓴다. 이 쪽지는 보통의 IP 패킷에 실려 가므로 IP 패킷처럼 사라질 수 있고, 받은 쪽이 꼭 …"
prev_url: "/studies/computer-communication/dhcp/"
prev_title: "DHCP"
next_url: "/studies/computer-communication/subnetting/"
next_title: "서브넷팅"
math: true
mermaid: false
code_count: 2
code_files: [{"t": "95_icmp_impl.py", "u": "/studies/computer-communication/code/95_icmp_impl/", "r": "구현"}, {"t": "95_icmp_plot.py", "u": "/studies/computer-communication/code/95_icmp_plot/", "r": "그림 생성"}]
permalink: "/studies/computer-communication/icmp/"
---
{% raw %}
<div class="callout callout-summary" markdown="1">
<div class="callout-title callout-title--default" markdown="span">요약</div>

IP 패킷이 가다가 버려지면, 그 패킷을 버린 라우터가 처음 보낸 사람에게 "이런 이유로 버렸다"는 쪽지를 보낸다. 사람이 "저기까지 길이 살아 있니?" 하고 확인할 때도 같은 쪽지를 쓴다. 이 쪽지는 보통의 IP 패킷에 실려 가므로 IP 패킷처럼 사라질 수 있고, 받은 쪽이 꼭 무언가를 해야 하는 명령도 아닌 귀띔(힌트)이다. 쪽지 일을 IP에서 떼어 따로 맡긴 덕분에 IP는 데이터만 나르면 된다.

</div>


## 예시로 보기

IP는 최선을 다해 보내 보지만 도착을 약속하지 않는다([인터넷과 IP 서비스 모델](/Hongs_Blog/studies/computer-communication/internet-service-model/)). 라우터는 패킷을 조용히 버려도 규칙 위반이 아니다. 그런데 정말 조용히 버리기만 하면, 보낸 쪽은 무슨 일이 있었는지 모른 채 같은 패킷을 계속 보낸다. 그 패킷들도 같은 자리에서 계속 버려진다. 그래서 버린 이유를 보낸 쪽에 알려 줄 장치가 필요하다.

통신은 데이터만 오가는 것이 아니다. 데이터가 잘 오가도록 뒤에서 주고받는 정보(제어 정보)가 늘 있다. 슬라이딩 윈도우의 ACK, 무선 랜의 RTS·CTS가 그런 예다. IP에서 이 일을 맡은 프로토콜이 ICMP다.

같은 랜에 있지 않은 두 호스트 H0과 H1 사이에 라우터 R0, R1, R2가 차례로 있다. H0이 H1에게 TTL을 2로 적은 패킷을 보낸다. TTL(Time To Live)은 라우터를 하나 지날 때마다 1씩 줄고, 0이 되면 그 패킷을 버리는 칸이다([IP 패킷 헤더](/Hongs_Blog/studies/computer-communication/ip-header/)).

1. *R0:* TTL을 2에서 1로 줄이고 R1에게 넘긴다.
2. *R1:* TTL을 1에서 0으로 줄인다. 0이 되었으니 더 보내 봐야 소용이 없어 버린다. 버린 것은 R1의 IP다.
3. *누가:* 패킷이 버려진 상황을 안 R1의 ICMP가 쪽지를 만든다.
4. *언제:* 패킷을 버린 그 순간이다.
5. *어디로:* 버린 패킷의 출발지 주소, 곧 처음 보낸 H0에게 보낸다.
6. *무엇을:* 이유("TTL이 다 되어 버렸다")와, 원인을 찾으라고 버린 패킷의 앞부분을 함께 싣는다.

H0은 이 쪽지를 보고 대처할 수도 있고, 안 해도 된다. ICMP는 "이런 일이 있었다"고 알릴 뿐, 어떻게 하라고는 말하지 않는다.

### IP와 ICMP는 어떤 사이인가

지금까지 본 프로토콜은 대개 하나가 데이터와 제어를 함께 실었다. 슬라이딩 윈도우는 플래그 한 칸으로 데이터 프레임과 ACK를 가렸고, 무선 랜도 데이터 프레임과 RTS·CTS 같은 제어 프레임을 함께 다뤘다. IP는 다르다. 데이터는 IP가 나르고, 제어는 ICMP라는 별도의 프로토콜이 맡는다.

데이터와 제어를 한 통로에 섞어 보내는 것을 인밴드(in-band), 따로 보내는 것을 아웃오브밴드(out-of-band)라고 한다. 프로토콜을 둘로 나눈 것도 넓게 보면 아웃오브밴드다. 처음에는 하나로 묶는 쪽이 효율적으로 보이지만, 기능이 늘수록 제어 메시지도 계속 늘어난다. 묶어 두면 늘릴 때마다 서로 얽힌다. 그래서 따로 떼어 둔 것이 오늘 보면 잘한 결정이다.

하는 일로 보면 ICMP는 IP 옆에서 돕는 동료(companion protocol)다. 그런데 실제로 쪽지를 보낼 때 ICMP는 자기만의 전송 방법을 만들지 않았다. 쪽지를 IP에게 "이것 좀 보내 줘"라고 맡긴다. 그러니 실제 계층으로는 ICMP가 IP를 쓰는 사용자, 곧 IP의 위층이다.

그럼 IP가 쪽지를 잃어버리면? IP는 도착을 약속하지 않으니 쪽지도 사라질 수 있다. 괜찮다. 도와주는 대상인 IP 자체가 "안 가도 그만"인 서비스라, 그를 돕는 제어 메시지도 반드시 갈 필요가 없다. 쪽지는 귀띔(힌트) 수준이다. 이 덕분에 ICMP를 아주 단순하게 만들 수 있었다.

### 메시지 종류

ICMP 메시지는 크게 세 묶음이다. 표의 종류·코드는 메시지 맨 앞 두 칸에 적는 번호다[^s1].

| 묶음 | 메시지 | 종류 / 코드 | 누가, 누구에게 | 언제 |
|---|---|---|---|---|
| 진단 | 에코 요청 | 8 / 0 | 확인하려는 호스트 → 상대 | 길이 살아 있는지 볼 때(ping) |
| 진단 | 에코 응답 | 0 / 0 | 상대 → 요청한 호스트 | 에코 요청을 받으면 반드시 |
| 경로 추천 | 리다이렉트 | 5 / 0~3 | 라우터 → 출발지 호스트 | 같은 랜에 더 나은 첫 라우터가 있을 때 |
| 상황 보고 | 목적지 도달 불가 | 3 / 0 네트워크, 1 호스트, 2 프로토콜, 3 포트 | 버린 라우터나 목적지 호스트 → 출발지 | 목적지를 찾지 못했거나, 호스트가 꺼졌거나, 받을 프로그램이 없을 때 |
| 상황 보고 | TTL 초과 | 11 / 0 | 버린 라우터 → 출발지 | TTL이 0이 되어 버릴 때. 패킷이 네트워크를 끝없이 떠돌지 않게 한다 |
| 상황 보고 | 재조립 시간 초과 | 11 / 1 | 목적지 호스트 → 출발지 | 조각 일부가 끝내 오지 않아 재조립을 포기할 때 |
| 상황 보고 | 단편화 불가 | 3 / 4 | 라우터 → 출발지 | 다음 링크에 맞게 잘라야 하는데 "자르지 말라(DF)"는 표시가 있어 버릴 때 |

리다이렉트는 이런 경우다. 호스트가 바깥으로 갈 패킷을 R1에게 넘겼더니, R1이 보기에 같은 랜의 R2에게 바로 넘기는 편이 나았다. R1은 패킷을 R2로 보내 주면서 호스트에게 "다음부터는 R2로 보내 보라"고 추천한다. 이것도 명령이 아니고, 요즘은 잘 보이지 않는다.

재조립과 단편화는 [단편화와 재조립](/Hongs_Blog/studies/computer-communication/fragmentation/)에서 다룬다.


### ping과 traceroute

ping은 에코 요청을 보내고 에코 응답을 기다리는 프로그램이다. 에코 응답이 돌아왔다는 것은 요청이 IP를 타고 상대까지 갔고, 응답도 IP를 타고 돌아왔다는 뜻이다. 그래서 응답 하나로 "두 호스트 사이의 IP와 네트워크가 지금 살아 있다"를 확인한다.

TTL을 일부러 작게 주면 길 중간의 라우터들을 하나씩 불러낼 수 있다. 이것이 traceroute의 원리다.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/95_icmp_fig1.svg" alt="그림" width="600" height="588" loading="lazy">

그림은 H0이 H1에게 에코 요청을 TTL 1, 2, 3, 4로 한 번씩 보낸 결과다. 세로줄은 H0, R0, R1, R2, H1이고, 시간은 위에서 아래로 흐른다. 실선 화살표 위의 숫자는 그 구간을 지날 때 패킷에 적힌 TTL이고, 점선 화살표는 돌아오는 ICMP 메시지다[^s4].

- *TTL=1(주황):* R0이 1을 빼서 0이 되자 버리고, R0이 TTL 초과를 보낸다. H0은 첫 라우터가 R0이라는 걸 안다.
- *TTL=2(초록):* R0을 지나며 1, R1에서 0이 된다. R1이 TTL 초과를 보낸다. 앞의 예와 같은 경우다.
- *TTL=3(보라):* R2가 TTL 초과를 보낸다.
- *TTL=4(파랑):* 라우터 세 개를 지나도 1이 남아 H1에 닿는다. 목적지 호스트는 TTL을 줄이지 않고 패킷을 받아, 에코 응답을 보낸다.

TTL을 1부터 하나씩 올리면, 돌아오는 TTL 초과 메시지의 출발지 주소가 곧 길 위의 라우터 주소다. 라우터가 $$n$$개면 TTL $$n+1$$에서 목적지에 닿는다.

### 쪽지는 어떻게 생겼나

ICMP 메시지는 앞 4바이트가 공통이다. 종류(1바이트), 코드(1바이트), 체크섬(2바이트)이다. 다음 4바이트는 종류마다 쓰임이 다르다. 에코에서는 식별자와 순서 번호를 적고, TTL 초과에서는 비워 둔다. 그 뒤가 데이터다. 체크섬은 ICMP 메시지 전체를 [인터넷 체크섬](/Hongs_Blog/studies/computer-communication/internet-checksum/) 방식으로 계산한다[^s1].

상황 보고 메시지의 데이터 칸에는 버린 패킷의 IP 헤더와 그 데이터 앞 8바이트를 싣는다. 앞 8바이트면 에코 요청의 식별자·순서 번호나, UDP·TCP의 포트 번호가 들어간다. 보낸 쪽은 이것을 보고 자기의 어느 패킷, 어느 프로그램 때문에 온 보고인지 알아낸다[^s1].

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/95_icmp_fig2.svg" alt="그림" width="600" height="285" loading="lazy">

그림은 R1이 H0에게 보내는 TTL 초과 메시지가 선 위에 나갈 때의 모양이다. 칸 너비는 바이트 수에 비례한다. 맨 위 ICMP 메시지(헤더 8 + 데이터 28 = 36바이트)가 가운데 IP 패킷의 데이터 칸에 통째로 들어가고, IP 헤더의 프로토콜 칸에는 1(ICMP)을 적는다. 그 IP 패킷(20 + 36 = 56바이트)이 다시 이더넷 프레임의 데이터 칸에 들어간다. 프레임 전체는 14 + 56 + 4 = 74바이트다([캡슐화](/Hongs_Blog/studies/computer-communication/encapsulation/))[^s4].

이 IP 패킷의 출발지는 R1의 주소, 목적지는 H0의 주소다. 패킷 분석기로 잡으면 바깥에서 안으로 프레임 헤더, IP 헤더, ICMP 헤더, 그리고 그 안에 든 원래 패킷의 IP 헤더까지 차례로 펼쳐 볼 수 있다.

## 정의

ICMP는 IP 패킷을 처리하다 문제가 생긴 노드가 그 패킷의 출발지에게 이유를 알리거나, 호스트가 상대의 응답을 확인할 때 쓰는 제어 메시지 프로토콜이다. 메시지는 IP 데이터그램(프로토콜 번호 1)에 실려 가고, 받는 쪽에 어떤 대처도 강제하지 않는다.

<div class="callout callout-definition" markdown="1">
<div class="callout-title" markdown="span">누가, 언제, 어디로</div>

출발지가 $$s$$인 데이터그램 $$P$$를 노드 $$v$$가 이유 $$r$$로 버리면, $$v$$는 다음 ICMP 메시지를 IP 데이터그램에 담아 보낼 수 있다.

$$\text{출발지} = v,\quad \text{목적지} = s,\quad \text{내용} = \big(\text{종류}(r),\ \text{코드}(r),\ \text{헤더}(P) \,\Vert \, \text{데이터}(P)\text{의 앞 8바이트}\big)$$

- $$s$$: $$P$$의 출발지 IP 주소, $$v$$: 버린 라우터나 호스트의 IP 주소
- $$\Vert $$: 앞뒤를 이어 붙인다는 뜻
- TTL 규칙: 라우터는 받은 TTL $$t$$에서 1을 뺀다. $$t - 1 = 0$$이면 버리고 TTL 초과(11/0)를 보낸다. 목적지 호스트는 빼지 않는다.

</div>


TTL 규칙에서 바로 두 사실이 나온다. 출발지가 TTL을 $$k$$로 보내면 $$k$$번째 라우터에서 0이 되므로, 라우터가 $$n$$개인 길에서 $$k \le n$$이면 $$k$$번째 라우터가 TTL 초과를 보낸다. 목적지에 닿으려면 라우터 $$n$$개를 지나고도 1 이상이 남아야 하니 $$k \ge n + 1$$이어야 한다. 그림 1은 $$n = 3$$이라 TTL 4에서 닿는다.

### 보장하는 것과 보장하지 않는 것

ICMP는 거의 아무것도 보장하지 않는다. 이것이 설계다.

- *보고가 도착하는지:* 보장하지 않는다. 보고도 IP 패킷이라 사라질 수 있고, 다시 보내지 않는다.
- *모든 사고가 보고되는지:* 보장하지 않는다. "보낼 수 있다"이지 "보내야 한다"가 아니다. 라우터는 보고를 보내는 속도를 제한할 수 있고, 방화벽은 ICMP를 막기도 한다[^s5].
- *받은 쪽이 대처하는지:* 보장하지 않는다. 대처는 보낸 쪽의 선택이다.
- *에코 요청에는 에코 응답을 보낸다:* 표준은 호스트가 에코 요청에 응답하도록 정한다. 하지만 응답이 오지 않는다고 상대가 꺼졌다고 단정할 수는 없다. 방화벽이 막았을 수도 있다[^s5].

보고하지 않는 경우도 정해져 있다[^s5].

- ICMP 오류 메시지를 버릴 때는 그에 대한 ICMP 오류를 보내지 않는다. 보내면 오류가 오류를 낳는 사슬이 생긴다.
- 조각난 패킷의 첫 조각이 아닌 조각, 방송·멀티캐스트 주소로 가던 패킷, 출발지가 한 호스트를 가리키지 않는 패킷에 대해서는 보내지 않는다.
- 헤더 체크섬이 틀린 패킷은 위 상자처럼 조용히 버린다.

### 실패 시나리오

| 상황 | 무슨 일이 생기나 | 어떻게 처리되나 |
|---|---|---|
| TTL 초과 보고가 오는 길에 사라졌다 | 보낸 쪽은 패킷이 버려진 줄 모른다 | 아무 처리도 없다. IP가 원래 도착을 약속하지 않으니 위층(예: TCP)의 타이머와 재전송에 맡긴다 |
| 중간 방화벽이 ICMP를 막는다 | ping은 실패하는데 웹은 된다. traceroute 결과에 그 라우터 자리가 `*`로 비어 나온다 | ping 실패만으로 길이 끊겼다고 판단하지 않는다 |
| 단편화 불가(3/4) 보고가 막혔다 | 큰 패킷만 계속 버려지고 보낸 쪽은 이유를 모른다 | 작은 패킷은 오가는데 큰 전송만 멈춘다. 보고가 다닐 수 있게 하거나 패킷 크기를 줄인다 |
| 오류 보고마다 또 오류 보고를 보낸다면 | 두 노드 사이에 보고가 끝없이 오갈 수 있다 | 오류 메시지에 대해서는 오류를 보내지 않는다는 규칙으로 막는다 |

[^s5]

## 스스로 설명해 보기

1. "ICMP 메시지를 믿을 수 없는 IP로 보내도 된다."
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   ICMP가 돕는 IP 자체가 도착을 약속하지 않는다. 데이터가 안 가도 되는 서비스에서, 그 데이터를 돕는 쪽지가 반드시 가야 할 까닭이 없다. 쪽지는 힌트일 뿐이다.
   </details>
2. "TTL을 $$k$$로 보내면 $$k$$번째 라우터가 TTL 초과를 보낸다."
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   라우터마다 1을 빼므로 $$j$$번째 라우터를 지난 뒤 TTL은 $$k - j$$다. $$k - j = 0$$이 처음 되는 곳은 $$j = k$$인 라우터다. 그 앞의 라우터에서는 1 이상이라 넘긴다.
   </details>
3. "보고에는 버린 패킷의 IP 헤더와 앞 8바이트를 싣는다."
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   보낸 쪽은 패킷을 많이 보내고 프로그램도 여럿 돌린다. IP 헤더로 목적지를, 앞 8바이트로 에코의 순서 번호나 UDP·TCP의 포트를 알아야 어느 패킷, 어느 프로그램의 일인지 짚을 수 있다.
   </details>
4. "ICMP 오류 메시지에 대해서는 ICMP 오류를 보내지 않는다."
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   오류 보고도 버려질 수 있는 IP 패킷이다. 그 보고에 대해 또 보고를 하면 보고가 보고를 낳아 끝나지 않을 수 있다. 사슬의 첫 고리를 끊는 규칙이다.
   </details>

- 이 프로토콜의 핵심 아이디어는?
  <details class="inline-fold" markdown="1"><summary markdown="span">답</summary>
  사고가 난 자리에서 그 사실을 아는 노드가 출발지에게 이유와 증거(원래 패킷의 앞부분)를 보낸다. 전달은 이미 있는 IP에 맡기고, 대처는 받는 쪽에 맡긴다.
  </details>
- 같은 방법을 쓸 수 있는 다른 상황은?
  <details class="inline-fold" markdown="1"><summary markdown="span">답</summary>
  제어를 데이터와 다른 통로로 떼는 생각은 전화망의 신호 방식(통화 회선과 따로 신호망을 둠)에도 있다. 이미 있는 아래 계층을 빌려 쓰는 생각은 [ARP](/Hongs_Blog/studies/computer-communication/arp/)가 이더넷을, [DHCP](/Hongs_Blog/studies/computer-communication/dhcp/)가 UDP와 IP를 빌려 쓰는 것과 같다.
  </details>

## 예제

**예제 1 · `ping -i 2 8.8.8.8`을 패킷으로 따라가기.** Windows에서 H0(10.1.1.1)이 TTL 2로 8.8.8.8에 ping을 한 번 보낸다. 길에는 R0, R1, ...이 있다[^s6].

1. *에코 요청 만들기:* ping이 ICMP에게 에코 요청(종류 8)을 부탁한다. 식별자와 순서 번호 1, 데이터 32바이트를 담아 40바이트 메시지를 만든다. 체크섬은 받은 쪽이 다시 계산하면 0이 나오도록 채운다.
2. *IP에 싣기:* IP가 헤더 20바이트를 붙인다. 출발지 10.1.1.1, 목적지 8.8.8.8, 프로토콜 1, TTL 2. 모두 60바이트다.
3. *R0:* TTL을 1로 줄여 넘긴다.
4. *R1:* TTL이 0이 되어 버린다. R1의 ICMP가 TTL 초과(11/0) 메시지를 만든다. 데이터 칸에는 버린 패킷의 IP 헤더 20바이트와 에코 요청의 앞 8바이트(종류·코드·체크섬·식별자·순서 번호)를 싣는다. 36바이트다.
5. *돌려보내기:* R1의 IP가 출발지 R1, 목적지 10.1.1.1로 헤더를 붙여 보낸다. 56바이트 IP 패킷, 74바이트 이더넷 프레임이다.
6. *H0이 읽기:* ping은 답의 출발지가 8.8.8.8이 아니라 R1이고 종류가 11인 것을 보고 "TTL expired in transit" 같은 줄을 찍는다. 데이터 칸 안의 식별자·순서 번호로 자기가 보낸 1번 요청의 결과임을 안다.

**경계 사례.** TTL을 1로 주면 첫 라우터 R0이 보고한다. TTL을 충분히 크게 주면 8.8.8.8이 에코 응답(종류 0)을 보내고, 답의 출발지가 8.8.8.8이다. 같은 랜의 상대(라우터 0개)에게는 TTL 1로도 닿는다.

<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 에코 요청 40바이트와 체크섬(받은 쪽 계산 0, 한 비트 오류 검출), 원래 패킷 60바이트, TTL 초과 메시지 36바이트·IP 56바이트·프레임 74바이트, 보고 안에 든 원래 헤더와 식별자·순서 번호, TTL 1·2·3·4에서 보고하는 노드, 라우터 $$n$$개면 TTL $$n+1$$에서 도착($$n = 0$$~$$7$$), 카드 C3·C4의 값 — [95_icmp_impl.py](/Hongs_Blog/studies/computer-communication/code/95_icmp_impl/)(실험으로 확인). 그림의 TTL 값과 칸 크기 — [95_icmp_plot.py](/Hongs_Blog/studies/computer-communication/code/95_icmp_plot/). "$$k$$번째 라우터가 보고한다"는 위 '스스로 설명해 보기' 2의 논증으로 보였다.</div>

</div>


## 활용

- **명령.** 에코로 확인하는 `ping`은 거의 모든 운영체제에 있다. TTL을 정하는 옵션은 운영체제마다 달라서, Windows는 `ping -i 2`, Linux는 `ping -t 2`, macOS는 `ping -m 2`다. 길을 보는 명령은 Windows의 `tracert`, Linux·macOS의 `traceroute`다[^s6].
- **traceroute의 두 방식.** Windows `tracert`는 에코 요청을 TTL을 늘려 가며 보낸다. Linux·macOS `traceroute`는 기본으로 아무도 쓰지 않을 법한 UDP 포트로 보낸다. 그러면 마지막에 목적지가 에코 응답 대신 포트 도달 불가(3/3)를 보내고, 그것으로 도착을 안다[^s6].
- **패킷 크기 찾기.** 보낼 쪽이 "자르지 말라(DF)" 표시를 하고 큰 패킷을 보내 보면, 너무 큰 곳의 라우터가 단편화 불가(3/4)를 돌려준다. 이것으로 길 전체에서 통하는 최대 크기를 찾는다(경로 MTU 찾기, RFC 1191)[^s6].
- **흔한 실수.** ICMP 보고가 목적지에게 간다고 쓰는 것(출발지에게 간다). TTL=2 ping의 답을 목적지가 보냈다고 읽는 것. 체크섬 오류도 ICMP로 보고된다고 쓰는 것. ICMP 메시지가 IP 헤더 안의 한 칸이라고 쓰는 것(IP 데이터 칸에 실린다).
- 연습: [패킷 전달 추적 연습](/Hongs_Blog/studies/computer-communication/forwarding-trace-practice/)

## 연결

- 선수: [IP 패킷 헤더](/Hongs_Blog/studies/computer-communication/ip-header/)(TTL, 프로토콜, 출발지 주소 칸), [인터넷과 IP 서비스 모델](/Hongs_Blog/studies/computer-communication/internet-service-model/)(최선 노력 서비스)
- 관련: [단편화와 재조립](/Hongs_Blog/studies/computer-communication/fragmentation/)(재조립 실패와 단편화 불가 보고), [데이터그램 포워딩](/Hongs_Blog/studies/computer-communication/datagram-forwarding/)(리다이렉트가 고치려는 첫 라우터 선택), [캡슐화](/Hongs_Blog/studies/computer-communication/encapsulation/)(ICMP → IP → 이더넷), [인터넷 체크섬](/Hongs_Blog/studies/computer-communication/internet-checksum/)(ICMP 체크섬), [계층화](/Hongs_Blog/studies/computer-communication/layering/)(기능으로는 동료, 실제로는 사용자)
- 같은 묶음: [ARP](/Hongs_Blog/studies/computer-communication/arp/)와 [DHCP](/Hongs_Blog/studies/computer-communication/dhcp/)도 IP가 일하도록 돕는다. ARP는 주소 번역, DHCP는 설정, ICMP는 제어 메시지를 맡는다.

## 자주 하는 오해

<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"ICMP 보고를 받으면 보낸 쪽은 정해진 대처를 해야 한다"</div>

틀렸다. 보고가 "TTL 초과", "도달 불가"처럼 구체적이라 무언가 지시하는 것처럼 보인다. 실제로 ICMP는 상황과 증거만 알리고, 어떻게 하라는 말은 없다. 받은 쪽은 무시해도 규칙 위반이 아니다. 리다이렉트조차 "이쪽이 나아 보인다"는 추천이다. 보고 자체가 사라질 수도 있으니, 대처를 보고에 기대는 설계는 처음부터 할 수 없다.

</div>


<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"ICMP는 IP의 일부라서 IP 헤더 안에 제어 칸으로 들어 있다"</div>

틀렸다. 기능으로는 IP와 한 몸처럼 일하는 동료라 그럴듯하다. 실제로 ICMP는 IP와 따로 떨어진 프로토콜이고, 메시지는 IP 패킷의 데이터 칸에 실린다. IP 헤더의 프로토콜 칸에 1을 적어 받는 쪽 IP가 데이터 칸을 ICMP에게 올려 준다. 패킷 분석기로 잡으면 IP 헤더 다음에 ICMP 헤더가 따로 펼쳐지는 것으로 확인할 수 있다(그림 2).

</div>


<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"패킷이 버려질 때마다 ICMP 보고가 반드시 온다"</div>

틀렸다. 대부분의 사고에 보고가 있으니 그렇게 보인다. 하지만 체크섬이 틀린 패킷, ICMP 오류 메시지, 첫 조각이 아닌 조각에 대해서는 보내지 않는다. 라우터가 보고 속도를 줄이거나 방화벽이 막을 수도 있다. 보고가 없다고 패킷이 잘 갔다고 볼 수 없다[^s5].

</div>


## 확인 문제

<details markdown="1"><summary markdown="span"><b>C1</b> ICMP 메시지를 세 묶음으로 나누고, 묶음마다 메시지 이름을 하나 이상 쓰라. 상황 보고 메시지는 누구에게 가는가?</summary>


**답:** 진단(에코 요청·에코 응답, ping이 씀), 경로 추천(리다이렉트), 상황 보고(목적지 도달 불가, TTL 초과, 재조립 실패, 단편화 불가). 상황 보고는 버려진 패킷의 출발지, 곧 처음 보낸 호스트에게 간다.<br>
**흔한 오답:** 상황 보고가 목적지에게 간다고 쓰는 것. 패킷은 목적지에 닿지 못했고, 대처할 수 있는 쪽은 보낸 쪽이다.

</details>

<details markdown="1"><summary markdown="span"><b>C2</b> ICMP는 기능으로는 IP의 동료인데, 실제 계층으로는 IP의 사용자(위층)다. 무슨 뜻인가? 제어 메시지를 믿을 수 없는 IP로 보내도 괜찮은 까닭은?</summary>


**답:** ICMP는 IP가 일을 잘하도록 돕는 제어 메시지를 맡으니 하는 일로는 IP 옆의 동료다. 하지만 메시지를 보낼 때는 자기 전송 방법 없이 IP에게 맡겨 IP 패킷의 데이터 칸에 실어 보낸다. 그러니 계층으로는 IP를 쓰는 위층이다. 믿을 수 없는 IP로 보내도 되는 까닭은, 돕는 대상인 IP 자체가 도착을 약속하지 않는 서비스라 그 제어 메시지도 반드시 갈 필요가 없는 힌트이기 때문이다.<br>
**이유:** 이렇게 해서 ICMP는 재전송 같은 장치 없이 아주 단순하게 만들어졌다.

</details>

<details markdown="1"><summary markdown="span"><b>C3</b> 호스트 S와 D 사이에 라우터 R1~R5가 차례로 있다. S가 D에게 TTL을 4로 적은 에코 요청을 보낸다. 누가, 언제, 누구에게, 어떤 ICMP 메시지를 보내는가? D에게서 에코 응답을 받으려면 TTL이 최소 얼마여야 하는가?</summary>


**답:** R4가, TTL이 0이 되어 패킷을 버리는 순간, S에게, TTL 초과(종류 11, 코드 0) 메시지를 보낸다. 메시지에는 버린 패킷의 IP 헤더와 앞 8바이트가 실린다. D에 닿으려면 TTL이 최소 6이어야 한다.<br>
**이유:** 라우터마다 1씩 빼면 R1 뒤 3, R2 뒤 2, R3 뒤 1, R4에서 0이 된다. 라우터 5개를 지나고도 1 이상 남으려면 $$k - 5 \ge 1$$, 곧 $$k \ge 6$$이다.

</details>

<details markdown="1"><summary markdown="span"><b>C4</b> `ping -i 2 8.8.8.8`(Windows)의 답으로 온 패킷을 잡았다. 이 패킷의 출발지 IP는 8.8.8.8인가? 이 답이 에코 응답이 아니라는 것은 어느 칸으로 아는가? ping은 이 답이 자기의 몇 번째 요청 때문인지 어떻게 아는가?</summary>


**답:** 출발지는 8.8.8.8이 아니라 TTL을 0으로 만든 두 번째 라우터의 주소다. ICMP 헤더의 종류 칸이 11(TTL 초과)이면 에코 응답(0)이 아니다. 보고의 데이터 칸에 원래 패킷의 IP 헤더(목적지 8.8.8.8)와 에코 요청의 앞 8바이트가 들어 있어, 그 안의 식별자와 순서 번호로 어느 요청인지 안다.<br>
**흔한 오답:** 목적지에게 보냈으니 답도 8.8.8.8이 보냈다고 읽는 것. 8.8.8.8은 그 요청을 받지도 못했다.

</details>

<details markdown="1"><summary markdown="span"><b>C5</b> "ICMP 오류 메시지가 버려질 때는 ICMP 오류를 보내지 않는다"는 규칙을 없앴다고 하자. 보고가 끝없이 이어지는 상황을 하나 만들라.</summary>


**답:** 예: H0이 보낸 패킷을 R1이 TTL 초과로 버리고, H0에게 보고 A를 TTL 1로 보낸다고 하자. A가 R0에서 TTL 0이 되어 버려지면, R0은 A의 출발지인 R1에게 보고 B를 보낸다. B도 길에서 버려지면 또 보고 C가 생긴다. 버려질 때마다 새 보고가 생겨 사슬이 끝나지 않고, 혼잡할수록 보고가 더 늘어 네트워크를 더 막는다.<br>
**이유:** 규칙이 있으면 첫 보고 A가 버려진 자리에서 사슬이 끊긴다. 보고는 힌트라 하나쯤 사라져도 괜찮다.

</details>

[^s1]: 근거는 RFC 792(Internet Control Message Protocol)다. 라우터는 8바이트보다 더 많이 실을 수 있다(RFC 1812 4.3.2.3절).
[^s2]: RFC 1122(Requirements for Internet Hosts) 3.2.1.2절과 RFC 1812(Requirements for IP Version 4 Routers) 5.2.2절은 체크섬이 틀린 데이터그램을 조용히 버리라고 정한다.
[^s4]: [95_icmp_plot.py](/Hongs_Blog/studies/computer-communication/code/95_icmp_plot/)가 그렸다.
[^s5]: 오류를 보내지 않는 경우와 에코 응답 의무는 RFC 1122 3.2.2절과 3.2.2.6절, 속도 제한은 RFC 1812 4.3.2.8절을 따랐다.
[^s6]: Linux·macOS에서 `-i`는 보내는 간격을 정하는 옵션이다.
{% endraw %}
