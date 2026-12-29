# The Complete SQL Masterclass For Data Analytics — Practice Set Solutions

## Exercise 1

```sql
create table science_class
(Enrollment_no INT, Name VARCHAR, Science_Marks INT);
```

## Exercise 2

```sql
insert into science_class values (1,'Popeye',33);
insert into science_class values (2,'Olive',54);
insert into science_class values (3,'Brutus',98);

COPY science_class FROM 'address/student.csv' CSV HEADER;
```

## Exercise 3

```sql
select * from science_class;

select name from science_class where science_marks>60;

select * from science_class where science_marks between 35 and 60;

select * from science_class where science_marks not between 35 and 60;
```

## Exercise 4

```sql
UPDATE science_class
SET science_marks = 45
WHERE name = 'Popeye';

delete from science_class WHERE name = 'Robb';

alter table science_class rename column name to student_name;
```

## Exercise 5

Solution not provided in the source (DIY).

## Exercise 6

```sql
select distinct city from customer where region in ('South','East');

select * from sales where sales between 100 and 500;

select * from customer where customer_name like '% ____';
```

## Exercise 7

```sql
select * from sales where discount > 0 order by discount desc;

select * from sales where discount > 0 order by discount desc limit 10;
```

## Exercise 8

```sql
select sum(sales) from sales; --2297200.86

select count(*) from customer where age between 20 and 30; --150

select avg(age) from customer where region = 'East'; --44.33

select min(age) as min_age, max(age) as max_age from customer
where city = 'Philadelphia'; --18,70
```

## Exercise 9

```sql
select product_id, sum(sales) as Total_sales, sum(quantity) as total_quantity,
count(order_id) as total_order, min(sales) as min_sales, max(sales) as max_sales,
avg(sales) as avg_sales from sales group by product_id order by total_sales desc;

select product_id, sum(quantity) as total_quantity from sales group by product_id
having sum(quantity) > 10;
```

## Exercise 10

```sql
select b.state, sum(sales) as total_sales
from sales_2015 as a left join customer_20_60 as b
on a.customer_id = b.customer_id
group by b.state;

select a.*, sum(b.sales) as total_sales, sum(quantity) as total_quantity
from product as a left join sales as b
on a.product_id = b.product_id
group by a.product_id;
```

## Exercise 11

```sql
select c.customer_name, c.age, sp.* from
customer as c
right join (select s.*, p.product_name, p.category
            from sales as s
            left join product as p
            on s.product_id = p.product_id) as sp
on c.customer_id = sp.customer_id;
```

## Exercise 12

```sql
create view Daily_Billing as select order_line, product_id, sales, discount
from sales where order_date in (select max(order_date) from sales);

drop view Daily_Billing;
```

## Exercise 13

```sql
select max(length(product_name)) from product;

select product_name, sub_category, category, (product_name||' , '||sub_category||' , '||category) as product_details from product;

select product_id, substring(product_id for 3) as category_short, substring(product_id from 5 for 2) as sub_short, substring(product_id from 8) as id from product;

select string_agg(product_name,', ') from product where sub_category in ('Chairs','Tables');
```

## Exercise 14

```sql
select customer_id, random() as rand_n from customer order by rand_n limit 5;

select sum(ceil(sales)) as higher_int_sales, sum(floor(sales)) as lower_int_sales,
sum(round(sales)) as round_int_sales from sales;
```

## Exercise 15

```sql
select age(current_date,'1939-04-06');

select extract(month from order_date) as month_n, sum(sales) as total_sales from sales
where product_id in (select product_id from product where sub_category = 'Chairs')
group by month_n
order by month_n;
```

## Exercise 16

```sql
select * from customer where customer_name ~* '^[a-z]{5}\s(a|b|c|d)[a-z]{4}$';

create table zipcode (zip varchar);
insert into zipcode values ('234432');
insert into zipcode values ('23345');
insert into zipcode values ('sdfe4');
insert into zipcode values ('123&3');
insert into zipcode values ('67424');
insert into zipcode values ('7895432');
insert into zipcode values ('12312');

select * from zipcode where zip ~* '^[0-9]{5,6}$';
```
