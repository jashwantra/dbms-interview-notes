# Chapter 6: Storage and File Organization

## Storage Hierarchy

Databases use a hierarchy of storage with different speed and cost characteristics.

```
┌─────────────────────────────────────┐
│         CPU Registers               │  ← Fastest, smallest
├─────────────────────────────────────┤
│           CPU Cache                 │
├─────────────────────────────────────┤
│          Main Memory (RAM)          │
├─────────────────────────────────────┤
│        SSD / Flash Storage          │
├─────────────────────────────────────┤
│          Hard Disk (HDD)            │
├─────────────────────────────────────┤
│         Tape / Archive              │  ← Slowest, largest
└─────────────────────────────────────┘
```

### Access Time Comparison

| Storage | Access Time | Cost |
|---------|-------------|------|
| CPU Cache | ~1 ns | Very high |
| RAM | ~100 ns | High |
| SSD | ~100 μs | Medium |
| HDD | ~10 ms | Low |

**Key insight:** Disk I/O is the bottleneck. Database design focuses on minimizing disk access.

---

## Disk Structure

### Hard Disk Components

- **Platter:** Circular disk coated with magnetic material
- **Track:** Concentric circle on platter
- **Sector:** Arc of track (typically 512 bytes or 4KB)
- **Cylinder:** Same track across all platters
- **Read/Write Head:** Reads and writes data

### Disk Access Time

**Total time = Seek time + Rotational latency + Transfer time**

- **Seek time:** Move head to correct track (~5-10 ms)
- **Rotational latency:** Wait for sector to rotate under head (~4 ms for 7200 RPM)
- **Transfer time:** Read/write data (depends on data size)

### SSD vs HDD

| Aspect | HDD | SSD |
|--------|-----|-----|
| **Access time** | ~10 ms | ~0.1 ms |
| **Sequential read** | ~150 MB/s | ~500+ MB/s |
| **Random read** | Slow (seek time) | Fast (no moving parts) |
| **Durability** | Mechanical failure | Write wear |
| **Cost per GB** | Lower | Higher |

---

## File Organization

How records are arranged in files affects query performance.

### Heap File (Unordered)

Records stored in no particular order. New records added at end.

**Advantages:**
- Fast inserts (append to end)
- Good for bulk loading

**Disadvantages:**
- Slow search (full scan required)
- Slow delete (leaves gaps or requires reorganization)

**Use case:** Temporary tables, staging data

### Sorted File (Sequential)

Records sorted by one or more attributes.

**Advantages:**
- Fast search on sort key (binary search)
- Efficient range queries
- Good for ORDER BY on sort key

**Disadvantages:**
- Slow inserts (must maintain order)
- Slow updates on sort key

**Use case:** Read-heavy workloads with known access patterns

### Hash File

Records placed based on hash function on key.

**Advantages:**
- O(1) average lookup on hash key
- Fast equality searches

**Disadvantages:**
- No range queries
- Overflow handling needed
- Reorganization when file grows

**Use case:** Lookup tables, caches

---

## Record Storage

### Fixed-Length Records

All records have same size. Simple to manage.

```
Record 1: [Field1][Field2][Field3]  (100 bytes)
Record 2: [Field1][Field2][Field3]  (100 bytes)
Record 3: [Field1][Field2][Field3]  (100 bytes)
```

**Finding record i:** offset = i × record_size

### Variable-Length Records

Records have different sizes (VARCHAR, TEXT, BLOB).

**Challenges:**
- Can't calculate offset directly
- Deletion creates gaps
- Updates may not fit in place

**Solutions:**
- Slotted page structure
- Pointer to actual data
- Overflow pages

### Slotted Page Structure

```
┌─────────────────────────────────────────────────┐
│ Header │ Slot 1 │ Slot 2 │ Slot 3 │ Free Space │
├─────────────────────────────────────────────────┤
│        │   ↓    │   ↓    │   ↓    │            │
│        │ Record │ Record │ Record │            │
│        │   3    │   1    │   2    │            │
└─────────────────────────────────────────────────┘
```

- Header contains slot directory
- Slots point to records
- Records grow from end, slots grow from beginning
- Free space in middle

---

## Buffer Management

The buffer pool is an area of main memory used to cache disk pages.

### Buffer Pool

```
┌─────────────────────────────────────┐
│           Buffer Pool               │
│  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐   │
│  │Page │ │Page │ │Page │ │Page │   │
│  │  1  │ │  5  │ │  12 │ │  8  │   │
│  └─────┘ └─────┘ └─────┘ └─────┘   │
└─────────────────────────────────────┘
              ↕
┌─────────────────────────────────────┐
│              Disk                   │
└─────────────────────────────────────┘
```

### Page Replacement Policies

When buffer is full and new page needed, which page to evict?

#### LRU (Least Recently Used)

Evict page that hasn't been used for longest time.

**Implementation:** Keep pages in order of use, evict from end.

**Problem:** Sequential scan can flush useful pages.

#### Clock (Second Chance)

Approximation of LRU with lower overhead.

**Implementation:**
- Each page has reference bit
- On access, set bit to 1
- On eviction, scan circularly
- If bit is 1, set to 0 and skip
- If bit is 0, evict

#### LRU-K

