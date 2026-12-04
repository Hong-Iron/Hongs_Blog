---
layout: "note"
title: "무선 LAN 이동성과 프레임"
display_title: "무선 LAN 이동성과 프레임 (Mobility, 802.11 Frame)"
kind: "concept"
kind_label: "모델"
num: "74"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
aliases: ["WLAN Mobility", "802.11 Frame Format", "802.11 프레임 형식", "스캐닝", "Scanning", "Active Scanning", "Passive Scanning", "능동 스캐닝", "수동 스캐닝", "Probe", "ProbeResponse", "AssociationRequest", "AssociationResponse", "Association", "가입", "Beacon", "비컨", "Distribution System", "DS", "분배 시스템", "ToDS", "FromDS", "BSSID"]
description: "노트북을 들고 복도를 걸으면 붙어 있던 공유기(AP)의 신호가 약해지고 다른 공유기의 신호가 세진다. 기기는 공유기들이 늘 내보내는 \"나 여기 있다\" 신호로 이것을 알아채고, 새 공유기에 짧은 질문과 가입 신청을 보내 옮겨 탄다. 이 모든 주고받기가 프레임 머리에 자리를 차지해서,…"
prev_url: "/studies/computer-communication/csma-ca/"
prev_title: "CSMA/CA와 RTS/CTS"
next_url: "/studies/computer-communication/mac-protocols-compared/"
next_title: "매체 접근 제어 방식 비교"
math: false
mermaid: true
code_count: 1
code_files: [{"t": "74_wlan-mobility_plot.py", "u": "/studies/computer-communication/code/74_wlan-mobility_plot/", "r": "그림 생성"}]
permalink: "/studies/computer-communication/wlan-mobility/"
---
{% raw %}
<div class="callout callout-summary" markdown="1">
<div class="callout-title callout-title--default" markdown="span">요약</div>

노트북을 들고 복도를 걸으면 붙어 있던 공유기(AP)의 신호가 약해지고 다른 공유기의 신호가 세진다. 기기는 공유기들이 늘 내보내는 "나 여기 있다" 신호로 이것을 알아채고, 새 공유기에 짧은 질문과 가입 신청을 보내 옮겨 탄다. 이 모든 주고받기가 프레임 머리에 자리를 차지해서, 무선 LAN의 프레임은 이더넷보다 머리가 복잡하고 주소 칸도 둘이 아니라 셋이다. 옮겨 탄 뒤 옛 공유기로 오던 데이터를 새 공유기로 넘기는 일은 무선 LAN 밖의 유선망이 맡는다.

</div>


## 예시로 보기

무선 LAN을 꾸리는 방법은 두 가지다. 공유기 없이 기기끼리 바로 잇는 방식(ad hoc 모드)과, 고정된 자리의 공유기를 가운데 두고 기기들이 거기에 붙는 방식(인프라 모드)이다. 공유기 하나와 거기 붙은 기기들의 묶음을 BSS(Basic Service Set, 셀)라고 한다([무선 LAN 구조](/Hongs_Blog/studies/computer-communication/wireless-lan/)).

ad hoc 모드에서는 기기가 움직이다 새 이웃을 만나면 그 이웃과 바로 연결을 맺는다. 원래 연결을 계속 새로 만들며 돌아가는 방식이라, 따로 "옮겨 가는" 문제가 없다. 인프라 모드에서는 다르다. 기기는 반드시 공유기 하나에 소속되어 있다. 공유기 1의 셀에서 공유기 2의 셀로 걸어가면 세 가지 일이 필요하다.

1. 공유기 2에 새로 가입한다.
2. 공유기 2가 공유기 1에게 "그 기기가 이제 여기 있다"고 알린다.
3. 밖에서 그 기기에게 오는 데이터는 아직 공유기 1로 간다. 공유기 1이 그것을 공유기 2로 넘긴다.

2와 3은 공유기들을 잇는 유선망(분배 시스템, DS)이 맡는다. 방법은 나중에 IP 수준의 이동성 지원(모바일 IP)과 같은 생각이라 여기서는 "DS가 해 준다"까지만 본다. 이 문서는 1, 곧 옮겨 간 것을 알아채고 새 공유기에 가입하는 과정을 다룬다.

