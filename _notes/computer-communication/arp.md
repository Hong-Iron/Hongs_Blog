---
layout: "note"
title: "ARP"
display_title: "ARP (Address Resolution Protocol)"
kind: "concept"
kind_label: "모델"
num: "93"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
aliases: ["Address Resolution Protocol", "주소 결정 프로토콜", "주소 번역", "Address Translation", "ARP 표", "ARP 테이블", "ARP Table", "ARP 캐시", "ARP Cache", "소프트 상태", "Soft State"]
description: "IP는 다음에 넘길 곳을 IP 주소로 정하지만, 실제로 프레임을 실어 나르는 이더넷은 랜카드에 박힌 하드웨어 주소(MAC 주소)만 알아듣는다. ARP는 같은 랜 전체에 \"이 IP 주소를 가진 분, MAC 주소를 알려 주세요\"라고 외치고(방송), 그 주소의 주인만 답하게 해서 둘의 …"
prev_url: "/studies/computer-communication/address-change-in-forwarding/"
prev_title: "전달 과정에서 바뀌는 주소"
next_url: "/studies/computer-communication/dhcp/"
next_title: "DHCP"
math: true
mermaid: true
code_count: 2
code_files: [{"t": "93_arp_impl.py", "u": "/studies/computer-communication/code/93_arp_impl/", "r": "구현"}, {"t": "93_arp_plot.py", "u": "/studies/computer-communication/code/93_arp_plot/", "r": "그림 생성"}]
permalink: "/studies/computer-communication/arp/"
---
{% raw %}
<div class="callout callout-summary" markdown="1">
<div class="callout-title callout-title--default" markdown="span">요약</div>

IP는 다음에 넘길 곳을 IP 주소로 정하지만, 실제로 프레임을 실어 나르는 이더넷은 랜카드에 박힌 하드웨어 주소(MAC 주소)만 알아듣는다. ARP는 같은 랜 전체에 "이 IP 주소를 가진 분, MAC 주소를 알려 주세요"라고 외치고(방송), 그 주소의 주인만 답하게 해서 둘의 짝을 표에 적어 둔다. 설정할 것이 없고 단순하지만, 같은 랜 안에서만 통하고 누가 답하든 그대로 믿는다. 표에 적은 짝은 한동안 쓰지 않으면 저절로 지워져서, 상대의 MAC 주소가 바뀌어도 언젠가는 바로잡힌다.

</div>


## 예시로 보기

IP는 데이터를 직접 실어 나르지 않는다. 다음 IP 노드까지는 실제 네트워크(이더넷, 와이파이 같은 링크)에게 "이것 좀 저기로 보내 줘"라고 맡긴다. 그런데 이더넷 프레임의 받는 이 칸에는 48비트 MAC 주소가 들어간다. IP 주소를 그대로 넘기면 이더넷은 누구에게 보낼지 모른다. 그래서 맡기기 전에 IP 주소를 그 링크의 주소(물리적 주소)로 바꿔야 한다. 이 일을 주소 번역(address translation)이라고 부른다.

랜 두 개를 라우터 R이 잇는 예를 보자. A(111.111.111.111)가 다른 랜의 B(222.222.222.222)에게 IP 패킷을 보낸다. A의 포워딩 표는 "B의 네트워크로 가려면 R(111.111.111.110)에게 넘겨라"라고 답한다([데이터그램 포워딩](/Hongs_Blog/studies/computer-communication/datagram-forwarding/)). 다음에 넘길 곳(다음 홉)의 IP 주소는 이렇게 알았다. 하지만 A는 R의 MAC 주소를 모른다. 이걸 모르면 프레임을 만들 수 없다.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/93_arp_fig1.svg" alt="그림" width="600" height="532" loading="lazy">

그림은 A가 R의 MAC 주소를 알아내는 과정을 시간 순서로 그린 것이다. 세로줄 셋은 같은 랜에 있는 A, R의 왼쪽 포트, 다른 호스트 C이고, 시간은 위에서 아래로 흐른다. 오른쪽 칸은 각 단계에서 A가 한 일과 A의 ARP 표다[^s1].

