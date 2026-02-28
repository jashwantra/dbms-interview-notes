# Chapter 4: Transactions and Concurrency Control

## What is a Transaction?

A transaction is a **logical unit of work** that consists of one or more database operations. It's treated as a single, indivisible unit—either all operations succeed, or none do.

**Example:** Bank transfer
```sql
BEGIN TRANSACTION;
UPDATE accounts SET balance = balance - 1000 WHERE account_id = 'A';
UPDATE accounts SET balance = balance + 1000 WHERE account_id = 'B';
COMMIT;
```

Both updates must succeed together. If one fails, both should be rolled back.

---

## ACID Properties (Detailed)

### Atomicity

**All or nothing.** A transaction either completes entirely or has no effect.

**Implementation:** Transaction logs (undo logs) track changes. On failure, changes are rolled back using the log.

### Consistency

Database moves from one **valid state to another valid state**. All constraints, triggers, and rules are satisfied.

**Example:** If a constraint says balance >= 0, no transaction can leave a negative balance.

### Isolation

Concurrent transactions don't interfere with each other. Each transaction sees a consistent view of data.

**Implementation:** Locking, MVCC (Multi-Version Concurrency Control)

### Durability

Once committed, changes are **permanent**. Survives system crashes, power failures.

**Implementation:** Write-ahead logging (WAL), checkpointing

---

## Transaction States

```
        ┌─────────┐
        │ Active  │
        └────┬────┘
             │
     ┌───────┴───────┐
     ▼               ▼
┌─────────┐    ┌──────────┐
│Partially│    │ Failed   │
│Committed│    └────┬─────┘
└────┬────┘         │
     │              ▼
     │         ┌─────────┐
     │         │ Aborted │
     ▼         └─────────┘
┌─────────┐
│Committed│
└─────────┘
```

- **Active:** Transaction is executing
- **Partially Committed:** Final statement executed, waiting for commit
- **Committed:** Successfully completed, changes permanent
- **Failed:** Error occurred, cannot proceed
- **Aborted:** Rolled back, database restored to prior state

---

## Concurrency Problems

When multiple transactions execute concurrently without proper control, several problems can occur.

### Lost Update

Two transactions read same data, both update it, one update is lost.

```
T1: Read balance = 1000
T2: Read balance = 1000
T1: Write balance = 1000 + 100 = 1100
T2: Write balance = 1000 + 200 = 1200  ← T1's update lost!
```

### Dirty Read

Transaction reads data written by uncommitted transaction.

```
T1: Write balance = 500 (not committed)
T2: Read balance = 500  ← Dirty read
T1: ROLLBACK (balance back to 1000)
T2: Uses invalid value 500
```

### Non-Repeatable Read

Transaction reads same data twice, gets different values because another transaction modified it.

```
T1: Read balance = 1000
T2: Update balance = 1200, COMMIT
T1: Read balance = 1200  ← Different from first read!
```

### Phantom Read

Transaction reads a set of rows, another transaction inserts/deletes rows, first transaction reads again and sees different rows.

```
T1: SELECT * WHERE salary > 50000 (returns 10 rows)
T2: INSERT employee with salary 60000, COMMIT
T1: SELECT * WHERE salary > 50000 (returns 11 rows)  ← Phantom row!
```

**Interview Insight:** Know all four problems and be able to explain with examples. They're fundamental to understanding isolation levels.

---

## Isolation Levels

SQL standard defines four isolation levels, each preventing different concurrency problems.

| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read |
|-----------------|------------|---------------------|--------------|
| **Read Uncommitted** | Possible | Possible | Possible |
| **Read Committed** | Prevented | Possible | Possible |
| **Repeatable Read** | Prevented | Prevented | Possible |
| **Serializable** | Prevented | Prevented | Prevented |

### Read Uncommitted

Lowest isolation. Can read uncommitted changes from other transactions.

**Use case:** Rarely used. Maybe for approximate counts where accuracy isn't critical.

### Read Committed

Can only read committed data. Most common default level.

**Use case:** General OLTP applications.

### Repeatable Read

Once you read data, it won't change during your transaction.

**Use case:** Reports that need consistent data throughout.

### Serializable

Highest isolation. Transactions execute as if they were serial (one after another).

**Use case:** Financial transactions, critical operations.

**Setting Isolation Level:**
```sql
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
BEGIN TRANSACTION;
-- operations
COMMIT;
```

**Interview Insight:** Higher isolation = more consistency but less concurrency. Choose based on application needs.

---

## Locking

Locks prevent concurrent access to data, ensuring isolation.

### Lock Types

#### Shared Lock (S)

- For reading data
- Multiple transactions can hold shared locks on same data
- Prevents others from writing (but not reading)

#### Exclusive Lock (X)

- For writing data
- Only one transaction can hold exclusive lock
- Prevents others from reading or writing

### Lock Compatibility Matrix

|  | S | X |
|--|---|---|
| **S** | Yes | No |
| **X** | No | No |

### Lock Granularity

| Level | Description | Concurrency | Overhead |
|-------|-------------|-------------|----------|
| **Database** | Lock entire database | Very low | Very low |
| **Table** | Lock entire table | Low | Low |
| **Page** | Lock a page (block) | Medium | Medium |
| **Row** | Lock individual row | High | High |

**Trade-off:** Finer granularity = more concurrency but more overhead.

### Two-Phase Locking (2PL)

Protocol that ensures serializability.

