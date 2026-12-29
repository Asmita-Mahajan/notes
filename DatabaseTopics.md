# Database & SQL Roadmap for Java Developers (2+ Years Experience)

As a Java Developer with around 2 years of experience, interviewers expect expertise in **database design, query optimization, ACID transactions, indexing, window functions**, and **ORM integrations (JDBC/JPA/Hibernate)** alongside core SQL syntax.

---

## 1. Database Fundamentals

### What is a Database?
A database is an organized collection of data stored electronically.

**Example: Employee Database**
| ID | Name | Salary |
| :--- | :--- | :--- |
| 1 | Asmita | 50000 |
| 2 | Harshal | 60000 |

### Types of Databases
1. **Relational Database (RDBMS):** MySQL, PostgreSQL, Oracle, SQL Server
2. **NoSQL Database:** MongoDB, Cassandra, DynamoDB
3. **Graph Database:** Neo4j
4. **Distributed Database:** CockroachDB, Google Cloud Spanner

---

## 2. RDBMS (Relational Database Management System)

Data is structured in rows and columns within tables that relate to one another.

### Example Tables
**Employee Table**
| EmpId | Name |
| :--- | :--- |
| 1 | Asmita |
| 2 | Harshal |

**Department Table**
| DeptId | DeptName |
| :--- | :--- |
| 101 | IT |
| 102 | HR |

### Key Features
* Table-based storage structure
* Schema enforcement and relationships (Foreign Keys)
* Strict adherence to **ACID** properties
* Data integrity rules and **Normalization**

---

## 3. Keys in RDBMS

* **Primary Key (PK):** Uniquely identifies each record. Cannot contain `NULL` or duplicate values.
  ```sql
  CREATE TABLE Employee (
      id INT PRIMARY KEY,
      name VARCHAR(100)
  );
  ```
* **Candidate Key:** Columns capable of uniquely identifying a record (e.g., `Employee_Id`, `Email`, `Aadhar_Number`).
* **Alternate Key:** Candidate keys not chosen as the Primary Key.
* **Composite Key:** A primary key formed using a combination of multiple columns.
  ```sql
  PRIMARY KEY (emp_id, project_id)
  ```
* **Foreign Key (FK):** Maintains referential integrity between two tables.
  ```sql
  CREATE TABLE Employee (
      id INT PRIMARY KEY,
      dept_id INT,
      FOREIGN KEY (dept_id) REFERENCES Department(id)
  );
  ```
* **Unique Key:** Prevents duplicate values, but unlike Primary Keys, allows a single `NULL` value (depending on DB engine implementation).
  ```sql
  CREATE TABLE Student (
      email VARCHAR(100) UNIQUE
  );
  ```

---

## 4. Column Constraints

```sql
CREATE TABLE Employee (
    id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE,
    salary INT CHECK (salary > 0),
    status VARCHAR(20) DEFAULT 'ACTIVE'
);
```

---

## 5. SQL Command Categories & Commands

### DDL (Data Definition Language)
Defines structure. Changes schema.

* `CREATE`: Creates tables, views, or indexes.
* `ALTER`: Modifies structure.
  ```sql
  ALTER TABLE Employee ADD salary NUMBER;
  ```
* `DROP`: Deletes the table structure along with its data.
* `TRUNCATE`: Removes all records, preserving table structure.

#### Key Difference: DROP vs TRUNCATE vs DELETE
| Feature | `DROP` | `TRUNCATE` | `DELETE` |
| :--- | :--- | :--- | :--- |
| **Command Type** | DDL | DDL | DML |
| **Data Removal** | Deletes table schema + data | Deletes all rows | Deletes selected or all rows |
| **Rollback** | Cannot rollback | Cannot rollback (usually) | Can rollback within transaction |
| **Speed** | Fast | Very Fast | Slower (logs row deletes) |

---

### DML (Data Manipulation Language)

* **INSERT**
  ```sql
  INSERT INTO Employee (id, name) VALUES (1, 'Asmita');
  ```
* **UPDATE**
  ```sql
  UPDATE Employee SET salary = 50000 WHERE id = 1;
  ```
* **DELETE**
  ```sql
  DELETE FROM Employee WHERE id = 1;
  ```

---

### DQL (Data Query Language)

* **SELECT**
  ```sql
  SELECT id, name FROM Employee;
  ```

---

## 6. Clauses, Operators & Filtering

### WHERE Clause
```sql
SELECT * FROM Employee WHERE salary > 50000;
```
Operators: `=`, `>`, `<`, `>=`, `<=`, `<>` (or `!=`)

### AND, OR, NOT
```sql
SELECT * FROM Employee 
WHERE salary > 50000 AND department = 'IT';
```

### Pattern Matching (LIKE Operator)
* **Starts with 'A':** `WHERE name LIKE 'A%'`
* **Ends with 'a':** `WHERE name LIKE '%a'`
* **Contains 'mit':** `WHERE name LIKE '%mit%'`

