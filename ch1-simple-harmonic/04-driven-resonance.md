# 04. 강제진동과 공명

## 🎯 핵심 질문

감쇠 진동자는 결국 멈춘다. 그런데 외부에서 주기적으로 밀어 주면 어떻게 될까? 흥미롭게도 진동자는 미는 진동수 대부분에 시큰둥하다가, **특정 진동수에서 갑자기 격렬하게 반응**한다. 그네를 아무렇게나 밀면 별 효과가 없지만 박자를 맞추면 점점 높이 올라가는 그 경험 — 공명(resonance)이다. 이 글의 질문은 이렇다.

> 감쇠 진동자를 진동수 $\omega$로 주기적으로 강제할 때, 정상상태 진동의 진폭 $A(\omega)$와 위상 $\phi(\omega)$는 어떻게 결정되며, 왜 특정 진동수 근처에서 진폭이 폭발하고 위상이 $0$에서 $\pi$로 뒤집히는가?

운동방정식은 감쇠 방정식에 강제항을 더한 것이다.

$$
\ddot{x} + \gamma\dot{x} + \omega_0^2 x = \frac{F_0}{m}\cos\omega t.
$$

이 글에서 우리는 (1) 전체 운동이 **과도(transient) + 정상상태(steady-state)** 로 분해됨을 보이고, (2) 정상상태 진폭과 위상을 유도하며, (3) 공명 봉우리의 폭이 자유 감쇠율 $\gamma$로 결정됨 — 즉 앞 글의 $\gamma$가 여기서 다시 나타남 — 을 본다. 공명은 타코마 다리를 무너뜨리고, 라디오를 동조시키고, MRI를 가능케 하는 같은 현상이다.

## 🌍 어디서 나타나나

공명은 선택성(selectivity)이 필요한 모든 곳에 있다.

- **라디오·통신**: LC 회로의 공명 진동수를 방송국에 맞춰 동조. $Q$가 높을수록 선국이 날카롭다.
- **악기**: 현·관·몸통의 공명이 특정 배음을 키워 음색을 만든다.
- **MRI / NMR**: 핵 스핀의 세차 진동수에 맞춘 RF 펄스 — 핵자기공명. 의료영상의 토대.
- **구조 붕괴**: 타코마 내로스 다리(1940), 병사들의 발맞춤이 다리를 흔든 사례 — 강제 진동수가 구조 공명에 가까우면 위험.
- **분자 분광학**: 적외선 흡수가 분자 진동의 공명 진동수에서 일어남(→ 01과 연결).
- **시계·발진기**: 수정 진동자에 에너지를 공급해 정상상태 진동을 유지 — 강제 진동의 가장 유용한 응용.

## 🔍 직관의 함정

**함정 1: "공명은 강제 진동수가 고유진동수와 정확히 같을 때 최대다."** 거의 맞지만 정확히는 아니다. 감쇠가 있으면 진폭 최대는 $\omega_0$이 아니라 약간 낮은 $\omega_{\rm res}=\sqrt{\omega_0^2-\gamma^2/2}$에서 일어난다. 약한 감쇠에서는 차이가 무시할 만하지만 0은 아니다. 또 "무엇이 최대인가"(진폭 vs 속도 진폭 vs 에너지 흡수)에 따라 봉우리 위치가 미묘하게 다르다.

**함정 2: "공명에서 진폭은 무한대로 커진다."** 감쇠가 **없을 때만** 그렇다($\gamma=0$이면 $\omega=\omega_0$에서 발산). 실제로는 항상 감쇠가 있어 진폭이 유한한 봉우리($A_{\max}\approx F_0/(m\gamma\omega_0)$)에 머문다. 감쇠가 공명의 천장을 정한다.

**함정 3: "공명에서 강제력과 진동이 같은 위상으로 움직인다."** 정반대다. 정확한 공명($\omega=\omega_0$)에서 변위는 강제력보다 위상이 정확히 $\pi/2$(90°) **뒤진다**. 이 90° 지연이야말로 강제력이 매 순간 속도와 같은 방향으로 작용해 에너지를 가장 효율적으로 퍼붓는 조건이다.

## ⚙️ 제1원리 유도

### 과도 + 정상상태 분해

방정식은 비동차 선형 미분방정식이다. 일반해는 동차해(자유 감쇠 진동, 03에서 구함)와 특수해(강제에 동조된 진동)의 합이다.

$$
x(t) = \underbrace{x_h(t)}_{\text{과도}} + \underbrace{x_p(t)}_{\text{정상상태}}.
$$

