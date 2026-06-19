# 03. 감쇠 진동

## 🎯 핵심 질문

앞의 두 글은 이상화된 세계 — 마찰 없는 진동 — 를 다뤘다. 그러나 현실의 그네는 결국 멈추고, 종소리는 잦아들며, 자동차 서스펜션은 한 번 출렁이고 가라앉는다. 에너지가 빠져나가기 때문이다. 이 글의 질문은 이렇다.

> 진동에 저항(마찰)이 더해지면 운동방정식은 어떻게 바뀌며, 그 해는 어떤 질적으로 다른 행동들로 갈라지는가? 그리고 "가장 빨리 멈추는" 감쇠는 무엇인가?

저항을 속도에 비례하는 힘 $-b\dot x$로 모형화하면 운동방정식은

$$
\ddot{x} + \gamma\dot{x} + \omega_0^2 x = 0
$$

이 된다. 단 하나의 항 $\gamma\dot x$가 추가됐을 뿐인데, 해의 성격은 **세 개의 전혀 다른 영역** — 저감쇠(여전히 진동), 임계감쇠(진동 직전), 과감쇠(진동 없이 기어감) — 으로 갈라진다. 무엇이 이 갈림을 결정하는가? 그리고 문 닫힘 장치(door closer)나 자동차 서스펜션 설계자가 노리는 "가장 빠른 복귀"는 어느 영역인가? 답은 특성방정식의 판별식 부호에 통째로 들어 있다.

## 🌍 어디서 나타나나

속도 비례 감쇠는 어디에나 있다.

- **자동차 서스펜션**: 댐퍼(쇼크 업소버)가 $-b\dot x$를 제공한다. 노면 충격 후 한 번에 가라앉아야 하므로 임계감쇠 부근으로 설계한다.
- **RLC 회로**: 저항 $R$이 $\dot q$에 비례하는 전압 강하를 만든다. $L\ddot q + R\dot q + q/C = 0$ — 글자만 바꾼 같은 방정식. $\gamma = R/L$.
- **건물·다리의 제진**: 동조질량댐퍼(TMD)가 구조물 진동의 에너지를 흡수한다. 타이베이 101의 거대한 진자추가 그 예.
- **악기**: 종·기타 현의 소리가 잦아드는 시간이 $Q$값(감쇠율의 역수)을 직접 들려준다.
- **측정기기**: 아날로그 계기 바늘이 출렁이지 않고 곧장 눈금에 멈추려면 임계감쇠로 조정한다.
- **원자·광학**: 들뜬 원자가 빛을 내며 에너지를 잃는 자발 방출이 감쇠 진동의 양자 버전이며, 스펙트럼선의 자연 선폭이 $\gamma$를 준다.

## 🔍 직관의 함정

**함정 1: "감쇠가 셀수록 빨리 멈춘다."** 직관적으로 저항을 키울수록 빨리 정지할 것 같다. 그러나 **과감쇠**에서는 저항이 너무 커서 입자가 평형으로 **느릿느릿 기어간다**. 가장 빠른 복귀는 감쇠를 무한정 키운 곳이 아니라 임계감쇠라는 특정 값에서 일어난다. "더 많은 마찰 = 더 빠른 정지"는 거짓이다.

**함정 2: "감쇠가 진동수를 바꾸지 않는다."** 저감쇠에서도 실제 진동수는 $\omega_0$이 아니라 $\omega_d = \sqrt{\omega_0^2 - (\gamma/2)^2}$로 약간 **느려진다**. 마찰이 진동을 끌어당겨 주기를 늘인다. 약한 감쇠에서는 차이가 미미하지만 0은 아니다.

**함정 3: "$Q$값은 진동수와 무관한 별개의 양이다."** $Q = \omega_0/\gamma$는 진동수와 감쇠율의 비다. 같은 $\gamma$라도 진동수가 높으면 $Q$가 크다 — "한 주기 동안 에너지를 얼마나 적게 잃는가"라는 무차원 척도이기 때문이다.

## ⚙️ 제1원리 유도

### 운동방정식 세우기

복원력 $-kx$에 속도 비례 마찰력 $-b\dot x$를 더한다. 뉴턴 제2법칙:

$$
m\ddot{x} = -kx - b\dot x.
$$

$m$으로 나누고 $\omega_0^2 = k/m$, $\gamma = b/m$로 두면

$$
\boxed{\,\ddot{x} + \gamma\dot{x} + \omega_0^2 x = 0\,}.
$$

