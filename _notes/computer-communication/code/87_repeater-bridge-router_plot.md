---
layout: "note"
title: "87_repeater-bridge-router_plot.py"
display_title: "87_repeater-bridge-router_plot.py"
kind: "code"
kind_label: "코드 · 그림 생성"
num: "87"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/repeater-bridge-router/"
parent_title: "리피터·브리지·라우터 비교"
description: "컴퓨터 통신 · 리피터·브리지·라우터 비교 그림 생성 코드"
sitemap: false
permalink: "/studies/computer-communication/code/87_repeater-bridge-router_plot/"
---
{% raw %}
[리피터·브리지·라우터 비교](/Hongs_Blog/studies/computer-communication/repeater-bridge-router/) 문서의 그림 생성 코드다. `if __name__ == "__main__":` 아래가 자체 테스트다.

```python
# 리피터·브리지·라우터 비교 문서의 그림을 만든다: 87_repeater-bridge-router_fig1.svg
# 두 네트워크를 잇는 장치가 어느 층까지 올라갔다 내려오는지와, 양쪽에서 달라도 되는 층을 세 줄로 그린다.
# 규칙: 장치가 k층까지 올라가면 그 아래 층(1 ~ k-1)은 양쪽이 달라도 되고, k층과 그 위는 양쪽이 같아야 한다.
#       라우터는 기존 네트워크 계층(3층) 위에 IP를 하나 더 얹으므로 1~3층이 모두 달라도 된다.
# 실행: ~/.venvs/vault-plots/bin/python -I 87_repeater-bridge-router_plot.py  (matplotlib, numpy 필요)
import os

import matplotlib
matplotlib.use("svg")
import matplotlib.pyplot as plt
from matplotlib import font_manager
from matplotlib.patches import Rectangle

HERE = os.path.dirname(os.path.abspath(__file__))
PREFIX = "87_repeater-bridge-router"
INK = "#888888"
C = ["#3b82c4", "#d9622b", "#3a9a5b", "#9b59b6", "#c49a1b"]
BLUE, ORANGE, GREEN, PURPLE, GOLD = C
_fonts = {f.name for f in font_manager.fontManager.ttflist}
FONT = next((n for n in ["Apple SD Gothic Neo", "NanumGothic", "Noto Sans CJK KR"] if n in _fonts), "DejaVu Sans")
plt.rcParams.update({
    "font.family": FONT, "mathtext.fontset": "dejavusans",
    "font.size": 10, "axes.unicode_minus": False, "svg.fonttype": "path", "svg.hashsalt": PREFIX,
    "text.color": INK, "axes.facecolor": "none", "figure.facecolor": "none", "savefig.transparent": True,
})


def save(fig, k):
    fig.savefig(os.path.join(HERE, f"{PREFIX}_fig{k}.svg"), bbox_inches="tight", metadata={"Date": None})
    if os.environ.get("PREVIEW_DIR"):
        fig.savefig(os.path.join(os.environ["PREVIEW_DIR"], f"{PREFIX}_fig{k}.png"), bbox_inches="tight", dpi=110,
                    facecolor="white")
    plt.close(fig)


# 장치 이름 -> (장치가 올라가는 가장 높은 층 번호, 그 층의 이름, 장치 안에서 양쪽을 따로 처리하는 층 이름들(아래부터))
DEVICES = {
    "리피터": dict(top=1, joint="R", sides=[]),
    "브리지": dict(top=2, joint="링크(MAC)", sides=["물리"]),
    "라우터": dict(top=3.1, joint="IP", sides=["물리", "링크", "망"]),
}
END_LAYERS = {"리피터": ["물리", "링크", "망", "전송"], "브리지": ["물리", "링크", "망", "전송"],
              "라우터": ["물리", "링크", "망", "IP", "전송"]}


def may_differ(dev):
    """양쪽 네트워크에서 달라도 되는 층(1부터 센 번호)"""
    return [i + 1 for i in range(len(DEVICES[dev]["sides"]))]


def draw_row(ax, y0, dev):
    d = DEVICES[dev]
    diff = may_differ(dev)
    h, w = 0.9, 2.4
    layers = END_LAYERS[dev]
    # 양 끝 스테이션
    for x0, side in ((0.5, 0), (16.1, 1)):
        for i, name in enumerate(layers):
            lvl = i + 1
            col = (BLUE if side == 0 else ORANGE) if lvl in diff else INK
            ax.add_patch(Rectangle((x0, y0 + i * h), w, h, fill=False, edgecolor=col, lw=1.1))
            ax.text(x0 + w / 2, y0 + i * h + h / 2, name, ha="center", va="center", fontsize=9.5, color=col)
    ax.text(1.7, y0 + len(layers) * h + 0.3, "스테이션 A", ha="center", fontsize=9.5)
    ax.text(17.3, y0 + len(layers) * h + 0.3, "스테이션 B", ha="center", fontsize=9.5)
    # 네트워크 구간
    ax.text(5.6, y0 - 0.6, "네트워크 1", ha="center", fontsize=9.5, color=BLUE)
    ax.text(13.4, y0 - 0.6, "네트워크 2", ha="center", fontsize=9.5, color=ORANGE)
    ax.plot([2.9, 7.6], [y0 + h / 2] * 2, color=BLUE, lw=1.4)
    ax.plot([11.4, 16.1], [y0 + h / 2] * 2, color=ORANGE, lw=1.4)
    # 장치
    xm, half = 9.5, 1.9
    n_side = len(d["sides"])
    for i, name in enumerate(d["sides"]):
        ax.add_patch(Rectangle((xm - half, y0 + i * h), half, h, fill=False, edgecolor=BLUE, lw=1.1))
        ax.text(xm - half / 2, y0 + i * h + h / 2, name, ha="center", va="center", fontsize=9.5, color=BLUE)
        ax.add_patch(Rectangle((xm, y0 + i * h), half, h, fill=False, edgecolor=ORANGE, lw=1.1))
        ax.text(xm + half / 2, y0 + i * h + h / 2, name, ha="center", va="center", fontsize=9.5, color=ORANGE)
    jy = y0 + n_side * h
    ax.add_patch(Rectangle((xm - half, jy), 2 * half, h, fill=False, edgecolor=PURPLE, lw=1.6))
    ax.text(xm, jy + h / 2, d["joint"], ha="center", va="center", fontsize=10, color=PURPLE)
    ax.text(xm, jy + h + 0.3, dev, ha="center", fontsize=10.5, color=PURPLE)
    # 오른쪽 설명
    if dev == "리피터":
        note = "신호를 다시 만들어 넘긴다\n양쪽 모두 같아야 한다"
    elif dev == "브리지":
        note = "프레임을 받아 주소를 본다\n물리층만 달라도 된다"
    else:
        note = "기존 망 계층 위의 IP에서 잇는다\n물리·링크·망이 모두 달라도 된다"
    ax.text(19.6, y0 + 1.2, note, fontsize=9.5, va="center", color=PURPLE)


def main():
    fig, ax = plt.subplots(figsize=(7.8, 6.4))
    ax.set_xlim(0, 27)
    ax.set_ylim(-1.2, 20.6)
    ax.axis("off")
    for y0, dev in ((0, "리피터"), (6.4, "브리지"), (13.4, "라우터")):
        draw_row(ax, y0, dev)
    save(fig, 1)


if __name__ == "__main__":
    main()
    assert may_differ("리피터") == [] and may_differ("브리지") == [1] and may_differ("라우터") == [1, 2, 3]
    assert [DEVICES[k]["top"] for k in ("리피터", "브리지", "라우터")] == sorted(DEVICES[k]["top"] for k in DEVICES)
    print("달라도 되는 층: 리피터 없음, 브리지 1층, 라우터 1~3층")
    print("ALL CHECKS PASSED")
```
{% endraw %}