동차해 $x_h$는 $e^{-\gamma t/2}$로 지수 감쇠하므로 충분한 시간 후 사라진다 — 이것이 **과도(transient)** 다. 남는 것은 강제 진동수 $\omega$로 진동하는 **정상상태(steady-state)** $x_p$다. 초기 조건은 과도에만 영향을 주고, 오랜 시간 후의 행동은 강제력만이 결정한다.

### 복소 페이저로 정상상태 구하기

정상상태에서는 강제 진동수로 진동하므로 복소 표현이 위력을 발휘한다. 강제항을 $\frac{F_0}{m}e^{i\omega t}$로 복소화하고 (마지막에 실수부) 정상해를 $x_p = \mathrm{Re}(\tilde{x}\,e^{i\omega t})$로 가정한다. $\dot x_p \to i\omega\tilde x$, $\ddot x_p\to -\omega^2\tilde x$이므로

$$
\left(-\omega^2 + i\gamma\omega + \omega_0^2\right)\tilde{x}\,e^{i\omega t} = \frac{F_0}{m}e^{i\omega t}.
$$

미분방정식이 **대수방정식**으로 바뀌었다(02에서 예고한 페이저의 힘). 풀면

$$
\tilde{x} = \frac{F_0/m}{(\omega_0^2-\omega^2) + i\gamma\omega}.
$$

### 진폭과 위상

복소 진폭 $\tilde x = A e^{-i\phi}$의 크기와 편각을 읽는다. 분모의 크기와 편각으로부터

$$
\boxed{\,A(\omega) = \frac{F_0/m}{\sqrt{(\omega_0^2-\omega^2)^2 + (\gamma\omega)^2}}\,}
$$

$$
\boxed{\,\phi(\omega) = \arctan\frac{\gamma\omega}{\omega_0^2-\omega^2}\,}
$$

이고 정상상태 운동은 $x_p(t) = A(\omega)\cos(\omega t - \phi)$이다. $\phi$는 변위가 강제력보다 **뒤지는** 위상이다. $\square$

### 진폭 봉우리

$A(\omega)$의 분모 $D(\omega) = (\omega_0^2-\omega^2)^2 + \gamma^2\omega^2$를 최소화하면 진폭 최대가 된다. $\frac{dD}{d(\omega^2)} = -2(\omega_0^2-\omega^2)+\gamma^2 = 0$에서

$$
\omega_{\rm res}^2 = \omega_0^2 - \frac{\gamma^2}{2}.
$$

약한 감쇠($\gamma\ll\omega_0$)에서는 $\omega_{\rm res}\approx\omega_0$이고 봉우리 높이는

$$
A_{\max} \approx \frac{F_0/m}{\gamma\omega_0} = \frac{F_0}{m\omega_0^2}\cdot Q = (\text{정적 변위})\times Q.
$$

**공명 진폭은 정적(DC) 변위의 $Q$배까지 증폭된다.** $Q=\omega_0/\gamma$가 클수록 봉우리가 높다. $\gamma\to0$이면 $A_{\max}\to\infty$ — 무감쇠 공명의 발산.

### 봉우리 폭 ≈ γ

봉우리의 날카로움을 보자. $\omega\approx\omega_0$ 근처에서 $\omega_0^2-\omega^2 = (\omega_0-\omega)(\omega_0+\omega)\approx 2\omega_0(\omega_0-\omega)$로 근사하면, 강제 진동자가 흡수하는 에너지(또는 $A^2$)는 $\omega_0$ 둘레에서 **로런츠 곡선** 모양이 되고 그 반치폭(FWHM)은

$$
\Delta\omega_{\rm FWHM} \approx \gamma = \frac{\omega_0}{Q}.
$$

**자유 감쇠율 $\gamma$가 곧 공명 봉우리의 폭이다.** 03에서 "꺼지는 속도"를 정하던 바로 그 $\gamma$가, 여기서는 "공명의 날카로움"을 정한다. 같은 $\gamma$가 시간 영역(감쇠 시간 $\sim1/\gamma$)과 주파수 영역(선폭 $\sim\gamma$)을 동시에 지배하는 것은 우연이 아니라 시간-주파수 쌍대성(푸리에 변환)의 직접적 결과다. $Q$가 클수록 오래 울리고($\sim Q$ 주기) 동시에 날카롭게 공명한다($\Delta\omega/\omega_0 = 1/Q$). 이 관계는 공명 폭과 $Q$를 묶으며 다음 장의 결합 진동자에서도 핵심이 된다 (→ Ch5).

