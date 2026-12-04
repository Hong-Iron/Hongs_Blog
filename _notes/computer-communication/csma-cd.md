---
layout: "note"
title: "CSMA/CD"
display_title: "CSMA/CD (Carrier Sense Multiple Access with Collision Detection)"
kind: "concept"
kind_label: "알고리즘"
num: "66"
course: "컴퓨터 통신"
course_slug: "computer-communication"
course_url: "/studies/computer-communication/"
track: "컴퓨터 과학"
track_sub: "컴퓨터 시스템"
updated: "2026-12-05"
last_modified_at: "2026-12-05"
date: "2026-12-05"
status: "verified"
aliases: ["CSMA/CD", "CSMA-CD", "Carrier Sense Multiple Access with Collision Detection", "반송파 감지 다중 접근/충돌 검출", "Carrier Sense", "Collision Detection", "1-persistent", "p-persistent", "Jam", "잼 신호", "Exponential Backoff", "이진 지수 백오프", "Binary Exponential Backoff", "Slot Time", "슬롯 시간", "최소 프레임 길이", "AIMD", "이더넷 전송 알고리즘", "Transmitter Algorithm"]
description: "신호등 없는 교차로를 건너는 방법과 같다. 들어가기 전에 지나가는 차가 있는지 보고, 비었으면 바로 들어간다. 들어가서도 부딪히는지 계속 살피다가, 부딪히면 즉시 멈추고 각자 주사위를 굴려 서로 다른 때에 다시 들어간다. 길이 한산하면 기다림 없이 빠르지만, 붐비면 부딪힘이 늘어 …"
prev_url: "/studies/computer-communication/ethernet-frame/"
prev_title: "MAC 주소와 이더넷 프레임"
next_url: "/studies/computer-communication/ethernet-evaluation/"
next_title: "이더넷 평가와 확장"
math: true
mermaid: true
code_count: 3
code_files: [{"t": "66_csma-cd_impl.py", "u": "/studies/computer-communication/code/66_csma-cd_impl/", "r": "구현"}, {"t": "66_csma-cd_plot.py", "u": "/studies/computer-communication/code/66_csma-cd_plot/", "r": "그림 생성"}, {"t": "66_csma-cd_verify.py", "u": "/studies/computer-communication/code/66_csma-cd_verify/", "r": "검증"}]
permalink: "/studies/computer-communication/csma-cd/"
---
{% raw %}
<div class="callout callout-summary" markdown="1">
<div class="callout-title callout-title--default" markdown="span">요약</div>

신호등 없는 교차로를 건너는 방법과 같다. 들어가기 전에 지나가는 차가 있는지 보고, 비었으면 바로 들어간다. 들어가서도 부딪히는지 계속 살피다가, 부딪히면 즉시 멈추고 각자 주사위를 굴려 서로 다른 때에 다시 들어간다. 길이 한산하면 기다림 없이 빠르지만, 붐비면 부딪힘이 늘어 성능이 크게 떨어진다. 부딪힘을 확실히 알아채려면 보내는 데이터가 선의 끝까지 갔다 돌아올 시간보다 길게 이어져야 한다.

</div>


## 예시로 보기

이더넷 버스는 여러 컴퓨터가 같이 쓴다. 둘이 동시에 보내면 신호가 섞여 둘 다 망가진다. 이것을 충돌(collision)이라 부른다. 그래서 누가 언제 얼마나 선을 쓸지 정하는 규칙이 필요하다. 이 규칙을 매체 접근 제어(MAC)라 부른다([다중 접근 링크](/Hongs_Blog/studies/computer-communication/multiple-access-link/)).

교차로를 정리하는 방법은 둘이다. 신호등을 세워 누가 갈지 정해 주는 방법(제어 방식)과, 신호등 없이 차들이 눈치껏 들어가는 방법(경쟁 방식)이다. 차가 많으면 신호등이 낫고, 한밤중처럼 한산하면 신호등이 괜히 기다리게 한다. 이더넷은 선이 대체로 한산할 거라 보고 경쟁 방식을 골랐다. 거꾸로 말하면 이더넷에 컴퓨터를 잔뜩 붙여 선이 붐비면 안 된다.

이 규칙은 컴퓨터의 소프트웨어가 아니라 랜카드 안의 펌웨어가 실행한다. 공장에서 찍어 낸 랜카드들이 모두 똑같은 규칙을 돌린다. 중앙에서 순서를 정해 주는 누군가가 없고, 각자 선을 보고 스스로 판단한다(분산 알고리즘). 내가 "지금 들어가자"고 생각하는 순간 다른 랜카드도 똑같이 생각한다는 점을 늘 감안해야 한다. 그리고 빨리 보내는 것보다 모두에게 공평한 것이 먼저다.

교차로 비유가 틀어지는 지점이 있다. 교차로의 운전자는 다른 차를 바로 본다. 버스의 신호는 선을 따라 퍼지는 데 시간이 걸려서, 멀리 있는 랜카드는 이미 시작된 전송을 아직 모를 수 있다. CSMA/CD의 어려운 부분은 모두 이 시간에서 나온다.

### 보내기 전에 듣는다 (CS)

데이터를 싣고 선 위를 흐르는 신호를 캐리어라 부른다. 누가 보내고 있으면 그 신호가 버스 전체에 퍼지므로, 랜카드가 선을 들어 보면 캐리어가 잡힌다. 보내기 전에 이것을 확인하는 일을 캐리어 감지(Carrier Sense, CS)라 한다.

