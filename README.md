<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b1d3a,50:1f4e79,100:2e86c1&height=200&section=header&text=GripGuard%20EV6&fontColor=ffffff&fontSize=58&fontAlignY=36&desc=Road-aware%20Slip%20Ratio%20Torque%20Control%20for%20an%20Electric%20Vehicle&descAlignY=58&descSize=16&animation=fadeIn" width="100%">

### 🧊 빙판에서 바퀴가 헛돌기 전에, 토크부터 줄인다

**EV6 제원 기반 노면 마찰 특성 및 슬립률 토크 제어 연구**
<br><sub>공주대학교 미래자동차공학과 졸업논문 · 조민경 · 지도교수 박현종 · 2026</sub>

<br>

![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=for-the-badge&logo=mathworks&logoColor=white)
![Simulink](https://img.shields.io/badge/Simulink-E16737?style=for-the-badge&logo=mathworks&logoColor=white)
![Control](https://img.shields.io/badge/PI_Slip_Control-1f4e79?style=for-the-badge)
![Tire](https://img.shields.io/badge/Magic_Formula-2e86c1?style=for-the-badge)
![EV6](https://img.shields.io/badge/Kia_EV6_spec-05141F?style=for-the-badge)
![Solo](https://img.shields.io/badge/개인_연구-334155?style=for-the-badge)

<br>

| 🧊 빙판 최대 슬립률 | ⚡ 출력 제한(168 kW) 조건 | 🛣 노면 분류 정확도 | 🔁 MATLAB ↔ Simulink |
|:---:|:---:|:---:|:---:|
| **0.783 → 0.139**<br><sub>−82.3 %</sub> | **0.458 → 0.139**<br><sub>−69.7 %</sub> | **96.42 %**<br><sub>노이즈 포함</sub> | **RMSE 4.28×10⁻⁵**<br><sub>슬립률 기준</sub> |

</div>

<br>

## 📌 한눈에 보기

| | |
|---|---|
| **문제** | 전기차는 모터 토크가 즉시 크게 전달된다. 노면이 받아줄 수 있는 힘보다 토크가 크면 **바퀴만 헛돌고 차는 나아가지 못한다** |
| **질문** | ① 슬립률을 되먹임하는 토크 제어로 과도 슬립을 줄일 수 있는가?<br>② 노면을 추정해 제어 목표를 바꾸면 더 효과적인가? |
| **방법** | 종방향 단일 바퀴 모델(상태 v, ω) + Magic Formula 타이어 + **PI 슬립 제어기**(목표 λ\* = 0.10) + **노면 추정기** |
| **차량** | 기아 EV6 공칭 제원 반영 — 1,985 kg · 168 kW / 350 Nm · 235/55R19 · 감속비 10.65 |
| **실험** | 기준 모델 실험 1~4 → EV6 제원 모델 실험 5~7 → 출력 제한 재검증 · 구현 일치성 검증 |
| **도구** | MATLAB(스크립트 · RK4) · Simulink |

> ⚠️ 모든 결과는 **공개 제원 기반 시뮬레이션**입니다. 타이어 계수 · 유효 반경 · 감속기 효율 등은 가정값이며 실차 데이터와 비교하지 않았습니다.

<br>

## 🧩 모델과 제어 구조

```mermaid
flowchart LR
    D["운전자 요구<br>바퀴 토크 1,800 Nm"] --> PI
    subgraph CTRL["슬립 제어기"]
      PI["PI 제어기<br>λ > λ* 일 때만 토크 저감"]
    end
    PI -- "Tw" --> PT["구동계<br>350 Nm × 10.65 × 0.95<br>168 kW 출력 제한"]
    PT --> WH["차륜 동역학<br>J·dω/dt = Tw − r·Fx"]
    WH --> TY["타이어 모델<br>Magic Formula"]
    TY --> VD["차량 동역학<br>m·dv/dt = Fx − 저항"]
    VD -- "v" --> SL["슬립률 λ 계산"]
    WH -- "ω" --> SL
    SL -- "λ 되먹임" --> PI
    SL -.-> EST["노면 추정기 (실험 4)<br>차륜 동역학 역산 → μ 추정 · 분류"]
    EST -. "노면별 목표 λ*" .-> PI
```

### 지배 방정식

| 식 | 의미 |
|---|---|
| $m\dfrac{dv}{dt} = F_x - (0.38v^2 + 0.012mg)$ | 차량 종방향 운동 (공기저항 + 구름저항) |
| $J\dfrac{d\omega}{dt} = T_w - rF_x$ | 차륜 회전 — 토크가 $rF_x$보다 크면 그만큼 바퀴가 가속 = **슬립의 원인** |
| $\lambda = \dfrac{r\omega - v}{\max(\lvert r\omega\rvert, \lvert v\rvert, 1)}$ | 슬립률 (저속에서 0으로 나누지 않도록 분모 최솟값 1) |
| $F_x = \mu mg \sin\lbrace C\arctan[B\lambda - E(B\lambda - \arctan B\lambda)]\rbrace$ | Magic Formula 타이어 힘 (B=10, C=1.9, E=0.97) |
| $T_m = \min(350,\ 168000/\omega_m)$ | 모터 토크 · 출력 제한 (기저 속도 480 rad/s ≈ 58 km/h) |

<div align="center">
<img src="figures/mf_curve.png" width="75%">
<br><sub>타이어 힘은 λ ≈ 0.18에서 최대. λ = 0.10에서 최대 힘의 <b>95.6 %</b>, 0.78까지 헛돌면 오히려 <b>93.2 %</b>로 감소<br>→ 과도한 슬립은 힘은 못 늘리고 바퀴만 빨리 돌린다. 그래서 <b>목표 λ* = 0.10</b> (바퀴가 차보다 약 11 % 빠른 상태)</sub>
</div>

<br>

### 슬립률을 속도 비로 읽기 — $r\omega / v = 1/(1-\lambda)$

| 슬립률 λ | 바퀴 원주속도 / 차속 | 의미 |
|:---:|:---:|---|
| 0.10 | 1.11 | 목표 슬립률 |
| 0.139 | 1.16 | EV6 모델 · 슬립 제어 시 빙판 최대 |
| 0.458 | 1.84 | 출력 제한 · 제어 없음 빙판 최대 |
| 0.783 | **4.62** | 토크 제한만 · 제어 없음 빙판 최대 — 바퀴가 차보다 4.6배 빨리 돈다 |

<br>

## 🚗 EV6 제원 반영

| 항목 | 값 | 출처 |
|---|---|---|
| 공차중량 | 1,985 kg | 기아 공식 제원 (롱레인지 2WD, 19인치) |
| 모터 최고출력 / 최대토크 | 168 kW / 350 Nm | 기아 공식 제원 |
| 타이어 규격 | 235/55R19 | 기아 공식 제원 |
| 감속비 | 10.65 | 기아 공식 사양서 |
| 타이어 계수 B / C / E | 10 / 1.9 / 0.97 | MathWorks 건조 노면 대표값 |
| 구름저항계수 | 0.012 | 일반 승용 타이어 범위 |
| 공기저항 항 ½ρC<sub>d</sub>A | 0.38 kg/m | 가정 |
| 유효 타이어 반경 | 0.3594 m | 가정 — 무부하 반경 0.3706 m의 97 % |
| 감속기 효율 | 0.95 | 가정 |

바퀴 최대 토크 $350 \times 10.65 \times 0.95 \approx 3{,}541$ Nm, 시나리오 요구 토크는 1,800 Nm.
노면 시나리오: **0–4 s 건조(μ 0.9) → 4–7 s 젖은 노면(μ 0.5) → 7–12 s 빙판(μ 0.2)** — 요구 구동력이 빙판의 최대 전달력(μmg)만 넘도록 설계.

<br>

## 🧪 실험 구성

| 구분 | 모델 | 내용 |
|:---:|---|---|
| 실험 1 | 기준 모델 | 노면 전환 시 속도 · 슬립률 응답 |
| 실험 2 | 기준 모델 | 같은 토크를 노면별로 독립 적용 |
| 실험 3 | 기준 모델 | 목표 슬립률 0.05 ~ 0.20 변화 |
| 실험 4 | 기준 모델 | 노이즈 포함 노면 추정 · 고정 vs 적응형 목표 제어 |
| 실험 5 | EV6 제원 모델 | 기준 모델과 비교 |
| 실험 6 | EV6 제원 모델 | 제어 전후 응답 |
| 실험 7 | EV6 제원 모델 | 질량 ±5 % · 유효 반경 ±3 % 민감도 (9개 조건) |
| 추가 검증 | EV6 제원 모델 | 168 kW 출력 제한 재계산 · MATLAB–Simulink 일치성 |

<br>

## 📊 결과

### ① 같은 토크라도 빙판에서만 폭주한다 — 실험 1 · 2

<table>
<tr>
<td width="50%"><img src="figures/Fig1_speed_slip.png"><br><sub><b>실험 1</b> — 7 s 빙판 진입 후 제어 없음(빨강)은 슬립률이 0.8까지 치솟고, 슬립 제어(파랑 점선)는 낮게 유지</sub></td>
<td width="50%"><img src="figures/Fig4_road_independent.png"><br><sub><b>실험 2</b> — 제어 없음: 건조 · 젖은 노면은 거의 0, <b>빙판만 약 0.9</b>. 제어 시 모든 노면에서 낮게 유지</sub></td>
</tr>
</table>

### ② EV6 제원 모델: 빙판 최대 슬립 82.3 % 감소 — 실험 5 · 6

<table>
<tr>
<td width="50%"><img src="figures/Figure_1_final.png"><br><sub><b>실험 5</b> — 기준 모델(점선)과 EV6 제원 반영 모델(실선) 비교. 이후 실험은 EV6 모델에서 수행</sub></td>
<td width="50%"><img src="figures/Figure_2_final.png"><br><sub><b>실험 6</b> — 제어기가 빙판에서 바퀴 토크를 낮춰 최대 슬립률 <b>0.78349 → 0.13881</b></sub></td>
</tr>
</table>

| 항목 | 제어 없음 | 슬립 제어 |
|---|:---:|:---:|
| 빙판 최대 슬립률 | 0.78349 | **0.13881** (−82.3 %) |
| 최종 속도 (12 s) | 27.304 m/s | **27.655 m/s** |

> 슬립을 억제했는데 **최종 속도는 오히려 더 빠르다** — 헛도는 바퀴는 힘을 더 내지 못하기 때문입니다.

### ③ "모터가 664 kW?" — 출력 제한으로 다시 검증

토크 상한만 둔 모델에서 제어 없음의 최대 모터 출력이 **664.69 kW**로 계산되었습니다. EV6 최고출력 168 kW와 물리적으로 맞지 않아,
**168 kW 출력 제한 + 350 Nm 토크 제한**을 함께 걸고 같은 조건으로 다시 계산했습니다.

<table>
<tr>
<td width="55%"><img src="figures/Fig11_power_limited_control.png"></td>
<td>

| 항목 | 제어 없음 | 슬립 제어 |
|---|:---:|:---:|
| 빙판 최대 슬립률 | 0.457901 | **0.138814** |
| 감소율 | | **−69.7 %** |
| 최대 모터 출력 | 168.00 kW<br><sub>(한계에 포화)</sub> | **129.25 kW** |

<sub>출력 제한을 넣어도 슬립 제어 효과는 유지되고, 출력은 제원 범위 안에 머문다.</sub>

</td>
</tr>
</table>

### ④ 목표 슬립률은 "슬립 억제 ↔ 가속"의 줄다리기 — 실험 3

<div align="center">
<img src="figures/Fig5_target_sweep.png" width="85%">
<br><sub>목표 λ*를 키울수록 빙판 최대 슬립률은 약 0.11 → 0.26으로 증가, 최종 속도는 0.15 부근에서 최대 (그래프 판독 근사값)<br>→ 노면마다 마찰이 다르니 <b>하나의 고정 목표가 모든 노면에 최선일 수 없다</b> → 적응형 제어의 동기</sub>
</div>

### ⑤ 노면을 읽고 목표를 바꾸는 적응형 제어 — 실험 4

<table>
<tr>
<td width="50%"><img src="figures/Fig6_noisy_road_estimation.png"><br><sub><b>노면 추정</b> — 측정 노이즈가 있어도 μ 0.9 · 0.5 · 0.2를 추종하고 Dry · Wet · Ice로 분류</sub></td>
<td width="50%"><img src="figures/Fig7_adaptive_control_comparison.png"><br><sub><b>고정 목표 vs 노면 적응 목표</b> — 빙판 최대 슬립 0.169 → 0.151</sub></td>
</tr>
</table>

| 항목 | 결과 |
|---|:---:|
| 노면 분류 정확도 | **96.42 %** |
| 마찰 파라미터 추정 MAE | 0.0226 (노면 간 차이 0.3 이상 대비 작음) |
| 노면 전환 감지 지연 (4 s / 7 s) | 0.220 s / 0.210 s |
| 빙판 최대 슬립률 (고정 / 적응형) | 0.169 / **0.151** |
| 최종 속도 (고정 / 적응형) | 30.282 / 29.968 m/s (약 −1 %) |

> 적응형 제어는 슬립 억제를 우선한 대신 가속을 약 1 % 내줬습니다 — 실험 3의 절충이 그대로 다시 나타난 것입니다.
> 노면 추정은 시뮬레이션 내부의 차륜 동역학을 역산한 방식이고, 정확도는 모델 안에서 관측 가능한 표본 기준 값입니다.

### ⑥ 이 결과, 믿어도 되나? — 민감도 · 구현 일치성

<table>
<tr>
<td width="50%"><img src="figures/Figure_3_final.png"><br><sub><b>실험 7</b> — 질량 ±5 % × 유효 반경 ±3 % (9개 조건)에서 빙판 최대 슬립률 <b>0.128 ~ 0.150</b></sub></td>
<td width="50%"><img src="figures/Fig14_MATLAB_Simulink_comparison.png"><br><sub><b>MATLAB RK4 vs Simulink</b> — 같은 수식을 두 방식으로 구현해 곡선이 겹침, 슬립률 RMSE <b>4.28×10⁻⁵</b></sub></td>
</tr>
</table>

<sub>일치성 비교는 두 구현의 조건을 맞추기 위해 P 제어기로 수행했습니다. PI 실험과의 동등성은 향후 과제입니다.</sub>

<br>

## 🎯 결론

| 연구 질문 | 답 |
|---|---|
| ① 슬립 피드백 토크 제어로 과도 슬립을 줄일 수 있는가? | **예.** EV6 제원 모델에서 빙판 최대 슬립 −82.3 %, 출력 제한 조건에서도 −69.7 %, 가속 손실 없음 |
| ② 노면 추정 기반 적응형 제어가 더 효과적인가? | **슬립 억제는 더 좋아졌지만 가속을 약간 내준다.** 안정성과 가속 중 무엇을 우선할지의 설계 선택 |

**한계** — 타이어 계수 · 노면 마찰계수 · 차륜 관성 · 효율은 가정값 / 센서 지연 · 배터리 · 열 모델 미포함 / 노이즈 없는 시뮬레이션 슬립률 사용 / 실차 데이터 검증 없음

**향후 연구** — 실측 타이어 데이터로 모델 보정 → 센서 오차 · 지연을 포함한 폐루프 검증 → 실차 · 시험 주행 데이터 비교

<br>

## 💭 이 연구에서 얻은 것

- **수치를 의심하는 습관** — 결과가 좋아 보여도 모터 출력이 664 kW로 계산되는 것을 발견하고 출력 제한을 넣어 다시 검증했습니다. 결론(슬립 억제 효과)은 유지됐지만 감소율은 82.3 %에서 69.7 %로 바뀌었고, 두 값을 모두 밝혔습니다.
- **공칭값과 가정값의 구분** — 공개 제원으로 알 수 있는 값과 가정할 수밖에 없는 값을 표에서 나누고, 가정값은 민감도 분석으로 결과가 얼마나 흔들리는지 확인했습니다.
- **같은 모델, 두 구현** — MATLAB 스크립트와 Simulink를 따로 만들어 결과가 겹치는지 비교하면서, 시뮬레이션 결과를 "구현 오류가 아니다"라고 말할 근거를 만들었습니다.

<br>

## 📁 구성

```
GripGuard-EV6/
├── README.md
└── figures/
    ├── mf_curve.png                         # Magic Formula 타이어 힘 곡선 (식으로 다시 그림)
    ├── Fig1_speed_slip.png                  # 실험 1
    ├── Fig4_road_independent.png            # 실험 2
    ├── Fig5_target_sweep.png                # 실험 3
    ├── Fig3_road_estimate.png               # 노면 추정 (이상적 관측)
    ├── Fig6_noisy_road_estimation.png       # 실험 4 — 노이즈 포함 추정
    ├── Fig7_adaptive_control_comparison.png # 실험 4 — 고정 vs 적응형
    ├── Figure_1_final.png                   # 실험 5
    ├── Figure_2_final.png                   # 실험 6
    ├── Figure_3_final.png                   # 실험 7
    ├── Fig11_power_limited_control.png      # 168 kW 출력 제한 재검증
    └── Fig14_MATLAB_Simulink_comparison.png # 구현 일치성
```

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b1d3a,50:1f4e79,100:2e86c1&height=100&section=footer" width="100%">