1. *표 보기.* A는 먼저 자기 ARP 표를 본다. 맨 위 표처럼 비어 있으니 모른다.
2. *① 요청을 방송한다.* 모를 때는 다 같이 듣는 곳에 대고 묻는다. A는 받는 이 MAC을 FF-FF-FF-FF-FF-FF(모든 비트가 1인 방송 주소)로 적은 ARP 요청 프레임을 보낸다. 안에는 "111.111.111.110의 MAC은?"이라는 질문과 함께 A 자신의 IP와 MAC이 들어 있다. 같은 랜의 R과 C가 둘 다 받는다.
3. *대상만 답한다.* C는 질문의 IP가 자기 것이 아니니 버린다. R은 자기 IP라는 걸 알아보고, 요청 안에 있던 A의 IP·MAC 짝을 자기 표에 적어 둔다.
4. *② 응답은 유니캐스트로.* R은 "111.111.111.110 = E6-E9-00-17-BB-4B"라는 응답을 A 한 명에게만 보낸다. A의 MAC은 요청 안에 이미 있었으니 방송할 까닭이 없다.
5. *표에 적는다.* A는 받은 짝을 표에 적고(가운데 표), ③ IP 패킷을 R의 MAC으로 보낸다. ④ 다음 패킷부터는 표에서 바로 찾으니 묻지 않는다.
6. *⑤ 저절로 지워진다.* 이 항목을 15분쯤 새로 고치지 않으면 표에서 사라진다. 그다음 패킷 때는 ①부터 다시 묻는다[^s2].

방송이 이렇게 쉬운 까닭은 이더넷에 있다. 이더넷에서 방송 프레임과 한 명에게 보내는 프레임은 받는 이 주소만 다르고 보내는 방법은 똑같다. 그래서 "모르면 외친다"를 값싸게 할 수 있다.

### 다른 네트워크로 갈 때는 라우터의 MAC을 묻는다

위 예에서 A는 B의 MAC이 아니라 R의 MAC을 물었다. 바꿔야 할 주소는 최종 목적지가 아니라 다음 홉이기 때문이다. 다음 홉은 목적지가 같은 네트워크에 있으면 목적지 호스트이고, 아니면 다음 라우터다.

그럼 A가 B의 IP를 직접 물으면 어떻게 될까? 방송은 라우터를 넘어가지 않는다. B는 A의 랜에 없으니 아무도 답하지 않고, A는 프레임을 보내지 못한다[^s3].

B까지 가는 전체 과정에서는 ARP가 랜마다 한 번씩 일어난다. A가 왼쪽 랜에서 R의 MAC을 묻고, R이 오른쪽 랜에서 B의 MAC을 묻는다. 그사이 IP 패킷 안의 출발지·목적지 IP 주소는 바뀌지 않고, 프레임의 MAC 주소만 랜마다 새로 적힌다([전달 과정에서 바뀌는 주소](/Hongs_Blog/studies/computer-communication/address-change-in-forwarding/)).

### 표를 두는 까닭과 저절로 지워지는 까닭

IP 주소에서 MAC 주소를 알아내는 방법은 두 가지가 있다.

- *MAC 주소를 IP 주소 안에 넣는 방법.* IP 주소의 뒷부분(호스트 부분)은 그 네트워크 안에서 겹치지만 않으면 된다. 마침 MAC 주소는 세상에 하나뿐이다. 그러니 MAC 주소를 호스트 부분에 넣으면 겹치지 않는 주소도 얻고, 번역은 뒷부분을 잘라 내기만 하면 된다. 하지만 IPv4 주소는 32비트이고 이더넷 MAC 주소는 48비트라 들어가지 않는다. 주소가 128비트인 IPv6는 MAC 주소로 주소 뒷부분을 만드는 방법을 쓸 수 있다.
- *표를 만드는 방법.* IPv4에서는 이것밖에 없다. 한 번 알아낸 짝을 표에 적어 두고 다음부터는 표에서 찾는다. 통신은 같은 상대와 여러 번 이어지는 일이 많아서(웹 페이지 하나를 받는 동안에도 패킷이 수십 개 오간다) 한 번 물어 둔 답을 여러 번 쓴다.


