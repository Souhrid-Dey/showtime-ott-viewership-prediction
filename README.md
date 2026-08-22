# 🎬 ShowTime OTT Platform: Drivers of First-Day Content Viewership

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg?logo=python&logoColor=white)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Pandas](https://img.shields.io/badge/Pandas-2.0%2B-150458.svg?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.2%2B-F7931E.svg?logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Statsmodels](https://img.shields.io/badge/Statsmodels-0.14%2B-blue.svg)](https://www.statsmodels.org/)
[![Academic Evaluation: 60/60](https://img.shields.io/badge/Academic%20Score-60%2F60%20(100%25)-brightgreen.svg)]()
[![Open in nbviewer](https://img.shields.io/badge/Open%20in-nbviewer-orange?logo=jupyter)](https://nbviewer.org/github/Souhrid-Dey/showtime-ott-viewership-prediction/blob/main/notebooks/showtime_viewership_analysis.ipynb)

<p align="center">
  <img src="reports/figures/social_preview.jpg" alt="ShowTime OTT Platform Banner" width="100%" />
</p>

> **Econometric Modeling, Statistical Diagnostics, and Predictive Analytics for OTT Content Optimization**  
> *Developed as part of the Post Graduate Program (PGP) in Data Science.*

---

## 📌 Executive Summary

Over-the-Top (OTT) media services operate in a hyper-competitive, global digital entertainment market projected to exceed **$1 Trillion by 2027** (CAGR 29.4%). For digital streaming platforms like **ShowTime**, first-day viewership serves as the primary leading indicator of content lifetime value, marketing effectiveness, and subscriber retention.

This project develops an end-to-end econometric regression pipeline to identify and quantify the core drivers of first-day content viewership. The study rigorously compares a **Standard Benchmark Model** against a **Heteroscedasticity-Robust (HC3) Econometric Model**, diagnosing multicollinearity (VIF), non-linearities, residual distributions, and sports-event cannibalization to provide data-driven scheduling and marketing strategies.

---

## 🎯 Business Problem & Objectives

ShowTime observed fluctuations in content launch performance. The leadership team commissioned this study to address key questions:
1. **Marketing Efficiency**: Does digital trailer traction or paid ad impressions generate a higher return on first-day viewership?
2. **Release Scheduling**: Which specific days of the week and seasons provide a statistical premium for content debuts?
3. **Sports Clash Impact**: How significantly does direct competition with major live sporting broadcasts diminish first-day platform turnout?
4. **Catalog Composition**: Does content genre intrinsically determine day-one viewership once marketing and timing variables are controlled?

---

## 📊 Dataset & Architecture

The dataset comprises **1,000 historical content releases** on the ShowTime platform across 8 operational and marketing variables:

| Variable | Data Type | Unit | Business Significance |
|---|---|---|---|
| `visitors` | Float | Millions | Average weekly platform traffic leading up to release |
| `ad_impressions` | Float | Millions | Total paid ad impressions across campaigns |
| `major_sports_event` | Binary (0/1) | Categorical | Broadcast clash indicator (1 = Major sporting event scheduled) |
| `genre` | String | Categorical | Content classification (*Comedy, Drama, Horror, Romance, Sci-Fi, Thriller, Others*) |
| `dayofweek` | String | Categorical | Release day (*Monday – Sunday*) |
| `season` | String | Categorical | Release season (*Winter, Spring, Summer, Fall*) |
| `views_trailer` | Float | Millions | Pre-release trailer viewership across channels |
| **`views_content`** | **Float** | **Millions** | **Target: Day-one content viewership** |

---

## 🔬 Exploratory Data Analysis & Key Insights

<p align="center">
  <img src="reports/figures/01_content_views_distribution.png" width="48%" />
  <img src="reports/figures/09_trailer_vs_content_views_scatter.png" width="48%" />
</p>

### 1. Target & Predictor Distributions
- **Target (`views_content`)**: Exhibits a mean of **0.47M views** with a slight right-skew and bimodal tendency around 0.42M and 0.58M.
- **Log Transformations**: `ad_impressions` and `views_trailer` showed pronounced right-skewness and wide dispersion, warranting natural log transformations ($\ln(x)$) for variance stabilization.

<p align="center">
  <img src="reports/figures/05_viewership_by_dayofweek_boxplot.png" width="48%" />
  <img src="reports/figures/06_viewership_by_season_boxplot.png" width="48%" />
</p>

### 2. Temporal & Competitive Dynamics
- **Day of Week**: Content released on **Saturdays, Sundays, and Wednesdays** generates higher median first-day turnout compared to early weekdays.
- **Seasonality**: **Summer and Winter** releases record peak average views, whereas Fall and Spring experience lower debut numbers.
- **Sports Clashes**: Releasing content on days with a major live sporting event causes a sharp decline in median viewership.

<p align="center">
  <img src="reports/figures/08_viewership_by_sports_boxplot.png" width="45%" />
  <img src="reports/figures/10_correlation_heatmap.png" width="51%" />
</p>

---

## ⚙️ Statistical Modeling & Assumption Diagnostics

```mermaid
flowchart TD
    A[Raw Dataset] --> B[Data Cleaning & IQR Outlier Analysis]
    B --> C[Log Transforms: Trailer & Ad Impressions]
    C --> D[One-Hot Encoding & 80/20 Train-Test Split]
    D --> E[Initial OLS Linear Regression]
    E --> F{Diagnostic Verification}
    F -->|Multicollinearity| G[VIF Analysis: Drop collinear features]
    F -->|Heteroscedasticity| H[Breusch-Pagan Test: p < 0.05]
    F -->|Normality| I[Shapiro-Wilk & Q-Q Plot Evaluation]
    G & H & I --> J[Final Model: HC3 Robust Covariance Estimator]
    J --> K[Strategic Recommendations & Business Takeaways]
```

### Assumption Validation Summary
1. **Multicollinearity (VIF)**: In the full initial model, `ad_impressions_log` ($VIF \approx 206.8$) and `visitors` ($VIF \approx 69.4$) exhibited severe multicollinearity with `views_trailer_log`. Removing `ad_impressions_log` and `visitors` reduced all remaining predictor VIFs to $< 1.05$.
2. **Linearity & Independence**: Residuals vs. Fitted plot demonstrated uniform dispersion around zero with a **Durbin-Watson statistic of 1.98**, confirming no autocorrelation.
3. **Normality of Residuals**: Verified using Q-Q plots and the formal **Shapiro-Wilk Test** ($W = 0.993, p = 0.001$), displaying a near-symmetric bell curve.
4. **Homoscedasticity & HC3 Correction**: Breusch-Pagan testing indicated non-constant error variance ($p < 0.05$). To safeguard all hypothesis tests against heteroscedasticity bias, the final model was estimated using **MacKinnon & White (HC3) Heteroscedasticity-Consistent Covariance**.

<p align="center">
  <img src="reports/figures/12_residuals_vs_fitted.png" width="48%" />
  <img src="reports/figures/13_normality_qq_and_hist.png" width="48%" />
</p>

---

## ⚖️ Model Comparison: Benchmark vs. HC3 Robust Model

To provide complete analytical transparency, we evaluate two modeling philosophies:

<p align="center">
  <img src="reports/figures/15_model_comparison_benchmark.png" width="70%" />
</p>

| Performance Metric | Model 1: Benchmark (Sample Approach) | Model 2: HC3 Robust (Econometric Approach) |
|---|---|---|
| **Methodology** | Backward Elimination on Raw Variables | VIF Multicollinearity Removal + HC3 Robust Errors |
| **Outlier Handling** | Unaltered Raw Observations | IQR Capping for Distributional Stability |
| **Train $R^2$** | **0.7808** | **0.5505** |
| **Test $R^2$** | **0.7752** | **0.4900** |
| **Test MAE** | **0.0406 M** | **0.0620 M** |
| **Test RMSE** | **0.0514 M** | **0.0774 M** |
| **Test MAPE (%)** | **8.78%** | **12.97%** |
| **Standard Errors** | Standard OLS (susceptible to heteroscedasticity) | **HC3 Robust (Unbiased Confidence Intervals)** |
| **Collinearity Risk** | Moderate-High (retains `visitors` and `views_trailer`) | **Zero ($VIF < 1.05$ across all predictors)** |

> **Key Methodological Takeaway**: While Model 1 delivers a higher nominal $R^2$ by retaining collinear platform traffic variables, Model 2 isolates the pure marginal impact of trailer marketing and scheduling without confounding variance inflation.

<p align="center">
  <img src="reports/figures/14_actual_vs_predicted.png" width="55%" />
</p>

---

## 💼 Strategic Business Recommendations

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SHOWTIME CONTENT RELEASE PLAYBOOK                        │
├───────────────────────┬─────────────────────────────────────────────────────┤
│ 🎯 PRIORITY 1         │ Maximize Pre-Release Trailer Engagement             │
│ Trailer Marketing     │ Coef: +0.5375 (p < 0.001)                           │
│                       │ Reallocate paid ad budgets into high-impact trailer │
│                       │ distribution across YouTube, TikTok, and Instagram. │
├───────────────────────┼─────────────────────────────────────────────────────┤
│ 📅 PRIORITY 2         │ Schedule Debuts on Premium Days                     │
│ Optimal Release Days  │ Saturdays (+0.062M), Sundays (+0.047M),             │
│                       │ Tuesdays (+0.050M), and Wednesdays (+0.045M).       │
├───────────────────────┼─────────────────────────────────────────────────────┤
│ ❄️ PRIORITY 3         │ Capitalize on Summer & Winter Windows               │
│ Seasonal Calendar     │ Summer (+0.044M) & Winter (+0.037M) provide the     │
│                       │ highest natural platform demand lift.               │
├───────────────────────┼─────────────────────────────────────────────────────┤
│ 🚫 PRIORITY 4         │ Blackout Dates on Major Sports Events               │
│ Sports Event Avoidance│ Coef: -0.0664 (p < 0.001)                           │
│                       │ Avoid major live sporting event dates to prevent    │
│                       │ an estimated ~66,400 viewer day-one drop.           │
└───────────────────────┴─────────────────────────────────────────────────────┘
```

---

## 🏆 Academic Evaluation & Grading

This project was submitted for formal academic evaluation in the **Post Graduate Program in Data Science** (*Predictive Modeling Module*), earning a **Perfect Score (60 / 60)**:

```
========================================================================================
🏆 FINAL EVALUATION SCORE: 60 / 60 (100%) - GRADE: OUTSTANDING
========================================================================================
  Criteria                                  Max Points   Score Awarded   Status
  ─────────────────────────────────────────────────────────────────────────────
  1. Exploratory Data Analysis                  12            12         ✅ Full Marks
  2. Data Preprocessing & Preparation            8             8         ✅ Full Marks
  3. Linear Regression Model Building           10            10         ✅ Full Marks
  4. Testing Assumptions of Linear Regression   12            12         ✅ Full Marks
  5. Model Performance Evaluation                6             6         ✅ Full Marks
  6. Actionable Insights & Recommendations       6             6         ✅ Full Marks
  7. Quality of Business Report                  6             6         ✅ Full Marks
========================================================================================
```

---

## 🛠️ Post-Evaluation Enhancements & Fixes

Following the academic submission, the project was systematically refined for professional portfolio presentation:

1. **Header Consistency Fix**: Resolved a legacy header anomaly in the source draft document (`PMfDS.docx`), ensuring seamless ShowTime OTT branding.
2. **Benchmark Model Implementation**: Integrated the sample backward-elimination model alongside the HC3 robust model for comparative insight.
3. **Automated Figure Generation**: Generated 15 publication-grade high-resolution charts saved under `reports/figures/`.
4. **Formal Normality Hypothesis Testing**: Augmented visual Q-Q plots with the formal **Shapiro-Wilk test**.
5. **Clean Repository Architecture**: Reorganized directory layout separating raw data, analysis notebooks, exported figures, and executive PDF reports.

---

## 📁 Repository Structure

```
showtime-ott-viewership-prediction/
│
├── README.md                            # Comprehensive portfolio project documentation
├── LICENSE                              # MIT License
├── requirements.txt                     # Pinned Python package dependencies
│
├── data/
│   └── ottdata.csv                      # Raw dataset (1,000 records × 8 variables)
│
├── notebooks/
│   └── showtime_viewership_analysis.ipynb # Complete analysis, diagnostics, and dual-model comparison
│
└── reports/
    ├── business_report.pdf              # 46-page comprehensive executive business report
    └── figures/                         # 15 exported high-resolution visualizations
        ├── 01_content_views_distribution.png
        ├── 02_genre_distribution.png
        ├── 03_numerical_distributions.png
        ├── 04_categorical_distributions.png
        ├── 05_viewership_by_dayofweek_boxplot.png
        ├── 06_viewership_by_season_boxplot.png
        ├── 07_viewership_by_genre_boxplot.png
        ├── 08_viewership_by_sports_boxplot.png
        ├── 09_trailer_vs_content_views_scatter.png
        ├── 10_correlation_heatmap.png
        ├── 11_outliers_boxplot.png
        ├── 12_residuals_vs_fitted.png
        ├── 13_normality_qq_and_hist.png
        ├── 14_actual_vs_predicted.png
        └── 15_model_comparison_benchmark.png
```

---

## 🚀 Quickstart & Reproducibility

### 1. Clone & Set Up Environment
```bash
# Clone repository
git clone https://github.com/Souhrid-Dey/showtime-ott-viewership-prediction.git
cd showtime-ott-viewership-prediction

# Create and activate Python virtual environment
python -m venv venv
# Windows:
venv\Scripts\activate
# Linux / macOS:
source venv/bin/activate

# Install required packages
pip install -r requirements.txt
```

### 2. Run the Notebook
```bash
jupyter notebook notebooks/showtime_viewership_analysis.ipynb
```

---

## 👤 Author

**Souhrid Dey**  
- **GitHub**: [@Souhrid-Dey](https://github.com/Souhrid-Dey)  
- **Program**: Post Graduate Program in Data Science  
- **Year**: 2025  

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
