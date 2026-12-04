---
layout: "note"
title: "무선 LAN 구조"
display_title: "무선 LAN 구조 (Wireless LAN, IEEE 802.11)"
kind: "concept"
kind_label: "모델"
num: "69"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
aliases: ["Wireless LAN", "WLAN", "IEEE 802.11", "Wi-Fi", "와이파이", "BSS", "Basic Service Set", "AP", "Access Point", "인프라 모드", "Infrastructure Mode", "애드혹 모드", "Ad hoc Mode", "ISM 대역", "ISM Band", "Wi-Fi Direct"]
description: "무선 LAN(와이파이)은 건물이나 집 안의 컴퓨터들을 선 대신 전파로 잇는 망이다. 보통은 공유기에 든 기지국(AP)을 가운데 두고 기기들이 그 둘레에 모이며, 바로 옆 기기에 보낼 때도 꼭 AP를 거친다. 누구나 허가 없이 쓰는 주파수를 쓰기 때문에 블루투스나 전자레인지와 늘 섞…"
prev_url: "/studies/computer-communication/token-ring/"
prev_title: "토큰링과 FDDI"
next_url: "/studies/computer-communication/spread-spectrum/"
next_title: "확산 스펙트럼"
math: true
mermaid: false
code_count: 1
code_files: [{"t": "69_wireless-lan_plot.py", "u": "/studies/computer-communication/code/69_wireless-lan_plot/", "r": "그림 생성"}]
permalink: "/studies/computer-communication/wireless-lan/"
---
{% raw %}
<div class="callout callout-summary" markdown="1">
<div class="callout-title callout-title--default" markdown="span">요약</div>

무선 LAN(와이파이)은 건물이나 집 안의 컴퓨터들을 선 대신 전파로 잇는 망이다. 보통은 공유기에 든 기지국(AP)을 가운데 두고 기기들이 그 둘레에 모이며, 바로 옆 기기에 보낼 때도 꼭 AP를 거친다. 누구나 허가 없이 쓰는 주파수를 쓰기 때문에 블루투스나 전자레인지와 늘 섞이고, 그래서 남을 덜 방해하는 방식으로 보내야 한다. 광고하는 최고 속도는 가깝고 가로막는 것이 없을 때만 나온다.

</div>


## 예시로 보기

이더넷은 선을 꽂아야 쓸 수 있다. 노트북이나 휴대폰을 들고 방을 옮길 때마다 선을 꽂을 수는 없다. 그래서 유선 LAN이 하던 일을 전파로 하는 무선 LAN이 나왔다. 처음에는 유선 LAN을 10년쯤 뒤에서 따라갔지만, 들고 다니는 기기가 많아진 뒤로는 무선이 유선을 앞서 나간다.

유선 LAN을 상품 이름 "이더넷"과 표준 번호 "802.3"으로 함께 부르듯, 무선 LAN도 상품 이름 "와이파이(Wi-Fi)"와 표준 번호 "802.11"로 부른다. 802는 LAN 표준 묶음이고, 뒤의 3이 유선, 11이 무선이다. 표준이 새로 나올 때마다 뒤에 알파벳을 붙인다(b, g, n, …, ac, ax, be). 와이파이 6은 802.11ax쯤, 와이파이 7은 802.11be쯤이다.

| 표준 | 최고 속도 | 쓰는 주파수 |
|---|---|---|
| 802.11 (첫 판) | 1 또는 2 Mbps | 2.4 GHz |
| 802.11b | 11 Mbps | 2.4 GHz |
| 802.11g / 802.11a | 54 Mbps | 2.4 GHz / 5 GHz |
| 802.11n | 300 Mbps | 2.4·5 GHz |
| 802.11ax (와이파이 6) | 1 Gbps 이상 | 2.4·5 GHz (와이파이 6E는 6 GHz도) |
| 802.11be (와이파이 7) | 10 Gbps 이상 | 2.4·5·6 GHz |

