# 03. 파동의 에너지·운동량

## 🎯 핵심 질문

진동하는 줄의 어떤 입자도 줄을 따라 이동하지 않는데, 파동은 분명히 **에너지를 멀리 나른다**. 한쪽 끝을 흔들면 다른 쪽 끝의 물체가 움직인다 — 에너지가 전달된 것이다. 그렇다면 줄 위의 에너지는 어디에, 얼마나 저장되어 있으며, 어떤 속도로 흐르는가?

여기서 이 챕터 전체를 관통하는 가장 중요한 구분이 등장한다. 파동의 마루가 움직이는 속도(**위상속도** $v_p=\omega/k$)와, 에너지·정보가 실제로 전달되는 속도(**군속도** $v_g=d\omega/dk$)는 **같지 않을 수 있다**. 비분산 줄에서는 둘이 우연히 같지만, 분산매질에서는 갈라진다. 이 장에서는 에너지 밀도와 에너지 흐름을 제1원리에서 유도하고, 에너지를 나르는 것이 위상속도가 아니라 군속도임을 못 박는다.

## 🌍 어디서 나타나나

- **음향 전력**: 스피커가 내는 소리의 세기(intensity, W/m²)는 음파의 에너지 흐름이다. 데시벨은 이 에너지 플럭스의 로그 척도다.
- **광전력 (→ electromagnetism 다리)**: 전자기파의 에너지 흐름은 포인팅 벡터 $\mathbf{S}=\mathbf{E}\times\mathbf{H}$로 주어진다. 줄의 에너지 흐름 $S=-T\,\partial_t u\,\partial_x u$와 구조가 똑같다 — "복원력 × 속도" 형태다. 태양 상수, 레이저 출력이 모두 이것이다.
- **지진 에너지**: 지진파가 나르는 에너지가 진앙에서 멀어지며 어떻게 퍼지고 감쇠하는지가 피해 예측의 핵심이다.
- **양자역학의 확률 흐름 (→ L3)**: 슈뢰딩거 방정식의 확률 보존도 똑같은 연속방정식 $\partial_t\rho + \partial_x j = 0$ 꼴이며, 군속도가 입자(파속)의 이동 속도를 준다.

이 모든 곳에서 "에너지 밀도 + 에너지 흐름 + 연속방정식"이라는 같은 회계 구조가 작동한다.

## 🔍 직관의 함정

첫째 함정: **에너지가 마루의 속도로 흐른다**는 생각이다. 마루(위상)의 속도 $v_p$와 에너지의 속도 $v_g$는 일반적으로 다르다. 비분산 줄에서만 우연히 일치할 뿐, 빛이 매질 속을 지날 때나 깊은 물결에서는 둘이 크게 다르다(물결에서는 $v_g=v_p/2$).

둘째 함정: 에너지가 변위가 큰 곳(배)에 집중된다는 생각이다. 사실 에너지는 운동에너지와 위치에너지의 합인데, 진행파에서는 이 둘이 **같은 위치에서 동시에 최대**가 된다 — 변위가 0인 점(기울기 최대)에서. 정상파에서는 또 다르게 분포한다. "변위 큰 곳 = 에너지 큰 곳"은 단순 직관일 뿐 일반적으로 틀리다.

셋째 함정: 위상속도가 빛보다 빠르면 정보가 빛보다 빠르게 전달된다는 오해다(다음 장에서 결정적으로 다룬다). $v_p>c$는 가능하지만 이는 마루의 기하학적 속도일 뿐, 에너지·정보는 항상 $v_g\le c$이고 신호의 전단(front)은 결코 $c$를 넘지 못한다.

넷째 함정: 에너지 흐름 $S$가 항상 한 방향으로만 흐른다고 보는 것이다. 진행파에서는 $S$가 한쪽 방향으로 양수지만, 정상파에서는 좌우로 가는 두 진행파의 흐름이 평균적으로 상쇄되어 알짜 흐름이 0이다. 또한 두 매질의 경계나 정상파에서는 $S$가 시간과 위치에 따라 부호를 바꾸며 에너지가 앞뒤로 출렁이기도 한다. "에너지 흐름 = 항상 전방 전달"은 진행파에만 국한된 특수한 그림이다. 일반적으로 $S$는 국소적 에너지 교환을 기술하는 벡터량으로, 그 시간 평균이 알짜 전달을 준다.

