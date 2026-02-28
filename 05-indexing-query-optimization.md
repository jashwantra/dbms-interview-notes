# Chapter 5: Indexing and Query Optimization

## What is an Index?

An index is a **data structure that improves the speed of data retrieval** operations. It's like a book's index—instead of reading every page, you look up the topic and go directly to the relevant pages.

**Without index:** Full table scan (O(n))
**With index:** Direct lookup (O(log n) for B-tree)

### Trade-offs

| Benefit | Cost |
|---------|------|
| Faster SELECT queries | Slower INSERT/UPDATE/DELETE |
| Faster WHERE, JOIN, ORDER BY | Additional storage space |
| | Index maintenance overhead |

---

## Types of Indexes

### Primary Index

- Created on primary key
- Usually clustered (data physically ordered)
- One per table
- Automatically created with PRIMARY KEY constraint

### Secondary Index

- Created on non-primary key columns
- Non-clustered (separate structure pointing to data)
- Multiple per table
- Created manually for frequently queried columns

### Clustered vs Non-Clustered

| Clustered | Non-Clustered |
|-----------|---------------|
| Data physically sorted by index | Separate structure with pointers |
| One per table | Multiple per table |
| Faster for range queries | Extra lookup to get data |
| Slower inserts (maintain order) | Faster inserts |

**Interview Insight:** A table can have only one clustered index because data can only be physically sorted one way.

### Unique Index

Ensures all values in indexed column(s) are unique.

```sql
CREATE UNIQUE INDEX idx_email ON users(email);
```

### Composite Index

Index on multiple columns. Order matters!

```sql
CREATE INDEX idx_name_dept ON employees(last_name, department_id);

-- Uses index:
SELECT * FROM employees WHERE last_name = 'Smith';
SELECT * FROM employees WHERE last_name = 'Smith' AND department_id = 5;

-- Does NOT use index efficiently:
SELECT * FROM employees WHERE department_id = 5;  -- Wrong column order
```

**Leftmost Prefix Rule:** Composite index can be used for queries on leftmost columns.

### Covering Index

Index contains all columns needed by query. No need to access table data.

```sql
CREATE INDEX idx_covering ON orders(customer_id, order_date, total);

-- Covered query (all columns in index):
SELECT customer_id, order_date, total FROM orders WHERE customer_id = 100;
```

### Full-Text Index

For searching text content. Supports natural language queries.

```sql
CREATE FULLTEXT INDEX idx_content ON articles(title, body);

SELECT * FROM articles WHERE MATCH(title, body) AGAINST('database optimization');
```

---

## Index Data Structures

### B-Tree (Balanced Tree)

Most common index structure. Self-balancing tree with sorted keys.

**Properties:**
- All leaf nodes at same depth
- Nodes can have multiple keys
- Keys are sorted within nodes
- O(log n) search, insert, delete

**Structure:**
```
                    [50]
                   /    \
            [20, 30]    [70, 80]
           /   |   \    /   |   \
        [10] [25] [35] [60] [75] [90]
              ↓
           Data pointers
```

**Good for:**
- Equality queries (=)
- Range queries (<, >, BETWEEN)
- Sorting (ORDER BY)
- Prefix matching (LIKE 'abc%')

### B+ Tree

Variation of B-tree used by most databases.

**Differences from B-tree:**
- All data in leaf nodes only
- Leaf nodes linked (good for range scans)
- Internal nodes only store keys (more keys per node)

### Hash Index

Uses hash function to map keys to locations.

**Properties:**
- O(1) average lookup
- Only supports equality (=)
- No range queries
- No ordering

**Good for:**
- Exact match lookups
- Memory-based tables

### Bitmap Index

Uses bitmaps for each distinct value.

**Example:**
```
Gender column with values M, F:
M: 1 0 1 1 0 1 0 0 1 1
F: 0 1 0 0 1 0 1 1 0 0
```

**Good for:**
- Low cardinality columns (few distinct values)
- Data warehousing
- Complex AND/OR queries

**Bad for:**
- High cardinality columns
- Frequent updates

---

## Creating and Managing Indexes

### Creating Indexes

```sql
-- Basic index
CREATE INDEX idx_name ON employees(last_name);

-- Unique index
CREATE UNIQUE INDEX idx_email ON users(email);

-- Composite index
CREATE INDEX idx_composite ON orders(customer_id, order_date);

-- Descending index
CREATE INDEX idx_date_desc ON orders(order_date DESC);
```

### Dropping Indexes

```sql
DROP INDEX idx_name ON employees;
```

### Viewing Indexes

```sql
-- MySQL
SHOW INDEX FROM employees;

-- PostgreSQL
SELECT * FROM pg_indexes WHERE tablename = 'employees';

-- SQL Server
EXEC sp_helpindex 'employees';
```

---

## Query Optimization

### Query Execution Plan

Shows how database executes a query. Essential for optimization.

```sql
-- MySQL
EXPLAIN SELECT * FROM employees WHERE department_id = 5;

-- PostgreSQL
EXPLAIN ANALYZE SELECT * FROM employees WHERE department_id = 5;

-- SQL Server
SET SHOWPLAN_ALL ON;
SELECT * FROM employees WHERE department_id = 5;
```

### Reading Execution Plans

Key things to look for:
- **Table scan:** Reading entire table (bad for large tables)
- **Index scan:** Reading entire index
- **Index seek:** Direct lookup using index (good)
- **Join types:** Nested loop, hash join, merge join
- **Estimated rows:** How many rows optimizer expects