$\gamma$는 차원이 $[\text{시간}]^{-1}$인 감쇠율(decay rate)이다.

### 특성방정식과 세 영역

선형 상계수 방정식이므로 $x = e^{\lambda t}$를 대입한다.

$$
\lambda^2 + \gamma\lambda + \omega_0^2 = 0
\quad\Longrightarrow\quad
\lambda_\pm = -\frac{\gamma}{2} \pm \sqrt{\frac{\gamma^2}{4} - \omega_0^2}.
$$

근호 안의 부호, 즉 **판별식 $\Delta = \gamma^2 - 4\omega_0^2$** 의 부호가 모든 것을 결정한다. 세 경우로 갈라진다.

**(1) 저감쇠 $\gamma < 2\omega_0$ ($\Delta<0$):** 근이 복소수다. $\omega_d \equiv \sqrt{\omega_0^2 - \gamma^2/4}$로 두면

$$
\lambda_\pm = -\frac{\gamma}{2} \pm i\omega_d,
\qquad
x(t) = A\,e^{-\gamma t/2}\cos(\omega_d t + \varphi).
$$

진동하되 진폭이 포락선 $e^{-\gamma t/2}$로 지수 감쇠한다. 진동수는 $\omega_0$보다 약간 작은 $\omega_d$. $\square$

**(2) 임계감쇠 $\gamma = 2\omega_0$ ($\Delta=0$):** 중근 $\lambda = -\gamma/2 = -\omega_0$. 중근일 때 두 번째 독립해는 $t\,e^{\lambda t}$이므로

$$
x(t) = (A + Bt)\,e^{-\omega_0 t}.
$$

진동 없이, 그러나 **가장 빠르게** 평형으로 복귀한다(아래에서 증명).

**(3) 과감쇠 $\gamma > 2\omega_0$ ($\Delta>0$):** 두 실근이 모두 음수다.

$$
x(t) = A\,e^{\lambda_+ t} + B\,e^{\lambda_- t},
\qquad \lambda_\pm = -\frac{\gamma}{2}\pm\sqrt{\frac{\gamma^2}{4}-\omega_0^2} < 0.
$$

진동 없이 두 지수의 합으로 느리게 가라앉는다. 느린 근 $\lambda_+ = -\frac{\gamma}{2}+\sqrt{\cdots}$이 복귀 속도를 지배하는데, $\gamma$가 클수록 이 느린 근이 **0에 가까워져** 더 느려진다.

### 왜 임계감쇠가 가장 빠른가

복귀 속도는 가장 느린(절댓값이 가장 작은) 근의 크기 $|\mathrm{Re}\,\lambda|$가 지배한다. 이를 $\gamma$의 함수로 보자.

- 저감쇠: 두 근의 실수부가 모두 $-\gamma/2$. $\gamma$를 키우면 $-\gamma/2$가 더 음수가 되어 빨라진다.
- 임계: 실수부 $-\omega_0$. 이것이 $-\gamma/2$의 최대 도달점($\gamma=2\omega_0$).
- 과감쇠: 느린 근 $\lambda_+ = -\frac\gamma2 + \sqrt{\frac{\gamma^2}{4}-\omega_0^2}$. $\gamma\to\infty$이면 $\sqrt{\frac{\gamma^2}4-\omega_0^2}\approx \frac\gamma2 - \frac{\omega_0^2}{\gamma}$이므로 $\lambda_+\approx -\omega_0^2/\gamma \to 0^-$. 즉 느린 근이 0으로 기어가 **복귀가 한없이 느려진다.**

따라서 가장 느린 근의 절댓값 $|\mathrm{Re}\,\lambda_{\rm slow}|$를 $\gamma$의 함수로 그리면, $\gamma=2\omega_0$에서 최댓값 $\omega_0$을 갖는다. **임계감쇠가 가장 빠른 무진동 복귀**다. $\square$

이것이 문 닫힘 장치, 계기 바늘, 서스펜션을 임계감쇠 근처로 맞추는 이유다. 진동하면(저감쇠) 출렁여 불편하고, 너무 세면(과감쇠) 답답하게 느리다.

### $Q$값: 주기당 에너지 손실의 척도

품질 인자(quality factor)를 정의한다.

$$
Q \equiv \frac{\omega_0}{\gamma}.
$$

