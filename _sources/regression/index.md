# 회귀

한 시점의 데이터에서 두 변수의 연관을 추정한다. 관측이 서로 독립이 아닐 때, 척도가 한쪽에 몰려 있을 때, 결과가 있음과 없음의 둘일 때의 처리를 다룬다.

## 장 소개

(card-regression-1)=
:::{card}
**[3장. 구조와 증상 — X선 손상과 통증은 얼마나 일치하는가](structure-and-symptoms.md)**

<span class="card-methods">순서 척도(ordinal scale)의 연관 · 군집 강건 표준오차 · 같은 사람의 두 무릎을 비교하는 사람 안 설계 · 바닥 효과(floor effect)를 다루는 모형(검열 정규, 두 부분 모형)</span>

재활을 찾는 이유는 통증인데 진단은 X선에서 시작한다. 기준 방문의 무릎 8,944개로 KL 등급과 WOMAC 통증의 어긋남을 측정하고, 그 어긋남이 사람마다 다른 통증 보고에서 오는지, 무릎의 차이에서 오는지를 구분한다.

OAI에 적용한 결과

- 연관은 같은 방향이지만 약하다. 순위상관(rank correlation)은 0.27이고, KL 3 이상인 무릎의 26%는 통증이 없으며 KL 0~1인 무릎의 13%는 통증이 5점 이상이다.
- 같은 사람의 두 무릎을 비교해도 연관은 크게 바뀌지 않는다. 어긋남은 주로 사람이 아니라 무릎 사이의 차이에서 온다.
- 바닥 효과를 따로 모형화하면 X선 손상은 통증이 생기는지와 통증의 크기에 다르게 작용한다. 통증 0의 비율은 두 부분 모형(two-part model)이 검열 정규 모형(censored normal model)보다 잘 재현한다.

[R 문서(원본)](https://github.com/pilsunchoi/rehab-data-analysis/blob/main/chapters/02-structure-and-symptoms.qmd)
:::

(card-regression-2)=
:::{card}
**[4장. 로지스틱 회귀 — X선 손상이 큰 무릎은 통증이 잦은가](logistic-regression.md)**

<span class="card-methods">위험 차이(risk difference), 위험비(risk ratio), 오즈비(odds ratio) · 로짓(logit) 변환과 최대가능도 추정(maximum likelihood estimation) · 군집 강건 표준오차 · 표준화 위험(standardized risk) · 보정과 판별력(ROC, AUC) · 조건부 로지스틱 회귀(conditional logistic regression)</span>

{ref}`3장 <regression-1>`과 동일한 질문을 결과의 형태만 바꾸어 다시 분석한다. 기준 방문의 무릎 8,834개에서 "지난 12개월 동안 한 달의 대부분의 날에 아팠는가"를 결과로 두고, 오즈비가 무엇이고 무엇이 아닌지를 수치로 보인다.

OAI에 적용한 결과

- 같은 비교의 세 요약이 크게 다르다. KL 4와 KL 0을 비교하면 오즈비는 7.0, 위험비는 2.6, 위험 차이는 44%포인트다. 잦은 통증이 KL 0에서도 27%로 흔하기 때문이다.
- 오즈비가 커도 판별력(discrimination)은 낮다. AUC가 KL 등급만으로 0.62, 나이, 성별, BMI, 우울을 더해 0.67이다. 무릎 대부분에서 X선은 통증의 유무를 거의 알려 주지 못한다.
- 같은 사람의 두 무릎을 비교하면 관계가 훨씬 강하게 나타난다. 조건부 로지스틱 회귀에서 KL 4의 오즈비는 51(24~105)이다.

[R 문서(원본)](https://github.com/pilsunchoi/rehab-data-analysis/blob/main/chapters/12-logistic-regression.qmd)
:::
