
# 🧠 SQL – Interview Review Guide (QA/SDET Focus)

---

## 📌 1. SQL Command Types

- **DQL**: `SELECT`
- **DML**: `INSERT`, `UPDATE`, `DELETE`
- **DDL**: `CREATE`, `ALTER`, `DROP`
- **DCL/TCL**: `GRANT`, `COMMIT`, `ROLLBACK` (less common in QA roles)

---

## 🔍 2. SELECT – Basic Queries

```sql
SELECT column1, column2 FROM table;
SELECT * FROM employees;
````

### ▸ Filtering with WHERE

```sql
SELECT * FROM employees
WHERE age > 30 AND department = 'QA';
```

### ▸ Common Operators

* `=`, `!=`, `>`, `<`, `>=`, `<=`
* `BETWEEN`, `IN`, `LIKE`, `IS NULL`

```sql
SELECT * FROM products
WHERE name LIKE '%test%';
```

---

## 📊 3. Aggregation Functions

* `COUNT()` → total rows
* `SUM()` → total value
* `AVG()` → average
* `MAX()`, `MIN()` → highest/lowest value

```sql
SELECT COUNT(*) FROM orders WHERE status = 'completed';
SELECT AVG(price) FROM products;
```

---

## 📚 4. GROUP BY and HAVING

* `GROUP BY` → groups rows with the same value
* `HAVING` → filters groups (used after aggregation)

```sql
SELECT department, COUNT(*) 
FROM employees 
GROUP BY department;

SELECT customer_id, SUM(total) 
FROM orders 
GROUP BY customer_id
HAVING SUM(total) > 1000;
```

---

## 🔄 5. ORDER BY – Sorting Results

```sql
SELECT * FROM employees ORDER BY last_name ASC;
SELECT * FROM products ORDER BY price DESC;
```

---

## 🔗 6. JOINS – Combining Tables

### ▸ INNER JOIN (only matching rows)

```sql
SELECT e.name, d.name 
FROM employees e
INNER JOIN departments d ON e.dep_id = d.id;
```

### ▸ LEFT JOIN (all from left, matching from right)

```sql
SELECT c.name, o.date 
FROM customers c
LEFT JOIN orders o ON c.id = o.customer_id;
```

### ▸ Other Joins

* `RIGHT JOIN`
* `FULL OUTER JOIN` *(depends on DBMS)*
* `SELF JOIN`

---

## 🧪 7. Subqueries (Nested SELECTs)

```sql
SELECT name FROM employees 
WHERE salary > (
  SELECT AVG(salary) FROM employees
);
```

---

## ✍️ 8. INSERT / UPDATE / DELETE

```sql
INSERT INTO employees (name, age) 
VALUES ('Ana', 30);

UPDATE employees 
SET salary = 60000 
WHERE id = 5;

DELETE FROM employees 
WHERE id = 10;
```

⚠️ Always use `WHERE` in `UPDATE` or `DELETE` to avoid affecting all rows.

---

## 🔐 9. Keys and Constraints

* `PRIMARY KEY`: unique identifier
* `FOREIGN KEY`: references another table
* `UNIQUE`, `NOT NULL`, `DEFAULT`, `CHECK`

---

## 🧠 10. Common Interview Questions (QA Focus)

* How do you count distinct values?

```sql
SELECT COUNT(DISTINCT column) FROM table;
```

* How to get the **second highest salary**?

```sql
SELECT MAX(salary)
FROM employees
WHERE salary < (
  SELECT MAX(salary) FROM employees
);
```

* How to check for NULL values?

```sql
WHERE column IS NULL
```

* How to filter multiple values?

```sql
WHERE role IN ('QA', 'DevOps')
```

* What’s the difference between `INNER JOIN` and `LEFT JOIN`?

---

## 🛠️ QA-Specific Use Cases

* Data validation between environments
* Generate test data for automation
* Compare counts or values across systems
* Use subqueries or `NOT EXISTS` to find missing data

---

# MySQL vs MongoDB – Key Differences

Feature | MySQL | MongoDB
-- | -- | --
Type | Relational Database (SQL) | Non-Relational / Document Database (NoSQL)
Data Format | Tables with rows and columns | JSON-like documents (BSON)
Schema | Fixed schema (must define columns) | Flexible schema (fields can vary per document)
Queries | Uses SQL (Structured Query Language) | Uses MongoDB query language (similar to JSON)
Data Relationships | Strong support (JOINs, constraints) | Weaker JOIN support (uses embedding instead)
Scalability | Vertical (scale up) | Horizontal (scale out easily)
Transactions | Strong ACID support | Limited ACID support (stronger in newer versions)
Best For | Structured data with complex relationships | Unstructured or rapidly changing data


## Quick Summary:

**MySQL** is like a spreadsheet: strict structure, ideal for well-defined data (e.g., banking, inventory systems).
**MongoDB** is like a folder of JSON files: flexible, great for fast-changing or nested data (e.g., user profiles, IoT data, logs). 

### Interview questions
1. When would you use MongoDB over MySQL?
<blockquote>
When the data is unstructured, changes frequently, or when fast development and scalability are key (e.g., real-time apps, social media feeds).
</blockquote>
2. How would you validate data in MongoDB without a fixed schema?
<blockquote>
Use validation rules, test data formats, required fields, and test how the app handles missing or extra fields.
</blockquote>
3. Can you write or understand basic queries in both?
**MySQL:** 

``` SELECT * FROM users WHERE age &gt; 30;```

**MongoDB:** 

```db.users.find({ age: { $gt: 30 } });```