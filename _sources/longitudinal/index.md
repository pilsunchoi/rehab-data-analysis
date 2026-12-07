# 종단 분석

같은 대상을 여러 번 측정한 데이터에서 변화를 추정한다. 대상마다 다른 출발점과 변화 속도, 중간에 빠지는 대상의 처리를 다룬다.

## 장 소개

(card-longitudinal-1)=
:::{card}
**[5장. 통증의 궤적 — 시간에 따라 어떻게 변하고 누가 나빠지는가](pain-trajectories.md)**

<span class="card-methods">선형 혼합모형(linear mixed model; 무작위 절편과 기울기, 사람 수준) · 무작위 결측(missing at random) 아래의 추정 · BLUP와 수축(shrinkage) · 평균으로의 회귀(regression to the mean) · 잠재계층 궤적 모형(latent class trajectory model)</span>

무릎 8,909개의 통증 관측 9만여 개로 16년의 궤적을 추정한다. 방문마다 남은 무릎의 평균과 무릎 안의 변화를 모은 혼합모형(mixed model)이 왜 다른 그림을 주는지를 보이고, 무릎마다의 궤적이 얼마나 흩어지는지, 그 흩어짐을 기준 특성이 얼마나 설명하는지를 본다.

OAI에 적용한 결과

- 방문별 평균은 통증이 줄어드는 것처럼 보이지만(2.33점에서 1.89점), 혼합모형의 평균 궤적은 거의 평평하다(연 0.02점). 차이는 아픈 무릎이 빠져나간 생존자 편향(survivorship bias)이다.
- 평균은 평평해도 무릎마다의 기울기는 흩어져 있어, 10년 동안 3점 가까이 나빠지는 무릎과 좋아지는 무릎이 함께 있다. 기준 KL 등급, 나이, BMI는 그 흩어짐을 작게만 설명한다.
- 치환술(total knee replacement)을 받은 무릎의 기울기는 전체의 10배 남짓이다. 이 무릎들에게는 무작위 결측 가정이 성립하지 않으며, 종단 측정과 사건 시간을 함께 다루는 결합모형({ref}`A장 <research-1>`)이 필요한 이유다.

[R 문서(원본)](https://github.com/pilsunchoi/rehab-data-analysis/blob/main/chapters/03-pain-trajectories.qmd)
:::
