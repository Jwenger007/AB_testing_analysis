# A/B Testing Analysis – E-Commerce Conversion Optimization

## Executive Summary
This project analyzes an e-commerce A/B test with 290,585 users to determine 
whether a new landing page should replace the existing one. Using both frequentist 
and Bayesian statistical methods, the analysis finds no evidence that the new page 
improves conversion rates. At scale, rolling out the new page represents a potential 
annual revenue risk of €94,743.

---

## Project Overview
A mid-to-large scale e-commerce platform tested a new landing page against the 
existing one. Users were randomly split into two groups:

- **Control Group** → Old Page (147,202 users)
- **Treatment Group** → New Page (147,276 users)

The goal: determine with statistical confidence whether the new page drives 
more conversions.

---

## Key Results

| Metric | Value |
|---|---|
| Control Conversion Rate | 12.04% |
| Treatment Conversion Rate | 11.88% |
| Difference | -0.16% |
| Z-Statistic | 1.31 |
| P-Value | 0.19 |
| Probability old page is better (Bayesian) | 90.6% |
| Annual Revenue Risk (100k visitors) | €-94,743 |

> **Recommendation: Do not roll out the new page.**

---

## Business Impact by Traffic Scenario

| Monthly Visitors | Annual Revenue Impact |
|---|---|
| 50,000 | €-47,371 |
| 100,000 | €-94,743 |
| 250,000 | €-236,857 |

*Based on assumed €50 revenue per conversion. Real client data would provide more precise figures.*

---

## Geographic Segmentation

| Country | Control | Treatment | Difference |
|---|---|---|---|
| US | 12.06% | 11.85% | -0.22% |
| UK | 12.00% | 12.12% | +0.12% ✅ |
| CA | 11.88% | 11.19% | -0.69% |

> **Key Insight:** UK is the only market where the new page outperforms.  
> A UK-specific test with higher traffic could be worth pursuing.

---

## Visualizations

### Conversion Rate Comparison
![Conversion Rate Comparison](outputs/01_conversion_rate_comparison.png)

### Conversion Rate by Country
![Conversion by Country](outputs/02_conversion_by_country.png)

### Bayesian A/B Test – Difference Distribution
![Bayesian Distribution](outputs/03_bayesian_difference.png)

### Annual Revenue Impact by Scenario
![Business Impact](outputs/04_business_impact.png)

---

## Methods

This project combines two statistical approaches for a more complete picture:

**Frequentist Testing (Z-Test)**
- Tests whether the observed difference is statistically significant
- P-Value of 0.19 → No significant difference at 95% confidence level

**Bayesian Testing**
- Provides an intuitive probability instead of a binary yes/no
- 90.6% probability that the old page outperforms the new one
- More actionable for business decision making

---

## Data Cleaning
The raw dataset required quality assessment before analysis.

**Issue identified:** 3,893 users (1.32%) were mismatched between their 
group assignment and the page they actually saw.

| Issue | Count |
|---|---|
| Control group → saw new page | 1,928 |
| Treatment group → saw old page | 1,965 |
| **Total removed** | **3,893** |

| | Rows |
|---|---|
| Original dataset | 294,478 |
| After cleaning | 290,585 |

---

## Project Structure

    ab_testing_project/
    │
    ├── data/
    │   ├── raw/
    │   │   ├── ab_test.csv
    │   │   └── countries_ab.csv
    │   └── processed/
    │       └── ab_test_clean.csv
    │
    ├── notebooks/
    │   ├── 01_data_exploration.ipynb
    │   ├── 02_data_cleaning.ipynb
    │   ├── 03_analysis.ipynb
    │   └── 04_visualizations.ipynb
    │
    └── outputs/
        ├── 01_conversion_rate_comparison.png
        ├── 02_conversion_by_country.png
        ├── 03_bayesian_difference.png
        └── 04_business_impact.png

---

## Tools & Libraries

| Tool | Purpose |
|---|---|
| Python | Core analysis language |
| Pandas | Data manipulation |
| NumPy | Numerical calculations |
| SciPy & Statsmodels | Statistical testing |
| Matplotlib & Seaborn | Visualizations |
| Jupyter Notebook | Interactive analysis |

---

## Limitations

- Dataset contains only final conversion (0/1) – a full funnel analysis would 
  include add-to-cart rate and checkout rate for deeper insights
- Revenue figures based on assumed €50 per conversion – real client data would 
  provide more precise business impact
- No device segmentation available (mobile vs desktop)
- Test duration unknown – seasonality effects cannot be ruled out
- A -0.16% difference is practically small and could be influenced by external 
  factors such as marketing campaigns or seasonality

---

## Dataset

- **Source:** [Kaggle – E-commerce A/B Testing](https://www.kaggle.com/ahmedmohameddawoud/ecommerce-ab-testing)
- **License:** [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0)
- **Original analysis reference:** [Ahmed Mohammed Dawoud – Kaggle Notebook](https://www.kaggle.com/code/ahmedmohameddawoud/e-commerce-a-b-testing-project-walk-through)

---

## Author

**Johannes Wenger**  
Growth & Business Analyst  
[GitHub](https://github.com/Jwenger007)