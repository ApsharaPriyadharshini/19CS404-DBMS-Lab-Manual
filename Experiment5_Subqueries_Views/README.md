# Experiment 5: Subqueries and Views

## AIM
To study and implement subqueries and views.

## THEORY

### Subqueries
A subquery is a query inside another SQL query and is embedded in:
- WHERE clause
- HAVING clause
- FROM clause

**Types:**
- **Single-row subquery**:
  Sub queries can also return more than one value. Such results should be made use along with the operators in and any.
- **Multiple-row subquery**:
  Here more than one subquery is used. These multiple sub queries are combined by means of ‘and’ & ‘or’ keywords.
- **Correlated subquery**:
  A subquery is evaluated once for the entire parent statement whereas a correlated Sub query is evaluated once per row processed by the parent statement.

**Example:**
```sql
SELECT * FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```
### Views
A view is a virtual table based on the result of an SQL SELECT query.
**Create View:**
```sql
CREATE VIEW view_name AS
SELECT column1, column2 FROM table_name WHERE condition;
```
**Drop View:**
```sql
DROP VIEW view_name;
```

**Question 1**
---
<img width="1068" height="370" alt="image" src="https://github.com/user-attachments/assets/373581a1-79cf-496c-98f8-3a09b44e6684" />


```
SELECT *
FROM CUSTOMERS
WHERE SALARY > 1500;
```

**Output:**

<img width="1161" height="529" alt="image" src="https://github.com/user-attachments/assets/7a3fa9a5-559f-43e9-ab05-dd73d0a50e82" />

**Question 2**
---
<img width="1233" height="382" alt="image" src="https://github.com/user-attachments/assets/df342430-d335-44ca-99ad-03cad474a453" />


```
SELECT *
FROM CUSTOMERS
WHERE SALARY = 1500;
```

**Output:**
<img width="1221" height="297" alt="image" src="https://github.com/user-attachments/assets/aee2bd3f-bd43-4fcb-b513-531f16e3c34a" />


**Question 3**
---
<img width="1268" height="320" alt="image" src="https://github.com/user-attachments/assets/860580cd-5efe-4da2-8f73-0a5ea165ec05" />


```
SELECT ord_no, purch_amt, ord_date, customer_id, salesman_id
FROM orders
WHERE purch_amt > (
    SELECT AVG(purch_amt)
    FROM orders
    WHERE ord_date = '2012-10-10'
);
```

**Output:**
<img width="1127" height="393" alt="image" src="https://github.com/user-attachments/assets/96cc442e-5d9e-4755-aaf0-553a57a870ca" />


**Question 4**
---
<img width="1314" heigh<img width="1133" height="391" alt="image" src="https://github.com/user-attachments/assets/66ae8470-05db-4b2c-a8ac-d4b630279a6d" />
t="447" alt="image" src="https://github.com/user-attachments/assets/c014982f-0667-4876-9009-361a6804d484" />


```
SELECT o.ord_no, o.purch_amt, o.ord_date, o.customer_id, o.salesman_id
FROM orders o
JOIN salesman s
ON o.salesman_id = s.salesman_id
WHERE s.city = 'New York';

```

**Output:**
<img width="1133" height="391" alt="image" src="https://github.com/user-attachments/assets/fa9bc750-9377-4ef9-8a27-79e2a9341493" />


**Question 5**
---
<img width="1174" height="448" alt="image" src="https://github.com/user-attachments/assets/867e20a6-0fc6-49ae-bc49-afc4922cf442" />


```
SELECT customer_id, cust_name, city, grade, salesman_id
FROM customer
WHERE customer_id = (
    (SELECT salesman_id FROM salesman WHERE name = 'Mc Lyon') - 2001
);
```

**Output:**
<img width="1167" height="262" alt="image" src="https://github.com/user-attachments/assets/fcf1d967-f812-4335-8405-f1d0487a8351" />


**Question 6**
---
<img width="1270" height="456" alt="image" src="https://github.com/user-attachments/assets/908f9125-4f8b-4b52-89cf-c7084803f834" />


```
SELECT o.ord_no, o.purch_amt, o.ord_date, o.salesman_id
FROM orders o
JOIN salesman s
ON o.salesman_id = s.salesman_id
WHERE s.commission = (
    SELECT MAX(commission)
    FROM salesman
);
```

**Output:**
<img width="923" height="413" alt="image" src="https://github.com/user-attachments/assets/0b0d0291-8e09-4103-a033-d2f0db663557" />


**Question 7**
---
<img width="1018" height="308" alt="image" src="https://github.com/user-attachments/assets/3dc1819c-577a-459b-a74f-469515845515" />


```
SELECT id, name, age, city, income
FROM Employee
WHERE age < (
    SELECT AVG(age)
    FROM Employee
    WHERE income > 1000000
);
```

**Output:**
<img width="1325" height="381" alt="image" src="https://github.com/user-attachments/assets/18ad264a-6fd0-4afb-8df0-d1d4b4915a1e" />


**Question 8**
---
<img width="1149" height="488" alt="image" src="https://github.com/user-attachments/assets/411f1fd0-08c3-466c-b7a1-3359ddb03149" />


```
SELECT name, city
FROM customer
WHERE city IN (
    SELECT city
    FROM customer
    WHERE id IN (3,7)
);
```

**Output:**
<img width="540" height="435" alt="image" src="https://github.com/user-attachments/assets/f99e2e16-10ba-496d-b09f-aa35fd91a625" />


**Question 9**
---
<img width="1297" height="455" alt="image" src="https://github.com/user-attachments/assets/e4aabb1e-db41-4938-b200-a9d6f31cbf29" />


```
SELECT o.ord_no, o.purch_amt, o.ord_date, o.customer_id, o.salesman_id
FROM orders o
JOIN salesman s
ON o.salesman_id = s.salesman_id
WHERE s.name = 'Paul Adam';
```

**Output:**
<img width="1198" height="343" alt="image" src="https://github.com/user-attachments/assets/22f3aad5-a7ff-48e4-8921-bc00e364653a" />

**Question 10**
---
<img width="1237" height="552" alt="image" src="https://github.com/user-attachments/assets/70a89b84-160c-4101-b69c-8a068dce75d7" />


```
SELECT
    o.ord_no,
    o.purch_amt,
    o.ord_date,
    o.customer_id,
    o.salesman_id
FROM
    ORDERS o
INNER JOIN
    SALESMAN s ON o.salesman_id = s.salesman_id
WHERE
    s.city='New York';
```

**Output:**
<img width="1240" height="444" alt="image" src="https://github.com/user-attachments/assets/e8f0454a-0442-4a10-80df-91a7919e3cd0" />



## RESULT
Thus, the SQL queries to implement subqueries and views have been executed successfully.
