---
layout: "note"
title: "61_sequence-number-space_verify.py"
display_title: "61_sequence-number-space_verify.py"
kind: "code"
kind_label: "코드 · 검증"
num: "61"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/sequence-number-space/"
parent_title: "순서 번호 공간"
description: "컴퓨터 통신 · 순서 번호 공간 검증 코드"
sitemap: false
permalink: "/studies/computer-communication/code/61_sequence-number-space_verify/"
---
{% raw %}
[순서 번호 공간](/Hongs_Blog/studies/computer-communication/sequence-number-space/) 문서의 검증 코드다. `if __name__ == "__main__":` 아래가 자체 테스트다.

```python
# 순서 번호 공간 문서의 주장을 검사한다.
# 실행: python3 -I 61_sequence-number-space_verify.py  (표준 라이브러리만 씀)
#
# 모형: 점대점 링크(먼저 보낸 것이 먼저 닿고, 순서는 바뀌지 않음. 대신 아무 프레임·ACK나 사라질 수 있음).
# 번호는 N개(0..N-1)를 돌려 쓴다. 보내는 쪽 창 SWS, 받는 쪽 창 RWS.
# 약속: 데이터 n까지 받으면 ACK n+1(누적 ACK). 받는 쪽은 창 안의 순서 어긋난 프레임을 저장하고,
#       창 밖의 번호가 오면 버리고 지금의 ACK를 다시 보낸다.
# 받는 쪽은 실제 일련번호를 모르고 "번호 mod N"만 본다. 창 안의 칸 중 그 번호와 맞는 칸이 있으면 그 칸의 프레임이라고 믿는다.
# 믿은 일련번호가 실제와 다르면 "옛 프레임을 새것으로 받음" 오류다.
# 모든 사건 순서(보내기, 다시 보내기, 도착, 분실)를 너비 우선으로 빠짐없이 따라가 오류가 나오는지 본다.
from collections import deque


def explore(N, SWS, RWS, K=None, cap=3):
    """오류에 이르는 사건 순서가 있으면 그 순서를, 없으면 None을 돌려준다.
    K: 보낼 프레임의 총수(일련번호 0..K-1), cap: 한 방향 링크 안에 동시에 있을 수 있는 최대 개수"""
    if K is None:
        K = N + SWS + 1
    start = (0, -1, 0, frozenset(), (), ())          # LAR, LFS, NFE, 저장한 일련번호, 가는 프레임, 오는 ACK
    seen = {start: None}
    q = deque([start])
    while q:
        st = q.popleft()
        LAR, LFS, NFE, buf, fq, bq = st
        nxt = []
        # 보내는 쪽: 새 프레임
        if LFS - LAR + 1 < SWS and LFS + 1 < K and len(fq) < cap:
            nxt.append(("보냄 F%d" % ((LFS + 1) % N), (LAR, LFS + 1, NFE, buf, fq + (LFS + 1,), bq)))
        # 보내는 쪽: 확인 안 된 프레임 아무거나 다시(타임아웃)
        for a in range(LAR, LFS + 1):
            if len(fq) < cap:
                nxt.append(("다시 F%d" % (a % N), (LAR, LFS, NFE, buf, fq + (a,), bq)))
        if fq:
            a, rest = fq[0], fq[1:]
            nxt.append(("F%d 사라짐" % (a % N), (LAR, LFS, NFE, buf, rest, bq)))
            s = a % N
            pos = (s - NFE) % N
            if pos < RWS:                            # 받는 쪽은 창 안의 프레임이라고 믿는다
                believed = NFE + pos
                if believed != a:
                    return path(seen, st) + ["F%d 도착: 받는 쪽은 %d번째로 믿지만 실제는 %d번째" % (s, believed, a)]
                nb, nn = set(buf) | {a}, NFE
                while nn in nb:
                    nb.discard(nn)
                    nn += 1
                acks = bq + (nn,) if (a == NFE and len(bq) < cap) else bq
                nxt.append(("F%d 도착" % s, (LAR, LFS, nn, frozenset(nb), rest, acks)))
            else:                                    # 창 밖: 버리고 ACK를 다시
                acks = bq + (NFE,) if len(bq) < cap else bq
                nxt.append(("F%d 도착(창 밖)" % s, (LAR, LFS, NFE, buf, rest, acks)))
        if bq:
            v, rest = bq[0], bq[1:]
            nxt.append(("ACK %d 사라짐" % (v % N), (LAR, LFS, NFE, buf, fq, rest)))
            pos = (v % N - LAR) % N                  # 보내는 쪽도 번호 mod N만 본다
            if 1 <= pos <= LFS + 1 - LAR:
                if LAR + pos != v:
                    return path(seen, st) + ["ACK 오해"]
                nxt.append(("ACK %d 도착" % (v % N), (v, LFS, NFE, buf, fq, rest)))
            else:
                nxt.append(("ACK %d 도착(무시)" % (v % N), (LAR, LFS, NFE, buf, fq, rest)))
        for label, ns in nxt:
            if ns not in seen:
                seen[ns] = (st, label)
                q.append(ns)
    return None


def path(seen, st):
    out = []
    while seen[st] is not None:
        st, label = seen[st]
        out.append(label)
    return out[::-1]


if __name__ == "__main__":
    # 1) 작은 공간 전수 검사: 오류가 있는 것은 정확히 SWS + RWS > N일 때다
    for N in range(2, 7):
        for SWS in range(1, N + 2):
            for RWS in range(1, SWS + 1):
                bad = explore(N, SWS, RWS) is not None
                assert bad == (SWS + RWS > N), (N, SWS, RWS, bad)
    print("N = 2..6, RWS <= SWS <= N+1 전수 검사: 오류 <=> SWS + RWS > N")

    # 2) 3비트(N = 8)의 대표 경우
    cases = {(7, 7): True, (5, 5): True, (4, 4): False, (7, 1): False, (8, 1): True, (6, 2): False, (6, 3): True}
    for (sws, rws), want in cases.items():
        got = explore(8, sws, rws, cap=2) is not None
        assert got == want, (sws, rws, got)
        print(f"N=8 SWS={sws} RWS={rws}: {'오류 있음' if got else '안전'}")

    # 3) 예제 그림: 번호 0..3(N = 4), 창 3, 순서 어긋난 프레임을 저장(SWS = RWS = 3) → 오류.
    ce = explore(4, 3, 3)
    assert ce is not None
    print("N=4, SWS=RWS=3 반례:", " → ".join(ce))
    # 번호를 8개로 늘리면 같은 창 3이 안전하다
    assert explore(8, 3, 3, cap=2) is None

    # 4) 규칙 SWS < (MaxSeqNum + 1)/2, MaxSeqNum = 번호 개수로 읽은 최대 창 = SWS = RWS일 때 안전한 최대 창
    for bits in range(1, 9):
        n = 2 ** bits
        rule_max = max(w for w in range(1, n + 1) if w < (n + 1) / 2)
        safe_max = max(w for w in range(1, n + 1) if 2 * w <= n)
        assert rule_max == safe_max == n // 2
    assert max(w for w in range(1, 9) if w < (7 + 1) / 2) == 3            # "가장 큰 번호 7"로 읽으면 3(안전하지만 하나 덜 씀)
    assert max(w for w in range(1, 257) if w < (256 + 1) / 2) == 128       # 8비트 번호: 창 128까지
    print("SWS < (MaxSeqNum+1)/2, MaxSeqNum = 번호 개수: 1~8비트 모두 SWS + RWS <= N의 최대 창(N/2)과 같다")

    # 5) 문서의 카드: 4비트 번호(N = 16). 링크 안에 한 방향으로 하나씩만 있는 경우까지 따라간다(cap=1).
    #    안전 쪽은 문서의 증명이 모든 경우를 덮고, 여기서는 경계의 바로 바깥이 실제로 깨지는지를 본다.
    for (sws, rws), want in {(15, 1): False, (16, 1): True, (8, 8): False, (9, 8): True,
                             (12, 4): False, (13, 4): True}.items():
        got = explore(16, sws, rws, cap=1) is not None
        assert got == want, (sws, rws, got)
    print("N=16: 버리는 GBN 최대 15, SR(SWS=RWS) 최대 8, RWS=4면 SWS 최대 12 (하나 더 늘리면 반례)")
    ce = explore(8, 5, 5, cap=1)
    assert ce[-2:] == ["다시 F0", "F0 도착: 받는 쪽은 8번째로 믿지만 실제는 0번째"]
    print("N=8, SWS=RWS=5 반례:", " → ".join(ce))
    print("ALL CHECKS PASSED")
```
{% endraw %}
