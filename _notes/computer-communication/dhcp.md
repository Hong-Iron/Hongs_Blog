---
layout: "note"
title: "DHCP"
display_title: "DHCP (Dynamic Host Configuration Protocol)"
kind: "concept"
kind_label: "모델"
num: "94"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
aliases: ["Dynamic Host Configuration Protocol", "동적 호스트 구성 프로토콜", "호스트 구성", "Host Configuration", "DHCP 서버", "DHCP 릴레이", "DHCP Relay", "릴레이 에이전트", "Relay Agent", "주소 풀", "Address Pool", "주소 임대", "Address Lease", "DISCOVER", "OFFER", "REQUEST", "ACK"]
description: "새로 켠 컴퓨터는 자기 랜카드 주소(MAC 주소) 말고는 아무것도 모른다. 그래서 랜 전체에 \"설정 좀 주세요\"라고 외치고(방송), 늘 켜져 있는 DHCP 서버가 쓸 IP 주소와 바깥으로 나가는 라우터 주소 같은 설정을 정해 준다. 손으로 설정할 일이 없어지고, 주소는 정해진 시간…"
prev_url: "/studies/computer-communication/arp/"
prev_title: "ARP"
next_url: "/studies/computer-communication/icmp/"
next_title: "ICMP"
math: true
mermaid: false
code_count: 2
code_files: [{"t": "94_dhcp_impl.py", "u": "/studies/computer-communication/code/94_dhcp_impl/", "r": "구현"}, {"t": "94_dhcp_plot.py", "u": "/studies/computer-communication/code/94_dhcp_plot/", "r": "그림 생성"}]
permalink: "/studies/computer-communication/dhcp/"
---
{% raw %}
<div class="callout callout-summary" markdown="1">
<div class="callout-title callout-title--default" markdown="span">요약</div>

새로 켠 컴퓨터는 자기 랜카드 주소(MAC 주소) 말고는 아무것도 모른다. 그래서 랜 전체에 "설정 좀 주세요"라고 외치고(방송), 늘 켜져 있는 DHCP 서버가 쓸 IP 주소와 바깥으로 나가는 라우터 주소 같은 설정을 정해 준다. 손으로 설정할 일이 없어지고, 주소는 정해진 시간 동안만 빌려주므로(임대) 안 쓰는 주소가 서버로 돌아온다. 단, 주는 주소는 그 컴퓨터가 붙은 네트워크에 맞아야 하므로 서버는 네트워크마다 따로 주소 묶음을 관리한다.

</div>


## 예시로 보기

노트북을 다른 연구실로 들고 가서 켜면 바로 인터넷이 될까? 원래는 안 된다. 통신하려면 맞춰야 할 설정이 몇 가지 있다.

- *IP 주소.* 남과 겹치지 않아야 할 뿐 아니라, 그 네트워크의 다른 호스트들과 앞부분(네트워크 부분)이 같아야 한다. 예를 들어 학교 네트워크가 165.194로 시작하면 내 주소도 165.194로 시작해야 한다. 집에서 쓰던 주소를 그대로 쓰면 통신이 안 된다.
- *기본 라우터 주소.* 같은 네트워크 밖으로 나가려면 패킷을 학교 라우터에 넘겨야 한다. 그 라우터의 IP 주소를 알아야 한다([데이터그램 포워딩](/Hongs_Blog/studies/computer-communication/datagram-forwarding/)).
- *이름 서버(DNS 서버) 주소.* 웹 브라우저는 IP 주소 대신 www 같은 이름을 쓴다. 이름을 주소로 바꿔 줄 서버를 알아야 한다.
- *서브넷 마스크.* 주소의 어디까지가 네트워크 부분인지 알려 주는 값이다. 잘못 넣으면 같은 네트워크인지 아닌지를 잘못 가려 통신이 끊긴다([서브넷팅](/Hongs_Blog/studies/computer-communication/subnetting/)).

예전에는 이것을 사람이 손으로 넣었다. 인터넷을 일반 사람이 쓰게 되면서 자동으로 맞춰야 했고, 컴퓨터를 옮기거나 라우터가 바뀌어도 스스로 다시 알아내야 했다. 그래서 나온 프로토콜이 DHCP다(Dynamic은 그때그때 알아낸다는 뜻이다).

### 네 번 주고받기

DHCP 서버는 늘 켜져 있으면서 빌려줄 수 있는 IP 주소 묶음(주소 풀)과 라우터·DNS 같은 설정을 갖고 있다. 설정을 받으려는 컴퓨터를 DHCP 클라이언트라고 부른다.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/94_dhcp_fig2.svg" alt="그림" width="604" height="507" loading="lazy">

