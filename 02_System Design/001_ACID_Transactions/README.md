## ACID Properties
ACID properties guarantee database reliability across concurrent access and failures.

![ACID Properties](image.png)

### Atomicity
"All or nothing." Every operation within a transaction either succeeds completely and is committed, or fails and is rolled back so no partial changes remain.

### Consistency
Guarantees every committed transaction transitions the database from one valid state to another, respecting all schema rules (PRIMARY KEY, FOREIGN KEY, UNIQUE, CHECK, NOT NULL), triggers, and domain invariants.

``` info
Example: A CHECK (balance >= 0) constraint prevents a withdrawal from overdrawing an account, causing the transaction to fail and roll back.
```

### Isolation
Controls how concurrent transactions see each other's uncommitted or in-flight changes so they behave safely and predictably:
- **Read Uncommitted**: In PostgreSQL, behaves like Read Committed (dirty reads are not allowed).
- ***Read Committed (PostgreSQL Default)***: Each SQL statement sees only data committed before that statement starts. Prevents dirty reads ^[Dirty reads happen when Transaction2 reads data which has not been yet commited by Transaction1], but non-repeatable reads ^[Non-repeatable reads happens when Long running Transaction2 reads a row twice in its execution and in each execution values come different because it has been updated and commited in between by short Transaction 1. ] and phantom reads ^[Phantom Reads happen when in long running Trnasction 1 give 2 different result of rows as during Transaction 1 other Transaction 2 has udated the rows.] can occur.
- ***Repeatable Read***: Uses a transaction-level snapshot so repeated reads of the same rows return consistent values (prevents non-repeatable reads).

    > [!Tip] Notably, PostgreSQL's snapshot isolation also prevents phantom reads.

- ***Serializable***: Ensures concurrent transactions produce a result equivalent to running them in some serial order. Rather than simply blocking all later transactions with row locks, PostgreSQL uses Serializable Snapshot Isolation (SSI) to detect conflicting read/write cycles and aborts conflicting transactions (SQLSTATE 40001) so the client can retry.



![Different Isolation Explained](image-1.png)

### Durability
Once a transaction is committed, its changes persist permanently—even after crashes, restarts, or power loss. PostgreSQL achieves this primarily through Write-Ahead Logging (WAL), flushing log records to durable storage before confirming commit.


## Isolation in Practice

In PostgreSQL, choosing an isolation level balances **data accuracy/consistency** against **concurrency, throughput, and retry complexity**. Below are concrete scenarios—using both your consulting event/expense platform and broader real-world systems—along with what goes wrong if the level is too weak or too strong.

---

### 1. `READ COMMITTED` (PostgreSQL Default)

Each statement sees only data committed before that statement starts.

* **Good Scenario — Standard CRUD & Independent Reads/Writes:**
A consultant views their assigned events, updates their profile, or submits a standard travel expense when no shared budget cap is being raced. Each query just needs fresh, committed rows.
* **When It Costs You (Wrong / Stale / Inconsistent Data):**
* **Multi-read drift inside one transaction:** Suppose a finance workflow checks an event's current expense total (`SELECT SUM(amount)...`) and then logs a second query reading the same summary table after another consultant commits an expense. The two reads within the same transaction see different totals. it can handled by setting `REPEATABLE READ` (for a consistent multi-query snapshot) or reusing the first query's result in an `application variable` instead of re-querying.
* **Read-then-write race ("Lost Update" / business rule breach):** Two approvers read an event's remaining budget (`$1,000` left) under `READ COMMITTED` and both approve `$700` expenses. Neither sees the other's uncommitted write, and both commits can push spend past `$1,000` unless guarded by locking or constraints. It can be handled via a `SELECT ... FOR UPDATE` lock on the parent row when enforcing rules across child rows, or via a single-row/table constraint `(CHECK / UNIQUE)` paired with atomic conditional updates when the rule applies to `individual rows or uniqueness`.
* **Customer/User Cost:** Confusing UI totals on multi-step screens, inconsistent audit/summary numbers within a single operation, or over-allocated budgets/seats.



---

