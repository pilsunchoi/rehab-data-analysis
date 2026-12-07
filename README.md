# 재활 데이터 분석 I — 무릎 골관절염 코호트로 배우는 분석 방법

재활과 관련된 공개 데이터로 분석 방법을 배우는 교재의 R 코드와 장 원고다. 본문은 책 사이트에서 읽는다. 이 저장소에는 각 장을 직접 돌려 보는 데 필요한 파일만 있다.

책 사이트: <https://pilsunchoi.github.io/rehab-data-analysis/>

## 1. 장

| 장 | 사이트 | 원고 |
|---|---|---|
| 1 | [데이터와 측정](https://pilsunchoi.github.io/rehab-data-analysis/data/data-and-measures.html) | [01-data-and-measures.qmd](chapters/01-data-and-measures.qmd) |
| 2 | [결측의 다중 대체](https://pilsunchoi.github.io/rehab-data-analysis/data/multiple-imputation.html) | [13-multiple-imputation.qmd](chapters/13-multiple-imputation.qmd) |
| 3 | [구조와 증상](https://pilsunchoi.github.io/rehab-data-analysis/regression/structure-and-symptoms.html) | [02-structure-and-symptoms.qmd](chapters/02-structure-and-symptoms.qmd) |
| 4 | [로지스틱 회귀](https://pilsunchoi.github.io/rehab-data-analysis/regression/logistic-regression.html) | [12-logistic-regression.qmd](chapters/12-logistic-regression.qmd) |
| 5 | [통증의 궤적](https://pilsunchoi.github.io/rehab-data-analysis/longitudinal/pain-trajectories.html) | [03-pain-trajectories.qmd](chapters/03-pain-trajectories.qmd) |
| 6 | [인공관절 치환술까지의 시간](https://pilsunchoi.github.io/rehab-data-analysis/survival/time-to-replacement.html) | [05-time-to-replacement.qmd](chapters/05-time-to-replacement.qmd) |
| 7 | [경쟁 위험](https://pilsunchoi.github.io/rehab-data-analysis/survival/competing-risks.html) | [09-competing-risks.qmd](chapters/09-competing-risks.qmd) |
| 8 | [신체활동과 통증](https://pilsunchoi.github.io/rehab-data-analysis/causal/activity-and-pain.html) | [04-activity-and-pain.qmd](chapters/04-activity-and-pain.qmd) |
| 9 | [성향점수](https://pilsunchoi.github.io/rehab-data-analysis/causal/propensity-score.html) | [07-propensity-score.qmd](chapters/07-propensity-score.qmd) |
| 10 | [인과 머신러닝](https://pilsunchoi.github.io/rehab-data-analysis/causal/causal-ml.html) | [08-causal-ml.qmd](chapters/08-causal-ml.qmd) |
| 11 | [부분상관 네트워크](https://pilsunchoi.github.io/rehab-data-analysis/graph/graphical-model.html) | [11-graphical-model.qmd](chapters/11-graphical-model.qmd) |
| A | [결합모형과 동적 예측](https://pilsunchoi.github.io/rehab-data-analysis/research/joint-model.html) | [10-joint-model.qmd](chapters/10-joint-model.qmd) |
| B | [SU정규 결합모형](https://pilsunchoi.github.io/rehab-data-analysis/research/su-normal-joint-model.html) | [06-su-normal-joint-model.qmd](chapters/06-su-normal-joint-model.qmd) |
| C | [Nonparanormal 그래프 모형](https://pilsunchoi.github.io/rehab-data-analysis/research/nonparanormal.html) | [14-nonparanormal.qmd](chapters/14-nonparanormal.qmd) |

원고 파일의 번호는 쓴 순서이고, 사이트의 장 번호는 책의 순서다. A\~C장은 연구 묶음이다.

## 2. 구조

```
├── chapters/             장 원고(.qmd, R 코드 포함)
├── R/
│   ├── oai.R             OAI 파일 읽기, 분석용 표, 시뮬레이션 데이터
│   ├── fit-lcmm.R        통증 궤적의 잠재계층 피팅(몇 시간)
│   ├── fit-jm.R          결합모형 피팅(수십 분)
│   ├── fit-su-joint.R    SU정규 결합모형의 피팅과 시뮬레이션 검증(25분 안팎)
│   └── fit-causal.R      여러 시점의 시험을 쌓은 평균 효과(장에서는 쓰지 않는다)
└── docs/
    └── oai-variables.md  받을 파일, 변수 이름의 형식, 사건 정의
```

## 3. 돌려 보기

필요한 패키지를 설치한다.

```r
install.packages(c("data.table", "survival", "lme4", "nlme", "JMbayes2", "lcmm", "grf", "MatchIt", "glasso", "mice", "ggplot2", "gridExtra", "scales", "knitr", "rmarkdown"))
```

장 원고는 Quarto로 렌더한다. R이 PATH에 없으면 `QUARTO_R`로 R의 `bin` 폴더를 알려 준다.

```bash
cd chapters
quarto render 01-data-and-measures.qmd --to html
```

OAI 데이터가 없어도 장은 끝까지 돈다. `data/raw/`가 비어 있으면 같은 형식의 시뮬레이션 데이터를 만들어 읽고, 문서 첫머리에 그 사실을 적는다. 시뮬레이션 데이터의 수치는 해석하지 않는다.

피팅이 오래 걸리는 세 장은 장 안에서 피팅하지 않고, 저장소 최상위에서 먼저 다음을 돌려 요약을 `outputs/`에 저장해 둔다. 파일이 없으면 그 절은 안내만 남기고 나머지는 그대로 돈다.

| 장 | 먼저 돌릴 것 |
|---|---|
| 5. 통증의 궤적 | `Rscript R/fit-lcmm.R` |
| A. 결합모형과 동적 예측 | `Rscript R/fit-jm.R` |
| B. SU정규 결합모형 | `Rscript R/fit-jm.R`, 그다음 `Rscript R/fit-su-joint.R` |

## 4. 원데이터로 바꾸기

1. NIMH Data Archive(NDA)에 Research Auth Service로 로그인하고 OAI 이용 약관에 동의한다.
2. `Enrollees.txt`, `AllClinical00.txt`\~`AllClinical14.txt`, `kXR_SQ_BU00.txt`, `Outcomes99.txt`를 받아 `data/raw/`에 둔다. ASCII(세로막대 구분) 판을 받는다.
3. 변수 이름이 맞지 않으면 `R/oai.R`의 `VARIABLES`를 고친다. 자세한 것은 [docs/oai-variables.md](docs/oai-variables.md)에 있다.

OAI 데이터는 이용 약관에 따라 다시 배포하지 않으므로 이 저장소에는 데이터가 없다.
