---
layout: "note"
title: "ATM"
display_title: "ATM (Asynchronous Transfer Mode)"
kind: "concept"
kind_label: "모델"
num: "85"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
aliases: ["Asynchronous Transfer Mode", "비동기 전송 모드", "셀", "Cell", "셀 스위칭", "Cell Switching", "패킷화 지연", "Packetizing Delay"]
description: "ATM은 전화 회사들이 회선을 통째로 잡아 두던 방식을 버리고 만든 패킷 네트워크다. 보내기 전에 길을 미리 맺어 두는 방식을 끝까지 밀어붙였고, 데이터를 아주 작은 같은 크기의 조각(셀, 53바이트)으로 잘라 보낸다. 조각이 작으면 전화 목소리를 조금만 모아 바로 보낼 수 있어 …"
prev_url: "/studies/computer-communication/learning-bridge/"
prev_title: "학습 브리지"
next_url: "/studies/computer-communication/internet-service-model/"
next_title: "인터넷과 IP 서비스 모델"
math: true
mermaid: false
code_count: 1
code_files: [{"t": "85_atm_verify.py", "u": "/studies/computer-communication/code/85_atm_verify/", "r": "검증"}]
permalink: "/studies/computer-communication/atm/"
---
{% raw %}
<div class="callout callout-summary" markdown="1">
<div class="callout-title callout-title--default" markdown="span">요약</div>

ATM은 전화 회사들이 회선을 통째로 잡아 두던 방식을 버리고 만든 패킷 네트워크다. 보내기 전에 길을 미리 맺어 두는 방식을 끝까지 밀어붙였고, 데이터를 아주 작은 같은 크기의 조각(셀, 53바이트)으로 잘라 보낸다. 조각이 작으면 전화 목소리를 조금만 모아 바로 보낼 수 있어 늦어지지 않는다. 대신 조각마다 붙는 머리말이 전체의 약 10%를 차지한다. 한때 인터넷의 IP를 대신하려 했지만, 지금은 IP 아래에서 이더넷처럼 선 역할만 한다.

</div>


## 예시로 보기

전화 회사는 수십 년 동안 통화 한 건에 선의 시간 칸을 고정해서 나눠 주는 회선 방식으로 돈을 벌었다([시분할 다중화](/Hongs_Blog/studies/computer-communication/time-division-multiplexing/)). 그런데 컴퓨터의 통신은 한동안 몰아서 보냈다가 한동안 조용한 모양이다([버스티 트래픽](/Hongs_Blog/studies/computer-communication/bursty-traffic/)). 칸을 고정해 두면 조용한 동안 칸이 빈 채로 지나가 효율이 나오지 않는다. 그래서 전화 회사들은 회선을 버리고 패킷으로 가기로 했다.

이름에 그 결심이 담겨 있다. 회선 방식의 시분할 다중화는 정해진 차례에 정해진 칸을 쓰는 동기식(synchronous)이다. 패킷은 보낼 것이 생길 때마다 그때그때 섞어 보내므로 정해진 차례가 없다. 그래서 이름을 비동기 전송 모드(Asynchronous Transfer Mode)라 지었다.

ATM은 보내기 전에 길을 미리 맺어 두는 [가상 회선](/Hongs_Blog/studies/computer-communication/virtual-circuit/) 방식이다. 모든 셀이 미리 맺은 길로만 다니니, 연결을 먼저 맺는 성질(연결성)을 끝까지 밀어붙인 패킷 스위칭이다. 셀 하나는 머리말 5바이트와 데이터(페이로드) 48바이트, 모두 53바이트이고 크기가 언제나 같다.

## 왜 셀이 작고 크기가 같은가

IP 패킷은 길이가 제각각이고 꽤 길다. 이더넷 프레임은 64~1,500바이트이고, IP 패킷은 최대 약 64 KB다. 이에 비하면 48바이트는 엉뚱할 만큼 작다. 머리말 5바이트가 셀 53바이트에서 차지하는 몫은 다음과 같다.

$$\frac{5}{53} \approx 0.094$$


셀 하나의 약 9.4%, 열에 하나가 머리말이다[^s1].

이렇게 작게 잡은 까닭은 전화다. 전화 회사가 여전히 돈을 버는 서비스는 통화였고, 통화는 말이 늦게 닿으면 안 된다. 목소리를 셀에 실으려면 셀의 데이터 칸을 목소리로 채울 때까지 기다려야 한다. 이 기다림을 패킷화 지연(packetizing delay)이라 부른다. 칸이 클수록 오래 기다린다.

전화 목소리 한 통화는 1초에 8,000번 재고 한 번에 8비트로 적어 64 kbps다([PCM](/Hongs_Blog/studies/computer-communication/pcm/)). 48바이트는 384비트이니 채우는 데 걸리는 시간은 다음과 같다[^s1].

