# Chapter 2: Relational Model and SQL

## SQL Overview

SQL (Structured Query Language) is the standard language for interacting with relational databases. It's declarative—you specify what you want, not how to get it.

### SQL Categories

| Category | Purpose | Commands |
|----------|---------|----------|
| **DDL** (Data Definition) | Define structure | CREATE, ALTER, DROP, TRUNCATE |
| **DML** (Data Manipulation) | Manipulate data | SELECT, INSERT, UPDATE, DELETE |
| **DCL** (Data Control) | Control access | GRANT, REVOKE |
| **TCL** (Transaction Control) | Manage transactions | COMMIT, ROLLBACK, SAVEPOINT |

---

## DDL - Data Definition Language

### CREATE TABLE

```sql
CREATE TABLE employees (
    emp_id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE,
    department_id INT,
    salary DECIMAL(10, 2) CHECK (salary > 0),
    hire_date DATE DEFAULT CURRENT_DATE,
    FOREIGN KEY (department_id) REFERENCES departments(dept_id)
);
```

### ALTER TABLE

```sql
-- Add column
ALTER TABLE employees ADD COLUMN phone VARCHAR(20);

-- Modify column
ALTER TABLE employees MODIFY COLUMN name VARCHAR(150);

-- Drop column
ALTER TABLE employees DROP COLUMN phone;

-- Add constraint
ALTER TABLE employees ADD CONSTRAINT chk_salary CHECK (salary > 0);

-- Drop constraint
ALTER TABLE employees DROP CONSTRAINT chk_salary;
```

### DROP vs TRUNCATE vs DELETE

| Command | Effect | Rollback | Speed |
|---------|--------|----------|-------|
| **DROP** | Removes table structure and data | No | Fast |
| **TRUNCATE** | Removes all data, keeps structure | No (usually) | Fast |
| **DELETE** | Removes specific rows | Yes | Slower |

**Interview Insight:** TRUNCATE is faster than DELETE because it doesn't log individual row deletions. But DELETE can have WHERE clause and can be rolled back.

---

## DML - Data Manipulation Language

### INSERT

```sql
-- Single row
INSERT INTO employees (emp_id, name, salary)
VALUES (1, 'Alice', 75000);

-- Multiple rows
INSERT INTO employees (emp_id, name, salary)
VALUES (2, 'Bob', 65000),
       (3, 'Charlie', 80000);

-- Insert from select
INSERT INTO employee_archive
SELECT * FROM employees WHERE hire_date < '2020-01-01';
```

### SELECT

```sql
-- Basic select
SELECT name, salary FROM employees;

-- With conditions
SELECT * FROM employees WHERE salary > 70000;

-- With aliases
SELECT e.name AS employee_name, d.dept_name
FROM employees e
JOIN departments d ON e.department_id = d.dept_id;

-- Distinct values
SELECT DISTINCT department_id FROM employees;

-- Ordering
SELECT * FROM employees ORDER BY salary DESC, name ASC;

-- Limiting results
SELECT * FROM employees LIMIT 10 OFFSET 20;
```

### UPDATE

```sql
-- Update specific rows
UPDATE employees
SET salary = salary * 1.1
WHERE department_id = 5;

-- Update with subquery
UPDATE employees
SET salary = (SELECT AVG(salary) FROM employees)
WHERE emp_id = 100;
```

### DELETE

```sql
-- Delete specific rows
DELETE FROM employees WHERE emp_id = 100;

-- Delete with subquery
DELETE FROM employees
WHERE department_id IN (SELECT dept_id FROM departments WHERE location = 'Closed');
```

---

## WHERE Clause and Operators

### Comparison Operators

```sql
SELECT * FROM employees WHERE salary = 75000;
SELECT * FROM employees WHERE salary != 75000;  -- or <>
SELECT * FROM employees WHERE salary > 70000;
SELECT * FROM employees WHERE salary >= 70000;
SELECT * FROM employees WHERE salary < 80000;
SELECT * FROM employees WHERE salary <= 80000;
```

### Logical Operators

```sql
-- AND
SELECT * FROM employees WHERE salary > 70000 AND department_id = 5;

-- OR
SELECT * FROM employees WHERE department_id = 5 OR department_id = 6;

-- NOT
SELECT * FROM employees WHERE NOT department_id = 5;
```

### Special Operators

```sql
-- BETWEEN (inclusive)
SELECT * FROM employees WHERE salary BETWEEN 60000 AND 80000;

-- IN
SELECT * FROM employees WHERE department_id IN (1, 2, 3);

-- LIKE (pattern matching)
SELECT * FROM employees WHERE name LIKE 'A%';      -- Starts with A
SELECT * FROM employees WHERE name LIKE '%son';    -- Ends with son
SELECT * FROM employees WHERE name LIKE '%an%';    -- Contains an
SELECT * FROM employees WHERE name LIKE '_o%';     -- Second char is o

-- IS NULL / IS NOT NULL
SELECT * FROM employees WHERE manager_id IS NULL;

-- EXISTS
SELECT * FROM departments d
WHERE EXISTS (SELECT 1 FROM employees e WHERE e.department_id = d.dept_id);
```

