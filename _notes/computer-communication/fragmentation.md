---
layout: "note"
title: "단편화와 재조립"
display_title: "단편화와 재조립 (Fragmentation and Reassembly)"
kind: "concept"
kind_label: "기법"
num: "89"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
aliases: ["Fragmentation and Reassembly", "Fragmentation", "Reassembly", "단편화", "재조립", "분할", "재단편화", "Refragmentation", "MTU", "Maximum Transmission Unit", "MF", "More Fragments", "Fragment Offset", "Path MTU"]
description: "네트워크마다 한 번에 실어 보낼 수 있는 패킷의 최대 크기가 다르다. 큰 패킷이 가다가 좁은 네트워크를 만나면, 그 앞의 라우터가 패킷을 몇 조각으로 잘라 보낸다(단편화). 조각 하나하나는 온전한 패킷처럼 따로 길을 가고, 다시 붙이는 일(재조립)은 최종 목적지에서만 한다. 중간에…"
prev_url: "/studies/computer-communication/ip-header/"
prev_title: "IP 패킷 헤더"
next_url: "/studies/computer-communication/ip-address/"
next_title: "IP 주소와 클래스"
math: true
mermaid: false
code_count: 2
code_files: [{"t": "89_fragmentation_plot.py", "u": "/studies/computer-communication/code/89_fragmentation_plot/", "r": "그림 생성"}, {"t": "89_fragmentation_verify.py", "u": "/studies/computer-communication/code/89_fragmentation_verify/", "r": "검증"}]
permalink: "/studies/computer-communication/fragmentation/"
---
{% raw %}
<div class="callout callout-summary" markdown="1">
<div class="callout-title callout-title--default" markdown="span">요약</div>

네트워크마다 한 번에 실어 보낼 수 있는 패킷의 최대 크기가 다르다. 큰 패킷이 가다가 좁은 네트워크를 만나면, 그 앞의 라우터가 패킷을 몇 조각으로 잘라 보낸다(단편화). 조각 하나하나는 온전한 패킷처럼 따로 길을 가고, 다시 붙이는 일(재조립)은 최종 목적지에서만 한다. 중간에 넓은 길을 다시 만나도 붙이지 않아 조금 손해를 보지만, 그 대신 조각들이 서로 매이지 않는다. 조각이 하나라도 사라지면 원래 패킷 전체를 잃은 것으로 친다.

</div>


## 예시로 보기

인터넷은 서로 다른 네트워크를 잇는다. 그런데 네트워크마다 패킷 하나의 최대 크기(MTU, Maximum Transmission Unit)가 다르다. 이더넷은 매체를 공평하게 나눠 쓰려고 1,500바이트로 제한하고, ATM은 음성을 빨리 나르려고 53바이트 고정 크기를 쓴다. 보내는 쪽은 데이터가 많으면 MTU를 꽉 채워 보낸다. 패킷을 처리할 때마다 헤더를 읽고 인터럽트를 처리하는 비용이 드니, 작게 여러 번보다 크게 한 번이 낫기 때문이다. 이렇게 크게 만든 패킷이 가는 길에 MTU가 작은 네트워크를 만나면 그대로는 지나갈 수 없다.

예를 하나 따라간다. H1이 H8에게 데이터 1,400바이트를 실은 IP 패킷을 보낸다. IP 헤더 20바이트를 더하면 패킷은 1,420바이트다[^s1].

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/89_fragmentation_fig1.svg" alt="그림" width="585" height="255" loading="lazy">

그림은 왼쪽 H1에서 오른쪽 H8까지의 길이다. 위의 숫자가 구간마다의 MTU이고, 아래 상자가 그 구간을 지나는 패킷이다. 앞의 초록 칸은 그 네트워크의 헤더, 보라 칸은 IP 헤더, 괄호 안은 IP 데이터의 바이트 수다[^s2].