### Common Optimization Techniques

#### 1. Use Appropriate Indexes

```sql
-- Slow (no index on department_id)
SELECT * FROM employees WHERE department_id = 5;

-- Fast (with index)
CREATE INDEX idx_dept ON employees(department_id);
```

#### 2. Avoid SELECT *

```sql
-- Bad: Fetches all columns
SELECT * FROM employees WHERE id = 100;

-- Good: Only needed columns
SELECT name, salary FROM employees WHERE id = 100;
```

#### 3. Use WHERE Instead of HAVING

```sql
-- Bad: Filters after grouping
SELECT department_id, AVG(salary)
FROM employees
GROUP BY department_id
HAVING department_id IN (1, 2, 3);

-- Good: Filters before grouping
SELECT department_id, AVG(salary)
FROM employees
WHERE department_id IN (1, 2, 3)
GROUP BY department_id;
```

#### 4. Avoid Functions on Indexed Columns

```sql
-- Bad: Can't use index on hire_date
SELECT * FROM employees WHERE YEAR(hire_date) = 2023;

-- Good: Can use index
SELECT * FROM employees 
WHERE hire_date >= '2023-01-01' AND hire_date < '2024-01-01';
```

#### 5. Use EXISTS Instead of IN for Subqueries

```sql
-- Can be slow with large subquery result
SELECT * FROM orders 
WHERE customer_id IN (SELECT id FROM customers WHERE country = 'USA');

-- Often faster
SELECT * FROM orders o
WHERE EXISTS (SELECT 1 FROM customers c 
              WHERE c.id = o.customer_id AND c.country = 'USA');
```

#### 6. Optimize JOINs

```sql
-- Ensure join columns are indexed
CREATE INDEX idx_orders_customer ON orders(customer_id);
CREATE INDEX idx_customers_id ON customers(id);

-- Join on indexed columns
SELECT o.*, c.name
FROM orders o
JOIN customers c ON o.customer_id = c.id;
```

#### 7. Use LIMIT for Large Results

```sql
-- Fetch only what you need
SELECT * FROM logs ORDER BY created_at DESC LIMIT 100;
```

#### 8. Avoid OR on Different Columns

```sql
-- May not use indexes efficiently
SELECT * FROM employees WHERE department_id = 5 OR location_id = 10;

-- Consider UNION
SELECT * FROM employees WHERE department_id = 5
UNION
SELECT * FROM employees WHERE location_id = 10;
```

---

## Query Optimizer

The query optimizer determines the most efficient way to execute a query.

### Optimization Steps

1. **Parse:** Check syntax, validate objects
2. **Transform:** Rewrite query (view expansion, subquery flattening)
3. **Optimize:** Generate execution plans, estimate costs, choose best plan
4. **Execute:** Run the chosen plan

### Cost-Based Optimization

Optimizer estimates cost based on:
- Table statistics (row count, data distribution)
- Index availability
- I/O cost
- CPU cost
- Memory usage

### Statistics

Databases maintain statistics about data distribution.

```sql
-- Update statistics (MySQL)
ANALYZE TABLE employees;

-- Update statistics (PostgreSQL)
ANALYZE employees;

-- Update statistics (SQL Server)
UPDATE STATISTICS employees;
```

**Stale statistics lead to poor query plans!**

---

## Index Selection Guidelines

### When to Create Indexes

- Columns in WHERE clauses
- Columns in JOIN conditions
- Columns in ORDER BY
- Columns in GROUP BY
- Foreign key columns
- Columns with high selectivity (many unique values)

### When NOT to Create Indexes

- Small tables (full scan is fast enough)
- Columns with low selectivity (few unique values)
- Columns rarely used in queries
- Tables with heavy INSERT/UPDATE/DELETE
- Columns frequently updated

### Index Maintenance

- Rebuild fragmented indexes periodically
- Remove unused indexes
- Monitor index usage statistics

```sql
-- Check index fragmentation (SQL Server)
SELECT * FROM sys.dm_db_index_physical_stats(DB_ID(), NULL, NULL, NULL, 'LIMITED');

-- Rebuild index
ALTER INDEX idx_name ON employees REBUILD;
```

---

## Key Takeaways

1. **Index Basics:**
   - Speeds up reads, slows down writes
   - B+ tree is most common structure
   - One clustered index per table, multiple non-clustered

2. **Index Types:**
   - Primary, secondary, unique, composite
   - Clustered (data sorted) vs non-clustered (pointers)
   - Covering index avoids table lookup

3. **Composite Index:**
   - Order matters (leftmost prefix rule)
   - (A, B, C) can help queries on A, (A,B), or (A,B,C)
   - Not efficient for queries on B or C alone

4. **Query Optimization:**
   - Use EXPLAIN to see execution plan
   - Avoid SELECT *, functions on indexed columns
   - Ensure JOIN columns are indexed
   - Keep statistics updated

5. **Index Selection:**
   - Index columns in WHERE, JOIN, ORDER BY
   - Don't over-index (hurts writes)
   - Monitor and remove unused indexes

6. **B-Tree vs Hash:**
   - B-tree: Range queries, sorting, prefix matching
   - Hash: Only equality, O(1) lookup

7. **For C++ Developers:** When writing database queries in your application, understand how indexes affect performance. Use parameterized queries (prepared statements) which can be cached and reused. Profile slow queries and add appropriate indexes.