표에 적어 두고 계속 쓰는 정보를 상태(state)라고 한다. 상태를 한 번 적고 영원히 믿는 방식(stateful)은 위험하다. 노트북을 유선에서 무선으로 바꾸면 IP 주소는 같아도 MAC 주소가 바뀐다. 표가 옛 MAC을 계속 믿으면 그 노트북에 가는 프레임은 모두 엉뚱한 곳으로 간다.

그래서 ARP 표는 소프트 상태(soft state)로 둔다. 항목마다 만료 시간을 두어 일정 시간이 지나면 저절로 지우고, 필요하면 다시 묻는다. 다시 묻는 비용이 조금 들지만, 잘못된 정보가 영원히 남지 않는다.

### ARP 메시지의 모양

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/93_arp_fig2.svg" alt="그림" width="625" height="344" loading="lazy">

그림은 위 예의 ① 요청을 칸별로 펼친 것이다. 한 줄이 32비트(4바이트)다. 위의 회색 두 줄은 "이더넷 주소(6바이트)로 IPv4 주소(4바이트)를 묻는다"는 머리말이고, 금색 동작 칸이 1이면 요청, 2면 응답이다. 아래로 보낸 쪽의 MAC(파랑)과 IP(초록), 찾는 쪽의 MAC(주황)과 IP(보라)가 이어진다. 요청에서는 찾는 쪽 MAC을 모르니 0으로 채운다. 모두 28바이트다[^s1].

ARP 메시지는 IP 패킷에 실리지 않고 이더넷 프레임의 데이터 칸에 바로 실린다. 프레임 머리의 종류 칸(EtherType)에 0x0806을 적어 받는 쪽이 ARP라는 걸 알게 한다. 28바이트는 이더넷 최소 데이터 길이 46바이트보다 짧아서 나머지를 채워 보낸다. 그래서 ARP 프레임은 14 + 46 + 4 = 64바이트다[^s5].

### 계층에서의 자리

ARP를 쓰는 쪽은 IP다. IP는 프레임을 맡기기 전에 "이 IP의 MAC을 줘"라고 ARP에게 부탁한다. ARP는 요청과 응답을 직접 선에 내보내지 않고 이더넷에게 맡긴다. 그래서 ARP는 IP 아래, 이더넷 위에 끼어 있다.

```mermaid
graph TD
  IP[IP] -->|이 IP의 MAC은?| ARP[ARP]
  ARP -->|요청 방송, 응답 받기| ETH[이더넷]
  IP -->|MAC을 적어 프레임 전송 부탁| ETH
```

위 그림에서 IP는 이더넷을 두 번 쓴다. 한 번은 ARP를 거쳐 주소를 알아내려고, 한 번은 알아낸 주소로 실제 패킷을 보내려고다.

## 정의

ARP는 같은 랜 안에서 IP 주소를 MAC 주소로 바꿔 주는 프로토콜이다. 다음 홉의 IP 주소가 표에 있고 아직 만료되지 않았으면 그 MAC을 쓴다. 없으면 요청을 방송하고, 그 IP의 주인이 유니캐스트로 응답하면 짝을 표에 적는다. 항목은 마지막으로 새로 고친 뒤 정해진 시간이 지나면 지워진다.

<div class="callout callout-definition" markdown="1">
<div class="callout-title" markdown="span">ARP 표와 찾기 규칙</div>