1. *H1 → R1 → R2.* 두 구간의 MTU가 1,500이다. 1,420바이트 패킷이 그대로 지나간다. 네트워크 헤더만 이더넷에서 FDDI로 바뀐다.
2. *R2에서 자르기.* 다음 구간(점대점 PPP)의 MTU는 532다. $$1{,}420 > 532$$라 지나갈 수 없어 R2가 자른다. 조각마다 IP 헤더 20바이트가 따로 붙으니 데이터는 조각당 $$532 - 20 = 512$$바이트까지 실을 수 있다. 1,400바이트를 512, 512, 376으로 나눈다.
3. *R3 → H8.* 다시 MTU 1,500 구간이다. 세 조각을 하나로 붙이면 한 번에 지나갈 수 있지만, R3는 붙이지 않고 세 조각을 따로 넘긴다.
4. *H8에서 붙이기.* 세 조각이 다 닿으면 H8이 원래 1,400바이트로 맞춘다.

받는 H8은 세 조각을 어떻게 원래 순서대로 붙일까? 흩어진 원고를 다시 묶을 때 "1장-1쪽, 1장-2쪽"처럼 소속과 소속 안의 위치를 적어 두는 것과 같다. IP 헤더의 둘째 줄 세 칸이 그 일을 한다([IP 패킷 헤더](/Hongs_Blog/studies/computer-communication/ip-header/)).

- **Ident(식별 번호).** 원래 패킷마다 붙는 번호다. 같은 패킷에서 나온 조각은 모두 같은 번호 x를 갖는다. 받는 쪽은 이 번호로 조각을 모은다.
- **Offset(오프셋).** 이 조각의 데이터가 원래 데이터의 몇 번째 바이트부터인지 적는다. 단, 칸에는 바이트 위치를 8로 나눈 값을 넣는다.
- **MF 비트(More Fragments).** Flags 칸의 한 비트다. 1이면 "내 뒤에 조각이 더 있다", 0이면 "내가 마지막이다".

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/89_fragmentation_fig2.svg" alt="그림" width="585" height="211" loading="lazy">

그림 위쪽 회색 띠가 원래 데이터 1,400바이트다. 아래 세 칸이 조각이고, 각 칸 아래에 그 조각이 시작하는 바이트 위치와 Offset 칸에 들어가는 값이 적혀 있다. 왼쪽부터 바이트 0·512·1,024에서 시작하므로 Offset 칸은 0, 64, 128이다. 앞의 두 조각은 뒤에 조각이 더 있어 MF가 1이고, 마지막 조각만 0이다[^s2].



## 정의

### 언제, 어디서 자르고 붙이나

IPv4는 네 가지를 정해 두었다.

1. **필요할 때만 자른다.** 패킷이 다음 네트워크의 MTU보다 클 때만, 그 앞의 라우터가 자른다. 보내는 호스트가 미리 잘라 보내는 것은 피한다. 갈 수 있을 때까지 큰 채로 가는 편이 효율이 좋기 때문이다.
2. **조각은 그 자체로 온전한 데이터그램이다.** 조각마다 주소를 포함한 헤더를 모두 갖고, 원래 패킷과 같은 대우를 받는다. 그래서 조각마다 다른 길로 가도 된다.
3. **다시 잘라도 된다(재단편화).** 조각이 다른 길에서 더 좁은 네트워크를 만나면 또 자른다.
4. **붙이는 일은 목적지까지 미룬다.** 조각이 하나라도 오지 않으면 재조립할 수 없고, 원래 패킷은 잃은 것이 된다.

중간에 넓은 길을 만나면 붙여서 보내는 편이 빠르다. 그런데도 붙이지 않는 까닭은 2번 때문이다. R3에서 붙이려면 세 조각이 모두 R3를 지나야 한다. 데이터그램은 패킷마다 길을 따로 고르는 덕분에 고장 난 길을 돌아갈 수 있는데, 붙이기를 위해 "같은 곳을 지나야 한다"는 조건을 달면 그 장점을 잃는다. 얻는 속도보다 잃는 융통성이 더 크다고 보고, 재조립은 받는 쪽만 하게 했다.

### 자르는 규칙

<div class="callout callout-theorem" markdown="1">
<div class="callout-title" markdown="span">조각 만들기</div>

