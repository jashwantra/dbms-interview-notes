# Chapter 7: NoSQL Databases

## What is NoSQL?

NoSQL (Not Only SQL) refers to databases that don't use the traditional relational model. They're designed for specific use cases where relational databases may not be optimal.

### Why NoSQL?

**Limitations of relational databases:**
- Rigid schema (hard to change)
- Scaling horizontally is difficult
- Not optimal for unstructured data
- Complex joins can be slow at scale

**NoSQL advantages:**
- Flexible schema
- Horizontal scaling (sharding)
- High performance for specific access patterns
- Better for unstructured/semi-structured data

---

## CAP Theorem

The CAP theorem states that a distributed system can only guarantee two of three properties:

### Consistency

Every read receives the most recent write or an error. All nodes see the same data at the same time.

### Availability

Every request receives a response (success or failure). System remains operational.

### Partition Tolerance

System continues to operate despite network partitions (communication failures between nodes).

### CAP Trade-offs

Since network partitions can happen, you must choose between:

**CP (Consistency + Partition Tolerance):**
- Sacrifice availability during partitions
- Return error rather than stale data
- Examples: MongoDB, HBase, Redis

**AP (Availability + Partition Tolerance):**
- Sacrifice consistency during partitions
- Return potentially stale data
- Examples: Cassandra, DynamoDB, CouchDB

**CA (Consistency + Availability):**
- Only possible without partitions (single node)
- Not realistic for distributed systems
- Examples: Traditional RDBMS (single node)

**Interview Insight:** CAP is fundamental to distributed databases. Know that you can't have all three, and understand the trade-offs each database makes.

---

## BASE vs ACID

NoSQL databases often follow BASE instead of ACID.

### BASE Properties

**Basically Available:** System guarantees availability (may return stale data)

**Soft State:** State may change over time even without input (due to eventual consistency)

**Eventually Consistent:** System will become consistent given enough time

### ACID vs BASE

| ACID | BASE |
|------|------|
| Strong consistency | Eventual consistency |
| Pessimistic | Optimistic |
| Complex transactions | Simple operations |
| Vertical scaling | Horizontal scaling |
| Relational databases | NoSQL databases |

---

## Types of NoSQL Databases

### Key-Value Stores

Simplest NoSQL model. Data stored as key-value pairs.

**Structure:**
```
Key         → Value
"user:1001" → {name: "Alice", email: "alice@example.com"}
"session:abc" → {user_id: 1001, expires: "2024-01-01"}
```

**Characteristics:**
- O(1) lookup by key
- No query by value (usually)
- Schema-less values
- Highly scalable

**Use cases:**
- Session storage
- Caching
- User preferences
- Shopping carts

**Examples:** Redis, Amazon DynamoDB, Memcached, etcd

**Redis Example:**
```
SET user:1001 '{"name":"Alice","email":"alice@example.com"}'
GET user:1001
EXPIRE user:1001 3600  # TTL of 1 hour
```

### Document Stores

Store semi-structured documents (JSON, BSON, XML).

**Structure:**
```json
{
  "_id": "1001",
  "name": "Alice",
  "email": "alice@example.com",
  "orders": [
    {"id": "o1", "total": 150.00},
    {"id": "o2", "total": 89.99}
  ]
}
```

**Characteristics:**
- Flexible schema (each document can differ)
- Nested data structures
- Query by any field
- Good for hierarchical data

**Use cases:**
- Content management
- User profiles
- Product catalogs
- Event logging

**Examples:** MongoDB, CouchDB, Amazon DocumentDB

**MongoDB Example:**
```javascript
// Insert
db.users.insertOne({name: "Alice", email: "alice@example.com"})

// Query
db.users.find({name: "Alice"})

// Update
db.users.updateOne({name: "Alice"}, {$set: {age: 30}})

// Aggregation
db.orders.aggregate([
  {$match: {status: "completed"}},
  {$group: {_id: "$customer_id", total: {$sum: "$amount"}}}
])
```

### Column-Family Stores

Data organized by columns rather than rows. Good for sparse data and analytics.

**Structure:**
```
Row Key: "user:1001"
  Column Family: "profile"
    name: "Alice"
    email: "alice@example.com"
  Column Family: "activity"
    last_login: "2024-01-15"
    page_views: 150
```

**Characteristics:**
- Columns grouped into families
- Sparse data handled efficiently
- Good for time-series data
- Horizontal scaling

**Use cases:**
- Time-series data
- Event logging
- Analytics
- IoT data

**Examples:** Apache Cassandra, HBase, Google Bigtable

**Cassandra Example:**
```sql
CREATE TABLE users (
  user_id UUID PRIMARY KEY,
  name TEXT,
  email TEXT,
  created_at TIMESTAMP
);

INSERT INTO users (user_id, name, email, created_at)
VALUES (uuid(), 'Alice', 'alice@example.com', toTimestamp(now()));

SELECT * FROM users WHERE user_id = ?;
```

### Graph Databases

Optimized for data with complex relationships.

**Structure:**
```
(Alice)-[:FRIENDS_WITH]->(Bob)
(Alice)-[:WORKS_AT]->(TechCorp)
(Bob)-[:WORKS_AT]->(TechCorp)
```

