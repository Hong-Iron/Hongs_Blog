---
layout: "note"
title: "전달 과정에서 바뀌는 주소"
display_title: "전달 과정에서 바뀌는 주소"
kind: "concept"
kind_label: "모델"
num: "92"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
aliases: ["Addressing in Forwarding", "Packet Forwarding to Another LAN", "IP 주소와 MAC 주소", "홉마다 바뀌는 MAC 주소", "바뀌는 헤더 항목"]
description: "해외로 보내는 편지를 생각하면 쉽다. 속 봉투에 적은 보내는 사람과 받는 사람은 끝까지 그대로이고, 나라를 넘을 때마다 그 나라 우편망에 맞는 바깥 봉투를 새로 씌운다. 인터넷에서 속 봉투는 IP 패킷이고, 바깥 봉투는 각 네트워크의 프레임이다. 그래서 IP 출발지·목적지 주소는 …"
prev_url: "/studies/computer-communication/datagram-forwarding/"
prev_title: "데이터그램 포워딩"
next_url: "/studies/computer-communication/arp/"
next_title: "ARP"
math: false
mermaid: false
code_count: 2
code_files: [{"t": "92_address-change-in-forwarding_plot.py", "u": "/studies/computer-communication/code/92_address-change-in-forwarding_plot/", "r": "그림 생성"}, {"t": "92_address-change-in-forwarding_verify.py", "u": "/studies/computer-communication/code/92_address-change-in-forwarding_verify/", "r": "검증"}]
permalink: "/studies/computer-communication/address-change-in-forwarding/"
---
{% raw %}
<div class="callout callout-summary" markdown="1">
<div class="callout-title callout-title--default" markdown="span">요약</div>

해외로 보내는 편지를 생각하면 쉽다. 속 봉투에 적은 보내는 사람과 받는 사람은 끝까지 그대로이고, 나라를 넘을 때마다 그 나라 우편망에 맞는 바깥 봉투를 새로 씌운다. 인터넷에서 속 봉투는 IP 패킷이고, 바깥 봉투는 각 네트워크의 프레임이다. 그래서 IP 출발지·목적지 주소는 처음부터 끝까지 같고, 한 네트워크 안에서만 쓰는 기기 주소(MAC 주소)는 라우터를 지날 때마다 바뀐다. IP 헤더에서도 거의 모든 칸이 그대로이고, 라우터를 지날 때마다 남은 수명(TTL)과 그에 따른 오류 검사 값만 바뀐다. 데이터가 너무 커서 잘라야 하는 경우에만 길이와 조각 정보 칸이 더 바뀐다.

</div>


## 예시로 보기

주소가 두 종류라는 점이 처음에는 헷갈린다. 목적지가 둘이면 패킷은 어디로 가는가? 답은 "둘 다 맞는데, 맡는 거리가 다르다"이다. IP 주소는 최종 목적지를 가리키고, MAC 주소는 이번 네트워크 안에서 다음에 받을 기기를 가리킨다. 이 둘을 섞으면 라우터를 거치는 순간 패킷이 길을 잃는다.

### 상황과 가정

호스트 A는 LAN 1에, 호스트 B는 LAN 2에 있다. 두 LAN 사이에 라우터 R이 있다. R은 두 LAN에 다 붙어 있으므로 LAN마다 IP 주소와 MAC 주소를 하나씩, 모두 두 쌍을 가진다.

A가 B에게 보내기 전에 A는 세 가지를 이미 안다고 가정한다. 실제 인터넷에서는 셋 다 자동으로 알아낸다.

| A가 아는 것 | 실제로 알아내는 방법 |
|---|---|
| B의 IP 주소 222.222.222.222 | 이름(예: 웹 주소)을 IP 주소로 바꿔 주는 DNS |
| 첫 라우터 R의 IP 주소 111.111.111.110 | 켜질 때 주소 설정을 받아 오는 [DHCP](/Hongs_Blog/studies/computer-communication/dhcp/) |
| R의 MAC 주소 E6-E9-00-17-BB-4B | IP 주소로 MAC 주소를 물어보는 [ARP](/Hongs_Blog/studies/computer-communication/arp/) |

### A에서 B까지

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/92_address-change-in-forwarding_fig1.svg" alt="그림" width="585" height="433" loading="lazy">