---

## Aggregate Functions

```sql
-- COUNT
SELECT COUNT(*) FROM employees;                    -- All rows
SELECT COUNT(manager_id) FROM employees;           -- Non-NULL values
SELECT COUNT(DISTINCT department_id) FROM employees;

-- SUM
SELECT SUM(salary) FROM employees;

-- AVG
SELECT AVG(salary) FROM employees;

-- MIN / MAX
SELECT MIN(salary), MAX(salary) FROM employees;

-- GROUP BY
SELECT department_id, AVG(salary) as avg_salary
FROM employees
GROUP BY department_id;

-- HAVING (filter groups)
SELECT department_id, AVG(salary) as avg_salary
FROM employees
GROUP BY department_id
HAVING AVG(salary) > 70000;
```

### WHERE vs HAVING

| WHERE | HAVING |
|-------|--------|
| Filters rows before grouping | Filters groups after grouping |
| Cannot use aggregate functions | Can use aggregate functions |
| Applied first | Applied after GROUP BY |

**Interview Insight:** Use WHERE to filter individual rows, HAVING to filter aggregated groups.

---

## JOINs

JOINs combine rows from multiple tables based on related columns.

### INNER JOIN

Returns only matching rows from both tables.

```sql
SELECT e.name, d.dept_name
FROM employees e
INNER JOIN departments d ON e.department_id = d.dept_id;
```

### LEFT JOIN (LEFT OUTER JOIN)

Returns all rows from left table, matching rows from right (NULL if no match).

```sql
SELECT e.name, d.dept_name
FROM employees e
LEFT JOIN departments d ON e.department_id = d.dept_id;
```

### RIGHT JOIN (RIGHT OUTER JOIN)

Returns all rows from right table, matching rows from left.

```sql
SELECT e.name, d.dept_name
FROM employees e
RIGHT JOIN departments d ON e.department_id = d.dept_id;
```

### FULL OUTER JOIN

Returns all rows from both tables (NULL where no match).

```sql
SELECT e.name, d.dept_name
FROM employees e
FULL OUTER JOIN departments d ON e.department_id = d.dept_id;
```

### CROSS JOIN

Cartesian product—every row from first table with every row from second.

```sql
SELECT e.name, p.project_name
FROM employees e
CROSS JOIN projects p;
```

### SELF JOIN

Table joined with itself.

```sql
-- Find employees and their managers
SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.emp_id;
```

### Visual Representation

```
Table A    Table B         INNER JOIN    LEFT JOIN     RIGHT JOIN    FULL OUTER
┌───┐      ┌───┐           ┌───┐         ┌───┐         ┌───┐         ┌───┐
│ 1 │      │ 1 │           │ 1 │         │ 1 │         │ 1 │         │ 1 │
│ 2 │      │ 2 │           │ 2 │         │ 2 │         │ 2 │         │ 2 │
│ 3 │      │ 4 │           └───┘         │ 3 │         │ 4 │         │ 3 │
└───┘      └───┘                         └───┘         └───┘         │ 4 │
                                                                      └───┘
```

---

## Subqueries

A query nested inside another query.

### Scalar Subquery (Single Value)

```sql
SELECT name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```

### Row Subquery

```sql
SELECT * FROM employees
WHERE (department_id, salary) = (SELECT department_id, MAX(salary) 
                                  FROM employees 
                                  GROUP BY department_id 
                                  LIMIT 1);
```

### Table Subquery

```sql
SELECT dept_name, avg_salary
FROM (SELECT department_id, AVG(salary) as avg_salary
      FROM employees
      GROUP BY department_id) AS dept_avg
JOIN departments d ON dept_avg.department_id = d.dept_id;
```

### Correlated Subquery

References outer query—executed once per outer row.

```sql
-- Employees earning more than their department average
SELECT e.name, e.salary
FROM employees e
WHERE e.salary > (SELECT AVG(salary) 
                  FROM employees 
                  WHERE department_id = e.department_id);
```

**Interview Insight:** Correlated subqueries can be slow because they execute for each outer row. Consider JOINs as alternative.

---

## Set Operations

### UNION

Combines results, removes duplicates.

```sql
SELECT name FROM employees
UNION
SELECT name FROM contractors;
```

### UNION ALL

Combines results, keeps duplicates.

```sql
SELECT name FROM employees
UNION ALL
SELECT name FROM contractors;
```

### INTERSECT

Returns common rows.

```sql
SELECT emp_id FROM current_employees
INTERSECT
SELECT emp_id FROM bonus_recipients;
```

### EXCEPT (MINUS)

Returns rows in first but not in second.

```sql
SELECT emp_id FROM all_employees
EXCEPT
SELECT emp_id FROM terminated_employees;
```

---

## Views

A view is a **virtual table** based on a SELECT query. It doesn't store data itself.

### Creating Views

