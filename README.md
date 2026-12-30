# UPI Digital Payments Analysis

Exploratory analysis of UPI transactions for 2024: cleaning messy data, then finding patterns in failures, spending and timing.

**Note:** this project uses **synthetic data** created for practice. The findings do not describe real UPI users.

**Dataset:** 20,350 raw records, 20,000 after removing 350 duplicates

## Key findings

- 93.2% of payments succeeded, 5.4% failed and 1.4% stayed pending
- 3G payments failed about 4 times as often as 4G (17.3% vs 4.2%)
- PhonePe (47.5%) and Google Pay (33.8%) handled about 81% of transactions
- Volume peaked in October, about 39% above September
- Median shopping spend was about 60% higher in Oct-Nov
- Activity peaked from 6 to 8 pm and was lowest from 1 to 4 am

## Recommendations

- Improve retry and low-data payment options for weak networks
- Add server capacity before the festive season and evening peaks
- Time shopping offers for October and November

## Data cleaning

- Removed 350 duplicate records
- Converted amounts and mixed date formats to proper types
- Standardised app, bank, state and status labels
- Handled missing and invalid values
- Flagged outlier amounts

## Charts

![Amount distribution](images/01_amount_distribution.png)
![UPI apps](images/03_upi_apps.png)
![Failure rate by network](images/06_failure_by_network.png)
![Festive spend](images/07_festive_spend.png)
![Day and hour heatmap](images/08_day_hour_heatmap.png)

## Tools

Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

## How to run

```bash
pip install pandas numpy matplotlib seaborn openpyxl jupyter
jupyter notebook upi_eda.ipynb
```

## Author

**Ghanashyam Kumbhar**
[LinkedIn](https://www.linkedin.com/in/shyamkumbhar01) | [GitHub](https://github.com/shyam-0121)
