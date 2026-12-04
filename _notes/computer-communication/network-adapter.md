---
layout: "note"
title: "네트워크 어댑터"
display_title: "네트워크 어댑터 (Network Adapter, NIC)"
kind: "concept"
kind_label: "모델"
num: "76"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
aliases: ["Network Adapter", "NIC", "Network Interface Card", "랜카드", "네트워크 인터페이스 카드", "CSR", "Control Status Register", "상태 제어 레지스터", "DMA", "Direct Memory Access", "직접 메모리 접근", "PIO", "Programmed I/O", "디바이스 드라이버", "Device Driver", "버퍼 설명표", "Buffer Descriptor List", "비트 마스크", "LANCE"]
description: "네트워크 어댑터(랜카드)는 컴퓨터 본체와 네트워크 선 사이에 끼워 둔 작은 일꾼이다. 프레임 앞뒤를 싸고, 깨졌는지 검사하고, 공유 선을 언제 쓸지 정하는 일이 모두 이 카드 안에서 하드웨어로 돈다. CPU는 카드 안의 특별한 칸 몇 개(레지스터)에 값을 쓰고 읽어서 일을 시키고 …"
prev_url: "/studies/computer-communication/mac-protocols-compared/"
prev_title: "매체 접근 제어 방식 비교"
next_url: "/studies/computer-communication/switch-scalable-network/"
next_title: "스위치와 확장성 있는 네트워크"
math: false
mermaid: true
code_count: 1
code_files: [{"t": "76_network-adapter_impl.c", "u": "/studies/computer-communication/code/76_network-adapter_impl/", "r": "구현"}]
permalink: "/studies/computer-communication/network-adapter/"
---
{% raw %}
<div class="callout callout-summary" markdown="1">
<div class="callout-title callout-title--default" markdown="span">요약</div>

네트워크 어댑터(랜카드)는 컴퓨터 본체와 네트워크 선 사이에 끼워 둔 작은 일꾼이다. 프레임 앞뒤를 싸고, 깨졌는지 검사하고, 공유 선을 언제 쓸지 정하는 일이 모두 이 카드 안에서 하드웨어로 돈다. CPU는 카드 안의 특별한 칸 몇 개(레지스터)에 값을 쓰고 읽어서 일을 시키고 결과를 듣는다. 데이터는 카드가 메모리에 직접 옮기거나(DMA) CPU가 손수 옮기는데(PIO), 어느 쪽이 빠른지는 데이터 길이와 모양에 따라 달라진다.

</div>


## 예시로 보기

지금까지 배운 링크 계층의 일을 떠올려 보자. 프레임의 시작과 끝을 표시하는 일([프레이밍](/Hongs_Blog/studies/computer-communication/byte-framing/)), 깨진 프레임을 찾아내는 일([CRC](/Hongs_Blog/studies/computer-communication/crc/)), 공유 선을 누가 언제 쓸지 정하는 일([CSMA/CD](/Hongs_Blog/studies/computer-communication/csma-cd/), [CSMA/CA](/Hongs_Blog/studies/computer-communication/csma-ca/))이다. 이 일을 실제로 하는 곳이 네트워크 어댑터다. 소프트웨어를 하는 사람도 어댑터가 어떻게 생겼는지 대략 알아 두면, 나중에 장치 가까이의 코드를 다룰 때 낯설지 않다.

어댑터는 두 세계 사이에 있다. 한쪽은 CPU와 메모리가 있는 컴퓨터 본체이고, 카드는 본체의 입출력 통로(I/O 버스, 예: PCI)에 꽂힌다. 다른 쪽은 이더넷 케이블이나 무선 같은 네트워크 링크다.

```mermaid
graph LR
  H[CPU와 메모리] --- BUS[I/O 버스]
  BUS --- BI[버스 쪽 칩]
  subgraph 어댑터
    BI --> Q1[보낼 프레임 큐]
    Q1 --> LI[링크 쪽 칩]
    LI --> Q2[받은 프레임 큐]
    Q2 --> BI
    CSR[CSR 레지스터]
  end
  LI --- L[네트워크 링크]
```

두 세계는 속도가 다르다. 버스로 들어오는 속도와 링크로 나가는 속도가 같을 수 없으니, 사이에 잠시 쌓아 둘 메모리(버퍼)가 필요하다. 프레임은 들어온 순서대로 나가야 하니 버퍼는 줄 세우기(큐) 모양이다. 링크 쪽 칩은 링크 종류에 따라 다르다. 이더넷 카드에는 이더넷 칩이, 무선 카드에는 무선 칩이 들어간다. 버스 쪽 칩은 다른 입출력 카드와 거의 같다.

