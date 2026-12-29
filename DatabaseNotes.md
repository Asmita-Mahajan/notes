# Database Normalization Guide

Database normalization is the systematic process of organizing data within a relational database to reduce redundancy, prevent anomalies, and ensure data integrity.

---

## What is Database Normalization?
Normalization organizes data in a relational database to:
- Reduce duplicate data
- Prevent inconsistent data
- Improve data integrity
- Make insert, update, and delete operations safer
- Divide large tables into smaller, logically related tables

The tables are connected using **primary keys** and **foreign keys**.

---

## Why Is Normalization Needed?

Consider the following unnormalized table:

| StudentID | StudentName | CourseID | CourseName | Instructor |
| :--- | :--- | :--- | :--- | :--- |
| 101 | Amit | C01 | Java | Rahul |
| 101 | Amit | C02 | SQL | Priya |
| 102 | Neha | C01 | Java | Rahul |

In this table:
- Student name is repeated whenever the student joins another course.
- Course name and instructor are repeated for every student.
- Changing an instructor may require updating several rows.
- Deleting the last student from a course could accidentally remove all information about that course.

Normalization separates this data into related tables:

### Student
| StudentID | StudentName |
| :--- | :--- |
| 101 | Amit |
| 102 | Neha |

### Course
| CourseID | CourseName | Instructor |
| :--- | :--- | :--- |
| C01 | Java | Rahul |
| C02 | SQL | Priya |

### Enrollment
| StudentID | CourseID |
| :--- | :--- |
| 101 | C01 |
| 101 | C02 |
| 102 | C01 |

Now, each fact is stored in its appropriate place.

---

## Problems Solved by Normalization

### 1. Update Anomaly
An update anomaly occurs when the same information exists in multiple rows and must be changed everywhere.
* **Example:** If the Java instructor changes from Rahul to Ashok, every Java-related row must be updated. If one row is missed, the database becomes inconsistent.
* **After Normalization:** The instructor is updated only once in the `Course` table.

### 2. Insertion Anomaly
An insertion anomaly occurs when you cannot add one piece of information without adding unrelated information.
* **Example:** You may not be able to add a new course until at least one student enrolls in it.
* **After Normalization:** The course can be inserted independently into the `Course` table.

### 3. Deletion Anomaly
A deletion anomaly occurs when deleting one record unintentionally removes other useful information.
* **Example:** Deleting the last student enrolled in Java could also delete the only stored information about the Java course.
* **After Normalization:** Deleting an enrollment does not delete the course itself.

---

## Important Concepts

### Functional Dependency
A functional dependency means one column determines another column.
* **Example:** `StudentID → StudentName` (Knowing the `StudentID` determines the `StudentName`).
* **Example:** `CourseID → CourseName, Instructor`

*The left side is the **determinant**, while the right side contains the **dependent attributes**.*

### Candidate Key
A candidate key is a minimal column, or minimal combination of columns, that uniquely identifies each row. 
* **Example:** In an `Employee(EmployeeID, Email, Name)` table, if both `EmployeeID` and `Email` are unique, they are both candidate keys. One is selected as the **primary key**.

### Composite Key
A composite key contains more than one column.
* **Example:** In the `Enrollment` table, `PRIMARY KEY (StudentID, CourseID)`. Neither column identifies an enrollment by itself, but together they do.

---

## Normal Forms

Normalization is performed in stages called normal forms. In most application development, **3NF** or **BCNF** is the practical target.

### First Normal Form (1NF)
A table is in 1NF when:
- Every column contains atomic, indivisible values.
- A cell does not contain multiple values.
- There are no repeating column groups.
- Rows can be uniquely identified.

### Second Normal Form (2NF)
A table is in 2NF when:
1. It is already in 1NF.
2. Every non-key column depends on the entire composite primary key (no **partial dependency**).

### Third Normal Form (3NF)
A table is in 3NF when:
1. It is already in 2NF.
2. It has no **transitive dependency** between non-key columns (`Primary Key → Non-key column → Another non-key column`).

### Boyce-Codd Normal Form (BCNF)
A stricter version of 3NF. A table is in BCNF when, for every functional dependency $X \rightarrow Y$, $X$ must be a candidate key or superkey.

### Fourth Normal Form (4NF)
1. It is already in BCNF.
2. It has no independent **multivalued dependencies**.

### Fifth Normal Form (5NF)
- It is already in 4NF.
- It cannot be decomposed further without losing information (no unresolved join dependencies).

