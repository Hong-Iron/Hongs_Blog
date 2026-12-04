---
layout: "note"
title: "86_internet-service-model_verify.py"
display_title: "86_internet-service-model_verify.py"
kind: "code"
kind_label: "코드 · 검증"
num: "86"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/internet-service-model/"
parent_title: "인터넷과 IP 서비스 모델"
description: "컴퓨터 통신 · 인터넷과 IP 서비스 모델 검증 코드"
sitemap: false
permalink: "/studies/computer-communication/code/86_internet-service-model_verify/"
---
{% raw %}
[인터넷과 IP 서비스 모델](/Hongs_Blog/studies/computer-communication/internet-service-model/) 문서의 검증 코드다. `if __name__ == "__main__":` 아래가 자체 테스트다.

```python
# 인터넷과 IP 서비스 모델 문서의 주장을 확인한다.
# (1) 네트워크 종류가 n개일 때 번역 방식(두 종류마다 번역기 하나)과 표준 방식(종류마다 IP 연결 하나)에 드는 모듈 수
# (2) LAN1 - 라우터 X - X.25 망(L, M, N) - 라우터 Y - LAN2에서 A가 B에게 보낼 때, 층 경계 t1~t16의 메시지 모양
#     (봉투를 씌우고 벗기는 규칙으로 계산해 문서의 표와 비교한다)
# (3) 망 안의 노드 N은 맨 바깥 X.25 머리말(P-H)만 보고 넘기므로, IP 층 없이도 메시지가 모양 그대로 지나간다
# 실행: python3 -I 86_internet-service-model_verify.py  (표준 라이브러리만 씀)
from math import comb

# ---------------------------------------------------------------
# (1) 번역 vs 표준
# ---------------------------------------------------------------
def translators(n):
    return comb(n, 2)


def standard_modules(n):
    return n


# ---------------------------------------------------------------
# (2) 층 경계의 메시지 모양
#    각 장치의 층은 위에서 아래로 적는다. 아래로 내려가며 층마다 머리말(필요하면 꼬리말)을 붙이고,
#    올라가며 떼어 낸다. 경계 "k층 아래"를 지나는 메시지 = k층까지 붙인 모양.
# ---------------------------------------------------------------
HDR = {"TCP": ("TCP-H", None), "IP": ("IP-H", None), "LLC1": ("LLC1-H", None), "MAC1": ("MAC1-H", "MAC1-T"),
       "X25-3": ("P-H", None), "LLC2": ("LLC2-H", None), "MAC2": ("MAC2-H", "MAC2-T")}


def wrap(layers):
    """layers(위에서 아래로)를 모두 지나 내려간 뒤의 모양"""
    msg = ["DATA"]
    for lay in layers:
        h, t = HDR[lay]
        msg = [h] + msg + ([t] if t else [])
    return msg


# 경계 이름 -> 그 경계 위에 쌓인 층(위에서 아래로)
MOMENT = {
    "t1": ["TCP", "IP"], "t2": ["TCP", "IP", "LLC1"], "t3": ["TCP", "IP", "LLC1", "MAC1"],       # A가 내려감
    "t4": ["TCP", "IP", "LLC1", "MAC1"], "t5": ["TCP", "IP", "LLC1"], "t6": ["TCP", "IP"],         # X 왼쪽 올라감
    "t7": ["TCP", "IP"], "t8": ["TCP", "IP", "X25-3"],                                             # X 오른쪽 내려감
    "t9": ["TCP", "IP", "X25-3"], "t10": ["TCP", "IP"],                                            # Y 왼쪽 올라감
    "t11": ["TCP", "IP"], "t12": ["TCP", "IP", "LLC2"], "t13": ["TCP", "IP", "LLC2", "MAC2"],      # Y 오른쪽 내려감
    "t14": ["TCP", "IP", "LLC2", "MAC2"], "t15": ["TCP", "IP", "LLC2"], "t16": ["TCP", "IP"],      # B 올라감
}

# 문서의 표
TABLE = {
    ("t1", "t6", "t7", "t10", "t11", "t16"): ["IP-H", "TCP-H", "DATA"],
    ("t2", "t5"): ["LLC1-H", "IP-H", "TCP-H", "DATA"],
    ("t3", "t4"): ["MAC1-H", "LLC1-H", "IP-H", "TCP-H", "DATA", "MAC1-T"],
    ("t8", "t9"): ["P-H", "IP-H", "TCP-H", "DATA"],
    ("t12", "t15"): ["LLC2-H", "IP-H", "TCP-H", "DATA"],
    ("t13", "t14"): ["MAC2-H", "LLC2-H", "IP-H", "TCP-H", "DATA", "MAC2-T"],
}


# ---------------------------------------------------------------
# (3) 망 안의 노드: X.25 1~3층만 가지고 P-H를 보고 다음 노드로 넘긴다
# ---------------------------------------------------------------
def inner_node(msg):
    """망 안의 노드가 메시지를 받아 다시 내보낸다. 보는 것은 맨 바깥 머리말 P-H뿐이다."""
    assert msg[0] == "P-H"
    return list(msg), ["P-H"]


if __name__ == "__main__":
    rows = [(n, translators(n), standard_modules(n)) for n in range(2, 11)]
    assert rows[0] == (2, 1, 2) and rows[1] == (3, 3, 3) and rows[-1] == (10, 45, 10)
    assert all(translators(n) > standard_modules(n) for n in range(4, 50))
    assert translators(11) - translators(10) == 10            # 새 종류 하나가 생기면 번역기 10개가 더 필요
    for moments, shape in TABLE.items():
        for t in moments:
            assert wrap(MOMENT[t]) == shape, (t, wrap(MOMENT[t]), shape)
    assert sorted(MOMENT, key=lambda s: int(s[1:])) == [f"t{i}" for i in range(1, 17)]
    out, looked = inner_node(wrap(MOMENT["t8"]))
    assert out == wrap(MOMENT["t9"]) and looked == ["P-H"]   # 망 안을 지나도 모양 그대로, IP-H는 안 봄
    print("번역기 수 vs 표준 모듈 수:", rows)
    print("t1~t16 메시지 모양이 문서 표 6줄과 모두 같음, 망 안 노드는 P-H만 보고 넘김")
    print("ALL CHECKS PASSED")
```
{% endraw %}