표의 속도는 기기가 AP 바로 옆에 있고 가로막는 것이 없을 때의 값이다. 유선 1 Gbps는 케이블 안에서 남의 방해를 받지 않아 늘 1 Gbps 가까이 나온다. 무선은 사람이 지나가거나 기기를 들고 움직이면 신호가 나빠진다. 그래서 와이파이는 신호가 나빠지면 속도를 내리고 좋아지면 올린다. 옛 표준과도 계속 통한다. 와이파이 7 기기도 11 Mbps짜리 802.11b 기기와 말할 수 있다[^s1].

## 주파수: 누구나 쓰는 대역

전파는 아무 주파수나 쓸 수 없다. TV, 이동통신 회사처럼 주인이 정해진 주파수가 대부분이다. 그 사이사이에 나라가 "허가 없이 누구나 쓰라"고 떼어 둔 공용 대역(public band)이 있다. 그중 원래 산업·과학·의료 기기용으로 떼어 둔 것을 ISM(Industrial, Scientific, Medical) 대역이라 부른다. 전자레인지가 음식을 데우는 2.45 GHz가 대표적이다.

| 대역 | 가운데 주파수 |
|---|---|
| 433.05~434.79 MHz | 433.92 MHz |
| 902~928 MHz | 915 MHz |
| 2.4~2.5 GHz | 2.45 GHz |

와이파이는 2.4 GHz에서 시작했다. 이곳이 붐비자 5 GHz를 더 썼고, 최신 와이파이 6·7은 6 GHz까지 쓴다. 주파수가 높을수록 한 번에 실어 나를 수 있는 양이 늘어 빠르다. 대신 빛에 가까워져 벽 하나만 있어도 잘 통하지 않는다([신호와 변조](/Hongs_Blog/studies/computer-communication/signal-and-modulation/)). 그래서 요즘 와이파이는 "방 하나, 가까운 거리"를 목표로 빠른 속도를 내고, 멀어지면 낮은 주파수와 낮은 속도로 내려간다[^s2].

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/69_wireless-lan_fig1.svg" alt="그림" width="720" height="355" loading="lazy">

그림은 2.4 GHz 대역(2,400~2,483.5 MHz)을 와이파이와 블루투스가 어떻게 나눠 쓰는지 보여 준다. 위쪽에서 와이파이 채널 1~11은 가운데가 5 MHz씩 떨어져 있는데 한 채널의 폭은 약 22 MHz다. 그래서 이웃 채널끼리 크게 겹친다. 굵게 칠한 1(2,412 MHz), 6(2,437 MHz), 11(2,462 MHz)만 서로 겹치지 않는다. 아래쪽에서 블루투스는 같은 대역을 1 MHz짜리 채널 79개로 잘게 나눈다[^s3].

공용 대역에는 법으로 정한 주인이 없다. 내 와이파이가 쓰는 자리를 블루투스 이어폰, 옆집 와이파이, 전자레인지가 같이 쓴다. 아무 규칙 없이 저마다 세게 보내면 서로 방해해서 아무도 못 쓰는 대역이 된다. 그래서 공용 대역을 쓰는 기술은 "남을 오래 방해하지 않게 보내라"는 기술적 제약을 지켜야 한다. 그 방법이 [확산 스펙트럼](/Hongs_Blog/studies/computer-communication/spread-spectrum/)이다.

와이파이가 유독 느리면 아래위층이 같은 채널을 쓰고 있을 수 있다. 같은 채널이라도 통신은 되지만 서로 방해가 늘어 속도가 떨어진다. 이럴 때 공유기 채널을 1, 6, 11 가운데 다른 것으로 옮겨 본다.

## 망을 짜는 두 방식

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/69_wireless-lan_fig2.svg" alt="그림" width="578" height="326" loading="lazy">

그림 왼쪽은 인프라 모드, 오른쪽은 애드혹 모드다. 왼쪽에서 주황 삼각형이 AP, 파란 네모가 무선 기기, 초록 점선 원이 AP 하나가 닿는 범위(BSS)다. AP는 위쪽의 유선 스위치·라우터를 거쳐 인터넷에 이어진다. 보라 화살표는 같은 원 안의 가가 나에게 보낼 때도 AP를 거치는 길이다. 오른쪽에는 AP가 없고 기기끼리 점선으로 직접 이어진다[^s4].

