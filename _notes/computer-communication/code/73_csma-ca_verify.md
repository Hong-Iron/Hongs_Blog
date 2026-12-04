---
layout: "note"
title: "73_csma-ca_verify.py"
display_title: "73_csma-ca_verify.py"
kind: "code"
kind_label: "코드 · 검증"
num: "73"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/csma-ca/"
parent_title: "CSMA/CA와 RTS/CTS"
description: "컴퓨터 통신 · CSMA/CA와 RTS/CTS 검증 코드"
sitemap: false
permalink: "/studies/computer-communication/code/73_csma-ca_verify/"
---
{% raw %}
[CSMA/CA와 RTS/CTS](/Hongs_Blog/studies/computer-communication/csma-ca/) 문서의 검증 코드다. `if __name__ == "__main__":` 아래가 자체 테스트다.

```python
# CSMA-CA와 RTS-CTS 문서의 주장을 확인한다.
# 1) 프레임 하나당 기대 시간 식(충돌 확률 p, RTS/CTS 유무)을 몬테카를로 실험과 비교한다.
# 2) 문턱 길이 L* = (RTS + CTS(1-p)) / p 를 확인한다.
# 3) A-B-C-D 한 줄 배치(이웃끼리만 들림)에서 "CTS를 들으면 조용히, RTS만 들리면 보내도 된다" 규칙이
#    숨은 노드를 막고 노출 노드에게 전송을 허락하는지, 그리고 허락받은 전송이 어디서 다시 부딪히는지 본다.
# 실행: python3 -I 73_csma-ca_verify.py  (표준 라이브러리만 씀)
import random

RTS, CTS, ACK = 20, 14, 14


def cost_plain(L, p):
    return L / (1 - p) + ACK


def cost_rts(L, p):
    return RTS / (1 - p) + CTS + L + ACK


def simulate(L, p, use_rts, n, rng):
    total = 0
    for _ in range(n):
        if use_rts:
            while True:                                 # RTS만 부딪힐 수 있다
                total += RTS
                if rng.random() >= p:
                    break
            total += CTS + L + ACK
        else:
            while True:                                 # 데이터가 부딪히면 끝까지 다 보낸 뒤에야 안다
                total += L
                if rng.random() >= p:
                    break
            total += ACK
    return total / n


# 이웃끼리만 들린다: A-B, B-C, C-D
NEIGH = {("A", "B"), ("B", "C"), ("C", "D")}


def hears(x, y):
    return (x, y) in NEIGH or (y, x) in NEIGH


def rule(node, rts_from, cts_from):
    """node가 지금 보내도 되는가: 들은 CTS가 있으면 안 되고, RTS만 들렸으면 된다"""
    if cts_from and hears(cts_from, node):
        return False
    return True


if __name__ == "__main__":
    rng = random.Random(7)
    for L in (100, 500, 1500, 2312):
        for p in (0.01, 0.05, 0.2, 0.4):
            for use in (False, True):
                sim = simulate(L, p, use, 40000, rng)
                ref = cost_rts(L, p) if use else cost_plain(L, p)
                assert abs(sim - ref) / ref < 0.02, (L, p, use, sim, ref)
    for p in (0.01, 0.05, 0.2):
        Ls = (RTS + CTS * (1 - p)) / p
        assert abs(cost_plain(Ls, p) - cost_rts(Ls, p)) < 1e-9
    # 확인 문제 C4: p = 0.1이면 문턱 길이는 326바이트. 1500바이트는 RTS/CTS가 이득, 200바이트는 손해
    Lstar = (RTS + CTS * (1 - 0.1)) / 0.1
    assert round(Lstar) == 326
    assert cost_rts(1500, 0.1) < cost_plain(1500, 0.1) and cost_rts(200, 0.1) > cost_plain(200, 0.1)
    print("p=0.1:", round(Lstar), "bytes;", "1500B saves", round(cost_plain(1500, .1) - cost_rts(1500, .1), 1),
          "200B loses", round(cost_rts(200, .1) - cost_plain(200, .1), 1))
    # 예제 2: p = 0.2, 200바이트 -> 그냥 264, RTS/CTS 253 / 예제 1: 1500 / 20 = 75배
    assert abs(cost_plain(200, 0.2) - 264) < 1e-9 and abs(cost_rts(200, 0.2) - 253) < 1e-9
    assert 1500 / RTS == 75
    # NAV(그림 1의 단위): DATA 6 + ACK 1 + 간격 0.4 두 번 = 7.8칸
    assert abs((6 + 1 + 2 * 0.4) - 7.8) < 1e-9
    # 숨은 노드: A가 B에게 RTS, B가 CTS. C는 A의 RTS는 못 듣지만 B의 CTS는 듣는다 -> 조용히
    assert not hears("A", "C") and hears("B", "C")
    assert rule("C", rts_from="A", cts_from="B") is False
    # 노출 노드: B가 A에게 RTS, A가 CTS. C는 B의 RTS는 듣지만 A의 CTS는 못 듣는다 -> 보내도 된다
    assert hears("B", "C") and not hears("A", "C")
    assert rule("C", rts_from="B", cts_from="A") is True
    # 그러나 허락받은 C의 전송은 두 곳에서 다시 부딪힌다
    #  (1) A가 B에게 보내는 ACK: B에게 A와 C가 함께 들린다
    ack_collides_at_B = hears("A", "B") and hears("C", "B")
    #  (2) C가 받아야 할 D의 CTS: C에게 B의 데이터와 D의 CTS가 함께 들린다
    cts_collides_at_C = hears("B", "C") and hears("D", "C")
    assert ack_collides_at_B and cts_collides_at_C
    print("Monte Carlo matches formulas; break-even:",
          {p: round((RTS + CTS * (1 - p)) / p, 1) for p in (0.01, 0.05, 0.2)})
    print("hidden: C quiet; exposed: C allowed, but ACK collides at B and D's CTS collides at C")
    print("ALL CHECKS PASSED")
```
{% endraw %}
