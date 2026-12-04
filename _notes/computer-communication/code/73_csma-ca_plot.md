---
layout: "note"
title: "73_csma-ca_plot.py"
display_title: "73_csma-ca_plot.py"
kind: "code"
kind_label: "코드 · 그림 생성"
num: "73"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/csma-ca/"
parent_title: "CSMA/CA와 RTS/CTS"
description: "컴퓨터 통신 · CSMA/CA와 RTS/CTS 그림 생성 코드"
sitemap: false
permalink: "/studies/computer-communication/code/73_csma-ca_plot/"
---
{% raw %}
[CSMA/CA와 RTS/CTS](/Hongs_Blog/studies/computer-communication/csma-ca/) 문서의 그림 생성 코드다. `if __name__ == "__main__":` 아래가 자체 테스트다.

```python
# CSMA-CA와 RTS-CTS 문서의 그림을 만든다: 73_csma-ca_fig1.svg, fig2.svg
# fig1: A와 B가 AP에게 거의 동시에 RTS를 보내 부딪히고, 백오프 뒤 A가 다시 시도해 성공하는 시간표.
#       시각은 아래 timeline()이 규칙대로 계산한다. 길이 단위는 임의(칸)이고, 실제 비율과 다르다.
# fig2: 충돌 확률 p일 때 RTS/CTS를 쓰면 프레임 하나당 아끼는 시간(바이트 단위)을 데이터 길이별로 그린다.
#       단순 모형: 모든 프레임이 같은 속도로 실리고, 시도마다 확률 p로 충돌하며, RTS/CTS를 쓰면 RTS만 부딪힌다.
#       RTS 20바이트, CTS 14바이트, ACK 14바이트(802.11 제어 프레임 길이). 프레임 사이 간격과 백오프 시간은 뺀다.
# 실행: ~/.venvs/vault-plots/bin/python 73_csma-ca_plot.py  (matplotlib, numpy 필요)
import os

import matplotlib
matplotlib.use("svg")
import matplotlib.pyplot as plt
import numpy as np
from matplotlib import font_manager
from matplotlib.patches import Polygon

HERE = os.path.dirname(os.path.abspath(__file__))
PREFIX = "73_csma-ca"
INK = "#888888"                                         # 밝은 테마와 어두운 테마 모두에서 보이는 회색
C = ["#3b82c4", "#d9622b", "#3a9a5b", "#9b59b6", "#c49a1b"]
BLUE, ORANGE, GREEN, PURPLE, GOLD = C
_fonts = {f.name for f in font_manager.fontManager.ttflist}
FONT = next((n for n in ["Apple SD Gothic Neo", "NanumGothic", "Noto Sans CJK KR"] if n in _fonts), "DejaVu Sans")
plt.rcParams.update({
    "font.family": FONT, "mathtext.fontset": "dejavusans",
    "font.size": 10, "axes.unicode_minus": False, "svg.fonttype": "path", "svg.hashsalt": PREFIX,
    "axes.edgecolor": INK, "axes.labelcolor": INK, "xtick.color": INK, "ytick.color": INK,
    "text.color": INK, "legend.frameon": False,
    "axes.facecolor": "none", "figure.facecolor": "none", "savefig.transparent": True,
    "axes.spines.top": False, "axes.spines.right": False,
})


def save(fig, k):
    fig.savefig(os.path.join(HERE, f"{PREFIX}_fig{k}.svg"), bbox_inches="tight", metadata={"Date": None})
    if os.environ.get("PREVIEW_DIR"):                   # 눈으로 확인할 PNG (볼트 밖 폴더에만)
        fig.savefig(os.path.join(os.environ["PREVIEW_DIR"], f"{PREFIX}_fig{k}.png"), bbox_inches="tight", dpi=110,
                    facecolor="white")
    plt.close(fig)


# ---------------------------------------------------------------------
# fig1: 시간표를 규칙으로 계산한다
# ---------------------------------------------------------------------
T_RTS, T_CTS, T_DATA, T_ACK = 1.0, 1.0, 6.0, 1.0       # 싣는 시간(칸)
GAP = 0.4                                              # 받은 뒤 답할 때까지의 짧은 간격
CTS_WAIT = 1.6                                         # RTS를 다 보낸 뒤 CTS를 기다리는 시간
BACKOFF = {"A": 1.0, "B": 4.0}                         # 충돌 뒤 각자 고른 백오프(임의의 예)


def timeline(backoff=None):
    """사건 목록 (보낸 쪽, 받는 쪽, 이름, 시작, 길이)와 B의 기다림 구간을 돌려준다"""
    BACKOFF_ = backoff or BACKOFF
    ev = []
    # 1) A와 B가 같은 순간 RTS를 보낸다. AP에서 겹쳐 AP는 아무 것도 읽지 못한다.
    ev.append(("A", "AP", "RTS(A)", 0.0, T_RTS))
    ev.append(("B", "AP", "RTS(B)", 0.0, T_RTS))
    collided = True
    # 2) 둘 다 CTS를 기다리다 시간이 지나면 충돌로 보고, 각자 고른 백오프만큼 더 기다린다.
    t_giveup = T_RTS + CTS_WAIT
    retry = {n: t_giveup + BACKOFF_[n] for n in "AB"}
    first = min(retry, key=retry.get)                   # 짧은 수를 뽑은 쪽이 먼저 다시 보낸다
    other = "B" if first == "A" else "A"
    t = retry[first]
    ev.append((first, "AP", f"RTS({first})", t, T_RTS))
    t_cts = t + T_RTS + GAP
    ev.append(("AP", "*", f"CTS({first})", t_cts, T_CTS))
    # CTS에는 앞으로 채널을 쓸 시간이 적혀 있다(데이터 + ACK). 이 CTS를 들은 쪽은 그동안 조용히 한다.
    nav_end = t_cts + T_CTS + GAP + T_DATA + GAP + T_ACK
    other_heard_cts_before_retry = t_cts + T_CTS <= retry[other]
    t_data = t_cts + T_CTS + GAP
    ev.append((first, "AP", f"DATA({first})", t_data, T_DATA))
    t_ack = t_data + T_DATA + GAP
    ev.append(("AP", "*", f"ACK({first})", t_ack, T_ACK))
    defer = (t_cts + T_CTS, nav_end)
    return dict(ev=ev, collided=collided, giveup=t_giveup, retry=retry, first=first, other=other,
                defer=defer, other_deferred=other_heard_cts_before_retry, end=t_ack + T_ACK)


X = {"A": 0.0, "AP": 1.0, "B": 2.0}
COLOR = {"RTS": GREEN, "CTS": ORANGE, "DATA": BLUE, "ACK": PURPLE}


def band(ax, x0, x1, t0, dur, color, label, slope=0.25, alpha=0.55):
    # 보낸 쪽 x0에서 받는 쪽 x1로 가는 띠. 위가 시작, 아래가 끝. 조금 기울여 그린다.
    dy = slope * abs(x1 - x0)
    poly = Polygon([(x0, t0), (x1, t0 + dy), (x1, t0 + dy + dur), (x0, t0 + dur)], closed=True,
                   facecolor=color, alpha=alpha, edgecolor="none")
    ax.add_patch(poly)
    ax.text((x0 + x1) / 2, t0 + dy / 2 + dur / 2, label, ha="center", va="center", fontsize=9.5)


def fig1(tl):
    fig, ax = plt.subplots(figsize=(6.6, 6.8))
    for name, x in X.items():
        ax.plot([x, x], [-0.6, tl["end"] + 0.8], color=INK, lw=1.0)
        ax.text(x, -0.9, name, ha="center", va="bottom", fontsize=11)
    for (src, dst, label, t0, dur) in tl["ev"]:
        kind = label.split("(")[0]
        if dst == "*":                                  # AP가 보내면 양쪽 모두에게 퍼진다
            band(ax, X["AP"], X["A"], t0, dur, COLOR[kind], label if kind == "CTS" else label)
            band(ax, X["AP"], X["B"], t0, dur, COLOR[kind], label)
        else:
            band(ax, X[src], X[dst], t0, dur, COLOR[kind], label)
    ax.plot([X["AP"]], [T_RTS * 0.6], marker="*", ms=18, color=ORANGE)
    ax.text(X["AP"], T_RTS + 0.75, "AP에서 충돌", ha="center", va="center", fontsize=9.5, color=ORANGE)
    # CTS를 기다리다 포기하는 시각과 백오프
    for n in "AB":
        xs = X[n] + (-0.12 if n == "A" else 0.12)
        ha = "right" if n == "A" else "left"
        stop = min(tl["retry"][n], tl["defer"][0]) if n == tl["other"] else tl["retry"][n]
        ax.annotate("", (xs, stop), (xs, tl["giveup"]),
                    arrowprops=dict(arrowstyle="<->", color=INK, lw=1.0))
        ax.text(xs + (-0.05 if n == "A" else 0.05), (tl["giveup"] + stop) / 2, "백오프",
                ha=ha, va="center", fontsize=9.5)
        ax.plot([X[n] - 0.06, X[n] + 0.06], [tl["giveup"]] * 2, color=INK, lw=1.0)
    ax.text(X["A"] - 0.14, tl["giveup"] - 0.05, "CTS 안 옴", ha="right", va="bottom", fontsize=9.5)
    # B가 CTS를 듣고 기다리는 구간
    d0, d1 = tl["defer"]
    ax.plot([X["B"] + 0.12] * 2, [d0, d1], color=GOLD, lw=4, solid_capstyle="butt")
    ax.text(X["B"] + 0.2, (d0 + d1) / 2, "B는 CTS에 적힌\n시간 동안 조용히", ha="left", va="center",
            fontsize=9.5, color=GOLD)
    ax.annotate("", (-0.55, tl["end"] + 0.6), (-0.55, -0.4), arrowprops=dict(arrowstyle="-|>", color=INK, lw=1.0))
    ax.text(-0.6, tl["end"] + 0.6, "시간", ha="right", va="top", fontsize=9.5)
    ax.set_xlim(-0.75, 2.95)
    ax.set_ylim(tl["end"] + 1.0, -1.3)
    ax.axis("off")
    save(fig, 1)


# ---------------------------------------------------------------------
# fig2: 프레임 하나당 기대 시간 (바이트 단위)
# ---------------------------------------------------------------------
RTS_B, CTS_B, ACK_B = 20, 14, 14
MAX_BODY = 2312


def cost_plain(L, p):
    # 데이터가 부딪히면 데이터 전체를 다시 보낸다. 시도 횟수의 기댓값은 1/(1-p).
    return L / (1 - p) + ACK_B


def cost_rts(L, p):
    # RTS만 부딪힌다. RTS 시도 1/(1-p)번, 그 뒤 CTS, 데이터, ACK는 한 번씩.
    return RTS_B / (1 - p) + CTS_B + L + ACK_B


def break_even(p):
    # cost_plain = cost_rts를 L에 대해 풀면 L* = (RTS + CTS(1-p)) / p
    return (RTS_B + CTS_B * (1 - p)) / p


def fig2():
    Ls = np.linspace(0, MAX_BODY, 600)
    fig, ax = plt.subplots(figsize=(7.4, 3.8))
    for p, color in [(0.01, GREEN), (0.05, BLUE), (0.2, ORANGE)]:
        save_ = [cost_plain(L, p) - cost_rts(L, p) for L in Ls]
        ax.plot(Ls, save_, color=color, lw=1.8)
        Lstar = break_even(p)
        lbl = f"충돌 확률 {p:g}"
        ax.text(Ls[-1] + 30, save_[-1], lbl, color=color, fontsize=9.5, va="center")
        if Lstar <= MAX_BODY:
            ax.plot([Lstar], [0], "o", color=color, ms=5)
            ax.annotate(f"{Lstar:.0f}바이트", (Lstar, 0), (Lstar + 80, 45 if p > 0.1 else -45), fontsize=9.5,
                        color=color,
                        arrowprops=dict(arrowstyle="-", color=color, lw=0.8))
    ax.axhline(0, color=INK, lw=1.0)
    ax.text(60, 230, "0보다 위: RTS/CTS가 이득", fontsize=9.5)
    ax.text(1350, -55, "0보다 아래: 손해", fontsize=9.5)
    ax.set_xlim(0, MAX_BODY + 500)
    ax.set_ylim(-75, 600)
    ax.set_xlabel("데이터 길이 (바이트)")
    ax.set_ylabel("프레임 하나당 아끼는 시간\n(바이트를 싣는 시간 단위)")
    save(fig, 2)


if __name__ == "__main__":
    tl = timeline()
    assert tl["first"] == "A" and tl["other"] == "B", "백오프가 짧은 A가 먼저 다시 보낸다"
    assert tl["other_deferred"], "B는 다시 보내려던 시각 전에 CTS(A)를 듣고 기다려야 한다"
    names = [e[2] for e in tl["ev"]]
    assert names == ["RTS(A)", "RTS(B)", "RTS(A)", "CTS(A)", "DATA(A)", "ACK(A)"], names
    # 데이터는 다른 노드의 전송과 겹치지 않는다(B는 CTS를 들은 뒤 ACK가 끝날 때까지 보내지 않는다)
    d0, d1 = tl["defer"]
    data = [e for e in tl["ev"] if e[2].startswith("DATA")][0]
    assert d0 <= data[3] and data[3] + data[4] <= d1
    # 확인 문제 C3: 백오프를 바꿔 B가 짧은 수(1칸), A가 긴 수(4칸)를 뽑으면 B가 먼저 성공하고 A가 기다린다
    tl3 = timeline({"A": 4.0, "B": 1.0})
    assert tl3["first"] == "B" and tl3["other_deferred"]
    assert [e[2] for e in tl3["ev"]] == ["RTS(A)", "RTS(B)", "RTS(B)", "CTS(B)", "DATA(B)", "ACK(B)"]
    # fig2의 문턱값: 수식과 수치 풀이가 같아야 한다
    for p in (0.01, 0.05, 0.2):
        Ls = np.linspace(1, 5000, 200001)
        diff = np.array([cost_plain(L, p) - cost_rts(L, p) for L in Ls])
        L_num = Ls[np.argmin(np.abs(diff))]
        assert abs(L_num - break_even(p)) < 0.1, (p, L_num, break_even(p))
    assert round(break_even(0.2)) == 156 and round(break_even(0.05)) == 666 and round(break_even(0.01)) == 3386
    assert break_even(0.01) > MAX_BODY, "충돌 확률 1%면 가장 긴 프레임도 문턱값보다 짧다"
    assert 1500 // 10 == 150, "RTS 10바이트와 데이터 1500바이트: 충돌 한 번의 낭비가 150배 차이"
    fig1(tl)
    fig2()
    print("timeline:", [(e[2], e[3]) for e in tl["ev"]], "defer:", tl["defer"])
    print("break-even:", {p: round(break_even(p), 1) for p in (0.01, 0.05, 0.2)})
    print("ALL CHECKS PASSED")
```
{% endraw %}