기호로 쓰면 ARP 표 $$T$$는 세 값의 묶음 $$(a, m, e)$$들의 모임이다.
- $$a$$: IP 주소(32비트), $$m$$: MAC 주소(48비트), $$e$$: 만료 시각
- 시각 $$t$$에 $$a$$를 찾을 때, $$(a, m, e) \in T$$이고 $$t < e$$이면 $$m$$을 돌려준다. 아니면 요청을 방송한다.
- 짝을 새로 적거나 새로 고칠 때 $$e = t + \tau$$로 둔다. $$\tau$$(타우)는 만료 시간이다(예: 15분)[^s2].
- 찾는 주소 $$a$$는 다음 홉 $$h$$다. 목적지 $$d$$와 나가는 쪽 네트워크가 같으면 $$h = d$$, 아니면 $$h$$는 포워딩 표가 고른 라우터다.

</div>


요청을 받은 노드는 이렇게 한다[^s6].

- 찾는 IP가 자기 것이면: 요청자의 $$(a, m)$$을 자기 표에 적고, 요청자에게 응답을 보낸다. 곧 요청자에게 답장할 일이 생길 가능성이 크기 때문이다.
- 자기 것이 아닌데 요청자의 항목이 이미 표에 있으면: 그 항목의 MAC과 만료 시각만 새로 고친다.
- 자기 것도 아니고 요청자도 모르면: 아무것도 하지 않는다. 방송을 들은 모두가 요청자를 적으면 표가 쓸데없이 커진다.

### 보장하는 것과 보장하지 않는 것

ARP가 보장하는 것은 이렇다. 찾는 IP의 주인이 같은 랜에 켜져 있고 요청과 응답이 사라지지 않으면, 요청자는 그 주인의 MAC을 얻는다. 표의 어떤 항목도 마지막으로 새로 고친 지 $$\tau$$보다 오래되지 않았다[^s6].

ARP가 보장하지 않는 것은 이렇다[^s6].

- *다른 네트워크의 주소.* 방송이 라우터를 넘지 못하므로 같은 랜 밖의 MAC은 알아낼 수 없다.
- *응답이 진짜인지.* ARP에는 확인 절차가 없다. 누군가 "그 IP는 내 MAC이야"라고 거짓 응답을 보내면 그대로 표에 적는다.
- *항목이 지금도 맞는지.* 상대의 MAC이 바뀌어도 만료될 때까지는 옛 값을 쓴다.
- *요청이 반드시 닿는지.* 요청이나 응답이 사라질 수 있다. 실제 구현은 몇 번 다시 물어보고, 그래도 답이 없으면 기다리던 IP 패킷을 버린다[확인필요].

### 실패 시나리오

| 상황 | 무슨 일이 생기나 | 어떻게 처리되나 |
|---|---|---|
| 찾는 호스트가 꺼져 있다 | 응답이 오지 않는다 | 몇 번 다시 묻다가 포기하고, 기다리던 IP 패킷을 버린다 |
| 상대가 랜카드를 바꿔 MAC이 바뀌었다 | 표의 옛 MAC으로 보낸 프레임이 아무에게도 닿지 않는다 | 항목이 만료되면 다시 물어 새 MAC을 얻는다 |
| 다른 호스트가 거짓 응답을 보낸다 | 그 IP로 가는 프레임이 거짓말한 호스트로 간다(ARP 스푸핑) | ARP 안에는 막는 장치가 없다. 스위치의 검사 기능 같은 바깥 장치로 막는다 |
| 다른 네트워크 목적지의 MAC을 직접 묻는다 | 아무도 답하지 않는다 | 처음부터 다음 홉(라우터)을 물어야 한다 |

[^s6]

## 스스로 설명해 보기

1. "A는 B가 아니라 R의 MAC을 묻는다."
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   A가 만드는 프레임은 A의 랜 안에서만 다닌다. 그 프레임을 받아 줄 다음 노드는 R이다. B는 A의 랜에 없으므로 B의 MAC을 프레임에 적어도 받을 사람이 없다.
   </details>
