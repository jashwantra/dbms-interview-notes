# Chapter 1: Database Fundamentals

## What is a Database?

A database is an **organized collection of structured data** stored electronically. It allows efficient storage, retrieval, modification, and deletion of data. Think of it as a sophisticated filing system that can handle millions of records and serve multiple users simultaneously.

**Why not just use files?**
- Files don't handle concurrent access well
- No built-in data integrity constraints
- Difficult to query complex relationships
- No transaction support
- Redundancy and inconsistency issues

---

## Database Management System (DBMS)

A DBMS is **software that manages databases**. It provides an interface between users/applications and the database, handling all the complexity of data storage and retrieval.

### DBMS Functions

- **Data Definition:** Create, modify, delete database structures
- **Data Manipulation:** Insert, update, delete, query data
- **Data Security:** Authentication, authorization, encryption
- **Data Integrity:** Enforce constraints and rules
- **Concurrency Control:** Handle multiple simultaneous users
- **Backup and Recovery:** Protect against data loss

### Popular DBMS

| Type | Examples |
|------|----------|
| **Relational** | MySQL, PostgreSQL, Oracle, SQL Server |
| **Document** | MongoDB, CouchDB |
| **Key-Value** | Redis, DynamoDB |
| **Column-Family** | Cassandra, HBase |
| **Graph** | Neo4j, Amazon Neptune |

---

## Database Architecture

### Three-Schema Architecture

This architecture separates user views from physical storage:

```
┌─────────────────────────────────────┐
│     External Level (Views)          │  ← User-specific views
├─────────────────────────────────────┤
│     Conceptual Level (Logical)      │  ← Overall database structure
├─────────────────────────────────────┤
│     Internal Level (Physical)       │  ← How data is stored
└─────────────────────────────────────┘
```

**External Level:** Different views for different users. A customer sees their orders; admin sees all orders.

**Conceptual Level:** Logical structure of entire database—tables, relationships, constraints. Independent of physical storage.

**Internal Level:** Physical storage details—file organization, indexing, compression.

### Data Independence

**Logical Data Independence:** Changes to conceptual schema don't affect external views. Add a column without breaking applications.

**Physical Data Independence:** Changes to internal schema don't affect conceptual schema. Change storage format without changing table structure.

**Interview Insight:** Data independence is a key benefit of the three-schema architecture. It allows changes at one level without affecting others.

---

## Data Models

A data model defines how data is structured, stored, and manipulated.

### Hierarchical Model

Data organized in tree structure. Parent-child relationships. Each child has exactly one parent.

**Example:** File system, organizational charts

**Limitations:** Can't represent many-to-many relationships easily.

### Network Model

Extension of hierarchical. Allows multiple parents (many-to-many relationships).

**Limitations:** Complex pointer-based navigation.

### Relational Model

Data organized in **tables (relations)**. Most widely used model.

**Key concepts:**
- Tables with rows and columns
- Primary keys identify rows uniquely
- Foreign keys establish relationships
- SQL for querying

### Object-Oriented Model

Combines database with object-oriented programming. Objects, classes, inheritance.

**Use case:** Complex data types, multimedia.

### Document Model

Data stored as documents (JSON, BSON). Schema-flexible.

**Example:** MongoDB

**Use case:** Content management, catalogs, user profiles.

---

## Relational Model Basics

The relational model, proposed by E.F. Codd in 1970, is the foundation of most databases today.

### Key Terminology

| Term | Definition |
|------|------------|
| **Relation** | A table |
| **Tuple** | A row (record) |
| **Attribute** | A column (field) |
| **Domain** | Set of allowed values for an attribute |
| **Degree** | Number of attributes (columns) |
| **Cardinality** | Number of tuples (rows) |
| **Schema** | Structure definition (table name + attributes) |

### Example

```
Employee Table (Relation)
┌────────┬──────────┬────────────┬────────┐
│ emp_id │ name     │ department │ salary │  ← Attributes
├────────┼──────────┼────────────┼────────┤
│ 101    │ Alice    │ Engineering│ 80000  │  ← Tuple
│ 102    │ Bob      │ Marketing  │ 65000  │
│ 103    │ Charlie  │ Engineering│ 75000  │
└────────┴──────────┴────────────┴────────┘

Schema: Employee(emp_id, name, department, salary)
Degree: 4
Cardinality: 3
```

