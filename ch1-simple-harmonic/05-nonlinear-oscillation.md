# 05. 비선형 진동 맛보기

## 🎯 핵심 질문

지금까지 네 글은 선형 세계의 특권을 누렸다. 등시성, 닫힌 타원, 깔끔한 로런츠 공명 — 모두 복원력이 변위에 정확히 비례한다($F=-kx$)는 가정 위에 서 있었다. 그러나 01에서 보았듯 이것은 퍼텐셜의 **2차 근사**일 뿐이다. 진폭이 커지면 다음 항들이 깨어난다. 이 글의 질문은 이렇다.

> 진폭이 커져 2차 근사를 넘어서면, 가장 먼저 무너지는 것은 무엇이며 — 그리고 그것은 어떻게 새로운 물리의 문을 여는가?

답은 한 단어로 **등시성**이다. SHM의 자랑이던 "주기가 진폭과 무관"이라는 성질이 가장 먼저 깨진다. 구체적으로 단진자에서

$$
T = T_0\left(1 + \frac{1}{16}\theta_0^2 + \cdots\right)
$$

임을 유도하고, 일반적으로 진동수가 진폭에 의존하게 됨(경성/연성 용수철)을 본다. 그리고 비선형 진동의 표준 모형인 **Duffing 방정식** $\ddot x+\omega_0^2 x+\epsilon x^3=0$을 처음 만난다. 이것은 끝이 아니라 시작이다 — 비선형성에 강제와 감쇠가 합쳐지면 결정론적 카오스로 가는 길이 열린다 (→ chaos).

## 🌍 어디서 나타나나

비선형 진동은 진폭이 충분히 큰 거의 모든 실제 계에 있다.

- **큰 진폭 진자**: $\sin\theta\approx\theta$ 근사가 깨지면 주기가 진폭에 의존. 진자시계의 정밀도 한계.
- **분자 진동의 비조화성(anharmonicity)**: 모스 퍼텐셜의 3차 항이 분광선의 배진동(overtone)과 진동수의 비등간격을 낳는다.
- **고진폭 음향·MEMS**: 미소 기계 공진기는 진폭이 커지면 Duffing형 응답을 보여 봉우리가 기운다.
- **고체의 열팽창**: 격자 진동의 비대칭(3차) 항이 온도에 따른 팽창을 일으킨다 — 순수 SHM이라면 열팽창이 없다.
- **전기 회로**: 다이오드·강자성 코어가 있는 회로는 비선형 복원력을 가져 고조파를 생성한다.
- **천체·플라즈마**: 큰 진폭 진동, 비선형 파동, 솔리톤의 출발점.

## 🔍 직관의 함정

**함정 1: "비선형 보정은 항상 주기를 늘린다."** 진자에서는 그렇다(부호 $+\frac{1}{16}\theta_0^2$). 그러나 이것은 진자가 **연성(softening)** 복원력을 갖기 때문이다($\sin\theta<\theta$라 복원력이 약해짐). **경성(hardening)** 용수철($V\sim x^2+x^4$, $\epsilon>0$)에서는 정반대로 진폭이 클수록 주기가 **짧아진다**. 부호는 비선형 항의 부호가 정한다.

**함정 2: "비선형 항은 작으니 무시해도 된다."** 단기적으로는 그렇다. 그러나 비선형 항은 매 주기 조금씩 위상을 어긋나게 해 **누적**된다. 긴 시간 후에는 작은 항이 큰 효과(위상 이탈, 고조파 축적)를 낳는다. 섭동 이론에서 이를 다루지 않으면 "영년항(secular term)"이 거짓 발산을 일으킨다.

**함정 3: "비선형 진동도 결국 사인파다."** 아니다. 비선형 복원력은 **고조파(harmonics)** 를 생성한다 — 진동수 $\omega$로 강제해도 응답에 $2\omega,3\omega,\dots$ 성분이 섞인다. 순수한 사인파 입력이 변형된 파형으로 나온다. 이것이 비선형성의 지문이며, 오디오의 고조파 왜곡(THD)이 그 측정이다.

## ⚙️ 제1원리 유도

### 진자의 정확한 방정식과 비조화성의 근원

길이 $\ell$ 진자의 정확한 운동방정식은 (소각 근사 없이)

$$
\ddot\theta + \frac{g}{\ell}\sin\theta = 0.
$$

