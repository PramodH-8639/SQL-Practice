# Part 1: SQL Fundamentals

## Topics Covered
1. Introduction to SQL
2. What is Database and DBMS
3. Types of Databases
4. SQL Commands (DDL, DML, DQL, TCL)
5. SQL Data Types
6. SQL Constraints
7. Practical Examples

---

## Key Notes

### 1. Introduction to SQL
- **SQL** (Structured Query Language) is used to store, manage, and retrieve data from relational databases.

### 2. Database & DBMS
- **Database:** An organized collection of structured data.
- **DBMS (Database Management System):** Software used to interact with the database (e.g., MySQL, PostgreSQL, Oracle, SQL Server).

### 3. Types of Databases
- **Relational (RDBMS):** Data stored in tables with rows and columns (MySQL, PostgreSQL).
- **NoSQL:** Non-tabular databases like document, key-value, or graph stores (MongoDB, Redis).

### 4. SQL Commands
- **DDL (Data Definition Language):** Defines structure — `CREATE`, `ALTER`, `DROP`, `TRUNCATE`
- **DML (Data Manipulation Language):** Modifies data — `INSERT`, `UPDATE`, `DELETE`
- **DQL (Data Query Language):** Retrieves data — `SELECT`
- **TCL (Transaction Control Language):** Manages transactions — `COMMIT`, `ROLLBACK`, `SAVEPOINT`

### 5. SQL Data Types
- **Numeric:** `INT`, `DECIMAL`, `FLOAT`
- **String:** `CHAR`, `VARCHAR`, `TEXT`
- **Date/Time:** `DATE`, `TIME`, `DATETIME`, `TIMESTAMP`
- **Boolean:** `BOOLEAN`

### 6. SQL Constraints
- `PRIMARY KEY` — Uniquely identifies each row (NOT NULL + UNIQUE).
- `FOREIGN KEY` — Links two tables together.
- `NOT NULL` — Prevents empty values.
- `UNIQUE` — Ensures all values in a column are different.
- `CHECK` — Limits the value range in a column.
- `DEFAULT` — Sets a default value when none is provided.
