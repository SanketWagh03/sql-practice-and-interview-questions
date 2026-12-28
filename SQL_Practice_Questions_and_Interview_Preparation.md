# SQL Practice & Interview Preparation 🚀

### MySQL | SQL Queries | Data Analytics | Business Intelligence | Interview Preparation

Welcome to my SQL Practice & Interview Preparation repository!

This repository contains practical SQL questions, solutions, database exercises, business scenarios, and interview challenges designed to strengthen SQL skills from beginner to advanced levels.

As a Data Analyst with **3+ years of experience**, I use SQL for data extraction, data transformation, data analysis, reporting, and generating meaningful business insights.

The objective of this repository is to practise SQL using a real-world relational database and prepare for Data Analyst, Senior Data Analyst, SQL Developer, Power BI Developer, and Business Intelligence interviews.

---

## 📥 1. Download Dataset

For practical SQL exercises, I am using the **Northwind Database**, which contains multiple interconnected tables representing a business sales and order management system.

### Dataset Download Links

- **Primary Dataset:** [Download Northwind CSV Dataset – Kaggle](https://www.kaggle.com/datasets/cleveranjosqlik/csv-northwind-database)
- **Alternative Dataset:** [Northwind Traders – Maven Analytics](https://mavenanalytics.io/data-playground/northwind-traders)

**Database:** MySQL 8.0+

### Tables Included

| Table Name | Description |
|---|---|
| customers | Customer information |
| orders | Customer order details |
| order_details | Products and quantities in orders |
| products | Product information and pricing |
| categories | Product categories |
| suppliers | Supplier information |
| employees | Employee information |
| shippers | Shipping company details |

### Database Relationships

- Customers → Orders
- Orders → Order Details
- Products → Order Details
- Categories → Products
- Suppliers → Products
- Employees → Orders
- Shippers → Orders
- Employees → Employees (Self Join)

### Import Dataset into MySQL Workbench

**Step 1:** Download the dataset from Kaggle.

**Step 2:** Extract the CSV files.

**Step 3:** Create a database.

```sql
CREATE DATABASE northwind_practice;

USE northwind_practice;
```

**Step 4:** Import all CSV files into MySQL Workbench using Table Data Import Wizard.

**Step 5:** Use the following query to verify the imported tables.

```sql
SHOW TABLES;

SELECT * FROM customers LIMIT 5;
SELECT * FROM orders LIMIT 5;
SELECT * FROM order_details LIMIT 5;
SELECT * FROM products LIMIT 5;
SELECT * FROM categories LIMIT 5;
SELECT * FROM suppliers LIMIT 5;
SELECT * FROM employees LIMIT 5;
SELECT * FROM shippers LIMIT 5;
```

**Note:** The queries below assume standard Northwind column names. Check the imported CSV column names and data types because different dataset versions may use slightly different names.

---

# 📚 2. Basic SQL Queries

### Q1. Display all records from the customers table.

```sql
SELECT *
FROM customers;
```

### Q2. Display customer name, city, and country.

```sql
SELECT CompanyName, City, Country
FROM customers;
```

### Q3. Find customers located in Germany.

```sql
SELECT *
FROM customers
WHERE Country = 'Germany';
```

### Q4. Find products with a price greater than 50.

```sql
SELECT ProductName, UnitPrice
FROM products
WHERE UnitPrice > 50;
```

### Q5. Find unique countries from the customers table.

```sql
SELECT DISTINCT Country
FROM customers;
```

### Q6. Find products priced between 20 and 50.

```sql
SELECT ProductName, UnitPrice
FROM products
WHERE UnitPrice BETWEEN 20 AND 50;
```

### Q7. Find customers from Germany, France, and the UK.

```sql
SELECT *
FROM customers
WHERE Country IN ('Germany', 'France', 'UK');
```

### Q8. Find products whose names contain 'choc'.

```sql
SELECT *
FROM products
WHERE ProductName LIKE '%choc%';
```

### Q9. Find orders that have not been shipped.

```sql
SELECT *
FROM orders
WHERE ShippedDate IS NULL;
```

### Q10. Find the 10 most expensive products.

```sql
SELECT ProductName, UnitPrice
FROM products
ORDER BY UnitPrice DESC
LIMIT 10;
```

---

# 📊 3. SQL Aggregate Functions

### Q11. Count the total number of customers.

```sql
SELECT COUNT(*) AS total_customers
FROM customers;
```

### Q12. Find the average, maximum, and minimum product price.

```sql
SELECT
    AVG(UnitPrice) AS average_price,
    MAX(UnitPrice) AS maximum_price,
    MIN(UnitPrice) AS minimum_price
FROM products;
```

### Q13. Count customers country-wise.

```sql
SELECT
    Country,
    COUNT(*) AS total_customers
FROM customers
GROUP BY Country
ORDER BY total_customers DESC;
```

### Q14. Find total orders placed by each customer.

```sql
SELECT
    CustomerID,
    COUNT(OrderID) AS total_orders
FROM orders
GROUP BY CustomerID
ORDER BY total_orders DESC;
```

### Q15. Find categories having more than five products.

```sql
SELECT
    c.CategoryName,
    COUNT(p.ProductID) AS total_products
FROM categories c
JOIN products p
    ON c.CategoryID = p.CategoryID
GROUP BY c.CategoryName
HAVING COUNT(p.ProductID) > 5;
```

### Q16. Calculate total quantity sold for each product.

```sql
SELECT
    p.ProductName,
    SUM(od.Quantity) AS total_quantity
FROM products p
JOIN order_details od
    ON p.ProductID = od.ProductID
GROUP BY p.ProductID, p.ProductName
ORDER BY total_quantity DESC;
```

---

# 🔗 4. SQL Joins

### Q17. Display orders with customer names.

```sql
SELECT
    o.OrderID,
    o.OrderDate,
    c.CompanyName
FROM orders o
INNER JOIN customers c
    ON o.CustomerID = c.CustomerID;
```

### Q18. Display all customers, including customers who have not placed orders.

```sql
SELECT
    c.CustomerID,
    c.CompanyName,
    o.OrderID
FROM customers c
LEFT JOIN orders o
    ON c.CustomerID = o.CustomerID;
```

### Q19. Display product names with their category names.

```sql
SELECT
    p.ProductName,
    c.CategoryName
FROM products p
INNER JOIN categories c
    ON p.CategoryID = c.CategoryID;
```

### Q20. Display order details with customer and product names.

```sql
SELECT
    o.OrderID,
    c.CompanyName,
    p.ProductName,
    od.Quantity,
    od.UnitPrice
FROM orders o
JOIN customers c
    ON o.CustomerID = c.CustomerID
JOIN order_details od
    ON o.OrderID = od.OrderID
JOIN products p
    ON od.ProductID = p.ProductID;
```

### Q21. Find employees and their respective managers using SELF JOIN.

```sql
SELECT
    e.FirstName AS employee_name,
    m.FirstName AS manager_name
FROM employees e
LEFT JOIN employees m
    ON e.ReportsTo = m.EmployeeID;
```

### Q22. Display orders with shipping company names.

```sql
SELECT
    o.OrderID,
    s.CompanyName AS shipper_name
FROM orders o
LEFT JOIN shippers s
    ON o.ShipVia = s.ShipperID;
```

### Q23. Perform a CROSS JOIN between categories and shippers.

```sql
SELECT
    c.CategoryName,
    s.CompanyName
FROM categories c
CROSS JOIN shippers s;
```

---

# ⚙️ 5. SQL Functions

## String Functions

### Q24. Convert customer names into uppercase.

```sql
SELECT UPPER(CompanyName)
FROM customers;
```

### Q25. Find the length of product names.

```sql
SELECT
    ProductName,
    LENGTH(ProductName) AS name_length
FROM products;
```

### Q26. Extract the first three characters of customer IDs.

```sql
SELECT
    CustomerID,
    LEFT(CustomerID, 3) AS customer_prefix
FROM customers;
```

### Q27. Remove extra spaces from a string.

```sql
SELECT TRIM('   SQL Practice   ') AS clean_text;
```

## Date Functions

### Q28. Extract the year and month from order dates.

```sql
SELECT
    OrderID,
    YEAR(OrderDate) AS order_year,
    MONTH(OrderDate) AS order_month
FROM orders;
```

### Q29. Count orders placed in each year.

```sql
SELECT
    YEAR(OrderDate) AS order_year,
    COUNT(*) AS total_orders
FROM orders
GROUP BY YEAR(OrderDate)
ORDER BY order_year;
```

### Q30. Calculate shipping duration in days.

```sql
SELECT
    OrderID,
    DATEDIFF(ShippedDate, OrderDate) AS shipping_days
FROM orders
WHERE ShippedDate IS NOT NULL;
```

## Conditional Functions

### Q31. Categorize products based on their price.

```sql
SELECT
    ProductName,
    UnitPrice,
    CASE
        WHEN UnitPrice >= 50 THEN 'High'
        WHEN UnitPrice >= 20 THEN 'Medium'
        ELSE 'Low'
    END AS price_category
FROM products;
```

### Q32. Replace NULL regions with 'Not Provided'.

```sql
SELECT
    CompanyName,
    COALESCE(Region, 'Not Provided') AS region
FROM customers;
```

---

# 🔍 6. SQL Subqueries

### Q33. Find products priced above the average product price.

```sql
SELECT ProductName, UnitPrice
FROM products
WHERE UnitPrice > (
    SELECT AVG(UnitPrice)
    FROM products
);
```

### Q34. Find the second-highest distinct product price.

```sql
SELECT MAX(UnitPrice) AS second_highest_price
FROM products
WHERE UnitPrice < (
    SELECT MAX(UnitPrice)
    FROM products
);
```

### Q35. Find customers who have never placed an order.

```sql
SELECT *
FROM customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.CustomerID = c.CustomerID
);
```

### Q36. Find products that have been ordered at least once.

```sql
SELECT *
FROM products p
WHERE EXISTS (
    SELECT 1
    FROM order_details od
    WHERE od.ProductID = p.ProductID
);
```

### Q37. Find products priced above their category average.

```sql
SELECT
    p.ProductName,
    p.UnitPrice,
    p.CategoryID
FROM products p
WHERE p.UnitPrice > (
    SELECT AVG(p2.UnitPrice)
    FROM products p2
    WHERE p2.CategoryID = p.CategoryID
);
```

---

# 🧠 7. Common Table Expressions (CTEs)

### Q38. Calculate total sales for each order using a CTE.

```sql
WITH order_sales AS (
    SELECT
        OrderID,
        SUM(UnitPrice * Quantity * (1 - Discount)) AS total_sales
    FROM order_details
    GROUP BY OrderID
)
SELECT *
FROM order_sales
ORDER BY total_sales DESC;
```

### Q39. Find customers who placed more than five orders.

```sql
WITH customer_orders AS (
    SELECT
        CustomerID,
        COUNT(*) AS total_orders
    FROM orders
    GROUP BY CustomerID
)
SELECT *
FROM customer_orders
WHERE total_orders > 5;
```

### Q40. Calculate category-wise sales using multiple CTEs.

```sql
WITH product_sales AS (
    SELECT
        ProductID,
        SUM(UnitPrice * Quantity * (1 - Discount)) AS sales
    FROM order_details
    GROUP BY ProductID
),
category_sales AS (
    SELECT
        p.CategoryID,
        SUM(ps.sales) AS total_sales
    FROM products p
    JOIN product_sales ps
        ON p.ProductID = ps.ProductID
    GROUP BY p.CategoryID
)
SELECT
    c.CategoryName,
    cs.total_sales
FROM category_sales cs
JOIN categories c
    ON cs.CategoryID = c.CategoryID
ORDER BY total_sales DESC;
```

### Q41. Display the employee reporting hierarchy using a recursive CTE.

```sql
WITH RECURSIVE employee_hierarchy AS (
    SELECT
        EmployeeID,
        FirstName,
        ReportsTo,
        1 AS hierarchy_level
    FROM employees
    WHERE ReportsTo IS NULL

    UNION ALL

    SELECT
        e.EmployeeID,
        e.FirstName,
        e.ReportsTo,
        eh.hierarchy_level + 1
    FROM employees e
    JOIN employee_hierarchy eh
        ON e.ReportsTo = eh.EmployeeID
)
SELECT *
FROM employee_hierarchy;
```

---

# 📈 8. SQL Window Functions

### Q42. Assign row numbers to products based on price.

```sql
SELECT
    ProductName,
    UnitPrice,
    ROW_NUMBER() OVER (
        ORDER BY UnitPrice DESC
    ) AS row_num
FROM products;
```

### Q43. Demonstrate RANK and DENSE_RANK.

```sql
SELECT
    ProductName,
    UnitPrice,
    RANK() OVER (ORDER BY UnitPrice DESC) AS product_rank,
    DENSE_RANK() OVER (ORDER BY UnitPrice DESC) AS dense_rank
FROM products;
```

### Q44. Find the top three products in each category.

```sql
WITH ranked_products AS (
    SELECT
        ProductName,
        CategoryID,
        UnitPrice,
        DENSE_RANK() OVER (
            PARTITION BY CategoryID
            ORDER BY UnitPrice DESC
        ) AS product_rank
    FROM products
)
SELECT *
FROM ranked_products
WHERE product_rank <= 3;
```

### Q45. Compare the current order date with the previous order date for each customer.

```sql
SELECT
    CustomerID,
    OrderID,
    OrderDate,
    LAG(OrderDate) OVER (
        PARTITION BY CustomerID
        ORDER BY OrderDate
    ) AS previous_order_date
FROM orders;
```

### Q46. Find the next order date for each customer.

```sql
SELECT
    CustomerID,
    OrderID,
    OrderDate,
    LEAD(OrderDate) OVER (
        PARTITION BY CustomerID
        ORDER BY OrderDate
    ) AS next_order_date
FROM orders;
```

### Q47. Calculate running total of daily sales.

```sql
WITH daily_sales AS (
    SELECT
        o.OrderDate,
        SUM(od.UnitPrice * od.Quantity * (1 - od.Discount)) AS sales
    FROM orders o
    JOIN order_details od
        ON o.OrderID = od.OrderID
    GROUP BY o.OrderDate
)
SELECT
    OrderDate,
    sales,
    SUM(sales) OVER (
        ORDER BY OrderDate
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_sales
FROM daily_sales;
```

### Q48. Calculate the percentage contribution of each product to total sales.

```sql
WITH product_sales AS (
    SELECT
        p.ProductName,
        SUM(od.UnitPrice * od.Quantity * (1 - od.Discount)) AS sales
    FROM products p
    JOIN order_details od
        ON p.ProductID = od.ProductID
    GROUP BY p.ProductID, p.ProductName
)
SELECT
    ProductName,
    sales,
    ROUND(
        100 * sales / SUM(sales) OVER (),
        2
    ) AS sales_percentage
FROM product_sales;
```

### Q49. Calculate a three-month moving average of sales.

```sql
WITH monthly_sales AS (
    SELECT
        YEAR(o.OrderDate) AS sales_year,
        MONTH(o.OrderDate) AS sales_month,
        SUM(od.UnitPrice * od.Quantity * (1 - od.Discount)) AS sales
    FROM orders o
    JOIN order_details od
        ON o.OrderID = od.OrderID
    GROUP BY YEAR(o.OrderDate), MONTH(o.OrderDate)
)
SELECT
    sales_year,
    sales_month,
    sales,
    AVG(sales) OVER (
        ORDER BY sales_year, sales_month
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
    ) AS moving_average
FROM monthly_sales;
```

---

# 💼 9. Real-World SQL Business Analysis

### Q50. Calculate monthly revenue.

```sql
SELECT
    DATE_FORMAT(o.OrderDate, '%Y-%m') AS sales_month,
    ROUND(
        SUM(od.UnitPrice * od.Quantity * (1 - od.Discount)), 2
    ) AS monthly_revenue
FROM orders o
JOIN order_details od
    ON o.OrderID = od.OrderID
GROUP BY DATE_FORMAT(o.OrderDate, '%Y-%m')
ORDER BY sales_month;
```

### Q51. Find the top five customers by revenue.

```sql
SELECT
    c.CompanyName,
    ROUND(
        SUM(od.UnitPrice * od.Quantity * (1 - od.Discount)), 2
    ) AS total_revenue
FROM customers c
JOIN orders o
    ON c.CustomerID = o.CustomerID
JOIN order_details od
    ON o.OrderID = od.OrderID
GROUP BY c.CustomerID, c.CompanyName
ORDER BY total_revenue DESC
LIMIT 5;
```

### Q52. Find the best-selling products by quantity.

```sql
SELECT
    p.ProductName,
    SUM(od.Quantity) AS total_quantity
FROM products p
JOIN order_details od
    ON p.ProductID = od.ProductID
GROUP BY p.ProductID, p.ProductName
ORDER BY total_quantity DESC
LIMIT 10;
```

### Q53. Compare month-over-month sales growth.

```sql
WITH monthly_sales AS (
    SELECT
        DATE_FORMAT(o.OrderDate, '%Y-%m-01') AS sales_month,
        SUM(od.UnitPrice * od.Quantity * (1 - od.Discount)) AS revenue
    FROM orders o
    JOIN order_details od
        ON o.OrderID = od.OrderID
    GROUP BY DATE_FORMAT(o.OrderDate, '%Y-%m-01')
),
comparison AS (
    SELECT
        sales_month,
        revenue,
        LAG(revenue) OVER (ORDER BY sales_month) AS previous_revenue
    FROM monthly_sales
)
SELECT
    sales_month,
    revenue,
    previous_revenue,
    ROUND(
        100 * (revenue - previous_revenue) /
        NULLIF(previous_revenue, 0), 2
    ) AS growth_percentage
FROM comparison;
```

### Q54. Calculate year-over-year sales.

```sql
WITH yearly_sales AS (
    SELECT
        YEAR(o.OrderDate) AS sales_year,
        SUM(od.UnitPrice * od.Quantity * (1 - od.Discount)) AS revenue
    FROM orders o
    JOIN order_details od
        ON o.OrderID = od.OrderID
    GROUP BY YEAR(o.OrderDate)
)
SELECT
    sales_year,
    revenue,
    LAG(revenue) OVER (ORDER BY sales_year) AS previous_year_revenue
FROM yearly_sales;
```

### Q55. Calculate the late shipment percentage.

```sql
SELECT
    COUNT(*) AS shipped_orders,
    SUM(
        CASE
            WHEN ShippedDate > RequiredDate THEN 1
            ELSE 0
        END
    ) AS late_orders,
    ROUND(
        100.0 * SUM(
            CASE WHEN ShippedDate > RequiredDate THEN 1 ELSE 0 END
        ) / COUNT(*), 2
    ) AS late_shipment_percentage
FROM orders
WHERE ShippedDate IS NOT NULL
  AND RequiredDate IS NOT NULL;
```

### Q56. Find sales performance by shipping company.

```sql
SELECT
    s.CompanyName,
    COUNT(DISTINCT o.OrderID) AS total_orders,
    SUM(od.UnitPrice * od.Quantity * (1 - od.Discount)) AS total_sales
FROM shippers s
JOIN orders o
    ON s.ShipperID = o.ShipVia
JOIN order_details od
    ON o.OrderID = od.OrderID
GROUP BY s.ShipperID, s.CompanyName;
```

### Q57. Find products below their reorder level.

```sql
SELECT
    ProductName,
    UnitsInStock,
    ReorderLevel
FROM products
WHERE UnitsInStock <= ReorderLevel;
```

### Q58. Calculate category-wise percentage contribution to total sales.

```sql
WITH category_sales AS (
    SELECT
        c.CategoryName,
        SUM(od.UnitPrice * od.Quantity * (1 - od.Discount)) AS sales
    FROM categories c
    JOIN products p
        ON c.CategoryID = p.CategoryID
    JOIN order_details od
        ON p.ProductID = od.ProductID
    GROUP BY c.CategoryName
)
SELECT
    CategoryName,
    sales,
    ROUND(
        100 * sales / SUM(sales) OVER (), 2
    ) AS contribution_percentage
FROM category_sales;
```

---

# 🛠️ 10. Data Quality & SQL Optimization

### Q59. Identify duplicate customer IDs.

```sql
SELECT
    CustomerID,
    COUNT(*) AS duplicate_count
FROM customers
GROUP BY CustomerID
HAVING COUNT(*) > 1;
```

### Q60. Find NULL values in important order columns.

```sql
SELECT
    SUM(CustomerID IS NULL) AS missing_customer_id,
    SUM(OrderDate IS NULL) AS missing_order_date,
    SUM(EmployeeID IS NULL) AS missing_employee_id
FROM orders;
```

### Q61. Find invalid order detail records.

```sql
SELECT *
FROM order_details
WHERE Quantity <= 0
   OR UnitPrice < 0
   OR Discount < 0
   OR Discount > 1;
```

### Q62. Analyse query execution using EXPLAIN.

```sql
EXPLAIN
SELECT *
FROM orders
WHERE CustomerID = 'ALFKI';
```

### Q63. Create indexes on commonly used columns.

```sql
CREATE INDEX idx_orders_customer
ON orders(CustomerID);

CREATE INDEX idx_orders_date
ON orders(OrderDate);

CREATE INDEX idx_details_product
ON order_details(ProductID);
```

Check existing indexes before creating new ones. Indexes can improve SELECT queries but add storage and write overhead.

---

# 🎯 11. SQL Interview Questions – Most Asked

These are important interview patterns for Data Analyst, SQL Developer, and BI roles.

### Q64. Find the second-highest salary from an employee table.

```sql
SELECT MAX(salary) AS second_highest_salary
FROM employees
WHERE salary < (
    SELECT MAX(salary)
    FROM employees
);
```

### Q65. Find the third-highest distinct salary.

```sql
SELECT DISTINCT salary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 2;
```

### Q66. Find the highest salary in each department.

```sql
SELECT
    department_id,
    MAX(salary) AS highest_salary
FROM employees
GROUP BY department_id;
```

### Q67. Find employees earning above their department average.

```sql
SELECT *
FROM employees e
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
    WHERE department_id = e.department_id
);
```

### Q68. Find duplicate records based on employee name.

```sql
SELECT
    first_name,
    last_name,
    COUNT(*) AS duplicate_count
FROM employees
GROUP BY first_name, last_name
HAVING COUNT(*) > 1;
```

### Q69. Find the top three salaries in each department.

```sql
WITH ranked_employees AS (
    SELECT
        employee_id,
        first_name,
        department_id,
        salary,
        DENSE_RANK() OVER (
            PARTITION BY department_id
            ORDER BY salary DESC
        ) AS salary_rank
    FROM employees
)
SELECT *
FROM ranked_employees
WHERE salary_rank <= 3;
```

### Q70. Find employees who joined in the last 30 days.

```sql
SELECT *
FROM employees
WHERE hire_date >= CURDATE() - INTERVAL 30 DAY;
```

**Interview preparation note:** Q64–Q70 use a generic employee table with columns such as `salary`, `department_id`, and `hire_date`. They are separate interview examples, not queries for the Northwind employee table.

---

# 🏆 12. Practice Challenges – Solve Yourself

**Important:** These challenges intentionally do not contain answers. Solve them independently using the Northwind dataset.

## Beginner Challenges

- [ ] 1. Find all customers from the USA.
- [ ] 2. Find products with prices greater than 30.
- [ ] 3. Display the five cheapest products.
- [ ] 4. Count the total number of orders.
- [ ] 5. Find unique product categories.
- [ ] 6. Find customers whose city starts with 'L'.
- [ ] 7. Find orders placed in a particular year.
- [ ] 8. Find products that are discontinued.

## Intermediate Challenges

- [ ] 9. Find customers who have placed more than five orders.
- [ ] 10. Find the top five products by total revenue.
- [ ] 11. Find customers who have never placed an order.
- [ ] 12. Find the highest-selling product in each category.
- [ ] 13. Calculate total revenue by country.
- [ ] 14. Find employees who processed more than 20 orders.
- [ ] 15. Find orders containing more than three distinct products.
- [ ] 16. Calculate the average order value.
- [ ] 17. Find suppliers whose products have never been ordered.
- [ ] 18. Find the customer with the highest total sales.

## Advanced Challenges

- [ ] 19. Find the top two products by revenue in each category.
- [ ] 20. Calculate month-over-month revenue growth.
- [ ] 21. Calculate year-over-year revenue growth.
- [ ] 22. Find customers who placed two orders within 30 days.
- [ ] 23. Calculate running revenue by order date.
- [ ] 24. Find the three-month moving average of sales.
- [ ] 25. Find the percentage contribution of each country to total revenue.
- [ ] 26. Rank employees based on total sales.
- [ ] 27. Find each customer's first and most recent order.
- [ ] 28. Identify products with high sales but low stock.
- [ ] 29. Find the month with the highest revenue.
- [ ] 30. Calculate the percentage of orders shipped late.

---

# 🔥 13. Frequently Asked SQL Interview Topics

Prepare these concepts for technical interviews.

| Topic | Important Questions |
|---|---|
| SELECT | SELECT vs SELECT DISTINCT |
| WHERE | WHERE vs HAVING |
| Aggregation | COUNT, SUM, AVG, MIN, MAX |
| Joins | INNER, LEFT, RIGHT, CROSS, SELF |
| Subqueries | Correlated vs non-correlated |
| CTE | CTE vs Subquery |
| Window Functions | ROW_NUMBER vs RANK vs DENSE_RANK |
| Ranking | Second-highest and Nth-highest salary |
| NULL | IS NULL vs COALESCE |
| Functions | CASE WHEN, IF, IFNULL |
| Performance | Indexes and EXPLAIN |
| Optimization | Query performance improvement |
| Data Analysis | Revenue, running totals, and growth |
| Duplicates | Identify and remove duplicate records |
| Date Analysis | Monthly and yearly comparisons |

## Additional Conceptual Interview Questions

1. What is the difference between DELETE, TRUNCATE, and DROP?
2. What is a Primary Key?
3. What is a Foreign Key?
4. What is the difference between Primary Key and Unique Key?
5. What is Database Normalization?
6. What are the different types of joins?
7. What is the difference between UNION and UNION ALL?
8. What is the difference between CHAR and VARCHAR?
9. What is an Index and how does it improve performance?
10. What is a View?
11. What is a Stored Procedure?
12. What is a Trigger?
13. What is a Transaction?
14. What are ACID properties?
15. What is the difference between clustered and non-clustered indexes?
16. What is the difference between a CTE and a temporary table?
17. What is the difference between EXISTS and IN?
18. What is the difference between ROW_NUMBER and RANK?
19. How do you optimize a slow SQL query?
20. How do you identify duplicate records in a database?

---

# 📌 14. Skills Covered

- MySQL and SQL
- Database Management
- Data Extraction and Transformation
- Data Filtering and Aggregation
- SQL Joins
- Subqueries and CTEs
- Window Functions
- Advanced SQL Queries
- Business Data Analysis
- Sales and Revenue Analysis
- Customer and Product Analysis
- Data Quality Validation
- Query Optimization
- SQL Interview Preparation

---

# 📅 15. My SQL Learning & Practice Roadmap

| Level | Practice |
|---|---|
| Beginner | Questions 1–16 |
| Intermediate | Questions 17–37 |
| Advanced | Questions 38–49 |
| Business Analysis | Questions 50–58 |
| Optimization | Questions 59–63 |
| Interview Preparation | Questions 64–70 |
| Independent Practice | Challenges 1–30 |

### My Practice Goals

- [ ] Complete all 70 solved SQL examples.
- [ ] Solve all 30 independent challenges.
- [ ] Practise SQL joins and subqueries.
- [ ] Master CTEs and window functions.
- [ ] Practise business-oriented SQL problems.
- [ ] Prepare frequently asked SQL interview questions.
- [ ] Improve query writing and optimization skills.

---

## 👨‍💻 About Me

**Sanket Wagh**

Data Analyst | Business Intelligence | Power BI | SQL | Python | Excel

📍 Pune, Maharashtra, India

I am a Data Analyst and Business Intelligence professional with 3+ years of experience in data analytics, SQL querying, Power BI dashboard development, MIS reporting, and reporting automation.

My focus is on converting complex datasets into meaningful business insights and developing analytical solutions that support better business decisions.

### Connect With Me

- [LinkedIn](https://linkedin.com/in/sanket-wagh-953051419)
- [GitHub](https://github.com/SanketWagh03)

---

⭐ If you find this repository useful, feel free to explore, practise, and use the SQL examples for your learning and interview preparation.

**Keep Practising. Keep Learning. Keep Improving!** 🚀
