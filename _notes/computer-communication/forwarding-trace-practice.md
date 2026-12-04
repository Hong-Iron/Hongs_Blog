---
layout: "note"
title: "패킷 전달 추적 연습"
display_title: "패킷 전달 추적 연습"
kind: "practice"
kind_label: "연습"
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
description: "사용 개념: 데이터그램 포워딩, 전달 과정에서 바뀌는 주소, IP 주소와 클래스, 단편화와 재조립"
prev_url: "/studies/computer-communication/fragmentation-ladder/"
prev_title: "단편화 예제 사다리"
next_url: "/studies/computer-communication/subnet-cidr-ladder/"
next_title: "서브넷·CIDR 포워딩 예제 사다리"
math: true
mermaid: false
code_count: 2
code_files: [{"t": "92_forwarding-trace-practice_p4.py", "u": "/studies/computer-communication/code/92_forwarding-trace-practice_p4/", "r": "문제 4 풀이"}, {"t": "92_forwarding-trace-practice_plot.py", "u": "/studies/computer-communication/code/92_forwarding-trace-practice_plot/", "r": "그림 생성"}]
permalink: "/studies/computer-communication/forwarding-trace-practice/"
---
{% raw %}
사용 개념: [데이터그램 포워딩](/Hongs_Blog/studies/computer-communication/datagram-forwarding/), [전달 과정에서 바뀌는 주소](/Hongs_Blog/studies/computer-communication/address-change-in-forwarding/), [IP 주소와 클래스](/Hongs_Blog/studies/computer-communication/ip-address/), [단편화와 재조립](/Hongs_Blog/studies/computer-communication/fragmentation/)

"이 데이터그램이 어떻게 전달되는지 구체적으로 보여라"라는 문제는 사례를 외워서는 풀 수 없다. 기기 하나가 데이터그램을 받을 때마다 같은 네 걸음을 되풀이해 표를 채운다[^s1].

1. **네트워크 부분 꺼내기.** 목적지 IP 주소의 첫 바이트로 클래스를 정하고, 네트워크 부분을 잘라 낸다.
2. **다음 홉 고르기.** 내 포워딩 표에서 그 네트워크를 찾는다. "인터페이스"면 다음 홉은 목적지 자신, 라우터 주소면 그 라우터다. 표에 없으면 "그 밖" 줄을 쓴다.
3. **프레임 씌우기.** 출발지 MAC은 내가 내보내는 쪽 랜카드의 MAC, 목적지 MAC은 다음 홉의 MAC이다. IP 출발지·목적지는 손대지 않는다.
4. **TTL 적기.** 출발지는 처음 값 그대로 보낸다. 라우터는 받은 값에서 1 줄여 보내고, 0이 되면 버린다.

모든 문제는 아래 인터넷에서 푼다. 네트워크 셋은 모두 이더넷이다. 주소는 연습용으로 지어낸 값이다[^s1].

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/92_forwarding-trace-practice_fig1.svg" alt="그림" width="600" height="307" loading="lazy">

그림 위쪽은 호스트 S, P, T, D와 그 IP 주소(윗줄), MAC 주소(아랫줄)다. 가로선 셋이 네트워크 1, 2, 3이고, 맨 아래에 네트워크 주소와 클래스를 적었다. 라우터 R1, R2 아래의 주소는 인터페이스마다 따로 있다. 왼쪽 네트워크 쪽이 윗줄, 오른쪽 네트워크 쪽이 아랫줄이다[^s2].

포워딩 표는 다음과 같다. "그 밖"은 기본 라우터다.

| 기기 | 목적지 네트워크 → 다음 홉 |
|---|---|
| S, P | 128.10 → 인터페이스 / 그 밖 → R1 (128.10.0.1) |
| R1 | 128.10 → 인터페이스 1 / 192.12.69 → 인터페이스 2 / 10 → R2 (192.12.69.2) |
| R2 | 192.12.69 → 인터페이스 1 / 10 → 인터페이스 2 / 128.10 → R1 (192.12.69.1) |
| D | 10 → 인터페이스 / 그 밖 → R2 (10.0.0.1) |

## 문제 1 (p1) · S에서 D로

S가 D(10.3.2.4)에게 데이터그램을 보낸다. 처음 TTL은 64다. 선 위를 지나는 프레임마다 아래 표를 채워라.

