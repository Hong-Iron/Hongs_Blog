---
layout: "note"
title: "66_csma-cd-practice_p5.py"
display_title: "66_csma-cd-practice_p5.py"
kind: "code"
kind_label: "코드 · 문제 5 풀이"
num: "66"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/csma-cd-practice/"
parent_title: "CSMA/CD 계산 연습"
description: "컴퓨터 통신 · CSMA/CD 계산 연습 문제 5 풀이 코드"
sitemap: false
permalink: "/studies/computer-communication/code/66_csma-cd-practice_p5/"
---
{% raw %}
[CSMA/CD 계산 연습](/Hongs_Blog/studies/computer-communication/csma-cd-practice/) 문서의 문제 5 풀이 코드다. `if __name__ == "__main__":` 아래가 자체 테스트다.

```python
# 66.CSMA-CD 계산 연습 문제 5: 랜카드가 포기하기까지 백오프로 기다릴 수 있는 시간의 합
# 약속: 시도는 16번까지. 1~15번째 충돌 뒤에는 백오프하고, 16번째 시도도 충돌하면 포기한다.
# 실행: python3 -I 66_csma-cd-practice_p5.py  (표준 라이브러리만 씀)
from fractions import Fraction as F

SLOT_US = F(512, 10)       # 51.2 μs
CAP = 10
MAX_ATTEMPTS = 16


def size(n):
    return 2 ** min(n, CAP)


if __name__ == "__main__":
    backoffs = range(1, MAX_ATTEMPTS)                         # 1~15번째 충돌 뒤의 백오프
    worst = sum(size(n) - 1 for n in backoffs)
    # 1~10번째: (2-1) + (4-1) + ... + (1024-1) = 2046 - 10 = 2036, 11~15번째: 5 x 1023 = 5115
    assert sum(size(n) - 1 for n in range(1, 11)) == 2036
    assert sum(size(n) - 1 for n in range(11, 16)) == 5115
    assert worst == 7151
    assert worst * SLOT_US == F(3661312, 10)                  # 366,131.2 μs, 약 0.37초
    # 평균: k를 고르게 뽑으면 평균은 (개수 - 1) / 2
    mean = sum(F(size(n) - 1, 2) for n in backoffs)
    assert mean == F(7151, 2) and mean * SLOT_US == F(1830656, 10)   # 183,065.6 μs
    # 변형: 범위를 1024에서 멈추지 않으면 15번째 충돌 뒤 하나만으로 최대 (2^15 - 1) x 51.2 μs
    assert (2**15 - 1) * SLOT_US == F(16776704, 10)           # 1,677,670.4 μs, 약 1.7초
    print("ALL CHECKS PASSED")
```
{% endraw %}