헤더가 $$h$$바이트이고 데이터가 $$d$$바이트인 데이터그램이 MTU가 $$M$$바이트인 링크를 만나면, $$h + d \le M$$일 때는 자르지 않는다. $$h + d > M$$이면 마지막이 아닌 조각에 데이터를

$$r = \left\lfloor \frac{M - h}{8} \right\rfloor \times 8$$

바이트씩 싣는다.
- $$\lfloor x \rfloor$$: $$x$$를 넘지 않는 가장 큰 정수. $$r$$은 "헤더를 뺀 자리에 들어가는 8의 배수 중 가장 큰 것"이다.
- 조각 수는 $$k = \lceil d / r \rceil$$이다($$\lceil x \rceil$$은 $$x$$ 이상인 가장 작은 정수). 마지막 조각에는 남은 $$d - (k-1)r$$바이트가 실린다.
- $$i$$번째 조각($$i = 0, 1, \dots, k-1$$)의 Offset 칸은 (원래 Offset) $$+ i \cdot r / 8$$이다.
- MF는 마지막 조각만 원래 패킷의 MF를 물려받고, 나머지는 1이다.
- 조각마다 Total Length $$= h +$$ (그 조각의 데이터 바이트 수). Ident는 모두 원래 값 그대로다.

</div>


왜 8의 배수로 내릴까? Offset 칸이 8바이트 단위라, 다음 조각의 시작 위치가 8의 배수여야 칸에 적을 수 있다. 위 예는 $$M = 532$$, $$h = 20$$이라 $$r = \lfloor 512 / 8 \rfloor \times 8 = 512$$이고, $$k = \lceil 1{,}400 / 512 \rceil = 3$$이다. Offset은 $$0$$, $$512/8 = 64$$, $$1{,}024/8 = 128$$이다.

$$M = 512$$였다면 $$512 - 20 = 492$$인데 492는 8의 배수가 아니다. 그래서 $$r = 488$$로 내린다[^s3].

### 붙이는 규칙

받는 쪽 IP는 조각을 다음과 같이 붙인다[^s4].

```text
reassemble(조각들):                    # 같은 Ident(그리고 같은 출발지·목적지·프로토콜)의 조각들
    end ← 알 수 없음
    for 조각 f in 도착하는 대로:
        f의 데이터를 버퍼의 (f.Offset × 8)번째 바이트부터 넣는다
        if f.MF = 0:  end ← f.Offset × 8 + f의 데이터 길이     # 원래 데이터의 전체 길이
        if end를 알고, 0부터 end까지 빈 곳이 없으면:
            return 버퍼[0 : end]                                # 재조립 끝
    (제한 시간 안에 끝나지 않으면 모은 조각을 모두 버린다)
```

조각이 몇 개로 나뉘었는지 받는 쪽은 모른다. 중간에 다시 잘렸을 수도 있다. 그래서 반복이 필요하고, 반복에는 끝낼 조건이 필요하다. 그 조건을 알려 주는 것이 MF = 0인 조각이다. 이 조각의 Offset과 길이로 원래 데이터의 끝 위치를 알게 되고, 그 앞이 다 차면 끝난다.

왜 조각에 1, 2, 3 같은 순서 번호를 붙이지 않고 Offset을 쓸까? 순서 번호는 다시 잘릴 때 무너진다. 2번 조각이 또 셋으로 잘리면 "2-1, 2-2, 2-3"처럼 번호 칸이 계속 늘어야 한다. Offset은 바이트 위치라서, 몇 번을 다시 잘라도 새 조각의 위치를 같은 칸 하나에 적을 수 있다. 순서가 뒤바뀌어 도착해도, 받는 쪽은 Offset을 보고 그 조각을 버퍼의 제자리에 바로 넣는다.

## 스스로 설명해 보기

1. "R2는 조각당 데이터를 512바이트까지 싣는다"
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   조각마다 IP 헤더 20바이트가 따로 붙는다. MTU 532에서 20을 빼면 512이고, 512는 8의 배수라 그대로 쓴다.
   </details>
2. "세 번째 조각의 Offset 칸은 128이다"
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   앞의 두 조각이 512바이트씩, 모두 1,024바이트를 실었다. 세 번째 조각은 바이트 1,024부터이고, 칸은 8바이트 단위라 $$1{,}024 / 8 = 128$$이다.
   </details>
