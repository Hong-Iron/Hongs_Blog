---
layout: "note"
title: "슬라이딩 윈도우 구현"
display_title: "슬라이딩 윈도우 구현 (Sliding Window Implementation)"
kind: "concept"
kind_label: "알고리즘"
num: "62"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
aliases: ["Sliding Window Implementation", "SWP 구현", "Sliding Window Protocol", "SWP", "sendSWP", "deliverSWP", "SwpState", "SwpHdr", "원형 큐", "Circular Queue", "세마포어", "Semaphore"]
description: "창 그림에 나오던 화살표 두 개와 칸들을 코드로 그대로 옮기면, 숫자 변수 몇 개와 끝에서 다시 처음으로 돌아가는 고정 크기 배열(원형 큐)이 된다. 일은 함수 두 개가 나눠 한다. 위 계층이 \"이것 보내 줘\"라고 부르는 함수와, 아래 계층이 \"프레임 왔다\"라고 부르는 함수다. 그…"
prev_url: "/studies/computer-communication/sequence-number-space/"
prev_title: "순서 번호 공간"
next_url: "/studies/computer-communication/protocol-layer-entities/"
next_title: "프로토콜 계층의 실체"
math: true
mermaid: false
code_count: 1
code_files: [{"t": "62_sliding-window-implementation_impl.c", "u": "/studies/computer-communication/code/62_sliding-window-implementation_impl/", "r": "구현"}]
permalink: "/studies/computer-communication/sliding-window-implementation/"
---
{% raw %}
<div class="callout callout-summary" markdown="1">
<div class="callout-title callout-title--default" markdown="span">요약</div>

창 그림에 나오던 화살표 두 개와 칸들을 코드로 그대로 옮기면, 숫자 변수 몇 개와 끝에서 다시 처음으로 돌아가는 고정 크기 배열(원형 큐)이 된다. 일은 함수 두 개가 나눠 한다. 위 계층이 "이것 보내 줘"라고 부르는 함수와, 아래 계층이 "프레임 왔다"라고 부르는 함수다. 그림을 알고 나면 코드의 절반은 이미 아는 셈이지만, 번호를 1바이트로 돌려 쓰고 배열 칸을 "번호를 창 크기로 나눈 나머지"로 고르므로 창 크기는 256의 약수여야 칸이 겹치지 않는다.

</div>


## 예시로 보기

[세부 알고리즘](/Hongs_Blog/studies/computer-communication/sliding-window-algorithm/)까지 배워도 "이게 실제로 어디서 어떻게 도는가"는 남는다. 프레임 하나하나를 보내고 받는 일은 네트워크 카드(NIC)가 한다. 슬라이딩 윈도우는 그 바로 위에서 도는 소프트웨어다. NIC를 움직이는 장치 드라이버 옆에서, 운영체제의 아래쪽(커널)에 들어가 돈다.

코드를 짜는 요령은 그림을 번역하는 것이다. 그림에 나온 것은 코드에도 나와야 한다.

| 그림 | 코드 |
|---|---|
| 헤더의 칸(순서 번호, ACK 번호, 종류 표시) | 구조체 `SwpHdr`의 필드 `SeqNum`, `AckNum`, `Flags` |
| 보내는 쪽의 두 화살표 LAR, LFS | 변수 `LAR`, `LFS` |
| 보내는 쪽 창의 한 칸 | `sendQ`의 한 칸: 다시 보낼 사본 `msg` + 걸어 둔 타이머 `timeout` |
| 끝없이 이어지는 칸 띠 | SWS칸짜리 배열을 돌려 쓰는 원형 큐 `sendQ[SWS]` |
| 받는 쪽의 화살표 NFE | 변수 `NFE` (LFA는 NFE + RWS − 1로 계산하면 되어 따로 두지 않는다) |
| 받는 쪽 칸의 O(받음)·X(아직) | `recvQ`의 한 칸: 받은 프레임 `msg` + 받았는지 표시 `received` |

헤더는 구조체다. 구조체로 잡으면 필드들이 메모리에 차례로 붙어 놓여, 그대로 데이터 앞에 붙여 보낼 수 있다. 상대와 정보를 주고받을 수 있는 유일한 창구가 헤더다.