$\sin\theta$를 전개하면 $\sin\theta = \theta - \frac{\theta^3}{6} + \cdots$. 소각 근사는 첫 항만 남긴 것이고, 비선형성은 $-\frac{\theta^3}{6}$ 항에서 온다. $\omega_0^2=g/\ell$로 두면

$$
\ddot\theta + \omega_0^2\theta - \frac{\omega_0^2}{6}\theta^3 + \cdots = 0.
$$

3차 항의 부호가 음수($-\frac{\omega_0^2}{6}\theta^3$)인 것에 주목하자 — 복원력이 선형 예측보다 **약하다**(연성). 그래서 진자가 더 천천히 돌아오고 주기가 길어진다.

### 에너지 적분으로 주기 구하기 (정확한 표현)

에너지 보존을 쓰자. 진폭 $\theta_0$에서 정지하므로 에너지는 $E = -mg\ell\cos\theta_0$ (퍼텐셜 $V=-mg\ell\cos\theta$ 기준). 임의 각에서

$$
\frac{1}{2}m\ell^2\dot\theta^2 - mg\ell\cos\theta = -mg\ell\cos\theta_0.
$$

$\dot\theta$에 대해 풀면

$$
\dot\theta = \sqrt{\frac{2g}{\ell}}\sqrt{\cos\theta - \cos\theta_0}.
$$

주기는 $0\to\theta_0$를 가는 시간의 4배다.

$$
T = 4\sqrt{\frac{\ell}{2g}}\int_0^{\theta_0}\frac{d\theta}{\sqrt{\cos\theta-\cos\theta_0}}.
$$

$\cos\theta = 1-2\sin^2(\theta/2)$를 쓰고 $\sin(\theta/2)=\sin(\theta_0/2)\sin\psi$로 치환하면 이 적분은 **제1종 완전 타원적분** $K(k)$가 된다 ($k=\sin(\theta_0/2)$).

$$
T = \frac{4}{\omega_0}K(k), \qquad K(k) = \int_0^{\pi/2}\frac{d\psi}{\sqrt{1-k^2\sin^2\psi}}.
$$

### 작은 진폭 전개: $\frac{1}{16}\theta_0^2$ 보정

$K(k)$를 작은 $k$에 대해 전개한다. $\frac{1}{\sqrt{1-k^2\sin^2\psi}} = 1 + \frac{1}{2}k^2\sin^2\psi + \frac{3}{8}k^4\sin^4\psi+\cdots$를 항별 적분하면 ($\int_0^{\pi/2}\sin^2\psi\,d\psi=\frac\pi4$ 등)

$$
K(k) = \frac{\pi}{2}\left(1 + \frac{1}{4}k^2 + \frac{9}{64}k^4 + \cdots\right).
$$

따라서 $T = \frac{4}{\omega_0}\cdot\frac{\pi}{2}\left(1+\frac14 k^2+\cdots\right) = T_0\left(1+\frac14 k^2+\cdots\right)$, $T_0=2\pi/\omega_0$.

이제 $k=\sin(\theta_0/2)\approx\frac{\theta_0}{2}$이므로 $k^2\approx\frac{\theta_0^2}{4}$, 즉 $\frac14 k^2\approx\frac{\theta_0^2}{16}$. 그러므로

$$
\boxed{\,T = T_0\left(1 + \frac{1}{16}\theta_0^2 + \frac{11}{3072}\theta_0^4 + \cdots\right)\,}.
$$

**등시성이 깨졌다.** 주기가 진폭의 제곱에 비례해 늘어난다. 1차 보정이 없고 2차($\theta_0^2$)부터 시작하는 것은 01에서 예고한 "SHM은 $A\to0$ 극한 정리"의 직접 증거다. $\square$

### 섭동 이론(린스테트-푸앵카레)로 진동수 끌어내기

같은 결과를 Duffing형 방정식에서 더 일반적으로 얻자. $\ddot x + \omega_0^2 x + \epsilon x^3 = 0$ (진자는 $\epsilon=-\omega_0^2/6<0$에 해당, 단 $\theta\to x$). 순진하게 $x=x_0+\epsilon x_1+\cdots$로 전개하면 $x_1$에 영년항 $t\sin\omega_0 t$가 생겨 거짓 발산한다. 이를 막으려면 **진동수 자체도 보정**해야 한다.

진동수를 $\omega = \omega_0 + \epsilon\omega_1+\cdots$로 두고 새 시간 $\tau=\omega t$를 도입한다. 1차에서 영년항을 죽이는 조건(공명 강제항 $\cos\tau$의 계수를 0으로)으로부터

