# SpendDNA – Your Wallet's Year-End Story

SpendDNA is a Python-based financial transaction analytics project developed as part of the Unlox Academy Week 2 Minor Project. It analyzes six months of fictional transaction data belonging to Rahul Sharma, a software engineer from Bengaluru, to uncover spending habits, financial patterns, and unusual transactions.

## Project Features

- **Transaction Parser:** Cleans and standardizes transaction dates, amounts, and types.
- **Vendor Extractor:** Identifies and standardizes vendor names from transaction descriptions.
- **Category Tagger:** Classifies transactions into meaningful spending categories.
- **Spending Overview:** Calculates total credits, debits, net savings, and category-wise spending.
- **Monthly Trend Analysis:** Examines monthly spending patterns and month-over-month changes.
- **Time-of-Day Patterns:** Identifies spending habits across different hours of the day.
- **Anomaly Detection:** Uses the Z-score method to identify unusually large transactions.
- **Spending Archetype Detection:** Identifies spending personalities based on transaction behaviour.

## Bonus Features

- Custom spending archetype detection.
- Day-of-week spending analysis.
- Vendor cleanup audit.
- Three-month spending forecast using NumPy.

## Technologies Used

- Python
- Pandas
- NumPy
- Google Colab
- datetime

## Project Constraints

The project follows the technical constraints specified in the Unlox Academy project brief.

**Allowed:** Python, NumPy, Pandas, and datetime.

**Not used:** Regular expressions, Matplotlib, Seaborn, Plotly, machine learning libraries, SciPy, statsmodels, and `collections.Counter`.

## Dataset

The project uses `rahul_transactions.csv`, containing fictional transaction records for six months (January–June 2024).

## How to Run

1. Download or clone this repository.
2. Open `SpendDNA_Nikhil.ipynb` in Google Colab.
3. Run the notebook cells from top to bottom.
4. When prompted, upload the `rahul_transactions.csv` dataset.
5. The notebook will process the transactions and generate the analysis outputs.

## Key Results

- Total transactions analyzed: **1,310**
- Total credits: **₹5,09,774**
- Total debits: **₹16,78,901**
- Net savings: **−₹11,69,127**
- Unclassified transactions: **0**
- Anomalies detected: **25**
- Custom archetype: **Instant Gratification Spender**
- July 2024 spending forecast: **₹2,74,535**

## Learning Outcomes

Through this project, I practised data cleaning, data transformation, vendor standardization, category mapping, exploratory data analysis, trend analysis, anomaly detection, NumPy-based forecasting, and result validation.

## Author

**Nikhil Deo**

MCA Student | NIT Jamshedpur

Data Science / Data Analytics – September 2026 Batch

## Project Output

### Part 1
![SpendDNA Output - Part 1](SpendDNA_Output1.png)

### Part 2
![SpendDNA Output - Part 2](spendDNA-output2.png)

### Part 3
![SpendDNA Output - Part 3](spendDNA-output3.png)