Track last K references. Evict page with oldest Kth reference.

**LRU-2:** Common choice, balances recency and frequency.

### Dirty Pages

A page is dirty if modified in buffer but not written to disk.

**Write-back:** Write dirty pages only when evicted
**Write-through:** Write to disk immediately on modification

---

## RAID (Redundant Array of Independent Disks)

RAID combines multiple disks for performance and/or reliability.

### RAID 0 (Striping)

Data striped across disks. No redundancy.

```
Disk 1: [A1][A3][A5]
Disk 2: [A2][A4][A6]
```

**Pros:** Best performance (parallel reads/writes)
**Cons:** No fault tolerance (one disk fails = all data lost)

### RAID 1 (Mirroring)

Data duplicated on two disks.

```
Disk 1: [A1][A2][A3]
Disk 2: [A1][A2][A3]  (copy)
```

**Pros:** Fault tolerant, fast reads
**Cons:** 50% storage efficiency, slower writes

### RAID 5 (Striping with Parity)

Data and parity striped across disks. Can survive one disk failure.

```
Disk 1: [A1][A2][P3]
Disk 2: [A3][P2][A5]
Disk 3: [P1][A4][A6]
```

**Pros:** Good balance of performance and redundancy
**Cons:** Slow writes (parity calculation), rebuild time

### RAID 10 (1+0)

Combination of mirroring and striping.

```
Stripe 1: Disk 1 [A1][A3]  ←→  Disk 2 [A1][A3] (mirror)
Stripe 2: Disk 3 [A2][A4]  ←→  Disk 4 [A2][A4] (mirror)
```

**Pros:** High performance and fault tolerance
**Cons:** 50% storage efficiency, expensive

### RAID Comparison

| RAID | Min Disks | Fault Tolerance | Read | Write | Efficiency |
|------|-----------|-----------------|------|-------|------------|
| 0 | 2 | None | Fast | Fast | 100% |
| 1 | 2 | 1 disk | Fast | Medium | 50% |
| 5 | 3 | 1 disk | Fast | Slow | (n-1)/n |
| 10 | 4 | 1 per mirror | Fast | Fast | 50% |

---

## Data Compression

Compression reduces storage and I/O at cost of CPU.

### Row Compression

Compress each row independently.

**Techniques:**
- Remove trailing zeros/spaces
- Store small integers in fewer bytes
- Dictionary encoding for repeated values

### Page Compression

Compress entire pages.

**Techniques:**
- LZ-based compression (LZ4, Snappy, zlib)
- Prefix compression for sorted data

### Column Compression

Particularly effective for columnar storage.

**Techniques:**
- Run-length encoding (RLE) for repeated values
- Dictionary encoding
- Delta encoding for sequential values
- Bit-packing for small integers

**Example - Run-length encoding:**
```
Original: [A, A, A, A, B, B, C, C, C]
Encoded:  [(A, 4), (B, 2), (C, 3)]
```

---

## Columnar vs Row Storage

### Row Storage (Traditional)

Records stored row by row.

```
Row 1: [ID=1, Name=Alice, Age=30, Salary=50000]
Row 2: [ID=2, Name=Bob, Age=25, Salary=45000]
```

**Good for:**
- OLTP (transactional) workloads
- Queries accessing entire rows
- Frequent updates

### Columnar Storage

Data stored column by column.

```
ID:     [1, 2, 3, 4, 5...]
Name:   [Alice, Bob, Charlie...]
Age:    [30, 25, 35...]
Salary: [50000, 45000, 60000...]
```

**Good for:**
- OLAP (analytical) workloads
- Aggregations on few columns
- Better compression (similar values together)

### Comparison

| Aspect | Row Store | Column Store |
|--------|-----------|--------------|
| **OLTP** | Better | Worse |
| **OLAP** | Worse | Better |
| **Full row access** | Fast | Slow |
| **Few columns** | Slow | Fast |
| **Compression** | Moderate | High |
| **Updates** | Fast | Slow |

**Examples:**
- Row: MySQL, PostgreSQL, Oracle
- Column: Amazon Redshift, Google BigQuery, Apache Parquet

---

## Key Takeaways

1. **Storage Hierarchy:**
   - Disk I/O is the bottleneck
   - Design to minimize disk access
   - SSD much faster than HDD for random access

2. **File Organization:**
   - Heap: Fast insert, slow search
   - Sorted: Fast search on key, slow insert
   - Hash: O(1) lookup, no range queries

3. **Buffer Management:**
   - Buffer pool caches disk pages in memory
   - LRU is common replacement policy
   - Dirty pages written back on eviction

4. **RAID:**
   - RAID 0: Performance, no redundancy
   - RAID 1: Mirroring, 50% efficiency
   - RAID 5: Parity, good balance
   - RAID 10: Best performance + redundancy

5. **Compression:**
   - Reduces storage and I/O
   - Trades CPU for disk
   - Column stores compress better

6. **Row vs Column Storage:**
   - Row: OLTP, full row access, updates
   - Column: OLAP, aggregations, compression

7. **For C++ Developers:** Understanding storage helps optimize database access patterns. Batch operations to reduce I/O. Consider column stores for analytics. Use appropriate page sizes and buffer configurations.
