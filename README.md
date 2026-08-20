# 🎬 ShowTime OTT Platform: Drivers of First-Day Content Viewership

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg?logo=python&logoColor=white)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Pandas](https://img.shields.io/badge/Pandas-2.0%2B-150458.svg?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.2%2B-F7931E.svg?logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Statsmodels](https://img.shields.io/badge/Statsmodels-0.14%2B-blue.svg)](https://www.statsmodels.org/)
[![Academic Score: 60/60](https://img.shields.io/badge/Evaluation-60%2F60%20(100%25)-brightgreen.svg)]()

> **Predictive Modeling & Statistical Econometrics for OTT Content Performance Optimization**  
> *Developed as part of the Post Graduate Program (PGP) in Data Science.*

---

## 📌 Executive Summary

**ShowTime**, a leading digital Over-The-Top (OTT) streaming platform, faces the critical business challenge of identifying and quantifying the key drivers of **first-day content viewership**. With the global OTT market expanding rapidly, optimizing first-day engagement directly impacts content ROI, subscriber retention, and marketing allocation.

This project delivers an end-to-end econometric and predictive modeling pipeline using **Multiple Linear Regression (OLS)**, comprehensive **statistical assumption diagnostics** (Multicollinearity/VIF, Linearity, Normality, Homoscedasticity), **heteroscedasticity-robust standard errors (HC3)**, and actionable business strategies for content scheduling and marketing.

---

## 🎯 Business Problem & Objectives

1. **Quantify Key Drivers**: Determine which variables (marketing spend, platform traffic, release scheduling, sports events, trailer traction) significantly drive first-day content views.
2. **Optimize Content Release Strategies**: Establish optimal release days and seasons to maximize viewer turnout.
3. **Marketing ROI & Competition Mitigation**: Assess the true impact of trailer viewership vs. ad impressions and quantify the negative spillover effect of major sports broadcasts.
4. **Deliver Actionable Business Recommendations**: Formulate data-driven recommendations for executive and programming teams.

---

## 📊 Dataset & Variables

The dataset (`data/ottdata.csv`) contains 1,000 historical content releases across 8 key attributes:

| Variable | Type | Description |
|---|---|---|
| `visitors` | Continuous | Average number of platform visitors in the past week (in millions) |
| `ad_impressions` | Continuous | Total ad impressions across marketing campaigns (in millions) |
| `major_sports_event` | Categorical | Binary indicator (1 = Major sports event on release day, 0 = None) |
| `genre` | Categorical | Content genre (*Comedy, Drama, Horror, Romance, Sci-Fi, Thriller, Others*) |
| `dayofweek` | Categorical | Day of content release (*Monday – Sunday*) |
| `season` | Categorical | Season of content release (*Winter, Spring, Summer, Fall*) |
| `views_trailer` | Continuous | Number of trailer views prior to release (in millions) |
| **`views_content`** | **Target** | **First-day views of the content (in millions)** |

---

## 🔬 Methodology & Workflow

```mermaid
flowchart LR
    A[Raw Data Ingestion] --> B[Exploratory Data Analysis]
    B --> C[Data Preprocessing & Encoding]
    C --> D[Initial OLS Model]
    D --> E[Diagnostic Assumption Testing]
    E --> F[VIF & Feature Selection]
    F --> G[Robust Final Model HC3]
    G --> H[Business Insights & Strategy]
```

1. **Exploratory Data Analysis (EDA)**:
   - Univariate distributions (skewness assessment, log transformations)
   - Bivariate relationship analysis across days, seasons, genres, and trailer traction
   - Multivariable correlation matrix & collinearity detection
2. **Data Cleaning & Preprocessing**:
   - Duplicate and missing value verification
   - Outlier analysis and capping
   - One-Hot Encoding for categorical regressors (`drop_first=True`)
   - 80/20 Train-Test split (`random_state=1`)
3. **Statistical Modeling & Assumption Diagnostics**:
   - Initial OLS modeling via `statsmodels`
   - Multicollinearity diagnostics via Variance Inflation Factor (VIF)
   - Linearity & Independence evaluation (Residuals vs Fitted, Durbin-Watson)
   - Normality verification (Q-Q plots, Histograms)
   - Homoscedasticity testing (Breusch-Pagan test) & HC3 covariance correction
4. **Model Performance & Validation**:
   - $R^2$, MAE, RMSE, and MAPE across Train and Test sets

---

## 📈 Key Findings & Strategic Takeaways

- **Trailer Engagement is the #1 Driver**: Trailer viewership (`views_trailer_log`) has the highest positive statistical significance ($p < 0.001$, Coef $\approx +0.538$). Pre-release trailer marketing is the single strongest predictor of day-one success.
- **Timing Premium**:
  - **Days**: Saturdays, Sundays, Tuesdays, and Wednesdays exhibit statistically significant viewership premiums over baseline release days.
  - **Seasons**: Summer, Winter, and Spring significantly outperform Fall releases.
- **Sports Cannibalization**: Releasing content concurrently with major sporting events reduces first-day views by $\approx 0.066$ million ($p < 0.001$).
- **Genre Invariance**: Individual genre categories showed no statistically significant differential impact on day-one views once trailer traction and release timing were controlled.

---

## 📁 Repository Structure

```
showtime-ott-viewership-prediction/
│
├── README.md                            # Comprehensive project overview & documentation
├── LICENSE                              # MIT License
├── requirements.txt                     # Python dependencies
│
├── data/
│   └── ottdata.csv                      # Primary dataset (1000 records)
│
├── notebooks/
│   └── showtime_viewership_analysis.ipynb # End-to-end Python analysis & statistical modeling
│
└── reports/
    ├── business_report.pdf              # Comprehensive 46-page executive business report
    └── figures/                         # High-resolution generated charts and plots
```

---

## 🚀 Getting Started & Reproducibility

### Prerequisites
- Python 3.10+
- Virtual environment (recommended)

### Installation
```bash
# Clone the repository
git clone https://github.com/Souhrid-Dey/showtime-ott-viewership-prediction.git
cd showtime-ott-viewership-prediction

# Create and activate virtual environment
python -m venv venv
# On Windows:
venv\Scripts\activate
# On Linux/macOS:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### Running the Notebook
```bash
jupyter notebook notebooks/showtime_viewership_analysis.ipynb
```

---

## 🎓 Academic Evaluation & Verification

This project was submitted and evaluated as part of the **Post Graduate Program in Data Science** (Module: *Predictive Modeling*), receiving a **Perfect Score (60/60)**:

| Evaluation Criteria | Score | Status |
|---|---|---|
| **Exploratory Data Analysis** | **12 / 12** | ✅ Full Marks |
| **Data Preprocessing & Preparation** | **8 / 8** | ✅ Full Marks |
| **Model Building (Linear Regression)** | **10 / 10** | ✅ Full Marks |
| **Testing Assumptions of Linear Regression** | **12 / 12** | ✅ Full Marks |
| **Model Performance Evaluation** | **6 / 6** | ✅ Full Marks |
| **Actionable Insights & Recommendations** | **6 / 6** | ✅ Full Marks |
| **Quality of Business Report** | **6 / 6** | ✅ Full Marks |
| **Total** | **60 / 60 (100%)** | 🏆 **Grade: Outstanding** |

---

## 👤 Author

**Souhrid Dey**  
- **GitHub**: [@Souhrid-Dey](https://github.com/Souhrid-Dey)  
- **Program**: Post Graduate Program in Data Science  
- **Year**: 2025  

---

## 📄 License
This project is licensed under the [MIT License](LICENSE).
