# Major Companies Financial Analysis
### Excel · Tableau

**By Jasmine Unochi** · [LinkedIn](https://www.linkedin.com/in/jasmine-unochi-4613a3169) · [GitHub](https://github.com/unochifarah)

---

## Overview

The **Financial Statements of Major Companies (2009–2022)** dataset is a compilation of financial statement data collected from the annual 10-K reports and balance sheets of major publicly traded companies. It is a longitudinal (panel) dataset covering multiple industries from **2009 to 2022**, including several companies that later declared bankruptcy, allowing for comparisons across industries and over time.

The original dataset contains **24 columns**, with **one additional column created manually in Microsoft Excel** during data preparation. Records from **2023 were excluded** because many companies had incomplete financial data for that year.

---

## Questions Explored

1. Which company has the highest net profit margin?
2. Which industry has the lowest average profit margin?
3. How has revenue changed year-over-year across industries?
4. How did COVID-19 impact company revenues in 2020 compared to 2019?
5. Which company has the highest gross profit margin?
6. How has net income changed across industries over time?

---

## Process

For each business question, I first identified the relevant financial metrics and columns before breaking the problem into smaller analytical steps. Exploratory Data Analysis (EDA) was performed in Microsoft Excel using Pivot Tables to summarize and compare financial performance across companies and industries. After validating the findings, I built an interactive dashboard in Tableau Public to visualize the results.

---

## Findings

- **Microsoft (MSFT)** has the highest net profit margin among all companies in the dataset.
- **Finance** records the lowest average net profit margin, while **Manufacturing** also reports negative average profit margins.
- **The IT industry consistently leads both revenue and net income**, growing from **$124,993 million in 2009** to **$875,434 million in 2022**, representing nearly **7× growth**.
- **Amazon (AMZN)** was the only company to increase revenue during the COVID-19 pandemic in 2020, while most companies experienced declining revenues.
- **BCS** shows a **100% gross profit margin**, although this is expected because banks do not have traditional Cost of Goods Sold (COGS), making gross profit margin less meaningful for financial institutions.
- **McDonald's** maintains one of the highest profit margins despite operating in the food industry, demonstrating strong operational efficiency.
- **The IT industry has the strongest long-term profitability**, while the food industry achieves an impressive **22.6% average net profit margin** despite having the highest employee count among the industries analyzed.

---

## Conclusion

The analysis shows that the **IT industry has been the strongest performer** in both profitability and long-term revenue growth throughout the 2009–2022 period. While Finance and Manufacturing struggled with lower average profit margins, companies such as Microsoft consistently demonstrated exceptional financial performance.

The COVID-19 pandemic also highlighted major differences between industries, with Amazon being the only company to achieve significant revenue growth in 2020. Overall, the findings demonstrate how industry characteristics, business models, and external events can significantly influence financial performance.

---

## Dashboard Preview

> ![Dashboard](dashboard.png)

---

## Tools Used

| Tool | Purpose |
|------|---------|
| Microsoft Excel | Data cleaning, Pivot Tables, exploratory data analysis |
| Tableau Public | Dashboard design and data visualization |

---

## Dataset

**Source:** [Financial Statements of Major Companies (2009–2023)](https://www.kaggle.com/datasets/rish59/financial-statements-of-major-companies2009-2023/data) via Kaggle

**Period:** 2009–2022 (2023 excluded due to incomplete data)

**Fields:** 24 original columns + 1 manually created column

**Dashboard:** https://public.tableau.com/app/profile/jasmine.unochi/viz/MajorCompaniesFinancialAnalysis/Dashboard1