그림은 공유기처럼 같은 랜 안에 서버가 있을 때 클라이언트 A가 주소를 받는 과정이다. 왼쪽 세로줄이 A, 가운데가 서버이고, 시간은 위에서 아래로 흐른다. 오른쪽에 각 메시지의 보낸 이·받는 이와 내용을 적었다[^s1].

1. *① DISCOVER.* A는 IP 주소가 없으니 보낸 이를 0.0.0.0으로 적는다. 서버 주소도 모르니 받는 이를 255.255.255.255(이 랜의 모두)로 적어 방송한다. 모르면 다 같이 듣는 곳에 대고 묻는다는 점은 [ARP](/Hongs_Blog/studies/computer-communication/arp/)와 같다.
2. *② OFFER.* 서버는 풀에서 빈 주소 하나(111.111.111.100)를 골라 "8시간 빌려줄게요"라고 제안한다. A가 DISCOVER에 자기 MAC을 담아 보냈으므로, 서버는 그 MAC으로 콕 집어 보낼 수 있다. A가 방송으로 달라고 표시했으면 방송으로 보낸다[^s2].
3. *③ REQUEST.* A는 "111.111.111.110 서버의 제안을 받겠다"고 다시 방송한다. 서버가 여럿이면 제안도 여럿 올 수 있다. 방송으로 알리면 뽑히지 않은 서버들도 듣고 자기가 제안했던 주소를 풀로 되돌린다[^s2].
4. *④ ACK.* 서버가 확정한다. 주소와 함께 서브넷 마스크, 기본 라우터, DNS 서버, 임대 시간을 보낸다. 이제 A는 주소가 있다.
5. *⑤⑥ 임대 연장.* 주소는 빌린 것이다. 임대 시간의 절반(8시간이면 4시간)이 지나면 A는 이제 자기 주소로 서버에게 직접(유니캐스트) "계속 쓰겠다"고 요청하고, 서버가 ACK로 연장한다. 연장되지 않은 채 임대가 끝나면 그 주소는 풀로 돌아가 다른 컴퓨터에게 간다[^s2].

IP 주소는 귀한 자원이라 영원히 주지 않고 빌려준다(임대). 예를 들어 일주일을 빌려주고, 연장하지 않으면 다른 컴퓨터에게 준다.

### 서버가 꼭 그 랜에 있어야 할까

가장 쉬운 방법은 랜마다 서버를 하나씩 두는 것이다. 늘 켜져 있는 라우터나 공유기 안에 서버 프로그램을 넣으면 된다. 그런데 서버가 랜마다 있으면 주소 묶음도 랜마다 조각조각 나눠야 한다.

방마다 주소 10개씩 떼어 주었다고 하자. 어떤 방은 2~3개만 쓰고 나머지는 논다. 그렇다고 3개만 주면 10대가 몰린 날 주소가 모자라 통신이 안 된다. 조각이 많을수록 남는 주소와 모자란 주소가 함께 생긴다.

그래서 랜에는 진짜 서버 대신 중계만 하는 DHCP 릴레이(relay agent)를 두고, 진짜 서버는 뒤쪽에 하나만 둔다.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/94_dhcp_fig1.svg" alt="그림" width="600" height="381" loading="lazy">

그림은 서버가 없는 두 랜(LAN1, LAN2)과 다른 네트워크 너머의 서버 하나를 그린 것이다. 라우터 R1, R2 안에 릴레이가 있다. 왼쪽 위에서 오른쪽으로 화살표를 따라가면 LAN1의 호스트 A가 주소를 받는 길이다[^s1].

1. *① 방송.* A는 평소처럼 DISCOVER를 방송한다. A 쪽에서는 서버가 같은 랜에 있는지 없는지 알 필요가 없다.
2. *② 서버에게 유니캐스트.* 방송은 라우터를 넘지 못한다. 그래서 R1 안의 릴레이가 이 요청을 받아, 미리 설정해 둔 서버 주소로 한 명에게 보낸다. 이때 메시지에 자기 주소 111.111.111.110을 적어 넣는다(릴레이 주소, giaddr).
3. *③ 응답.* 서버는 릴레이 주소를 보고 요청이 LAN1에서 왔다는 걸 안다. 그래서 LAN1용 풀(111…100~103)에서 주소를 골라 릴레이에게 돌려보낸다.
4. *④ A에게 전달.* 릴레이가 응답을 A에게 넘긴다.

