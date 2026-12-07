# Grab Revenue Analysis and Prediction

A learning project analyzing Grab quarterly revenue and practicing simple revenue forecasting.

## Dataset
- 12 quarters: 2023Q1–2025Q4.
- Revenue measured in USD millions.
- Data manually collected from Grab’s official quarterly earnings reports.
- Source: https://investors.grab.com/financial-information/quarterly-results/default.aspx

## Tools
- Python
- pandas
- Matplotlib
- scikit-learn
- Jupyter Notebook
- openpyxl

## Method
- Checked missing values and duplicate quarters.
- Arranged the data in chronological order.
- Visualized quarterly revenue.
- Trained Linear Regression using a sequential quarter number.
- Trained on 2023–2024 and tested on the four quarters of 2025.
- Compared predictions with a baseline that repeats the last training revenue.

## Test Results

| Method | MAE (USD millions) |
|---|---:|
| Linear Regression | 19.43 |
| Last known revenue | 78.75 |

Lower MAE means smaller average prediction error.

## Historical Forecast
After retraining on all 12 quarters, the model estimated **$923.35 million for 2026Q1**.

This estimate uses data only through 2025Q4. It is not actual reported revenue.

## Limitations
This small educational study uses only 12 observations. The model assumes a continuing linear trend and does not explicitly model seasonality or business changes.

## Project Notebook
Open `Grab_Revenue_Analysis_and_Prediction.ipynb` to view the code, results, and graphs.
