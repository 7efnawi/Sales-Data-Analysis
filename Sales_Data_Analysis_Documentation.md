# Sales Data Analysis Project Documentation

## Project Overview
This project aims to analyze sales data to extract valuable business insights. The analysis focuses on understanding product performance, customer behavior, and regional sales patterns to support data-driven decision making.

## Core Requirements
The following requirements were specified for this analysis:
1. Calculate total sales for each product
2. Identify the top 5 best-selling products
3. Analyze sales by country
4. Create bar charts and pie charts for visualization
5. Calculate the average order value

## Libraries and Tools Used

```python
import numpy as np          # For numerical and mathematical operations
import pandas as pd         # For data processing and analysis
import matplotlib.pyplot as plt  # For creating visualizations
import seaborn as sns       # For enhanced visualizations
```

## Data Loading and Exploration

### Reading the Data File
Pandas library was used to read the CSV data file:

```python
sales = pd.read_csv('sales_data_sample.csv', encoding='latin1')
```

The 'latin1' encoding was used to ensure proper reading of the file.

### Initial Data Exploration
The following functions were used to explore the data:

- `sales.head()`: To display the first few rows of the data
- `sales.describe()`: To show descriptive statistics for numerical data
- `sales.info()`: To display information about data types and missing values

## Data Processing

### Checking for Missing Values
Missing values in the dataset were examined using:

```python
sales.isnull().sum()
```

### Data Type Conversion
The date field was converted to the appropriate type:

```python
sales['ORDERDATE'] = pd.to_datetime(sales['ORDERDATE'])
```

## Key Analyses

### 1. Calculating Total Sales for Each Product

Total sales for each product were calculated using:

```python
product_sales = sales.groupby('PRODUCTCODE')['SALES'].sum().sort_values(ascending=False)
```

This code groups the data by product code, calculates the sum of sales for each product, and sorts them in descending order.

### 2. Identifying the Top 5 Best-Selling Products

The top 5 best-selling products were identified using:

```python
top_5_products = product_sales.head(5)
```

### 3. Analyzing Sales by Country

Sales by country were analyzed using:

```python
country_sales = sales.groupby('COUNTRY')['SALES'].sum().sort_values(ascending=False)
```

### 4. Creating Visualizations

#### Bar Chart for Sales by Country

```python
plt.figure(figsize=(12, 6))
country_sales.plot(kind='bar', color='skyblue')
plt.title('Total Sales by Country', fontsize=14)
plt.xlabel('Country', fontsize=12)
plt.ylabel('Total Sales', fontsize=12)
plt.xticks(rotation=45)
plt.grid(axis='y', linestyle='--', alpha=0.7)
plt.tight_layout()
plt.show()
```

#### Pie Chart for Sales Distribution by Product Line

```python
plt.figure(figsize=(10, 8))
sales.groupby('PRODUCTLINE')['SALES'].sum().plot(kind='pie', autopct='%1.1f%%', 
                                                shadow=True, explode=[0.05]*7)
plt.title('Sales Distribution by Product Line', fontsize=14)
plt.ylabel('')
plt.tight_layout()
plt.show()
```

### 5. Calculating Average Order Value

The average order value was calculated using:

```python
average_order_value = sales.groupby('ORDERNUMBER')['SALES'].sum().mean()
```

## Additional Analyses

### Sales Analysis by Quarter

```python
quarterly_sales = sales.groupby('QTR_ID')['SALES'].sum()
```

### Sales Analysis by Deal Size

```python
dealsize_sales = sales.groupby('DEALSIZE')['SALES'].sum()
```

### Sales Analysis by Product Line and Country

```python
product_country_sales = sales.groupby(['PRODUCTLINE', 'COUNTRY'])['SALES'].sum().unstack()
```

## Key Findings

1. **Top-Selling Products**: The top 5 products by sales volume were identified, helping to focus inventory and marketing efforts on the most profitable items.

2. **Sales Performance by Country**: Countries with the highest sales were identified, helping to guide regional marketing and sales strategies.

3. **Average Order Value**: Provides insight into customer spending patterns and helps inform pricing strategies.

4. **Sales Distribution by Product Line**: Shows which product lines contribute most to overall sales.

## How to Use This Analysis

1. Open the Jupyter Notebook `sales_data_analysis.ipynb` using Jupyter Notebook or JupyterLab.
2. Run all cells in the notebook to reproduce the analysis.
3. The code can be modified to perform additional analyses or customize visualizations.

## Key Variables Used

- `sales`: Pandas DataFrame containing the original sales data
- `product_sales`: Series containing total sales for each product
- `top_5_products`: The top 5 products by sales
- `country_sales`: Total sales by country
- `average_order_value`: The average value of orders

## Key Functions and Operations

- `groupby()`: Groups data by one or more columns
- `sum()`: Calculates the sum
- `mean()`: Calculates the average
- `sort_values()`: Sorts values
- `plot()`: Creates visualizations
- `head()`: Displays the first few rows

## Conclusion

This analysis provides valuable insights into sales performance, customer preferences, and regional trends. This information can be used to improve sales and marketing strategies, optimize inventory management, and enhance customer satisfaction.