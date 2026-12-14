# 🐬 Complete MySQL Mastery Checklist (100% Edition)

> Track your progress from basic SQL syntax to Window Functions, Internals, and System Design scaling. Copy-paste this into GitHub, Notion, or Obsidian to check off topics as you master them!

---

## 📊 Quick Navigation
- [1. SQL Execution Order](#1--sql-execution-order-the-mental-model)
- [2. Core SQL Commands](#2--core-sql-command-categories)
- [3. Data Types & Constraints](#3--data-types--constraints)
- [4. Filtering & Operators](#4--filtering--operators)
- [5. Joins & Set Operations](#5--joins--set-operations)
- [6. Aggregations & Built-in Functions](#6--aggregations--built-in-functions)
- [7. Subqueries & CTEs](#7--subqueries--ctes)
- [8. Window Functions](#8--window-functions-analytics)
- [9. Database Design & Normalization](#9--database-design--normalization)
- [10. Programmable Database Objects](#10--programmable-database-objects)
- [11. Indexing & Query Optimization](#11--indexing--query-optimization)
- [12. Transactions, Concurrency & Storage Internals](#12--transactions-concurrency--storage-internals)
- [13. DBA Operations, Security & System Design Scaling](#13--dba-operations-security--system-design-scaling)

---

## 1. 🧠 SQL Execution Order (The Mental Model)
*Understanding the order MySQL actually runs a query (different from how you write it):*
- [ ] **Execution Pipeline:** `FROM` / `JOIN` ➔ `WHERE` ➔ `GROUP BY` ➔ `HAVING` ➔ `WINDOW FUNCTIONS` ➔ `SELECT` ➔ `DISTINCT` ➔ `ORDER BY` ➔ `LIMIT`

---

## 2. 🛠️ Core SQL Command Categories

### DDL (Data Definition Language) — *Structure*
- [ ] `CREATE`: Create databases, tables, indexes, or views
- [ ] `ALTER`: Modify existing table structure (add/drop/modify columns)
- [ ] `DROP`: Permanently delete a table or database
- [ ] `TRUNCATE`: Remove all rows quickly without logging individual row deletions

### DML (Data Manipulation Language) — *Data*
- [ ] `INSERT`: Add new rows (`INSERT INTO ... VALUES`, `INSERT IGNORE`, `ON DUPLICATE KEY UPDATE`)
- [ ] `UPDATE`: Modify existing records safely with `WHERE`
- [ ] `DELETE`: Remove specific rows based on conditions

### DQL (Data Query Language) — *Fetching*
- [ ] `SELECT`: Retrieve specific columns or expressions
- [ ] `WHERE`: Filter rows before grouping
- [ ] `DISTINCT`: Remove duplicate rows from results
- [ ] `ORDER BY`: Sort results (`ASC` / `DESC`)
- [ ] `LIMIT` & `OFFSET`: Restrict returned rows for pagination

### DCL & TCL (Permissions & Transactions)
- [ ] `GRANT` & `REVOKE`: Manage user access and privileges
- [ ] `COMMIT`: Save all changes made in the current transaction
- [ ] `ROLLBACK`: Undo changes made in the current transaction
- [ ] `SAVEPOINT`: Set partial rollback points inside a transaction

---

## 3. 🧱 Data Types & Constraints

### Common Data Types
- [ ] **Numeric:** `INT`, `BIGINT`, `DECIMAL(p,s)` (for money/exact math), `FLOAT`, `BOOLEAN`
- [ ] **String:** `CHAR(n)` (fixed length), `VARCHAR(n)` (variable length), `TEXT`
- [ ] **Date & Time:** `DATE`, `TIME`, `DATETIME`, `TIMESTAMP` (timezone-aware)
- [ ] **Semi-Structured:** `JSON` (native indexing and `->` / `->>` path operators)

### Constraints & Keys
- [ ] `PRIMARY KEY`: Uniquely identify each row (cannot be NULL)
- [ ] `FOREIGN KEY`: Enforce referential integrity (`ON DELETE CASCADE`, `ON UPDATE SET NULL`)
- [ ] `UNIQUE`: Ensure all values in a column are distinct
- [ ] `NOT NULL`: Prevent NULL values
- [ ] `CHECK`: Validate data against a boolean expression
- [ ] `DEFAULT`: Set fallback values automatically

---

## 4. 🔍 Filtering & Operators
- [ ] **Comparison:** `=`, `!=` / `<>`, `<`, `>`, `<=`, `>=`
- [ ] **Logical:** `AND`, `OR`, `NOT`
- [ ] **Range & Membership:** `BETWEEN ... AND ...`, `IN (...)`, `NOT IN (...)`
- [ ] **Pattern Matching:** `LIKE` (`%` wildcard, `_` single char) & `REGEXP`
- [ ] **Null Checks:** `IS NULL` & `IS NOT NULL` (understanding 3-valued logic)

---

## 5. 🔗 Joins & Set Operations

### Joins (Combining Columns Horizontally)
- [ ] `INNER JOIN`: Return only matching rows from both tables
- [ ] `LEFT JOIN`: Return all rows from left table + matched rows from right (`NULL` if no match)
- [ ] `RIGHT JOIN`: Return all rows from right table + matched rows from left
- [ ] `CROSS JOIN`: Cartesian product (every row paired with every row)
- [ ] `SELF JOIN`: Join a table to itself (e.g., employee-manager hierarchies)

### Set Operations (Stacking Rows Vertically)
- [ ] `UNION`: Combine query results and remove duplicates
- [ ] `UNION ALL`: Combine query results and keep all duplicates (faster)
- [ ] `INTERSECT`: Return rows common to both queries *(MySQL 8.0.31+)*
- [ ] `EXCEPT`: Return rows from first query not in the second *(MySQL 8.0.31+)*

---

## 6. 📊 Aggregations & Built-in Functions

### Aggregate Functions & Grouping
- [ ] Core Aggregates: `COUNT()`, `SUM()`, `AVG()`, `MIN()`, `MAX()`, `GROUP_CONCAT()`
- [ ] `GROUP BY`: Group rows sharing a property
- [ ] `HAVING`: Filter groups *after* aggregation
- [ ] `WITH ROLLUP`: Generate subtotals and grand totals automatically

### Scalar Functions
- [ ] **String:** `CONCAT()`, `SUBSTRING()`, `TRIM()`, `UPPER()`, `LOWER()`, `REPLACE()`, `LENGTH()`
- [ ] **Date/Time:** `NOW()`, `CURDATE()`, `DATEDIFF()`, `DATE_ADD()`, `DATE_SUB()`, `EXTRACT()`, `DATE_FORMAT()`
- [ ] **Null Handling:** `COALESCE(val1, val2, ...)` & `IFNULL(val, fallback)`
- [ ] **Conditional Logic:** `CASE WHEN ... THEN ... ELSE ... END` & `IF()`

---

## 7. 🧩 Subqueries & CTEs

### Subqueries
- [ ] **Scalar Subquery:** Single-value subquery inside `SELECT` or `WHERE`
- [ ] **Multi-row Subquery:** Used with `IN`, `ANY`, `ALL`, or `EXISTS` / `NOT EXISTS`
- [ ] **Derived Table:** Subquery used inside the `FROM` clause
- [ ] **Correlated Subquery:** References outer query columns (runs once per outer row)

### Common Table Expressions (CTEs)
- [ ] **Standard CTE (`WITH`):** Break complex queries into clean, readable blocks
- [ ] **Recursive CTE (`WITH RECURSIVE`):** Traverse trees, org charts, or generate number/date series

---

## 8. 🪟 Window Functions (Analytics)
*Run calculations across related rows **without collapsing rows** like `GROUP BY`.*

### Core Window Syntax
- [ ] `OVER (PARTITION BY ... ORDER BY ...)` clause mastery
- [ ] **Frame Clauses:** `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`, `N PRECEDING`, `N FOLLOWING`, `RANGE` vs `ROWS`

### Ranking Functions
- [ ] `ROW_NUMBER()`: Unique sequential numbering (`1, 2, 3, 4`)
- [ ] `RANK()`: Leaves gaps on ties (`1, 2, 2, 4`)
- [ ] `DENSE_RANK()`: No gaps on ties (`1, 2, 2, 3`)
- [ ] `NTILE(n)`: Split rows into `n` equal buckets (quartiles, percentiles)

### Value / Offset Functions
- [ ] `LAG(col, offset, default)`: Access data from a *previous* row
- [ ] `LEAD(col, offset, default)`: Access data from a *subsequent* row
- [ ] `FIRST_VALUE(col)` & `LAST_VALUE(col)`: Grab boundary values in a window frame

### Running Aggregates
- [ ] Running totals (`SUM() OVER(...)`) & moving averages (`AVG() OVER(...)`)

---

## 9. 📐 Database Design & Normalization
- [ ] **1NF (First Normal Form):** Atomic values; no repeating groups or arrays
- [ ] **2NF (Second Normal Form):** In 1NF + no partial dependencies on a composite key
- [ ] **3NF (Third Normal Form):** In 2NF + no transitive dependencies between non-key columns
- [ ] **Denormalization:** Strategically duplicating data to avoid joins in read-heavy systems
- [ ] **ER Modeling:** Designing 1:1, 1:N, and M:N (junction table) relationships

---

## 10. ⚙️ Programmable Database Objects
- [ ] **Views (`CREATE VIEW`):** Saved virtual tables for security and query simplification
- [ ] **Stored Procedures (`CREATE PROCEDURE`):** Precompiled SQL blocks with `IN`/`OUT` parameters
- [ ] **User-Defined Functions (`CREATE FUNCTION`):** Custom deterministic functions returning single values
- [ ] **Triggers (`CREATE TRIGGER`):** Auto-execute logic `BEFORE` or `AFTER` `INSERT`/`UPDATE`/`DELETE`
- [ ] **Scheduled Events (`CREATE EVENT`):** Built-in cron jobs running inside MySQL

---

## 11. ⚡ Indexing & Query Optimization

### Index Types
- [ ] **Clustered vs. Non-Clustered (Secondary) Indexes:** How InnoDB stores primary keys vs secondary indexes
- [ ] **B-Tree Indexes:** Default structure for `=`, `>`, `<`, `BETWEEN`, and prefix `LIKE 'abc%'`
- [ ] **Composite Indexes:** Multi-column indexes & the **Leftmost Prefix Rule**
- [ ] **Covering Indexes:** Queries satisfied entirely from the index without touching table rows
- [ ] **Specialized Indexes:** Full-Text (`MATCH ... AGAINST`), Spatial/GIS (`POINT`, `ST_Distance`), and Prefix Indexes

### Query Tuning
- [ ] `EXPLAIN` & `EXPLAIN ANALYZE`: Read execution plans, spot full table scans (`type: ALL`), and check index usage
- [ ] **SARGable Queries:** Writing `WHERE` clauses that don't break indexes (avoiding functions on indexed columns)
- [ ] **Cursor-Based Pagination:** Replacing slow `LIMIT 100000, 20` with keyset pagination (`WHERE id > last_seen_id`)

---

## 12. 🔒 Transactions, Concurrency & Storage Internals

### Transactions & ACID
- [ ] **ACID Properties:** Atomicity, Consistency, Isolation, Durability
- [ ] **Isolation Levels:** `READ UNCOMMITTED`, `READ COMMITTED`, `REPEATABLE READ` *(MySQL Default)*, `SERIALIZABLE`
- [ ] **Read Phenomena:** Dirty Reads, Non-Repeatable Reads, and Phantom Reads

### Locking & Storage Engine Internals
- [ ] **InnoDB vs. MyISAM:** Why InnoDB is standard (ACID, row-level locking, crash recovery)
- [ ] **MVCC (Multi-Version Concurrency Control):** How readers don't block writers using snapshots
- [ ] **Locking:** Shared (`S`) vs Exclusive (`X`) locks, `SELECT ... FOR UPDATE`, Gap Locks, and Deadlock resolution
- [ ] **InnoDB Architecture:** Buffer Pool (`innodb_buffer_pool_size`), Redo Log, Undo Log, and Binary Log (Binlog)

---

## 13. 🏗️ DBA Operations, Security & System Design Scaling

### DBA & Security
