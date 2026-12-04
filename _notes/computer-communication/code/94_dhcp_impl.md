---
layout: "note"
title: "94_dhcp_impl.py"
display_title: "94_dhcp_impl.py"
kind: "code"
kind_label: "코드 · 구현"
num: "94"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/dhcp/"
parent_title: "DHCP"
description: "컴퓨터 통신 · DHCP 구현 코드"
sitemap: false
permalink: "/studies/computer-communication/code/94_dhcp_impl/"
---
{% raw %}
[DHCP](/Hongs_Blog/studies/computer-communication/dhcp/) 문서의 구현 코드다. `if __name__ == "__main__":` 아래가 자체 테스트다.

```python
# DHCP 문서의 주장을 확인하는 작은 시뮬레이터.
# 서버 하나가 랜마다 주소 묶음(풀)을 갖고, 요청이 어느 랜에서 왔는지는 릴레이가 적어 넣은
# giaddr(릴레이 주소)로 가린다. 같은 랜에 서버가 있으면 giaddr는 0.0.0.0이다(RFC 2131).
# 네 단계: DISCOVER(방송) -> OFFER -> REQUEST(방송) -> ACK. 임대 시간의 50%에 갱신(T1), 87.5%에 재바인딩(T2).
# 시간 단위는 시. 실행: python3 -I 94_dhcp_impl.py
import ipaddress

BCAST_IP = "255.255.255.255"


class Server:
    def __init__(self, pools, lease_h, server_net):
        self.pools = {net: [str(a) for a in ipaddress.ip_network(net).hosts()][f:t] for net, (f, t) in pools.items()}
        self.lease_h = lease_h
        self.server_net = server_net          # 서버가 직접 붙어 있는 랜
        self.bind = {}                        # MAC -> [IP, 만료 시각]
        self.extra = {"111.111.111.0/24": dict(router="111.111.111.110", dns="8.8.8.8", mask="255.255.255.0"),
                      "222.222.222.0/24": dict(router="222.222.222.220", dns="8.8.8.8", mask="255.255.255.0")}

    def which_net(self, giaddr):
        if giaddr == "0.0.0.0":
            return self.server_net
        return next(n for n in self.pools if ipaddress.ip_address(giaddr) in ipaddress.ip_network(n))

    def offer(self, mac, giaddr, now):
        net = self.which_net(giaddr)
        # 시간이 지난 임대는 풀로 돌아간다
        for m, (ip, exp) in list(self.bind.items()):
            if exp <= now:
                del self.bind[m]
        if mac in self.bind:
            return self.bind[mac][0], net
        used = {ip for ip, _ in self.bind.values()}
        free = [a for a in self.pools[net] if a not in used]
        return (free[0], net) if free else (None, net)

    def ack(self, mac, ip, now):
        self.bind[mac] = [ip, now + self.lease_h]
        return self.lease_h


def dora(server, mac, lan, relay_addr, now, log):
    """클라이언트 하나가 주소를 받는 과정. relay_addr: 그 랜의 릴레이 주소(서버가 같은 랜이면 None)."""
    log.append(("DISCOVER", lan, "0.0.0.0", BCAST_IP))
    giaddr = relay_addr or "0.0.0.0"
    if relay_addr:
        log.append(("RELAY->SERVER", "망 사이", relay_addr, "server"))   # 릴레이는 서버에게 유니캐스트
    ip, net = server.offer(mac, giaddr, now)
    if ip is None:
        return None
    log.append(("OFFER", lan, "server", mac))
    log.append(("REQUEST", lan, "0.0.0.0", BCAST_IP))
    lease = server.ack(mac, ip, now)
    log.append(("ACK", lan, "server", mac))
    return dict(ip=ip, lease=lease, T1=now + 0.5 * lease, T2=now + 0.875 * lease, **server.extra[net])


if __name__ == "__main__":
    S = Server({"111.111.111.0/24": (99, 103), "222.222.222.0/24": (99, 103)}, lease_h=8,
               server_net="222.222.222.0/24")
    log = []
    # 1. LAN1 클라이언트(서버가 다른 랜): 릴레이가 111.111.111.110 을 giaddr로 적어 LAN1 풀에서 받는다
    a = dora(S, "74-29-9C-E8-FF-55", "LAN1", "111.111.111.110", 0, log)
    assert a["ip"] == "111.111.111.100" and a["router"] == "111.111.111.110" and a["mask"] == "255.255.255.0"
    assert log[0] == ("DISCOVER", "LAN1", "0.0.0.0", "255.255.255.255")
    assert [x[0] for x in log] == ["DISCOVER", "RELAY->SERVER", "OFFER", "REQUEST", "ACK"]
    # 2. 서버와 같은 랜의 클라이언트: 릴레이 없이 LAN2 풀
    log2 = []
    b = dora(S, "49-BD-D2-C7-56-2A", "LAN2", None, 0, log2)
    assert b["ip"] == "222.222.222.100" and "RELAY->SERVER" not in [x[0] for x in log2]
    # 3. 임대 8시간이면 갱신은 4시간, 재바인딩은 7시간 뒤
    assert (a["T1"], a["T2"]) == (4.0, 7.0)
    # 4. 풀 고갈: LAN1 풀은 4개(.100~.103). 다섯 번째 기계는 주소를 못 받는다
    for i in range(1, 4):
        assert dora(S, f"02-00-00-00-00-0{i}", "LAN1", "111.111.111.110", 1, []) is not None
    assert dora(S, "02-00-00-00-00-09", "LAN1", "111.111.111.110", 1, []) is None
    # 5. 임대가 끝나면(0시에 받은 A는 8시에 만료) 그 주소가 다른 기계에 간다
    c = dora(S, "02-00-00-00-00-09", "LAN1", "111.111.111.110", 8.5, [])
    assert c["ip"] == "111.111.111.100"
    # 6. 풀은 네트워크마다 따로다: LAN2 풀이 남아 있어도 LAN1 기계에게 LAN2 주소를 주지 않는다(카드 C3)
    assert all(ip.startswith("111.") for ip, _ in [S.bind[m] for m in S.bind if m.startswith("02-")])
    assert S.offer("02-00-00-00-00-0A", "111.111.111.110", 8.5)[0] is None      # LAN1 풀은 다시 다 찼다
    assert S.offer("02-00-00-00-00-0A", "0.0.0.0", 8.5)[0].startswith("222.")  # LAN2 풀은 남아 있다
    print("ALL CHECKS PASSED")
```
{% endraw %}
