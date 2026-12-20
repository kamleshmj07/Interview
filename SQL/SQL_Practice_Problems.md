# SQL Practice Problems

Problems from interviews and preparation notes, with SQL Server (T-SQL) solutions.
Theory and 30 more worked queries: [SQL_Theory_and_Practical.md](SQL_Theory_and_Practical.md).

---

## 1. Salary Queries

Table: `Employees(EmployeeID, Name, DeptID, Salary)`

### Q: Find the highest and the second highest salary.
```sql
SELECT MAX(Salary) AS Highest FROM Employees;

SELECT MAX(Salary) AS SecondHighest FROM Employees
WHERE Salary < (SELECT MAX(Salary) FROM Employees);
```

### Q: Return all employees who earn the second highest salary.
```sql
SELECT EmployeeID, Name, Salary
FROM (
    SELECT EmployeeID, Name, Salary,
           DENSE_RANK() OVER (ORDER BY Salary DESC) AS rnk
    FROM Employees
) t
WHERE rnk = 2;
```
- Use `DENSE_RANK`: with `RANK`, two people sharing first place would leave no rank 2, and `ROW_NUMBER` would return only one row.
- For the **Nth** highest, change `2` to `N`. For the result **per department**, add `PARTITION BY DeptID`.

---

## 2. Aggregation

### Q: Employees per town
For towns with **more than one company**, calculate in one query:
- the total number of employees in the town;
- the average number of employees per company;
- the average per company, only for companies with fewer than 20 employees.

Exclude London, and sort by total employees, highest first.

*The table was not recorded; assumed to be `Companies(CompanyID, Town, Employees)`.*
```sql
SELECT Town,
       SUM(Employees)                                         AS TotalEmployees,
       AVG(Employees * 1.0)                                   AS AvgPerCompany,
       AVG(CASE WHEN Employees < 20 THEN Employees * 1.0 END) AS AvgSmallCompanies
FROM Companies
WHERE Town <> 'London'
GROUP BY Town
HAVING COUNT(*) > 1
ORDER BY TotalEmployees DESC;
```
- `CASE` without `ELSE` gives `NULL`, which `AVG` ignores. This filters one column without affecting the others.
- `* 1.0` avoids integer averages.

---

## 3. Joins

Tables: `Customers(CustomerID, CustomerName)`, `Orders(OrderID, CustomerID, OrderDate)`, `OrderItems(OrderID, ProductID, Quantity)`

### Q: Three typical JOIN questions, and one with COUNT and DISTINCT
```sql
-- 1. Customers with their orders (only customers who ordered)
SELECT C.CustomerName, O.OrderID
FROM Customers C
JOIN Orders O ON O.CustomerID = C.CustomerID;

-- 2. Customers who never ordered
SELECT C.CustomerName
FROM Customers C
LEFT JOIN Orders O ON O.CustomerID = C.CustomerID
WHERE O.OrderID IS NULL;

-- 3. Total quantity bought per customer, including zero
SELECT C.CustomerName, COALESCE(SUM(I.Quantity), 0) AS TotalQuantity
FROM Customers C
LEFT JOIN Orders O ON O.CustomerID = C.CustomerID
LEFT JOIN OrderItems I ON I.OrderID = O.OrderID
GROUP BY C.CustomerID, C.CustomerName;

-- 4. Number of different products bought per customer
SELECT O.CustomerID, COUNT(DISTINCT I.ProductID) AS Products
FROM Orders O
JOIN OrderItems I ON I.OrderID = O.OrderID
GROUP BY O.CustomerID;
```

### Q: Insert the records of Table2 that do not exist in Table1, without subqueries or MERGE.
```sql
INSERT INTO Table1 (ID, Name)
SELECT T2.ID, T2.Name
FROM Table2 T2
LEFT JOIN Table1 T1 ON T1.ID = T2.ID
WHERE T1.ID IS NULL;
```
- This is an **anti-join**. `SELECT ID, Name FROM Table2 EXCEPT SELECT ID, Name FROM Table1` also works, but it compares whole rows and removes duplicates.

---

## 4. Database Design

How to answer: clarify requirements → list entities → relationships and keys → indexes for the main queries → concurrency → scaling.

### Q: Design a phonebook schema and join two tables.
*Asked at: AQR Capital*