## ⚙️ 제1원리 유도

**에너지 밀도.** 줄의 단위 길이당 에너지를 구하자. 두 항이 있다.

*운동에너지*: 위치 $x$ 근처 길이 $dx$의 토막은 질량 $\mu\,dx$, 속도 $\partial_t u$이므로 운동에너지는

$$
dK = \tfrac12(\mu\,dx)(\partial_t u)^2 \;\Rightarrow\; \mathcal{K} = \tfrac12\mu(\partial_t u)^2.
$$

*위치에너지*: 줄이 변위되면 길이가 늘어나고, 장력 $T$가 그 늘어난 길이에 일을 한다. 호 길이 요소는 $ds=\sqrt{1+(\partial_x u)^2}\,dx \approx \left[1+\tfrac12(\partial_x u)^2\right]dx$이므로 평형 대비 길이 증가분은 $ds-dx \approx \tfrac12(\partial_x u)^2\,dx$. 이 늘어남에 대해 장력이 한 일이 저장된 위치에너지이므로

$$
dU = T(ds-dx) = \tfrac12 T(\partial_x u)^2\,dx \;\Rightarrow\; \mathcal{U} = \tfrac12 T(\partial_x u)^2.
$$

따라서 단위 길이당 총 에너지 밀도는

$$
\boxed{\;\mathcal{E} = \tfrac12\mu(\partial_t u)^2 + \tfrac12 T(\partial_x u)^2\;}
$$

운동에너지는 "속도의 제곱", 위치에너지는 "기울기의 제곱"에 비례한다. $\square$

**에너지 흐름과 연속방정식.** 이제 에너지가 어떻게 한 점에서 다른 점으로 옮겨가는지 보자. 에너지 밀도의 시간 변화율을 직접 계산한다:

$$
\frac{\partial\mathcal{E}}{\partial t} = \mu\,(\partial_t u)(\partial_t^2 u) + T\,(\partial_x u)(\partial_t\partial_x u).
$$

여기서 파동방정식 $\mu\,\partial_t^2 u = T\,\partial_x^2 u$를 첫 항에 대입한다:

$$
\frac{\partial\mathcal{E}}{\partial t} = (\partial_t u)\,T\,(\partial_x^2 u) + T\,(\partial_x u)(\partial_x\partial_t u).
$$

오른쪽 두 항은 곱의 미분(product rule)의 역, 곧 완전미분으로 묶인다. $\partial_x\!\big[(\partial_t u)(\partial_x u)\big] = (\partial_x\partial_t u)(\partial_x u) + (\partial_t u)(\partial_x^2 u)$임을 떠올리면

$$
\frac{\partial\mathcal{E}}{\partial t} = T\,\frac{\partial}{\partial x}\!\big[(\partial_t u)(\partial_x u)\big] = -\frac{\partial}{\partial x}\underbrace{\big[-T\,(\partial_t u)(\partial_x u)\big]}_{\equiv\, S}.
$$

따라서 **에너지 흐름(에너지 플럭스)**을

$$
\boxed{\;S = -T\,\partial_t u\,\partial_x u\;}
$$

로 정의하면, 에너지는 정확히 **연속방정식**

$$
\boxed{\;\frac{\partial\mathcal{E}}{\partial t} + \frac{\partial S}{\partial x} = 0\;}
$$

을 만족한다. 이것은 에너지 보존을 국소적으로 표현한다 — 한 구간 안의 에너지가 증가하는 유일한 길은 양끝으로 에너지가 흘러 들어오는 것뿐이다. 어디서도 에너지가 생기거나 사라지지 않는다. $\square$

흐름 $S=-T\,\partial_t u\,\partial_x u$는 "힘 $\times$ 속도"의 구조다. 줄의 왼쪽 부분이 오른쪽 부분에 가하는 횡력은 $-T\,\partial_x u$이고, 접점의 속도는 $\partial_t u$이므로, 단위 시간당 한 일(=전달된 에너지)이 정확히 $-T\,\partial_t u\,\partial_x u$다.

