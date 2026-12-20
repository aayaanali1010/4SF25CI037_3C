# Exploratory Data Analysis (EDA) and Feature Engineering

## Student Details
- **Name:** Charanthipete Mulki Aayaan Ali
- **USN:** 4SF25CI037
- **Section:** 3C

## Project Overview
This project performs Exploratory Data Analysis (EDA) and Feature Engineering on the Google Play Store dataset. The objective is to understand app characteristics, identify data quality issues, discover patterns, and create meaningful features for further analysis.

## Dataset
- **Dataset:** Google Play Store Apps
- **Domain:** Mobile Applications
- **Source:** [Google Play Store Dataset](https://github.com/krishnaik06/playstore-Dataset)
- **Original file:** `googleplaystore.csv`
- **Processed file:** `googleplaystore_final.csv`

## Tools and Libraries
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Project Workflow

### 1. Dataset Understanding
- Loaded the dataset using Pandas.
- Examined dimensions, columns, data types and sample records.
- Checked memory usage and dataset structure.

### 2. Data Cleaning
- Identified missing values.
- Checked and removed duplicate records.
- Handled invalid ratings and incorrect records.
- Converted columns into suitable data types.
- Handled missing values.

### 3. Exploratory Data Analysis
- Performed descriptive statistical analysis.
- Conducted univariate, bivariate and multivariate analysis.
- Created visualizations to identify patterns and relationships.
- Recorded meaningful observations.

### 4. Feature Engineering
Created meaningful features such as:
- Reviews_Numeric
- Installs_Numeric
- Price_USD
- Is_Free
- Is_Paid
- Rating_Category
- Install_Category
- Reviews_Per_Install
- Genre_Count
- Updated_Year
- Updated_Month

Also created `Size_MB` during data preparation.

### 5. Final Analysis
- Summarized key findings.
- Validated engineered features.
- Saved the processed dataset as a CSV file.

## Repository Files
| File | Description |
|---|---|
| `Google_PlayStore_EDA.ipynb` | Python notebook containing the analysis |
| `googleplaystore.csv` | Original dataset |
| `googleplaystore_final.csv` | Cleaned and processed dataset |
| `README.md` | Project documentation |

## Conclusion
This project helped in understanding the Google Play Store dataset through data cleaning, exploratory analysis and feature engineering. Visualizations and statistical analysis helped identify useful patterns, while engineered features made the dataset more suitable for further analysis.

---
