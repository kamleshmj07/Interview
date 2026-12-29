# Practice Set 02 – SQL Questions and Hints

Start-Tech Academy

Tables referenced in this set:

- `customer` – customer_id, customer_name, city, state, joining_date, email_marketing
- `sales` – order_date, payment_mode, delivery_mode, sales_agent, sales, profit, percent_discount, delivery_rating (and the other order columns in the table)

---

## Task 1 – California "Welcome Offer" customers

**Business scenario**
The CRM team is running a California-only "Welcome Offer" campaign. They need the latest 50 customers in California who agreed to receive marketing emails, so the local team can start outreach.

**Question**
Give us the 50 most recent California customers who opted into email marketing.

**Hints**

1. Identify the table and columns needed.
2. Look at a snapshot of the table.
3. Filter by `state = 'California'` and `email_marketing = TRUE` (or `'YES'` if the column is stored as text).
4. Sort newest first with `ORDER BY joining_date DESC`.
5. Use `LIMIT 50`.
6. Add a secondary tiebreaker (for example `customer_id`) so the ordering is stable.

---

## Task 2 – Sales summary by payment method

**Business scenario**
Finance and Growth want to see which payment methods are used most and whether they drive revenue and profit.

**Question**
Summarize orders, total sales, and total profit by payment method.

**Hints**

1. Identify the table and columns needed.
2. Look at a snapshot of the table.
3. Aggregate on `payment_mode`.
4. `COUNT(*)` gives the number of orders; `SUM(sales)` and `SUM(profit)` give the totals.
5. No sort is specified. Sorting by number of orders is a sensible choice.

---

## Task 3 – Agent leaderboard for Two-day Delivery card orders (2021)

**Business scenario**
Ops wants a leaderboard of sales agents for Two-day Delivery orders paid by card in 2021. Only agents with enough volume and positive total profit should appear.

**Question**
Show agents handling Two-day + card orders in 2021, but only those with at least 2 orders and positive total profit, sorted by profit.

**Hints**

1. Identify the table and columns needed.
2. Look at a snapshot of the table.
3. Filter on the date: `order_date >= '2021-01-01' AND order_date < '2022-01-01'`.
4. Card filter: `payment_mode IN ('Debit Card', 'Credit card')`.
5. Group by `sales_agent`. Use `HAVING` for `COUNT(*) >= 2` and `SUM(profit) > 0`.
6. Sort by `SUM(profit) DESC`, and optionally add `COUNT(*) DESC`.
