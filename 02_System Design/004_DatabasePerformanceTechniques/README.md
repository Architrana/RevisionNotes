# Performance Techniques

## `Select <fields> From` rather than `Select * From`
![alt text](image.png)

## Create indexes
![alt text](image-1.png)


### Clustered Vs Non Clustered Index

A **clustered index** determines the physical order of table rows on disk (so there can be **only one** per table), whereas a **non-clustered index** is a separate index structure pointing to rows (so you can have **many** per table).

### Side-by-Side Comparison

| Aspect | Clustered Index | Non-Clustered Index |
| --- | --- | --- |
| **Row Storage Order** | Table data rows are physically sorted by the indexed column(s). | Index stores indexed keys + a row locator (pointer to the row), leaving table row order unchanged. |
| **Count per Table** | **1** per table (only one physical row ordering can exist). | **Multiple** allowed per table. |
| **Range & Order-By Scans** | Fast for range queries (`BETWEEN`, `>`, `<`) and `ORDER BY` on the clustered key because data is contiguous. | Slower for wide range scans if extra lookups ("bookmark/RID lookups") are needed; can still satisfy queries via **covering indexes** (`INCLUDE`). |
| **Write Overhead** | Inserts/updates to the key can cause page splits and row movement, slowing writes. | Inserts/updates only update the index entries (still adds write cost per index). |
| **Default Behavior** | Common default for `PRIMARY KEY` in engines like MySQL (InnoDB) and SQL Server. | Standard secondary indexes (and default for `PRIMARY KEY` in SQL Server if `NONCLUSTERED` is specified). |

---

### Important PostgreSQL Nuance

* **No True Clustered Index:** PostgreSQL stores table rows in a **heap** (unordered/insertion-based with free space reuse) and uses separate B-tree indexes. Even a `PRIMARY KEY` in PostgreSQL creates a unique B-tree index rather than physically sorting the heap.
* **`CLUSTER` Command:** Running `CLUSTER table_name USING index_name;` physically reorders the table once to match the index, **but does not maintain that order automatically** on future inserts or updates.

PostgreSQL **does** have a logical/functional difference in how indexes behave, even though it **does not** have a true clustered index (where the base table is automatically kept physically sorted by a key).

### 1. Logical / Functional Difference in PostgreSQL

* **Primary Key / Unique Indexes (`UNIQUE` / `PRIMARY KEY`):** Enforce logical uniqueness across rows and create a backing B-tree index. They do **not** physically sort the table heap, nor do they stop heap tuples from sitting in arrival/free-space order.
* **Secondary / Non-Unique Indexes:** Speed up lookups, filtering (`WHERE`), sorting (`ORDER BY`), joins, and **Index-Only Scans** (when all needed columns are in the index and visibility map is all-visible). They do **not** enforce uniqueness.
* **`CLUSTER` Command (One-Time Physical Reordering):** Rewrites the table once to match an index's order, which can improve sequential/range scan locality on disk temporarily—but it is **not** maintained automatically on subsequent `INSERT`s or `UPDATE`s.

### 2. Why This Matters Practically

* **No "Free" Physical Sort on PK:** Unlike MySQL InnoDB or SQL Server clustered PKs, a PostgreSQL `PRIMARY KEY` does not keep rows physically ordered on disk as data changes.
* **Index-Only Scans vs. Heap Fetches:** A non-clustered/secondary index can answer queries directly from the index (index-only scan) or point back to the heap row via `ctid` (index scan / bitmap heap scan).
* **Use `CLUSTER` Sparingly:** Only run it as maintenance when physical row locality noticeably speeds up heavy range scans and you can afford a table rewrite lock.

## Reference
[How Does SQL INDEX Work(YouTube)](https://www.youtube.com/watch?v=YuRO9-rOgv4)