물리적 의미를 끌어내자. 저감쇠에서 에너지는 진폭의 제곱에 비례하므로 $E(t)\propto e^{-\gamma t}$, 즉 $\dot E = -\gamma E$. 한 진동 주기 $T=2\pi/\omega_d \approx 2\pi/\omega_0$ 동안 잃는 에너지는

$$
\frac{|\Delta E|}{E} \approx \gamma T = \gamma\cdot\frac{2\pi}{\omega_0} = \frac{2\pi}{Q}.
$$

뒤집으면

$$
\boxed{\,Q = 2\pi\,\frac{\text{한 주기에 저장된 에너지}}{\text{한 주기에 손실된 에너지}}\,}.
$$

$Q$가 크다 = 한 바퀴 도는 동안 에너지를 조금만 잃는다 = 오래 울린다. 음차의 $Q\sim10^3$, 수정 진동자 $Q\sim10^5$, 원자시계의 전이 $Q\sim10^{11}$이다. $Q$는 공명의 날카로움도 결정하는데, 이는 다음 글의 주제다 (→ 04).

진폭 포락선의 관점에서, 진폭이 $1/e$로 줄어드는 데 걸리는 시간은 $\tau = 2/\gamma$이고, 그 사이 진동 횟수는 대략 $\omega_d \tau/2\pi \approx Q/\pi$이다 — $Q$는 곧 "꺼지기 전 진동 횟수의 척도"다.

## 🧪 실험·관측 증거

### 실험 1: 세 영역의 해 곡선과 임계감쇠의 최단 복귀

같은 초기 조건($x_0=1$, $v_0=0$)에서 $\gamma$만 바꿔 저감쇠·임계·과감쇠 세 곡선을 비교하고, 복귀 속도를 지배하는 "가장 느린 모드의 감쇠율" $|\mathrm{Re}\,\lambda_{\rm slow}|$를 $\gamma$의 함수로 그려 임계감쇠 $\gamma=2\omega_0$에서 최대(가장 빠른 복귀)임을 확인한다. 또 저감쇠 곡선에 포락선 $e^{-\gamma t/2}$를 겹쳐 그린다.

```python
import numpy as np
from scipy.integrate import solve_ivp
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt

omega0 = 1.0

def solve(gamma, t_end=20, x0=1.0, v0=0.0):
    def rhs(t, y):
        x, v = y
        return [v, -gamma*v - omega0**2 * x]
    t = np.linspace(0, t_end, 4000)
    sol = solve_ivp(rhs, [0, t_end], [x0, v0], t_eval=t, rtol=1e-9, atol=1e-12)
    return sol.t, sol.y[0]

fig, ax = plt.subplots(1, 2, figsize=(13, 4.8))

cases = {"저감쇠 γ=0.4": 0.4, "임계 γ=2ω₀=2.0": 2.0, "과감쇠 γ=5.0": 5.0}
for label, g in cases.items():
    t, x = solve(g)
    ax[0].plot(t, x, label=label)
# 저감쇠 포락선
t, x = solve(0.4)
ax[0].plot(t,  np.exp(-0.4*t/2), "k--", lw=0.8, label="포락선 e^{-γt/2}")
ax[0].plot(t, -np.exp(-0.4*t/2), "k--", lw=0.8)
ax[0].axhline(0, color="gray", lw=0.5)
ax[0].set_xlabel("t"); ax[0].set_ylabel("x(t)")
ax[0].set_title("세 감쇠 영역"); ax[0].legend()

# 가장 느린 모드의 감쇠율 |Re λ_slow| vs γ : 이것이 복귀 속도를 지배한다.
# 클수록 빠르게 복귀한다. 본문 증명대로 γ=2ω₀에서 최댓값 ω₀.
def slow_decay_rate(gamma):
    disc = gamma**2/4 - omega0**2
    if disc < 0:                     # 저감쇠: 두 근의 실수부 모두 -γ/2
        return gamma/2
    else:                            # 임계/과감쇠: 느린 실근
        return gamma/2 - np.sqrt(disc)

gammas = np.linspace(0.2, 8.0, 400)
rates = np.array([slow_decay_rate(g) for g in gammas])
ax[1].plot(gammas, rates)
ax[1].axvline(2*omega0, color="r", ls="--", label="임계 γ=2ω₀")
imax = int(np.argmax(rates))
ax[1].plot(gammas[imax], rates[imax], "ro")
ax[1].set_xlabel("감쇠율 γ"); ax[1].set_ylabel("가장 느린 모드의 감쇠율 |Re λ|")
ax[1].set_title("복귀 속도는 임계감쇠에서 최대"); ax[1].legend()

plt.tight_layout()
plt.savefig("damped.png", dpi=110)
print(f"가장 빠른 복귀: γ ≈ {gammas[imax]:.3f} (이론 임계 γ=2ω₀={2*omega0})")
print(f"  |Re λ_slow| 최댓값 = {rates[imax]:.3f} (이론 ω₀={omega0})")
print(f"  저감쇠 γ=0.4: 감쇠율 {slow_decay_rate(0.4):.3f} (느림)")
print(f"  과감쇠 γ=5.0: 감쇠율 {slow_decay_rate(5.0):.3f} (느림)")
print("그림 저장: damped.png")
```

