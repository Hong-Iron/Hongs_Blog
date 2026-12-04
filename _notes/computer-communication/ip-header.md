---
layout: "note"
title: "IP 패킷 헤더"
display_title: "IP 패킷 헤더 (IP Header)"
kind: "concept"
kind_label: "자료구조"
num: "88"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
aliases: ["IP Header", "IPv4 Header", "IP 헤더 형식", "Version", "IHL", "Hlen", "TOS", "Type of Service", "Total Length", "Identification", "Flags", "Fragment Offset", "TTL", "Time to Live", "Protocol", "Header Checksum", "Source IP Address", "Destination IP Address", "Options", "Padding"]
description: "IP 패킷 맨 앞에 붙는 머리말(헤더)은 편지 봉투에 적는 내용과 같다. 받는 사람과 보내는 사람의 주소, 패킷 전체 길이, 앞으로 라우터를 몇 개 더 건너갈 수 있는지(수명), 받으면 위층의 누구에게 넘길지, 그리고 이 머리말이 오는 길에 깨졌는지 검사하는 값이 들어 있다. 칸이…"
prev_url: "/studies/computer-communication/repeater-bridge-router/"
prev_title: "리피터·브리지·라우터 비교"
next_url: "/studies/computer-communication/fragmentation/"
next_title: "단편화와 재조립"
math: true
mermaid: false
code_count: 2
code_files: [{"t": "88_ip-header_impl.py", "u": "/studies/computer-communication/code/88_ip-header_impl/", "r": "구현"}, {"t": "88_ip-header_plot.py", "u": "/studies/computer-communication/code/88_ip-header_plot/", "r": "그림 생성"}]
permalink: "/studies/computer-communication/ip-header/"
---
{% raw %}
<div class="callout callout-summary" markdown="1">
<div class="callout-title callout-title--default" markdown="span">요약</div>

IP 패킷 맨 앞에 붙는 머리말(헤더)은 편지 봉투에 적는 내용과 같다. 받는 사람과 보내는 사람의 주소, 패킷 전체 길이, 앞으로 라우터를 몇 개 더 건너갈 수 있는지(수명), 받으면 위층의 누구에게 넘길지, 그리고 이 머리말이 오는 길에 깨졌는지 검사하는 값이 들어 있다. 칸이 많아 보여도 대부분은 어느 프로토콜에나 있는 기본 항목이라, 하는 일이 적은 IP답게 실제 내용은 간단하다. 다만 깨짐 검사는 머리말만 하고 뒤에 실린 데이터는 검사하지 않는다.

</div>


## 예시로 보기

라우터는 패킷을 받을 때마다 다음에 어디로 넘길지 정한다. 이때 라우터가 읽는 것은 헤더뿐이다. 헤더에 빠진 칸이 있으면 라우터도 받는 컴퓨터도 할 일을 할 수 없다. 그래서 헤더의 칸을 외우기보다, IP가 하는 일에서 "이 칸이 있어야겠다"를 짐작하는 편이 빠르다.

- IP는 패킷마다 따로 길을 찾는 데이터그램 방식이다([데이터그램](/Hongs_Blog/studies/computer-communication/datagram/)). 그러니 패킷마다 목적지의 온전한 주소가 있어야 한다. 답장을 보내려면 출발지 주소도 있어야 한다.
- 받는 쪽은 데이터가 어디서 끝나는지 알아야 한다. 끝 표시 문자를 쓰지 않으면 길이를 적어야 한다.
- 위층에는 TCP, UDP처럼 여러 프로토콜이 IP 하나를 나눠 쓴다. 받는 쪽이 어느 위층에 넘길지 알려 주는 번호가 있어야 한다([다중화](/Hongs_Blog/studies/computer-communication/multiplexing/)의 DEMUX 키).
- 데이터그램은 길이 막히면 돌아서 간다. 끝이 없으면 고장 난 경로를 영원히 돌 수 있으니 수명을 정해야 한다.

실제 헤더 하나를 읽어 본다. 아래는 옵션 없는 헤더 20바이트를 16진수로 적은 것이다[^s1].

