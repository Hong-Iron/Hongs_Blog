---
layout: "note"
title: "93_arp_impl.py"
display_title: "93_arp_impl.py"
kind: "code"
kind_label: "코드 · 구현"
num: "93"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/arp/"
parent_title: "ARP"
description: "컴퓨터 통신 · ARP 구현 코드"
sitemap: false
permalink: "/studies/computer-communication/code/93_arp_impl/"
---
{% raw %}
[ARP](/Hongs_Blog/studies/computer-communication/arp/) 문서의 구현 코드다. `if __name__ == "__main__":` 아래가 자체 테스트다.

```python
# ARP(주소 결정 프로토콜) 문서의 주장을 확인하는 작은 시뮬레이터.
# 랜 두 개(111.111.111.0/24, 222.222.222.0/24)를 라우터 R 하나가 잇는다. 주소는 문서 예시와 같다.
# 노드마다 ARP 표(IP -> (MAC, 만료 시각))를 갖고, 표에 없으면 요청을 브로드캐스트하고 응답을 기다린다.
# 요청을 받은 노드: 대상 IP가 자기면 요청자 정보를 표에 넣고 유니캐스트로 응답한다.
#                   자기가 아니면 요청자 항목이 이미 있을 때만 새로 고치고, 없으면 그냥 버린다(Peterson & Davie 3.2.6).
# 시간 단위는 초. 항목은 마지막으로 새로 고친 뒤 TIMEOUT초가 지나면 사라진다(소프트 상태).
# 실행: python3 -I 93_arp_impl.py
import ipaddress

BCAST = "FF-FF-FF-FF-FF-FF"
TIMEOUT = 15 * 60          # Peterson & Davie: 보통 15분 정도


class Node:
    def __init__(self, name, ifaces):
        # ifaces: [(IP, MAC, 랜 이름)] 라우터는 둘, 호스트는 하나
        self.name = name
        self.ifaces = ifaces
        self.table = {}         # IP -> [MAC, 만료 시각]

    def lookup(self, ip, now):
        e = self.table.get(ip)
        if e and e[1] > now:
            return e[0]
        if e:                   # 시간이 지난 항목은 지운다
            del self.table[ip]
        return None

    def put(self, ip, mac, now):
        self.table[ip] = [mac, now + TIMEOUT]


class Net:
    def __init__(self):
        self.nodes = []
        self.log = []           # (랜, 종류, 출발 MAC, 도착 MAC, 설명)
        self.now = 0.0

    def add(self, node):
        self.nodes.append(node)
        return node

    def on_lan(self, lan):
        return [(n, ip, mac) for n in self.nodes for (ip, mac, l) in n.ifaces if l == lan]

    def arp_resolve(self, node, iface, target_ip):
        """node가 iface(랜)에서 target_ip의 MAC을 찾는다. 응답이 없으면 None."""
        my_ip, my_mac, lan = iface
        mac = node.lookup(target_ip, self.now)
        if mac:
            return mac
        self.log.append((lan, "ARP 요청", my_mac, BCAST, f"{target_ip}의 MAC은? (보낸 이 {my_ip})"))
        reply = None
        for n, ip, mac_ in self.on_lan(lan):
            if n is node and ip == my_ip:
                continue
            if ip == target_ip:                      # 대상: 요청자를 배우고 유니캐스트 응답
                n.put(my_ip, my_mac, self.now)
                self.log.append((lan, "ARP 응답", mac_, my_mac, f"{ip} = {mac_}"))
                reply = mac_
            elif my_ip in n.table:                   # 대상이 아닌데 이미 아는 사이면 새로 고치기만
                n.put(my_ip, my_mac, self.now)
        if reply:
            node.put(target_ip, reply, self.now)
        return reply


def same_net(a, b):
    return ipaddress.ip_address(a) in ipaddress.ip_network(b + "/24", strict=False)


def build():
    net = Net()
    A = net.add(Node("A", [("111.111.111.111", "74-29-9C-E8-FF-55", "LAN1")]))
    C = net.add(Node("C", [("111.111.111.112", "CC-49-DE-D0-AB-7D", "LAN1")]))
    R = net.add(Node("R", [("111.111.111.110", "E6-E9-00-17-BB-4B", "LAN1"),
                           ("222.222.222.220", "1A-23-F9-CD-06-9B", "LAN2")]))
    B = net.add(Node("B", [("222.222.222.222", "49-BD-D2-C7-56-2A", "LAN2")]))
    D = net.add(Node("D", [("222.222.222.221", "88-B2-2F-54-1A-0F", "LAN2")]))
    gw = {"A": "111.111.111.110", "C": "111.111.111.110", "B": "222.222.222.220", "D": "222.222.222.220"}
    return net, dict(A=A, B=B, C=C, D=D, R=R), gw


def send_ip(net, N, gw, src, dst_ip, naive=False):
    """src 노드가 dst_ip로 IP 데이터그램 하나를 보낸다. 지나간 프레임의 (랜, 도착 MAC)을 돌려준다.
    naive=True면 다른 네트워크여도 목적지 IP의 MAC을 직접 묻는(틀린) 방식."""
    node = N[src]
    hops = []
    while True:
        # 다음 홉 정하기: 같은 네트워크면 목적지, 아니면 라우터
        iface = None
        for f in node.ifaces:
            if same_net(dst_ip, f[0]):
                iface, nh = f, dst_ip
        if iface is None:
            iface, nh = node.ifaces[0], (dst_ip if naive else gw[node.name])
        mac = net.arp_resolve(node, iface, nh)
        if mac is None:
            hops.append((iface[2], None))
            return hops
        net.log.append((iface[2], "IP", iface[1], mac, f"IP 목적지 {dst_ip}"))
        hops.append((iface[2], mac))
        nxt = next(n for n in N.values() for f in n.ifaces if f[1] == mac)
        if any(f[0] == dst_ip for f in nxt.ifaces):
            return hops
        node = nxt


def arp_packet(oper, sha, spa, tha, tpa):
    """RFC 826 꼴 ARP 패킷(이더넷 + IPv4) 28바이트."""
    mac = lambda s: bytes(int(x, 16) for x in s.split("-"))
    ip = lambda s: ipaddress.ip_address(s).packed
    return (bytes([0, 1, 8, 0, 6, 4]) + oper.to_bytes(2, "big")
            + mac(sha) + ip(spa) + mac(tha) + ip(tpa))


if __name__ == "__main__":
    # 1. A -> B 첫 전송: 랜마다 ARP 요청 1, 응답 1, IP 프레임 1
    net, N, gw = build()
    hops = send_ip(net, N, gw, "A", "222.222.222.222")
    assert hops == [("LAN1", "E6-E9-00-17-BB-4B"), ("LAN2", "49-BD-D2-C7-56-2A")], hops
    kinds = [(l, k, d) for (l, k, s, d, _) in net.log]
    assert kinds == [("LAN1", "ARP 요청", BCAST), ("LAN1", "ARP 응답", "74-29-9C-E8-FF-55"),
                     ("LAN1", "IP", "E6-E9-00-17-BB-4B"),
                     ("LAN2", "ARP 요청", BCAST), ("LAN2", "ARP 응답", "1A-23-F9-CD-06-9B"),
                     ("LAN2", "IP", "49-BD-D2-C7-56-2A")], kinds
    # A는 B의 IP를 묻지 않고 라우터 포트 111.111.111.110을 물었다
    assert "111.111.111.110의 MAC은?" in net.log[0][4]
    # 2. 요청자 학습: R은 A를, B는 R의 오른쪽 포트를 배웠다. C, D는 아무것도 배우지 않았다
    assert N["R"].lookup("111.111.111.111", net.now) == "74-29-9C-E8-FF-55"
    assert N["B"].lookup("222.222.222.220", net.now) == "1A-23-F9-CD-06-9B"
    assert N["C"].table == {} and N["D"].table == {}
    # 3. 그래서 B -> A 답장은 ARP 없이 간다
    n0 = len(net.log)
    send_ip(net, N, gw, "B", "111.111.111.111")
    assert [k for (_, k, *_r) in net.log[n0:]] == ["IP", "IP"]
    # 4. 표에 있으면 두 번째 A -> B도 ARP 없음
    n0 = len(net.log)
    net.now = 60
    send_ip(net, N, gw, "A", "222.222.222.222")
    assert [k for (_, k, *_r) in net.log[n0:]] == ["IP", "IP"]
    # 5. 시간 만료: 마지막 새로 고침(0초)부터 15분이 지나면 다시 묻는다
    net.now = TIMEOUT + 1
    n0 = len(net.log)
    send_ip(net, N, gw, "A", "222.222.222.222")
    assert [k for (_, k, *_r) in net.log[n0:]].count("ARP 요청") == 2
    # 6. 틀린 방식: 다른 네트워크의 B MAC을 A가 직접 물으면 LAN1에 B가 없어 응답이 없다
    net2, N2, gw2 = build()
    assert send_ip(net2, N2, gw2, "A", "222.222.222.222", naive=True) == [("LAN1", None)]
    # 7. 이미 아는 사이면 대상이 아니어도 새로 고친다: C가 A를 알고 있었던 경우
    net3, N3, gw3 = build()
    N3["C"].put("111.111.111.111", "74-29-9C-E8-FF-55", -100)
    exp_before = N3["C"].table["111.111.111.111"][1]
    send_ip(net3, N3, gw3, "A", "222.222.222.222")
    assert N3["C"].table["111.111.111.111"][1] > exp_before
    # 8. 오래된 항목: B가 랜카드를 바꿔 MAC이 바뀌면, R의 표가 만료될 때까지 프레임은 옛 MAC으로 간다
    net4, N4, gw4 = build()
    send_ip(net4, N4, gw4, "A", "222.222.222.222")
    N4["B"].ifaces[0] = ("222.222.222.222", "02-00-00-00-00-99", "LAN2")
    net4.now = 600
    assert N4["R"].lookup("222.222.222.222", net4.now) == "49-BD-D2-C7-56-2A"   # 아직 옛 값(잘못된 상태)
    net4.now = TIMEOUT + 1
    assert N4["R"].lookup("222.222.222.222", net4.now) is None                  # 만료되면 다시 묻게 된다
    # 9. ARP 패킷 크기: 28바이트, 이더넷 최소 데이터 46바이트로 채우면 프레임은 14 + 46 + 4 = 64바이트
    pkt = arp_packet(1, "74-29-9C-E8-FF-55", "111.111.111.111", "00-00-00-00-00-00", "111.111.111.110")
    assert len(pkt) == 28
    assert pkt[6:8] == b"\x00\x01"                     # 요청 = 1, 응답 = 2
    assert 14 + max(len(pkt), 46) + 4 == 64
    # 10. 카드 C3: D(222.222.222.221)가 A(111.111.111.111)에게 처음 보낼 때 묻는 주소
    net5, N5, gw5 = build()
    send_ip(net5, N5, gw5, "D", "111.111.111.111")
    asked = [d for (_, k, _s, _d, d) in net5.log if k == "ARP 요청"]
    assert asked == ["222.222.222.220의 MAC은? (보낸 이 222.222.222.221)",
                     "111.111.111.111의 MAC은? (보낸 이 111.111.111.110)"], asked
    print("ALL CHECKS PASSED")
```
{% endraw %}
