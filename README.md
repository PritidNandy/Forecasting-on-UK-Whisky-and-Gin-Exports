# Forecasting the Impact of Trade Policies on UK Whisky and Gin Exports  

## Abstract  
This repository provides an academic research framework for forecasting the effects of international trade policies—specifically the 2019–2021 U.S. tariffs and the prospective UK–India Free Trade Agreement (FTA)—on UK whisky and gin exports.  
Using a combination of economic indicators, official trade statistics, and advanced forecasting techniques (SARIMAX and XGBoost), the study evaluates retrospective tariff impacts and prospective FTA scenarios. The repository is structured to ensure transparency, reproducibility, and accessibility for both academic and policy stakeholders.  

---

## Research Objectives  
1. **RO1:** Assess the retrospective impact of U.S. tariffs on UK whisky and gin exports.  
2. **RO2:** Construct a harmonised CN8 dataset from HMRC trade data, linked with macroeconomic indicators.  
3. **RO3:** Develop and evaluate forecasting models for UK spirits exports, comparing linear econometric and non-linear machine learning approaches.  
4. **RO4:** Simulate and forecast UK–India FTA scenarios, quantifying potential trade gains and losses.  

---

## Repository Structure  

### **Data Cleaning**  
- **Exchange.ipynb**  
  - Processes Bank of England exchange rate dataset (`Bank of England Database.csv`).  
  - Outputs cleaned exchange rate CSV.  

- **GDP.ipynb**  
  - Cleans IMF GDP dataset (`GDP_IMF.csv`).  
  - Produces country-level GDP indicators in cleaned format.  

- **CPIH.ipynb**  
  - Processes ONS CPIH dataset (`CPIH spirits.xls`).  
  - Outputs harmonised CPIH data for modelling.  

### **Exploratory Data Analysis (EDA)**  
- **EDA.ipynb**  
  - Cleans and prepares HMRC trade dataset (`US India export 2015–2025 08_07.csv`).  
  - Performs descriptive analysis of UK whisky and gin exports to the U.S. and India.  
  - Generates volatility measures, trend analysis, and correlations.  

### **Model Development**  
- **Model selection.ipynb**  
  - Splits dataset into training (2015–2022) and testing (2023–2025).  
  - Compares **SARIMAX** and **XGBoost** models.  
  - Evaluates predictive accuracy with MAE, RMSE, and MAPE.  

- **Analysis.ipynb**  
  - Final implementation of XGBoost-based forecasts.  
  - Conducts scenario and sensitivity analyses:  
    - Counterfactual “no tariff” baseline.  
    - Alternative UK–India FTA pathways (linear, direct step, phased, delayed).  
  - Produces final academic tables and figures.  

### **Stakeholder Dashboard**  
- **Dashboard.ipynb**  
  - Interactive dashboard for visualising forecasts and scenarios.  
  - Designed following Tufte’s principles of clarity, minimalism, and accessibility.  
  - Intended for policymakers, industry stakeholders, and academic dissemination.  

---

## Workflow  

```
Raw Data  →  Cleaning (Exchange, GDP, CPIH, HMRC)  
           →  EDA (Descriptive Analysis & Volatility)  
           →  Model Selection (SARIMAX vs XGBoost)  
           →  Forecasting & Scenario Analysis (XGBoost Final Model)  
           →  Dashboard (Stakeholder Visualisation)  
```

---

## Outputs  
- Harmonised cleaned datasets (CSV format).  
- Exploratory Data Analysis (EDA) graphs and volatility tables.  
- Model comparison results with performance metrics.  
- Final forecasts under tariff and FTA scenarios.  
- Interactive stakeholder dashboard.  

---

## Academic Contribution  
- Provides a comparative forward-looking analysis bridging econometrics and machine learning.  
- Extends literature on trade liberalisation by combining retrospective counterfactuals with prospective forecasts.  
- Contributes a reproducible framework for policy evaluation in international trade.  

---

## Requirements  
- Python 3.10+  
- Libraries:  
  - `pandas`, `numpy`, `matplotlib`, `seaborn`  
  - `xgboost`, `scikit-learn`, `statsmodels`  
  - `plotly`, `dash`  

Install dependencies:  
```bash
pip install -r requirements.txt
```  

---

## Datasets  

- Bank of England. (2024). *Statistical Interactive Database: Spot Exchange Rates*. Retrieved from [https://www.bankofengland.co.uk](https://www.bankofengland.co.uk)  
- International Monetary Fund (IMF). (2024). *World Economic Outlook Database*. Retrieved from [https://www.imf.org](https://www.imf.org)  
- Office for National Statistics (ONS). (2024). *Consumer Prices Index including owner occupiers’ housing costs (CPIH): Spirits*. Retrieved from [https://www.ons.gov.uk](https://www.ons.gov.uk)  
- HM Revenue & Customs (HMRC). (2024). *Overseas Trade in Goods Statistics (OTGS): UK Exports by CN8 Commodity Codes*. Retrieved from [https://www.uktradeinfo.com](https://www.uktradeinfo.com)  

---

## Citation  
If you use this repository, please cite as:  

*Nandy, P. (2025). Forecasting the Impact of Trade Policies on UK Whisky and Gin Exports: An Econometric and Machine Learning Approach. University of Exeter, MSc Dissertation Repository.*  