"보내는 쪽이면 ACK 번호가, 받는 쪽이면 순서 번호가 필요 없지 않나?" 통신은 대개 양방향이다. 받는 쪽도 자기 데이터를 보내므로, 한 프레임에 자기 데이터의 순서 번호와 상대 데이터에 대한 ACK 번호가 함께 실릴 수 있다. 그래서 두 번호를 따로 두고, 이 프레임에 데이터가 있는지 ACK가 있는지는 `Flags`로 따로 표시한다. 같은 이유로 한 상태 구조체 `SwpState`가 보내는 쪽 상태와 받는 쪽 상태를 모두 갖는다.

## 정의

**입력과 출력.** 위 계층이 `sendSWP`로 넘긴 데이터를, 상대 쪽 위 계층이 `deliver(HLP, …)`로 같은 순서로 한 번씩 받는다. 링크는 프레임과 ACK를 잃을 수 있지만 순서는 바꾸지 않는다. 여기서는 [세부 알고리즘](/Hongs_Blog/studies/computer-communication/sliding-window-algorithm/)과 같은 약속을 쓴다. 데이터 $$n$$까지 빠짐없이 받으면 ACK $$n+1$$(ACK 값 = NFE)을 보내고, LAR은 아직 확인 안 된 첫 번호다.

### 자료구조

```c
typedef u_char SwpSeqno;          /* 번호는 1바이트: 0~255를 돌려 쓴다 */

typedef struct {                  /* 헤더 = 상대와 맞춘 약속의 형식 */
    SwpSeqno SeqNum;              /* 이 프레임의 순서 번호 */
    SwpSeqno AckNum;              /* ACK 번호. 창은 128까지 */
    u_char   Flags;               /* 데이터가 있나, ACK가 있나 (8비트) */
} SwpHdr;

typedef struct {
    /* 보내는 쪽 */
    SwpSeqno  LAR;                /* 아직 확인 안 된 첫 번호 */
    SwpSeqno  LFS;                /* 마지막으로 보낸 번호 */
    Semaphore sendWindowNotFull;  /* 창에 남은 자리 수 */
    SwpHdr    hdr;                /* 미리 채워 둔 헤더 */
    struct sendQ_slot {
        Event timeout;            /* 걸어 둔 타이머(나중에 풀 손잡이) */
        Msg   msg;                /* 다시 보낼 사본 */
    } sendQ[SWS];
    /* 받는 쪽 */
    SwpSeqno  NFE;                /* 다음에 기다리는 번호 */
    struct recvQ_slot {
        int   received;           /* 이 칸에 받아 둔 프레임이 있나 */
        Msg   msg;
    } recvQ[RWS];
} SwpState;
```

번호 $$s$$의 프레임은 `sendQ[s % SWS]`(번호를 SWS로 나눈 나머지 번째 칸)에 들어간다. 확인을 기다리는 프레임은 LAR부터 연속한 SWS개 이하라, 나머지가 서로 달라 칸이 겹치지 않는다. 단, 번호가 255에서 0으로 넘어갈 때도 나머지가 이어지려면 SWS가 256의 약수(1, 2, 4, …, 128)여야 한다. SWS = 3이면 255와 0이 모두 칸 0을 쓴다($$255 \bmod 3 = 0$$)[^s1].

**세마포어(semaphore).** 창이 꽉 차면 보내는 쪽은 기다린다. 기다리는 것은 "보내기"를 하던 흐름(스레드)이고, 창을 여는 것은 ACK가 왔을 때 도는 다른 흐름이다. 한 흐름이 다른 흐름을 깨우려면 둘 사이에 신호가 필요하다. 세마포어는 남은 자리 수를 세는 계수기다. `semWait`는 수가 0이면 기다렸다가 1 줄이고, `semSignal`은 1 늘리며 기다리던 흐름을 깨운다.

### 보내기: 위 계층이 부르는 `sendSWP`

```c
static int sendSWP(SwpState *state, Msg *frame) {
    struct sendQ_slot *slot;
    u_char hbuf[HLEN];

    semWait(&state->sendWindowNotFull);             /* (1) 창에 자리가 날 때까지 기다린다 */
    state->hdr.SeqNum = ++state->LFS;               /* (2) LFS를 늘려 새 번호를 붙인다 */
    slot = &state->sendQ[state->hdr.SeqNum % SWS];  /* (3) 이 번호가 쓸 칸 */
    store_swp_hdr(state->hdr, hbuf);                /* (4) 헤더를 바이트로 적고 */
    msgAddHdr(frame, hbuf, HLEN);                   /*     데이터 앞에 붙인다(캡슐화) */
    msgSaveCopy(&slot->msg, frame);                 /* (5) 다시 보낼 사본을 칸에 둔다 */
    slot->timeout = evSchedule(swpTimeout, slot, SWP_SEND_TIMEOUT);  /* (6) 타이머를 걸고 손잡이를 칸에 */
    return send(LINK, frame);                       /* (7) 아래 계층으로 내려보낸다 */
}
```

