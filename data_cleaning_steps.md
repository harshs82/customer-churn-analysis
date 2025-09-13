# 🧹 Data Cleaning Steps

1. **Handling Missing Values**
   - Checked null values using `.isnull().sum()`
   - Filled missing `TotalCharges` with median.

2. **Encoding Categorical Variables**
   - Converted categorical columns (gender, contract type, payment method) into numerical using `pd.get_dummies()`.

3. **Removing Duplicates**
   - Checked and removed duplicate rows.

4. **Scaling Numerical Features**
   - Applied StandardScaler to features like `MonthlyCharges`, `TotalCharges`, `tenure`.

5. **Feature Engineering**
   - Created a new feature `AvgMonthlySpend = TotalCharges / tenure`.
   - Converted `Churn` column to binary (Yes → 1, No → 0).