### 2. `REPEATABLE READ` (Snapshot Isolation)

All statements in the transaction see a single snapshot taken when the first query or data-modifying statement runs. In PostgreSQL, it also prevents phantom reads (stricter than the SQL standard baseline).

* **Good Scenario — Multi-Query Reports & Consistent Point-in-Time Views:**
Generating a monthly consulting event summary or billing report across multiple `SELECT` statements where every table/query must reflect the exact same point in time.
* **When It Costs You (Stale Snapshot or Write Aborts):**
* **Long-running transactions:** If a report transaction stays open for minutes, users see a snapshot frozen at start time (missing newer commits), and PostgreSQL cannot vacuum dead tuples older than that transaction's snapshot—causing table bloat.
* **Concurrent write conflicts:** If a `REPEATABLE READ` transaction tries to `UPDATE` or `DELETE` a row that another transaction already modified and committed after the snapshot started, PostgreSQL aborts the transaction with a serialization error (`40001`), requiring a retry.
* **Write skew blind spot:** Two concurrent `REPEATABLE READ` transactions can each read the same state and update *different* rows in a way that violates a cross-row business rule (for example, two consultants both book the last slot or assign conflicting coverage when checking a shared condition).
* **Customer/User Cost:** Failed/aborted writes if your app doesn't retry, stale data in long-open views, or subtle cross-row rule violations (write skew)<sup>[explained in detail later](#preventing-write-skew)</sup>.



---

### 3. `SERIALIZABLE` (Serializable Snapshot Isolation / SSI)

PostgreSQL tracks read/write dependencies across concurrent transactions and aborts one if their combined effect cannot match *any* sequential execution order.

* **Good Scenario — Strict Cross-Row Invariants & High-Stakes Contention:**
Enforcing hard event capacity limits, preventing double-booking of limited consulting slots/resources, or ensuring strict zero-sum/quota rules where concurrent reads and writes interact across rows or tables.
* **When It Costs You (Retries, Latency, Overhead):**
* **Higher abort & retry rate (`40001`):** Under heavy contention on overlapping data, transactions fail and must be retried by your backend (e.g., FastAPI). Without retry logic, users see errors on valid requests.
* **Extra CPU & memory:** Tracking `SIREAD` predicate/dependency locks adds overhead compared to `READ COMMITTED`.
* **Customer/User Cost:** Slower responses or visible errors during peak bursts if retry/backoff isn't implemented cleanly—though in exchange you avoid silent data corruption or over-allocation.


## Preventing Write Skew

**Write skew** happens when two concurrent transactions read the same state, make decisions based on it, and update *different* rows so their combined result violates a business rule—even though each single `UPDATE`/`INSERT` touches a distinct row.

### 1. Schema Setup

Suppose an event has a **capacity of 10** attendees, and two consultants (`user_id = 101` and `102`) register at the exact same time when **9** spots are already taken.

```sql
CREATE TABLE events (
  id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  max_capacity INT NOT NULL CHECK (max_capacity > 0)
);

CREATE TABLE event_registrations (
  id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  event_id BIGINT NOT NULL REFERENCES events(id),
  user_id BIGINT NOT NULL,
  status TEXT NOT NULL CHECK (status IN ('CONFIRMED', 'CANCELLED'))
);

INSERT INTO events (id, max_capacity) VALUES (1, 10);
-- Assume 9 rows with event_id = 1 and status = 'CONFIRMED' already exist.

```

---

### 2. How Write Skew Happens Under `REPEATABLE READ`

Neither transaction modifies `events` or the existing 9 rows—each inserts a **new** row into `event_registrations`.