**Rules:**
1. **Growing Phase:** Transaction can acquire locks but cannot release any
2. **Shrinking Phase:** Transaction can release locks but cannot acquire new ones

```
Growing Phase          Shrinking Phase
    │                       │
    ▼                       ▼
┌───────────────────────────────────┐
│ Acquire  Acquire  Release Release │
│  Lock     Lock     Lock    Lock   │
└───────────────────────────────────┘
            ▲
            │
        Lock Point
```

**Strict 2PL:** Hold all exclusive locks until commit/abort. Prevents cascading rollbacks.

---

## Deadlocks

A deadlock occurs when two or more transactions are waiting for each other to release locks.

### Deadlock Example

```
T1: Lock(A), waiting for Lock(B)
T2: Lock(B), waiting for Lock(A)

Neither can proceed → Deadlock!
```

### Deadlock Detection

**Wait-for Graph:** Nodes are transactions, edges show "waiting for" relationships. Cycle = deadlock.

```
T1 → T2 → T3 → T1  (Cycle = Deadlock)
```

### Deadlock Prevention

**Techniques:**
1. **Lock ordering:** Always acquire locks in same order
2. **Lock timeout:** Abort if lock not acquired within time limit
3. **Wait-Die:** Older transaction waits, younger aborts
4. **Wound-Wait:** Older transaction "wounds" (aborts) younger, younger waits

### Deadlock Resolution

When detected, abort one transaction (victim selection based on):
- Transaction age
- Number of locks held
- Amount of work done
- Amount of work to complete

**Interview Insight:** Know how deadlocks occur and methods to prevent/detect them. Lock ordering is the most practical prevention method.

---

## Multi-Version Concurrency Control (MVCC)

MVCC allows readers and writers to not block each other by maintaining multiple versions of data.

### How MVCC Works

1. Each row has version information (creation timestamp, deletion timestamp)
2. Writers create new versions instead of updating in place
3. Readers see a consistent snapshot based on their transaction start time
4. Old versions are garbage collected when no longer needed

### MVCC Benefits

- Readers don't block writers
- Writers don't block readers
- Better concurrency than locking alone

### MVCC in Different Databases

- **PostgreSQL:** Uses MVCC extensively
- **MySQL InnoDB:** Uses MVCC with undo logs
- **Oracle:** Uses MVCC with rollback segments

---

## Write-Ahead Logging (WAL)

WAL ensures durability by writing changes to a log before applying them to the database.

### WAL Rules

1. Log record written before data page is modified
2. All log records for a transaction written before COMMIT returns
3. Log is written to stable storage

### Log Records

```
[Transaction ID, Operation, Before Image, After Image]

Example:
[T1, UPDATE, (emp_id=1, salary=50000), (emp_id=1, salary=55000)]
```

### Recovery Using WAL

**REDO:** Replay committed transactions from log
**UNDO:** Reverse uncommitted transactions

### Checkpointing

Periodically write all dirty pages to disk and record checkpoint in log. Reduces recovery time by limiting how far back to scan.

---

## Savepoints

Savepoints allow partial rollback within a transaction.

```sql
BEGIN TRANSACTION;

INSERT INTO orders VALUES (1, 'Order 1');
SAVEPOINT sp1;

INSERT INTO orders VALUES (2, 'Order 2');
SAVEPOINT sp2;

INSERT INTO orders VALUES (3, 'Order 3');

-- Something went wrong with order 3
ROLLBACK TO sp2;

-- Orders 1 and 2 are still pending
COMMIT;
```

---

## Distributed Transactions

Transactions spanning multiple databases or services.

### Two-Phase Commit (2PC)

Protocol for atomic commits across distributed systems.

**Phase 1 - Prepare:**
1. Coordinator sends PREPARE to all participants
2. Participants prepare (acquire locks, write to log)
3. Participants respond READY or ABORT

**Phase 2 - Commit:**
1. If all READY: Coordinator sends COMMIT to all
2. If any ABORT: Coordinator sends ROLLBACK to all
3. Participants execute and acknowledge

**Problems with 2PC:**
- Blocking if coordinator fails
- Performance overhead
- Not suitable for high-latency networks

### Saga Pattern

Alternative to 2PC for microservices. Series of local transactions with compensating transactions for rollback.

```
T1 → T2 → T3 → T4
         ↓ (failure)
        C3 → C2 → C1 (compensating transactions)
```

---

## Key Takeaways

1. **ACID Properties:**
   - Atomicity: All or nothing
   - Consistency: Valid state to valid state
   - Isolation: Transactions don't interfere
   - Durability: Committed changes persist

2. **Concurrency Problems:**
   - Lost update, dirty read, non-repeatable read, phantom read
   - Know examples of each

3. **Isolation Levels:**
   - Read Uncommitted → Read Committed → Repeatable Read → Serializable
   - Higher level = more isolation, less concurrency

4. **Locking:**
   - Shared (read) vs Exclusive (write)
   - Two-Phase Locking ensures serializability
   - Finer granularity = more concurrency, more overhead

5. **Deadlocks:**
   - Circular wait for locks
   - Prevent with lock ordering, detect with wait-for graph
   - Resolve by aborting one transaction

6. **MVCC:**
   - Multiple versions allow readers and writers to coexist
   - Better concurrency than pure locking

7. **WAL:**
   - Log changes before applying
   - Enables recovery through REDO/UNDO

8. **For C++ Developers:** When writing database applications, understand transaction boundaries. Use appropriate isolation levels—don't default to Serializable if Read Committed suffices. Handle deadlock exceptions with retry logic.
