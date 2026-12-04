---
layout: "note"
title: "96_subnetting_verify.py"
display_title: "96_subnetting_verify.py"
kind: "code"
kind_label: "코드 · 검증"
num: "96"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/subnetting/"
parent_title: "서브넷팅"
description: "컴퓨터 통신 · 서브넷팅 검증 코드"
sitemap: false
permalink: "/studies/computer-communication/code/96_subnetting_verify/"
---
{% raw %}
[서브넷팅](/Hongs_Blog/studies/computer-communication/subnetting/) 문서의 검증 코드다. `if __name__ == "__main__":` 아래가 자체 테스트다.

```python
# 서브넷팅 문서의 주장과 카드 답을 확인한다: 마스크 AND로 네트워크 번호 꺼내기, 서브넷 포워딩 알고리즘, 잘못된 마스크의 결과.
# 실행: python3 96_subnetting_verify.py  (표준 라이브러리만 씀)


def ip2int(s):
    a, b, c, d = (int(x) for x in s.split("."))
    return (a << 24) | (b << 16) | (c << 8) | d


def int2ip(n):
    return ".".join(str((n >> sh) & 255) for sh in (24, 16, 8, 0))


def AND(a, m):
    return int2ip(ip2int(a) & ip2int(m))


def classful_net(addr):
    """서브넷 이전 방식: 첫 비트로 클래스를 보고 네트워크 부분을 자른다(A: 0…, B: 10…, C: 110…)."""
    first = ip2int(addr) >> 24
    if first < 128:
        return AND(addr, "255.0.0.0")
    if first < 192:
        return AND(addr, "255.255.0.0")
    return AND(addr, "255.255.255.0")


def forward(table, D, trace=None):
    """포워딩 알고리즘 그대로: 줄마다 D1 = 마스크 & D, D1 == 서브넷 번호면 그 줄의 다음 홉.
    맞는 줄이 없으면 기본 라우터(table에 'default'가 있으면)."""
    for num, m, nh in table:
        if num == "default":
            continue
        d1 = AND(D, m)
        if trace is not None:
            trace.append((num, m, d1, d1 == num))
        if d1 == num:
            return nh
    for num, m, nh in table:
        if num == "default":
            return nh
    return None


def bits(addr):
    return ".".join(format(int(x), "08b") for x in addr.split("."))


if __name__ == "__main__":
    # 1. 확장성 문제의 숫자
    assert round(2 / 255 * 100, 2) == 0.78 and round(256 / 65535 * 100, 2) == 0.39
    assert 2 ** 8 == 256 and 260 > 254                   # 260대는 C 하나(호스트 부분 8비트)에 안 들어간다

    # 2. 서브넷 사용 전과 후의 네트워크 번호
    assert classful_net("128.96.33.14") == "128.96.0.0"
    assert AND("128.96.33.14", "255.255.255.0") == "128.96.33.0"
    assert classful_net("128.96.34.139") == classful_net("128.96.33.14")   # 서브넷 전에는 같은 네트워크로 보인다

    # 3. /25 마스크(255.255.255.128)로 34.x를 반으로 가른다
    assert AND("128.96.34.15", "255.255.255.128") == "128.96.34.0"
    assert AND("128.96.34.139", "255.255.255.128") == "128.96.34.128"
    assert bits("255.255.255.128").count("1") == 25
    assert bits("128.96.34.139").split(".")[3] == "10001011" and bits("128.96.34.15").split(".")[3] == "00001111"

    # 4. 라우터 R1의 포워딩 테이블
    R1 = [("128.96.34.0", "255.255.255.128", "interface 0"),
          ("128.96.34.128", "255.255.255.128", "interface 1"),
          ("128.96.33.0", "255.255.255.0", "R2")]
    assert forward(R1, "128.96.34.15") == "interface 0"
    assert forward(R1, "128.96.34.139") == "interface 1"
    assert forward(R1, "128.96.33.14") == "R2"
    # 카드 C2: D = 128.96.33.200의 줄별 AND
    tr = []
    assert forward(R1, "128.96.33.200", tr) == "R2"
    assert [(t[2], t[3]) for t in tr] == [("128.96.33.128", False), ("128.96.33.128", False), ("128.96.33.0", True)]
    print("C2 추적:", tr)
    # 맞는 줄이 없으면(기본 경로가 없는 R1) 버린다
    assert forward(R1, "128.96.35.7") is None

    # 5. 호스트의 테이블: H1(128.96.34.15)은 자기 서브넷이면 직접, 아니면 기본 라우터 R1(128.96.34.1)
    H1 = [("128.96.34.0", "255.255.255.128", "interface 0"), ("default", None, "128.96.34.1")]
    assert forward(H1, "128.96.34.139") == "128.96.34.1"      # H2는 다른 서브넷 → R1로
    assert forward(H1, "128.96.34.100") == "interface 0"
    H3 = [("128.96.33.0", "255.255.255.0", "interface 0"), ("default", None, "128.96.33.1")]
    assert forward(H3, "128.96.34.139") == "128.96.33.1"

    # 6. '발전' 표 (165.194.x)
    router = [("165.194.27.0", "255.255.255.0", "Interface 0"), ("165.194.17.0", "255.255.255.0", "Interface 1"),
              ("default", None, "165.194.1.1")]
    assert forward(router, "165.194.27.100") == "Interface 0"
    assert forward(router, "165.194.17.5") == "Interface 1"
    assert forward(router, "200.20.20.7") == "165.194.1.1"
    host_ok = [("165.194.27.0", "255.255.255.0", "Interface 0"), ("default", None, "165.194.27.254")]
    assert forward(host_ok, "165.194.17.5") == "165.194.27.254"
    # 카드 C4: 마스크를 255.255.0.0으로 잘못 넣으면 17.x를 같은 네트워크로 보고 직접 보내려 한다
    host_bad = [("165.194.0.0", "255.255.0.0", "Interface 0"), ("default", None, "165.194.27.254")]
    assert forward(host_bad, "165.194.17.5") == "Interface 0"
    assert forward(host_bad, "8.8.8.8") == "165.194.27.254"   # 사이트 밖은 여전히 된다

    # 7. 1이 연속이 아닌 마스크도 AND 계산은 그대로 된다(권장되지는 않음)
    assert AND("128.96.34.139", "255.255.0.255") == "128.96.0.139"
    print("ALL CHECKS PASSED")
```
{% endraw %}
