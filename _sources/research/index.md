# 연구

교재의 구성에 넣지 않고 따로 진행하는 연구다. 기본 방법의 설명이 아니다.

세 장의 관계는 다음과 같다. {ref}`A장 <research-1>`은 종단 측정과 사건 시간을 한 모형에 넣는 결합모형(joint model)으로, {ref}`6장 <survival-1>`이 남긴 문제에서 출발한다. {ref}`B장 <research-2>`은 그 결합모형을 다른 구조로 다시 세워 무릎 전체로 빠르게 피팅한다. {ref}`C장 <research-3>`은 {ref}`11장 <graph-1>`의 정규 가정을 풀어 같은 그래프를 다시 추정한다.

## 장 소개

(card-research-1)=
:::{card}
**[A장. 결합모형과 동적 예측 — 기능의 궤적으로 치환술을 예측할 수 있는가](joint-model.md)**

<span class="card-methods">종단-생존 결합모형(공유 무작위 효과, JMbayes2) · 랜드마크 분석(landmark analysis) · 동적 예측(dynamic prediction) · 시간의존 AUC(time-dependent AUC)</span>

{ref}`6장 <survival-1>`의 시간가변 공변량(time-varying covariate) 모형이 남긴 문제(측정오차, 방문 사이의 변화, 미래의 정보)를 기능 점수의 궤적과 치환술(total knee replacement)의 위험을 한 모형에 넣어 다룬다. 무작위로 고른 무릎 4,000개로 피팅하고, 방문마다 갱신되는 예측을 랜드마크 Cox와 비교한다.

OAI에 적용한 결과

- 기능의 수준과 함께 악화 속도가 위험과 강하게 관련된다. 같은 수준에서 연 1점 빨리 나빠지면 위험이 2.6배다.
- 4년 시점에서 2년 안의 수술 예측은 결합모형(AUC 0.89)과 랜드마크 Cox(0.87)가 비슷하고, 등록 시점의 값만 사용한 예측(0.83)보다 높다.

[R 문서(원본)](https://github.com/pilsunchoi/rehab-data-analysis/blob/main/chapters/10-joint-model.qmd) · [결합모형 피팅](https://github.com/pilsunchoi/rehab-data-analysis/blob/main/R/fit-jm.R)
:::

(card-research-2)=
:::{card}
**[B장. 기능 궤적과 치환술 시간의 SU정규 결합모형 — 결합모형을 1분 안에 피팅할 수 있는가](su-normal-joint-model.md)**

<span class="card-methods">다변량 정규 결합모형(닫힌 형태의 가능도) · 가속수명 모형(accelerated failure time model) · SU정규 분포와 로그정규 · 가능도비 검정(likelihood ratio test) · 시뮬레이션 검증 · 동적 예측</span>

종단 측정의 무작위 효과(random effects)와 변환한 치환술 시간을 함께 다변량 정규로 두면 가능도가 적분 없이 닫힌 형태가 된다. 치환술 시간의 분포로 로그정규를 포함하는 SU정규를 쓰고, 무릎 8,909개 전체로 피팅해 {ref}`A장 <research-1>`의 JMbayes2 결합모형과 비교한다.

OAI에 적용한 결과

- 무릎 전체의 피팅이 1분 남짓이다(무릎 4,000개에서 11초, 같은 무릎의 JMbayes2는 16분).
- 기능이 나쁘고 빨리 나빠지는 무릎일수록 치환술이 이르다. 기울기가 연 1점 빠르면 치환술까지의 시간이 0.43배다.
- SU정규가 로그정규보다 데이터에 맞지만(가능도비 통계량 21.0), 관측 범위 안의 누적 치환술과 2년 예측(AUC 0.89)은 같다. 두 분포는 추적 기간 밖의 분위수에서 갈라진다.

[R 문서(원본)](https://github.com/pilsunchoi/rehab-data-analysis/blob/main/chapters/06-su-normal-joint-model.qmd) · [결합모형 피팅](https://github.com/pilsunchoi/rehab-data-analysis/blob/main/R/fit-su-joint.R)
:::

(card-research-3)=
:::{card}
**[C장. Nonparanormal 그래프 모형 — 정규 가정을 풀면 증상의 네트워크가 달라지는가](nonparanormal.md)**

<span class="card-methods">Nonparanormal(정규 코퓰라) · 절단한 경험분포함수와 정규 점수 · 순위 상관에서 구하는 추정 · 그래프 라쏘(graphical lasso)와 EBIC · 동점의 한계 · 참 그래프를 아는 시뮬레이션</span>

{ref}`11장 <graph-1>`의 정규 그래프 모형(Gaussian graphical model)을 Liu, Lafferty and Wasserman (2009)의 nonparanormal로 바꾸어 다시 추정한다. 변수마다 단조 변환을 하면 다변량 정규가 된다고 가정하고, 변환은 데이터에서 추정한다. 같은 13개 노드, 같은 4,177명으로 두 그래프를 비교하고, 그 차이가 방법에서 오는지 데이터의 모양에서 오는지를 시뮬레이션으로 가려낸다.

OAI에 적용한 결과

- 세 방법(정규, nonparanormal, 순위 기반)의 그래프가 거의 같다. 부분상관(partial correlation)의 일치는 0.99이고, 절대값 0.1 이상인 엣지 24쌍이 모두 남는다.
- 가장 크게 달라진 엣지는 CES-D와 SF-12 정신 점수(-0.71에서 -0.61)다. 오른쪽 꼬리의 소수에 Pearson 상관이 주는 무게가 정규 점수에서는 줄어든다.
- 시뮬레이션에서 비정규 연속 분포라면 정규 그래프 모형은 200명일 때 참 엣지의 29%만 찾고 nonparanormal은 61%를 찾는다. 바닥 효과(floor effect)와 순서 척도(ordinal scale)는 두 방법 모두 고치지 못하며, OAI의 증상 점수가 그 경우다.

[R 문서(원본)](https://github.com/pilsunchoi/rehab-data-analysis/blob/main/chapters/14-nonparanormal.qmd)
:::
