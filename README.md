# 🏥 Statistical Analysis for Healthcare Management

**Institution:** Hero Vired  
**Student:** Gangarapu Datha Naga Sai  
**Batch:** CPDA B1  
**Program:** Postgraduate Program in Business & Data Analytics  

---

## 📋 Project Overview

This project involves statistical analysis of data collected by **HealthCare Plus**, a multi-specialty hospital. The goal is to use statistical techniques to optimize hospital operations, improve patient care, and support data-driven decisions.

---

## 📁 Repository Contents

| File | Description |
|------|-------------|
| `Healthcare_Statistical_Analysis.ipynb` | Jupyter Notebook with all 10 solutions |
| `README.md` | Project documentation |

---

## 📊 Questions Covered

### Section A — Descriptive Statistics
| Q | Topic | Method |
|---|-------|--------|
| 1 | Patient Admissions | Mean, Median, Mode |
| 2 | Recovery Duration | Range, Variance, Std Deviation |
| 3 | Satisfaction Scores | Skewness & Kurtosis |
| 4 | Nurses vs Recovery Time | Pearson Correlation & Linear Regression |

### Section B — Inferential Statistics & Probability
| Q | Topic | Method |
|---|-------|--------|
| 5 | Emergency Wait Times | One-Sample T-Test |
| 6 | Cleanliness vs Satisfaction | Chi-Square Test |
| 7 | Treatment Methods A, B, C | One-Way ANOVA |
| 8 | Administration Times | Shapiro-Wilk Normality Test |
| 9 | Emergency Arrivals | Poisson Distribution |
| 10 | Daily Surgeries | Discrete Probability Distribution |

---

## 🛠️ Libraries Used

```python
numpy
pandas
scipy
matplotlib
seaborn
```

---

## 🔑 Key Findings

- **Nurse staffing** has a near-perfect negative correlation (r = -0.997) with recovery time
- **Cleanliness** and patient satisfaction are strongly dependent (Chi-Square p ≈ 0.000)
- **Treatment C** is the most effective post-surgery pain management method (ANOVA p = 0.0002)
- **Administration times** follow a normal distribution (Shapiro-Wilk p = 0.920)
- **P(exactly 3 emergency arrivals/hour)** ≈ 14% using Poisson(λ=5)

---

## ▶️ How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/nagasai-datha/Statistical-Analysis-Healthcare.git
   ```
2. Open the notebook:
   ```bash
   jupyter notebook Healthcare_Statistical_Analysis.ipynb
   ```
3. Run all cells: **Kernel → Restart & Run All**
