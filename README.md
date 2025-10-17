Coffee Shop Sales Analytics – PostgreSQL + Power BI
Dashboard Preview
Project Overview
This project analyzes sales data for a fictional coffee shop chain using PostgreSQL for data modeling and KPI logic, and Power BI for dynamic dashboarding. The goal was to transform raw transactional data into actionable insights for business decision-making.

Tools & Technologies
- PostgreSQL – SQL queries for time-series analysis, aggregations, and KPI logic
- Power BI – Visual storytelling with KPIs, heatmaps, bar charts, and branded layout
- DAX – Used for calculated metrics, conditional formatting, and dynamic visuals

Dashboard Features
- Total Sales, Orders, and Quantity Sold with month-on-month comparisons
- Weekday vs Weekend performance breakdown
- Store-level sales insights across Manhattan
- Product Category breakdown and Top 10 Products
- Hourly and Daily heatmap for peak sales analysis
- Espresso-themed branding with custom logo

SQL Logic Highlights
The SQL logic includes:
CREATE TABLE coffe_shop_sales
(
	transaction_id INT PRIMARY KEY,
	transaction_date DATE,
	transaction_time TIME ,
	transaction_qty INT,
	store_id INT ,
	store_location VARCHAR(50),
	product_id	INT,
	unit_price NUMERIC(2,2),
	product_category VARCHAR(20),
	product_type VARCHAR(60),
	product_detail VARCHAR(60)

)

SELECT * FROM coffe_shop_sales

ALTER TABLE coffe_shop_sales
ALTER COLUMN transaction_id TYPE INT;

ALTER TABLE coffe_shop_sales
ALTER COLUMN transaction_date TYPE DATE;

ALTER TABLE coffe_shop_sales
ALTER COLUMN transaction_time TYPE TIME;

ALTER TABLE coffe_shop_sales
ALTER COLUMN transaction_qty TYPE INT;

ALTER TABLE coffe_shop_sales
ALTER COLUMN store_id TYPE INT;

ALTER TABLE coffe_shop_sales
ALTER COLUMN store_location TYPE VARCHAR(50);

ALTER TABLE coffe_shop_sales
ALTER COLUMN product_id TYPE INT;

ALTER TABLE coffe_shop_sales
ALTER COLUMN unit_price TYPE NUMERIC(6,2);

ALTER TABLE coffe_shop_sales
ALTER COLUMN product_category TYPE VARCHAR(20);

ALTER TABLE coffe_shop_sales
ALTER COLUMN product_type TYPE VARCHAR(60);

ALTER TABLE coffe_shop_sales
ALTER COLUMN product_detail TYPE VARCHAR(60);


SELECT * FROM coffe_shop_sales

SELECT column_name, data_type, character_maximum_length
FROM information_schema.columns
WHERE table_name = 'coffe_shop_sales';


--KPI'S REQUIREMENTS--

--1.Total Sales Analysis--

SELECT 
SUM(transaction_qty * unit_price) AS total_sales
FROM coffe_shop_sales

--Calculate the total sales for each respective month --

SELECT 
    TO_CHAR(DATE_TRUNC('Month', transaction_date), 'Mon YYYY') AS month,
    SUM(transaction_qty * unit_price) AS total_sales
FROM coffe_shop_sales
GROUP BY DATE_TRUNC('Month', transaction_date)
ORDER BY DATE_TRUNC('Month', transaction_date);

--Determine the month-on-month increase or decrease in sales--

SELECT 
	TO_CHAR(DATE_TRUNC('Month',transaction_date), 'Mon YYYY') AS Month,
	SUM(transaction_qty * unit_price) AS total_sales,
	LAG(SUM(transaction_qty * unit_price)) OVER(ORDER BY DATE_TRUNC('Month',transaction_date)) AS Previous_Month_sales,
	SUM(transaction_qty * unit_price) - 
	LAG(SUM(transaction_qty * unit_price)) OVER(ORDER BY DATE_TRUNC('Month',transaction_date)) AS Diff_in_sales
FROM coffe_shop_sales 
GROUP BY DATE_TRUNC('Month', transaction_date)
ORDER BY DATE_TRUNC('Month', transaction_date)

--Calculate the difference in sales between the selected month and the previous month--

SELECT 
	TO_CHAR(DATE_TRUNC('Month',transaction_date), 'Mon YYYY') AS Month,
	SUM(transaction_qty * unit_price) AS total_sales,
	LAG(SUM(transaction_qty * unit_price)) OVER(ORDER BY DATE_TRUNC('Month',transaction_date)) AS Previous_Month_sales,
	SUM(transaction_qty * unit_price) - 
	LAG(SUM(transaction_qty * unit_price)) OVER(ORDER BY DATE_TRUNC('Month',transaction_date)) AS Diff_in_sales