그림 위쪽은 A, R, B와 인터페이스마다의 IP 주소(윗줄)와 MAC 주소(아랫줄)다. 아래쪽 두 줄은 구간 1(A→R)과 구간 2(R→B)에서 실제로 선 위를 지나는 프레임이다. 왼쪽 파란 글씨 칸이 이더넷 헤더(바깥 봉투), 가운데 초록 글씨 칸이 IP 헤더(속 봉투)다. 구간 2에서 주황색으로 칠한 값이 라우터를 지나며 바뀐 값이다.

1. **A가 IP 패킷을 만든다.** 출발지에 자기 주소 111.111.111.111, 목적지에 B의 주소 222.222.222.222를 쓴다. 목적지가 다른 네트워크이므로 다음 홉은 R이다([데이터그램 포워딩](/Hongs_Blog/studies/computer-communication/datagram-forwarding/)).
2. **A가 프레임을 씌운다.** 이더넷에 "R의 MAC 주소로 보내 줘"라고 맡긴다. 이더넷은 목적지 MAC에 E6-E9-00-17-BB-4B(R의 LAN 1 쪽), 출발지 MAC에 74-29-9C-E8-FF-55(A)를 쓰고, IP 패킷을 통째로 데이터 칸에 담는다.
3. **R이 받는다.** 목적지 MAC이 자기 것이니 받아들이고, 이더넷 헤더를 벗겨 IP 패킷을 IP에게 올린다. 이때 IP 패킷은 A가 보낸 그대로다.
4. **R이 다음 홉을 고른다.** 목적지 222.222.222.222의 네트워크 부분이 자기 오른쪽 인터페이스와 같으니 B에게 바로 보내기로 한다. TTL을 1 줄이고 체크섬을 다시 계산한다.
5. **R이 새 프레임을 씌운다.** 이번에는 LAN 2의 이더넷에 맡긴다. 목적지 MAC은 B의 49-BD-D2-C7-56-2A, 출발지 MAC은 R의 LAN 2 쪽 1A-23-F9-CD-06-9B다.
6. **B가 받는다.** 이더넷 헤더를 벗기고 IP 패킷을 꺼낸다. 출발지가 111.111.111.111이므로 A가 보낸 것임을 안다.

두 구간의 프레임을 칸마다 비교하면 다음과 같다.

| 칸 | 구간 1 (A → R) | 구간 2 (R → B) | 바뀌나 |
|---|---|---|---|
| 목적지 MAC | E6-E9-00-17-BB-4B (R 왼쪽) | 49-BD-D2-C7-56-2A (B) | 바뀜 |
| 출발지 MAC | 74-29-9C-E8-FF-55 (A) | 1A-23-F9-CD-06-9B (R 오른쪽) | 바뀜 |
| 출발지 IP | 111.111.111.111 | 111.111.111.111 | 그대로 |
| 목적지 IP | 222.222.222.222 | 222.222.222.222 | 그대로 |
| TTL | 64 | 63 | 1 줄어듦 |
| 헤더 체크섬 | 0xc1c7 | 0xc2c7 | 다시 계산 |

TTL과 체크섬 값은 처음 TTL 64, Ident 0x1c46, Total Length 84인 패킷으로 계산한 예다[^s2].

<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 실제 IPv4 헤더 바이트로 A→R→B를 흉내 내어, 두 구간의 MAC 주소, IP 주소가 그대로인 것, 헤더 20바이트 가운데 TTL과 체크섬만 바뀌는 것, 두 구간 모두 체크섬 검사를 통과하는 것, 반대 방향 B→A(카드 C1), 같은 LAN 안 전송, 조각을 낼 때 바뀌는 칸(카드 C4)을 확인했다(실험) — [92_address-change-in-forwarding_verify.py](/Hongs_Blog/studies/computer-communication/code/92_address-change-in-forwarding_verify/). 그림은 [92_address-change-in-forwarding_plot.py](/Hongs_Blog/studies/computer-communication/code/92_address-change-in-forwarding_plot/)가 그렸고, 그림 속 값도 같은 방식으로 확인한다.</div>

</div>


## 누가 IP 헤더를 읽나

IP 헤더를 읽고 고칠 수 있는 기기는 IP가 있는 기기, 곧 출발지·라우터·목적지뿐이다. 한 네트워크 안에서 프레임을 넘겨주는 브리지나 스위치, 네트워크 내부의 중간 노드에는 IP가 없다. 이 기기들은 바깥 봉투(프레임)만 보고 넘긴다. 속 봉투를 여는 것은 우편 배달부가 편지 봉투를 뜯는 것과 같은 월권이다.