서버는 여러 랜의 풀을 한곳에서 관리하므로 관리하기 쉽다. 쓰는 쪽(호스트)은 아무것도 바꾸지 않았고, 시스템 안에서만 중계 단계가 끼었다[^s3].

### 공유기에서

집의 공유기는 두 얼굴을 갖는다. 바깥(인터넷 서비스 업체) 쪽에서는 DHCP 클라이언트가 되어 업체의 서버에게 IP 주소 하나를 받는다. 안쪽 집 네트워크에서는 DHCP 서버가 되어 집 안 컴퓨터들에게 192.168.x.x처럼 집 안에서만 쓰는 주소(사설 주소)를 나눠 준다([NAT와 공유기](/Hongs_Blog/studies/computer-communication/nat/)).

## 정의

DHCP는 IP 주소가 없는 호스트가 방송으로 요청하면, 서버가 주소 풀에서 그 호스트의 네트워크에 맞는 주소를 골라 정해진 시간 동안 빌려주고, 서브넷 마스크·기본 라우터·DNS 서버 같은 설정도 함께 알려 주는 프로토콜이다. 서버가 다른 네트워크에 있으면 클라이언트 랜의 릴레이가 요청을 서버로 중계한다.

<div class="callout callout-definition" markdown="1">
<div class="callout-title" markdown="span">임대와 갱신 시각</div>

임대를 시각 $$t_0$$에 받았고 임대 시간이 $$L$$이면

$$T_1 = t_0 + 0.5\,L, \qquad T_2 = t_0 + 0.875\,L, \qquad \text{만료} = t_0 + L$$

- $$T_1$$(갱신 시각): 이때부터 처음 받은 서버에게 유니캐스트로 연장을 요청한다.
- $$T_2$$(재바인딩 시각): 그때까지 답이 없으면 어느 서버든 받으라고 방송으로 연장을 요청한다.
- 만료 때까지 연장하지 못하면 그 주소를 더 쓰면 안 된다[^s2].

</div>


말로 하면 "절반 지나면 빌려준 곳에 묻고, 8분의 7쯤 지나면 아무에게나 묻는다"이다. 8시간을 빌리면 4시간 뒤에 갱신하고, 7시간 뒤에는 방송으로 다시 묻는다.

ARP와 견주면 같은 점과 다른 점이 뚜렷하다. 둘 다 모를 때 방송으로 묻는다. ARP는 찾는 IP의 주인이 답하고, DHCP는 서버가 답한다. ARP 메시지는 이더넷 프레임에 바로 실리지만, DHCP 메시지는 UDP 데이터그램(클라이언트 68번, 서버 67번 포트)에 담겨 IP 패킷으로 간다. 주소가 없는 클라이언트도 보낸 이 0.0.0.0, 받는 이 255.255.255.255로 IP 패킷을 만들 수 있기 때문이다[^s2].

## 예제

**주소 풀이 바닥날 때.** 서버가 LAN1용으로 111.111.111.100~103, 4개를 갖고 임대 시간은 8시간이다. 0시에 A가 .100을 받고, 1시에 세 대가 .101~.103을 받는다[^s4].

1. *다섯 번째 기계(1시):* 빈 주소가 없다. 서버는 제안하지 못하고, 그 기계는 주소를 못 받는다.
2. *LAN2 풀이 남아 있어도:* LAN2 주소(222.222.222.x)를 줄 수는 없다. LAN1에서 쓰면 네트워크 부분이 달라 라우터가 그 기계로 오는 패킷을 LAN2로 보낸다.
3. *8시 30분:* A가 연장하지 않았다면 .100의 임대는 8시에 끝났다. 서버는 .100을 다섯 번째 기계에게 준다.

<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 릴레이 주소로 풀을 고르는 것, 같은 랜이면 릴레이 단계가 없는 것, 임대 8시간의 $$T_1$$ = 4시간·$$T_2$$ = 7시간, 풀 4개가 바닥나는 것, 만료된 주소의 재사용, 다른 네트워크 풀에서 주지 않는 것 — [94_dhcp_impl.py](/Hongs_Blog/studies/computer-communication/code/94_dhcp_impl/)(작은 시뮬레이터, 실험으로 확인). 그림의 풀 범위와 $$T_1$$ = 임대의 50% — [94_dhcp_plot.py](/Hongs_Blog/studies/computer-communication/code/94_dhcp_plot/).</div>

</div>


## 연결

