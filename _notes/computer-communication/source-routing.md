---
layout: "note"
title: "소스 라우팅"
display_title: "소스 라우팅 (Source Routing)"
kind: "concept"
kind_label: "모델"
num: "81"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
aliases: ["Source Routing", "발신지 라우팅", "출발지 경로 지정"]
description: "갈림길마다 \"여기서는 1번 길, 다음은 0번 길, 그다음은 3번 길\"이라고 적힌 쪽지를 들려 보내는 방식이다. 보내는 쪽이 목적지까지의 길을 다 정해 패킷에 적고, 중간 스위치는 적힌 번호대로 내보내기만 한다. 보내는 쪽이 경로를 직접 통제할 수 있지만, 보내는 쪽이 네트워크 모양…"
prev_url: "/studies/computer-communication/vc-vs-datagram/"
prev_title: "가상 회선과 데이터그램 비교"
next_url: "/studies/computer-communication/switch-performance/"
next_title: "스위치 성능"
math: true
mermaid: false
code_count: 2
code_files: [{"t": "81_source-routing_impl.py", "u": "/studies/computer-communication/code/81_source-routing_impl/", "r": "구현"}, {"t": "81_source-routing_plot.py", "u": "/studies/computer-communication/code/81_source-routing_plot/", "r": "그림 생성"}]
permalink: "/studies/computer-communication/source-routing/"
---
{% raw %}
<div class="callout callout-summary" markdown="1">
<div class="callout-title callout-title--default" markdown="span">요약</div>

갈림길마다 "여기서는 1번 길, 다음은 0번 길, 그다음은 3번 길"이라고 적힌 쪽지를 들려 보내는 방식이다. 보내는 쪽이 목적지까지의 길을 다 정해 패킷에 적고, 중간 스위치는 적힌 번호대로 내보내기만 한다. 보내는 쪽이 경로를 직접 통제할 수 있지만, 보내는 쪽이 네트워크 모양을 다 알아야 해서 부담이 크다. 그래서 평소에는 쓰지 않고, 필요할 때만 쓰는 선택 기능으로 남아 있다.

</div>


## 예시로 보기

[데이터그램](/Hongs_Blog/studies/computer-communication/datagram/)과 [가상 회선](/Hongs_Blog/studies/computer-communication/virtual-circuit/)에서는 보내는 쪽이 목적지만 알려 주고, 어느 길로 갈지는 네트워크 안의 스위치가 정한다. 보통은 이것이 편하다. 그런데 보안이 중요한 통신처럼, 패킷이 어느 스위치를 지나는지 보내는 쪽이 직접 통제하고 싶을 때가 있다. 그럴 때는 길 고르기를 네트워크에 맡기지 않고 보내는 쪽(source)이 가져온다.

A가 B에게 보낸다. A는 미리 경로를 알아내서, 첫 스위치에서는 1번 포트, 둘째에서는 0번, 셋째에서는 3번 포트로 나가야 한다는 것을 안다. 이 세 번호를 패킷의 주소 칸에 적는다.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/81_source-routing_fig1.svg" alt="그림" width="513" height="359" loading="lazy">

헤더의 번호는 왼쪽에서 오른쪽으로 3, 0, 1이고, 스위치는 맨 오른쪽 칸(주황 테두리)을 읽는다. 왼쪽 위부터 따라간다.

1. S1이 받은 헤더는 [3 0 1]이다. 맨 오른쪽 1을 읽고 1번 포트로 내보낸다.
2. 그다음 스위치가 읽을 번호가 맨 오른쪽에 오도록, S1은 방금 쓴 1을 왼쪽 끝으로 돌려 [1 3 0]으로 만든다. S2는 0을 읽고 0번 포트로 내보낸다.
3. S3가 받은 헤더는 [0 1 3]이다. 3을 읽고 3번 포트로 내보내 B에 닿는다.

스위치는 표를 찾지도, 기억하지도 않는다. 헤더가 시키는 대로 할 뿐이다.

## 쓴 번호를 처리하는 세 방법