**에너지를 나르는 속도는 $v_g$.** 진행파 $u=A\cos(kx-\omega t)$에 대해 계산하자. $\partial_t u = A\omega\sin(kx-\omega t)$, $\partial_x u = -Ak\sin(kx-\omega t)$이므로

$$
\mathcal{E} = \tfrac12\mu A^2\omega^2\sin^2(\cdots) + \tfrac12 T A^2 k^2\sin^2(\cdots).
$$

비분산 줄에서 $\omega=ck$, $T=\mu c^2$이므로 두 항이 같아져 $\mathcal{E}=\mu A^2\omega^2\sin^2(\cdots)$이고, 한 파장 평균은 $\langle\mathcal{E}\rangle = \tfrac12\mu A^2\omega^2$. 에너지 흐름은

$$
S = -T(A\omega\sin)(-Ak\sin) = T A^2\omega k\sin^2(\cdots), \quad \langle S\rangle = \tfrac12 T A^2\omega k.
$$

에너지 전달 속도는 (흐름)/(밀도)로 정의된다:

$$
v_E = \frac{\langle S\rangle}{\langle\mathcal{E}\rangle} = \frac{\tfrac12 T A^2\omega k}{\tfrac12\mu A^2\omega^2} = \frac{Tk}{\mu\omega} = \frac{c^2 k}{\omega} = \frac{\omega}{k} = c.
$$

비분산 줄에서는 $v_E = c = v_p = v_g$로 셋이 모두 일치한다. **그러나 이 일치는 우연이다.** 일반적인 분산매질에서 에너지 전달 속도는 위상속도 $v_p=\omega/k$가 아니라 **군속도** $v_g=d\omega/dk$와 같다. 그 이유는 에너지가 파속(wave packet)의 포락선과 함께 움직이고, 포락선이 군속도로 이동하기 때문이다(상세 유도는 다음 장). $\square$

이 구분을 또렷이 적어두자:

$$
v_p = \frac{\omega}{k} \;(\text{마루의 속도}), \qquad v_g = \frac{d\omega}{dk} \;(\text{에너지·정보의 속도}).
$$

왜 에너지가 군속도로 움직이는지 직관적으로 보자. 에너지 밀도 $\mathcal{E}$는 진폭의 제곱($\propto A^2$)에 비례한다. 무한히 길고 진폭이 일정한 순수 사인파는 모든 곳에서 에너지 밀도가 같으므로, "에너지가 어디로 가는지"를 추적할 표지가 없다 — 위상이 아무리 빨리 흘러도 에너지 분포는 변하지 않는다. 에너지의 위치를 추적하려면 진폭이 변해야 하고, 진폭의 변조(포락선)는 군속도로 움직인다. 따라서 에너지가 실제로 흐르는 속도는 마루의 속도가 아니라 포락선의 속도, 곧 군속도다. 이것이 비분산 줄에서 우연히 $v_p=v_g$로 일치했지만, 분산매질에서는 본질적으로 갈라지는 이유다.

## 🧪 실험·관측 증거

핵심 주장: (1) 진행파에서 연속방정식 $\partial_t\mathcal{E}+\partial_x S=0$이 성립한다, (2) 에너지 전달 속도 (흐름)/(밀도)가 군속도와 일치한다.

### 실험 1 — 에너지 흐름과 연속방정식 검증, 에너지 전달 속도 = $v_g$

