---
layout: "note"
title: "MAC 주소와 이더넷 프레임"
display_title: "MAC 주소와 이더넷 프레임 (Ethernet Frame)"
kind: "concept"
kind_label: "정의"
num: "65"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
aliases: ["Ethernet Frame", "Frame Format", "이더넷 프레임 형식", "MAC Address", "MAC 주소", "하드웨어 주소", "Preamble", "프리앰블", "EtherType", "Unicast", "Broadcast", "Multicast", "무차별 모드", "Promiscuous Mode", "OUI"]
description: "이더넷 프레임은 받는 사람과 보내는 사람의 이름표를 붙인 봉투다. 여러 컴퓨터가 선 하나를 같이 쓰니, 선에 실린 봉투는 모든 컴퓨터의 랜카드에 일단 다 닿는다. 랜카드는 받는 사람 칸을 보고 자기 것, 모두에게 온 것, 자기가 가입한 그룹에게 온 것만 컴퓨터로 올리고 나머지는 버…"
prev_url: "/studies/computer-communication/ethernet-physical/"
prev_title: "이더넷 물리 구성"
next_url: "/studies/computer-communication/csma-cd/"
next_title: "CSMA/CD"
math: true
mermaid: true
code_count: 2
code_files: [{"t": "65_ethernet-frame_impl.py", "u": "/studies/computer-communication/code/65_ethernet-frame_impl/", "r": "구현"}, {"t": "65_ethernet-frame_plot.py", "u": "/studies/computer-communication/code/65_ethernet-frame_plot/", "r": "그림 생성"}]
permalink: "/studies/computer-communication/ethernet-frame/"
---
{% raw %}
<div class="callout callout-summary" markdown="1">
<div class="callout-title callout-title--default" markdown="span">요약</div>

이더넷 프레임은 받는 사람과 보내는 사람의 이름표를 붙인 봉투다. 여러 컴퓨터가 선 하나를 같이 쓰니, 선에 실린 봉투는 모든 컴퓨터의 랜카드에 일단 다 닿는다. 랜카드는 받는 사람 칸을 보고 자기 것, 모두에게 온 것, 자기가 가입한 그룹에게 온 것만 컴퓨터로 올리고 나머지는 버린다. 한 대에게 보내든 모두에게 보내든 보내는 방법은 똑같고, 받는 사람 칸의 주소만 다르다.

</div>


## 예시로 보기

두 기기만 잇는 선에서는 받을 기기가 늘 정해져 있다. 그래서 점대점 링크의 프레임(예: HDLC, [비트 채우기](/Hongs_Blog/studies/computer-communication/bit-stuffing/))에는 주소 칸이 없다. 이더넷 버스에서는 A, B, C, D가 번갈아 선을 쓴다. 어떤 때는 A가 C에게, 어떤 때는 B가 D에게 보낸다. 선 위를 지나가는 프레임에 누가 보냈고 누가 받을지 적혀 있지 않으면, 받는 쪽은 그 프레임이 자기 것인지 알 수 없다.

### 프레임의 칸

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/65_ethernet-frame_fig1.svg" alt="그림" width="600" height="211" loading="lazy">

그림은 프레임을 선에 나가는 순서대로 왼쪽에서 오른쪽으로 그린 것이다. 위의 숫자가 칸마다의 비트 수다. 칸 폭은 실제 비율이 아니다[^s1].

- **프리앰블(64비트).** 1과 0이 번갈아 나오는 준비 신호다. 받는 쪽은 이 신호를 들으며 보내는 쪽 박자에 자기 시계를 맞춘다. 방송 전에 "아, 아, 마이크 시험 중"이라고 하는 것과 같다([NRZ와 클럭 복구](/Hongs_Blog/studies/computer-communication/nrz-clock-recovery/))[^s2].
- **목적지 주소(48비트)와 출발지 주소(48비트).** 받을 랜카드와 보낸 랜카드의 주소다.
- **종류(16비트).** 몸통에 든 데이터를 위층의 어느 프로토콜에 넘길지 적는 칸이다(Type). 같은 칸에 몸통의 길이를 적는 형식도 있다(아래 '정의').
- **몸통(46~1500바이트).** 실어 나를 데이터다. 1500바이트를 넘으면 나눠 보낸다. 46바이트보다 짧으면 뒤를 의미 없는 값으로 채운다(패딩).
- **CRC(32비트).** 오류 검출용 덧붙임 값이다([CRC](/Hongs_Blog/studies/computer-communication/crc/)).