기대 결과: 저감쇠 곡선은 출렁이며 포락선 $e^{-\gamma t/2}$ 안에 갇혀 잦아들고, 과감쇠 곡선은 진동 없이 느리게 기어 내려온다. 가장 느린 모드의 감쇠율은 $\gamma=2\omega_0$에서 정확히 최댓값 $\omega_0$을 찍고 양옆으로 떨어진다 — 저감쇠 쪽은 $\gamma/2$가 작아서, 과감쇠 쪽은 느린 실근 $\lambda_+\to0$ 때문에 둘 다 복귀가 느리다. 이것이 본문의 "임계감쇠가 가장 빠른 무진동 복귀"라는 증명의 직접 확인이다. (실용적 "정착 시간"은 미세한 오버슈트 허용 때문에 최소점이 임계보다 약간 저감쇠 쪽에 놓일 수 있는데, 이는 감쇠율 최대 조건의 잘 알려진 변형이다.)

## 🔬 경계

이 분석의 가정과 경계를 분명히 하자.

- **선형 감쇠 가정**: $-b\dot x$는 저속 유체 마찰(스토크스 항력)의 근사다. 고속에서는 항력이 $\propto \dot x^2$가 되고, 마른 마찰(쿨롱 마찰)은 $\propto \mathrm{sgn}(\dot x)$로 진폭이 선형으로 줄어든다(지수가 아님). 이런 비선형 감쇠는 다른 해를 준다.
- **여전히 선형 방정식**: 감쇠가 추가돼도 복원력은 선형($\propto x$)이므로 방정식 자체는 선형이고 중첩이 성립한다. 비선형 복원력이 더해지면 이야기가 달라진다 (→ 05).
- **에너지 산일**: 감쇠계는 보존계가 아니므로 위상공간 궤도가 닫히지 않고 원점으로 감기는 나선(저감쇠) 또는 직접 수렴하는 곡선(과감쇠)이 된다. 02의 닫힌 타원은 $\gamma\to0$ 극한일 뿐이다.
- **양자 한계**: 단일 원자의 자발 방출은 고전적 $-b\dot x$가 아니라 진공 요동과의 결합에서 나온다. 그래도 선폭이 $\gamma$로 나타나는 형식적 유사성은 유지된다.

## 🧬 횡단 원리

감쇠 진동의 횡단 원리는 **고윳값의 실수부가 안정성과 시간 척도를 지배한다**는 것이다. $x\sim e^{\lambda t}$에서 $\mathrm{Re}\,\lambda<0$이면 감쇠, $\mathrm{Im}\,\lambda$가 진동을 준다. 이 구조는 도처에 있다.

- **선형 안정성 분석**: 임의의 동역학계를 고정점 근처에서 선형화하면 야코비 행렬의 고윳값이 나오고, 그 실수부 부호가 안정/불안정을, 허수부가 진동/단조 복귀를 결정한다. 감쇠 진동자는 그 가장 단순한 2차원 예다.
- **제어공학**: 극점(pole)의 위치가 응답 속도와 오버슈트를 결정한다. 임계감쇠는 "복소 극점이 실축에서 만나는" 설계점이다.
- **소산과 변동**: 감쇠율 $\gamma$는 변동-소산 정리(fluctuation-dissipation)를 통해 열적 요동과 묶인다 — 마찰이 있으면 반드시 열잡음도 있다(브라운 운동).

핵심: **단 하나의 무차원 수 $Q=\omega_0/\gamma$가 진동자의 운명을 요약한다.** $Q\gg1$이면 잘 울리는 진동자, $Q\sim1$이면 한 번 출렁이고 마는 댐퍼다 (→ L1 universality).

## 🪜 창발