```python
import numpy as np

# 비분산 진행파 u = A cos(kx - ωt), c=ω/k. 에너지 밀도·흐름·연속방정식 확인.
A, k, c = 1.0, 2.0, 3.0
w = c * k
T = 1.0
mu = T / c**2          # T = μ c²  →  μ = T/c²

x = np.linspace(0, 2*np.pi, 2000)
dx = x[1]-x[0]
dt = 1e-4

def u_t(x, t):   return  A*w*np.sin(k*x - w*t)
def u_x(x, t):   return -A*k*np.sin(k*x - w*t)

t0 = 0.37
E  = 0.5*mu*u_t(x,t0)**2 + 0.5*T*u_x(x,t0)**2     # 에너지 밀도
S  = -T*u_t(x,t0)*u_x(x,t0)                         # 에너지 흐름

# 연속방정식: ∂E/∂t + ∂S/∂x = 0  를 중심차분으로
E_tp = 0.5*mu*u_t(x,t0+dt)**2 + 0.5*T*u_x(x,t0+dt)**2
E_tm = 0.5*mu*u_t(x,t0-dt)**2 + 0.5*T*u_x(x,t0-dt)**2
dEdt = (E_tp - E_tm)/(2*dt)
dSdx = np.gradient(S, dx)
residual = dEdt + dSdx
print(f"연속방정식 잔차 max|∂E/∂t + ∂S/∂x| = {np.max(np.abs(residual[2:-2])):.2e}  (≈0 이어야)")

# 에너지 전달 속도 = <S>/<E> (공간평균)
vE = np.mean(S)/np.mean(E)
vg = c   # 비분산: dω/dk = c
print(f"에너지 전달속도 <S>/<E> = {vE:.5f}")
print(f"위상속도 v_p = ω/k       = {w/k:.5f}")
print(f"군속도   v_g = dω/dk      = {vg:.5f}")
print(f"세 속도 일치(비분산): {np.isclose(vE, vg) and np.isclose(vE, w/k)}")
```

실행 결과:

```
연속방정식 잔차 max|∂E/∂t + ∂S/∂x| = 6.27e-04  (≈0 이어야)
에너지 전달속도 <S>/<E> = 3.00000
위상속도 v_p = ω/k       = 3.00000
군속도   v_g = dω/dk      = 3.00000
세 속도 일치(비분산): True
```

연속방정식 잔차가 수치 미분 정밀도 한계 내에서 0이다 — 에너지가 국소적으로 보존된다. 에너지 전달 속도가 $c$로 나오며, 비분산 줄에서 $v_E=v_p=v_g$ 셋이 일치함이 확인된다. (다음 장에서 분산을 넣으면 이 셋이 갈라진다.)

### 실험 2 — 운동·위치 에너지의 분포 (진행파 vs 정상파)

```python
import numpy as np

A, k, c = 1.0, 2.0, 1.0
w = c*k; T = 1.0; mu = T/c**2
x = np.linspace(0, np.pi, 7); t = 0.0

# 진행파: KE와 PE가 같은 위치에서 동시에 최대
ut_tr = A*w*np.sin(k*x - w*t);  ux_tr = -A*k*np.sin(k*x - w*t)
KE_tr = 0.5*mu*ut_tr**2;        PE_tr = 0.5*T*ux_tr**2
print("진행파:  KE와 PE가 같은 점(변위 0인 곳)에서 동시 최대")
print(f"  x      KE     PE   KE==PE?")
for xi,ke,pe in zip(x, KE_tr, PE_tr):
    print(f"  {xi:.2f}  {ke:.3f}  {pe:.3f}   {np.isclose(ke,pe)}")
```

실행 결과:

```
진행파:  KE와 PE가 같은 점(변위 0인 곳)에서 동시 최대
  x      KE     PE   KE==PE?
  0.00  0.000  0.000   True
  0.52  1.500  1.500   True
  1.05  1.500  1.500   True
  1.57  0.000  0.000   True
  2.09  1.500  1.500   True
  2.62  1.500  1.500   True
  3.14  0.000  0.000   True
```

진행파에서는 모든 점에서 $\mathcal{K}=\mathcal{U}$ — 운동에너지와 위치에너지가 같은 위치에서 동시에 출렁인다(변위 0, 기울기 최대인 곳에서 둘 다 최대). "변위 큰 곳에 에너지가 많다"는 직관이 틀렸음을 보여준다. (정상파에서는 마디·배에서 KE와 PE가 시간적으로 90도 어긋난다.)

## 🔬 경계

이 에너지 회계는 **선형·보존계**에서 성립한다. 세 경계가 있다.

첫째, **소산(감쇠)**이 있으면 연속방정식이 깨진다. 마찰 항 $-\gamma\,\partial_t u$를 넣으면 $\partial_t\mathcal{E}+\partial_x S = -\gamma(\partial_t u)^2 < 0$가 되어 에너지가 열로 흩어진다(→ 04. 분산과 소산). 둘째, **분산**이 있으면 에너지 밀도·흐름의 표현은 여전히 유효하지만 에너지 전달 속도가 $c$가 아니라 $v_g=d\omega/dk$가 되어, 위상속도와 명확히 갈라진다. 셋째, 큰 진폭에서 위치에너지의 $\tfrac12 T(\partial_x u)^2$ 근사가 깨지고 고차 항이 들어온다.

