<div align="center">

# 🌊 Oscillations & Waves Distilled

### 진동 방정식 $m\ddot{x} = -kx$ 를 **외우는 것** 과,

$$V(x) \approx V(x_0) + \tfrac{1}{2}V''(x_0)\,(x-x_0)^2 + \cdots \;\;\xrightarrow{\;V''>0\;}\;\; \ddot{x} + \omega_0^2 x = 0,\quad \omega_0=\sqrt{V''/m}$$

### **왜** 평형 근처에선 *어떤* 퍼텐셜이든 포물선이고, 그래서 단순조화진동이

### 우주의 거의 모든 곳에서 기본 모드인지를 아는 것은 **다르다.**

<br/>

> *"공명은 진동수가 맞을 때 일어난다" 고 **말하는 것** 과,*
>
> $$A(\omega) = \frac{F_0/m}{\sqrt{(\omega_0^2-\omega^2)^2 + (\gamma\omega)^2}}, \qquad Q = \frac{\omega_0}{\gamma}$$
>
> *공명 폭·위상 지연·$Q$값이 *왜* 그렇게 되는지, 진자·LC회로·분자 흡수선·타코마 다리가 **같은 방정식** 인 이유를 아는 것은 다르다.*
>
> *푸리에 변환을 도구로 **쓰는 것** 과,*
>
> $$f(t) = \int \tilde{f}(\omega)\,e^{i\omega t}\,d\omega, \qquad \Delta t \cdot \Delta\omega \ge \tfrac{1}{2}$$
>
> *그것이 **세계를 진동으로 분해** 하는 것이고, 시간↔진동수 쌍대성에서 나오는 이 부등식이 양자 불확정성 $\Delta x\,\Delta p \ge \hbar/2$ 의 **고전적 선조** 임을 아는 것은 다르다.*
>
> *"파동이 빠르게 간다" 고 **말하는 것** 과,*
>
> $$v_p = \frac{\omega}{k} \;\;\neq\;\; v_g = \frac{d\omega}{dk} \;\;\neq\;\; v_{\text{정보}} \le c$$
>
> *위상속도·군속도·정보속도 — **세 속도가 왜 다른지**, 분산매질에서 마루는 포락선보다 빨라도 인과율은 깨지지 않는다는 것을 아는 것은 다르다.*

<br/>

**평형 근처에선 모든 것이 진동한다** — 정규모드·공명·푸리에는 세계를 진동으로 분해하는 보편 언어이고, 진동이 깨지고 이어지는 바로 그곳에서 양자역학과 장론이 태어난다.

<br/>

**다루는 길 (진동에서 장으로)**

평형 2차 전개 · 단순조화진동(SHM) · 등시성과 그 깨짐 · 감쇠(과·임계·저감쇠) · 강제진동·공명 · 비선형 진동(Duffing) · 박놀이(beats) · 정규모드(고유값 문제) · N-사슬 분산관계 · 연속체 극한 · 파동방정식 · 달랑베르 해 · 정상파·배음 · 군속도 vs 위상속도 · 분산·소산 · 임피던스 정합 · 푸리에 급수·변환 · 깁스 현상 · 고전 불확정성 · 임펄스 응답·그린함수 · 선형응답·감수율 · $Q$값·선폭 · 파라메트릭 공명 · 간섭·회절 · 도플러·충격파 · 음파·물결 · FDTD(CFL) · FFT · 파동→슈뢰딩거

<br/>

**핵심 질문**

> **왜 진동이 물리의 기본 언어인가 — 그리고 그 진동은 언제 깨지고 무엇으로 이어지는가?** 모든 진동에는 평형·복원력·진동수·모드가 있다. 이 레포는 **"공식을 외운다"** 를 금지하고, 평형 근처 $\sin\theta\approx\theta$ 의 SHM 보편성부터 파동방정식·푸리에·양자로의 다리까지 — **평형 2차 전개 → 정규모드 → 연속체 극한 → 파동·푸리에 → 창발** 을 한 줄씩 유도합니다. 그리고 진동이 깨지는 곳(큰 진폭·강한 분산·비선형 공명)과 이어지는 곳(불확정성→양자, 정규모드→장론)에 **새 물리** 가 있음을 위 레이어로 화살표 합니다.

<br/>

