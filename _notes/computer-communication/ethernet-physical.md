---
layout: "note"
title: "이더넷 물리 구성"
display_title: "이더넷 물리 구성 (Ethernet)"
kind: "concept"
kind_label: "모델"
num: "64"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
aliases: ["Ethernet", "이더넷", "IEEE 802.3", "802.3", "10Base5", "10Base2", "10BaseT", "Thick-net", "Thin-net", "고전적 이더넷", "Classical Ethernet", "세그먼트", "백본", "허브", "Hub", "Repeater", "중계기"]
description: "이더넷은 한 건물 안의 컴퓨터들이 굵은 선 하나(버스)에 나란히 매달려 그 선을 같이 쓰는 유선 네트워크다. 누구든 중계기와 선을 사 와서 매달면 네트워크를 넓힐 수 있어 50년 가까이 쓰였다. 대신 선 길이, 중계기 수, 컴퓨터 수에 상한이 있고, 어느 두 컴퓨터 사이에도 길이 …"
prev_url: "/studies/computer-communication/protocol-layer-entities/"
prev_title: "프로토콜 계층의 실체"
next_url: "/studies/computer-communication/ethernet-frame/"
next_title: "MAC 주소와 이더넷 프레임"
math: true
mermaid: false
code_count: 1
code_files: [{"t": "64_ethernet-physical_plot.py", "u": "/studies/computer-communication/code/64_ethernet-physical_plot/", "r": "그림 생성"}]
permalink: "/studies/computer-communication/ethernet-physical/"
---
{% raw %}
<div class="callout callout-summary" markdown="1">
<div class="callout-title callout-title--default" markdown="span">요약</div>

이더넷은 한 건물 안의 컴퓨터들이 굵은 선 하나(버스)에 나란히 매달려 그 선을 같이 쓰는 유선 네트워크다. 누구든 중계기와 선을 사 와서 매달면 네트워크를 넓힐 수 있어 50년 가까이 쓰였다. 대신 선 길이, 중계기 수, 컴퓨터 수에 상한이 있고, 어느 두 컴퓨터 사이에도 길이 하나뿐이어야 한다. 길이 둘이 되는 고리가 생기면 네트워크가 멈춘다.

</div>


## 예시로 보기

지금까지 본 링크는 두 기기를 잇는 선이었다. 사무실의 컴퓨터 서른 대를 서로 다 이으려면 선이 $$\binom{30}{2} = 435$$가닥 필요하다. 그래서 선 하나를 깔고 모두가 거기에 매달린다([다중 접근 링크](/Hongs_Blog/studies/computer-communication/multiple-access-link/)). 같은 공간 안의 이런 네트워크를 근거리 네트워크(LAN)라 부르고, 유선 LAN에서 사실상 이것 하나만 쓰이는 기술이 이더넷이다.

이더넷은 1970년대 중반 제록스 팰로앨토 연구소(PARC)가 하와이의 무선 패킷 네트워크 Aloha를 바탕으로 만들었다. 1978년 제록스·DEC·인텔이 표준으로 정했고, 국제 표준 이름은 IEEE 802.3이다. 속도는 처음 10 Mbps에서 100 Mbps, 1 Gbps, 10 Gbps로 올라갔다. 그래도 옛 장비와 새 장비가 서로 통한다.

### 버스 하나에서 건물 전체로

처음 이더넷(고전적 이더넷, thick-net)은 굵은 동축 케이블 한 가닥이 버스다. 컴퓨터는 버스에 집게 같은 연결 장치(트랜시버 탭)를 물리고, 거기서 내려오는 짧은 케이블로 컴퓨터 안의 랜카드(어댑터)에 이어진다. 이 짧은 케이블은 버스가 아니다. 버스와 컴퓨터를 잇는 연결선일 뿐이다.

버스 한 가닥은 최대 500 m다. 한 층이면 충분하지만 건물 전체를 덮기에는 모자란다. 그때 중계기(리피터)를 쓴다. 중계기는 한쪽에서 받은 신호에서 비트를 꺼내 다른 쪽으로 새로 내보낸다. 그래서 신호가 약해지지 않고 다음 버스로 이어진다([디지털 전송](/Hongs_Blog/studies/computer-communication/digital-transmission/)).

중계기로 무한정 늘일 수는 없다. 어느 두 컴퓨터 사이에도 중계기는 4개까지다. 4개를 거치면 500 m짜리 조각이 5개 이어지므로 가장 먼 거리는 2,500 m다.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/64_ethernet-physical_fig1.svg" alt="그림" width="609" height="330" loading="lazy">

그림은 위에서 아래로 500 m 조각 다섯 개가 계단처럼 이어진 모습이다. 주황 상자 R이 중계기다. 왼쪽 위 초록 A에서 오른쪽 아래 초록 B로 가는 신호는 중계기 4개를 차례로 지난다. 이것이 규칙이 허락하는 가장 긴 길이다.

