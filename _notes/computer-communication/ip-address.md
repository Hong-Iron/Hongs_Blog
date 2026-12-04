---
layout: "note"
title: "IP 주소와 클래스"
display_title: "IP 주소와 클래스 (IP Address and Classes)"
kind: "concept"
kind_label: "정의"
num: "90"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
aliases: ["IP Address", "Global Address", "전역 주소", "계층적 주소", "Hierarchical Address", "Classful Addressing", "A 클래스", "B 클래스", "C 클래스", "Class A", "Class B", "Class C", "점 십진 표기", "Dot Notation", "Dotted Decimal", "네트워크 부분", "호스트 부분"]
description: "IP 주소는 인터넷에 붙은 기기마다 하나씩, 전 세계에서 겹치지 않게 주는 32비트 번호다. 전화번호가 \"국번 + 내선\"으로 나뉘듯, 앞부분은 어느 네트워크인지, 뒷부분은 그 네트워크 안의 어느 기기인지를 뜻한다. 그래서 같은 네트워크에 있는 기기들은 앞부분이 모두 같고, 바깥의 …"
prev_url: "/studies/computer-communication/fragmentation/"
prev_title: "단편화와 재조립"
next_url: "/studies/computer-communication/datagram-forwarding/"
next_title: "데이터그램 포워딩"
math: true
mermaid: false
code_count: 2
code_files: [{"t": "90_ip-address_plot.py", "u": "/studies/computer-communication/code/90_ip-address_plot/", "r": "그림 생성"}, {"t": "90_ip-address_verify.py", "u": "/studies/computer-communication/code/90_ip-address_verify/", "r": "검증"}]
permalink: "/studies/computer-communication/ip-address/"
---
{% raw %}
<div class="callout callout-summary" markdown="1">
<div class="callout-title callout-title--default" markdown="span">요약</div>

IP 주소는 인터넷에 붙은 기기마다 하나씩, 전 세계에서 겹치지 않게 주는 32비트 번호다. 전화번호가 "국번 + 내선"으로 나뉘듯, 앞부분은 어느 네트워크인지, 뒷부분은 그 네트워크 안의 어느 기기인지를 뜻한다. 그래서 같은 네트워크에 있는 기기들은 앞부분이 모두 같고, 바깥의 라우터는 앞부분만 보고 길을 정한다. 앞뒤를 어디서 가를지는 맨 앞 몇 비트가 정하는 A·B·C 세 등급(클래스)으로 정했는데, 등급이 셋뿐이라 주소가 많이 낭비되어 뒤에 고친 방식이 나왔다.

</div>


## 예시로 보기

네트워크는 상대를 가리킬 수 있어야 연결할 수 있다. 그런데 IP 아래의 네트워크들은 저마다 주소 체계가 다르다. 이더넷은 48비트 MAC 주소를 쓰고, 다른 네트워크는 또 다른 주소를 쓴다. IP는 그 안쪽 주소에 관여하지 않고, 인터넷 전체에서 통하는 자기만의 주소를 따로 둔다(전역 주소).

주소에 층을 두는 까닭은 전화번호로 보면 쉽다. 02-820-5301에 전화를 걸면, 중간의 전화 교환기는 앞의 국번 820만 보고 학교 쪽으로 넘긴다. 학교 안으로 들어온 뒤에야 내선 번호 5301을 본다. 주소에 구간이 있고 구간마다 보는 곳이 다르니, 교환기마다 모든 번호를 기억할 필요가 없다. 이런 주소를 계층적 주소라고 부르고, 층이 없는 주소를 평평한(flat) 주소라고 부른다.

IP 주소도 같다. 예를 들어 어느 대학의 주소가 165.194로 시작한다고 하자. 바깥의 라우터는 165.194만 보고 그 대학으로 넘긴다. 대학 안에서 뒷부분(예: 27.100)을 보고 학과와 실습실로 나눈다. 뒷부분은 대학이 알아서 나눠 준다.

### 점 십진 표기

32비트를 그대로 쓰면 읽기 어렵다. 그래서 8비트(1바이트)씩 넷으로 끊고, 바이트마다 0~255의 십진수로 적은 뒤 점으로 잇는다.

`10000000 01100000 00100001 01010001` → 128.96.33.81

바이트 하나가 숫자 하나다. $$1000\,0000_2 = 128$$, $$0110\,0000_2 = 96$$, $$0010\,0001_2 = 33$$, $$0101\,0001_2 = 81$$이다.

