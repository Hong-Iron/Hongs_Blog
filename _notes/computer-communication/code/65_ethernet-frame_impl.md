---
layout: "note"
title: "65_ethernet-frame_impl.py"
display_title: "65_ethernet-frame_impl.py"
kind: "code"
kind_label: "코드 · 구현"
num: "65"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/ethernet-frame/"
parent_title: "MAC 주소와 이더넷 프레임"
description: "컴퓨터 통신 · MAC 주소와 이더넷 프레임 구현 코드"
sitemap: false
permalink: "/studies/computer-communication/code/65_ethernet-frame_impl/"
---
{% raw %}
[MAC 주소와 이더넷 프레임](/Hongs_Blog/studies/computer-communication/ethernet-frame/) 문서의 구현 코드다. `if __name__ == "__main__":` 아래가 자체 테스트다.

```python
# 이더넷 MAC 주소 분류, 어댑터의 수신 규칙, 프레임 만들기(채우기·CRC)와 테스트.
# 문서: 65.MAC 주소와 이더넷 프레임 (예시, 오해 상자, 카드 C2·C3)
# - 주소 6바이트를 사람이 읽는 꼴(16진수, 콜론)로 적을 때, 선에는 각 바이트의 가장 낮은 비트부터 나간다.
#   그래서 "선에 맨 먼저 나가는 비트"는 첫 바이트의 가장 낮은 비트(첫 바이트가 홀수면 1)다.
# - 프레임 = 목적지(6) + 출발지(6) + 종류(2) + 몸통(46~1500) + CRC(4) 바이트. 프리앰블(8)은 따로 앞에 붙는다.
# - CRC-32는 zlib.crc32와 같은 다항식이다. 선에 싣는 바이트 순서(작은 쪽 먼저)로 붙인다.
# 실행: python3 -I 65_ethernet-frame_impl.py   (표준 라이브러리만 씀)
import zlib

BROADCAST = "ff:ff:ff:ff:ff:ff"
MIN_BODY, MAX_BODY = 46, 1500
HEADER, CRC_LEN, PREAMBLE = 14, 4, 8


def parse(mac):
    parts = mac.lower().split(":")
    assert len(parts) == 6
    return bytes(int(p, 16) for p in parts)


def fmt(b):
    return ":".join(f"{x:02x}" for x in b)


def kind(mac):
    b = parse(mac)
    if b == b"\xff" * 6:
        return "broadcast"                 # 48비트가 모두 1
    if b[0] & 1:
        return "multicast"                 # 선에 맨 먼저 나가는 비트(첫 바이트의 가장 낮은 비트)가 1
    return "unicast"


def wire_bits(mac):
    """선에 나가는 순서대로 48비트."""
    out = []
    for x in parse(mac):
        out += [(x >> i) & 1 for i in range(8)]
    return out


def accept(dest, my_mac, groups=(), promiscuous=False):
    """어댑터가 받은 프레임을 호스트로 올리면 True, 버리면 False."""
    if promiscuous:
        return True
    k = kind(dest)
    if k == "broadcast":
        return True
    if k == "multicast":
        return parse(dest) in {parse(g) for g in groups}
    return parse(dest) == parse(my_mac)


def build(dest, src, ethertype, payload):
    """몸통이 46바이트보다 짧으면 0으로 채운다(패딩). 1500바이트를 넘으면 거절한다."""
    if len(payload) > MAX_BODY:
        raise ValueError("몸통이 1500바이트를 넘는다")
    body = payload + bytes(max(0, MIN_BODY - len(payload)))
    head = parse(dest) + parse(src) + ethertype.to_bytes(2, "big")
    crc = zlib.crc32(head + body).to_bytes(4, "little")
    return head + body + crc


def check(frame):
    """받은 쪽: CRC를 다시 계산해 맞는지 본다."""
    return zlib.crc32(frame[:-4]).to_bytes(4, "little") == frame[-4:]


if __name__ == "__main__":
    ex = "8:0:2b:e4:b1:2"
    assert fmt(parse(ex)) == "08:00:2b:e4:b1:02" and kind(ex) == "unicast"
    assert wire_bits(ex)[0] == 0
    assert kind(BROADCAST) == "broadcast" and sum(wire_bits(BROADCAST)) == 48
    assert kind("01:00:5e:00:00:fb") == "multicast" and wire_bits("01:00:5e:00:00:fb")[0] == 1
    assert kind("33:33:00:00:00:01") == "multicast"          # 0x33 = 0011 0011, 가장 낮은 비트 1
    assert kind("02:00:00:00:00:01") == "unicast"            # 0x02는 짝수 -> 유니캐스트
    assert kind("fe:ff:ff:ff:ff:ff") == "unicast"            # 비트 47개가 1이어도 첫 비트가 0
    assert kind("80:00:00:00:00:01") == "unicast"            # 0x80은 높은 자리가 1이지만 짝수 -> 유니캐스트 (오해 상자)
    print("[OK] 주소 분류: 8:0:2b:e4:b1:2 유니캐스트, ff..ff 브로드캐스트, 01:00:5e.. 멀티캐스트")

    # 수신 규칙 (카드 C2): 내 주소 08:00:2b:e4:b1:02, 가입한 그룹 01:00:5e:00:00:fb
    me, grp = ex, ["01:00:5e:00:00:fb"]
    cases = {
        "08:00:2b:e4:b1:02": True,     # 내 유니캐스트
        "08:00:2b:e4:b1:03": False,    # 남의 유니캐스트
        BROADCAST: True,               # 브로드캐스트
        "01:00:5e:00:00:fb": True,     # 가입한 멀티캐스트
        "01:00:5e:00:00:01": False,    # 가입 안 한 멀티캐스트
    }
    for d, want in cases.items():
        assert accept(d, me, grp) == want, d
        assert accept(d, me, grp, promiscuous=True)       # 무차별 모드는 모두 올린다
    print("[OK] 수신 규칙 5가지 경우와 무차별 모드")

    # 프레임 크기: 10바이트 데이터 -> 36바이트 채움 -> 64바이트, 프리앰블까지 72바이트
    f = build(BROADCAST, ex, 0x0800, b"0123456789")
    assert len(f) == 64 and len(f) + PREAMBLE == 72 and f[14 + 10:14 + 46] == bytes(36)
    assert check(f)
    bad = bytearray(f); bad[20] ^= 0x01
    assert not check(bytes(bad))
    big = build(BROADCAST, ex, 0x0800, bytes(1500))
    assert len(big) == 1518 and check(big)
    try:
        build(BROADCAST, ex, 0x0800, bytes(1501))
        raise AssertionError
    except ValueError:
        pass
    assert HEADER + MIN_BODY + CRC_LEN == 64 and HEADER + MAX_BODY + CRC_LEN == 1518
    assert 64 * 8 == 512
    print("[OK] 프레임: 최소 64바이트(몸통 46), 최대 1518바이트(몸통 1500), CRC로 1비트 오류 검출")

    # 종류 칸: 1500 이하면 길이, 0x0600(1536) 이상이면 상위 프로토콜 종류
    assert 1500 < 0x0600 == 1536 and 0x0800 > 0x0600 and 0x0806 > 0x0600
    assert 2 ** 48 == 281_474_976_710_656 and 2 ** 48 // 8_000_000_000 == 35_184 and 2 ** 24 == 16_777_216
    print("ALL CHECKS PASSED")
```
{% endraw %}
