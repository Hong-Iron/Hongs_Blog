---
layout: "note"
title: "84_learning-bridge_impl.py"
display_title: "84_learning-bridge_impl.py"
kind: "code"
kind_label: "코드 · 구현"
num: "84"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/learning-bridge/"
parent_title: "학습 브리지"
description: "컴퓨터 통신 · 학습 브리지 구현 코드"
sitemap: false
permalink: "/studies/computer-communication/code/84_learning-bridge_impl/"
---
{% raw %}
[학습 브리지](/Hongs_Blog/studies/computer-communication/learning-bridge/) 문서의 구현 코드다. `if __name__ == "__main__":` 아래가 자체 테스트다.

```python
# 학습 브리지(learning bridge)를 구현하고 시험한다.
# 실행: python3 -I 84_learning-bridge_impl.py  (표준 라이브러리만 씀)
#
# 다음 약속을 따른다.
# - 포트 번호는 문서의 그림처럼 1부터 센다.
# - 표의 한 줄은 주소 -> (포트, 지워질 시각)이다. 프레임이 들어올 때마다 그 발신지 주소의 줄을 새로 쓰고 수명을 다시 채운다.
# - 수명(TTL)이 다 된 줄은 지운다. 지워질 시각과 같은 시각에 오는 프레임은 그 줄을 보지 못한다.
# - 목적지가 방송(BCAST)이나 그룹 주소(G로 시작)면 항상 들어온 포트를 뺀 모든 포트로 보낸다.
# - 목적지를 표에서 찾지 못하면 들어온 포트를 뺀 모든 포트로 보낸다(flood).
# - 목적지가 들어온 포트 쪽에 있으면 아무 데도 보내지 않는다(필터링). 그 밖에는 그 포트 하나로만 보낸다.
import random


def is_group(addr):
    return addr == "BCAST" or addr.startswith("G")


class LearningBridge:
    def __init__(self, ports, ttl=60):
        self.ports = list(ports)
        self.ttl = ttl
        self.table = {}                     # 주소 -> [포트, 지워질 시각]

    def age(self, now):
        for a in [a for a, (_, exp) in self.table.items() if exp <= now]:
            del self.table[a]

    def receive(self, src, dst, in_port, now):
        """프레임 하나를 처리하고 (내보낼 포트 목록, 동작 이름)을 돌려준다."""
        self.age(now)
        if not is_group(src):
            self.table[src] = [in_port, now + self.ttl]          # 배우기: 발신지는 들어온 포트 쪽에 있다
        others = [p for p in self.ports if p != in_port]
        if is_group(dst):
            return others, "flood(방송)"
        if dst not in self.table:
            return others, "flood"
        p = self.table[dst][0]
        if p == in_port:
            return [], "filter"
        return [p], "forward"

    def snapshot(self):
        return {a: tuple(v) for a, v in sorted(self.table.items())}


def run(bridge, frames, home):
    """frames: (시각, 발신지, 목적지). home: 주소 -> 포트(호스트가 붙은 곳, 시각에 따라 바뀌면 함수).
    한 브리지에 여러 포트가 있고 포트마다 호스트가 붙은 경우(스위치) 또는 포트 뒤에 LAN이 있는 경우를 같이 다룬다."""
    rows = []
    for t, s, d in frames:
        h = home(t) if callable(home) else home
        out, act = bridge.receive(s, d, h[s], t)
        got = sorted(x for x in h if x != s and (h[x] in out or h[x] == h[s]) and (x == d or is_group(d)))
        rows.append(dict(t=t, src=s, dst=d, inp=h[s], out=out, act=act, table=bridge.snapshot(), got=got))
    return rows


# ---------------------------------------------------------------
# 1. 문서의 실행 추적: 포트 6개짜리 스위치, 포트마다 호스트 하나
# ---------------------------------------------------------------
HOME6 = {"A": 1, "B": 2, "C": 3, "A'": 4, "B'": 5, "C'": 6}
TRACE6 = [(0, "A", "A'"), (1, "A'", "A"), (2, "B", "A'"), (3, "C", "B'"),
          (4, "B'", "BCAST"), (5, "C", "B'"), (70, "A", "A'")]

# ---------------------------------------------------------------
# 2. 포트 2개짜리 브리지: 포트 1 쪽 LAN에 A, B, C, 포트 2 쪽 LAN에 X, Y, Z
#    Z가 10초에 노트북을 들고 포트 1 쪽 LAN으로 옮긴다.
# ---------------------------------------------------------------
def home2(t):
    h = {"A": 1, "B": 1, "C": 1, "X": 2, "Y": 2, "Z": 2}
    if t >= 10:
        h["Z"] = 1
    return h


MOVE2 = [(0, "Z", "X"), (5, "X", "Z"), (20, "X", "Z"), (40, "X", "Z"), (70, "X", "Z"), (75, "Z", "X")]

# ---------------------------------------------------------------
# 2-1. 문서의 카드 C2: 포트 3개, 포트 1 쪽 LAN에 A와 B, 포트 2에 C, 포트 3에 D
# ---------------------------------------------------------------
HOME_C2 = {"A": 1, "B": 1, "C": 2, "D": 3}
CARD_C2 = [(0, "A", "C"), (1, "C", "A"), (2, "B", "A"), (3, "D", "B")]


# ---------------------------------------------------------------
# 3. 여러 브리지와 LAN이 나무 모양으로 이어진 확장 LAN의 시뮬레이터
#    LAN에 올린 프레임은 그 LAN의 모든 호스트와 브리지에 닿는다(공유 매체).
# ---------------------------------------------------------------
class ExtendedLAN:
    def __init__(self, bridges, hosts, ttl=60):
        """bridges: 브리지 이름 -> 이어진 LAN 목록(포트 번호 = 목록 위치 + 1). hosts: 호스트 -> LAN"""
        self.links = bridges
        self.br = {b: LearningBridge(range(1, len(l) + 1), ttl) for b, l in bridges.items()}
        self.hosts = dict(hosts)

    def send(self, t, src, dst, limit=200):
        """src가 dst에게 프레임 하나를 보낸다. 돌려주는 것: (dst가 받은 횟수, 프레임이 실린 LAN 목록, 무한 순환 여부)"""
        start = self.hosts[src]
        queue = [(start, None)]                          # (프레임이 올라간 LAN, 그 프레임을 올린 브리지)
        carried, received = [], 0
        while queue:
            if len(carried) >= limit:
                return received, carried, True
            lan, by = queue.pop(0)
            carried.append(lan)
            for h, l in self.hosts.items():
                if l == lan and h != src and (h == dst or is_group(dst)):
                    received += 1
            for b, lans in self.links.items():
                if b == by or lan not in lans:
                    continue
                in_port = lans.index(lan) + 1
                out, _ = self.br[b].receive(src, dst, in_port, t)
                for p in out:
                    queue.append((lans[p - 1], b))
        return received, carried, False


def tree_path(bridges, a, b):
    """나무 모양에서 LAN a부터 LAN b까지 지나는 LAN들"""
    adj = {}
    for lans in bridges.values():
        for x in lans:
            for y in lans:
                if x != y:
                    adj.setdefault(x, set()).add(y)
    prev, todo = {a: None}, [a]
    while todo:
        x = todo.pop(0)
        for y in sorted(adj.get(x, ())):
            if y not in prev:
                prev[y] = x
                todo.append(y)
    path, x = [], b
    while x is not None:
        path.append(x)
        x = prev[x]
    return path[::-1]


def random_tree(rng, n_lans):
    """LAN n_lans개를 브리지로 이어 나무를 만든다. 브리지 하나는 LAN 2~3개를 잇는다."""
    lans = [f"L{i}" for i in range(n_lans)]
    bridges, joined, k = {}, [lans[0]], 0
    rest = lans[1:]
    while rest:
        m = min(len(rest), rng.choice([1, 2]))
        new, rest = rest[:m], rest[m:]
        bridges[f"B{k}"] = [rng.choice(joined)] + new
        joined += new
        k += 1
    return bridges


def check():
    # (1) 6포트 실행 추적
    rows = run(LearningBridge(range(1, 7)), TRACE6, HOME6)
    exp = [("flood", [2, 3, 4, 5, 6]), ("forward", [1]), ("forward", [4]), ("flood", [1, 2, 4, 5, 6]),
           ("flood(방송)", [1, 2, 3, 4, 6]), ("forward", [5]), ("flood", [2, 3, 4, 5, 6])]
    assert [(r["act"], r["out"]) for r in rows] == exp, [(r["act"], r["out"]) for r in rows]
    assert rows[0]["table"] == {"A": (1, 60)}
    assert rows[1]["table"] == {"A": (1, 60), "A'": (4, 61)}
    assert rows[5]["table"] == {"A": (1, 60), "A'": (4, 61), "B": (2, 62), "B'": (5, 64), "C": (3, 65)}
    assert rows[6]["table"] == {"A": (1, 130)}                      # 60초가 지나 옛 줄은 모두 지워졌다
    assert all(r["got"] == ([r["dst"]] if r["dst"] != "BCAST" else sorted(set(HOME6) - {r["src"]})) for r in rows)

    # (2) 포트 2개, Z가 옮겨 감
    rows2 = run(LearningBridge([1, 2]), MOVE2, home2)
    acts = [(r["act"], r["out"], r["got"]) for r in rows2]
    assert acts == [("flood", [1], ["X"]),             # X를 모름: 포트 1로도 보냄. X는 같은 LAN이라 어차피 받음
                    ("filter", [], ["Z"]),             # Z는 포트 2 쪽: 같은 LAN 안이라 자름
                    ("filter", [], []),                # Z는 옮겼는데 표는 아직 포트 2: Z가 못 받음
                    ("filter", [], []),                # 아직 60초가 안 지남: 여전히 못 받음
                    ("flood", [1], ["Z"]),             # 0초에 배운 Z 줄이 60초에 지워짐: flood로 Z에 닿음
                    ("forward", [2], ["X"])], acts      # Z가 보내자 Z 줄이 포트 1로 새로 생김
    assert rows2[-1]["table"]["Z"] == (1, 135)

    # (2-1) 카드 C2
    rows_c2 = run(LearningBridge([1, 2, 3]), CARD_C2, HOME_C2)
    assert [(r["act"], r["out"]) for r in rows_c2] == [("flood", [2, 3]), ("forward", [1]), ("filter", []),
                                                        ("forward", [1])]
    assert {a: p for a, (p, _) in rows_c2[-1]["table"].items()} == {"A": 1, "B": 1, "C": 2, "D": 3}
    assert all(r["got"] == [r["dst"]] for r in rows_c2)

    # (3) 무작위 나무 모양 확장 LAN: 유니캐스트는 정확히 한 번, 방송은 모두에게 한 번
    rng = random.Random(84)
    trials = 0
    for _ in range(300):
        n = rng.randint(2, 9)
        bridges = random_tree(rng, n)
        lans = sorted({l for v in bridges.values() for l in v})
        hosts = {f"h{i}": rng.choice(lans) for i in range(rng.randint(2, 10))}
        net = ExtendedLAN(bridges, hosts)
        names = sorted(hosts)
        for t in range(40):
            s = rng.choice(names)
            d = rng.choice([x for x in names if x != s] + ["BCAST"])
            got, carried, loop = net.send(t, s, d)
            assert not loop
            want = len(names) - 1 if d == "BCAST" else 1
            assert got == want, (bridges, hosts, s, d, got)
            assert len(carried) == len(set(carried))           # 같은 LAN에 두 번 실리지 않음
            trials += 1
        # 모두가 한 번씩 말한 뒤(60초 안)에는 유니캐스트가 경로 위의 LAN에만 실린다
        for x in names:
            net.send(50, x, "BCAST")
        for s in names:
            for d in names:
                if s != d:
                    _, carried, _ = net.send(55, s, d)
                    assert carried == tree_path(bridges, hosts[s], hosts[d]), (s, d, carried)
    # (4) 반례: 고리(LAN 두 개를 브리지 두 개가 나란히 이음)에서는 방송 프레임이 끝없이 돈다
    loop_net = ExtendedLAN({"B1": ["L1", "L2"], "B2": ["L1", "L2"]}, {"a": "L1", "b": "L2"})
    got, carried, loop = loop_net.send(0, "a", "BCAST", limit=200)
    assert loop and got > 50
    # 고리에서는 발신지 a의 줄이 포트 1과 2 사이를 오간다
    t1 = LearningBridge([1, 2])
    t1.receive("a", "BCAST", 1, 0)
    t1.receive("a", "BCAST", 2, 0)
    assert t1.table["a"][0] == 2
    return rows, rows2, rows_c2, trials


if __name__ == "__main__":
    rows, rows2, rows_c2, trials = check()
    print("6포트 스위치 실행 추적")
    for r in rows:
        tab = ", ".join(f"{a}:{p}({e})" for a, (p, e) in r["table"].items())
        print(f"  t={r['t']:>3} {r['src']}->{r['dst']:<5} in={r['inp']} {r['act']:<10} out={r['out']}  표: {tab}")
    print("포트 2개 브리지, Z 이동")
    for r in rows2:
        tab = ", ".join(f"{a}:{p}({e})" for a, (p, e) in r["table"].items())
        print(f"  t={r['t']:>3} {r['src']}->{r['dst']} in={r['inp']} {r['act']:<8} out={r['out']} 받은 쪽={r['got']}  표: {tab}")
    print("카드 C2: 포트 3개")
    for r in rows_c2:
        tab = ", ".join(f"{a}:{p}" for a, (p, e) in r["table"].items())
        print(f"  t={r['t']} {r['src']}->{r['dst']} in={r['inp']} {r['act']:<8} out={r['out']}  표: {tab}")
    print(f"무작위 나무 모양 확장 LAN 프레임 {trials}개 통과, 고리 반례 확인")
    print("ALL CHECKS PASSED")
```
{% endraw %}