[![Physis](https://img.shields.io/badge/Physis-L1_진동·파동-6366f1?style=flat-square&logo=atom&logoColor=white)](https://github.com/iq-ai-lab)
[![GitHub](https://img.shields.io/badge/GitHub-iq--ai--lab-181717?style=flat-square&logo=github)](https://github.com/iq-ai-lab)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![NumPy](https://img.shields.io/badge/NumPy-1.26-013243?style=flat-square&logo=numpy&logoColor=white)](https://numpy.org/)
[![SciPy](https://img.shields.io/badge/SciPy-1.11-8CAAE6?style=flat-square&logo=scipy&logoColor=white)](https://scipy.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-3.8-11557C?style=flat-square)](https://matplotlib.org/)
[![Docs](https://img.shields.io/badge/Docs-34개-6366f1?style=flat-square&logo=readthedocs&logoColor=white)](./README.md)
[![Derivations](https://img.shields.io/badge/유도(□)-78개-success?style=flat-square)](./README.md)
[![Verifications](https://img.shields.io/badge/수치_실험-56개-critical?style=flat-square)](./README.md)
[![Exercises](https://img.shields.io/badge/Exercises-102개-orange?style=flat-square)](./README.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

<br/>

***Derive, don't accept.***
*From the fewest principles, the widest world.*

</div>

---

## 🎯 이 레포에 대하여

진동과 파동을 다루는 자료는 대부분 **"$x=A\cos(\omega t+\phi)$ 가 해다"** 또는 **"공명은 진동수가 맞을 때"** 에서 멈춥니다. 하지만 *왜* 평형 근처에선 어떤 퍼텐셜이든 SHM이 되는지(2차 전개의 필연성), 공명 폭과 위상 지연이 *왜* 그렇게 생기는지($Q$값의 기전), 푸리에가 *왜* 세계를 진동으로 분해하는 것이고 그 불확정성이 양자의 선조인지, 군속도와 위상속도가 *왜* 다른지 — 이런 "왜" 와 "언제" 는 제대로 설명되지 않습니다.

이 레포는 **진동을 평형 근처의 필연** 으로, **파동을 연속체 극한의 결과** 로 환원합니다. 모든 진동에 **평형 · 복원력 · 무차원 진동수 · 모드 · 깨지는 조건** 을 명시하고, numpy 고유값 분해와 scipy 적분·FFT로 그 주장을 눈으로 검증합니다.

| 일반 자료 | 이 레포 |
|----------|---------|
| "$x=A\cos(\omega t+\phi)$ 가 SHM의 해" | **SHM의 보편성 유도** — 평형 $x_0$ 근처 $V(x)\approx V(x_0)+\tfrac12 V''(x-x_0)^2$, 1차항=0(평형). $V''>0$ 이면 복원력 $F=-V''(x-x_0)$ → SHM, $\omega_0=\sqrt{V''/m}$. **우연이 아닌 필연**: 안정 평형이면 *무조건* 작은 진동은 SHM(→ L0 approximation) $\square$ |
| "감쇠하면 진폭이 준다" | **세 영역의 분기** — $\ddot{x}+\gamma\dot{x}+\omega_0^2 x=0$, 판별식 $\gamma^2-4\omega_0^2$ 의 부호로 과·임계·저감쇠. $Q=\omega_0/\gamma$ 는 *주기당 저장에너지/손실에너지*. **경계**: 임계감쇠에서 가장 빠른 무진동 복귀 $\square$ |
| "공명은 진동수가 맞을 때" | **정상상태 응답의 결과** — $A(\omega)\propto[(\omega_0^2-\omega^2)^2+(\gamma\omega)^2]^{-1/2}$, 봉우리 폭 $\Delta\omega\approx\gamma$, 위상 $\phi$ 가 $0\to\pi$ 로 넘어감. **같은 수학**: 진자·LC·분자·다리가 한 방정식 $\square$ |
| "두 진동자가 연성됐다" | **정규모드 = 고유값 문제** — $M\ddot{\mathbf{x}}=-K\mathbf{x}$, $\det(K-\omega^2 M)=0$ 의 고유진동수와 직교 모드. 박놀이 = 두 모드의 차주파수 맥놀이. 임의 운동 = 모드 중첩(→ 푸리에) $\square$ |
| "N개 사슬도 그냥 풀면 된다" | **분산관계 출현** — 격자 $\omega(k)=2\omega_0\lvert\sin(k a/2)\rvert$, 브릴루앙 영역. 가장자리에서 $v_g=d\omega/dk\to0$(정상파). 음향 모드의 기원(→ L3 창발물질) $\square$ |
| "파동방정식은 외워라" | **연속체 극한에서 유도** — 사슬 $N\to\infty$, 간격 $a\to0$ → $\partial_t^2 u=c^2\partial_x^2 u$. 달랑베르 해 $u=f(x-ct)+g(x+ct)$. 경계조건 → 정상파·배음 $\square$ |
| "파속은 하나다" | **세 속도 구분** — $v_p=\omega/k$(마루), $v_g=d\omega/dk$(포락선·에너지·정보), $v_{\text{정보}}\le c$. 분산매질에서 $v_p\ne v_g$, 마루가 $c$ 보다 빨라도 인과율 보존. **파속 ≠ 정보속도** $\square$ |
| "푸리에는 적분 변환이다" | **세계의 분해** — 정규모드의 직교성에서 푸리에로. 임의 신호 $=\sum$(또는 $\int$) 조화 모드. 시간↔진동수 쌍대성, 깁스 현상은 불연속의 대가 $\square$ |
| "불확정성은 양자 것이다" | **고전이 먼저** — 가우스 펄스 폭 $\Delta t$ 와 대역폭 $\Delta\omega$ 의 곱 $\ge1/2$, 순수 푸리에 정리. $\hbar$ 곱하면 $\Delta x\,\Delta p\ge\hbar/2$. 양자 불확정성의 **선조**(→ L3) $\square$ |
| "공명은 진동의 한 현상" | **선형응답·감수율** — 외부장 $h$ 에 대한 1차 응답 $\delta\langle x\rangle=\chi(\omega)h$, 흡수 $\propto\mathrm{Im}\,\chi$. 요동-소산 정리로 가는 입구(→ L2) $\square$ |
| 현상 나열 | numpy 로 **정규모드 고유값·모드 형상** · scipy 로 **FDTD(CFL) 안정/발산** · **FFT 시간-진동수 불확정성 측정** · **공명 곡선·위상 스캔** · **분산관계 $v_p$ vs $v_g$** · **간섭/회절 패턴** 을 직접 구현해 물리적 주장을 눈으로 확인 |

---

## 📌 Physis 레이어 지도 — 선행과 창발

```
            ┌──────────────────────── L0 (선행) ────────────────────────┐
[approximation-perturbation] ── 평형 2차 전개 = SHM의 기원 (필수)        │
[variational-principles]     ── 작은 진동의 라그랑지안                   │
[dimensional-scaling]        ── 소리·파동 속도의 차원 복원               │
            └──────────────────────────┬─────────────────────────────────┘
                                        ▼
            ┌──────────────────────── L1 (이 레이어) ───────────────────┐
[classical-mechanics] ──토대──┤   🌊  Oscillations & Waves Distilled   │
                              │   "평형 근처에선 모든 것이 진동한다"    │
[electromagnetism]   ──시너지─┤   "푸리에는 세계를 진동으로 분해한다"   │
[classical-field-theory]─시너지┤  "진동이 깨지고 이어지는 곳에 새 물리" │
[chaos]              ──시너지─┤                                        │
                              └────────────────────┬───────────────────┘
                                                    │ 진동 = 양자·장의 씨앗
        ┌───────────────────────────────────────────┼─────────────────────────────────┐
        ▼                       ▼                    ▼                  ▼               ▼
[L2 fluctuations-info]   [L3 quantum-mechanics]  [L3 QFT]        [L4 GR·astro]   [L6 least-action]
 선형응답→요동-소산       파동방정식→슈뢰딩거       장 = ∞개         중력파·도플러    변분에서
 감수율 χ                 고전 불확정성→양자       정규모드 진동자    충격파 상대론판   파동방정식
```

> ⚠️ **선행 학습 (L0/L1)**: 이 레포는 **approximation-perturbation-distilled** (평형 근처 2차 전개가 SHM의 기원, 약한 비선형 진동의 섭동) 를 **필수** 로 전제합니다. **variational-principles-distilled** (작은 진동의 라그랑지안)·**dimensional-scaling-distilled** (파동 속도의 차원 복원)·**classical-mechanics-distilled** (정규모드의 역학적 토대) 가 도움이 되지만, 본문은 자족적으로 전개됩니다.

> 🤝 **L1 내부 시너지**: **electromagnetism-distilled** — *전자기파는 파동방정식의 빛 버전* 입니다. **classical-field-theory-distilled** — *사슬→줄의 연속체 극한이 장론의 입구* 입니다. **chaos-distilled** — 비선형·파라메트릭 공명이 카오스로 이어집니다.

> 🪜 **창발 (위 레이어가 이 레포를 다시 쓴다)**: Chapter 5 의 선형응답·감수율은 **L2 fluctuations-information** 의 요동-소산 정리로, Chapter 3·4 의 파동방정식·고전 불확정성은 **L3 quantum-mechanics** 의 슈뢰딩거·물질파·양자 불확정성으로, Chapter 2 의 정규모드는 **L3 quantum-field-theory** 의 *장 = 무한개 정규모드 진동자* 로, Chapter 6 의 도플러·충격파는 **L4 general-relativity·astrophysics** 의 중력파·상대론적 도플러로, 그리고 변분에서 파동방정식을 끌어내는 길은 **L6 least-action-everywhere** 로 이어집니다.

> 🟡 **이 레포의 성격**: 여기서 다루는 일부 주제 — **비선형 파동·솔리톤의 일반론**, **난류에서의 파동-와류 상호작용**, **결맞음(coherence)의 양자적 엄밀화** — 는 여전히 **진행 중인 물리 영역** 입니다. 레포는 "정답" 이 아니라 **"평형 근처의 진동과 그것이 파동·양자로 이어지는 지도"** 를 제공합니다.

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 시작하세요!

[![Ch1](https://img.shields.io/badge/🔹_Ch1-단순조화진동-6366f1?style=for-the-badge)](./ch1-simple-harmonic/01-why-shm-everywhere.md)
[![Ch2](https://img.shields.io/badge/🔹_Ch2-정규모드-6366f1?style=for-the-badge)](./ch2-coupled-normal-modes/01-coupled-oscillators.md)
[![Ch3](https://img.shields.io/badge/🔹_Ch3-파동방정식-6366f1?style=for-the-badge)](./ch3-wave-equation/01-wave-equation-derivation.md)
[![Ch4](https://img.shields.io/badge/🔹_Ch4-푸리에-6366f1?style=for-the-badge)](./ch4-fourier/01-fourier-series.md)
[![Ch5](https://img.shields.io/badge/🔹_Ch5-공명과_응답-6366f1?style=for-the-badge)](./ch5-resonance-response/01-resonance-universality.md)
[![Ch6](https://img.shields.io/badge/🔹_Ch6-파동의_현상-6366f1?style=for-the-badge)](./ch6-wave-phenomena/01-interference.md)
[![Ch7](https://img.shields.io/badge/🔹_Ch7-종합·계산-6366f1?style=for-the-badge)](./ch7-synthesis-numerical/01-wave-fdtd.md)

---

## 📚 전체 학습 지도

> 💡 각 챕터를 클릭하면 상세 문서 목록이 펼쳐집니다 · **총 34개 문서**

<br/>

### 🔹 Chapter 1: 단순조화진동 — 우주의 기본 모드

> **핵심 질문:** *왜* SHM이 어디에나 있는가 — 평형 근처에선 어떤 퍼텐셜이든 포물선이라는 사실에서 어떻게 선형 복원력이 필연적으로 나오는가? 진폭·위상·에너지는 어떻게 얽히고, 등시성(진폭과 무관한 주기)은 *언제* 깨지는가? 감쇠의 세 영역(과·임계·저감쇠)을 가르는 것은 무엇이고 $Q$값은 무엇을 재는가? 강제진동의 정상상태 응답에서 공명 폭·위상 지연은 어떻게 나오는가?

<details>
<summary><b>왜 SHM이 어디에나부터 비선형 진동까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·현상·검증 |
|------|---------------------|
| [01. 왜 SHM이 어디에나](./ch1-simple-harmonic/01-why-shm-everywhere.md) | **평형 2차 전개** — $V(x)\approx V(x_0)+\tfrac12 V''(x_0)(x-x_0)^2$, 1차항=0(평형). $V''>0$ → 복원력 $F=-V''\,\delta x$ → SHM, $\omega_0=\sqrt{V''/m}$. **우연이 아닌 필연**: 안정 평형이면 무조건 작은 진동은 SHM(→ L0 approximation) $\square$ |
| [02. 조화진동자의 해부](./ch1-simple-harmonic/02-anatomy-of-oscillator.md) | **진폭·위상·에너지** — $E=\tfrac12 m\dot x^2+\tfrac12 k x^2$ 일정, 운동↔위치 에너지 교환. **등시성**: 주기가 진폭과 무관($T=2\pi/\omega_0$). 위상공간 타원. **경계**: 비선형에서 등시성 깨짐 $\square$ |
| [03. 감쇠 진동](./ch1-simple-harmonic/03-damped-oscillation.md) | **세 영역** — $\ddot x+\gamma\dot x+\omega_0^2 x=0$, 판별식 $\gamma^2-4\omega_0^2$ 부호로 과·임계·저감쇠. $Q=\omega_0/\gamma$ = 주기당 에너지 손실의 역. **경계**: 임계감쇠가 가장 빠른 무진동 복귀 $\square$ |
| [04. 강제진동과 공명](./ch1-simple-harmonic/04-driven-resonance.md) | **정상상태 응답** — $A(\omega)\propto[(\omega_0^2-\omega^2)^2+(\gamma\omega)^2]^{-1/2}$, 봉우리 폭 $\approx\gamma$, 위상 $0\to\pi$. 과도 + 정상상태 분해. 공명 폭과 $Q$의 관계(→ Ch5) $\square$ |
| [05. 비선형 진동 맛보기](./ch1-simple-harmonic/05-nonlinear-oscillation.md) | **등시성의 깨짐** — 진자 $T=T_0(1+\tfrac1{16}\theta_0^2+\cdots)$, 경성/연성 용수철, 진폭 의존 진동수. Duffing 의 첫 만남(→ L0 approximation, → chaos) $\square$ |

</details>

<br/>

### 🔹 Chapter 2: 연성 진동과 정규모드

> **핵심 질문:** 두 진동자를 연성하면 *왜* 박놀이(beats)가 생기고 에너지가 주기적으로 오가는가? 동시에 같은 진동수로 움직이는 정규모드는 어떻게 고유값 문제로 환원되고, 왜 직교하는가? N개 사슬에서 분산관계 $\omega(k)$ 는 어떻게 나오고 브릴루앙 영역은 무엇인가? $N\to\infty$ 연속체 극한에서 *파동방정식이 어떻게 태어나는가*? 그리고 임의의 운동이 정규모드의 중첩이라는 사실이 어떻게 푸리에로 가는 입구인가?

<details>
<summary><b>두 연성 진동자부터 모드 직교성까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·현상·검증 |
|------|---------------------|
| [01. 두 개의 연성 진동자](./ch2-coupled-normal-modes/01-coupled-oscillators.md) | **박놀이와 모드 분리** — 약한 연성에서 에너지가 두 진동자 사이를 주기적으로 교환, 맥놀이 진동수 = 두 정규 진동수의 차. 대칭/반대칭 모드 분해 $\square$ |
| [02. 정규모드](./ch2-coupled-normal-modes/02-normal-modes.md) | **고유값 문제로서의 진동** — $M\ddot{\mathbf x}=-K\mathbf x$, $\det(K-\omega^2 M)=0$. 고유진동수와 모드 형상, $M$-직교성. 임의 운동 = 모드의 선형 결합(→ L0 선형대수 교차) $\square$ |
| [03. N개 사슬과 분산관계](./ch2-coupled-normal-modes/03-chain-dispersion.md) | **격자 진동** — $\omega(k)=2\omega_0\lvert\sin(ka/2)\rvert$, 브릴루앙 영역. 긴 파장에서 $\omega\approx v k$(음향 모드), 가장자리에서 $v_g\to0$. 고체 격자 진동의 씨앗(→ L3 창발물질) $\square$ |
| [04. 연속체 극한](./ch2-coupled-normal-modes/04-continuum-limit.md) | **사슬 → 줄** — $N\to\infty$, $a\to0$, $ka$ 고정 → $\partial_t^2 u=c^2\partial_x^2 u$, $c=a\omega_0$. 이산 정규모드 → 연속 파동. 장론의 입구(→ classical-field-theory 다리) $\square$ |
| [05. 모드의 직교성과 전개](./ch2-coupled-normal-modes/05-mode-orthogonality.md) | **중첩 원리** — 임의 운동 = $\sum_n c_n\,(\text{정규모드})_n$, 직교성으로 계수 추출. 이것이 곧 푸리에 전개의 유한 차원판. 푸리에로 가는 입구(→ Ch4) $\square$ |

</details>

<br/>

### 🔹 Chapter 3: 파동방정식

> **핵심 질문:** 줄·관·탄성체에서 $\partial_t^2 u=c^2\partial_x^2 u$ 를 제1원리(뉴턴 + 후크)에서 어떻게 끌어내는가? 달랑베르 해와 정상파·배음은 경계조건에서 어떻게 갈리는가? 파동의 에너지와 운동량은 어떻게 흐르고, *군속도와 위상속도의 결정적 차이* 는 무엇인가? 분산매질에서 펄스가 *왜* 퍼지고, 파속이 $c$ 보다 빨라도 정보속도는 왜 $c$ 를 못 넘는가? 계면에서 반사·투과를 정하는 임피던스 정합이란?

<details>
<summary><b>파동방정식 유도부터 경계·계면까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·현상·검증 |
|------|---------------------|
| [01. 파동방정식 유도](./ch3-wave-equation/01-wave-equation-derivation.md) | **제1원리** — 장력 $T$ 의 줄 토막에 뉴턴 법칙, 작은 기울기 근사 → $\partial_t^2 u=(T/\mu)\partial_x^2 u$, $c=\sqrt{T/\mu}$. 관·탄성체도 같은 꼴. **경계**: 큰 진폭에서 비선형 보정 $\square$ |
| [02. 진행파와 정상파](./ch3-wave-equation/02-traveling-standing-waves.md) | **달랑베르 해** — $u=f(x-ct)+g(x+ct)$. 경계조건 → 고유모드 $\sin(n\pi x/L)$, 배음 $\omega_n=n\omega_1$. 진행파의 중첩 = 정상파. 현·관의 화음 $\square$ |
| [03. 파동의 에너지·운동량](./ch3-wave-equation/03-wave-energy-momentum.md) | **에너지 흐름** — 에너지 밀도와 포인팅류 흐름 $S=-T\,\partial_t u\,\partial_x u$. **결정적 구분**: $v_g=d\omega/dk$ 가 에너지·정보의 속도, $v_p=\omega/k$ 는 마루의 속도 $\square$ |
| [04. 분산과 소산](./ch3-wave-equation/04-dispersion-dissipation.md) | **펄스의 붕괴** — 분산매질 $\omega(k)$ 비선형 → 성분별 위상속도 차이로 펄스 퍼짐. **파속 ≠ 정보속도**: $v_p>c$ 가능하나 신호 전단(front)은 $\le c$(인과율) $\square$ |
| [05. 경계와 계면](./ch3-wave-equation/05-boundary-interface.md) | **반사·투과** — 임피던스 $Z=\sqrt{T\mu}$ 의 불연속에서 반사계수 $r=(Z_1-Z_2)/(Z_1+Z_2)$. 임피던스 정합 = 무반사, 전반사. 빛 버전으로 연결(→ electromagnetism 다리) $\square$ |

</details>

<br/>

### 🔹 Chapter 4: 푸리에 — 세계를 진동으로 분해

> **핵심 질문:** 주기함수가 *왜* 조화 모드의 합인가, 그리고 불연속에서 깁스 현상은 왜 사라지지 않는가? 비주기로 확장한 푸리에 변환에서 시간↔진동수 쌍대성은 무엇을 뜻하는가? 가우스 펄스의 폭과 대역폭의 곱 $\Delta t\,\Delta\omega\ge1/2$ 는 *어떻게* 양자 불확정성의 선조인가? 임펄스 응답·그린함수·합성곱으로 모든 LTI 시스템이 *왜* 같은 언어를 쓰는가? 그리고 스펙트럼·잡음이 측정의 한계를 어떻게 정하는가?

<details>
<summary><b>푸리에 급수부터 스펙트럼과 신호까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·현상·검증 |
|------|---------------------|
| [01. 푸리에 급수](./ch4-fourier/01-fourier-series.md) | **주기함수 = 조화 모드의 합** — $f(t)=\sum_n c_n e^{in\omega t}$, 직교성으로 $c_n$ 추출(정규모드 전개의 연속판). **깁스 현상**: 불연속에서 $\sim9\%$ 오버슈트가 항 수를 늘려도 안 사라짐 $\square$ |
| [02. 푸리에 변환](./ch4-fourier/02-fourier-transform.md) | **비주기로 확장** — $\tilde f(\omega)=\int f(t)e^{-i\omega t}dt$. 시간↔진동수 쌍대성, 좁은 시간 신호 = 넓은 스펙트럼. 합성곱 정리 $\widetilde{f*g}=\tilde f\tilde g$ $\square$ |
| [03. 불확정성(고전)](./ch4-fourier/03-classical-uncertainty.md) | **고전이 먼저** — 가우스 펄스 $\Delta t\cdot\Delta\omega=1/2$(최소), 일반 신호 $\ge1/2$. 펄스↔대역폭의 거래. $\hbar$ 곱하면 $\Delta x\,\Delta p\ge\hbar/2$, 양자 불확정성의 선조(→ L3) $\square$ |
| [04. 선형계와 임펄스 응답](./ch4-fourier/04-impulse-response.md) | **LTI의 보편성** — 임펄스 응답 $h(t)$ = 그린함수, 출력 = 입력 $*\,h$. 주파수 영역에서 곱셈(전달함수). 모든 선형 시불변계의 공통 언어 $\square$ |
| [05. 스펙트럼과 신호](./ch4-fourier/05-spectrum-signal.md) | **파워 스펙트럼** — $\lvert\tilde f(\omega)\rvert^2$, 잡음의 스펙트럼 밀도. 측정의 한계(대역폭·잡음 바닥)가 분해능을 정함(→ L0 measurement, → L2) $\square$ |

</details>

<br/>

### 🔹 Chapter 5: 공명과 응답

> **핵심 질문:** 진자·LC회로·분자 흡수선·타코마 다리가 *왜 같은 방정식* $m\ddot x+\gamma\dot x+kx=F_0\cos\omega t$ 인가? 외부 자극에 대한 1차 응답(선형응답)과 감수율은 어떻게 정의되고, 요동-소산으로 어떻게 이어지는가? $Q$값은 에너지 저장 대 손실을 어떻게 재고, 공진기의 선폭과 어떻게 연결되는가? 그네 타기·진동수 두 배 불안정 같은 파라메트릭 공명은 강제 공명과 *어떻게 다른가*?

<details>
<summary><b>공명의 보편성부터 파라메트릭 공명까지 (4개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·현상·검증 |
|------|---------------------|
| [01. 공명의 보편성](./ch5-resonance-response/01-resonance-universality.md) | **같은 방정식** — 진자·LC·분자·다리 모두 $m\ddot x+\gamma\dot x+kx=F_0\cos\omega t$. 변수만 다르고 수학은 하나. 타코마 다리의 교훈(공명 ≠ 단순 진동수 일치, 자려진동도)(→ classical-mechanics) $\square$ |
| [02. 선형응답 이론](./ch5-resonance-response/02-linear-response.md) | **1차 응답** — 약한 외부장 $h$ 에 $\delta\langle x\rangle=\chi(\omega)h$, 흡수 $\propto\mathrm{Im}\,\chi$. 인과율 → 크라머스-크로니히 관계. 요동-소산으로 가는 입구(→ L2 fluctuations) $\square$ |
| [03. $Q$값과 손실](./ch5-resonance-response/03-q-factor.md) | **품질 인자** — $Q=\omega_0/\Delta\omega$ = $2\pi\times$(저장/주기당 손실). 공진기의 선폭, 분자 흡수선 폭과의 관계. 높은 $Q$ = 날카로운 공명·긴 울림 $\square$ |
| [04. 파라메트릭·비선형 공명](./ch5-resonance-response/04-parametric-resonance.md) | **매개변수 구동** — 그네 타기: 길이를 $2\omega_0$ 로 변조 → 불안정 성장(Mathieu 방정식). 강제 공명과 달리 진폭이 지수적으로. 진동수 두 배 불안정(→ chaos) $\square$ |

</details>

<br/>

### 🔹 Chapter 6: 빛·소리·물결 — 파동의 현상

> **핵심 질문:** 간섭은 *왜* 중첩의 직접 귀결이고, 결맞음(coherence)은 무엇을 뜻하는가? 회절은 호이겐스 원리에서 어떻게 나오고, 분해능 한계는 어디서 오는가? 운동하는 원천의 도플러와 마하 원뿔(충격파)은 차원 논증으로 어떻게 잡히는가? 소리 속도는 차원 복원으로 어떻게 추정되는가? 깊은/얕은 물의 표면파는 *왜* 분산하고, 쓰나미가 군속도로 어떻게 설명되는가?

<details>
<summary><b>간섭부터 물결과 분산까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·현상·검증 |
|------|---------------------|
| [01. 간섭](./ch6-wave-phenomena/01-interference.md) | **중첩의 직접 귀결** — 두 슬릿 $\Delta\phi=2\pi d\sin\theta/\lambda$, 보강/상쇄 무늬. **결맞음**: 위상 상관이 있어야 안정한 무늬. 간섭계의 원리 $\square$ |
| [02. 회절](./ch6-wave-phenomena/02-diffraction.md) | **호이겐스 원리** — 모든 파면점이 2차 구면파의 원천. 단일 슬릿 첫 영점 $\sin\theta=\lambda/a$. **분해능 한계**: 레일리 기준 $\theta\approx1.22\lambda/D$(→ L0 measurement) $\square$ |
| [03. 도플러와 충격파](./ch6-wave-phenomena/03-doppler-shock.md) | **운동하는 원천** — $f'=f(1\pm v/c_s)^{\mp1}$. 초음속에서 마하 원뿔 $\sin\theta=c_s/v$. 차원 논증으로 구조 파악(→ L0 dimensional, → L4 상대론판) $\square$ |
| [04. 음파와 매질](./ch6-wave-phenomena/04-sound-waves.md) | **소리 속도** — $c_s=\sqrt{B/\rho}$(기체 $\sqrt{\gamma P/\rho}$), 차원 복원으로 추정. 종파·압력파의 기초, 음향 임피던스(→ L0 dimensional) $\square$ |
| [05. 물결과 분산](./ch6-wave-phenomena/05-water-waves.md) | **표면파의 분산** — $\omega^2=gk\tanh(kh)$, 깊은 물 $\omega=\sqrt{gk}$(분산), 얕은 물 $\omega=k\sqrt{gh}$(비분산). 쓰나미 = 얕은 물 파, 군속도로 에너지 전달 $\square$ |

</details>

<br/>

### 🔹 Chapter 7: 종합 · 계산

> **핵심 질문:** 파동방정식을 유한차분(FDTD)으로 풀 때 CFL 조건 $c\Delta t/\Delta x\le1$ 은 *왜* 안정성의 경계인가? 연성 진동자의 정규모드를 고유값 문제로 풀어 모드 형상을 어떻게 시각화하는가? FFT로 신호를 스펙트럼으로 분해하고 깁스 현상·불확정성을 어떻게 관측하는가? 파동방정식과 슈뢰딩거 방정식은 *어떻게 이어지고* 물질파의 분산관계는 무엇인가? 그리고 종합 — *왜 진동이 물리의 기본 언어인가*?

<details>
<summary><b>파동방정식 수치해부터 종합까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·현상·검증 |
|------|---------------------|
| [01. 파동방정식 수치해](./ch7-synthesis-numerical/01-wave-fdtd.md) | **FDTD + CFL** — $u_{i}^{n+1}=2u_i^n-u_i^{n-1}+C^2(u_{i+1}^n-2u_i^n+u_{i-1}^n)$, Courant $C=c\Delta t/\Delta x$. **경계**: $C\le1$ 안정, $C>1$ 발산을 직접 관찰. 정상파·간섭 재현(Python) $\square$ |
| [02. 정규모드 수치](./ch7-synthesis-numerical/02-normal-modes-numerical.md) | **고유값 문제** — 강성행렬 $K$, $\texttt{eigh}(M^{-1}K)$ → 고유진동수·모드 형상. 직교성 수치 확인, 모드 형상 시각화(Python) $\square$ |
| [03. FFT 실습](./ch7-synthesis-numerical/03-fft-lab.md) | **신호 → 스펙트럼** — `np.fft`, 필터링, 깁스 현상 관찰. 가우스 펄스의 $\Delta t\cdot\Delta\omega\gtrsim0.5$ 직접 측정(Python) $\square$ |
| [04. 파동→양자 다리](./ch7-synthesis-numerical/04-wave-to-quantum.md) | **파동방정식 → 슈뢰딩거** — 분산관계 $\omega=\hbar k^2/2m$ 의 물질파, 군속도 = 입자속도 $v_g=p/m$. 고전 불확정성 → 양자 불확정성(→ L3) $\square$ |
| [05. 종합](./ch7-synthesis-numerical/05-synthesis.md) | **왜 진동이 기본 언어인가** — 평형 2차 전개 → SHM → 정규모드 → 연속체 → 파동 → 푸리에 → 양자·장. 정규모드와 푸리에의 보편성이 물리 전체를 관통(→ classical-field-theory, L3) |

</details>

---

> 🆕 **2026-06 최신 업데이트**: Ch1-01 의 SHM 보편성을 평형 2차 전개로 일관 유도, Ch2-04 의 연속체 극한을 $c=a\omega_0$ 까지 차원 명시, Ch3-04 의 *파속 ≠ 정보속도* 를 신호 전단(front velocity) 논증으로 보강, Ch4-03 의 고전 불확정성 $\Delta t\,\Delta\omega\ge1/2$ 를 가우스 최소화로 FFT 측정, Ch5-02 의 선형응답을 크라머스-크로니히로 연결, Ch7-01 의 CFL 안정성 경계를 $C>1$ 발산으로 수치 재현, Ch7-04 의 파동→슈뢰딩거 다리를 물질파 분산관계로 — **10-섹션 Principle → Boundary → Emergence 골격이 전체 34개 문서에서 일관** 됩니다.

## 📐 문서 형식 — Principle → Boundary → Emergence

모든 문서는 **Physis 표준 10-섹션** 으로 작성되고, 마지막 세 단(Principle · Boundary · Emergence)으로 종결됩니다.

| # | 섹션 | 내용 |
|:-:|------|------|
| 1 | 🎯 **핵심 질문** | 어떤 진동/파동 현상을, 어떤 원리(평형 2차 전개·연속체 극한)에서 유도하나 |
| 2 | 🌍 **어디서 나타나나** | 이 진동 구조가 작동하는 물리 장면 |
| 3 | 🔍 **직관의 함정** | "공명=진동수 일치"·"파속=정보속도" 같은 오해 |
| 4 | ⚙️ **제1원리 유도** | **평형 2차 전개 / 연속체 극한** 에서 방정식을 끌어낸다 |
| 5 | 🧪 **실험·관측 증거** | 간섭·회절·공명 곡선·분산의 실측, 효과 크기 |
| 6 | 🔬 **경계** | SHM·선형 근사가 깨지는 곳 (큰 진폭·강한 분산·비선형) |
| 7 | 🧬 **횡단 원리** | 최소작용·정보(불확정성)·창발이 여기서 어떻게 반복되나 |
| 8 | 🪜 **창발** | 위 레이어(양자·장론·중력파)에서 무엇이 나타나나 |
| 9 | 📐 **예측·반증** | 분산관계·공명 폭 등 검증 가능한 예측 |
| 10 | 🤔 **다음 질문** | 다음 문서/레이어로의 연결 |

```
🧩 Principle — 어떤 근사/극한에서 진동·파동이 나오나 (평형 2차 전개·연속체 극한)
🔬 Boundary  — SHM·선형 근사가 깨지는 조건 (큰 진폭·강한 분산·비선형 공명)
🪜 Emergence — 위 레이어가 같은 구조로 낳는 것 (양자·장론·중력파) + 검증 실험
```

> 📚 **연습문제 총 102개** (34 문서 × 3): **기초 / 심화 / 논문 비평** 3-tier, 모두 `<details>` 펼침 해설. 평형 2차 전개 손 유도부터 정규모드 고유값, 달랑베르 해, 군속도·위상속도 구분, 푸리에 불확정성, 공명 곡선·$Q$값, 분산관계까지 단계적 심화.
>
> 🧮 **수치 실험 총 56개** (문서당 1~4개 — `### 실험 N` 형식): Python 3 + numpy + scipy + matplotlib. 정규모드 고유값·모드 형상 · 파동 FDTD(CFL) 안정/발산 · FFT 시간-진동수 불확정성 · 공명 곡선·위상 스캔 · 분산관계 $v_p$ vs $v_g$ · 간섭/회절 패턴. 모든 코드 블록은 실행 검증을 거쳤습니다.
>
> 🧭 **푸터 네비게이션**: 각 문서 하단에 `◀ 이전 / 📚 README / 다음 ▶` 링크. 챕터 경계에서도 다음 챕터 첫 문서로 연결.

---

## 🏆 핵심 결과 인덱스

이 레포에서 **완전한 유도** 또는 **numpy/scipy 검증** 을 제공하는 대표 결과 모음입니다. 각 문서에서 $\square$ 로 종결되는 유도 또는 `results/` 하의 그림을 확인할 수 있습니다.

| 결과 | 서술 | 출처 문서 |
|------|------|----------|
| **SHM 보편성** | 안정 평형 → $\omega_0=\sqrt{V''/m}$, 작은 진동은 무조건 SHM | [Ch1-01](./ch1-simple-harmonic/01-why-shm-everywhere.md) |
| **진자 주기 보정** | $T=T_0(1+\tfrac1{16}\theta_0^2+\cdots)$ — 등시성의 깨짐 | [Ch1-05](./ch1-simple-harmonic/05-nonlinear-oscillation.md) |
| **공명 곡선** | $A(\omega)\propto[(\omega_0^2-\omega^2)^2+(\gamma\omega)^2]^{-1/2}$ | [Ch1-04](./ch1-simple-harmonic/04-driven-resonance.md) |
| **정규모드 고유값** | $\det(K-\omega^2 M)=0$, 모드의 $M$-직교성 | [Ch2-02](./ch2-coupled-normal-modes/02-normal-modes.md) |
| **격자 분산관계** | $\omega(k)=2\omega_0\lvert\sin(ka/2)\rvert$, 가장자리 $v_g\to0$ | [Ch2-03](./ch2-coupled-normal-modes/03-chain-dispersion.md) |
| **연속체 극한** | 사슬 $\to$ 줄, $\partial_t^2 u=c^2\partial_x^2 u$, $c=a\omega_0$ | [Ch2-04](./ch2-coupled-normal-modes/04-continuum-limit.md) |
| **달랑베르 해** | $u=f(x-ct)+g(x+ct)$, 정상파 $\omega_n=n\omega_1$ | [Ch3-02](./ch3-wave-equation/02-traveling-standing-waves.md) |
| **세 속도 구분** | $v_p=\omega/k\ne v_g=d\omega/dk$, $v_{\text{정보}}\le c$ | [Ch3-04](./ch3-wave-equation/04-dispersion-dissipation.md) |
| **임피던스 반사** | $r=(Z_1-Z_2)/(Z_1+Z_2)$, 정합 = 무반사 | [Ch3-05](./ch3-wave-equation/05-boundary-interface.md) |
| **고전 불확정성** | $\Delta t\cdot\Delta\omega\ge1/2$ (가우스 최소) | [Ch4-03](./ch4-fourier/03-classical-uncertainty.md) |
| **임펄스 응답** | 출력 = 입력 $*\,h$, 전달함수 $\tilde h(\omega)$ | [Ch4-04](./ch4-fourier/04-impulse-response.md) |
| **공명 보편성** | 진자·LC·분자·다리 = $m\ddot x+\gamma\dot x+kx=F_0\cos\omega t$ | [Ch5-01](./ch5-resonance-response/01-resonance-universality.md) |
| **선형응답·감수율** | $\delta\langle x\rangle=\chi(\omega)h$, 크라머스-크로니히 | [Ch5-02](./ch5-resonance-response/02-linear-response.md) |
| **$Q$값과 선폭** | $Q=\omega_0/\Delta\omega$ = $2\pi\times$저장/손실 | [Ch5-03](./ch5-resonance-response/03-q-factor.md) |
| **회절 분해능** | 레일리 기준 $\theta\approx1.22\lambda/D$ | [Ch6-02](./ch6-wave-phenomena/02-diffraction.md) |
| **물결 분산** | $\omega^2=gk\tanh(kh)$, 쓰나미 = 얕은 물 파 | [Ch6-05](./ch6-wave-phenomena/05-water-waves.md) |
| **CFL 안정성** | $C=c\Delta t/\Delta x\le1$ 안정, $C>1$ 발산 | [Ch7-01](./ch7-synthesis-numerical/01-wave-fdtd.md) |
| **파동→슈뢰딩거** | 물질파 $\omega=\hbar k^2/2m$, $v_g=p/m$ | [Ch7-04](./ch7-synthesis-numerical/04-wave-to-quantum.md) |

> 💡 **챕터별 문서·결과 수** (목표):
>
> | 챕터 | 문서 수 | $\square$ 유도 | 수치 실험 | 연습문제 |
> |------|---------|---------------|-----------|----------|
> | Ch1 단순조화진동 | 5 | 21 | 5 | 15 |
> | Ch2 연성·정규모드 | 5 | 7 | 5 | 15 |
> | Ch3 파동방정식 | 5 | 12 | 14 | 15 |
> | Ch4 푸리에 | 5 | 5 | 5 | 15 |
> | Ch5 공명과 응답 | 4 | 11 | 4 | 12 |
> | Ch6 파동의 현상 | 5 | 6 | 10 | 15 |
> | Ch7 종합·계산 | 5 | 16 | 13 | 15 |
> | **합계** | **34** | **78** | **56** | **102** |
>
> 연습문제는 문서당 3개 (기초/심화/논문 비평, 모두 `<details>` 해설) 로 총 **102개**, 수치 실험은 문서당 1~4개 (`### 실험 N` 형식) 로 총 **56개** 입니다.

---

## 💻 실험 환경

모든 챕터의 검증은 아래 환경에서 재현 가능합니다 (GPU 불필요 — 순수 numpy/scipy 기반).

```bash
# requirements.txt
numpy==1.26.0
scipy==1.11.0
matplotlib==3.8.0
jupyter==1.0.0
```

```bash
# 환경 설치 (CPU only, 1분 내)
pip install numpy==1.26.0 scipy==1.11.0 matplotlib==3.8.0 jupyter==1.0.0

jupyter notebook
```

```python
# 대표 실험 ① — 정규모드 = 고유값 문제 (Ch2-02, Ch7-02)
import numpy as np
import matplotlib.pyplot as plt

n = 10
# 연성 질량-용수철 사슬의 강성행렬 (양 끝 고정)
K = 2*np.eye(n) - np.eye(n, k=1) - np.eye(n, k=-1)
w2, modes = np.linalg.eigh(K)            # 진동수² 와 정규모드
print("정규모드 진동수(낮은 3개):", np.sqrt(w2)[:3])
# 모드 직교성 확인: modes.T @ modes ≈ I
print("직교성 오차:", np.abs(modes.T @ modes - np.eye(n)).max())

# ─────────────────────────────────────────────
# 대표 실험 ② — 파동방정식 FDTD + CFL 안정성 (Ch7-01)
#   u_tt = c² u_xx 를 유한차분; Courant 수 C = cΔt/Δx
#   → C≤1 안정, C>1 발산을 직접 관찰 (안정성의 경계)
def wave1d(C, N=400, steps=600):
    x = np.arange(N)
    u = np.exp(-((x - N//2)/10.0)**2)    # 가우스 초기 펄스
    u_old = u.copy()
    for _ in range(steps):
        u_new = np.zeros_like(u)
        u_new[1:-1] = (2*u[1:-1] - u_old[1:-1]
                       + C**2*(u[2:] - 2*u[1:-1] + u[:-2]))
        u_old, u = u, u_new              # C>1 이면 폭발
    return u
stable   = wave1d(0.9)                   # 안정
unstable = wave1d(1.1)                   # 발산 (오버플로 경향)
print("C=0.9 최대진폭:", np.abs(stable).max(),
      "| C=1.1 최대진폭:", np.abs(unstable).max())

# ─────────────────────────────────────────────
# 대표 실험 ③ — FFT 시간-진동수 불확정성 (Ch4-03, Ch7-03)
#   가우스 펄스의 폭 Δt 와 그 FFT 폭 Δω 의 곱이 ≳ 1/2 임을 측정
t = np.linspace(-5, 5, 1024); dt = t[1]-t[0]
sig = np.exp(-t**2)                       # Δt ∝ 1/√2
spec = np.abs(np.fft.fftshift(np.fft.fft(sig)))
w = np.fft.fftshift(np.fft.fftfreq(len(t), d=dt))*2*np.pi
def rms_width(x, f):
    f = f/np.trapz(f, x); m = np.trapz(x*f, x)
    return np.sqrt(np.trapz((x-m)**2*f, x))
dt_w = rms_width(t, sig**2); dw_w = rms_width(w, spec**2)
print(f"Δt·Δω = {dt_w*dw_w:.3f}  (≥ 0.5, 가우스에서 최소)")

# ─────────────────────────────────────────────
# 대표 실험 ④ — 공명 곡선·위상 지연 (Ch1-04, Ch5-01)
#   강제 감쇠 진동자 A(ω), φ(ω) 스캔 → 봉우리·Q·위상 0→π
w0, gamma = 1.0, 0.1
w = np.linspace(0, 2, 400)
A   = 1/np.sqrt((w0**2-w**2)**2 + (gamma*w)**2)
phi = np.arctan2(gamma*w, w0**2-w**2)
print("공명 봉우리 ω ≈", w[np.argmax(A)], "| Q ≈", w0/gamma)

# ─────────────────────────────────────────────
# 대표 실험 ⑤ — 분산관계와 군속도 (Ch2-03, Ch3-04)
#   격자 사슬 ω(k)=2ω₀|sin(k/2)| 의 v_phase vs v_group
k = np.linspace(0.01, np.pi, 200)
omega = 2*np.abs(np.sin(k/2))
v_phase = omega/k
v_group = np.gradient(omega, k)
print("가장자리 v_group →", v_group[-1], "(→ 0, 정상파)")
```

---

## 🗺️ 추천 학습 경로

<details>
<summary><b>🟢 "진동·파동의 직관을 빠르게 잡고 싶다" — 입문 투어 (1주, 약 10~12시간)</b></summary>

<br/>

```
Day 1  Ch1-01  왜 SHM이 어디에나
       Ch1-02  조화진동자의 해부
Day 2  Ch1-03  감쇠 진동
       Ch1-04  강제진동과 공명
Day 3  Ch2-01  두 개의 연성 진동자
       Ch2-02  정규모드
Day 4  Ch2-04  연속체 극한
       Ch3-01  파동방정식 유도
Day 5  Ch3-02  진행파와 정상파
       Ch4-01  푸리에 급수
Day 6  Ch4-03  불확정성(고전)
       Ch5-01  공명의 보편성
Day 7  Ch6-01  간섭
       Ch7-05  종합
```

</details>

<details>
<summary><b>🟡 "정규모드·파동·푸리에를 정복한다" — 이론 집중 (2주, 약 22~26시간)</b></summary>

<br/>

```
1주차 — 진동·정규모드·파동
  Day 1  Ch1 전체            SHM 보편성 + 감쇠 + 공명 + 비선형
  Day 2  Ch2-01~03           연성 + 정규모드 + 분산관계
  Day 3  Ch2-04~05           연속체 극한 + 모드 직교성
  Day 4  Ch3-01~03           파동방정식 + 달랑베르 + 에너지
  Day 5  Ch3-04~05           분산·소산 + 경계·계면
  Day 6  Ch4-01~02           푸리에 급수 + 변환
  Day 7  Ch4-03~05           불확정성 + 임펄스 응답 + 스펙트럼

2주차 — 공명·현상·종합
  Day 1  Ch5-01~02           공명 보편성 + 선형응답
  Day 2  Ch5-03~04           Q값 + 파라메트릭 공명
  Day 3  Ch6-01~02           간섭 + 회절
  Day 4  Ch6-03~05           도플러·충격파 + 음파 + 물결
  Day 5  Ch7-01~02           FDTD + 정규모드 수치
  Day 6  Ch7-03~04           FFT + 파동→양자
  Day 7  Ch7-05              종합
```

</details>

<details>
<summary><b>🔴 "진동·파동의 수학을 완전 정복한다" — 전체 정복 (7주, 약 35~45시간 + 실험 재현 14~18시간)</b></summary>

<br/>

```
1주차  Chapter 1 — 단순조화진동
        → 평형 2차 전개 → SHM 보편성 손 유도
        → 감쇠 세 영역 판별식 손 분석
        → 공명 곡선·Q값 손 계산

2주차  Chapter 2 — 연성·정규모드
        → 정규모드 고유값 문제 손 풀이
        → 격자 분산관계 ω(k) 손 유도
        → 연속체 극한 → 파동방정식 손 유도

3주차  Chapter 3 — 파동방정식
        → 줄에서 파동방정식 제1원리 유도
        → 달랑베르 해 + 정상파 배음
        → 군속도 vs 위상속도 vs 정보속도 구분

4주차  Chapter 4 — 푸리에
        → 푸리에 급수·변환 손 유도
        → Δt·Δω ≥ 1/2 가우스 최소화 손 증명
        → 임펄스 응답·합성곱 정리

5주차  Chapter 5 — 공명과 응답
        → 진자·LC·분자·다리 같은 방정식 확인
        → 선형응답·크라머스-크로니히
        → 파라메트릭 공명(Mathieu) 불안정

6주차  Chapter 6 — 파동의 현상
        → 간섭·회절·분해능 한계
        → 도플러·마하 원뿔 차원 논증
        → 물결 분산 ω²=gk tanh(kh)

7주차  Chapter 7 — 종합·계산
        → FDTD CFL 안정성 직접 측정
        → FFT 불확정성 실측
        → 파동→슈뢰딩거 다리 + "왜 진동이 기본 언어인가" 종합
```

</details>

---

## 🔗 연관 레포지토리

| 레포 | 주요 내용 | 연관 챕터 |
|------|----------|-----------|
| [approximation-perturbation-distilled](https://github.com/iq-ai-lab) | 평형 2차 전개 · 약한 비선형 섭동 | **Ch1-01·05** (SHM 보편성·비선형) — **필수 선행 (L0)** |
| [variational-principles-distilled](https://github.com/iq-ai-lab) | 최소작용 · 작은 진동 라그랑지안 | **Ch1·Ch3** (진동·파동의 변분 토대) — 선행 (L0) |
| [dimensional-scaling-distilled](https://github.com/iq-ai-lab) | 무차원화 · 차원 복원 | **Ch6-03·04** (도플러·소리 속도) — 시너지 (L0) |
| [classical-mechanics-distilled](https://github.com/iq-ai-lab) | 작은 진동 · 정규모드 역학 | **Ch2, Ch5-01** (정규모드·공명) — 토대 (L1) |
| [electromagnetism-distilled](https://github.com/iq-ai-lab) | 전자기파 = 파동방정식의 빛 버전 | **Ch3-05, Ch6-01·02** (계면·간섭·회절) — 시너지 (L1) |
| [classical-field-theory-distilled](https://github.com/iq-ai-lab) | 연속체 극한 · 장(field) | **Ch2-04, Ch7-05** (사슬→줄→장) — 시너지 (L1) |
| [chaos-distilled](https://github.com/iq-ai-lab) | 비선형 · 파라메트릭 공명 | **Ch1-05, Ch5-04** (비선형·파라메트릭) — 시너지 (L1) |
| [fluctuations-information-distilled](https://github.com/iq-ai-lab) | 선형응답 · 요동-소산 | **Ch5-02** (감수율 χ) — 창발 (L2) |
| [quantum-mechanics-distilled](https://github.com/iq-ai-lab) | 슈뢰딩거 · 물질파 · 불확정성 | **Ch4-03, Ch7-04** (불확정성·파동→양자) — 창발 (L3) |
| [quantum-field-theory-distilled](https://github.com/iq-ai-lab) | 장 = 무한개 정규모드 진동자 | **Ch2-02·05** (정규모드) — 창발 (L3) |
| [general-relativity-distilled](https://github.com/iq-ai-lab) | 중력파 · 상대론적 도플러 | **Ch6-03** (도플러·충격파) — 창발 (L4) |
| [least-action-everywhere](https://github.com/iq-ai-lab) | 변분에서 파동방정식 | **Ch3-01, Ch7-05** (제1원리·종합) — 창발 (L6) |

> 💡 이 레포는 **"평형 근처에선 모든 것이 진동하고, 푸리에는 세계를 진동으로 분해하며, 진동이 깨지고 이어지는 곳에 새 물리가 있다"** 에 집중합니다. L0 의 **approximation-perturbation**(평형 2차 전개 = SHM의 기원)을 먼저 익히면 Chapter 1(SHM 보편성)이 자연스럽습니다. 그리고 이 레포에서 만난 정규모드·고전 불확정성·파동방정식은 위 레이어(**L2 fluctuations · L3 quantum·QFT · L4 GR · L6 least-action**)에서 *다시, 더 깊게* 쓰입니다.

---

## 📖 Reference

### 🏛️ 진동·파동의 고전
- **Vibrations and Waves** (A.P. French, 1971) — 진동·파동의 표준 입문, *이 레포의 골격*
- **The Physics of Waves** (Howard Georgi, 1993) — 정규모드·분산을 깊이 있게 (무료 공개)
- **Waves** (Berkeley Physics Course Vol.3, Frank Crawford, 1968) — 파동의 직관
- **The Feynman Lectures on Physics** Vol.I Ch.21–25, 47–51 — 진동·공명·파동·푸리에의 명강의

### 📐 푸리에·수리물리
- **Mathematical Methods for Physicists** (Arfken, Weber, Harris, 2012) — 푸리에·그린함수
- **The Fourier Transform and Its Applications** (Bracewell, 2000) — 푸리에의 표준
- **Fourier Analysis** (T.W. Körner, 1988) — 깁스 현상·수렴의 엄밀

### 🌊 파동·연속체·음향
- **Waves in Fluids** (James Lighthill, 1978) — 분산·군속도·충격파
- **The Theory of Sound** (Lord Rayleigh, 1877) — 음향·공명의 고전
- **Fundamentals of Acoustics** (Kinsler et al., 2000) — 음파·임피던스

### 🔬 비선형·응용
- **Nonlinear Oscillations** (Nayfeh & Mook, 1979) — 비선형 진동 (→ L0 approximation, → chaos)
- **Optics** (Eugene Hecht, 2016) — 간섭·회절·결맞음
- **Classical Mechanics** (Goldstein, 2002) — 작은 진동·정규모드의 역학적 토대

---

<div align="center">

**⚛️ The Knowledge Tetrad**

*Physis 의 모든 문서는 지식이 제 자리를 얻는 네 가지 방식으로 검증된다 —*

**🧩 Derive** (제1원리에서 유도되는가) · **🔬 Boundary** (경계에서 살아남는가) · **🪜 Emergence** (위 레이어에서 창발하는가) · **📐 Falsify** (반증 가능한 예측을 내놓는가)

<br/>

**⭐️ 도움이 되셨다면 Star 를 눌러주세요!**

Made with 🌊 by [IQ AI Lab](https://github.com/iq-ai-lab) · **Physis** Layer 1

<br/>

***Derive, don't accept. From the fewest principles, the widest world.***

<br/>

*"$x=A\cos(\omega t+\phi)$ 를 외우는 것과 — 평형 2차 전개에서 SHM이 *왜* 어디에나인지를 손으로 유도하고 · 정규모드를 고유값 문제로 풀어 직교성을 numpy 로 확인하며 · 사슬의 연속체 극한에서 파동방정식 $u_{tt}=c^2u_{xx}$ 를 끌어내고 · 군속도·위상속도·정보속도를 정확히 구분하며 · 푸리에의 $\Delta t\,\Delta\omega\ge\tfrac12$ 가 양자 불확정성의 선조임을 FFT 로 측정하고 · 진자·LC·분자·다리가 한 방정식임을 보이며 · 파동방정식이 슈뢰딩거로 이어지는 다리를 건너는 것 — 이 모든 '왜' 와 '언제' 를 직접 유도할 수 있는 것은 다르다."*

</div>
