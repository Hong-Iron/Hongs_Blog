---
layout: "note"
title: "66_csma-cd_verify.py"
display_title: "66_csma-cd_verify.py"
kind: "code"
kind_label: "코드 · 검증"
num: "66"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/csma-cd/"
parent_title: "CSMA/CD"
description: "컴퓨터 통신 · CSMA/CD 검증 코드"
sitemap: false
permalink: "/studies/computer-communication/code/66_csma-cd_verify/"
---
{% raw %}
[CSMA/CD](/Hongs_Blog/studies/computer-communication/csma-cd/) 문서의 검증 코드다. `if __name__ == "__main__":` 아래가 자체 테스트다.

```python
"""CSMA/CD 문서의 수치와 주장 검증.

문서: 66.CSMA-CD (최소 프레임 길이, 충돌 감지 시각, 정확성의 두 성질, 이진 지수 백오프의 확률과 최대 대기, 카드 C2·C3·C5)
단위: 시간은 μs, 전송률은 Mbps(= 비트/μs). 신호 속도는 2 x 10^8 m/s = 200 m/μs.
실행: python3 -I 66_csma-cd_verify.py   (표준 라이브러리만 씀)
"""
import random
from fractions import Fraction as F

V = 200          # m/μs
SLOT = F(512)    # 슬롯 = 512비트 시간


def min_frame_bits(rtt_us, rate_mbps):
    """보내는 쪽이 최악 왕복 시간 동안 계속 보내고 있으려면 필요한 비트 수."""
    return F(rtt_us) * rate_mbps


def worst_case(length_m, eps_us=F(0)):
    """버스 양 끝의 A(0 m), B(length_m). A가 0에 보내기 시작하고,
    B는 A의 신호가 닿기 eps 전에 보내기 시작한다.
    돌려주는 값: (B가 충돌을 아는 시각, A가 충돌을 아는 시각, 두 신호가 만나는 위치 m)"""
    d = F(length_m, V)
    b_start = d - eps_us
    b_detect = d                                   # A의 첫 비트가 B에 닿는 순간
    a_detect = b_start + d                         # B의 첫 비트가 A에 닿는 순간
    meet_x = (V * b_start + length_m) / 2          # V*t = x 와 V*(t-b_start) = length - x
    return b_detect, a_detect, meet_x


def backoff_size(n):
    return 2 ** min(n, 10)


def recollide_prob_exact(n):
    """n번째 충돌 뒤 두 노드가 같은 k를 뽑을 확률."""
    return F(1, backoff_size(n))


def two_station_rounds(rng):
    """두 노드가 충돌을 되풀이하다 처음으로 다른 k를 뽑을 때까지의 충돌 횟수."""
    n = 1
    while True:
        s = backoff_size(n)
        if rng.randrange(s) != rng.randrange(s):
            return n
        n += 1


if __name__ == "__main__":
    # 1. 최소 프레임: 10 Mbps, 51.2 μs -> 512비트 = 64바이트, 몸통 최소 46바이트
    bits = min_frame_bits(F("51.2"), 10)
    assert bits == 512 and bits / 8 == 64
    assert 64 - (6 + 6 + 2 + 4) == 46
    # 100 Mbps에서 512비트는 5.12 μs, 1 Gbps에서 0.512 μs
    assert SLOT / 100 == F("5.12") and SLOT / 1000 == F("0.512")
    print("[OK] 최소 프레임 512비트 = 64바이트, 몸통 46바이트, 100 Mbps 슬롯 5.12 μs")

    # 2. 2,500 m에서 선을 지나는 시간만: 편도 12.5 μs, 왕복 25 μs (51.2 μs의 절반도 안 됨)
    assert F(2500, V) == F("12.5") and 2 * F(2500, V) == 25
    print("[OK] 2,500 m 왕복 전파 시간 25 μs")

    # 3. 최악 충돌 시나리오: A가 충돌을 아는 시각은 2d에 다가간다
    for L in (500, 1000, 2500):
        d = F(L, V)
        b_det, a_det, x = worst_case(L, eps_us=F(1, 10))
        assert b_det == d and a_det == 2 * d - F(1, 10)
        assert 0 < L - x < 20                      # B 바로 옆에서 만난다
    b_det, a_det, x = worst_case(1000, eps_us=F(1, 10))
    assert b_det == 5 and a_det == F("9.9")
    assert a_det * 10 == 99                        # 10 Mbps면 A는 99비트를 보낸 뒤 안다
    print("[OK] 1 km 버스: B는 5 μs, A는 9.9 μs에 충돌을 안다(99비트 보낸 뒤)")

    # 4. 그림 66 fig1의 값: d = 25.6 μs, B는 25 μs에 시작 -> A는 50.6 μs에 안다
    d = F("25.6")
    L = d * V
    b_det, a_det, _ = worst_case(L, eps_us=F("0.6"))
    assert b_det == d and a_det == F("50.6") and 2 * d == F("51.2")
    print("[OK] 그림 1: A는 50.6 μs(2d = 51.2 μs 바로 전)에 충돌을 안다")

    # 5. 백오프 범위와 최대 대기 시간
    table = {n: (backoff_size(n), (backoff_size(n) - 1) * F("51.2")) for n in (1, 2, 3, 5, 10, 12)}
    assert table[1] == (2, F("51.2")) and table[2] == (4, F("153.6")) and table[3] == (8, F("358.4"))
    assert table[5] == (32, F("1587.2")) and table[10] == (1024, F("52377.6")) and table[12] == table[10]
    assert recollide_prob_exact(5) == F(1, 32)                 # 카드 C3: 다섯 번째 충돌 뒤 다시 충돌할 확률
    print("[OK] 백오프: 3번째 충돌 뒤 최대 358.4 μs, 10번째부터 최대 52,377.6 μs로 고정")

    # 6. 두 노드가 다시 충돌할 확률 1/2^n (몬테카를로)
    rng = random.Random(2026)
    N = 200_000
    for n in (1, 2, 3, 4):
        s = backoff_size(n)
        same = sum(rng.randrange(s) == rng.randrange(s) for _ in range(N)) / N
        assert abs(same - float(recollide_prob_exact(n))) < 0.005, (n, same)
    print("[OK] 같은 k를 뽑을 확률: 1/2, 1/4, 1/8, 1/16 (실험 20만 회)")

    # 7. 두 노드가 갈라서기까지 충돌 횟수: 1번 만에 갈라설 확률 1/2, 평균 약 1.64번
    exact_mean = F(0)
    p_reach = F(1)
    for n in range(1, 40):
        q = recollide_prob_exact(n)
        exact_mean += n * p_reach * (1 - q)
        p_reach *= q
    sim = [two_station_rounds(rng) for _ in range(N)]
    assert abs(sum(sim) / N - float(exact_mean)) < 0.01
    assert round(float(exact_mean), 2) == 1.64
    # 3번 넘게 충돌할 확률 = 1/2 * 1/4 * 1/8 = 1/64
    assert recollide_prob_exact(1) * recollide_prob_exact(2) * recollide_prob_exact(3) == F(1, 64)
    print(f"[OK] 두 노드가 갈라서기까지 평균 충돌 {float(exact_mean):.3f}번 (실험 {sum(sim)/N:.3f})")

    # 8. 충돌당 낭비: CD 없이 1,500바이트 다 보내면 1,200 μs, CD가 있으면 최악 51.2 + 3.2 μs
    no_cd = F(1500 * 8, 10)
    with_cd = F("51.2") + F(32, 10)
    assert no_cd == 1200 and with_cd == F("54.4") and round(float(no_cd / with_cd)) == 22
    print("[OK] 충돌당 낭비: CD 없이 1,200 μs, CD로 최대 54.4 μs (약 22분의 1)")
    # 9. 성질 1·2 (전수 확인): 버스 위 두 노드 A(시각 0에 시작), B(위치·시작 시각 여러 가지).
    #    B는 A의 신호가 닿기 전에만 시작할 수 있다(그 뒤면 CS에 걸린다).
    #    A가 충돌을 아는 시각 = B 시작 + 거리/V < 2 x 거리/V <= 2d.
    #    프레임이 2d 이상 이어지면 A는 반드시 보내는 도중에 안다. 짧으면 모르는 경우가 있다.
    L = 2500
    d_max = F(L, V)
    missed_long = missed_short = 0
    for xa in range(0, L + 1, 250):
        for xb in range(0, L + 1, 250):
            gap = F(abs(xa - xb), V)
            if gap == 0:
                continue
            for k in range(0, 50):
                tb = gap * k / 50                      # B는 [0, gap) 안에 시작
                a_detect = tb + gap
                assert a_detect < 2 * gap <= 2 * d_max
                if a_detect > 2 * d_max:               # 2d 이상인 프레임이면 끝나기 전에 안다
                    missed_long += 1
                if a_detect > F(20):                   # 20 μs짜리 짧은 프레임은 끝난 뒤에야 알 때가 있다
                    missed_short += 1
    assert missed_long == 0 and missed_short > 0
    print(f"[OK] 성질 2: 2d 이상 프레임은 놓친 충돌 0건, 20 μs 프레임은 {missed_short}건을 보내기가 끝난 뒤에야 앎")

    # 10. 16번째 시도에서 포기하기 전까지 백오프로 기다릴 수 있는 최대 시간: 충돌 1~15번째 뒤
    max_slots = sum(backoff_size(n) - 1 for n in range(1, 16))
    assert max_slots == 7151 and max_slots * F("51.2") == F("366131.2")
    # n번째 충돌 뒤 평균 대기 = (2^n - 1)/2 칸
    assert [F(backoff_size(n) - 1, 2) for n in (1, 2, 3)] == [F(1, 2), F(3, 2), F(7, 2)]
    print("[OK] 포기 전 최대 백오프 7,151칸 = 366,131.2 μs (약 0.37초)")
    print("ALL CHECKS PASSED")
```
{% endraw %}
