# Chapter 9: Advanced Topics

## Stored Procedures

A stored procedure is a **precompiled collection of SQL statements** stored in the database. It can accept parameters, perform operations, and return results.

### Benefits

- **Performance:** Compiled once, executed many times
- **Security:** Grant execute permission without table access
- **Maintainability:** Centralized business logic
- **Reduced network traffic:** Single call instead of multiple queries

### Creating Stored Procedures

```sql
-- MySQL syntax
DELIMITER //
CREATE PROCEDURE GetEmployeesByDept(IN dept_id INT)
BEGIN
    SELECT emp_id, name, salary
    FROM employees
    WHERE department_id = dept_id
    ORDER BY name;
END //
DELIMITER ;

-- Call the procedure
CALL GetEmployeesByDept(5);
```

### Parameters

- **IN:** Input parameter (default)
- **OUT:** Output parameter
- **INOUT:** Both input and output

```sql
CREATE PROCEDURE TransferFunds(
    IN from_account INT,
    IN to_account INT,
    IN amount DECIMAL(10,2),
    OUT success BOOLEAN
)
BEGIN
    DECLARE from_balance DECIMAL(10,2);
    
    START TRANSACTION;
    
    SELECT balance INTO from_balance FROM accounts WHERE account_id = from_account FOR UPDATE;
    
    IF from_balance >= amount THEN
        UPDATE accounts SET balance = balance - amount WHERE account_id = from_account;
        UPDATE accounts SET balance = balance + amount WHERE account_id = to_account;
        SET success = TRUE;
        COMMIT;
    ELSE
        SET success = FALSE;
        ROLLBACK;
    END IF;
END;
```

---

## Triggers

A trigger is a **stored procedure that automatically executes** when a specific event occurs on a table.

### Trigger Events

- **BEFORE INSERT/UPDATE/DELETE:** Execute before the operation
- **AFTER INSERT/UPDATE/DELETE:** Execute after the operation

### Use Cases

- Audit logging
- Data validation
- Maintaining derived data
- Enforcing complex business rules

### Creating Triggers

```sql
-- Audit trigger
CREATE TRIGGER employee_audit_trigger
AFTER UPDATE ON employees
FOR EACH ROW
BEGIN
    IF OLD.salary != NEW.salary THEN
        INSERT INTO employee_audit (emp_id, field_name, old_value, new_value, changed_at)
        VALUES (NEW.emp_id, 'salary', OLD.salary, NEW.salary, NOW());
    END IF;
END;

-- Validation trigger
CREATE TRIGGER check_salary_before_insert
BEFORE INSERT ON employees
FOR EACH ROW
BEGIN
    IF NEW.salary < 0 THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Salary cannot be negative';
    END IF;
END;
```

### Trigger Considerations

- Can impact performance (execute on every row)
- Can be hard to debug
- Can cause cascading effects
- Use sparingly for critical logic only

---

## Cursors

A cursor allows **row-by-row processing** of query results. Useful when set-based operations aren't possible.

### Cursor Operations

1. **DECLARE:** Define the cursor and its query
2. **OPEN:** Execute the query
3. **FETCH:** Retrieve rows one at a time
4. **CLOSE:** Release resources

```sql
CREATE PROCEDURE ProcessEmployees()
BEGIN
    DECLARE done INT DEFAULT FALSE;
    DECLARE emp_id INT;
    DECLARE emp_salary DECIMAL(10,2);
    
    DECLARE emp_cursor CURSOR FOR
        SELECT emp_id, salary FROM employees WHERE department_id = 5;
    
    DECLARE CONTINUE HANDLER FOR NOT FOUND SET done = TRUE;
    
    OPEN emp_cursor;
    
    read_loop: LOOP
        FETCH emp_cursor INTO emp_id, emp_salary;
        IF done THEN
            LEAVE read_loop;
        END IF;
        
        -- Process each row
        IF emp_salary < 50000 THEN
            UPDATE employees SET salary = salary * 1.1 WHERE emp_id = emp_id;
        END IF;
    END LOOP;
    
    CLOSE emp_cursor;
END;
```