| 구간 | 보내는 기기 → 받는 기기 | 출발지 MAC | 목적지 MAC | 출발지 IP | 목적지 IP | TTL |
|---|---|---|---|---|---|---|
| 네트워크 1 | | | | | | |
| 네트워크 2 | | | | | | |
| 네트워크 3 | | | | | | |

풀이 전략: 기기마다 네 걸음을 한 번씩 돈다. 첫 줄은 S의 표, 둘째 줄은 R1의 표, 셋째 줄은 R2의 표로 채운다.

<details class="answer-fold" markdown="1"><summary markdown="span">답</summary>

*네트워크 부분:* 10.3.2.4의 첫 바이트 10은 0~127이라 A 클래스다. 네트워크 부분은 10이다.<br>
*S:* 표에 10이 없으니 그 밖 → R1. 프레임 S(AA-00-00-00-00-01) → R1 왼쪽(AA-00-00-00-11-01), TTL 64.<br>
*R1:* 10 → R2. TTL을 63으로 줄인다. 프레임 R1 오른쪽(AA-00-00-00-11-02) → R2 왼쪽(AA-00-00-00-22-01).<br>
*R2:* 10 → 인터페이스 2이니 D에게 바로. TTL 62. 프레임 R2 오른쪽(AA-00-00-00-22-02) → D(AA-00-00-00-00-02).<br>
세 줄 모두 IP는 128.10.0.5 → 10.3.2.4 그대로다.<br>
흔한 실수는 둘째 줄의 출발지 MAC에 R1의 왼쪽 MAC(…11-01)을 쓰는 것이다. R1은 네트워크 2 쪽 랜카드로 내보낸다.

</details>


## 문제 2 (p2) · D의 답장

D가 S에게 답장을 보낸다(처음 TTL 64). 문제 1과 같은 표를 채워라.

<details class="answer-fold" markdown="1"><summary markdown="span">답</summary>

*네트워크 부분:* 128.10.0.5는 첫 바이트 128이라 B 클래스, 네트워크 부분 128.10.<br>
네트워크 3: D(…00-02) → R2 오른쪽(…22-02), TTL 64.<br>
네트워크 2: R2 왼쪽(…22-01) → R1 오른쪽(…11-02), TTL 63. R2의 표 128.10 → R1을 썼다.<br>
네트워크 1: R1 왼쪽(…11-01) → S(…00-01), TTL 62.<br>
IP는 세 줄 모두 10.3.2.4 → 128.10.0.5다. 문제 1과 비교하면 같은 링크 위에서 MAC 두 칸이 자리를 바꿨을 뿐이다.

</details>


## 문제 3 (p3) · 라우터를 몇 번 거치나

(가) S가 P(128.10.200.9)에게 보낸다. 셋째 바이트가 0과 200으로 다르다. 프레임은 몇 개 나가고, 그 목적지 MAC은 무엇인가?
(나) S가 T(192.12.69.77)에게 보낸다(처음 TTL 64). 프레임마다 출발지 MAC, 목적지 MAC, TTL을 적어라.

<details class="answer-fold" markdown="1"><summary markdown="span">답</summary>

(가) 프레임 하나다. 128.10.200.9는 B 클래스라 네트워크 부분이 앞 두 바이트 128.10이고, S와 같다. 셋째 바이트는 호스트 번호의 일부다. S의 표에서 128.10 → 인터페이스를 찾아 P에게 바로 보낸다. 목적지 MAC은 P의 AA-00-00-00-00-04, TTL은 64 그대로다.<br>
(나) 프레임 둘이다. S → R1: …00-01 → …11-01, TTL 64. R1 → T: R1의 표 192.12.69 → 인터페이스 2라 바로, …11-02 → …00-03, TTL 63.<br>
흔한 실수는 (가)에서 셋째 바이트가 다르다고 라우터에게 보내는 것이다. 같은 네트워크인지는 클래스가 정한 네트워크 부분만 비교한다.

</details>


## 문제 4 (p4) · 표 쓰기와 고장