그래서 A와 R 사이에 스위치가 몇 대 있어도 위의 표는 그대로다. 스위치는 프레임의 MAC 주소를 고치지 않는다. MAC 주소가 바뀌는 곳은 프레임을 벗기고 새로 씌우는 라우터뿐이다([리피터·브리지·라우터 비교](/Hongs_Blog/studies/computer-communication/repeater-bridge-router/))[^s3].

## 바뀌는 헤더 항목

[IP 패킷 헤더](/Hongs_Blog/studies/computer-communication/ip-header/)의 칸을 셋으로 나누면 다음과 같다.

| 묶음 | 칸 | 라우터를 지날 때 |
|---|---|---|
| 절대 바뀌지 않음 | Version, TOS, Ident, Protocol, 출발지 주소, 목적지 주소 | 그대로. 주소를 고치면 받는 사람이 바뀌고, Protocol을 고치면 도착해서 엉뚱한 상위 프로토콜로 올라간다 |
| 조건부로 바뀜 | Total Length, Flags, Fragment Offset | 다음 링크의 MTU(한 번에 실을 수 있는 최대 크기)가 작아 조각을 낼 때만 조각마다 새 값. 아니면 그대로 |
| 언제나 바뀜 | TTL, 헤더 체크섬 | TTL은 라우터마다 1 줄고, 헤더가 바뀌었으니 체크섬도 다시 계산 |

라우터가 TTL을 손대는 비용(매번 체크섬 재계산)을 치르는 까닭이 있다. 데이터그램 방식은 길이 막히면 다른 길로 돌아갈 수 있어 장애에 강하다. 그 대신 표가 잘못되면 패킷이 끝없이 돌 수 있다. TTL은 이 부작용을 끊는 장치다.


## 보장하는 것과 보장하지 않는 것

**보장하는 것.**

- IP 출발지·목적지 주소는 출발지에서 목적지까지 그대로다. 그래서 길 위의 모든 라우터가 같은 목적지 주소로 다음 홉을 고를 수 있고, 받는 쪽은 누가 보냈는지 안다[^s4].
- 선 위의 프레임은 언제나 그 네트워크 안에 있는 다음 IP 기기를 목적지 MAC으로 가진다. 아래층 네트워크는 자기 네트워크 밖으로는 보낼 수 없기 때문이다.

**보장하지 않는 것.**

- 도착. IP는 최선을 다해 보낼 뿐이라 중간에 버려져도 알려 주지 않는다([인터넷과 IP 서비스 모델](/Hongs_Blog/studies/computer-communication/internet-service-model/)).
- 같은 MAC 주소. 출발지 MAC을 보고 처음 보낸 기기를 알 수는 없다. 받은 프레임의 출발지 MAC은 마지막 라우터의 것이다.
- 주소가 절대 바뀌지 않는다는 것. 가정용 공유기 같은 [NAT](/Hongs_Blog/studies/computer-communication/nat/)는 일부러 출발지 IP 주소를 바꾼다. 이것은 IP의 원래 설계에서 벗어난 예외다[^s4].

**실패하는 경우.**

| 상황 | 일어나는 일 |
|---|---|
| A가 R의 MAC 주소를 모른다 | 프레임을 씌울 수 없어 보내지 못한다. ARP로 먼저 물어본다 |
| 라우터가 받은 패킷의 TTL이 1이다 | 줄이면 0이 되므로 버린다 |
| 헤더 체크섬이 맞지 않는다 | 헤더가 깨졌으니 버린다 |
| 다음 링크의 MTU보다 패킷이 크다 | 조각을 낸다. 조각을 못 내게 표시되어 있으면 버린다 |

버린 경우에 보낸 쪽에 알리는 일은 [ICMP](/Hongs_Blog/studies/computer-communication/icmp/)가 맡는다[^s5].

### 스스로 설명해 보기

1. "구간 1의 목적지 MAC은 B가 아니라 R이다."
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   LAN 1의 이더넷은 LAN 1 안의 기기에게만 프레임을 보낼 수 있다. B는 LAN 2에 있어 LAN 1의 이더넷으로는 닿지 않는다. 그래서 LAN 1 안의 다음 IP 기기인 R에게 보낸다.
   </details>
