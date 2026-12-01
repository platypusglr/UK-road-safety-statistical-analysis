UK-road-safety-statistical-analysis


## 📌 Project Overview
This project focuses on data cleaning, relational data integration, exploratory data analysis (EDA), and statistical hypothesis testing to identify key factors influencing [你的分析目标，例如：accident severity / customer behavior]. Rather than predictive modeling, the primary goal is to extract rigorous, statistically validated insights from raw data.

## 🗂️ Repository Structure
├── notebooks/
│   ├── 01_data_cleaning.ipynb          # Data validation, missing value handling (MAR/MNAR), and table joins
│   ├── 02_exploratory_analysis.ipynb   # Distribution analysis, outlier detection, and visual storytelling
│   └── 03_hypothesis_testing.ipynb     # Non-parametric & categorical statistical tests (Mann-Whitney U, Chi-Square)
├── images/                             # Exported key visualizations
└── README.md                           # Project summary and key findings

## 🛠️ Methodology & Tech Stack
* **Data Engineering & Cleaning:** Handled missingness mechanisms, removed duplicate/mismatched records, and joined multi-table relational datasets using `Pandas` (and `SQL`).
* **Exploratory Data Analysis (EDA):** Examined feature distributions, skewness, and interquartile ranges (IQR) using `Matplotlib` and `Seaborn`.
* **Statistical Hypothesis Testing:** Validated group differences and variable associations using `SciPy` (e.g., Mann-Whitney U test, Chi-Square test of independence).

## 📊 Key Findings
* *(这里等你有初步结论后填入，例如：)*
* **Finding 1:** [一句话总结你的第一个统计检验结果，附上 p-value]
* **Finding 2:** [一句话总结分布差异或相关性发现]

## 🚀 How to Run
All notebooks were developed in **Google Colab**. Click the **"Open in Colab"** badge or load the `.ipynb` files directly from GitHub into Colab, mounting your Google Drive where the raw dataset is stored.