---

## Quick Way to Remember

- **1NF:** One value per cell.
- **2NF:** Depend on the whole key.
- **3NF:** Depend on nothing but the key.
- **BCNF:** Every determinant must be a candidate key.
- **4NF:** Remove independent multivalued facts.
- **5NF:** Remove redundancy caused by complex join dependencies.

> **Memory Rule:** Every non-key attribute must depend on the key, the whole key, and nothing but the key.

---

## SQL Example

```sql
CREATE TABLE Student (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(100) NOT NULL
);

CREATE TABLE Course (
    course_id INT PRIMARY KEY,
    course_name VARCHAR(100) NOT NULL,
    instructor_name VARCHAR(100)
);

CREATE TABLE Enrollment (
    student_id INT,
    course_id INT,
    grade VARCHAR(5),
    PRIMARY KEY (student_id, course_id),
    FOREIGN KEY (student_id) REFERENCES Student(student_id),
    FOREIGN KEY (course_id) REFERENCES Course(course_id)
);

The Enrollment table acts as a junction table between Student and Course.
```

## Advantages & Disadvantages
### Advantages
- Reduces duplicate data
- Prevents insertion, update, and deletion anomalies
- Improves data consistency
-Makes constraints easier to enforce
- Makes database structure clearer and saves storage

### Disadvantages
- Produces more tables requiring more joins
- Can make queries and reporting more complex
- Excessive normalization may reduce read performance (mitigated by intentional denormalization where necessary)

# Second Normal Form (2NF) Deep Dive

Second Normal Form (2NF) deals with removing **partial dependencies** from database tables that use composite primary keys.

---

## Core Definitions

To understand 2NF, you must first know these key terms:

- **Composite Primary Key:** A primary key made from two or more columns.
- **Non-Key Column:** A column that is not part of any primary key or candidate key.
- **Entire Key:** All columns that form the composite primary key working together, not just an individual part.

---

## 1. Full Functional Dependency (Point 2)

> **Rule:** Every non-key column must depend on the *entire* composite primary key.

Consider an unnormalized table:
$$\text{Enrollment}(\text{student\_id}, \text{course\_id}, \text{student\_name}, \text{course\_name}, \text{grade})$$

- **Primary Key:** $(\text{student\_id}, \text{course\_id})$
- **Why both?** `student_id` identifies the student, `course_id` identifies the course, and together $(\text{student\_id}, \text{course\_id})$ identifies a specific enrollment.

### Dependency Analysis

| Dependency | Type | Valid for 2NF? |
| :--- | :--- | :--- |
| $(\text{student\_id}, \text{course\_id}) \rightarrow \text{grade}$ | Full Dependency | **Yes** — Grade requires both student and course. |
| $\text{student\_id} \rightarrow \text{student\_name}$ | Partial Dependency | **No** — Name depends only on `student_id`. |
| $\text{course\_id} \rightarrow \text{course\_name}$ | Partial Dependency | **No** — Course name depends only on `course_id`. |

#### Example: Correct Full Dependency
To find a student's grade, both attributes are necessary:

| student_id | course_id | grade |
| :--- | :--- | :--- |
| 101 | C01 | A |
| 101 | C02 | B |

Since student `101` gets different grades in different courses, grade depends on the **entire key** $(\text{student\_id}, \text{course\_id})$.

---

## 2. Eliminating Partial Dependencies (Point 3)

> **Rule:** A table must have *no partial dependencies*.

A **partial dependency** occurs when a non-key column depends on only **one part** of a composite primary key instead of the complete key.

### Table Violating 2NF

| student_id | course_id | student_name | course_name | grade |
| :--- | :--- | :--- | :--- | :--- |
| 101 | C01 | Amit | Java | A |
| 101 | C02 | Amit | SQL | B |
| 102 | C01 | Neha | Java | B |

#### Redundancy Problems:
- `"Amit"` is repeated because `student_name` depends only on `student_id`.
- `"Java"` is repeated because `course_name` depends only on `course_id`.

---

## How to Convert to 2NF

Move columns involved in partial dependencies into separate tables.

### 1. Student Table
$$\text{Student}(\underline{\text{student\_id}}, \text{student\_name})$$
- **Dependency:** $\text{student\_id} \rightarrow \text{student\_name}$

### 2. Course Table
$$\text{Course}(\underline{\text{course\_id}}, \text{course\_name})$$
- **Dependency:** $\text{course\_id} \rightarrow \text{course\_name}$