### 어디서 가를까: 클래스

네트워크는 크기가 제각각이다. 큰 대학이나 연구소는 기기가 아주 많고, 작은 회사는 PC 몇 대뿐이다. 큰 네트워크는 호스트 부분이 길어야 하고, 작은 네트워크는 짧아도 된다. 대신 큰 네트워크는 세상에 몇 개 없고 작은 네트워크는 아주 많다. 그래서 세 가지 크기를 정해 두었다.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/90_ip-address_fig1.svg" alt="그림" width="585" height="211" loading="lazy">

그림은 32비트 주소를 세 클래스가 가르는 자리다. 위 눈금은 비트 번호이고, 점선이 바이트 경계다. 왼쪽의 노란 칸이 클래스를 알리는 앞 비트, 파란 칸이 네트워크 번호, 초록 칸이 호스트 번호다. A는 첫 바이트, B는 둘째 바이트, C는 셋째 바이트가 끝나는 점선에서 네트워크 부분이 끝난다[^s1].

받는 쪽은 맨 앞 비트만 보고 클래스를 안다. 0이면 A, 10이면 B, 110이면 C다. 그러면 어디서 잘라야 네트워크 부분인지 바로 정해진다.

## 정의

**IP 주소**는 인터넷의 각 기기(정확히는 기기의 네트워크 연결 하나)에 주는 32비트 번호다. 두 성질을 지킨다.

1. 전 세계에서 하나뿐이다(전역적으로 유일).
2. 네트워크 부분과 호스트 부분으로 나뉜다(계층적). 같은 네트워크에 있는 노드들은 네트워크 부분이 같아야 한다.

2번 때문에 거꾸로도 쓸 수 있다. 목적지 주소의 네트워크 부분이 내 네트워크 부분과 같으면, 목적지는 나와 같은 네트워크에 있다. 주소만 보고 위치를 알 수 있는 것이다. IP는 이것으로 패킷을 직접 보낼지 라우터에 맡길지 정한다([데이터그램 포워딩](/Hongs_Blog/studies/computer-communication/datagram-forwarding/)).

| 클래스 | 앞 비트 | 네트워크 번호 | 호스트 번호 | 첫 바이트 | 네트워크 수 | 네트워크마다 주소 수 | 예 |
|---|---|---|---|---|---|---|---|
| A | 0 | 7비트 | 24비트 | 0~127 | $$2^7 = 128$$ | $$2^{24} \approx 1{,}678$$만 | 10.3.2.4 |
| B | 10 | 14비트 | 16비트 | 128~191 | $$2^{14} = 16{,}384$$ | $$2^{16} = 65{,}536$$ | 128.96.33.81 |
| C | 110 | 21비트 | 8비트 | 192~223 | $$2^{21} \approx 210$$만 | $$2^8 = 256$$ | 192.12.69.77 |

첫 바이트 범위는 앞 비트에서 나온다. A는 첫 비트가 0이라 첫 바이트가 $$0000\,0000_2 = 0$$부터 $$0111\,1111_2 = 127$$까지다. B는 $$1000\,0000_2 = 128$$부터 $$1011\,1111_2 = 191$$까지, C는 $$1100\,0000_2 = 192$$부터 $$1101\,1111_2 = 223$$까지다. 그래서 첫 숫자만 봐도 대강의 클래스를 알 수 있다[^s2].

네트워크 부분은 앞 비트를 포함해 A가 8비트, B가 16비트, C가 24비트다. 예를 들어 128.96.33.81은 B라 앞 두 바이트 128.96이 네트워크 부분이고, 33.81이 그 안의 호스트 번호다.

111로 시작하는 나머지 주소는 1:1 통신용이 아니다. 여러 기기의 묶음에 한꺼번에 보내는 멀티캐스트용으로 떼어 두었다[^s3].

## 연결