### 위상 0 → π 전환

위상 $\phi(\omega) = \arctan\frac{\gamma\omega}{\omega_0^2-\omega^2}$의 행동을 세 영역으로 나눠 보자.

- **$\omega\ll\omega_0$ (느린 강제):** 분모 $\omega_0^2-\omega^2>0$이고 분자가 작아 $\phi\to0$. 진동자가 강제력을 **즉시 따라간다**(용수철 강성 지배).
- **$\omega=\omega_0$ (공명):** 분모 $\omega_0^2-\omega^2=0$이라 $\arctan(\infty)=\pi/2$. 변위가 강제력보다 정확히 **90° 뒤진다**. 이때 속도가 강제력과 동위상이라 에너지 공급이 최대.
- **$\omega\gg\omega_0$ (빠른 강제):** 분모가 음수가 되어 $\phi\to\pi$. 진동자가 강제력과 **정반대 위상**으로 움직인다(질량 관성 지배).

즉 $\omega$가 $0\to\infty$로 스캔되면 위상은 $0\to\pi/2\to\pi$로 매끄럽게 뒤집힌다. 전환의 가파름은 다시 $\gamma$(즉 $Q$)가 정한다 — 고$Q$ 진동자는 공명 근처에서 위상이 거의 계단처럼 뒤집힌다. 이 위상 정보는 진폭 못지않게 중요하며, 잠금증폭기(lock-in amplifier)나 임피던스 분광학이 이를 활용한다.

## 🧪 실험·관측 증거

### 실험 1: 진폭·위상 스캔과 봉우리 폭 ≈ γ

해석해 $A(\omega), \phi(\omega)$를 여러 $Q$값에 대해 그려, (1) 봉우리가 $\omega_0$ 부근에 서고 $Q$에 비례해 높아지며, (2) 위상이 $0\to\pi$로 뒤집히고 공명에서 정확히 $\pi/2$를 지나며, (3) 반치폭이 $\approx\gamma$임을 수치로 확인한다. 추가로 강제 방정식을 직접 적분해 과도+정상상태 분해를 보인다.

```python
import numpy as np
from scipy.integrate import solve_ivp
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt

omega0, F0_over_m = 1.0, 1.0

def amp(w, g):
    return F0_over_m / np.sqrt((omega0**2 - w**2)**2 + (g*w)**2)
def phase(w, g):
    return np.arctan2(g*w, omega0**2 - w**2)   # 0..pi 로 매끄럽게

w = np.linspace(0.01, 2.5, 2000)
fig, ax = plt.subplots(1, 3, figsize=(15, 4.6))

for g, Q in [(0.1, 10), (0.3, 3.3), (0.7, 1.4)]:
    ax[0].plot(w, amp(w, g), label=f"γ={g} (Q≈{omega0/g:.0f})")
    ax[1].plot(w, phase(w, g), label=f"γ={g}")
ax[0].axvline(omega0, color="gray", ls=":")
ax[0].set_xlabel("강제 진동수 ω"); ax[0].set_ylabel("진폭 A(ω)")
ax[0].set_title("공명 봉우리 (높이 ∝ Q)"); ax[0].legend()

ax[1].axhline(np.pi/2, color="gray", ls=":"); ax[1].axvline(omega0, color="gray", ls=":")
ax[1].set_xlabel("ω"); ax[1].set_ylabel("위상 φ (rad)")
ax[1].set_yticks([0, np.pi/2, np.pi]); ax[1].set_yticklabels(["0", "π/2", "π"])
ax[1].set_title("위상 0 → π (공명에서 π/2)"); ax[1].legend()

# 봉우리 폭(FWHM) 수치 측정 vs gamma
print("공명 봉우리 반치폭(FWHM) 검증:")
for g in [0.1, 0.2, 0.3]:
    A = amp(w, g)
    Amax = A.max(); wmax = w[A.argmax()]
    half = Amax / np.sqrt(2)        # 파워 반감 -> 진폭은 1/sqrt(2)
    above = w[A >= half]
    fwhm = above[-1] - above[0]
    print(f"  γ={g}: 봉우리 ω={wmax:.3f}, FWHM={fwhm:.3f} (이론 γ={g})")

# 과도 + 정상상태 분해 (ω=ω0 강제, 정지에서 출발)
g = 0.2; W = omega0
def rhs(t, y):
    x, v = y
    return [v, -g*v - omega0**2*x + F0_over_m*np.cos(W*t)]
t = np.linspace(0, 80, 6000)
sol = solve_ivp(rhs, [0, 80], [0, 0], t_eval=t, rtol=1e-9, atol=1e-12)
Ass = amp(W, g)
ax[2].plot(t, sol.y[0], lw=0.8, label="전체 해 (수치적분)")
ax[2].plot(t,  Ass*np.ones_like(t), "r--", lw=0.8, label="정상상태 진폭 ±A")
ax[2].plot(t, -Ass*np.ones_like(t), "r--", lw=0.8)
ax[2].set_xlabel("t"); ax[2].set_ylabel("x(t)")
ax[2].set_title("과도→정상상태 (ω=ω₀, 정지 출발)"); ax[2].legend()

plt.tight_layout()
plt.savefig("resonance.png", dpi=110)
print("그림 저장: resonance.png")
```

