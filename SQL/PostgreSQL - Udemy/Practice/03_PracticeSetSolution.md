# Practice Set 03 – SQL Solutions

Start-Tech Academy

---

## Task 1 – Top 100 customers by items purchased

**Solution**

```sql
SELECT
  s.customer_id,
  c.customer_name,
  SUM(s.quantity) AS items_bought
FROM sales AS s
INNER JOIN customer AS c
  ON s.customer_id = c.customer_id
GROUP BY s.customer_id, c.customer_name
ORDER BY items_bought DESC
LIMIT 100;
```

**Notes**

- Grouping by both `customer_id` and `customer_name` keeps the query valid in strict SQL modes. Both are functionally the same key.
- Customers with no sales do not appear, because the join is an `INNER JOIN`.

---

## Task 2 – Top two brands in Men's Shoes

**Solution**

```sql
SELECT
  p.brand_name,
  SUM(s.quantity) AS total_items_sold
FROM products AS p
INNER JOIN sales AS s
  ON p.product_id = s.product_id
WHERE p.sub_category = 'Men/Shoes'
GROUP BY p.brand_name
ORDER BY total_items_sold DESC
LIMIT 2;
```

**Notes**

- The slide's solution uses curly quotes (`‘Men/Shoes'`), which will fail in SQL. Use straight quotes `'Men/Shoes'`.
- If the stored value differs in case or spacing (for example `Men/shoes` or `Men / Shoes`), match it exactly, as the hint says.

---

## Task 3 – Top 5 white Men's Shoes sold in California

**Solution**

```sql
SELECT
  p.product_name,
  MAX(p.brand_name)     AS brand_name,
  MAX(p.color)          AS color,
  MAX(c.state)          AS state,
  MAX(p.sub_category)   AS sub_category,
  SUM(s.quantity)       AS total_products_sold
FROM products AS p
JOIN sales AS s
  ON p.product_id = s.product_id
JOIN customer AS c
  ON s.customer_id = c.customer_id
WHERE p.color = 'White'
  AND c.state = 'California'
  AND p.sub_category = 'Men/Shoes'
GROUP BY p.product_name
ORDER BY total_products_sold DESC
LIMIT 5;
```

**Notes**

- `MAX()` on brand, color, state and sub_category is only there so those columns can appear in the output without being in `GROUP BY`. Within one product name they should hold a single value. If one product name maps to more than one brand or color, group by `product_id` as well.
- The filters are in `WHERE`, so they apply before the aggregation.
