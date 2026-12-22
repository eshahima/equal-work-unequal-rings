<div align="center">

# Equal Work, Unequal Rings?

**Marital status, personal income, and the errors hidden by overall accuracy**

<a href="https://colab.research.google.com/github/eshahima/equal-work-unequal-rings/blob/main/Equal_Work%2C_Unequal_Rings%3F_ESHA_HIMAGIRISH_2026_KWK_ML_x_Finance_Challenge_Final_Project.ipynb"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"></a>
<img src="https://img.shields.io/badge/ACS-California%202021-0F766E?style=flat-square" alt="ACS California 2021">
<img src="https://img.shields.io/badge/Python-scikit--learn-6353B4?style=flat-square" alt="Python and scikit-learn">

[View notebook](https://github.com/eshahima/equal-work-unequal-rings/blob/main/Equal_Work%2C_Unequal_Rings%3F_ESHA_HIMAGIRISH_2026_KWK_ML_x_Finance_Challenge_Final_Project.ipynb) · [Income patterns](#income-patterns) · [Model scores](#model-scores) · [Reproduce the analysis](#reproduce-the-analysis)

</div>

<table align="center">
<tr>
<td align="center"><strong>191,431</strong><br>Survey records</td>
<td align="center"><strong>79.28%</strong><br>Best test accuracy</td>
<td align="center"><strong>2.1 → 6.7 pp</strong><br>Gap in missed cases</td>
</tr>
</table>

## Who gets missed?

I trained a random forest to predict whether a person's annual income exceeded **$50,000**. Then I retrained it without sex and marital status. Accuracy stayed close to 79%, but the model changed who it missed.

> [!IMPORTANT]
> Among people above $50,000, the full model missed a larger share of women. The reduced model missed a larger share of men. The gap **more than tripled** and reversed direction.

| Test-set error | Full model | Without sex and marital status |
|:---|---:|---:|
| Missed cases · women | 22.7% | 19.1% |
| Missed cases · men | 20.6% | 25.8% |
| **False negative gap** | **2.1 pp** | **6.7 pp** |
| False alarms · women | 17.7% | 20.4% |
| False alarms · men | 22.6% | 18.4% |
| **False positive gap** | **4.9 pp** | **2.0 pp** |

A **missed case** is someone above the threshold classified at or below it. A **false alarm** is the reverse. Gaps are absolute differences between group rates in percentage points (pp).

The false positive gap narrowed as the false negative gap widened. For teams evaluating income estimates, this is a reason to track both errors after changing features and to check who experiences each one.

[Explore the side-by-side error charts in Colab ↗](https://colab.research.google.com/github/eshahima/equal-work-unequal-rings/blob/main/Equal_Work%2C_Unequal_Rings%3F_ESHA_HIMAGIRISH_2026_KWK_ML_x_Finance_Challenge_Final_Project.ipynb#scrollTo=XusTkXw_FTE1)

## Income patterns

How does the relationship between marital status and income differ for women and men? I started by comparing married and divorced respondents within each group.

| Share above $50,000 | Married | Divorced | Difference |
|:---|---:|---:|---:|
| Women | 48.4% | 49.1% | −0.7 pp |
| Men | 64.3% | 53.4% | +10.9 pp |

After adjusting for age, weekly hours, education group, and occupation group, the pattern persisted. Separate logistic regressions estimated married-versus-divorced odds ratios of **0.985 for women** and **1.507 for men**.

<details>
<summary><strong>How I tested the difference between groups</strong></summary>

A pooled logistic regression included an interaction between sex and marital status, with women and divorced respondents as the reference categories. It estimated a common slope for each adjustment variable across groups.

The married-versus-divorced odds ratio was **1.553 times as large for men as for women** (95% confidence interval 1.417–1.703, p < 0.001). This comparison concerns the odds of crossing the income threshold. It cannot establish how marriage affects a person's income.

[Inspect the regression in Colab](https://colab.research.google.com/github/eshahima/equal-work-unequal-rings/blob/main/Equal_Work%2C_Unequal_Rings%3F_ESHA_HIMAGIRISH_2026_KWK_ML_x_Finance_Challenge_Final_Project.ipynb#scrollTo=648PtNNxEeXf)

</details>

## Model scores

All models used the same **38,287 test records**. Precision, recall, and F1 refer to people above $50,000.

| Model | Accuracy | Precision | Recall | F1 |
|:---|---:|---:|---:|---:|
| **Random forest** | **79.28%** | 0.7673 | **0.7852** | **0.7761** |
| Separate logistic regressions by sex | 78.36% | 0.7625 | 0.7654 | 0.7639 |
| Decision tree | 78.43% | **0.7734** | 0.7474 | 0.7602 |
| Logistic regression | 78.10% | 0.7645 | 0.7533 | 0.7588 |
| Majority-class baseline | 54.25% | 0.0000 | 0.0000 | 0.0000 |

The baseline classified everyone at or below $50,000, missing every positive case. The random forest had the highest F1. Removing sex and marital status lowered its F1 to **0.7699** and accuracy to **78.94%**.

## Reproduce the analysis

1. [Open the GitHub notebook in Colab](https://colab.research.google.com/github/eshahima/equal-work-unequal-rings/blob/main/Equal_Work%2C_Unequal_Rings%3F_ESHA_HIMAGIRISH_2026_KWK_ML_x_Finance_Challenge_Final_Project.ipynb) and connect to a fresh Python runtime.
2. Choose **Runtime → Run all**. The first code cell installs Folktables and downloads the California survey data.
3. Check that the counts in the first grouped income table total **191,431**. The final code cell compares both random forests and plots their error rates.

<details>
<summary><strong>Data, features, and training settings</strong></summary>

- **Source** — [2021 American Community Survey, one-year public use microdata](https://www.census.gov/programs-surveys/acs/microdata/access.2021.html) via [Folktables](https://github.com/socialfoundations/folktables).
- **Sample** — California person records filtered with `folktables.adult_filter` and restricted to 1–80 usual weekly work hours.
- **Target** — `PINCP > 50000`. Total personal income includes more than wages. Exactly $50,000 belongs to the lower category.
- **Inputs** — Age, weekly hours, education group, occupation group, sex, and marital status. The reduced model keeps the first four.
- **Split** — Stratified 80/20 split with seed 42. Preprocessing was fitted on the 153,144 training records.
- **Tree settings** — Maximum depth 8 for the decision tree. Both random forests used 100 trees, maximum depth 12, and seed 42.
- **Tools** — Python, pandas, NumPy, scikit-learn, statsmodels, Matplotlib, Seaborn, and Folktables.

</details>

## Limits and next steps

These are unweighted results from one state, one year, and one train/test split. The confidence interval does not incorporate the full survey design. Broad occupation and education groups can hide differences within categories. The study measures income classification errors and cannot establish effects on lending decisions.

I would next remove each feature separately and repeat the audit across years and data splits to see which disparities persist.

---

**[Esha Himagirish](https://github.com/eshahima)** · [Back to top](#equal-work-unequal-rings)
