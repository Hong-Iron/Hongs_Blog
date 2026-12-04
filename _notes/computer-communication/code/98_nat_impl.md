---
layout: "note"
title: "98_nat_impl.py"
display_title: "98_nat_impl.py"
kind: "code"
kind_label: "코드 · 구현"
num: "98"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/nat/"
parent_title: "NAT와 공유기"
description: "컴퓨터 통신 · NAT와 공유기 구현 코드"
sitemap: false
permalink: "/studies/computer-communication/code/98_nat_impl/"
---
{% raw %}
[NAT와 공유기](/Hongs_Blog/studies/computer-communication/nat/) 문서의 구현 코드다. `if __name__ == "__main__":` 아래가 자체 테스트다.

```python
# 공유기의 NAT(주소 변환)를 표 하나로 흉내 내고 시험한다.
# 실행: python3 98_nat_impl.py  (표준 라이브러리만 씀)
#
# 패킷은 (출발 주소, 출발 포트, 도착 주소, 도착 포트) 네 값만 본다.
# 나가는 패킷: 출발 (사설 주소, 포트)를 (공인 주소, 새 포트)로 바꾸고 표에 적는다.
# 들어오는 패킷: 도착 (공인 주소, 포트)를 표에서 찾아 (사설 주소, 포트)로 바꾼다. 표에 없으면 버린다.
# 새 포트는 5001부터 차례로 준다(예제 그림의 번호에 맞춤. 실제 공유기는 고르는 방법이 제각각이다).


class NAT:
    def __init__(self, public_ip, first_port=5001):
        self.public = public_ip
        self.next_port = first_port
        self.wan2lan = {}          # (공인 주소, 포트) → (사설 주소, 포트)
        self.lan2wan = {}          # 반대 방향 찾기용

    def add_static(self, wan_port, lan_ip, lan_port):
        """포트 포워딩: 안에서 먼저 보내지 않아도 쓸 줄을 미리 적어 둔다."""
        self.wan2lan[(self.public, wan_port)] = (lan_ip, lan_port)
        self.lan2wan[(lan_ip, lan_port)] = (self.public, wan_port)

    def outbound(self, pkt):
        s_ip, s_port, d_ip, d_port = pkt
        key = (s_ip, s_port)
        if key not in self.lan2wan:                     # 처음 보는 (사설 주소, 포트)면 새 줄을 만든다
            while (self.public, self.next_port) in self.wan2lan:
                self.next_port += 1
            w = (self.public, self.next_port)
            self.next_port += 1
            self.lan2wan[key] = w
            self.wan2lan[w] = key
        w_ip, w_port = self.lan2wan[key]
        return (w_ip, w_port, d_ip, d_port)              # 도착 쪽은 건드리지 않는다

    def inbound(self, pkt):
        s_ip, s_port, d_ip, d_port = pkt
        hit = self.wan2lan.get((d_ip, d_port))
        if hit is None:
            return None                                  # 표에 없다: 누구에게 줄지 모른다 → 버린다
        return (s_ip, s_port, hit[0], hit[1])            # 출발 쪽은 건드리지 않는다


def show(p):
    return f"S: {p[0]}, {p[1]} / D: {p[2]}, {p[3]}"


if __name__ == "__main__":
    nat = NAT("138.76.29.7")
    # 예제 그림: 1 → 2 → 3 → 4
    p1 = ("10.0.0.1", 3345, "128.119.40.186", 80)
    p2 = nat.outbound(p1)
    assert p2 == ("138.76.29.7", 5001, "128.119.40.186", 80)
    assert nat.wan2lan == {("138.76.29.7", 5001): ("10.0.0.1", 3345)}
    p3 = ("128.119.40.186", 80, "138.76.29.7", 5001)
    p4 = nat.inbound(p3)
    assert p4 == ("128.119.40.186", 80, "10.0.0.1", 3345)
    for i, p in enumerate([p1, p2, p3, p4], 1):
        print(i, show(p))

    # 서버가 보는 출발 주소는 공유기의 공인 주소다("my IP address"가 보여 주는 값)
    assert p2[0] == "138.76.29.7"

    # 카드 C2: 같은 공유기에서 10.0.0.2:4000이 203.0.113.5:443으로 보낸다
    q2 = nat.outbound(("10.0.0.2", 4000, "203.0.113.5", 443))
    assert q2 == ("138.76.29.7", 5002, "203.0.113.5", 443)
    q4 = nat.inbound(("203.0.113.5", 443, "138.76.29.7", 5002))
    assert q4 == ("203.0.113.5", 443, "10.0.0.2", 4000)
    print("C2:", show(q2), "→ 답장", show(q4))

    # 두 호스트가 같은 포트 번호를 써도 다른 줄이 된다
    r = nat.outbound(("10.0.0.3", 3345, "128.119.40.186", 80))
    assert r[1] == 5003 and nat.inbound(("128.119.40.186", 80, "138.76.29.7", 5003))[2] == "10.0.0.3"
    # 같은 (사설 주소, 포트)는 같은 줄을 다시 쓴다
    assert nat.outbound(p1)[1] == 5001

    # 바깥에서 먼저 들어오면 표에 줄이 없어 버린다(C5)
    assert nat.inbound(("198.51.100.9", 5555, "138.76.29.7", 80)) is None
    # 포트 포워딩: 80번으로 오는 것을 안쪽 웹 서버 10.0.0.4:80으로
    nat.add_static(80, "10.0.0.4", 80)
    assert nat.inbound(("198.51.100.9", 5555, "138.76.29.7", 80)) == ("198.51.100.9", 5555, "10.0.0.4", 80)
    # 웹 서버의 답장은 같은 줄로 나간다(출발 포트 80 그대로)
    assert nat.outbound(("10.0.0.4", 80, "198.51.100.9", 5555)) == ("138.76.29.7", 80, "198.51.100.9", 5555)
    # 포트 번호는 16비트라 공인 주소 하나에 동시에 둘 수 있는 줄은 많아야 65,535개 남짓이다
    assert 2 ** 16 - 1 == 65535
    # 문서 예제 1: 새 공유기에서 두 호스트가 같은 포트 3345로 같은 서버에 접속한다
    n2 = NAT("138.76.29.7")
    a = n2.outbound(("10.0.0.1", 3345, "128.119.40.186", 80))
    b = n2.outbound(("10.0.0.3", 3345, "128.119.40.186", 80))
    assert (a[1], b[1]) == (5001, 5002)
    assert n2.inbound(("128.119.40.186", 80, "138.76.29.7", 5002))[2:] == ("10.0.0.3", 3345)
    assert n2.inbound(("128.119.40.186", 80, "138.76.29.7", 5001))[2:] == ("10.0.0.1", 3345)
    # 주소만으로는 가를 수 없다: 두 답장의 도착 주소는 같고 포트만 다르다
    assert a[0] == b[0] == "138.76.29.7"
    print("ALL CHECKS PASSED")
```
{% endraw %}
