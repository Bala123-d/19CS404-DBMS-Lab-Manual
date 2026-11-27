# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**
--
How many patients have insurance coverage valid in each year?

Sample table:Insurance Table

name               type
-----------------  ----------
InsuranceID        INTEGER
PatientID          INTEGER
InsuranceCompany   TEXT
PolicyNumber       TEXT
PolicyHolder       TEXT
ValidityPeriod     TEXT
```sql
SELECT
    SUBSTR(ValidityPeriod, 1, 4) AS ValidityYear,
    COUNT(DISTINCT PatientID) AS TotalPatients
FROM Insurance
GROUP BY SUBSTR(ValidityPeriod, 1, 4)
ORDER BY ValidityYear;
```

**Output:**

<img width="1280" height="857" alt="image" src="https://github.com/user-attachments/assets/74aa5243-3336-48b4-bfb4-ad8d1d4cc768" />

**Question 2**
---
How many appointments are scheduled for each doctor?

Sample table:Appointments Table


```sql
SELECT
    DoctorID,
    COUNT(AppointmentID) AS TotalAppointments
FROM Appointments
GROUP BY DoctorID
ORDER BY DoctorID;
```

**Output:**

<img width="1312" height="872" alt="image" src="https://github.com/user-attachments/assets/eb0d2df9-78f8-44ed-b092-e6cec49a7fbc" />

**Question 3**
---
How many medical records were created in each month?

Sample table:MedicalRecords Table


```sql
SELECT
    SUBSTR(Date, 1, 7) AS Month,
    COUNT(RecordID) AS TotalRecords
FROM MedicalRecords
GROUP BY SUBSTR(Date, 1, 7)
ORDER BY Month;
```

**Output:**

<img width="1320" height="752" alt="image" src="https://github.com/user-attachments/assets/dd430876-9cf7-4e1e-b0a7-cc72a9bfcbff" />

**Question 4**
---
Write a SQL query to find the average length of email addresses (in characters):

Table: customer

name        type
----------  ----------
id          INTEGER
name        TEXT
city        TEXT
email       TEXT
phone       INTEGER
```sql
SELECT AVG(LENGTH(email)) AS avg_email_length
FROM customer;
```

**Output:**

<img width="1320" height="663" alt="image" src="https://github.com/user-attachments/assets/038f1344-bc2d-440e-8dae-af06e4476db7" />

**Question 5**
---
Write a SQL query to Calculate the average income of the employees with names starting with 'A': 

Table: employee

name        type
----------  ----------
id          INTEGER
name        TEXT
age         INTEGER
city        TEXT
income      INTEGER
```sql
SELECT AVG(income) AS avg_income
FROM employee
WHERE name LIKE 'A%';
```

**Output:**

<img width="1301" height="670" alt="image" src="https://github.com/user-attachments/assets/4801ec3c-9d25-4416-87e8-fbabd4d8fe47" />

**Question 6**
---
Write a SQL query to find the total amount of fruits with a unit type of 'LB'.

Note: Inventory attribute contains amount of fruits

Table: fruits

name        type
----------  ----------
id          INTEGER
name        TEXT
unit        TEXT
inventory   INTEGER
price       REAL
 
```sql
SELECT SUM(inventory) AS total
FROM fruits
WHERE unit = 'LB';
```

**Output:**

<img width="1322" height="665" alt="image" src="https://github.com/user-attachments/assets/7da221ad-52db-43fc-a257-ca1248b5d6dd" />

**Question 7**
---
Write a SQL query to find the number of employees whose age is greater than 32.

Sample table: employee

id

name

age

address

salary

1

Paul

32

California

20000

4

Mark

25

Richtown

65000

5

David

27

Texas

85000


```sql
SELECT COUNT(*) AS COUNT
FROM employee
WHERE age > 32;
```

**Output:**

<img width="1318" height="675" alt="image" src="https://github.com/user-attachments/assets/857893dd-03b9-4cd1-8a54-9cc7199665d4" />

**Question 8**
---
Write the SQL query that accomplishes the selection of total number of products for each category from the "products" table, and includes only those products where the minimum category ID is less than 3.

Sample table: products
```sql
SELECT
    category_id,
    COUNT(product_name) AS "count(product_name)"
FROM products
GROUP BY category_id
HAVING MIN(category_id) < 3
ORDER BY category_id;
```

**Output:**

<img width="1318" height="700" alt="image" src="https://github.com/user-attachments/assets/30963746-f2f2-4154-8fd4-02fcf83f5326" />

**Question 9**
---
Write the SQL query that accomplishes the grouping of data by addresses, calculates the sum of salaries for each address, and excludes addresses where the total salary sum is not greater than 2000.

Sample table: customer1
```sql
SELECT address, SUM(salary)
FROM customer1
GROUP BY address
HAVING SUM(salary) > 2000;
```

**Output:**

<img width="1323" height="783" alt="image" src="https://github.com/user-attachments/assets/9e32c455-2cff-4b7c-8e35-6251aa12d735" />

**Question 10**
---
Write the SQL query that accomplishes the selection of product which has lowest price in each category from the "products" table and includes only those products where the minimum price is less than 10.

Sample table: products
```sql
SELECT
    category_id,
    MIN(price) AS Price
FROM products
GROUP BY category_id
HAVING MIN(price) < 10;
```

**Output:**

<img width="1321" height="705" alt="image" src="https://github.com/user-attachments/assets/d89e2a0b-5bc8-4de0-8b76-5ffa40844c2a" />


## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
