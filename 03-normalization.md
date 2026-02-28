# Chapter 3: Normalization

## What is Normalization?

Normalization is the process of **organizing data to reduce redundancy and improve data integrity**. It involves decomposing tables into smaller tables and defining relationships between them.

### Why Normalize?

**Problems with unnormalized data:**
- **Data Redundancy:** Same data stored multiple times
- **Update Anomaly:** Updating one copy but not others
- **Insert Anomaly:** Can't insert data without other unrelated data
- **Delete Anomaly:** Deleting data unintentionally removes other data

**Example of problems:**

```
StudentCourse (Unnormalized)
┌────────────┬─────────┬─────────────┬────────────┬──────────────┐
│ student_id │ name    │ course_id   │ course_name│ instructor   │
├────────────┼─────────┼─────────────┼────────────┼──────────────┤
│ 1          │ Alice   │ CS101       │ Database   │ Dr. Smith    │
│ 1          │ Alice   │ CS102       │ Networks   │ Dr. Jones    │
│ 2          │ Bob     │ CS101       │ Database   │ Dr. Smith    │
└────────────┴─────────┴─────────────┴────────────┴──────────────┘

Problems:
- Alice's name stored twice (redundancy)
- If Dr. Smith changes, must update multiple rows (update anomaly)
- Can't add a course without a student (insert anomaly)
- If Alice drops all courses, we lose her info (delete anomaly)
```

---

## Functional Dependencies

Understanding functional dependencies is essential for normalization.

### Definition

A functional dependency X → Y means: if two tuples have the same value for X, they must have the same value for Y.

**X determines Y** or **Y is functionally dependent on X**

### Examples

```
emp_id → name           (emp_id determines name)
emp_id → department     (emp_id determines department)
{student_id, course_id} → grade  (composite determines grade)
```

### Types of Functional Dependencies

**Trivial FD:** Y is a subset of X
- {emp_id, name} → name (trivial)

**Non-trivial FD:** Y is not a subset of X
- emp_id → name (non-trivial)

**Partial Dependency:** Non-prime attribute depends on part of candidate key
- If {student_id, course_id} is key, and student_id → name, then name has partial dependency

**Transitive Dependency:** X → Y and Y → Z, therefore X → Z
- emp_id → dept_id → dept_name (transitive)

---

## Normal Forms

### First Normal Form (1NF)

**Rules:**
1. Each column contains atomic (indivisible) values
2. Each column contains values of a single type
3. Each row is unique (has primary key)
4. No repeating groups

**Violation Example:**

```
Before 1NF:
┌────────────┬─────────┬─────────────────────┐
│ student_id │ name    │ phone_numbers       │
├────────────┼─────────┼─────────────────────┤
│ 1          │ Alice   │ 123-456, 789-012    │  ← Multiple values
└────────────┴─────────┴─────────────────────┘

After 1NF:
┌────────────┬─────────┬──────────────┐
│ student_id │ name    │ phone_number │
├────────────┼─────────┼──────────────┤
│ 1          │ Alice   │ 123-456      │
│ 1          │ Alice   │ 789-012      │
└────────────┴─────────┴──────────────┘

Or create separate table:
Student(student_id, name)
StudentPhone(student_id, phone_number)
```

### Second Normal Form (2NF)

**Rules:**
1. Must be in 1NF
2. No partial dependencies—every non-prime attribute must depend on the entire candidate key

**Only relevant when you have composite primary key.**

**Violation Example:**

```
Before 2NF:
OrderItems(order_id, product_id, quantity, product_name, product_price)
Primary Key: (order_id, product_id)

FDs:
- (order_id, product_id) → quantity     ✓ Full dependency
- product_id → product_name             ✗ Partial dependency
- product_id → product_price            ✗ Partial dependency

After 2NF:
OrderItems(order_id, product_id, quantity)
Products(product_id, product_name, product_price)
```

### Third Normal Form (3NF)

**Rules:**
1. Must be in 2NF
2. No transitive dependencies—non-prime attributes must depend only on candidate keys, not on other non-prime attributes

**Violation Example:**

```
Before 3NF:
Employee(emp_id, name, dept_id, dept_name, dept_location)
Primary Key: emp_id

FDs:
- emp_id → dept_id          ✓ Direct dependency
- dept_id → dept_name       ✗ Transitive (emp_id → dept_id → dept_name)
- dept_id → dept_location   ✗ Transitive

After 3NF:
Employee(emp_id, name, dept_id)
Department(dept_id, dept_name, dept_location)
```

**Interview Insight:** 3NF is the most commonly discussed. Remember: "Every non-key attribute must depend on the key, the whole key, and nothing but the key."

### Boyce-Codd Normal Form (BCNF)

**Rules:**
1. Must be in 3NF
2. For every functional dependency X → Y, X must be a super key

BCNF is stricter than 3NF. A table can be in 3NF but not BCNF.

**Violation Example:**

```
Before BCNF:
StudentAdvisor(student_id, subject, advisor)
Candidate Keys: (student_id, subject)

FDs:
- (student_id, subject) → advisor
- advisor → subject  (Each advisor teaches one subject)

advisor → subject violates BCNF because advisor is not a super key.

After BCNF:
StudentAdvisor(student_id, advisor)
AdvisorSubject(advisor, subject)
```

### Fourth Normal Form (4NF)

