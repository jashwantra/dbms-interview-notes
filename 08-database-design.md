# Chapter 8: Database Design

## Database Design Process

Database design is the process of creating a detailed data model for a database. Good design ensures data integrity, reduces redundancy, and supports application requirements.

### Design Phases

1. **Requirements Analysis:** Understand what data needs to be stored and how it will be used
2. **Conceptual Design:** Create high-level model (ER diagram)
3. **Logical Design:** Convert to relational schema
4. **Physical Design:** Optimize for performance (indexes, partitioning)

---

## Entity-Relationship (ER) Model

The ER model is a conceptual tool for database design, representing entities, attributes, and relationships.

### Components

#### Entities

An entity is a real-world object or concept that can be distinctly identified.

**Types:**
- **Strong Entity:** Exists independently (Employee, Product)
- **Weak Entity:** Depends on another entity for identification (OrderItem depends on Order)

#### Attributes

Properties that describe an entity.

**Types:**
- **Simple:** Atomic value (name, age)
- **Composite:** Can be divided (address → street, city, zip)
- **Derived:** Calculated from other attributes (age from birth_date)
- **Multi-valued:** Multiple values (phone_numbers)
- **Key:** Uniquely identifies entity (emp_id)

#### Relationships

Associations between entities.

**Degree:**
- Unary: Entity related to itself (Employee manages Employee)
- Binary: Two entities (Employee works_in Department)
- Ternary: Three entities (Supplier supplies Part to Project)

### ER Diagram Notation

```
┌─────────────┐         ┌─────────────┐
│  EMPLOYEE   │─────────│ DEPARTMENT  │
│─────────────│ works_in│─────────────│
│ emp_id (PK) │         │ dept_id (PK)│
│ name        │         │ dept_name   │
│ salary      │         │ location    │
└─────────────┘         └─────────────┘
```

---

## Cardinality and Participation

### Cardinality Ratios

Describes the number of entities that can participate in a relationship.

#### One-to-One (1:1)

Each entity in A relates to at most one entity in B, and vice versa.

**Example:** Employee has Passport
```
Employee 1 ←→ 1 Passport
```

#### One-to-Many (1:N)

One entity in A relates to many entities in B.

**Example:** Department has Employees
```
Department 1 ←→ N Employee
```

#### Many-to-Many (M:N)

Many entities in A relate to many entities in B.

**Example:** Student enrolls in Course
```
Student M ←→ N Course
```

### Participation Constraints

#### Total Participation

Every entity must participate in the relationship.

**Example:** Every Employee must work in a Department.

**Notation:** Double line in ER diagram

#### Partial Participation

Entity may or may not participate.

**Example:** An Employee may or may not manage a Department.

**Notation:** Single line in ER diagram

---

## Converting ER to Relational Schema

### Strong Entity

Create table with all attributes. Primary key becomes table's primary key.

```
Entity: Employee(emp_id, name, salary, hire_date)
Table:  Employee(emp_id PK, name, salary, hire_date)
```

### Weak Entity

Include primary key of owner entity as part of primary key.

```
Entity: OrderItem (weak, depends on Order)
Table:  OrderItem(order_id FK, item_number, product_id, quantity)
        PK: (order_id, item_number)
```

### One-to-One Relationship

Add foreign key to either table (preferably the one with total participation).

```
Employee(emp_id PK, name, passport_id FK UNIQUE)
Passport(passport_id PK, issue_date, expiry_date)
```

Or merge into single table if appropriate.

### One-to-Many Relationship

Add foreign key to the "many" side.

```
Department(dept_id PK, dept_name)
Employee(emp_id PK, name, dept_id FK)
```

### Many-to-Many Relationship

Create junction (bridge) table with foreign keys to both entities.

```
Student(student_id PK, name)
Course(course_id PK, title)
Enrollment(student_id FK, course_id FK, grade, enrollment_date)
           PK: (student_id, course_id)
```

### Multi-valued Attributes

Create separate table.

```
Employee(emp_id PK, name)
EmployeePhone(emp_id FK, phone_number)
              PK: (emp_id, phone_number)
```

### Composite Attributes

Flatten into simple attributes.

```
Address(street, city, state, zip) → 
Employee(emp_id, name, street, city, state, zip)
```

---

## Design Best Practices

### Naming Conventions

- Use consistent naming (snake_case or camelCase)
- Table names: Singular (Employee) or plural (Employees) - be consistent
- Primary keys: table_id or id
- Foreign keys: referenced_table_id
- Avoid reserved words

### Primary Key Selection

**Natural Key:** Real-world identifier (SSN, email)
- Pros: Meaningful, no extra column
- Cons: May change, privacy concerns, may not exist

**Surrogate Key:** System-generated (auto-increment, UUID)
- Pros: Never changes, always available, simple
- Cons: No meaning, extra column

**Recommendation:** Use surrogate keys for most tables. Add unique constraints on natural keys.

### Foreign Key Constraints

Always define foreign key constraints:
```sql
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT NOT NULL,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
        ON DELETE RESTRICT
        ON UPDATE CASCADE
);
```

### NULL Handling

