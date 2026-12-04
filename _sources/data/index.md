# 데이터

무릎 골관절염(osteoarthritis)을 무엇으로 측정하고, 이 책은 어떤 데이터를 쓰는가.

## 무엇으로 측정하는가

이 책의 분석은 구조, 증상, 활동, 사건의 네 층을 측정한 값을 사용한다. 구조와 증상은 생각보다 덜 맞물린다. X선 손상이 큰데 아프지 않은 무릎도, 손상이 거의 없는데 아픈 무릎도 흔하다(아래의 {ref}`1장 <data-1>`과 {ref}`3장 <regression-1>`).

**표 1. 측정의 네 층**

| 층 | 척도 | 값 | 무엇을 보나 |
|---|---|---|---|
| 구조 | Kellgren-Lawrence(KL) 등급(grade) | 0\~4 | X선의 골극과 관절 간격. 0 정상, 1 의심, 2 골극 확실, 3 간격이 좁아짐, 4 간격이 크게 좁아지고 뼈가 변형 |
| 증상 | WOMAC 통증(pain) | 0\~20 | 걷기, 계단, 밤, 휴식, 체중 부하(weight bearing) 때의 통증 5문항. WOMAC은 Western Ontario and McMaster Universities Osteoarthritis Index의 약자다. 클수록 나쁨 |
| 증상 | WOMAC 기능(physical function) | 0\~68 | 일상 동작 17문항의 어려움. 클수록 나쁨 |
| 활동 | PASE | 0 이상 | 지난 7일의 걷기, 운동, 집안일, 일을 자기 보고(self-report)로 합한 신체활동(physical activity) 점수. PASE는 Physical Activity Scale for the Elderly의 약자다. 클수록 활동적 |
| 사건 | 인공관절 치환술 | 날짜 | 의무기록(medical records)으로 판정(adjudication)한 치환술과 그 날짜 |

## 이 책이 사용하는 데이터 — Osteoarthritis Initiative

**무엇인가.** 무릎 골관절염이 있거나 생길 위험이 있는 45\~79세 4,796명을 2004\~2006년에 미국의 여러 임상센터에서 모아, 해마다 다시 부른 전향적 코호트(prospective cohort)다. 방문마다 설문(통증, 기능, 활동), 신체 계측(anthropometry), 무릎 X선과 MRI를 했고, 치환술(total knee replacement)은 의무기록으로 판정했다.

**왜 이 데이터인가.** 같은 사람의 두 무릎을 16년 가까이 따라가며 구조, 증상, 활동, 수술을 함께 측정한 공개 데이터는 드물다. 궤적과 사건을 함께 다루는 재활의 질문에 맞는다.

