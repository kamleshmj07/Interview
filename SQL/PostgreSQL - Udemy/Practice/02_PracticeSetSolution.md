# Practice Set 02 – SQL Solutions

Start-Tech Academy

---

## Task 1 – California "Welcome Offer" customers

**Solution**

```sql
SELECT
  customer_id,
  customer_name,
  city,
  state,
  joining_date
FROM customer
WHERE state = 'California'
  AND email_marketing = 'YES'
ORDER BY joining_date DESC, customer_id
LIMIT 50;
```

**Notes**

- If `email_marketing` is a boolean column, use `email_marketing = TRUE` instead of `'YES'`.
- The `customer_id` tiebreaker keeps the 50 rows stable when several customers joined on the same date.

---

## Task 2 – Sales summary by payment method

**Solution**

```sql
SELECT
  payment_mode,
  COUNT(*)     AS order_count,
  SUM(sales)   AS total_sales,
  SUM(profit)  AS total_profit
FROM sales
GROUP BY payment_mode
ORDER BY order_count DESC;
```

**Notes**

- `COUNT(*)` counts orders per payment method.
- Sorting by `order_count` is a choice, because the question does not specify a sort order.

---

## Task 3 – Agent leaderboard for Two-day Delivery card orders (2021)

**Solution**

```sql
SELECT
  sales_agent,
  COUNT(*)              AS order_count,
  SUM(sales)            AS total_sales,
  SUM(profit)           AS total_profit,
  AVG(percent_discount) AS avg_discount,
  AVG(delivery_rating)  AS avg_rating
FROM sales
WHERE order_date >= DATE '2021-01-01'
  AND order_date <  DATE '2022-01-01'
  AND delivery_mode = 'Two-day Delivery'
  AND payment_mode IN ('Debit Card', 'Credit card')
GROUP BY sales_agent
HAVING COUNT(*) >= 2
   AND SUM(profit) > 0
ORDER BY total_profit DESC, order_count DESC;
```

**Notes**

- The date filter uses a half-open range (`>= 2021-01-01` and `< 2022-01-01`), so it covers all of 2021 without including 2022.
- The filters go in `WHERE`, and the group-level conditions (`COUNT(*)`, `SUM(profit)`) go in `HAVING`.
- `avg_discount` and `avg_rating` are extra columns beyond what the question asks for. Drop them if only the orders, sales and profit are needed.