HDLC처럼 앞에 시작 표시(프리앰블)와 끝에 CRC가 있다. 다른 점은 주소 두 칸이 있다는 것, 그리고 끝을 알리는 깃발이 없다는 것이다.

### MAC 주소

랜카드(어댑터)마다 세상에 하나뿐인 48비트 주소가 공장에서 심어져 나온다. 이 주소를 MAC 주소라 부른다. 6바이트를 바이트마다 16진수 두 자리로 적고 콜론으로 이어 쓴다. 예: `8:0:2b:e4:b1:2`는 앞의 0을 채우면 `08:00:2b:e4:b1:02`다.

48비트면 주소가 $$2^{48} \approx 281$$조 개다. 지구의 80억 명에게 나눠 줘도 한 사람에 3만 5천 개쯤이다. 1970년대에 한 건물용 네트워크에 이만큼 큰 주소를 잡은 덕에 나눠 주기가 쉬웠다. 앞 24비트는 랜카드 회사마다 하나씩 나눠 주고, 뒤 24비트($$2^{24} \approx 1{,}678$$만 개)는 그 회사가 제품에 일련번호처럼 붙인다. 회사가 다르면 앞이 다르고, 같은 회사면 뒤가 달라서 겹치지 않는다. 그래서 이 주소는 지금 휴대폰과 노트북을 가려내는 기기 번호로도 쓰인다[^s3].

주소 몇 개는 특별한 뜻으로 떼어 두었다.

- **브로드캐스트 주소:** 48비트가 모두 1, 곧 `ff:ff:ff:ff:ff:ff`다. 같은 네트워크의 모든 랜카드가 받는다.
- **멀티캐스트 주소:** 첫 비트가 1인 주소다. 특정 그룹에 가입한 랜카드들이 받는다. 나머지 47비트가 어느 그룹인지 가린다.

여기서 "첫 비트"는 선에 맨 먼저 나가는 비트다. 이더넷은 바이트마다 가장 낮은 자리 비트부터 선에 싣는다. 그래서 첫 비트는 16진수로 적은 첫 바이트의 가장 낮은 자리, 곧 첫 바이트가 홀수인지다[^s4].

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/65_ethernet-frame_fig2.svg" alt="그림" width="570" height="197" loading="lazy">

그림 위 줄은 `08`을 적는 순서(높은 자리부터)대로 쓴 8비트이고, 아래 줄은 선에 나가는 순서다. 위 줄 오른쪽 끝의 초록 칸이 화살표를 따라 아래 줄 맨 앞으로 간다. 이 비트가 0이라 `08:00:2b:…`는 멀티캐스트가 아니다[^s1].

### 받는 규칙

버스에서는 한 컴퓨터가 보낸 신호가 선의 양쪽 끝까지 모두 퍼진다. 그래서 랜카드는 자기와 상관없는 프레임까지 일단 모두 받는다. 받은 뒤 목적지 주소를 보고 다음 경우에만 컴퓨터(호스트)로 올린다.

```mermaid
flowchart TD
  A["프레임 도착"] --> P{"무차별 모드인가?"}
  P -->|"예"| UP["호스트로 올림"]
  P -->|"아니오"| U{"목적지 = 내 주소?"}
  U -->|"예"| UP
  U -->|"아니오"| B{"목적지 = ff:ff:ff:ff:ff:ff?"}
  B -->|"예"| UP
  B -->|"아니오"| M{"첫 비트가 1이고 내가 가입한 그룹?"}
  M -->|"예"| UP
  M -->|"아니오"| X["버림"]
```

무차별 모드(promiscuous mode)는 이름 그대로 가리지 않고 모든 프레임을 올리는 설정이다. 네트워크가 왜 느린지 진단하거나 오가는 패킷을 잡아 분석할 때 켠다. 남의 프레임을 엿보는 데 쓰일 수도 있다.

## 정의

**이더넷 프레임**은 프리앰블 뒤에 목적지 주소(6바이트), 출발지 주소(6바이트), 종류(2바이트), 몸통(46~1500바이트), CRC(4바이트)를 차례로 붙인 비트열이다. 프레임의 길이는 프리앰블을 빼고 목적지 주소부터 CRC까지로 센다. 앞의 세 칸(14바이트)을 헤더라 부른다[^s5].

기호로 쓰면 몸통 길이를 $$b$$바이트($$46 \le b \le 1500$$)라 할 때 프레임 길이 $$F$$는

$$F = 14 + b + 4, \qquad 64 \le F \le 1518$$


