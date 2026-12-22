# ![Equal Work, Unequal Rings? | Esha Himagirish](assets/cover.svg)

<p align="center">
  <a href="https://colab.research.google.com/github/eshahima/equal-work-unequal-rings/blob/main/Equal_Work%2C_Unequal_Rings%3F_ESHA_HIMAGIRISH_2026_KWK_ML_x_Finance_Challenge_Final_Project.ipynb"><strong>Run in Colab ↗</strong></a>　 · 　<a href="https://github.com/eshahima/equal-work-unequal-rings/blob/main/Equal_Work%2C_Unequal_Rings%3F_ESHA_HIMAGIRISH_2026_KWK_ML_x_Finance_Challenge_Final_Project.ipynb">Read the notebook</a>　 · 　<a href="#key-results">Key results</a>　 · 　<a href="assets/certificate.pdf">Certificate</a>
</p>

## 01 · Research question

How does the association between marital status and earning over $50,000 differ between women and men, after accounting for education, occupation, age, and hours worked?

I explored those questions using Folktables ACS Income Dataset (California 2021 1-Year Person Survey). I used **personal income above $50,000** as a common threshold so I could compare groups and count how often a model placed someone on the wrong side of that line.

Those errors matter for financial tools that estimate income. An overall accuracy score can hide who gets underestimated. I wanted to see whether removing sex and marital status from the model would change those errors.

## 02 · Dataset