**Characteristics:**
- Nodes (entities) and edges (relationships)
- Efficient traversal of relationships
- Pattern matching queries
- Good for connected data

**Use cases:**
- Social networks
- Recommendation engines
- Fraud detection
- Knowledge graphs

**Examples:** Neo4j, Amazon Neptune, JanusGraph

**Neo4j Example (Cypher):**
```cypher
// Create nodes and relationships
CREATE (alice:Person {name: 'Alice'})
CREATE (bob:Person {name: 'Bob'})
CREATE (alice)-[:FRIENDS_WITH]->(bob)

// Query
MATCH (p:Person)-[:FRIENDS_WITH]->(friend)
WHERE p.name = 'Alice'
RETURN friend.name

// Find friends of friends
MATCH (p:Person {name: 'Alice'})-[:FRIENDS_WITH*2]->(fof)
RETURN DISTINCT fof.name
```

---

## NoSQL Comparison

| Type | Data Model | Query | Scaling | Use Case |
|------|------------|-------|---------|----------|
| **Key-Value** | Key → Value | By key only | Excellent | Caching, sessions |
| **Document** | JSON documents | Flexible | Good | Content, profiles |
| **Column-Family** | Column families | By row key | Excellent | Time-series, logs |
| **Graph** | Nodes + edges | Traversal | Moderate | Relationships |

---

## Sharding

Sharding distributes data across multiple servers for horizontal scaling.

### Sharding Strategies

#### Range-Based Sharding

Data partitioned by ranges of shard key.

```
Shard 1: user_id 1-1000
Shard 2: user_id 1001-2000
Shard 3: user_id 2001-3000
```

**Pros:** Range queries efficient
**Cons:** Hotspots if data not evenly distributed

#### Hash-Based Sharding

Shard determined by hash of key.

```
shard = hash(user_id) % num_shards
```

**Pros:** Even distribution
**Cons:** Range queries require hitting all shards

#### Directory-Based Sharding

Lookup table maps keys to shards.

**Pros:** Flexible, can handle uneven data
**Cons:** Lookup table is bottleneck/single point of failure

### Shard Key Selection

Good shard key has:
- High cardinality (many unique values)
- Even distribution
- Matches query patterns

**Bad shard keys:**
- Low cardinality (e.g., status with 3 values)
- Monotonically increasing (e.g., timestamp) - creates hotspot

---

## Replication

Replication copies data across multiple nodes for availability and read scaling.

### Master-Slave (Primary-Secondary)

- One master handles writes
- Slaves replicate from master
- Reads can go to slaves

**Pros:** Simple, read scaling
**Cons:** Master is bottleneck, failover complexity

### Master-Master (Multi-Master)

- Multiple nodes accept writes
- Nodes replicate to each other

**Pros:** Write scaling, no single point of failure
**Cons:** Conflict resolution needed

### Quorum-Based

Requires agreement from multiple nodes.

**W + R > N** ensures consistency
- N: Total replicas
- W: Write quorum (nodes that must acknowledge write)
- R: Read quorum (nodes that must respond to read)

**Example:** N=3, W=2, R=2
- Write succeeds if 2 of 3 nodes acknowledge
- Read returns consistent data if 2 of 3 respond

---

## When to Use NoSQL

### Use NoSQL When:

- Schema changes frequently
- Horizontal scaling needed
- High write throughput required
- Data is hierarchical or graph-like
- Simple queries (no complex joins)
- Eventual consistency acceptable

### Use RDBMS When:

- Complex queries and joins needed
- Strong consistency required
- ACID transactions essential
- Data is highly relational
- Schema is stable
- Reporting and analytics (traditional)

### Polyglot Persistence

Use different databases for different purposes in same application.

**Example:**
- PostgreSQL for user accounts (ACID)
- Redis for session caching (speed)
- MongoDB for product catalog (flexibility)
- Elasticsearch for search (full-text)
- Neo4j for recommendations (relationships)

---

## Key Takeaways

1. **NoSQL Purpose:**
   - Flexible schema
   - Horizontal scaling
   - Specific access patterns
   - Not a replacement for RDBMS

2. **CAP Theorem:**
   - Can only have 2 of 3: Consistency, Availability, Partition Tolerance
   - CP: Consistent but may be unavailable
   - AP: Available but may be inconsistent

3. **NoSQL Types:**
   - Key-Value: Simple, fast, caching
   - Document: Flexible, JSON, content
   - Column-Family: Analytics, time-series
   - Graph: Relationships, social networks

4. **BASE vs ACID:**
   - BASE: Eventually consistent, available
   - ACID: Strongly consistent, transactional

5. **Sharding:**
   - Horizontal partitioning across servers
   - Choose shard key carefully
   - Hash for distribution, range for queries

6. **Replication:**
   - Master-slave for read scaling
   - Quorum for consistency control

7. **Decision Factors:**
   - Data model fit
   - Consistency requirements
   - Scale requirements
   - Query patterns

8. **For C++ Developers:** Many NoSQL databases have C++ drivers (MongoDB C++ Driver, Redis hiredis, Cassandra C++ Driver). Understand the consistency model of your chosen database and handle eventual consistency in application logic when needed.