**어디서 받나.** 미국 국립정신보건원 데이터 보관소([NIMH Data Archive](https://nda.nih.gov/oai))에서 로그인하고 이용 약관에 동의하면 받을 수 있다.

**표 2. 데이터의 크기**

| 항목 | 값 |
|---|---|
| 등록자 (45\~79세) | 4,796 |
| 등록자의 무릎 | 9,592 |
| 판정된 치환술 무릎 | 903 |
| 방문 (0\~192개월) | 15 |
| 192개월 방문까지 추적된 사람 | 47% |
| 기준 방문에 통증이 0점인 무릎 | 44% |

2026-11-20에 받은 판을 {ref}`1장 <data-1>`이 계산한 값이다. 무릎 수와 치환술은 등록자 전체의 무릎을 센 것이고, 장마다 분석에 사용한 무릎은 그 장의 표본 정의에 따라 조금씩 다르다.

## 분석 단위와 정의

**표 3. 공통 정의**

| 항목 | 정의 |
|---|---|
| 분석 단위(unit of analysis) | 통증·기능·치환술은 무릎. 한 사람의 두 무릎은 군집(cluster)으로 다룬다. 활동량(PASE)은 사람 단위로 측정하므로 그 분석은 사람·방문 단위 |
| 사건 | 판정이 확정된 치환술만 센다. 자기 보고만 있는 것은 세지 않는다 |
| 시간 원점(time origin) | 등록 방문(V00) |
| 치환술 뒤 | 그 무릎의 이후 측정은 사용하지 않는다. 수술 뒤의 점수는 다른 관절을 측정하는 셈이다 |
| 사망 | 치환술의 경쟁 위험(competing risk)이다. {ref}`6장 <survival-1>`은 사망을 중도절단(censoring)으로 두고, {ref}`7장 <survival-2>`은 경쟁 사건으로 둔다 |

받은 파일, 변수 이름, 부호, 방문 일정은 [OAI 변수 목록](https://github.com/pilsunchoi/rehab-data-analysis/blob/main/docs/oai-variables.md)에 확인 날짜와 함께 적었다.

:::{admonition} 원데이터는 이 저장소에 없다
:class: warning
OAI 이용 약관에 따라 데이터를 다시 배포하지 않는다. 대신 분석 코드가 원데이터와 동일한 파일, 열 이름, 부호 형식의 시뮬레이션 데이터를 만들어 데이터 없이도 끝까지 돈다. 시뮬레이션 데이터로 낸 수치는 해석하지 않는다.
:::

{ref}`1장 <data-1>`은 다른 묶음의 모든 장이 사용하는 데이터와 척도를 다룬다. 분석 방법의 장을 읽기 전에 먼저 읽는다. {ref}`2장 <data-2>`은 값이 빠진 데이터를 분석하는 방법이며 회귀의 두 장 뒤에 읽는다.

## 장 소개

(card-data-1)=
:::{card}
**[1장. 데이터와 측정 — OAI는 누구를 무엇으로 측정했는가](data-and-measures.md)**

<span class="card-methods">코호트 설계 · 분석 단위와 군집(급내상관, 설계효과) · 척도의 성질(순서 척도, 합산 척도, 바닥 효과) · 결측의 기제와 생존자 편향(survivorship bias)</span>

다른 묶음의 장들이 공통으로 쓰는 데이터를 다룬다. 등록자 4,796명이 누구이고, 무릎을 어떤 척도로 측정했으며, 16년 동안 무엇이 빠져나갔는지를 보고, 그 결과로부터 뒤 장에서 모형을 고를 때 고려해야 할 점을 정리한다.

OAI에 적용한 결과

- 한 사람의 두 무릎은 닮는다. 급내상관(intraclass correlation)이 통증 0.48, 기능 0.64로, 기능 점수는 무릎보다 사람의 상태를 더 많이 반영한다.
- WOMAC은 바닥에 몰린 척도다. 기준 방문에서 통증 0점인 무릎이 44%이고, KL 3 무릎도 30%가 통증 0점이다.
- 결측은 완전 무작위가 아니다. 기준 통증이 높고 덜 활동적인 사람이 8년 방문에 더 많이 빠졌고, 뒤 방문일수록 처음부터 덜 아팠던 사람들이 남는다.

[R 문서(원본)](https://github.com/pilsunchoi/rehab-data-analysis/blob/main/chapters/01-data-and-measures.qmd)
:::

(card-data-2)=
:::{card}
**[2장. 결측의 다중 대체 — 값이 빠진 사람을 빼고 분석해도 되는가](multiple-imputation.md)**

<span class="card-methods">완전 사례 분석(complete-case analysis) · 평균 대체(mean imputation)와 회귀 대체(regression imputation) · 참값을 아는 지우기 실험 · 연쇄 방정식(chained equations)과 예측 평균 맞춤(predictive mean matching) · Rubin의 규칙 · 대체 모형에 넣을 변수 · 대체의 점검</span>

{ref}`1장 <data-1>`이 결측의 기제를 설명했고, 이 장은 값이 빠진 데이터를 실제로 어떻게 분석하는지를 다룬다. 기준 방문의 통증을 구조 손상, 근력, 소득 등에 회귀하면서, 결측을 다루는 방식만 바꾸었을 때 계수와 표준오차가 어떻게 달라지는지를 본다. 선형 회귀(linear regression)와 로지스틱 회귀(logistic regression)를 쓰므로 회귀의 두 장을 먼저 읽는 것이 좋다.

OAI에 적용한 결과

- 변수 하나의 결측은 12%를 넘지 않지만, 회귀의 변수가 모두 있는 사람은 4,796명 가운데 3,720명이다. 완전 사례 분석은 22%를 버리고, 통증이 심한 사람이 더 많이 빠져 있다.
- 값을 일부러 지운 실험에서, 통증에 따라 지우면 완전 사례 분석의 근력 계수는 참값 -0.57에서 -0.40으로 벗어나고 다중 대체(multiple imputation)는 -0.60으로 참값 근처에 있다. 평균 대체는 완전 무작위로 지워도 틀린다.
- 실제 데이터에서 다중 대체는 표준오차를 3~10% 줄이고 소득과 성별의 계수를 19% 안팎 키운다. 결론은 같고 계수의 크기와 정밀도가 달라진다.

[R 문서(원본)](https://github.com/pilsunchoi/rehab-data-analysis/blob/main/chapters/13-multiple-imputation.qmd)
:::
