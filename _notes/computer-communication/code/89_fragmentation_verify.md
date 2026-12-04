---
layout: "note"
title: "89_fragmentation_verify.py"
display_title: "89_fragmentation_verify.py"
kind: "code"
kind_label: "코드 · 검증"
num: "89"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/fragmentation/"
parent_title: "단편화와 재조립"
description: "컴퓨터 통신 · 단편화와 재조립 검증 코드"
sitemap: false
permalink: "/studies/computer-communication/code/89_fragmentation_verify/"
---
{% raw %}
[단편화와 재조립](/Hongs_Blog/studies/computer-communication/fragmentation/) 문서의 검증 코드다. `if __name__ == "__main__":` 아래가 자체 테스트다.

```python
# 단편화와 재조립 문서의 계산과 주장을 확인한다.
# Offset 칸에는 "데이터가 원래 데이터그램의 몇 번째 바이트부터인지"를 8로 나눈 값이 들어간다(8바이트 단위).
# 헤더는 옵션 없는 20바이트로 둔다. MF(More Fragments) = 1이면 "내 뒤에 조각이 더 있다".
# 실행: python3 -I 89_fragmentation_verify.py  (표준 라이브러리만 쓴다)
import random

HDR = 20


def fragment(dg, mtu):
    """dg = dict(ident, off, mf, data). off는 8바이트 단위. MTU를 넘으면 잘라서 조각 목록을 돌려준다."""
    if HDR + len(dg["data"]) <= mtu:
        return [dg]
    room = (mtu - HDR) // 8 * 8                 # 마지막이 아닌 조각의 데이터는 8의 배수여야 한다
    assert room > 0
    out, pos, data = [], 0, dg["data"]
    while pos < len(data):
        piece = data[pos:pos + room]
        last = pos + len(piece) >= len(data)
        out.append(dict(ident=dg["ident"], off=dg["off"] + pos // 8,
                        mf=dg["mf"] if last else 1, data=piece))
        pos += len(piece)
    return out


def total_length(f):
    return HDR + len(f["data"])


def reassemble(frags):
    """같은 ident끼리 모은 조각들. 빈틈 없이 다 모였으면 데이터를, 아니면 None을 돌려준다."""
    if not frags:
        return None
    end = None
    for f in frags:
        if f["mf"] == 0:
            end = f["off"] * 8 + len(f["data"])   # MF = 0 조각이 전체 길이를 알려 준다
    if end is None:
        return None
    buf = bytearray(end)
    have = [False] * end
    for f in frags:
        s = f["off"] * 8
        buf[s:s + len(f["data"])] = f["data"]
        for i in range(s, s + len(f["data"])):
            have[i] = True
    return bytes(buf) if all(have) else None


def through(path_mtus, dg):
    """라우터마다 필요할 때만 자른다. 중간에서 다시 붙이지 않는다."""
    cur = [dg]
    for mtu in path_mtus:
        cur = [g for f in cur for g in fragment(f, mtu)]
        assert all(total_length(f) <= mtu for f in cur)
    return cur


def show(frs):
    return [(len(f["data"]), f["off"], f["off"] * 8, f["mf"], total_length(f)) for f in frs]


if __name__ == "__main__":
    data = bytes(range(256)) * 5 + bytes(120)       # 1,400바이트
    assert len(data) == 1400
    dg = dict(ident=0x1234, off=0, mf=0, data=data)

    # --- 문서의 예: H1 -ETH 1500- R1 -FDDI 1500- R2 -PPP 532- R3 -ETH 1500- H8 ---
    path = [1500, 1500, 532, 1500]
    fr = through(path, dg)
    print("MTU 532:", show(fr))
    assert show(fr) == [(512, 0, 0, 1, 532), (512, 64, 512, 1, 532), (376, 128, 1024, 0, 396)]
    assert reassemble(fr) == data
    assert total_length(dg) == 1420 and total_length(dg) > 532      # 1,420 > 532라 R2에서 잘린다
    assert through([1500, 1500], dg) == [dg]                        # 앞 두 구간에서는 그대로
    # 뒤의 ETH 1500 구간에서도 다시 붙이지 않으니 조각 셋이 그대로 간다
    assert len(through([1500, 1500, 532], dg)) == len(fr) == 3

    # --- PPP의 MTU가 512라면 512바이트 데이터 조각은 지나갈 수 없다 ---
    assert HDR + 512 == 532 > 512
    fr512 = through([1500, 1500, 512, 1500], dg)
    print("MTU 512:", show(fr512))
    assert show(fr512) == [(488, 0, 0, 1, 508), (488, 61, 488, 1, 508), (424, 122, 976, 0, 444)]

    # --- 8의 배수가 아닌 크기로 자르면 Offset으로 위치를 적을 수 없다 ---
    assert (532 - 20) % 8 == 0 and (512 - 20) % 8 == 4             # 492는 8의 배수가 아니라 488로 내린다

    # --- 다시 조각내기: 두 번째 조각(Offset 64)이 MTU 300 링크를 만나면 ---
    sub = fragment(fr[1], 300)
    print("재단편화:", show(sub))
    assert show(sub) == [(280, 64, 512, 1, 300), (232, 99, 792, 1, 252)]
    assert all(f["mf"] == 1 for f in sub)          # 원래 MF = 1이었으니 마지막 작은 조각도 MF = 1
    assert reassemble([fr[0]] + sub + [fr[2]]) == data

    # --- 조각 하나가 사라지면 재조립할 수 없다 ---
    for k in range(3):
        assert reassemble(fr[:k] + fr[k + 1:]) is None

    # --- 무작위 시험: 경로의 MTU, 데이터 크기, 도착 순서를 바꿔도 목적지에서 원래대로 맞춘다 ---
    rng = random.Random(89)
    for _ in range(3000):
        n = rng.randint(1, 6000)
        d = bytes(rng.randrange(256) for _ in range(n))
        g = dict(ident=rng.randrange(1 << 16), off=0, mf=0, data=d)
        mtus = [rng.choice([68, 128, 296, 532, 576, 1006, 1500, 4352, 9000]) for _ in range(rng.randint(1, 5))]
        frs = through(mtus, g)
        assert all(len(f["data"]) % 8 == 0 for f in frs if f["mf"] == 1)
        assert sum(f["mf"] == 0 for f in frs) == 1
        rng.shuffle(frs)
        assert reassemble(frs) == d
        if len(frs) > 1:
            frs.pop(rng.randrange(len(frs)))
            assert reassemble(frs) is None

    # --- 카드 C1: 데이터 2,000바이트(Total Length 2,020)가 MTU 820 링크를 만나면 ---
    g = dict(ident=1, off=0, mf=0, data=bytes(2000))
    c1 = fragment(g, 820)
    print("카드 C1:", show(c1))
    assert show(c1) == [(800, 0, 0, 1, 820), (800, 100, 800, 1, 820), (400, 200, 1600, 0, 420)]

    # --- 카드 C5: (Offset 128, MF 0, TL 396)과 (Offset 0, MF 1, TL 532)만 도착 ---
    got = [dict(ident=9, off=128, mf=0, data=bytes(396 - HDR)), dict(ident=9, off=0, mf=1, data=bytes(532 - HDR))]
    assert 128 * 8 + (396 - HDR) == 1400                  # MF 0 조각이 원래 데이터 길이를 알려 준다
    assert reassemble(got) is None                        # 바이트 512~1023이 비어 아직 못 붙인다
    have = sorted((f["off"] * 8, f["off"] * 8 + len(f["data"])) for f in got)
    assert have == [(0, 512), (1024, 1400)]               # 빈 곳: 512~1023, 곧 Offset 64의 512바이트

    # --- 필드 범위: Offset 13비트 × 8 = 65,528 바이트 위치까지, Total Length 최대 65,535와 맞물린다 ---
    assert ((1 << 13) - 1) * 8 == 65528 and 65528 + 8 >= 65535 - 20

    print("ALL CHECKS PASSED")
```
{% endraw %}