- Use NOT NULL when value is required
- Avoid NULLs in primary keys (not allowed)
- Consider default values instead of NULL
- Be careful with NULL in comparisons (NULL != NULL)

---

## Common Design Patterns

### Self-Referencing (Hierarchical Data)

Employee-Manager relationship:

```sql
CREATE TABLE employees (
    emp_id INT PRIMARY KEY,
    name VARCHAR(100),
    manager_id INT,
    FOREIGN KEY (manager_id) REFERENCES employees(emp_id)
);
```

### Polymorphic Associations

Multiple tables referencing same table.

**Option 1: Separate foreign keys**
```sql
CREATE TABLE comments (
    comment_id INT PRIMARY KEY,
    content TEXT,
    post_id INT,
    photo_id INT,
    CHECK (post_id IS NOT NULL OR photo_id IS NOT NULL)
);
```

**Option 2: Type column**
```sql
CREATE TABLE comments (
    comment_id INT PRIMARY KEY,
    content TEXT,
    commentable_type VARCHAR(50),  -- 'post' or 'photo'
    commentable_id INT
);
```

### Audit Trail

Track changes to data:

```sql
CREATE TABLE employee_audit (
    audit_id INT PRIMARY KEY AUTO_INCREMENT,
    emp_id INT,
    field_name VARCHAR(50),
    old_value VARCHAR(255),
    new_value VARCHAR(255),
    changed_by INT,
    changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Soft Delete

Mark records as deleted instead of removing:

```sql
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100),
    is_deleted BOOLEAN DEFAULT FALSE,
    deleted_at TIMESTAMP NULL
);

-- Query active users
SELECT * FROM users WHERE is_deleted = FALSE;
```

### Temporal Data

Track data over time:

```sql
CREATE TABLE product_prices (
    product_id INT,
    price DECIMAL(10,2),
    effective_from DATE,
    effective_to DATE,
    PRIMARY KEY (product_id, effective_from)
);
```

---

## Anti-Patterns to Avoid

### Entity-Attribute-Value (EAV)

Storing attributes as rows instead of columns.

```sql
-- Anti-pattern
CREATE TABLE attributes (
    entity_id INT,
    attribute_name VARCHAR(50),
    attribute_value VARCHAR(255)
);
```

**Problems:**
- No type safety
- Can't enforce constraints
- Complex queries
- Poor performance

**When acceptable:** Truly dynamic attributes, user-defined fields

### Storing Lists as Comma-Separated Values

```sql
-- Anti-pattern
CREATE TABLE users (
    user_id INT,
    name VARCHAR(100),
    phone_numbers VARCHAR(255)  -- "123-456,789-012,345-678"
);
```

**Problems:**
- Violates 1NF
- Can't query individual values efficiently
- Can't enforce constraints

**Solution:** Create separate table for multi-valued attributes.

### Overusing NULLs

Too many nullable columns often indicates poor design.

**Solution:** Consider separate tables or default values.

### One True Lookup Table (OTLT)

Single table for all reference data.

```sql
-- Anti-pattern
CREATE TABLE lookup (
    lookup_type VARCHAR(50),
    lookup_code VARCHAR(50),
    lookup_value VARCHAR(255)
);
```

**Problems:**
- No referential integrity
- No type safety
- Confusing

**Solution:** Separate table for each lookup type.

---

## Schema Documentation

### Data Dictionary

Document all tables, columns, and constraints:

| Table | Column | Type | Nullable | Description |
|-------|--------|------|----------|-------------|
| employees | emp_id | INT | No | Primary key |
| employees | name | VARCHAR(100) | No | Employee full name |
| employees | dept_id | INT | Yes | FK to departments |

### ER Diagrams

Maintain up-to-date ER diagrams showing:
- All entities and relationships
- Cardinality
- Primary and foreign keys

### Change Management

- Version control schema changes
- Use migration scripts
- Document reasons for changes

---

## Key Takeaways

1. **Design Process:**
   - Requirements → Conceptual (ER) → Logical (Schema) → Physical
   - Iterate and refine

2. **ER Model:**
   - Entities, attributes, relationships
   - Strong vs weak entities
   - Cardinality: 1:1, 1:N, M:N

3. **ER to Schema Conversion:**
   - Strong entity → Table
   - 1:N → FK on many side
   - M:N → Junction table
   - Multi-valued → Separate table

4. **Keys:**
   - Prefer surrogate keys (auto-increment)
   - Add unique constraints on natural keys
   - Always define foreign key constraints

5. **Design Patterns:**
   - Self-referencing for hierarchies
   - Soft delete for recoverable data
   - Audit tables for change tracking

6. **Anti-Patterns:**
   - Avoid EAV unless truly needed
   - Don't store lists as CSV
   - Don't overuse NULLs
   - Separate lookup tables

7. **Documentation:**
   - Maintain data dictionary
   - Keep ER diagrams updated
   - Version control schema changes

8. **For C++ Developers:** Good database design makes application code simpler. Understand the schema before writing queries. Use ORM or data access layers that reflect the schema structure. Handle NULL values explicitly in your code.