### 새 공유기에 가입하기(스캐닝)

공유기를 고르고 가입하는 과정을 스캐닝이라 한다. 프레임 네 개가 오간다.

```mermaid
sequenceDiagram
  participant H as 이동 기기
  participant P1 as 공유기 1
  participant P2 as 공유기 2
  H->>P1: Probe 모두에게
  H->>P2: Probe 모두에게
  P1->>H: ProbeResponse
  P2->>H: ProbeResponse
  Note over H: 공유기 하나를 고른다
  H->>P2: AssociationRequest
  P2->>H: AssociationResponse
  P2-->>P1: 유선망으로 이동 통보
```

1. *Probe.* 기기가 "근처에 공유기 있나요?"라는 질문(탐침)을 모두에게 뿌린다.
2. *ProbeResponse.* Probe를 받은 공유기는 모두 답한다. 공유기는 기기를 받아 주는 것이 일이라 Probe에 늘 답한다. 휴대폰의 와이파이 목록에 뜨는 공유기 이름들이 이 답을 보낸 공유기들이다.
3. *AssociationRequest.* 기기가 공유기 하나를 골라 가입 신청을 보낸다. 이번에는 모두에게가 아니라 그 공유기 하나에게 보낸다. 비밀번호 확인 같은 절차도 이때 한다.
4. *AssociationResponse.* 공유기가 가입을 받아 준다. 이제 기기는 그 셀에 속한다. 새 공유기는 유선망으로 옛 공유기에게 이 사실을 알린다.

### 언제 스캐닝을 하나

스캐닝은 두 때에 시작한다.

- **능동적(사용자 주도).** 처음 접속하거나, 사용자가 와이파이를 껐다 켜거나 "찾기"를 누를 때다.
- **수동적(상황에 따라).** 공유기는 자기가 있음을 알리는 짧은 프레임(Beacon, 비컨)을 주기적으로 보낸다. 예를 들어 1초에 10번쯤이다. 기기가 걸어가다 보면 듣던 공유기 1의 비컨이 끊기고 공유기 2의 비컨이 들린다. 기기는 이것으로 다른 셀에 들어왔음을 알아채고, 위의 가입 과정을 스스로 한다.

사용자가 걸을 때마다 "찾기"를 누를 수는 없으니, 이동을 지원하는 것은 수동 쪽이다. 휴대폰이 기지국을 옮겨 가는 것(핸드오프)도 같은 원리다([이동통신](/Hongs_Blog/studies/computer-communication/cellular-networks/)).

이동성을 꼭 무선 LAN이 풀어야 하는 것은 아니다. 휴대폰망이 풀어 주면 그 위는 신경 쓸 필요가 없고, 아래가 아무것도 안 해 주면 IP 같은 윗층이 풀 수도 있다. 기능을 어느 층에서 맡느냐는 정답이 하나로 정해져 있지 않다.

## 802.11 프레임

가입, 비컨, RTS/CTS, ACK처럼 무선 LAN은 데이터 말고도 주고받는 정보가 많다. 프로토콜이 하는 일은 모두 프레임 머리(헤더)에 자리가 있어야 한다. 헤더에 칸이 없으면 그 기능은 없는 것이다. 그래서 802.11 헤더는 이더넷보다 훨씬 복잡하다.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/74_wlan-mobility_fig1.svg" alt="그림" width="585" height="160" loading="lazy">

그림은 MAC 헤더와 그 뒤를 바이트 수와 함께 왼쪽부터 늘어놓은 것이다. 맨 앞 Frame Control 2바이트와 Duration 2바이트, 주소 세 칸 각 6바이트, 순서 번호 칸(Seq Ctl) 2바이트까지가 MAC 헤더 24바이트다. 그 뒤에 데이터(0~2,312바이트)와 오류 검사용 CRC(FCS) 4바이트가 붙는다[^s1]. 이 앞에는 수신기가 박자를 맞추는 동기 비트와 물리층 머리가 더 붙는다.

