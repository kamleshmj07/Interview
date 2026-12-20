# SQL Senior Developer Master Interview Guide

Examples use **SQL Server (T-SQL)**.

See also: [Normalization.md](Normalization.md), [SQL_Practice_Problems.md](SQL_Practice_Problems.md).

## Contents

### Theory Questions

- [1. What is the difference between DBMS, RDBMS, and NoSQL?](#1-what-is-the-difference-between-dbms-rdbms-and-nosql)
- [2. What is the SQL Order of Execution?](#2-what-is-the-sql-order-of-execution)
- [3. Normalization (1NF to BCNF) & Trade-offs](#3-normalization-1nf-to-bcnf--trade-offs)
- [4. ACID vs BASE Properties](#4-acid-vs-base-properties)
- [5. Clustered vs Non-Clustered Indexes](#5-clustered-vs-non-clustered-indexes)
- [6. Composite Indexes & Left-Prefix Rule](#6-composite-indexes--left-prefix-rule)
- [7. What is a Covering Index?](#7-what-is-a-covering-index)
- [8. Index Scans vs Index Seeks](#8-index-scans-vs-index-seeks)
- [9. Database Sharding vs Partitioning](#9-database-sharding-vs-partitioning)
- [10. Materialized Views vs Standard Views](#10-materialized-views-vs-standard-views)
- [11. Stored Procedures vs Functions](#11-stored-procedures-vs-functions)
- [12. Deadlocks and Prevention](#12-deadlocks-and-prevention)
- [13. Isolation Levels (Read Uncommitted to Serializable)](#13-isolation-levels-read-uncommitted-to-serializable)
- [14. Optimistic vs Pessimistic Locking](#14-optimistic-vs-pessimistic-locking)
- [15. Triggers: Pros and Cons](#15-triggers-pros-and-cons)
- [16. CTEs (Recursive vs Non-recursive)](#16-ctes-recursive-vs-non-recursive)
- [17. Window Functions vs Group By](#17-window-functions-vs-group-by)
- [18. Cursor Performance Issues](#18-cursor-performance-issues)
- [19. SQL Injection & Prevention](#19-sql-injection--prevention)
- [20. Explain Plan Analysis](#20-explain-plan-analysis)
- [21. N+1 Query Problem](#21-n1-query-problem)
- [22. Temporary Tables vs Table Variables vs CTEs](#22-temporary-tables-vs-table-variables-vs-ctes)
- [23. Cross Apply vs Outer Apply](#23-cross-apply-vs-outer-apply)
- [24. Data Warehousing: Star vs Snowflake Schema](#24-data-warehousing-star-vs-snowflake-schema)
- [25. OLTP vs OLAP](#25-oltp-vs-olap)
- [26. Constraints and Business Logic](#26-constraints-and-business-logic)
- [27. Horizontal vs Vertical Scaling](#27-horizontal-vs-vertical-scaling)
- [28. Soft Deletes vs Hard Deletes](#28-soft-deletes-vs-hard-deletes)
- [29. Database Migrations & Versioning](#29-database-migrations--versioning)
- [30. CAP Theorem in Databases](#30-cap-theorem-in-databases)
- [31. How is Exception Handling performed in SQL Server?](#31-how-is-exception-handling-performed-in-sql-server)
- [32. What is Collation?](#32-what-is-collation)
- [33. Composite Key vs. Surrogate Key](#33-composite-key-vs-surrogate-key)
- [34. What is the difference between NVarchar and Varchar?](#34-what-is-the-difference-between-nvarchar-and-varchar)
- [35. Can we update a View?](#35-can-we-update-a-view)
- [36. COMMIT and ROLLBACK (Transactions)](#36-commit-and-rollback-transactions)
- [37. What are the types of joins?](#37-what-are-the-types-of-joins)
- [38. UNION vs JOIN](#38-union-vs-join)
- [39. Primary Key, Unique Key, Candidate Key and Foreign Key](#39-primary-key-unique-key-candidate-key-and-foreign-key)
- [40. What types of constraints are there?](#40-what-types-of-constraints-are-there)
- [41. What are the different types of SQL statements?](#41-what-are-the-different-types-of-sql-statements)
- [42. System Variables in SQL Server](#42-system-variables-in-sql-server)
- [43. Syntax: Stored Procedure, Function, Trigger and View](#43-syntax-stored-procedure-function-trigger-and-view)
- [44. Replication in SQL Server](#44-replication-in-sql-server)
- [45. New Features in SQL Server](#45-new-features-in-sql-server)
- [46. SQL vs NoSQL: when do you use which?](#46-sql-vs-nosql-when-do-you-use-which)
- [47. How do you copy a very large table into another table?](#47-how-do-you-copy-a-very-large-table-into-another-table)

### Practical Questions

- [1. The "Second Highest" Salary Trick](#1-the-second-highest-salary-trick)
- [2. Conditional Aggregation (Pivot Simulation)](#2-conditional-aggregation-pivot-simulation)
- [3. Grouping Sets (Rollup)](#3-grouping-sets-rollup)
- [4. Filtering on Aggregates (Having)](#4-filtering-on-aggregates-having)
- [5. Count Distinct Logic](#5-count-distinct-logic)
- [6. The "Missing Data" Aggregate](#6-the-missing-data-aggregate)
- [7. ROW_NUMBER vs RANK vs DENSE_RANK](#7-row_number-vs-rank-vs-dense_rank)
- [8. Top N per Category (Partition By)](#8-top-n-per-category-partition-by)
- [9. How to Delete Duplicate Rows? (Method Comparison)](#9-how-to-delete-duplicate-rows-method-comparison)
- [10. Running Totals (Cumulative Sum)](#10-running-totals-cumulative-sum)
- [11. Lead and Lag (Month-over-Month)](#11-lead-and-lag-month-over-month)
- [12. Percentile Calculation (NTILE)](#12-percentile-calculation-ntile)
- [13. First/Last Value Functions](#13-firstlast-value-functions)
- [14. Moving Averages (Window Frame)](#14-moving-averages-window-frame)
- [15. Pivot: Occupations Problem (Dynamic Rows)](#15-pivot-occupations-problem-dynamic-rows)
- [15.1. Basic Pivot (Rows to Columns)](#151-basic-pivot-rows-to-columns)
- [16. Unpivoting (Columns to Rows)](#16-unpivoting-columns-to-rows)
- [17. Percentage of Total (Partition By)](#17-percentage-of-total-partition-by)
- [18. Finding Consecutive Days (Gaps and Islands)](#18-finding-consecutive-days-gaps-and-islands)
- [19. Partition by Multiple Columns](#19-partition-by-multiple-columns)
- [20. Difference between ROWS and RANGE](#20-difference-between-rows-and-range)
- [21. Email Masking (String Manipulation)](#21-email-masking-string-manipulation)
- [22. Finding the Last Day of Month](#22-finding-the-last-day-of-month)
- [23. Handling NULLs in Comparisons](#23-handling-nulls-in-comparisons)
- [24. Recursive CTE for Dates](#24-recursive-cte-for-dates)
- [25. Handling Delimited Strings (String Splitting)](#25-handling-delimited-strings-string-splitting)
- [26. Finding the Mode (Common Record)](#26-finding-the-mode-common-record)
- [27. The Anti-Join (EXISTS vs IN)](#27-the-anti-join-exists-vs-in)
- [28. Business Days Calculation Logic](#28-business-days-calculation-logic)
- [29. Update from Join](#29-update-from-join)
- [30. Query Refactoring (SARGability)](#30-query-refactoring-sargability)

[Part 3: SQL Tuning & Performance](#part-3-sql-tuning--performance)

---

## Part 1: SQL Theory

### 1. What is the difference between DBMS, RDBMS, and NoSQL?

**Answer:**
- DBMS is a general system for data storage.
- RDBMS (Relational) uses structured tables with fixed schemas and SQL (e.g., PostgreSQL, SQL Server).
- NoSQL (Non-relational) offers flexible schemas (Document, Key-Value, Graph) and scales horizontally more easily (e.g., MongoDB, Cassandra).

### 2. What is the SQL Order of Execution?

**Answer:** The logical order is as below:
1. `FROM/JOIN`
2. `WHERE`
3. `GROUP BY`
4. `HAVING`
5. `SELECT`
6. `DISTINCT`
7. `ORDER BY`
8. `LIMIT/OFFSET`

### 3. Normalization (1NF to BCNF) & Trade-offs
*Asked at: Deloitte, Rave Technologies*

**Answer:** Normalization reduces redundancy.
- 1NF (Atomicity)
- 2NF (No partial dependencies)
- 3NF (No transitive dependencies)
- BCNF (Stronger 3NF).

Why it matters: no insert, update or delete anomalies. Full walkthrough with examples: [Normalization.md](Normalization.md).

**Senior Note:** Over-normalization can lead to "Join Hell." Strategic Denormalization is often used in read-heavy systems to improve performance.

### 4. ACID vs BASE Properties
*Asked at: Rave Technologies*

**Answer:**
- **ACID** (Atomicity, Consistency, Isolation, Durability) ensures strict reliability, common in RDBMS.
- **BASE** (Basically Available, Soft state, Eventual consistency) is used in NoSQL systems like Cassandra to achieve massive high availability.

### 5. Clustered vs Non-Clustered Indexes
*Asked at: Deloitte, Rave Technologies*

**Answer:**
- An **index** is a balanced tree (B-tree) structure that lets the engine find rows without reading the whole table. It speeds up reads but slows down writes and takes space.
- A **Clustered Index** stores the table rows themselves in its leaf level, ordered by the key (only one per table).
- A **Non-Clustered Index** is a separate structure (like a book index) whose leaf level holds the key and a pointer to the row (multiple allowed).
- Example: clustered on `EmployeeID` finds the full row directly; non-clustered on `Email` finds the `EmployeeID`, then looks up the row.

### 6. Composite Indexes & Left-Prefix Rule

**Answer:** A composite index is on multiple columns. The "Left-Prefix Rule" means the index is only effective if the query filters include the _first_ column in the index. An index on `(Lastname, Firstname)` helps queries on `Lastname` but not on `Firstname` alone.

### 7. What is a Covering Index?

**Answer:** An index that contains all the columns required by a query (in the `SELECT`, `JOIN`, and `WHERE` clauses). This allows the engine to return results solely from the index without a "Key Lookup" to the actual table.

### 8. Index Scans vs Index Seeks

**Answer:**
- An **Index Seek** is efficient; the engine navigates the B-tree to find specific rows.
- An **Index Scan** is less efficient; the engine reads the entire index structure because it cannot pinpoint the exact location.

### 9. Database Sharding vs Partitioning

**Answer:** **Partitioning** (Vertical/Horizontal) happens within a single database instance (e.g., splitting a table by Year). **Sharding** distributes data across multiple independent physical machines.

### 10. Materialized Views vs Standard Views

**Answer:** A Standard View is just a saved query. A **Materialized View** physically stores the result on disk and must be refreshed. It is used in OLAP to speed up massive aggregations.

### 11. Stored Procedures vs Functions
*Asked at: Visible Alpha*

**Answer:**

| Stored procedure | Function |
|---|---|
| Returning a value is optional | Must return a value (scalar or table) |
| Input and output parameters | Input parameters only |
| Can run `SELECT` and DML | Cannot modify permanent tables |
| Cannot be used inside a `SELECT` | Can be used inside a `SELECT` |
| Can call functions | Cannot call procedures |
| Can use transactions and `TRY...CATCH` | Cannot |

Syntax for both: see [question 43](#43-syntax-stored-procedure-function-trigger-and-view).

### 12. Deadlocks and Prevention

**Answer:** A deadlock occurs when two transactions hold locks and wait for each other. Prevention includes accessing tables in the same order across the app, keeping transactions short, indexing well so fewer rows are locked, and using row versioning (`READ_COMMITTED_SNAPSHOT`). SQL Server kills one transaction (error 1205), so the app should retry it.

**Senior Note:** `NOLOCK` is not a real fix: it allows dirty reads, and can skip or double-read rows.

### 13. Isolation Levels (Read Uncommitted to Serializable)

**Answer:**

- **Read Uncommitted:** Allows dirty reads.
- **Read Committed:** Prevents dirty reads (Default).
- **Repeatable Read:** Prevents non-repeatable reads.
- **Serializable:** Prevents phantom reads (highest locking).
- **Snapshot** (SQL Server): readers see a consistent version of the data and do not block writers.

### 14. Optimistic vs Pessimistic Locking

**Answer:** **Pessimistic** locks data the moment it's read. **Optimistic** checks for changes only at commit time (usually via a `Version` or `RowVersion` column). Optimistic is better for high-concurrency web apps.

### 15. Triggers: Pros and Cons

**Answer:** A trigger is a special stored procedure that runs automatically on an event (`INSERT`, `UPDATE`, `DELETE`).

**Pros:** Automated auditing, complex integrity. **Cons:** They are "hidden" logic that can cause performance overhead and side effects that are difficult to debug in a large codebase.

### 16. CTEs (Recursive vs Non-recursive)

**Answer:** CTEs improve readability. Recursive CTEs are essential for querying hierarchical data, such as an Organization Chart or a folder structure.

### 17. Window Functions vs Group By

**Answer:** `GROUP BY` collapses rows into a single summary. Window functions (`OVER`) perform calculations across a set of rows while keeping the individual row data intact.

### 18. Cursor Performance Issues

**Answer:** Cursors are "row-by-row" (procedural). SQL is optimized for "set-based" operations. Cursors use significant memory and should be the last resort after trying JOINs or CTEs.

### 19. SQL Injection & Prevention

**Answer:** It involves injecting malicious SQL code via user input. Prevention: Use **Parameterized Queries/Prepared Statements**, and never use string concatenation for building queries.

### 20. Explain Plan Analysis

**Answer:** It is a roadmap showing how the DB engine executes a query. Seniors look for "Table Scans" (bad) versus "Index Seeks" (good) on large tables, missing indexes, key lookups, and big gaps between estimated and actual rows. (A hash join is not bad in itself; it suits large, unsorted inputs.)

### 21. N+1 Query Problem

**Answer:** Occurs when an ORM (like Hibernate or Entity Framework) fetches a list of 100 items and then executes 100 separate queries to get details for each. Solved by using `JOIN` or Eager Loading.

### 22. Temporary Tables vs Table Variables vs CTEs

**Answer:**
- **Temp Tables (#T):** In `tempdb`, support indexes, best for large data.
- **Table Variables (@T):** Also stored in `tempdb` (not purely in memory). Only constraints or inline indexes, and no column statistics; best for small sets.
- **CTEs:** Non-persistent, purely for query structure.

### 23. Cross Apply vs Outer Apply

**Answer:** These are used to join a table to a table-valued function or subquery that requires a column from the outer table as an input. `CROSS APPLY` is like `INNER JOIN`; `OUTER APPLY` is like `LEFT JOIN`.

### 24. Data Warehousing: Star vs Snowflake Schema

**Answer:** **Star:** A central Fact table with denormalized Dimension tables (optimized for speed). **Snowflake:** Dimensions are normalized (optimized for storage).

Diagram and details: [Data Engineering - Basic Concepts](../Data%20Engineering/Data%20Engineering%20-%20Basic%20Concepts.md#6-star-schema-vs-snowflake-schema)

### 25. OLTP vs OLAP

**Answer:** **OLTP** is for real-time transactions (Insert/Update). **OLAP** is for historical data analysis (Complex SELECTs).

### 26. Constraints and Business Logic

**Answer:** Senior developers argue for placing critical integrity logic (`FK`, `CHECK`, `NOT NULL`) in the DB to ensure data safety, even if the application code has bugs.

### 27. Horizontal vs Vertical Scaling

**Answer:** **Vertical:** Adding more RAM/CPU to one machine. **Horizontal:** Adding more machines (Read Replicas or Sharding).

### 28. Soft Deletes vs Hard Deletes

**Answer:** **Hard Delete:** `DELETE FROM...`. **Soft Delete:** `UPDATE SET IsDeleted = 1`. Soft deletes are safer for auditing but require all queries to include `WHERE IsDeleted = 0`.

### 29. Database Migrations & Versioning

**Answer:** Using tools like Flyway or Liquibase to treat database schema changes like code, allowing for version control and automated deployments.

### 30. CAP Theorem in Databases

**Answer:** When a network partition happens, a distributed system must choose between consistency and availability. The three properties are **Consistency, Availability, and Partition Tolerance**. Traditional RDBMS clusters usually sacrifice Availability in the face of a network partition to ensure strict Consistency.

### 31. How is Exception Handling performed in SQL Server?
*Asked at: Rave Technologies*

**Answer:** SQL Server uses the `BEGIN TRY...END TRY` and `BEGIN CATCH...END CATCH` blocks.

- **TRY block:** Contains the code that might fail.
- **CATCH block:** Contains the logic to handle the error (e.g., logging or rolling back a transaction).

**Senior Note:** Within the CATCH block, functions like `ERROR_NUMBER()`, `ERROR_MESSAGE()`, and `ERROR_SEVERITY()` are used to diagnose the issue.

### 32. What is Collation?

**Answer:** Collation refers to a set of rules that determine how data is sorted and compared. This includes rules for case sensitivity (`_CS` vs `_CI`) and accent sensitivity (`_AS` vs `_AI`).

**Senior Note:** Incorrect collation settings can lead to "Collation Mismatch" errors when joining tables from different databases.

### 33. Composite Key vs. Surrogate Key

**Answer:**
- **Composite Key:** A primary key made up of two or more columns to ensure uniqueness (e.g., `OrderID` + `ProductID`).
- **Surrogate Key:** An artificially generated unique identifier (like an `IDENTITY` or `UUID`) that has no business meaning but serves as a primary key.

### 34. What is the difference between NVarchar and Varchar?

**Answer:** `Varchar` stores non-Unicode text in the collation's code page (usually 1 byte per char); `NVarchar` stores Unicode (usually 2 bytes per char). Use `NVarchar` for internationalization support, with the `N` prefix on literals: `N'नमस्ते'`. Since SQL Server 2019, `Varchar` can also hold Unicode with a UTF-8 collation.

### 35. Can we update a View?

**Answer:** Yes, if the change touches columns of only **one** base table (the view itself may join several) and those columns are not derived from aggregates, `DISTINCT`, `GROUP BY` or `UNION`. Otherwise use an `INSTEAD OF` trigger.

A view is a saved query that shows a subset of one or more tables. It can simplify queries and restrict access to columns.

### 36. COMMIT and ROLLBACK (Transactions)
*Asked at: Rave Technologies*

**Answer:** A transaction groups statements into one unit of work: all succeed or none do. `COMMIT` makes the changes permanent; `ROLLBACK` undoes them. `SAVE TRANSACTION` sets a point to roll back to.

```sql
BEGIN TRY
    BEGIN TRANSACTION;
    UPDATE Accounts SET Balance = Balance - 100 WHERE AccountID = 1;
    UPDATE Accounts SET Balance = Balance + 100 WHERE AccountID = 2;
    COMMIT TRANSACTION;
END TRY
BEGIN CATCH
    IF @@TRANCOUNT > 0 ROLLBACK TRANSACTION;
    THROW;
END CATCH;
```

### 37. What are the types of joins?
*Asked at: Deloitte*

**Answer:** A join combines rows from two or more tables based on a related column.

| Join | Returns |
|---|---|
| `INNER` | Only matching rows (an equi join uses `=`) |
| `LEFT OUTER` | All left rows, plus matches from the right (`NULL` if none) |
| `RIGHT OUTER` | All right rows, plus matches from the left |
| `FULL OUTER` | All rows from both sides |
| `CROSS` | Every combination (Cartesian product) |
| Self join | A table joined to itself, e.g. employee to manager |

```sql
SELECT E.Name, M.Name AS Manager
FROM Employees E
LEFT JOIN Employees M ON E.ManagerID = M.EmployeeID;
```

A **natural join** matches on all columns with the same name; SQL Server does not support it.

### 38. UNION vs JOIN

**Answer:**
- `UNION` stacks **rows** of two result sets with the same number of columns and compatible types. It removes duplicates; `UNION ALL` keeps them and is faster.
- `JOIN` combines **columns** of related tables side by side.

### 39. Primary Key, Unique Key, Candidate Key and Foreign Key
*Candidate key asked at: Rave Technologies*

**Answer:**
- **Candidate key:** any minimal column set that uniquely identifies a row. A table can have several; one becomes the primary key and the rest are **alternate keys**.
- **Primary key:** unique and not null, one per table. Creates a clustered index by default.
- **Unique key:** unique, many per table. Creates a non-clustered index by default. SQL Server allows **one** `NULL`.
- **Foreign key:** references a primary or unique key in another table and enforces referential integrity.

### 40. What types of constraints are there?
*Asked at: Rave Technologies*

**Answer:** `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`, `CHECK` and `DEFAULT`. (An index is not a constraint, although primary and unique keys create one.)

```sql
CREATE TABLE Orders (
    OrderID    INT IDENTITY PRIMARY KEY,
    CustomerID INT NOT NULL FOREIGN KEY REFERENCES Customers(ID),
    OrderNo    VARCHAR(20) NOT NULL UNIQUE,
    Quantity   INT NOT NULL CHECK (Quantity > 0),
    CreatedAt  DATETIME2 NOT NULL DEFAULT SYSDATETIME()
);
```

### 41. What are the different types of SQL statements?

**Answer:**

| Type | Purpose | Commands |
|---|---|---|
| **DDL** (Definition) | Structure | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` |
| **DML** (Manipulation) | Data | `INSERT`, `UPDATE`, `DELETE`, `MERGE` |
| **DQL** (Query) | Reading; often counted as DML | `SELECT` |
| **DCL** (Control) | Permissions | `GRANT`, `REVOKE`, `DENY` |
| **TCL** (Transaction) | Transactions | `COMMIT`, `ROLLBACK`, `SAVE TRANSACTION` |

### 42. System Variables in SQL Server
*Asked at: Rave Technologies*

**Answer:** Built-in functions starting with `@@`:
- `@@ROWCOUNT`: rows affected by the last statement.
- `@@ERROR`: error number of the last statement (0 = success).
- `@@TRANCOUNT`: number of open transactions.
- `@@IDENTITY`: last identity value in the session, including ones created by triggers. Prefer `SCOPE_IDENTITY()`, which covers only the current scope.
- `@@SERVERNAME`, `@@VERSION`, `@@SPID` (session ID), `@@FETCH_STATUS` (cursors).

### 43. Syntax: Stored Procedure, Function, Trigger and View

**Answer:**

```sql
CREATE PROCEDURE GetEmployeesByDept @DeptID INT, @Total INT OUTPUT
AS
BEGIN
    SET NOCOUNT ON;
    SELECT @Total = COUNT(*) FROM Employees WHERE DeptID = @DeptID;
    SELECT Name, Salary FROM Employees WHERE DeptID = @DeptID;
END;
```

```sql
CREATE FUNCTION dbo.AnnualSalary (@Monthly DECIMAL(10,2))
RETURNS DECIMAL(12,2)
AS
BEGIN
    RETURN @Monthly * 12;
END;
```

```sql
CREATE TRIGGER trg_SalaryAudit ON Employees
AFTER UPDATE
AS
BEGIN
    INSERT INTO SalaryAudit (EmployeeID, OldSalary, NewSalary)
    SELECT D.EmployeeID, D.Salary, I.Salary
    FROM deleted D
    JOIN inserted I ON I.EmployeeID = D.EmployeeID
    WHERE D.Salary <> I.Salary;
END;
```

```sql
CREATE VIEW HighEarners AS
SELECT Name, Salary FROM Employees WHERE Salary > 100000;
```

- Functions are either **scalar** (return one value) or **table-valued**. `SUM`, `COUNT`, etc. are built-in **aggregate** functions.
- Triggers fire once per **statement**, not per row, so always handle multiple rows in `inserted` / `deleted`.

### 44. Replication in SQL Server
*Asked at: Rave Technologies*

**Answer:** Copies and distributes data from a **publisher**, through a **distributor**, to **subscribers**.
- **Snapshot:** copies the full data set at a point in time. For small or rarely changing data.
- **Transactional:** sends changes in near real time. For reporting servers.
- **Merge:** both sides can change data, and conflicts are resolved. For mobile or offline apps.
- **Peer-to-peer:** transactional replication between several writable nodes.

For high availability, **Always On availability groups** are the usual choice, not replication.

### 45. New Features in SQL Server
*Asked at: Rave Technologies (noted as "SQL 2015"; no such version exists, so 2014 or 2016 was probably meant)*

**Answer:**
- **2014:** In-Memory OLTP, updatable clustered columnstore indexes, new cardinality estimator.
- **2016:** Query Store, temporal tables, JSON support, Always Encrypted, row-level security, dynamic data masking, `STRING_SPLIT`, `DROP IF EXISTS`.
- **2017 and later:** Linux support, `STRING_AGG`, `TRIM` (2017); intelligent query processing, UTF-8 (2019); ledger, `GENERATE_SERIES` (2022).

### 46. SQL vs NoSQL: when do you use which?

**Answer:**
- **SQL:** structured, related data; complex joins; strong ACID transactions (banking, orders). Examples: SQL Server, PostgreSQL, MySQL.
- **NoSQL:** flexible schema, very high scale, simple access patterns.
  - Document: MongoDB. Key-value: Redis, DynamoDB. Wide-column: Cassandra. Graph: Neo4j.

### 47. How do you copy a very large table into another table?

**Answer:**
- Same database: `INSERT INTO ... WITH (TABLOCK) SELECT ...`, or `SELECT ... INTO`, which can be minimally logged under the simple or bulk-logged recovery model.
- Work in **batches by key range** (e.g. 50,000 rows), committing each batch, to keep locks and the log small.
- Create non-clustered indexes **after** loading.
- Between servers: SSIS, `bcp`, or `SqlBulkCopy` in .NET with a streaming reader. Never load all rows into application memory.

Batch copy into an **empty** target table:
```sql
DECLARE @LastID INT = 0, @Rows INT = 1;
WHILE @Rows > 0
BEGIN
    INSERT INTO TargetTable (ID, Name)
    SELECT TOP (50000) ID, Name FROM SourceTable
    WHERE ID > @LastID ORDER BY ID;
    SET @Rows = @@ROWCOUNT;
    SELECT @LastID = COALESCE(MAX(ID), @LastID) FROM TargetTable;
END;
```

---

## Part 2: Practical Questions

### 1. The "Second Highest" Salary Trick

More variants (all rows, Nth highest, per department): [SQL_Practice_Problems.md](SQL_Practice_Problems.md#1-salary-queries)

**Question:** Find the second-highest salary without using `TOP` or `LIMIT`.

```sql
SELECT MAX(Salary) FROM Employees
WHERE Salary < (SELECT MAX(Salary) FROM Employees);
```

### 2. Conditional Aggregation (Pivot Simulation)

**Question:** Show total sales for 2023 and 2024 as separate columns for each product.

```sql
SELECT ProductID,
    SUM(CASE WHEN YEAR(SaleDate) = 2023 THEN Amount ELSE 0 END) AS Sales_2023,
    SUM(CASE WHEN YEAR(SaleDate) = 2024 THEN Amount ELSE 0 END) AS Sales_2024
FROM Sales GROUP BY ProductID;
```

### 3. Grouping Sets (Rollup)

**Question:** Show sales by Region, City, and a Grand Total in one result set.

```sql
SELECT Region, City, SUM(Sales)
FROM SalesData
GROUP BY ROLLUP(Region, City);
```

### 4. Filtering on Aggregates (Having)

**Question:** Find departments where the average salary is above 80k, but only for departments with more than 5 employees.

```sql
SELECT DeptID FROM Employees
GROUP BY DeptID
HAVING AVG(Salary) > 80000 AND COUNT(*) > 5;
```

### 5. Count Distinct Logic

**Question:** How many unique customers made a purchase in the last 7 days?

```sql
SELECT COUNT(DISTINCT CustomerID)
FROM Orders
WHERE OrderDate >= DATEADD(day, -7, GETDATE());
```

### 6. The "Missing Data" Aggregate

**Question:** List categories that have no products.

```sql
SELECT C.CategoryName
FROM Categories C
LEFT JOIN Products P ON C.ID = P.CategoryID
GROUP BY C.CategoryName
HAVING COUNT(P.ID) = 0;
```

### 7. ROW_NUMBER vs RANK vs DENSE_RANK

**Question:** Demonstrate the difference using a list of scores.

```sql
SELECT Score,
    ROW_NUMBER() OVER(ORDER BY Score DESC) as 'Row',
    RANK() OVER(ORDER BY Score DESC) as 'Rank',
    DENSE_RANK() OVER(ORDER BY Score DESC) as 'Dense'
FROM ExamScores;
-- Rank skips numbers (1, 2, 2, 4); Dense Rank doesn't (1, 2, 2, 3).
```

### 8. Top N per Category (Partition By)

**Question:** Find the most recent order for every customer.

```sql
SELECT * FROM (
    SELECT CustomerID, OrderID, OrderDate,
    ROW_NUMBER() OVER(PARTITION BY CustomerID ORDER BY OrderDate DESC) as rnk
    FROM Orders
) t WHERE rnk = 1;
```

### 9. How to Delete Duplicate Rows? (Method Comparison)

**Task:** Remove duplicates based on Email, keeping the earliest ID.

**CTE Method (Best Practice):**

```sql
WITH DuplicateCTE AS (
    SELECT Email, ROW_NUMBER() OVER(PARTITION BY Email ORDER BY ID) as RowNum
    FROM Users
)
DELETE FROM DuplicateCTE WHERE RowNum > 1;
```

**GROUP BY Method:**

```sql
DELETE FROM Users
WHERE ID NOT IN (SELECT MIN(ID) FROM Users GROUP BY Email);
```

### 10. Running Totals (Cumulative Sum)

**Question:** Calculate a running total of revenue by date.

```sql
SELECT SaleDate, Revenue,
    SUM(Revenue) OVER(ORDER BY SaleDate ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) as CumulativeRevenue
FROM Sales;
```

### 11. Lead and Lag (Month-over-Month)

**Question:** Show the percentage growth of sales compared to the previous month.

```sql
SELECT Month, Sales,
    (Sales - LAG(Sales) OVER(ORDER BY Month)) * 100.0
        / NULLIF(LAG(Sales) OVER(ORDER BY Month), 0) as Growth
FROM MonthlySales;
```

Multiply by `100.0` first (integer division would give 0), and use `NULLIF` to avoid dividing by zero. `LEAD` works the same way for the **next** row.

### 12. Percentile Calculation (NTILE)

**Question:** Divide employees into 4 salary quartiles.

```sql
SELECT Name, Salary,
    NTILE(4) OVER(ORDER BY Salary DESC) as Quartile
FROM Employees;
```

### 13. First/Last Value Functions

**Question:** For each product, show the current price and the price it launched with.

```sql
SELECT ProductName, CurrentPrice, LaunchPrice
FROM (
    SELECT ProductName, Price AS CurrentPrice,
        FIRST_VALUE(Price) OVER(PARTITION BY ProductID ORDER BY EffectiveDate) as LaunchPrice,
        ROW_NUMBER() OVER(PARTITION BY ProductID ORDER BY EffectiveDate DESC) as rn
    FROM PriceHistory
) t WHERE rn = 1;
```

`LAST_VALUE` needs the frame `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`; by default it stops at the current row.

### 14. Moving Averages (Window Frame)

**Question:** Calculate a 7-day moving average of website traffic.

```sql
SELECT LogDate, Visitors,
    AVG(Visitors * 1.0) OVER(ORDER BY LogDate ROWS BETWEEN 6 PRECEDING AND CURRENT ROW) as MovingAvg
FROM TrafficLogs;
```

Assumes exactly one row per day. `* 1.0` avoids integer averages.

### 15. Pivot: Occupations Problem (Dynamic Rows)

**Task:** Sort names alphabetically under their Occupation.

```sql
SELECT
    MAX(CASE WHEN Occupation = 'Doctor' THEN Name END) AS Doctor,
    MAX(CASE WHEN Occupation = 'Professor' THEN Name END) AS Professor,
    MAX(CASE WHEN Occupation = 'Singer' THEN Name END) AS Singer,
    MAX(CASE WHEN Occupation = 'Actor' THEN Name END) AS Actor
FROM (
    SELECT Name, Occupation,
           ROW_NUMBER() OVER(PARTITION BY Occupation ORDER BY Name) as row_num
    FROM OCCUPATIONS
) AS temp
GROUP BY row_num;
```

### 15.1 Basic Pivot (Rows to Columns)
*Asked at: Rave Technologies*

**Question:** Rotate `YearlyData` where rows are months and columns are the years 2023, 2024.

```sql
SELECT Month, [2023], [2024]
FROM (SELECT Year, Month, Revenue FROM YearlyData) AS Source
PIVOT (SUM(Revenue) FOR Year IN ([2023], [2024])) AS Pvt;
```

### 16. Unpivoting (Columns to Rows)

**Question:** Reverse a table that has columns `Phone1`, `Phone2`, `Phone3` into a single `PhoneNumber` column.

```sql
SELECT UserID, PhoneNum
FROM UserPhones
UNPIVOT (PhoneNum FOR PhoneType IN (Phone1, Phone2, Phone3)) AS Unpvt;
```

### 17. Percentage of Total (Partition By)

**Question:** What percentage of total company sales does each region contribute?

```sql
SELECT Region, Sales,
    (Sales * 100.0 / SUM(Sales) OVER()) as PctOfTotal
FROM RegionalSales;
```

### 18. Finding Consecutive Days (Gaps and Islands)

**Question:** Find users with a 3-day login streak.

```sql
WITH Groups AS (
    SELECT UserID, LogDate,
    DATEADD(day, -ROW_NUMBER() OVER(PARTITION BY UserID ORDER BY LogDate), LogDate) as Grp
    FROM (SELECT DISTINCT UserID, CAST(LogDate AS DATE) as LogDate FROM Logins) d
)
SELECT DISTINCT UserID FROM Groups GROUP BY UserID, Grp HAVING COUNT(*) >= 3;
```

Consecutive dates minus a running number give the same date, which identifies the streak. `DISTINCT` removes several logins on the same day.

### 19. Partition by Multiple Columns

**Question:** Rank sales within each Country and then within each Category.

```sql
SELECT Country, Category, Amount,
    RANK() OVER(PARTITION BY Country, Category ORDER BY Amount DESC) as rnk
FROM GlobalSales;
```

### 20. Difference between ROWS and RANGE

Question: Explain the output difference.

Answer: ROWS is physical (always looks at specific row counts). RANGE is logical (includes all rows with the same value in the ORDER BY clause). If two sales have the exact same timestamp, RANGE includes both in the sum; ROWS might not. With `ORDER BY` and no frame, the default is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`.

### 21. Email Masking (String Manipulation)

**Question:** Show only the first 2 and last 2 characters of the username in an email.

```sql
SELECT
    CONCAT(LEFT(Email, 2), '***', SUBSTRING(Email, CHARINDEX('@', Email)-2, 2), SUBSTRING(Email, CHARINDEX('@', Email), 50))
FROM Users;
```

### 22. Finding the Last Day of Month

**Question:** Filter for transactions that happened on the last day of the month.

```sql
SELECT * FROM Transactions
WHERE CAST(TransDate AS DATE) = EOMONTH(TransDate);
```

The `CAST` is needed when the column also stores a time.

### 23. Handling NULLs in Comparisons

**Task:** Select all products where the color is NOT 'Blue'.

```sql
-- TRICK: Standard <> will ignore NULLs.
SELECT * FROM Products
WHERE Color <> 'Blue' OR Color IS NULL;
```
### 24. Recursive CTE for Dates

**Question:** Generate all Mondays in 2024.

```sql
WITH Dates AS (
    SELECT CAST('2024-01-01' AS DATE) as D
    UNION ALL
    SELECT DATEADD(day, 1, D) FROM Dates WHERE D < '2024-12-31'
)
SELECT D FROM Dates WHERE DATENAME(weekday, D) = 'Monday'
OPTION (MAXRECURSION 400);
```

### 25. Handling Delimited Strings (String Splitting)

**Task:** Use `STRING_SPLIT` to count tag occurrences.

```sql
SELECT value as Tag, COUNT(*)
FROM Articles
CROSS APPLY STRING_SPLIT(Tags, ',')
GROUP BY value;
```
### 26. Finding the Mode (Common Record)

**Question:** Which product is most frequently bought?

```sql
SELECT TOP 1 WITH TIES ProductID FROM OrderDetails
GROUP BY ProductID ORDER BY COUNT(*) DESC;
```

`WITH TIES` returns every product that shares first place.

### 27. The Anti-Join (EXISTS vs IN)

**Question:** Find customers with no orders (Performance optimized).

```sql
SELECT CustomerName FROM Customers C
WHERE NOT EXISTS (SELECT 1 FROM Orders O WHERE O.CustomerID = C.CustomerID);
```

Prefer `NOT EXISTS` to `NOT IN`: if the subquery returns a single `NULL`, `NOT IN` returns **no rows at all**.

### 28. Business Days Calculation Logic

Question: Describe the query logic.

Answer: Calculate DATEDIFF(day, start, end). Subtract (DATEDIFF(week, start, end) * 2). Join with a Holidays table to subtract specific dates that fall between the range. This assumes both dates are weekdays.

### 29. Update from Join

**Task:** Increase salary for employees in the 'Engineering' department.

```sql
UPDATE E
SET E.Salary = E.Salary * 1.15
FROM Employees E
JOIN Departments D ON E.DeptID = D.DeptID
WHERE D.DeptName = 'Engineering';
```
### 30. Query Refactoring (SARGability)

**Question:** Why is `WHERE YEAR(OrderDate) = 2024` slow, and how do you fix it?

**Answer:** A function on the column means the index cannot be used for a seek. Rewrite it as a range on the bare column:

```sql
SELECT * FROM Orders
WHERE OrderDate >= '2024-01-01' AND OrderDate < '2025-01-01';
```

Other non-SARGable patterns: `LIKE '%abc'`, `Salary * 12 > 100000`, and implicit type conversions.

---

## Part 3: SQL Tuning & Performance

### The Query Tuning Checklist

1. **Check Execution Plan:** Identify "Scans" vs "Seeks."
2. **Cardinality:** Verify if statistics are up to date.
3. **SARGability:** Ensure indexed columns aren't wrapped in functions (e.g., `WHERE YEAR(date) = 2024`).
4. **Key Lookups:** Ensure indexes are "Covering" by using the `INCLUDE` clause.
5. **Data types:** Avoid implicit conversions between the column and the parameter.
6. **Parameter sniffing:** A plan cached for one value may be bad for another; consider `OPTION (RECOMPILE)`.