스위치가 자기 몫의 번호를 쓴 뒤, 다음 스위치가 자기 번호를 찾을 수 있게 헤더를 손봐야 한다. 방법이 셋이다[^s2].

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/81_source-routing_fig2.svg" alt="그림" width="555" height="271" loading="lazy">

세 줄 모두 같은 A → B 패킷이고, 왼쪽부터 S1, S2, S3가 받은 헤더다. 주황 칸이 그 스위치가 읽는 번호다.

| 방법 | 스위치가 하는 일 | 헤더 길이 | 특징 |
|---|---|---|---|
| 회전 (rotation) | 쓴 번호를 맨 앞으로 돌린다 | 그대로 | 다 지나면 처음 모양으로 돌아온다 |
| 제거 (stripping) | 쓴 번호를 떼어 낸다 | 한 칸씩 짧아진다 | 남은 칸이 곧 남은 길이다 |
| 포인터 (pointer) | 헤더는 두고 "다음에 읽을 칸" 표시(보라 화살표)만 한 칸 옮긴다 | 그대로 | 헤더 내용을 바꾸지 않는다 |

회전은 위에서 따라간 방법이다. 제거에서는 S1이 1을 떼어 [3 0]을 보내고, S2가 0을 떼어 [3]을 보낸다. 포인터에서는 헤더가 끝까지 [3 0 1]이고, 화살표가 오른쪽 칸에서 왼쪽 칸으로 한 칸씩 옮겨 간다.

<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 그림의 세 방법 헤더, 세 방법 모두 A → B에서 포트 1, 0, 3, 카드 C2(D → H), 거꾸로 적으면 C로 감, C2의 흔한 오답(A로 감), 호스트 8개의 모든 쌍 56가지에서 세 방법이 같은 목적지에 닿음 — [81_source-routing_impl.py](/Hongs_Blog/studies/computer-communication/code/81_source-routing_impl/). 그림 — [81_source-routing_plot.py](/Hongs_Blog/studies/computer-communication/code/81_source-routing_plot/)</div>

</div>


## 정의

<div class="callout callout-definition" markdown="1">
<div class="callout-title" markdown="span">소스 라우팅</div>

보내는 쪽이 목적지까지 지날 스위치마다의 출력 포트 번호를 차례로 헤더에 적고, 각 스위치는 헤더에서 자기 차례의 번호를 읽어 그 포트로 내보내는 포워딩 방법이다.

기호로 쓰면, 경로가 스위치 $$s_1, s_2, \dots, s_k$$를 지나고 $$s_i$$에서 나갈 포트가 $$p_i$$일 때, 헤더는 포트 목록 $$(p_1, p_2, \dots, p_k)$$를 담는다. $$s_i$$는 $$p_i$$를 읽어 그 포트로 내보내고, $$s_{i+1}$$이 $$p_{i+1}$$을 찾을 수 있게 헤더를 고친다(회전, 제거, 포인터 중 하나).

</div>


위 예에서 $$k = 3$$이고 $$(p_1, p_2, p_3) = (1, 0, 3)$$이다. 그림처럼 첫 번호를 오른쪽 끝에 두면 헤더는 왼쪽부터 3, 0, 1로 적힌다.

## 활용

- **장점.** 스위치가 표를 만들거나 찾을 필요가 없어 단순하다. 보내는 쪽이 경로를 통제한다. 일부러 특정 스위치를 지나거나 피하게 할 수 있다.
- **단점.** 보내는 쪽이 네트워크 전체 모양과 포트 번호를 알아야 한다. 이것을 알아내는 별도의 단계가 필요하고, 그 부담이 모두 보내는 쪽에 걸린다. 경로가 길수록 헤더도 길어져서, 헤더 크기를 미리 얼마로 잡을지 정하기 어렵다[^s2].
- **실제 쓰임.** 일반 통신에서는 거의 쓰지 않는다. 대신 필요할 때 쓸 수 있도록 인터넷의 IP에 선택 기능(옵션)으로 들어 있다([IP 패킷 헤더](/Hongs_Blog/studies/computer-communication/ip-header/)).
- **흔한 실수.** 지날 순서대로 왼쪽부터 1, 0, 3을 적고 스위치가 오른쪽 끝을 읽게 하면, 첫 스위치가 3번 포트로 보내 엉뚱한 곳(C)으로 간다. 적는 순서와 읽는 위치를 맞춰야 한다[^s3].

