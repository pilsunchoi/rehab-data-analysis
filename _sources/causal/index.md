# 인과 추론

관찰 데이터에서 처치의 효과를 추정한다. 처치를 받은 사람과 받지 않은 사람이 처음부터 다르다는 문제를 다룬다.

## 장 소개

(card-causal-1)=
:::{card}
**[8장. 신체활동과 통증 — 움직이면 덜 아픈가, 아파서 덜 움직이는가](activity-and-pain.md)**

<span class="card-methods">교란과 빠진 변수의 치우침(omitted variable bias) · 사람 사이와 사람 안의 분해(혼성 모형), 고정효과 · 교차 지연 모형(cross-lagged model) · 측정오차(measurement error)의 감쇠(attenuation)와 민감도 분석(sensitivity analysis)</span>

운동치료(exercise therapy)가 통증을 줄인다는 시험의 근거와, 일상에서 많이 움직이는 사람이 덜 아픈지는 다른 질문이다. 4,500여 명의 사람·방문 관측 2만 9천 개로 PASE 활동 점수와 통증의 연관에 섞여 있는 교란, 사람의 고정된 특성, 역인과(reverse causation), 측정오차의 영향을 하나씩 통제하거나 가늠한다.

OAI에 적용한 결과

- 기준 방문의 횡단면 연관은 우울과 동반질환을 통제하면 거의 사라진다(PASE 50점당 통증 -0.068점에서 -0.013점으로).
- 같은 사람이 평소보다 활동적이었던 방문의 통증 차이(-0.04점)는 사람 사이의 차이(-0.18점)보다 훨씬 작다.
- 시간의 순서를 맞추면 통증이 뒤의 활동량을 줄이는 방향이 그 반대보다 2.5배 크다. 많이 움직여서 통증이 늘어난다는 신호는 없다.

[R 문서(원본)](https://github.com/pilsunchoi/rehab-data-analysis/blob/main/chapters/04-activity-and-pain.qmd)
:::

(card-causal-2)=
:::{card}
**[9장. 성향점수 — 근력운동을 시작하면 통증이 달라지는가](propensity-score.md)**

<span class="card-methods">잠재 결과(potential outcomes)와 식별 가정(identification assumptions) · 회귀 보정 · 성향점수(propensity score) · 짝짓기(matching)와 역확률 가중(inverse probability weighting) · 균형과 겹침의 점검 · 이중 강건(doubly robust) 추정 · 음성 대조(negative control)와 E값</span>

무작위 시험이라면 누구와 누구를 비교했을지를 먼저 적고, 관찰 데이터에서 그 비교를 만든다. 기준 방문에 근력운동을 하지 않던 2,077명 가운데 12개월에 시작한 497명을 나머지와 비교해 24개월의 통증을 본다. 같은 데이터에 방법을 하나씩 적용하고 추정치를 표 하나에 모은다.

OAI에 적용한 결과

- 보정하지 않은 통증 차이는 0.01점이고, 회귀 보정, 짝짓기, 역확률 가중, 이중 강건 추정은 0.09~0.27점이다. 95% 신뢰구간은 모두 0을 포함한다(이중 강건 추정 0.20점, -0.08~0.48).
- 표준화 평균 차이(standardized mean difference)는 보정 전 최대 0.18에서 가중한 뒤 0.03으로 줄어든다. 두 집단의 성향점수는 같은 범위에 분포해 겹침이 충분하다.
- 효과가 기대되는 의자 일어서기에서도 차이가 추정되지 않았다. 처치를 지난 7일의 보고 하나로 확인해 두 집단의 실제 운동량 차이가 작았을 가능성과 맞는 결과다.

[R 문서(원본)](https://github.com/pilsunchoi/rehab-data-analysis/blob/main/chapters/07-propensity-score.qmd)
:::

(card-causal-3)=
:::{card}
**[10장. 인과 머신러닝 — 교차 피팅과 인과 숲](causal-ml.md)**

<span class="card-methods">랜덤 포레스트(random forest) · 과적합(overfitting)과 규제의 치우침(regularization bias) · 교차 피팅(cross-fitting)과 이중 머신러닝(double machine learning) · 조건부 평균 처치 효과(conditional average treatment effect) · 인과 숲(causal forest) · 이질성(heterogeneity)의 검정(보정 검정, 순위 가중 평균 처치 효과, 최적 선형 투영)</span>

{ref}`9장 <causal-2>`의 성향점수와 결과 회귀를 머신러닝에 맡길 때 무엇이 달라지고 무엇을 지켜야 하는지를 다룬다. 같은 2,077명으로 교차 피팅의 유무를 비교하고, 인과 숲으로 효과가 사람마다 다른지를 추정한 뒤 그 차이가 실재하는지를 검정한다.

OAI에 적용한 결과

- 교차 피팅 없이 랜덤 포레스트를 쓰면 성향점수의 중위값이 처치군 0.63, 비교군 0.13으로 벌어지고 표준오차가 0.06으로 잘못 줄어든다. 교차 피팅하면 두 중위값이 0.24로 같아지고 표준오차는 0.13이다.
- 인과 숲의 평균 효과는 0.11점(-0.15~0.36)으로 {ref}`9장 <causal-2>`의 결론과 같다. 선형 모형의 형태에 대한 가정을 빼도 결과가 달라지지 않는다.
- 효과의 이질성은 검출되지 않았다. 세 검정이 같은 결론이며, 예측한 조건부 효과의 퍼짐은 추정의 잡음으로 설명된다.

[R 문서(원본)](https://github.com/pilsunchoi/rehab-data-analysis/blob/main/chapters/08-causal-ml.qmd)
:::