- 선수: [IP 주소와 클래스](/Hongs_Blog/studies/computer-communication/ip-address/)(주소의 네트워크 부분), [ARP](/Hongs_Blog/studies/computer-communication/arp/)(방송으로 묻고 답 받기)
- 관련: [서브넷팅](/Hongs_Blog/studies/computer-communication/subnetting/)(서브넷 마스크도 DHCP가 준다), [NAT와 공유기](/Hongs_Blog/studies/computer-communication/nat/)(공유기 안의 DHCP 서버와 클라이언트), [데이터그램 포워딩](/Hongs_Blog/studies/computer-communication/datagram-forwarding/)(기본 라우터)
- 다음: [ICMP](/Hongs_Blog/studies/computer-communication/icmp/)도 IP를 돕는 프로토콜이다.

## 확인 문제

<details markdown="1"><summary markdown="span"><b>C1</b> 새로 켠 컴퓨터가 DHCP로 주소를 받을 때 오가는 메시지 네 개를 순서대로 쓰고, 클라이언트가 보내는 두 메시지의 받는 이 IP 주소를 쓰라.</summary>


**답:** DISCOVER(클라이언트 → 방송) → OFFER(서버 → 클라이언트) → REQUEST(클라이언트 → 방송) → ACK(서버 → 클라이언트). 클라이언트가 보내는 DISCOVER와 REQUEST의 받는 이는 둘 다 255.255.255.255다(보낸 이는 0.0.0.0).<br>
**흔한 오답:** REQUEST는 서버를 알게 되었으니 유니캐스트라고 쓰는 것. 처음 받을 때의 REQUEST는 방송이다. 제안한 서버가 여럿일 수 있어서, 뽑히지 않은 서버들도 결과를 들어야 하기 때문이다. 유니캐스트 REQUEST는 주소를 받은 뒤 임대를 연장할 때 쓴다.

</details>

<details markdown="1"><summary markdown="span"><b>C2</b> 클라이언트의 첫 요청은 왜 방송일 수밖에 없는가? 클라이언트가 그 순간 알고 있는 것과 모르는 것으로 설명하라.</summary>


**답:** 클라이언트는 자기 IP 주소도, 서버의 주소도, 라우터 주소도 모른다. 아는 것은 랜카드에 박힌 자기 MAC 주소 하나뿐이다. 누구에게 보내야 할지 모르니 랜의 모두가 받는 방송으로 보낼 수밖에 없다.<br>
**이유:** 이 방송 안에 자기 MAC이 들어 있으므로, 서버는 답을 그 MAC으로 콕 집어 보낼 수 있다. ARP가 모르는 MAC을 방송으로 묻는 것과 같은 생각이다.

</details>

<details markdown="1"><summary markdown="span"><b>C3</b> DHCP 서버 하나가 릴레이를 통해 LAN1(111.111.111.0/24)과 LAN2(222.222.222.0/24)를 함께 관리한다. LAN1 풀은 다 찼고 LAN2 풀은 남아 있다. LAN1에 새 컴퓨터가 켜지면 서버는 어떻게 하는가? 서버는 요청이 LAN1에서 왔다는 걸 어떻게 아는가?</summary>


**답:** 주소를 주지 못한다. LAN2 풀이 남아 있어도 LAN2 주소를 주지 않는다. 서버는 LAN1의 릴레이가 메시지에 적어 넣은 자기 주소(릴레이 주소 111.111.111.110)를 보고 요청이 LAN1에서 왔다는 걸 안다.<br>
**이유:** IP 주소는 그 컴퓨터가 붙은 네트워크와 앞부분이 같아야 한다. LAN1의 컴퓨터가 222.222.222.x를 쓰면, 그 주소로 오는 패킷은 라우터가 LAN2로 보내 버려 받지 못한다. 그래서 풀은 네트워크마다 따로다.

</details>

[^s1]: [94_dhcp_plot.py](/Hongs_Blog/studies/computer-communication/code/94_dhcp_plot/)가 그렸다. 임대 8시간은 예로 고른 값이다.
[^s2]: 근거는 RFC 2131(Dynamic Host Configuration Protocol) 3.1절, 4.1절, 4.4.5절과 Kurose & Ross, *Computer Networking* 4장의 DHCP 설명이다.
[^s3]: 릴레이가 서버 주소를 미리 설정해 둔다는 점은 Peterson & Davie, *Computer Networks: A Systems Approach* 3.2.7절의 설명을 따랐다.
[^s4]: 시뮬레이터로 확인했다.
{% endraw %}
