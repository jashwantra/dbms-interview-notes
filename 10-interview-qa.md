# Chapter 10: Interview Q&A Compilation

## Frequently Asked Questions

This chapter compiles the most commonly asked DBMS questions in software engineering interviews.

---

## Fundamentals

### Q1: What is the difference between DBMS and RDBMS?

**Answer:**
- **DBMS:** Software to manage databases. Data can be stored in files, hierarchical, or network format.
- **RDBMS:** Relational DBMS. Data stored in tables with rows and columns. Supports relationships via foreign keys, SQL queries, and ACID properties.

All RDBMS are DBMS, but not all DBMS are RDBMS.

### Q2: What are ACID properties?

**Answer:**
- **Atomicity:** Transaction is all or nothing
- **Consistency:** Database moves from valid state to valid state
- **Isolation:** Concurrent transactions don't interfere
- **Durability:** Committed changes are permanent

### Q3: What is the difference between primary key and unique key?

**Answer:**
| Primary Key | Unique Key |
|-------------|------------|
| Only one per table | Multiple allowed |
| Cannot be NULL | Can have one NULL |
| Creates clustered index (usually) | Creates non-clustered index |
| Identifies each row uniquely | Ensures column uniqueness |

### Q4: What is a foreign key?

**Answer:** A foreign key is a column (or set of columns) that references the primary key of another table. It establishes a relationship between tables and enforces referential integrity.

```sql
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);
```

---

## Normalization

### Q5: What is normalization? Why is it needed?

**Answer:** Normalization is organizing data to reduce redundancy and improve integrity.

**Benefits:**
- Eliminates data redundancy
- Prevents update, insert, delete anomalies
- Ensures data consistency
- Reduces storage space

### Q6: Explain the normal forms.

**Answer:**
- **1NF:** Atomic values, no repeating groups
- **2NF:** 1NF + no partial dependencies (non-key depends on entire key)
- **3NF:** 2NF + no transitive dependencies (non-key depends only on key)
- **BCNF:** Every determinant is a candidate key

**Memory aid for 3NF:** "Every non-key attribute depends on the key, the whole key, and nothing but the key."

### Q7: What is denormalization?

**Answer:** Intentionally adding redundancy to improve read performance. Used in:
- Read-heavy workloads
- Data warehousing
- Reporting systems

Trade-off: Faster reads but slower writes and potential inconsistency.

---

## SQL

### Q8: What is the difference between WHERE and HAVING?

**Answer:**
| WHERE | HAVING |
|-------|--------|
| Filters rows before grouping | Filters groups after grouping |
| Cannot use aggregate functions | Can use aggregate functions |
| Used with SELECT, UPDATE, DELETE | Used only with SELECT + GROUP BY |

```sql
-- WHERE filters rows
SELECT * FROM employees WHERE salary > 50000;

-- HAVING filters groups
SELECT department_id, AVG(salary)
FROM employees
GROUP BY department_id
HAVING AVG(salary) > 50000;
```

### Q9: What is the difference between DELETE, TRUNCATE, and DROP?

**Answer:**
| DELETE | TRUNCATE | DROP |
|--------|----------|------|
| DML command | DDL command | DDL command |
| Removes specific rows | Removes all rows | Removes table |
| Can use WHERE | No WHERE | N/A |
| Can be rolled back | Usually cannot | Cannot |
| Slower (logs each row) | Faster | Fastest |
| Triggers fire | Triggers don't fire | N/A |

### Q10: Explain different types of JOINs.

**Answer:**
- **INNER JOIN:** Only matching rows from both tables
- **LEFT JOIN:** All rows from left + matching from right (NULL if no match)
- **RIGHT JOIN:** All rows from right + matching from left
- **FULL OUTER JOIN:** All rows from both tables
- **CROSS JOIN:** Cartesian product (every row with every row)
- **SELF JOIN:** Table joined with itself

### Q11: What is a subquery? What are correlated subqueries?

**Answer:** A subquery is a query nested inside another query.