| Step | Session A (Consultant 101) | Session B (Consultant 102) | Result / State |
| --- | --- | --- | --- |
| **1** | `BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;` | `BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;` | Both start snapshots before either inserts. |
| **2** | `SELECT COUNT(*) FROM event_registrations WHERE event_id = 1 AND status = 'CONFIRMED';` | — | Sees **9** confirmed spots (`9 < 10`, room available). |
| **3** | — | `SELECT COUNT(*) FROM event_registrations WHERE event_id = 1 AND status = 'CONFIRMED';` | Also sees **9** confirmed spots (`9 < 10`, room available). |
| **4** | `INSERT INTO event_registrations (event_id, user_id, status) VALUES (1, 101, 'CONFIRMED');` | — | Inserts row #10 into `event_registrations`. |
| **5** | — | `INSERT INTO event_registrations (event_id, user_id, status) VALUES (1, 102, 'CONFIRMED');` | Inserts row #11 into `event_registrations` (no row lock conflict on existing rows). |
| **6** | `COMMIT;` | — | Succeeds. |
| **7** | — | `COMMIT;` | Also succeeds under `REPEATABLE READ` → **11 confirmed** for a capacity of **10**. |

---

### 3. How `SERIALIZABLE` Prevents It

Under `SERIALIZABLE`, PostgreSQL uses **Serializable Snapshot Isolation (SSI)** to track read/write dependencies (`SIREAD` locks) across the read set (the `COUNT(*)` query on `event_registrations` for `event_id = 1`) and the newly written rows.

1. Both transactions start with `BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;`.
2. Both read `COUNT(*) = 9` and insert their new `'CONFIRMED'` row.
3. Session A commits first.
4. When Session B tries to `COMMIT`, SSI detects a **read-write conflict cycle** (Session B's new row invalidated Session A's earlier `COUNT(*)` snapshot, and Session A's new row invalidated Session B's `COUNT(*)` snapshot—no serial order produces both outcomes).
5. PostgreSQL **aborts Session B** with:
`ERROR: could not serialize access due to read/write dependencies among transactions` (`SQLSTATE 40001`).

Your FastAPI handler catches `40001`, retries the transaction, re-reads `COUNT(*) = 10`, and rejects Consultant 102 cleanly because the event is now full.

*(Note: For strict capacity enforcement in production, also pair application/isolation logic with locking or capacity tracking—such as `SELECT ... FOR UPDATE` on the parent `events` row—so high-contention bookings stay fast and predictable.)*




You apply `SERIALIZABLE` **per transaction**, not at the table level—PostgreSQL does not have a "table-level isolation setting."

### 1. Why It Is Per-Transaction, Not Per-Table

* **Isolation is a transaction property:** In PostgreSQL, isolation is set on a transaction (`BEGIN ISOLATION LEVEL SERIALIZABLE;`) or inherited from the session/database default (`default_transaction_isolation`, which defaults to `READ COMMITTED`).
* **How SSI covers multiple tables automatically:** When a `SERIALIZABLE` transaction runs, PostgreSQL's Serializable Snapshot Isolation (SSI) tracks read/write dependencies across **all tables and rows touched inside that transaction**. You do not declare `SERIALIZABLE` on `event_registrations` or `events` individually.

### 2. Best Practice: Only on Specific Transactions (Like Bookings)

Keep your default at **`READ COMMITTED`** for normal traffic and opt into **`SERIALIZABLE`** only for specific high-invariant transactions (such as capacity-checked event bookings or budget/quota allocations):

* **Avoid blanket `SERIALIZABLE` everywhere:** Running every read and CRUD endpoint at `SERIALIZABLE` adds `SIREAD` tracking overhead and increases `40001` serialization retries across unrelated traffic.
* **Scope the transaction tightly:** Only wrap the check-and-insert/update logic in the `SERIALIZABLE` transaction—do **not** call external APIs (like Microsoft Graph) or do slow work inside it, because longer transactions increase conflict probability and hold snapshots that delay `VACUUM`.

### 3. Practical Alternative for High-Contention Bookings

Even for bookings, you often have two clean choices:

* **`SERIALIZABLE` + retry (`40001`):** Great when invariants span multiple rows/queries and you want serializable guarantees without hand-crafting lock order.
* **`READ COMMITTED` + `SELECT ... FOR UPDATE` on the parent `events` row:** Locks that specific `event` row while checking/inserting registrations, serializing bookings for *that* event while letting bookings for *other* events proceed concurrently.





### 1. SQL Transaction (`READ COMMITTED` + `SELECT ... FOR UPDATE`)