데이터만 오가서는 일이 안 된다. CPU가 "보내라", "초기화하라", "모든 프레임을 받아라" 같은 명령을 내려야 하고, 카드는 "받았다", "보냈다", "오류가 났다"를 알려야 한다. 이 명령과 보고가 오가는 창구가 상태 제어 레지스터(CSR)다. 데이터가 오가는 길(버퍼)과 제어가 오가는 길(CSR)이 따로 있다.

## CSR로 명령하고 보고받기

CSR(Control Status Register)은 카드 안에 있는 레지스터로, 비트 하나하나가 따로 뜻을 가진다. CPU는 이 레지스터를 특정 메모리 주소로 본다. 그 주소를 읽으면 카드의 상태를 알고, 그 주소에 쓰면 카드에 명령을 내린다. 어느 주소인지는 이 카드를 다루는 운영체제의 코드(디바이스 드라이버)가 알고 있다.

아래는 한 이더넷 칩의 CSR에서 쓰는 비트들이다.

| 이름 | 값(16진수) | 비트 위치 | 뜻 | 쓰는 규칙 |
|---|---|---|---|---|
| LE_RINT | 0x0400 | 10 | 프레임을 받았다 | RC |
| LE_TINT | 0x0200 | 9 | 프레임을 다 보냈다 | RC |
| LE_IDON | 0x0100 | 8 | 초기화가 끝났다 | RC |
| LE_IENA | 0x0040 | 6 | 인터럽트를 허용한다 | RW |
| LE_INIT | 0x0001 | 0 | 초기화하라 | RW1 |

쓰는 규칙은 세 가지다[^s1].

- **RW(읽고 쓰기).** CPU가 쓴 값이 그대로 남는다.
- **RC(읽고 지우기).** 카드가 사건이 생기면 1로 켠다. CPU는 읽어서 확인한 뒤, 그 자리에 1을 써서 끈다. 0을 쓰면 아무 일도 없다.
- **RW1(1만 쓰기).** CPU가 1을 쓰면 그 동작이 시작된다. 0을 쓰는 것은 효과가 없다.

비트마다 뜻이 다르니, 레지스터를 통째로 읽고 쓰면서 원하는 비트만 골라 봐야 한다. 그래서 장치 코드에는 위 표 같은 상수(비트 마스크)가 줄줄이 나오고, 레지스터 값과 AND(&)나 OR(\|)를 한다.

```c
uint16_t v = csr;              /* 레지스터를 읽는다 */
if (v & LE_RINT) { /* 받은 프레임 처리 */ }
csr = LE_RINT | LE_IENA;       /* RINT를 끄고, 인터럽트 허용은 그대로 둔다 */
```

작은 예로 따라가 보자. 카드가 프레임 하나를 받고, 보내던 프레임도 다 보냈다. 인터럽트는 허용해 두었다. CSR을 읽으면 0x0640이다. 2진수로 쓰면 `0000 0110 0100 0000`이고, 켜진 비트는 10번(RINT), 9번(TINT), 6번(IENA)이다. 드라이버가 받은 프레임부터 처리하고 <code>LE_RINT &#124; LE_IENA</code>(0x0440)를 쓰면, RINT 자리에 1을 썼으니 RINT만 꺼진다. TINT 자리에는 0을 썼으니 그대로 남아 0x0240이 된다. 남은 TINT는 다음에 처리한다[^s1].

### 인터럽트: 카드가 CPU를 부르는 법

CPU가 CSR을 계속 들여다보며 사건을 기다리면(폴링) CPU가 다른 일을 못 한다. 그래서 인터럽트를 허용해 두면(IENA = 1), 카드는 RINT 같은 사건 비트가 켜질 때 CPU에게 신호를 보낸다. CPU는 하던 일을 잠시 멈추고 드라이버의 처리 코드(인터럽트 처리기)를 실행한다. 처리기는 CSR을 읽어 무슨 일인지 보고, 처리한 비트를 끈다. 켜진 비트가 하나라도 남아 있으면 인터럽트 신호도 남는다[^s1].

<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: CSR 흉내 코드에서 초기화, 받기·보내기 비트(0x0640), RINT만 끄기(0x0240), 0을 써도 RC 비트가 안 꺼짐, 인터럽트를 끄면 사건이 있어도 CPU를 부르지 않음, 카드 C2의 0x0540 → 0x0140 — [76_network-adapter_impl.c](/Hongs_Blog/studies/computer-communication/code/76_network-adapter_impl/) (`gcc -Wall`로 빌드해 실행, ALL CHECKS PASSED)</div>

</div>


## 프레임을 메모리와 카드 사이로 옮기기

카드의 버퍼와 본체 메모리 사이로 프레임을 옮기는 방법은 두 가지다.

