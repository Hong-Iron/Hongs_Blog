---
layout: "note"
title: "92_address-change-in-forwarding_verify.py"
display_title: "92_address-change-in-forwarding_verify.py"
kind: "code"
kind_label: "코드 · 검증"
num: "92"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/address-change-in-forwarding/"
parent_title: "전달 과정에서 바뀌는 주소"
description: "컴퓨터 통신 · 전달 과정에서 바뀌는 주소 검증 코드"
sitemap: false
permalink: "/studies/computer-communication/code/92_address-change-in-forwarding_verify/"
---
{% raw %}
[전달 과정에서 바뀌는 주소](/Hongs_Blog/studies/computer-communication/address-change-in-forwarding/) 문서의 검증 코드다. `if __name__ == "__main__":` 아래가 자체 테스트다.

```python
# 전달 과정에서 바뀌는 주소 문서의 주장을 확인한다.
# A(LAN 1) → 라우터 R → B(LAN 2)로 가는 데이터그램을 실제 IPv4 헤더 바이트로 만들어,
# 구간마다 이더넷 프레임의 MAC 주소와 IP 헤더의 어느 바이트가 바뀌는지 비교한다.
# 주소 값은 Kurose & Ross 6장의 예와 같다.
# 실행: python3 -I 92_address-change-in-forwarding_verify.py  (표준 라이브러리만 쓴다)

# ---- 88_ip-header_impl.py에서 복사한 부분 (파일끼리 import하지 않는다) ----
FIELDS = [
    ("version", 4), ("ihl", 4), ("tos", 8), ("total_length", 16),
    ("ident", 16), ("flags", 3), ("offset", 13),
    ("ttl", 8), ("protocol", 8), ("checksum", 16),
    ("src", 32), ("dst", 32),
]
NAMES_BY_BYTE = {0: "version/ihl", 1: "tos", 2: "total_length", 3: "total_length",
                 4: "ident", 5: "ident", 6: "flags/offset", 7: "flags/offset",
                 8: "ttl", 9: "protocol", 10: "checksum", 11: "checksum",
                 12: "src", 13: "src", 14: "src", 15: "src",
                 16: "dst", 17: "dst", 18: "dst", 19: "dst"}


def ip_to_int(s):
    a = [int(x) for x in s.split(".")]
    return (a[0] << 24) | (a[1] << 16) | (a[2] << 8) | a[3]


def checksum(data):
    s = 0
    for i in range(0, len(data), 2):
        s += (data[i] << 8) | data[i + 1]
        s = (s & 0xFFFF) + (s >> 16)
    return (~s) & 0xFFFF


def build(f):
    f = dict(f, ihl=5, checksum=0)
    bits = 0
    for name, n in FIELDS:
        bits = (bits << n) | f[name]
    raw = bits.to_bytes(20, "big")
    return raw[:10] + checksum(raw).to_bytes(2, "big") + raw[12:]


def parse(raw):
    bits = int.from_bytes(raw[:20], "big")
    out, pos = {}, 160
    for name, n in FIELDS:
        pos -= n
        out[name] = (bits >> pos) & ((1 << n) - 1)
    return out


def router_forward(hdr):
    """라우터: 체크섬 검사 → TTL 1 줄임 → 0이면 버림 → 체크섬 다시 계산."""
    assert checksum(hdr) == 0, "체크섬 오류"
    h = parse(hdr)
    if h["ttl"] <= 1:
        return None
    b = bytearray(hdr)
    b[8] = h["ttl"] - 1
    b[10:12] = b"\x00\x00"
    b[10:12] = checksum(bytes(b)).to_bytes(2, "big")
    return bytes(b)
# ---- 복사 끝 ----


# 인터페이스마다 (IP 주소, MAC 주소)
A = ("111.111.111.111", "74-29-9C-E8-FF-55")
R1 = ("111.111.111.110", "E6-E9-00-17-BB-4B")   # 라우터의 LAN 1 쪽
R2 = ("222.222.222.220", "1A-23-F9-CD-06-9B")   # 라우터의 LAN 2 쪽
B = ("222.222.222.222", "49-BD-D2-C7-56-2A")


def frame(mac_dst, mac_src, ip_hdr):
    return {"mac_dst": mac_dst, "mac_src": mac_src, "type": 0x0800, "ip": ip_hdr}


def send(src, dst, router_in, router_out, ttl=64, ident=0x1c46, length=84):
    """src → 라우터 → dst. 두 구간의 프레임을 돌려준다.
    router_in은 src 쪽 라우터 인터페이스, router_out은 dst 쪽 인터페이스."""
    hdr = build(dict(version=4, tos=0, total_length=length, ident=ident, flags=0, offset=0,
                     ttl=ttl, protocol=1, src=ip_to_int(src[0]), dst=ip_to_int(dst[0])))
    f1 = frame(router_in[1], src[1], hdr)          # 구간 1: 목적지 MAC은 라우터(다음 홉)
    hdr2 = router_forward(f1["ip"])                # 라우터: 프레임을 벗기고 IP 헤더만 처리
    f2 = frame(dst[1], router_out[1], hdr2)        # 구간 2: 새 프레임, 출발지 MAC은 라우터의 다른 쪽
    return f1, f2


def changed_fields(h1, h2):
    return sorted({NAMES_BY_BYTE[i] for i in range(20) if h1[i] != h2[i]})


if __name__ == "__main__":
    # 1. A → B
    f1, f2 = send(A, B, R1, R2)
    print("구간 1 MAC:", f1["mac_src"], "->", f1["mac_dst"])
    print("구간 2 MAC:", f2["mac_src"], "->", f2["mac_dst"])
    print("바뀐 IP 헤더 칸:", changed_fields(f1["ip"], f2["ip"]))
    assert (f1["mac_src"], f1["mac_dst"]) == (A[1], R1[1])
    assert (f2["mac_src"], f2["mac_dst"]) == (R2[1], B[1])
    p1, p2 = parse(f1["ip"]), parse(f2["ip"])
    assert p1["src"] == p2["src"] == ip_to_int(A[0]) and p1["dst"] == p2["dst"] == ip_to_int(B[0])
    assert changed_fields(f1["ip"], f2["ip"]) == ["checksum", "ttl"]   # 바뀌는 칸은 TTL과 체크섬뿐
    assert (p1["ttl"], p2["ttl"]) == (64, 63)
    assert checksum(f1["ip"]) == 0 and checksum(f2["ip"]) == 0         # 두 구간 모두 받는 쪽 검사를 통과
    print("체크섬:", hex(p1["checksum"]), "->", hex(p2["checksum"]))
    # TTL이 1 줄면 TTL·Protocol 16비트 묶음이 0x0100 줄어, 체크섬은 0x0100 커진다(1의 보수 덧셈에서 자리올림이 없을 때)
    assert p2["checksum"] == p1["checksum"] + 0x0100

    # 2. 카드: 반대 방향 B → A
    g1, g2 = send(B, A, R2, R1)
    assert (g1["mac_src"], g1["mac_dst"]) == ("49-BD-D2-C7-56-2A", "1A-23-F9-CD-06-9B")
    assert (g2["mac_src"], g2["mac_dst"]) == ("E6-E9-00-17-BB-4B", "74-29-9C-E8-FF-55")
    q1, q2 = parse(g1["ip"]), parse(g2["ip"])
    assert q1["src"] == q2["src"] == ip_to_int("222.222.222.222")
    assert q1["dst"] == q2["dst"] == ip_to_int("111.111.111.111")
    assert (q1["ttl"], q2["ttl"]) == (64, 63)

    # 3. 같은 LAN 안 (A → 111.111.111.112): 라우터를 거치지 않으니 IP 목적지와 MAC 목적지가 같은 기기를 가리키고 TTL도 그대로
    C = ("111.111.111.112", "CC-49-DE-D0-AB-7D")
    hdr = build(dict(version=4, tos=0, total_length=84, ident=1, flags=0, offset=0,
                     ttl=64, protocol=1, src=ip_to_int(A[0]), dst=ip_to_int(C[0])))
    fc = frame(C[1], A[1], hdr)
    assert fc["mac_dst"] == C[1] and parse(fc["ip"])["ttl"] == 64

    # 4. 라우터가 나가는 쪽 MTU 때문에 자르면 Total Length·Flags·Offset도 바뀐다(조건부)
    big = build(dict(version=4, tos=0, total_length=1500, ident=7, flags=0, offset=0,
                     ttl=64, protocol=6, src=ip_to_int(A[0]), dst=ip_to_int(B[0])))
    fwd = router_forward(big)
    d, r = 1480, (576 - 20) // 8 * 8                    # 데이터 1,480바이트, MTU 576이면 조각당 552
    frags, pos = [], 0
    while pos < d:
        n = min(r, d - pos)
        h = parse(fwd)
        frags.append(build(dict(h, total_length=20 + n, flags=1 if pos + n < d else 0, offset=pos // 8)))
        pos += n
    names = set()
    for fr in frags:
        names |= set(changed_fields(big, fr))
    print("조각을 내면 바뀌는 칸:", sorted(names))
    assert names == {"checksum", "flags/offset", "total_length", "ttl"}
    got = [(parse(fr)["total_length"], parse(fr)["flags"], parse(fr)["offset"]) for fr in frags]
    print("조각 (Total Length, MF, Offset):", got)
    assert got == [(572, 1, 0), (572, 1, 69), (396, 0, 138)]   # 카드 C4의 값
    assert all(parse(fr)["ident"] == 7 and parse(fr)["dst"] == ip_to_int(B[0]) for fr in frags)

    # 5. 라우터는 인터페이스마다 IP 주소와 MAC 주소가 하나씩
    assert R1[0].split(".")[0] == A[0].split(".")[0] and R2[0].split(".")[0] == B[0].split(".")[0]
    assert R1[1] != R2[1]

    print("ALL CHECKS PASSED")
```
{% endraw %}