`45 00 00 3c 1c 46 40 00 40 06 81 da 6f 6f 6f 6f de de de de`

1. *첫 바이트 `45`:* 앞 4비트 `4`가 버전(IPv4), 뒤 4비트 `5`가 헤더 길이다. 헤더 길이는 32비트 줄(4바이트) 단위라 $$5 \times 4 = 20$$바이트다.
2. *`00`:* 서비스 종류(TOS). 0이면 특별한 대우가 없다.
3. *`00 3c`:* 전체 길이 $$0\text{x}3c = 60$$바이트. 헤더가 20바이트이니 데이터는 $$60 - 20 = 40$$바이트다.
4. *`1c 46 40 00`:* 조각내기에 쓰는 칸들이다. 식별 번호 `1c46`, 그다음 16비트 `4000`의 앞 3비트가 플래그, 나머지 13비트가 오프셋이다([단편화와 재조립](/Hongs_Blog/studies/computer-communication/fragmentation/)).
5. *`40`:* TTL $$= 0\text{x}40 = 64$$. 라우터를 64개까지 건널 수 있다.
6. *`06`:* 프로토콜 번호 6, 곧 TCP다. 받는 쪽 IP는 데이터를 TCP에 넘긴다.
7. *`81 da`:* 헤더 체크섬.
8. *`6f 6f 6f 6f`:* 출발지 주소. $$0\text{x}6f = 111$$이라 111.111.111.111이다. 마지막 `de de de de`는 목적지 222.222.222.222다.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/88_ip-header_fig1.svg" alt="그림" width="588" height="307" loading="lazy">

그림은 같은 헤더를 32비트씩 끊어 위에서 아래로 쌓은 것이다. 위 눈금이 한 줄 안의 비트 번호(0~31), 왼쪽 숫자가 그 줄이 시작하는 바이트 위치다. 칸 안의 숫자가 그 칸의 비트 수다. 오른쪽 이름처럼 첫 줄은 형식과 길이, 둘째 줄은 조각내기, 셋째 줄은 전달 관리, 넷째·다섯째 줄은 주소, 맨 아래 점선 줄은 있을 때만 붙는 옵션이다[^s2].

링크 계층의 프레임은 첫 비트부터 한 줄로 길게 늘어놓고 그렸다. IP부터는 컴퓨터 소프트웨어가 처리하므로 컴퓨터가 한 번에 다루는 32비트 단위(워드)로 접어서 그린다. 둘째 줄은 첫째 줄 바로 뒤에 이어지는 비트일 뿐, 내용은 같다.

## 정의

IPv4 헤더는 고정된 20바이트(32비트 줄 5개)에, 필요할 때만 옵션을 4바이트 단위로 더 붙인 것이다.

| 칸 | 비트 | 담는 것 | 단위·값 |
|---|---|---|---|
| Version | 4 | 헤더 형식의 판. 이 값에 따라 뒤를 다르게 읽는다 | 현재 4 |
| IHL(Hlen) | 4 | 헤더 길이 | 32비트 줄 수. 5~15 |
| TOS | 8 | 서비스 종류. 패킷을 차등 대우할 자리 | 현재 보통 쓰지 않음 |
| Total Length | 16 | 헤더와 데이터를 합친 전체 길이 | 바이트. 최대 65,535 |
| Identification | 16 | 같은 원래 패킷에서 나온 조각끼리 같은 번호 | — |
| Flags | 3 | 조각내기 표시. 그중 MF는 "뒤에 조각이 더 있다" | 비트 |
| Fragment Offset | 13 | 이 조각의 데이터가 원래 데이터의 몇 번째 자리인지 | 8바이트 단위 |
| TTL | 8 | 앞으로 지날 수 있는 라우터 수 | 홉. 라우터마다 1 줄임 |
| Protocol | 8 | 받으면 넘길 위층 프로토콜(DEMUX 키) | TCP = 6, UDP = 17 |
| Header Checksum | 16 | 헤더만 대상으로 한 인터넷 체크섬 | — |
| Source / Destination Address | 32씩 | 출발지·목적지 IP 주소 | — |
| Options + Padding | 가변 | 있을 때만. 0으로 채워 32비트 줄에 맞춤 | — |