$$
\omega = \omega_0\left(1 + \frac{3\epsilon A^2}{8\omega_0^2} + \cdots\right).
$$

**진동수가 진폭 $A$에 의존한다.** $\epsilon>0$(경성)이면 진동수 증가(주기 감소), $\epsilon<0$(연성)이면 진동수 감소(주기 증가). 진자는 $\epsilon<0$이라 주기가 늘어나는 것과 일관된다. 이 진폭-진동수 의존성(backbone curve)이 비선형 진동의 핵심 특징이다.

### Duffing 방정식: 비선형의 표준 모형

$$
\ddot x + \omega_0^2 x + \epsilon x^3 = 0
$$

은 퍼텐셜 $V=\frac12\omega_0^2 x^2 + \frac14\epsilon x^4$를 갖는 진동자다. $\epsilon>0$이면 우물이 가팔라지는 경성 용수철, $\epsilon<0$이면 연성. $\epsilon$이 음이고 크면 우물이 이중 우물이 되어 완전히 새로운 동역학(점프, 두 안정점 사이 진동)이 나온다.

여기에 감쇠와 강제를 더한 **강제 Duffing 방정식**

$$
\ddot x + \gamma\dot x + \omega_0^2 x + \epsilon x^3 = F_0\cos\omega t
$$

은 진폭이 커지면 공명 봉우리가 기울어(backbone을 따라) 점프·이력을 낳고($\to$ 04의 로런츠 봉우리 붕괴), 매개변수를 더 밀면 주기 배가를 거쳐 **결정론적 카오스**로 간다. 비선형 진동은 이렇게 카오스로 가는 첫 관문이다 (→ chaos, → L0 approximation의 한계).

## 🧪 실험·관측 증거

### 실험 1: 진자 주기 vs 진폭, $1+\frac{1}{16}\theta_0^2$ 보정 확인

`scipy.integrate.solve_ivp`로 정확한 진자 방정식 $\ddot\theta+\omega_0^2\sin\theta=0$을 여러 진폭에서 풀어 주기를 측정하고, (1) 소각 주기 $T_0$, (2) 2차 보정 $T_0(1+\frac1{16}\theta_0^2)$, (3) 정확한 타원적분 $\frac4{\omega_0}K(\sin\frac{\theta_0}2)$ 세 예측과 비교한다. 등시성이 어떻게 깨지는지 직접 본다.

```python
import numpy as np
from scipy.integrate import solve_ivp
from scipy.special import ellipk    # 완전 타원적분 K(m), 인자는 m=k^2
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt

omega0 = 1.0
T0 = 2*np.pi/omega0

def pendulum_period(theta0):
    # theta0 에서 정지 출발 -> 평형(theta=0) 통과 간격으로 주기 측정
    def rhs(t, y):
        th, w = y
        return [w, -omega0**2*np.sin(th)]
    t_end = 4*T0 * (1 + 0.5)   # 여유 있게
    t = np.linspace(0, t_end, 40000)
    sol = solve_ivp(rhs, [0, t_end], [theta0, 0.0],
                    t_eval=t, rtol=1e-11, atol=1e-13)
    th = sol.y[0]
    zeros = t[np.where(np.diff(np.sign(th)))[0]]   # 평형 통과 = 반주기 간격
    return 2*(zeros[1]-zeros[0])

amps_deg = np.array([5, 15, 30, 45, 60, 90, 120])
amps = np.radians(amps_deg)

T_meas  = np.array([pendulum_period(a) for a in amps])
T_2nd   = T0*(1 + amps**2/16)                       # 2차 보정
T_exact = 4/omega0 * ellipk(np.sin(amps/2)**2)      # 정확한 타원적분

print(f"{'θ0(°)':>6} {'측정T':>10} {'2차보정':>10} {'타원적분':>10}")
for d, tm, t2, te in zip(amps_deg, T_meas, T_2nd, T_exact):
    print(f"{d:6d} {tm:10.5f} {t2:10.5f} {te:10.5f}")

# 측정값이 타원적분과 거의 완벽히 일치하는지 확인
err = np.max(np.abs(T_meas - T_exact)/T_exact)
print(f"\n측정 vs 타원적분 최대 상대오차: {err:.2e}")

plt.figure(figsize=(8,5))
plt.plot(amps_deg, T_meas/T0,  "o", label="수치적분 (정확한 진자)")
plt.plot(amps_deg, T_2nd/T0,   "--", label="2차 보정 1+θ₀²/16")
plt.plot(amps_deg, T_exact/T0, "-",  label="타원적분 (4K/ω₀)/T₀")
plt.axhline(1.0, color="gray", lw=0.5, label="SHM 등시성 (T=T₀)")
plt.xlabel("진폭 θ₀ (도)"); plt.ylabel("T / T₀")
plt.title("등시성의 깨짐: 진자 주기 vs 진폭")
plt.legend(); plt.tight_layout()
plt.savefig("pendulum_period.png", dpi=110)
print("그림 저장: pendulum_period.png")
```