$$\frac{48 \times 8\ \text{비트}}{64{,}000\ \text{비트/초}} = 0.006\ \text{초} = 6\ \text{ms}$$


데이터 칸이 이더넷만큼 1,500바이트라면 $$1{,}500 \times 8 / 64{,}000 = 0.1875$$초, 187.5 ms를 모은 뒤에야 첫 셀이 출발한다. 말 한마디가 5분의 1초쯤 늦게 출발하는 셈이다.


## 지금의 자리

ATM이 나올 때 인터넷은 이미 있었다. 통신을 꽉 쥐고 있던 전화 회사들은 ATM이 IP를 대신할 것이라 여겼고, IP와 맞서는 기술로 주목받았다. 하지만 집집마다 깔린 선을 바꾸는 데 수년이 걸리는 사이, IP 위에서는 새 응용이 몇 년마다 쏟아졌다. ATM은 크고 복잡해서 그 속도를 따라가지 못했다.

지금 ATM을 쓰는 곳에서는 IP 아래 계층으로 쓴다. IP가 맡긴 대로 패킷을 실어 나르는, 이더넷과 같은 수준의 일이다. IP가 다른 네트워크를 선처럼 쓰는 방법은 [인터넷과 IP 서비스 모델](/Hongs_Blog/studies/computer-communication/internet-service-model/)에서 다룬다.

<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 머리말 비율 5/53 ≈ 9.4%, 1,500바이트에 셀 32개(1,696바이트), 64 kbps 목소리로 48바이트를 채우는 데 6 ms, 1,500바이트는 187.5 ms — [85_atm_verify.py](/Hongs_Blog/studies/computer-communication/code/85_atm_verify/)</div>

</div>


## 연결

- 선수: [가상 회선 스위칭](/Hongs_Blog/studies/computer-communication/virtual-circuit/)(ATM이 쓰는 전달 방식), [시분할 다중화](/Hongs_Blog/studies/computer-communication/time-division-multiplexing/)(이름의 "비동기"와 맞서는 "동기"), [PCM](/Hongs_Blog/studies/computer-communication/pcm/)(64 kbps 목소리)
- 관련: [가상 회선과 데이터그램 비교](/Hongs_Blog/studies/computer-communication/vc-vs-datagram/), [인터넷과 IP 서비스 모델](/Hongs_Blog/studies/computer-communication/internet-service-model/)

## 확인 문제

<details markdown="1"><summary markdown="span"><b>C1</b> ATM 셀의 크기와 구성을 쓰고, 셀을 작고 같은 크기로 정한 까닭을 쓰라.</summary>


**답:** 53바이트 = 머리말 5바이트 + 데이터 48바이트, 크기가 언제나 같다. 전화 목소리를 셀에 모으는 시간(패킷화 지연)을 줄이려고 작게 잡았다.<br>
**흔한 오답:** "선을 효율적으로 쓰려고"라고 쓰는 것. 셀이 작으면 머리말 몫이 약 9.4%로 커져 선 효율은 오히려 나빠진다. 효율을 내주고 지연을 얻은 선택이다.

</details>

<details markdown="1"><summary markdown="span"><b>C2</b> 64 kbps 전화 목소리로 ATM 셀 하나의 데이터 칸을 채우는 데 몇 ms가 걸리나? 데이터 칸이 1,500바이트라면?</summary>


**답:** $$48 \times 8 / 64{,}000 = 6$$ ms. 1,500바이트면 $$1{,}500 \times 8 / 64{,}000 = 187.5$$ ms.<br>
**흔한 오답:** 바이트를 비트로 바꾸지 않아 0.75 ms로 계산하는 것.<br>
**확인:** [85_atm_verify.py](/Hongs_Blog/studies/computer-communication/code/85_atm_verify/)

</details>

<details markdown="1"><summary markdown="span"><b>C3</b> ATM 셀의 머리말은 5바이트뿐이다. 이렇게 짧은 머리말로도 셀이 목적지까지 갈 수 있는 것은 ATM이 어떤 전달 방식이기 때문인가? 데이터그램 방식이었다면 무엇이 문제인가?</summary>


**답:** 가상 회선 방식이라 보내기 전에 길을 맺어 두고, 스위치마다 그 길의 상태를 기억한다. 셀 머리말에는 전체 목적지 주소 대신 어느 가상 회선인지 가리키는 짧은 번호만 넣으면 된다. 데이터그램이라면 셀마다 전체 목적지 주소를 실어야 해서, 5바이트로는 모자라거나 머리말 몫이 훨씬 커진다[^s2].

</details>

[^s1]: 48바이트는 미국 쪽 제안 64바이트와 유럽 쪽 제안 32바이트 사이의 타협이었다(Peterson & Davie, *Computer Networks: A Systems Approach*, ATM 절).
[^s2]: Peterson & Davie의 ATM 셀 형식 설명에 따른 것이다.
{% endraw %}
