# SpendDNA – Your Wallet's Year-End Story

**Project:** SpendDNA (Week 2 Minor Project)  
**Developed by:** Sneha D M  
**Organization:** The Unlox Academy  
**Dataset:** Rahul Sharma's Bank/UPI Transactions  
**Duration:** January 2024 – June 2024

## Project Overview

SpendDNA is a Python-based personal finance analytics project that analyzes bank and UPI transaction data to understand spending habits, financial behaviour, and savings patterns.

The project processes transaction records, identifies vendors, categorizes expenses, analyzes monthly spending trends, detects unusual transactions, and generates personalized spending archetypes.

The main objective is to transform raw financial transaction data into meaningful insights that help understand spending behaviour and financial patterns.

## Features

### 1. Transaction Parser
- Parses multiple date formats.
- Handles different currency formats.
- Standardizes transaction types into debit and credit.
- Removes duplicate transactions.
- Handles missing and invalid transaction values.
- Sorts transactions based on date and time.

### 2. Vendor Extractor
- Identifies vendors from transaction descriptions.
- Converts different merchant descriptions into canonical vendor names.
- Uses keyword-based matching.
- Supports vendors such as Amazon, Flipkart, Swiggy, Zomato, Uber, Ola, Netflix, Spotify, Zepto, Blinkit and others.

### 3. Category Tagger
Categorizes transactions into different spending categories:

- Food Delivery
- Quick Commerce
- E-commerce
- Transport
- Cafe
- Restaurants
- Subscriptions
- Utilities
- Groceries
- Investments
- Fuel
- Entertainment
- Personal Transfer
- Cash Withdrawal
- Income

### 4. Spending Overview
- Calculates total credits and debits.
- Calculates net savings.
- Calculates savings rate.
- Identifies the top five spending categories.
- Identifies the top five vendors based on spending.
- Calculates category-wise spending percentages.

Personal transfers are excluded from consumption-category percentages and vendor rankings, while total credits and debits include all transactions.

### 5. Monthly Trend Analysis
- Analyzes monthly spending patterns.
- Creates a category-wise monthly spending matrix.
- Calculates spending growth percentages.
- Identifies categories with the highest growth and decline.

### 6. Time-of-Day Patterns
- Analyzes transactions across 24 hours.
- Creates a category-wise hourly activity matrix.
- Identifies peak transaction hours.
- Analyzes late-night food delivery patterns.
- Identifies morning cafe spending patterns.

### 7. Day-of-Week Analysis
- Calculates average spending for each weekday.
- Compares weekday and weekend spending.
- Identifies differences in weekend and weekday expenses.

### 8. Anomaly Detection
- Uses the Z-score statistical method.
- Identifies unusually high transactions within each category.
- Flags transactions with a Z-score greater than 2.
- Displays the top unusual transactions.
- Provides category-wise anomaly counts.

### 9. Spending Archetype Detection

Identifies spending personalities using rule-based conditions and financial metrics.

The project includes the following archetypes:

- THE FOODIE
- THE QUICK COMMERCE JUNKIE
- THE SHOPAHOLIC
- THE INVESTOR
- THE LATE-NIGHT SNACKER
- THE CAB COMMUTER
- THE SUBSCRIPTION LOVER
- THE YOLO SPENDER
- THE DISCIPLINED SAVER
- THE KIRANA GHOSTER

Each archetype is identified using spending percentages, transaction counts, time patterns, and savings rates.

### 10. Bonus Features

**Vendor Cleanup Audit**
- Identifies transaction descriptions that could not be mapped to known vendors.
- Helps improve vendor classification.

**Spend Forecasting**
- Uses a rolling three-month average.
- Estimates the next month's spending for each category.
- Provides an estimated total spending amount.

## Technologies Used

- Python 3
- NumPy
- Pandas
- Google Colab
- Jupyter Notebook

## Project Structure

```text
SpendDNA/
│
├── SpendDNA_Sneha.ipynb
├── rahul_transactions.csv
└── README.md
```

**File Description:**

- `SpendDNA_Sneha.ipynb` – Contains the complete Python implementation and financial analysis.
- `rahul_transactions.csv` – Input dataset containing bank and UPI transaction records.
- `README.md` – Project documentation.

## Installation and Requirements

Requirements:

- Python 3
- NumPy
- Pandas
- Jupyter Notebook or Google Colab

Install the required libraries:

```bash
pip install numpy pandas
```

## How to Run the Project

### Using Google Colab

1. Open Google Colab.
2. Upload `SpendDNA_Sneha.ipynb`.
3. Upload the dataset `rahul_transactions.csv` when prompted.
4. Run all notebook cells sequentially.
5. View the generated financial analysis and final SpendDNA report.

### Using Jupyter Notebook

1. Install Python 3 and Jupyter Notebook.
2. Place the notebook and CSV dataset in the same folder.
3. Install NumPy and Pandas.
4. Open the notebook.
5. Execute all cells sequentially.

## Dataset Description

The project uses a bank/UPI transaction dataset covering January 2024 to June 2024.

The dataset contains information such as:

- Transaction date
- Transaction time
- Transaction description
- Transaction type
- Transaction amount
- Account balance
- Payment mode
- Reference number

The dataset is processed to identify spending categories, vendors, financial trends, and unusual transactions.

## Output

The final SpendDNA report provides:

- Executive financial summary
- Total income and expenses
- Net savings and savings rate
- Top spending categories
- Top vendors
- Monthly spending trends
- Time-of-day spending patterns
- Weekday and weekend comparisons
- Unusual transaction detection
- Spending personality archetypes
- Monthly spending forecast
- Key financial insights

## Key Learning Outcomes

- Understanding real-world financial transaction data.
- Data cleaning and preprocessing using Pandas.
- Numerical analysis using NumPy.
- String manipulation and vendor identification.
- Data categorization and aggregation.
- Statistical anomaly detection using Z-scores.
- Monthly spending trend analysis.
- Applying rule-based logic to identify spending patterns.
- Generating meaningful insights from financial datasets.

## Limitations

- Vendor identification depends on predefined keywords.
- Vendor mappings are specific to the current dataset.
- Z-score detection may be less reliable for small or highly skewed categories.
- Spending forecasts use a simple rolling average and do not account for all future trends.
- Spending archetypes are rule-based classifications, not professional financial assessments.

## Author

**Sneha D M**  
The Unlox Academy  
Week 2 Minor Project

---

**SpendDNA – Understanding Your Spending, Discovering Your Financial Personality.**
