---
layout: "note"
title: "97_cidr_impl.py"
display_title: "97_cidr_impl.py"
kind: "code"
kind_label: "코드 · 구현"
num: "97"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/cidr/"
parent_title: "CIDR"
description: "컴퓨터 통신 · CIDR 구현 코드"
sitemap: false
permalink: "/studies/computer-communication/code/97_cidr_impl/"
---
{% raw %}
[CIDR](/Hongs_Blog/studies/computer-communication/cidr/) 문서의 구현 코드다. `if __name__ == "__main__":` 아래가 자체 테스트다.

```python
# CIDR(클래스 없는 주소)의 접두사 표기, 범위 → 블록 나누기, 경로 병합, 최장 접두사 일치를 구현하고 시험한다.
# 실행: python3 97_cidr_impl.py  (표준 라이브러리만 씀. ipaddress 모듈은 답 맞추기용으로만 씀)
#
# 주소는 32비트 정수로 다룬다. "a.b.c.d/k"는 앞 k비트가 같은 주소 2^(32-k)개의 묶음(블록)이다.
import ipaddress
import random


def ip2int(s):
    a, b, c, d = (int(x) for x in s.split("."))
    return (a << 24) | (b << 16) | (c << 8) | d


def int2ip(n):
    return ".".join(str((n >> sh) & 255) for sh in (24, 16, 8, 0))


def mask(k):
    """접두사 길이 k의 마스크: 앞 k비트가 1, 나머지가 0."""
    return ((1 << 32) - 1) ^ ((1 << (32 - k)) - 1) if k else 0


def parse(prefix):
    """"210.10.8.0/21" → (시작 주소 정수, k). 호스트 부분에 1이 남아 있으면 잘못 쓴 표기로 보고 알린다."""
    addr, k = prefix.split("/")
    a, k = ip2int(addr), int(k)
    if a & ~mask(k) & 0xFFFFFFFF:
        raise ValueError(f"{prefix}: 앞 {k}비트 뒤에 1이 남아 있다. 블록의 시작 주소가 아니다")
    return a, k


def fmt(a, k):
    return f"{int2ip(a)}/{k}"


def block_range(prefix):
    a, k = parse(prefix)
    return a, a + (1 << (32 - k)) - 1


def range_to_prefixes(first, last):
    """first~last(정수, 양 끝 포함)를 겹치지 않는 가장 적은 수의 블록으로 나눈다.
    시작 주소에서 '경계가 맞는 가장 큰 2의 거듭제곱 블록'을 떼어 내는 일을 되풀이한다."""
    out = []
    while first <= last:
        size = first & -first if first else 1 << 32      # 시작 주소가 허락하는 가장 큰 블록(경계 정렬)
        while size > last - first + 1:                    # 남은 범위를 넘지 않게 줄인다
            size >>= 1
        out.append((first, 32 - size.bit_length() + 1))
        first += size
    return out


def aggregate(prefixes):
    """다음 홉이 같은 블록들을 가능한 한 합친다. 짝(형제) 블록 둘은 접두사가 1비트 짧은 블록 하나가 된다."""
    s = set(parse(p) for p in prefixes)
    changed = True
    while changed:
        changed = False
        for a, k in sorted(s, key=lambda x: (-x[1], x[0])):
            if (a, k) not in s or k == 0:
                continue
            sib = a ^ (1 << (32 - k))                    # k번째 비트만 다른 짝
            if (sib, k) in s:
                s -= {(a, k), (sib, k)}
                s.add((a & mask(k - 1), k - 1))
                changed = True
        # 다른 블록 안에 완전히 들어가는 블록도 지운다
        for a, k in list(s):
            if any(k2 < k and (a & mask(k2)) == a2 for a2, k2 in s):
                s.discard((a, k))
    return [fmt(a, k) for a, k in sorted(s)]


def lpm(table, dst):
    """최장 접두사 일치. table은 [(접두사, 다음 홉)], 맞는 줄 가운데 접두사가 가장 긴 줄의 다음 홉을 돌려준다.
    줄마다 '목적지 AND 마스크 == 블록 시작 주소'인지 보는 일은 서브넷 포워딩과 똑같다."""
    d = ip2int(dst)
    best = None
    for p, nh in table:
        a, k = parse(p)
        if d & mask(k) == a and (best is None or k > best[0]):
            best = (k, nh, p)
    return best  # (길이, 다음 홉, 맞은 줄) 또는 None


def lpm_trace(table, dst):
    """카드와 연습용: 줄마다 AND 결과와 일치 여부를 적는다."""
    d = ip2int(dst)
    rows = []
    for p, nh in table:
        a, k = parse(p)
        r = d & mask(k)
        rows.append((p, int2ip(r), r == a, nh))
    return rows


def lpm_brute(table, dst):
    """맞추기용 느린 구현: ipaddress 모듈로 블록 안에 드는지 보고 가장 긴 것을 고른다."""
    d = ipaddress.ip_address(dst)
    cands = [(ipaddress.ip_network(p).prefixlen, nh) for p, nh in table if d in ipaddress.ip_network(p)]
    return max(cands)[1] if cands else None


if __name__ == "__main__":
    # 1. 예제: 네트워크 A = 210.10.0.x ~ 210.10.7.x, 네트워크 B = 210.10.8.x ~ 210.10.15.x
    A = range_to_prefixes(ip2int("210.10.0.0"), ip2int("210.10.7.255"))
    B = range_to_prefixes(ip2int("210.10.8.0"), ip2int("210.10.15.255"))
    assert [fmt(*x) for x in A] == ["210.10.0.0/21"]
    assert [fmt(*x) for x in B] == ["210.10.8.0/21"]
    assert format(8, "08b") == "00001000" and (8 >> 3) == 1        # 셋째 바이트 앞 5비트 = 00001 (그래서 '1'로 읽기 쉽다)
    # "210.10.1.0/21"은 호스트 부분에 1이 남은 잘못된 표기다. 정규화하면 A와 같은 블록이 된다.
    try:
        parse("210.10.1.0/21"); raise AssertionError
    except ValueError:
        pass
    assert ipaddress.ip_network("210.10.1.0/21", strict=False) == ipaddress.ip_network("210.10.0.0/21")
    # (first_network_address, count) = (210.10.0, 8): C 크기 블록 8개 = 2^3 → 접두사 24 - 3 = 21
    assert 24 - (8).bit_length() + 1 == 21
    # 라우터 Y에서는 A, B 두 줄이 한 줄로 합쳐진다
    assert aggregate(["210.10.0.0/21", "210.10.8.0/21"]) == ["210.10.0.0/20"]
    assert block_range("210.10.0.0/20") == (ip2int("210.10.0.0"), ip2int("210.10.15.255"))
    print("예: A = 210.10.0.0/21, B = 210.10.8.0/21, Y에서 병합 = 210.10.0.0/20")

    # 2. 카드 C2: 192.20.32.0 ~ 192.20.47.255 (C 크기 16개)
    c2 = [fmt(*x) for x in range_to_prefixes(ip2int("192.20.32.0"), ip2int("192.20.47.255"))]
    assert c2 == ["192.20.32.0/20"] and int2ip(mask(20)) == "255.255.240.0"
    print("C2:", c2, "마스크", int2ip(mask(20)))

    # 3. 카드 C3: 최장 접두사 일치
    T = [("200.0.0.0/16", "P"), ("200.0.64.0/18", "Q"), ("200.0.72.0/21", "R"), ("0.0.0.0/0", "S")]
    for dst, want in [("200.0.75.9", "R"), ("200.0.100.1", "Q"), ("200.0.3.3", "P"), ("200.1.0.1", "S")]:
        got = lpm(T, dst)[1]
        assert got == want == lpm_brute(T, dst), (dst, got)
    tr = lpm_trace(T, "200.0.75.9")
    assert [(r[1], r[2]) for r in tr] == [("200.0.0.0", True), ("200.0.64.0", True), ("200.0.72.0", True), ("0.0.0.0", True)]
    tr2 = lpm_trace(T, "200.0.100.1")
    assert [(r[1], r[2]) for r in tr2] == [("200.0.0.0", True), ("200.0.64.0", True), ("200.0.96.0", False), ("0.0.0.0", True)]
    print("C3: 200.0.75.9 → R(/21), 200.0.100.1 → Q(/18)")

    # 4. 카드 C5: 경계가 맞지 않는 범위 210.10.2.0 ~ 210.10.9.255 (C 크기 8개)는 한 줄이 안 된다
    c5 = [fmt(*x) for x in range_to_prefixes(ip2int("210.10.2.0"), ip2int("210.10.9.255"))]
    assert c5 == ["210.10.2.0/23", "210.10.4.0/22", "210.10.8.0/23"]
    print("C5:", c5)

    # 5. 오해 예: 210.10.0.0/21 + 210.10.8.0/22 는 /20으로 합칠 수 없다(12.x~15.x가 빠진다)
    assert aggregate(["210.10.0.0/21", "210.10.8.0/22"]) == ["210.10.0.0/21", "210.10.8.0/22"]

    # 6. 무작위 비교: lpm == 느린 구현, range_to_prefixes가 범위를 빈틈·겹침 없이 덮고 개수가 최소
    rng = random.Random(97)
    for _ in range(2000):
        tbl = []
        for _ in range(rng.randint(1, 8)):
            k = rng.randint(0, 32)
            a = rng.getrandbits(32) & mask(k)
            tbl.append((fmt(a, k), f"N{len(tbl)}"))
        # 같은 블록이 두 번 나오면 첫 줄만 남긴다
        seen, t2 = set(), []
        for p, nh in tbl:
            if p not in seen:
                seen.add(p); t2.append((p, nh))
        dst = int2ip(rng.getrandbits(32) if rng.random() < 0.5 else (parse(rng.choice(t2)[0])[0] | rng.getrandbits(8)))
        r = lpm(t2, dst)
        assert (r[1] if r else None) == lpm_brute(t2, dst)
    for _ in range(2000):
        f = rng.getrandbits(32); l = min(0xFFFFFFFF, f + rng.getrandbits(rng.randint(0, 20)))
        ours = range_to_prefixes(f, l)
        ref = list(ipaddress.summarize_address_range(ipaddress.ip_address(f), ipaddress.ip_address(l)))
        assert [fmt(*x) for x in ours] == [str(n) for n in ref]
    print("무작위 비교 4,000회 일치")

    # 7. 문서 본문의 숫자: 마스크, 블록 크기, 예제 1(호스트 1,000대), 예제 2(기본 경로 /0)
    assert int2ip(mask(21)) == "255.255.248.0" and int2ip(mask(20)) == "255.255.240.0"
    assert int2ip(mask(28)) == "255.255.255.240" and 2 ** (32 - 28) == 16
    assert block_range("230.50.10.0/28") == (ip2int("230.50.10.0"), ip2int("230.50.10.15"))
    assert 2 ** (32 - 21) == 2048 == 8 * 256
    k = 32
    while 2 ** (32 - k) - 2 < 1000:
        k -= 1
    assert k == 22 and 2 ** (32 - 22) == 1024
    assert block_range("198.51.100.0/22") == (ip2int("198.51.100.0"), ip2int("198.51.103.255"))
    try:                                                   # 셋째 바이트 101에서 시작하는 /22는 경계가 안 맞는다
        parse("198.51.101.0/22"); raise AssertionError
    except ValueError:
        pass
    Y = [("210.10.0.0/20", "X"), ("0.0.0.0/0", "ISP")]
    assert lpm(Y, "210.10.5.1")[1] == "X" and lpm(Y, "210.10.20.1")[1] == "ISP"
    assert format(20, "08b") == "00010100"                 # 20의 앞 4비트 0001 ≠ 0000
    assert lpm([("10.1.2.3/32", "H")], "10.1.2.3")[1] == "H" and lpm([("10.1.2.3/32", "H")], "10.1.2.4") is None
    Y2 = [("210.10.0.0/20", "X"), ("210.10.12.0/22", "Z")]
    assert lpm(Y2, "210.10.15.3")[1] == "Z" and lpm(Y2, "210.10.11.3")[1] == "X"
    print("본문 숫자: /21 = 255.255.248.0, 1,000대 → /22, 210.10.20.1 → ISP")
    print("ALL CHECKS PASSED")
```
{% endraw %}