2. "응답은 유니캐스트로 충분하다."
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   요청 안에 요청자의 MAC 주소가 들어 있다. 응답하는 쪽은 받는 이를 이미 알고 있으니 모두에게 외칠 필요가 없다.
   </details>
3. "요청을 받은 대상은 요청자를 자기 표에 적는다."
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   요청자가 MAC을 묻는 까닭은 곧 패킷을 보내려는 것이다. 받은 쪽은 답장을 보낼 가능성이 크고, 그때 요청자의 MAC이 필요하다. 미리 적어 두면 거꾸로 묻는 ARP 한 번을 아낀다.
   </details>
4. "항목에 만료 시간을 둔다."
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   MAC 주소는 랜카드를 바꾸거나 유선에서 무선으로 옮기면 바뀐다. 만료가 없으면 틀린 짝이 영원히 남아 그 호스트와 통신이 끊긴다. 만료가 있으면 늦어도 $$\tau$$ 뒤에는 다시 묻는다.
   </details>

- 이 프로토콜의 핵심 아이디어는?
  <details class="inline-fold" markdown="1"><summary markdown="span">답</summary>
  모르면 다 같이 듣는 곳에 대고 묻고, 주인만 답하게 한다. 받은 답은 기억해 두되 유통기한을 붙인다.
  </details>
- 같은 방법을 쓸 수 있는 다른 상황은?
  <details class="inline-fold" markdown="1"><summary markdown="span">답</summary>
  주소도 모르는 새 컴퓨터가 설정 정보를 얻는 [DHCP](/Hongs_Blog/studies/computer-communication/dhcp/)(방송으로 묻기), 지나가는 프레임에서 주소를 배우고 오래된 항목을 지우는 [학습 브리지](/Hongs_Blog/studies/computer-communication/learning-bridge/)(표 + 만료), 이름을 주소로 바꾼 답을 정해진 시간 동안만 기억하는 DNS 캐시.
  </details>

## 예제

**예제 1 · 같은 랜 안의 상대.** A(111.111.111.111)가 처음으로 같은 랜의 C(111.111.111.112)에게 보낸다.

1. *다음 홉 정하기:* C는 A와 같은 네트워크(111.111.111.0/24)에 있으므로 다음 홉은 C 자신이다.
2. *표 보기:* 비어 있다.
3. *요청:* A가 "111.111.111.112의 MAC은?"을 방송한다.
4. *응답:* C가 CC-49-DE-D0-AB-7D를 A에게 유니캐스트로 보내고, A의 짝을 자기 표에 적는다.
5. *전송:* A는 받는 이 MAC을 CC-49-DE-D0-AB-7D로 적은 프레임에 IP 패킷을 실어 보낸다. ARP 프레임 2개, IP 프레임 1개다.

**예제 2 · 답장은 묻지 않는다.** 그림 1의 과정이 끝난 직후 R이 B에게 패킷을 넘기고, B가 A에게 답장한다.

1. *B의 다음 홉:* A는 다른 네트워크에 있으니 다음 홉은 R의 오른쪽 포트(222.222.222.220)다.
2. *B의 표:* R이 오른쪽 랜에서 B의 MAC을 물을 때, B는 요청 안의 R 오른쪽 포트 짝을 이미 적어 두었다. 그래서 묻지 않고 바로 보낸다.
3. *R의 표:* R도 그림 1의 ①에서 A의 짝을 적어 두었다. 그래서 왼쪽 랜에서도 묻지 않고 A에게 넘긴다.
4. *결과:* 답장은 ARP 없이 IP 프레임 2개로 간다.

**경계 사례 · 표가 만료되기 직전과 직후.** A가 0분에 R의 짝을 적었고 $$\tau = 15$$분이다. 10분에 보내는 패킷은 표에서 찾는다. 15분이 지난 뒤 보내는 패킷은 항목이 지워졌으므로 다시 요청을 방송한다. 그 사이에 R이 A에게 요청을 보내면 A가 R을 새로 고치므로 만료 시각이 뒤로 밀린다.