3. "MF = 0인 조각을 받으면 원래 데이터의 길이를 안다"
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   MF = 0은 마지막 조각이다. 마지막 조각이 끝나는 자리가 원래 데이터의 끝이니, 길이는 $$\text{Offset} \times 8 + (\text{그 조각의 데이터 길이}) = 128 \times 8 + 376 = 1{,}400$$이다.
   </details>

- 핵심 아이디어는?
  <details class="inline-fold" markdown="1"><summary markdown="span">답</summary>
  조각마다 "어느 패킷 소속인지(Ident), 그 안 어디인지(Offset), 마지막인지(MF)"를 적어 두면, 조각이 어떤 길로 어떤 순서로 와도 받는 쪽 혼자 원래대로 맞출 수 있다.
  </details>
- 같은 방법을 쓸 수 있는 다른 상황은?
  <details class="inline-fold" markdown="1"><summary markdown="span">답</summary>
  큰 파일을 여러 덩어리로 나눠 받는 다운로드(바이트 범위로 위치를 적음), TCP가 바이트 번호로 순서를 맞추는 것.
  </details>

## 예제

**예제 1 · 다시 잘리는 조각.** 위 예의 두 번째 조각(데이터 512바이트, Offset 64, MF 1)이 다른 길에서 MTU 300인 링크를 만난다[^s3].

1. *실을 수 있는 양:* $$300 - 20 = 280$$, 280은 8의 배수다. $$r = 280$$.
2. *나누기:* 512를 280과 232로 나눈다.
3. *Offset:* 첫 조각은 원래 위치 그대로 64. 둘째 조각은 $$64 + 280/8 = 64 + 35 = 99$$다. 바이트로는 792다.
4. *MF:* 둘 다 1이다. 둘째 조각이 이 조각의 끝이긴 하지만, 원래 패킷에서는 뒤에 세 번째 조각(Offset 128)이 남아 있기 때문이다.

받는 H8은 Offset 0, 64, 99, 128의 네 조각을 받아 바이트 0~511, 512~791, 792~1,023, 1,024~1,399에 넣는다. 빈 곳이 없으니 1,400바이트로 맞춘다.

**경계 사례.** 패킷이 MTU 이하면 자르지 않는다. 데이터가 $$r$$의 배수가 아니어도 상관없다. 마지막 조각만 작아질 뿐이다. 13비트 Offset은 바이트 위치 $$8{,}191 \times 8 = 65{,}528$$까지 가리킨다. 데이터그램 전체가 65,535바이트를 넘지 않으니 데이터 안의 어느 위치든 칸에 적을 수 있다[^s3].

**규칙을 하나씩 빼면.**
- MF가 없으면: 받는 쪽은 Offset 0과 64 조각을 받고도 그것이 전부인지, 뒤에 더 오는지 알 수 없다. 반복을 끝낼 수 없다.
- Ident가 없으면: 같은 목적지로 가는 두 패킷의 조각이 섞여 도착할 때, 어느 조각이 어느 패킷 것인지 가를 수 없다.
- 조각 하나가 사라지면: 남은 조각만으로는 빈 곳이 메워지지 않는다. 재조립은 실패하고 원래 패킷 전체를 잃는다. 검증 코드에서 세 조각 중 어느 하나를 빼도 재조립이 실패한다.

<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 예의 조각(512·512·376, Offset 0·64·128, MF 1·1·0, Total Length 532·532·396), MTU 512일 때의 조각(488·488·424), 재단편화(280·232, Offset 64·99, 둘 다 MF 1), 조각 하나가 빠지면 재조립 실패, 무작위 데이터 크기·경로 MTU·도착 순서 3,000가지에서 목적지가 원래 데이터를 그대로 맞춤, 카드 C1·C5 — [89_fragmentation_verify.py](/Hongs_Blog/studies/computer-communication/code/89_fragmentation_verify/). 그림의 값은 [89_fragmentation_plot.py](/Hongs_Blog/studies/computer-communication/code/89_fragmentation_plot/)에서 확인했다. 자르는 규칙의 식은 위 정의에서 바로 나오고, 재조립의 정확성은 실험으로 확인했다.</div>