한 칸의 비트 수가 그 칸의 범위를 정한다. Total Length가 16비트라서 패킷 전체는 $$2^{16} - 1 = 65{,}535$$바이트(약 64 KB)를 넘을 수 없다. IHL이 4비트라서 헤더는 $$15 \times 4 = 60$$바이트를 넘을 수 없고, 옵션은 많아야 40바이트다[^s3].

옵션이 없으면 IHL이 왜 필요할까? 옵션이 붙으면 헤더 길이가 달라진다. 받는 쪽은 헤더가 어디서 끝나는지 알아야 데이터의 첫 바이트를 찾는다. 헤더 길이를 적어 두면 경계 표시 문자가 없어도 된다.

헤더가 늘 지켜야 하는 조건(표현 불변식)은 다음과 같다. 받는 쪽은 이 조건이 깨진 헤더를 버린다[^s3].

<div class="callout callout-theorem" markdown="1">
<div class="callout-title" markdown="span">헤더가 지키는 조건</div>

기호로 쓰면 $$h = 4 \cdot \text{IHL}$$(헤더 바이트 수), $$T = \text{Total Length}$$(전체 바이트 수)일 때

$$5 \le \text{IHL} \le 15, \qquad h \le T \le 65{,}535, \qquad d = T - h$$

- $$d$$: 데이터 바이트 수. 전체에서 헤더를 뺀 값이다.
- 헤더를 체크섬 칸까지 포함해 16비트씩 1의 보수로 더하면 모든 비트가 1(0xFFFF)이다.
- Version = 4.

</div>


예: IHL = 6, Total Length = 100이면 헤더는 $$6 \times 4 = 24$$바이트(옵션 4바이트 포함)이고, 데이터는 $$100 - 24 = 76$$바이트다.

### TTL: 데이터그램의 수명

TTL(Time to Live)은 데이터그램이 앞으로 방문할 수 있는 라우터의 수다. 라우터는 데이터그램을 넘길 때마다 TTL을 1 줄이고, 0이 되면 더 보내지 않고 버린다.

이 칸이 있는 까닭은 데이터그램 방식의 장점과 붙어 있다. 데이터그램은 가다가 길이 막히면 다른 길로 돌아간다(장애 극복). 하지만 받는 컴퓨터가 꺼져 있으면 아무리 돌아도 닿을 수 없다. 끝이 없으면 이런 패킷들이 밤새 돌아다니며 쌓이고, 그 자체가 새 장애가 된다. 그래서 수명을 시간이 아니라 건널 수 있는 라우터 수로 정해 둔다.

TTL을 몇으로 줄지는 보내는 쪽이 정한다. 네트워크가 불안정한 곳에서 실험할 때는 TTL을 작게 준다. 잘못된 패킷이 돌더라도 가까운 범위에서 사라지기 때문이다.

### Protocol: 위층을 고르는 키

IP 위에는 TCP, UDP가 있고, 둘을 건너뛰고 IP를 바로 쓰는 프로그램도 있다. 보내는 쪽 IP는 여러 위층의 데이터를 한 줄로 섞어 보낸다(다중화). 받는 쪽 IP는 그것을 다시 원래 위층에 나눠 줘야 한다(역다중화). Protocol 칸의 번호가 그 기준이다. 회사에 온 우편을 부서별로 나누려면 봉투에 부서 이름이 적혀 있어야 하는 것과 같다.

### Header Checksum: 헤더만 검사

체크섬은 [인터넷 체크섬](/Hongs_Blog/studies/computer-communication/internet-checksum/) 방식으로 계산한다. 헤더를 16비트씩 잘라 더하고 뒤집은 값이다. 라우터는 헤더를 읽기 전에 같은 방식으로 더해 보고, 맞지 않으면 패킷을 버린다.

