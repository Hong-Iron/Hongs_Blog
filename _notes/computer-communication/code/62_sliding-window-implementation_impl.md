---
layout: "note"
title: "62_sliding-window-implementation_impl.c"
display_title: "62_sliding-window-implementation_impl.c"
kind: "code"
kind_label: "코드 · 구현"
num: "62"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/sliding-window-implementation/"
parent_title: "슬라이딩 윈도우 구현"
description: "컴퓨터 통신 · 슬라이딩 윈도우 구현 구현 코드"
sitemap: false
permalink: "/studies/computer-communication/code/62_sliding-window-implementation_impl/"
---
{% raw %}
[슬라이딩 윈도우 구현](/Hongs_Blog/studies/computer-communication/sliding-window-implementation/) 문서의 구현 코드다.

```c
/*
 * 슬라이딩 윈도우 프로토콜(SWP) 구현을 한 프로그램 안에서 돌려 본다.
 * 자료구조(SwpHdr, SwpState)와 함수(sendSWP, deliverSWP)의 모양은 Peterson & Davie 2.5.2절의 코드를 따른다.
 *
 * 실행: gcc -Wall -o /tmp/swp 62_sliding-window-implementation_impl.c && /tmp/swp
 *
 * 약속(60번 문서·60_sliding-window-algorithm_impl.py와 같다)
 * - 데이터 n까지 빠짐없이 받으면 ACK n+1을 보낸다(누적 ACK, ACK 값 = NFE).
 * - LAR은 마지막으로 받은 ACK에 적힌 번호, 곧 아직 확인 안 된 첫 프레임이다. 처음 LAR = 0, LFS = -1(255).
 * - 받는 쪽은 창 안의 순서 어긋난 프레임을 저장만 하고 ACK는 보내지 않는다.
 *   이미 받은 번호가 오면 버리고 ACK를 다시 보낸다(고치기 전 코드에는 없는 부분, 아래 ack_old).
 * - 순서 번호는 u_char(0~255)로 돌려 쓴다. 칸 번호는 SeqNum % SWS, SeqNum % RWS(창 크기는 256의 약수여야 한다).
 *
 * 한 프로그램 안에서 흉내 내는 것
 * - 링크: 프레임은 싣는 시간 TF(한 번에 하나씩) 뒤 전파 시간 TP가 지나 닿는다. ACK는 TP 뒤 닿는다.
 * - 타이머(evSchedule/evCancel): 사건 대기열. 시각이 같으면 먼저 넣은 사건이 먼저.
 * - 세마포어: 스레드가 없으므로 semWait는 "남은 수가 0이면 BLOCKED를 돌려준다"로 바꾸고,
 *   위 계층은 ACK가 와서 semSignal이 될 때 기다리던 전송을 다시 시도한다.
 */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef unsigned char u_char;
typedef u_char SwpSeqno;

#define MAXW 16
#define HLEN 3
#define FLAG_ACK_VALID 0x1
#define FLAG_HAS_DATA 0x2
#define MSGLEN 32

typedef struct {              /* 프레임 = 헤더 3바이트 + 데이터 */
    u_char bytes[HLEN + MSGLEN];
    int len;
} Msg;

typedef struct {              /* 헤더: 같은 계층끼리의 약속 */
    SwpSeqno SeqNum;
    SwpSeqno AckNum;
    u_char Flags;             /* u_char이므로 깃발은 8비트까지 */
} SwpHdr;

typedef struct {
    /* 보내는 쪽 */
    SwpSeqno LAR, LFS;
    int sendWindowNotFull;    /* 세마포어의 남은 수 */
    SwpHdr hdr;
    struct sendQ_slot { int timeout; int busy; Msg msg; } sendQ[MAXW];
    /* 받는 쪽 */
    SwpSeqno NFE;
    struct recvQ_slot { int received; Msg msg; } recvQ[MAXW];
    /* 설정과 기록 */
    int SWS, RWS, host;
    int ack_old;              /* 이미 받은 번호에 ACK를 다시 보내는가 */
    int ack_minus1;           /* 1이면 고치기 전 코드처럼 송신 쪽이 "받은 마지막 번호" 약속으로 ACK를 읽는다 */
    int collisions;           /* 확인을 기다리는 두 프레임이 같은 칸을 쓴 횟수 */
    char upper[4096][8];      /* 위 계층이 받은 데이터 */
    int nupper;
} SwpState;

/* ---------------- 사건 대기열(타이머와 링크) ---------------- */
typedef struct { int t, seq, kind, host, alive; Msg m; } Event;   /* kind 0: 프레임 도착, 1: 타임아웃 */
static Event evq[100000];
static int nev;
static int link_free[2];      /* 호스트별로 링크가 다시 비는 시각 */
static int now;
static int TF = 1, TP = 3, TIMEOUT = 9;
static int lose_mode;         /* 0: 정한 것만, 1: 의사 난수로 */
static unsigned lcg;
static int lose_pct;
static int tries[256];        /* 번호별 보낸 횟수(정한 분실에 씀, 첫 바퀴만) */
static int lose_seq = -1, lose_try = 0;  /* (번호, 몇 번째 전송) 하나를 잃는다 */
static int lose_ack_index = -1, nack;    /* 몇 번째 ACK를 잃는다 */
static int trace_on;

static int evSchedule(int t, int kind, int host, int seq, Msg *m) {
    Event *e = &evq[nev];
    e->t = t; e->kind = kind; e->host = host; e->seq = seq; e->alive = 1;
    if (m) e->m = *m;
    return nev++;
}
static void evCancel(int id) { if (id >= 0) evq[id].alive = 0; }

static int rnd(void) { lcg = lcg * 1103515245u + 12345u; return (lcg >> 16) % 100; }

/* ---------------- 헤더 읽고 쓰기, 메시지 ---------------- */
static void store_swp_hdr(SwpHdr h, u_char *hbuf) { hbuf[0] = h.SeqNum; hbuf[1] = h.AckNum; hbuf[2] = h.Flags; }
static void load_swp_hdr(SwpHdr *h, u_char *hbuf) { h->SeqNum = hbuf[0]; h->AckNum = hbuf[1]; h->Flags = hbuf[2]; }
static void msgAddHdr(Msg *m, u_char *hbuf, int n) {           /* 캡슐화: 데이터 앞에 헤더를 붙인다 */
    memmove(m->bytes + n, m->bytes, m->len);
    memcpy(m->bytes, hbuf, n);
    m->len += n;
}
static u_char *msgStripHdr(Msg *m, int n) {                    /* 헤더를 떼어 낸다 */
    static u_char h[HLEN];
    memcpy(h, m->bytes, n);
    memmove(m->bytes, m->bytes + n, m->len - n);
    m->len -= n;
    return h;
}
static void msgSaveCopy(Msg *dst, Msg *src) { *dst = *src; }
static void msgDestroy(Msg *m) { m->len = 0; }

/* ---------------- 아래 계층(링크): send(LINK, frame) ---------------- */
static void send_link(SwpState *from, Msg *frame) {
    SwpHdr h;
    load_swp_hdr(&h, frame->bytes);
    int to = 1 - from->host, lost = 0, arrive;
    if (h.Flags & FLAG_HAS_DATA) {
        int start = now > link_free[from->host] ? now : link_free[from->host];
        link_free[from->host] = start + TF;
        arrive = start + TF + TP;
        int k = ++tries[h.SeqNum];
        if (lose_mode == 0) lost = (h.SeqNum == lose_seq && k == lose_try);
        else lost = rnd() < lose_pct;
        if (trace_on) printf("%4d  A->B  F%d%s%s\n", start, h.SeqNum, k > 1 ? " 다시" : "", lost ? " (사라짐)" : "");
    } else {
        int j = nack++;
        arrive = now + TP;
        if (lose_mode == 0) lost = (j == lose_ack_index);
        else lost = rnd() < lose_pct;
        if (trace_on) printf("%4d  B->A  ACK %d%s\n", now, h.AckNum, lost ? " (사라짐)" : "");
    }
    if (!lost) evSchedule(arrive, 0, to, h.SeqNum, frame);
}

/* ---------------- 위 계층(HLP): deliver(HLP, msg) ---------------- */
static void deliver_hlp(SwpState *s, Msg *m) {
    memcpy(s->upper[s->nupper], m->bytes, m->len < 7 ? m->len : 7);
    s->upper[s->nupper][m->len < 7 ? m->len : 7] = 0;
    s->nupper++;
}

/* 번호 seqno가 min..max(돌려 쓰는 번호로) 안에 있는가 */
static int swpInWindow(SwpSeqno seqno, SwpSeqno min, SwpSeqno max) {
    SwpSeqno pos = seqno - min, maxpos = max - min + 1;
    return pos < maxpos;
}

/* ---------------- 서비스 인터페이스 1: 위 계층이 부른다 ---------------- */
#define BLOCKED (-1)
static int sendSWP(SwpState *state, Msg *frame) {
    struct sendQ_slot *slot;
    u_char hbuf[HLEN];
    if (state->sendWindowNotFull == 0) return BLOCKED;         /* semWait: 창이 열릴 때까지 기다린다 */
    state->sendWindowNotFull--;
    state->hdr.SeqNum = ++state->LFS;                           /* LFS를 늘려 새 번호를 붙인다 */
    state->hdr.Flags = FLAG_HAS_DATA;
    slot = &state->sendQ[state->hdr.SeqNum % state->SWS];       /* 돌려 쓰는 칸 */
    if (slot->busy) state->collisions++;
    slot->busy = 1;
    store_swp_hdr(state->hdr, hbuf);
    msgAddHdr(frame, hbuf, HLEN);                               /* 헤더를 붙인다(캡슐화) */
    msgSaveCopy(&slot->msg, frame);                             /* 다시 보낼 사본 */
    slot->timeout = evSchedule((now > link_free[state->host] ? now : link_free[state->host]) + TIMEOUT,
                               1, state->host, state->hdr.SeqNum, NULL);   /* 타이머: 실제로 싣기 시작한 때부터 */
    send_link(state, frame);                                    /* 아래 계층으로 내려보낸다 */
    return 0;
}

static void swpTimeout(SwpState *state, SwpSeqno seq) {         /* 고치기 전 코드에서 생략된 타임아웃 처리 */
    struct sendQ_slot *slot = &state->sendQ[seq % state->SWS];
    Msg copy = slot->msg;
    if (copy.len < HLEN) return;                                /* 칸이 겹쳐 사본이 이미 지워졌다(아래 검사 3) */
    slot->timeout = evSchedule((now > link_free[state->host] ? now : link_free[state->host]) + TIMEOUT,
                               1, state->host, seq, NULL);
    send_link(state, &copy);
}

static void send_ack(SwpState *state, SwpSeqno val) {           /* prepare_ack + send(LINK, &m) */
    Msg m;
    SwpHdr h = {0, val, FLAG_ACK_VALID};
    m.len = 0;
    msgAddHdr(&m, (u_char[]){h.SeqNum, h.AckNum, h.Flags}, HLEN);
    send_link(state, &m);
}

/* ---------------- 서비스 인터페이스 2: 아래 계층이 부른다 ---------------- */
static int deliverSWP(SwpState *state, Msg *frame) {
    SwpHdr hdr;
    if (frame->len < HLEN) return 0;
    u_char *hbuf = msgStripHdr(frame, HLEN);                    /* 헤더를 떼어 읽는다 */
    load_swp_hdr(&hdr, hbuf);
    if (hdr.Flags & FLAG_ACK_VALID) {                           /* ACK: 보내는 쪽 일 */
        if (!state->ack_minus1) {
            /* 여기서의 약속: ACK 값 = 다음에 기다리는 번호. 새로 확인되는 ACK는 LAR+1..LFS+1 */
            if (swpInWindow(hdr.AckNum, state->LAR + 1, state->LFS + 1)) {
                do {
                    struct sendQ_slot *slot = &state->sendQ[state->LAR % state->SWS];
                    evCancel(slot->timeout);                    /* 타이머를 풀고 */
                    msgDestroy(&slot->msg);                     /* 사본을 지우고 */
                    slot->busy = 0;
                    state->sendWindowNotFull++;                 /* semSignal: 기다리던 전송을 깨운다 */
                    state->LAR++;
                } while (state->LAR != hdr.AckNum);
            }
        } else {
            /* 고치기 전 코드 그대로: LAR을 "확인된 마지막 번호"로 보고 AckNum을 LAR+1..LFS에서 찾는다 */
            if (swpInWindow(hdr.AckNum, state->LAR + 1, state->LFS)) {
                do {
                    struct sendQ_slot *slot = &state->sendQ[++state->LAR % state->SWS];
                    evCancel(slot->timeout);
                    msgDestroy(&slot->msg);
                    slot->busy = 0;
                    state->sendWindowNotFull++;
                } while (state->LAR != hdr.AckNum);
            }
        }
    }
    if (hdr.Flags & FLAG_HAS_DATA) {                            /* 데이터: 받는 쪽 일 */
        struct recvQ_slot *slot = &state->recvQ[hdr.SeqNum % state->RWS];   /* 고치기 전 코드의 "& RWS"를 "% RWS"로 */
        if (!swpInWindow(hdr.SeqNum, state->NFE, state->NFE + state->RWS - 1)) {
            if (state->ack_old && (SwpSeqno)(state->NFE - hdr.SeqNum) <= 128)   /* 이미 받은 번호(창 앞쪽 반) */
                send_ack(state, state->NFE);
            return 0;                                           /* 버린다 */
        }
        msgSaveCopy(&slot->msg, frame);
        slot->received = 1;
        if (hdr.SeqNum == state->NFE) {
            while (slot->received) {                            /* 빈틈없이 이어진 만큼 */
                deliver_hlp(state, &slot->msg);                 /* 위 계층으로 올리고 */
                msgDestroy(&slot->msg);
                slot->received = 0;
                slot = &state->recvQ[++state->NFE % state->RWS];   /* NFE를 민다 */
            }
            send_ack(state, state->NFE);                        /* 누적 ACK = NFE */
        }
    }
    return 0;
}

/* ---------------- 시뮬레이션 ---------------- */
static SwpState A, B;

static void init(SwpState *s, int host, int sws, int rws) {
    memset(s, 0, sizeof *s);
    s->host = host; s->SWS = sws; s->RWS = rws;
    s->LAR = 0; s->LFS = 255; s->NFE = 0;
    s->sendWindowNotFull = sws; s->ack_old = 1;
}

static int stored(SwpState *s, char *out) {                     /* 받는 쪽에 저장된 번호 목록 */
    int n = 0;
    out[0] = 0;
    for (int k = 1; k < s->RWS; k++) {
        SwpSeqno q = s->NFE + k;
        if (s->recvQ[q % s->RWS].received) n += snprintf(out + n, 64 - n, "%s%d", n ? "," : "", q);
    }
    return n;
}

/* n개를 보낸다. 끝난 시각(마지막 ACK가 닿은 때)을 돌려준다. 끝나지 않으면 -1. */
static int run(int n, int sws, int rws, int t_max, int ack_old, int ack_minus1) {
    init(&A, 0, sws, rws); init(&B, 1, sws, rws);
    A.ack_old = B.ack_old = ack_old;
    A.ack_minus1 = ack_minus1;
    if (ack_minus1) A.LAR = 255;                                /* 고치기 전 약속: 아직 아무것도 확인 안 됨 */
    nev = 0; nack = 0; now = 0; link_free[0] = link_free[1] = 0;
    memset(tries, 0, sizeof tries);
    int next = 0, done = -1;
    char buf[64];
    while (next < n) {                                          /* 위 계층이 처음에 맡길 수 있는 만큼 */
        Msg m; m.len = snprintf((char *)m.bytes, MSGLEN, "D%d", next);
        if (sendSWP(&A, &m) == BLOCKED) break;
        next++;
    }
    for (;;) {
        int best = -1;
        for (int i = 0; i < nev; i++)
            if (evq[i].alive && (best < 0 || evq[i].t < evq[best].t)) best = i;
        if (best < 0 || evq[best].t > t_max) break;
        Event e = evq[best];
        evq[best].alive = 0;
        now = e.t;
        if (e.kind == 1) {
            swpTimeout(&A, (SwpSeqno)e.seq);
            if (trace_on) printf("        (F%d 타임아웃)\n", e.seq);
        } else {
            deliverSWP(e.host == 0 ? &A : &B, &e.m);
            while (next < n) {                                  /* 창이 열렸으면 기다리던 전송 */
                Msg m; m.len = snprintf((char *)m.bytes, MSGLEN, "D%d", next);
                if (sendSWP(&A, &m) == BLOCKED) break;
                next++;
            }
        }
        if (trace_on) {
            stored(&B, buf);
            printf("%4d  %s 처리 뒤: LAR=%d LFS=%d NFE=%d LFA=%d 저장=[%s] 위로=%d개\n", now,
                   e.kind == 1 ? "타임아웃" : (e.host == 0 ? "ACK" : "프레임"),
                   A.LAR, A.LFS == 255 && next == 0 ? -1 : A.LFS, B.NFE, (B.NFE + B.RWS - 1) & 255, buf, B.nupper);
        }
        if (done < 0 && next == n && A.sendWindowNotFull == sws && B.nupper == n) done = now;
        if (done >= 0) {
            int any = 0;
            for (int i = 0; i < nev; i++) any |= evq[i].alive && evq[i].kind == 1;
            if (!any) break;
        }
        if (nev > 99000) break;
    }
    return done;
}

static int upper_ok(int n) {
    if (B.nupper != n) return 0;
    for (int i = 0; i < n; i++) {
        char want[8]; snprintf(want, sizeof want, "D%d", i);
        if (strcmp(B.upper[i], want)) return 0;
    }
    return 1;
}

#define CHECK(c) do { if (!(c)) { printf("CHECK FAILED line %d: %s\n", __LINE__, #c); exit(1); } } while (0)

int main(void) {
    int done;

    /* 1) 60번 문서의 예: SWS = RWS = 4, 프레임 6개, F2가 처음 보낼 때 사라짐 */
    printf("== 실행 추적: SWS=RWS=4, D0~D5, F2 첫 전송 분실 ==\n");
    lose_mode = 0; lose_seq = 2; lose_try = 1; lose_ack_index = -1; trace_on = 1;
    done = run(6, 4, 4, 1000, 1, 0);
    trace_on = 0;
    CHECK(done == 18 && upper_ok(6) && A.LAR == 6 && A.LFS == 5 && B.NFE == 6);

    /* 같은 예를 다시 돌리며 핵심 순간의 값을 확인한다(60번 문서의 표와 같아야 한다) */
    /* 8 ms 직후: LAR=2, LFS=5, NFE=2, 저장 3 / 15 ms 직후: NFE=6 */
    {
        int marks[][4] = {{8, 2, 5, 2}, {15, 2, 5, 6}, {18, 6, 5, 6}};
        for (int k = 0; k < 3; k++) {
            run(6, 4, 4, marks[k][0], 1, 0);
            CHECK(A.LAR == marks[k][1] && A.LFS == marks[k][2] && B.NFE == marks[k][3]);
        }
        char buf[64];
        run(6, 4, 4, 8, 1, 0);
        stored(&B, buf);
        CHECK(strcmp(buf, "3") == 0);
        run(6, 4, 4, 12, 1, 0);
        stored(&B, buf);
        CHECK(strcmp(buf, "3,4,5") == 0);
    }
    printf("60번 문서의 표와 같은 값: 8 ms(LAR 2, LFS 5, NFE 2, 저장 3), 12 ms(저장 3,4,5), 15 ms(NFE 6), 18 ms(LAR 6)\n");

    /* 2) 번호가 255에서 0으로 돌아가도 맞다: 600개, 무작위 분실 10%, 여러 씨앗, 창 2/4/8 */
    lose_mode = 1; lose_pct = 10;
    for (int w = 2; w <= 8; w *= 2)
        for (unsigned seed = 1; seed <= 20; seed++) {
            lcg = seed;
            done = run(600, w, w, 200000, 1, 0);
            CHECK(done > 0 && upper_ok(600) && A.collisions == 0);
        }
    printf("600개(번호 두 바퀴 넘게), 분실 10%%, 창 2/4/8, 씨앗 20개씩: 모두 순서대로 한 번씩, 칸 겹침 0\n");

    /* 3) 창 크기가 256의 약수가 아니면 255와 0이 같은 칸(255 %% 3 = 0 %% 3 = 0)을 써서 사본을 덮어쓴다 */
    lose_mode = 0; lose_seq = -1; lose_ack_index = -1;
    run(300, 3, 3, 200000, 1, 0);
    CHECK(A.collisions > 0);
    CHECK(255 % 3 == 0 && 0 % 3 == 0);
    printf("SWS = 3: 번호가 255 → 0으로 넘어갈 때 칸 겹침 %d번\n", A.collisions);

    /* 4) 고치기 전 코드의 "& RWS": RWS = 4일 때 번호 0~7의 칸 번호 */
    printf("SeqNum & 4  : ");
    for (int q = 0; q < 8; q++) printf("%d ", q & 4);
    printf("\nSeqNum %% 4  : ");
    for (int q = 0; q < 8; q++) printf("%d ", q % 4);
    printf("\n");
    for (int q = 0; q < 8; q++) CHECK((q & 4) == (q < 4 ? 0 : 4));   /* 칸 0과 4만 나오고, 4는 배열(0~3) 밖 */

    /* 5) 이미 받은 번호에 ACK를 다시 보내지 않으면(고치기 전 코드 그대로): 마지막 ACK 6이 사라지면 끝나지 않는다 */
    lose_mode = 0; lose_seq = 2; lose_try = 1; lose_ack_index = 2;  /* ACK 1, ACK 2 다음 세 번째 ACK가 ACK 6 */
    {
        int n_ok = run(6, 4, 4, 1000, 1, 0);
        int n_bad = run(6, 4, 4, 1000, 0, 0);
        printf("마지막 ACK 분실: ACK 다시 보냄 → 끝난 시각 %d ms / 다시 안 보냄 → %s\n", n_ok,
               n_bad < 0 ? "1000 ms까지 끝나지 않음" : "끝남");
        CHECK(n_ok > 0 && n_bad < 0);
    }

    /* 6) 고치기 전 코드처럼 받는 쪽은 ACK = NFE를 보내는데, 보내는 쪽은 "확인된 마지막 번호" 약속으로 읽으면:
     *    F1이 사라진 채 ACK 1(=F0만 받음)을 받은 보내는 쪽이 F1까지 확인된 것으로 지워 버린다 */
    lose_seq = 1; lose_try = 1; lose_ack_index = -1;
    done = run(6, 4, 4, 2000, 1, 1);
    printf("ACK 약속이 엇갈린 조합, F1 분실: 위 계층이 받은 개수 %d개, %s\n", B.nupper,
           done < 0 ? "끝나지 않음" : "끝남");
    CHECK(done < 0 && B.nupper == 1);
    done = run(6, 4, 4, 2000, 1, 0);
    CHECK(done > 0 && upper_ok(6));

    /* 7) 번호가 넘어가는 자리의 받는 쪽(문서의 카드): RWS = 4, NFE = 254, 255와 0을 저장해 둔 채 254가 온다 */
    {
        init(&A, 0, 4, 4); init(&B, 1, 4, 4);
        nev = 0; nack = 0; now = 0; lose_mode = 0; lose_seq = -1; lose_ack_index = -1;
        B.NFE = 254;
        SwpSeqno pre[2] = {255, 0};
        for (int k = 0; k < 2; k++) {
            Msg m; m.len = snprintf((char *)m.bytes, MSGLEN, "X%d", pre[k]);
            u_char h[HLEN] = {pre[k], 0, FLAG_HAS_DATA};
            msgAddHdr(&m, h, HLEN);
            deliverSWP(&B, &m);
        }
        CHECK(B.nupper == 0 && B.recvQ[255 % 4].received && B.recvQ[0 % 4].received && nev == 0);  /* 저장만, ACK 없음 */
        Msg m; m.len = snprintf((char *)m.bytes, MSGLEN, "X254");
        u_char h[HLEN] = {254, 0, FLAG_HAS_DATA};
        msgAddHdr(&m, h, HLEN);
        deliverSWP(&B, &m);
        CHECK(B.nupper == 3 && !strcmp(B.upper[0], "X254") && !strcmp(B.upper[1], "X255") && !strcmp(B.upper[2], "X0"));
        CHECK(B.NFE == 1 && nev == 1 && evq[0].m.bytes[1] == 1);   /* ACK 1 하나 */
        CHECK(254 % 4 == 2 && 255 % 4 == 3 && 0 % 4 == 0 && 1 % 4 == 1);
        printf("NFE = 254에서 254 도착: 칸 2, 3, 0을 차례로 올리고 칸 1에서 멈춤, NFE = 1, ACK 1\n");
    }

    printf("ALL CHECKS PASSED\n");
    return 0;
}
```
{% endraw %}