**Note:** Cursors are slow. Prefer set-based operations when possible.

---

## Database Security

### Authentication

Verifying user identity.

- Username/password
- Certificate-based
- Integrated (OS authentication)
- Multi-factor

### Authorization

Controlling what authenticated users can do.

#### Privileges

```sql
-- Grant privileges
GRANT SELECT, INSERT ON employees TO 'app_user'@'localhost';
GRANT ALL PRIVILEGES ON database.* TO 'admin'@'localhost';

-- Revoke privileges
REVOKE INSERT ON employees FROM 'app_user'@'localhost';

-- Grant with grant option
GRANT SELECT ON employees TO 'manager'@'localhost' WITH GRANT OPTION;
```

#### Roles

Group privileges for easier management.

```sql
-- Create role
CREATE ROLE 'read_only';
GRANT SELECT ON database.* TO 'read_only';

-- Assign role to user
GRANT 'read_only' TO 'report_user'@'localhost';
```

### Row-Level Security

Restrict access to specific rows.

```sql
-- PostgreSQL example
CREATE POLICY employee_policy ON employees
    FOR SELECT
    USING (department_id = current_user_dept());

ALTER TABLE employees ENABLE ROW LEVEL SECURITY;
```

### SQL Injection Prevention

**Vulnerable code:**
```cpp
string query = "SELECT * FROM users WHERE name = '" + userInput + "'";
// If userInput = "'; DROP TABLE users; --"
// Query becomes: SELECT * FROM users WHERE name = ''; DROP TABLE users; --'
```

**Prevention:**
1. **Parameterized queries (prepared statements)**
```cpp
PreparedStatement stmt = conn.prepareStatement("SELECT * FROM users WHERE name = ?");
stmt.setString(1, userInput);
```

2. **Input validation**
3. **Least privilege principle**
4. **Escape special characters**

### Encryption

**At rest:** Encrypt stored data (TDE - Transparent Data Encryption)

**In transit:** Use TLS/SSL for connections

**Column-level:** Encrypt sensitive columns
```sql
INSERT INTO users (name, ssn) VALUES ('Alice', AES_ENCRYPT('123-45-6789', 'secret_key'));
```

---

## Backup and Recovery

### Backup Types

#### Full Backup

Complete copy of entire database.

**Pros:** Simple restore
**Cons:** Time and space consuming

#### Incremental Backup

Only changes since last backup (full or incremental).

**Pros:** Fast, less storage
**Cons:** Restore requires all increments

#### Differential Backup

Changes since last full backup.

**Pros:** Faster restore than incremental
**Cons:** Grows over time

### Backup Strategies

**Common strategy:** Full weekly + differential daily

```
Sun: Full backup
Mon: Differential (changes since Sun)
Tue: Differential (changes since Sun)
...
Sat: Differential (changes since Sun)
Sun: Full backup
```

### Point-in-Time Recovery

Restore to specific moment using transaction logs.

1. Restore last full backup
2. Apply transaction logs up to desired point

### High Availability

#### Replication

- Master-slave for read scaling
- Master-master for write availability

#### Failover

Automatic switch to standby server on failure.

#### Clustering

Multiple servers acting as single system.

---

## Query Processing

### Query Execution Steps

1. **Parsing:** Check syntax, validate objects
2. **Translation:** Convert to internal representation
3. **Optimization:** Generate and evaluate execution plans
4. **Execution:** Run the chosen plan

### Join Algorithms

#### Nested Loop Join

For each row in outer table, scan inner table.

```
for each row r in R:
    for each row s in S:
        if r.key == s.key:
            output (r, s)
```

**Complexity:** O(n × m)
**Good for:** Small tables, indexed inner table

#### Hash Join

Build hash table on smaller table, probe with larger.

```
1. Build hash table on R (smaller)
2. For each row in S, probe hash table
```

**Complexity:** O(n + m)
**Good for:** Large tables, equality joins, no indexes

#### Merge Join

Sort both tables, merge sorted results.

```
1. Sort R on join key
2. Sort S on join key
3. Merge sorted lists
```

**Complexity:** O(n log n + m log m)
**Good for:** Already sorted data, range joins

