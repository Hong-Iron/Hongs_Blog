---
layout: "note"
title: "76_network-adapter_impl.c"
display_title: "76_network-adapter_impl.c"
kind: "code"
kind_label: "코드 · 구현"
num: "76"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/network-adapter/"
parent_title: "네트워크 어댑터"
description: "컴퓨터 통신 · 네트워크 어댑터 구현 코드"
sitemap: false
permalink: "/studies/computer-communication/code/76_network-adapter_impl/"
---
{% raw %}
[네트워크 어댑터](/Hongs_Blog/studies/computer-communication/network-adapter/) 문서의 구현 코드다.

```c
/*
 * 네트워크 어댑터의 상태 제어 레지스터(CSR)를 비트 마스크로 읽고 쓰는 흉내.
 * 비트 상수는 LANCE 이더넷 칩(AMD Am7990)의 CSR0에서 온 값이다.
 *   RW  : CPU가 읽고 쓸 수 있다
 *   RC  : 어댑터가 1로 켜고, CPU는 읽은 뒤 그 비트에 1을 써서 끈다
 *   RW1 : CPU가 1을 쓰면 동작이 시작된다(0을 쓰는 것은 아무 효과가 없다)
 * 진짜 장치에서는 csr이 특정 메모리 주소에 묶인 레지스터이고 volatile 포인터로 접근한다.
 * 여기서는 보통 변수 하나로 흉내 내고, 어댑터가 하는 일은 adapter_*() 함수로 대신한다.
 * 실행: gcc -Wall -o <볼트 밖 폴더>/x76 76_network-adapter_impl.c && <볼트 밖 폴더>/x76
 */
#include <assert.h>
#include <stdint.h>
#include <stdio.h>

#define LE_RINT 0x0400 /* Received packet Interrupt (RC) */
#define LE_TINT 0x0200 /* Transmitted packet Interrupt (RC) */
#define LE_IDON 0x0100 /* Initialization Done (RC) */
#define LE_IENA 0x0040 /* Interrupt Enable (RW) */
#define LE_INIT 0x0001 /* Initialize (RW1) */

#define RC_BITS (LE_RINT | LE_TINT | LE_IDON)

static uint16_t csr; /* 어댑터 안의 레지스터 */

/* CPU가 레지스터에 값을 쓸 때 어댑터가 받아들이는 규칙 */
static void cpu_write(uint16_t v) {
    uint16_t rc_clear = v & RC_BITS;          /* RC 비트: 1을 쓴 자리를 끈다 */
    csr &= (uint16_t)~rc_clear;
    csr = (uint16_t)((csr & ~LE_IENA) | (v & LE_IENA)); /* RW 비트: 쓴 값 그대로 */
    if (v & LE_INIT) {                        /* RW1 비트: 1을 쓰면 초기화를 시작 */
        csr |= LE_INIT;
    }
}

static uint16_t cpu_read(void) { return csr; }

/* 어댑터 쪽에서 일어나는 일 */
static void adapter_finish_init(void) { csr = (uint16_t)((csr & ~LE_INIT) | LE_IDON); }
static void adapter_received(void) { csr |= LE_RINT; }
static void adapter_sent(void) { csr |= LE_TINT; }

/* 인터럽트 선이 켜지는 조건: 인터럽트가 허용되어 있고, 알릴 사건이 하나라도 있다 */
static int interrupt_line(void) { return (csr & LE_IENA) && (csr & RC_BITS); }

int main(void) {
    /* 1) 드라이버가 초기화를 명령하면서 인터럽트를 허용한다 */
    cpu_write(LE_INIT | LE_IENA);
    assert(cpu_read() == (LE_INIT | LE_IENA));
    adapter_finish_init();
    assert(cpu_read() & LE_IDON);
    assert(interrupt_line());
    cpu_write(LE_IDON | LE_IENA);             /* 확인했으니 IDON을 끈다 */
    assert(cpu_read() == LE_IENA);
    assert(!interrupt_line());

    /* 2) 프레임 하나를 받고, 동시에 보내기도 끝났다 */
    adapter_received();
    adapter_sent();
    uint16_t v = cpu_read();
    printf("CSR after rx+tx: 0x%04X\n", v);
    assert(v == 0x0640);                      /* RINT | TINT | IENA */
    assert((v & LE_RINT) != 0 && (v & LE_TINT) != 0 && (v & LE_IDON) == 0);

    /* 3) 인터럽트 처리기: 받은 것만 먼저 처리하고 RINT만 끈다 */
    cpu_write(LE_RINT | LE_IENA);
    assert(cpu_read() == (LE_TINT | LE_IENA)); /* TINT는 아직 남아 있다 */
    assert(interrupt_line());
    cpu_write(LE_TINT | LE_IENA);
    assert(cpu_read() == LE_IENA);

    /* 4) 0을 써도 RC 비트는 꺼지지 않는다: 흔한 실수 */
    adapter_received();
    cpu_write(LE_IENA);                       /* RINT 자리에 0을 씀 */
    assert(cpu_read() & LE_RINT);

    /* 5) 인터럽트를 끄면 사건이 있어도 CPU를 부르지 않는다(대신 CPU가 레지스터를 직접 들여다봐야 한다) */
    cpu_write(0);
    assert(cpu_read() == LE_RINT);
    assert(!interrupt_line());

    /* 6) 확인 문제 C2: CSR이 0x0540(RINT, IDON, IENA)일 때 CPU가 0x0440을 쓰면 0x0140이 된다 */
    csr = LE_RINT | LE_IDON | LE_IENA;
    assert(cpu_read() == 0x0540);
    cpu_write(0x0440);                        /* RINT 자리에 1, IENA 자리에 1, IDON 자리에 0 */
    printf("CSR after writing 0x0440 to 0x0540: 0x%04X\n", cpu_read());
    assert(cpu_read() == 0x0140);             /* RINT만 꺼지고 IDON은 남는다 */
    assert(interrupt_line());                 /* IDON이 남아 있어 인터럽트 선은 아직 켜져 있다 */

    printf("ALL CHECKS PASSED\n");
    return 0;
}
```
{% endraw %}
