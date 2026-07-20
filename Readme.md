# 🚲 Bike Buyers Behavior & Purchase Rate Analysis

> **Report Type:** Behavioral & Purchase Rate Analytics
> **Data Source:** Power BI Report (`Power_bi.pbix`)
> **Prepared by:** Senior Data Analyst
> **Scope:** Customer segmentation, purchase behavior, and income-driven insights

---

## (A) Executive Summary

This report delivers a comprehensive analysis of bike buyer behavior and purchase rates across multiple customer segments. The dataset captures transactional records across demographic and socioeconomic dimensions — including **age group**, **income level**, **education**, **occupation**, **marital status**, **gender**, **region**, and **commute distance**.

Key performance indicators tracked across the dashboard include:

| KPI | Description |
|---|---|
| **Total Transactions** | Overall volume of customer interactions recorded |
| **Total Buyers** | Count of customers who completed a bike purchase |
| **Non-Buyers** | Count of customers who did not purchase |
| **Purchase Rate (%)** | Proportion of customers who converted to buyers |
| **Average Income** | Mean income of customers analyzed |

The analysis reveals that purchase behavior is strongly influenced by income levels, age group, occupational category, commute distance, and educational background. Married customers represent a distinct and filterable segment within the dataset, enabling targeted segmentation analysis.

---

## (B) Business Problem

The business faces a core challenge: **understanding which customer profiles are most likely to purchase a bike**, and why a significant portion of potential customers do not convert into buyers.

Specific pain points driving this analysis include:

- **Low conversion visibility** — The business lacks clarity on what percentage of engaged customers actually make a purchase, and which segments underperform.
- **Demographic blind spots** — Without segmenting by age, education, and occupation, marketing efforts risk being broadly distributed with poor ROI.
- **Income-purchase correlation** — It is unclear whether income alone drives purchase decisions or whether it interacts with other variables such as commute distance and region.
- **Regional disparities** — Purchase rates may vary significantly across regions, but no structured view existed to compare buyer vs. income patterns geographically.
- **Commute behavior gap** — Customers with different commute distances may have vastly different motivations and purchase likelihoods, which were previously untracked.

---

## (C) Objective

The primary objectives of this analytical report are:

1. **Measure and monitor** the overall purchase rate (%) across all customer transactions.
2. **Identify high-converting segments** by breaking down purchase rates across:
   - Age Group
   - Education Level
   - Occupation
   - Commute Distance
   - Region
3. **Analyse income patterns** — Compare average income and total income distribution across regions and age groups to understand purchasing power.
4. **Segment by demographics** — Use gender and marital status (with a specific filter on *Married* customers) to surface behavioral differences.
5. **Support data-driven decision-making** for marketing, sales targeting, and product positioning strategies.
6. **Enable interactive exploration** via slicers (Marital Status, Gender) so stakeholders can dynamically filter insights to their area of interest.

---

## (D) Tools

The following tools and technologies were used to build, analyze, and deliver this report:

| Tool | Purpose |
|---|---|
| **Microsoft Power BI Desktop** | Primary BI platform for data modeling, visualization, and dashboard development |
| **Power Query (M Language)** | Data ingestion, transformation, and cleaning pipeline |
| **DAX (Data Analysis Expressions)** | Calculated measures — `Total Transaction`, `Total Buyer`, `Non Buyer`, `Purchase Rate (%)`, `Average of Income` |
| **Power BI Card Visuals** | KPI display for headline metrics at a glance |
| **Clustered Bar Charts** | Purchase Rate (%) breakdown by Education and Occupation |
| **Column Charts** | Purchase Rate (%) breakdown by Age Group and Commute Distance |
| **Line Chart** | Income trend (Average & Sum) across Region and Age Group |
| **Slicers** | Interactive filters for Marital Status and Gender |
| **Power BI Theme (CY26SU04)** | Custom visual theme applied for consistent styling |

---

## (E) Recommendations

Based on the structure and metrics surfaced in this report, the following strategic recommendations are proposed:

### 1. 🎯 Target Middle-Income, Mid-Career Segments
Income is a primary driver of bike purchases. Marketing campaigns should be concentrated on customer segments with above-average income, particularly those in professional or managerial occupations where purchasing power is highest.

### 2. 🎓 Leverage Education as a Segmentation Filter
Purchase rates vary by education level. Customers with higher education tend to correlate with higher income and greater propensity to purchase. Tailored messaging for college-educated and professional segments should be prioritized.

### 3. 🗺️ Invest in High-Performing Regions
Regional income and buyer data (via the line chart) highlight geographic disparities in purchase behavior. The sales team should allocate greater resources — promotions, dealerships, or digital spend — to regions with high average income but relatively low purchase rates, as these represent untapped conversion opportunities.

### 4. 🚴 Capitalize on Commute Distance Insights
Customers who commute moderate distances are more likely to see a bike as a practical investment. Targeted campaigns around commuting efficiency, cost savings, and health benefits should be directed at the commute distance segments with the highest purchase rates.

### 5. 👫 Prioritize Married Customer Segments
A dedicated filter on *Married* customers is embedded in the report, suggesting this is a strategically important segment. Married customers may represent joint household purchase decisions — promotions targeting family utility and value should be tested for this group.

### 6. 📊 Monitor Purchase Rate (%) as the North Star Metric
The Purchase Rate (%) KPI should be reviewed on a monthly basis to detect conversion trends. Any drop below baseline should trigger an immediate review of the affected demographic segment.

### 7. ⚧ Gender-Based Messaging Strategy
The Gender slicer enables split-view analysis. If purchase rates differ significantly between male and female customers, the marketing team should develop gender-specific creative assets and channel strategies.

---

## (F) Conclusion

This Power BI report provides a robust, multi-dimensional view of bike buyer behavior and purchase conversion rates. By dissecting customer data across **age, income, education, occupation, commute distance, region, gender, and marital status**, the business is now equipped to move from broad, untargeted outreach to precise, insight-driven engagement.

The key takeaway is that **purchase behavior is not uniform** — it is shaped by an interplay of income level, life stage (age group), practical need (commute distance), and socioeconomic factors (education and occupation). Understanding these drivers is the foundation for building a smarter, more efficient go-to-market strategy.

Going forward, it is recommended that this dashboard be refreshed on a **monthly cadence** with updated transactional data, and that the business establishes baseline benchmarks for Purchase Rate (%) by segment to track performance improvements over time. Further enrichment of the dataset with customer satisfaction scores or post-purchase data would significantly enhance the predictive power of future analyses.

---

*Report generated from `Power_bi.pbix` | Sections: Executive Summary · Business Problem · Objective · Tools · Recommendations · Conclusion*
