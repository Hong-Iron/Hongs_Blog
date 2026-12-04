---
layout: "note"
title: "84_learning-bridge-practice_p3.py"
display_title: "84_learning-bridge-practice_p3.py"
kind: "code"
kind_label: "코드 · 문제 3 풀이"
num: "84"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/learning-bridge-practice/"
parent_title: "학습 브리지 추적 연습"
description: "컴퓨터 통신 · 학습 브리지 추적 연습 문제 3 풀이 코드"
sitemap: false
permalink: "/studies/computer-communication/code/84_learning-bridge-practice_p3/"
---
{% raw %}
[학습 브리지 추적 연습](/Hongs_Blog/studies/computer-communication/learning-bridge-practice/) 문서의 문제 3 풀이 코드다. `if __name__ == "__main__":` 아래가 자체 테스트다.

```python
# 84.학습 브리지 추적 연습 문제 3: 포트 2개 브리지, 수명 60초. Z가 40초에 노트북을 들고 포트 2 쪽에서 포트 1 쪽 LAN으로 옮긴다
# 실행: python3 -I 84_learning-bridge-practice_p3.py  (표준 라이브러리만 씀)
import sys


def is_group(addr):
    return addr == "BCAST" or addr.startswith("G")


class LearningBridge:
    """84_learning-bridge_impl.py와 같은 규칙. 표: 주소 -> [포트, 지워질 시각]"""

    def __init__(self, ports, ttl=60):
        self.ports, self.ttl, self.table = list(ports), ttl, {}

    def receive(self, src, dst, in_port, now):
        for a in [a for a, (_, exp) in self.table.items() if exp <= now]:
            del self.table[a]                                   # 수명이 다 된 줄을 지운다
        if not is_group(src):
            self.table[src] = [in_port, now + self.ttl]         # 발신지는 들어온 포트 쪽에 있다
        others = [p for p in self.ports if p != in_port]
        if is_group(dst) or dst not in self.table:
            return others, "flood"                              # 방송이거나 모르면 들어온 포트 빼고 모두
        p = self.table[dst][0]
        return ([], "filter") if p == in_port else ([p], "forward")

    def ports_of(self):
        return {a: p for a, (p, _) in sorted(self.table.items())}


def run_one(bridge, frames, home):
    """포트 뒤에 LAN(여러 호스트) 또는 호스트 하나가 붙은 브리지 하나. 받은 호스트 목록도 계산한다."""
    rows = []
    for t, s, d in frames:
        h = home(t) if callable(home) else home
        out, act = bridge.receive(s, d, h[s], t)
        got = sorted(x for x in h if x != s and (h[x] in out or h[x] == h[s]) and (x == d or is_group(d)))
        rows.append((t, s, d, h[s], act, out, got, bridge.ports_of()))
    return rows


def show(rows):
    for t, s, d, inp, act, out, got, tab in rows:
        print(f"  t={t:>3} {s}->{d:<5} 들어온 포트={inp} {act:<7} 내보낸 포트={out} 받은 호스트={got} 표={tab}")


def home(t):
    h = {"A": 1, "X": 2, "Z": 2}
    if t >= 40:
        h["Z"] = 1
    return h


FRAMES = [(0, "Z", "X"), (30, "X", "Z"), (50, "X", "Z"), (80, "X", "Z"), (85, "Z", "A"), (90, "X", "Z")]
# 변형: Z가 옮기자마자 55초에 A에게 한 번 보낸다
FRAMES_V = [(0, "Z", "X"), (30, "X", "Z"), (50, "X", "Z"), (55, "Z", "A"), (58, "X", "Z")]

if __name__ == "__main__":
    rows = run_one(LearningBridge([1, 2]), FRAMES, home)
    show(rows)
    assert [(r[4], r[6]) for r in rows] == [("flood", ["X"]), ("filter", ["Z"]), ("filter", []),
                                            ("flood", ["Z"]), ("flood", ["A"]), ("forward", ["Z"])]
    assert rows[2][7] == {"X": 2, "Z": 2} and rows[3][7] == {"X": 2}      # 0초에 배운 Z 줄은 60초에 지워진다
    assert rows[-1][7] == {"X": 2, "Z": 1}
    print("변형")
    rows_v = run_one(LearningBridge([1, 2]), FRAMES_V, home)
    show(rows_v)
    assert [(r[4], r[6]) for r in rows_v] == [("flood", ["X"]), ("filter", ["Z"]), ("filter", []),
                                              ("flood", ["A"]), ("forward", ["Z"])]
    print("ALL CHECKS PASSED")
```
{% endraw %}
