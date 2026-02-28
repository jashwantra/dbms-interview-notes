# DBMS Interview Notes

Comprehensive Database Management System notes for **C++ developers** preparing for software engineering interviews.

---

## About These Notes

- **Target audience:** Software engineers with 1-2 years of experience
- **Tone:** Explanatory and discussion-friendly for interviews
- **Focus:** Technical concepts with practical insights
- **Structure:** Each chapter ends with Key Takeaways

---

## Table of Contents

| Chapter | File | Topics |
|---------|------|--------|
| 1 | [Database Fundamentals](01-database-fundamentals.md) | DBMS concepts, architecture, keys, ACID properties |
| 2 | [Relational Model and SQL](02-relational-model-sql.md) | DDL, DML, JOINs, subqueries, views, window functions |
| 3 | [Normalization](03-normalization.md) | 1NF, 2NF, 3NF, BCNF, denormalization |
| 4 | [Transactions and Concurrency](04-transactions-concurrency.md) | ACID, isolation levels, locking, deadlocks, MVCC |
| 5 | [Indexing and Query Optimization](05-indexing-query-optimization.md) | B-tree, index types, EXPLAIN, optimization techniques |
| 6 | [Storage and File Organization](06-storage-file-organization.md) | Disk structure, buffer management, RAID, compression |
| 7 | [NoSQL Databases](07-nosql-databases.md) | CAP theorem, key-value, document, column, graph DBs |
| 8 | [Database Design](08-database-design.md) | ER diagrams, cardinality, schema conversion, patterns |
| 9 | [Advanced Topics](09-advanced-topics.md) | Stored procedures, triggers, security, partitioning |
| 10 | [Interview Q&A](10-interview-qa.md) | 25+ frequently asked questions, scenarios |

---

## How to Use These Notes

### For Interview Preparation

1. **Read sequentially:** Chapters build on each other
2. **Focus on Key Takeaways:** Each chapter ends with a summary
3. **Practice explaining:** Use the explanatory tone in mock interviews
4. **Review Q&A chapter:** Contains most commonly asked questions

### Priority Topics

1. **Chapter 2:** SQL - heavily tested (JOINs, subqueries, window functions)
2. **Chapter 3:** Normalization - classic interview topic
3. **Chapter 4:** Transactions - ACID, isolation levels
4. **Chapter 5:** Indexing - performance optimization

### Quick Revision Before Interview

- Review Chapter 10 (Interview Q&A)
- Focus on: Normalization, JOINs, ACID, indexing
- Know: SQL syntax, isolation levels, CAP theorem

---

## Quick Reference

### SQL Command Categories

| Category | Commands | Purpose |
|----------|----------|---------|
| **DDL** | CREATE, ALTER, DROP, TRUNCATE | Define structure |
| **DML** | SELECT, INSERT, UPDATE, DELETE | Manipulate data |
| **DCL** | GRANT, REVOKE | Control access |
| **TCL** | COMMIT, ROLLBACK, SAVEPOINT | Manage transactions |

### Normal Forms

| NF | Rule |
|----|------|
| **1NF** | Atomic values, no repeating groups |
| **2NF** | 1NF + No partial dependencies |
| **3NF** | 2NF + No transitive dependencies |
| **BCNF** | Every determinant is a candidate key |

### JOIN Types

| Type | Returns |
|------|---------|
| **INNER** | Matching rows only |
| **LEFT** | All left + matching right |
| **RIGHT** | All right + matching left |
| **FULL** | All from both tables |
| **CROSS** | Cartesian product |

### ACID Properties

| Property | Meaning |
|----------|---------|
| **Atomicity** | All or nothing |
| **Consistency** | Valid state to valid state |
| **Isolation** | Transactions don't interfere |
| **Durability** | Committed changes persist |

### Isolation Levels

| Level | Dirty Read | Non-Repeatable | Phantom |
|-------|------------|----------------|---------|
| Read Uncommitted | Yes | Yes | Yes |
| Read Committed | No | Yes | Yes |
| Repeatable Read | No | No | Yes |
| Serializable | No | No | No |

---

## Study Plan

### Week 1: Fundamentals
- Day 1-2: Chapter 1 (Database Fundamentals)
- Day 3-4: Chapter 2 (SQL) - spend extra time here
- Day 5-7: Chapter 3 (Normalization)

### Week 2: Core Concepts
- Day 1-2: Chapter 4 (Transactions)
- Day 3-4: Chapter 5 (Indexing)
- Day 5-7: Chapter 6 (Storage)

### Week 3: Advanced & Review
- Day 1-2: Chapter 7 (NoSQL)
- Day 3-4: Chapters 8-9 (Design, Advanced)
- Day 5-7: Chapter 10 (Q&A revision)

---

## Tips for DBMS Interviews

1. **Write SQL on paper:** Practice without IDE
2. **Explain normalization:** Be ready to normalize a table step by step
3. **Know trade-offs:** Normalized vs denormalized, SQL vs NoSQL
4. **Discuss indexes:** When to use, types, impact on performance
5. **Understand transactions:** ACID, isolation levels, locking

---

## Additional Resources

- **SQL practice:** LeetCode, HackerRank SQL challenges
- **Database documentation:** MySQL, PostgreSQL official docs
- **Books:** "Database System Concepts" by Silberschatz

---

**Good luck with your interview!**