Using the same `events` (`max_capacity = 10`, `9` confirmed rows for `event_id = 1`) and `event_registrations` tables:

```sql
BEGIN; -- Defaults to READ COMMITTED in PostgreSQL

-- 1. Lock the parent event row first to serialize bookings for event_id = 1
SELECT id, max_capacity
FROM events
WHERE id = 1
FOR UPDATE;

-- 2. Count confirmed registrations while holding the lock on event_id = 1
-- If count < max_capacity, insert the new registration
INSERT INTO event_registrations (event_id, user_id, status)
SELECT 1, 101, 'CONFIRMED'
WHERE (
    SELECT COUNT(*)
    FROM event_registrations
    WHERE event_id = 1
      AND status = 'CONFIRMED'
) < (
    SELECT max_capacity
    FROM events
    WHERE id = 1
)
RETURNING id;

COMMIT;

```

---

### 2. How It Works Under Concurrency

| Step | Session A (Consultant 101 -> `event_id = 1`) | Session B (Consultant 102 -> `event_id = 1`) | Session C (Consultant 205 -> `event_id = 2`) | Behavior |
| --- | --- | --- | --- | --- |
| **1** | `BEGIN;` then `SELECT ... FOR UPDATE` on `event_id = 1` | — | — | Session A acquires a row-level lock on `events` row `id = 1`. |
| **2** | — | `BEGIN;` then `SELECT ... FOR UPDATE` on `event_id = 1` | — | Session B **waits** (blocks) because row `id = 1` is locked by Session A. |
| **3** | — | — | `BEGIN;` then `SELECT ... FOR UPDATE` on `event_id = 2` | Session C **does not block**—`id = 2` is a different row. |
| **4** | Sees `COUNT(*) = 9 < 10`, inserts row #10, `COMMIT;` | — | — | Session A commits and releases the lock on `event_id = 1`. |
| **5** | — | Wakes up, acquires lock on `event_id = 1`, runs `COUNT(*) = 10` (not `< 10`), inserts **0 rows**, `COMMIT;` | — | Session B sees the newly committed count (`10`) and rejects cleanly without `40001` retry errors. |

---

### 3. Key Trade-Offs to Watch

* **Consistent Lock Ordering:** Always lock the parent `events` row (`FOR UPDATE`) **before** touching child rows (`event_registrations`) across all booking code paths to avoid deadlocks.
* **Keep It Fast:** Never call external APIs (like Microsoft Graph) while holding a `FOR UPDATE` lock; do external calls before or after the database transaction.
* **No `40001` Serialization Retries Needed:** Unlike `SERIALIZABLE`, conflicting transactions queue on the row lock rather than aborting with `40001`, though your FastAPI code should still check whether `INSERT ... RETURNING id` returned a row to confirm registration succeeded.


---

### Quick Summary: Which Costs What?

| Isolation Level | Best Fit | Main Cost If Misused |
| --- | --- | --- |
| **`READ COMMITTED`** | Standard CRUD, single/independent queries | Inconsistent reads across queries in one transaction; race conditions on check-then-update logic |
| **`REPEATABLE READ`** | Multi-statement consistent reads / point-in-time reports | Transaction aborts on conflicting row updates; table bloat if kept open long; possible write skew |
| **`SERIALIZABLE`** | Strict multi-row/cross-table rules (quotas, bookings, ledgers) | More `40001` serialization aborts requiring app retries + higher CPU/memory overhead |



Both `READ COMMITTED + SELECT ... FOR UPDATE` and `SERIALIZABLE` prevent double-booking on your event capacity rule, **but they do so with opposite concurrency mechanics**:

* **`SELECT ... FOR UPDATE` (Pessimistic Queueing):** Actively locks the parent `events` row (`id = 1`) right away. Other concurrent bookings for `event_id = 1` **wait in line** until the lock holder commits, then re-evaluate `COUNT(*)` against fresh committed rows.
* **`SERIALIZABLE` (Optimistic Dependency Tracking / SSI):** Does **not** block reads up front. Transactions run concurrently using snapshots and track read/write dependencies (`SIREAD`); if two concurrent transactions create a non-serializable cycle, PostgreSQL **aborts one with `SQLSTATE 40001**` so your app can retry.