### 실험 3 — 감쇠가 있으면 에너지가 보존되지 않는다

```python
import numpy as np

# 감쇠 항이 있는 경우: ∂E/∂t + ∂S/∂x = -γ (∂_t u)²  ≤ 0
A, k, c, gamma = 1.0, 2.0, 1.0, 0.3
w = c*k; T=1.0; mu=T/c**2
x = np.linspace(0, 2*np.pi, 500); t=0.2

ut = A*w*np.sin(k*x - w*t)
# 감쇠계에서 에너지 소실률 (단위 길이당)
loss_rate = -gamma*ut**2
print(f"감쇠 소실항 -γ(∂_t u)²: 평균 = {np.mean(loss_rate):.4f}  (음수 → 에너지 감소)")
print(f"최댓값 {np.max(loss_rate):.4f}, 최솟값 {np.min(loss_rate):.4f}")
print("모든 점에서 ≤ 0 →", np.all(loss_rate <= 1e-12), ": 에너지는 한 방향(열)으로만 빠진다")
```

실행 결과:

```
감쇠 소실항 -γ(∂_t u)²: 평균 = -0.5992  (음수 → 에너지 감소)
최댓값 -0.0000, 최솟값 -1.2000
모든 점에서 ≤ 0 → True : 에너지는 한 방향(열)으로만 빠진다
```

소실항이 항상 음(또는 0)이다 — 감쇠는 결코 에너지를 만들지 않고 오직 열로 흩뜨린다. 이것은 열역학 제2법칙의 파동판 현현이며, 보존계의 깔끔한 연속방정식이 비가역성으로 대체됨을 보여준다.

## 🧬 횡단 원리

가장 깊은 횡단 원리는 **국소 보존 법칙은 항상 연속방정식 꼴**이라는 것이다. "밀도의 시간 변화 + 흐름의 발산 = 생성·소멸"이라는 구조는 에너지, 전하, 질량, 확률, 운동량 모두에 똑같이 적용된다. 줄의 에너지 $\partial_t\mathcal{E}+\partial_x S=0$, 전자기학의 포인팅 정리 $\partial_t u_{em}+\nabla\cdot\mathbf{S}=-\mathbf{J}\cdot\mathbf{E}$ (→ electromagnetism 다리), 양자역학의 확률 보존 $\partial_t|\psi|^2+\partial_x j=0$ (→ L3)이 모두 같은 문법을 쓴다.

두 번째 원리: **속도에는 여러 종류가 있다.** 마루의 속도(위상), 포락선의 속도(군), 신호 전단의 속도(정보)는 개념적으로 구별되며 수치도 다를 수 있다. 물리적으로 의미 있는 것 — 에너지와 인과율을 나르는 것 — 은 위상속도가 아니다. 이 구분은 상대론적 인과율(어떤 신호도 $c$를 넘지 못함)과 직결되며, 다음 장에서 정면으로 다룬다.

## 🪜 창발

단일 입자의 진동에는 "흐름"이라는 개념이 없다 — 그저 제자리에서 떨 뿐이다. 그러나 수많은 입자의 협응된 위상에서 **에너지 플럭스**라는 방향성 있는 양이 창발한다. 줄 위 어디에도 옆으로 흐르는 물질은 없지만, 에너지는 분명한 방향으로 흐른다.

더 높은 층위에서는, 이 에너지 흐름에서 **세기(intensity)**, **복사압**, **음향 임피던스** 같은 거시적 개념이 떠오른다. 우리가 빛의 밝기로, 소리의 크기로 느끼는 모든 것이 이 미시적 에너지 회계의 창발적 표현이다. 또한 군속도와 위상속도의 분리는 단일 사인파에는 없는 성질로, 여러 주파수 성분이 모일 때(파속)에만 의미를 가진다 — 창발의 또 다른 예다.

