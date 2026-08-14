# Employee Data Analysis Experiment

## Objective

This experiment performs data exploration, cleaning, visualization, encoding, and feature scaling on an employee dataset.

## Dataset

The project uses `Employee.csv`, which contains employee-related information such as:

- Company
- Age
- Salary
- Place
- Country
- Gender

## Steps Performed

1. Imported the dataset using Pandas.
2. Checked the dataset shape, data types, missing values, and unique values.
3. Removed duplicate records.
4. Corrected inconsistent company names:
   - Infosys Pvt Lmt → Infosys
   - Tata Consultancy Services → TCS
   - CTS / Congnizant → Cognizant
5. Corrected the city name:
   - Podicherry → Pondicherry
6. Detected outliers in `Age` and `Salary` using the IQR method.
7. Treated age value `0` as missing data.
8. Filled missing categorical values using the mode.
9. Filled missing numerical values using the rounded mean.
10. Created an Age vs Salary scatter plot.
11. Created a bar chart showing employees from each city.
12. Applied One-Hot Encoding to Company, Place, and Gender.
13. Applied Label Encoding to the Company column.
14. Applied StandardScaler and MinMaxScaler to Age and Salary.
15. Saved the cleaned dataset as `Employee_cleaned.csv`.

## Files

- `Employee.csv` — Original dataset
- `Employee_cleaned.csv` — Cleaned dataset
- `Employee_Data_Analysis.ipynb` — Complete analysis notebook
- `README.md` — Project documentation

## Libraries Used

- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

