# US Consumer Shopping Behavior Analysis for Glam Apparel Expansion Strategy

## Repository Outline
1. **README.md** – Executive project overview, methodology, and key findings.
2. **glam_apparel_customer_behavior_analysis.ipynb** – End-to-end data processing, exploratory data analysis (EDA), inferential statistics, and business recommendations.
3. **shopping_behavior_clean.csv** – Curated dataset containing US consumer purchase attributes.

---

## Business Problem & Context
**Glam Apparel** is evaluating a market entry and retail expansion strategy into the United States. To establish a competitive advantage, the business requires a rigorous, data-driven understanding of US consumer purchasing behavior, category preferences, and spend drivers. This analysis delivers actionable insights to optimize pricing models, customer segmentation, geographic targeting, and promotional efficiency.

---

## Deliverables
- **Analytical Notebook**: Fully documented Python analysis (Exploratory Data Analysis & Inferential Hypothesis Testing).
- **Executive Insights**: Quantitative evaluation of retail spending behavior and demographic patterns.
- **Strategic Roadmap**: Data-backed business recommendations for pricing, omnichannel expansion, and customer retention.
- **Interactive Dashboard**: Tableau executive visualization dashboard accessible [here](https://public.tableau.com/app/profile/bayu.putradana/viz/DashboardM1Final2/DashboardM1pg1?publish=yes).

---

## Dataset Overview
- **Source**: *US Retail Shopping Behavior Dataset*
- **Scope & Scale**:
  - **Attributes**: 18 variables (including `Customer ID`, `Age`, `Gender`, `Item Purchased`, `Category`, `Purchase Amount (USD)`, `Payment Method`, `Location`, etc.)
  - **Volume**: ~3,900 customer transaction records
  - **Data Types**: Mixed numerical metrics and categorical features
- **Relevance**: Represents US retail purchasing patterns to directly inform Glam Apparel's market positioning.

---

## Methodology & Framework
1. **Data Preprocessing & Hygiene**: Treatment of missing values, structural cleaning, and outlier validation.
2. **Descriptive & Visual Analytics**: Central tendency measures, distributional variance, and category-level aggregation.
3. **Inferential Hypothesis Testing**:
   - **Confidence Intervals**: Precision bounds for mean transaction spend.
   - **Parametric Testing (t-Tests)**: Evaluated spend differences across demographic segments (µ = $60 USD and Male vs. Female).
   - **ANOVA**: Multi-group variance testing across product categories.
   - **Chi-Square Test of Independence**: Feature association testing between categorical attributes.
4. **Strategic Synthesis**: Translating statistical outputs into capital allocation, marketing, and expansion recommendations.

---

## Tech Stack & Tools
- **Programming Language**: Python 3.x
- **Development Environment**: Jupyter Notebook / Visual Studio Code
- **Data Engineering & Analytics**: Pandas, NumPy
- **Statistical Modeling**: SciPy (`scipy.stats`)
- **Data Visualization**: Matplotlib, Seaborn, Tableau

---

## References & Data Sources
- **Dataset Source**: [Shopping Behavior in the USA (Kaggle)](https://www.kaggle.com/datasets/zubairamuti/shopping-behaviours-dataset)