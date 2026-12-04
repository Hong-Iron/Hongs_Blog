---
layout: "note"
title: "68_token-ring_verify.py"
display_title: "68_token-ring_verify.py"
kind: "code"
kind_label: "코드 · 검증"
num: "68"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/token-ring/"
parent_title: "토큰링과 FDDI"
description: "컴퓨터 통신 · 토큰링과 FDDI 검증 코드"
sitemap: false
permalink: "/studies/computer-communication/code/68_token-ring_verify/"
---
{% raw %}
[토큰링과 FDDI](/Hongs_Blog/studies/computer-communication/token-ring/) 문서의 검증 코드다. `if __name__ == "__main__":` 아래가 자체 테스트다.

```python
# 토큰링과 FDDI 문서의 수치를 확인한다.
# 단순화한 토큰 링 시뮬레이터: 지국 N개가 링에 같은 간격으로 놓이고, 토큰이 한 바퀴 도는 데 링 지연 L(지국을 거치는 지연 포함)이 걸린다.
# 토큰을 받은 지국은 보낼 프레임이 있으면 토큰 보유 시간(THT) 안에서 프레임을 보낸다(적어도 하나).
#   즉시 방출: 마지막 프레임을 다 내보내자마자 토큰을 내보낸다.
#   지연 방출: 마지막 프레임의 끝이 링을 한 바퀴 돌아 돌아온 뒤(L 뒤) 토큰을 내보낸다.
# 실행: python3 -I 68_token-ring_verify.py  (표준 라이브러리만 씀)
import random


def simulate(n, ring_latency, t_frame, tht, release, queues, rounds=200):
    """queues[i]: 지국 i가 처음 가진 프레임 수(None이면 늘 보낼 것이 있음).
    돌려주는 값: (링에 프레임을 싣고 있던 총시간, 흐른 시간, 토큰 회전 시간 목록, 지국별 기다린 최대 시간)"""
    hop = ring_latency / n
    q = list(queues)
    t = 0.0
    busy = 0.0
    last_seen = [None] * n          # 지국 i가 토큰을 마지막으로 놓은 시각
    max_wait = [0.0] * n
    rotations = []
    start_of_round = 0.0
    for r in range(rounds):
        for i in range(n):
            has = q[i] is None or q[i] > 0
            if has:
                if last_seen[i] is not None:
                    max_wait[i] = max(max_wait[i], t - last_seen[i])
                k = max(1, int(tht // t_frame))
                if q[i] is not None:
                    k = min(k, q[i])
                    q[i] -= k
                send = k * t_frame
                busy += send
                t += send
                if release == "delayed":
                    t += ring_latency        # 내 프레임의 끝이 한 바퀴 돌아올 때까지 기다린다
                last_seen[i] = t
            t += hop                          # 토큰이 다음 지국까지 간다
        rotations.append(t - start_of_round)
        start_of_round = t
    return busy, t, rotations, max_wait


if __name__ == "__main__":
    # 1. 모두 늘 보낼 것이 있을 때의 사용률: 문서 '방출 시점' 예
    #    지국 10개, 링 지연 200 us, 프레임 100 us(보유 시간 안에 프레임 하나)
    n, L, tf = 10, 200.0, 100.0
    b, T, rot, _ = simulate(n, L, tf, tht=tf, release="early", queues=[None] * n)
    assert abs(b / T - 1000 / 1200) < 1e-9                  # 즉시 방출 83.3%
    b2, T2, rot2, _ = simulate(n, L, tf, tht=tf, release="delayed", queues=[None] * n)
    assert abs(b2 / T2 - 1000 / 3200) < 1e-9                # 지연 방출 31.25%
    # 프레임이 링 지연보다 훨씬 길면 둘의 차이가 작다: 프레임 500 us, 링 지연 50 us
    b3, T3, _, _ = simulate(10, 50.0, 500.0, tht=500.0, release="early", queues=[None] * 10)
    b4, T4, _, _ = simulate(10, 50.0, 500.0, tht=500.0, release="delayed", queues=[None] * 10)
    assert abs(b3 / T3 - 5000 / 5050) < 1e-9 and abs(b4 / T4 - 5000 / 5550) < 1e-9

    # 2. 토큰 회전 시간의 상한: 즉시 방출이면 N * THT + L 이하(무작위 부하로 확인)
    rng = random.Random(1)
    for _ in range(300):
        n = rng.randint(2, 12)
        L = rng.uniform(1, 500)
        tf = rng.uniform(10, 300)
        tht = rng.uniform(tf, 5 * tf)
        qs = [rng.choice([0, 1, 3, None]) for _ in range(n)]
        _, _, rot, waits = simulate(n, L, tf, tht, "early", qs, rounds=30)
        assert max(rot) <= n * tht + L + 1e-6
        # 한 지국이 토큰을 놓은 뒤 다시 받기까지: 나머지 N-1개가 보유 시간을 다 써도 (N-1) * THT + L 이하
        assert max(waits) <= (n - 1) * tht + L + 1e-6

    # 3. 카드 C2: 지국 8개, 보유 시간 2 ms, 링 지연 0.1 ms. 모두 늘 보낼 것이 있고 프레임 2 ms
    _, _, _, w = simulate(8, 0.1, 2.0, 2.0, "early", [None] * 8, rounds=20)
    assert abs(max(w) - (7 * 2.0 + 0.1)) < 1e-9             # 최악 14.1 ms

    # 4. 보낼 것이 없을 때 토큰은 링 지연만큼 걸려 한 바퀴 돈다
    _, _, rot, _ = simulate(5, 30.0, 100.0, 100.0, "early", [0] * 5, rounds=3)
    assert all(abs(x - 30.0) < 1e-9 for x in rot)

    # 5. 링이 토큰 하나(24비트)를 다 담을 만큼 지연이 있는가: 4 Mbps, 지국마다 1비트 지연
    def ring_bits(rate, length_m, stations, v=2e8):
        return rate * length_m / v + stations
    assert abs(ring_bits(4e6, 100, 4) - 6) < 1e-9            # 짧은 링: 6비트 -> 모니터가 18비트를 보탠다
    assert 24 - ring_bits(4e6, 100, 4) == 18
    assert abs(ring_bits(4e6, 1000, 10) - 30) < 1e-9          # 1 km, 10개: 30비트라 충분

    print("utilization early/delayed (L=200,tf=100,N=10):", round(b / T, 4), round(b2 / T2, 4))
    print("ALL CHECKS PASSED")
```
{% endraw %}