2. "R이 보낸 프레임의 출발지 MAC은 E6-E9-…가 아니라 1A-23-…이다."
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   MAC 주소는 랜카드(인터페이스)마다 하나다. R은 LAN 2 쪽 랜카드로 프레임을 내보내므로 그 랜카드의 MAC 주소가 출발지가 된다.
   </details>
3. "TTL이 바뀌면 체크섬도 바뀐다."
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   헤더 체크섬은 헤더 전체를 16비트씩 더해 만든 값이다. 헤더의 어느 칸이든 바뀌면 그 합이 달라지므로 다시 계산해야 받는 쪽 검사를 통과한다.
   </details>
- 이 구조의 핵심 아이디어는?
  <details class="inline-fold" markdown="1"><summary markdown="span">답</summary>
  끝에서 끝까지의 주소(IP)와 한 구간의 주소(MAC)를 층으로 나눈다. 라우터는 바깥 봉투만 갈아 끼우고 속 봉투는 TTL 말고는 건드리지 않는다.
  </details>
- 같은 구조를 어디서 또 볼 수 있나?
  <details class="inline-fold" markdown="1"><summary markdown="span">답</summary>
  택배가 허브 터미널을 거칠 때 송장의 최종 주소는 그대로이고, 구간마다 실은 트럭만 바뀐다. 네트워크 안에서는 [캡슐화](/Hongs_Blog/studies/computer-communication/encapsulation/)가 층마다 같은 일을 한다.
  </details>

## 자주 하는 오해

<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"라우터를 거칠 때마다 IP 목적지 주소가 다음 홉의 주소로 바뀐다."</div>

틀렸다. 다음 홉으로 바뀌는 것은 바깥 프레임의 목적지 MAC 주소다. IP 목적지 주소는 끝까지 최종 목적지다. 그럴듯해 보이는 까닭은 "패킷이 R로 간다"는 말이 맞기 때문이다. 하지만 R로 가게 만드는 것은 MAC 주소이고, IP 주소가 R을 가리키면 R은 그 패킷을 자기 것으로 보고 위층에 올려 버린다. 확인하려면 위 비교 표의 IP 칸 두 줄을 본다.

</div>


<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"라우터는 패킷을 받아 그대로 넘기니 헤더를 하나도 고치지 않는다."</div>

틀렸다. 라우터는 TTL을 1 줄이고, 그 때문에 헤더 체크섬을 다시 계산한다. 조각을 내야 하면 길이와 조각 정보 칸도 고친다. 그대로인 것은 주소, Ident, Protocol 같은 나머지 칸이다. 확인하려면 두 구간의 헤더 20바이트를 바이트마다 비교한다. 다른 바이트는 TTL 한 바이트와 체크섬 두 바이트뿐이다[^s2].

</div>


## 확인 문제

<details markdown="1"><summary markdown="span"><b>C1</b> 이번에는 B가 A에게 답장을 보낸다(처음 TTL 64). 구간 1(B → R)과 구간 2(R → A)의 출발지·목적지 MAC, 출발지·목적지 IP, TTL을 적어라. 주소는 그림의 값을 쓴다.</summary>


**답:**

| 칸 | 구간 1 (B → R) | 구간 2 (R → A) |
|---|---|---|
| 출발지 MAC | 49-BD-D2-C7-56-2A (B) | E6-E9-00-17-BB-4B (R 왼쪽) |
| 목적지 MAC | 1A-23-F9-CD-06-9B (R 오른쪽) | 74-29-9C-E8-FF-55 (A) |
| 출발지 IP | 222.222.222.222 | 222.222.222.222 |
| 목적지 IP | 111.111.111.111 | 111.111.111.111 |
| TTL | 64 | 63 |

**흔한 오답:** 구간 1의 목적지 MAC에 R의 LAN 1 쪽 주소 E6-E9-…를 쓰는 것. B는 LAN 2에 있으니 R의 LAN 2 쪽 랜카드로 보낸다.

</details>

<details markdown="1"><summary markdown="span"><b>C2</b> A와 R 사이 LAN 1에 학습 브리지가 한 대 있다. 브리지가 프레임을 넘길 때와 R이 넘길 때, 각각 MAC 주소와 TTL은 어떻게 되는가?</summary>