감쇠가 다음 층에서 무엇을 낳는가.

- **감쇠 + 강제 → 공명 폭.** 자유 감쇠율 $\gamma$는 강제진동에서 공명 봉우리의 폭이 된다. $Q$가 클수록 공명이 날카롭다 (→ 04). 같은 $\gamma$가 "꺼지는 시간"과 "공명 폭"을 동시에 지배하는 것은 시간-주파수 쌍대성의 한 얼굴이다.
- **여러 감쇠 모드 → 스펙트럼 선폭.** 다자유도·연속계에서 각 모드가 자기 $\gamma$로 감쇠하면, 분광선의 자연 선폭이 그 모드의 수명을 직접 보여 준다.
- **능동 감쇠 → 동조질량댐퍼.** 거시 구조물에서 의도적으로 $\gamma$를 키운 보조 진동자를 달면 주 구조물의 위험한 진동을 잡는다(타이베이 101, 밀레니엄 브리지의 사후 보강).

검증: 공명 봉우리의 반치폭(FWHM)이 $\approx\gamma$임을 측정하고(→ 04), 자유 감쇠의 $1/e$ 시간 $\tau=2/\gamma$와 일관됨을 확인한다.

## 📐 예측·반증

**정량적 예측.** (1) 저감쇠 진동수는 $\omega_d=\sqrt{\omega_0^2-\gamma^2/4}$로 $\omega_0$보다 작다. (2) 진폭 포락선은 정확히 $e^{-\gamma t/2}$. (3) 임계감쇠 $\gamma=2\omega_0$에서 정착 시간이 최소. (4) 연속한 진동 봉우리 진폭의 비(로그 감쇠율) $\ln(x_n/x_{n+1}) = \gamma T_d/2 = \pi\gamma/\omega_d$로 일정.

**반증 조건.** 만약 진폭이 지수가 아니라 **선형**으로 줄어들면, 감쇠가 속도 비례($-b\dot x$)가 아니라 마른 마찰(쿨롱)이다. 만약 연속 봉우리의 로그 감쇠율이 일정하지 않고 진폭에 의존하면, 감쇠가 비선형($\propto\dot x^2$ 등)이다. 만약 감쇠를 키워도 진동수가 변하지 않으면, 모형의 $\omega_d=\sqrt{\omega_0^2-\gamma^2/4}$ 관계가 깨진 것 — 측정 정밀도를 점검하라.

**검증 실험.** RLC 회로에서 $R$을 바꿔 가며 방전 파형을 오실로스코프로 본다. $R<2\sqrt{L/C}$이면 감쇠 진동, $R=2\sqrt{L/C}$이면 임계, $R>$이면 과감쇠 — 임계 저항 $R_c=2\sqrt{L/C}$($=2L\omega_0$) 예측이 직접 확인된다. 로그 감쇠율로 측정한 $\gamma$가 $R/L$과 일치하는지도 검산한다.

## 🤔 다음 질문

- 자유 감쇠율 $\gamma$는 외부에서 주기적으로 흔들 때 공명 봉우리의 폭으로 다시 나타난다. 어떻게? (→ 04. 강제진동과 공명)
- 감쇠가 있는데도 정상상태 진동이 유지되려면 에너지를 누가 공급하는가? (→ 04)
- 복원력까지 비선형이면 감쇠 + 비선형 + 강제의 조합은 무엇을 낳는가? (→ 05, → chaos)
- 양자 수준에서 "감쇠"는 무엇이며 자발 방출의 선폭은 어떻게 나오는가? (→ L2)

## 📚 연습문제

<details>
<summary><b>[기초]</b> $\omega_0 = 10\,\mathrm{rad/s}$, $Q=50$인 진동자가 있다. 감쇠율 $\gamma$와 진폭이 $1/e$로 줄어드는 데 걸리는 시간, 그동안의 진동 횟수를 구하라.</summary>

$Q=\omega_0/\gamma \Rightarrow \gamma = \omega_0/Q = 10/50 = 0.2\,\mathrm{s}^{-1}$.

진폭 포락선은 $e^{-\gamma t/2}$이므로 $1/e$가 되는 시간은 $\gamma t/2 = 1 \Rightarrow t = 2/\gamma = 10\,\mathrm{s}$.

진동수 $\omega_d \approx \omega_0 = 10\,\mathrm{rad/s}$이므로 주기 $T=2\pi/10\approx0.628\,\mathrm{s}$. 그동안 진동 횟수 $\approx 10/0.628 \approx 15.9 \approx Q/\pi = 50/\pi \approx 15.9$.