기대 결과: 측정 주기는 타원적분 예측과 $10^{-4}$ 수준 이하로 일치한다. 작은 진폭($\theta_0\lesssim30°$)에서는 2차 보정 $T_0(1+\theta_0^2/16)$도 잘 맞지만, 큰 진폭($60°$ 이상)에서는 2차 보정이 부족해지고 타원적분만이 정확하다($90°$에서 주기는 SHM보다 약 18% 길다). $T/T_0$ 곡선이 수평선(등시성)에서 위로 휘어 오르는 것이 등시성 붕괴의 직접 증거다 — 연성 복원력이라 진폭이 클수록 주기가 길어진다.

## 🔬 경계

- **섭동의 유효 범위**: $\frac1{16}\theta_0^2$ 전개는 $\theta_0\ll\pi$에서만 빠르게 수렴한다. $\theta_0\to\pi$(거꾸로 서기 직전)에서는 주기가 발산($K\to\infty$)하므로 어떤 유한 차수 전개도 실패한다 — 정확한 타원적분이 필요하다.
- **카오스의 문턱**: 자율(autonomous) 비선형 진동은 1자유도라 여전히 적분 가능하고 카오스가 없다. 카오스는 **강제(시간 의존) 또는 3차원 이상 위상공간**이 필요하다. 강제 Duffing·강제 진자가 그 최소 모형 (→ chaos).
- **고조파 생성과 중첩 붕괴**: 비선형에서는 중첩 원리가 깨진다. 두 진동수를 동시에 넣으면 합·차 진동수(혼변조)가 생긴다. 04의 "푸리에 분해 후 중첩" 전략이 더는 통하지 않는다.
- **다중 안정성**: $\epsilon<0$로 이중 우물이 되면 초기 조건에 따라 다른 끌개로 간다 — 결정론적이지만 예측이 초기값에 민감해진다(카오스의 전조).

## 🧬 횡단 원리

비선형 진동의 횡단 원리는 **진폭-진동수 결합과 모드 혼합**이다. 선형 세계에서 분리됐던 진폭(에너지)과 진동수(계의 정체)가 비선형성으로 다시 묶인다 — 02에서 본 깔끔한 분리가 깨진다.

- **비조화성과 열역학**: 격자 진동의 3차 항(비대칭)이 열팽창과 유한한 열전도율(포논-포논 산란)을 낳는다. 순수 조화 결정은 열팽창도, 열저항도 없다.
- **고조파·혼변조**: 비선형 매질에서 빛이 고조파를 생성(비선형 광학, SHG)하고, 회로가 믹싱을 한다. 모든 주파수 변환 기술의 토대.
- **솔리톤·적분가능계**: 특정 비선형 항은 분산을 정확히 상쇄해 형태를 유지하는 고립파를 만든다(KdV, 사인-고든) (→ Ch6).
- **카오스의 보편성**: 주기 배가로 가는 파이겐바움 상수는 매질과 무관한 보편수다. 비선형 진동은 이 보편 시나리오의 입구.

핵심: **비선형성은 "버그"가 아니라 새로운 물리의 원천이다.** 등시성의 깨짐은 열팽창·고조파·솔리톤·카오스로 가는 첫 신호다 (→ L1 universality, → chaos).

## 🪜 창발

- **약한 비선형 → 비조화 보정.** 분광선의 배진동, 결정의 열팽창, 진자시계의 진폭 보정. 검증: HCl 분자의 비조화 상수 $\omega_e x_e$ 측정.
- **강제 + 비선형 → 기운 공명·이력.** 04의 대칭 로런츠 봉우리가 backbone을 따라 기울어 점프 현상. MEMS 공진기에서 직접 관측. 검증: 진폭 증가/감소 스윕의 이력 고리.
- **강제 + 감쇠 + 비선형 → 카오스.** 주기 배가 분기, 이상한끌개, 초기조건 민감성(나비효과). 검증: 강제 진자의 분기 다이어그램, 리아푸노프 지수 $>0$ (→ chaos).
- **공간 분산 + 비선형 → 솔리톤.** 무한 자유도에서 비선형과 분산이 균형 잡힌 안정 펄스 (→ Ch6).