- 선이 비어 있으면 곧바로 보낸다.
- 누가 보내고 있으면 선이 빌 때까지 계속 들으며 기다리다가, 비는 순간 곧바로 보낸다.

빈 순간 확률 1로, 곧 반드시 들어가므로 이 방식을 1-persistent라 부른다. 다른 방식(p-persistent)은 선이 비면 주사위를 던져 확률 $$p$$로만 들어간다. 예를 들어 $$p = 0.5$$면 두 번에 한 번만 들어간다. 1-persistent는 $$p = 1$$인 경우다.

선을 잡은 쪽이 끝없이 보내면 다른 컴퓨터는 영영 못 쓴다. 그래서 프레임 하나의 데이터는 1500바이트까지이고, 프레임을 연달아 보낼 때는 그 사이에 9.6 μs를 쉰다. 1500바이트를 보내면 선을 놓고 다시 선착순 경쟁을 한다.

1-persistent는 공격적이다. 기다리던 컴퓨터가 둘 이상이면, 선이 비는 순간 모두 함께 들어가 반드시 충돌한다. 이더넷은 "선이 빌 때 기다리는 것은 대개 나 혼자"라고 보고 이 방식을 골랐다. 혼자일 때 주사위를 던지면 괜히 기다리기만 한다.

### 보내면서도 듣는다 (CD)

듣고 보내도 충돌은 생긴다. 두 랜카드가 거의 같은 순간에 선이 빈 것을 보고 함께 보내면 부딪힌다. 그래서 이더넷은 보내는 동안에도 선을 계속 듣는다. 내 신호에 남의 신호가 겹치면 전압이 평소보다 크게 흔들린다. 이것으로 충돌을 알아챈다. 이 일을 충돌 감지(Collision Detection, CD)라 한다.

충돌을 알아채면 보내기를 곧바로 멈춘다. 멈추기 전에 32비트짜리 방해 신호(잼, jam)를 보낸다. 혹시 충돌을 못 알아챈 랜카드가 있을까 봐 "방금 것은 무효"라고 크게 외치는 것이다[^s2].

CD가 없으면 어떻게 될까? 충돌이 나도 모른 채 프레임을 끝까지 보낸다. 10 Mbps에서 1500바이트면 1,200 μs 동안 망가진 신호로 선을 차지한다. 받는 쪽은 CRC가 맞지 않아 버리고, 결국 위층이 재전송한다. CD는 망가진 전송을 일찍 끊어 이 시간을 아낀다[^s3].

### 얼마 동안 들어야 하나

내 신호가 버스 끝까지 퍼지면 다른 랜카드는 모두 CS에 막혀 들어오지 못한다. 그러니 처음 얼마 동안만 들으면 된다. 그 "얼마"는 가장 나쁜 경우에서 나온다.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/66_csma-cd_fig1.svg" alt="그림" width="580" height="431" loading="lazy">

그림의 가로축은 버스 위의 위치(왼쪽 끝 A, 오른쪽 끝 B), 세로축은 시간이고 위에서 아래로 흐른다. 한쪽 끝에서 다른 끝까지 신호가 가는 시간을 $$d$$라 두었다. 파란 띠가 A가 0에 보낸 신호이고, 오른쪽 아래로 기울며 B에 다가간다. A의 신호가 B에 닿기 직전(25.0 μs)에 B가 선을 들어 보면 아직 비어 있다. 그래서 B도 보낸다(주황 띠)[^s4].

B는 곧바로 A의 신호를 만나 25.6 μs에 충돌을 안다. A는 B의 신호가 왼쪽 끝까지 건너와야 알 수 있어 50.6 μs에야 안다. B가 늦게 시작할수록 A가 알아채는 때는 $$2d$$(가운데 보라 화살표)에 다가간다. 그래서 보내는 쪽은 선을 한 번 왕복하는 시간 $$2d$$ 동안 들어야 충돌 여부를 확실히 안다[^s4].

1970년대 설계자들은 가장 긴 이더넷(500 m 세그먼트 다섯 개, 중계기 4개, 2,500 m)에서 이 왕복 시간을 넉넉히 잡아 51.2 μs로 정했다. 선을 지나는 시간만 따지면 2,500 m 왕복은 25 μs다. 나머지는 중계기와 트랜시버가 신호를 받아 다시 내는 시간과 여유분이다[^s5].

### 짧은 프레임이 일으키는 문제

프레임이 짧으면 어떻게 될까? A가 10바이트처럼 짧은 프레임을 보내면, A는 B의 신호가 돌아오기 전에 이미 보내기를 끝낸다.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/66_csma-cd_fig2.svg" alt="그림" width="558" height="431" loading="lazy">

그림은 그림 1과 같은 상황에서 A가 20 μs 만에 보내기를 끝내는 경우다. 파란 띠가 얇아졌다. 왼쪽의 A는 20 μs에 보내기를 끝내고 성공했다고 여긴다. B의 신호가 A에 닿는 50.6 μs는 그보다 한참 뒤다. A 가까이의 C(초록 점선)는 25 μs쯤에 A의 프레임을 온전히 다 받는다. B의 신호는 45.5 μs에야 C에 온다. 오른쪽 끝 B에는 깨진 프레임이 닿는다[^s4].

이 프레임이 모두에게 보낸 브로드캐스트였다면 C는 받고 B는 못 받았는데, 보낸 A는 이 사실을 모른다. 이런 복잡한 경우를 따로 처리하는 대신 이더넷은 단순한 규칙 하나를 정했다. 프레임은 51.2 μs 이상 이어져야 한다. 10 Mbps에서 51.2 μs 동안 보내는 비트 수는 $$10 \times 51.2 = 512$$비트, 곧 64바이트다. 데이터가 모자라면 의미 없는 값을 채워서라도 이 길이를 맞춘다([MAC 주소와 이더넷 프레임](/Hongs_Blog/studies/computer-communication/ethernet-frame/)).