### 3. Enrollment Table
$$\text{Enrollment}(\underline{\text{student\_id}}, \underline{\text{course\_id}}, \text{grade})$$
- **Dependency:** $(\text{student\_id}, \text{course\_id}) \rightarrow \text{grade}$

---

## SQL Implementation

```sql
CREATE TABLE Student (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(100) NOT NULL
);

CREATE TABLE Course (
    course_id VARCHAR(10) PRIMARY KEY,
    course_name VARCHAR(100) NOT NULL
);

CREATE TABLE Enrollment (
    student_id INT,
    course_id VARCHAR(10),
    grade VARCHAR(5),
    PRIMARY KEY (student_id, course_id),
    FOREIGN KEY (student_id) REFERENCES Student(student_id),
    FOREIGN KEY (course_id) REFERENCES Course(course_id)
);
```

---

## Difference Between Requirement vs. Restriction

| Perspective | Statement | Focus |
| :--- | :--- | :--- |
| **Point 2 (Requirement)** | Every non-key column *must* depend on the complete key. | What **must** happen. |
| **Point 3 (Restriction)** | No non-key column *can* depend on a subset of the key. | What **must not** happen. |

---

## Summary & Quick Rules

1. **The $(A, B)$ Rule:** If your primary key is $(A, B)$, every non-key attribute must require **both** $A$ and $B$. If it can be determined by just $A$ or just $B$, it violates 2NF.
2. **Single-Column Keys:** If a table has a single-column primary key and is in 1NF, it automatically satisfies 2NF because no partial key exists.
3. partial dependency is relevant only when a table has a composite candidate key. If the key contains only one column, there is no smaller part of the key on which a column could depend.

# Third Normal Form (3NF) Explained

A table is in **Third Normal Form (3NF)** when:

1. It is already in **2NF**.
2. It has **no transitive dependency between non-key columns**.

## What is a Transitive Dependency?

A transitive dependency occurs when:

```text
Primary key → Non-key column A → Non-key column B
```

This means:

1. The primary key determines column A.
2. Column A determines column B.
3. Therefore, the primary key determines column B indirectly through column A.

Column B should normally be moved to another table because it describes column A, not the original primary key.

---

## Example: Employee Table

Consider this table:

```text
Employee(
    employee_id,
    employee_name,
    department_id,
    department_name
)
```

Primary Key:

```text
employee_id
```

Dependencies:

```text
employee_id → employee_name
employee_id → department_id
department_id → department_name
```

Therefore:

```text
employee_id → department_id → department_name
```

This is a **transitive dependency**.

### Why is it a Problem?

`department_name` does not directly describe an employee. It describes the department:

```text
department_id → department_name
```

Example data:

| employee_id | employee_name | department_id | department_name |
|------------|--------------|--------------|----------------|
| 101 | Amit | 10 | Engineering |
| 102 | Neha | 10 | Engineering |
| 103 | Raj | 20 | Finance |

Here, **Engineering** is repeated for every employee in department 10.

The table may be in 2NF because it has a single-column primary key and therefore cannot have partial dependency. However, it is **not in 3NF** because it contains a transitive dependency.

---

## Converting the Table into 3NF

### Employee Table

```text
Employee(
    employee_id,
    employee_name,
    department_id
)
```

Dependencies:

```text
employee_id → employee_name, department_id
```

### Department Table

```text
Department(
    department_id,
    department_name
)
```

Dependency:

```text
department_id → department_name
```

`department_id` becomes a foreign key.

```sql
CREATE TABLE Department (
    department_id INT PRIMARY KEY,
    department_name VARCHAR(100) NOT NULL
);

CREATE TABLE Employee (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(100) NOT NULL,
    department_id INT,
    FOREIGN KEY (department_id)
        REFERENCES Department(department_id)
);
```

Now:

1. Employee details are stored in `Employee`.
2. Department details are stored in `Department`.
3. `department_name` is stored only once per department.
4. The transitive dependency is removed.

---

## Another Example

```text
Student(
    student_id,
    student_name,
    postcode,
    city
)
```

Primary Key:

```text
student_id
```

Dependencies:

```text
student_id → postcode
postcode → city
```

Therefore:

```text
student_id → postcode → city
```

`city` is transitively dependent on `student_id`.

### Convert to 3NF

