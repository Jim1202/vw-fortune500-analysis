# Volkswagen vs Toyota: Fortune Global 500 Analysis (2019–2021)

**Tools:** Python (pandas, matplotlib, seaborn) · Tableau · Fortune Global 500 dataset  
**Context:** Business analytics capstone project analysing competitive performance between Volkswagen and Toyota across three fiscal years.

---

## Project Overview

This project analyses Volkswagen's financial and operational performance between 2019 and 2021 using Fortune Global 500 data, benchmarking it against Toyota Motor — its closest direct competitor in the Motor Vehicles & Parts sector.

The analysis covers four key dimensions:
- Revenue scale and stability
- Profit margin comparison
- Fortune Global 500 ranking trajectory
- Operational efficiency (revenue per employee)

The findings informed a strategic roadmap for Volkswagen's path to improved profitability and operational efficiency through 2030.

---

## Key Findings

| Metric | Volkswagen | Toyota | Insight |
|---|---|---|---|
| Avg. Revenue (2019–2021) | ~$272B | ~$268B | Similar scale |
| Avg. Profit Margin | ~4.9% | ~7.1% | Toyota 2.2pp ahead |
| 2021 Rank | #10 | #9 | Neck and neck |
| Revenue/Employee | ~$420K | ~$710K | Toyota 70% more efficient |

**The core finding:** Volkswagen and Toyota operate at similar revenue scale, but Toyota consistently outperforms on profitability and operational efficiency — pointing to a structural efficiency gap rather than a market share problem.

---

## Charts

### Revenue Comparison
![Revenue](images/01_revenue_comparison.png)

### Profit Margin (%)
![Profit Margin](images/02_profit_margin.png)

### Fortune Global 500 Ranking
![Ranking](images/03_fortune_rank.png)

### Revenue per Employee
![Revenue per Employee](images/04_revenue_per_employee.png)

---

## Strategic Roadmap Summary

Based on the 2019–2021 analysis, four strategic priorities were identified for Volkswagen:

**1. Increase Profitability and Efficiency**
- Improve cost management across brands (VW, Audi, Porsche, Skoda)
- Simplify model platforms to reduce production complexity
- Target: raise operating margin from ~5% to 8–10% by 2030

**2. Streamline Operations and Workforce**
- Optimise global production networks to remove brand overlaps
- Focus on productivity per employee rather than headcount growth
- Use revenue per employee as a core KPI

**3. Strengthen Financial Discipline**
- Prioritise profitability over volume
- Strict capital expenditure control
- Focus investment on highest-margin product lines and regions

**4. Maintain Competitive Advantage**
- Monitor Toyota's lean manufacturing approach
- Leverage VW's scale for better supplier contracts
- Preserve brand identity while improving execution speed

---

## Data Source

Fortune Global 500 dataset (2019–2021), visualised originally in Tableau and replicated here in Python for reproducibility.

---

## Files

```
vw_analysis/
├── README.md
├── data/
│   └── vw_toyota_2019_2021.csv
└── images/
    ├── 01_revenue_comparison.png
    ├── 02_profit_margin.png
    ├── 03_fortune_rank.png
    └── 04_revenue_per_employee.png
```