정리하면 이더넷 프레임에는 상한과 하한이 있다. 상한 1500바이트(데이터)는 공평하게 나눠 쓰려고, 하한 64바이트(프레임)는 충돌을 확실히 알아채려고 둔다.

### 부딪힌 뒤에는 어긋나게 다시 들어간다

충돌한 두 랜카드가 바로 다시 CS를 하고 들어가면 어떻게 될까? 둘 다 보낼 것이 있으니 또 부딪힌다. 그래서 충돌 뒤에는 바로 들어가지 않고, 일부러 서로 다른 시간만큼 물러섰다가(백오프) 다시 시도한다.

물러서는 시간은 51.2 μs(슬롯 시간)의 정수배다. 51.2 μs가 지나면 먼저 보낸 쪽의 신호가 버스 전체를 덮는다. 그 뒤에 CS를 하는 쪽은 틀림없이 막힌다. 그래서 한 칸씩 어긋나기만 하면 충돌하지 않는다.

- 첫 충돌 뒤: 0, 51.2 μs 두 가지 중 하나를 무작위로 고른다.
- 두 번째 충돌 뒤: 0, 51.2, 102.4, 153.6 μs 네 가지 중 하나를 고른다.
- $$n$$번째 충돌 뒤: $$k$$를 0부터 $$2^n - 1$$까지에서 무작위로 고르고 $$k \times 51.2$$ μs를 기다린다.
- 16번 시도해도 안 되면 포기하고 위층에 실패를 알린다.

<img class="note-fig" src="/Hongs_Blog/assets/notes/computer-communication/66_csma-cd_fig3.svg" alt="그림" width="676" height="274" loading="lazy">

그림은 충돌 횟수(세로)마다 고를 수 있는 대기 시간(가로)을 점으로 찍은 것이다. 위에서 아래로 한 줄 내려갈 때마다 점의 개수가 2, 4, 8, 16으로 두 배가 된다[^s4].

고를 수 있는 가짓수를 2, 3, 4, 5처럼 하나씩 늘리면 안 될까? 충돌이 났다는 것은 이미 선을 쓰려는 쪽이 여럿이라는 뜻이다. 둘이 서로 피하지 못하는 동안에도 새로 보내려는 랜카드가 계속 생긴다. 조금씩 늘려서는 몰려드는 속도를 따라잡지 못한다. 그래서 두 배씩 늘린다. 이것을 지수 백오프(exponential backoff)라 부른다.

이것은 여럿이 나눠 쓰는 자원을 다루는 일반 원칙이기도 하다. 여유가 생겨 더 가져갈 때는 조금씩 늘리고(더하기로, additive increase), 모자라서 줄여야 할 때는 크게 줄인다(곱하기로, multiplicative decrease). 줄여 AIMD라 부른다. 사람은 흔히 반대로 한다. 여유가 생기면 한꺼번에 많이 가져가고, 모자랄 때는 남이 내놓겠지 하며 조금만 내놓는다. 그러면 붐빈 상태가 풀리지 않는다.

### 전송 과정 전체

```mermaid
flowchart TD
  S["보낼 프레임을 만든다"] --> CS{"캐리어가 들리나?"}
  CS -->|"예: 누가 보내는 중"| CS
  CS -->|"아니오: 비었음"| TX["곧바로 보낸다"]
  TX --> CD{"51.2 μs 안에 충돌?"}
  CD -->|"아니오"| OK["끝까지 보내고 전송 완료"]
  CD -->|"예"| JAM["보내기를 멈추고 잼 신호를 보낸다, 시도 횟수 + 1"]
  JAM --> LIM{"시도 횟수 16 초과?"}
  LIM -->|"예"| FAIL["포기, 전송 시도 횟수 초과"]
  LIM -->|"아니오"| BO["백오프 시간을 골라 기다린다"]
  BO --> CS
```

위 흐름에서 "예"로 제자리를 도는 화살표가 1-persistent의 계속 듣기다. 백오프에서는 CS로 돌아가므로, 기다린 뒤에도 선이 바쁘면 다시 기다린다. 프레임 사이의 9.6 μs 쉬는 시간은 그림에서 뺐다. 공평하게 나누려는 짧은 틈일 뿐 "곧바로 보낸다"는 규칙을 바꾸지 않는다.

## 정의

**CSMA/CD**는 버스를 같이 쓰는 랜카드가 저마다 실행하는 전송 규칙이다. 위층에서 프레임 하나를 받아, 끝까지 충돌 없이 보내면 "전송 완료"를, 16번 시도해도 충돌하면 "전송 시도 횟수 초과"를 위층에 돌려준다. 받는 쪽의 확인 응답(ACK)은 없다. "완료"는 "보내는 동안 충돌을 듣지 못했다"는 뜻이다[^s6].

기호로 쓰면 다음과 같다.

- $$R$$: 전송률(초당 비트 수). 고전적 이더넷은 $$R = 10$$ Mbps.
- $$d$$: 네트워크에서 가장 먼 두 랜카드 사이를 신호가 가는 데 걸리는 최악의 시간(편도).
- $$T_\text{slot}$$(슬롯 시간): 최악의 왕복 시간 $$2d$$를 넉넉히 잡은 값. 10 Mbps 이더넷은 $$T_\text{slot} = 51.2$$ μs $$= 512$$비트 시간.
- $$n$$: 이 프레임이 지금까지 겪은 충돌 횟수.