## 📐 예측·반증

**정량적 예측.** (1) 진자 주기 보정은 $\delta T/T_0 = \frac1{16}\theta_0^2$ (1차 항 없음, 2차부터). (2) 일반 Duffing에서 진동수 보정 $\omega=\omega_0(1+\frac{3\epsilon A^2}{8\omega_0^2})$. (3) 비선형 응답에 진동수 $3\omega$(및 진자의 대칭성으로 인한 홀수 고조파) 성분 출현. (4) 진폭-진동수 의존성의 부호는 비선형 항의 부호가 결정.

**반증 조건.** 만약 진폭을 키워도 주기가 $\theta_0^2$가 아니라 $\theta_0$의 1차로 변하면, 퍼텐셜이 $x_0$에서 매끄럽지 않거나 비대칭 항(2차)이 지배하는 것. 만약 주기 보정의 계수가 $\frac1{16}$이 아니면, 복원력이 순수 $\sin\theta$가 아니다(공기저항·줄 늘어남 등 추가 효과). 만약 응답에 고조파가 전혀 없으면, 계가 (그 진폭 범위에서) 사실상 선형이다.

**검증 실험.** 정밀 진자에서 진폭을 $2°$에서 $40°$까지 바꿔 가며 주기를 $10^{-4}$ 정밀도로 측정하고, $T/T_0$를 $\theta_0^2$에 대해 그린다. 기울기가 $\frac1{16}=0.0625$인 직선(저진폭)에서 시작해 큰 진폭에서 위로 휘면(4차 항) 본문 전개가 확인된다. 분자 분광학에서는 기본 진동과 배진동의 진동수 비가 정확히 2가 아니라 비조화성만큼 작은 것을 측정해 같은 물리를 본다.

## 🤔 다음 질문

- 비선형성에 강제와 감쇠가 합쳐지면 주기 배가와 카오스가 어떻게 출현하는가? (→ chaos)
- 여러 비선형 진동자를 결합하면 무엇이 창발하는가? (→ Ch2)
- 무한 자유도(연속체)에서 비선형과 분산이 균형 잡히면 솔리톤이 나오는가? (→ Ch6)
- 진폭-진동수 의존성은 비선형 공명과 동기화(인입, entrainment)를 어떻게 바꾸는가? (→ Ch5)

## 📚 연습문제

<details>
<summary><b>[기초]</b> 진폭 $\theta_0=20°$인 진자의 주기가 소각 주기보다 몇 퍼센트 긴지 2차 보정으로 추정하라.</summary>

$\theta_0 = 20° = 20\times\pi/180 \approx 0.349\,\mathrm{rad}$.

$\delta T/T_0 = \frac1{16}\theta_0^2 = \frac{(0.349)^2}{16} = \frac{0.1218}{16} \approx 0.00761$.

약 $0.76\%$ 길다. 진자시계가 진폭 $20°$로 흔들리면 소각 가정보다 하루에 $0.0076\times86400\approx657$초($\approx11$분) 느려진다 — 그래서 정밀 진자시계는 진폭을 작게(보통 $2°$ 이하) 유지하거나 진폭 보정을 한다. $\square$

</details>

<details>
<summary><b>[심화]</b> Duffing 방정식 $\ddot x+\omega_0^2 x+\epsilon x^3=0$에서 진동수가 $\omega\approx\omega_0(1+\frac{3\epsilon A^2}{8\omega_0^2})$임을 린스테트-푸앵카레 1차 섭동으로 유도하라.</summary>

새 시간 $\tau=\omega t$, $\frac{d}{dt}=\omega\frac{d}{d\tau}$. 방정식: $\omega^2 x'' + \omega_0^2 x + \epsilon x^3 = 0$.

전개 $x=x_0+\epsilon x_1+\cdots$, $\omega^2 = \omega_0^2 + \epsilon\,\sigma_1 + \cdots$.

**0차**: $\omega_0^2 x_0'' + \omega_0^2 x_0 = 0 \Rightarrow x_0 = A\cos\tau$.

**1차**: $\omega_0^2 x_1'' + \omega_0^2 x_1 = -\sigma_1 x_0'' - x_0^3$.

$x_0''=-A\cos\tau$이므로 우변 $= \sigma_1 A\cos\tau - A^3\cos^3\tau$. 항등식 $\cos^3\tau=\frac34\cos\tau+\frac14\cos3\tau$를 쓰면