### IN & BETWEEN Operators
```sql
SELECT * FROM Employee WHERE department IN ('IT', 'HR');
SELECT * FROM Employee WHERE salary BETWEEN 30000 AND 50000;
```

### ORDER BY
```sql
SELECT * FROM Employee ORDER BY salary DESC;
```

---

## 7. Grouping & Aggregations

### Aggregate Functions
* `COUNT()`, `SUM()`, `AVG()`, `MAX()`, `MIN()`

### GROUP BY & HAVING
* `WHERE` filters rows **before** grouping.
* `HAVING` filters aggregate values **after** grouping.

```sql
SELECT department, COUNT(*) AS emp_count
FROM Employee
GROUP BY department
HAVING COUNT(*) > 5;
```

---

## 8. Joins

* **INNER JOIN:** Returns matching records from both tables.
  ```sql
  SELECT e.name, d.dept_name
  FROM Employee e
  INNER JOIN Department d ON e.dept_id = d.id;
  ```
* **LEFT JOIN:** Returns all records from the left table and matching records from the right table.
  ```sql
  SELECT e.name, d.dept_name
  FROM Employee e
  LEFT JOIN Department d ON e.dept_id = d.id;
  ```
* **RIGHT JOIN:** Returns all records from the right table and matching records from the left table.
* **FULL OUTER JOIN:** Returns all records when there is a match in either table.
* **SELF JOIN:** Joins a table with itself (useful for hierarchical structures like employee-manager relationships).
  ```sql
  SELECT e.name AS Employee, m.name AS Manager
  FROM Employee e
  LEFT JOIN Employee m ON e.manager_id = m.id;
  ```

---

## 9. Subqueries & Views

### Subqueries
* **Single-row Subquery:**
  ```sql
  SELECT * FROM Employee 
  WHERE salary > (SELECT AVG(salary) FROM Employee);
  ```
* **Correlated Subquery:** Evaluated once for each row processed by the outer query.
  ```sql
  SELECT * FROM Employee e
  WHERE salary > (
      SELECT AVG(salary) 
      FROM Employee 
      WHERE dept_id = e.dept_id
  );
  ```

### Views
A virtual table based on a SQL query result set.
```sql
CREATE VIEW Employee_View AS
SELECT id, name, salary FROM Employee;

SELECT * FROM Employee_View;
```

---

## 10. Database Indexing

Indexes speed up data retrieval queries at the cost of additional write operations and storage space.

```sql
CREATE INDEX idx_emp_name ON Employee(name);
```

### Advantages vs Disadvantages
* **Pros:** Faster searching (`WHERE`), faster sorting (`ORDER BY`).
* **Cons:** Slower `INSERT`, `UPDATE`, and `DELETE` queries; requires additional disk space.

### Clustered vs. Non-Clustered Index
| Feature | Clustered Index | Non-Clustered Index |
| :--- | :--- | :--- |
| **Data Storage** | Stores actual data rows physically sorted by index key. | Stores pointer (ROWID/PK) to physical data rows. |
| **Count per Table** | Maximum **1** per table. | Multiple (varies by engine, up to ~64+). |
| **Primary Example** | Default Primary Key constraint. | Secondary indexes created manually. |

---

## 11. Normalization & Denormalization

### Normalization Forms
1. **1NF:** Atomic column values (no multi-valued attributes/lists).
2. **2NF:** 1NF + No partial dependencies (every non-prime attribute must depend fully on the primary key).
3. **3NF:** 2NF + No transitive dependencies (non-prime attributes must not depend on other non-prime attributes).
4. **BCNF (Boyce-Codd Normal Form):** A stricter variant of 3NF; for every functional dependency $X \rightarrow Y$, $X$ must be a super key.

### Denormalization
Intentionally adding redundant data to a database to avoid costly join operations and optimize read speeds (common in Data Warehousing / OLAP).

---

## 12. Transactions, ACID, & Concurrency Control
These are fundamental database concepts that ensure data remains correct, consistent, and reliable when multiple users access the system simultaneously.

### 1. What is a Transaction?

A transaction is a group of one or more database operations that are treated as a single unit of work.

Either:
All operations succeed → COMMIT
Any operation fails → ROLLBACK

### Transaction Boundaries
```sql
BEGIN;
UPDATE Account SET balance = balance - 1000 WHERE id = 1;
UPDATE Account SET balance = balance + 1000 WHERE id = 2;
COMMIT; -- or ROLLBACK;
```

### ACID Properties
* **Atomicity:** All transactions execute completely, or non-at-all ("All or Nothing").
* **Consistency:** Keeps database state valid according to constraints before and after execution.
* **Isolation:** Concurrent transactions execute without interfering with each other.
* **Durability:** Committed transactions persist even in case of system crashes.

### Locks & Concurrency Issues