이 함수에는 두 종류의 일이 섞여 있다. (4)와 (7)은 어느 계층의 프로토콜이든 하는 일이다. 헤더를 붙여([캡슐화](/Hongs_Blog/studies/computer-communication/encapsulation/)) 아래로 내려보낸다. (1), (2), (5), (6)은 오류를 복구하는 이 프로토콜만의 일이다. 세부 알고리즘의 "LFS를 늘리고(못 늘리면 기다리고), 타임아웃을 걸고, 보낸다"를 순서대로 옮긴 것이다.

### ACK 받기와 데이터 받기: 아래 계층이 부르는 `deliverSWP`

ACK 처리는 보내는 쪽 일인데, 코드는 아래 계층이 부르는 `deliverSWP` 안에 있다. ACK도 상대가 보낸 프레임이라 아래에서 올라오며 발견되기 때문이다. 먼저 헤더를 떼어 읽고, `Flags`를 보고 ACK면 보내는 쪽 일을, 데이터면 받는 쪽 일을 한다.

```c
static int deliverSWP(SwpState *state, Msg *frame) {
    SwpHdr hdr;
    u_char *hbuf = msgStripHdr(frame, HLEN);         /* 헤더를 떼어 내고 */
    load_swp_hdr(&hdr, hbuf);                        /* 읽는다 */

    if (hdr.Flags & FLAG_ACK_VALID) {                /* ACK: 보내는 쪽 일 */
        if (swpInWindow(hdr.AckNum, state->LAR + 1, state->LFS + 1)) {   /* 새로 확인되는 ACK인가 */
            do {
                struct sendQ_slot *slot = &state->sendQ[state->LAR % SWS];
                evCancel(slot->timeout);             /* 타이머를 풀고 */
                msgDestroy(&slot->msg);              /* 사본을 지우고 */
                semSignal(&state->sendWindowNotFull);/* 자리가 났다고 깨운다 */
            } while (++state->LAR != hdr.AckNum);    /* 누적 ACK: 여러 칸을 한꺼번에 */
        }
    }
    if (hdr.Flags & FLAG_HAS_DATA) {                 /* 데이터: 받는 쪽 일 */
        struct recvQ_slot *slot = &state->recvQ[hdr.SeqNum % RWS];
        if (!swpInWindow(hdr.SeqNum, state->NFE, state->NFE + RWS - 1)) {
            if ((SwpSeqno)(state->NFE - hdr.SeqNum) <= 128) {   /* 이미 받은 번호(창 바로 뒤쪽 절반)면 */
                Msg a;
                prepare_ack(&a, state->NFE);         /* 지금의 ACK를 다시 보낸다 */
                send(LINK, &a);
                msgDestroy(&a);
            }
            return SUCCESS;                          /* 창 밖은 버린다 */
        }
        msgSaveCopy(&slot->msg, frame);              /* 창 안: 일단 칸에 받아 두고 */
        slot->received = TRUE;
        if (hdr.SeqNum == state->NFE) {              /* 기다리던 번호면 */
            Msg m;
            while (slot->received) {                 /* 빈틈없이 이어진 만큼 */
                deliver(HLP, &slot->msg);            /* 위 계층으로 올리고 */
                msgDestroy(&slot->msg);
                slot->received = FALSE;
                slot = &state->recvQ[++state->NFE % RWS];   /* NFE를 민다 */
            }
            prepare_ack(&m, state->NFE);             /* 누적 ACK = NFE */
            send(LINK, &m);
            msgDestroy(&m);
        }
    }
    return SUCCESS;
}
```

`swpInWindow(x, min, max)`는 돌려 쓰는 번호로 $$x$$가 min부터 max 사이에 있는지 본다. 1바이트 뺄셈 `(SwpSeqno)(x - min)`이 255에서 0으로 넘어가도 "min에서 몇 칸 떨어졌나"를 바르게 주므로, 이 값이 `max - min + 1`보다 작은지만 보면 된다[^s1].

