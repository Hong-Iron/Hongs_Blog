---
layout: "note"
title: "89_fragmentation-ladder_p4.py"
display_title: "89_fragmentation-ladder_p4.py"
kind: "code"
kind_label: "코드 · 문제 4 풀이"
num: "89"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/fragmentation-ladder/"
parent_title: "단편화 예제 사다리"
description: "컴퓨터 통신 · 단편화 예제 사다리 문제 4 풀이 코드"
sitemap: false
permalink: "/studies/computer-communication/code/89_fragmentation-ladder_p4/"
---
{% raw %}
[단편화 예제 사다리](/Hongs_Blog/studies/computer-communication/fragmentation-ladder/) 문서의 문제 4 풀이 코드다. `if __name__ == "__main__":` 아래가 자체 테스트다.

```python
# 단편화 예제 사다리의 네 문제 답을 계산하고 확인한다.
# 헤더는 옵션 없는 20바이트. Offset 칸은 8바이트 단위. MF = 1이면 "뒤에 조각이 더 있다".
# 실행: python3 -I 89_fragmentation-ladder_p4.py  (표준 라이브러리만 쓴다)

HDR = 20


def fragment(d, mtu, off=0, mf=0):
    """데이터 d바이트, Offset off, MF mf인 데이터그램이 MTU mtu를 만났을 때의 조각 목록.
    조각마다 (데이터 바이트, Offset 칸, MF, Total Length)."""
    if HDR + d <= mtu:
        return [(d, off, mf, HDR + d)]
    r = (mtu - HDR) // 8 * 8          # 마지막이 아닌 조각의 데이터: 8의 배수로 내림
    out, pos = [], 0
    while pos < d:
        n = min(r, d - pos)
        last = pos + n >= d
        out.append((n, off + pos // 8, mf if last else 1, HDR + n))
        pos += n
    return out


def coverage(frags):
    """조각들이 덮는 바이트 구간과 원래 데이터 길이(MF = 0 조각이 있을 때)."""
    spans = sorted((o * 8, o * 8 + (tl - HDR)) for o, mf, tl in frags)
    end = next((o * 8 + tl - HDR for o, mf, tl in frags if mf == 0), None)
    gaps, cur = [], 0
    for a, b in spans:
        if a > cur:
            gaps.append((cur, a))
        cur = max(cur, b)
    if end is not None and cur < end:
        gaps.append((cur, end))
    return end, gaps


if __name__ == "__main__":
    # 문제 1: Total Length 4,000 (데이터 3,980), MTU 1,500
    p1 = fragment(3980, 1500)
    print("문제 1:", p1)
    assert (1500 - 20) // 8 * 8 == 1480
    assert p1 == [(1480, 0, 1, 1500), (1480, 185, 1, 1500), (1020, 370, 0, 1040)]

    # 문제 2: Total Length 2,400 (데이터 2,380), MTU 1,000 — 980은 8의 배수가 아니라 976
    assert (1000 - 20) % 8 == 4
    p2 = fragment(2380, 1000)
    print("문제 2:", p2)
    assert p2 == [(976, 0, 1, 996), (976, 122, 1, 996), (428, 244, 0, 448)]

    # 문제 3: 문제 1의 두 번째 조각(1,480바이트, Offset 185, MF 1)이 MTU 576을 만남
    p3 = fragment(1480, 576, off=185, mf=1)
    print("문제 3:", p3)
    assert (576 - 20) // 8 * 8 == 552
    assert p3 == [(552, 185, 1, 572), (552, 254, 1, 572), (376, 323, 1, 396)]

    # 문제 4: 목적지에 도착한 조각 (Offset, MF, Total Length)
    arrived = [(0, 1, 1500), (370, 0, 1040), (254, 1, 572), (185, 1, 572)]
    end, gaps = coverage(arrived)
    print("문제 4:", end, gaps)
    assert end == 3980 and end + HDR == 4000            # (가) 원래 데이터 3,980, Total Length 4,000
    assert gaps == [(2584, 2960)]                       # (나) 바이트 2,584~2,959가 빔
    assert 2584 // 8 == 323 and 2960 - 2584 == 376      # 빠진 조각: Offset 323, 데이터 376
    end, gaps = coverage(arrived + [(323, 1, 396)])
    assert gaps == []                                    # (다) 다 모여 재조립 끝
    # (라) 조각들의 데이터 합 = 원래 데이터
    assert 1480 + 552 + 552 + 376 + 1020 == 3980

    print("ALL CHECKS PASSED")
```
{% endraw %}