(가) T는 라우터가 둘(R1, R2)인 네트워크 2에 있다. T의 포워딩 표를 써라.
(나) (가)의 표로 T가 D에게 보낼 때 나가는 프레임을 출발지 MAC, 목적지 MAC, TTL로 적어라(처음 TTL 64).
(다) S가 D에게 처음 TTL 2로 보낸다. 어디까지 가고 어느 기기가 버리는가? 선 위에 나간 프레임은 몇 개인가?
(라) 네트워크 2의 MTU가 576으로 바뀌었다. S가 Total Length 1,500(옵션 없는 헤더, 조각 금지 표시 없음)인 데이터그램을 D에게 보낸다. 누가 몇 조각으로 자르고, 조각마다 Total Length, MF, Offset 칸은 얼마인가? 네트워크 3 위의 조각들의 TTL은? 누가 다시 붙이는가?

<details class="answer-fold" markdown="1"><summary markdown="span">답</summary>

(가) 192.12.69 → 인터페이스 / 128.10 → R1 (192.12.69.1) / 10 → R2 (192.12.69.2). 둘 중 하나를 "그 밖"으로 써도 된다. 예를 들어 "128.10 → R1, 그 밖 → R2"도 맞다.<br>
(가) 보충: 128.10 줄 없이 "그 밖 → R2"만 두면 S에게 가는 데이터그램이 T → R2 → R1 → S로 한 번 돌아간다. 도착은 하지만 선을 한 번 더 건넌다.<br>
(나) T → R2: …00-03 → …22-01, TTL 64. R2 → D: …22-02 → …00-02, TTL 63.<br>
(다) S → R1 프레임의 TTL은 2다. R1이 1로 줄여 R2에게 보낸다. R2가 받아 0으로 줄이므로 버린다. 프레임은 네트워크 1과 2에 하나씩, 두 개다. D에는 닿지 않는다.<br>
(라) R1이 네트워크 2로 내보낼 때 자른다. 데이터 1,480바이트, 조각당 데이터 $$\lfloor (576-20)/8 \rfloor \times 8 = 552$$바이트라 552 + 552 + 376으로 세 조각이다. (Total Length, MF, Offset) = (572, 1, 0), (572, 1, 69), (396, 0, 138). 네트워크 2 위에서 TTL은 셋 다 63, 네트워크 3 위에서는 셋 다 62다. R2는 조각을 붙이지 않고 하나씩 넘기며, D가 Ident가 같은 세 조각을 모아 붙인다.

</details>


<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 네 문제의 모든 홉(MAC 주소, IP 주소, TTL), T의 표를 바꿨을 때의 경로, TTL 2로 버려지는 위치, 조각 값을 실행으로 확인했다 — [92_forwarding-trace-practice_p4.py](/Hongs_Blog/studies/computer-communication/code/92_forwarding-trace-practice_p4/). 그림은 [92_forwarding-trace-practice_plot.py](/Hongs_Blog/studies/computer-communication/code/92_forwarding-trace-practice_plot/)가 그렸고, 같은 네트워크의 인터페이스가 네트워크 부분이 같은지 확인한다.</div>

</div>


## 변형 문제

- 네트워크 3에 라우터 R3(10.0.0.254)가 하나 더 붙고, R3 뒤에 네트워크 172.16.0.0이 있다. R1, R2, D의 표에 무엇을 더해야 하나?
- R2의 128.10 줄이 "128.10 → 인터페이스 1"로 잘못 들어갔다. 문제 2의 답장은 어떻게 되나? (힌트: R2는 S가 네트워크 2에 있다고 믿고 S의 MAC 주소를 물어본다.)
- 문제 1에서 네트워크 2가 이더넷이 아니라 두 라우터만 잇는 점대점 링크라면 둘째 줄의 MAC 칸은 어떻게 되나?

[^s1]: 클래스 기반 주소([IP 주소와 클래스](/Hongs_Blog/studies/computer-communication/ip-address/))와 포워딩 알고리즘([데이터그램 포워딩](/Hongs_Blog/studies/computer-communication/datagram-forwarding/))을 따라 만들었다. 모든 답의 값은 [92_forwarding-trace-practice_p4.py](/Hongs_Blog/studies/computer-communication/code/92_forwarding-trace-practice_p4/)로 확인했다. 단편화 값은 [단편화와 재조립](/Hongs_Blog/studies/computer-communication/fragmentation/)과 같은 방법(Offset은 8바이트 단위)으로 계산했다.
[^s2]: 그림은 연습용 토폴로지를 그린 것이다. MAC 주소는 AA-00-00-00-…으로 지어낸 값이다.
{% endraw %}
