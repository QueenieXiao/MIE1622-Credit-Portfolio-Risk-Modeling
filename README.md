# Credit Portfolio Risk Modeling using Monte Carlo Simulation

> **Developed a Monte Carlo simulation framework for estimating credit portfolio losses under correlated credit migration scenarios, with comprehensive tail-risk analysis using VaR, CVaR, and Kernel Density Estimation (KDE).**

---

## Overview

Credit portfolio losses are driven by correlated defaults, rating migrations, and concentration risk. Traditional analytical methods often underestimate extreme losses because they assume normally distributed portfolio returns.

This project develops a simulation-based credit risk framework that models correlated credit migration and compares multiple approaches for estimating portfolio tail risk.

The project evaluates:

* Monte Carlo Simulation
* Normal Approximation
* Kernel Density Estimation (KDE)

using both **Value-at-Risk (VaR)** and **Conditional Value-at-Risk (CVaR)** across multiple confidence levels.

---

## Key Features

* Correlated credit migration model with systematic and idiosyncratic risk factors
* Monte Carlo simulation for portfolio loss estimation
* VaR and CVaR estimation at multiple confidence levels
* KDE for heavy-tailed loss distribution modelling
* Comparison of Monte Carlo, KDE, and Normal Approximation
* Diversification and concentration risk analysis

---

## Methodology

```text
Credit Migration Model
          │
          ▼
Correlated Risk Factors
(Systematic + Idiosyncratic)
          │
          ▼
Monte Carlo Simulation
          │
          ▼
Portfolio Loss Distribution
          │
          ▼
Risk Measurement
(VaR / CVaR)
          │
          ▼
Method Comparison
MC • KDE • Normal Approximation
```

---

# Results

## Log-Scale Density of Portfolio Losses

<p align="center">
<img src="Xiangyin_Xiao_Code_and_Pictures_Assignment_3/Log-Scale Density Plot of Loss Tail - Portfolio 1.png" width="420">
<img src="Xiangyin_Xiao_Code_and_Pictures_Assignment_3/Log-Scale Density Plot of Loss Tail - Portfolio 2.png" width="420">
</p>

The Monte Carlo simulation accurately reproduces the portfolio loss distribution, while KDE captures heavy-tailed behaviour more effectively than the normal approximation. Portfolio 2 exhibits a noticeably lighter tail due to improved diversification.

---

## Tail Risk Distribution

<p align="center">
<img src="Xiangyin_Xiao_Code_and_Pictures_Assignment_3/Tail-Focused Loss Distribution - Portfolio 1.png" width="420">
<img src="Xiangyin_Xiao_Code_and_Pictures_Assignment_3/Tail-Focused Loss Distribution - Portfolio 2.png" width="420">
</p>

Tail-focused analysis highlights the impact of concentration risk. Portfolio 1 produces substantially larger extreme losses, whereas equal-value allocation in Portfolio 2 significantly reduces tail exposure.

---

## Key Findings

* Monte Carlo simulation closely matches out-of-sample loss distributions.
* KDE provides more accurate tail risk estimation than the normal approximation.
* Normal approximation consistently underestimates VaR and CVaR, especially at extreme confidence levels.
* Diversification significantly reduces concentration risk and extreme portfolio losses.

---

## Repository Structure

```text
.
├── credit_risk_simul_v2.ipynb        # Main implementation notebook
├── credit_driver_corr.csv            # Credit driver correlation matrix
├── instrum_data.csv                  # Portfolio data
├── Log-Scale Density Plot of Loss Tail - Portfolio 1.png
├── Log-Scale Density Plot of Loss Tail - Portfolio 2.png
├── Tail-Focused Loss Distribution - Portfolio 1.png
├── Tail-Focused Loss Distribution - Portfolio 2.png
├── MIE1622_Assignment_3.pdf          # Project report
├── README.md
└── .gitignore
```

---

## Technologies

* Python
* NumPy
* Pandas
* SciPy
* Matplotlib
* Jupyter Notebook

---

## Skills Demonstrated

* Credit Risk Modeling
* Monte Carlo Simulation
* Value-at-Risk (VaR)
* Conditional Value-at-Risk (CVaR)
* Kernel Density Estimation (KDE)
* Risk Analytics
* Quantitative Finance
* Statistical Modeling
* Data Visualization

---

## Future Improvements

Potential extensions include:

* Importance sampling for rare-event estimation
* Copula-based dependency modelling
* Stress testing under macroeconomic scenarios
* Model validation and backtesting
* Dynamic portfolio and time-varying correlations

---

## Author

**Xiangyin (Queenie) Xiao**

Master of Engineering, University of Toronto

Interested in **Risk Analytics, Credit Risk, Quantitative Finance, Actuarial Science, and Machine Learning**.