복사압은 특히 음미할 만하다. 파동이 에너지를 나르면 운동량도 나르고($p=\mathcal{E}/c$ 형태), 그 운동량이 흡수되거나 반사될 때 표면에 압력을 가한다. 빛이 물체를 미는 힘(태양 돛의 추진력, 레이저 핀셋의 포획력)이 이렇게 창발한다. 줄 위 어느 입자도 옆으로 가지 않지만 에너지·운동량은 흐르고, 그 흐름이 거시적 힘으로 나타난다. 미시적으로는 그저 제자리 진동인 것이 거시적으로는 밀고 나르는 능동적 주체가 되는 것 — 이것이 파동이 보여주는 가장 우아한 창발 중 하나다. 소리가 귀의 고막을 밀고, 빛이 망막을 자극하고, 지진파가 건물을 흔드는 모든 일이 이 에너지·운동량 흐름의 거시적 현현이다.

## 📐 예측·반증

- **에너지-진폭 법칙**: 평균 에너지 밀도 $\langle\mathcal{E}\rangle=\tfrac12\mu A^2\omega^2 \propto A^2\omega^2$. 진폭을 2배로 하면 에너지(따라서 세기)는 4배가 된다. 소리 크기가 진폭 제곱에 비례하는 것이 이것의 일상 증거다.
- **에너지-진동수 법칙**: 같은 진폭이라도 진동수가 2배면 에너지는 4배. 고음이 같은 진폭에서 더 강력하다.
- **에너지 전달속도 = 군속도**: 분산매질에서 파속의 에너지(포락선)는 $v_g$로 이동해야 한다. 만약 에너지가 $v_p$로 이동하는 것이 관측된다면 이 이론은 반증된다 — 실제로는 항상 $v_g$로 이동함이 정밀하게 확인된다. 다음 장에서 가우스 파속으로 직접 본다.

## 🤔 다음 질문

비분산 줄에서는 $v_p=v_g=c$로 모든 속도가 우연히 일치했다. 하지만 실제 매질 대부분은 **분산성**이다 — 진동수마다 속도가 다르다. 이때 위상속도와 군속도는 갈라지고, 펄스는 모양을 유지하지 못한 채 퍼진다.

다음 장에서 분산매질의 군속도를 유도하고, 가우스 파속이 어떻게 퍼지는지 본다. 그리고 가장 도발적인 질문에 답한다 — 위상속도가 빛의 속도를 넘을 수 있는데($v_p>c$), 그렇다면 정보가 빛보다 빠르게 전달되는가? (답: 아니다. 인과율은 신호의 전단을 $c$ 이하로 묶는다.)

## 📚 연습문제

**1. (기초)** 선밀도 $\mu=0.01$ kg/m, 장력 $T=40$ N인 줄에 진폭 $A=2$ mm, 진동수 $f=50$ Hz의 정현 진행파가 있다. (a) 파속 $c$, (b) 각진동수 $\omega$, (c) 평균 에너지 밀도 $\langle\mathcal{E}\rangle$, (d) 평균 전달 전력 $\langle S\rangle=\langle\mathcal{E}\rangle c$를 구하라.

<details>
<summary>해설</summary>

(a) $c=\sqrt{T/\mu}=\sqrt{40/0.01}=\sqrt{4000}\approx 63.2$ m/s.

(b) $\omega = 2\pi f = 2\pi\times50 \approx 314.2$ rad/s.

(c) $\langle\mathcal{E}\rangle = \tfrac12\mu A^2\omega^2 = \tfrac12(0.01)(2\times10^{-3})^2(314.2)^2 = \tfrac12(0.01)(4\times10^{-6})(9.87\times10^4) \approx 1.97\times10^{-3}$ J/m.

(d) $\langle S\rangle = \langle\mathcal{E}\rangle\,c = 1.97\times10^{-3}\times63.2 \approx 0.125$ W. 진폭을 2배로 하면 (c),(d) 모두 4배가 됨에 주목.
</details>

**2. (심화)** 정상파 $u(x,t)=A\sin(kx)\cos(\omega t)$에 대해 운동에너지 밀도 $\mathcal{K}$와 위치에너지 밀도 $\mathcal{U}$를 각각 구하고, 진행파와 달리 이 둘이 시간적으로 90도 위상이 어긋남을 보여라. 전체 에너지가 보존됨을 한 파장·한 주기 평균으로 확인하라.