왜 헤더만 검사할까? IP가 만들어진 1970년대에는 비트 오류가 잦았다. 헤더가 깨진 채로 가면, 엉뚱한 주소를 들고 돌아다니며 쓸데없는 일만 늘린다. 그렇다고 최대 64 KB의 데이터까지 라우터마다 검사하는 것은 너무 큰 부담이었다. 그래서 짧은 헤더만 라우터마다 검사하기로 했다. 데이터의 오류는 끝의 컴퓨터(예: TCP)가 맡는다[^s4].

라우터가 TTL을 줄이면 헤더가 바뀌므로 체크섬도 새로 계산해야 한다. 그 뒤 통신 기술이 좋아져 헤더만 깨지는 일이 드물어졌다. 그래서 다음 세대인 IPv6는 헤더 체크섬을 빼 버렸다.

### Version과 TOS

헤더 형식은 쓰다 보면 기능이 붙어 바뀐다. 맨 앞에 판 번호를 두면, 받는 쪽은 이 숫자를 보고 뒤를 어떻게 읽을지 정한다. 지금 쓰는 IPv4는 4이고, 다음 세대 IPv6는 6이다.

TOS는 우편의 보통·빠른·특급처럼 패킷을 차등 대우할 때 쓰려고 잡아 둔 자리다. 지금은 보통 쓰지 않고 모든 패킷을 똑같이 다룬다.

### 연산과 비용

| 연산 | 누가 | 하는 일 | 비용 |
|---|---|---|---|
| 만들기 | 보내는 호스트 | 칸을 채우고 체크섬을 계산해 넣음 | 헤더 길이에 비례. 많아야 30번의 16비트 덧셈 |
| 읽기(필드 꺼내기) | 모든 IP 노드 | 정해진 비트 위치에서 값을 꺼냄 | 칸마다 일정(위치가 고정) |
| 체크섬 검사 | 모든 IP 노드 | 헤더를 16비트씩 더해 0xFFFF인지 확인 | 헤더 길이에 비례 |
| 넘기기 | 라우터 | 검사 → TTL 1 줄임 → 0이면 버림 → 체크섬 다시 계산 | 다시 더하면 헤더 길이에 비례, 바뀐 16비트만 고치면 일정 |

라우터가 체크섬을 처음부터 다시 더할 필요는 없다. 바뀐 16비트 하나의 옛값과 새값만으로 고칠 수 있다(RFC 1624). 위 예에서 TTL이 64에서 63으로 줄면 (TTL, Protocol) 16비트가 0x4006에서 0x3F06으로 0x0100 줄고, 체크섬은 0x81da에서 0x82da로 0x0100 는다[^s5].

### 다른 설계와 견주기

| 선택 | IPv4의 선택 | 얻는 것 | 잃는 것 |
|---|---|---|---|
| 그리는 단위 | 32비트 줄 | 소프트웨어가 워드 단위로 빨리 읽음 | 옵션을 32비트에 맞추려 0을 채움 |
| 헤더 길이 | 가변(옵션) | 나중에 기능을 붙일 여지 | 헤더 길이 칸이 따로 필요 |
| 오류 검사 | 헤더만, 라우터마다 | 깨진 주소로 헤매는 일을 막음 | 라우터마다 계산, 데이터 오류는 못 잡음 |
| 수명 | 라우터 수(TTL) | 고리에 빠져도 끝남 | 라우터마다 헤더가 바뀌어 체크섬도 바뀜 |

IPv6는 헤더를 40바이트 고정으로 하고, 체크섬과 조각내기 칸을 기본 헤더에서 뺐다. 라우터의 일을 줄이는 쪽을 고른 것이다[^s6].

## 스스로 설명해 보기

1. "옵션이 없으면 IHL = 5다"
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   고정 칸의 비트를 모두 더하면 $$4+4+8+16+16+3+13+8+8+16+32+32 = 160$$비트, 곧 20바이트다. IHL은 4바이트 단위라 $$20 / 4 = 5$$다.
   </details>
2. "Total Length가 60이면 데이터는 40바이트다"
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   Total Length는 헤더를 포함한 전체 길이다. 헤더는 IHL × 4 = 20바이트이니 $$60 - 20 = 40$$이다.
   </details>
