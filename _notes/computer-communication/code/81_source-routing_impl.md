---
layout: "note"
title: "81_source-routing_impl.py"
display_title: "81_source-routing_impl.py"
kind: "code"
kind_label: "코드 · 구현"
num: "81"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/source-routing/"
parent_title: "소스 라우팅"
description: "컴퓨터 통신 · 소스 라우팅 구현 코드"
sitemap: false
permalink: "/studies/computer-communication/code/81_source-routing_impl/"
---
{% raw %}
[소스 라우팅](/Hongs_Blog/studies/computer-communication/source-routing/) 문서의 구현 코드다. `if __name__ == "__main__":` 아래가 자체 테스트다.

```python
# 소스 라우팅의 세 가지 헤더 처리 방식(회전, 제거, 포인터)을 구현하고 시험한다.
# 실행: python3 81_source-routing_impl.py  (표준 라이브러리만 씀)
#
# 약속: 헤더는 포트 번호 목록이고, 그림처럼 왼쪽에서 오른쪽으로 적는다.
# 스위치는 맨 오른쪽 칸(포인터 방식에서는 포인터가 가리키는 칸)을 읽고 그 포트로 내보낸다.
# 토폴로지는 예제 그림(스위치 3개, 호스트 A~H)을 따른다.

WIRES = [
    (("S1", 0), ("D", 0)), (("S1", 1), ("S2", 3)), (("S1", 2), ("A", 0)), (("S1", 3), ("C", 0)),
    (("S2", 0), ("S3", 0)), (("S2", 1), ("F", 0)), (("S2", 2), ("E", 0)),
    (("S3", 1), ("G", 0)), (("S3", 2), ("H", 0)), (("S3", 3), ("B", 0)),
]
PEER = {}
for a, b in WIRES:
    PEER[a], PEER[b] = b, a
SWITCHES = {"S1", "S2", "S3"}


def make_header(ports):
    """지나갈 스위치 순서대로의 포트 목록 [p1, p2, p3]를 받아, 첫 스위치가 맨 오른쪽을 읽도록 뒤집어 적는다."""
    return list(reversed(ports))


def rotate(h, ptr):
    port = h[-1]
    return port, [port] + h[:-1], ptr          # 쓴 번호를 왼쪽 끝으로 돌린다. 길이 그대로


def strip(h, ptr):
    return h[-1], h[:-1], ptr                  # 쓴 번호를 떼어 낸다. 헤더가 한 칸씩 짧아진다


def pointer(h, ptr):
    return h[ptr], h, ptr - 1                  # 헤더는 그대로 두고 포인터만 왼쪽으로 한 칸 옮긴다


def deliver(src, header, method):
    """src 호스트에서 출발해 스위치마다 헤더를 처리한다. [(스위치, 그 스위치가 받은 헤더, 포인터, 나간 포트)]와 도착 노드."""
    node, port = PEER[(src, 0)]
    h, ptr = list(header), len(header) - 1
    log = []
    while node in SWITCHES:
        got = (list(h), ptr)
        out, h, ptr = method(h, ptr)
        log.append((node, got[0], got[1], out))
        node, port = PEER[(node, out)]
    return log, node, h


if __name__ == "__main__":
    # 그림: A -> B, 스위치마다 1, 0, 3번 포트. 처음 헤더는 [3, 0, 1].
    hdr = make_header([1, 0, 3])
    assert hdr == [3, 0, 1]
    log, dst, last = deliver("A", hdr, rotate)
    assert dst == "B" and [x[3] for x in log] == [1, 0, 3]
    assert [x[1] for x in log] == [[3, 0, 1], [1, 3, 0], [0, 1, 3]]    # 그림의 세 헤더
    assert last == [3, 0, 1]                                          # 세 번 돌면 처음 모양으로 돌아온다

    log, dst, last = deliver("A", hdr, strip)
    assert dst == "B" and [x[1] for x in log] == [[3, 0, 1], [3, 0], [3]] and last == []

    log, dst, last = deliver("A", hdr, pointer)
    assert dst == "B" and all(x[1] == [3, 0, 1] for x in log) and [x[2] for x in log] == [2, 1, 0]
    print("A->B 회전:", [x[1] for x in deliver("A", hdr, rotate)[0]])

    # 카드 C2: D -> H. 스위치마다 1, 0, 2번 포트.
    hdr2 = make_header([1, 0, 2])
    assert hdr2 == [2, 0, 1]
    log, dst, _ = deliver("D", hdr2, strip)
    assert dst == "H" and [x[1] for x in log] == [[2, 0, 1], [2, 0], [2]]
    log, dst, _ = deliver("D", hdr2, rotate)
    assert dst == "H" and [x[1] for x in log] == [[2, 0, 1], [1, 2, 0], [0, 1, 2]]
    log, dst, _ = deliver("D", hdr2, pointer)
    assert [x[2] for x in log] == [2, 1, 0]

    # 흔한 실수: 순서를 거꾸로 적으면 엉뚱한 곳으로 간다. [1, 0, 3]을 그대로 넣으면 S1이 3번(C 쪽)으로 보낸다.
    log, dst, _ = deliver("A", [1, 0, 3], strip)
    assert dst == "C"
    # 카드 C2의 흔한 오답: D -> H를 [1, 0, 2]로 적으면 S1이 2번 포트(A 쪽)로 보낸다.
    assert deliver("D", [1, 0, 2], strip)[1] == "A"

    # 모든 호스트 쌍에서 세 방식이 같은 곳에 닿는다(경로는 경로 탐색으로 구한 포트 목록).
    from collections import deque

    def ports_between(s, d):
        prev = {s: None}
        q = deque([s])
        while q:
            u = q.popleft()
            for (n, p), (m, mp) in PEER.items():
                if n == u and m not in prev:
                    prev[m] = (u, p)
                    q.append(m)
        out, v = [], d
        while prev[v] is not None:
            u, p = prev[v]
            if u in SWITCHES:
                out.append(p)
            v = u
        return list(reversed(out))

    hosts = ["A", "B", "C", "D", "E", "F", "G", "H"]
    n = 0
    for s in hosts:
        for d in hosts:
            if s != d:
                h = make_header(ports_between(s, d))
                for m in (rotate, strip, pointer):
                    assert deliver(s, h, m)[1] == d
                n += 1
    assert n == 56
    print("ALL CHECKS PASSED")
```
{% endraw %}