```sql
CREATE VIEW high_earners AS
SELECT emp_id, name, salary
FROM employees
WHERE salary > 100000;

-- Query the view like a table
SELECT * FROM high_earners;
```

### Advantages

- **Security:** Expose only certain columns/rows
- **Simplicity:** Hide complex joins
- **Consistency:** Same logic used everywhere
- **Logical independence:** Change underlying tables without changing applications

### Updatable Views

Simple views (single table, no aggregates) can be updated:

```sql
UPDATE high_earners SET salary = 110000 WHERE emp_id = 100;
```

### Materialized Views

Unlike regular views, materialized views **store the result**. Faster queries but data can be stale.

```sql
CREATE MATERIALIZED VIEW sales_summary AS
SELECT product_id, SUM(quantity) as total_sold
FROM sales
GROUP BY product_id;

-- Refresh when needed
REFRESH MATERIALIZED VIEW sales_summary;
```

---

## Common Table Expressions (CTEs)

CTEs provide a way to write more readable queries with named temporary result sets.

```sql
WITH department_stats AS (
    SELECT department_id, 
           AVG(salary) as avg_salary,
           COUNT(*) as emp_count
    FROM employees
    GROUP BY department_id
)
SELECT d.dept_name, ds.avg_salary, ds.emp_count
FROM department_stats ds
JOIN departments d ON ds.department_id = d.dept_id
WHERE ds.emp_count > 5;
```

### Recursive CTEs

For hierarchical data (org charts, trees).

```sql
WITH RECURSIVE org_hierarchy AS (
    -- Base case: top-level managers
    SELECT emp_id, name, manager_id, 1 as level
    FROM employees
    WHERE manager_id IS NULL
    
    UNION ALL
    
    -- Recursive case: employees under managers
    SELECT e.emp_id, e.name, e.manager_id, h.level + 1
    FROM employees e
    JOIN org_hierarchy h ON e.manager_id = h.emp_id
)
SELECT * FROM org_hierarchy ORDER BY level, name;
```

---

## Window Functions

Perform calculations across a set of rows related to current row, without grouping.

### Basic Syntax

```sql
function_name() OVER (
    [PARTITION BY columns]
    [ORDER BY columns]
    [frame_clause]
)
```

### ROW_NUMBER, RANK, DENSE_RANK

```sql
SELECT name, department_id, salary,
       ROW_NUMBER() OVER (ORDER BY salary DESC) as row_num,
       RANK() OVER (ORDER BY salary DESC) as rank,
       DENSE_RANK() OVER (ORDER BY salary DESC) as dense_rank
FROM employees;
```

**Difference:**
- ROW_NUMBER: Unique sequential numbers (1, 2, 3, 4, 5)
- RANK: Same rank for ties, gaps after (1, 2, 2, 4, 5)
- DENSE_RANK: Same rank for ties, no gaps (1, 2, 2, 3, 4)

### PARTITION BY

```sql
-- Rank within each department
SELECT name, department_id, salary,
       RANK() OVER (PARTITION BY department_id ORDER BY salary DESC) as dept_rank
FROM employees;
```

### Aggregate Window Functions

```sql
SELECT name, department_id, salary,
       SUM(salary) OVER (PARTITION BY department_id) as dept_total,
       AVG(salary) OVER (PARTITION BY department_id) as dept_avg,
       salary - AVG(salary) OVER (PARTITION BY department_id) as diff_from_avg
FROM employees;
```

### LAG and LEAD

Access previous/next rows.

```sql
SELECT name, salary,
       LAG(salary, 1) OVER (ORDER BY hire_date) as prev_salary,
       LEAD(salary, 1) OVER (ORDER BY hire_date) as next_salary
FROM employees;
```

**Interview Insight:** Window functions are powerful for analytics. Know ROW_NUMBER for pagination, RANK for rankings, and LAG/LEAD for comparing rows.

---

## Key Takeaways

1. **SQL Categories:**
   - DDL: Structure (CREATE, ALTER, DROP)
   - DML: Data (SELECT, INSERT, UPDATE, DELETE)
   - DCL: Access (GRANT, REVOKE)
   - TCL: Transactions (COMMIT, ROLLBACK)

2. **JOINs:**
   - INNER: Only matching rows
   - LEFT: All from left, matching from right
   - RIGHT: All from right, matching from left
   - FULL OUTER: All from both
   - CROSS: Cartesian product

3. **Subqueries:**
   - Scalar: Returns single value
   - Correlated: References outer query, can be slow

4. **Aggregates and Grouping:**
   - COUNT, SUM, AVG, MIN, MAX
   - GROUP BY for grouping
   - HAVING to filter groups (not WHERE)

5. **Views:**
   - Virtual tables from SELECT queries
   - Security, simplicity, consistency
   - Materialized views store results

6. **Window Functions:**
   - ROW_NUMBER, RANK, DENSE_RANK for numbering
   - PARTITION BY for grouping without collapsing
   - LAG/LEAD for accessing adjacent rows

7. **For C++ Developers:** Use prepared statements to prevent SQL injection. Understand query structure to write efficient database code and debug performance issues.