</div>


## 활용

- **이 기법을 알아보는 신호.** "MTU", "1,500바이트 패킷이 576 링크를 지나면", "Offset 값은?", "조각 몇 개", "재조립은 어디서"가 나오는 문제다. ① $$r$$을 구하고 ② 데이터를 나누고 ③ Offset·MF·Total Length를 표로 채운다.
- **대표 문제 1.** 데이터그램 하나와 경로의 MTU들이 주어질 때, 구간마다 지나는 조각과 헤더 값을 표로 쓰기. 연습: [단편화 예제 사다리](/Hongs_Blog/studies/computer-communication/fragmentation-ladder/)
- **대표 문제 2.** 받는 쪽에 조각 몇 개가 도착했을 때, 원래 길이와 빠진 부분을 알아내기.
- **실제 쓰임.** 단편화는 라우터의 일을 늘린다. 요즘은 링크보다 라우터가 병목이라, IPv6에서는 라우터가 자르지 않고 보내는 쪽이 경로의 가장 작은 MTU(Path MTU)를 알아내 미리 잘라 보낸다. IPv4에서도 헤더의 DF 비트("자르지 말라")와 [ICMP](/Hongs_Blog/studies/computer-communication/icmp/) 오류 메시지로 경로 MTU를 찾는다(RFC 1191)[^s5].
- **흔한 실수.** Offset 칸에 바이트 위치를 그대로 적는 것. 조각의 데이터 크기를 MTU 그대로 잡는 것(헤더 20바이트를 빼야 한다). $$r$$을 8의 배수로 내리지 않는 것. 다시 자른 조각의 마지막 MF를 0으로 적는 것[^s3].

## 연결

- 선수: [IP 패킷 헤더](/Hongs_Blog/studies/computer-communication/ip-header/)(Ident, Flags, Offset 칸), [인터넷과 IP 서비스 모델](/Hongs_Blog/studies/computer-communication/internet-service-model/)(최선 노력: 조각이 사라질 수 있다)
- 관련: [데이터그램](/Hongs_Blog/studies/computer-communication/datagram/)(조각도 독립된 데이터그램), [MAC 주소와 이더넷 프레임](/Hongs_Blog/studies/computer-communication/ethernet-frame/)(이더넷 MTU 1,500의 출처), [전달 과정에서 바뀌는 주소](/Hongs_Blog/studies/computer-communication/address-change-in-forwarding/)(자를 때 바뀌는 헤더 칸)
- 비슷한 구조: [ARQ와 순서 번호](/Hongs_Blog/studies/computer-communication/arq-sequence-number/)는 프레임마다 번호를 붙이고, 단편화는 바이트 위치를 붙인다. 둘 다 받는 쪽이 순서를 맞추려고 쓰는 표시다.

## 자주 하는 오해

<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"넓은 네트워크를 다시 만나면 라우터가 조각을 합쳐 보낸다"</div>

틀렸다. 자를 때 라우터가 했으니 붙일 때도 라우터가 할 것 같고, 그 편이 빠르기도 하다. 실제로 IPv4 라우터는 조각을 붙이지 않는다. 위 예에서 R3 뒤의 구간은 MTU 1,500인데도 세 조각이 따로 간다. 중간에서 붙이려면 모든 조각이 같은 라우터를 지나야 하는데, 데이터그램은 조각마다 길이 다를 수 있기 때문이다. 재조립은 목적지 호스트만 한다.

</div>


<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"Offset은 조각의 순서 번호(0, 1, 2)다"</div>

틀렸다. 첫 조각이 0이라 순서 번호처럼 보인다. 실제로는 원래 데이터에서 그 조각이 시작하는 바이트 위치를 8로 나눈 값이다. 위 예의 세 조각은 0, 1, 2가 아니라 0, 64, 128이다. 다시 잘린 조각은 64와 99처럼 띄엄띄엄한 값이 된다[^s3].

</div>


## 확인 문제

