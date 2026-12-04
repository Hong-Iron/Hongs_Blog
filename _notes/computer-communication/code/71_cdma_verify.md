---
layout: "note"
title: "71_cdma_verify.py"
display_title: "71_cdma_verify.py"
kind: "code"
kind_label: "코드 · 검증"
num: "71"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/cdma/"
parent_title: "CDMA"
description: "컴퓨터 통신 · CDMA 검증 코드"
sitemap: false
permalink: "/studies/computer-communication/code/71_cdma_verify/"
---
{% raw %}
[CDMA](/Hongs_Blog/studies/computer-communication/cdma/) 문서의 검증 코드다. `if __name__ == "__main__":` 아래가 자체 테스트다.

```python
# CDMA 문서의 주장과 수치를 확인한다.
# 칩과 데이터는 +1/-1로 쓴다. 0/1 비트와 맞출 때는 0 -> +1, 1 -> -1로 바꾼다(그러면 XOR이 곱셈이 된다).
# 송신: 사용자 i는 데이터 값 d_i(+1 또는 -1)에 자기 코드 c_i(칩 M개)를 곱해 보낸다.
# 채널: 같은 순간의 칩끼리 더해진다. Z = sum_i d_i * c_i
# 수신: d_A = (Z . c_A) / M  (내적을 칩 수로 나눈다)
# 실행: ~/.venvs/vault-plots/bin/python -I 71_cdma_verify.py  (numpy 필요)
import itertools

import numpy as np


def walsh(m):
    """m x m 월시-아다마르 행렬(m은 2의 거듭제곱). 행끼리 서로 직교한다."""
    h = np.array([[1]])
    while h.shape[0] < m:
        h = np.block([[h, h], [h, -h]])
    return h


def send(data, codes):
    """data[i]: 사용자 i의 데이터 값 목록(+1/-1, 0이면 그 비트 시간에 보내지 않음)."""
    n_bits = len(data[0])
    m = len(codes[0])
    z = np.zeros(n_bits * m, dtype=float)
    for d, c in zip(data, codes):
        z += np.concatenate([b * np.asarray(c) for b in d])
    return z


def recover(z, code):
    m = len(code)
    return np.array([np.dot(z[k * m:(k + 1) * m], code) / m for k in range(len(z) // m)])


if __name__ == "__main__":
    # 1. 문서 '예시로 보기'의 두 사용자 예
    cA = np.array([1, -1, 1, -1])
    cB = np.array([1, 1, -1, -1])
    cC = np.array([1, -1, -1, 1])
    assert cA @ cB == 0 and cA @ cA == 4
    z = send([[+1, -1], [+1, +1]], [cA, cB])
    assert list(z) == [2, 0, 0, -2, 0, 2, -2, 0], z
    assert list(recover(z, cA)) == [1, -1]
    assert list(recover(z, cB)) == [1, 1]
    assert list(recover(z, cC)) == [0, 0]           # 잘못된 키는 0
    assert z[:4] @ cA == 4 and z[4:] @ cA == -4

    # 2. 카드 C2: 세 사용자, 4칩. A=+1, B=-1, C=+1
    zc2 = send([[+1], [-1], [+1]], [cA, cB, cC])
    assert list(zc2) == [1, -3, 1, 1], zc2
    assert recover(zc2, cA)[0] == 1 and recover(zc2, cB)[0] == -1 and recover(zc2, cC)[0] == 1

    # 3. 월시 코드: 길이 M이면 서로 직교하는 코드가 정확히 M개. 무작위 데이터로 모두 복원
    rng = np.random.default_rng(7)
    for m in (4, 8, 16, 64):
        H = walsh(m)
        assert np.array_equal(H @ H.T, m * np.eye(m))
        data = rng.choice([-1, 1], size=(m, 50))
        zz = send(list(data), list(H))
        for i in range(m):
            assert np.array_equal(recover(zz, H[i]), data[i])
        assert np.linalg.matrix_rank(H) == m        # 직교 벡터는 선형독립 -> M개를 넘을 수 없다

    # 4. 4칩 +1/-1 코드 가운데 서로 직교하는 것은 최대 4개(전수 탐색)
    allc = [np.array(v) for v in itertools.product([1, -1], repeat=4)]
    best = 0
    for r in range(1, 6):
        for combo in itertools.combinations(range(16), r):
            if all(allc[i] @ allc[j] == 0 for i, j in itertools.combinations(combo, 2)):
                best = max(best, r)
    assert best == 4

    # 5. 반례: 직교하지 않는 코드(카드 C4, 문서 '자주 하는 오해')
    nA = np.array([1, 1, 1, 1])
    nB = np.array([1, 1, 1, -1])
    nC = np.array([1, 1, -1, 1])
    assert nA @ nB == 2 and nA @ nC == 2
    zn = send([[+1], [-1], [-1]], [nA, nB, nC])
    assert list(zn) == [-1, -1, 1, 1], zn
    assert recover(zn, nA)[0] == 0                  # A가 +1을 보냈는데 0: 판정 불가
    zn2 = send([[+1], [-1]], [nA, nB])
    assert list(zn2) == [0, 0, 0, 2] and recover(zn2, nA)[0] == 0.5 and recover(zn2, nB)[0] == -0.5
    # 두 사용자만이라도 A가 B보다 세 배 세게 들어오면 B의 판정이 뒤집힌다(멀고 가까움 문제)
    zn3 = 3 * (+1) * nA + (-1) * nB
    assert list(zn3) == [2, 2, 2, 4] and np.dot(zn3, nB) / 4 == 0.5   # B는 -1을 보냈는데 +1로 읽힘

    # 카드 C4: 칩 2개, 서로 다르지만 직교하지 않는 코드 (+1,+1), (-1,-1). 둘 다 +1을 보내면 Z = (0,0)
    z4 = send([[+1], [+1]], [np.array([1, 1]), np.array([-1, -1])])
    assert list(z4) == [0, 0] and recover(z4, np.array([1, 1]))[0] == 0
    assert np.array([1, 1]) @ np.array([-1, -1]) == -2

    # 6. 직교 코드에서는 세기가 달라도 서로 간섭하지 않는다
    zp = 10 * (+1) * cA + 1 * (-1) * cB
    assert np.dot(zp, cB) / 4 == -1 and np.dot(zp, cA) / 4 == 10

    # 7. 칩 시점이 한 칸 어긋나면 월시 코드도 직교가 깨진다(동기화가 필요한 이유)
    shifted = np.roll(cB, 1)                         # (-1, 1, 1, -1)
    assert cA @ shifted != 0 or cC @ shifted != 0
    assert int(cC @ shifted) == -4                   # C의 코드와 완전히 겹친다

    # 8. 무작위(직교하지 않는) 코드로 사용자 수를 늘리면 오류가 서서히 는다(소프트 용량)
    m = 64
    errs = {}
    for users in (4, 16, 32, 64, 128):
        codes = rng.choice([-1, 1], size=(users, m))
        data = rng.choice([-1, 1], size=(users, 200))
        zz = send(list(data), list(codes))
        wrong = sum(int(np.sum(np.sign(recover(zz, codes[i]) + 1e-9) != data[i])) for i in range(users))
        errs[users] = wrong / (users * 200)
    assert errs[4] < 0.01 and errs[128] > errs[16]
    print("random-code bit error rate by users (M=64):", {k: round(v, 3) for k, v in errs.items()})

    # 9. 6칩 파형 예: A는 1101, B는 0100을 서로 다른 무작위 키로 XOR해 보낸다.
    #    여기서만 1 -> +1, 0 -> -1로 바꾼다. 그러면 XOR 결과의 부호가 뒤집혀(-1을 곱한 꼴) 수신 결과도 뒤집혀 나온다.
    to_pm = lambda bits: np.array([2 * int(b) - 1 for b in bits])
    KA, KB = "100110010100100010110011", "010101001110101000010111"
    DA, DB = "1101", "0100"
    xor = lambda D, K: "".join(str(int(D[i // 6]) ^ int(K[i])) for i in range(len(K)))
    TA, TB = xor(DA, KA), xor(DB, KB)
    assert TA == "011001101011100010001100" and TB == "010101110001101000010111"   # 예제 그림의 Data XOR Key 줄
    zs = to_pm(TA) + to_pm(TB)
    sums_A = [int((zs * to_pm(KA))[6 * k:6 * k + 6].sum()) for k in range(4)]
    sums_B = [int((zs * to_pm(KB))[6 * k:6 * k + 6].sum()) for k in range(4)]
    assert sums_A == [-8, -6, 8, -4] and sums_B == [8, -6, 8, 4]
    outA = "".join("1" if v > 0 else "0" for v in sums_A)
    outB = "".join("1" if v > 0 else "0" for v in sums_B)
    assert outA == "0010" and outB == "1011"                  # 예제 그림의 Comparator Output 0010
    inv = lambda s_: "".join("1" if c == "0" else "0" for c in s_)
    assert inv(outA) == DA and inv(outB) == DB                # 뒤집으면 보낸 데이터
    interf = [int((to_pm(TB) * to_pm(KA))[6 * k:6 * k + 6].sum()) for k in range(4)]
    assert interf == [-2, 0, 2, 2] and max(map(abs, interf)) < 6   # 무작위 키라 간섭이 0은 아니지만 6보다 작다

    # 10. TDM과 비교: 같은 칩 속도에서 M개 슬롯 TDM도 M명. 직교 코드 CDMA의 상한도 M명
    print("orthogonal codes for M=4,8,16,64:", [walsh(k).shape[0] for k in (4, 8, 16, 64)])
    print("example Z =", z.astype(int).tolist(), "| C2 Z =", zc2.astype(int).tolist(), "| nonorth Z =", zn.astype(int).tolist())
    print("ALL CHECKS PASSED")
```
{% endraw %}