- **Frame Control.** 이 프레임이 무엇인지 적는다. 종류(Type)는 관리 프레임(Beacon, Probe, Association), 제어 프레임(RTS, CTS, ACK), 데이터 프레임 셋이고, 세부 종류(Subtype)가 그 안을 나눈다. 비트 하나짜리 칸들도 있다. 다시 보낸 프레임인지(Retry), 조각이 더 오는지(More Frag), 보내고 나서 절전 모드로 잠드는지(Pwr Mgmt) 등이다. 휴대 기기는 배터리가 중요해서, 쓰지 않을 때 잠들고 그동안 공유기가 데이터를 맡아 둔다.
- **Duration.** 이 교환이 끝날 때까지 채널을 얼마나 쓸지 적는다. CTS에 실리는 NAV가 이 칸이다([CSMA/CA와 RTS/CTS](/Hongs_Blog/studies/computer-communication/csma-ca/)).
- **주소 1~3.** 주소 하나는 이더넷과 같은 48비트(6바이트) MAC 주소다. 이더넷이 출발지와 목적지 두 칸만 쓰는 것과 달리, 802.11은 세 칸을 쓴다.

기능이 이만큼 많아서 무선 랜카드는 처음에 유선보다 훨씬 비쌌다. 하드웨어 기술이 발전하고 많이 만들어지면서 값이 내려갔다.

### 왜 주소가 셋인가

인프라 모드에서는 기기끼리 통신할 때도 늘 공유기를 거친다. 무선 구간 한 번만 보면 "이번에 받을 무선 기기"와 "이번에 보낸 무선 기기"가 필요하다. 그런데 공유기가 받은 프레임을 어디로 넘길지 알려면 "최종 목적지"도 있어야 한다. 그래서 칸이 하나 더 있다[^s2].

노트북 H1이 공유기(AP)를 거쳐 유선 쪽 라우터 R1에게 프레임을 보내는 경우를 보자.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/74_wlan-mobility_fig2.svg" alt="그림" width="585" height="241" loading="lazy">

왼쪽 무선 구간(파란 점선)에서 H1이 보내는 802.11 프레임은 주소 1에 이번에 받을 AP의 MAC 주소, 주소 2에 보낸 H1의 MAC 주소, 주소 3에 최종 목적지 R1의 MAC 주소를 적는다. 오른쪽 유선 구간(초록 실선)으로 넘어갈 때 AP는 이더넷 프레임을 새로 만든다. 802.11 프레임의 주소 3(R1)을 이더넷 목적지로, 주소 2(H1)를 이더넷 출발지로 옮긴다. R1이 보기에는 H1이 이더넷으로 바로 보낸 것처럼 보인다. AP는 중간에 끼어 프레임 모양만 바꿔 주는 다리(브리지) 노릇을 한다[^s2].

주소 칸에 무엇을 넣을지는 Frame Control의 두 비트가 정한다. ToDS는 "공유기 쪽(분배 시스템)으로 간다", FromDS는 "공유기 쪽에서 나온다"는 뜻이다[^s2].

| ToDS | FromDS | 상황 | 주소 1 | 주소 2 | 주소 3 |
|---|---|---|---|---|---|
| 0 | 0 | ad hoc, 기기끼리 바로 | 목적지 | 출발지 | BSSID(셀 이름) |
| 1 | 0 | 기기 → 공유기 | 공유기(BSSID) | 출발지 | 최종 목적지 |
| 0 | 1 | 공유기 → 기기 | 목적지 | 공유기(BSSID) | 처음 출발지 |
| 1 | 1 | 공유기 → 공유기(무선 중계) | 받는 공유기 | 보내는 공유기 | 최종 목적지 (주소 4에 처음 출발지) |

BSSID는 셀을 가리키는 이름으로, 인프라 모드에서는 공유기의 MAC 주소다. 어느 줄이든 규칙은 같다. 주소 1은 이번에 받을 무선 기기, 주소 2는 이번에 보낸 무선 기기다. 주소 3은 무선 구간 바깥쪽 끝이다. 네 번째 주소는 마지막 줄에서만 쓰여서 그림 1에서는 뺐다[^s2].