### Query Hints

Override optimizer decisions (use sparingly).

```sql
-- Force index
SELECT * FROM employees USE INDEX (idx_dept) WHERE department_id = 5;

-- Force join order
SELECT /*+ LEADING(e d) */ * FROM employees e JOIN departments d ON e.dept_id = d.id;
```

---

## Partitioning

Dividing large tables into smaller, manageable pieces.

### Horizontal Partitioning

Split rows across partitions.

#### Range Partitioning

```sql
CREATE TABLE orders (
    order_id INT,
    order_date DATE,
    amount DECIMAL(10,2)
)
PARTITION BY RANGE (YEAR(order_date)) (
    PARTITION p2021 VALUES LESS THAN (2022),
    PARTITION p2022 VALUES LESS THAN (2023),
    PARTITION p2023 VALUES LESS THAN (2024),
    PARTITION p_future VALUES LESS THAN MAXVALUE
);
```

#### List Partitioning

```sql
CREATE TABLE customers (
    customer_id INT,
    name VARCHAR(100),
    region VARCHAR(20)
)
PARTITION BY LIST (region) (
    PARTITION p_east VALUES IN ('NY', 'NJ', 'CT'),
    PARTITION p_west VALUES IN ('CA', 'WA', 'OR'),
    PARTITION p_central VALUES IN ('TX', 'IL', 'OH')
);
```

#### Hash Partitioning

```sql
CREATE TABLE logs (
    log_id INT,
    message TEXT,
    created_at TIMESTAMP
)
PARTITION BY HASH (log_id)
PARTITIONS 4;
```

### Vertical Partitioning

Split columns across tables.

```sql
-- Frequently accessed columns
CREATE TABLE employee_basic (emp_id, name, department_id);

-- Rarely accessed columns
CREATE TABLE employee_details (emp_id, address, emergency_contact, notes);
```

### Partitioning Benefits

- Improved query performance (partition pruning)
- Easier maintenance (backup/archive by partition)
- Parallel processing

---

## Data Warehousing Concepts

### OLTP vs OLAP

| OLTP | OLAP |
|------|------|
| Transactional | Analytical |
| Current data | Historical data |
| Normalized | Denormalized |
| Many small transactions | Few complex queries |
| Row-oriented | Column-oriented |

### Star Schema

Central fact table surrounded by dimension tables.

```
           ┌──────────┐
           │ DimTime  │
           └────┬─────┘
                │
┌──────────┐    │    ┌───────────┐
│DimProduct├────┼────┤FactSales  │
└──────────┘    │    └─────┬─────┘
                │          │
           ┌────┴─────┐    │
           │DimCustomer│───┘
           └──────────┘
```

### Snowflake Schema

Normalized dimension tables (dimensions have sub-dimensions).

### ETL (Extract, Transform, Load)

Process of moving data from source systems to data warehouse.

1. **Extract:** Pull data from sources
2. **Transform:** Clean, validate, aggregate
3. **Load:** Insert into warehouse

---

## Key Takeaways

1. **Stored Procedures:**
   - Precompiled SQL for performance
   - Centralized business logic
   - IN/OUT/INOUT parameters

2. **Triggers:**
   - Automatic execution on events
   - Use for audit, validation
   - Can impact performance

3. **Security:**
   - Authentication + Authorization
   - Use parameterized queries (prevent SQL injection)
   - Encrypt sensitive data

4. **Backup:**
   - Full + differential/incremental strategy
   - Point-in-time recovery with logs
   - Test restores regularly

5. **Query Processing:**
   - Nested loop, hash join, merge join
   - Optimizer chooses based on statistics
   - Use hints sparingly

6. **Partitioning:**
   - Range, list, hash partitioning
   - Improves performance and maintenance
   - Choose partition key carefully

7. **Data Warehousing:**
   - OLAP for analytics
   - Star/snowflake schemas
   - ETL for data movement

8. **For C++ Developers:** Use stored procedures for complex operations to reduce network roundtrips. Always use parameterized queries to prevent SQL injection. Understand backup strategies for applications that manage critical data.
