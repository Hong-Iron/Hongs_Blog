---
layout: "note"
title: "66_csma-cd-practice_p6.py"
display_title: "66_csma-cd-practice_p6.py"
kind: "code"
kind_label: "코드 · 문제 6 풀이"
num: "66"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
parent_url: "/studies/computer-communication/csma-cd-practice/"
parent_title: "CSMA/CD 계산 연습"
description: "컴퓨터 통신 · CSMA/CD 계산 연습 문제 6 풀이 코드"
sitemap: false
permalink: "/studies/computer-communication/code/66_csma-cd-practice_p6/"
---
{% raw %}
[CSMA/CD 계산 연습](/Hongs_Blog/studies/computer-communication/csma-cd-practice/) 문서의 문제 6 풀이 코드다. `if __name__ == "__main__":` 아래가 자체 테스트다.

```python
# 66.CSMA-CD 계산 연습 문제 6: 랜카드 셋이 같은 칸에 준비될 때의 칸 단위 추적
# 모형은 3.개념집/66_csma-cd_impl.py와 같다(파일끼리 불러오지 않으려고 필요한 부분을 옮겨 왔다).
# - 한 칸 = 51.2 μs. 칸이 시작될 때 선이 비어 있고 보낼 것이 있는 랜카드가 모두 보낸다.
# - 선이 바쁘면 비는 칸에 곧바로 보낸다(1-persistent).
# - 둘 이상이면 충돌이고, 충돌과 잼이 그 칸을 쓴다. k칸 백오프는 충돌한 칸 다음부터 센다.
# 실행: python3 -I 66_csma-cd-practice_p6.py  (표준 라이브러리만 씀)
MAX_ATTEMPTS = 16
CAP = 10


def simulate(ready, frame_slots, picks):
    """ready: {랜카드: 준비된 칸}, picks: {랜카드: [첫 충돌 뒤 k, 둘째 충돌 뒤 k, ...]}"""
    t_ready, attempts, done, events = dict(ready), {s: 0 for s in ready}, {}, []
    busy_until, t = 0, 0
    while len(done) < len(ready):
        pending = [s for s in t_ready if s not in done]
        if t < busy_until:
            for s in pending:
                if t_ready[s] <= t:
                    t_ready[s] = busy_until
            t += 1
            continue
        contenders = sorted(s for s in pending if t_ready[s] <= t)
        if len(contenders) == 1:
            s = contenders[0]
            attempts[s] += 1
            busy_until = t + frame_slots
            done[s] = (t, busy_until)
            events.append((t, "send", s))
        elif contenders:
            busy_until = t + 1
            for s in contenders:
                attempts[s] += 1
                assert attempts[s] < MAX_ATTEMPTS
                k = picks[s][attempts[s] - 1]
                assert 0 <= k < 2 ** min(attempts[s], CAP)
                t_ready[s] = t + 1 + k
            events.append((t, "collision", "".join(contenders)))
        t += 1
    return events, done


if __name__ == "__main__":
    ev, done = simulate({"A": 0, "B": 0, "C": 0}, 2, {"A": [1, 3], "B": [0], "C": [1, 1]})
    for e in ev:
        print(e)
    # (가) 칸 0: 셋 다 충돌. B만 k=0이라 칸 1에 혼자 보낸다.
    assert ev[0] == (0, "collision", "ABC")
    assert done["B"] == (1, 3)
    # (나) A, C는 칸 2에 준비되지만 B가 칸 3까지 쓰므로 기다렸다가 칸 3에 함께 들어가 충돌한다.
    assert ev[2] == (3, "collision", "AC")
    # (다) 둘째 충돌 뒤 C는 k=1로 칸 5, A는 k=3으로 칸 7에 준비된다. 칸 4는 빈다.
    assert done["C"] == (5, 7) and done["A"] == (7, 9)
    assert [e[1] for e in ev] == ["collision", "send", "collision", "send", "send"]
    busy = set()
    for t, kind, _ in ev:
        busy.add(t)
    for a, b in done.values():
        busy.update(range(a, b))
    assert sorted(set(range(9)) - busy) == [4]                 # 빈 칸은 칸 4 하나
    # 변형: 둘째 충돌 뒤 A도 k=1을 고르면 칸 5에서 세 번째로 충돌한다.
    ev2, _ = simulate({"A": 0, "B": 0, "C": 0}, 2, {"A": [1, 1, 0], "B": [0], "C": [1, 1, 2]})
    assert ev2[3] == (5, "collision", "AC")
    print("ALL CHECKS PASSED")
```
{% endraw %}