3. "라우터를 하나 지나면 체크섬이 바뀐다"
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   라우터가 TTL을 1 줄인다. 체크섬은 헤더 전체의 합에서 나온 값이라, 헤더의 한 칸이 바뀌면 체크섬도 다시 맞춰야 받는 쪽 검사를 통과한다.
   </details>

- 이 헤더를 읽는 핵심 아이디어는?
  <details class="inline-fold" markdown="1"><summary markdown="span">답</summary>
  프로토콜이 하는 일에서 칸을 짐작한다. 데이터그램이니 주소, 받는 쪽이 끝을 알아야 하니 길이, 계층 구조이니 위층 번호, 돌아가는 길이 있으니 수명.
  </details>
- 같은 방법을 쓸 수 있는 다른 상황은?
  <details class="inline-fold" markdown="1"><summary markdown="span">답</summary>
  처음 보는 프로토콜 헤더 전부. 예를 들어 [이더넷 프레임](/Hongs_Blog/studies/computer-communication/ethernet-frame/)에서도 주소, 위층 번호(type), 오류 검사(CRC)를 같은 식으로 찾을 수 있다.
  </details>

## 예제

**예제 1 · 옵션이 붙은 헤더.** 옵션 4바이트를 붙이고 데이터 40바이트를 싣는다. IHL과 Total Length는[^s1]?

1. *헤더 길이:* $$20 + 4 = 24$$바이트. 4바이트 단위로 $$24 / 4 = 6$$이니 IHL = 6이다.
2. *전체 길이:* $$24 + 40 = 64$$바이트. Total Length = 64다.

옵션이 3바이트라면? 32비트 줄에 맞추려 0을 1바이트 채워(Padding) 4바이트로 만든다. 결과는 위와 같다.

**경계 사례.** 헤더는 가장 크면 60바이트(IHL = 15)다. 옵션 없는 패킷이 실을 수 있는 데이터는 많아야 $$65{,}535 - 20 = 65{,}515$$바이트다. TTL이 1인 데이터그램은 다음 라우터에서 0이 되어 버려진다[^s1].

**칸을 하나씩 빼면.**
- TTL이 없으면: 포워딩 표가 잘못되어 두 라우터가 서로에게 넘기는 고리가 생기면, 패킷이 끝없이 돈다. TTL 8로 보내면 여덟 번 넘겨진 뒤 버려진다([데이터그램 포워딩](/Hongs_Blog/studies/computer-communication/datagram-forwarding/)의 검증 코드)[^s1].
- Protocol이 없으면: 받는 쪽 IP는 데이터를 TCP에 줄지 UDP에 줄지 알 수 없다.
- 체크섬이 헤더만 보므로: 데이터 쪽 바이트가 바뀌어도 IP 검사는 통과한다. 데이터 오류는 위층이 잡아야 한다.

<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 예시 헤더의 모든 칸과 체크섬 0x81da, 160비트 = 20바이트, IHL 15·Total Length 65,535의 한계, 옵션 4바이트일 때 IHL 6, 라우터 세 개를 지나며 TTL만 64→61로 줄고 체크섬이 0x0100씩 늘며 다른 칸은 그대로, RFC 1624 방식의 고침과 다시 계산한 값이 같음, 헤더 160비트 중 어느 한 비트가 뒤집혀도 검사에 걸림, 데이터 오류는 걸리지 않음, 카드 C1의 헤더 — [88_ip-header_impl.py](/Hongs_Blog/studies/computer-communication/code/88_ip-header_impl/). 칸 크기와 범위는 비트 수에서 바로 나오는 계산이고, 나머지는 실험으로 확인했다.</div>

</div>


## 활용

