# 생존 분석

사건이 일어날 때까지의 시간을 분석한다. 추적이 끝날 때까지 사건이 일어나지 않은 대상의 처리를 다룬다.

## 장 소개

(card-survival-1)=
:::{card}
**[6장. 인공관절 치환술까지의 시간 — 누가 언제 수술에 이르는가](time-to-replacement.md)**

<span class="card-methods">사건 시간과 중도절단(censoring) · Kaplan-Meier · Cox 모형과 부분가능도(partial likelihood) · 비례위험 가정(proportional hazards assumption)의 점검 · 시간가변 공변량(time-varying covariate; 계수 과정 표현, 내부 공변량)</span>

무릎 8,912개의 16년 추적에서 치환술(total knee replacement) 875건을 분석한다. 중도절단된 관측을 어떻게 쓰는지에서 시작해, 한 공변량의 수준별 비교, 여러 공변량을 함께 넣는 회귀, 시간에 따라 바뀌는 공변량의 순서로 간다.

OAI에 적용한 결과

- 치환술의 위험은 기준 KL 등급에 따라 가장 크게 달라진다. 15년 누적 치환술은 KL 0이 2%, KL 3이 34%, KL 4가 66%이고, KL 4는 5년 안에 31%가 수술을 받았다.
- 같은 등급 안에서 수술 직전의 기능이 중요하다. 직전 방문의 기능 10점당 위험비(hazard ratio)는 1.76으로, 등록 시점 기능(1.24)보다 크다.
- KL 등급의 위험비는 시간에 따라 변한다. 비례위험 가정이 성립하지 않으므로 위험비는 추적 기간 전체의 평균적인 비로 해석한다.

[R 문서(원본)](https://github.com/pilsunchoi/rehab-data-analysis/blob/main/chapters/05-time-to-replacement.qmd)
:::

(card-survival-2)=
:::{card}
**[7장. 경쟁 위험 — 사망은 치환술의 중도절단인가](competing-risks.md)**

<span class="card-methods">경쟁 사건(competing event) · 원인별 위험(cause-specific hazard)과 누적 발생률(cumulative incidence; Aalen-Johansen) · 원인별 위험모형 · 부분분포 위험모형(subdistribution hazard model; Fine-Gray)</span>

사망한 사람은 그 뒤에 치환술을 받을 수 없다. {ref}`6장 <survival-1>`은 사망을 중도절단으로 두었고, 이 장은 사망을 치환술의 경쟁 사건으로 다룰 때 누적 비율과 위험비가 어떻게 달라지는지를 같은 무릎 8,912개로 비교한다.

OAI에 적용한 결과

- 15년 누적 치환술은 사망을 중도절단으로 두면 12.0%, 경쟁 사건으로 두면 11.7%다. 차이는 치환술이 많은 KL 3~4에서 1.6%포인트로 가장 크다.
- 차이가 작은 것은 이 코호트가 등록 당시 평균 61세로 젊어 15년 사망 누적 발생률이 7% 안팎이기 때문이다. 고령 집단에서는 같은 계산의 차이가 커진다.
- 원인별 위험비와 부분분포 위험비는 KL 등급과 기능에서 거의 같고, 나이에서만 조금 다르다(0.97과 0.93).

[R 문서(원본)](https://github.com/pilsunchoi/rehab-data-analysis/blob/main/chapters/09-competing-risks.qmd)
:::
