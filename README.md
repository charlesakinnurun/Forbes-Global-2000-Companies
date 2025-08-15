### Data Cleaning and Preprocessing
```python
import pandas as pd

# Load the dataset
df = pd.read_csv("datasets/forbes_companies.csv",delimiter=";")

# Standardize the column names
df.rename(columns={
    "Rank":"rank",
    "Company":"company",
    "Headquarters":"headquarters",
    "Industry":"industry",
    "Sales ($B)":"sales_B",
    "Profit ($B)":"profit_B",
    "Assets ($B)":"assets_B",
    "Market Value ($B)":"market_value_B"
},inplace=True)

# Convert Numeric Columns
for col in ["profit_B","assets_B","market_value_B"]:
    df[col] = df[col].astype(str).str.replace(',', '').str.replace(r'(\d)\.(?=\d*\.)', r'\1', regex=True).astype(float)

# Display the cleaned data info and head
print(df.info())
print(df.head())

# Save the cleaned data
df.to_csv("datasets/forbes_companies_cleaned.csv")
print("Saved Successfully")
```