<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: MAC 헤더 24바이트(+FCS 28바이트), 그림 2의 주소 옮기기, 표의 네 줄에서 주소 1이 받는 무선 기기·주소 2가 보낸 무선 기기임, 카드 C3의 반대 방향 주소 — [74_wlan-mobility_plot.py](/Hongs_Blog/studies/computer-communication/code/74_wlan-mobility_plot/)</div>

</div>


## 연결

- 선수: [무선 LAN 구조](/Hongs_Blog/studies/computer-communication/wireless-lan/)(ad hoc과 인프라 모드, BSS), [CSMA/CA와 RTS/CTS](/Hongs_Blog/studies/computer-communication/csma-ca/)(Duration 칸에 들어가는 NAV, 제어 프레임)
- 관련: [MAC 주소와 이더넷 프레임](/Hongs_Blog/studies/computer-communication/ethernet-frame/)(48비트 주소와 두 칸짜리 이더넷 헤더), [이동통신](/Hongs_Blog/studies/computer-communication/cellular-networks/)(셀을 옮겨 가는 핸드오프), [캡슐화](/Hongs_Blog/studies/computer-communication/encapsulation/)(층마다 붙는 머리)
- 다음: 공유기처럼 링크 계층에서 프레임을 넘겨 주는 장치는 [브리지와 확장 LAN](/Hongs_Blog/studies/computer-communication/bridge-extended-lan/)에서 다룬다.

## 확인 문제

<details markdown="1"><summary markdown="span"><b>C1</b> 기기가 새 공유기에 가입할 때 오가는 프레임 네 개를 순서대로 쓰고, 각각 누가 누구에게 보내는지 쓰라. 걸어가는 기기는 다른 셀에 들어온 것을 무엇으로 알아채는가?</summary>


**답:** Probe(기기 → 모두), ProbeResponse(받은 공유기 모두 → 기기), AssociationRequest(기기 → 고른 공유기 하나), AssociationResponse(그 공유기 → 기기). 공유기들이 주기적으로 보내는 Beacon으로 알아챈다. 듣던 공유기의 Beacon이 끊기고 새 공유기의 Beacon이 들리면 옮겨 간 것이다.<br>
**흔한 오답:** AssociationRequest도 모두에게 뿌린다고 쓰는 것. 가입 신청은 고른 공유기 하나에게만 보낸다.

</details>

<details markdown="1"><summary markdown="span"><b>C2</b> 이더넷 프레임은 주소가 두 칸인데 인프라 모드의 802.11 데이터 프레임은 왜 세 칸이 필요한가?</summary>


**답:** 기기의 프레임은 늘 공유기를 거친다. 무선 구간에서 받을 기기(공유기)와 보낸 기기를 적는 데 두 칸을 쓴다. 공유기가 그 프레임을 어디로 넘길지 알려면 최종 목적지(또는 처음 출발지)를 적을 칸이 하나 더 있어야 한다.<br>
**이유:** 공유기는 프레임을 받는 쪽이면서 동시에 중계하는 쪽이라, 이번 구간의 양 끝과 전체의 끝이 다르다.

</details>

<details markdown="1"><summary markdown="span"><b>C3</b> 유선 쪽 라우터 R1이 노트북 H1에게 프레임을 보냈다. 공유기 AP가 이것을 받아 무선으로 H1에게 내보낼 때, 802.11 프레임의 ToDS·FromDS 비트와 주소 1·2·3에는 각각 무엇이 들어가는가?</summary>


**답:** ToDS = 0, FromDS = 1. 주소 1 = H1의 MAC 주소, 주소 2 = AP의 MAC 주소(BSSID), 주소 3 = R1의 MAC 주소.<br>
**이유:** 주소 1은 이번에 받을 무선 기기(H1), 주소 2는 이번에 무선으로 보낸 기기(AP)다. 주소 3에는 무선 구간 바깥의 처음 출발지(R1)를 적어, H1이 누가 보낸 것인지 알게 한다.

</details>

[^s1]: [74_wlan-mobility_plot.py](/Hongs_Blog/studies/computer-communication/code/74_wlan-mobility_plot/)가 그렸다.
[^s2]: Kurose & Ross, *Computer Networking* 7.3.3절(802.11 프레임의 주소 칸)과 IEEE 802.11 표준의 주소 규칙을 따랐다.
{% endraw %}