- **꼭 챙길 칸.** 주소, Total Length, Protocol, TTL이다. 나머지는 거의 모든 프로토콜이 기본으로 갖는 칸이거나, 조각내기처럼 필요할 때만 쓰는 칸이다.
- **실제로 보는 곳.** Wireshark 같은 패킷 분석 도구는 이 헤더를 칸별로 풀어 보여 준다. 위 16진수 읽기가 그 일이다[^s4].
- **흔한 실수.** IHL을 바이트로 읽는 것(5는 20바이트다). Total Length를 데이터 길이로 읽는 것(헤더 포함이다). Fragment Offset을 바이트로 읽는 것(8바이트 단위다). TTL을 초로 읽는 것[^s4].
- 다음 문서: 둘째 줄의 세 칸은 [단편화와 재조립](/Hongs_Blog/studies/computer-communication/fragmentation/)에서, 라우터를 지날 때 바뀌는 칸은 [전달 과정에서 바뀌는 주소](/Hongs_Blog/studies/computer-communication/address-change-in-forwarding/)에서 다룬다.

## 연결

- 선수: [인터넷과 IP 서비스 모델](/Hongs_Blog/studies/computer-communication/internet-service-model/)(데이터그램, 최선 노력), [인터넷 체크섬](/Hongs_Blog/studies/computer-communication/internet-checksum/), [캡슐화](/Hongs_Blog/studies/computer-communication/encapsulation/)(헤더를 앞에 붙이기)
- 관련: [다중화](/Hongs_Blog/studies/computer-communication/multiplexing/)(Protocol = DEMUX 키), [MAC 주소와 이더넷 프레임](/Hongs_Blog/studies/computer-communication/ethernet-frame/)(아래 계층의 헤더), [IP 주소와 클래스](/Hongs_Blog/studies/computer-communication/ip-address/)(주소 칸 32비트의 구조), [ICMP](/Hongs_Blog/studies/computer-communication/icmp/)(TTL이 0이 되어 버릴 때 알리는 메시지)

## 자주 하는 오해

<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"IP 체크섬이 맞으면 데이터도 깨지지 않은 것이다"</div>

틀렸다. 체크섬이라는 이름 때문에 패킷 전체를 검사한다고 여기기 쉽다. 실제로 IP 체크섬은 헤더만 더한 값이라 데이터가 바뀌어도 그대로다. 검증 코드에서 데이터 바이트 하나를 뒤집어도 헤더 검사는 통과한다. 데이터 오류는 링크 계층의 CRC와 위층 TCP·UDP의 체크섬이 잡는다[^s4].

</div>


<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"TTL은 패킷이 살아 있을 수 있는 시간(초)이다"</div>

틀렸다. 이름이 Time to Live라 시간처럼 들린다. 실제로 라우터는 시계를 보지 않고, 넘길 때마다 1씩 줄인다. 그래서 TTL은 남은 홉(라우터) 수다. 64로 출발한 패킷은 라우터 셋을 지나면 61이 된다[^s7].

</div>


## 확인 문제

<details markdown="1"><summary markdown="span"><b>C1</b> 헤더 <code>45 00 00 54 ab cd 00 00 11 11 ec 6b 0a 03 02 04 c0 0c 45 4d</code>를 읽어라. 헤더 길이, 데이터 길이, 조각인지 여부, TTL, 위층 프로토콜, 출발지와 목적지 주소는?</summary>


**답:** 버전 4, IHL 5라 헤더 20바이트. Total Length $$0\text{x}54 = 84$$라 데이터 64바이트. 플래그·오프셋이 모두 0이라 조각나지 않은 패킷이다. TTL $$0\text{x}11 = 17$$, Protocol $$0\text{x}11 = 17$$은 UDP. 출발지 10.3.2.4, 목적지 $$0\text{x}c0.0\text{x}0c.0\text{x}45.0\text{x}4d$$ = 192.12.69.77.<br>
**흔한 오답:** 84를 데이터 길이로 읽는 것. TTL과 Protocol이 둘 다 `11`이라 같은 칸으로 보는 것.

</details>

<details markdown="1"><summary markdown="span"><b>C2</b> IP 체크섬은 왜 데이터는 빼고 헤더만 검사하나? 그리고 라우터는 왜 이 값을 매번 다시 계산해야 하나?</summary>


