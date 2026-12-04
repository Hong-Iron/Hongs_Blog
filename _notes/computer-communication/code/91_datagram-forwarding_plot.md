---
layout: "note"
title: "91_datagram-forwarding_plot.py"
display_title: "91_datagram-forwarding_plot.py"
kind: "code"
kind_label: "코드 · 그림 생성"
num: "91"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/datagram-forwarding/"
parent_title: "데이터그램 포워딩"
description: "컴퓨터 통신 · 데이터그램 포워딩 그림 생성 코드"
sitemap: false
permalink: "/studies/computer-communication/code/91_datagram-forwarding_plot/"
---
{% raw %}
[데이터그램 포워딩](/Hongs_Blog/studies/computer-communication/datagram-forwarding/) 문서의 그림 생성 코드다. `if __name__ == "__main__":` 아래가 자체 테스트다.

```python
# 데이터그램 포워딩 문서의 그림을 만든다: 91_datagram-forwarding_fig1.svg
# 네트워크 네 개(이더넷 1·2, FDDI 3, 점대점 4)와 라우터 R1·R2·R3, 호스트 H1~H8의 연결.
# 호스트 아래 괄호는 IP 주소를 (네트워크 번호, 호스트 번호)로 줄여 쓴 것이다.
# 실행: ~/.venvs/vault-plots/bin/python -I 91_datagram-forwarding_plot.py  (matplotlib, numpy 필요)
import os

import matplotlib
matplotlib.use("svg")
import matplotlib.pyplot as plt
from matplotlib import font_manager
from matplotlib.patches import Ellipse, FancyBboxPatch

HERE = os.path.dirname(os.path.abspath(__file__))
PREFIX = "91_datagram-forwarding"
INK = "#888888"
BLUE, ORANGE, GREEN, PURPLE, GOLD = ["#3b82c4", "#d9622b", "#3a9a5b", "#9b59b6", "#c49a1b"]
_fonts = {f.name for f in font_manager.fontManager.ttflist}
FONT = next((n for n in ["Apple SD Gothic Neo", "NanumGothic", "Noto Sans CJK KR"] if n in _fonts), "DejaVu Sans")
plt.rcParams.update({
    "font.family": FONT, "font.size": 10, "axes.unicode_minus": False, "svg.fonttype": "path",
    "svg.hashsalt": PREFIX, "text.color": INK, "axes.facecolor": "none", "figure.facecolor": "none",
    "savefig.transparent": True,
})

# 그림 속 연결. 91_datagram-forwarding_impl.py의 NETS와 같아야 한다(파일끼리 import하지 않으므로 다시 적는다).
NETS = {
    1: ("ETH", ["H7", "R3", "H8"]),
    2: ("ETH", ["H1", "H2", "H3", "R1"]),
    3: ("FDDI", ["H4", "H5", "H6", "R1", "R2"]),
    4: ("PPP", ["R2", "R3"]),
}
POS = {
    "H7": (5.6, 3.55), "R3": (6.9, 3.55), "H8": (8.2, 3.55),
    "H1": (0.6, 3.3), "H2": (1.7, 3.3), "H3": (2.8, 3.3), "R1": (3.2, 2.1),
    "R2": (6.3, 0.85), "H4": (0.75, 0.85), "H5": (2.6, -0.35), "H6": (4.6, -0.35),
}
BUS1_Y, BUS2_Y = 4.55, 2.7
RING = dict(xy=(3.55, 0.85), width=4.2, height=1.5)


def save(fig, k):
    fig.savefig(os.path.join(HERE, f"{PREFIX}_fig{k}.svg"), bbox_inches="tight", metadata={"Date": None})
    if os.environ.get("PREVIEW_DIR"):
        fig.savefig(os.path.join(os.environ["PREVIEW_DIR"], f"{PREFIX}_fig{k}.png"), bbox_inches="tight", dpi=110,
                    facecolor="white")
    plt.close(fig)


def node(ax, name):
    x, y = POS[name]
    router = name.startswith("R")
    c = ORANGE if router else BLUE
    ax.add_patch(FancyBboxPatch((x - 0.3, y - 0.2), 0.6, 0.4, boxstyle="round,pad=0.02",
                                fc=c, alpha=0.2, ec=c, lw=1.0, zorder=3))
    ax.text(x, y, name, ha="center", va="center", fontsize=10.5, zorder=4)


def fig1():
    fig, ax = plt.subplots(figsize=(7.6, 3.9))
    ax.set_xlim(-0.2, 9.0)
    ax.set_ylim(-0.95, 5.0)
    ax.axis("off")
    ax.set_aspect("equal")

    # 네트워크 1: 이더넷 버스(위쪽 오른편)
    ax.plot([5.0, 8.8], [BUS1_Y, BUS1_Y], color=GREEN, lw=2.2)
    ax.text(8.8, BUS1_Y + 0.15, "네트워크 1 (이더넷)", ha="right", va="bottom", fontsize=9.5, color=GREEN)
    for n in ("H7", "R3", "H8"):
        ax.plot([POS[n][0]] * 2, [POS[n][1] + 0.2, BUS1_Y], color=GREEN, lw=1.2)
    # 네트워크 2: 이더넷 버스(왼편)
    ax.plot([0.1, 3.6], [BUS2_Y, BUS2_Y], color=GREEN, lw=2.2)
    ax.text(0.1, BUS2_Y - 0.15, "네트워크 2 (이더넷)", ha="left", va="top", fontsize=9.5, color=GREEN)
    for n in ("H1", "H2", "H3"):
        ax.plot([POS[n][0]] * 2, [POS[n][1] - 0.2, BUS2_Y], color=GREEN, lw=1.2)
    ax.plot([POS["R1"][0]] * 2, [POS["R1"][1] + 0.2, BUS2_Y], color=GREEN, lw=1.2)
    # 네트워크 3: FDDI 고리
    ax.add_patch(Ellipse(**RING, fc="none", ec=PURPLE, lw=2.2))
    ax.text(RING["xy"][0], RING["xy"][1], "네트워크 3 (FDDI)", ha="center", va="center", fontsize=9.5, color=PURPLE)
    cx, cy = RING["xy"]
    for n, (ex, ey) in {"R1": (3.2, cy + 0.73), "R2": (cx + 2.1, cy), "H4": (cx - 2.1, cy),
                        "H5": (2.6, cy - 0.70), "H6": (4.6, cy - 0.72)}.items():
        x, y = POS[n]
        if n in ("R1",):
            ax.plot([x, ex], [y - 0.2, ey], color=PURPLE, lw=1.2)
        elif n in ("H4", "R2"):
            ax.plot([x + (0.3 if n == "H4" else -0.3), ex], [y, ey], color=PURPLE, lw=1.2)
        else:
            ax.plot([x, ex], [y + 0.2, ey], color=PURPLE, lw=1.2)
    # 네트워크 4: 점대점 링크 R3 - R2
    ax.plot([POS["R3"][0], POS["R2"][0]], [POS["R3"][1] - 0.2, POS["R2"][1] + 0.2], color=GOLD, lw=2.2)
    ax.text(6.75, 2.2, "네트워크 4\n(점대점)", ha="left", va="center", fontsize=9.5, color=GOLD)

    for n in POS:
        node(ax, n)
    # 호스트 주소 (네트워크, 호스트)
    for n, (x, y) in POS.items():
        if n.startswith("H"):
            net = [k for k, (_, m) in NETS.items() if n in m][0]
            dy = -0.36 if y > 2.0 and n not in ("H1", "H2", "H3") else (0.36 if n in ("H1", "H2", "H3") else -0.36)
            ax.text(x, y + dy, f"({net},{n[1:]})", ha="center", va="center", fontsize=9.5)
    save(fig, 1)


if __name__ == "__main__":
    # 그림의 연결선이 NETS와 맞는지: 라우터는 두 네트워크에, 호스트는 한 네트워크에 붙는다
    member = {}
    for k, (_, m) in NETS.items():
        for x in m:
            member.setdefault(x, []).append(k)
    assert member["R1"] == [2, 3] and member["R2"] == [3, 4] and member["R3"] == [1, 4]
    assert all(len(v) == 1 for n, v in member.items() if n.startswith("H"))
    assert set(POS) == set(member)
    assert NETS[4][1] == ["R2", "R3"]
    fig1()
    print("ALL CHECKS PASSED")
```
{% endraw %}
