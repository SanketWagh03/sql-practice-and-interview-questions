# SQL Practice & Interview Preparation – E-Commerce Analytics 🚀

### MySQL | SQL Queries | Data Analytics | Business Intelligence | Customer Analytics | Interview Preparation

Welcome to my SQL Practice & Interview Preparation repository!

This repository contains practical SQL questions, solutions, database exercises, real-world e-commerce business scenarios, customer analytics, and interview challenges designed to strengthen SQL skills from beginner to advanced levels.

As a Data Analyst with **3+ years of experience**, I use SQL for data extraction, data transformation, data analysis, reporting, data validation, and generating meaningful business insights.

The objective of this repository is to practise SQL using a real-world relational database and prepare for Data Analyst, Senior Data Analyst, SQL Developer, Power BI Developer, Business Intelligence, Reporting Analyst, and Analytics Consultant interviews.

---

# 📥 1. Download Dataset

For practical SQL exercises, I am using the **Brazilian E-Commerce Public Dataset by Olist**, which contains multiple interconnected tables representing an online marketplace, customer purchasing behaviour, product information, payment transactions, sellers, and customer reviews.

## Dataset Download Links

- **Primary Dataset:** [Download Brazilian E-Commerce Dataset – Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

- **Alternative Dataset Source:** [Download Brazilian E-Commerce Dataset – Hugging Face](https://huggingface.co/datasets/olist/brazilian-ecommerce)

- **Additional Reference:** [Olist Brazilian E-Commerce Dataset – Kaggle Search](https://www.kaggle.com/search?q=Brazilian+E-Commerce+Public+Dataset+by+Olist)

**Dataset:** Brazilian E-Commerce Public Dataset by Olist

**Database:** MySQL 8.0+

**Dataset Type:** Real-world relational e-commerce dataset

**Industry:** E-Commerce / Retail / Marketplace Analytics

## Tables Included

| Original CSV File | Recommended Table Name | Description |
|---|---|---|
| olist_customers_dataset.csv | customers | Customer information |
| olist_orders_dataset.csv | orders | Customer order details |
| olist_order_items_dataset.csv | order_items | Products and order transactions |
| olist_products_dataset.csv | products | Product information |
| olist_order_payments_dataset.csv | payments | Payment transactions |
| olist_order_reviews_dataset.csv | reviews | Customer reviews |
| olist_sellers_dataset.csv | sellers | Seller information |
| product_category_name_translation.csv | category_translation | English category names |
| olist_geolocation_dataset.csv | geolocation | Geographic information |

## Database Relationships

- Customers → Orders
- Orders → Order Items
- Orders → Payments
- Orders → Reviews
- Products → Order Items
- Sellers → Order Items
- Products → Category Translation

## Dataset Relationship Structure

```text
customers
    |
    | customer_id
    |
  orders
    |
    | order_id
    |
    +--------- payments
    |
    +--------- reviews
    |
 order_items
    |
    +--------- products
    |             |
    |       category_translation
    |
    +--------- sellers

geolocation
    |
    +--------- Customer and seller
               location analysis
```

---

# ⚙️ Import Dataset into MySQL Workbench

## Step 1: Download Dataset

Click the Kaggle dataset link provided above.

Download the dataset and extract all CSV files.

## Step 2: Create Database

```sql
CREATE DATABASE ecommerce_practice;

USE ecommerce_practice;
```

## Step 3: Import CSV Files

Import each CSV file into MySQL Workbench using the **Table Data Import Wizard**.

Recommended import order:

1. customers
2. products
3. sellers
4. category_translation
5. orders
6. order_items
7. payments
8. reviews
9. geolocation

You can rename the imported tables according to the table names mentioned above.

## Step 4: Verify Imported Tables

```sql
SHOW TABLES;

SELECT * FROM customers LIMIT 5;

SELECT * FROM orders LIMIT 5;

SELECT * FROM order_items LIMIT 5;

SELECT * FROM products LIMIT 5;

SELECT * FROM payments LIMIT 5;

SELECT * FROM reviews LIMIT 5;

SELECT * FROM sellers LIMIT 5;
```

## Step 5: Check Dataset Size

```sql
SELECT 'customers' AS table_name,
       COUNT(*) AS total_records
FROM customers

UNION ALL

SELECT 'orders', COUNT(*)
FROM orders

UNION ALL

SELECT 'order_items', COUNT(*)
FROM order_items

UNION ALL

SELECT 'products', COUNT(*)
FROM products

UNION ALL

SELECT 'payments', COUNT(*)
FROM payments

UNION ALL

SELECT 'reviews', COUNT(*)
FROM reviews

UNION ALL

SELECT 'sellers', COUNT(*)
FROM sellers;
```

**Important Note:** The queries below assume the original Olist column names and the recommended table names.

Check imported column names and data types before executing queries.

For date-based analysis, ensure order date columns are imported as DATE or DATETIME.

---

# 📌 Business Metric Definitions

For consistency, the following business definitions are used throughout this repository:

- **Gross Merchandise Value (GMV):** Sum of product price and freight value.
- **Product Revenue:** Sum of product price, excluding freight.
- **Delivered Revenue:** Product revenue for delivered orders.
- **Average Order Value:** Total product revenue divided by the number of relevant orders.
- **Customer:** Identified using `customer_unique_id`.
- **Repeat Customer:** A unique customer placing more than one relevant order.
- **Late Delivery:** Actual delivery date greater than estimated delivery date.
- **Order Cancellation Rate:** Cancelled orders divided by total orders.
- **Review Rating:** Customer review score ranging from 1 to 5.

**Important:** The Olist order-items table contains product-level records. Joining multiple one-to-many tables directly can duplicate sales values. Aggregate each table separately when necessary.

---

# 📚 2. Basic SQL Queries

## Q1. Display all customer records.

```sql
SELECT *
FROM customers;
```

## Q2. Display customer ID, city and state.

```sql
SELECT
    customer_id,
    customer_city,
    customer_state
FROM customers;
```

## Q3. Find customers located in Sao Paulo.

```sql
SELECT *
FROM customers
WHERE customer_city = 'sao paulo';
```

## Q4. Find products having a product weight greater than 5000 grams.

```sql
SELECT
    product_id,
    product_weight_g
FROM products
WHERE product_weight_g > 5000;
```

## Q5. Find unique customer states.

```sql
SELECT DISTINCT customer_state
FROM customers;
```

## Q6. Find order items priced between 100 and 500.

```sql
SELECT
    order_id,
    product_id,
    price
FROM order_items
WHERE price BETWEEN 100 AND 500;
```

## Q7. Find customers from SP, RJ and MG states.

```sql
SELECT *
FROM customers
WHERE customer_state IN ('SP','RJ','MG');
```

## Q8. Find product categories containing the word electronics.

```sql
SELECT *
FROM products
WHERE product_category_name
      LIKE '%eletronicos%';
```

## Q9. Find orders that have not been delivered.

```sql
SELECT *
FROM orders
WHERE order_delivered_customer_date IS NULL;
```

## Q10. Find the 10 most expensive order items.

```sql
SELECT
    order_id,
    product_id,
    price
FROM order_items
ORDER BY price DESC
LIMIT 10;
```

---

# 📊 3. SQL Aggregate Functions

## Q11. Count the total number of customer records.

```sql
SELECT
    COUNT(*) AS total_customer_records
FROM customers;
```

## Q12. Find the average, maximum and minimum transaction price.

```sql
SELECT
    ROUND(AVG(price),2) AS average_price,
    MAX(price) AS maximum_price,
    MIN(price) AS minimum_price
FROM order_items;
```

## Q13. Count customers state-wise.

```sql
SELECT
    customer_state,
    COUNT(DISTINCT customer_unique_id)
        AS total_customers
FROM customers
GROUP BY customer_state
ORDER BY total_customers DESC;
```

## Q14. Find the number of orders placed by each unique customer.

```sql
SELECT
    c.customer_unique_id,
    COUNT(o.order_id) AS total_orders
FROM customers c
JOIN orders o
    ON c.customer_id = o.customer_id
GROUP BY c.customer_unique_id
ORDER BY total_orders DESC;
```

## Q15. Find product categories having more than 100 products.

```sql
SELECT
    product_category_name,
    COUNT(*) AS total_products
FROM products
GROUP BY product_category_name
HAVING COUNT(*) > 100;
```

## Q16. Calculate total items sold for each product.

```sql
SELECT
    product_id,
    COUNT(*) AS total_items_sold
FROM order_items
GROUP BY product_id
ORDER BY total_items_sold DESC;
```

## Q17. Calculate total marketplace product revenue.

```sql
SELECT
    ROUND(SUM(price),2) AS total_product_revenue
FROM order_items;
```

## Q18. Calculate total freight charges.

```sql
SELECT
    ROUND(SUM(freight_value),2)
        AS total_freight
FROM order_items;
```

## Q19. Count orders by order status.

```sql
SELECT
    order_status,
    COUNT(*) AS total_orders
FROM orders
GROUP BY order_status
ORDER BY total_orders DESC;
```

## Q20. Find the average customer review score.

```sql
SELECT
    ROUND(AVG(review_score),2)
        AS average_review_score
FROM reviews;
```

---

# 🔗 4. SQL Joins

## Q21. Display orders with customer location.

```sql
SELECT
    o.order_id,
    o.order_purchase_timestamp,
    c.customer_city,
    c.customer_state
FROM orders o
INNER JOIN customers c
    ON o.customer_id = c.customer_id;
```

## Q22. Display all customers including customers without orders.

```sql
SELECT
    c.customer_id,
    c.customer_unique_id,
    o.order_id
FROM customers c
LEFT JOIN orders o
    ON c.customer_id = o.customer_id;
```

## Q23. Display product names and their English categories.

```sql
SELECT
    p.product_id,
    t.product_category_name_english
        AS category_name
FROM products p
LEFT JOIN category_translation t
    ON p.product_category_name =
       t.product_category_name;
```

## Q24. Display order details with product and seller information.

```sql
SELECT
    oi.order_id,
    oi.product_id,
    oi.seller_id,
    p.product_category_name,
    s.seller_city,
    oi.price,
    oi.freight_value
FROM order_items oi
JOIN products p
    ON oi.product_id = p.product_id
JOIN sellers s
    ON oi.seller_id = s.seller_id;
```

## Q25. Display orders with payment information.

```sql
SELECT
    o.order_id,
    o.order_status,
    p.payment_type,
    p.payment_value
FROM orders o
LEFT JOIN payments p
    ON o.order_id = p.order_id;
```

## Q26. Display order IDs with customer review scores.

```sql
SELECT
    o.order_id,
    o.order_status,
    r.review_score
FROM orders o
LEFT JOIN reviews r
    ON o.order_id = r.order_id;
```

## Q27. Find customers who have never placed an order.

```sql
SELECT
    c.customer_id,
    c.customer_unique_id
FROM customers c
LEFT JOIN orders o
    ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;
```

## Q28. Find products that have never been ordered.

```sql
SELECT
    p.product_id,
    p.product_category_name
FROM products p
LEFT JOIN order_items oi
    ON p.product_id = oi.product_id
WHERE oi.product_id IS NULL;
```

## Q29. Display sellers and their product transactions.

```sql
SELECT
    s.seller_id,
    s.seller_city,
    COUNT(oi.order_item_id)
        AS total_items
FROM sellers s
LEFT JOIN order_items oi
    ON s.seller_id = oi.seller_id
GROUP BY
    s.seller_id,
    s.seller_city;
```

## Q30. Display customer location, product category and purchase price.

```sql
SELECT
    c.customer_city,
    c.customer_state,
    t.product_category_name_english,
    oi.price
FROM customers c
JOIN orders o
    ON c.customer_id = o.customer_id
JOIN order_items oi
    ON o.order_id = oi.order_id
JOIN products p
    ON oi.product_id = p.product_id
LEFT JOIN category_translation t
    ON p.product_category_name =
       t.product_category_name;
```

---

# ⚙️ 5. SQL Functions

## String Functions

## Q31. Convert customer cities into uppercase.

```sql
SELECT
    customer_city,
    UPPER(customer_city) AS city_uppercase
FROM customers;
```

## Q32. Find the length of product category names.

```sql
SELECT
    product_category_name,
    CHAR_LENGTH(product_category_name)
        AS category_length
FROM products;
```

## Q33. Extract the first five characters of customer IDs.

```sql
SELECT
    customer_id,
    LEFT(customer_id,5)
        AS customer_prefix
FROM customers;
```

## Q34. Remove extra spaces from customer city names.

```sql
SELECT
    customer_city,
    TRIM(customer_city) AS clean_city
FROM customers;
```

## Date Functions

## Q35. Extract year and month from order dates.

```sql
SELECT
    order_id,
    YEAR(order_purchase_timestamp)
        AS order_year,
    MONTH(order_purchase_timestamp)
        AS order_month
FROM orders;
```

## Q36. Count orders placed in each year.

```sql
SELECT
    YEAR(order_purchase_timestamp)
        AS order_year,
    COUNT(*) AS total_orders
FROM orders
GROUP BY YEAR(order_purchase_timestamp)
ORDER BY order_year;
```

## Q37. Calculate delivery duration in days.

```sql
SELECT
    order_id,
    DATEDIFF(
        order_delivered_customer_date,
        order_purchase_timestamp
    ) AS delivery_days
FROM orders
WHERE order_delivered_customer_date
      IS NOT NULL;
```

## Q38. Find the day name on which orders were placed.

```sql
SELECT
    order_id,
    DAYNAME(order_purchase_timestamp)
        AS order_day
FROM orders;
```

## Conditional Functions

## Q39. Categorize order items based on price.

```sql
SELECT
    product_id,
    price,
    CASE
        WHEN price >= 500 THEN 'High'
        WHEN price >= 100 THEN 'Medium'
        ELSE 'Low'
    END AS price_category
FROM order_items;
```

## Q40. Replace missing product categories with Unknown.

```sql
SELECT
    product_id,
    COALESCE(
        product_category_name,
        'Unknown'
    ) AS category_name
FROM products;
```

---

# 🔍 6. SQL Subqueries

## Q41. Find order items priced above the average price.

```sql
SELECT
    order_id,
    product_id,
    price
FROM order_items
WHERE price > (
    SELECT AVG(price)
    FROM order_items
);
```

## Q42. Find the second-highest distinct transaction price.

```sql
SELECT
    MAX(price) AS second_highest_price
FROM order_items
WHERE price < (
    SELECT MAX(price)
    FROM order_items
);
```

## Q43. Find customers who have never placed an order using NOT EXISTS.

```sql
SELECT *
FROM customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
);
```

## Q44. Find products that have been ordered at least once.

```sql
SELECT *
FROM products p
WHERE EXISTS (
    SELECT 1
    FROM order_items oi
    WHERE oi.product_id = p.product_id
);
```

## Q45. Find order items priced above their product's average selling price.

```sql
SELECT
    oi.order_id,
    oi.product_id,
    oi.price
FROM order_items oi
WHERE oi.price > (
    SELECT AVG(oi2.price)
    FROM order_items oi2
    WHERE oi2.product_id =
          oi.product_id
);
```

## Q46. Find sellers whose average selling price is above the overall average.

```sql
SELECT
    seller_id,
    AVG(price) AS seller_average_price
FROM order_items
GROUP BY seller_id
HAVING AVG(price) > (
    SELECT AVG(price)
    FROM order_items
);
```

---

# 🧠 7. Common Table Expressions (CTEs)

## Q47. Calculate total sales for each order using a CTE.

```sql
WITH order_sales AS (
    SELECT
        order_id,
        SUM(price) AS total_sales
    FROM order_items
    GROUP BY order_id
)
SELECT *
FROM order_sales
ORDER BY total_sales DESC;
```

## Q48. Find customers who placed more than two orders.

```sql
WITH customer_orders AS (
    SELECT
        c.customer_unique_id,
        COUNT(o.order_id) AS total_orders
    FROM customers c
    JOIN orders o
        ON c.customer_id = o.customer_id
    GROUP BY c.customer_unique_id
)
SELECT *
FROM customer_orders
WHERE total_orders > 2;
```

## Q49. Calculate category-wise sales using multiple CTEs.

```sql
WITH product_sales AS (
    SELECT
        product_id,
        SUM(price) AS sales
    FROM order_items
    GROUP BY product_id
),

category_sales AS (
    SELECT
        p.product_category_name,
        SUM(ps.sales) AS total_sales
    FROM products p
    JOIN product_sales ps
        ON p.product_id = ps.product_id
    GROUP BY p.product_category_name
)

SELECT *
FROM category_sales
ORDER BY total_sales DESC;
```

## Q50. Find the top five customers by delivered revenue.

```sql
WITH customer_sales AS (
    SELECT
        c.customer_unique_id,
        SUM(oi.price) AS revenue
    FROM customers c
    JOIN orders o
        ON c.customer_id = o.customer_id
    JOIN order_items oi
        ON o.order_id = oi.order_id
    WHERE o.order_status = 'delivered'
    GROUP BY c.customer_unique_id
)
SELECT *
FROM customer_sales
ORDER BY revenue DESC
LIMIT 5;
```

## Q51. Calculate average order value using a CTE.

```sql
WITH order_totals AS (
    SELECT
        oi.order_id,
        SUM(oi.price) AS order_value
    FROM order_items oi
    JOIN orders o
        ON oi.order_id = o.order_id
    WHERE o.order_status = 'delivered'
    GROUP BY oi.order_id
)
SELECT
    ROUND(AVG(order_value),2)
        AS average_order_value
FROM order_totals;
```

## Q52. Find sellers who generated more than 10000 in product sales.

```sql
WITH seller_sales AS (
    SELECT
        seller_id,
        SUM(price) AS total_sales
    FROM order_items
    GROUP BY seller_id
)
SELECT *
FROM seller_sales
WHERE total_sales > 10000;
```

---

# 📈 8. SQL Window Functions

## Q53. Assign row numbers to order items based on price.

```sql
SELECT
    order_id,
    product_id,
    price,
    ROW_NUMBER() OVER (
        ORDER BY price DESC
    ) AS row_num
FROM order_items;
```

## Q54. Demonstrate RANK and DENSE_RANK.

```sql
SELECT
    product_id,
    price,
    RANK() OVER (
        ORDER BY price DESC
    ) AS price_rank,
    DENSE_RANK() OVER (
        ORDER BY price DESC
    ) AS dense_rank
FROM order_items;
```

## Q55. Find the top three products in each category based on average selling price.

```sql
WITH product_prices AS (
    SELECT
        p.product_id,
        p.product_category_name,
        AVG(oi.price) AS average_price
    FROM products p
    JOIN order_items oi
        ON p.product_id = oi.product_id
    GROUP BY
        p.product_id,
        p.product_category_name
),

ranked_products AS (
    SELECT
        product_id,
        product_category_name,
        average_price,
        DENSE_RANK() OVER (
            PARTITION BY product_category_name
            ORDER BY average_price DESC
        ) AS product_rank
    FROM product_prices
)

SELECT *
FROM ranked_products
WHERE product_rank <= 3;
```

## Q56. Compare each customer's current and previous order dates.

```sql
SELECT
    c.customer_unique_id,
    o.order_id,
    o.order_purchase_timestamp,
    LAG(o.order_purchase_timestamp)
        OVER (
            PARTITION BY c.customer_unique_id
            ORDER BY
                o.order_purchase_timestamp,
                o.order_id
        ) AS previous_order_date
FROM orders o
JOIN customers c
    ON o.customer_id = c.customer_id;
```

## Q57. Find the next order date for each customer.

```sql
SELECT
    c.customer_unique_id,
    o.order_id,
    o.order_purchase_timestamp,
    LEAD(o.order_purchase_timestamp)
        OVER (
            PARTITION BY c.customer_unique_id
            ORDER BY
                o.order_purchase_timestamp,
                o.order_id
        ) AS next_order_date
FROM orders o
JOIN customers c
    ON o.customer_id = c.customer_id;
```

## Q58. Calculate running total of daily delivered sales.

```sql
WITH daily_sales AS (
    SELECT
        DATE(o.order_purchase_timestamp)
            AS sales_date,
        SUM(oi.price) AS sales
    FROM orders o
    JOIN order_items oi
        ON o.order_id = oi.order_id
    WHERE o.order_status = 'delivered'
    GROUP BY DATE(o.order_purchase_timestamp)
)

SELECT
    sales_date,
    sales,
    SUM(sales) OVER (
        ORDER BY sales_date
        ROWS BETWEEN UNBOUNDED PRECEDING
        AND CURRENT ROW
    ) AS running_sales
FROM daily_sales;
```

## Q59. Calculate the percentage contribution of each product to total sales.

```sql
WITH product_sales AS (
    SELECT
        product_id,
        SUM(price) AS sales
    FROM order_items
    GROUP BY product_id
)

SELECT
    product_id,
    sales,
    ROUND(
        100.0 * sales /
        NULLIF(SUM(sales) OVER (),0),
        2
    ) AS sales_percentage
FROM product_sales;
```

## Q60. Calculate a three-month moving average of sales.

```sql
WITH monthly_sales AS (
    SELECT
        CAST(
            DATE_FORMAT(
                o.order_purchase_timestamp,
                '%Y-%m-01'
            ) AS DATE
        ) AS sales_month,
        SUM(oi.price) AS sales
    FROM orders o
    JOIN order_items oi
        ON o.order_id = oi.order_id
    WHERE o.order_status = 'delivered'
    GROUP BY CAST(
        DATE_FORMAT(
            o.order_purchase_timestamp,
            '%Y-%m-01'
        ) AS DATE
    )
)

SELECT
    sales_month,
    sales,
    ROUND(
        AVG(sales) OVER (
            ORDER BY sales_month
            ROWS BETWEEN 2 PRECEDING
            AND CURRENT ROW
        ),
        2
    ) AS moving_average
FROM monthly_sales;
```

**Note:** This calculates the moving average over the last three available monthly records, including the current month. Missing calendar months are not automatically filled.

---

# 💼 9. Real-World E-Commerce Business Analysis

## Q61. Calculate monthly delivered revenue.

```sql
SELECT
    DATE_FORMAT(
        o.order_purchase_timestamp,
        '%Y-%m'
    ) AS sales_month,
    ROUND(SUM(oi.price),2)
        AS monthly_revenue
FROM orders o
JOIN order_items oi
    ON o.order_id = oi.order_id
WHERE o.order_status = 'delivered'
GROUP BY DATE_FORMAT(
    o.order_purchase_timestamp,
    '%Y-%m'
)
ORDER BY sales_month;
```

## Q62. Find the top five customers by revenue.

```sql
SELECT
    c.customer_unique_id,
    ROUND(SUM(oi.price),2)
        AS total_revenue
FROM customers c
JOIN orders o
    ON c.customer_id = o.customer_id
JOIN order_items oi
    ON o.order_id = oi.order_id
WHERE o.order_status = 'delivered'
GROUP BY c.customer_unique_id
ORDER BY total_revenue DESC
LIMIT 5;
```

## Q63. Find the best-selling products.

```sql
SELECT
    product_id,
    COUNT(*) AS total_items_sold,
    ROUND(SUM(price),2)
        AS total_sales
FROM order_items
GROUP BY product_id
ORDER BY total_items_sold DESC
LIMIT 10;
```

## Q64. Compare month-over-month sales growth.

```sql
WITH monthly_sales AS (
    SELECT
        DATE_FORMAT(
            o.order_purchase_timestamp,
            '%Y-%m'
        ) AS sales_month,
        SUM(oi.price) AS revenue
    FROM orders o
    JOIN order_items oi
        ON o.order_id = oi.order_id
    WHERE o.order_status = 'delivered'
    GROUP BY DATE_FORMAT(
        o.order_purchase_timestamp,
        '%Y-%m'
    )
),

comparison AS (
    SELECT
        sales_month,
        revenue,
        LAG(revenue) OVER (
            ORDER BY sales_month
        ) AS previous_revenue
    FROM monthly_sales
)

SELECT
    sales_month,
    revenue,
    previous_revenue,
    ROUND(
        100.0 *
        (revenue - previous_revenue) /
        NULLIF(previous_revenue,0),
        2
    ) AS growth_percentage
FROM comparison;
```

## Q65. Calculate year-over-year sales growth.

```sql
WITH yearly_sales AS (
    SELECT
        YEAR(o.order_purchase_timestamp)
            AS sales_year,
        SUM(oi.price) AS revenue
    FROM orders o
    JOIN order_items oi
        ON o.order_id = oi.order_id
    WHERE o.order_status = 'delivered'
    GROUP BY YEAR(
        o.order_purchase_timestamp
    )
),

comparison AS (
    SELECT
        sales_year,
        revenue,
        LAG(revenue) OVER (
            ORDER BY sales_year
        ) AS previous_year_revenue
    FROM yearly_sales
)

SELECT
    sales_year,
    revenue,
    previous_year_revenue,
    ROUND(
        100.0 *
        (revenue - previous_year_revenue) /
        NULLIF(previous_year_revenue,0),
        2
    ) AS yoy_growth_percentage
FROM comparison;
```

## Q66. Calculate the late delivery percentage.

```sql
SELECT
    COUNT(*) AS delivered_orders,
    SUM(
        CASE
            WHEN order_delivered_customer_date >
                 order_estimated_delivery_date
            THEN 1
            ELSE 0
        END
    ) AS late_orders,
    ROUND(
        100.0 * SUM(
            CASE
                WHEN order_delivered_customer_date >
                     order_estimated_delivery_date
                THEN 1
                ELSE 0
            END
        ) / NULLIF(COUNT(*),0),
        2
    ) AS late_delivery_percentage
FROM orders
WHERE order_delivered_customer_date
      IS NOT NULL
AND order_estimated_delivery_date
    IS NOT NULL;
```

## Q67. Find sales performance by seller.

```sql
SELECT
    seller_id,
    COUNT(DISTINCT order_id)
        AS total_orders,
    ROUND(SUM(price),2)
        AS total_sales
FROM order_items
GROUP BY seller_id
ORDER BY total_sales DESC;
```

## Q68. Calculate category-wise percentage contribution to total sales.

```sql
WITH category_sales AS (
    SELECT
        p.product_category_name,
        SUM(oi.price) AS sales
    FROM products p
    JOIN order_items oi
        ON p.product_id = oi.product_id
    GROUP BY p.product_category_name
)

SELECT
    product_category_name,
    sales,
    ROUND(
        100.0 * sales /
        NULLIF(SUM(sales) OVER (),0),
        2
    ) AS contribution_percentage
FROM category_sales
ORDER BY contribution_percentage DESC;
```

## Q69. Calculate the order cancellation percentage.

```sql
SELECT
    COUNT(*) AS total_orders,
    SUM(
        CASE
            WHEN order_status = 'canceled'
            THEN 1
            ELSE 0
        END
    ) AS canceled_orders,
    ROUND(
        100.0 * SUM(
            CASE
                WHEN order_status = 'canceled'
                THEN 1
                ELSE 0
            END
        ) / NULLIF(COUNT(*),0),
        2
    ) AS cancellation_percentage
FROM orders;
```

## Q70. Find revenue by customer state.

```sql
SELECT
    c.customer_state,
    COUNT(DISTINCT o.order_id)
        AS total_orders,
    ROUND(SUM(oi.price),2)
        AS total_revenue
FROM customers c
JOIN orders o
    ON c.customer_id = o.customer_id
JOIN order_items oi
    ON o.order_id = oi.order_id
WHERE o.order_status = 'delivered'
GROUP BY c.customer_state
ORDER BY total_revenue DESC;
```

---

# 👥 10. Customer Analytics & Retention

## Q71. Identify new and repeat customers.

```sql
WITH customer_orders AS (
    SELECT
        c.customer_unique_id,
        COUNT(o.order_id) AS total_orders
    FROM customers c
    JOIN orders o
        ON c.customer_id = o.customer_id
    WHERE o.order_status = 'delivered'
    GROUP BY c.customer_unique_id
)

SELECT
    customer_unique_id,
    total_orders,
    CASE
        WHEN total_orders = 1
        THEN 'New Customer'
        ELSE 'Repeat Customer'
    END AS customer_type
FROM customer_orders;
```

## Q72. Calculate customer purchase frequency.

```sql
SELECT
    c.customer_unique_id,
    COUNT(DISTINCT o.order_id)
        AS purchase_frequency
FROM customers c
JOIN orders o
    ON c.customer_id = o.customer_id
WHERE o.order_status = 'delivered'
GROUP BY c.customer_unique_id
ORDER BY purchase_frequency DESC;
```

## Q73. Find customers who have not purchased in the last 90 days of the dataset.

```sql
WITH customer_last_order AS (
    SELECT
        c.customer_unique_id,
        MAX(o.order_purchase_timestamp)
            AS last_order_date
    FROM customers c
    JOIN orders o
        ON c.customer_id = o.customer_id
    WHERE o.order_status = 'delivered'
    GROUP BY c.customer_unique_id
),

dataset_reference AS (
    SELECT
        MAX(order_purchase_timestamp)
            AS reference_date
    FROM orders
)

SELECT
    c.customer_unique_id,
    c.last_order_date,
    DATEDIFF(
        d.reference_date,
        c.last_order_date
    ) AS days_since_purchase
FROM customer_last_order c
CROSS JOIN dataset_reference d
WHERE DATEDIFF(
    d.reference_date,
    c.last_order_date
) > 90;
```

## Q74. Calculate customer lifetime value based on delivered product revenue.

```sql
SELECT
    c.customer_unique_id,
    COUNT(DISTINCT o.order_id)
        AS total_orders,
    ROUND(SUM(oi.price),2)
        AS lifetime_value
FROM customers c
JOIN orders o
    ON c.customer_id = o.customer_id
JOIN order_items oi
    ON o.order_id = oi.order_id
WHERE o.order_status = 'delivered'
GROUP BY c.customer_unique_id
ORDER BY lifetime_value DESC;
```

## Q75. Calculate repeat customer percentage.

```sql
WITH customer_orders AS (
    SELECT
        c.customer_unique_id,
        COUNT(DISTINCT o.order_id)
            AS total_orders
    FROM customers c
    JOIN orders o
        ON c.customer_id = o.customer_id
    WHERE o.order_status = 'delivered'
    GROUP BY c.customer_unique_id
)

SELECT
    COUNT(*) AS purchasing_customers,
    SUM(
        CASE
            WHEN total_orders > 1
            THEN 1
            ELSE 0
        END
    ) AS repeat_customers,
    ROUND(
        100.0 * SUM(
            CASE
                WHEN total_orders > 1
                THEN 1
                ELSE 0
            END
        ) / NULLIF(COUNT(*),0),
        2
    ) AS repeat_customer_percentage
FROM customer_orders;
```

## Q76. Calculate the number of days between consecutive customer purchases.

```sql
WITH customer_orders AS (
    SELECT
        c.customer_unique_id,
        o.order_id,
        o.order_purchase_timestamp,
        LAG(o.order_purchase_timestamp)
            OVER (
                PARTITION BY c.customer_unique_id
                ORDER BY
                    o.order_purchase_timestamp,
                    o.order_id
            ) AS previous_order_date
    FROM customers c
    JOIN orders o
        ON c.customer_id = o.customer_id
    WHERE o.order_status = 'delivered'
)

SELECT
    customer_unique_id,
    order_id,
    order_purchase_timestamp,
    previous_order_date,
    DATEDIFF(
        order_purchase_timestamp,
        previous_order_date
    ) AS days_between_orders
FROM customer_orders;
```

## Q77. Identify high-value, medium-value and low-value customers.

```sql
WITH customer_sales AS (
    SELECT
        c.customer_unique_id,
        SUM(oi.price) AS revenue
    FROM customers c
    JOIN orders o
        ON c.customer_id = o.customer_id
    JOIN order_items oi
        ON o.order_id = oi.order_id
    WHERE o.order_status = 'delivered'
    GROUP BY c.customer_unique_id
),

customer_segments AS (
    SELECT
        customer_unique_id,
        revenue,
        NTILE(3) OVER (
            ORDER BY revenue DESC
        ) AS segment_number
    FROM customer_sales
)

SELECT
    customer_unique_id,
    revenue,
    CASE
        WHEN segment_number = 1
            THEN 'High Value'
        WHEN segment_number = 2
            THEN 'Medium Value'
        ELSE 'Low Value'
    END AS customer_segment
FROM customer_segments;
```

---

# 🎯 11. Advanced Customer Segmentation – RFM Analysis

RFM Analysis is a popular customer segmentation technique used in marketing and business intelligence.

## RFM Meaning

- **R – Recency:** How recently the customer purchased.
- **F – Frequency:** How frequently the customer purchased.
- **M – Monetary:** How much revenue the customer generated.

## Q78. Calculate Recency, Frequency and Monetary values.

```sql
WITH customer_rfm AS (
    SELECT
        c.customer_unique_id,
        MAX(o.order_purchase_timestamp)
            AS last_purchase_date,
        COUNT(DISTINCT o.order_id)
            AS frequency,
        SUM(oi.price) AS monetary
    FROM customers c
    JOIN orders o
        ON c.customer_id = o.customer_id
    JOIN order_items oi
        ON o.order_id = oi.order_id
    WHERE o.order_status = 'delivered'
    GROUP BY c.customer_unique_id
),

reference_date AS (
    SELECT
        MAX(order_purchase_timestamp)
            AS max_date
    FROM orders
)

SELECT
    c.customer_unique_id,
    DATEDIFF(
        r.max_date,
        c.last_purchase_date
    ) AS recency,
    c.frequency,
    ROUND(c.monetary,2) AS monetary
FROM customer_rfm c
CROSS JOIN reference_date r;
```

## Q79. Calculate RFM scores from 1 to 5.

```sql
WITH customer_rfm AS (
    SELECT
        c.customer_unique_id,
        MAX(o.order_purchase_timestamp)
            AS last_purchase_date,
        COUNT(DISTINCT o.order_id)
            AS frequency,
        SUM(oi.price) AS monetary
    FROM customers c
    JOIN orders o
        ON c.customer_id = o.customer_id
    JOIN order_items oi
        ON o.order_id = oi.order_id
    WHERE o.order_status = 'delivered'
    GROUP BY c.customer_unique_id
),

reference_date AS (
    SELECT
        MAX(order_purchase_timestamp)
            AS max_date
    FROM orders
),

rfm_metrics AS (
    SELECT
        c.customer_unique_id,
        DATEDIFF(
            r.max_date,
            c.last_purchase_date
        ) AS recency,
        c.frequency,
        c.monetary
    FROM customer_rfm c
    CROSS JOIN reference_date r
)

SELECT
    customer_unique_id,
    recency,
    frequency,
    ROUND(monetary,2) AS monetary,
    NTILE(5) OVER (
        ORDER BY recency DESC
    ) AS r_score,
    NTILE(5) OVER (
        ORDER BY frequency ASC
    ) AS f_score,
    NTILE(5) OVER (
        ORDER BY monetary ASC
    ) AS m_score
FROM rfm_metrics;
```

**Note:** NTILE divides customers into approximately equal-sized groups. Customers with identical values can receive different scores at group boundaries.

## Q80. Identify RFM customer segments.

```sql
WITH customer_rfm AS (
    SELECT
        c.customer_unique_id,
        MAX(o.order_purchase_timestamp)
            AS last_purchase_date,
        COUNT(DISTINCT o.order_id)
            AS frequency,
        SUM(oi.price) AS monetary
    FROM customers c
    JOIN orders o
        ON c.customer_id = o.customer_id
    JOIN order_items oi
        ON o.order_id = oi.order_id
    WHERE o.order_status = 'delivered'
    GROUP BY c.customer_unique_id
),

reference_date AS (
    SELECT
        MAX(order_purchase_timestamp)
            AS max_date
    FROM orders
),

rfm_metrics AS (
    SELECT
        c.customer_unique_id,
        DATEDIFF(
            r.max_date,
            c.last_purchase_date
        ) AS recency,
        c.frequency,
        c.monetary
    FROM customer_rfm c
    CROSS JOIN reference_date r
),

rfm_scores AS (
    SELECT
        customer_unique_id,
        NTILE(5) OVER (
            ORDER BY recency DESC
        ) AS r_score,
        NTILE(5) OVER (
            ORDER BY frequency ASC
        ) AS f_score,
        NTILE(5) OVER (
            ORDER BY monetary ASC
        ) AS m_score
    FROM rfm_metrics
)

SELECT
    customer_unique_id,
    r_score,
    f_score,
    m_score,
    CASE
        WHEN r_score >= 4
         AND f_score >= 4
         AND m_score >= 4
            THEN 'Champions'
        WHEN r_score >= 3
         AND f_score >= 3
            THEN 'Loyal Customers'
        WHEN r_score >= 4
         AND f_score <= 2
            THEN 'New Customers'
        WHEN r_score <= 2
         AND f_score >= 3
            THEN 'At Risk'
        ELSE 'Other Customers'
    END AS customer_segment
FROM rfm_scores;
```

---

# 📦 12. Product & Payment Analytics

## Q81. Find products generating the highest revenue.

```sql
SELECT
    product_id,
    ROUND(SUM(price),2)
        AS total_revenue
FROM order_items
GROUP BY product_id
ORDER BY total_revenue DESC
LIMIT 10;
```

## Q82. Find products with the lowest average review score.

```sql
SELECT
    oi.product_id,
    ROUND(AVG(r.review_score),2)
        AS average_rating,
    COUNT(*) AS reviewed_items
FROM order_items oi
JOIN reviews r
    ON oi.order_id = r.order_id
GROUP BY oi.product_id
HAVING COUNT(*) >= 10
ORDER BY average_rating;
```

**Note:** Olist reviews are order-level reviews. When an order contains multiple products, the same order review may be associated with multiple products. This is a proxy analysis, not a verified product-specific rating.

## Q83. Find products frequently purchased together.

```sql
SELECT
    a.product_id AS product_1,
    b.product_id AS product_2,
    COUNT(DISTINCT a.order_id)
        AS times_purchased_together
FROM order_items a
JOIN order_items b
    ON a.order_id = b.order_id
    AND a.product_id < b.product_id
GROUP BY
    a.product_id,
    b.product_id
ORDER BY times_purchased_together DESC
LIMIT 20;
```

## Q84. Calculate revenue by payment method.

```sql
SELECT
    payment_type,
    COUNT(DISTINCT order_id)
        AS total_orders,
    ROUND(SUM(payment_value),2)
        AS total_payment
FROM payments
GROUP BY payment_type
ORDER BY total_payment DESC;
```

## Q85. Find the most frequently used payment method.

```sql
SELECT
    payment_type,
    COUNT(*) AS payment_transactions
FROM payments
GROUP BY payment_type
ORDER BY payment_transactions DESC
LIMIT 1;
```

## Q86. Calculate average number of payment installments.

```sql
SELECT
    payment_type,
    ROUND(
        AVG(payment_installments),
        2
    ) AS average_installments
FROM payments
GROUP BY payment_type;
```

## Q87. Calculate average freight value by product category.

```sql
SELECT
    p.product_category_name,
    ROUND(
        AVG(oi.freight_value),
        2
    ) AS average_freight
FROM products p
JOIN order_items oi
    ON p.product_id = oi.product_id
GROUP BY p.product_category_name
ORDER BY average_freight DESC;
```

## Q88. Identify sellers having more than 100 transactions.

```sql
SELECT
    seller_id,
    COUNT(*) AS total_transactions,
    ROUND(SUM(price),2)
        AS total_sales
FROM order_items
GROUP BY seller_id
HAVING COUNT(*) > 100
ORDER BY total_sales DESC;
```

---

# 🛠️ 13. Data Quality & SQL Optimization

## Q89. Identify duplicate customer IDs.

```sql
SELECT
    customer_id,
    COUNT(*) AS duplicate_count
FROM customers
GROUP BY customer_id
HAVING COUNT(*) > 1;
```

## Q90. Identify duplicate order item records.

```sql
SELECT
    order_id,
    order_item_id,
    COUNT(*) AS duplicate_count
FROM order_items
GROUP BY
    order_id,
    order_item_id
HAVING COUNT(*) > 1;
```

## Q91. Find NULL values in important order columns.

```sql
SELECT
    SUM(customer_id IS NULL)
        AS missing_customer_id,
    SUM(order_purchase_timestamp IS NULL)
        AS missing_purchase_date,
    SUM(order_delivered_customer_date IS NULL)
        AS missing_delivery_date,
    SUM(order_status IS NULL)
        AS missing_order_status
FROM orders;
```

**Note:** Missing delivery dates are expected for some undelivered or cancelled orders.

## Q92. Find invalid transaction records.

```sql
SELECT *
FROM order_items
WHERE price < 0
OR freight_value < 0
OR price IS NULL
OR product_id IS NULL
OR seller_id IS NULL;
```

## Q93. Find orphan order item records.

```sql
SELECT
    oi.*
FROM order_items oi
LEFT JOIN orders o
    ON oi.order_id = o.order_id
WHERE o.order_id IS NULL;
```

## Q94. Find duplicate geolocation ZIP code prefixes.

```sql
SELECT
    geolocation_zip_code_prefix,
    COUNT(*) AS total_records
FROM geolocation
GROUP BY geolocation_zip_code_prefix
HAVING COUNT(*) > 1
ORDER BY total_records DESC;
```

**Important:** Multiple geolocation records per ZIP code prefix are expected. Do not join geolocation directly to customers without first reducing it to the required geographic grain.

## Q95. Analyse query execution using EXPLAIN.

```sql
EXPLAIN
SELECT *
FROM orders
WHERE customer_id =
'06b8999e2fba1a1fbc88172c00ba8bc7';
```

## Q96. Create indexes on frequently used columns.

```sql
CREATE INDEX idx_orders_customer
ON orders(customer_id);

CREATE INDEX idx_orders_purchase_date
ON orders(order_purchase_timestamp);

CREATE INDEX idx_items_product
ON order_items(product_id);

CREATE INDEX idx_items_seller
ON order_items(seller_id);
```

Check existing indexes before creating new ones.

```sql
SHOW INDEX FROM orders;

SHOW INDEX FROM order_items;
```

Indexes can improve query performance but increase storage requirements and write overhead.

## Q97. Analyse actual execution using EXPLAIN ANALYZE.

```sql
EXPLAIN ANALYZE
SELECT
    customer_id,
    COUNT(*) AS total_orders
FROM orders
GROUP BY customer_id;
```

## Q98. Find products with missing category information.

```sql
SELECT
    product_id,
    product_category_name,
    product_weight_g
FROM products
WHERE product_category_name IS NULL
OR product_weight_g IS NULL;
```

---

# 🎯 14. SQL Interview Questions – Most Asked

The following questions use a separate generic employee table.

They are common SQL interview patterns and are not part of the Olist database.

## Create Interview Practice Table

```sql
CREATE TABLE employee_interview (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(100),
    department_id INT,
    salary DECIMAL(10,2),
    manager_id INT,
    joining_date DATE
);
```

## Insert Sample Employee Data

```sql
INSERT INTO employee_interview VALUES
(1,'Amit',101,50000,NULL,'2023-01-10'),
(2,'Rahul',101,70000,1,'2023-02-15'),
(3,'Sneha',102,60000,1,'2023-03-20'),
(4,'Priya',102,80000,3,'2023-04-10'),
(5,'Rohan',101,70000,1,'2023-05-15'),
(6,'Karan',103,90000,NULL,'2023-06-20'),
(7,'Neha',103,85000,6,'2023-07-15'),
(8,'Arjun',102,65000,3,'2023-08-10'),
(9,'Vikas',103,90000,6,'2023-09-20'),
(10,'Anjali',101,55000,1,'2023-10-15');
```

## Q99. Find the second-highest distinct salary.

```sql
SELECT
    MAX(salary) AS second_highest_salary
FROM employee_interview
WHERE salary < (
    SELECT MAX(salary)
    FROM employee_interview
);
```

## Q100. Find the third-highest distinct salary.

```sql
SELECT DISTINCT salary
FROM employee_interview
ORDER BY salary DESC
LIMIT 1 OFFSET 2;
```

## Q101. Find the highest salary in each department.

```sql
SELECT
    department_id,
    MAX(salary) AS highest_salary
FROM employee_interview
GROUP BY department_id;
```

## Q102. Find employees earning above their department average.

```sql
SELECT *
FROM employee_interview e
WHERE salary > (
    SELECT AVG(e2.salary)
    FROM employee_interview e2
    WHERE e2.department_id =
          e.department_id
);
```

## Q103. Find the top three distinct salaries in each department.

```sql
WITH ranked_employees AS (
    SELECT
        employee_id,
        employee_name,
        department_id,
        salary,
        DENSE_RANK() OVER (
            PARTITION BY department_id
            ORDER BY salary DESC
        ) AS salary_rank
    FROM employee_interview
)

SELECT *
FROM ranked_employees
WHERE salary_rank <= 3;
```

## Q104. Find employees and their managers using SELF JOIN.

```sql
SELECT
    e.employee_name AS employee,
    m.employee_name AS manager
FROM employee_interview e
LEFT JOIN employee_interview m
    ON e.manager_id = m.employee_id;
```

## Q105. Find employees earning the same salary.

```sql
SELECT
    salary,
    COUNT(*) AS employee_count
FROM employee_interview
GROUP BY salary
HAVING COUNT(*) > 1;
```

## Q106. Calculate running salary total by joining date.

```sql
SELECT
    employee_name,
    joining_date,
    salary,
    SUM(salary) OVER (
        ORDER BY joining_date,
                 employee_id
        ROWS BETWEEN UNBOUNDED PRECEDING
        AND CURRENT ROW
    ) AS running_salary
FROM employee_interview;
```

## Q107. Find employees who joined in the last 30 days.

```sql
SELECT *
FROM employee_interview
WHERE joining_date >=
      CURDATE() - INTERVAL 30 DAY
AND joining_date <= CURDATE();
```

## Q108. Find the Nth-highest distinct salary.

Example: fourth-highest salary.

```sql
WITH salary_ranking AS (
    SELECT DISTINCT
        salary,
        DENSE_RANK() OVER (
            ORDER BY salary DESC
        ) AS salary_rank
    FROM employee_interview
)

SELECT salary
FROM salary_ranking
WHERE salary_rank = 4;
```

## Q109. Calculate salary contribution within each department.

```sql
SELECT
    employee_name,
    department_id,
    salary,
    ROUND(
        100.0 * salary /
        NULLIF(
            SUM(salary) OVER (
                PARTITION BY department_id
            ),
            0
        ),
        2
    ) AS salary_percentage
FROM employee_interview;
```

## Q110. Find the difference between employee salary and department average salary.

```sql
SELECT
    employee_name,
    department_id,
    salary,
    ROUND(
        AVG(salary) OVER (
            PARTITION BY department_id
        ),
        2
    ) AS department_average,
    ROUND(
        salary - AVG(salary) OVER (
            PARTITION BY department_id
        ),
        2
    ) AS salary_difference
FROM employee_interview;
```

---

# 🏆 15. Practice Challenges – Solve Yourself

**Important:** These challenges intentionally do not contain answers. Solve them independently using the Olist dataset.

## Beginner Challenges

- [ ] 1. Find customers from the state of Rio de Janeiro.
- [ ] 2. Find products weighing more than 2000 grams.
- [ ] 3. Display the five cheapest order items.
- [ ] 4. Count the total number of delivered orders.
- [ ] 5. Find unique seller states.
- [ ] 6. Find customers whose city starts with the letter B.
- [ ] 7. Find orders placed in 2017.
- [ ] 8. Find products with missing category information.
- [ ] 9. Find payments greater than 1000.
- [ ] 10. Find all orders having a review score of 5.

## Intermediate Challenges

- [ ] 11. Find customers who placed more than three orders.
- [ ] 12. Find the top five products by total revenue.
- [ ] 13. Find sellers who have never sold a product.
- [ ] 14. Find the highest-selling product in each category.
- [ ] 15. Calculate total revenue by customer state.
- [ ] 16. Find orders containing more than three different products.
- [ ] 17. Calculate average order value.
- [ ] 18. Find sellers generating more than 50000 in sales.
- [ ] 19. Find products priced above their category's average transaction price.
- [ ] 20. Calculate average delivery duration by state.

## Advanced Challenges

- [ ] 21. Find the top two products by revenue in each category.
- [ ] 22. Calculate month-over-month revenue growth.
- [ ] 23. Calculate year-over-year revenue growth.
- [ ] 24. Find customers who placed two orders within 30 days.
- [ ] 25. Calculate running revenue by order date.
- [ ] 26. Calculate the three-month moving average of sales.
- [ ] 27. Calculate each state's percentage contribution to revenue.
- [ ] 28. Rank sellers based on total revenue.
- [ ] 29. Find each customer's first and most recent order.
- [ ] 30. Identify products with high sales but low average order review scores.
- [ ] 31. Find the month with the highest delivered revenue.
- [ ] 32. Calculate the percentage of late deliveries.
- [ ] 33. Identify frequently purchased product pairs.
- [ ] 34. Find customers contributing to the top 20% of customer revenue.
- [ ] 35. Perform RFM customer segmentation.
- [ ] 36. Calculate monthly customer retention rate.
- [ ] 37. Identify customers who purchased in consecutive months.
- [ ] 38. Find categories generating 80% of total revenue.
- [ ] 39. Identify sellers with declining monthly sales.
- [ ] 40. Calculate the median order value.
- [ ] 41. Identify gaps between consecutive customer purchases.
- [ ] 42. Find the longest consecutive monthly sales growth period.
- [ ] 43. Calculate average freight-to-product-price percentage.
- [ ] 44. Identify duplicate order item records.
- [ ] 45. Calculate revenue generated by first-time versus returning customers.

---

# 🔥 16. Frequently Asked SQL Interview Topics

Prepare these concepts for technical interviews.

| Topic | Important Questions |
|---|---|
| SELECT | SELECT vs DISTINCT |
| Filtering | WHERE vs HAVING |
| Aggregation | COUNT, SUM, AVG, MIN, MAX |
| Joins | INNER, LEFT, RIGHT, CROSS, SELF |
| Subqueries | Correlated vs non-correlated |
| CTE | CTE vs Subquery |
| Window Functions | ROW_NUMBER vs RANK vs DENSE_RANK |
| Ranking | Nth-highest salary |
| NULL | IS NULL vs COALESCE |
| Functions | CASE WHEN, IF, IFNULL |
| Performance | Indexes and EXPLAIN |
| Optimization | Query performance improvement |
| Customer Analytics | Retention and RFM |
| Business Analytics | Revenue, AOV and growth |
| Data Quality | Duplicate and NULL validation |
| Date Analysis | Monthly and yearly comparisons |
| Transactions | ACID properties |
| Database Design | Primary and foreign keys |
| Relationships | One-to-many and many-to-many |
| Query Design | Avoiding duplicate joins |

## Additional Conceptual Interview Questions

1. What is the difference between DELETE, TRUNCATE and DROP?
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
21. What is the difference between COUNT(*) and COUNT(column)?
22. What is the logical order of SQL query execution?
23. What is the difference between LEAD and LAG?
24. What is the difference between RANK and DENSE_RANK?
25. What is a composite index?
26. How does column order affect a composite index?
27. What is the difference between OLTP and OLAP?
28. What is a correlated subquery?
29. How can multiple joins create duplicate records?
30. How do you calculate customer retention?
31. What is customer lifetime value?
32. What is RFM analysis?
33. How do you calculate month-over-month growth?
34. How do you calculate a moving average?
35. What is the difference between ROWS and RANGE in window functions?
36. How do you calculate the median using SQL?
37. What is the difference between a temporary table and a view?
38. How do you identify orphan records?
39. What is query execution plan analysis?
40. How do you validate SQL results before publishing a business report?

---

# 📌 17. Skills Covered

- MySQL and SQL
- Relational Database Management
- Data Extraction and Transformation
- Data Filtering and Aggregation
- SQL Joins
- Self Join and Cross Join
- Subqueries
- Correlated Subqueries
- Common Table Expressions
- Window Functions
- Ranking Functions
- LEAD and LAG
- Running Totals
- Moving Averages
- Customer Segmentation
- RFM Analysis
- Customer Lifetime Value
- Customer Retention
- E-Commerce Analytics
- Sales and Revenue Analysis
- Product Performance Analysis
- Seller Performance Analysis
- Payment Analysis
- Delivery Performance
- Data Quality Validation
- Duplicate Identification
- NULL Value Handling
- Query Optimization
- Indexing
- SQL Interview Preparation
- Business Intelligence

---

# 📅 18. My SQL Learning & Practice Roadmap

| Level | Practice |
|---|---|
| Beginner | Questions 1–20 |
| Intermediate | Questions 21–46 |
| Advanced | Questions 47–60 |
| Business Analysis | Questions 61–70 |
| Customer Analytics | Questions 71–77 |
| RFM Analysis | Questions 78–80 |
| Product & Payment Analytics | Questions 81–88 |
| Data Quality & Optimization | Questions 89–98 |
| Interview Preparation | Questions 99–110 |
| Independent Practice | Challenges 1–45 |

## My Practice Goals

- [ ] Complete all 110 solved SQL examples.
- [ ] Solve all 45 independent challenges.
- [ ] Practise SQL joins and subqueries.
- [ ] Master CTEs and window functions.
- [ ] Practise customer segmentation.
- [ ] Perform RFM analysis.
- [ ] Analyse business revenue and growth.
- [ ] Practise product and payment analytics.
- [ ] Understand data quality validation.
- [ ] Improve query writing and optimization skills.
- [ ] Prepare frequently asked SQL interview questions.
- [ ] Apply SQL concepts to Power BI projects.

---

# 🚀 19. Future Enhancements

- Power BI E-Commerce Sales Dashboard
- Customer Segmentation Dashboard
- Seller Performance Dashboard
- Payment Analytics Dashboard
- Python Exploratory Data Analysis
- SQL and Python Integration
- Automated Business Reporting
- Advanced Customer Cohort Analysis
- Query Performance Comparison
- Business KPI Development

---

# 📚 Dataset Credits

**Dataset:** Brazilian E-Commerce Public Dataset by Olist

The original dataset belongs to its respective creators and publishers.

This repository is created for educational purposes, SQL practice, data analytics learning, and technical interview preparation.

Dataset availability and licensing are subject to the original publisher's terms.

---

# 👨‍💻 About Me

**Sanket Wagh**

Data Analyst | Business Intelligence | Power BI | SQL | Python | Excel

📍 Pune, Maharashtra, India

I am a Data Analyst and Business Intelligence professional with 3+ years of experience in data analytics, SQL querying, Power BI dashboard development, MIS reporting, data validation, and reporting automation.

My focus is on converting complex datasets into meaningful business insights and developing analytical solutions that support better business decisions.

## Connect With Me

- [LinkedIn](https://linkedin.com/in/sanket-wagh-953051419)
- [GitHub](https://github.com/SanketWagh03)

---

⭐ If you find this repository useful, feel free to explore, practise, and use the SQL examples for your learning and interview preparation.

**Keep Practising. Keep Learning. Keep Improving!** 🚀
