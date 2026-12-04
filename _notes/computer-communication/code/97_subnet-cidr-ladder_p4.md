---
layout: "note"
title: "97_subnet-cidr-ladder_p4.py"
display_title: "97_subnet-cidr-ladder_p4.py"
kind: "code"
kind_label: "코드 · 문제 4 풀이"
num: "97"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/subnet-cidr-ladder/"
parent_title: "서브넷·CIDR 포워딩 예제 사다리"
description: "컴퓨터 통신 · 서브넷·CIDR 포워딩 예제 사다리 문제 4 풀이 코드"
sitemap: false
permalink: "/studies/computer-communication/code/97_subnet-cidr-ladder_p4/"
---
{% raw %}
[서브넷·CIDR 포워딩 예제 사다리](/Hongs_Blog/studies/computer-communication/subnet-cidr-ladder/) 문서의 문제 4 풀이 코드다. `if __name__ == "__main__":` 아래가 자체 테스트다.

```python
# 서브넷·CIDR 포워딩 예제 사다리: 문제 1~4의 답을 모두 계산해 확인한다.
# 실행: python3 97_subnet-cidr-ladder_p4.py  (표준 라이브러리만 씀)
# 테이블 찾기는 '줄마다 목적지 AND 마스크 == 줄의 번호인가'를 보고, 맞는 줄이 여럿이면 1이 가장 많은 마스크(최장 접두사)를 고른다.


def ip2int(s):
    a, b, c, d = (int(x) for x in s.split("."))
    return (a << 24) | (b << 16) | (c << 8) | d


def int2ip(n):
    return ".".join(str((n >> sh) & 255) for sh in (24, 16, 8, 0))


def mask(k):
    return (0xFFFFFFFF << (32 - k)) & 0xFFFFFFFF if k else 0


def lookup(table, dst):
    """table: [(번호, 접두사 길이, 다음 홉)]. (맞은 줄 목록, 고른 다음 홉)을 돌려준다."""
    d = ip2int(dst)
    hits = [(n, k, nh) for n, k, nh in table if d & mask(k) == ip2int(n)]
    best = max(hits, key=lambda h: h[1]) if hits else None
    return hits, (best[2] if best else None)


def smallest_prefix_for(hosts):
    """호스트 hosts대를 담는 가장 작은 블록: 네트워크 번호(호스트 부분 모두 0)와 브로드캐스트(모두 1) 두 개를 뺀다."""
    k = 32
    while (1 << (32 - k)) - 2 < hosts:
        k -= 1
    return k


if __name__ == "__main__":
    # 문제 1: 라우터 R1, D = 128.96.34.139
    R1 = [("128.96.34.0", 25, "interface 0"), ("128.96.34.128", 25, "interface 1"), ("128.96.33.0", 24, "R2")]
    assert format(139, "08b") == "10001011"
    assert int2ip(ip2int("128.96.34.139") & mask(25)) == "128.96.34.128"
    assert int2ip(ip2int("128.96.34.139") & mask(24)) == "128.96.34.0"
    hits, nh = lookup(R1, "128.96.34.139")
    assert [h[0] for h in hits] == ["128.96.34.128"] and nh == "interface 1"
    print("문제 1:", nh)

    # 문제 2: 최장 접두사 일치
    T2 = [("210.10.0.0", 20, "X"), ("210.10.12.0", 22, "Z"), ("0.0.0.0", 0, "ISP")]
    assert format(13, "08b") == "00001101" and 13 & 0b11110000 == 0 and 13 & 0b11111100 == 12
    hits, nh = lookup(T2, "210.10.13.40")
    assert [h[0] for h in hits] == ["210.10.0.0", "210.10.12.0", "0.0.0.0"] and nh == "Z"
    assert lookup(T2, "210.10.9.1")[1] == "X" and lookup(T2, "210.10.16.1")[1] == "ISP"
    print("문제 2:", nh)

    # 문제 3: 병합
    blocks = [("200.23.16.0", 23), ("200.23.18.0", 23), ("200.23.20.0", 22)]
    covered = sorted(x for n, k in blocks for x in range(ip2int(n) >> 8, (ip2int(n) >> 8) + (1 << (24 - k))))
    assert [x & 255 for x in covered] == list(range(16, 24))      # 셋째 바이트 16~23, 빈틈 없음
    assert 16 % 8 == 0 and int2ip(ip2int("200.23.16.0") & mask(21)) == "200.23.16.0"
    assert int2ip(ip2int("200.23.23.255") & mask(21)) == "200.23.16.0"
    assert int2ip(mask(21)) == "255.255.248.0"
    Y = [("200.23.16.0", 21, "X")]
    X = [("200.23.16.0", 23, "C1"), ("200.23.18.0", 23, "C2"), ("200.23.20.0", 22, "C3")]
    assert lookup(Y, "200.23.21.9")[1] == "X" and lookup(X, "200.23.21.9")[1] == "C3"
    # C4 200.23.24.0/23을 더하면 16~25, 10개라 한 블록이 안 된다: /21 + /23 두 줄
    assert int2ip(ip2int("200.23.24.0") & mask(21)) == "200.23.24.0" != "200.23.16.0"
    assert int2ip(ip2int("200.23.24.0") & mask(20)) == "200.23.16.0"   # /20으로 묶으면 26~31까지 남의 것을 끌어온다
    print("문제 3: Y = 200.23.16.0/21 → X, 200.23.21.9 → X → C3")

    # 문제 4: 165.194.27.0/24를 연구실 A(100대), B(50대), C(20대)로 나누기
    ks = [smallest_prefix_for(h) for h in (100, 50, 20)]
    assert ks == [25, 26, 27]
    assert [int2ip(mask(k)) for k in ks] == ["255.255.255.128", "255.255.255.192", "255.255.255.224"]
    assert [(1 << (32 - k)) - 2 for k in ks] == [126, 62, 30]
    base = ip2int("165.194.27.0")
    starts, cur = [], base
    for k in ks:                                   # 큰 블록부터 경계에 맞춰 차례로 놓는다
        assert cur % (1 << (32 - k)) == 0
        starts.append(int2ip(cur)); cur += 1 << (32 - k)
    assert starts == ["165.194.27.0", "165.194.27.128", "165.194.27.192"] and int2ip(cur) == "165.194.27.224"
    R = [(starts[0], 25, "interface 0"), (starts[1], 26, "interface 1"), (starts[2], 27, "interface 2"),
         ("0.0.0.0", 0, "165.194.1.1")]
    assert lookup(R, "165.194.27.200")[1] == "interface 2"
    assert lookup(R, "165.194.27.150")[1] == "interface 1"
    assert lookup(R, "165.194.27.99")[1] == "interface 0"
    assert lookup(R, "165.194.17.5")[1] == "165.194.1.1"
    assert lookup(R, "165.194.27.230")[1] == "165.194.1.1"          # 비워 둔 224~255
    print("문제 4:", starts, "→ .200은 interface 2, .150은 interface 1")
    print("ALL CHECKS PASSED")
```
{% endraw %}