**Rules:**
1. Must be in BCNF
2. No multi-valued dependencies (except those implied by candidate keys)

**Multi-valued dependency:** X →→ Y means for each X, there's a set of Y values independent of other attributes.

**Violation Example:**

```
Before 4NF:
EmployeeSkillsHobbies(emp_id, skill, hobby)

An employee can have multiple skills and multiple hobbies independently.
emp_id →→ skill
emp_id →→ hobby

This creates redundancy:
┌────────┬─────────┬─────────┐
│ emp_id │ skill   │ hobby   │
├────────┼─────────┼─────────┤
│ 1      │ Java    │ Chess   │
│ 1      │ Java    │ Music   │
│ 1      │ Python  │ Chess   │
│ 1      │ Python  │ Music   │
└────────┴─────────┴─────────┘

After 4NF:
EmployeeSkills(emp_id, skill)
EmployeeHobbies(emp_id, hobby)
```

### Fifth Normal Form (5NF)

**Rules:**
1. Must be in 4NF
2. No join dependencies that aren't implied by candidate keys

5NF deals with cases where a table can be decomposed into smaller tables and reconstructed by joining, but the decomposition isn't implied by the keys.

**Rarely needed in practice.**

---

## Normal Forms Summary

| NF | Requirement |
|----|-------------|
| **1NF** | Atomic values, no repeating groups |
| **2NF** | 1NF + No partial dependencies |
| **3NF** | 2NF + No transitive dependencies |
| **BCNF** | 3NF + Every determinant is a candidate key |
| **4NF** | BCNF + No multi-valued dependencies |
| **5NF** | 4NF + No join dependencies |

---

## Denormalization

Denormalization is the **intentional introduction of redundancy** to improve read performance.

### When to Denormalize

- Read-heavy workloads
- Complex joins hurting performance
- Reporting and analytics
- Caching frequently accessed data

### Denormalization Techniques

**Adding redundant columns:**
```sql
-- Instead of joining to get customer name
Orders(order_id, customer_id, customer_name, total)
```

**Pre-computed aggregates:**
```sql
-- Store count instead of computing
Categories(category_id, name, product_count)
```

**Duplicating tables for different access patterns:**
- One normalized for writes
- One denormalized for reads

### Trade-offs

| Normalized | Denormalized |
|------------|--------------|
| Less redundancy | More redundancy |
| Slower reads (joins) | Faster reads |
| Faster writes | Slower writes (update multiple places) |
| Better data integrity | Risk of inconsistency |
| Less storage | More storage |

**Interview Insight:** Know when to normalize and when to denormalize. Normalize for data integrity and write-heavy workloads. Denormalize for read-heavy workloads and analytics.

---

## Normalization Process Example

**Original Table:**

```
StudentCourseGrade
┌────────────┬──────────┬───────────┬─────────────┬────────────┬───────┐
│ student_id │ student_ │ course_id │ course_name │ instructor │ grade │
│            │ name     │           │             │            │       │
├────────────┼──────────┼───────────┼─────────────┼────────────┼───────┤
│ 1          │ Alice    │ CS101     │ Database    │ Dr. Smith  │ A     │
│ 1          │ Alice    │ CS102     │ Networks    │ Dr. Jones  │ B     │
│ 2          │ Bob      │ CS101     │ Database    │ Dr. Smith  │ B     │
└────────────┴──────────┴───────────┴─────────────┴────────────┴───────┘
```

**Step 1: Identify FDs**
- student_id → student_name
- course_id → course_name, instructor
- (student_id, course_id) → grade

**Step 2: Apply 1NF**
Already in 1NF (atomic values, unique rows).

**Step 3: Apply 2NF**
Primary key: (student_id, course_id)

Partial dependencies:
- student_id → student_name
- course_id → course_name, instructor

Decompose:
```
Students(student_id, student_name)
Courses(course_id, course_name, instructor)
Enrollments(student_id, course_id, grade)
```

**Step 4: Apply 3NF**
Check for transitive dependencies. If instructor → department:
```
Courses(course_id, course_name, instructor_id)
Instructors(instructor_id, instructor_name, department)
```

**Final Schema:**
```
Students(student_id PK, student_name)
Instructors(instructor_id PK, instructor_name, department)
Courses(course_id PK, course_name, instructor_id FK)
Enrollments(student_id FK, course_id FK, grade) PK(student_id, course_id)
```

---

## Key Takeaways

1. **Why Normalize:**
   - Reduce redundancy
   - Prevent update, insert, delete anomalies
   - Improve data integrity

2. **Functional Dependencies:**
   - X → Y means X determines Y
   - Partial: Depends on part of key
   - Transitive: X → Y → Z

3. **Normal Forms:**
   - 1NF: Atomic values
   - 2NF: No partial dependencies
   - 3NF: No transitive dependencies
   - BCNF: Every determinant is a candidate key

4. **3NF Rule:** "Every non-key attribute depends on the key, the whole key, and nothing but the key."

5. **Denormalization:**
   - Intentional redundancy for performance
   - Trade-off: Faster reads vs data integrity
   - Use for read-heavy, analytics workloads

6. **Practical Approach:**
   - Most systems aim for 3NF or BCNF
   - Denormalize strategically for performance
   - Document deviations from normal forms

7. **For C++ Developers:** Understanding normalization helps design efficient database schemas. When performance is critical, know when to denormalize and how to handle the resulting data consistency challenges in your application code.