기대 결과: 진폭 곡선은 $\omega_0$ 부근에 봉우리를 세우고, $Q$가 클수록 더 높고 날카롭다. 위상은 모든 곡선이 $\omega_0$에서 정확히 $\pi/2$를 지나며 $0\to\pi$로 뒤집힌다. 측정된 FWHM은 각 $\gamma$값과 거의 일치한다(약한 감쇠 근사). 시간 적분 곡선은 처음엔 과도가 섞여 출렁이다가 점점 정상상태 진폭 $A(\omega_0)$로 정착한다 — 과도+정상상태 분해의 직접 시각화다.

## 🔬 경계

- **선형 가정**: 진폭이 커지면(고$Q$ 공명에서 쉽게 일어남) 복원력의 비선형 항이 깨어나 봉우리가 기울어지고 이력(hysteresis)·점프 현상이 나타난다 — Duffing 공명 (→ 05, → chaos). 본문의 로런츠 봉우리는 선형 영역에서만 정확하다.
- **단일 진동수 강제**: 임의 강제력은 푸리에 분해해 각 진동수 성분에 본문 결과를 적용하고 중첩하면 된다(선형이므로). 비선형이면 중첩이 깨진다.
- **정상상태 가정**: 강제 진동수가 천천히 변하거나 충격적이면 과도가 무시될 수 없다. 빠른 스윕에서는 봉우리 모양이 왜곡된다.
- **약한 감쇠 근사**: FWHM$\approx\gamma$, $A_{\max}\approx F_0/(m\gamma\omega_0)$는 $Q\gg1$에서 정확하다. 강한 감쇠에서는 봉우리가 넓고 낮아지며 $\omega_{\rm res}=\sqrt{\omega_0^2-\gamma^2/2}$가 $\omega_0$에서 뚜렷이 벗어난다.

## 🧬 횡단 원리

강제 공명의 횡단 원리는 **선형 응답과 주파수 의존 전달함수**다. 출력(진동)이 입력(강제력)에 선형 비례하되, 비례 계수 $\tilde\chi(\omega)=1/[m((\omega_0^2-\omega^2)+i\gamma\omega)]$가 주파수에 의존한다. 이 감수율(susceptibility) 구조는 물리 전반에 반복된다.

- **선형 응답 이론**: 임의 계의 작은 교란에 대한 응답은 주파수 의존 감수율로 기술되며, 그 허수부가 에너지 흡수(소산)를 준다. 광학의 유전율 $\epsilon(\omega)$, 자성의 자화율 $\chi(\omega)$가 모두 같은 꼴.
- **크라머스-크로니히 관계**: 감수율의 실수부(분산)와 허수부(흡수)는 인과율로 묶여 있다 — 진폭과 위상이 독립이 아니다.
- **시간-주파수 쌍대성**: 감쇠 시간 $\sim1/\gamma$와 공명 폭 $\sim\gamma$의 반비례는 푸리에 불확정성의 한 얼굴. 짧게 울리면 넓게 공명하고, 길게 울리면 날카롭게 공명한다.

핵심: **공명은 계가 자기 고유진동수를 외부 세계에 "광고"하는 방식이다.** 진폭 봉우리와 위상 뒤집힘이 그 서명이다 (→ L1 universality).

## 🪜 창발