**Correlated subquery:** References columns from outer query. Executes once per outer row.

```sql
-- Regular subquery (executes once)
SELECT * FROM employees WHERE salary > (SELECT AVG(salary) FROM employees);

-- Correlated subquery (executes per row)
SELECT * FROM employees e
WHERE salary > (SELECT AVG(salary) FROM employees WHERE department_id = e.department_id);
```

Correlated subqueries can be slow; consider JOINs as alternative.

### Q12: What are window functions?

**Answer:** Functions that perform calculations across a set of rows related to current row, without grouping.

```sql
SELECT name, salary,
       ROW_NUMBER() OVER (ORDER BY salary DESC) as rank,
       AVG(salary) OVER (PARTITION BY department_id) as dept_avg
FROM employees;
```

Common functions: ROW_NUMBER, RANK, DENSE_RANK, LAG, LEAD, SUM, AVG

---

## Transactions and Concurrency

### Q13: What are isolation levels?

**Answer:**
| Level | Dirty Read | Non-Repeatable Read | Phantom Read |
|-------|------------|---------------------|--------------|
| Read Uncommitted | Yes | Yes | Yes |
| Read Committed | No | Yes | Yes |
| Repeatable Read | No | No | Yes |
| Serializable | No | No | No |

Higher isolation = more consistency, less concurrency.

### Q14: What is a deadlock? How do you prevent it?

**Answer:** Deadlock occurs when two or more transactions wait for each other to release locks.

**Prevention:**
- Lock ordering (always acquire locks in same order)
- Lock timeout
- Deadlock detection (wait-for graph)

**Resolution:** Abort one transaction (victim) and retry.

### Q15: What is the difference between optimistic and pessimistic locking?

**Answer:**
- **Pessimistic:** Lock data when reading, hold until done. Prevents conflicts but reduces concurrency.
- **Optimistic:** Don't lock when reading. Check for conflicts before committing. Better concurrency but may need retries.

Use pessimistic for high-conflict scenarios, optimistic for low-conflict.

---

## Indexing

### Q16: What is an index? When should you use it?

**Answer:** An index is a data structure that improves query speed by allowing direct lookup instead of full table scan.

**Use indexes on:**
- Columns in WHERE clauses
- JOIN columns
- ORDER BY columns
- Columns with high selectivity

**Avoid indexes on:**
- Small tables
- Columns with low selectivity
- Frequently updated columns
- Tables with heavy writes

### Q17: What is the difference between clustered and non-clustered index?

**Answer:**
| Clustered | Non-Clustered |
|-----------|---------------|
| Data physically sorted by index | Separate structure with pointers |
| One per table | Multiple per table |
| Faster for range queries | Extra lookup needed |
| Slower inserts (maintain order) | Faster inserts |

### Q18: What is a composite index? What is the leftmost prefix rule?

**Answer:** Composite index is an index on multiple columns.

**Leftmost prefix rule:** Index (A, B, C) can be used for:
- Queries on A
- Queries on A and B
- Queries on A, B, and C

Cannot efficiently use for queries on B alone or C alone.

### Q19: What is a covering index?

**Answer:** An index that contains all columns needed by a query. The query can be satisfied entirely from the index without accessing the table.

```sql
CREATE INDEX idx_covering ON orders(customer_id, order_date, total);

-- This query is "covered"
SELECT customer_id, order_date, total FROM orders WHERE customer_id = 100;
```

---

## Database Design

### Q20: What is an ER diagram?

**Answer:** Entity-Relationship diagram is a visual representation of database design showing:
- **Entities:** Tables (rectangles)
- **Attributes:** Columns (ovals)
- **Relationships:** Connections between entities (diamonds)
- **Cardinality:** 1:1, 1:N, M:N

### Q21: What are the different types of relationships?

**Answer:**
- **One-to-One (1:1):** Employee has one Passport
- **One-to-Many (1:N):** Department has many Employees
- **Many-to-Many (M:N):** Students enroll in Courses (requires junction table)

### Q22: How do you convert M:N relationship to tables?

