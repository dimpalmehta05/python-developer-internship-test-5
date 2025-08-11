# python-developer-internship-test-5
Data Analysis on CSV Files Objective: Analyze sales data using Pandas. Tools :Python, Pandas, Jupyter Notebook / Colab Deliverables: Notebook + charts
sales_analysis.ipynb (Code Example)
# Step 1: Import libraries
import pandas as pd
import matplotlib.pyplot as plt

# Optional: Display plots inline
%matplotlib inline

# Step 2: Load CSV file
# Example CSV columns: Date, Product, Category, Quantity, Price
df = pd.read_csv("sales_data.csv")

# Step 3: Basic info
print("First 5 rows:")
display(df.head())

print("\nData Summary:")
display(df.describe())

print("\nMissing values:")
print(df.isnull().sum())

# Step 4: Add a 'Total_Sales' column
df["Total_Sales"] = df["Quantity"] * df["Price"]

# Step 5: Total sales by category
sales_by_category = df.groupby("Category")["Total_Sales"].sum().sort_values(ascending=False)
print("\nSales by Category:")
display(sales_by_category)

# Step 6: Sales trend over time
df["Date"] = pd.to_datetime(df["Date"])
sales_by_date = df.groupby("Date")["Total_Sales"].sum()

# Step 7: Top 5 products by sales
top_products = df.groupby("Product")["Total_Sales"].sum().sort_values(ascending=False).head(5)
print("\nTop 5 Products:")
display(top_products)

# Step 8: Plot - Sales by Category
plt.figure(figsize=(8,5))
sales_by_category.plot(kind="bar", color="skyblue")
plt.title("Total Sales by Category")
plt.xlabel("Category")
plt.ylabel("Total Sales")
plt.xticks(rotation=45)
plt.show()

# Step 9: Plot - Sales Trend
plt.figure(figsize=(10,5))
sales_by_date.plot(kind="line", marker="o")
plt.title("Sales Trend Over Time")
plt.xlabel("Date")
plt.ylabel("Total Sales")
plt.grid(True)
plt.show()

# Step 10: Plot - Top Products
plt.figure(figsize=(8,5))
top_products.plot(kind="bar", color="orange")
plt.title("Top 5 Products by Sales")
plt.xlabel("Product")
plt.ylabel("Total Sales")
plt.xticks(rotation=45)
plt.show()
Expected CSV Format
Date,Product,Category,Quantity,Price
2025-08-01,Laptop,Electronics,2,750
2025-08-02,Headphones,Electronics,5,50
2025-08-02,Shirt,Clothing,10,20
2025-08-03,Shoes,Clothing,4,40
2025-08-03,Mouse,Electronics,7,15
