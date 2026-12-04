---
layout: "note"
title: "84_learning-bridge-practice_p4.py"
display_title: "84_learning-bridge-practice_p4.py"
kind: "code"
kind_label: "코드 · 문제 4 풀이"
num: "84"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/learning-bridge-practice/"
parent_title: "학습 브리지 추적 연습"
description: "컴퓨터 통신 · 학습 브리지 추적 연습 문제 4 풀이 코드"
sitemap: false
permalink: "/studies/computer-communication/code/84_learning-bridge-practice_p4/"
---
{% raw %}
[학습 브리지 추적 연습](/Hongs_Blog/studies/computer-communication/learning-bridge-practice/) 문서의 문제 4 풀이 코드다. `if __name__ == "__main__":` 아래가 자체 테스트다.

```python
# 84.학습 브리지 추적 연습 문제 4: LAN1 -(B1)- LAN2 -(B2)- LAN3. A는 LAN1, B는 LAN2, C는 LAN3에 있다
# 실행: python3 -I 84_learning-bridge-practice_p4.py  (표준 라이브러리만 씀)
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


class ExtendedLAN:
    """LAN에 올린 프레임은 그 LAN의 모든 호스트와 브리지에 닿는다. 브리지가 내보낸 포트의 LAN에 다시 올라간다."""

    def __init__(self, bridges, hosts, ttl=60):
        self.links = bridges                               # 브리지 -> [포트 1의 LAN, 포트 2의 LAN, ...]
        self.br = {b: LearningBridge(range(1, len(l) + 1), ttl) for b, l in bridges.items()}
        self.hosts = hosts

    def send(self, t, src, dst, limit=60):
        queue, carried, acts, got = [(self.hosts[src], None)], [], [], 0
        while queue and len(carried) < limit:
            lan, by = queue.pop(0)
            carried.append(lan)
            got += sum(1 for h, l in self.hosts.items() if l == lan and h != src and (h == dst or dst == "BCAST"))
            for b, lans in self.links.items():
                if b != by and lan in lans:
                    out, act = self.br[b].receive(src, dst, lans.index(lan) + 1, t)
                    acts.append((b, act))
                    queue += [(lans[p - 1], b) for p in out]
        return carried, acts, got, len(carried) >= limit


BRIDGES = {"B1": ["LAN1", "LAN2"], "B2": ["LAN2", "LAN3"]}
HOSTS = {"A": "LAN1", "B": "LAN2", "C": "LAN3"}
FRAMES = [(0, "A", "C"), (1, "C", "A"), (2, "B", "A"), (3, "A", "B")]

if __name__ == "__main__":
    net = ExtendedLAN(BRIDGES, HOSTS)
    res = []
    for t, s, d in FRAMES:
        carried, acts, got, loop = net.send(t, s, d)
        res.append((carried, acts, got))
        print(f"  t={t} {s}->{d} 실린 LAN={carried} 브리지 동작={acts} 표 B1={net.br['B1'].ports_of()} "
              f"B2={net.br['B2'].ports_of()}")
    assert [r[0] for r in res] == [["LAN1", "LAN2", "LAN3"], ["LAN3", "LAN2", "LAN1"], ["LAN2", "LAN1"],
                                   ["LAN1", "LAN2"]]
    assert [r[1] for r in res] == [[("B1", "flood"), ("B2", "flood")], [("B2", "forward"), ("B1", "forward")],
                                   [("B1", "forward"), ("B2", "filter")], [("B1", "forward"), ("B2", "filter")]]
    assert all(r[2] == 1 for r in res)
    assert net.br["B1"].ports_of() == {"A": 1, "B": 2, "C": 2}
    assert net.br["B2"].ports_of() == {"A": 1, "B": 1, "C": 2}
    # 변형: B3이 LAN1과 LAN3을 바로 이어 고리가 생기면 방송 프레임이 끝없이 돈다
    loop_net = ExtendedLAN({"B1": ["LAN1", "LAN2"], "B2": ["LAN2", "LAN3"], "B3": ["LAN3", "LAN1"]}, HOSTS)
    carried, acts, got, loop = loop_net.send(0, "A", "BCAST")
    assert loop and got > 2
    print("변형(고리): 방송 한 번에 LAN에 실린 횟수가 상한", len(carried), "에 닿음, B와 C가 받은 횟수", got)
    print("ALL CHECKS PASSED")
```
{% endraw %}