**Answer:** Create a junction (bridge) table with foreign keys to both entities.

```sql
-- M:N: Students enroll in Courses
Students(student_id PK, name)
Courses(course_id PK, title)
Enrollments(student_id FK, course_id FK, grade)
            PK: (student_id, course_id)
```

---

## NoSQL

### Q23: What is the CAP theorem?

**Answer:** A distributed system can only guarantee two of three:
- **Consistency:** All nodes see same data
- **Availability:** Every request gets a response
- **Partition Tolerance:** System works despite network failures

Since partitions can happen, choose between CP (consistent) or AP (available).

### Q24: When would you use NoSQL over RDBMS?

**Answer:** Use NoSQL when:
- Schema changes frequently
- Horizontal scaling needed
- High write throughput required
- Data is hierarchical or graph-like
- Eventual consistency is acceptable

Use RDBMS when:
- Complex queries and joins needed
- Strong consistency required
- ACID transactions essential

### Q25: What are the types of NoSQL databases?

**Answer:**
- **Key-Value:** Redis, DynamoDB (caching, sessions)
- **Document:** MongoDB (flexible schema, content)
- **Column-Family:** Cassandra (time-series, analytics)
- **Graph:** Neo4j (relationships, social networks)

---

## Scenario-Based Questions

### S1: How would you optimize a slow query?

**Answer:**
1. Use EXPLAIN to see execution plan
2. Check if appropriate indexes exist
3. Avoid SELECT * (fetch only needed columns)
4. Avoid functions on indexed columns in WHERE
5. Consider query rewriting (JOINs vs subqueries)
6. Update table statistics
7. Consider partitioning for large tables

### S2: How would you design a database for an e-commerce application?

**Answer:**
Key tables:
- **Users:** user_id, name, email, password_hash
- **Products:** product_id, name, description, price, category_id
- **Categories:** category_id, name, parent_category_id
- **Orders:** order_id, user_id, order_date, status, total
- **OrderItems:** order_id, product_id, quantity, price
- **Addresses:** address_id, user_id, street, city, zip

Considerations:
- Index on frequently queried columns (user_id, product_id)
- Soft delete for orders (don't lose history)
- Denormalize product name in OrderItems (historical accuracy)

### S3: Database has become slow. How do you troubleshoot?

**Answer:**
1. **Identify slow queries:** Check slow query log
2. **Analyze execution plans:** Look for full table scans
3. **Check indexes:** Missing or unused indexes
4. **Review statistics:** Update if stale
5. **Check locks:** Blocking queries
6. **Monitor resources:** CPU, memory, disk I/O
7. **Consider scaling:** Read replicas, sharding

---

## Quick Revision Points

### SQL Command Categories
- **DDL:** CREATE, ALTER, DROP, TRUNCATE
- **DML:** SELECT, INSERT, UPDATE, DELETE
- **DCL:** GRANT, REVOKE
- **TCL:** COMMIT, ROLLBACK, SAVEPOINT

### Normal Forms Quick Check
- **1NF:** No multi-valued attributes
- **2NF:** No partial dependencies
- **3NF:** No transitive dependencies

### Index Types
- Clustered (one per table, data sorted)
- Non-clustered (multiple, pointers to data)
- Composite (multiple columns)
- Covering (includes all query columns)

### Join Types
- INNER: Matching only
- LEFT: All left + matching right
- RIGHT: All right + matching left
- FULL: All from both
- CROSS: Cartesian product

---

## Key Takeaways

1. **Know ACID:** Fundamental to relational databases

2. **Understand normalization:** 1NF, 2NF, 3NF and when to denormalize

3. **Master SQL:** JOINs, subqueries, aggregates, window functions

4. **Indexing:** Know when to use, clustered vs non-clustered, composite indexes

5. **Transactions:** Isolation levels, locking, deadlocks

6. **Design:** ER diagrams, cardinality, converting to schema

7. **NoSQL:** CAP theorem, types, when to use

8. **Optimization:** EXPLAIN, indexes, query rewriting