$Q$는 "꺼지기 전 약 $Q/\pi$번 진동한다"는 직관을 준다. $\square$

</details>

<details>
<summary><b>[심화]</b> 임계감쇠 $x(t)=(A+Bt)e^{-\omega_0 t}$가 초기조건 $x(0)=x_0$, $\dot x(0)=0$에서 오버슈트 없이 단조 감소함을 보여라.</summary>

$x(0)=A=x_0$. $\dot x = Be^{-\omega_0 t} - \omega_0(A+Bt)e^{-\omega_0 t} = (B-\omega_0 A - \omega_0 B t)e^{-\omega_0 t}$.

$\dot x(0)=B-\omega_0 A = 0 \Rightarrow B=\omega_0 x_0$. 따라서

$$
x(t) = x_0(1+\omega_0 t)e^{-\omega_0 t}, \qquad \dot x(t) = -x_0\,\omega_0^2\, t\, e^{-\omega_0 t}.
$$

$t>0$에서 $\dot x<0$(단, $x_0>0$ 가정)이고 $x_0>0$이면 $x(t)>0$이 항상 성립한다($1+\omega_0 t>0$, 지수>0). 즉 평형($x=0$)을 가로지르지 않고 단조로 0에 수렴한다 — **오버슈트가 없다.** 이것이 계기 바늘이 출렁이지 않는 이유다. $\square$

</details>

<details>
<summary><b>[논문 비평]</b> "서스펜션은 감쇠가 강할수록 승차감이 좋다"라는 광고 주장을 평가하라.</summary>

이 주장은 임계감쇠를 넘어서면 거짓이 된다. 본문의 결과에 따라 정착 시간은 임계감쇠 $\gamma=2\omega_0$에서 최소이며, 그 이상 감쇠를 키우면(과감쇠) 느린 근 $\lambda_+\approx-\omega_0^2/\gamma\to0$ 때문에 차체가 충격 후 **느리게 가라앉아** 오히려 둔하고 불편해진다.

실제 서스펜션은 보통 **약간 저감쇠**($\zeta=\gamma/2\omega_0 \approx 0.2$–$0.4$)로 튜닝한다. 임계보다 약간 부드럽게 해 노면 추종성과 승차감의 절충을 얻기 때문이다. 너무 저감쇠면 출렁이고($\zeta$ 작음), 너무 과감쇠면 단단하고 둔하다.

비판적 결론: "강할수록 좋다"는 단조 관계가 아니라 **최적값이 존재하는 비단조 관계**다. 광고는 마치 더 많은 감쇠가 항상 더 좋다는 인상을 주지만, 물리는 최적점($\zeta\sim$임계 부근)을 넘어서면 성능이 다시 나빠진다고 말한다. 올바른 주장은 "적절히 조율된 감쇠가 좋다"이다. $\square$

</details>

---

🧩 **Principle** — 속도 비례 마찰 $-b\dot x$를 더하면 여전히 선형인 방정식 $\ddot x+\gamma\dot x+\omega_0^2 x=0$이 되고, 특성방정식 판별식 $\gamma^2-4\omega_0^2$의 부호가 저감쇠·임계·과감쇠를 가른다. 임계감쇠가 최단 무진동 복귀, $Q=\omega_0/\gamma$가 주기당 에너지 손실을 요약한다 (→ L0 approximation).

🔬 **Boundary** — 선형 감쇠 $-b\dot x$ 가정은 고속 항력($\propto\dot x^2$)이나 마른 마찰($\propto\mathrm{sgn}\dot x$)에서 깨지며, 복원력까지 비선형이면 중첩과 단순 지수 감쇠가 무너진다 (→ 05).

🪜 **Emergence** — 자유 감쇠율 $\gamma$가 강제진동에서 공명 봉우리 폭으로, 연속계에서 스펙트럼 선폭으로 재등장하고, 능동 감쇠는 동조질량댐퍼를 낳는다. 검증: 공명 FWHM$\approx\gamma$, 로그 감쇠율, RLC 임계저항 $2\sqrt{L/C}$.

---

<div align="center">

[◀ 이전: 02. 조화진동자의 해부](./02-anatomy-of-oscillator.md) · [📚 README](../README.md) · [다음: 04. 강제진동과 공명 ▶](./04-driven-resonance.md)

</div>