<div class="callout callout-theorem" markdown="1">
<div class="callout-title" markdown="span">최소 프레임 길이</div>

보내는 쪽이 모든 충돌을 보내는 도중에 알아채려면 프레임을 싣는 시간이 최악의 왕복 시간 이상이어야 한다. 그래서 프레임의 비트 수 $$L$$은

$$L \ge 2d \cdot R$$

이어야 한다. $$T_\text{slot} = 51.2$$ μs, $$R = 10$$ Mbps를 넣으면 $$L \ge 51.2 \times 10^{-6} \times 10^{7} = 512$$비트 $$= 64$$바이트다.

</div>


식은 "왕복 시간 동안 내보내는 비트 수만큼은 보내고 있어야 한다"고 읽는다. 같은 512비트도 100 Mbps에서는 $$512 / 10^8 = 5.12$$ μs 만에 다 나간다. 그래서 빠른 이더넷일수록 네트워크가 짧아야 한다([이더넷 평가와 확장](/Hongs_Blog/studies/computer-communication/ethernet-evaluation/))[^s5].

<div class="callout callout-theorem" markdown="1">
<div class="callout-title" markdown="span">이진 지수 백오프</div>

$$n$$번째 충돌 뒤($$1 \le n \le 15$$) $$k$$를 $$\{0, 1, \dots, 2^{\min(n,\,10)} - 1\}$$에서 고르게 무작위로 하나 뽑고 $$k \cdot T_\text{slot}$$만큼 기다린 뒤 다시 CS부터 한다. 16번째 시도까지 실패하면 포기한다.
- 고를 수 있는 가짓수는 $$2^n$$이다. 예: 3번째 충돌 뒤에는 0~7 중 하나라 최대 $$7 \times 51.2 = 358.4$$ μs를 기다린다.
- 지수를 10에서 멈추는 것($$\min(n, 10)$$, 가짓수 최대 1,024)은 IEEE 802.3 규격의 값이다[^s7].

</div>


### 의사코드

```python
# 랜카드 한 장이 프레임 하나를 보내는 과정. 시간 단위는 μs, 10 Mbps 기준.
def transmit(frame):
    frame = pad_to(frame, 64)                   # 64바이트보다 짧으면 채운다
    attempts = 0
    while True:
        while carrier_sensed():                 # CS: 누가 보내고 있으면
            pass                                #   빌 때까지 계속 듣는다(1-persistent)
        start_sending(frame)                    # 비면 곧바로 보낸다
        if collision_within(51.2):              # CD: 보내면서 듣는다
            stop_sending()
            send_jam(32)                        # 잼 32비트
            attempts += 1
            if attempts >= 16:
                return "전송 시도 횟수 초과"
            k = random.randrange(2 ** min(attempts, 10))
            wait(k * 51.2)                      # 지수 백오프
        else:
            finish_sending(frame)
            return "전송 완료"
```

### 정확성: 보장하는 것

모든 랜카드가 CS 규칙을 지키고, $$d$$가 네트워크에서 가장 먼 두 지점 사이의 편도 시간이라고 하자[^s8].

**성질 1. A가 보내기 시작한 뒤 $$2d$$ 동안 충돌이 없으면, 그 뒤로는 A의 프레임에 충돌이 생기지 않는다.**

<details markdown="1"><summary markdown="span">증명 펼치기</summary>


1. A의 첫 비트는 늦어도 시각 $$d$$까지 버스의 모든 지점에 닿는다($$d$$의 정의).
2. 그러므로 시각 $$d$$ 이후에 CS를 하는 랜카드는 모두 캐리어를 듣고 기다린다(CS 규칙). 새로 보내기 시작할 수 있는 랜카드는 시각 $$d$$ 전에 시작한 것뿐이다.
3. 시각 $$t < d$$에 시작한 랜카드 B의 첫 비트는 $$t$$ 이후 늦어도 $$d$$ 안에 A에 닿는다. 곧 $$t + d < 2d$$ 전에 닿는다.
4. 그런 B가 있었다면 A는 $$2d$$ 전에 충돌을 들었다(A는 보내는 내내 듣는다). 들은 것이 없으면 그런 B가 없었고, 2에 의해 앞으로도 생기지 않는다.

</details>

**성질 2. 프레임을 싣는 시간이 $$2d$$ 이상이면, A의 프레임이 충돌할 때 A는 반드시 보내는 도중에 안다.**

<details markdown="1"><summary markdown="span">증명 펼치기</summary>


1. A의 프레임과 충돌하는 B는 성질 1의 2·3에 따라 A의 신호가 B에 닿기 전에 시작했다. A와 B 사이의 편도 시간을 $$g$$($$\le d$$)라 하면 B의 시작 시각 $$t_B$$는 $$0 \le t_B < g$$다.
2. B의 첫 비트는 $$t_B + g < 2g \le 2d$$에 A에 닿는다. A는 그 순간 충돌을 듣는다.
3. A는 시각 $$2d$$까지 계속 보내고 있으므로(가정), 2의 순간에 아직 보내는 중이다.

</details>

**반례: 가정을 빼면 깨진다.** 프레임이 $$2d$$보다 짧으면 성질 2가 깨진다. 그림 2에서 20 μs짜리 프레임을 보낸 A는 50.6 μs에 오는 B의 신호를 들을 수 없다. 모든 랜카드가 CS를 지킨다는 가정을 빼도 깨진다. 시각 $$d$$ 뒤에 듣지 않고 보내는 랜카드가 있으면 $$2d$$가 지난 뒤에도 충돌이 생긴다[^s8].

