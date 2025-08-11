# Sales Data Analysis - Python Developer Internship Task 5

## Overview
This project analyzes sales data using Python and Pandas in a Jupyter Notebook to generate basic data insights and visualizations.

## Objective
- Load and analyze sales data from CSV files
- Use Pandas for data manipulation and analysis
- Create visualizations to understand sales patterns
- Apply groupby(), sum(), and plot() functions

## Files Included
- `Sales_Data_Analysis.ipynb` - **Main Jupyter Notebook** with complete analysis
- `sample_sales_data.csv` - Sample dataset for testing
- `requirements.txt` - Required Python packages
- `README.md` - Project documentation

## Key Features
- **Data Loading**: Load CSV files using Pandas
- **Data Exploration**: Basic statistics and data overview
- **Sales Analysis**: 
  - Sales by category analysis
  - Monthly sales trends
  - Top-performing products
  - Regional performance
- **Data Visualization**: Multiple charts including bar charts, histograms, and line plots

## Installation & Setup

1. **Clone the repository**
```bash
git clone <your-repo-link>
cd sales-data-analysis
```

2. **Install required packages**
```bash
pip install -r requirements.txt
```

3. **Launch Jupyter Notebook**
```bash
jupyter notebook Sales_Data_Analysis.ipynb
```

4. **Run all cells** in the notebook to execute the complete analysis

## Usage

### Using the Jupyter Notebook
1. Open `Sales_Data_Analysis.ipynb` in Jupyter Notebook or Google Colab
2. Run cells sequentially from top to bottom
3. The notebook includes:
   - Data loading and exploration
   - Statistical analysis with outputs
   - Interactive visualizations
   - Key insights and summaries

### Using with your own data
1. Replace `sample_sales_data.csv` with your own CSV file
2. Update the filename in Cell 2 if needed
3. Ensure your CSV has columns like: Date, Product, Category, Sales, Quantity, Region

### Expected CSV Format
```csv
Date,Product,Category,Sales,Quantity,Region
2023-01-15,Laptop,Electronics,1200,2,North
2023-01-16,Coffee Maker,Home & Kitchen,89,1,South
```

## Analysis Features

### 1. Data Exploration
- Display dataset shape and structure
- Show first 5 rows using `.head()`
- Check for missing values (NaN)
- Generate basic statistics

### 2. Sales Analysis
- **Category Analysis**: Group sales by product category
- **Monthly Trends**: Analyze sales performance over time
- **Top Products**: Identify best-selling items
- **Regional Performance**: Sales distribution by region

### 3. Visualizations
- Sales by Category (Bar Chart)
- Top 10 Products (Horizontal Bar Chart)
- Sales Distribution (Histogram)
- Monthly Sales Trend (Line Plot)

## Key Pandas Concepts Used

- **DataFrame**: Main data structure for storing CSV data
- **groupby()**: Group data by categories for analysis
- **sum()**: Aggregate sales data
- **head()**: Display first few rows
- **shape**: Get dimensions of the dataset
- **plot()**: Create various charts and visualizations

## Output
- **Jupyter Notebook** with executed cells showing analysis results
- Multiple charts and visualizations displayed inline
- `sales_dashboard.png` - Combined dashboard saved automatically
- Data insights and summaries throughout the notebook

## Technologies Used
- **Python 3.x**
- **Pandas** - Data manipulation and analysis
- **Matplotlib** - Data visualization
- **Seaborn** - Statistical data visualization

## Sample Analysis Results
The script provides insights such as:
- Total sales by category
- Best performing months
- Top-selling products
- Sales distribution patterns

## Learning Outcomes
- Understanding of Pandas DataFrame operations
- Data loading from CSV files
- Grouping and aggregating data
- Creating basic data visualizations
- Handling missing data (NaN values)

## Notes
- The sample dataset contains 30 rows of sales data across different categories
- All visualizations are automatically saved as PNG files
- The script handles missing columns gracefully with error messages

---