## 연결

- 선수: [스위치와 확장성 있는 네트워크](/Hongs_Blog/studies/computer-communication/switch-scalable-network/)(출력 포트를 정하는 세 방법), [데이터그램](/Hongs_Blog/studies/computer-communication/datagram/)(스위치가 정하는 방식)
- 같은 문제의 다른 답: [가상 회선 스위칭](/Hongs_Blog/studies/computer-communication/virtual-circuit/), 그리고 둘의 비교 [가상 회선과 데이터그램 비교](/Hongs_Blog/studies/computer-communication/vc-vs-datagram/)
- 경로를 누가 정하나: 데이터그램은 스위치마다의 [라우팅](/Hongs_Blog/studies/computer-communication/routing/) 결과를 따르고, 소스 라우팅은 보내는 쪽 하나가 정한다.

## 확인 문제

<details markdown="1"><summary markdown="span"><b>C1</b> 회전, 제거, 포인터 중 (가) 목적지에 닿았을 때 헤더가 처음과 똑같은 방법, (나) 스위치를 지날 때마다 헤더가 짧아지는 방법, (다) 헤더의 번호를 전혀 바꾸지 않는 방법은? (가)와 (다)는 어떻게 다른가?</summary>


**답:** (가) 회전, (나) 제거, (다) 포인터. 포인터도 번호는 그대로지만, 다 지나면 표시가 처음 위치에서 옮겨 가 있다. 회전은 번호의 자리를 옮겨서 중간에는 헤더가 처음과 다르고, 다 돌면 처음 모양이 된다. 포인터는 번호의 자리를 한 번도 옮기지 않고 "다음 칸" 표시만 옮긴다.

</details>

<details markdown="1"><summary markdown="span"><b>C2</b> 그림의 네트워크에서 D가 H에게 보낸다. 지나는 스위치마다 나갈 포트는 S1에서 1, S2에서 0, S3에서 2다. 스위치가 맨 오른쪽을 읽도록 적은 처음 헤더와, 제거 방법과 회전 방법에서 S1, S2, S3가 각각 받는 헤더를 쓰라.</summary>


**답:** 처음 헤더 [2 0 1]. 제거: [2 0 1] → [2 0] → [2]. 회전: [2 0 1] → [1 2 0] → [0 1 2].<br>
**흔한 오답:** 처음 헤더를 [1 0 2]로 적는 것. 첫 스위치가 맨 오른쪽 2를 읽어 H 쪽이 아닌 엉뚱한 포트(S1의 2번, A 쪽)로 보낸다.

</details>

<details markdown="1"><summary markdown="span"><b>C3</b> 소스 라우팅은 스위치가 단순해지고 경로를 통제할 수 있는데도 일반 통신에서 거의 쓰지 않는다. 그 이유를 보내는 쪽과 헤더의 입장에서 쓰라.</summary>


**답:** 보내는 쪽이 목적지까지의 네트워크 모양과 스위치마다의 포트 번호를 모두 알아내야 해서 부담이 크다. 큰 네트워크에서는 이 정보가 많고 자주 바뀐다. 또 경로가 길면 헤더도 길어져서 헤더 크기를 미리 정하기 어렵다.<br>
**이유:** 데이터그램과 가상 회선은 이 일을 네트워크에 맡기고 보내는 쪽은 목적지만 적는다.

</details>

[^s2]: 세 방법의 표와 그림 2, 헤더 길이를 정하기 어렵다는 단점은 Peterson & Davie, *Computer Networks: A Systems Approach*, 3.1.3절의 내용이다.
[^s3]: 거꾸로 적으면 C로 가는 것과 C2의 헤더는 [81_source-routing_impl.py](/Hongs_Blog/studies/computer-communication/code/81_source-routing_impl/)로 확인했다.
{% endraw %}