FROM coffe_shop_sales 
WHERE EXTRACT(Month FROM transaction_date) IN (4,5)
GROUP BY DATE_TRUNC('Month', transaction_date)
ORDER BY DATE_TRUNC('Month', transaction_date)

--2.Total Orders Analysis--

--Calculate the total number of orders for each respective month--

SELECT 
TO_CHAR(DATE_TRUNC('Month',transaction_date), 'Mon YYYY') AS Month,
COUNT(transaction_id) 	AS Total_orders
FROM coffe_shop_sales 
GROUP BY DATE_TRUNC('Month',transaction_date)
ORDER BY DATE_TRUNC('Month',transaction_date)

--Determine the month-on-month increase or decrease in the number of orders.--

SELECT 
TO_CHAR(DATE_TRUNC('Month',transaction_date), 'Mon YYYY') AS Month,
COUNT(transaction_id) 	AS Total_orders,
LAG(COUNT(transaction_id)) OVER(ORDER BY DATE_TRUNC('Month',transaction_date)) AS Previous_orders,
COUNT(transaction_id) - LAG(COUNT(transaction_id)) OVER(ORDER BY DATE_TRUNC('Month',transaction_date)) AS Diff_in_orders
FROM coffe_shop_sales 
WHERE EXTRACT(MONTH FROM transaction_date) IN (4,5)
GROUP BY DATE_TRUNC('Month',transaction_date)
ORDER BY DATE_TRUNC('Month',transaction_date)

--Calculate the difference in the number of orders between the selected month and the previous month.--

SELECT 
TO_CHAR(DATE_TRUNC('Month',transaction_date), 'Mon YYYY') AS Month,
COUNT(transaction_id) 	AS Total_orders,
LAG(COUNT(transaction_id)) OVER(ORDER BY DATE_TRUNC('Month',transaction_date)) AS Previous_orders,
COUNT(transaction_id) - LAG(COUNT(transaction_id)) OVER(ORDER BY DATE_TRUNC('Month',transaction_date)) AS Diff_in_orders
FROM coffe_shop_sales 
GROUP BY DATE_TRUNC('Month',transaction_date)
ORDER BY DATE_TRUNC('Month',transaction_date)

--3.Total Quantity Sold Analysis:--

--Calculate the total quantity sold for each respective month.--

SELECT 
TO_CHAR(DATE_TRUNC('Month',transaction_date),'Mon YYYY') AS Month,
SUM(transaction_qty) AS total_quantity
FROM coffe_shop_sales 
GROUP BY DATE_TRUNC('Month',transaction_date)
ORDER BY DATE_TRUNC('Month',transaction_date)

--Determine the month-on-month increase or decrease in the total quantity sold--

SELECT 
TO_CHAR(DATE_TRUNC('Month',transaction_date),'Mon YYYY') AS Month,
SUM(transaction_qty) AS total_quantity,
LAG(SUM(transaction_qty)) OVER(ORDER BY DATE_TRUNC('Month',transaction_date)) AS Previous_month_total_qty,
SUM(transaction_qty) - LAG(SUM(transaction_qty)) OVER(ORDER BY DATE_TRUNC('Month',transaction_date))
FROM coffe_shop_sales 
WHERE EXTRACT(MONTH FROM transaction_date) IN (4,5)
GROUP BY DATE_TRUNC('Month',transaction_date)
ORDER BY DATE_TRUNC('Month',transaction_date)

--Calculate the difference in the total quantity sold between the selected month and the previous month.--

SELECT 
TO_CHAR(DATE_TRUNC('Month',transaction_date),'Mon YYYY') AS Month,
SUM(transaction_qty) AS total_quantity,
LAG(SUM(transaction_qty)) OVER(ORDER BY DATE_TRUNC('Month',transaction_date)) AS Previous_month_total_qty,
SUM(transaction_qty) - LAG(SUM(transaction_qty)) OVER(ORDER BY DATE_TRUNC('Month',transaction_date))
FROM coffe_shop_sales 
GROUP BY DATE_TRUNC('Month',transaction_date)
ORDER BY DATE_TRUNC('Month',transaction_date)

--TOTAL(Sales, Orders, Quantity) on each day .--

SELECT 
transaction_date,
ROUND(SUM(transaction_qty * unit_price) /1000.0,1) || 'K' AS Total_sales,
ROUND(COUNT(transaction_id) /1000.0,1) || 'K' AS Total_orders,
ROUND(SUM(transaction_qty)/1000.0,1) || 'K' AS total_quantity
FROM coffe_shop_sales 
GROUP BY transaction_date