One contact can have many numbers, so they need separate tables (1NF).
```sql
CREATE TABLE Contacts (
    ContactID INT PRIMARY KEY,
    FirstName VARCHAR(50) NOT NULL,
    LastName  VARCHAR(50)
);

CREATE TABLE PhoneNumbers (
    PhoneID   INT PRIMARY KEY,
    ContactID INT NOT NULL REFERENCES Contacts(ContactID),
    Number    VARCHAR(20) NOT NULL,
    PhoneType VARCHAR(10) NOT NULL,
    UNIQUE (ContactID, Number)
);

CREATE INDEX IX_Contacts_Name ON Contacts (LastName, FirstName);
CREATE INDEX IX_PhoneNumbers_Number ON PhoneNumbers (Number);

SELECT C.FirstName, C.LastName, P.Number, P.PhoneType
FROM Contacts C
LEFT JOIN PhoneNumbers P ON P.ContactID = C.ContactID
WHERE C.LastName = 'Sharma';
```
- Store numbers as text: they have leading zeros and `+`, and you never do arithmetic on them.

### Q: How would the database of a ticket booking site like BookMyShow be stored?
*Asked at: Visible Alpha*

| Table | Key columns |
|---|---|
| `Cities`, `Theatres`, `Screens` | `Theatres.CityID`, `Screens.TheatreID` |
| `Seats` | `SeatID`, `ScreenID`, `RowNo`, `SeatNo`, `SeatType` |
| `Movies` | `MovieID`, `Title`, `Language`, `Duration` |
| `Shows` | `ShowID`, `MovieID`, `ScreenID`, `StartTime` |
| `Bookings` | `BookingID`, `UserID`, `ShowID`, `Status`, `ExpiresAt` |
| `BookingSeats` | `BookingID`, `ShowID`, `SeatID`, `Price`, **unique (`ShowID`, `SeatID`)** |
| `Payments` | `PaymentID`, `BookingID`, `Amount`, `Status` |

- **Double booking** is prevented by the unique constraint: the second insert for the same seat and show fails.
- **Holding seats:** insert the seats with status `Pending` and an expiry of a few minutes; delete them if payment does not arrive in time.
- **Main index:** `Shows (MovieID, StartTime)`.
- **Scaling:** relational database for bookings (needs ACID), cache and search index for browsing, CDN for posters.

### Q: Design the database for the flight booking page of a travel site.
*Asked at: Visible Alpha*

| Table | Key columns |
|---|---|
| `Airports` | `AirportCode`, `City`, `TimeZone` |
| `Airlines` | `AirlineCode`, `Name` |
| `Flights` (the schedule) | `FlightID`, `AirlineCode`, `FlightNo`, `FromAirport`, `ToAirport` |
| `FlightInstances` (one per date) | `InstanceID`, `FlightID`, `DepartureUtc`, `ArrivalUtc`, `Status` |
| `FareInventory` | `InstanceID`, `CabinClass`, `Price`, `SeatsAvailable` |
| `Bookings` | `BookingID`, `UserID`, `PNR`, `Status`, `TotalAmount` |
| `BookingPassengers` | `BookingID`, `PassengerName`, `InstanceID`, `SeatNo` |
| `Payments` | `PaymentID`, `BookingID`, `Amount`, `Status` |

Search query:
```sql
SELECT F.FlightNo, I.DepartureUtc, V.CabinClass, V.Price
FROM Flights F
JOIN FlightInstances I ON I.FlightID = F.FlightID
JOIN FareInventory V ON V.InstanceID = I.InstanceID
WHERE F.FromAirport = 'BOM' AND F.ToAirport = 'DEL'
  AND I.DepartureUtc >= '2026-12-25' AND I.DepartureUtc < '2026-12-26'
  AND V.SeatsAvailable >= 2
ORDER BY V.Price;
```
Reserve seats safely, even when two users click at once:
```sql
UPDATE FareInventory
SET SeatsAvailable = SeatsAvailable - 2
WHERE InstanceID = 10 AND CabinClass = 'Economy' AND SeatsAvailable >= 2;
-- 0 rows affected means the seats have gone
```
- Store times in UTC and convert them with the airport's time zone.
- Separate `Flights` from `FlightInstances`, so the schedule is not repeated for every date.