### 인프라 모드

휴대폰은 기지국을 거쳐 통화한다. 기지국 하나가 닿는 지역을 셀(cell)이라 부른다([이동통신](/Hongs_Blog/studies/computer-communication/cellular-networks/)). 무선 LAN도 같다. 기지국 노릇을 하는 장치를 AP(access point, 접속점)라 부르고, AP 하나와 거기 붙은 기기들의 묶음을 BSS(Basic Service Set)라 부른다. 셀과 거의 같은 뜻이다. 예를 들어 1층과 2층에 AP가 하나씩 있으면 BSS도 둘이다. 집 공유기 안에도 AP가 들어 있다.

인프라 모드에서는 모든 통신이 AP를 거친다. 인터넷으로 나갈 때는 물론이고, 같은 BSS 안의 바로 옆 기기에 보낼 때도 기기 → AP → 기기로 간다. 휴대폰이 옆 사람에게 전화할 때도 기지국을 거치는 것과 같다.

와이파이 목록에 뜨는 이름은 AP가 "여기 이 망이 있다"고 알리는 이름(SSID)이다. 그 이름을 골라 접속하면 그 AP의 BSS에 들어간다[^s5].

### 애드혹 모드

AP가 없는 곳에서도 무선 기기끼리 바로 통신할 수 있다. 그때그때 즉석으로 잇는다는 뜻에서 애드혹(ad hoc) 모드라 부른다. 받쳐 주는 시설(인프라)이 없는 경우다. 평소에는 거의 쓰지 않지만, 사고 현장이나 외딴곳처럼 AP가 없을 때를 대비해 802.11에 들어 있다.

### 와이파이 다이렉트

요즘은 프린터나 센서처럼 와이파이를 품은 기기가 많다. 이런 기기에는 키보드가 없어 망 이름이나 암호를 칠 수 없다. 와이파이 다이렉트(Wi-Fi Direct)는 옆에 있는 두 기기를 AP 없이 1대 1로 잇는 방식이다. 애드혹처럼 여러 기기를 잇는 일반적인 연결은 포기하고, 예를 들어 노트북이 프린터에 와이파이 설정을 넘겨 주는 정도의 간단한 일에 쓴다. IEEE 802.11 표준이 아니라 업계 단체(Wi-Fi Alliance)가 정한 방식이다[^s5].

## 활용

- **집 공유기.** 공유기 하나에 AP, 스위치, 라우터가 함께 들어 있다. 노트북과 휴대폰이 한 BSS에 모이고, 둘 사이 통신도 공유기를 거친다.
- **채널 고르기.** 2.4 GHz에서는 1, 6, 11번처럼 서로 안 겹치는 채널을 고른다.
- **흔한 실수.** 인프라 모드에서 같은 BSS 안의 두 기기가 직접 주고받는다고 그리는 것. 광고 속도를 언제나 나오는 속도로 보는 것.
- 같은 공용 대역을 나눠 쓰는 방법은 [확산 스펙트럼](/Hongs_Blog/studies/computer-communication/spread-spectrum/), 여러 기기가 한 채널을 번갈아 쓰는 규칙은 [CSMA/CA와 RTS/CTS](/Hongs_Blog/studies/computer-communication/csma-ca/), BSS 사이를 옮겨 다니는 일은 [무선 LAN 이동성과 프레임](/Hongs_Blog/studies/computer-communication/wlan-mobility/)에서 다룬다.

<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 채널 $$k$$의 가운데 $$2{,}412 + 5(k-1)$$ MHz, 1·6·11이 서로 안 겹치고 1~11에서 서로 안 겹치는 채널은 많아야 3개, 채널 1과 11이 대역 안에 들어감, 블루투스 마지막 채널 2,480 MHz — [69_wireless-lan_plot.py](/Hongs_Blog/studies/computer-communication/code/69_wireless-lan_plot/)</div>

</div>


## 연결