**끝남.** 재시도 고리는 충돌할 때마다 `attempts`를 1씩 늘리고 16에서 멈춘다. 충돌이 없으면 그 시도에서 끝난다. 그래서 프레임 하나를 보내는 과정은 최대 16번 시도하면 반드시 끝난다. CS의 기다림은 다른 랜카드가 프레임을 보내는 동안이고, 프레임이 1500바이트로 제한되므로 그것도 끝난다[^s8].

### 보장하지 않는 것

- **받는 쪽이 받았다는 것.** 충돌이 없어도 잡음으로 비트가 깨질 수 있다. 받는 쪽은 CRC로 걸러 버릴 뿐, 이더넷은 다시 보내 주지 않는다. 재전송은 위층의 일이다[^s6].
- **정해진 시간 안의 전송.** 대기 시간이 무작위라 언제 보낼지 미리 말할 수 없다. 16번 실패하면 아예 보내지 못한다.
- **엄밀한 공평.** 백오프 횟수는 프레임마다 0부터 다시 센다. 방금 성공한 랜카드는 다음 프레임에서 짧은 대기를 고를 가능성이 커서, 붐빌 때 한 랜카드가 선을 연달아 잡는 일이 생긴다(capture effect)[^s9].

## 성능

| 경우 | 시간 | 설명 |
|---|---|---|
| 최선 | 프레임 싣는 시간 + 9.6 μs | 선이 비어 있고 충돌이 없다 |
| 충돌 한 번의 낭비 | 최대 $$51.2 + 3.2 = 54.4$$ μs | 늦어도 $$2d$$ 안에 알아채고 잼 32비트(3.2 μs)를 보낸 뒤 멈춘다. CD가 없으면 1500바이트 프레임에서 1,200 μs다 |
| 두 랜카드의 충돌이 풀리기까지 | 평균 약 1.64번 충돌 | $$n$$번째 충돌 뒤 다시 같은 $$k$$를 뽑을 확률은 $$1/2^n$$이다 |
| 최악 | 16번 시도 후 포기 | 포기하기 전 백오프로만 최대 7,151슬롯 $$= 366{,}131.2$$ μs(약 0.37초)를 기다린다 |
| 공간 | 랜카드마다 시도 횟수 하나와 보낼 프레임 하나 | 다른 랜카드의 상태는 기억하지 않는다 |

두 랜카드가 다시 부딪힐 확률은 첫 충돌 뒤 $$1/2$$, 두 번째 뒤 $$1/4$$, 세 번째 뒤 $$1/8$$이다. 그래서 세 번 연달아 다시 부딪힐 확률은 $$\tfrac12 \times \tfrac14 \times \tfrac18 = \tfrac1{64}$$, 64번에 한 번이다[^s10].

<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 최소 프레임 512비트·64바이트, 2,500 m 왕복 전파 25 μs, 그림 1·2의 사건 시각, 성질 2(2,500 m 버스의 위치·시작 시각 전수 조합에서 $$2d$$ 이상 프레임은 놓친 충돌 0건, 20 μs 프레임은 82건), 백오프 범위와 최대 대기, 같은 $$k$$를 뽑을 확률(몬테카를로 20만 회), 평균 1.64번, 충돌당 낭비 — [66_csma-cd_verify.py](/Hongs_Blog/studies/computer-communication/code/66_csma-cd_verify/), [66_csma-cd_plot.py](/Hongs_Blog/studies/computer-communication/code/66_csma-cd_plot/). 성질 1·2는 위 증명으로 보였고, 수치는 실험으로 확인했다.</div>

</div>


### 실행 추적

시간을 51.2 μs짜리 칸으로 나눈 단순한 모형으로 따라간다. 칸이 시작될 때 선이 비어 있으면 보낼 것이 있는 랜카드가 모두 보낸다. 둘 이상이면 충돌이고, 충돌과 잼이 그 칸을 쓴다. $$k$$칸 백오프는 충돌한 칸 다음부터 센다. 프레임 하나는 3칸을 차지한다[^s11].

A와 B가 0칸에 함께 준비되었다. A는 첫 충돌 뒤 $$k = 0$$, 두 번째 충돌 뒤 $$k = 2$$를, B는 $$k = 0$$, $$k = 1$$을 뽑는다.

| 칸 | 사건 | A | B | 선 |
|---|---|---|---|---|
| 0 | 둘 다 빈 선을 보고 보냄 → 충돌 | 첫 충돌, 0~1 중 $$k=0$$ | 첫 충돌, 0~1 중 $$k=0$$ | 충돌 |
| 1 | 둘 다 곧바로 재시도 → 또 충돌 | 두 번째 충돌, 0~3 중 $$k=2$$ → 4칸에 준비 | 두 번째 충돌, 0~3 중 $$k=1$$ → 3칸에 준비 | 충돌 |
| 2 | — | 기다림 | 기다림 | 빔 |
| 3 | B만 준비됨 → 성공 | 기다림 | 3~5칸 동안 보냄 | B |
| 4 | A 준비, 선이 바쁨 | 캐리어를 듣고 계속 기다림 | 보내는 중 | B |
| 6 | 선이 빔 | 곧바로 보냄, 6~8칸 | 완료 | A |

4칸에 준비된 A는 백오프를 다시 하지 않는다. 충돌이 아니라 선이 바빴을 뿐이라, 1-persistent로 B가 끝나는 6칸을 기다렸다 곧바로 보낸다.