```text
Student(student_id, student_name, postcode)
Postcode(postcode, city)
```

Now `city` is stored where it directly depends on the key.

---

## Direct vs Transitive Dependency

### Direct Dependency

```text
employee_id → employee_name
```

`employee_name` directly describes the employee.

### Transitive Dependency

```text
employee_id → department_id
department_id → department_name
```

`department_name` describes the department, not the employee.

---

## Difference Between 2NF and 3NF

### 2NF Removes Partial Dependencies

```text
(student_id, course_id)
student_id → student_name
```

`student_name` depends on only part of the composite key.

### 3NF Removes Transitive Dependencies

```text
employee_id → department_id → department_name
```

A non-key column determines another non-key column.

---

## Easy Rule to Remember

### 2NF

Every non-key column must depend on the **whole key**.

### 3NF

A non-key column must depend on the **key, not on another non-key column**.

### Memory Trick

**The key, the whole key, and nothing but the key.**

- **The key** → 1NF
- **The whole key** → 2NF
- **Nothing but the key** → 3NF

---

## Summary

If a table has:

```text
Primary key → A → B
```

and both `A` and `B` are non-key columns, then `B` has a transitive dependency.

To achieve **3NF**, move `A` and `B` into a separate table, keep `A` as a foreign key in the original table, and remove the transitive dependency.

# BCNF (Boyce-Codd Normal Form) Explained Simply

**BCNF (Boyce-Codd Normal Form)** is a stricter version of **3NF**.

A table is in BCNF when:

> For every functional dependency `X → Y`, **X must be a superkey**.

In simple terms:

If one column, or a combination of columns, determines another column, it must uniquely identify the entire row.

---

# Key Terms

## Functional Dependency: `X → Y`

`X → Y` means:

If we know the value of `X`, we can determine exactly one value of `Y`.

Example:

```text
employee_id → employee_name
```

Knowing `employee_id` allows us to determine the corresponding `employee_name`.

Here:

- `employee_id` is the **determinant**.
- `employee_name` is the **dependent attribute**.

---

## Superkey

A **superkey** is a column or combination of columns that uniquely identifies every row in a table.

Example:

```text
student_id
```

If `student_id` is unique, it is a superkey.

The following is also a superkey:

```text
(student_id, student_name)
```

It still uniquely identifies every row, although `student_name` is unnecessary.

A **candidate key** is a minimal superkey, meaning it contains no unnecessary columns.

---

# BCNF Example

Consider this table:

```text
Class(
    student,
    subject,
    teacher
)
```

Assume these business rules:

1. A student studies a subject with one teacher.
2. Each teacher teaches only one subject.

Functional dependencies:

```text
(student, subject) → teacher
teacher → subject
```

Possible candidate keys:

```text
(student, subject)
(student, teacher)
```

The second works because:

```text
teacher → subject
```

---

# Check Each Functional Dependency

## Dependency 1

```text
(student, subject) → teacher
```

`(student, subject)` is a candidate key and therefore a superkey.

✅ Satisfies BCNF.

---

## Dependency 2

```text
teacher → subject
```

A teacher determines the subject, but `teacher` alone does **not** uniquely identify a row because multiple students can have the same teacher.

Example:

| Student | Subject | Teacher |
|----------|----------|----------|
| Amit | Database | Rahul |
| Neha | Database | Rahul |
| Raj | Java | Priya |

Here:

```text
Rahul → Database
Priya → Java
```

However, `Rahul` appears in more than one row.

Therefore, `teacher` is **not a superkey**.

❌ Violates BCNF.

Because the determinant in `teacher → subject` is not a superkey, the table is not in BCNF.

---

# Convert the Table to BCNF

Split the table into two tables.

## TeacherSubject

```text
TeacherSubject(
    teacher,
    subject
)
```

Primary key:

```text
teacher
```

Dependency:

```text
teacher → subject
```

Since `teacher` is now the key, this table satisfies BCNF.

---

## StudentTeacher

```text
StudentTeacher(
    student,
    teacher
)
```

Primary key:

```text
(student, teacher)
```

---

## SQL Version

```sql
CREATE TABLE TeacherSubject (
    teacher VARCHAR(100) PRIMARY KEY,
    subject VARCHAR(100) NOT NULL
);

CREATE TABLE StudentTeacher (
    student VARCHAR(100),
    teacher VARCHAR(100),
    PRIMARY KEY (student, teacher),
    FOREIGN KEY (teacher)
        REFERENCES TeacherSubject(teacher)
);
```