<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 그림 1의 순서(랜마다 요청 1·응답 1·IP 1), A가 R의 IP를 묻는 것, 요청자 학습과 답장에서 ARP가 없는 것, 15분 만료 뒤 다시 묻기, 다른 네트워크의 MAC을 직접 물으면 응답이 없는 것, MAC이 바뀐 뒤 만료 전까지 옛 값을 쓰는 것, 패킷 28바이트와 프레임 64바이트, 카드 C3의 두 요청 — [93_arp_impl.py](/Hongs_Blog/studies/computer-communication/code/93_arp_impl/)(작은 시뮬레이터, 실험으로 확인). 그림의 칸 크기 합 28바이트 — [93_arp_plot.py](/Hongs_Blog/studies/computer-communication/code/93_arp_plot/).</div>

</div>


## 활용

- **직접 보기.** 명령 창에서 `arp -a`(Windows, macOS)나 `ip neigh`(Linux)를 치면 지금 내 컴퓨터의 ARP 표가 나온다. 공유기 주소(보통 기본 라우터) 줄이 거의 늘 있다. 다음 홉으로 가장 자주 쓰는 주소이기 때문이다[^s8].
- **만료 시간.** 교재는 15분 정도를 예로 든다. 실제 운영체제는 이보다 훨씬 짧게, 수십 초~몇 분 단위로 관리하고 방식도 저마다 다르다[확인필요][^s2].
- **스스로 알리기.** 새로 켜진 호스트가 자기 IP를 묻는 요청을 일부러 방송하기도 한다(gratuitous ARP). 답이 오면 누가 같은 IP를 쓰고 있다는 뜻이고, 답이 없어도 이 방송을 들은 호스트들이 표를 새 MAC으로 고친다[^s8].
- **보안.** 확인 절차가 없어서 거짓 응답으로 남의 통신을 가로채는 공격(ARP 스푸핑)이 오래된 공격 방법이다. 같은 랜 안에서만 통한다[^s8].
- **흔한 실수.** 목적지가 다른 네트워크인데 목적지의 MAC을 묻는다고 쓰는 것. 응답도 방송이라고 쓰는 것. ARP 메시지가 IP 패킷 안에 실린다고 쓰는 것. 방송을 들은 모든 호스트가 요청자를 표에 적는다고 쓰는 것.
- 연습: [패킷 전달 추적 연습](/Hongs_Blog/studies/computer-communication/forwarding-trace-practice/)

## 연결

- 선수: [데이터그램 포워딩](/Hongs_Blog/studies/computer-communication/datagram-forwarding/)(다음 홉을 정하는 일), [MAC 주소와 이더넷 프레임](/Hongs_Blog/studies/computer-communication/ethernet-frame/)(방송 주소와 프레임 모양)
- 관련: [전달 과정에서 바뀌는 주소](/Hongs_Blog/studies/computer-communication/address-change-in-forwarding/)(ARP로 얻은 MAC이 프레임에 적히는 과정), [학습 브리지](/Hongs_Blog/studies/computer-communication/learning-bridge/)(표를 배우고 오래된 항목을 지우는 같은 생각), [계층화](/Hongs_Blog/studies/computer-communication/layering/)(IP와 이더넷 사이의 자리), [주소 지정](/Hongs_Blog/studies/computer-communication/addressing/)(방송과 유니캐스트)
- 다음: [DHCP](/Hongs_Blog/studies/computer-communication/dhcp/)도 모를 때 방송으로 묻는다. [ICMP](/Hongs_Blog/studies/computer-communication/icmp/)는 IP를 돕는 또 하나의 프로토콜이다.

## 자주 하는 오해

<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"ARP로 목적지 호스트의 MAC 주소를 알아낸다"</div>

