---
layout: "note"
title: "91_datagram-forwarding_impl.py"
display_title: "91_datagram-forwarding_impl.py"
kind: "code"
kind_label: "코드 · 구현"
num: "91"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/datagram-forwarding/"
parent_title: "데이터그램 포워딩"
description: "컴퓨터 통신 · 데이터그램 포워딩 구현 코드"
sitemap: false
permalink: "/studies/computer-communication/code/91_datagram-forwarding_impl/"
---
{% raw %}
[데이터그램 포워딩](/Hongs_Blog/studies/computer-communication/datagram-forwarding/) 문서의 구현 코드다. `if __name__ == "__main__":` 아래가 자체 테스트다.

```python
# 데이터그램 포워딩: 모든 IP 노드(호스트와 라우터)가 똑같이 돌리는 다음 홉 결정 알고리즘.
# 토폴로지는 문서의 그림과 같다. 네트워크 1(이더넷: H7, R3, H8), 2(이더넷: H1, H2, H3, R1),
# 3(FDDI: H4, H5, H6, R1, R2), 4(점대점 PPP: R2, R3).
# IP 주소는 (네트워크 번호, 호스트 번호) 쌍으로 쓴다. 라우터는 붙은 네트워크마다 주소가 하나씩 있다.
# 실행: python3 -I 91_datagram-forwarding_impl.py  (표준 라이브러리만 쓴다)
from collections import deque

NETS = {
    1: ("ETH", ["H7", "R3", "H8"]),
    2: ("ETH", ["H1", "H2", "H3", "R1"]),
    3: ("FDDI", ["H4", "H5", "H6", "R1", "R2"]),
    4: ("PPP", ["R2", "R3"]),
}
# 포워딩 표: 목적지 네트워크 번호 → "IF"(직접 연결, 해당 인터페이스로 바로) 또는 다음 홉 라우터 이름.
# "*"는 나머지 전부(기본 라우터).
TABLES = {
    "H7": {1: "IF", "*": "R3"}, "H8": {1: "IF", "*": "R3"},
    "H1": {2: "IF", "*": "R1"}, "H2": {2: "IF", "*": "R1"}, "H3": {2: "IF", "*": "R1"},
    "H4": {3: "IF", 2: "R1", "*": "R2"}, "H5": {3: "IF", 2: "R1", "*": "R2"}, "H6": {3: "IF", 2: "R1", "*": "R2"},
    "R1": {2: "IF", 3: "IF", 1: "R2", 4: "R2"},
    "R2": {1: "R3", 2: "R1", 3: "IF", 4: "IF"},          # 예제의 R2 표
    "R3": {1: "IF", 4: "IF", 2: "R2", 3: "R2"},
}


def addr(name):
    """호스트의 IP 주소 (네트워크, 호스트). 호스트는 네트워크에 하나만 붙어 있다."""
    nets = [n for n, (_, m) in NETS.items() if name in m]
    assert len(nets) == 1, name
    return (nets[0], int(name[1:]))


def lookup(table, net):
    """표에서 목적지 네트워크를 찾는다. 없으면 기본 라우터("*")."""
    if net in table:
        return table[net]
    return table.get("*")


def shared_net(a, b):
    s = [n for n, (_, m) in NETS.items() if a in m and b in m]
    return s[0] if s else None


def link_addr(node, net):
    kind = NETS[net][0]
    return "-" if kind == "PPP" else f"{node} MAC"   # 점대점 링크는 받는 쪽이 하나라 MAC 주소를 쓰지 않는다


def forward(src, dst, ttl=64, tables=TABLES):
    """src가 dst에게 보낸 데이터그램이 지나가는 홉 목록을 돌려준다.
    홉마다 (보내는 노드, 표에서 찾은 값, 다음 홉, 지나는 네트워크, 프레임 출발지, 프레임 목적지, 선 위의 TTL)."""
    ip_src, ip_dst = addr(src), addr(dst)
    node, hops = src, []
    while node != dst:
        dnet = ip_dst[0]                               # 1. 목적지 주소의 네트워크 부분을 뽑는다
        entry = lookup(tables[node], dnet)              # 2. 포워딩 표에서 찾는다
        nxt = dst if entry == "IF" else entry           # 3. 직접 연결이면 목적지가 다음 홉
        net = shared_net(node, nxt)
        assert net is not None, (node, nxt)
        hops.append((node, entry, nxt, net, link_addr(node, net), link_addr(nxt, net), ttl))
        node = nxt
        if node != dst:                                 # 라우터가 받으면 TTL을 1 줄이고, 0이면 버린다
            ttl -= 1
            if ttl == 0:
                return hops, "TTL 0: 버림"
    return hops, (ip_src, ip_dst)


def bfs_router_hops(src, dst):
    """비교용: 네트워크 그래프에서 거치는 노드 수가 가장 적은 경로의 홉 수."""
    nodes = {x for _, m in NETS.values() for x in m}
    adj = {x: set() for x in nodes}
    for _, m in NETS.values():
        for a in m:
            for b in m:
                if a != b and not (a.startswith("H") and b.startswith("H") and False):
                    adj[a].add(b)
    dist, q = {src: 0}, deque([src])
    while q:
        u = q.popleft()
        for v in adj[u]:
            if v not in dist and (v == dst or v.startswith("R")):   # 호스트는 남의 데이터그램을 넘겨주지 않는다
                dist[v] = dist[u] + 1
                q.append(v)
    return dist[dst]


if __name__ == "__main__":
    # H7 → H8: 같은 네트워크 1이라 직접 보낸다
    hops, _ = forward("H7", "H8")
    print("H7→H8:", hops)
    assert hops == [("H7", "IF", "H8", 1, "H7 MAC", "H8 MAC", 64)]

    # H7 → H1: R3, R2, R1을 거친다
    hops, ips = forward("H7", "H1")
    for h in hops:
        print("H7→H1:", h)
    assert [h[0] for h in hops] == ["H7", "R3", "R2", "R1"] and hops[-1][2] == "H1"
    assert [h[3] for h in hops] == [1, 4, 3, 2]
    assert [h[6] for h in hops] == [64, 63, 62, 61]
    assert hops[0][5] == "R3 MAC" and hops[1][4:6] == ("-", "-") and hops[2][5] == "R1 MAC" and hops[3][5] == "H1 MAC"
    assert ips == ((1, 7), (2, 1))                     # IP 출발지·목적지는 처음부터 끝까지 그대로

    # 카드 C1(추적): H8 → H5
    hops, _ = forward("H8", "H5")
    print("H8→H5:", hops)
    assert [(h[0], h[2]) for h in hops] == [("H8", "R3"), ("R3", "R2"), ("R2", "H5")]
    # 다른 예: H1 → H6 은 R1 하나만 거친다
    assert [h[2] for h in forward("H1", "H6")[0]] == ["R1", "H6"]

    # 모든 호스트 쌍이 목적지에 닿고, 거치는 홉 수가 가장 짧은 경로와 같다
    hosts = [x for _, m in NETS.values() for x in m if x.startswith("H")]
    for a in hosts:
        for b in hosts:
            if a != b:
                hops, res = forward(a, b)
                assert res != "TTL 0: 버림" and len(hops) == bfs_router_hops(a, b), (a, b)

    # 표가 잘못되어 고리가 생기면(R2가 네트워크 2를 R3로 보냄, R3는 R2로) TTL이 끝없는 순환을 끊는다
    bad = dict(TABLES)
    bad["R2"] = {**TABLES["R2"], 2: "R3"}
    hops, res = forward("H7", "H1", ttl=8, tables=bad)
    assert res == "TTL 0: 버림" and len(hops) == 8
    assert hops[-1][0] == "R3" and hops[-1][2] == "R2" and hops[-1][6] == 1   # 카드 C5: 여덟 번째로 받은 R2가 TTL을 0으로 만들고 버린다
    print("고리 + TTL 8:", res, "홉", len(hops))

    print("ALL CHECKS PASSED")
```
{% endraw %}