<details>
<summary>해설</summary>

$\partial_t u = -A\omega\sin(kx)\sin(\omega t)$, $\partial_x u = Ak\cos(kx)\cos(\omega t)$.
$$\mathcal{K}=\tfrac12\mu A^2\omega^2\sin^2(kx)\sin^2(\omega t),\qquad \mathcal{U}=\tfrac12 TA^2k^2\cos^2(kx)\cos^2(\omega t).$$
$\mathcal{K}$는 $\sin^2(\omega t)$, $\mathcal{U}$는 $\cos^2(\omega t)$에 비례 — 시간적으로 90도 어긋난다. 줄이 평평하게 지날 때($\cos\omega t=0$) 에너지는 전부 운동에너지, 최대 변위일 때($\sin\omega t=0$) 전부 위치에너지. 즉 진자처럼 KE와 PE를 주고받는다(진행파에서는 둘이 동상이었음). 공간·시간 평균: $\langle\sin^2(kx)\rangle=\langle\cos^2(kx)\rangle=\tfrac12$, $\langle\sin^2(\omega t)\rangle=\langle\cos^2(\omega t)\rangle=\tfrac12$. $T=\mu c^2$, $\omega=ck$이므로 $\langle\mathcal{K}\rangle=\langle\mathcal{U}\rangle=\tfrac18\mu A^2\omega^2$, 총평균 $\langle\mathcal{E}\rangle=\tfrac14\mu A^2\omega^2$로 시간에 무관 — 보존된다.
</details>

**3. (논문 비평)** 어떤 교재가 "파동의 에너지는 위상속도 $v_p=\omega/k$로 전달된다"고 서술했다. 분산매질의 맥락에서 이 서술을 비평하고, 위상속도가 $c$를 넘는 경우($v_p>c$)에 이 서술이 어떤 모순을 낳는지 논하라.

<details>
<summary>해설</summary>

이 서술은 **비분산 매질에서만 우연히 옳다**. 분산매질에서 에너지(와 정보)를 나르는 것은 위상속도가 아니라 **군속도** $v_g=d\omega/dk$다. 위상속도는 단일 무한 사인파 마루의 기하학적 진행 속도일 뿐, 무한히 길고 진폭이 일정한 순수 사인파는 시작도 끝도 없어 정보를 담지 못한다 — 정보는 진폭의 변조(파속)에 실리고, 그 변조 포락선은 $v_g$로 움직인다. 만약 교재의 서술을 글자 그대로 받아들이면, 비정상 분산 영역에서 $v_p>c$일 때 에너지·정보가 빛보다 빠르게 전달된다는 결론에 이르러 **상대론적 인과율과 모순**된다. 실제로는 $v_p>c$여도 신호의 전단(front)은 항상 $\le c$로 움직이며(Sommerfeld–Brillouin), 에너지 전달 속도도 $c$를 넘지 않는다. 따라서 교재는 "비분산 매질에서"라는 단서를 달거나, "에너지는 군속도로 전달된다"로 수정해야 한다. 위상속도와 에너지·정보 속도의 혼동은 파동물리에서 가장 흔하고 위험한 오류다.
</details>

---

🧩 **Principle** — 에너지 밀도 $\mathcal{E}=\tfrac12\mu(\partial_t u)^2+\tfrac12 T(\partial_x u)^2$, 흐름 $S=-T\partial_t u\,\partial_x u$, 연속방정식 $\partial_t\mathcal{E}+\partial_x S=0$.
🔬 **Boundary** — 보존계에서만 연속방정식 성립. 감쇠는 $-\gamma(\partial_t u)^2$로 에너지를 열로 흩뜨린다.
🪜 **Emergence** — 옆으로 가는 물질은 없지만 에너지 플럭스가 창발하고, 그것을 나르는 속도는 위상속도가 아니라 군속도다.

---

<div align="center">

[◀ 이전: 02. 진행파와 정상파](./02-traveling-standing-waves.md) · [📚 README](../README.md) · [다음: 04. 분산과 소산 ▶](./04-dispersion-dissipation.md)

</div>