<div class="callout callout-check" markdown="1">
<div class="callout-title" markdown="span">검증: 위 추적과 카드 C4의 추적, 백오프 범위, 늘 같은 $$k$$를 뽑으면 16번째 시도에서 포기, 무작위 300가지 상황에서 모든 랜카드가 끝나고 성공한 전송끼리 시간이 겹치지 않음 — [66_csma-cd_impl.py](/Hongs_Blog/studies/computer-communication/code/66_csma-cd_impl/)</div>

</div>


## 스스로 설명해 보기

1. "B가 충돌을 아는 시각은 $$d$$, A가 아는 시각은 $$2d$$에 다가간다"
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   B는 A의 신호가 닿기 직전에 시작하므로, 시작하자마자 A의 첫 비트(시각 $$d$$에 도착)를 듣는다. A는 B의 첫 비트가 B에서 A까지 $$d$$를 건너와야 듣는다. B의 시작 시각이 $$d$$에 가까울수록 A가 듣는 시각 $$t_B + d$$는 $$2d$$에 가까워진다.
   </details>
2. "프레임은 512비트 이상이어야 한다"
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   성질 2에 따라 싣는 시간이 $$2d = 51.2$$ μs 이상이어야 보내는 도중에 충돌을 안다. 10 Mbps에서 51.2 μs 동안 내보내는 비트는 $$10^7 \times 51.2 \times 10^{-6} = 512$$비트다.
   </details>
3. "물러서는 시간의 단위가 51.2 μs다"
   <details class="inline-fold" markdown="1"><summary markdown="span">근거</summary>
   먼저 보내기 시작한 쪽의 신호는 늦어도 $$2d$$(넉넉히 잡아 51.2 μs) 안에 버스 전체를 덮고, 충돌이 있었다면 그 안에 드러난다. 그래서 한 칸 늦게 시작하는 쪽은 CS에 막혀, 한 칸만 어긋나도 충돌하지 않는다.
   </details>

- 이 알고리즘의 핵심 아이디어는?
  <details class="inline-fold" markdown="1"><summary markdown="span">답</summary>
  충돌을 막으려 하지 않고, 일어난 충돌을 빨리 알아채 손해를 줄이며(CD), 충돌 뒤에는 무작위로 퍼뜨려 다시 충돌할 확률을 빠르게 줄인다(지수 백오프).
  </details>
- 같은 방법을 쓸 수 있는 다른 상황은?
  <details class="inline-fold" markdown="1"><summary markdown="span">답</summary>
  서버에 보낸 요청이 실패했을 때 다시 보내는 간격을 1초, 2초, 4초로 늘리는 재시도, 여러 스레드가 같은 잠금을 다툴 때 물러섰다 다시 시도하는 방법, 혼잡할 때 보내는 양을 절반으로 줄이는 TCP 혼잡 제어(AIMD).
  </details>

## 예제

**예제 1 · 100 Mbps에서 허용되는 거리.** 100 Mbps 이더넷이 최소 프레임 512비트를 그대로 쓴다. 중계기 지연을 무시하고 신호 속도를 $$2 \times 10^8$$ m/s로 잡으면, 가장 먼 두 랜카드 사이는 얼마까지 될까[^s12]?

1. *싣는 시간:* $$512 \div 10^8 = 5.12$$ μs.
2. *조건 세우기:* 성질 2에 따라 왕복 $$2d \le 5.12$$ μs, 곧 편도 $$d \le 2.56$$ μs.
3. *거리로 바꾸기:* $$2.56 \times 10^{-6} \times 2 \times 10^8 = 512$$ m. 10 Mbps의 10분의 1 거리다. 실제 규격은 중계기·장비 지연을 빼고 약 200 m로 더 짧게 정한다.

**예제 2 · 경계 사례.** 프레임이 정확히 512비트이고 B가 A의 신호가 닿기 직전에 시작하면, A는 마지막 비트를 내보내기 직전에 충돌을 듣는다. 이것이 512비트가 하한인 까닭이다. 충돌이 없는데 데이터가 1바이트뿐인 프레임도 64바이트로 채워 보낸다. 짧은 데이터가 많을수록 선에 실리는 채움 비트가 늘어난다[^s12].

## 활용

- **실제 사용처.** 버스나 허브(안쪽이 버스)를 쓰던 10 Mbps·100 Mbps 이더넷의 랜카드가 하드웨어로 이 규칙을 실행했다. 오늘날 스위치에 꽂힌 이더넷은 보내는 선과 받는 선이 따로 있어(전이중) 충돌이 없으므로 CSMA/CD를 쓰지 않는다. 그래도 64바이트 최소 프레임은 호환을 위해 그대로 남아 있다([이더넷 평가와 확장](/Hongs_Blog/studies/computer-communication/ethernet-evaluation/))[^s13].
- **무선에서는 못 쓴다.** 무선 랜카드는 보내는 동안 자기 신호가 너무 커서 남의 신호를 듣기 어렵다. 그래서 와이파이는 충돌을 감지하는 대신 피하려 애쓴다([CSMA/CA와 RTS/CTS](/Hongs_Blog/studies/computer-communication/csma-ca/))[^s13].
- **흔한 실수.** 충돌 뒤에도 1-persistent로 곧바로 재시도한다고 쓰는 것. 51.2 μs를 편도 시간으로 쓰는 것(왕복이다). 64바이트를 데이터만의 최솟값으로 쓰는 것(헤더와 CRC 포함, 데이터는 46바이트). $$n$$번째 충돌 뒤 범위를 0~$$2^n$$으로 쓰는 것($$2^n - 1$$까지다).
- 코드: [칸 단위 시뮬레이터](/Hongs_Blog/studies/computer-communication/code/66_csma-cd_impl/) · 연습: [CSMA/CD 계산 연습](/Hongs_Blog/studies/computer-communication/csma-cd-practice/)