반복문이 두 군데 있다. ACK 쪽 `do … while`은 누적 ACK 하나가 여러 프레임을 한꺼번에 확인하기 때문이다. 0과 1을 보내고 ACK 2 하나만 받아도 두 칸을 모두 풀어야 한다. 데이터 쪽 `while`은 NFE가 빈틈에서 멈춰 있다가, 빈틈이 메워지면 이미 받아 둔 칸들을 따라 다음 빈틈까지 밀고 가기 때문이다.





### 실행 추적

창 크기 SWS = RWS = 4로 데이터 D0~D5를 보내는데 F2가 처음 보낼 때 사라진다(싣는 시간 1 ms, 전파 시간 3 ms, 타임아웃 9 ms). [세부 알고리즘](/Hongs_Blog/studies/computer-communication/sliding-window-algorithm/)의 예와 같은 상황을 함수 호출로 따라간다[^s3].

| 시각(ms) | 불린 함수 | 하는 일 | 쓰는 칸 | 남은 자리 | LAR | LFS | NFE |
|---|---|---|---|---|---|---|---|
| 0 | `sendSWP` ×4 | D0~D3에 번호 0~3을 붙여 보냄 | sendQ 0, 1, 2, 3 | 4 → 0 | 0 | 3 | 0 |
| 0 | `sendSWP`(D4) | `semWait`에서 기다림 | | 0 | 0 | 3 | 0 |
| 4, 5 | 받는 쪽 `deliverSWP`(F0, F1) | 올리고 ACK 1, ACK 2 | recvQ 0, 1 | | 0 | 3 | 2 |
| 7 | 받는 쪽 `deliverSWP`(F3) | 칸에 받아 두기만 | recvQ 3 | | 0 | 3 | 2 |
| 7 | 보내는 쪽 `deliverSWP`(ACK 1) | 칸 0을 풀고 `semSignal`, 깨어난 D4가 번호 4로 나감 | sendQ 0 (4 % 4) | 1 → 0 | 1 | 4 | 2 |
| 8 | 보내는 쪽 `deliverSWP`(ACK 2) | 칸 1을 풀고, D5가 번호 5로 나감 | sendQ 1 | 1 → 0 | 2 | 5 | 2 |
| 11, 12 | `swpTimeout` | F2, F3 다시 보냄 | | 0 | 2 | 5 | 2 |
| 11, 12 | 받는 쪽 `deliverSWP`(F4, F5) | 칸에 받아 두기만 | recvQ 0, 1 | | 2 | 5 | 2 |
| 15 | 받는 쪽 `deliverSWP`(F2) | `while`이 칸 2, 3, 0, 1을 차례로 올리고 칸 2(번호 6)에서 멈춤, ACK 6 | recvQ 2 | | 2 | 5 | 6 |
| 18 | 보내는 쪽 `deliverSWP`(ACK 6) | `do … while`이 칸 2, 3, 0, 1을 풀며 4번 돎 | | 0 → 4 | 6 | 5 | 6 |

칸 번호는 순서 번호를 4로 나눈 나머지다. 번호 4와 0이 같은 칸 0을 쓰지만, 7 ms에 번호 0이 확인되어 칸이 비고 나서야 번호 4가 들어온다. 그래서 겹치지 않는다.

<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 위 표의 LAR·LFS·NFE와 받아 둔 번호(8 ms에 3, 12 ms에 3·4·5)가 세부 알고리즘 문서의 표와 같음, 번호가 255에서 0으로 두 바퀴 넘게 도는 600개 전송(분실 10%, 창 2·4·8, 씨앗 20개씩)에서 위 계층이 D0, D1, …을 순서대로 한 번씩 받고 칸 겹침 0번, 창 3이면 255→0에서 칸이 겹침, 위에서 고친 네 곳을 고치기 전 코드로 돌리면 생기는 문제, 카드 C3의 값 — [62_sliding-window-implementation_impl.c](/Hongs_Blog/studies/computer-communication/code/62_sliding-window-implementation_impl/)(`gcc -Wall`로 컴파일해 실행). 정확성의 논증은 [세부 알고리즘](/Hongs_Blog/studies/computer-communication/sliding-window-algorithm/)의 두 항등식과 같고, 위 값들은 실험으로 확인했다.</div>

</div>


## 활용

