# E-Commerce Sales Analysis (Power BI)

A Power BI project focused on data transformation, cleaning, grouping, and data modeling using e-commerce sales data.

## Datasets Used
- **List of Orders.csv** – Order ID, Order Date, Customer Name, State, and City
- **Order Details.csv** – Order ID, Amount, Profit, Quantity, Category, and Sub-Category
- **Sales target.csv** – Monthly sales targets by Category

## What Was Done

### 1. Data Cleaning & Transformation (Power Query)
- Imported all three CSV files into Power Query Editor.
- Limited `List of Orders` to the first 500 rows.
- Updated data types (`Order Date` as Date; `Amount` and `Target` as Fixed Decimal Number).
- Formatted `CustomerName` to proper case.
- Merged `State` and `City` into a single `Location` column.
- Created a **Profit Margin** custom column (`Profit / Amount` as a percentage).
- Added a **Profit Status** conditional column (`Loss`, `Break-Even`, or `Profit`).

### 2. Merging, Sorting & Filtering
- Merged `Order Details` and `List of Orders` on `Order ID` (Left Outer Join) into a new table called **Orders Data**.
- Handled missing values and checked for duplicates without deleting valid multi-item order lines.
- Sorted orders by `Order Date` (descending) and practiced filtering by `State` (e.g., Tamil Nadu).

### 3. Grouping & Aggregation
- Duplicated `Order Details` to create summary tables:
  - **Order Details Count** – count of rows per `Order ID`
  - **Average Profit by Category** – average `Profit` grouped by `Category`
- Duplicated `Sales target` to create **Sales Target by Month** – total `Target` summed by `Month of Order Date`.

### 4. Data Modeling
- Built an active **One-to-Many (`1:*`)** relationship between `List of Orders` and `Order Details` on `Order ID`.
- Built an active **Many-to-Many (`*:*`)** relationship between `Order Details` and `Sales target` on `Category`.

## Tools Used
- Microsoft Power BI Desktop
- Power Query Editor