- **연속체의 공명 모드 → 정상파.** 현·관·막은 무한히 많은 공명 진동수(배음)를 가지며, 각각이 본문의 봉우리 하나다. 강제 진동수가 어느 배음에 맞으면 그 정상파가 들뜬다 (→ Ch3).
- **결합된 공명 → 모드 분리·안티크로싱.** 두 공명자가 결합하면 봉우리가 둘로 갈라진다(라비 분리). 공명 폭과 $Q$의 경쟁이 결합의 강약을 판가름한다 (→ Ch2, → Ch5).
- **공명 + 비선형 → 카오스.** 강하게 강제된 비선형 진동자(강제 Duffing, 강제 진자)는 주기 배가를 거쳐 카오스로 간다. 선형 공명은 그 입구다 (→ 05, → chaos).
- **공명적 에너지 전달 → 동기화·발진.** 능동 소자가 공명에 에너지를 정확히 공급하면 자기지속 발진(시계, 레이저)이 창발한다.

검증: 현의 배음 진동수 $f_n=n\,c/2L$ 측정, 결합 공명의 모드 분리 폭 측정, 강제 진자의 주기 배가 분기점 관찰.

## 📐 예측·반증

**정량적 예측.** (1) 진폭 봉우리는 $\omega_{\rm res}=\sqrt{\omega_0^2-\gamma^2/2}$에. (2) 봉우리 높이 $A_{\max}\approx Q\times(F_0/m\omega_0^2)$. (3) FWHM $\approx\gamma=\omega_0/Q$. (4) 위상은 $\omega_0$에서 정확히 $\pi/2$, 전체 범위에서 $0\to\pi$. (5) 정상상태 진폭은 초기 조건과 무관.

**반증 조건.** 만약 진폭을 키웠을 때 봉우리가 한쪽으로 기울고 점프·이력이 나타나면, 계가 비선형이다(선형 로런츠 예측 파탄 → 05). 만약 봉우리 폭이 강제 진폭에 의존하면, 역시 비선형. 만약 측정한 FWHM이 자유 감쇠 실험의 $\gamma$와 불일치하면, 두 실험 중 하나의 감쇠 기구가 다르거나(예: 강제 시 추가 소산) 약한 감쇠 근사가 깨진 것.

**검증 실험.** 같은 RLC 회로에서 (a) 자유 방전의 로그 감쇠율로 $\gamma$를 구하고, (b) 정현파 강제로 공명 곡선의 FWHM을 측정해 둘이 일치하는지 본다. 일치하면 "시간 영역 감쇠율 = 주파수 영역 선폭"이라는 본문의 핵심 예측이 확인된다. $Q$를 $\omega_0/\gamma$와 봉우리 폭 양쪽에서 독립적으로 구해 교차 검증할 수도 있다.

## 🤔 다음 질문

- 고$Q$ 공명에서 진폭이 커지면 복원력의 비선형 항이 깨어난다. 봉우리는 어떻게 일그러지는가? (→ 05. 비선형 진동)
- 등시성이 깨진 비선형 진동자에서 "공명 진동수"는 진폭에 의존하는가? (→ 05)
- 강제 + 감쇠 + 비선형의 삼중주는 결정론적 카오스를 낳을 수 있는가? (→ chaos)
- 연속체에서 무한한 공명 모드(배음)는 어떻게 정상파와 파동을 구성하는가? (→ Ch3)

## 📚 연습문제

<details>
<summary><b>[기초]</b> $\omega_0=100\,\mathrm{rad/s}$, $Q=20$인 진동자를 정현파로 강제한다. 공명 봉우리의 대략적 위치, 높이 증폭률, 폭을 구하라.</summary>

$\gamma=\omega_0/Q=100/20=5\,\mathrm{s}^{-1}$.

봉우리 위치: $\omega_{\rm res}=\sqrt{\omega_0^2-\gamma^2/2}=\sqrt{10000-12.5}\approx99.94\,\mathrm{rad/s}\approx\omega_0$ (약한 감쇠라 거의 $\omega_0$).

높이 증폭률: 정적 변위 대비 $\approx Q=20$배.

폭: FWHM $\approx\gamma=5\,\mathrm{rad/s}$. 상대 폭 $\Delta\omega/\omega_0=1/Q=0.05$ — 봉우리가 중심의 5% 폭으로 날카롭다.

$Q=20$ 진동자는 정적 변위의 20배로 공명하고, 중심의 5% 진동수 창에서만 반응한다. $\square$

</details>

<details>
<summary><b>[심화]</b> 정확한 공명($\omega=\omega_0$)에서 변위가 강제력보다 $\pi/2$ 뒤짐을 이용해, 강제력이 공급하는 시간평균 일률이 최대임을 보여라.</summary>

공명에서 $x_p=A\cos(\omega_0 t-\pi/2)=A\sin\omega_0 t$, 속도 $\dot x_p=A\omega_0\cos\omega_0 t$.