#### Lock Types
* **Shared Lock (S):** Allows concurrent readers.
* **Exclusive Lock (X):** Prevents reads and writes by other transactions.

#### Concurrency Anomalies
1. **Dirty Read:** Reading uncommitted modified data from another transaction.
2. **Non-Repeatable Read:** Re-reading the same row within a transaction returns different data due to another committed transaction's update.
3. **Phantom Read:** Executing a query returning a range of rows yields new "phantom" rows inserted by another committed transaction.

#### Transaction Isolation Levels
| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read |
| :--- | :---: | :---: | :---: |
| **Read Uncommitted** | Allowed | Allowed | Allowed |
| **Read Committed** | Prevented | Allowed | Allowed |
| **Repeatable Read** | Prevented | Prevented | Allowed |
| **Serializable** | Prevented | Prevented | Prevented |

---

## 13. Stored Procedures, Functions, Triggers & CTEs

### Stored Procedure vs Function
* **Stored Procedure:** Performs actions, can return zero or multiple values, supports transactions (`COMMIT`/`ROLLBACK`).
* **Function:** Used for calculations, must return a single value, cannot modify database state/transactions.

### CTE (Common Table Expression)
Temporary result set defined using a `WITH` clause.
```sql
WITH HighSalaryCTE AS (
    SELECT * FROM Employee WHERE salary > 50000
)
SELECT * FROM HighSalaryCTE WHERE department = 'IT';
```

---

## 14. Window Functions

Window functions compute values over a specified frame of rows related to the current row without collapsing the result set.

* `ROW_NUMBER()`: Unique sequential integer assigned per partition.
* `RANK()`: Assigns rank with gaps on ties.
* `DENSE_RANK()`: Assigns rank without gaps on ties.
* `LEAD()` / `LAG()`: Accesses subsequent or preceding rows relative to current row.

```sql
SELECT name, department, salary,
       DENSE_RANK() OVER (PARTITION BY department ORDER BY salary DESC) as dept_rank
FROM Employee;
```

---

## 15. Must-Practice Real-World SQL Queries

### 1. Second Highest Salary
```sql
SELECT MAX(salary) 
FROM Employee 
WHERE salary < (SELECT MAX(salary) FROM Employee);
```

### 2. Nth Highest Salary (Generic approach using DENSE_RANK)
```sql
SELECT salary 
FROM (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rk
    FROM Employee
) t
WHERE rk = 3; -- Replace 3 with N
```

### 3. Identify Duplicate Records
```sql
SELECT emp_id, COUNT(*)
FROM Employee
GROUP BY emp_id
HAVING COUNT(*) > 1;
```

### 4. Delete Duplicate Records (Keeping lowest ID)
```sql
DELETE FROM Employee
WHERE id NOT IN (
    SELECT MIN(id)
    FROM Employee
    GROUP BY email
);
```

---

## 16. Java Developer Specific Topics (JDBC, JPA, Hibernate)

### JDBC (Java Database Connectivity)
* Core interfaces: `DriverManager`, `Connection`, `Statement`, `PreparedStatement`, `ResultSet`.
* **Statement vs. PreparedStatement:**
  * `PreparedStatement` pre-compiles queries (faster performance on repeated execution).
  * `PreparedStatement` protects against **SQL Injection** attacks by sanitizing parameter inputs.

```java
String sql = "SELECT * FROM employee WHERE id = ?";
try (Connection con = DriverManager.getConnection(url, user, pass);
     PreparedStatement ps = con.prepareStatement(sql)) {
    ps.setInt(1, 101);
    try (ResultSet rs = ps.executeQuery()) {
        while (rs.next()) {
            System.out.println(rs.getString("name"));
        }
    }
}
```

### Spring Data JPA & Hibernate
* **Mapping Annotations:** `@Entity`, `@Table`, `@Id`, `@GeneratedValue`, `@Column`
* **Relationships:** `@OneToOne`, `@OneToMany`, `@ManyToOne`, `@ManyToMany`
* **Fetch Types:**
  * `FetchType.LAZY`: Data loaded on demand (prevents unnecessary memory consumption).
  * `FetchType.EAGER`: Data loaded immediately with parent entity.
* **Common Performance Trap:** **N+1 Query Problem** (Solvable via `JOIN FETCH` or `@EntityGraph`).

---

## 17. Top Interview Questions for 2-4 Years Experience

1. What is the difference between `DELETE`, `TRUNCATE`, and `DROP`?
2. Explain the difference between Clustered and Non-Clustered Indexes.
3. How do you resolve the **N+1 Problem** in Hibernate/JPA?
4. What are Transaction Isolation levels, and what anomalies do they prevent?
5. Explain `RANK()`, `DENSE_RANK()`, and `ROW_NUMBER()` with an example.
6. What is the difference between `Statement` and `PreparedStatement` in JDBC?
7. Explain Optimistic vs. Pessimistic Locking mechanisms in Java applications.