---

## Keys in Relational Databases

Keys are crucial for identifying records and establishing relationships.

### Super Key

Any set of attributes that uniquely identifies a tuple. May contain extra attributes.

**Example:** {emp_id}, {emp_id, name}, {emp_id, name, department} are all super keys if emp_id is unique.

### Candidate Key

Minimal super key—no subset is also a super key. A table can have multiple candidate keys.

**Example:** If both emp_id and email are unique, both are candidate keys.

### Primary Key

The chosen candidate key to uniquely identify records. Cannot be NULL.

**Example:** emp_id chosen as primary key.

### Alternate Key

Candidate keys not chosen as primary key.

**Example:** If emp_id is primary key, email is alternate key.

### Foreign Key

An attribute that references the primary key of another table. Establishes relationships between tables.

**Example:**
```
Employee(emp_id, name, dept_id)
Department(dept_id, dept_name)

dept_id in Employee is a foreign key referencing Department.
```

### Composite Key

Primary key consisting of multiple attributes.

**Example:** In an OrderItems table, (order_id, product_id) together form the primary key.

**Interview Insight:** Know the difference between super key, candidate key, and primary key. Primary key is the chosen candidate key; candidate keys are minimal super keys.

---

## Integrity Constraints

Constraints ensure data validity and consistency.

### Entity Integrity

Primary key cannot be NULL. Every row must be uniquely identifiable.

### Referential Integrity

Foreign key must reference an existing primary key or be NULL. Prevents orphan records.

**Actions on violation:**
- **CASCADE:** Delete/update related records
- **SET NULL:** Set foreign key to NULL
- **SET DEFAULT:** Set to default value
- **RESTRICT/NO ACTION:** Prevent the operation

### Domain Constraints

Values must be within the defined domain (data type, range, format).

**Example:** Age must be positive integer, email must match pattern.

### Check Constraints

Custom conditions that must be true.

**Example:** `CHECK (salary > 0)`, `CHECK (end_date > start_date)`

### Unique Constraints

Values in a column (or combination) must be unique. Unlike primary key, can have NULLs.

### NOT NULL Constraint

Column cannot contain NULL values.

---

## Database Users and Roles

### Database Administrator (DBA)

- Manages database system
- Creates users, assigns permissions
- Performance tuning
- Backup and recovery
- Security management

### Application Programmer

- Writes applications that access database
- Uses SQL embedded in programming languages
- Designs queries and transactions

### End User

- Uses applications to access data
- May use query tools for ad-hoc queries
- Doesn't need to know database internals

---

## ACID Properties

ACID properties ensure reliable transaction processing.

### Atomicity

Transaction is **all or nothing**. Either all operations complete successfully, or none do.

**Example:** Money transfer—debit and credit must both succeed or both fail.

### Consistency

Transaction brings database from one valid state to another. All constraints are satisfied.

**Example:** After transfer, total money in system remains same.

### Isolation

Concurrent transactions don't interfere with each other. Each transaction sees consistent data.

**Example:** Two transfers happening simultaneously don't see partial results of each other.

### Durability

Once committed, changes are permanent. Survives system crashes.

**Example:** After successful transfer confirmation, data persists even if server crashes.

**Interview Insight:** ACID is fundamental to relational databases. Be ready to explain each property with examples.

---

## Key Takeaways

1. **Database vs DBMS:**
   - Database is organized data collection
   - DBMS is software that manages databases

2. **Three-Schema Architecture:**
   - External (user views), Conceptual (logical), Internal (physical)
   - Provides data independence

3. **Relational Model:**
   - Data in tables (relations)
   - Rows are tuples, columns are attributes
   - SQL for querying

4. **Keys:**
   - Primary key: Unique identifier, no NULLs
   - Foreign key: References another table's primary key
   - Candidate key: Minimal super key

5. **Integrity Constraints:**
   - Entity integrity: Primary key not NULL
   - Referential integrity: Foreign keys reference existing records
   - Domain, check, unique, NOT NULL constraints

6. **ACID Properties:**
   - Atomicity: All or nothing
   - Consistency: Valid state to valid state
   - Isolation: Transactions don't interfere
   - Durability: Committed changes persist

7. **For C++ Developers:** Understanding database fundamentals helps when designing data models, writing efficient queries, and integrating databases with applications using libraries like MySQL Connector/C++ or libpq.