---

# Why Can a Table Be in 3NF but Not BCNF?

3NF allows a dependency `X → Y` if either:

1. `X` is a superkey, or
2. Every attribute in `Y` is a prime attribute.

A **prime attribute** is an attribute that belongs to at least one candidate key.

BCNF allows only:

```text
X must be a superkey
```

In the previous example:

```text
teacher → subject
```

- `teacher` is not a superkey.
- `subject` is a prime attribute because it belongs to candidate key `(student, subject)`.

Therefore:

- ✅ Accepted by 3NF.
- ❌ Rejected by BCNF.

This is why BCNF is stricter than 3NF.

---

# Easy Comparison

| Normal Form | Main Rule |
|------------|-----------|
| 2NF | A non-key attribute must depend on the entire composite key. |
| 3NF | A non-key attribute must not depend on another non-key attribute. |
| BCNF | Every determinant must be a superkey. |

---

# Quick Method to Check BCNF

For every functional dependency:

```text
X → Y
```

Ask:

> Can `X` uniquely identify every row in the table?

- **Yes** → Dependency satisfies BCNF.
- **No** → Dependency violates BCNF.

---

# In Short

Suppose a table has:

```text
X → Y
```

If multiple rows can have the same value of `X`, but `X` still determines `Y`, then `X` is probably not a superkey and the table violates BCNF.

## BCNF Rule

> Whoever determines another attribute must have enough information to uniquely identify the complete record.


# What is a Schema in SQL?

A **schema** is a logical structure or container in a database that organizes database objects such as tables, views, stored procedures, and functions.

In simple words:

`Database -> Schema -> Tables -> Rows and Columns`

---

## 1. Real-Life Example

Imagine a shopping mall:

- **Database** = Shopping Mall
- **Schema** = Different sections (Clothing, Electronics, Food)
- **Tables** = Individual shops
- **Rows** = Products inside each shop
- **Columns** = Product details (ID, Name, Price)

Similarly, a database can contain multiple schemas, and each schema can contain multiple tables.

---

## 2. Example in SQL

Suppose you have a database named `company_db`. Inside it, you have two schemas:

- **Schema 1: `hr`**
  - `employees`
  - `departments`
  - `salaries`
- **Schema 2: `sales`**
  - `customers`
  - `orders`
  - `products`

You can access tables using their schema names:

```sql
SELECT * FROM hr.employees;
SELECT * FROM sales.orders;
```

Here:
- `hr` is the schema.
- `employees` is the table.
- `hr.employees` is the schema-qualified table name.

---

## 3. How to Create a Schema

```sql
CREATE SCHEMA hr;
```

Create a table inside the schema:

```sql
CREATE TABLE hr.employees (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    salary DECIMAL(10,2)
);
```

> **Note:** Schema support and naming differ across database systems. In PostgreSQL and SQL Server, schemas are separate namespaces within a database. In MySQL, `SCHEMA` and `DATABASE` are effectively synonyms.

---

## 4. Difference Between Database and Schema

| Database | Schema |
| --- | --- |
| Stores and manages data | Organizes database objects |
| Can contain multiple schemas | Can contain multiple tables |
| Provides overall data storage | Provides logical grouping |
| Example: `company_db` | Example: `hr` |

---

## 5. Why Do We Need Schemas?

1. **Organization:** Group related tables together.
2. **Security:** Manage access permissions.
3. **Avoid naming conflicts:** Different schemas can contain tables with the same name.
4. **Maintainability:** Easier to manage large applications.
5. **Modularity:** Separate HR, Sales, Finance, and other modules.

---

## 6. Interview Question: What is a Schema?

**Sample Answer:**
> "A schema is a logical collection of database objects such as tables, views, indexes, and stored procedures. It helps organize database objects, manage permissions, and avoid naming conflicts."

---

## 7. Important: Schema Has Another Meaning

In database discussions, **schema** can also mean the structure or design of a database.

For example:

```sql
CREATE TABLE employees (
    id INT PRIMARY KEY,
    name VARCHAR(50),
    age INT,
    department VARCHAR(50)
);
```

The table's schema defines:
- Column names
- Data types
- Primary keys
- Constraints
- Relationships with other tables

**Remember:**
- **Database schema:** Defines how data is structured and organized.
- **Table schema:** Defines a table's columns, data types, and constraints.

Both meanings are important for SQL interviews.