## 연결

- 선수: [이더넷 물리 구성](/Hongs_Blog/studies/computer-communication/ethernet-physical/)(2,500 m와 중계기 4개), [MAC 주소와 이더넷 프레임](/Hongs_Blog/studies/computer-communication/ethernet-frame/)(64~1518바이트), [소요시간](/Hongs_Blog/studies/computer-communication/latency/)(싣는 시간과 전파 시간)
- 관련: [대역폭-지연 곱](/Hongs_Blog/studies/computer-communication/bandwidth-delay-product/)(최소 프레임 512비트는 10 Mbps × 51.2 μs, 곧 선을 왕복하는 동안 실리는 비트 수다), [통계적 다중화](/Hongs_Blog/studies/computer-communication/statistical-multiplexing/)(필요할 때만 선을 쓰는 나눠 쓰기)
- 다음: [이더넷 평가와 확장](/Hongs_Blog/studies/computer-communication/ethernet-evaluation/)(이 방식은 언제 좋고 언제 나쁜가), [토큰링과 FDDI](/Hongs_Blog/studies/computer-communication/token-ring/)(신호등 쪽인 제어 방식), [매체 접근 제어 방식 비교](/Hongs_Blog/studies/computer-communication/mac-protocols-compared/)

## 자주 하는 오해

<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"보내기 전에 선을 들어 보니(CS) 충돌은 생기지 않는다"</div>

틀렸다. 들어 보고 비었을 때만 보내니 그럴듯하다. 하지만 신호가 선을 건너는 데 시간이 걸려, 멀리서 이미 시작한 전송이 아직 내 자리에 오지 않았을 수 있다. 그림 1에서 B는 25.0 μs에 비었다고 듣고 보냈지만 A는 0에 이미 보내고 있었다. 또 1-persistent라, 남이 보내는 동안 기다리던 랜카드가 둘 이상이면 선이 비는 순간 반드시 충돌한다. 그래서 CD가 따로 필요하다.

</div>


<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"충돌 뒤에도 선이 비면 곧바로 다시 보낸다"</div>

틀렸다. 평소의 1-persistent 규칙을 그대로 떠올리면 그럴듯하다. 충돌했다는 것은 보내려는 랜카드가 둘 이상이라는 뜻이라, 곧바로 들어가면 또 부딪힌다. 충돌 뒤에는 0~$$2^n - 1$$ 중 무작위로 고른 슬롯만큼 물러선다. 확률로 말하면, 다음 슬롯에 들어갈 확률을 $$1/2$$, $$1/4$$, …로 줄이는 p-persistent에 가깝다.

</div>


<div class="callout callout-misconception" markdown="1">
<div class="callout-title" markdown="span">"최소 프레임 64바이트는 오류를 검출하려고 둔 것이다"</div>

틀렸다. CRC가 프레임 끝에 있어서 오류 검출과 엮어 생각하기 쉽다. 64바이트는 10 Mbps에서 최악의 왕복 시간 51.2 μs 동안 내보내는 비트 수 512에서 나왔다. 보내는 쪽이 충돌을 보내는 도중에 알아채게 하려는 값이다. 그래서 전송률이나 네트워크 길이가 바뀌면 함께 바뀌어야 하는 값이다(예제 1).

</div>


## 확인 문제

<details markdown="1"><summary markdown="span"><b>C1</b> CSMA/CD에서 충돌을 알아챈 랜카드가 하는 일을 순서대로 쓰고, $$n$$번째 충돌 뒤 기다리는 시간의 규칙과 포기 기준을 쓰라.</summary>


**답:** 보내기를 멈추고, 잼 신호를 보내고, 시도 횟수를 1 늘린다. 16번을 넘었으면 포기한다. 아니면 $$k$$를 0~$$2^n - 1$$에서 무작위로 골라 $$k \times 51.2$$ μs를 기다린 뒤 다시 캐리어 감지부터 한다($$n$$이 10을 넘으면 범위는 0~1023에서 멈춘다).<br>
**흔한 오답:** 범위를 0~$$2^n$$으로 쓰는 것, 기다린 뒤 곧바로 보낸다고 쓰는 것(다시 CS부터 한다).

</details>

<details markdown="1"><summary markdown="span"><b>C2</b> 길이 1 km 버스의 양 끝에 A, B가 있다(10 Mbps, 신호 속도 $$2 \times 10^8$$ m/s, 중계기 없음). A가 0 μs에 보내기 시작하고, B는 A의 신호가 닿기 0.1 μs 전에 비었다고 듣고 보낸다. B와 A가 충돌을 아는 시각은 각각 언제이고, A는 그때까지 몇 비트를 보냈나?</summary>


**답:** B는 5 μs, A는 9.9 μs. A는 99비트를 보냈다.<br>
**풀이:** 편도 시간은 $$1000 \div (2 \times 10^8) = 5$$ μs다. B는 4.9 μs에 시작하고, A의 첫 비트가 닿는 5 μs에 충돌을 안다. B의 첫 비트는 $$4.9 + 5 = 9.9$$ μs에 A에 닿는다. A는 $$9.9 \times 10 = 99$$비트를 보낸 뒤다. 왕복 10 μs에 가깝다.

</details>