강제력 $F(t)=F_0\cos\omega_0 t$. 일률 $P=F\dot x = F_0 A\omega_0\cos^2\omega_0 t$.

시간평균: $\langle P\rangle = F_0 A\omega_0\langle\cos^2\rangle = \tfrac12 F_0 A\omega_0 > 0$.

핵심은 $\dot x_p\propto\cos\omega_0 t$가 $F\propto\cos\omega_0 t$와 **완전히 동위상**이라는 것. 따라서 강제력이 매 순간 운동 방향으로 작용해 일을 항상 양으로 한다. 다른 위상에서는 $F$와 $\dot x$의 위상차로 평균 일률이 줄어든다($\langle P\rangle\propto\sin\phi$, 공명에서 $\phi=\pi/2$로 최대). 변위의 90° 지연 = 속도의 동위상 = 에너지 흡수 최대. 정상상태에서 이 공급은 감쇠 손실 $\langle P_{\rm loss}\rangle=\tfrac12 b\langle\dot x^2\rangle$와 정확히 균형을 이룬다. $\square$

</details>

<details>
<summary><b>[논문 비평]</b> "타코마 내로스 다리는 바람이 다리의 고유진동수와 공명해서 무너졌다"는 흔한 설명을 비판적으로 평가하라.</summary>

이 설명은 부분적으로만 옳고, 현대 공학적 분석은 더 미묘하다.

**단순 공명 설명의 문제**: 본문의 강제 공명은 외부 강제력의 **진동수가 고정**되어 있고 그것이 $\omega_0$에 맞을 때 일어난다. 그러나 정상적인 바람은 특정 진동수로 다리를 밀지 않는다 — 일정한 풍속의 흐름일 뿐이다. 외부에 "$\omega$가 $\omega_0$에 맞는" 강제원이 없다.

**더 정확한 설명 — 공탄성 플러터(aeroelastic flutter)**: 다리의 비틀림 운동 자체가 주변 공기 흐름을 바꾸고, 그 흐름이 다시 다리에 운동과 **동위상으로 에너지를 공급**하는 양의 되먹임(자기여기, self-excitation)이 일어났다. 즉 강제 진동수가 외부에서 주어진 게 아니라 계가 스스로 자기 진동수로 에너지를 빨아들였다. 이는 음의 유효 감쇠(부분적으로 $-\gamma$가 됨)에 가까워, 본문의 "고정 진동수 강제 공명"과는 기구가 다르다.

**비판적 결론**: "공명"이라는 단어는 맞지만, 교과서적 강제 공명(외부 정현파)이 아니라 유체-구조 상호작용에 의한 자기여기 불안정이다. 다만 두 현상 모두 "에너지가 운동과 동위상으로 공급되어 진폭이 커진다"는 핵심 메커니즘을 공유하므로, 입문 수준에서 공명으로 부르는 것이 완전히 틀린 것은 아니다. 정밀하게는 "플러터"로 구분해야 한다. $\square$

</details>

---

🧩 **Principle** — 감쇠 진동자에 정현파 강제를 더하면 해가 과도(지수 소멸)+정상상태($\omega$로 진동)로 갈라지고, 페이저로 풀면 정상상태 진폭 $A(\omega)=\frac{F_0/m}{\sqrt{(\omega_0^2-\omega^2)^2+(\gamma\omega)^2}}$와 위상 $\phi$($0\to\pi$, 공명에서 $\pi/2$)가 나온다. 봉우리는 $\omega_0$ 부근에 서고 높이 $\propto Q$, 폭 $\approx\gamma$ (→ L0 approximation).

🔬 **Boundary** — 로런츠 봉우리·중첩·FWHM$\approx\gamma$는 선형·약한감쇠 영역에서만 정확하며, 고진폭에서 복원력의 비선형 항이 봉우리를 기울이고 점프·이력을 낳는다 (→ 05).

🪜 **Emergence** — 자유 감쇠율 $\gamma$가 공명 폭으로 재등장하고, 연속체의 무한 공명 모드가 정상파를, 결합 공명이 모드 분리를, 강제 비선형 진동이 카오스를 낳는다. 검증: 자유 감쇠 $\gamma$ = 강제 공명 FWHM, 현의 배음, 모드 분리 폭.

---

<div align="center">

[◀ 이전: 03. 감쇠 진동](./03-damped-oscillation.md) · [📚 README](../README.md) · [다음: 05. 비선형 진동 맛보기 ▶](./05-nonlinear-oscillation.md)

</div>