- 선수: [무선 링크](/Hongs_Blog/studies/computer-communication/wireless-links/)(공용 대역의 단거리 무선통신), [다중 접근 링크](/Hongs_Blog/studies/computer-communication/multiple-access-link/)
- 관련: [이동통신](/Hongs_Blog/studies/computer-communication/cellular-networks/)(기지국과 셀 ↔ AP와 BSS), [신호와 변조](/Hongs_Blog/studies/computer-communication/signal-and-modulation/)(주파수가 높을수록 장애물에 약함)
- 다음: [확산 스펙트럼](/Hongs_Blog/studies/computer-communication/spread-spectrum/), [숨은 노드와 노출 노드](/Hongs_Blog/studies/computer-communication/hidden-exposed-node/)

## 확인 문제

<details markdown="1"><summary markdown="span"><b>C1</b> 같은 방에서 노트북 가와 나가 파일을 주고받는다. 인프라 모드라면 프레임은 어떤 길로 가나? 애드혹 모드라면?</summary>


**답:** 인프라 모드에서는 가 → AP → 나로 간다. 둘이 같은 BSS 안에 바로 옆에 있어도 AP를 거친다. 애드혹 모드에서는 AP가 없으니 가 → 나로 바로 간다.<br>
**흔한 오답:** "같은 BSS 안이면 직접 보낸다." 휴대폰이 옆 사람에게 걸어도 기지국을 거치듯, 인프라 모드의 모든 통신은 AP를 거친다.

</details>

<details markdown="1"><summary markdown="span"><b>C2</b> 2.4 GHz 대역에는 채널이 11개나 있는데, 가까운 공유기끼리 1, 6, 11번만 나눠 쓰라고 하는 이유는?</summary>


**답:** 채널의 가운데는 5 MHz씩 떨어져 있는데 한 채널은 약 22 MHz를 차지한다. 그래서 번호가 5 미만으로 차이 나는 채널끼리는 주파수가 겹쳐 서로 방해한다. 1(2,412), 6(2,437), 11(2,462 MHz)은 가운데가 25 MHz씩 떨어져 겹치지 않는다. 1~11 안에서 서로 안 겹치는 채널은 셋이 최대다.

</details>

<details markdown="1"><summary markdown="span"><b>C3</b> 2.4 GHz ISM 대역은 누구나 허가 없이 쓸 수 있다. 그런데도 와이파이와 블루투스가 아무렇게나 보내면 안 되는 이유는?</summary>


**답:** 주인이 없으니 여러 기기가 같은 자리를 동시에 쓴다. 저마다 한 주파수에 세게, 오래 보내면 겹친 기기끼리 계속 방해해 대역 전체를 아무도 못 쓰게 된다. 그래서 법적 허가는 필요 없어도 "남을 오래 방해하지 말라"는 기술적 제약(확산 스펙트럼)을 지켜야 한다.<br>
**흔한 오답:** "허가가 없으니 규칙도 없다." 법적 규제가 없는 것과 기술적 규칙이 없는 것은 다르다.

</details>

[^s1]: IEEE 802.11 각 개정판의 대역(b·g는 2.4 GHz, a는 5 GHz, n은 2.4·5 GHz, ax는 6E 판에서, be는 처음부터 6 GHz까지)을 넣었다.
[^s2]: 5 GHz와 6 GHz 대역 가운데 와이파이가 쓰는 부분은 대부분 ISM이라는 이름 대신 "면허 없이 쓰는 대역"(미국의 U-NII 등)으로 따로 정해져 있다. 허가 없이 같이 쓴다는 성질은 같다.
[^s3]: [69_wireless-lan_plot.py](/Hongs_Blog/studies/computer-communication/code/69_wireless-lan_plot/)가 그렸고, 채널 가운데 주파수 식과 겹침 조건을 같은 코드로 확인했다.
[^s4]: [69_wireless-lan_plot.py](/Hongs_Blog/studies/computer-communication/code/69_wireless-lan_plot/)가 그렸다.
[^s5]: 정확히는 SSID는 망 이름이고, 여러 AP가 같은 SSID를 쓸 수 있다.
{% endraw %}