---

### 1. How They Differ on Your Exact Booking Example

| Dimension | `READ COMMITTED` + `SELECT ... FOR UPDATE` | `SERIALIZABLE` (SSI) |
| --- | --- | --- |
| **How Conflict Is Handled** | **Blocks/waits** on the locked `events` row until the active transaction commits. | **Allows parallel execution**, then **aborts** conflicting transactions at commit/write time (`40001`). |
| **Application Retry Code** | **Not needed** for `40001`—once unblocked, the `INSERT ... WHERE COUNT(*) < max_capacity` sees the new count directly. | **Required**—your app must catch `40001` and retry the transaction cleanly. |
| **Scope of Protection** | Protects whatever **explicit rows** you lock (`events` row `id = 1`). If you forget to lock the parent row, inserting into `event_registrations` alone will not stop write skew. | Protects **all read/write dependencies** across the transaction automatically (even across tables/conditions you didn't manually lock). |
| **Hot-Row Contention Behavior** | Many simultaneous bookings for the *same* event form a **queue** (higher wait latency on that one event, zero wasted work/aborts). | Under heavy contention on the *same* event, multiple transactions can abort and **retry**, wasting work and increasing retry loops. |

---

### 2. Why `SELECT ... FOR UPDATE` Is Often Better Here—and When `SERIALIZABLE` Wins

#### Why `SELECT ... FOR UPDATE` Is Better for Single-Event Capacity Bookings

1. **No `40001` Retry Complexity:** Your FastAPI booking handler does not need a retry loop or special serialization-failure recovery path just to handle two people clicking "Register" for the same event at the same millisecond.
2. **Predictable Serialization Per Event:** Locking `events` where `id = 1` serializes only bookings for **event 1**. Bookings for **event 2** or **event 3** run in parallel without blocking.
3. **Avoids Wasted Rollbacks on Full/Contested Events:** If 20 consultants try to grab the last 1 spot at once, queued transactions wake up after a commit and immediately see `COUNT(*) = 10` without burning CPU on repeated `40001` aborts and restarts.

#### When `SERIALIZABLE` Is Better Instead

* **Complex Multi-Table / Shifting Invariants:** When a rule spans multiple tables, aggregates, or conditions where there is no single obvious parent row to lock—or where forgetting which row to lock is a high risk.
* **Read-Heavy / Low-Conflict Workloads:** When conflicts are rare and you want the database to guarantee serializability across complex transactions without designing explicit lock hierarchies.

### One Detail to Notice in Your SQL Snippet

In your example, `SELECT ... FOR UPDATE` locks `events` (`id = 1`), and then the `INSERT` runs a subquery that reads `event_registrations` and `events`. Because `event_registrations` has no separate lock on rows that don't exist yet, **locking the `events` parent row first is the exact anchor** that makes all concurrent writers for `event_id = 1` take turns.

---

Yes. Even in an ACID-compliant database like PostgreSQL, certain concurrency traps require explicit application or schema design so business rules and data integrity hold under load:

### 1. Lost Update (Read-Modify-Write Race)

Two transactions read the same row (e.g., an event's remaining budget or a consultant's PTO balance), calculate a new value in application code, and both write back—the second write overwrites the first.

* **How to handle:** Perform atomic relative updates (`SET balance = balance - 100 WHERE id = 1 AND balance >= 100`), lock the row first with `SELECT ... FOR UPDATE`, or use `SERIALIZABLE` with retry logic (`SQLSTATE 40001`).
* [Example of Lost Update](#lost-update-example)

### 2. Double Booking / Uniqueness Race on Conditional Rows

Two concurrent requests check whether a consultant or room is free at a given time slot, see no conflict, and both insert overlapping bookings.

* **How to handle:** Enforce hard database constraints where possible (such as a `UNIQUE` index or PostgreSQL `EXCLUDE USING gist` with `tstzrange` for non-overlapping time ranges) rather than relying solely on a pre-insert `SELECT` check.
* [Example of Double Booking](#double-booking-example)


### 3. Phantom / Aggregate Invariant Violation

A transaction reads a set of rows or an aggregate (`COUNT(*)`, `SUM(amount)`) and inserts/updates rows based on that result while another transaction concurrently inserts/updates matching rows.

* **How to handle:** Lock a parent/anchor row (`SELECT ... FOR UPDATE` on `events`), use `SERIALIZABLE` isolation with `40001` retries, or enforce limits via constraints/atomic checks.

### 4. Deadlocks from Inconsistent Lock Order

Transaction A locks `events` row 1 then `registrations`, while Transaction B locks `registrations` then `events` (or updates two rows in reverse order). PostgreSQL aborts one transaction with a deadlock error.

* **How to handle:** Always acquire locks in a strict, deterministic order across all code paths (e.g., parent `events` row first, then child rows, or sorted primary keys) and keep transactions short.

### 5. Partial Side Effects Outside the Transaction

A transaction commits DB changes and calls an external API (or sends a notification/webhook) that fails—or calls an external API inside a transaction that later rolls back.

* **How to handle:** Keep external calls outside locked transactions; use an **outbox table** (writing the event/task in the same DB transaction and processing it asynchronously) when DB state and downstream actions must stay aligned.

### 6. Long-Open Transactions Causing Bloat & Lock Contention

Leaving transactions open during user think-time, network calls, or slow loops holds row locks and blocks PostgreSQL `VACUUM` from reclaiming dead tuples under `REPEATABLE READ` / `SERIALIZABLE`.

* **How to handle:** Gather data and run external calls outside the transaction, open `BEGIN ... COMMIT` only around the minimal SQL statements needed, and always `COMMIT` or `ROLLBACK` promptly.



## Lost Update Example


### 1. Schema Setup

Suppose an event has a **remaining budget of `$1,000**`, and two approvers (`Approver A` and `Approver B`) each approve a **`$400`** expense at the same time.

```sql
CREATE TABLE event_budgets (
  event_id BIGINT PRIMARY KEY,
  remaining_budget NUMERIC(12, 2) NOT NULL CHECK (remaining_budget >= 0)
);

INSERT INTO event_budgets (event_id, remaining_budget) VALUES (1, 1000.00);

```

---

### 2. How the Lost Update Happens (Read-Modify-Write in App Code)

Both transactions read `$1,000.00`, compute `$600.00` in application code, and write `$600.00` back—losing one `$400.00` deduction.

| Step | Transaction A (Approver A: `-$400`) | Transaction B (Approver B: `-$400`) | `remaining_budget` in DB |
| --- | --- | --- | --- |
| **1** | `SELECT remaining_budget FROM event_budgets WHERE event_id = 1;` | — | `$1,000.00` |
| **2** | — | `SELECT remaining_budget FROM event_budgets WHERE event_id = 1;` | `$1,000.00` |
| **3** | App calculates: `1000 - 400 = 600` | App calculates: `1000 - 400 = 600` | `$1,000.00` |
| **4** | `UPDATE event_budgets SET remaining_budget = 600.00 WHERE event_id = 1;` + `COMMIT;` | — | `$600.00` |
| **5** | — | `UPDATE event_budgets SET remaining_budget = 600.00 WHERE event_id = 1;` + `COMMIT;` | `$600.00` (**Lost update**: `$400` deduction vanished) |

---

### 3. How to Prevent It

#### Option A: Atomic Conditional Update (Fastest, No Lock Held Across App Logic)

Let PostgreSQL compute the new balance and enforce the check atomically inside a single statement:

```sql
UPDATE event_budgets
SET remaining_budget = remaining_budget - 400.00
WHERE event_id = 1
  AND remaining_budget >= 400.00
RETURNING remaining_budget;

```

* **Result:** Transaction A updates to `$600.00`. Transaction B runs against `$600.00` and updates to `$200.00` (or returns **0 rows** if insufficient funds remain).

#### Option B: Pessimistic Row Lock (`SELECT ... FOR UPDATE`)

Use when you must read and branch on row state inside a transaction before updating:

```sql
BEGIN;

SELECT remaining_budget
FROM event_budgets
WHERE event_id = 1
FOR UPDATE; -- Transaction B waits here until Transaction A commits

-- Check budget in app/SQL, then update:
UPDATE event_budgets
SET remaining_budget = remaining_budget - 400.00
WHERE event_id = 1
  AND remaining_budget >= 400.00
RETURNING remaining_budget;

COMMIT;

```

#### Option C: `SERIALIZABLE` + App Retry (`SQLSTATE 40001`)

Run the transaction at `SERIALIZABLE` isolation; if PostgreSQL detects a serialization conflict and aborts with `40001`, retry the transaction from the start in FastAPI.


----

## Double booking Example

### 1. Schema Setup with `EXCLUDE USING gist`

Suppose two requests try to book **Room 10** for overlapping time windows:

* **Request A:** `2026-12-01 10:00` to `2026-12-01 11:30`
* **Request B:** `2026-12-01 11:00` to `2026-12-01 12:00`

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE room_bookings (
  id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  room_id BIGINT NOT NULL,
  booking_window TSTZRANGE NOT NULL,
  status TEXT NOT NULL CHECK (status IN ('CONFIRMED', 'CANCELLED')),
  CONSTRAINT valid_window CHECK (NOT isempty(booking_window) AND upper(booking_window) > lower(booking_window)),
  CONSTRAINT no_overlapping_confirmed_bookings
    EXCLUDE USING gist (
      room_id WITH =,
      booking_window WITH &&
    )
    WHERE (status = 'CONFIRMED')
);

```

* `room_id WITH =` checks the same room.
* `booking_window WITH &&` checks whether two `TSTZRANGE` intervals **overlap**.
* `WHERE (status = 'CONFIRMED')` makes it a **partial exclusion constraint**, so cancelled bookings do not block future room reservations.

---

### 2. Why a Pre-Insert `SELECT` Fails Without the Constraint

| Step | Request A (`10:00 - 11:30`) | Request B (`11:00 - 12:00`) | Outcome Without Constraint |
| --- | --- | --- | --- |
| **1** | `SELECT 1 FROM room_bookings WHERE room_id = 10 AND status = 'CONFIRMED' AND booking_window && '[2026-12-01 10:00+00, 2026-12-01 11:30+00)';` -> **0 rows** | — | Room looks free. |
| **2** | — | `SELECT 1 FROM room_bookings WHERE room_id = 10 AND status = 'CONFIRMED' AND booking_window && '[2026-12-01 11:00+00, 2026-12-01 12:00+00)';` -> **0 rows** | Room also looks free to Request B. |
| **3** | `INSERT INTO room_bookings (room_id, booking_window, status) VALUES (10, '[2026-12-01 10:00+00, 2026-12-01 11:30+00)', 'CONFIRMED');` | — | Succeeds. |
| **4** | — | `INSERT INTO room_bookings (room_id, booking_window, status) VALUES (10, '[2026-12-01 11:00+00, 2026-12-01 12:00+00)', 'CONFIRMED');` | **Double booking**: both overlap between `11:00` and `11:30`. |

---

### 3. How the Exclusion Constraint Prevents It

With `no_overlapping_confirmed_bookings` in place:

1. Request A inserts `[10:00, 11:30)` and commits.
2. Request B attempts to insert `[11:00, 12:00)` with `status = 'CONFIRMED'`.
3. PostgreSQL detects `room_id = 10` matches and `[10:00, 11:30) && [11:00, 12:00)` is true, so it **rejects Request B** with:
`ERROR: conflicting key value violates exclusion constraint "no_overlapping_confirmed_bookings"` (`SQLSTATE 23P01`).
4. Your FastAPI endpoint catches `SQLSTATE 23P01` and returns a clean `409 Conflict` ("Room is already booked for that time slot")—no race condition and no parent-row lock needed.

---

## References
[ACID Properties in Databases With Examples](https://www.youtube.com/watch?v=GAe5oB742dw)