I used California person records from the [2021 American Community Survey](https://www.census.gov/programs-surveys/acs/microdata/access.2021.html), loaded through [Folktables](https://github.com/socialfoundations/folktables).

| Starting sample | After filtering | Prediction target |
|:---:|:---:|:---:|
| 386,061 records | **191,431 records** | `PINCP > 50000` |

`PINCP` measures total personal income, including sources beyond wages. 

## 03 · Data cleaning

I applied the Folktables adult filter and kept people reporting 1–80 usual work hours per week. I mapped the survey codes for sex and marital status to labels and grouped detailed education and occupation codes into broader categories.

<details>
<summary>View the six model inputs</summary>

| Survey field | Model input |
|---|---|
| `AGEP` | Age in years |
| `WKHP` | Usual hours worked per week |
| `SCHL` | Education group |
| `OCCP` | Occupation group |
| `SEX` | Sex as recorded in the survey |
| `MAR` | Marital status |

</details>

## 04 · Exploring the data

Among men, **64.3%** of married respondents and **53.4%** of divorced respondents reported income above $50,000. Among women, those shares were much closer at **48.4%** and **49.1%**.

![Income above $50,000 by marital status and sex. The largest gap between women and men appears among married respondents.](assets/income.png)

These percentages compare groups directly. I used logistic regression to see how the pattern changed after accounting for age, weekly hours, education, and occupation.

## 05 · Train/test split and baseline

I split the records into **153,144 for training** and **38,287 for testing**, preserving the share above $50,000 in both sets. I fitted scaling and one-hot encoding on training data only.

The simplest model always predicted income at or below $50,000. It achieved 54.25% accuracy while missing every person above the threshold. That made recall and F1 particularly useful for comparing models.

## 06 · Models and interaction analysis

| Model | Role in the analysis |
|---|---|
| Logistic regression | Estimate how each input relates to the odds of crossing the threshold |
| Separate logistic regressions by sex | Compare marital status associations within each group |
| Decision tree | Capture nonlinear patterns with a maximum depth of 8 |
| Random forest | Combine 100 trees with a maximum depth of 12 |

### Does the married-versus-divorced comparison differ by sex?

In the separate models, married men had **1.51 times the odds** of crossing the threshold compared with divorced men. For married women compared with divorced women, the estimate was **0.99**.

A [pooled regression with an interaction term](https://colab.research.google.com/github/eshahima/equal-work-unequal-rings/blob/main/Equal_Work%2C_Unequal_Rings%3F_ESHA_HIMAGIRISH_2026_KWK_ML_x_Finance_Challenge_Final_Project.ipynb#scrollTo=648PtNNxEeXf) tested the difference directly. The married-versus-divorced odds ratio was **1.553 times as large for men as for women** (95% CI 1.417–1.703, p < 0.001). This measures an association with crossing the threshold. It cannot establish how marriage changes someone's income.

## 07 · Evaluation

All five approaches used the same test records. Precision, recall, and F1 refer to people above $50,000.

| Model | Accuracy | Precision | Recall | F1 |
|:---|---:|---:|---:|---:|
| **Random forest** | **79.28%** | 0.7673 | **0.7852** | **0.7761** |
| Separate logistic regressions by sex | 78.36% | 0.7625 | 0.7654 | 0.7639 |
| Decision tree | 78.43% | **0.7734** | 0.7474 | 0.7602 |
| Logistic regression | 78.10% | 0.7645 | 0.7533 | 0.7588 |
| Majority-class baseline | 54.25% | 0.0000 | 0.0000 | 0.0000 |

The random forest had the highest F1 and recall, so I examined its errors in more detail.

## 08 · Fairness check

A **false negative** means the model missed someone above $50,000. A **false positive** means it placed someone above $50,000 whose income was at or below it.

The model missed 22.7% of women above the threshold and 20.6% of men. Splitting the results by marital status revealed a reversal.

| False negative rate | Women | Men |
|---|---:|---:|
| Married | 18.2% | 14.2% |
| Never married | 30.5% | 38.4% |

### What changed when I removed sex and marital status?

I retrained the random forest on the same split with the same settings using only age, weekly hours, education, and occupation. I kept the demographic labels for the audit.

![Removing sex and marital status lowered the female false negative rate to 19.1% and raised the male rate to 25.8%. False positive rates moved in the opposite direction.](assets/errors.png)

| Test metric | All six inputs | Four inputs |
|---|---:|---:|
| Accuracy | 79.28% | 78.94% |
| F1 | 0.7761 | 0.7699 |
| Absolute false negative gap | 2.1 pp | **6.7 pp** |
| Absolute false positive gap | 4.9 pp | **2.0 pp** |

*Gaps are absolute differences between women's and men's error rates in percentage points (pp).* [Explore the comparison in Colab ↗](https://colab.research.google.com/github/eshahima/equal-work-unequal-rings/blob/main/Equal_Work%2C_Unequal_Rings%3F_ESHA_HIMAGIRISH_2026_KWK_ML_x_Finance_Challenge_Final_Project.ipynb#scrollTo=XusTkXw_FTE1)

## 09 · Limitations
1. ACS dataset is an observational study, so it cannot show whether marriage causes higher income.
2. Data is limited to California in 2021 and cannot be generalized to other states or years.
3. Education (SCHL) and occupation (OCCP) were collapsed into broad categories, which masks within-group variation.
4. The analysis is restricted to individuals older than 16 who reported annual personal income above $100 and usual weekly working hours between 1 and 80. This excludes individuals without reported working hours and may introduce selection bias, particularly when examining differences in workforce participation by sex and marital status.
5. ACS survey weights (PWGTP) were not applied. Consequently, the reported percentages describe the filtered sample and may not represent California's broader population. Future work could incorporate survey weights and replicate weights to improve population-level estimates and uncertainty quantification.

<a name="key-results"></a>

## 10 · Results

> These findings help me conclude that marriage is strongly tied to higher earning odds for men even with equal work hours, education, and occupation.

1. All models beat the majority-class baseline (0.000 F1 / 0.543 accuracy). The **Random Forest** achieved the strongest overall performance (**0.776 F1 / 79.3% accuracy**), followed by **Per-Sex Logistic Regression** (0.764 F1), **Decision Tree** (0.760 F1), and **Logistic Regression** (0.759 F1).
2. Controlling for age, weekly hours, education, and occupation, married men have about 1.51 times the odds of earning over $50k compared to divorced men, while married women have virtually the same odds as divorced women.
3. Although the Random Forest model has strong overall F1 scores, the Random Forest model has higher false negative rates for women(**22.7%** overall). This means that it missed high-earning women more often than high-earning men(**20.6% FNR** for men).  
4. Dropping sex and marital status caused only a minor drop in overall accuracy/F1, but it did **not** make the model fair—instead, it shifted error rates in opposite directions between men and women.


## 11 · Conclusion and recommendations

1. Simply dropping sensitive attributes like sex and marital status does not guarantee fair outcomes. As the ablation experiment shows, removing them can worsen certain error disparities while shifting others, especially when remaining features can act as indirect representations.

2. Lenders, developers, and regulators should evaluate false negative rates, and false positive rates across sex and intersectional subgroups—not just overall accuracy or F1.
---

### Run the analysis

[Open the notebook in Colab](https://colab.research.google.com/github/eshahima/equal-work-unequal-rings/blob/main/Equal_Work%2C_Unequal_Rings%3F_ESHA_HIMAGIRISH_2026_KWK_ML_x_Finance_Challenge_Final_Project.ipynb), connect to a fresh Python runtime, and choose **Runtime → Run all**. The first code cell installs Folktables and downloads the survey data. The last code cell reproduces the two-model error comparison.

**Tools**　 Python · pandas · NumPy · scikit-learn · statsmodels · Matplotlib · Seaborn

### Recognition

I received a [Certificate of Achievement](assets/certificate.pdf) on December 11, 2026, for completing the Kode With Klossy x Goldman Sachs x Bloomberg Machine Learning × Finance Challenge.
