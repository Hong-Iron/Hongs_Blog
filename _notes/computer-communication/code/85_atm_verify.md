---
layout: "note"
title: "85_atm_verify.py"
display_title: "85_atm_verify.py"
kind: "code"
kind_label: "코드 · 검증"
num: "85"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/atm/"
parent_title: "ATM"
description: "컴퓨터 통신 · ATM 검증 코드"
sitemap: false
permalink: "/studies/computer-communication/code/85_atm_verify/"
---
{% raw %}
[ATM](/Hongs_Blog/studies/computer-communication/atm/) 문서의 검증 코드다. `if __name__ == "__main__":` 아래가 자체 테스트다.

```python
# ATM 문서의 계산을 확인한다: 셀의 오버헤드, 1,500바이트를 싣는 데 드는 셀 수, 음성을 셀에 모으는 시간
# 실행: python3 -I 85_atm_verify.py  (표준 라이브러리만 씀)
import math
from fractions import Fraction

HEADER, PAYLOAD = 5, 48                 # 바이트
CELL = HEADER + PAYLOAD
VOICE_BPS = 64_000                      # 전화 음성 한 통화(PCM 8,000번 x 8비트)


def cells_for(nbytes):
    return math.ceil(nbytes / PAYLOAD)


def fill_time_ms(nbytes, bps=VOICE_BPS):
    """음성 한 통화가 nbytes를 채우는 데 걸리는 시간(ms)"""
    return Fraction(nbytes * 8, bps) * 1000


if __name__ == "__main__":
    assert CELL == 53
    over = Fraction(HEADER, CELL)
    assert round(float(over) * 100, 1) == 9.4                  # 셀 하나의 약 9.4%가 머리말
    assert cells_for(1500) == 32 and 1500 / PAYLOAD == 31.25   # 1,500바이트 -> 셀 32개
    assert cells_for(1500) * CELL == 1696                      # 선 위에 실리는 바이트
    assert 300 * PAYLOAD == 14_400                              # 셀 300개면 14,400바이트를 싣는다
    assert fill_time_ms(48) == 6                                # 48바이트를 채우는 데 6 ms
    assert fill_time_ms(1500) == Fraction(375, 2)               # 1,500바이트면 187.5 ms
    assert 8000 * 8 == VOICE_BPS
    print(f"머리말 비율 {float(over):.4f}, 1500바이트 -> 셀 {cells_for(1500)}개({cells_for(1500) * CELL}바이트), "
          f"채우는 시간 48바이트 {float(fill_time_ms(48))} ms / 1500바이트 {float(fill_time_ms(1500))} ms")
    print("ALL CHECKS PASSED")
```
{% endraw %}
