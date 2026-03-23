# Learning SQL — In-Depth Study Notes (Database Engineer's Perspective)

> Based on *Learning SQL, 2nd Edition* by Alan Beaulieu
> Focus: Deep understanding of relational databases, building databases, scalability, accuracy, low downtime, and sustainability.

---

## Table of Contents

1. [The Relational Model — Foundations](#1-the-relational-model--foundations)
2. [Database Design & Normalization](#2-database-design--normalization)
3. [SQL Language Categories (DDL, DML, TCL)](#3-sql-language-categories-ddl-dml-tcl)
4. [Data Types — Choosing Correctly Matters](#4-data-types--choosing-correctly-matters)
5. [Tables — Creation, Constraints & Integrity](#5-tables--creation-constraints--integrity)
6. [Querying Data — The SELECT Statement In Depth](#6-querying-data--the-select-statement-in-depth)
7. [Filtering — WHERE Clause Mastery](#7-filtering--where-clause-mastery)
8. [Joins — Combining Data Across Tables](#8-joins--combining-data-across-tables)
9. [Set Operations — UNION, INTERSECT, EXCEPT](#9-set-operations--union-intersect-except)
10. [Grouping & Aggregation](#10-grouping--aggregation)
11. [Subqueries — Queries Within Queries](#11-subqueries--queries-within-queries)
12. [Indexes — The Key to Performance](#12-indexes--the-key-to-performance)
13. [Constraints — Enforcing Data Integrity](#13-constraints--enforcing-data-integrity)
14. [Transactions & Concurrency Control](#14-transactions--concurrency-control)
15. [Views — Abstraction Layer for Data](#15-views--abstraction-layer-for-data)
16. [Metadata & Dynamic SQL](#16-metadata--dynamic-sql)
17. [Storage Engines & Architecture](#17-storage-engines--architecture)
18. [Building Your Own Database — Engineering Checklist](#18-building-your-own-database--engineering-checklist)
19. [Scalability Strategies](#19-scalability-strategies)
20. [Accuracy & Data Integrity at Scale](#20-accuracy--data-integrity-at-scale)
21. [Low Downtime & High Availability](#21-low-downtime--high-availability)
22. [Sustainability & Long-Term Maintenance](#22-sustainability--long-term-maintenance)
23. [Mind Map (ASCII)](#23-mind-map-ascii)

---

## 1. The Relational Model — Foundations

### 1.1 Origin and Theory

In 1970, E.F. Codd published "A Relational Model of Data for Large Shared Data Banks." Before this, databases were navigational — hierarchical (IBM's IMS) or network (CODASYL). You had to know the *physical* path to data. Codd's insight: **separate the logical representation of data from its physical storage**.

The relational model has three pillars:

| Pillar | Meaning | Why It Matters for Engineers |
|--------|---------|------------------------------|
| **Structure** | Data is organized into relations (tables) with rows and columns | Uniform structure makes querying predictable and optimizable |
| **Integrity** | Constraints ensure data validity (entity integrity, referential integrity) | Prevents corruption at the schema level — your first line of defense |
| **Manipulation** | Relational algebra operations (select, project, join, union, etc.) | SQL maps directly to these; understanding algebra helps you write efficient queries |

### 1.2 Core Terminology (Precise Definitions)

- **Relation (Table):** A set of tuples (rows) that share the same attributes (columns). Critically, a relation is a *set* — no duplicate rows, no inherent ordering. In practice, SQL tables allow duplicates unless constrained.
- **Tuple (Row):** A single record. Each tuple has exactly one value for each attribute of the relation.
- **Attribute (Column):** A named property with a defined domain (data type + constraints).
- **Domain:** The set of all permissible values for an attribute. Example: a `status` column might have domain `{'ACTIVE', 'INACTIVE', 'PENDING'}`.
- **Primary Key (PK):** A column or combination of columns that uniquely identifies each row. Properties: unique, not null, immutable (by convention).
- **Foreign Key (FK):** A column that references the primary key of another table, establishing a relationship.
- **Candidate Key:** Any column or set of columns that *could* serve as a primary key (unique + not null).
- **Surrogate Key:** An artificially generated key (e.g., auto-increment integer, UUID) with no business meaning.
- **Natural Key:** A key derived from real-world data (e.g., Social Security Number, ISBN).

### 1.3 Database Engineer's Take on Keys

**Surrogate vs. Natural Keys** — This is one of the most consequential design decisions:

```sql
-- Natural key approach
CREATE TABLE customer (
    email VARCHAR(255) PRIMARY KEY,  -- natural key
    first_name VARCHAR(50),
    last_name VARCHAR(50)
);

-- Surrogate key approach (preferred for most cases)
CREATE TABLE customer (
    customer_id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,  -- surrogate
    email VARCHAR(255) NOT NULL UNIQUE,
    first_name VARCHAR(50),
    last_name VARCHAR(50)
);
```

**Why surrogate keys are generally better for production systems:**

1. **Immutability**: Natural keys can change (people change emails, companies rebrand). When a PK changes, every FK reference must also change — cascading updates across the entire database.
2. **Size**: Integers are 4 bytes; UUIDs are 16 bytes; emails can be 255 bytes. Every FK copy, every index entry uses this space. This compounds across millions of rows and multiple indexes.
3. **Join performance**: Integer comparisons are faster than string comparisons. With millions of rows, this matters.
4. **Composite natural keys are painful**: If your natural key is (country_code, tax_id), every child table needs both columns as its FK. Every join references both columns.

**When natural keys make sense:**
- Junction/bridge tables where the composite of two FKs is the natural and only key
- Lookup/reference tables with stable, short codes (e.g., `currency_code CHAR(3)`)
- When the natural key IS the data (e.g., ISO country codes)

### 1.4 Relationships Between Tables

```
┌─────────────┐       ┌─────────────────┐       ┌──────────────┐
│  customer    │       │  account         │       │  transaction │
│─────────────│       │─────────────────│       │──────────────│
│ customer_id  │──┐    │ account_id       │──┐    │ txn_id       │
│ first_name   │  │    │ customer_id (FK) │  │    │ account_id   │
│ last_name    │  └──>>│ product_cd       │  └──>>│ amount       │
│ address      │       │ open_date        │       │ txn_date     │
│ city         │       │ close_date       │       │ txn_type_cd  │
│ state        │       │ status           │       │ teller_emp_id│
└─────────────┘       └─────────────────┘       └──────────────┘
     ONE                    MANY                      MANY
```

**Relationship types:**
- **One-to-Many (1:N):** Most common. One customer has many accounts. The FK lives on the "many" side.
- **One-to-One (1:1):** Rare. Used for table splitting (e.g., separating sensitive PII into a separate table for access control) or optional extensions.
- **Many-to-Many (M:N):** Requires a junction table. Example: students ↔ courses needs an `enrollment` table.

```sql
-- Many-to-Many junction table
CREATE TABLE enrollment (
    student_id INT NOT NULL,
    course_id INT NOT NULL,
    enrollment_date DATE NOT NULL,
    grade CHAR(2),
    PRIMARY KEY (student_id, course_id),
    FOREIGN KEY (student_id) REFERENCES student(student_id),
    FOREIGN KEY (course_id) REFERENCES course(course_id)
);
```

---

## 2. Database Design & Normalization

### 2.1 Why Normalization Exists

Normalization is the process of structuring tables to **eliminate redundancy and prevent update anomalies**. Without it, you get:

- **Insert anomaly:** Can't add data without unrelated data (can't add a new department without at least one employee)
- **Update anomaly:** Changing one fact requires updating multiple rows (department name stored in every employee row)
- **Delete anomaly:** Deleting data unintentionally removes unrelated facts (deleting the last employee in a department loses the department info)

### 2.2 Normal Forms (Detailed)

#### First Normal Form (1NF)
**Rule:** Every column contains atomic (indivisible) values. No repeating groups, no arrays, no comma-separated lists.

```sql
-- VIOLATES 1NF: phone_numbers contains multiple values
CREATE TABLE contact_bad (
    contact_id INT PRIMARY KEY,
    name VARCHAR(100),
    phone_numbers VARCHAR(500)  -- "555-1234, 555-5678, 555-9999"
);

-- 1NF COMPLIANT: separate table for phone numbers
CREATE TABLE contact (
    contact_id INT PRIMARY KEY,
    name VARCHAR(100)
);

CREATE TABLE contact_phone (
    contact_id INT NOT NULL,
    phone_type VARCHAR(20) NOT NULL,  -- 'HOME', 'WORK', 'MOBILE'
    phone_number VARCHAR(20) NOT NULL,
    PRIMARY KEY (contact_id, phone_type),
    FOREIGN KEY (contact_id) REFERENCES contact(contact_id)
);
```

**Why this matters at scale:** Searching for a phone number in a comma-separated field requires full table scan with LIKE '%555-1234%' — this can't use indexes and is O(n). With the normalized design, you do an indexed lookup — O(log n).

#### Second Normal Form (2NF)
**Rule:** Must be in 1NF, and every non-key column must depend on the *entire* primary key (no partial dependencies). Only relevant when you have a composite primary key.

```sql
-- VIOLATES 2NF: student_name depends only on student_id, not the full PK
CREATE TABLE enrollment_bad (
    student_id INT,
    course_id INT,
    student_name VARCHAR(100),  -- depends only on student_id
    grade CHAR(2),              -- depends on full PK (student_id, course_id)
    PRIMARY KEY (student_id, course_id)
);

-- 2NF COMPLIANT: student_name moved to its own table
CREATE TABLE student (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(100)
);

CREATE TABLE enrollment (
    student_id INT,
    course_id INT,
    grade CHAR(2),
    PRIMARY KEY (student_id, course_id),
    FOREIGN KEY (student_id) REFERENCES student(student_id)
);
```

#### Third Normal Form (3NF)
**Rule:** Must be in 2NF, and no non-key column depends on another non-key column (no transitive dependencies).

```sql
-- VIOLATES 3NF: city and state depend on zip_code, not on customer_id
CREATE TABLE customer_bad (
    customer_id INT PRIMARY KEY,
    name VARCHAR(100),
    zip_code CHAR(10),
    city VARCHAR(100),       -- determined by zip_code
    state CHAR(2)            -- determined by zip_code
);

-- 3NF COMPLIANT
CREATE TABLE zip_code_lookup (
    zip_code CHAR(10) PRIMARY KEY,
    city VARCHAR(100) NOT NULL,
    state CHAR(2) NOT NULL
);

CREATE TABLE customer (
    customer_id INT PRIMARY KEY,
    name VARCHAR(100),
    zip_code CHAR(10),
    FOREIGN KEY (zip_code) REFERENCES zip_code_lookup(zip_code)
);
```

### 2.3 When to Denormalize (Database Engineer's Judgment Call)

Normalization optimizes for **data integrity and write efficiency**. But real systems also need **read performance**. Denormalization trades integrity guarantees for speed.

**Legitimate reasons to denormalize:**

| Scenario | Denormalization Technique | Tradeoff |
|----------|--------------------------|----------|
| Frequent expensive joins on read-heavy tables | Store derived/redundant columns | Must maintain consistency on writes |
| Reporting/analytics queries | Materialized views, summary tables | Storage cost + refresh latency |
| High-traffic lookups needing sub-ms response | Precomputed columns | Application layer must keep them in sync |
| Hierarchical data (categories, org charts) | Closure tables, nested sets, materialized path | Complex write operations |

**Critical rule:** Always start normalized. Denormalize only when you have *measured* performance data showing the join cost is unacceptable, and you have a plan for maintaining consistency.

```sql
-- Example: Denormalized order total for fast reads
-- Normalized: total is computed by SUM(order_items.price * order_items.quantity)
-- Denormalized: total is stored directly on the order
ALTER TABLE orders ADD COLUMN total_amount DECIMAL(12,2);

-- You MUST use a trigger or application logic to keep this in sync:
CREATE TRIGGER update_order_total AFTER INSERT ON order_items
FOR EACH ROW
BEGIN
    UPDATE orders
    SET total_amount = (
        SELECT SUM(price * quantity) FROM order_items WHERE order_id = NEW.order_id
    )
    WHERE order_id = NEW.order_id;
END;
```

---

## 3. SQL Language Categories (DDL, DML, TCL)

### 3.1 DDL — Data Definition Language

DDL defines and modifies the *structure* of the database. These statements typically cause an **implicit commit** in most databases (you cannot roll back a DDL statement).

```sql
-- CREATE: Define new objects
CREATE TABLE department (
    dept_id SMALLINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50) NOT NULL UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ALTER: Modify existing objects
ALTER TABLE department ADD COLUMN manager_id INT UNSIGNED;
ALTER TABLE department ADD CONSTRAINT fk_dept_manager
    FOREIGN KEY (manager_id) REFERENCES employee(emp_id);
ALTER TABLE department MODIFY COLUMN name VARCHAR(100) NOT NULL;
ALTER TABLE department DROP COLUMN manager_id;

-- DROP: Remove objects entirely (DANGEROUS — no undo)
DROP TABLE IF EXISTS department;

-- TRUNCATE: Remove all rows, reset auto-increment (DDL, not DML — cannot rollback)
TRUNCATE TABLE log_entries;

-- RENAME
RENAME TABLE department TO dept;
```

**Engineer's note on ALTER TABLE in production:**
- `ALTER TABLE` on large tables (millions of rows) can **lock the table for minutes to hours** in MySQL depending on the operation.
- MySQL 5.6+ supports online DDL for many operations (adding indexes, adding nullable columns), but not all.
- For zero-downtime schema changes, use tools like `pt-online-schema-change` (Percona Toolkit) or `gh-ost` (GitHub's online schema migration tool). These create a shadow table, copy data incrementally, and swap atomically.

### 3.2 DML — Data Manipulation Language

DML reads and modifies *data* within existing structures.

```sql
-- INSERT: Add new rows
INSERT INTO department (name) VALUES ('Engineering');

-- Multi-row insert (much faster than individual inserts)
INSERT INTO department (name) VALUES
    ('Engineering'),
    ('Marketing'),
    ('Finance'),
    ('Operations');

-- INSERT ... SELECT: Insert from query results
INSERT INTO department_archive (dept_id, name, archived_at)
SELECT dept_id, name, NOW() FROM department WHERE status = 'INACTIVE';

-- UPDATE: Modify existing rows
UPDATE employee
SET salary = salary * 1.10,
    last_review_date = CURDATE()
WHERE dept_id = 3
  AND hire_date < '2020-01-01';

-- DELETE: Remove rows (can be rolled back, unlike TRUNCATE)
DELETE FROM log_entries WHERE created_at < DATE_SUB(NOW(), INTERVAL 90 DAY);

-- SELECT: Read data (covered extensively in later sections)
SELECT * FROM department WHERE name LIKE 'Eng%';
```

**Bulk operation performance considerations:**

```sql
-- BAD: Individual inserts in a loop (each is a separate transaction)
-- 10,000 inserts = 10,000 disk flushes ≈ very slow
INSERT INTO t VALUES (1, 'a');
INSERT INTO t VALUES (2, 'b');
-- ... 9,998 more

-- GOOD: Batch insert (single transaction, single flush)
INSERT INTO t VALUES (1, 'a'), (2, 'b'), (3, 'c'), ... ;

-- BETTER for huge loads: LOAD DATA INFILE (10-20x faster than INSERT)
LOAD DATA INFILE '/tmp/data.csv'
INTO TABLE t
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n';

-- For bulk updates, consider:
-- 1. Wrapping in explicit transaction
-- 2. Using CASE expressions for multi-row updates
UPDATE employee SET salary = CASE emp_id
    WHEN 1 THEN 75000
    WHEN 2 THEN 82000
    WHEN 3 THEN 91000
END
WHERE emp_id IN (1, 2, 3);
```

### 3.3 TCL — Transaction Control Language

```sql
START TRANSACTION;  -- or BEGIN

-- ... DML operations ...

SAVEPOINT before_risky_update;

-- ... more DML ...

ROLLBACK TO SAVEPOINT before_risky_update;  -- undo to savepoint

COMMIT;    -- make all changes permanent
-- or
ROLLBACK;  -- undo everything since START TRANSACTION
```

Covered in depth in [Section 14: Transactions & Concurrency Control](#14-transactions--concurrency-control).

---

## 4. Data Types — Choosing Correctly Matters

Data type selection directly impacts **storage size, query performance, data integrity, and scalability**. This is not a trivial decision.

### 4.1 Character Types

| Type | Storage | Max Length | Use Case |
|------|---------|-----------|----------|
| `CHAR(n)` | Fixed: exactly n bytes | 255 | Fixed-length codes: country_code CHAR(2), zip CHAR(5) |
| `VARCHAR(n)` | Variable: length + 1-2 bytes | 65,535 | Most string data: names, emails, descriptions |
| `TINYTEXT` | Variable + 1 byte | 255 | Rarely used; VARCHAR is better |
| `TEXT` | Variable + 2 bytes | 65,535 | Longer text where you don't need indexing on full content |
| `MEDIUMTEXT` | Variable + 3 bytes | 16,777,215 | Blog posts, articles |
| `LONGTEXT` | Variable + 4 bytes | 4,294,967,295 | Very large documents (consider: should this be in the DB?) |

**Deep dive — CHAR vs VARCHAR:**

```sql
-- CHAR(10) always stores exactly 10 bytes (right-padded with spaces)
-- 'hello' stored as 'hello     ' (10 bytes)
-- Advantage: fixed-size rows enable faster sequential scans and simpler offset calculations

-- VARCHAR(10) stores only what's needed + 1 byte length prefix
-- 'hello' stored as [5]'hello' (6 bytes)
-- Advantage: saves space for variable-length data

-- RULE OF THUMB:
-- Use CHAR when: values are truly fixed-length AND short (state codes, currency codes, MD5 hashes)
-- Use VARCHAR for everything else
```

**Character sets and collations (critical for internationalization):**

```sql
-- utf8mb4 supports full Unicode including emojis (4 bytes per char max)
-- utf8 in MySQL is NOT real UTF-8 — it only supports 3-byte characters (no emojis)
-- ALWAYS use utf8mb4 for new databases

CREATE TABLE messages (
    id INT PRIMARY KEY,
    content VARCHAR(1000) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci
);

-- Or set at database level:
CREATE DATABASE myapp CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

**Collation matters for queries:**
- `utf8mb4_unicode_ci`: Case-insensitive, accent-insensitive. 'café' = 'CAFE'. Good default.
- `utf8mb4_bin`: Binary comparison. 'A' ≠ 'a'. Use for case-sensitive fields like passwords, tokens.
- Wrong collation = wrong query results + potential index inefficiency.

### 4.2 Numeric Types

#### Integer Types

| Type | Bytes | Signed Range | Unsigned Range | Use Case |
|------|-------|-------------|----------------|----------|
| `TINYINT` | 1 | -128 to 127 | 0 to 255 | Status flags, small enums |
| `SMALLINT` | 2 | -32,768 to 32,767 | 0 to 65,535 | Year, small counts |
| `MEDIUMINT` | 3 | -8M to 8M | 0 to 16M | Medium-range IDs |
| `INT` | 4 | -2.1B to 2.1B | 0 to 4.2B | Most IDs, counts, quantities |
| `BIGINT` | 8 | -9.2×10¹⁸ to 9.2×10¹⁸ | 0 to 1.8×10¹⁹ | Large-scale systems, timestamps |

**Critical decision — INT vs BIGINT for primary keys:**

```sql
-- INT UNSIGNED: max 4,294,967,295 (~4.2 billion)
-- For most applications, this is sufficient for a lifetime
-- But: Instagram hit 2^31 photos in 2015 (signed INT limit)

-- BIGINT UNSIGNED: max 18,446,744,073,709,551,615
-- Use when: high-volume tables (events, logs, IoT data), or if in doubt

-- Size impact across the system:
-- PK: INT = 4 bytes, BIGINT = 8 bytes
-- Every FK reference: same size as PK
-- Every index entry containing the PK: same overhead
-- Table with 10M rows, 3 indexes, 5 FK references elsewhere:
--   INT:    10M × 4 × (1 + 3) + FK overhead ≈ 160MB
--   BIGINT: 10M × 8 × (1 + 3) + FK overhead ≈ 320MB
-- At scale, this doubles memory pressure on buffer pool and indexes
```

#### Floating-Point and Decimal Types

```sql
-- FLOAT: 4 bytes, ~7 significant digits. APPROXIMATE.
-- DOUBLE: 8 bytes, ~15 significant digits. APPROXIMATE.
-- DECIMAL(p,s): Exact precision. p = total digits, s = decimal places.

-- NEVER use FLOAT/DOUBLE for financial data:
SELECT CAST(1.1 AS FLOAT) + CAST(2.2 AS FLOAT);
-- Result might be: 3.3000001907348633 (not exactly 3.3!)

-- ALWAYS use DECIMAL for money:
CREATE TABLE account (
    account_id INT UNSIGNED PRIMARY KEY,
    balance DECIMAL(14,2) NOT NULL DEFAULT 0.00
    -- 14 total digits, 2 decimal places
    -- Range: -999,999,999,999.99 to +999,999,999,999.99
);

-- Alternative: Store money as integers (cents)
-- $123.45 → 12345 (INT)
-- Advantages: no floating-point issues, faster arithmetic
-- Disadvantages: must convert on display, division is tricky
```

### 4.3 Temporal Types

| Type | Format | Range | Storage | Use Case |
|------|--------|-------|---------|----------|
| `DATE` | YYYY-MM-DD | 1000-01-01 to 9999-12-31 | 3 bytes | Birth dates, calendar dates |
| `TIME` | HH:MM:SS | -838:59:59 to 838:59:59 | 3 bytes | Duration, time of day |
| `DATETIME` | YYYY-MM-DD HH:MM:SS | 1000-01-01 to 9999-12-31 | 8 bytes | Event timestamps (no TZ) |
| `TIMESTAMP` | YYYY-MM-DD HH:MM:SS | 1970-01-01 to 2038-01-19 | 4 bytes | Auto-updated timestamps |
| `YEAR` | YYYY | 1901 to 2155 | 1 byte | Year-only data |

**DATETIME vs TIMESTAMP — critical differences:**

```sql
-- TIMESTAMP: Stored as UTC, converted to session timezone on retrieval
-- Automatic behavior: DEFAULT CURRENT_TIMESTAMP, ON UPDATE CURRENT_TIMESTAMP
-- Limited range: 1970-2038 (Year 2038 problem!)
-- 4 bytes storage

-- DATETIME: Stored as-is, no timezone conversion
-- No automatic behavior (must be explicit)
-- Wide range: 1000-9999
-- 8 bytes storage

-- For a global application:
CREATE TABLE event (
    event_id INT PRIMARY KEY,

    -- Use TIMESTAMP for system-managed columns (auto-updates, UTC storage)
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    -- Use DATETIME for user-specified times (stored exactly as given)
    event_date DATETIME NOT NULL,

    -- BEST PRACTICE: Store timezone separately when it matters
    event_timezone VARCHAR(50)  -- 'America/New_York', 'Europe/London'
);

-- BEWARE the Year 2038 Problem:
-- TIMESTAMP max = 2038-01-19 03:14:07 UTC
-- If your system will be running past 2038, use DATETIME or BIGINT (Unix epoch ms)
-- MySQL 8.0.28+ handles this better, but older versions will overflow
```

### 4.4 Other Important Types

```sql
-- ENUM: Predefined set of string values (stored as integers internally)
CREATE TABLE order_item (
    status ENUM('PENDING', 'SHIPPED', 'DELIVERED', 'RETURNED') NOT NULL DEFAULT 'PENDING'
);
-- Pros: Space-efficient (1-2 bytes), self-documenting, enforces valid values
-- Cons: ALTER TABLE to add new values can be expensive on large tables
-- Cons: Ordering is by internal integer, not alphabetical

-- BOOLEAN (alias for TINYINT(1))
CREATE TABLE feature_flag (
    flag_name VARCHAR(100) PRIMARY KEY,
    is_enabled BOOLEAN NOT NULL DEFAULT FALSE
);

-- BLOB types: Binary Large Objects (images, files, serialized data)
-- TINYBLOB, BLOB, MEDIUMBLOB, LONGBLOB
-- Engineer's advice: Store files in object storage (S3), store the URL/path in the database
-- BLOBs in the database: bloat backups, consume buffer pool, can't be CDN-cached

-- JSON (MySQL 5.7+)
CREATE TABLE user_preferences (
    user_id INT PRIMARY KEY,
    prefs JSON NOT NULL DEFAULT '{}',
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);
-- Useful for semi-structured data
-- MySQL can index JSON paths with generated columns:
ALTER TABLE user_preferences
    ADD COLUMN theme VARCHAR(50) GENERATED ALWAYS AS (JSON_UNQUOTE(prefs->'$.theme')) STORED,
    ADD INDEX idx_theme (theme);
```

---

## 5. Tables — Creation, Constraints & Integrity

### 5.1 Complete Table Creation Example

```sql
CREATE TABLE employee (
    -- Primary key: surrogate, unsigned (no negatives), auto-incrementing
    emp_id INT UNSIGNED AUTO_INCREMENT,

    -- Required fields: NOT NULL enforces presence
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(255) NOT NULL,

    -- Optional fields: nullable by default
    phone VARCHAR(20),

    -- Constrained fields
    hire_date DATE NOT NULL,
    termination_date DATE,
    salary DECIMAL(10,2) NOT NULL CHECK (salary >= 0),
    dept_id SMALLINT UNSIGNED NOT NULL,
    manager_id INT UNSIGNED,

    -- Status with default
    status ENUM('ACTIVE', 'INACTIVE', 'ON_LEAVE') NOT NULL DEFAULT 'ACTIVE',

    -- Audit timestamps
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    -- Constraints
    PRIMARY KEY (emp_id),
    UNIQUE KEY uk_email (email),
    CONSTRAINT fk_emp_dept FOREIGN KEY (dept_id) REFERENCES department(dept_id),
    CONSTRAINT fk_emp_manager FOREIGN KEY (manager_id) REFERENCES employee(emp_id),
    CONSTRAINT chk_dates CHECK (termination_date IS NULL OR termination_date >= hire_date)

) ENGINE=InnoDB
  DEFAULT CHARSET=utf8mb4
  COLLATE=utf8mb4_unicode_ci
  COMMENT='Core employee records';
```

### 5.2 Constraint Types In Depth

#### PRIMARY KEY
- Uniquely identifies each row
- Implicitly creates a clustered index (InnoDB stores table data ordered by PK)
- Choose wisely — the PK determines the physical layout of data on disk

```sql
-- Simple PK
PRIMARY KEY (emp_id)

-- Composite PK (for junction tables)
PRIMARY KEY (student_id, course_id)

-- InnoDB clustered index implications:
-- Data is physically sorted by PK on disk
-- Sequential PKs (AUTO_INCREMENT) → sequential inserts → fast
-- Random PKs (UUID) → random inserts → page splits → slow, fragmented
-- If you must use UUIDs, use UUID_TO_BIN() with swap flag for better ordering:
CREATE TABLE session (
    session_id BINARY(16) PRIMARY KEY,  -- UUID stored as binary
    user_id INT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
-- Insert with ordered UUID:
INSERT INTO session (session_id, user_id)
VALUES (UUID_TO_BIN(UUID(), 1), 42);
```

#### FOREIGN KEY

```sql
-- Basic FK
FOREIGN KEY (dept_id) REFERENCES department(dept_id)

-- With cascading actions:
FOREIGN KEY (dept_id) REFERENCES department(dept_id)
    ON UPDATE CASCADE      -- If dept_id changes in department, update here too
    ON DELETE RESTRICT     -- Prevent deleting a department that has employees

-- Cascade options:
-- RESTRICT (default): Block the parent operation. Safest.
-- CASCADE: Propagate the operation to child rows. Dangerous for deletes.
-- SET NULL: Set FK to NULL in child rows. Only if column is nullable.
-- SET DEFAULT: Set FK to default value. Not supported in InnoDB.
-- NO ACTION: Same as RESTRICT in MySQL.
```

**Engineer's perspective on CASCADE DELETE:**

```sql
-- DANGEROUS: Deleting a customer deletes all their orders, items, payments...
FOREIGN KEY (customer_id) REFERENCES customer(customer_id) ON DELETE CASCADE

-- SAFER: Use soft deletes instead
ALTER TABLE customer ADD COLUMN deleted_at TIMESTAMP NULL;
-- Application query: WHERE deleted_at IS NULL
-- Periodic cleanup: Move old soft-deleted records to archive tables
```

#### CHECK Constraints

```sql
-- Value range
CHECK (salary >= 0)
CHECK (discount_pct BETWEEN 0 AND 100)

-- Cross-column validation
CHECK (end_date >= start_date)
CHECK (min_balance <= max_balance)

-- Pattern matching (MySQL 8.0.16+)
CHECK (email REGEXP '^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$')

-- Note: MySQL 8.0.15 and earlier parse but IGNORE check constraints
-- Always verify your MySQL version supports CHECK enforcement
```

#### UNIQUE Constraints

```sql
-- Single column
UNIQUE KEY uk_email (email)

-- Multi-column (combination must be unique)
UNIQUE KEY uk_user_role (user_id, role_id)  -- same user can't have same role twice

-- UNIQUE allows one NULL (in most databases)
-- But MySQL allows multiple NULLs in a UNIQUE column
-- If you need unique-except-null, you may need application logic or a filtered index
```

---

## 6. Querying Data — The SELECT Statement In Depth

### 6.1 Clause Execution Order

This is fundamental to understanding SQL. The *written* order differs from the *execution* order:

```
Written Order:          Execution Order:
─────────────          ────────────────
SELECT        (5)  ←   FROM          (1) — Determine source tables
FROM          (1)  ←   WHERE         (2) — Filter individual rows
WHERE         (2)  ←   GROUP BY      (3) — Group remaining rows
GROUP BY      (3)  ←   HAVING        (4) — Filter groups
HAVING        (4)  ←   SELECT        (5) — Compute output columns
ORDER BY      (6)  ←   ORDER BY      (6) — Sort results
LIMIT         (7)  ←   LIMIT         (7) — Restrict output count
```

**Why this matters:**
1. You cannot use a column alias defined in SELECT within the WHERE clause (WHERE runs before SELECT)
2. You CAN use a column alias in ORDER BY (it runs after SELECT) — MySQL extension
3. WHERE filters *rows before grouping*; HAVING filters *groups after grouping*
4. Aggregate functions (COUNT, SUM) are computed during GROUP BY, not during SELECT

```sql
-- This FAILS:
SELECT first_name, salary * 12 AS annual_salary
FROM employee
WHERE annual_salary > 100000;  -- ERROR: annual_salary doesn't exist yet

-- This WORKS:
SELECT first_name, salary * 12 AS annual_salary
FROM employee
WHERE salary * 12 > 100000;  -- Use the expression directly

-- Or use a subquery/CTE:
WITH emp_annual AS (
    SELECT first_name, salary * 12 AS annual_salary
    FROM employee
)
SELECT * FROM emp_annual WHERE annual_salary > 100000;
```

### 6.2 SELECT Clause Details

```sql
-- Column selection
SELECT first_name, last_name, salary FROM employee;

-- All columns (avoid in production code — fragile, wasteful)
SELECT * FROM employee;

-- Expressions and computations
SELECT
    first_name,
    last_name,
    salary,
    salary * 12 AS annual_salary,
    salary * 12 * 0.70 AS after_tax_annual,
    DATEDIFF(CURDATE(), hire_date) AS days_employed,
    YEAR(CURDATE()) - YEAR(hire_date) AS approx_years
FROM employee;

-- DISTINCT: Remove duplicate rows
SELECT DISTINCT dept_id FROM employee;
-- WARNING: DISTINCT applies to the entire row, not just one column
-- DISTINCT forces a sort or hash — expensive on large result sets

-- Conditional expressions in SELECT
SELECT
    first_name,
    salary,
    CASE
        WHEN salary < 40000 THEN 'Junior'
        WHEN salary < 80000 THEN 'Mid'
        WHEN salary < 120000 THEN 'Senior'
        ELSE 'Executive'
    END AS salary_band,
    IF(termination_date IS NULL, 'Active', 'Terminated') AS status
FROM employee;
```

### 6.3 FROM Clause — Table References and Subqueries

```sql
-- Simple table reference
FROM employee

-- Aliased table (required for self-joins, convenient for complex queries)
FROM employee e

-- Subquery in FROM (derived table)
FROM (
    SELECT dept_id, AVG(salary) AS avg_salary
    FROM employee
    GROUP BY dept_id
) AS dept_averages

-- Common Table Expressions (CTEs) — cleaner than derived tables
WITH dept_averages AS (
    SELECT dept_id, AVG(salary) AS avg_salary
    FROM employee
    GROUP BY dept_id
),
high_salary_depts AS (
    SELECT dept_id FROM dept_averages WHERE avg_salary > 80000
)
SELECT e.first_name, e.salary, da.avg_salary
FROM employee e
JOIN dept_averages da ON e.dept_id = da.dept_id
WHERE e.dept_id IN (SELECT dept_id FROM high_salary_depts);
```

**CTEs vs Subqueries — Engineer's preference:**
- CTEs are more readable, self-documenting, and can be referenced multiple times
- In MySQL 8.0+, CTEs can be recursive (essential for tree/graph traversal)
- Performance: MySQL 8.0 materializes CTEs by default; subqueries may be optimized differently
- Use CTEs for complex queries; simple subqueries are fine inline

---

## 7. Filtering — WHERE Clause Mastery

### 7.1 Comparison Operators

```sql
-- Equality and inequality
WHERE status = 'ACTIVE'
WHERE dept_id != 3          -- or <>
WHERE salary > 50000
WHERE hire_date <= '2020-01-01'

-- BETWEEN (inclusive on both ends)
WHERE salary BETWEEN 50000 AND 80000
-- Equivalent to: WHERE salary >= 50000 AND salary <= 80000

-- IS NULL / IS NOT NULL (cannot use = NULL!)
WHERE termination_date IS NULL      -- currently employed
WHERE manager_id IS NOT NULL        -- has a manager

-- Why "= NULL" doesn't work:
-- NULL represents "unknown". Is unknown = unknown? Unknown!
-- NULL = NULL → NULL (not TRUE)
-- Always use IS NULL or IS NOT NULL
```

### 7.2 String Matching

```sql
-- LIKE: Pattern matching
WHERE last_name LIKE 'Sm%'      -- starts with 'Sm'
WHERE email LIKE '%@gmail.com'  -- ends with @gmail.com (CANNOT use index!)
WHERE first_name LIKE '_an'     -- 3 chars, ends in 'an' (Dan, Jan, etc.)

-- % = any number of characters (including zero)
-- _ = exactly one character

-- IMPORTANT: Leading wildcard (LIKE '%xyz') prevents index usage
-- For suffix/substring searches, consider: full-text indexes, reverse indexes, or search engines

-- REGEXP: Regular expression matching (slower than LIKE)
WHERE email REGEXP '^[a-z]+\\.[a-z]+@company\\.com$'
-- Use for complex patterns; avoid in high-volume queries

-- Full-text search (for TEXT columns with FULLTEXT index)
ALTER TABLE articles ADD FULLTEXT INDEX ft_content (title, body);
SELECT * FROM articles
WHERE MATCH(title, body) AGAINST('database scalability' IN NATURAL LANGUAGE MODE);
```

### 7.3 Membership and Ranges

```sql
-- IN: Match against a list
WHERE dept_id IN (1, 3, 5, 7)
WHERE status IN ('ACTIVE', 'ON_LEAVE')

-- NOT IN: Exclude list (be careful with NULLs!)
WHERE dept_id NOT IN (SELECT dept_id FROM closed_departments)
-- WARNING: If the subquery returns any NULL, NOT IN returns no rows!
-- NULL in the list makes every comparison UNKNOWN
-- Safer: Use NOT EXISTS instead

-- Correct approach for NOT IN with potential NULLs:
WHERE NOT EXISTS (
    SELECT 1 FROM closed_departments cd WHERE cd.dept_id = e.dept_id
)
```

### 7.4 Compound Conditions

```sql
-- AND: All conditions must be true
WHERE status = 'ACTIVE' AND dept_id = 3 AND salary > 50000

-- OR: At least one condition must be true
WHERE dept_id = 1 OR dept_id = 3 OR dept_id = 5
-- Better written as: WHERE dept_id IN (1, 3, 5)

-- NOT: Negate a condition
WHERE NOT (salary > 100000)  -- same as: WHERE salary <= 100000

-- Operator precedence: NOT > AND > OR
-- This catches people:
WHERE status = 'ACTIVE' OR status = 'ON_LEAVE' AND dept_id = 3
-- Evaluates as: status = 'ACTIVE' OR (status = 'ON_LEAVE' AND dept_id = 3)
-- Probably intended: (status = 'ACTIVE' OR status = 'ON_LEAVE') AND dept_id = 3
-- ALWAYS use parentheses to make intent explicit
```

### 7.5 WHERE Clause Performance Implications

```sql
-- SARGABLE (Search ARGument ABLE) — can use indexes:
WHERE salary > 50000                    -- direct comparison
WHERE hire_date BETWEEN '2020-01-01' AND '2020-12-31'
WHERE last_name LIKE 'Sm%'            -- prefix search
WHERE dept_id IN (1, 2, 3)

-- NON-SARGABLE — cannot use indexes (full table scan):
WHERE YEAR(hire_date) = 2020           -- function on column
WHERE salary * 12 > 600000            -- expression on column
WHERE last_name LIKE '%mith'          -- leading wildcard
WHERE UPPER(email) = 'FOO@BAR.COM'   -- function on column

-- Fix non-sargable queries:
-- Instead of: WHERE YEAR(hire_date) = 2020
WHERE hire_date >= '2020-01-01' AND hire_date < '2021-01-01'

-- Instead of: WHERE salary * 12 > 600000
WHERE salary > 50000

-- Instead of: WHERE UPPER(email) = 'FOO@BAR.COM'
-- Use a case-insensitive collation, or:
-- Add a generated column: email_lower VARCHAR(255) GENERATED ALWAYS AS (LOWER(email)) STORED
-- Then index and query the generated column
```

---

## 8. Joins — Combining Data Across Tables

### 8.1 INNER JOIN (The Most Common)

Returns only rows that have matching values in both tables.

```sql
-- Explicit join syntax (always use this)
SELECT e.first_name, e.last_name, d.name AS department
FROM employee e
INNER JOIN department d ON e.dept_id = d.dept_id;

-- Multiple joins
SELECT
    e.first_name,
    e.last_name,
    d.name AS department,
    m.first_name AS manager_first_name,
    b.name AS branch
FROM employee e
INNER JOIN department d ON e.dept_id = d.dept_id
INNER JOIN employee m ON e.manager_id = m.emp_id
INNER JOIN branch b ON e.branch_id = b.branch_id;

-- NEVER use the old implicit join syntax:
-- SELECT * FROM employee, department WHERE employee.dept_id = department.dept_id;
-- It's error-prone (miss a WHERE condition → accidental cross join) and harder to read
```

**How joins work internally (query execution):**

The optimizer chooses from several join algorithms:

1. **Nested Loop Join:** For each row in table A, scan matching rows in table B. O(n*m) without index, O(n*log m) with index on join column. Good for small tables or indexed joins.

2. **Hash Join (MySQL 8.0.18+):** Build a hash table from the smaller table, probe with the larger table. O(n+m). Good for large unindexed joins.

3. **Sort-Merge Join:** Sort both tables on the join column, then merge. O(n log n + m log m). Good when both sides are large and sorted.

**The optimizer's choice depends on:**
- Table sizes and statistics
- Available indexes
- Join conditions
- Memory available (join_buffer_size)

```sql
-- EXPLAIN shows you the join strategy:
EXPLAIN SELECT e.first_name, d.name
FROM employee e
JOIN department d ON e.dept_id = d.dept_id
WHERE e.salary > 50000;

-- Key columns to examine in EXPLAIN output:
-- type: const > eq_ref > ref > range > index > ALL (best to worst)
-- key: which index is being used
-- rows: estimated rows examined (lower is better)
-- Extra: "Using index" (covering index), "Using filesort" (extra sort), "Using temporary" (temp table)
```

### 8.2 OUTER JOINs

Returns all rows from one or both tables, with NULLs where there's no match.

```sql
-- LEFT OUTER JOIN: All rows from left table, matches from right (or NULL)
SELECT e.first_name, d.name AS department
FROM employee e
LEFT JOIN department d ON e.dept_id = d.dept_id;
-- Shows ALL employees, even those with no department (d.name will be NULL)

-- RIGHT OUTER JOIN: All rows from right table, matches from left (or NULL)
SELECT e.first_name, d.name AS department
FROM employee e
RIGHT JOIN department d ON e.dept_id = d.dept_id;
-- Shows ALL departments, even those with no employees

-- Find unmatched rows (anti-join pattern)
-- "Which departments have no employees?"
SELECT d.name
FROM department d
LEFT JOIN employee e ON d.dept_id = e.dept_id
WHERE e.emp_id IS NULL;

-- Performance comparison for anti-join:
-- LEFT JOIN ... WHERE IS NULL  → Generally fastest in MySQL
-- NOT EXISTS (subquery)         → Often same performance
-- NOT IN (subquery)             → Dangerous with NULLs, sometimes slower
```

### 8.3 CROSS JOIN (Cartesian Product)

Every row from table A combined with every row from table B. Rarely used intentionally.

```sql
-- Explicit cross join
SELECT m.name AS month, y.year
FROM months m
CROSS JOIN years y;
-- 12 months × 5 years = 60 rows
-- Useful for generating combinations, calendars, test data

-- DANGER: Cross join on large tables
-- 10,000 × 10,000 = 100,000,000 rows → will crash your query or consume all memory
```

### 8.4 SELF JOIN

A table joined to itself. Essential for hierarchical data.

```sql
-- Employee hierarchy: find each employee's manager
SELECT
    e.first_name AS employee,
    m.first_name AS manager
FROM employee e
LEFT JOIN employee m ON e.manager_id = m.emp_id;

-- Find employees who earn more than their manager
SELECT e.first_name, e.salary, m.first_name AS manager, m.salary AS manager_salary
FROM employee e
JOIN employee m ON e.manager_id = m.emp_id
WHERE e.salary > m.salary;

-- Recursive CTE for full hierarchy (MySQL 8.0+)
WITH RECURSIVE org_chart AS (
    -- Anchor: top-level employees (no manager)
    SELECT emp_id, first_name, manager_id, 0 AS depth,
           CAST(first_name AS CHAR(500)) AS path
    FROM employee
    WHERE manager_id IS NULL

    UNION ALL

    -- Recursive: find each person's reports
    SELECT e.emp_id, e.first_name, e.manager_id, oc.depth + 1,
           CONCAT(oc.path, ' > ', e.first_name)
    FROM employee e
    JOIN org_chart oc ON e.manager_id = oc.emp_id
)
SELECT * FROM org_chart ORDER BY path;
```

### 8.5 Join Strategy for Database Engineers

```
                    ┌──────────────────────────────────────────┐
                    │          JOIN DECISION TREE               │
                    └──────────────────────────────────────────┘

Need ALL rows from both tables?  ──→  FULL OUTER JOIN
                                       (MySQL: use UNION of LEFT + RIGHT JOIN)
          │ No
          ▼
Need ALL rows from left table?  ──→  LEFT JOIN
          │ No
          ▼
Need ALL rows from right table?  ──→  RIGHT JOIN (or rewrite as LEFT JOIN)
          │ No
          ▼
Need only matching rows?  ──→  INNER JOIN (default, most common)
          │
          ▼
Need all combinations?  ──→  CROSS JOIN (use with extreme caution)
```

---

## 9. Set Operations — UNION, INTERSECT, EXCEPT

### 9.1 UNION and UNION ALL

```sql
-- UNION: Combines results and removes duplicates (requires sort/hash)
SELECT first_name, last_name FROM employee
UNION
SELECT first_name, last_name FROM contractor;

-- UNION ALL: Combines results keeping duplicates (faster — no dedup step)
SELECT first_name, last_name FROM employee
UNION ALL
SELECT first_name, last_name FROM contractor;

-- Rules:
-- 1. Same number of columns in each SELECT
-- 2. Compatible data types in corresponding positions
-- 3. Column names come from the FIRST SELECT
-- 4. ORDER BY applies to the entire result (goes at the end)

-- Practical example: Unified activity feed
SELECT 'LOGIN' AS event_type, user_id, login_time AS event_time FROM login_log
UNION ALL
SELECT 'PURCHASE', user_id, purchase_time FROM purchase_log
UNION ALL
SELECT 'SUPPORT_TICKET', user_id, created_at FROM support_tickets
ORDER BY event_time DESC
LIMIT 100;
```

**Performance note:** Always prefer UNION ALL when you know there are no duplicates or don't care about them. UNION forces a DISTINCT operation (sort or hash), which is expensive on large result sets.

### 9.2 INTERSECT and EXCEPT (MySQL 8.0.31+)

```sql
-- INTERSECT: Only rows appearing in both queries
SELECT customer_id FROM online_orders
INTERSECT
SELECT customer_id FROM in_store_orders;
-- Customers who shop both online and in-store

-- EXCEPT (or MINUS in Oracle): Rows in first query but not in second
SELECT customer_id FROM all_customers
EXCEPT
SELECT customer_id FROM orders;
-- Customers who have never placed an order

-- For older MySQL versions, use equivalent JOIN/subquery patterns:
-- INTERSECT equivalent:
SELECT DISTINCT o.customer_id
FROM online_orders o
INNER JOIN in_store_orders i ON o.customer_id = i.customer_id;

-- EXCEPT equivalent:
SELECT c.customer_id FROM all_customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
WHERE o.customer_id IS NULL;
```

---

## 10. Grouping & Aggregation

### 10.1 Aggregate Functions

```sql
-- COUNT
COUNT(*)              -- Count all rows (including NULLs)
COUNT(column)         -- Count non-NULL values in column
COUNT(DISTINCT col)   -- Count distinct non-NULL values

-- SUM, AVG
SUM(salary)           -- Total of all non-NULL values
AVG(salary)           -- Average of all non-NULL values
-- WARNING: AVG ignores NULLs. If 3 employees have salaries 50k, 60k, NULL:
-- AVG = (50k + 60k) / 2 = 55k (NOT 36.67k)
-- If NULL means "zero", use COALESCE: AVG(COALESCE(salary, 0))

-- MIN, MAX
MIN(hire_date)        -- Earliest hire date
MAX(salary)           -- Highest salary

-- GROUP_CONCAT (MySQL-specific, very useful)
GROUP_CONCAT(first_name ORDER BY first_name SEPARATOR ', ')
-- Returns: "Alice, Bob, Charlie"
-- Default max length: 1024 bytes. Increase with:
-- SET SESSION group_concat_max_len = 1000000;
```

### 10.2 GROUP BY In Depth

```sql
-- Basic grouping
SELECT dept_id, COUNT(*) AS emp_count, AVG(salary) AS avg_salary
FROM employee
WHERE status = 'ACTIVE'
GROUP BY dept_id;

-- Multi-column grouping
SELECT dept_id, YEAR(hire_date) AS hire_year, COUNT(*) AS hires
FROM employee
GROUP BY dept_id, YEAR(hire_date)
ORDER BY dept_id, hire_year;

-- GROUP BY with expressions
SELECT
    CASE
        WHEN salary < 40000 THEN 'Under 40k'
        WHEN salary < 80000 THEN '40k-80k'
        ELSE 'Over 80k'
    END AS salary_band,
    COUNT(*) AS emp_count
FROM employee
GROUP BY salary_band;  -- MySQL allows alias in GROUP BY (non-standard)

-- ROLLUP: Add subtotals and grand total
SELECT
    COALESCE(d.name, 'ALL DEPARTMENTS') AS department,
    COALESCE(e.status, 'ALL STATUSES') AS status,
    COUNT(*) AS count,
    SUM(e.salary) AS total_salary
FROM employee e
JOIN department d ON e.dept_id = d.dept_id
GROUP BY d.name, e.status WITH ROLLUP;

-- Result includes:
-- Engineering, ACTIVE, 25, 1500000
-- Engineering, ON_LEAVE, 3, 180000
-- Engineering, NULL (all statuses), 28, 1680000    ← subtotal
-- Marketing, ACTIVE, 15, 750000
-- Marketing, NULL, 15, 750000                       ← subtotal
-- NULL, NULL, 43, 2430000                           ← grand total
```

### 10.3 HAVING — Filter After Grouping

```sql
-- WHERE filters rows BEFORE grouping
-- HAVING filters groups AFTER grouping

-- Find departments with average salary > 70k
SELECT dept_id, AVG(salary) AS avg_sal
FROM employee
GROUP BY dept_id
HAVING avg_sal > 70000;

-- Find products ordered more than 100 times in the last month
SELECT product_id, COUNT(*) AS order_count
FROM order_items
WHERE order_date >= DATE_SUB(CURDATE(), INTERVAL 1 MONTH)  -- WHERE: filter rows
GROUP BY product_id
HAVING order_count > 100  -- HAVING: filter groups
ORDER BY order_count DESC;

-- Common mistake: Using HAVING where WHERE should be used
-- BAD (works but inefficient):
SELECT dept_id, COUNT(*) FROM employee
GROUP BY dept_id
HAVING dept_id IN (1, 2, 3);  -- This filters AFTER grouping all depts

-- GOOD (filter early, group less data):
SELECT dept_id, COUNT(*) FROM employee
WHERE dept_id IN (1, 2, 3)    -- This filters BEFORE grouping
GROUP BY dept_id;
```

---

## 11. Subqueries — Queries Within Queries

### 11.1 Noncorrelated Subqueries

Execute once, independently of the outer query.

```sql
-- Scalar subquery (returns single value)
SELECT first_name, salary,
    (SELECT AVG(salary) FROM employee) AS company_avg,
    salary - (SELECT AVG(salary) FROM employee) AS diff_from_avg
FROM employee;

-- Multi-row subquery with IN
SELECT * FROM employee
WHERE dept_id IN (
    SELECT dept_id FROM department WHERE location = 'New York'
);

-- Multi-row subquery with ALL/ANY
-- Employees who earn more than ALL employees in dept 3
SELECT first_name, salary FROM employee
WHERE salary > ALL (SELECT salary FROM employee WHERE dept_id = 3);

-- Employees who earn more than ANY employee in dept 3 (= more than the minimum)
SELECT first_name, salary FROM employee
WHERE salary > ANY (SELECT salary FROM employee WHERE dept_id = 3);
```

### 11.2 Correlated Subqueries

Execute once per row of the outer query. More powerful but potentially slower.

```sql
-- Find employees who earn above their department's average
SELECT e.first_name, e.salary, e.dept_id
FROM employee e
WHERE e.salary > (
    SELECT AVG(salary)
    FROM employee
    WHERE dept_id = e.dept_id  -- references outer query's e.dept_id
);

-- EXISTS: True if subquery returns at least one row
-- Find departments that have at least one employee earning > 100k
SELECT d.name FROM department d
WHERE EXISTS (
    SELECT 1 FROM employee e
    WHERE e.dept_id = d.dept_id AND e.salary > 100000
);

-- EXISTS vs IN — performance difference:
-- EXISTS is often faster when the subquery table is large
--   because it short-circuits (stops at first match)
-- IN is often faster when the subquery result is small
--   because it's evaluated once and the result set is hashed

-- NOT EXISTS (safer than NOT IN with NULLs)
-- Find customers with no orders
SELECT c.customer_id, c.name
FROM customer c
WHERE NOT EXISTS (
    SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id
);
```

### 11.3 Subqueries as Tables (Derived Tables)

```sql
-- In FROM clause
SELECT dept_name, emp_count
FROM (
    SELECT d.name AS dept_name, COUNT(*) AS emp_count
    FROM department d
    JOIN employee e ON d.dept_id = e.dept_id
    GROUP BY d.name
) AS dept_counts
WHERE emp_count > 10;

-- Better: Use CTE (more readable, can be referenced multiple times)
WITH dept_counts AS (
    SELECT d.name AS dept_name, COUNT(*) AS emp_count
    FROM department d
    JOIN employee e ON d.dept_id = e.dept_id
    GROUP BY d.name
)
SELECT * FROM dept_counts WHERE emp_count > 10;
```

### 11.4 Advanced Subquery Patterns

```sql
-- Row constructor subquery (compare multiple columns)
SELECT * FROM employee
WHERE (dept_id, salary) IN (
    SELECT dept_id, MAX(salary) FROM employee GROUP BY dept_id
);
-- Returns the highest-paid employee in each department

-- Lateral join (MySQL 8.0.14+): correlated subquery in FROM clause
-- Top 3 orders per customer
SELECT c.name, top_orders.*
FROM customer c
JOIN LATERAL (
    SELECT order_id, total_amount
    FROM orders o
    WHERE o.customer_id = c.customer_id
    ORDER BY total_amount DESC
    LIMIT 3
) AS top_orders ON TRUE;

-- Window functions (alternative to many subqueries, MySQL 8.0+)
-- Rank employees by salary within their department
SELECT
    first_name,
    dept_id,
    salary,
    RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS dept_rank,
    DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS dept_dense_rank,
    ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS dept_row_num,
    SUM(salary) OVER (PARTITION BY dept_id) AS dept_total_salary,
    salary / SUM(salary) OVER (PARTITION BY dept_id) * 100 AS pct_of_dept_salary
FROM employee;
```

---

## 12. Indexes — The Key to Performance

### 12.1 How Indexes Work (B-Tree Deep Dive)

An index is a data structure that allows the database to find rows without scanning the entire table. Think of it like a book's index — instead of reading every page to find "SQL", you look up "SQL" in the index and go directly to the right page.

**B-Tree (Balanced Tree) Index — The Default:**

```
                        [50]
                       /    \
                [25, 35]    [75, 90]
               /   |   \   /   |   \
           [10,20][30,33][40,45][60,70][80,85][95,99]
                    ↓
              Leaf nodes point to actual data rows (or PKs in InnoDB)
```

- **Height:** Typically 3-4 levels even for millions of rows (branching factor ~100-500)
- **Lookup time:** O(log n) — finding one row in 10 million takes ~3-4 disk reads
- **Ordered:** Supports range queries, ORDER BY, MIN/MAX efficiently
- **InnoDB specifics:** Secondary indexes store the PK value (not row pointer), so the engine does a "bookmark lookup" from secondary index → PK index → row data

```sql
-- Create indexes
CREATE INDEX idx_last_name ON employee(last_name);
CREATE INDEX idx_dept_salary ON employee(dept_id, salary);  -- composite
CREATE UNIQUE INDEX idx_email ON employee(email);

-- Or during table creation:
CREATE TABLE employee (
    emp_id INT PRIMARY KEY,      -- implicit clustered index
    email VARCHAR(255),
    dept_id INT,
    salary DECIMAL(10,2),
    INDEX idx_dept (dept_id),
    INDEX idx_salary (salary),
    UNIQUE INDEX idx_email (email)
);
```

### 12.2 Index Types and When to Use Them

```sql
-- 1. Single-column index
CREATE INDEX idx_status ON employee(status);
-- Good for: WHERE status = 'ACTIVE'
-- Good for: ORDER BY status

-- 2. Composite (multi-column) index — ORDER MATTERS
CREATE INDEX idx_dept_salary ON employee(dept_id, salary);
-- Follows the "leftmost prefix" rule:
-- ✓ Can satisfy: WHERE dept_id = 3
-- ✓ Can satisfy: WHERE dept_id = 3 AND salary > 50000
-- ✓ Can satisfy: WHERE dept_id = 3 ORDER BY salary
-- ✗ CANNOT satisfy: WHERE salary > 50000 (dept_id is not in query)
-- Think of it like a phone book sorted by (last_name, first_name):
--   You can look up by last_name, or last_name + first_name
--   You CANNOT efficiently look up by first_name alone

-- 3. Covering index: includes all columns needed by the query
CREATE INDEX idx_covering ON employee(dept_id, salary, first_name);
-- This query can be answered entirely from the index (no table lookup):
SELECT first_name, salary FROM employee WHERE dept_id = 3;
-- EXPLAIN shows: "Using index" (very fast)

-- 4. Prefix index (for long strings)
CREATE INDEX idx_email_prefix ON employee(email(20));
-- Indexes first 20 characters only
-- Reduces index size significantly
-- Tradeoff: less selective, can't use for ORDER BY or covering index

-- 5. Full-text index
ALTER TABLE articles ADD FULLTEXT INDEX ft_idx (title, body);
-- For natural language text search
-- Supports: MATCH(title, body) AGAINST('search terms')

-- 6. Spatial index (for geographic data)
CREATE SPATIAL INDEX idx_location ON stores(geo_point);
```

### 12.3 Index Design Strategy (Engineering Perspective)

```
┌─────────────────────────────────────────────────────────────────┐
│                    INDEX DESIGN PRINCIPLES                       │
├─────────────────────────────────────────────────────────────────┤
│ 1. Index columns in WHERE, JOIN, ORDER BY, GROUP BY clauses     │
│ 2. High selectivity first in composite indexes                  │
│ 3. Consider covering indexes for critical queries               │
│ 4. Don't over-index (each index slows writes)                  │
│ 5. Monitor slow queries (slow_query_log) to find missing indexes│
│ 6. Use EXPLAIN to verify index usage                            │
│ 7. Remove unused indexes (check sys.schema_unused_indexes)      │
└─────────────────────────────────────────────────────────────────┘
```

```sql
-- Analyze query with EXPLAIN
EXPLAIN FORMAT=JSON
SELECT e.first_name, d.name, e.salary
FROM employee e
JOIN department d ON e.dept_id = d.dept_id
WHERE e.salary > 50000 AND e.status = 'ACTIVE'
ORDER BY e.salary DESC;

-- Key metrics to check:
-- "access_type": "ref" or "range" (good), "ALL" (bad — full table scan)
-- "key": name of index used (NULL = no index used)
-- "rows_examined_per_scan": lower is better
-- "filtered": percentage of rows that pass filter (higher is better)
-- "using_filesort": true = extra sort step needed (consider adding ORDER BY col to index)
-- "using_temporary": true = temp table needed (consider optimizing GROUP BY)

-- For the above query, an optimal index might be:
CREATE INDEX idx_status_salary ON employee(status, salary);
-- This covers: WHERE status = 'ACTIVE' AND salary > 50000 ORDER BY salary DESC
```

### 12.4 The Cost of Indexes

```
Write operation costs:

INSERT: Must update EVERY index on the table
UPDATE: Must update indexes on modified columns
DELETE: Must update EVERY index on the table

Table with 0 indexes: INSERT ≈ 1 write operation
Table with 5 indexes: INSERT ≈ 6 write operations (1 table + 5 indexes)

Each index also:
- Consumes disk space (can be 20-50% of table size per index)
- Consumes buffer pool memory (indexes should fit in RAM for best performance)
- Increases backup size and time
- Slows down bulk operations significantly
```

**Rule of thumb:** OLTP tables (frequent writes) should have 3-5 indexes max. OLAP/reporting tables (read-heavy) can have more.

```sql
-- Find unused indexes (MySQL 8.0+ via sys schema)
SELECT * FROM sys.schema_unused_indexes
WHERE object_schema NOT IN ('mysql', 'sys', 'performance_schema');

-- Find duplicate/redundant indexes
SELECT * FROM sys.schema_redundant_indexes
WHERE table_schema = 'your_database';
```

---

## 13. Constraints — Enforcing Data Integrity

### 13.1 Why Constraints Are Your First Line of Defense

Data integrity issues compound over time. A single bad row can cascade into incorrect reports, broken joins, and application errors. **Never rely solely on application code for data integrity** — applications have bugs, multiple applications may write to the same database, and manual SQL operations bypass application logic entirely.

```
Data Integrity Layers:

┌──────────────────────────────────────────────────────┐
│  Application Validation  (first check, user-facing)  │
├──────────────────────────────────────────────────────┤
│  Database Constraints    (enforced, always reliable)  │  ← THIS IS THE GUARANTEE
├──────────────────────────────────────────────────────┤
│  Database Triggers       (complex business rules)     │
├──────────────────────────────────────────────────────┤
│  Stored Procedures       (encapsulated operations)    │
└──────────────────────────────────────────────────────┘
```

### 13.2 Comprehensive Constraint Example

```sql
CREATE TABLE bank_account (
    account_id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,

    -- NOT NULL: Balance must always have a value
    balance DECIMAL(14,2) NOT NULL DEFAULT 0.00,

    -- CHECK: Business rules at the database level
    CONSTRAINT chk_positive_balance CHECK (balance >= 0),

    -- FOREIGN KEY: Referential integrity
    customer_id INT UNSIGNED NOT NULL,
    CONSTRAINT fk_account_customer
        FOREIGN KEY (customer_id) REFERENCES customer(customer_id)
        ON DELETE RESTRICT    -- Can't delete customer who has accounts
        ON UPDATE CASCADE,    -- If customer_id changes, update here

    -- UNIQUE: No duplicate account numbers
    account_number VARCHAR(20) NOT NULL,
    CONSTRAINT uk_account_number UNIQUE (account_number),

    -- Status must be one of predefined values
    status ENUM('OPEN', 'CLOSED', 'FROZEN', 'DORMANT') NOT NULL DEFAULT 'OPEN',

    -- Dates with cross-column constraint
    opened_date DATE NOT NULL DEFAULT (CURDATE()),
    closed_date DATE,
    CONSTRAINT chk_close_after_open CHECK (closed_date IS NULL OR closed_date >= opened_date)
);
```

### 13.3 Foreign Key Strategies for Different Scenarios

```sql
-- SCENARIO 1: Strict referential integrity (financial systems)
-- Can never delete or change the parent while children exist
ON DELETE RESTRICT ON UPDATE RESTRICT

-- SCENARIO 2: Cascading hierarchy (organizational data)
-- Deleting a parent deletes all children (use with caution)
ON DELETE CASCADE ON UPDATE CASCADE

-- SCENARIO 3: Optional relationships (user preferences)
-- If parent is deleted, null out the reference
ON DELETE SET NULL ON UPDATE CASCADE

-- SCENARIO 4: Soft deletes (most production systems)
-- Don't use ON DELETE at all — use application-level soft delete
-- Add: deleted_at TIMESTAMP NULL, is_deleted BOOLEAN DEFAULT FALSE
-- All queries include: WHERE is_deleted = FALSE
-- Periodic archival job moves old soft-deleted rows to archive tables
```

---

## 14. Transactions & Concurrency Control

### 14.1 ACID Properties — The Foundation of Reliable Databases

```
A - ATOMICITY
    A transaction is all-or-nothing. If any part fails, the entire
    transaction is rolled back. You never have a "half-completed" state.

    Example: Transferring $100 between accounts:
    1. Debit account A: -$100
    2. Credit account B: +$100
    Both must succeed, or neither should happen.

C - CONSISTENCY
    A transaction moves the database from one valid state to another.
    All constraints (PK, FK, CHECK, etc.) are satisfied before and after.

    Example: After the transfer, the total balance across both accounts
    should remain the same (conservation invariant).

I - ISOLATION
    Concurrent transactions don't interfere with each other.
    Each transaction sees a consistent snapshot of the database,
    as if it were the only transaction running.

    Example: While the transfer is happening, another transaction
    reading account balances shouldn't see the intermediate state
    where A is debited but B isn't yet credited.

D - DURABILITY
    Once committed, the data survives system crashes, power failures, etc.
    The database writes to the transaction log (WAL/redo log) BEFORE
    confirming the commit.

    Example: After COMMIT returns success, the transfer is permanent
    even if the server crashes one millisecond later.
```

### 14.2 Transaction Usage

```sql
-- Basic transaction
START TRANSACTION;

-- Debit source account
UPDATE account SET balance = balance - 100.00 WHERE account_id = 1001;

-- Verify sufficient funds (application checks the result)
-- If balance went negative, our CHECK constraint would have thrown an error

-- Credit destination account
UPDATE account SET balance = balance + 100.00 WHERE account_id = 1002;

-- Record the transfer
INSERT INTO transfer_log (from_acct, to_acct, amount, transfer_date)
VALUES (1001, 1002, 100.00, NOW());

COMMIT;

-- If anything goes wrong:
ROLLBACK;
```

### 14.3 Savepoints — Partial Rollback

```sql
START TRANSACTION;

INSERT INTO orders (customer_id, order_date) VALUES (42, NOW());
SET @order_id = LAST_INSERT_ID();

SAVEPOINT items_start;

INSERT INTO order_items (order_id, product_id, quantity) VALUES (@order_id, 101, 2);
INSERT INTO order_items (order_id, product_id, quantity) VALUES (@order_id, 102, 1);

-- Oops, product 102 is out of stock
ROLLBACK TO SAVEPOINT items_start;

-- Try different items
INSERT INTO order_items (order_id, product_id, quantity) VALUES (@order_id, 101, 2);
INSERT INTO order_items (order_id, product_id, quantity) VALUES (@order_id, 103, 1);

COMMIT;  -- Order is created with items 101 and 103
```

### 14.4 Isolation Levels — The Concurrency/Consistency Tradeoff

```
Level                │ Dirty Read │ Non-Repeatable │ Phantom │ Performance
                     │            │     Read       │  Read   │
─────────────────────┼────────────┼────────────────┼─────────┼────────────
READ UNCOMMITTED     │    Yes     │      Yes       │   Yes   │ Fastest
READ COMMITTED       │    No      │      Yes       │   Yes   │ Fast
REPEATABLE READ ★    │    No      │      No        │   Yes*  │ Moderate
SERIALIZABLE         │    No      │      No        │   No    │ Slowest

★ = MySQL/InnoDB default
* = InnoDB uses next-key locking to prevent most phantom reads
```

**Concurrency anomalies explained:**

```sql
-- DIRTY READ: Reading data from an uncommitted transaction
-- Session 1:                          Session 2:
START TRANSACTION;                     START TRANSACTION;
UPDATE account SET balance = 0
  WHERE id = 1;                        SELECT balance FROM account
                                         WHERE id = 1;
                                       -- Reads 0 (the uncommitted change!)
ROLLBACK;                              -- Balance is actually still 100
                                       -- Session 2 acted on false information

-- NON-REPEATABLE READ: Same query returns different results within a transaction
-- Session 1:                          Session 2:
START TRANSACTION;
SELECT salary FROM employee
  WHERE id = 1;  -- Returns 50000
                                       UPDATE employee SET salary = 60000
                                         WHERE id = 1;
                                       COMMIT;
SELECT salary FROM employee
  WHERE id = 1;  -- Returns 60000!
-- Same query, different result within the same transaction

-- PHANTOM READ: New rows appear in repeated queries
-- Session 1:                          Session 2:
START TRANSACTION;
SELECT COUNT(*) FROM employee
  WHERE dept_id = 3; -- Returns 10
                                       INSERT INTO employee (dept_id, ...)
                                         VALUES (3, ...);
                                       COMMIT;
SELECT COUNT(*) FROM employee
  WHERE dept_id = 3; -- Returns 11!
-- A "phantom" row appeared
```

```sql
-- Set isolation level
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
-- Or per session:
SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ;

-- Check current level:
SELECT @@transaction_isolation;
```

### 14.5 Locking Mechanisms

```sql
-- InnoDB lock types:
-- 1. Shared (S) lock: Multiple transactions can read simultaneously
-- 2. Exclusive (X) lock: Only one transaction can write; blocks all others

-- Explicit locking:
SELECT * FROM account WHERE account_id = 1001 FOR UPDATE;
-- Takes an exclusive lock on the row — other transactions block on this row

SELECT * FROM account WHERE account_id = 1001 FOR SHARE;
-- Takes a shared lock — others can also read FOR SHARE but cannot UPDATE/DELETE

-- Lock granularity in InnoDB:
-- Row-level locks (default): Only lock affected rows → high concurrency
-- Gap locks: Lock the "gap" between index records → prevents phantom reads
-- Next-key locks: Row lock + gap lock → default for REPEATABLE READ
-- Table-level locks: LOCK TABLES ... (avoid in InnoDB; use transactions instead)

-- NOWAIT and SKIP LOCKED (MySQL 8.0+):
SELECT * FROM tasks WHERE status = 'PENDING'
ORDER BY priority LIMIT 1
FOR UPDATE SKIP LOCKED;
-- Skip rows locked by other transactions — great for queue-like patterns
-- Without SKIP LOCKED, this would block until the lock is released
```

### 14.6 Deadlocks

```sql
-- Deadlock: Two transactions each hold a lock that the other needs

-- Session 1:                          Session 2:
START TRANSACTION;                     START TRANSACTION;
UPDATE account SET balance = 100
  WHERE id = 1;  -- Locks row 1
                                       UPDATE account SET balance = 200
                                         WHERE id = 2;  -- Locks row 2
UPDATE account SET balance = 200
  WHERE id = 2;  -- WAITS (row 2 locked)
                                       UPDATE account SET balance = 100
                                         WHERE id = 1;  -- WAITS (row 1 locked)
-- DEADLOCK! InnoDB detects it and rolls back one transaction

-- Prevention strategies:
-- 1. Always access tables and rows in the same order
-- 2. Keep transactions short (less time holding locks)
-- 3. Use appropriate isolation level (don't over-isolate)
-- 4. Add indexes so queries lock fewer rows
-- 5. Consider using SELECT ... FOR UPDATE NOWAIT to fail fast

-- Monitor deadlocks:
SHOW ENGINE INNODB STATUS;  -- Look for "LATEST DETECTED DEADLOCK" section
```

---

## 15. Views — Abstraction Layer for Data

### 15.1 What Views Are and Why They Matter

A view is a **named, stored query** that acts like a virtual table. It doesn't store data itself — it re-executes the underlying query each time it's accessed.

```sql
-- Create a view
CREATE VIEW active_employee_details AS
SELECT
    e.emp_id,
    e.first_name,
    e.last_name,
    e.email,
    e.salary,
    d.name AS department,
    m.first_name AS manager_name,
    DATEDIFF(CURDATE(), e.hire_date) AS days_employed
FROM employee e
JOIN department d ON e.dept_id = d.dept_id
LEFT JOIN employee m ON e.manager_id = m.emp_id
WHERE e.status = 'ACTIVE';

-- Use it like a table
SELECT * FROM active_employee_details WHERE department = 'Engineering';
SELECT department, COUNT(*), AVG(salary) FROM active_employee_details GROUP BY department;
```

### 15.2 View Use Cases for Database Engineers

```sql
-- 1. SECURITY: Restrict column access
-- HR can see salaries, other departments cannot
CREATE VIEW employee_public AS
SELECT emp_id, first_name, last_name, email, dept_id, hire_date
FROM employee;
-- GRANT SELECT ON employee_public TO 'readonly_user'@'%';
-- Don't grant access to the base employee table

-- 2. SIMPLIFICATION: Hide complex joins
CREATE VIEW order_summary AS
SELECT
    o.order_id,
    c.name AS customer_name,
    o.order_date,
    COUNT(oi.item_id) AS item_count,
    SUM(oi.quantity * oi.unit_price) AS total_amount,
    o.status
FROM orders o
JOIN customer c ON o.customer_id = c.customer_id
JOIN order_items oi ON o.order_id = oi.order_id
GROUP BY o.order_id, c.name, o.order_date, o.status;

-- 3. DATA AGGREGATION: Pre-define common metrics
CREATE VIEW daily_revenue AS
SELECT
    DATE(order_date) AS revenue_date,
    COUNT(DISTINCT order_id) AS order_count,
    COUNT(DISTINCT customer_id) AS customer_count,
    SUM(total_amount) AS revenue
FROM orders
WHERE status != 'CANCELLED'
GROUP BY DATE(order_date);

-- 4. BACKWARD COMPATIBILITY: Schema migration without breaking queries
-- Rename table, create view with old name
RENAME TABLE employee TO staff;
CREATE VIEW employee AS SELECT * FROM staff;
-- Old queries using "employee" still work during migration period
```

### 15.3 Updatable Views

```sql
-- A view is updatable if it:
-- 1. Maps directly to a single base table
-- 2. Doesn't use DISTINCT, GROUP BY, HAVING, UNION, subqueries in SELECT, aggregates
-- 3. Doesn't use joins (with some exceptions)

CREATE VIEW active_employees AS
SELECT emp_id, first_name, last_name, email, salary, dept_id
FROM employee
WHERE status = 'ACTIVE';

-- This works (updates the base table):
UPDATE active_employees SET salary = 75000 WHERE emp_id = 42;

-- WITH CHECK OPTION: Prevent updates that would make the row disappear from the view
CREATE VIEW active_employees AS
SELECT emp_id, first_name, last_name, email, salary, dept_id, status
FROM employee
WHERE status = 'ACTIVE'
WITH CHECK OPTION;

-- This would fail:
UPDATE active_employees SET status = 'INACTIVE' WHERE emp_id = 42;
-- Error: CHECK OPTION failed — row would no longer be visible through the view
```

### 15.4 Performance Considerations

```sql
-- Views are NOT materialized in MySQL (they don't store results)
-- Every SELECT from a view re-executes the underlying query
-- For expensive queries, consider:

-- 1. Materialized view (simulated in MySQL via table + scheduled refresh)
CREATE TABLE mv_daily_revenue AS
SELECT DATE(order_date) AS revenue_date, SUM(total_amount) AS revenue
FROM orders GROUP BY DATE(order_date);

-- Refresh periodically:
CREATE EVENT refresh_daily_revenue
ON SCHEDULE EVERY 1 HOUR
DO BEGIN
    TRUNCATE TABLE mv_daily_revenue;
    INSERT INTO mv_daily_revenue
    SELECT DATE(order_date), SUM(total_amount) FROM orders GROUP BY DATE(order_date);
END;

-- 2. For derived table merging vs materialization, check the optimizer's behavior:
EXPLAIN SELECT * FROM my_view WHERE some_column = 'value';
-- Look for "materialized" in Extra column — if so, the entire view is computed first
```

---

## 16. Metadata & Dynamic SQL

### 16.1 information_schema — Your Database's Database

```sql
-- List all tables in a database with their sizes
SELECT
    table_name,
    table_rows AS approx_rows,
    ROUND(data_length / 1024 / 1024, 2) AS data_mb,
    ROUND(index_length / 1024 / 1024, 2) AS index_mb,
    ROUND((data_length + index_length) / 1024 / 1024, 2) AS total_mb
FROM information_schema.tables
WHERE table_schema = 'your_database'
ORDER BY total_mb DESC;

-- List all columns in a table
SELECT column_name, data_type, column_type, is_nullable, column_default, column_key
FROM information_schema.columns
WHERE table_schema = 'your_database' AND table_name = 'employee'
ORDER BY ordinal_position;

-- List all foreign keys
SELECT
    constraint_name,
    table_name,
    column_name,
    referenced_table_name,
    referenced_column_name
FROM information_schema.key_column_usage
WHERE table_schema = 'your_database'
  AND referenced_table_name IS NOT NULL;

-- List all indexes
SELECT
    table_name, index_name, GROUP_CONCAT(column_name ORDER BY seq_in_index) AS columns,
    non_unique, index_type
FROM information_schema.statistics
WHERE table_schema = 'your_database'
GROUP BY table_name, index_name, non_unique, index_type
ORDER BY table_name, index_name;
```

### 16.2 Dynamic SQL Generation

```sql
-- Generate ALTER TABLE statements for all tables missing a created_at column
SELECT CONCAT('ALTER TABLE ', table_name, ' ADD COLUMN created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP;')
FROM information_schema.tables t
WHERE t.table_schema = 'your_database'
  AND t.table_type = 'BASE TABLE'
  AND NOT EXISTS (
      SELECT 1 FROM information_schema.columns c
      WHERE c.table_schema = t.table_schema
        AND c.table_name = t.table_name
        AND c.column_name = 'created_at'
  );

-- Generate DROP INDEX for all unused indexes
-- (Run the output manually after review!)
SELECT CONCAT('ALTER TABLE ', table_name, ' DROP INDEX ', index_name, ';')
FROM sys.schema_unused_indexes
WHERE object_schema = 'your_database';

-- Prepared statements for dynamic queries
SET @table_name = 'employee';
SET @sql = CONCAT('SELECT COUNT(*) FROM ', @table_name);
PREPARE stmt FROM @sql;
EXECUTE stmt;
DEALLOCATE PREPARE stmt;
-- WARNING: Dynamic SQL is vulnerable to SQL injection
-- Always validate/whitelist table and column names
```

---

## 17. Storage Engines & Architecture

### 17.1 InnoDB — The Default (and Usually Best Choice)

```
InnoDB Architecture:

┌─────────────────────────────────────────────────────────┐
│                    InnoDB Buffer Pool                     │
│   (in-memory cache of data pages and index pages)        │
│   Size: Set to 70-80% of available RAM for dedicated DB  │
│   innodb_buffer_pool_size = 12G  (for 16GB RAM server)   │
├─────────────────────────────────────────────────────────┤
│               Change Buffer (for secondary indexes)       │
│               Adaptive Hash Index (automatic)             │
│               Log Buffer (redo log staging)               │
├─────────────────────────────────────────────────────────┤
│                         DISK                              │
│   ┌────────────┐  ┌──────────┐  ┌──────────────────┐   │
│   │ Tablespace │  │ Redo Log │  │ Undo Tablespace  │   │
│   │ (.ibd)     │  │ (WAL)    │  │ (for rollback &  │   │
│   │ Data+Index │  │ Durability│  │  MVCC snapshots) │   │
│   └────────────┘  └──────────┘  └──────────────────┘   │
└─────────────────────────────────────────────────────────┘
```

**Key InnoDB features:**

| Feature | What It Means | Why It Matters |
|---------|--------------|----------------|
| ACID transactions | Full transaction support | Data integrity guaranteed |
| Row-level locking | Only lock affected rows | High concurrency |
| MVCC | Multiple versions of rows for snapshot isolation | Readers don't block writers |
| Crash recovery | Redo logs enable automatic recovery | Durability without manual intervention |
| Foreign keys | Referential integrity at engine level | Data consistency enforced |
| Clustered index | Data stored in PK order | Fast PK lookups, sequential scans |
| Change buffer | Batches secondary index updates | Faster writes |
| Doublewrite buffer | Prevents partial page writes | Protection against torn pages |

### 17.2 MyISAM — Legacy (Avoid for New Projects)

| Aspect | MyISAM | InnoDB |
|--------|--------|--------|
| Transactions | No | Yes |
| Locking | Table-level | Row-level |
| Foreign keys | No | Yes |
| Crash recovery | Manual repair | Automatic |
| Full-text search | Yes (older) | Yes (5.6+) |
| Compression | Yes | Yes |
| COUNT(*) speed | O(1) — stored | O(n) — must count |
| Use case | Read-only/archive | Everything else |

### 17.3 Key InnoDB Configuration for Engineers

```ini
# my.cnf / my.ini — Critical settings

# Buffer pool: THE most important setting
# Set to 70-80% of RAM on a dedicated DB server
innodb_buffer_pool_size = 12G

# Buffer pool instances (reduce contention on multi-core)
innodb_buffer_pool_instances = 8  # use 1 per GB of buffer pool

# Redo log size: Larger = better write performance, slower crash recovery
innodb_log_file_size = 2G
innodb_log_files_in_group = 2

# Flush behavior (tradeoff: durability vs performance)
innodb_flush_log_at_trx_commit = 1  # 1 = full durability (default, safest)
                                     # 2 = flush to OS cache (fast, slight risk)
                                     # 0 = flush every second (fastest, risk of 1s data loss)

# I/O capacity (match to your disk's IOPS capability)
innodb_io_capacity = 2000       # SSD: 2000-10000, HDD: 200-400
innodb_io_capacity_max = 4000

# File-per-table (easier management, online DDL, space reclamation)
innodb_file_per_table = ON

# Thread concurrency (0 = let InnoDB manage)
innodb_thread_concurrency = 0
```

---

## 18. Building Your Own Database — Engineering Checklist

### 18.1 Design Phase

```
Step 1: Requirements Gathering
├── What entities exist? (customers, orders, products, etc.)
├── What are the relationships? (1:1, 1:N, M:N)
├── What are the access patterns? (OLTP vs OLAP vs hybrid)
├── What are the consistency requirements? (eventual vs strong)
├── What is the expected data volume? (now and in 5 years)
├── What are the performance requirements? (response time SLAs)
└── What are the availability requirements? (99.9%? 99.99%?)

Step 2: Logical Design (ERD)
├── Identify all entities and attributes
├── Define primary keys (prefer surrogates)
├── Establish relationships and cardinality
├── Normalize to 3NF minimum
├── Identify candidate indexes based on expected queries
└── Document constraints and business rules

Step 3: Physical Design
├── Choose data types (smallest sufficient type)
├── Define indexes (based on query patterns)
├── Set storage engine (InnoDB for almost everything)
├── Configure partitioning if needed
├── Plan for character set (utf8mb4)
└── Define tablespace strategy
```

### 18.2 Naming Conventions

```sql
-- Consistent naming is crucial for maintainability

-- Tables: singular, snake_case
CREATE TABLE customer (...);        -- NOT customers, Customer, tbl_customer
CREATE TABLE order_item (...);      -- NOT orderItem, OrderItems

-- Columns: snake_case, descriptive
customer_id                          -- NOT custID, cust_id, CustomerID
first_name                           -- NOT fname, firstName
created_at                           -- NOT creation_date, dateCreated

-- Primary keys: {table_name}_id
customer.customer_id
order.order_id

-- Foreign keys: match the referenced column name
order.customer_id REFERENCES customer(customer_id)

-- Indexes: idx_{table}_{columns}
CREATE INDEX idx_customer_email ON customer(email);
CREATE INDEX idx_order_customer_date ON orders(customer_id, order_date);

-- Constraints:
-- PK: pk_{table}
-- FK: fk_{table}_{referenced_table}
-- UK: uk_{table}_{columns}
-- CK: chk_{table}_{description}
CONSTRAINT pk_customer PRIMARY KEY (customer_id)
CONSTRAINT fk_order_customer FOREIGN KEY (customer_id) REFERENCES customer(customer_id)
CONSTRAINT uk_customer_email UNIQUE (email)
CONSTRAINT chk_order_positive_total CHECK (total_amount >= 0)

-- Booleans: is_ or has_ prefix
is_active, is_verified, has_subscription

-- Timestamps: _at suffix
created_at, updated_at, deleted_at, verified_at, last_login_at
```

### 18.3 Schema Migration Strategy

```sql
-- NEVER modify production schemas manually
-- Use a migration tool: Flyway, Liquibase, or framework-specific (Rails migrations, Alembic, etc.)

-- Migration file naming: V{version}__{description}.sql
-- V001__create_customer_table.sql
-- V002__create_order_tables.sql
-- V003__add_customer_phone_column.sql

-- Example migration:
-- V003__add_customer_phone_column.sql
ALTER TABLE customer ADD COLUMN phone VARCHAR(20) AFTER email;
CREATE INDEX idx_customer_phone ON customer(phone);

-- Rollback migration:
-- R003__remove_customer_phone_column.sql
DROP INDEX idx_customer_phone ON customer;
ALTER TABLE customer DROP COLUMN phone;

-- Zero-downtime migration pattern:
-- 1. Add new column (nullable, no default constraint on existing rows)
-- 2. Deploy code that writes to both old and new columns
-- 3. Backfill the new column
-- 4. Deploy code that reads from the new column
-- 5. Drop the old column
-- This avoids locking and allows rollback at every step
```

---

## 19. Scalability Strategies

### 19.1 Vertical Scaling (Scale Up)

```
Add more resources to a single server:
├── More RAM → Larger buffer pool → More data cached → Fewer disk reads
├── Faster CPU → Faster query processing, sorting, hashing
├── SSD/NVMe storage → 10-100x faster random I/O vs HDD
├── More cores → More concurrent connections
└── Limits: Single machine has a ceiling; expensive at high end

When to scale vertically:
- Database is small to medium (< 500GB)
- Workload is write-heavy (writes are hard to distribute)
- Simple architecture is preferred
- Budget allows it (cloud instances scale easily)
```

### 19.2 Horizontal Scaling (Scale Out)

#### Read Replicas

```
                    ┌─────────────┐
                    │   Primary   │ ← All WRITES go here
                    │   (Master)  │
                    └──────┬──────┘
                           │ Replication (async or semi-sync)
               ┌───────────┼───────────┐
               ▼           ▼           ▼
        ┌──────────┐ ┌──────────┐ ┌──────────┐
        │ Replica 1│ │ Replica 2│ │ Replica 3│ ← READS distributed here
        └──────────┘ └──────────┘ └──────────┘

Benefits:
- Distribute read load across multiple servers
- Reporting/analytics queries don't impact production writes
- Geographic read replicas reduce latency for distant users

Considerations:
- Replication lag: Replicas may be seconds behind primary
- Read-after-write consistency: User writes data, immediately reads from replica → might not see their write
- Solution: Read from primary for critical reads, replicas for eventually-consistent reads
```

```sql
-- MySQL replication setup (simplified)
-- On PRIMARY:
CREATE USER 'repl'@'%' IDENTIFIED BY 'password';
GRANT REPLICATION SLAVE ON *.* TO 'repl'@'%';
SHOW MASTER STATUS;  -- Note the log file and position

-- On REPLICA:
CHANGE MASTER TO
    MASTER_HOST='primary-host',
    MASTER_USER='repl',
    MASTER_PASSWORD='password',
    MASTER_LOG_FILE='mysql-bin.000001',
    MASTER_LOG_POS=154;
START SLAVE;
SHOW SLAVE STATUS;  -- Check Seconds_Behind_Master
```

#### Sharding (Horizontal Partitioning Across Servers)

```
Strategy: Split data across multiple database servers by a shard key

Example: Shard by customer_id
├── Shard 1: customer_id 1 - 1,000,000
├── Shard 2: customer_id 1,000,001 - 2,000,000
├── Shard 3: customer_id 2,000,001 - 3,000,000
└── Application routing layer determines which shard to query

Advantages:
- Near-linear write scalability
- Each shard is smaller → faster queries, smaller backups
- Failure of one shard only affects a subset of users

Challenges:
- Cross-shard queries (JOINs across shards are expensive/impossible)
- Cross-shard transactions (distributed transactions are complex)
- Resharding (adding shards requires data migration)
- Increased operational complexity

Shard key selection (CRITICAL DECISION):
- Must be in every query's WHERE clause (otherwise every shard is queried)
- Should distribute data evenly (avoid hotspots)
- Should minimize cross-shard queries
- Common choices: user_id, tenant_id, geographic region
```

#### Table Partitioning (Within a Single Server)

```sql
-- Partition by range (great for time-series data)
CREATE TABLE events (
    event_id BIGINT AUTO_INCREMENT,
    event_date DATE NOT NULL,
    event_type VARCHAR(50),
    payload JSON,
    PRIMARY KEY (event_id, event_date)  -- partition key must be in PK
) PARTITION BY RANGE (YEAR(event_date)) (
    PARTITION p2023 VALUES LESS THAN (2024),
    PARTITION p2024 VALUES LESS THAN (2025),
    PARTITION p2025 VALUES LESS THAN (2026),
    PARTITION p2026 VALUES LESS THAN (2027),
    PARTITION p_future VALUES LESS THAN MAXVALUE
);

-- Benefits:
-- Partition pruning: Queries filtered by event_date only scan relevant partitions
-- Easy archival: DROP PARTITION is instant (vs DELETE millions of rows)
-- Parallel query execution on some operations

-- Partition management:
ALTER TABLE events DROP PARTITION p2023;  -- Instant deletion of old data
ALTER TABLE events ADD PARTITION (PARTITION p2027 VALUES LESS THAN (2028));

-- Partition by hash (even distribution)
CREATE TABLE sessions (
    session_id BIGINT PRIMARY KEY,
    user_id INT NOT NULL,
    data TEXT
) PARTITION BY HASH(user_id) PARTITIONS 8;

-- Partition by list (categorical)
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    region VARCHAR(20),
    total DECIMAL(10,2)
) PARTITION BY LIST COLUMNS(region) (
    PARTITION p_east VALUES IN ('NY', 'NJ', 'CT', 'MA'),
    PARTITION p_west VALUES IN ('CA', 'OR', 'WA', 'NV'),
    PARTITION p_central VALUES IN ('IL', 'OH', 'TX', 'CO')
);
```

### 19.3 Query Optimization for Scale

```sql
-- 1. PAGINATION: Never use OFFSET for deep pages
-- BAD (scans and discards offset rows):
SELECT * FROM orders ORDER BY order_id LIMIT 10 OFFSET 1000000;
-- Reads 1,000,010 rows, returns 10. Gets slower as offset increases.

-- GOOD (keyset/cursor pagination):
SELECT * FROM orders WHERE order_id > 1000000 ORDER BY order_id LIMIT 10;
-- Uses index, reads only 10 rows. Constant speed regardless of page depth.

-- 2. COUNT(*) ON LARGE TABLES
-- Exact count on 100M rows → expensive (InnoDB must scan)
-- Options:
-- a. Approximate count: SELECT table_rows FROM information_schema.tables (±10%)
-- b. Cached count: Maintain a counter table updated by triggers
-- c. Probabilistic: HyperLogLog (external, e.g., Redis)

-- 3. BATCH PROCESSING instead of single large queries
-- BAD: DELETE FROM logs WHERE created_at < '2023-01-01';
-- Locks millions of rows, fills undo log, may cause replication lag

-- GOOD: Delete in batches
DELETE FROM logs WHERE created_at < '2023-01-01' ORDER BY log_id LIMIT 10000;
-- Repeat until 0 rows affected. Sleep between batches to reduce load.

-- 4. DENORMALIZATION for read performance
-- When a critical query joins 5 tables and runs 10,000 times/second,
-- consider a materialized summary table refreshed periodically

-- 5. CONNECTION POOLING
-- Don't open a new connection per query (connection creation ≈ 5-20ms)
-- Use a connection pool (ProxySQL, PgBouncer for PostgreSQL, application-level pools)
-- Typical pool size: 10-50 connections per application instance
-- Formula: connections = (core_count * 2) + effective_spindle_count
```

---

## 20. Accuracy & Data Integrity at Scale

### 20.1 Defense in Depth

```
Layer 1: DATA TYPES
  Choose the most restrictive type that fits the data
  DECIMAL(14,2) for money, not FLOAT
  ENUM for status fields, not VARCHAR
  UNSIGNED INT for IDs and counts

Layer 2: CONSTRAINTS
  NOT NULL where values are required
  CHECK for value ranges and business rules
  UNIQUE for natural uniqueness requirements
  FOREIGN KEY for referential integrity

Layer 3: TRIGGERS
  Complex cross-table business rules
  Audit logging
  Derived column maintenance

Layer 4: STORED PROCEDURES
  Encapsulate complex multi-step operations
  Ensure atomic business processes
  Reduce network round-trips

Layer 5: APPLICATION LOGIC
  User input validation (format, length, type)
  Business logic validation
  Rate limiting
  Idempotency
```

### 20.2 Handling Critical Data Correctly

```sql
-- MONEY: Always use DECIMAL, never FLOAT/DOUBLE
CREATE TABLE ledger_entry (
    entry_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    account_id INT NOT NULL,
    entry_type ENUM('DEBIT', 'CREDIT') NOT NULL,
    amount DECIMAL(14,2) NOT NULL CHECK (amount > 0),
    balance_after DECIMAL(14,2) NOT NULL,
    description VARCHAR(500),
    created_at TIMESTAMP(6) DEFAULT CURRENT_TIMESTAMP(6),  -- microsecond precision
    FOREIGN KEY (account_id) REFERENCES account(account_id)
);

-- AUDIT TRAIL: Never update or delete; only insert
-- This gives you a complete, immutable history
-- Current balance = SUM of all entries, or latest balance_after

-- IDEMPOTENCY: Prevent duplicate operations
CREATE TABLE payment (
    payment_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    idempotency_key VARCHAR(64) NOT NULL UNIQUE,  -- client-generated
    amount DECIMAL(14,2) NOT NULL,
    status ENUM('PENDING', 'COMPLETED', 'FAILED') NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
-- Application: Before processing, check if idempotency_key exists
-- If yes, return the existing result. If no, process and insert.

-- OPTIMISTIC LOCKING: Prevent lost updates without holding locks
ALTER TABLE account ADD COLUMN version INT NOT NULL DEFAULT 0;

-- Application logic:
-- 1. SELECT account_id, balance, version FROM account WHERE account_id = 1;
--    (Gets: balance=100, version=5)
-- 2. UPDATE account SET balance = 200, version = version + 1
--    WHERE account_id = 1 AND version = 5;
-- 3. If affected_rows = 0: someone else updated first → retry
-- 4. If affected_rows = 1: success
```

### 20.3 Data Validation Patterns

```sql
-- Email validation (basic — full RFC 5322 is extremely complex)
ALTER TABLE user ADD CONSTRAINT chk_email
    CHECK (email REGEXP '^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}$');

-- Phone number (store as digits only, format in application)
ALTER TABLE contact ADD CONSTRAINT chk_phone
    CHECK (phone REGEXP '^[0-9]{10,15}$');

-- Date range validation
ALTER TABLE project ADD CONSTRAINT chk_dates
    CHECK (end_date IS NULL OR end_date >= start_date);

-- Percentage/ratio validation
ALTER TABLE discount ADD CONSTRAINT chk_pct
    CHECK (discount_percent BETWEEN 0 AND 100);

-- Status transition validation (via trigger)
DELIMITER //
CREATE TRIGGER validate_order_status BEFORE UPDATE ON orders
FOR EACH ROW
BEGIN
    -- Only allow specific status transitions
    IF OLD.status = 'DELIVERED' AND NEW.status != 'RETURNED' THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Delivered orders can only transition to RETURNED';
    END IF;
    IF OLD.status IN ('CANCELLED', 'RETURNED') THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Cannot change status of cancelled/returned orders';
    END IF;
END//
DELIMITER ;
```

---

## 21. Low Downtime & High Availability

### 21.1 High Availability Architecture

```
                    ┌─────────────────┐
                    │  Load Balancer  │
                    │  (HAProxy/DNS)  │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
     ┌────────────┐  ┌────────────┐  ┌────────────┐
     │  App Node  │  │  App Node  │  │  App Node  │
     │   + Pool   │  │   + Pool   │  │   + Pool   │
     └──────┬─────┘  └──────┬─────┘  └──────┬─────┘
            │               │               │
            └───────────┬───┘───────────────┘
                        ▼
              ┌─────────────────┐
              │   ProxySQL /    │  ← Read/write splitting
              │   MySQL Router  │  ← Connection pooling
              └────────┬────────┘
                       │
              ┌────────┼────────┐
              ▼                 ▼
     ┌──────────────┐  ┌──────────────┐
     │   PRIMARY    │  │  REPLICA(s)  │
     │   (writes)   │──│  (reads)     │
     │              │  │              │
     │ InnoDB Cluster│  │              │
     └──────────────┘  └──────────────┘
              │
              ▼
     ┌──────────────┐
     │   STANDBY    │  ← Automatic failover
     │   (promoted  │
     │   on failure)│
     └──────────────┘
```

### 21.2 MySQL InnoDB Cluster / Group Replication

```
InnoDB Cluster provides:
- Automatic failover (primary dies → replica promoted in seconds)
- Automatic data synchronization
- Built-in routing (MySQL Router)

Components:
1. MySQL Group Replication: Consensus-based replication (Paxos/Raft-like)
2. MySQL Shell: Management and configuration
3. MySQL Router: Application-transparent routing

Modes:
- Single-primary: One writer, multiple readers (recommended)
- Multi-primary: All nodes accept writes (more complex, potential conflicts)
```

### 21.3 Backup Strategy for Minimal Downtime

```
Backup Types:

┌─────────────────────────────────────────────────────┐
│ LOGICAL BACKUP (mysqldump, mysqlpump)               │
│ - SQL statements to recreate data                   │
│ - Portable across versions/platforms                 │
│ - Slow for large databases (hours for 100GB+)       │
│ - Locks tables during backup (unless --single-transaction)│
│ - Good for: small databases, schema-only, migration │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│ PHYSICAL BACKUP (Percona XtraBackup, MySQL Enterprise)│
│ - Copies actual data files                          │
│ - Fast: limited by disk I/O speed                   │
│ - Hot backup: no locking, no downtime               │
│ - Supports incremental backups                      │
│ - Good for: production, large databases, fast restore│
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│ POINT-IN-TIME RECOVERY (PITR)                       │
│ - Full backup + binary logs                         │
│ - Restore to any point in time                      │
│ - Critical for: accidental data deletion recovery   │
│ - Binary logs must be enabled and retained           │
└─────────────────────────────────────────────────────┘
```

```sql
-- mysqldump with minimal locking (InnoDB):
-- mysqldump --single-transaction --routines --triggers --events
--           --all-databases > backup.sql

-- Enable binary logging for PITR:
-- my.cnf:
-- log_bin = mysql-bin
-- binlog_format = ROW
-- binlog_expire_logs_seconds = 604800  (7 days)

-- Recover to a specific point:
-- 1. Restore the last full backup
-- 2. Apply binary logs up to the desired timestamp:
-- mysqlbinlog --stop-datetime="2026-03-20 14:30:00" mysql-bin.000042 | mysql
```

### 21.4 Zero-Downtime Deployment Patterns

```
1. BLUE-GREEN DEPLOYMENT
   ├── Blue (current): Serving all traffic
   ├── Green (new): New schema + code deployed, tested
   └── Switch: Point traffic to Green (instant switchover)

2. ROLLING SCHEMA MIGRATION
   ├── Step 1: Add new column (nullable)  — backward compatible
   ├── Step 2: Deploy code that writes to both old + new columns
   ├── Step 3: Backfill new column from old data
   ├── Step 4: Deploy code that reads from new column
   ├── Step 5: Drop old column (when fully migrated)
   └── Each step is independently deployable and rollback-safe

3. ONLINE DDL (for index/column changes)
   ALTER TABLE employee ADD INDEX idx_email (email), ALGORITHM=INPLACE, LOCK=NONE;
   -- ALGORITHM=INPLACE: Modifies table in-place (no full table copy)
   -- LOCK=NONE: Allows concurrent reads AND writes during DDL
   -- Not all DDL operations support LOCK=NONE; check MySQL docs

4. GHOST TABLE MIGRATION (gh-ost or pt-online-schema-change)
   ├── Create shadow table with new schema
   ├── Copy data from original in small chunks
   ├── Apply ongoing changes via binary log / triggers
   ├── Atomic rename swap when copy is complete
   └── Zero downtime, minimal impact on production
```

---

## 22. Sustainability & Long-Term Maintenance

### 22.1 Monitoring — What to Watch

```
Critical Metrics:

┌──────────────────────────────────────────────────┐
│ QUERY PERFORMANCE                                │
│ ├── Slow query log (queries > N seconds)         │
│ ├── Queries per second (QPS)                     │
│ ├── Query latency (p50, p95, p99)               │
│ └── Full table scans per second                  │
├──────────────────────────────────────────────────┤
│ RESOURCE UTILIZATION                             │
│ ├── Buffer pool hit ratio (should be > 99%)      │
│ ├── CPU usage                                    │
│ ├── Disk I/O (IOPS, throughput, latency)        │
│ ├── Connection count (vs max_connections)        │
│ └── Temporary tables created on disk             │
├──────────────────────────────────────────────────┤
│ REPLICATION HEALTH                               │
│ ├── Seconds_Behind_Master (replication lag)      │
│ ├── Slave_IO_Running / Slave_SQL_Running         │
│ └── Binary log position drift                    │
├──────────────────────────────────────────────────┤
│ DATA GROWTH                                      │
│ ├── Table sizes over time                        │
│ ├── Index sizes vs data sizes                    │
│ ├── Disk space remaining                         │
│ └── Row count trends                             │
└──────────────────────────────────────────────────┘
```

```sql
-- Enable slow query log
SET GLOBAL slow_query_log = ON;
SET GLOBAL long_query_time = 1;  -- Log queries taking > 1 second
SET GLOBAL log_queries_not_using_indexes = ON;

-- Check buffer pool hit ratio
SHOW GLOBAL STATUS LIKE 'Innodb_buffer_pool_read%';
-- Hit ratio = 1 - (Innodb_buffer_pool_reads / Innodb_buffer_pool_read_requests)
-- Should be > 0.99 (99%)

-- Check connection usage
SHOW GLOBAL STATUS LIKE 'Threads_connected';
SHOW GLOBAL VARIABLES LIKE 'max_connections';
-- If Threads_connected frequently approaches max_connections, increase it or use pooling

-- Analyze query performance
SELECT * FROM sys.statements_with_runtimes_in_95th_percentile;
SELECT * FROM sys.statements_with_full_table_scans;
SELECT * FROM sys.schema_tables_with_full_table_scans;
```

### 22.2 Data Lifecycle Management

```sql
-- ARCHIVAL STRATEGY: Move old data to archive tables
-- Why: Keeps active tables small → faster queries, smaller indexes, faster backups

-- 1. Create archive table (same structure, different engine optional)
CREATE TABLE orders_archive LIKE orders;

-- 2. Move old data in batches
INSERT INTO orders_archive
SELECT * FROM orders
WHERE order_date < DATE_SUB(CURDATE(), INTERVAL 2 YEAR)
LIMIT 10000;

DELETE FROM orders
WHERE order_date < DATE_SUB(CURDATE(), INTERVAL 2 YEAR)
LIMIT 10000;
-- Repeat until complete. Use transactions for consistency.

-- 3. For partitioned tables, archival is instant:
ALTER TABLE orders DROP PARTITION p2023;
-- Or: ALTER TABLE orders EXCHANGE PARTITION p2023 WITH TABLE orders_archive_2023;

-- RETENTION POLICY
-- Define how long each type of data is kept:
-- Transaction data: 7 years (regulatory requirement)
-- Log data: 90 days in hot storage, 1 year in archive
-- Session data: 30 days
-- Temporary/staging data: 7 days
```

### 22.3 Schema Evolution Best Practices

```
1. VERSION EVERYTHING
   ├── Schema changes tracked in migration files (not manual SQL)
   ├── Every migration is reversible (up + down)
   └── Migrations run in order, tracked in a schema_version table

2. BACKWARD COMPATIBILITY
   ├── New code must work with old schema (during rolling deploy)
   ├── Old code must work with new schema (during rollback)
   ├── Never rename columns in one step (add new, migrate, drop old)
   └── Never change column types in a way that loses data

3. REVIEW PROCESS
   ├── Every schema change reviewed by DBA/senior engineer
   ├── Tested on a copy of production data (not just empty tables)
   ├── Performance impact assessed (will this lock the table? For how long?)
   └── Rollback plan documented

4. DOCUMENTATION
   ├── ERD (Entity Relationship Diagram) kept up to date
   ├── Each table and column has a COMMENT
   ├── Business context for non-obvious design decisions
   └── Runbooks for common operational tasks
```

```sql
-- Add comments to tables and columns (self-documenting schema)
ALTER TABLE customer
    COMMENT='Core customer records. One row per registered user.';

ALTER TABLE customer
    MODIFY COLUMN loyalty_tier ENUM('BRONZE','SILVER','GOLD','PLATINUM')
    NOT NULL DEFAULT 'BRONZE'
    COMMENT 'Recalculated monthly by the loyalty_engine batch job';
```

### 22.4 Performance Maintenance

```sql
-- ANALYZE TABLE: Update index statistics (helps optimizer make better decisions)
ANALYZE TABLE employee;
-- Run periodically (weekly) or after significant data changes

-- OPTIMIZE TABLE: Defragment table and rebuild indexes
OPTIMIZE TABLE employee;
-- Requires table lock (use pt-online-schema-change for production)
-- Run when: table has many deletes/updates → fragmented → wasted space

-- CHECK TABLE: Verify table integrity
CHECK TABLE employee;

-- Monitor and manage table fragmentation:
SELECT
    table_name,
    ROUND(data_length / 1024 / 1024, 2) AS data_mb,
    ROUND(data_free / 1024 / 1024, 2) AS fragmented_mb,
    ROUND(data_free / data_length * 100, 2) AS fragmentation_pct
FROM information_schema.tables
WHERE table_schema = 'your_database' AND data_free > 0
ORDER BY data_free DESC;
-- If fragmentation_pct > 20%, consider OPTIMIZE TABLE
```

---

## 23. Mind Map (ASCII)

```
                                RELATIONAL DATABASES
                                (Engineer's View)
                                        │
        ┌───────────────────┬───────────┼──────────┬──────────────────┐
        ▼                   ▼           ▼          ▼                  ▼
   FOUNDATIONS          DATA LAYER   QUERY LAYER  INTEGRITY        OPERATIONS
        │                   │           │          │                  │
   ┌────┴────┐         ┌───┴───┐   ┌───┴───┐  ┌──┴───┐        ┌────┴────┐
   │Relational│         │Types  │   │SELECT │  │Constr│        │Scale    │
   │Model     │         │CHAR   │   │FROM   │  │PK/FK │        │Vertical │
   │Tables    │         │INT    │   │WHERE  │  │UNIQUE│        │Horizontal│
   │Keys      │         │DECIMAL│   │JOIN   │  │CHECK │        │Sharding │
   │Relations │         │DATE   │   │GROUP  │  │NOT   │        │Replicas │
   └────┬────┘         │JSON   │   │HAVING │  │NULL  │        │Partition│
        │              └───┬───┘   │ORDER  │  └──┬───┘        └────┬────┘
   ┌────┴────┐             │       │LIMIT  │     │                 │
   │Normal-  │         ┌───┴───┐   └───┬───┘  ┌──┴───┐        ┌────┴────┐
   │ization  │         │Choose │       │      │Trans-│        │Avail-   │
   │1NF      │         │Wisely │   ┌───┴───┐  │action│        │ability  │
   │2NF      │         │Size   │   │Sub-   │  │ACID  │        │Failover │
   │3NF      │         │Preci- │   │queries│  │Locks │        │Backup   │
   │De-norm  │         │sion   │   │CTEs   │  │Isol- │        │PITR     │
   │(when    │         │Match  │   │Window │  │ation │        │Monitor  │
   │measured)│         │Domain │   │Funcs  │  │Dead- │        │Online   │
   └─────────┘         └───────┘   └───┬───┘  │locks │        │DDL      │
                                       │      └──────┘        └────┬────┘
                                   ┌───┴───┐                       │
                                   │Indexes│                  ┌────┴────┐
                                   │B-Tree │                  │Sustain- │
                                   │Cover- │                  │ability  │
                                   │ing    │                  │Monitor  │
                                   │Compos-│                  │Archive  │
                                   │ite    │                  │Migrate  │
                                   │EXPLAIN│                  │Document │
                                   └───────┘                  │Maintain │
                                                              └─────────┘
```

---

## Quick Reference Card

### Most Used SQL Patterns

```sql
-- Find duplicates
SELECT email, COUNT(*) AS cnt FROM users GROUP BY email HAVING cnt > 1;

-- Delete duplicates (keep lowest ID)
DELETE u1 FROM users u1
JOIN users u2 ON u1.email = u2.email AND u1.id > u2.id;

-- Upsert (insert or update)
INSERT INTO counters (key_name, count) VALUES ('page_views', 1)
ON DUPLICATE KEY UPDATE count = count + 1;

-- Running total
SELECT order_date, amount,
    SUM(amount) OVER (ORDER BY order_date) AS running_total
FROM orders;

-- Rank within groups
SELECT dept_id, first_name, salary,
    ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rank_in_dept
FROM employee;

-- Top N per group
WITH ranked AS (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rn
    FROM employee
)
SELECT * FROM ranked WHERE rn <= 3;

-- Pivot (rows to columns)
SELECT
    dept_id,
    SUM(CASE WHEN status = 'ACTIVE' THEN 1 ELSE 0 END) AS active_count,
    SUM(CASE WHEN status = 'INACTIVE' THEN 1 ELSE 0 END) AS inactive_count
FROM employee
GROUP BY dept_id;

-- Date series generation (useful for filling gaps in time-series)
WITH RECURSIVE dates AS (
    SELECT '2026-01-01' AS dt
    UNION ALL
    SELECT dt + INTERVAL 1 DAY FROM dates WHERE dt < '2026-12-31'
)
SELECT d.dt, COALESCE(COUNT(o.order_id), 0) AS orders
FROM dates d
LEFT JOIN orders o ON DATE(o.order_date) = d.dt
GROUP BY d.dt;
```

---

> **Remember:** The best database is one that serves its users reliably while being maintainable by its engineers. Start simple, normalize properly, index based on measured query patterns, and only add complexity when you have data proving it's needed. Every line of schema is code — review it, test it, version it.
