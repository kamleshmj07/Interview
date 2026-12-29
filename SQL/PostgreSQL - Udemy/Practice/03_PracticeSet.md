# Practice Set 03 – SQL Questions and Hints

Start-Tech Academy

Tables referenced in this set:

- `customer` – customer_id, customer_name, state (and the other customer columns)
- `products` – product_id, product_name, brand_name, color, sub_category
- `sales` – customer_id, product_id, quantity (and the other order columns in the table)

---

## Task 1 – Top 100 customers by items purchased

**Business scenario**
Loyal, high-frequency buyers are the backbone of revenue and word-of-mouth growth. Leadership wants to identify the 100 customers who have purchased the most items across all time, so the CRM team can reward them with perks, early access, and referral incentives.

**Question**
Find the top 100 customers by total items purchased so we can create a high-value loyalty segment for rewards and advocacy.

**Hints**

1. You need sales volume per customer: `SUM(quantity)`.
2. Customer names live in the `customer` table and quantities live in `sales`. Join them on `customer_id`.
3. Group at the customer level.
4. Sort by items purchased (DESC) and use `LIMIT 100`.

---

## Task 2 – Top two brands in Men's Shoes

**Business scenario**
The company is exploring a co-branded launch in Men's Shoes. Marketing needs to know which two brands sell the most units in that sub-category, to prioritize partnership outreach and negotiate placement.

**Question**
Within Men's Shoes, tell us the top two brands by quantity sold so we can target them for a co-branded product.

**Hints**

1. Products carry `brand_name` and `sub_category`. Sales carry `quantity`. Join `products` and `sales` on `product_id`.
2. Filter to the Men/Shoes sub-category. Watch the exact case and spacing in your data.
3. Aggregate `SUM(quantity)` by `brand_name`.
4. Order by total units sold (DESC) and use `LIMIT 2`.

---

## Task 3 – Top 5 white Men's Shoes sold in California

**Business scenario**
To boost conversions with a personalized offer, marketing wants to email California customers who searched for white Men's Shoes but did not buy. The email should showcase the five best-selling white Men's Shoes in California (by quantity sold), so the recommendations feel relevant and high-intent.

**Question**
List the top 5 products (by units sold) that are white and in Men's Shoes, sold in California. Show: product name, brand, color, state, sub-category, and total products sold.

**Hints**

1. Use all three tables:
   - `products` for product attributes (name, brand, color, sub_category)
   - `sales` for quantities sold
   - `customer` for where the buyer lives (state filter)
2. Filters:
   - `p.color = 'White'`
   - `p.sub_category = 'Men/Shoes'`
   - `c.state = 'California'`
3. Join keys:
   - `sales.product_id = products.product_id`
   - `sales.customer_id = customer.customer_id`
4. Aggregate: `SUM(s.quantity)` gives the total sold per product.
5. Group by a product identifier such as `product_name`.
6. Order by total sold (DESC) and use `LIMIT 5`.
7. The query uses `MAX()` on the non-grouped fields (brand, color, state, sub_category).