<details markdown="1"><summary markdown="span"><b>C1</b> 데이터 2,000바이트(헤더 20바이트, Total Length 2,020)인 데이터그램이 MTU 820인 링크를 만난다. 조각마다 데이터 크기, Offset 칸 값, MF, Total Length를 쓰라.</summary>


**답:** $$r = \lfloor 800/8 \rfloor \times 8 = 800$$. 조각 셋:

| 조각 | 데이터 | Offset 칸 | MF | Total Length |
|---|---|---|---|---|
| 1 | 800 | 0 | 1 | 820 |
| 2 | 800 | 100 | 1 | 820 |
| 3 | 400 | 200 | 0 | 420 |

**흔한 오답:** Offset을 0, 800, 1,600(바이트 위치)으로 적는 것. 데이터를 820씩 자르는 것.

</details>

<details markdown="1"><summary markdown="span"><b>C2</b> 중간 라우터에서 재조립하면 더 빠른데도 IP는 왜 목적지에서만 붙이나?</summary>


**답:** 중간에서 붙이려면 같은 패킷의 조각이 모두 같은 라우터를 지나야 한다. 그러면 조각들이 서로 매여, 패킷마다 길을 따로 골라 고장을 돌아가는 데이터그램의 장점을 잃는다. 조각을 완전히 독립된 데이터그램으로 두려고 재조립을 끝까지 미룬다.<br>
**흔한 오답:** "라우터에 메모리가 없어서"만 말하는 것. 핵심은 조각의 독립성이다.

</details>

<details markdown="1"><summary markdown="span"><b>C3</b> MTU가 512인 링크에서 조각의 데이터를 492바이트가 아니라 488바이트씩 싣는 이유는?</summary>


**답:** Offset 칸은 8바이트 단위다. 첫 조각이 492바이트면 다음 조각은 바이트 492부터인데, $$492/8 = 61.5$$라 칸에 적을 수 없다. 그래서 492 이하의 8의 배수 중 가장 큰 488로 내린다.

</details>

<details markdown="1"><summary markdown="span"><b>C4</b> MF 비트 없이 Ident와 Offset만 있다고 하자. 받는 쪽이 재조립을 끝낼 수 없는 경우를 하나 들라.</summary>


**답:** 1,400바이트가 512·512·376으로 잘렸는데, Offset 0과 64인 조각만 먼저 와서 바이트 0~1,023이 빈틈없이 찼다. 받는 쪽은 이것이 전부인지(원래 1,024바이트) 뒤에 더 있는지 알 수 없다. 기다려야 할지 끝내야 할지 정할 수 없다.<br>
**이유:** MF = 0인 조각이 원래 데이터의 끝 위치를 알려 주는 유일한 표시다.

</details>

<details markdown="1"><summary markdown="span"><b>C5</b> 받는 쪽에 Ident가 같은 두 조각이 이 순서로 도착했다. ① Offset 128, MF 0, Total Length 396 ② Offset 0, MF 1, Total Length 532. 원래 데이터는 몇 바이트이고, 지금 재조립할 수 있나? 없다면 무엇이 빠졌나?</summary>


**답:** ①이 마지막 조각이고 데이터는 $$396 - 20 = 376$$바이트라, 원래 데이터는 $$128 \times 8 + 376 = 1{,}400$$바이트다. ②는 바이트 0~511을 채운다. 바이트 512~1,023이 비어 있어 아직 붙일 수 없다. 빠진 것은 Offset 64에서 시작하는 512바이트 조각이다.<br>
**흔한 오답:** Total Length를 데이터 길이로 써서 $$128 \times 8 + 396$$으로 계산하는 것.

</details>

[^s1]: 헤더를 옵션 없는 20바이트로 두었다.
[^s2]: [89_fragmentation_plot.py](/Hongs_Blog/studies/computer-communication/code/89_fragmentation_plot/)가 그렸다.
[^s3]: RFC 791의 단편화 절차를 따랐고 모든 수치를 검증 코드로 확인했다.
[^s4]: RFC 791의 재조립 절차를 줄여 옮겼다.
[^s5]: RFC 1191을 따랐다.
{% endraw %}
