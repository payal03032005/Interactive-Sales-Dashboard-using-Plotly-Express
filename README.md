# Interactive Sales Dashboard using Plotly

## Project Overview
This project involves developing an interactive sales dashboard using Python, Pandas, and Plotly. The dashboard visualizes key metrics of a sales dataset through interactive bar and line charts, allowing users to analyze sales performance based on region and product.

## Objectives
- Load sales data from a CSV file using Pandas.
- Clean column names and handle missing values.
- Visualize sales data using interactive bar and line charts.
- Combine visualizations into a single HTML dashboard.
- Add interactive dropdown filters for region and product.

## Technologies Used
- Python
- Pandas
- Plotly Express
- Plotly.js
- Jupyter Notebook
- HTML
- JavaScript

## Dataset
The dataset contains the following columns:

| Column | Description |
|---|---|
| Date | Date of sales transaction |
| Region | Sales region |
| Product | Product category |
| Sales | Sales amount |
| Quantity | Quantity sold |

A sample sales dataset was used for demonstration purposes.

## Project Workflow

### Step 1: Data Loading
- Load the CSV file using Pandas.
- Explore the dataset using `head()`, `shape()`, `columns`, and `info()`.

### Step 2: Data Cleaning
- Convert column names into lowercase.
- Replace spaces in column names with underscores.
- Handle missing numerical values using mean.
- Handle missing categorical values using "Unknown".
- Convert the date column into datetime format.

### Step 3: Data Visualization
Create interactive visualizations using Plotly:

- **Bar Chart:** Total sales by product.
- **Line Chart:** Sales trend over time.

### Step 4: Dashboard Creation
- Combine the bar chart and line chart into a single HTML dashboard.
- Save the dashboard as `sales_dashboard.html`.

### Step 5: Interactive Filtering
Add dropdown filters for:
- Region
- Product

The charts dynamically update according to the selected filters.

## Dashboard Features
- Interactive bar chart for product-wise sales.
- Interactive line chart for sales trends over time.
- Region dropdown filter.
- Product dropdown filter.
- Dynamic chart updates.
- Single HTML dashboard.
- Interactive chart tooltips and zoom functionality.

## How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/your-username/interactive-sales-dashboard.git
```

### 2. Navigate to the project directory

```bash
cd interactive-sales-dashboard
```

### 3. Install dependencies

```bash
pip install pandas plotly
```

### 4. Open Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the notebook
Open the notebook file and execute all cells sequentially.

### 6. View the dashboard
Open the generated `sales_dashboard.html` file in your web browser.

## Project Structure

```text
Interactive-Sales-Dashboard/
│
├── sales.csv
├── sales_dashboard.html
├── sales_dashboard.ipynb
└── README.md
```

## Output
The project generates an interactive HTML dashboard containing sales visualizations and dropdown filters for analyzing sales by region and product.

## Learning Outcomes
- Data loading and manipulation using Pandas.
- Data cleaning and preprocessing.
- Interactive data visualization using Plotly.
- HTML dashboard generation.
- Implementing dropdown filters using JavaScript.
- Integrating Python data analysis with HTML-based visualization.

## Author
Payal
