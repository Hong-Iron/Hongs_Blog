---
layout: "note"
title: "90_ip-address_verify.py"
display_title: "90_ip-address_verify.py"
kind: "code"
kind_label: "코드 · 검증"
num: "90"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/ip-address/"
parent_title: "IP 주소와 클래스"
description: "컴퓨터 통신 · IP 주소와 클래스 검증 코드"
sitemap: false
permalink: "/studies/computer-communication/code/90_ip-address_verify/"
---
{% raw %}
[IP 주소와 클래스](/Hongs_Blog/studies/computer-communication/ip-address/) 문서의 검증 코드다. `if __name__ == "__main__":` 아래가 자체 테스트다.

```python
# IP 주소와 클래스 문서의 계산을 확인한다: 점 십진 표기 ↔ 32비트, 첫 비트로 클래스 고르기,
# 네트워크 부분과 호스트 부분 나누기, 클래스마다 네트워크 수와 호스트 수.
# 실행: python3 -I 90_ip-address_verify.py  (표준 라이브러리만 쓴다)

CLASSES = [  # (이름, 앞 비트, 네트워크 칸 비트 수(앞 비트 제외), 호스트 비트 수)
    ("A", "0", 7, 24),
    ("B", "10", 14, 16),
    ("C", "110", 21, 8),
]


def to_int(s):
    a = [int(x) for x in s.split(".")]
    assert len(a) == 4 and all(0 <= x <= 255 for x in a)
    return (a[0] << 24) | (a[1] << 16) | (a[2] << 8) | a[3]


def to_dotted(v):
    return ".".join(str((v >> k) & 0xFF) for k in (24, 16, 8, 0))


def bits(v):
    return format(v, "032b")


def classify(s):
    b = bits(to_int(s))
    for name, lead, nbits, hbits in CLASSES:
        if b.startswith(lead):
            net_len = len(lead) + nbits                  # 네트워크 부분 = 앞 비트 + 네트워크 칸
            v = to_int(s)
            net = v >> hbits << hbits
            host = v & ((1 << hbits) - 1)
            return name, net_len, to_dotted(net), host
    if b.startswith("1110"):
        return "D", None, None, None
    return "E", None, None, None


def same_network(a, b):
    ca, cb = classify(a), classify(b)
    return ca[0] == cb[0] and ca[2] == cb[2]


if __name__ == "__main__":
    # 예제의 세 주소
    assert classify("10.3.2.4")[:3] == ("A", 8, "10.0.0.0")
    assert classify("128.96.33.81")[:3] == ("B", 16, "128.96.0.0")
    assert classify("192.12.69.77")[:3] == ("C", 24, "192.12.69.0")
    assert classify("128.96.33.81")[3] == 33 * 256 + 81 == 8529
    assert bits(to_int("128.96.33.81"))[:8] == "10000000"
    assert bits(to_int("192.12.69.77"))[:8] == "11000000"
    assert to_dotted(to_int("165.194.27.100")) == "165.194.27.100" and classify("165.194.27.100")[0] == "B"

    # 첫 바이트 범위가 앞 비트에서 나온다
    first = {c: [] for c in "ABCDE"}
    for x in range(256):
        first[classify(f"{x}.1.2.3")[0]].append(x)
    rng = {c: (min(v), max(v)) for c, v in first.items()}
    print("첫 바이트 범위:", rng)
    assert rng == {"A": (0, 127), "B": (128, 191), "C": (192, 223), "D": (224, 239), "E": (240, 255)}

    # 네트워크 수와 호스트 수(모두 0과 모두 1인 호스트 번호를 뺀 값)
    for name, lead, nbits, hbits in CLASSES:
        assert len(lead) + nbits + hbits == 32
        print(name, "네트워크", 2 ** nbits, "개, 주소", 2 ** hbits, "개, 쓸 수 있는 호스트", 2 ** hbits - 2)
    assert 2 ** 7 == 128 and 2 ** 24 - 2 == 16_777_214
    assert 2 ** 14 == 16_384 and 2 ** 16 - 2 == 65_534
    assert 2 ** 21 == 2_097_152 and 2 ** 8 - 2 == 254

    # 같은 네트워크 판단: 네트워크 부분이 같으면 같은 네트워크
    assert same_network("128.96.33.81", "128.96.200.1")
    assert not same_network("128.96.33.81", "128.97.33.81")
    assert same_network("192.12.69.77", "192.12.69.1") and not same_network("192.12.69.77", "192.12.70.77")

    # 카드 C1: 이진수 → 점 표기
    assert to_dotted(int("11000000" "00001100" "01000101" "01001101", 2)) == "192.12.69.77"
    # 카드 C2: 200.23.16.5 와 200.23.17.5 는 C 클래스라 서로 다른 네트워크
    assert classify("200.23.16.5")[0] == "C" and not same_network("200.23.16.5", "200.23.17.5")
    # 카드 C2 (나): 150.10.1.1 과 150.10.250.9 는 B 클래스, 같은 네트워크
    assert same_network("150.10.1.1", "150.10.250.9")

    # 모든 32비트 값은 다섯 클래스 중 정확히 하나에 든다(앞 비트가 겹치지 않음)
    leads = ["0", "10", "110", "1110", "1111"]
    for a in leads:
        for b in leads:
            if a != b:
                assert not a.startswith(b) and not b.startswith(a)
    assert sum(2 ** (32 - len(l)) for l in leads) == 2 ** 32

    print("ALL CHECKS PASSED")
```
{% endraw %}
