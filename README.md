# abt-financial-analysis
Financial performance analysis of Abbott Laboratories (ABT) relative to the sample
# Financial Performance Analysis of Abbott Laboratories (ABT)

## Project Overview
This project examines the financial performance of Abbott Laboratories (ABT) relative to a broader sample of firms. The analysis focuses on four key aspects: sales, net income, profitability, and the relationship between firm size and profitability. By comparing ABT with the sample average, this project aims to evaluate whether ABT stands out as a larger and stronger-performing firm.

## Research Questions
1. How does Abbott Laboratories (ABT) compare with the sample average in terms of sales over time?  
2. How does ABT compare with the sample average in terms of net income over time?  
3. How does ABT’s profitability compare with the sample average across fiscal years?  
4. What is the relationship between firm size and profitability, and how does ABT compare with other firms in the sample?  

## Data Description
The dataset contains firm-level financial information across multiple fiscal years. The key variables used in this analysis are:

- **Sales**
- **Net Income**
- **Total Assets**
- **Profitability**, measured as net income divided by total assets
- **Firm Size**, measured as the natural logarithm of total assets

Abbott Laboratories (ABT) is selected as the focal firm and is compared with the average performance of the sample.

## Methodology
To answer the research questions, this project uses data visualisation techniques:

- A line chart comparing **average sales by fiscal year** for the sample and ABT
- A line chart comparing **average net income by fiscal year** for the sample and ABT
- A line chart comparing **average profitability by fiscal year** for the sample and ABT
- A scatter plot showing the relationship between **firm size and profitability**, with ABT highlighted

These visualisations help identify trends over time and position ABT relative to the broader sample.

## Figures and Findings

### Figure 1. Average Sales by Fiscal Year: Sample vs ABT
![Figure 1](figures/sales.png)

**Interpretation:**  
ABT’s sales are consistently far above the sample average throughout the period. While the sample average declines early and then remains relatively stable, ABT shows a clear upward trend from 2018 to 2022 before a slight fall in 2023. This suggests that ABT is substantially larger than the average firm in the sample in terms of revenue generation.

---

### Figure 2. Average Net Income by Fiscal Year: Sample vs ABT
![Figure 2](figures/net_income.png)

**Interpretation:**  
ABT’s net income is much higher than the sample average in every year. Its earnings rise strongly from 2018 to 2021, peak in 2021, and then decline moderately in the following years. In contrast, the sample average remains comparatively low and stable. This indicates that ABT outperforms the typical firm in the sample in terms of earnings.

---

### Figure 3. Average Profitability by Fiscal Year: Sample vs ABT
![Figure 3](figures/profitability.png)

**Interpretation:**  
ABT maintains positive and relatively stable profitability across the period. By contrast, the sample average profitability is strongly negative and highly volatile, especially in 2021. The unusually negative sample values suggest that the mean may be influenced by extreme observations or outliers, so the sample average should be interpreted cautiously. Even so, ABT clearly performs better than the sample average in profitability.

---

### Figure 4. Firm Size vs Profitability: Sample vs ABT
![Figure 4](figures/size_vs_profitability.png)

**Interpretation:**  
The scatter plot shows substantial variation in profitability across firms, especially among smaller firms. Many firms report negative profitability, and extreme negative values are more common among smaller or medium-sized firms. ABT appears on the far right side of the plot, indicating that it is one of the largest firms in the sample, and its profitability remains positive. This suggests that ABT combines large firm size with relatively stable financial performance.

## Overall Findings
Taken together, the four figures indicate that Abbott Laboratories (ABT) outperforms the sample average on several important financial dimensions. ABT reports substantially higher sales and net income than the average firm and maintains positive profitability over time. The firm size–profitability scatter plot further shows that ABT is one of the largest firms in the sample and has relatively stable returns compared with many smaller firms that display more volatile and negative outcomes.

## Conclusion
Overall, Abbott Laboratories (ABT) appears to be a large and financially strong firm relative to the sample. It consistently records higher sales and net income than the sample average and maintains positive profitability across fiscal years. The analysis also suggests that smaller firms in the sample are more likely to experience volatile and negative profitability, while ABT remains comparatively stable.

## Project Structure
```bash
project-folder/
│
├── README.md
├── analysis.ipynb
├── data/
│   └── dataset.csv
└── figures/
    ├── sales.png
    ├── net_income.png
    ├── profitability.png
    └── size_vs_profitability.png