건물이 20층이라 층마다 이 계단을 이으면 금방 상한에 걸린다. 그래서 실제로는 층마다 버스를 깔고, 층과 층을 잇는 버스를 따로 하나 둔다. 층의 버스는 중계기로 이 세로 버스에 붙는다. 옆으로 보면 줄이 아니라 나무(트리) 모양이다. 층 하나를 덮는 조각을 세그먼트, 세그먼트들을 잇는 굵고 튼튼한 줄을 백본이라 부른다. 모든 층의 트래픽이 백본으로 모이기 때문이다. 이 이름은 꼭 지켜야 하는 규칙은 아니고 관행이다.

### 고리를 만들면 안 된다

이더넷이 오래 살아남은 큰 이유는 쉽게 넓힐 수 있다는 점이다. 컴퓨터가 늘면 누구에게 허락받지 않고 중계기 하나와 선을 사 와서 세그먼트에 새 가지를 친다.

이때 지킬 것이 둘이다. 하나는 길이와 개수의 상한이다. 다른 하나는 나무 모양이다. 선을 옮기고 더하다 보면 이미 이어진 두 곳을 또 잇는 일이 생긴다. 그러면 두 컴퓨터 사이에 길이 두 개가 되어 고리(루프)가 생긴다. 중계기는 받은 신호를 반대쪽으로 그대로 다시 낸다. 고리가 있으면 신호가 고리를 돌아 자기 자리로 돌아오고, 계속 돈다. 신호가 엉켜 아무도 보낼 수 없다. 어느 두 컴퓨터 사이에도 길은 하나뿐이어야 한다[^s2].

### 꼬임선과 허브

굵은 동축 케이블은 비싸고 공사도 어렵다. 그래서 대신할 방식이 나왔다.

- **10Base2(thin-net):** 가는 동축 케이블로 컴퓨터를 줄줄이 잇는다(데이지 체인). 한 조각은 200 m까지다.
- **10BaseT:** 컴퓨터마다 꼬임선(UTP, 흔히 말하는 랜 케이블) 한 가닥을 허브라는 상자에 꽂는다. 선 하나는 100 m까지다. 선이 허브에서 별 모양으로 뻗는다.

별 모양이면 버스가 아닌가? 허브 안을 들여다보면 버스가 있다. 허브에 꽂힌 선은 모두 허브 안의 버스 하나에 이어져 있어, 한 컴퓨터가 보낸 신호가 허브의 다른 모든 선으로 나간다. 밖에서 보는 모양은 별이지만, 신호가 퍼지는 방식은 버스다. 그래서 허브와 옛 동축 버스를 섞어 이어도 그대로 돌아간다.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/64_ethernet-physical_fig2.svg" alt="그림" width="585" height="315" loading="lazy">

그림은 학과 허브 아래에 실험실 허브 두 개가 있고, 실험실 허브마다 컴퓨터 네 대가 꽂힌 모습이다. 보라 상자가 허브이고, 상자 안의 파란 줄이 허브 안의 버스다. 실험실 허브가 세그먼트, 학과 허브가 백본 노릇을 한다. 앞의 층·백본 그림을 옆으로 눕힌 것과 같은 나무 모양이다.

## 고전적 이더넷의 규칙

고전적 이더넷의 이름 10Base5는 "10 Mbps로, 한 조각 최대 500 m"라는 뜻이다. 가운데 Base는 신호를 변조하지 않고 그대로(기저대역) 싣는다는 뜻이다.

| 항목 | 10Base5 (thick-net) |
|---|---|
| 한 세그먼트의 최대 길이 | 500 m |
| 트랜시버 탭 사이 간격 | 2.5 m 이상 |
| 두 노드 사이 중계기 수 | 4개 이하 |
| 전체 길이 | 2,500 m |
| 호스트 수 | 최대 1,024개 |

세그먼트 길이와 중계기 수의 관계는 다음과 같다. 중계기를 $$r$$개 거치면 세그먼트를 $$r + 1$$개 지나므로, 가장 먼 두 노드 사이의 선 길이는 $$(r + 1) \times 500$$ m 이하다. $$r \le 4$$이므로 $$5 \times 500 = 2{,}500$$ m다.

이 상한은 이더넷을 건물 하나 크기의 LAN으로 정하고 설계했기 때문에 생겼다. 신호가 이 2,500 m와 중계기 4개를 왕복하는 최악의 시간이 51.2 μs이고, 이 값에서 프레임의 최소 길이가 나온다([CSMA/CD](/Hongs_Blog/studies/computer-communication/csma-cd/)).

| | 10Base5 | 10Base2 | 10BaseT |
|---|---|---|---|
| 선 | 굵은 동축 | 가는 동축 | 꼬임선(UTP) |
| 한 조각 최대 | 500 m | 200 m | 100 m |
| 모양 | 버스 | 줄줄이(데이지 체인) | 별(허브 안은 버스) |

<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 중계기 4개 → 세그먼트 5개 → 2,500 m — [64_ethernet-physical_plot.py](/Hongs_Blog/studies/computer-communication/code/64_ethernet-physical_plot/)</div>

</div>


## 활용