$$
\text{우변} = \left(\sigma_1 A - \frac34 A^3\right)\cos\tau - \frac14 A^3\cos3\tau.
$$

$\cos\tau$는 좌변 연산자의 공명항(영년항을 낳음)이므로 그 계수를 0으로 둔다.

$$
\sigma_1 A - \frac34 A^3 = 0 \Rightarrow \sigma_1 = \frac34 A^2.
$$

따라서 $\omega^2 = \omega_0^2 + \epsilon\cdot\frac34 A^2$, 즉 $\omega = \omega_0\sqrt{1+\frac{3\epsilon A^2}{4\omega_0^2}} \approx \omega_0\left(1+\frac{3\epsilon A^2}{8\omega_0^2}\right)$. $\square$

(남은 $\cos3\tau$ 항은 3차 고조파 $x_1\propto\cos3\tau$를 만든다 — 비선형이 고조파를 생성한다는 증거.)

</details>

<details>
<summary><b>[논문 비평]</b> "비선형 항은 항상 작은 보정이므로 정성적 결론은 선형 이론과 같다"는 주장을 평가하라.</summary>

이 주장은 위험할 정도로 안일하며, 비선형 동역학의 핵심을 놓친다.

**작은 항이 큰 효과를 내는 두 경로**: (1) **누적(영년항)**: 본문에서 보았듯 순진한 섭동은 거짓 발산을 낳고, 작은 비선형 항이 긴 시간 후 위상을 완전히 어긋나게 한다. 단기 근사가 장기 거동을 보장하지 않는다. (2) **분기(bifurcation)**: 매개변수가 임계값을 넘으면 작은 비선형 항이 해의 **위상적 구조**를 바꾼다 — 안정점이 갈라지고, 극한 주기 궤도가 생기고, 주기 배가가 카오스를 연다. 이것은 "작은 보정"이 아니라 질적 전환이다.

**정량 vs 정성**: 약한 비선형의 진동수 보정($\frac3{8}\epsilon A^2/\omega_0^2$)은 작은 정량적 보정일 수 있다. 그러나 (a) 중첩 원리의 붕괴, (b) 고조파·혼변조 생성, (c) 다중 안정성, (d) 결정론적 카오스는 모두 선형 이론에 **존재하지 않는** 정성적으로 새로운 현상이다. "정성적 결론이 같다"는 것은 명백히 거짓이다.

**비판적 결론**: 비선형 항을 "작은 보정"으로 보는 시각은 **약한 비선형·짧은 시간·임계점에서 먼** 좁은 영역에서만 정당하다. 그 밖에서 비선형성은 새로운 물리의 원천이다. 본문의 메시지 — 등시성의 깨짐은 끝이 아니라 카오스·솔리톤·열팽창으로 가는 시작 — 가 이 점을 정확히 짚는다. $\square$

</details>

---

🧩 **Principle** — SHM은 퍼텐셜의 2차 근사이며, 진폭이 커져 3차·4차 항이 깨어나면 가장 먼저 등시성이 무너진다. 진자는 $T=T_0(1+\frac1{16}\theta_0^2+\cdots)$, 일반 Duffing은 $\omega=\omega_0(1+\frac{3\epsilon A^2}{8\omega_0^2})$로 진동수가 진폭에 의존한다 (→ L0 approximation).

🔬 **Boundary** — 선형 근사는 진폭이 작을 때만 정확하고, $\theta_0\to\pi$나 강한 비선형에서 유한 차수 전개가 실패한다. 강제·감쇠가 더해진 비선형 진동(강제 Duffing·진자)은 중첩 붕괴·고조파·점프·이력을 거쳐 카오스로 간다 (→ chaos).

🪜 **Emergence** — 같은 비선형 구조가 비조화 분광·열팽창을 낳고, 강제 시 기운 공명과 이력을, 무한 자유도에서 솔리톤을, 강제+감쇠에서 결정론적 카오스(주기 배가, 파이겐바움 보편성)를 낳는다. 검증: 진자 주기-진폭 곡선, 분자 비조화 상수, 분기 다이어그램, 리아푸노프 지수.

---

<div align="center">

[◀ 이전: 04. 강제진동과 공명](./04-driven-resonance.md) · [📚 README](../README.md) · [다음: Ch2 · 01. 두 개의 연성 진동자 ▶](../ch2-coupled-normal-modes/01-coupled-oscillators.md)

</div>