반만 맞다. 목적지가 같은 랜에 있을 때만 그렇다. 목적지가 다른 네트워크에 있으면 ARP로 묻는 것은 다음 홉인 라우터의 MAC이다. 목적지의 IP를 그대로 물으면 방송이 라우터를 넘지 못해 아무도 답하지 않는다. "ARP가 바꾸는 주소는 목적지가 아니라 다음 홉"이라고 기억하면 헷갈리지 않는다. 확인하려면 A → B 경로에서 각 랜의 프레임 받는 이 MAC을 적어 보면 된다. 왼쪽 랜에서는 R의 MAC이다.

</div>


<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"요청을 방송했으니 랜의 모든 호스트가 요청자의 짝을 배운다"</div>

틀렸다. 방송을 모두가 받는 것은 맞아서 그럴듯해 보인다. 하지만 요청자를 새로 적는 것은 찾던 IP의 주인뿐이다. 나머지는 요청자를 이미 알고 있을 때만 그 항목을 새로 고치고, 모르면 그냥 버린다. 모두가 적으면 통신할 일도 없는 상대로 표가 가득 찬다. 그림 1에서 C의 표가 비어 있는 것이 그 예다[^s6].

</div>


<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"ARP 표는 한 번 채우면 계속 쓴다"</div>

틀렸다. 같은 상대와 여러 번 통신하니 계속 쓰면 좋아 보인다. 하지만 MAC 주소는 바뀔 수 있어서, 항목마다 만료 시간을 두고 저절로 지운다(소프트 상태). 비용은 가끔 다시 묻는 것뿐이고, 얻는 것은 틀린 짝이 영원히 남지 않는다는 점이다.

</div>


## 확인 문제

<details markdown="1"><summary markdown="span"><b>C1</b> 호스트가 IP 패킷을 이더넷으로 보내기 직전에 ARP가 하는 일을 순서대로 쓰라. 요청과 응답이 각각 방송인지 유니캐스트인지도 밝히라.</summary>


**답:** (1) 다음 홉의 IP 주소를 ARP 표에서 찾는다. 있고 만료되지 않았으면 그 MAC을 쓴다. (2) 없으면 "이 IP의 MAC은?" 요청을 방송한다. (3) 그 IP의 주인만 자기 MAC을 담은 응답을 요청자에게 유니캐스트로 보낸다. (4) 요청자는 짝을 표에 적고, 항목은 일정 시간 새로 고치지 않으면 지워진다.<br>
**흔한 오답:** 응답도 방송이라고 쓰는 것. 요청 안에 요청자 MAC이 있으니 응답은 한 명에게만 가면 된다.

</details>

<details markdown="1"><summary markdown="span"><b>C2</b> ARP 요청은 왜 방송이어야 하고, 응답은 왜 유니캐스트로 충분한가?</summary>


**답:** 요청자는 상대의 IP만 알고 MAC을 모른다. 누구에게 보내야 할지 모르니 랜의 모두가 받는 방송 주소(FF-FF-FF-FF-FF-FF)로 보낼 수밖에 없다. 응답하는 쪽은 요청 안에 적힌 요청자의 MAC을 이미 알고 있으니 그 한 명에게만 보내면 된다.<br>
**이유:** 방송은 랜의 모든 호스트가 받아 처리해야 하는 비용이 있다. 꼭 필요한 요청에만 쓰고 응답에는 쓰지 않는다.

</details>

<details markdown="1"><summary markdown="span"><b>C3</b> 라우터 R이 왼쪽 랜(111.111.111.0/24)과 오른쪽 랜(222.222.222.0/24)을 잇는다. R의 포트는 111.111.111.110과 222.222.222.220이다. 모든 ARP 표가 빈 상태에서 오른쪽 랜의 D(222.222.222.221)가 왼쪽 랜의 A(111.111.111.111)에게 처음 패킷을 보낸다. ARP 요청은 몇 번 일어나고, 각각 누가 어느 IP를 묻는가?</summary>


