# The Complete SQL Masterclass For Data Analytics — Practice Set

## Exercise 1

1. Create a Database `Classroom`
2. Create a table named `Science_class` with the following properties
   - 3 Columns (Enrollment_no INT, Name VARCHAR, Science_Marks INT)

## Exercise 2

1. Insert the following data into `Science_class` using the INSERT INTO command

| Enrollment_no | Name   | Science_Marks |
|---------------|--------|---------------|
| 1             | Popeye | 33            |
| 2             | Olive  | 54            |
| 3             | Brutus | 98            |

2. Import data from the CSV file `Student.csv` attached in resources into `Science_class` to insert the data of the next 8 students

## Exercise 3

1. Retrieve all data from the table `Science_Class`
2. Retrieve the name of students who have scored more than 60 marks
3. Retrieve all data of students who have scored more than 35 but less than 60 marks
4. Retrieve all other students, i.e. who have scored less than or equal to 35 or more than or equal to 60

## Exercise 4

1. Update the marks of Popeye to 45
2. Delete the row containing details of the student named `Robb`
3. Rename column `Name` to `student_name`

## Exercise 5

1. Backup this database into a TAR file
2. Drop the `science_class` table
3. Restore from the backup file to get back the deleted table

**DIY** — Post your questions in the discussion forum.

## Exercise 6

1. In the database `Supermart_DB`, find the following
   - a. Get the list of all cities where the region is South or East without any duplicates using the IN statement
   - b. Get the list of all orders where the `sales` value is between 100 and 500 using the BETWEEN operator
   - c. Get the list of customers whose last name contains only 4 characters using LIKE

## Exercise 7

1. Retrieve all orders where the `discount` value is greater than zero, ordered in descending order based on the `discount` value
2. Limit the number of results in the above query to the top 10

## Exercise 8

1. Find the sum of all `sales` values
2. Find the count of the number of customers in the North region with age between 20 and 30
3. Find the average age of East region customers
4. Find the minimum and maximum aged customer from Philadelphia

## Exercise 9

1. Make a dashboard showing the following figures for each product ID
   - a) Total sales (in $), ordered by this column in descending
   - b) Total sales quantity
   - c) Number of orders
   - d) Max sales value
   - e) Min sales value
   - f) Average sales value
2. Get the list of product IDs where the quantity of product sold is greater than 10

## Exercise 10

1. Find the total sales done in every state for the `customer_20_60` and `sales_2015` tables
   - Hint: Use Joins and Group By command
2. Get data containing Product_id, product name, category, total sales value of that product and total quantity sold (use the `sales` and `product` tables)

## Exercise 11

1. Get data with all columns of the `sales` table, and customer name, customer age, product name and category in the same result set (use JOIN in a subquery)

## Exercise 12

1. Create a View which contains order_line, Product_id, sales and discount value of the first order date in the `sales` table, and name it `Daily_Billing`
2. Delete this View

## Exercise 13

1. Find the maximum length of characters in the Product name string from the `product` table
2. Retrieve product name, sub-category and category from the `product` table and an additional column named `product_details` which contains a concatenated string of product name, sub-category and category
3. Analyze the `product_id` column and take out the three parts composing the `product_id` in three different columns
4. List down comma separated product names where sub-category is either Chairs or Tables

## Exercise 14

1. You are running a lottery for your customers. Pick a list of 5 lucky customers from the `customer` table using the random function
2. Suppose you cannot charge the customer in fraction points. So, for a sales value of 1.63, you will get either 1 or 2. In such a scenario, find out
   - a) Total sales revenue if you are charging the lower integer value of sales always
   - b) Total sales revenue if you are charging the higher integer value of sales always
   - c) Total sales revenue if you are rounding off the sales always

## Exercise 15

1. Find out the current age of "Batman" who was born on "April 6, 1939" in years, months and days
2. Analyze and find out the monthly sales of sub-category Chair. Do you observe any seasonality in sales of this sub-category?

## Exercise 16

1. Find out all customers who have first name and last name of 5 characters each, and last name starts with "a/b/c/d"
2. Create a table `zipcode` and insert the below data in it

| PIN/ZIP codes |
|---------------|
| 234432        |
| 23345         |
| sdfe4         |
| 123&3         |
| 67424         |
| 7895432       |
| 12312         |

   Find out the valid zipcodes from this table (5 or 6 numeric characters)