- 선수: [주소 지정](/Hongs_Blog/studies/computer-communication/addressing/)(주소의 역할), [인터넷과 IP 서비스 모델](/Hongs_Blog/studies/computer-communication/internet-service-model/)(전역 주소 체계)
- 쓰는 곳: [데이터그램 포워딩](/Hongs_Blog/studies/computer-communication/datagram-forwarding/)은 네트워크 부분으로 다음 홉을 찾는다. [IP 패킷 헤더](/Hongs_Blog/studies/computer-communication/ip-header/)의 출발지·목적지 칸이 이 32비트다.
- 비교: [MAC 주소](/Hongs_Blog/studies/computer-communication/ethernet-frame/)는 48비트이고 카드를 만들 때 정해지는 평평한 주소다. 어디에 있는지는 알려 주지 않는다. IP 주소는 어느 네트워크에 붙었는지를 알려 준다.
- 다음: 클래스 셋으로는 주소가 남거나 모자란다. 예를 들어 기기가 300대인 곳은 C(256개)로는 모자라 B(65,536개)를 받아야 하고, 나머지는 놀게 된다. 이 문제를 [서브넷팅](/Hongs_Blog/studies/computer-communication/subnetting/)과 [CIDR](/Hongs_Blog/studies/computer-communication/cidr/)이 고친다[^s4].
- 한계: 주소가 위치를 알려 주므로, 노트북을 들고 다른 네트워크로 옮기면 옛 주소로 오는 패킷은 옛 네트워크로 간다. 이동을 지원하려면 다른 기법이 필요하다.

<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 세 예 주소의 클래스와 네트워크 부분, 첫 바이트 범위(A 0~127, B 128~191, C 192~223), 클래스마다 네트워크 수와 주소 수, 같은 네트워크 판단, 앞 비트가 겹치지 않아 모든 32비트 값이 정확히 한 등급에 듦, 카드 C1·C2의 답 — [90_ip-address_verify.py](/Hongs_Blog/studies/computer-communication/code/90_ip-address_verify/). 그림은 [90_ip-address_plot.py](/Hongs_Blog/studies/computer-communication/code/90_ip-address_plot/)가 그렸다.</div>

</div>


## 확인 문제

<details markdown="1"><summary markdown="span"><b>C1</b> 32비트 주소 <code>11000000 00001100 01000101 01001101</code>을 점 십진 표기로 바꾸고, 클래스와 네트워크 부분을 쓰라.</summary>


**답:** 192.12.69.77. 앞 비트가 110이라 C 클래스이고, 네트워크 부분은 앞 세 바이트 192.12.69, 호스트 번호는 77이다.<br>
**흔한 오답:** 바이트를 거꾸로 읽거나, 첫 바이트 192를 보고 B로 고르는 것(B는 191까지).

</details>

<details markdown="1"><summary markdown="span"><b>C2</b> (가) 200.23.16.5와 200.23.17.5 (나) 150.10.1.1과 150.10.250.9. 각 쌍은 같은 네트워크인가?</summary>


**답:** (가) 다르다. 200은 C 클래스라 네트워크 부분이 앞 세 바이트인데 200.23.16과 200.23.17로 다르다. (나) 같다. 150은 B 클래스라 네트워크 부분이 앞 두 바이트 150.10으로 같다.<br>
**흔한 오답:** 뒤 숫자 차이가 크면 다른 네트워크라고 보는 것. 차이가 아니라 클래스가 정한 네트워크 부분이 같은지를 봐야 한다.

</details>

<details markdown="1"><summary markdown="span"><b>C3</b> IP 주소를 네트워크 부분과 호스트 부분으로 나누면 라우터에 무엇이 좋은가?</summary>


**답:** 바깥의 라우터는 네트워크 부분만 보고 그 네트워크 쪽으로 넘기면 된다. 그래서 기기 하나하나가 아니라 네트워크마다 한 줄씩만 기억하면 되고, 그 네트워크 안의 호스트 번호는 네트워크 주인이 알아서 나눠 준다. 주소를 나눠 주기도, 패킷을 넘기기도 쉬워진다.<br>
**이유:** 전화 교환기가 국번만 보고 넘기는 것과 같다. 층이 없으면 라우터마다 전 세계 기기의 수만큼 표가 커진다.

</details>

[^s1]: [90_ip-address_plot.py](/Hongs_Blog/studies/computer-communication/code/90_ip-address_plot/)가 그렸다.
[^s2]: 앞 비트에서 계산했고 검증 코드로 확인했다. 네트워크마다 주소 수 가운데 호스트 번호가 모두 0인 것(네트워크 자신)과 모두 1인 것(브로드캐스트)은 기기에 주지 않으므로, 실제로 쓸 수 있는 수는 2를 뺀 값이다(C는 254).
[^s3]: 정확히는 1110으로 시작하는 주소(첫 바이트 224~239)가 멀티캐스트용 D 클래스이고, 1111로 시작하는 주소(240~255)는 E 클래스로 따로 남겨 두었다(RFC 1112, RFC 5771).
[^s4]: 클래스 방식의 낭비를 보이려고 넣었다.
{% endraw %}