**DMA(Direct Memory Access, 직접 메모리 접근).** 카드가 본체 메모리를 직접 읽고 쓴다. CPU는 "어디서 어디로 얼마나"만 알려 주고 다른 일을 한다. 보통 디스크도 이 방식을 쓴다. 카드는 메모리에 있는 목록(버퍼 설명표, buffer descriptor list)을 보고 일한다. 목록의 한 줄은 "이 주소에 있는 버퍼, 길이 몇 바이트"다. 받을 때는 카드가 목록의 빈 버퍼에 프레임을 채우고, 보낼 때는 목록이 가리키는 버퍼들을 차례로 읽어 내보낸다.

한 프레임이 버퍼 하나에 들어 있을 필요는 없다. 위층으로 갈수록 머리(헤더)가 하나씩 붙으니([캡슐화](/Hongs_Blog/studies/computer-communication/encapsulation/)), 보낼 프레임은 메모리 여기저기에 흩어진 조각으로 만들어지곤 한다. 예를 들어 머리가 담긴 100바이트 버퍼와 데이터가 담긴 1,400바이트 버퍼를 목록에 차례로 적으면, 카드가 둘을 이어 1,500바이트 프레임 하나로 내보낸다[^s2].

**PIO(Programmed I/O, 프로그램 입출력).** CPU가 카드 쪽 메모리와 본체 메모리 사이에서 데이터를 손수 한 덩어리씩 옮긴다. 옮기는 동안 CPU는 다른 일을 못 한다.

그렇다면 DMA가 늘 좋은가? 꼭 그렇지 않다.

- DMA는 길게 한꺼번에 옮길 때 유리하다. 짧은 프레임은 목록을 쓰고, 시작시키고, 끝났다는 알림을 받는 준비 비용이 옮기는 시간보다 클 수 있다. 그럴 때는 CPU가 바로 꺼내 쓰는 편이 빠를 수 있다.
- 머리가 층층이 붙어 프레임 모양이 복잡하면 DMA가 다루기 까다롭다. 다만 DMA도 발전해서 웬만큼 복잡한 모양은 잘 처리한다.

어느 쪽이 나은지는 실제 데이터의 길이와 모양이 얼마나 자주 나오느냐로 정해진다. 길고 단순한 데이터가 많으면 DMA, 짧은 데이터가 많으면 PIO가 이길 수 있다.

## 디바이스 드라이버

어댑터를 다루는 운영체제 안의 코드가 디바이스 드라이버다. 드라이버는 CSR이 어느 주소에 있는지, 각 비트가 무슨 뜻인지 안다. 하는 일은 크게 셋이다. 켜질 때 카드를 초기화하고 버퍼 설명표를 만들어 준다. 위층이 보낼 프레임을 넘기면 버퍼에 놓고 카드에 "보내라"를 쓴다. 인터럽트가 오면 CSR을 읽고, 받은 프레임을 위층에 올리거나 다 보낸 버퍼를 돌려받는다[^s3].

```mermaid
sequenceDiagram
  participant U as 위층 프로토콜
  participant D as 드라이버
  participant N as 어댑터
  U->>D: 보낼 프레임
  D->>N: 버퍼 설명표에 적고 CSR에 보내라
  N->>N: DMA로 읽고, CRC 붙이고, 매체 접근 후 전송
  N->>D: TINT 켜고 인터럽트
  Note over N: 다른 프레임 도착
  N->>N: CRC 검사, DMA로 메모리에 씀
  N->>D: RINT 켜고 인터럽트
  D->>U: 받은 프레임 올림
```

## 활용

- **장치 코드를 읽을 때.** 리눅스 같은 운영체제의 네트워크 드라이버 코드에는 `#define`으로 정한 비트 마스크 상수와, 레지스터 값에 `&`, <code>&#124;</code>를 하는 줄이 가득하다. 그 이유가 위의 CSR 구조다.
- **노드의 병목.** 받은 패킷은 링크 → 어댑터 → 버스 → 메모리로 가고, 내보낼 때 다시 거꾸로 간다. 링크가 아무리 빨라도 이 길이 느리면 노드가 따라가지 못한다([노드](/Hongs_Blog/studies/computer-communication/node-hardware/)).
- **흔한 실수.** RC 비트를 끄려고 0을 쓰는 것. RC 비트는 1을 써야 꺼진다. 레지스터에 값을 쓸 때 켜 두어야 할 RW 비트(IENA)를 빠뜨려 인터럽트를 꺼 버리는 것도 흔하다[^s1].

## 연결

