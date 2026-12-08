# Experiment 3: DML Commands

## AIM
To study and implement DML (Data Manipulation Language) commands.

## THEORY

### 1. INSERT INTO
Used to add records into a relation.
These are three type of INSERT INTO queries which are as
A)Inserting a single record
**Syntax (Single Row):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES (value_1, value_2, ...);
```
**Syntax (Multiple Rows):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES
(value_1, value_2, ...),
(value_3, value_4, ...);
```
**Syntax (Insert from another table):**
```sql
INSERT INTO table_name SELECT * FROM other_table WHERE condition;
```
### 2. UPDATE
Used to modify records in a relation.
Syntax:
```sql
UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition;
```
### 3. DELETE
Used to delete records from a relation.
**Syntax (All rows):**
```sql
DELETE FROM table_name;
```
**Syntax (Specific condition):**
```sql
DELETE FROM table_name WHERE condition;
```
### 4. SELECT
Used to retrieve records from a table.
**Syntax:**
```sql
SELECT column1, column2 FROM table_name WHERE condition;
```
**Question 1**
---
For products with a profit % less than 30% of selling price, update the selling price to provide a profit margin of 35% over cost price of the product in the products table.

PRODUCTS TABLE

name type

product_id INT product_name VARCHAR(100) category VARCHAR(50) cost_price DECIMAL(10,2) sell_price DECIMAL(10,2) reorder_lvl INT quantity INT supplier_id INT

```
SET sell_price = cost_price * 135/100
WHERE ((sell_price - cost_price) / sell_price) * 100 < 30;
```

**Output:**

<img width="1257" height="833" alt="image" src="https://github.com/user-attachments/assets/d50ec6af-3035-459c-8beb-415cc03290ca" />


**Question 2**
---
Write a SQL statement to Update the address to '58 Lakeview, Magnolia' where supplier ID is 5 in the suppliers table.

Suppliers Table

name type

supplier_id INT supplier_name VARCHAR(100) contact_person VARCHAR(100) phone_number VARCHAR(20) email VARCHAR(100) address VARCHAR(250)

```
UPDATE suppliers
SET address = '58 Lakeview, Magnolia'
WHERE supplier_id = 5;
```

**Output:**

<img width="1229" height="843" alt="image" src="https://github.com/user-attachments/assets/5325b29b-249c-4dbe-a2bf-5a0c85fedf3a" />


**Question 3**
---
 Write a SQL query to reduce the reorder level by 30% where cost price is more than 50 and quantity in stock is less than 100 in the products table.

Products Table

name type

product_id INT PRIMARY KEY product_name VARCHAR(10) category VARCHAR(50) cost_price DECIMAL(10) sell_price DECIMAL(10) reorder_lvl INT quantity INT supplier_id INT

```
SET reorder_lvl = reorder_lvl * 70 / 100
WHERE cost_price > 50
  AND quantity < 100;
```

**Output:**

<img width="1204" height="850" alt="image" src="https://github.com/user-attachments/assets/a64e408b-c74a-4852-a680-cf4d00699e2f" />


**Question 4**
---
Update the reorder level to 40 pieces for all products belonging to the 'Grocery' category in the products table.

PRODUCTS TABLE

name type

product_id INT product_name VARCHAR(100) category VARCHAR(50) cost_price DECIMAL(10,2) sell_price DECIMAL(10,2) reorder_lvl INT quantity INT supplier_id INT

```
UPDATE products
SET reorder_lvl = 40
WHERE category = 'Grocery';
```

**Output:**

<img width="1233" height="851" alt="image" src="https://github.com/user-attachments/assets/21fe8327-3742-4277-a12e-6bb24629852e" />

**Question 5**
---
Write a SQL statement to Increase the salary by 500 and email as 'updated' for employees with job ID 'SA_REP' and commission percentage greater than 0.15

Employees table

employee_id first_name last_name email phone_number hire_date job_id salary commission_pct manager_id department_id
```
UPDATE employees
SET salary = salary + 500,
    email = 'updated'
WHERE job_id = 'SA_REP'
  AND commission_pct > 0.15;
```

**Output:**

<img width="1216" height="851" alt="image" src="https://github.com/user-attachments/assets/86d1332e-3156-4a45-a33c-67e2052f95ba" />


**Question 6**
---
Write a SQL query to Delete customers from 'customer' table where 'CUST_NAME' has exactly 6 characters.
```
DELETE FROM customer
WHERE LENGTH(CUST_NAME) = 6;
```

**Output:**

<img width="1246" height="846" alt="image" src="https://github.com/user-attachments/assets/24200b90-edc9-4d63-8d01-a83088ffa687" />


**Question 7**
---
 Write a SQL query to remove rows from the table 'customer' with the following condition -

'cust_city' should begin with the letter 'L'

```
DELETE FROM customer
WHERE cust_city LIKE 'L%';
```

**Output:**

<img width="1239" height="831" alt="image" src="https://github.com/user-attachments/assets/d6eccb66-c39f-40d0-8121-8336adf269e1" />


**Question 8**
---
Write a SQL query to Delete All Doctors with a NULL Last Name

Sample table: Doctors

attributes : doctor_id, first_name, last_name, specialization For example:

Test Result SELECT * FROM doctors; doctor_id first_name last_name specialization

1 John Smith Cardiology 2 Emily Johnson Orthopedics 3 Michael Brown Pediatrics 4 Febin Cardiology doctor_id first_name last_name specialization

1 John Smith Cardiology 2 Emily Johnson Orthopedics 3 Michael Brown Pediatrics

```
DELETE FROM doctors
WHERE last_name IS NULL;
```

**Output:**

<img width="1240" height="858" alt="image" src="https://github.com/user-attachments/assets/a4a1ce40-754e-4e23-a577-b62c9fe926b9" />


**Question 9**
---
Write a SQL query to Delete customers whose 'GRADE' is greater than 2 and have a 'PAYMENT_AMT' less than the average 'PAYMENT_AMT' for all customers, or whose 'OUTSTANDING_AMT' is greater than 8000:
<img width="1596" height="307" alt="image" src="https://github.com/user-attachments/assets/ea0c57b1-f257-4daa-baf4-4fa6029dacb5" />


```
DELETE FROM customer
WHERE (grade > 2
       AND payment_amt < (SELECT AVG(payment_amt) FROM customer))
   OR outstanding_amt > 8000;
```

**Output:**

<img width="1220" height="843" alt="image" src="https://github.com/user-attachments/assets/b2eaeb89-133f-4eb0-9dd7-ab5353dad8e7" />


**Question 10**
---
Show the categoryName and description from the categories table sorted by categoryName.

name type

CategoryID INTEGER CategoryName VARCHAR(25) Description VARCHAR(255)

```
SELECT CategoryName, Description
FROM categories
ORDER BY CategoryName;
```

**Output:**

<img width="1207" height="846" alt="image" src="https://github.com/user-attachments/assets/49c9e117-fed2-4877-aec7-323677a5c199" />


## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