- **비용.** 사건 하나에 하는 일은 대부분 덧셈 몇 번과 칸 하나다. 반복문 두 개만 길어진다. ACK 하나가 최대 SWS칸을 풀고, 빈틈이 메워지면 최대 RWS칸을 한꺼번에 올린다. 기억 공간은 프레임 칸 SWS + RWS개다.
- **어디서 도는가.** 오류 검출(CRC)까지는 NIC 하드웨어가 하고, 다시 보내기·버퍼·타이머가 필요한 오류 복구는 그 위의 소프트웨어가 한다. 장치 드라이버와 붙어 커널 안에서 도는 시스템 코드다.
- **코드 읽는 법.** 한 줄씩 읽지 않는다. 그림을 먼저 머리에 두고, `msgAddHdr`는 헤더 붙이기, `evSchedule`은 타이머 걸기처럼 함수 이름으로 짐작하며 건너뛴다. 다른 프로토콜 코드도 "헤더를 붙여 내려보내고, 떼어 읽고 올려보내기"에 그 프로토콜의 고유 일이 더해진 모양이다.
- **흔한 실수.** 나머지 `%` 대신 비트 AND `&`를 쓰는 것. 보내는 쪽과 받는 쪽의 ACK 약속을 다르게 짜는 것. 창 크기를 256의 약수가 아닌 값으로 잡는 것. 이미 받은 번호에 ACK를 다시 보내지 않는 것. 번호 칸 크기에 비해 창을 너무 크게 잡는 것(1바이트 번호면 창 128까지, [순서 번호 공간](/Hongs_Blog/studies/computer-communication/sequence-number-space/)).

## 연결

- 선수: [슬라이딩 윈도우 세부 알고리즘](/Hongs_Blog/studies/computer-communication/sliding-window-algorithm/)(이 코드가 옮긴 알고리즘), [순서 번호 공간](/Hongs_Blog/studies/computer-communication/sequence-number-space/)(1바이트 번호와 창 128), [캡슐화](/Hongs_Blog/studies/computer-communication/encapsulation/)
- 관련: [프로토콜 계층의 실체](/Hongs_Blog/studies/computer-communication/protocol-layer-entities/)(두 함수와 헤더가 계층 그림의 무엇인가), [Go-Back-N](/Hongs_Blog/studies/computer-communication/go-back-n/)
- 다른 과목: 원형 큐와 나머지 연산은 자료구조의 원형 큐, 세마포어는 운영체제의 생산자-소비자 문제와 같은 도구다.

## 자주 하는 오해

<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"ACK 처리는 보내는 쪽 일이니 보내는 함수 `sendSWP` 안에 있다"</div>

틀렸다. 알고리즘으로는 보내는 쪽 일이 맞아서 그렇게 생각하기 쉽다. 하지만 ACK는 상대가 보낸 프레임이라 아래 계층에서 올라온다. 그래서 아래 계층이 부르는 `deliverSWP`가 헤더의 `Flags`를 보고 ACK면 보내는 쪽 일을 한다. 코드의 위치는 "누가 이 함수를 부르는가"로 정해진다.

</div>


<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"그림의 창은 끝없이 늘어나는 띠이니 배열도 계속 커져야 한다"</div>

틀렸다. 그림은 번호를 끝없이 늘어놓지만, 동시에 들고 있어야 하는 프레임은 창 크기만큼뿐이다. 그래서 SWS칸 배열 하나를 번호의 나머지로 돌려 쓴다. 7 ms에 번호 0의 칸 0이 비자 번호 4가 같은 칸 0에 들어간 것이 그 예다.

</div>


## 확인 문제

<details markdown="1"><summary markdown="span"><b>C1</b> 보내는 쪽 창 그림의 "한 칸"은 코드에서 무엇이고, 그 안의 두 필드는 각각 세부 알고리즘의 어떤 동작에 쓰이나?</summary>


**답:** `sendQ` 배열의 한 칸(`struct sendQ_slot`)이다. `msg`는 다시 보낼 사본(타임아웃 때 다시 보내고 ACK가 오면 지움)이고, `timeout`은 보낼 때 걸어 둔 타이머의 손잡이(ACK가 오면 `evCancel`로 풂)다.<br>
**흔한 오답:** `msg`를 보낼 데이터 자체로만 보는 것. 이미 보낸 프레임의 사본이라는 점이 핵심이다.

</details>

<details markdown="1"><summary markdown="span"><b>C2</b> ACK를 처리하는 코드에 반복문이 있는 이유는? 반복문 없이 칸 하나만 풀면 어떤 일이 생기나?</summary>