- 선수: [노드](/Hongs_Blog/studies/computer-communication/node-hardware/)(CPU, 메모리, 버스, 어댑터로 된 노드의 속), [데이터 링크 계층](/Hongs_Blog/studies/computer-communication/data-link-layer/)(어댑터가 하는 일들)
- 관련: [CRC](/Hongs_Blog/studies/computer-communication/crc/)(카드가 하드웨어로 계산), [CSMA/CD](/Hongs_Blog/studies/computer-communication/csma-cd/)와 [CSMA/CA](/Hongs_Blog/studies/computer-communication/csma-ca/)(카드가 하는 매체 접근), [캡슐화](/Hongs_Blog/studies/computer-communication/encapsulation/)(층층이 붙는 머리)
- 다른 과목: DMA, 인터럽트, 메모리 주소로 보는 장치 레지스터는 컴퓨터 구조와 운영체제의 입출력 부분에서 다시 나온다.

## 자주 하는 오해

<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"DMA가 CPU를 쉬게 하니 언제나 PIO보다 빠르다"</div>

틀렸다. 디스크 입출력에서 DMA가 좋다고 배우니 그렇게 보이기 쉽다. DMA는 시작하고 끝을 알리는 준비 비용이 있어서, 짧은 프레임이 많으면 CPU가 바로 옮기는 PIO가 더 빠를 수 있다. 프레임이 여러 조각으로 흩어져 모양이 복잡할 때도 DMA가 불리할 수 있다. 실제 데이터의 길이 분포를 보고 고른다.

</div>


## 확인 문제

<details markdown="1"><summary markdown="span"><b>C1</b> 네트워크 어댑터 안에서 하드웨어로 하는 링크 계층의 일 세 가지를 쓰고, CPU와 어댑터 사이에 데이터가 오가는 길과 제어가 오가는 길이 각각 무엇인지 쓰라.</summary>


**답:** 프레이밍, 오류 검출(CRC), 매체 접근 제어(CSMA/CD, CSMA/CA 등). 데이터는 어댑터의 버퍼(큐)와 메모리 사이를 DMA나 PIO로 오가고, 제어는 CSR 레지스터를 읽고 쓰며 오간다.<br>
**흔한 오답:** 재전송(ARQ, 슬라이딩 윈도우)을 넣는 것. 그것은 보통 소프트웨어가 한다. 다만 무선 LAN의 MAC 수준 ACK는 카드가 한다.

</details>

<details markdown="1"><summary markdown="span"><b>C2</b> CSR을 읽었더니 0x0540이다. 어떤 비트가 켜져 있고 무슨 뜻인가? 이어서 CPU가 0x0440을 쓰면 CSR은 얼마가 되는가? 인터럽트 신호는 꺼지는가?</summary>


**답:** RINT(0x0400, 프레임 받음), IDON(0x0100, 초기화 끝남), IENA(0x0040, 인터럽트 허용)가 켜져 있다. 0x0440을 쓰면 RINT 자리에 1을 써서 RINT만 꺼지고, IENA는 1을 썼으니 그대로, IDON 자리에는 0을 썼으니 그대로다. 결과는 0x0140이다. IDON이 남아 있어 인터럽트 신호는 아직 켜져 있다.<br>
**흔한 오답:** "쓴 값이 그대로 들어가 0x0440이 된다." RC 비트는 1을 쓰면 꺼지고, 0을 쓰면 아무 일도 없다.

</details>

<details markdown="1"><summary markdown="span"><b>C3</b> 64바이트짜리 짧은 프레임이 대부분인 장비와, 1,500바이트 프레임을 쉬지 않고 받는 파일 서버가 있다. 각각 DMA와 PIO 중 무엇이 유리할 수 있는지 이유와 함께 쓰라.</summary>


**답:** 파일 서버는 DMA. 긴 프레임을 한꺼번에 옮기니 준비 비용이 작게 느껴지고, CPU가 다른 일을 할 수 있다. 짧은 프레임이 대부분인 장비는 PIO가 유리할 수 있다. 프레임마다 DMA를 준비하고 끝을 알리는 비용이 64바이트를 옮기는 시간보다 클 수 있다.<br>
**이유:** DMA의 이득은 옮길 양이 클 때 커진다. 실제로 어느 쪽이 빠른지는 측정해서 정한다.

</details>

[^s1]: 비트 상수는 AMD Am7990(LANCE) 이더넷 칩의 CSR0에서 왔고, RC·RW1의 뜻은 Peterson & Davie, *Computer Networks* 2판 2.9절(네트워크 어댑터)의 설명을 따랐다. [76_network-adapter_impl.c](/Hongs_Blog/studies/computer-communication/code/76_network-adapter_impl/)가 같은 규칙을 흉내 내 확인한다.
[^s2]: 버퍼 설명표로 흩어진 조각을 모아 보내는 방식은 Peterson & Davie 2.9절의 설명이다.
[^s3]: Peterson & Davie 2.9절(디바이스 드라이버)을 바탕으로 정리했다.
{% endraw %}
