---
layout: "note"
title: "88_ip-header_plot.py"
display_title: "88_ip-header_plot.py"
kind: "code"
kind_label: "코드 · 그림 생성"
num: "88"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/ip-header/"
parent_title: "IP 패킷 헤더"
description: "컴퓨터 통신 · IP 패킷 헤더 그림 생성 코드"
sitemap: false
permalink: "/studies/computer-communication/code/88_ip-header_plot/"
---
{% raw %}
[IP 패킷 헤더](/Hongs_Blog/studies/computer-communication/ip-header/) 문서의 그림 생성 코드다. `if __name__ == "__main__":` 아래가 자체 테스트다.

```python
# IP 패킷 헤더 문서의 그림을 만든다: 88_ip-header_fig1.svg (IPv4 헤더 배치, 32비트 한 줄씩)
# 실행: ~/.venvs/vault-plots/bin/python -I 88_ip-header_plot.py  (matplotlib, numpy 필요)
import os

import matplotlib
matplotlib.use("svg")
import matplotlib.pyplot as plt
from matplotlib import font_manager
from matplotlib.patches import Rectangle

HERE = os.path.dirname(os.path.abspath(__file__))
PREFIX = "88_ip-header"
INK = "#888888"
BLUE, ORANGE, GREEN, PURPLE, GOLD = ["#3b82c4", "#d9622b", "#3a9a5b", "#9b59b6", "#c49a1b"]
_fonts = {f.name for f in font_manager.fontManager.ttflist}
FONT = next((n for n in ["Apple SD Gothic Neo", "NanumGothic", "Noto Sans CJK KR"] if n in _fonts), "DejaVu Sans")
plt.rcParams.update({
    "font.family": FONT, "font.size": 10, "axes.unicode_minus": False, "svg.fonttype": "path",
    "svg.hashsalt": PREFIX, "text.color": INK, "axes.facecolor": "none", "figure.facecolor": "none",
    "savefig.transparent": True,
})

# (줄, 시작 비트, 비트 수, 이름, 색)
ROWS = [
    (0, 0, 4, "Version\n4", BLUE), (0, 4, 4, "IHL\n4", BLUE), (0, 8, 8, "TOS\n8", BLUE),
    (0, 16, 16, "Total Length  16", BLUE),
    (1, 0, 16, "Identification  16", ORANGE), (1, 16, 3, "Flags\n3", ORANGE), (1, 19, 13, "Fragment Offset  13", ORANGE),
    (2, 0, 8, "TTL  8", GREEN), (2, 8, 8, "Protocol  8", GREEN), (2, 16, 16, "Header Checksum  16", GREEN),
    (3, 0, 32, "Source IP Address  32", PURPLE),
    (4, 0, 32, "Destination IP Address  32", PURPLE),
    (5, 0, 24, "Options (있을 때만, 길이 가변)", GOLD), (5, 24, 8, "Padding", GOLD),
]


def save(fig, k):
    fig.savefig(os.path.join(HERE, f"{PREFIX}_fig{k}.svg"), bbox_inches="tight", metadata={"Date": None})
    if os.environ.get("PREVIEW_DIR"):
        fig.savefig(os.path.join(os.environ["PREVIEW_DIR"], f"{PREFIX}_fig{k}.png"), bbox_inches="tight", dpi=110,
                    facecolor="white")
    plt.close(fig)


def fig1():
    W = 0.22                                   # 비트 하나의 폭(인치 단위 좌표)
    fig, ax = plt.subplots(figsize=(7.6, 3.9))
    ax.set_xlim(-1.2, 32 * W + 2.4)
    ax.set_ylim(-6.6, 1.0)
    ax.axis("off")
    for r, s, n, name, col in ROWS:
        y = -r - 1
        dashed = r == 5
        ax.add_patch(Rectangle((s * W, y), n * W, 0.9, fc=col, alpha=0.18, ec=col, lw=1.2,
                               ls="--" if dashed else "-"))
        ax.text(s * W + n * W / 2, y + 0.45, name, ha="center", va="center", fontsize=9.5 if n < 8 else 10,
                color=INK, linespacing=1.0)
    for b in (0, 4, 8, 16, 19, 24, 31):
        ax.text(b * W + (W if b == 31 else 0), 0.12, str(b), ha="center", va="bottom", fontsize=9.5)
    ax.text(16 * W, 0.62, "비트 번호 (한 줄 = 32비트 = 4바이트)", ha="center", fontsize=10)
    for r in range(6):
        ax.text(-0.25, -r - 0.55, f"{r * 4}", ha="right", va="center", fontsize=9.5)
    ax.text(-0.95, -3.0, "바이트\n위치", ha="center", va="center", fontsize=9.5)
    # 오른쪽 묶음 설명
    ax.text(32 * W + 0.15, -0.55, "형식과 길이", color=BLUE, va="center", fontsize=10)
    ax.text(32 * W + 0.15, -1.55, "조각내기", color=ORANGE, va="center", fontsize=10)
    ax.text(32 * W + 0.15, -2.55, "전달 관리", color=GREEN, va="center", fontsize=10)
    ax.text(32 * W + 0.15, -4.05, "주소", color=PURPLE, va="center", fontsize=10)
    ax.text(32 * W + 0.15, -5.55, "선택 항목", color=GOLD, va="center", fontsize=10)
    ax.plot([-0.1, -0.1], [-5.0, 0.0], color=INK, lw=1)
    ax.text(16 * W, -6.4, "옵션이 없으면 위 다섯 줄 = 20바이트로 끝난다", ha="center", fontsize=10)
    save(fig, 1)


if __name__ == "__main__":
    # 그림의 값 확인: 각 줄의 비트 합이 32, 고정 부분 다섯 줄이 160비트
    for r in range(6):
        assert sum(n for rr, s, n, *_ in ROWS if rr == r) == 32, r
        cells = sorted((s, n) for rr, s, n, *_ in ROWS if rr == r)
        pos = 0
        for s, n in cells:
            assert s == pos
            pos += n
    assert sum(n for rr, s, n, *_ in ROWS if rr < 5) == 160 == 20 * 8
    fig1()
    print("ALL CHECKS PASSED")
```
{% endraw %}