**답:** 두 번. (1) 오른쪽 랜에서 D가 "222.222.222.220(R의 오른쪽 포트)의 MAC은?"을 방송한다. (2) 왼쪽 랜에서 R이 "111.111.111.111(A)의 MAC은?"을 방송한다.<br>
**이유:** A는 D와 다른 네트워크라 D의 다음 홉은 R이다. R에서는 A가 왼쪽 포트와 같은 네트워크이므로 다음 홉이 A 자신이다. ARP는 랜마다 그 랜의 다음 홉을 묻는다.<br>
**흔한 오답:** D가 A의 IP를 직접 묻는다고 쓰는 것. 그 방송은 R을 넘지 못해 답이 오지 않는다.

</details>

<details markdown="1"><summary markdown="span"><b>C4</b> ARP 표 항목에 만료 시간이 없다고 하자. 이 때문에 통신이 계속 끊기는 구체적인 상황을 하나 만들라.</summary>


**답:** 예: 라우터 R이 B(222.222.222.222)의 MAC 49-BD-D2-C7-56-2A를 표에 적었다. 그 뒤 B가 랜카드를 바꿔 MAC이 다른 값이 되었다(IP는 그대로). R은 만료가 없으니 B로 가는 패킷을 계속 옛 MAC으로 보낸다. 그 MAC을 가진 카드는 이제 없으니 아무도 받지 않고, R은 다시 물을 계기가 없어 통신이 영영 끊긴다.<br>
**이유:** 만료 시간이 있으면 늦어도 그 시간 뒤에는 항목이 지워지고, 다음 패킷 때 다시 물어 새 MAC을 얻는다. 이것이 소프트 상태를 쓰는 까닭이다.

</details>

<details markdown="1"><summary markdown="span"><b>C5</b> 프로토콜 계층에서 ARP의 위 계층(ARP를 쓰는 쪽)과 아래 계층(ARP가 쓰는 쪽)은 무엇이고, 왜 그런가?</summary>


**답:** 위 계층은 IP, 아래 계층은 이더넷(실제 링크)이다.<br>
**이유:** IP는 패킷을 이더넷에 맡기기 전에 다음 홉의 MAC이 필요해서 ARP에게 묻는다. 그러니 IP가 ARP의 사용자다. ARP는 요청과 응답을 직접 선에 내보내지 않고 이더넷 프레임에 실어 보낸다. 그러니 ARP는 이더넷의 사용자다.<br>
**흔한 오답:** ARP 메시지가 IP 패킷에 실린다고 보고 ARP를 IP 위에 두는 것. ARP 메시지는 이더넷 프레임에 바로 실린다(EtherType 0x0806).

</details>

[^s1]: [93_arp_plot.py](/Hongs_Blog/studies/computer-communication/code/93_arp_plot/)가 그렸다.
[^s2]: 만료 시간 15분은 Peterson & Davie, *Computer Networks: A Systems Approach* 3.2.6절이 예로 드는 값이다. 실제 운영체제의 값은 확인하지 못했다.
[^s3]: 라우터가 링크 계층 방송을 다른 랜으로 넘기지 않는다는 사실에서 나온다. 시뮬레이터의 naive 경우로 확인했다.
[^s4]: 근거는 RFC 4861(Neighbor Discovery for IPv6), RFC 4291(IPv6 Addressing Architecture) 부록 A, RFC 8981(Temporary Address Extensions)이다. Peterson & Davie 3.2.6절도 이 방법을 "IPv6가 택한 한 가지 방법"으로만 소개한다.
[^s5]: 근거는 RFC 826(An Ethernet Address Resolution Protocol)과 이더넷 최소 프레임 길이다. 검증 코드로 크기를 확인했다.
[^s6]: 세 갈래 규칙은 Peterson & Davie 3.2.6절과 RFC 826의 처리 절차를 따랐다. 다시 묻는 횟수 같은 구현 세부는 운영체제마다 달라 [확인필요]로 두었다.
[^s8]: gratuitous ARP는 RFC 5227(IPv4 Address Conflict Detection)에 정리되어 있다.
{% endraw %}