이다. 헤더 14바이트, 몸통, CRC 4바이트를 더한다. 몸통이 10바이트뿐이면 36바이트를 채워 46바이트로 만들므로 $$F = 14 + 46 + 4 = 64$$바이트, 곧 512비트다. 최소 64바이트는 충돌을 확실히 알아채기 위해 정한 값이다([CSMA/CD](/Hongs_Blog/studies/computer-communication/csma-cd/))[^s5].


**종류 칸의 두 가지 쓰임.** 처음 이더넷 형식(DIX, Ethernet II)은 이 칸에 몸통의 프로토콜 종류를 적는다. 예: IPv4는 `0x0800`, ARP는 `0x0806`이다. IEEE 802.3 원래 형식은 같은 칸에 몸통의 길이를 적는다. 몸통은 1500바이트를 넘지 않고 종류 번호는 모두 `0x0600`(1536) 이상이라, 값을 보면 어느 쪽인지 가린다. 1500 이하면 길이, 1536 이상이면 종류다[^s6].


<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 주소 분류(유니캐스트·브로드캐스트·멀티캐스트, 첫 비트 = 첫 바이트의 가장 낮은 비트), 받는 규칙 5가지 경우와 무차별 모드, 10바이트 데이터 → 64바이트 프레임, 최대 1518바이트, CRC로 1비트 오류 검출, 종류·길이 구분 값 — [65_ethernet-frame_impl.py](/Hongs_Blog/studies/computer-communication/code/65_ethernet-frame_impl/), [65_ethernet-frame_plot.py](/Hongs_Blog/studies/computer-communication/code/65_ethernet-frame_plot/)</div>

</div>


## 활용

- **주소 보기.** macOS·리눅스에서 `ifconfig`나 `ip link`를 치면 `ether 08:00:2b:…`처럼 내 랜카드의 MAC 주소가 나온다[^s7].
- **패킷 캡처.** Wireshark 같은 프로그램은 랜카드를 무차별 모드로 바꿔 선 위의 모든 프레임을 잡는다. 스위치를 쓰는 네트워크에서는 스위치가 남의 프레임을 내 선으로 보내지 않아, 무차별 모드를 켜도 주로 내 프레임과 브로드캐스트만 보인다[^s7].
- **IP 주소와 함께.** 인터넷 데이터는 IP 주소로 목적지를 적지만, 같은 LAN 안의 다음 기기까지는 이 MAC 주소로 간다. IP 주소로 MAC 주소를 알아내는 방법이 [ARP](/Hongs_Blog/studies/computer-communication/arp/)이고, ARP의 질문은 브로드캐스트로 나간다[^s7].
- **흔한 실수.** 멀티캐스트의 "첫 비트"를 16진수 첫 자리의 가장 높은 비트로 읽는 것(`80:…`을 멀티캐스트로 판정). 프레임 길이에 프리앰블을 넣는 것. 1500을 프레임 전체 길이로 쓰는 것.

## 연결

- 선수: [이더넷 물리 구성](/Hongs_Blog/studies/computer-communication/ethernet-physical/)(버스에서 신호가 모두에게 퍼짐), [주소 지정](/Hongs_Blog/studies/computer-communication/addressing/)(유니캐스트·브로드캐스트·멀티캐스트), [CRC](/Hongs_Blog/studies/computer-communication/crc/)
- 관련: [비트 채우기](/Hongs_Blog/studies/computer-communication/bit-stuffing/)(주소 없는 점대점 프레임 HDLC와 비교), [CSMA/CD](/Hongs_Blog/studies/computer-communication/csma-cd/)(최소 프레임 길이가 나온 까닭), [네트워크 어댑터](/Hongs_Blog/studies/computer-communication/network-adapter/)(받는 규칙을 실제로 하는 장치)

## 자주 하는 오해

<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"멀티캐스트 주소는 16진수로 적었을 때 맨 앞 비트가 1인 주소다"</div>

틀렸다. "첫 비트가 1"이라는 말을 적힌 순서의 첫 비트로 읽으면 그럴듯하다. 실제로 첫 비트는 선에 맨 먼저 나가는 비트이고, 이더넷은 바이트마다 가장 낮은 자리 비트부터 보낸다. 그래서 첫 바이트가 홀수인지를 봐야 한다. `01:00:5e:00:00:fb`는 첫 바이트 01이 홀수라 멀티캐스트이고, `80:00:00:00:00:01`은 80(1000 0000)이 짝수라 유니캐스트다. 브로드캐스트 `ff:…`도 첫 바이트가 홀수라, 모두가 가입한 특별한 멀티캐스트로 볼 수 있다[^s4].