<details markdown="1"><summary markdown="span"><b>C3</b> 두 랜카드가 다섯 번째로 충돌했다. 각자 고를 수 있는 대기 시간의 최댓값은? 두 랜카드가 같은 값을 골라 여섯 번째로 충돌할 확률은?</summary>


**답:** 최대 $$31 \times 51.2 = 1{,}587.2$$ μs. 다시 충돌할 확률은 $$1/32$$.<br>
**이유:** $$k$$는 0~$$2^5 - 1 = 31$$의 32가지다. 두 랜카드가 각자 고르게 뽑으므로 같은 값일 확률은 $$32 \times (1/32)^2 = 1/32$$이다. 32를 최댓값으로 쓰면 틀린다.

</details>

<details markdown="1"><summary markdown="span"><b>C4</b> 51.2 μs짜리 칸 모형(본문의 실행 추적과 같은 규칙)에서 A가 0칸부터 5칸짜리 프레임을 보낸다. B는 1칸에, C는 3칸에 보낼 프레임이 생긴다. 충돌하면 B는 $$k = 0$$, C는 $$k = 1$$을 뽑는다. 세 랜카드가 각각 몇 칸부터 몇 칸까지 선을 쓰나?</summary>


**답:** A는 0~4칸, B는 6~10칸, C는 11~15칸(끝나는 칸은 각각 5, 11, 16).<br>
**풀이:** B와 C는 A가 보내는 동안 캐리어를 듣고 기다린다. 선이 비는 5칸에 둘 다 1-persistent로 곧바로 보내 반드시 충돌한다. B는 $$k = 0$$이라 6칸에, C는 $$k = 1$$이라 7칸에 준비된다. B가 6칸에 보내기 시작해 11칸까지 쓰고, 7칸에 준비된 C는 선이 바빠 기다리다 11칸에 보낸다.<br>
**흔한 오답:** C가 7칸에 보내 B와 또 충돌한다고 보는 것. B의 신호가 이미 선을 덮어 C는 CS에서 막힌다.

</details>

<details markdown="1"><summary markdown="span"><b>C5</b> 10 Mbps 이더넷에서 1500바이트 데이터를 보내다 충돌했다. CD가 없을 때와 있을 때, 충돌 한 번으로 선을 헛되이 쓰는 시간을 비교하라. CD는 충돌의 무엇을 줄이나?</summary>


**답:** CD가 없으면 프레임을 끝까지 보내 약 1,200 μs를 버린다. CD가 있으면 늦어도 51.2 μs 안에 알아채고 잼 3.2 μs를 보낸 뒤 멈추므로 최대 54.4 μs다. 약 22분의 1이다. CD는 충돌이 일어나는 횟수가 아니라 충돌 한 번의 손해를 줄인다.<br>
**이유:** CD는 충돌을 막지 못한다. 일어난 충돌을 일찍 끊을 뿐이다. 충돌 횟수를 줄이는 쪽은 지수 백오프다.

</details>

<details markdown="1"><summary markdown="span"><b>C6</b> 의사코드의 다음 두 줄이 하는 일을 한 문장으로 말하라: <code>k = random.randrange(2 ** min(attempts, 10))</code> / <code>wait(k * 51.2)</code></summary>


**답:** 충돌할 때마다 고를 수 있는 대기 칸의 가짓수를 두 배로 늘리며(최대 1,024가지) 그중 하나를 무작위로 골라, 충돌한 랜카드들이 서로 다른 때에 다시 시도하게 한다.<br>
**흔한 오답:** "충돌할 때마다 기다리는 시간이 두 배가 된다." 두 배가 되는 것은 고를 수 있는 범위이고, 실제로 기다리는 시간은 무작위라 0일 수도 있다.

</details>

[^s2]: Peterson & Davie, *Computer Networks: A Systems Approach*, 2.6절에 따른다.
[^s3]: 1500바이트 = 12,000비트를 10 Mbps로 보내는 시간 1,200 μs는 계산으로 보탰다.
[^s4]: [66_csma-cd_plot.py](/Hongs_Blog/studies/computer-communication/code/66_csma-cd_plot/)가 그렸고 사건 시각을 같은 코드로 확인했다.
[^s5]: 2,500 m와 중계기 4개에서 왕복 51.2 μs를 정한 것은 Peterson & Davie 2.6절에 따른다.
[^s6]: Peterson & Davie 2.6절에 따른다.
[^s7]: IEEE 802.3의 truncated binary exponential backoff 규칙이다.
[^s8]: 성질 2는 [66_csma-cd_verify.py](/Hongs_Blog/studies/computer-communication/code/66_csma-cd_verify/)에서 위치·시작 시각을 전수 조합해 확인했다.
[^s9]: capture effect는 Ramakrishnan & Yang, "The Ethernet Capture Effect"(1994)가 분석했다.
[^s10]: [66_csma-cd_verify.py](/Hongs_Blog/studies/computer-communication/code/66_csma-cd_verify/)로 계산하고 몬테카를로로 확인했다.
[^s11]: 실제 이더넷에서 백오프는 잼을 보낸 뒤부터 세지만, 모형은 충돌과 잼을 한 칸으로 묶어 단순하게 했다. [66_csma-cd_impl.py](/Hongs_Blog/studies/computer-communication/code/66_csma-cd_impl/)의 추적 3과 같다.
[^s12]: 100 Mbps 이더넷(100BASE-T)의 허브 네트워크 지름이 약 200 m라는 값은 IEEE 802.3u의 반복기 규칙에서 나온 근사치다[확인필요].
[^s13]: Peterson & Davie 2.6~2.7절에 따른다. 무선 랜은 같은 장의 뒤에서 다룬다.
{% endraw %}