--Sales Analysis by Weekdays and Weekends--

SELECT 
ROUND(SUM(transaction_qty * unit_price) / 1000 ,1) || 'K' AS Total_sales,
CASE
WHEN EXTRACT(DOW FROM transaction_date) IN (1,7) THEN  'Weekend'
ELSE 'Weekdays'
END AS Day_type
FROM coffe_shop_sales
GROUP BY Day_type
ORDER BY Total_sales DESC

--Sales Analysis by Store Location--

SELECT 
store_location,
ROUND(SUM(transaction_qty * unit_price) / 1000 ,1) || 'K' AS Total_sales
FROM coffe_shop_sales
GROUP BY store_location
ORDER BY Total_sales DESC

-- Daily Sales Analysis with Average Line:--

SELECT 
AVG(total_sales) AS average_sales
FROM (
    SELECT 
        SUM(unit_price * transaction_qty) AS total_sales
    FROM coffe_shop_sales
    GROUP BY transaction_date
) AS internal_query

SELECT
  transaction_date AS Daily,
  SUM(unit_price * transaction_qty) AS total_sales,
  AVG(SUM(unit_price * transaction_qty)) OVER () AS avg_daily_sales
FROM coffe_shop_sales
GROUP BY transaction_date

--COMPARING DAILY SALES WITH AVERAGE SALES – IF GREATER THAN “ABOVE AVERAGE” and LESSER THAN “BELOW AVERAGE--

SELECT 
day_of_month,
CASE 
    WHEN total_sales > avg_sales THEN 'Above Average'
    WHEN total_sales < avg_sales THEN 'Below Average'
    ELSE 'Average'
    END AS sales_status,
    total_sales
FROM (
SELECT 
     EXTRACT(Day FROM transaction_date) AS day_of_month,
     SUM(unit_price * transaction_qty) AS total_sales,
     AVG(SUM(unit_price * transaction_qty)) OVER () AS avg_sales
FROM  coffe_shop_sales
GROUP BY  EXTRACT(Day FROM transaction_date)
) AS sales_data
ORDER BY 
    day_of_month

-- Sales Analysis by Product Category:--

SELECT 
product_category,
SUM(unit_price * transaction_qty) as Total_Sales
FROM coffe_shop_sales
GROUP BY product_category
ORDER BY Total_Sales

--Top 10 Products by Sales: Identify and display the top 10 products based on sales volume.--

SELECT 
product_type,
ROUND(SUM(unit_price * transaction_qty),1) as Total_Sales
FROM coffe_shop_sales
GROUP BY product_type
ORDER BY Total_Sales DESC
LIMIT 10

--Sales Analysis by Days and Hours:--

SELECT 
EXTRACT(Day FROM transaction_date) AS Day,
EXTRACT(HOUR FROM transaction_time) AS Hour,
ROUND(SUM(unit_price * transaction_qty)) AS Total_Sales,
SUM(transaction_qty) AS Total_Quantity,
COUNT(*) AS Total_Orders
FROM coffe_shop_sales
GROUP BY Day,Hour
ORDER BY Day ASC,Hour Asc

--GET SALES FROM MONDAY TO SUNDAY FOR MONTH OF MAY--

SELECT 
ROUND(SUM(unit_price * transaction_qty)) AS Total_Sales,
CASE 
    WHEN EXTRACT(DOW FROM transaction_date) = 2 THEN 'Monday'
    WHEN EXTRACT(DOW FROM transaction_date) = 3 THEN 'Tuesday'
    WHEN EXTRACT(DOW FROM transaction_date) = 4 THEN 'Wednesday'
    WHEN EXTRACT(DOW FROM transaction_date) = 5 THEN 'Thursday'
    WHEN EXTRACT(DOW FROM transaction_date) = 6 THEN 'Friday'
    WHEN EXTRACT(DOW FROM transaction_date) = 7 THEN 'Saturday'
ELSE 'Sunday'
END AS Day_of_Week   
FROM  coffe_shop_sales
GROUP BY Day_of_Week
ORDER BY Total_Sales DESC

--TO GET SALES FOR ALL HOURS FOR MONTH OF MAY--

SELECT 
EXTRACT(Hour FROM transaction_time) AS Hour_of_Day,
ROUND(SUM(unit_price * transaction_qty)) AS Total_Sales
FROM coffe_shop_sales
WHERE EXTRACT(MONTH FROM transaction_date) = 5 
GROUP BY  Hour_of_Day
ORDER BY Hour_of_Day