</div>


## 확인 문제

<details markdown="1"><summary markdown="span"><b>C1</b> 이더넷 프레임의 칸을 선에 나가는 순서대로 쓰고, 칸마다 비트 수를 적으라.</summary>


**답:** 프리앰블 64, 목적지 주소 48, 출발지 주소 48, 종류 16, 몸통 가변(46~1500바이트), CRC 32.<br>
**흔한 오답:** 출발지 주소를 먼저 쓰는 것. 목적지가 먼저 와야 받는 랜카드가 앞부분만 보고 자기 것인지 빨리 판단한다.

</details>

<details markdown="1"><summary markdown="span"><b>C2</b> 내 랜카드 주소는 <code>08:00:2b:e4:b1:02</code>이고 그룹 <code>01:00:5e:00:00:fb</code>에만 가입했다. 목적지가 (가) <code>08:00:2b:e4:b1:02</code> (나) <code>08:00:2b:e4:b1:03</code> (다) <code>ff:ff:ff:ff:ff:ff</code> (라) <code>01:00:5e:00:00:fb</code> (마) <code>01:00:5e:00:00:01</code>인 프레임 중 호스트로 올리는 것은? 무차별 모드에서는?</summary>


**답:** (가), (다), (라)를 올리고 (나), (마)는 버린다. 무차별 모드에서는 다섯 개 모두 올린다.<br>
**이유:** (가)는 내 주소, (다)는 브로드캐스트, (라)는 가입한 그룹이다. (나)는 남의 유니캐스트, (마)는 첫 비트가 1인 멀티캐스트지만 가입하지 않은 그룹이다. 다섯 프레임 모두 랜카드까지는 도착한다는 점이 핵심이다.

</details>

<details markdown="1"><summary markdown="span"><b>C3</b> <code>33:33:00:00:00:01</code>, <code>02:00:00:00:00:01</code>, <code>fe:ff:ff:ff:ff:ff</code>는 각각 유니캐스트인가, 멀티캐스트인가?</summary>


**답:** 차례로 멀티캐스트, 유니캐스트, 유니캐스트.<br>
**이유:** 첫 바이트의 가장 낮은 자리 비트를 본다. 0x33 = 0011 0011은 홀수, 0x02는 짝수, 0xfe = 1111 1110은 짝수다. `fe:ff:…`는 1이 47개나 되지만 선에 맨 먼저 나가는 비트가 0이라 그룹 주소가 아니다.

</details>

<details markdown="1"><summary markdown="span"><b>C4</b> 점대점 링크의 HDLC 프레임에는 주소 칸이 없는데 이더넷 프레임에는 주소 칸이 두 개 있다. 왜 필요한가?</summary>


**답:** 이더넷은 여러 기기가 선 하나를 나눠 쓴다. 한 기기가 보낸 프레임이 모든 랜카드에 닿으므로, 랜카드가 자기 것인지 가리려면 목적지 주소가 필요하다. 받은 쪽이 누구에게 답할지 알려면 출발지 주소가 필요하다.<br>
**흔한 오답:** "오류 검출 때문"이라고 답하는 것. 오류 검출은 CRC가 한다. 점대점 링크에는 상대가 하나뿐이라 주소가 필요 없다.

</details>

[^s1]: [65_ethernet-frame_plot.py](/Hongs_Blog/studies/computer-communication/code/65_ethernet-frame_plot/)가 그렸다.
[^s2]: 프리앰블이 1과 0을 번갈아 보내 받는 쪽 시계를 맞춘다는 설명은 Peterson & Davie, *Computer Networks: A Systems Approach*, 2.6절에 따른다. IEEE 802.3에서는 64비트 중 마지막 8비트가 `10101011`(프레임 시작 표시)이다.
[^s3]: $$2^{48}$$과 $$2^{24}$$의 값, 한 사람당 개수는 계산으로 보탰다. 앞 24비트를 회사 식별 번호(OUI)라 부르며 IEEE가 나눠 준다.
[^s4]: 이더넷이 바이트마다 낮은 자리 비트부터 보내는 것은 IEEE 802.3의 규칙이다. [65_ethernet-frame_impl.py](/Hongs_Blog/studies/computer-communication/code/65_ethernet-frame_impl/)로 분류를 확인했다.
[^s5]: Peterson & Davie 2.6절의 프레임 크기와 같다.
[^s6]: RFC 894(1984), Peterson & Davie 2.6절, IEEE 802.3에 따른다.
[^s7]: ARP는 4장에서 다룬다.
{% endraw %}