**답:** 헤더가 깨지면 잘못된 주소로 헤매며 쓸데없는 일을 늘리니 라우터마다 막고 싶었다. 하지만 최대 64 KB의 데이터까지 라우터마다 검사하기에는 부담이 컸다. 그래서 짧은 헤더만 검사한다. 라우터는 TTL을 1 줄여 헤더를 바꾸므로 체크섬을 새로 맞춰야 다음 노드의 검사를 통과한다.<br>
**흔한 오답:** "데이터는 암호화되어 있어서"처럼 근거 없는 이유를 대는 것.

</details>

<details markdown="1"><summary markdown="span"><b>C3</b> 헤더에 TTL 칸이 없다고 하자. 라우터 X는 목적지 네트워크 N을 Y로, Y는 N을 X로 보내도록 표가 잘못되어 있다. 무슨 일이 생기나?</summary>


**답:** N으로 가는 패킷이 X와 Y 사이를 끝없이 오간다. 버릴 기준이 없으니 그런 패킷이 쌓이면서 링크와 라우터를 차지해 다른 패킷까지 막힌다. TTL이 있으면 정해진 횟수만큼 넘겨진 뒤 0이 되어 버려진다.

</details>

<details markdown="1"><summary markdown="span"><b>C4</b> 헤더의 IHL이 6, Total Length가 100이다. 헤더는 몇 바이트이고 데이터는 몇 바이트인가? 두 칸의 단위가 어떻게 다른지도 말하라.</summary>


**답:** 헤더 24바이트, 데이터 76바이트. IHL은 32비트 줄(4바이트) 수이고, Total Length는 헤더를 포함한 바이트 수다.<br>
**흔한 오답:** 헤더 6바이트로 읽거나, 데이터를 100바이트로 보는 것.

</details>

<details markdown="1"><summary markdown="span"><b>C5</b> 라우터가 데이터그램을 넘길 때 헤더에 하는 일을 순서대로 쓰라.</summary>


**답:** ① 헤더 체크섬을 검사해 틀리면 버린다. ② 목적지 주소를 보고 다음 홉을 정한다. ③ TTL을 1 줄이고 0이 되면 버린다. ④ 바뀐 헤더의 체크섬을 다시 계산한다. ⑤ 필요하면 조각낸다. 주소, Protocol 같은 나머지 칸은 건드리지 않는다.<br>
**이유:** 헤더에서 라우터를 지날 때마다 바뀌는 것은 TTL과 체크섬뿐이다.

</details>

[^s1]: 값은 [88_ip-header_impl.py](/Hongs_Blog/studies/computer-communication/code/88_ip-header_impl/)로 만들고 확인했다. 예시 헤더의 주소 111.111.111.111과 222.222.222.222는 [전달 과정에서 바뀌는 주소](/Hongs_Blog/studies/computer-communication/address-change-in-forwarding/)의 예와 맞췄다.
[^s2]: [88_ip-header_plot.py](/Hongs_Blog/studies/computer-communication/code/88_ip-header_plot/)가 그렸고, 칸의 비트 수 합이 160인지 같은 코드에서 확인했다. 줄마다 붙인 이름(형식과 길이 등)은 설명을 위해 붙인 것이다.
[^s3]: RFC 791(Internet Protocol, 1981)과 Peterson & Davie, *Computer Networks: A Systems Approach* 3.2절을 따랐다.
[^s4]: 데이터 쪽 오류를 TCP·UDP 체크섬과 링크 계층 CRC가 잡는 것은 Peterson & Davie 2장·5장의 내용이다.
[^s5]: RFC 1624의 식 $$HC' = \sim(\sim HC + \sim m + m')$$를 쓰고, 다시 계산한 값과 같은지 검증 코드로 확인했다. 0x0100씩 느는 것은 이 예에서 자리 넘침이 없기 때문이다.
[^s6]: IPv6의 40바이트 고정 헤더와, 체크섬·조각내기 칸이 기본 헤더에 없다는 것은 RFC 8200을 따랐다.
[^s7]: RFC 791은 TTL을 초 단위로 정의하되 라우터가 적어도 1씩 줄이라고 정했고, 실제 라우터는 홉마다 1씩 줄이므로 사실상 홉 수가 되었다.
{% endraw %}
