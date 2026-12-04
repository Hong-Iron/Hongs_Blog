---
layout: "note"
title: "82_switch-performance_verify.py"
display_title: "82_switch-performance_verify.py"
kind: "code"
kind_label: "코드 · 검증"
num: "82"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/switch-performance/"
parent_title: "스위치 성능"
description: "컴퓨터 통신 · 스위치 성능 검증 코드"
sitemap: false
permalink: "/studies/computer-communication/code/82_switch-performance_verify/"
---
{% raw %}
[스위치 성능](/Hongs_Blog/studies/computer-communication/switch-performance/) 문서의 검증 코드다. `if __name__ == "__main__":` 아래가 자체 테스트다.

```python
# 스위치 성능 문서의 계산을 다시 한다: 버스가 정하는 총 대역폭, 초당 패킷 수가 정하는 처리량, 둘 중 작은 쪽.
# 실행: python3 82_switch-performance_verify.py  (표준 라이브러리만 씀)
#
# 모델: 범용 컴퓨터로 만든 스위치. 패킷 하나가 I/O 버스를 두 번(들어올 때 메모리로, 나갈 때 메모리에서) 지난다.
#      그래서 스위치를 지나는 총 트래픽 = 버스 대역폭 / 2 를 넘지 못한다.
#      CPU는 초당 정해진 수(pps)의 패킷만 처리한다. 그래서 처리량 = pps x 패킷 길이(비트) 를 넘지 못한다.


def bus_limit(bus_bps):
    return bus_bps / 2


def pps_limit(pps, size_bytes):
    return pps * size_bytes * 8


def throughput(bus_bps, pps, size_bytes):
    return min(bus_limit(bus_bps), pps_limit(pps, size_bytes))


def crossover_bytes(bus_bps, pps):
    """두 한계가 같아지는 패킷 크기. 이보다 짧으면 pps가, 길면 버스가 한계다."""
    return bus_limit(bus_bps) / (pps * 8)


if __name__ == "__main__":
    # 예: 800 Mbps 버스 -> 총 400 Mbps -> 100 Mbps 포트 4개
    assert bus_limit(800e6) == 400e6 and bus_limit(800e6) // 100e6 == 4
    # 100 Mbps 포트 16개를 모두 받으려면: 총 1.6 Gbps, 버스는 그 두 배 3.2 Gbps
    assert 16 * 100e6 == 1.6e9 and 2 * 16 * 100e6 == 3.2e9
    # 64바이트 패킷 = 512비트
    assert 64 * 8 == 512
    lo, hi = pps_limit(15_000, 64), pps_limit(100_000, 64)
    assert hi == 51.2e6
    assert lo == 7.68e6                      # 15,000 × 512 = 7.68 Mbps
    assert round(lo / 1e6, 2) == 7.68 and round(lo / 1e6, 2) != 7.69
    # 64바이트에서는 둘 다 pps가 한계(버스 400 Mbps보다 훨씬 작다)
    assert throughput(800e6, 100_000, 64) == 51.2e6
    # 1,500바이트: 100,000 pps면 1.2 Gbps -> 버스 400 Mbps가 한계
    assert pps_limit(100_000, 1500) == 1.2e9 and throughput(800e6, 100_000, 1500) == 400e6
    # 1,500바이트는 64바이트의 약 23배
    assert abs(1500 / 64 - 23.4375) < 1e-12
    # 갈림점: 100,000 pps면 500바이트, 15,000 pps면 약 3,333바이트(이더넷 최대 1,500보다 크다)
    assert crossover_bytes(800e6, 100_000) == 500
    assert abs(crossover_bytes(800e6, 15_000) - 3333.33) < 0.01
    assert throughput(800e6, 15_000, 1500) == 180e6
    # 카드 C2: 1 Gbps 포트 8개, 평균 패킷 250바이트 -> 필요한 버스 16 Gbps, 필요한 pps 4,000,000
    need = 8 * 1e9
    assert 2 * need == 16e9 and need / (250 * 8) == 4_000_000
    # 예제: 200,000 pps, 버스 2 Gbps, 패킷 절반 64바이트 절반 1,500바이트 -> 평균 782바이트
    avg = (64 + 1500) / 2
    assert avg == 782
    assert pps_limit(200_000, avg) == 1.2512e9 and bus_limit(2e9) == 1e9
    assert throughput(2e9, 200_000, avg) == 1e9
    # 같은 스위치가 64바이트만 받으면 102.4 Mbps
    assert pps_limit(200_000, 64) == 102.4e6
    assert pps_limit(200_000, 1500) == 2.4e9 and throughput(2e9, 200_000, 1500) == 1e9   # 카드 C3
    assert crossover_bytes(2e9, 200_000) == 625                                         # 카드 C3의 갈림점
    print("ALL CHECKS PASSED")
```
{% endraw %}
