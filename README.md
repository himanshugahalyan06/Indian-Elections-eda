# 🗳️ Statistical Analysis of Electoral Patterns in Indian Democracy (1977–2015)

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![Samatrix Internship](https://img.shields.io/badge/Internship-Samatrix%20Consulting-red.svg)](https://samatrix.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

A comprehensive statistical data analysis and exploratory data study of Indian electoral trends across both national (Lok Sabha) and state (Vidhan Sabha) legislative assemblies. This project was completed as part of the **Samatrix 4-week Internship**.

---

## 📌 Project Overview
This repository contains a rigorous statistical exploration of historical Indian election data. The objective is to move beyond purely narrative political histories by applying quantitive analysis, descriptive statistics, and inferential hypothesis testing to uncover key structural patterns within the world's largest democracy.

The analysis spans:
* **Lok Sabha Elections (1977–2014)**: National parliamentary contests.
* **Vidhan Sabha Elections (1977–2015)**: State legislative assembly contests.

---

## 📊 Dataset Specifications
The analysis is conducted on two high-resolution, candidate-level datasets:

### 1. Vidhan Sabha Dataset (`ind-vidhan-sabha.csv`)
* **Size**: `327,294` candidate-level records.
* **Coverage**: 30 unique states, 36 election years (1977–2015).
* **Attributes**: State name (`st_name`), year, assembly constituency number (`ac_no`), constituency name (`ac_name`), candidate name (`cand_name`), candidate sex (`cand_sex`), party name (`partyname`), party abbreviation (`partyabbre`), total votes polled (`totvotpoll`), and total electors (`electors`).

### 2. Lok Sabha Dataset (`ind-lok-sabha.csv`)
* **Size**: `73,081` candidate-level records.
* **Coverage**: 35+ states/UTs, 11 election cycles (1977–2014).
* **Attributes**: State name (`st_name`), year, parliamentary constituency number (`pc_no`), constituency name (`pc_name`), constituency type (`pc_type`), candidate name (`cand_name`), candidate sex (`cand_sex`), party name (`partyname`), party abbreviation (`partyabbre`), total votes polled (`totvotpoll`), and total electors (`electors`).

---

## ⚙️ Data Preprocessing & Cleaning Pipeline
To ensure high statistical reliability, several data cleaning tasks were systematically performed inside the Jupyter notebook:
* **Party Abbreviation Imputation**: Raw Vidhan Sabha records contained `2,706` missing party abbreviations. A mapping was built from each `partyname` to its most frequent `partyabbre` (using `.groupby().agg()`). Remaining unresolved abbreviations were labeled as `'IND'` (Independent).
* **Constituency Name Resolution**: Missing constituency names (`ac_name`) were resolved using a mapping of constituency numbers (`ac_no`) to their corresponding name within each state, ensuring stability across election cycles.
* **Gender Attribute Imputation**: Missing values in `cand_sex` were filled with `'U'` (Unknown/Unspecified) to preserve candidate counts without introducing bias.
* **Null Filtering**: Removed candidate entries with null `totvotpoll` records (7 rows in Vidhan Sabha) and resolved zero-elector inconsistencies to prevent divide-by-zero errors in voter turnout calculations.
* **Normalization of Party Names**: Handled duplicate representations of major parties (e.g., merging `INC(I)` and `INC`).

---

## 🔍 Analytical Roadmap
The analysis is split into two major modules:

### 1. State Assembly (Vidhan Sabha) Analysis
* **Candidate Gender Distribution**: Visualization of historical female candidature representation.
* **Average Candidates per Seat**: Trend analysis of the average number of contestants per seat over time.
* **Voter Turnout Trends**: Tracking turnout percentage (total votes polled / total electors) by year.
* **Most Active Parties**: Highlighting the top 10 parties by overall candidate nominations.
* **Vote Share vs. Seat Share**: Analyzing the mismatch between total popular votes and actual seats won, illustrating the structural behavior of the First-Past-The-Post (FPTP) system.
* **State-Level Case Study (Gujarat)**: Dedicated deep-dive into Gujarat assembly elections, exploring top winning parties, seat counts, vote share trends, and voter turnout.

### 2. National Parliament (Lok Sabha) Analysis
* **Gender-Based Win Rates**: Evaluating candidate participation by gender alongside victory conversion rates.
* **Party Performance & Vote Share Trends**: Tracking the rise and fall of the top 5 political parties.
* **Inequality in Vote Distribution**: Applying **Lorenz Curves** and computing the **Gini Coefficient** to quantify the concentration of votes among top contestants.
* **Voter Turnout Distribution Dynamics**: Evaluating the shape of the vote-share percentage using **Skewness** and **Kurtosis** metrics.
* **Inferential Hypothesis Testing**:
  * *One-Way ANOVA*: Checking if the mean vote share of the BJP differs significantly across different states.
  * *Welch's Two-Sample T-Test*: Comparing the average vote share of the ruling party vs. opposition alliances.
* **Correlation Heatmap**: Analyzing the correlation between the vote shares of top 5 national parties.
* **Incumbency Retention Rate**: Measuring the percentage of seats retained by the same party across consecutive elections.
* **Vote Share Swing Analysis**: Year-over-Year (YoY) percentage point swing for top parties.

---

## 📈 Key Statistical Findings

### 🧬 Vote Inequality & Concentration (Lorenz & Gini)
* The Gini coefficient and Lorenz curve reveal extreme concentration of vote distribution within constituencies.
* The **bottom 70%–80% of candidates** collectively capture only a small fraction of the total votes.
* Most of the voting share remains heavily concentrated between the winner and the runner-up, highlighting how the FPTP system effectively filters out minor candidates.

### 📊 Hypothesis Testing & Inference
* **State-wise BJP Vote Share Variance (ANOVA)**:
  * Running a one-way ANOVA across states with $\ge 3$ elections shows **$F = 14.90$**, with a **$p\text{-value} < 0.0001$**.
  * **Result**: We reject the null hypothesis, confirming statistically significant variations in BJP's strength across different states.
* **Ruling vs. Opposition (T-Test)**:
  * Welch's Independent t-test was conducted comparing ruling and opposition vote share distributions, highlighting the statistical significance of incumbency advantage and national alliance waves.

### 🔗 Correlation Matrix Analysis (Top 5 Parties)
* **BJP & BSP**: Strong positive correlation (**$r = 0.82$**). This indicates both parties expanded concurrently, filling the political vacuum created by the decline of Congress dominance in different regions, rather than direct competition.
* **BJP & INC**: Strong negative correlation (**$r = -0.81$**), confirming a direct substitution effect as voters shifted support between the two primary national contenders.
* **CPM & BJP**: Weak negative correlation (**$r = -0.31$**), reflecting CPM's geographical concentration in states (West Bengal, Kerala, Tripura) where the BJP historically had a minimal footprint.

### 🔄 Seat Retention and Churn
* Seat-level incumbency retention ranges from a low of **29.0% (1980)** (post-Janata Party collapse) to a high of **62.6% (1984)** (national sympathy wave).
* On average, individual Lok Sabha seats are highly competitive, demonstrating significant churn even during periods of stable national leadership.

### 👩‍💼 The Gender Representation Paradox
* Historically, female candidature has sat below **5%** of all contestants.
* However, when nominated, female candidates exhibit a **higher win rate** than their male counterparts.
* **Conclusion**: The gender gap is not a voter-bias problem, but rather a supply-side/nomination-stage barrier within political parties.

---

## 🛠️ Tech Stack & Libraries
* **Language**: Python 3.8+
* **Environment**: Jupyter Notebook
* **Data Manipulation**: `pandas`, `numpy`
* **Statistical Computation**: `scipy.stats` (Skewness, Kurtosis, ANOVA, T-Tests)
* **Visualization**: `matplotlib`, `seaborn`
* **Report Extraction**: `pypdf`, `pdfplumber`

---

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/himanshugahalyan06/Indian-Elections-eda.git
cd Indian-Elections-eda
```

### 2. Install Dependencies
You can install the necessary packages using `pip`:
```bash
pip install pandas numpy matplotlib seaborn scipy pypdf pdfplumber jupyter
```

### 3. Run the Jupyter Notebook
Open and run the analysis notebook:
```bash
jupyter notebook Himanshu_Gahalyan_Elections.ipynb
```

---

## 📁 Repository Structure
```
├── README.md                                                   # Project documentation
├── Himanshu_Gahalyan_Elections.ipynb                          # Jupyter notebook with EDA & stats
├── Himanshu_Gahalyan_Indian_election_statistics_project_repor.pdf.pdf # Final project report (PDF)
├── ind-lok-sabha.csv                                           # National election dataset
└── ind-vidhan-sabha.csv                                        # State assembly election dataset
```

---

## 🎓 Internship & Submission Credits
* **Author**: Himanshu Gahalyan
* **Affiliation**: Samatrix Consulting Pvt Ltd
* **Project Type**: Individual Statistics Project Submission (4-Week Internship)
