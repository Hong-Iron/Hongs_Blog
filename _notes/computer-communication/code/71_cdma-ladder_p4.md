---
layout: "note"
title: "71_cdma-ladder_p4.py"
display_title: "71_cdma-ladder_p4.py"
kind: "code"
kind_label: "코드 · 문제 4 풀이"
num: "71"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/cdma-ladder/"
parent_title: "CDMA 예제 사다리"
description: "컴퓨터 통신 · CDMA 예제 사다리 문제 4 풀이 코드"
sitemap: false
permalink: "/studies/computer-communication/code/71_cdma-ladder_p4/"
---
{% raw %}
[CDMA 예제 사다리](/Hongs_Blog/studies/computer-communication/cdma-ladder/) 문서의 문제 4 풀이 코드다. `if __name__ == "__main__":` 아래가 자체 테스트다.

```python
# CDMA 예제 사다리의 네 문제 답을 확인한다.
# 비트는 0 -> +1, 1 -> -1로 바꾼다. 보내지 않으면 0. 받는 쪽은 (Z . c) / M의 부호로 비트를 정하고, 0이면 "보내지 않음"이다.
# 실행: python3 -I 71_cdma-ladder_p4.py  (표준 라이브러리만 씀)


def walsh(m):
    h = [[1]]
    while len(h) < m:
        h = [row + row for row in h] + [row + [-x for x in row] for row in h]
    return h


def to_pm(bit):
    return {None: 0, 0: 1, 1: -1}[bit]


def send(bits_by_user, codes):
    """bits_by_user[u]: 사용자 u가 비트 시간마다 보내는 비트 목록(None이면 보내지 않음)."""
    m = len(codes[0])
    n = len(bits_by_user[0])
    z = [0] * (n * m)
    for bits, code in zip(bits_by_user, codes):
        for k, b in enumerate(bits):
            for j in range(m):
                z[k * m + j] += to_pm(b) * code[j]
    return z


def dot(a, b):
    return sum(x * y for x, y in zip(a, b))


def recover(z, code):
    m = len(code)
    out = []
    for k in range(len(z) // m):
        s = dot(z[k * m:(k + 1) * m], code)
        out.append((s, s // m, None if s == 0 else (0 if s > 0 else 1)))
    return out


if __name__ == "__main__":
    W4 = walsh(4)
    w0, w1, w2, w3 = W4
    assert W4 == [[1, 1, 1, 1], [1, -1, 1, -1], [1, 1, -1, -1], [1, -1, -1, 1]]

    # 문제 1: A = w0, B = w3. A는 0, 1, B는 1, 1
    z1 = send([[0, 1], [1, 1]], [w0, w3])
    assert z1 == [0, 2, 2, 0, -2, 0, 0, -2]
    assert recover(z1, w0) == [(4, 1, 0), (-4, -1, 1)]
    assert recover(z1, w3) == [(-4, -1, 1), (-4, -1, 1)]

    # 문제 2: A = w1, B = w2, C = w3. A = 1, B = 1, C = 0
    z2 = send([[1], [1], [0]], [w1, w2, w3])
    assert z2 == [-1, -1, -1, 3]
    assert recover(z2, w3) == [(4, 1, 0)]
    assert recover(z2, w1) == [(-4, -1, 1)] and recover(z2, w2) == [(-4, -1, 1)]

    # 문제 3: 받은 Z에서 세 사용자의 비트를 찾는다. 둘째 비트 시간에 B는 보내지 않는다
    z3 = send([[0, 1], [1, None], [1, 0]], [w1, w2, w3])
    assert z3 == [-1, -1, 3, -1, 0, 0, -2, 2]
    assert [r[2] for r in recover(z3, w1)] == [0, 1]
    assert [r[2] for r in recover(z3, w2)] == [1, None]
    assert [r[2] for r in recover(z3, w3)] == [1, 0]
    assert [r[0] for r in recover(z3, w2)] == [-4, 0]

    # 문제 4: 8칩 월시 코드
    W8 = walsh(8)
    assert W8[1] == [1, -1, 1, -1, 1, -1, 1, -1]
    assert W8[2] == [1, 1, -1, -1, 1, 1, -1, -1]
    assert W8[5] == [1, -1, 1, -1, -1, 1, -1, 1]
    assert W8[7] == [1, -1, -1, 1, -1, 1, 1, -1]
    assert all(dot(W8[i], W8[j]) == (8 if i == j else 0) for i in range(8) for j in range(8))
    # (나) A = 행 1, B = 행 2, C = 행 5. A = 1, B = 0, C = 1
    z4 = send([[1], [0], [1]], [W8[1], W8[2], W8[5]])
    assert z4 == [-1, 3, -3, 1, 1, 1, -1, -1], z4
    # (다) B 꺼내기
    assert recover(z4, W8[2]) == [(8, 1, 0)]
    assert recover(z4, W8[1]) == [(-8, -1, 1)] and recover(z4, W8[5]) == [(-8, -1, 1)]
    # (라) 아무도 쓰지 않는 행 7로 꺼내면 0
    assert recover(z4, W8[7]) == [(0, 0, None)]
    # (마) B가 세 배 세게 와도 A의 결과는 그대로
    zs = [3 * to_pm(0) * c for c in W8[2]]
    zs = [a + b + c for a, b, c in zip([to_pm(1) * x for x in W8[1]], zs, [to_pm(1) * x for x in W8[5]])]
    assert dot(zs, W8[1]) == -8 and dot(zs, W8[2]) == 24
    # (바) 칩 8개면 서로 직교하는 코드는 8개까지: 8개 행 모두 직교, 9번째는 불가(선형독립 개수)
    assert len(W8) == 8
    print("Z1 =", z1, "| Z2 =", z2, "| Z3 =", z3, "| Z4 =", z4)
    print("ALL CHECKS PASSED")
```
{% endraw %}
