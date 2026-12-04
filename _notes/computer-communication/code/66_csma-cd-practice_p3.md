---
layout: "note"
title: "66_csma-cd-practice_p3.py"
display_title: "66_csma-cd-practice_p3.py"
kind: "code"
kind_label: "코드 · 문제 3 풀이"
num: "66"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/csma-cd-practice/"
parent_title: "CSMA/CD 계산 연습"
description: "컴퓨터 통신 · CSMA/CD 계산 연습 문제 3 풀이 코드"
sitemap: false
permalink: "/studies/computer-communication/code/66_csma-cd-practice_p3/"
---
{% raw %}
[CSMA/CD 계산 연습](/Hongs_Blog/studies/computer-communication/csma-cd-practice/) 문서의 문제 3 풀이 코드다. `if __name__ == "__main__":` 아래가 자체 테스트다.

```python
# 66.CSMA-CD 계산 연습 문제 3: 지수 백오프의 대기 범위와, 두 랜카드가 다시 충돌할 확률
# 실행: python3 -I 66_csma-cd-practice_p3.py  (표준 라이브러리만 씀)
from fractions import Fraction as F
from itertools import product

SLOT_US = F(512, 10)       # 51.2 μs
CAP = 10


def choices(n):
    """n번째 충돌 뒤 고를 수 있는 k: 0 ~ 2^min(n,10) - 1"""
    return range(2 ** min(n, CAP))


def max_wait_us(n):
    return (len(choices(n)) - 1) * SLOT_US


def same_pick_prob(n):
    """두 랜카드가 n번째 충돌 뒤 같은 k를 고를 확률(모든 쌍을 세어서 구한다)."""
    pairs = list(product(choices(n), repeat=2))
    return F(sum(1 for a, b in pairs if a == b), len(pairs))


if __name__ == "__main__":
    # (가) 세 번째 충돌 뒤
    assert list(choices(3)) == list(range(8))
    assert max_wait_us(3) == F(3584, 10)                     # 358.4 μs
    # (나) 열두 번째 충돌 뒤: 범위는 10번째부터 더 넓어지지 않는다
    assert len(choices(12)) == 1024 and max_wait_us(12) == F(523776, 10)   # 52,377.6 μs
    # (다) 두 랜카드가 첫 충돌 뒤 다시 부딪히고(1/2), 그다음에도 부딪혀(1/4) 세 번째 충돌에 이를 확률
    assert same_pick_prob(1) == F(1, 2) and same_pick_prob(2) == F(1, 4)
    assert same_pick_prob(1) * same_pick_prob(2) == F(1, 8)
    # 변형: 네 번째 충돌까지 갈 확률
    assert same_pick_prob(1) * same_pick_prob(2) * same_pick_prob(3) == F(1, 64)
    print("ALL CHECKS PASSED")
```
{% endraw %}
