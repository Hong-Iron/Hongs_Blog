---
layout: "note"
title: "66_csma-cd_impl.py"
display_title: "66_csma-cd_impl.py"
kind: "code"
kind_label: "코드 · 구현"
num: "66"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/csma-cd/"
parent_title: "CSMA/CD"
description: "컴퓨터 통신 · CSMA/CD 구현 코드"
sitemap: false
permalink: "/studies/computer-communication/code/66_csma-cd_impl/"
---
{% raw %}
[CSMA/CD](/Hongs_Blog/studies/computer-communication/csma-cd/) 문서의 구현 코드다. `if __name__ == "__main__":` 아래가 자체 테스트다.

```python
# CSMA/CD 전송 알고리즘을 칸(슬롯) 단위로 흉내 내는 시뮬레이터와 테스트.
# 문서: 66.CSMA-CD (실행 추적 표, 카드 C4 trace)
#
# 모형(단순화):
# - 시간은 칸 단위다. 한 칸 = 51.2 μs = 10 Mbps에서 512비트 시간(최악 왕복 시간).
# - 칸이 시작될 때 회선이 비어 있고 보낼 프레임이 있는 노드가 모두 동시에 보내기 시작한다.
#   회선이 바쁘면 기다렸다가 비는 칸에 곧바로 보낸다(1-persistent).
# - 한 노드만 보내면 성공이고 회선은 frame_slots 칸 동안 바쁘다.
# - 둘 이상이 보내면 충돌이다. 충돌 감지와 잼 신호는 그 한 칸 안에 끝난다고 본다.
#   충돌한 노드는 n번째 충돌이면 k를 0 ~ 2^min(n,10) - 1에서 하나 골라 k칸 뒤(충돌 칸 다음부터 셈)에 다시 시도한다.
#   16번째 시도까지 실패하면 포기한다.
# 실행: python3 -I 66_csma-cd_impl.py   (표준 라이브러리만 씀)
import random

SLOT_US = 51.2
MAX_ATTEMPTS = 16
BACKOFF_CAP = 10


def backoff_range(n):
    """n번째 충돌 뒤 고를 수 있는 k의 개수(0 ~ 개수-1)."""
    return 2 ** min(n, BACKOFF_CAP)


def simulate(ready, frame_slots, choose=None, seed=0, horizon=10_000):
    """ready: {노드 이름: 보낼 프레임이 생긴 칸}. 노드마다 프레임 하나.
    frame_slots: 성공한 프레임이 회선을 차지하는 칸 수.
    choose(name, n, size): n번째 충돌 뒤 k를 돌려준다(0 <= k < size). 없으면 난수.
    돌려주는 값: (사건 목록, 결과). 사건은 (칸, 종류, 노드들, 설명)."""
    rng = random.Random(seed)
    if choose is None:
        def choose(name, n, size):
            return rng.randrange(size)
    t_ready = dict(ready)
    attempts = {s: 0 for s in ready}
    done = {}
    events = []
    busy_until = 0
    t = 0
    while len(done) < len(ready) and t < horizon:
        pending = [s for s in t_ready if s not in done]
        if t < busy_until:
            waiting = [s for s in pending if t_ready[s] <= t]
            for s in waiting:                            # 1-persistent: 비는 칸에 곧바로 보낸다
                t_ready[s] = busy_until
            t += 1
            continue
        contenders = sorted(s for s in pending if t_ready[s] <= t)
        if not contenders:
            t += 1
            continue
        if len(contenders) == 1:
            s = contenders[0]
            attempts[s] += 1
            busy_until = t + frame_slots
            done[s] = ("ok", t, busy_until)
            events.append((t, "send", (s,), f"{s} 성공, {t}~{busy_until}칸 사용"))
            t += 1
            continue
        busy_until = t + 1                               # 충돌 + 잼이 한 칸을 쓴다
        picks = []
        for s in contenders:
            attempts[s] += 1
            if attempts[s] >= MAX_ATTEMPTS:
                done[s] = ("gave_up", t, t + 1)
                picks.append(f"{s} 포기")
                continue
            size = backoff_range(attempts[s])
            k = choose(s, attempts[s], size)
            assert 0 <= k < size
            t_ready[s] = t + 1 + k
            picks.append(f"{s} k={k}/{size}")
        events.append((t, "collision", tuple(contenders), ", ".join(picks)))
        t += 1
    return events, done


def scripted(table):
    """table: {노드: [첫 충돌 뒤 k, 둘째 충돌 뒤 k, ...]}"""
    def choose(name, n, size):
        return table[name][n - 1]
    return choose


def show(events, done):
    for t, kind, who, note in events:
        print(f"  칸 {t:>2}: {kind:<9} {note}")
    for s, (r, a, b) in sorted(done.items()):
        print(f"  {s}: {r} ({a}~{b}칸)")


if __name__ == "__main__":
    # 추적 1: A, B가 0칸에 함께 준비. A는 k=1, B는 k=0을 뽑는다. 프레임은 3칸.
    ev, done = simulate({"A": 0, "B": 0}, 3, scripted({"A": [1], "B": [0]}))
    print("추적 1"); show(ev, done)
    assert ev[0][:3] == (0, "collision", ("A", "B"))
    assert done["B"] == ("ok", 1, 4)                    # B는 1칸에 보낸다
    assert done["A"] == ("ok", 4, 7)                    # A는 2칸에 준비되지만 회선이 바빠 4칸까지 기다린다

    # 추적 2 (카드 C4): A가 0칸부터 5칸짜리 프레임을 보내는 동안 B(1칸), C(3칸)가 준비된다.
    ev, done = simulate({"A": 0, "B": 1, "C": 3}, 5, scripted({"B": [0], "C": [1]}))
    print("추적 2"); show(ev, done)
    assert done["A"] == ("ok", 0, 5)
    assert ev[1][:3] == (5, "collision", ("B", "C"))    # 둘 다 1-persistent로 5칸에 들어가 반드시 충돌
    assert done["B"] == ("ok", 6, 11)
    assert done["C"] == ("ok", 11, 16)                  # C는 7칸에 준비되지만 B가 끝나는 11칸까지 기다린다

    # 추적 3: 두 번 연달아 충돌. 첫 충돌 뒤 둘 다 k=0, 둘째 충돌 뒤 A=2, B=1. 프레임 3칸.
    ev, done = simulate({"A": 0, "B": 0}, 3, scripted({"A": [0, 2], "B": [0, 1]}))
    print("추적 3"); show(ev, done)
    assert [e[1] for e in ev] == ["collision", "collision", "send", "send"]
    assert "A k=2/4" in ev[1][3] and "B k=1/4" in ev[1][3]  # 둘째 충돌 뒤에는 0~3 중에서 고른다
    assert done["B"] == ("ok", 3, 6) and done["A"] == ("ok", 6, 9)

    # 백오프 범위: 1, 2, 3, 10, 11, 16번째
    assert [backoff_range(n) for n in (1, 2, 3, 10, 11, 15)] == [2, 4, 8, 1024, 1024, 1024]
    assert round((backoff_range(3) - 1) * SLOT_US, 1) == 358.4

    # 늘 같은 k를 뽑는 두 노드는 16번째 시도에서 포기한다.
    ev, done = simulate({"A": 0, "B": 0}, 3, lambda s, n, size: 0)
    assert done["A"][0] == "gave_up" and done["B"][0] == "gave_up"
    assert sum(1 for e in ev if e[1] == "collision") == 16

    # 난수로 돌려도 모든 노드가 끝나고, 성공한 전송끼리 시간이 겹치지 않는다.
    for seed in range(300):
        rng = random.Random(seed)
        ready = {f"N{i}": rng.randrange(20) for i in range(rng.randrange(2, 8))}
        ev, done = simulate(ready, rng.randrange(1, 6), seed=seed)
        assert len(done) == len(ready)
        spans = sorted((a, b) for r, a, b in done.values() if r == "ok")
        assert all(spans[i][1] <= spans[i + 1][0] for i in range(len(spans) - 1))
    print("ALL CHECKS PASSED")
```
{% endraw %}