- 오늘날 실험실·PC실·가정의 랜은 10BaseT처럼 꼬임선으로 상자에 꽂는 별 모양이다. 다만 상자는 대부분 허브가 아니라 스위치다. 스위치는 안쪽에 버스가 없고, 보낼 곳으로만 프레임을 넘긴다([이더넷 평가와 확장](/Hongs_Blog/studies/computer-communication/ethernet-evaluation/))[^s4].
- 스위치를 쓰는 오늘날의 네트워크에서도 고리는 문제다. 선을 실수로 두 번 이으면 브로드캐스트 프레임이 끝없이 돈다. 스위치와 브리지는 이를 막는 규칙(스패닝 트리)을 따로 둔다([브리지와 확장 LAN](/Hongs_Blog/studies/computer-communication/bridge-extended-lan/))[^s4].
- 흔한 실수: 컴퓨터와 버스를 잇는 연결선을 버스 길이에 넣는 것, 중계기 4개를 "세그먼트 4개"로 세는 것.

## 연결

- 선수: [다중 접근 링크](/Hongs_Blog/studies/computer-communication/multiple-access-link/)(선 하나를 여럿이 나눠 씀), [유선 링크](/Hongs_Blog/studies/computer-communication/wired-links/)(동축 케이블과 꼬임선)
- 다음: [MAC 주소와 이더넷 프레임](/Hongs_Blog/studies/computer-communication/ethernet-frame/)(버스 위를 지나는 프레임의 모양), [CSMA/CD](/Hongs_Blog/studies/computer-communication/csma-cd/)(버스를 누가 언제 쓰나)
- 관련: [NRZI와 맨체스터](/Hongs_Blog/studies/computer-communication/nrzi-manchester/)(10 Mbps 이더넷의 신호 모양), [브리지와 확장 LAN](/Hongs_Blog/studies/computer-communication/bridge-extended-lan/)(중계기 대신 브리지로 잇기)

## 자주 하는 오해

<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"허브로 별 모양으로 이었으니 버스가 아니다"</div>

틀렸다. 선이 허브에서 별 모양으로 뻗어서 그럴듯해 보인다. 하지만 허브는 한 선으로 들어온 신호를 다른 모든 선으로 그대로 내보낸다. A가 B에게 보낸 신호가 같은 허브의 C에게도 간다. 두 대가 동시에 보내면 허브 안에서 충돌한다. 확인하려면 허브에 꽂힌 컴퓨터 하나에서 패킷 캡처 프로그램을 무차별 모드로 켜 본다. 남끼리 주고받는 프레임이 보인다([MAC 주소와 이더넷 프레임](/Hongs_Blog/studies/computer-communication/ethernet-frame/))[^s4].

</div>


## 확인 문제

<details markdown="1"><summary markdown="span"><b>C1</b> 고전적 이더넷(10Base5)에서 세그먼트 길이, 두 노드 사이 중계기 수, 전체 길이, 호스트 수의 상한을 쓰라.</summary>


**답:** 세그먼트 500 m, 중계기 4개, 전체 2,500 m, 호스트 1,024개. 트랜시버 탭은 2.5 m 이상 떨어져야 한다.<br>
**이유:** 중계기 4개를 거치면 500 m 세그먼트 5개를 지나 2,500 m다. 중계기 수를 세그먼트 수로 착각해 2,000 m라 답하기 쉽다.

</details>

<details markdown="1"><summary markdown="span"><b>C2</b> 중계기로 이더넷을 넓힐 때 고리(루프)를 만들면 안 되는 이유를 중계기가 하는 일로 설명하라.</summary>


**답:** 중계기는 받은 신호를 다른 쪽으로 그대로 다시 낸다. 고리가 있으면 신호가 고리를 돌아 다시 들어오고 또 나가기를 되풀이한다. 신호가 엉켜 버스가 늘 바쁘거나 충돌 상태가 되어 아무도 보낼 수 없다. 그래서 어느 두 노드 사이에도 길이 하나뿐인 나무 모양을 지킨다.<br>
**흔한 오답:** "길이가 2,500 m를 넘기 때문이다." 고리는 짧아도 문제다. 상한과 고리 금지는 별개의 규칙이다.

</details>

<details markdown="1"><summary markdown="span"><b>C3</b> 10BaseT 허브에 A, B, C가 꽂혀 있다. A가 B에게 프레임을 보내는 동안 C가 보내기 시작하면 어떻게 되나? 10Base5 버스와 다른가?</summary>


**답:** 충돌한다. 10Base5 버스와 같다.<br>
**이유:** 허브 안에는 버스가 있어서 A의 신호가 C의 선에도 나간다. 밖에서 보는 모양만 별이고, 신호가 퍼지는 방식은 버스다. 다르게 동작하는 것은 허브 대신 스위치를 쓸 때다.

</details>

[^s2]: 중계기는 비트를 받는 대로 다른 포트로 내보낼 뿐 어디서 왔는지 따지지 않는다(Peterson & Davie, *Computer Networks: A Systems Approach*, 2.6절).
[^s4]: 스위치와 브리지는 3장에서 다룬다.
{% endraw %}