**답:** 브리지는 MAC 주소도 TTL도 바꾸지 않는다. 프레임을 그대로 다른 포트로 넘길 뿐이고, IP 헤더는 읽지도 않는다. R은 프레임을 벗기고 새로 씌우므로 출발지·목적지 MAC이 둘 다 바뀌고, IP 헤더의 TTL을 1 줄이고 체크섬을 다시 계산한다.<br>
**이유:** 브리지에는 IP가 없고 한 네트워크 안에서만 일한다. 라우터는 네트워크와 네트워크 사이에서 IP로 일한다.

</details>

<details markdown="1"><summary markdown="span"><b>C3</b> IP 주소는 끝까지 그대로 두면서 MAC 주소는 구간마다 바꾸는 이유를 두 주소가 하는 일로 설명하라.</summary>


**답:** IP 주소는 길 위의 모든 라우터가 "최종 목적지가 어느 네트워크인가"를 보고 다음 홉을 고르는 데 쓴다. 그래서 끝까지 최종 목적지를 가리켜야 한다. MAC 주소는 한 네트워크 안에서 다음에 받을 기기를 가리킨다. 네트워크가 바뀌면 다음에 받을 기기도, 쓰는 주소 체계도 바뀌므로 구간마다 새로 써야 한다.<br>
**흔한 오답:** "MAC 주소는 바뀌기 쉬워서"처럼 주소의 성질로 설명하는 것. 바뀌는 것은 MAC 주소 값 자체가 아니라 프레임에 적는 받는 기기다.

</details>

<details markdown="1"><summary markdown="span"><b>C4</b> "라우터를 지날 때 IP 헤더에서 바뀌는 칸은 TTL과 체크섬뿐이다." 이 말이 틀리는 경우를 하나 들고, 그때 더 바뀌는 칸을 모두 적어라.</summary>


**답:** 다음 링크의 MTU가 패킷보다 작아 라우터가 조각을 내는 경우다. 예를 들어 Total Length 1,500인 패킷이 MTU 576 링크를 만나면 세 조각이 되고, 조각마다 Total Length(572, 572, 396), Flags의 MF 비트(1, 1, 0), Fragment Offset(0, 69, 138)이 새로 쓰인다. Ident와 주소는 그대로다.<br>
**흔한 오답:** Ident도 바뀐다고 쓰는 것. Ident는 받는 쪽이 같은 데이터그램의 조각을 모으는 표지라 그대로여야 한다.

</details>

<details markdown="1"><summary markdown="span"><b>C5</b> A가 다른 LAN의 B에게 첫 프레임을 내보내려면 미리 알아야 하는 주소 세 가지와, 각각을 알아내는 프로토콜을 적어라.</summary>


**답:** B의 IP 주소(DNS), 첫 라우터 R의 IP 주소(DHCP), R의 MAC 주소(ARP).<br>
**흔한 오답:** B의 MAC 주소를 넣는 것. A는 B의 MAC 주소를 알 필요도 없고 알아도 쓸 수 없다. B는 다른 LAN에 있어서 A의 이더넷으로는 닿지 않는다.

</details>

[^s2]: 예로 정한 헤더(처음 TTL 64, Ident 0x1c46, Total Length 84, Protocol 1)를 실제 바이트로 만들어 계산했다. TTL이 1 줄면 체크섬은 0x0100 커진다(RFC 1624의 증분 갱신과 같은 결과).
[^s3]: 스위치가 MAC 주소를 고치지 않는다는 점은 [학습 브리지](/Hongs_Blog/studies/computer-communication/learning-bridge/)의 동작(프레임을 그대로 다른 포트로 넘김)에서 나온다. IP 헤더까지 보는 이른바 L3 스위치는 라우터 기능을 함께 가진 기기라 여기서 말하는 스위치에 들지 않는다.
[^s4]: NAT는 RFC 3022를 따랐다. 출발지가 경로를 기록하게 하는 Record Route 같은 옵션을 쓰면 라우터가 옵션 칸에 자기 주소를 적어 넣기도 한다(RFC 791).
[^s5]: TTL과 체크섬 처리는 RFC 791과 RFC 1812를, 조각을 못 내게 하는 표시(DF 비트)는 [단편화와 재조립](/Hongs_Blog/studies/computer-communication/fragmentation/)을 따랐다.
{% endraw %}