**답:** 누적 ACK 하나가 여러 프레임을 한꺼번에 확인하기 때문이다. 예를 들어 ACK 1이 사라지고 ACK 2만 오면 F0과 F1을 모두 풀어야 한다. 칸 하나만 풀면 F0의 타이머와 사본이 남아 쓸데없이 다시 보내고, 남은 자리 수도 하나 덜 늘어 창이 덜 열린다.

</details>

<details markdown="1"><summary markdown="span"><b>C3</b> RWS = 4인 받는 쪽이 NFE = 254이고, 번호 255와 0의 프레임을 칸에 받아 둔 상태다. 이제 번호 254가 도착한다. 데이터 받기 코드가 차례로 들르는 칸 번호, 위로 올리는 번호, 끝난 뒤의 NFE, 보내는 ACK는?</summary>


**답:** 칸 2(번호 254), 칸 3(255), 칸 0(0)을 차례로 올리고, 칸 1(번호 1)에서 `received`가 0이라 멈춘다. 위로 올리는 번호는 254, 255, 0. NFE는 255를 넘어 0을 지나 1이 되고, ACK 1을 하나 보낸다.<br>
**이유:** 칸은 번호를 4로 나눈 나머지($$254 \bmod 4 = 2$$, $$255 \bmod 4 = 3$$, $$0 \bmod 4 = 0$$, $$1 \bmod 4 = 1$$)이고, 1바이트 번호라 255 다음이 0이다. 256이 4로 나누어떨어지므로 칸 3 다음이 칸 0으로 자연스럽게 이어진다. 구현 코드의 일곱째 검사와 같다.<br>
**흔한 오답:** 255 다음 NFE를 256으로 쓰는 것.

</details>

<details markdown="1"><summary markdown="span"><b>C4</b> `deliverSWP`가 하는 일을 한 문장으로 쓰라.</summary>


**답:** 아래 계층에서 올라온 프레임의 헤더를 떼어 읽고, ACK면 확인된 칸들의 타이머와 사본을 풀어 창을 열고, 데이터면 창 안일 때 칸에 받아 두었다가 기다리던 번호부터 이어진 만큼 위 계층으로 올리고 누적 ACK를 보낸다.

</details>

<details markdown="1"><summary markdown="span"><b>C5</b> 받는 쪽은 ACK로 NFE를 보내는데, 보내는 쪽 코드가 ACK 값을 "받은 마지막 번호"로 읽는다. F1이 처음 보낼 때 사라지면 무슨 일이 생기나? 받는 쪽을 고친다면 어떻게 고치나?</summary>


**답:** F0만 받은 받는 쪽은 ACK 1(다음은 1번)을 보낸다. 보내는 쪽은 이것을 "F1까지 받았다"로 읽고 F0과 F1의 사본과 타이머를 지운다. F1은 다시 보낼 수 없고, 받는 쪽은 F1을 계속 기다려 전송이 끝나지 않는다. 받는 쪽을 고친다면 `prepare_ack(&m, state->NFE - 1)`로 받은 마지막 번호를 보낸다.<br>
**확인:** 구현 코드에서 이 조합은 위 계층이 D0 하나만 받고 끝나지 않았다.

</details>

[^s1]: `swpInWindow`의 본문은 Peterson & Davie, *Computer Networks: A Systems Approach*, 2.5.2절의 구현을 따랐다. 칸 겹침은 구현 코드의 셋째 검사(창 3이면 255→0에서 겹침)와 둘째 검사(창 2·4·8은 겹침 0)로 확인했다.
[^s2]: 그 교재는 ACK에 받은 마지막 번호를 적고 받는 쪽이 `prepare_ack(&m, state->NFE - 1)`을 보낸다 [확인필요]. 위 코드의 고친 부분(ACK 범위 `LFS + 1`, LAR을 푼 뒤 늘림, 창 밖에서 ACK를 다시 보냄)과 타임아웃 처리 `swpTimeout`은 이 판단에 따라 보탠 것이다.
[^s3]: [62_sliding-window-implementation_impl.c](/Hongs_Blog/studies/computer-communication/code/62_sliding-window-implementation_impl/)가 같은 상황을 사건 대기열로 돌려 시각과 LAR·LFS·NFE를 출력하고 주요 값을 검사한다. 칸 번호와 남은 자리 수는 그 값에서 계산했다. 스레드 대신 `semWait`가 "기다림"을 돌려주고 ACK 처리 뒤 다시 시도하는 방식으로 흉내 냈다.
{% endraw %}
