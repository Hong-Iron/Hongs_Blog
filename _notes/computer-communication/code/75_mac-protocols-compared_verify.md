---
layout: "note"
title: "75_mac-protocols-compared_verify.py"
display_title: "75_mac-protocols-compared_verify.py"
kind: "code"
kind_label: "코드 · 검증"
num: "75"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/mac-protocols-compared/"
parent_title: "매체 접근 제어 방식 비교"
description: "컴퓨터 통신 · 매체 접근 제어 방식 비교 검증 코드"
sitemap: false
permalink: "/studies/computer-communication/code/75_mac-protocols-compared_verify/"
---
{% raw %}
[매체 접근 제어 방식 비교](/Hongs_Blog/studies/computer-communication/mac-protocols-compared/) 문서의 검증 코드다. `if __name__ == "__main__":` 아래가 자체 테스트다.

```python
# 매체 접근 제어 방식 비교 문서의 숫자를 확인한다: 충돌 한 번에 버리는 양(바이트)
#  - CSMA/CD(10 Mbps 이더넷): 최악이라도 51.2 us 안에 충돌을 알아채고 멈춘다 -> 그동안 실은 비트 수
#  - 충돌 감지 없이 데이터를 끝까지 보낼 때(무선에서 RTS/CTS를 안 쓸 때): 데이터 전체
#  - CSMA/CA(RTS/CTS): RTS 20바이트(802.11 제어 프레임 길이)
#  - 토큰 패싱: 정상 상태에서 충돌이 없다
# 실행: python3 -I 75_mac-protocols-compared_verify.py  (표준 라이브러리만 씀)

RATE_ETH = 10_000_000          # 10 Mbps
SLOT_US = 51.2                 # 이더넷 최악 왕복(충돌을 확실히 알아채는 데 걸리는 시간)
DATA = 1500                    # 이더넷 최대 데이터 길이(바이트)
RTS = 20


def cd_waste_bytes():
    bits = RATE_ETH * SLOT_US / 1_000_000
    return bits / 8


if __name__ == "__main__":
    cd = cd_waste_bytes()
    assert abs(cd - 64) < 1e-9, cd                     # 512비트 = 64바이트 = 최소 프레임 길이
    assert DATA / RTS == 75                            # 데이터 충돌 대신 RTS 충돌: 75분의 1
    assert round(DATA / cd, 1) == 23.4                 # CD가 없을 때보다 약 23분의 1
    waste = {"CSMA/CD": cd, "CSMA/CA(RTS)": RTS, "무선, RTS 없음": DATA, "토큰 패싱": 0}
    print(waste)
    print("ALL CHECKS PASSED")
```
{% endraw %}
