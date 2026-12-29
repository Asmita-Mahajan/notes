
# Part 2: SQL and Database Interview Preparation

**Target:** Java backend developer interviews at non-FAANG companies, with 2+ years of experience.  
**Goal:** Become confident writing common Easy-to-Medium SQL queries and explaining practical relational-database concepts.

Use the [LeetCode Database problem set](https://leetcode.com/problemset/database/) to practise.

> Most problems below are Easy or Medium. One useful ranking problem is Hard; treat it as optional if you want to stay strictly within Easy-to-Medium.

## 17. Basic SQL — SELECT, WHERE and ORDER BY

| # | Problem | Difficulty | Link |
|---:|---|---|---|
| 1 | Recyclable and Low Fat Products | Easy | https://leetcode.com/problems/recyclable-and-low-fat-products/ |
| 2 | Find Customer Referee | Easy | https://leetcode.com/problems/find-customer-referee/ |
| 3 | Big Countries | Easy | https://leetcode.com/problems/big-countries/ |
| 4 | Article Views I | Easy | https://leetcode.com/problems/article-views-i/ |
| 5 | Invalid Tweets | Easy | https://leetcode.com/problems/invalid-tweets/ |

**Concepts to learn**
- SELECT and DISTINCT
- WHERE conditions
- AND, OR, IN and BETWEEN
- IS NULL / IS NOT NULL
- ORDER BY
- LIMIT

## 18. Aggregate Functions and GROUP BY

| # | Problem | Difficulty | Link |
|---:|---|---|---|
| 6 | Not Boring Movies | Easy | https://leetcode.com/problems/not-boring-movies/ |
| 7 | Average Selling Price | Easy | https://leetcode.com/problems/average-selling-price/ |
| 8 | Project Employees I | Easy | https://leetcode.com/problems/project-employees-i/ |
| 9 | Percentage of Users Attended a Contest | Easy | https://leetcode.com/problems/percentage-of-users-attended-a-contest/ |
| 10 | Queries Quality and Percentage | Easy | https://leetcode.com/problems/queries-quality-and-percentage/ |

**Concepts to learn**
- COUNT, SUM, AVG, MIN and MAX
- GROUP BY
- HAVING
- ROUND
- Conditional aggregation

## 19. SQL Joins

| # | Problem | Difficulty | Link |
|---:|---|---|---|
| 11 | Combine Two Tables | Easy | https://leetcode.com/problems/combine-two-tables/ |
| 12 | Customer Who Visited but Did Not Make Any Transactions | Easy | https://leetcode.com/problems/customer-who-visited-but-did-not-make-any-transactions/ |
| 13 | Employee Bonus | Easy | https://leetcode.com/problems/employee-bonus/ |
| 14 | Students and Examinations | Easy | https://leetcode.com/problems/students-and-examinations/ |
| 15 | Department Employees | Medium | https://leetcode.com/problems/department-employees/ |

**Concepts to learn**
- INNER JOIN
- LEFT JOIN
- RIGHT JOIN
- SELF JOIN
- Joining multiple tables
- Join conditions versus WHERE conditions

## 20. Subqueries

| # | Problem | Difficulty | Link |
|---:|---|---|---|
| 16 | Second Highest Salary | Medium | https://leetcode.com/problems/second-highest-salary/ |
| 17 | Department Highest Salary | Medium | https://leetcode.com/problems/department-highest-salary/ |
| 18 | Rank Scores | Medium | https://leetcode.com/problems/rank-scores/ |
| 19 | Duplicate Emails | Easy | https://leetcode.com/problems/duplicate-emails/ |
| 20 | Employees Earning More Than Their Managers | Easy | https://leetcode.com/problems/employees-earning-more-than-their-managers/ |

**Concepts to learn**
- Nested queries
- Correlated subqueries
- EXISTS and NOT EXISTS
- IN and NOT IN
- Scalar subqueries
- MAX and MIN subqueries

## 21. Window Functions and Ranking

| # | Problem | Difficulty | Link |
|---:|---|---|---|
| 21 | Department Top Three Salaries | Hard — optional stretch | https://leetcode.com/problems/department-top-three-salaries/ |
| 22 | Consecutive Numbers | Medium | https://leetcode.com/problems/consecutive-numbers/ |
| 23 | Exchange Seats | Medium | https://leetcode.com/problems/exchange-seats/ |
| 24 | Project Employees III | Medium | https://leetcode.com/problems/project-employees-iii/ |
| 25 | Movie Rating | Medium | https://leetcode.com/problems/movie-rating/ |

**Concepts to learn**
- ROW_NUMBER()
- RANK()
- DENSE_RANK()
- PARTITION BY
- ORDER BY inside OVER()
- LEAD() and LAG()

## 22. Date, Conditional and More SQL Queries

| # | Problem | Difficulty | Link |
|---:|---|---|---|
| 26 | Monthly Transactions I | Medium | https://leetcode.com/problems/monthly-transactions-i/ |
| 27 | Immediate Food Delivery II | Medium | https://leetcode.com/problems/immediate-food-delivery-ii/ |
| 28 | Game Play Analysis IV | Medium | https://leetcode.com/problems/game-play-analysis-iv/ |
| 29 | Last Person to Fit in the Bus | Medium | https://leetcode.com/problems/last-person-to-fit-in-the-bus/ |
| 30 | Restaurant Growth | Medium | https://leetcode.com/problems/restaurant-growth/ |

**Concepts to learn**
- CASE WHEN
- Date functions
- GROUP BY with dates
- Common Table Expressions (CTEs / WITH clause)
- Running totals
- Conditional aggregation

## 23. Practical SQL Questions to Solve Independently

These are common interview-style exercises. Create small sample tables and write queries for each.

1. Find the second-highest salary.
2. Find the third-highest salary.
3. Find employees earning more than their managers.
4. Find duplicate records in a table.
5. Delete duplicate records while keeping one.
6. Find the highest salary in each department.
7. Find the top three salaries in each department.
8. Find employees who joined in the last 30 days.
9. Find departments having more than five employees.
10. Find employees who do not belong to any department.
11. Find customers who have never placed an order.
12. Find the Nth-highest salary.
13. Find employees with the same salary.
14. Find the maximum salary without using MAX().
15. Find consecutive login dates for users.

## 24. Database Theory for Java Backend Interviews

| Topic | What to prepare |
|---|---|
| Joins | INNER, LEFT, RIGHT and SELF JOIN |
| Indexing | Index basics, composite indexes, clustered and non-clustered index concepts |
| Normalization | 1NF, 2NF and 3NF |
| Transactions | COMMIT, ROLLBACK and transaction boundaries |
| ACID | Atomicity, Consistency, Isolation and Durability |
| Constraints | Primary key, foreign key, UNIQUE, NOT NULL and CHECK |
| Views | Views versus tables; when to use views |
| Stored procedures | Basic purpose and use cases |
| Query optimization | EXPLAIN, index usage and avoiding unnecessary full table scans |
| Isolation levels | Read Uncommitted, Read Committed, Repeatable Read and Serializable |
| Deadlocks | Causes, detection basics and prevention |
| Database design | One-to-one, one-to-many and many-to-many relationships |

## 25. Four-Week SQL and Database Study Plan

| Week | Topics | Practice |
|---|---|---|
| 1 | Basic SQL and aggregate functions | Problems 1–10 |
| 2 | Joins and subqueries | Problems 11–20 |
| 3 | Window functions, dates and conditional queries | Problems 21–30; treat the Hard problem as optional |
| 4 | Indexing, transactions, normalization and query optimization | Theory revision and practical SQL exercises |

Use MySQL for hands-on practice if it is your main project database. Learn the SQL concepts first, and note syntax differences when working with another database.

## 26. Database Interview Revision Checklist

- [ ] SELECT, WHERE, ORDER BY and DISTINCT
- [ ] Aggregate functions and GROUP BY
- [ ] HAVING versus WHERE
- [ ] INNER JOIN and LEFT JOIN
- [ ] Joining three or more tables
- [ ] Subqueries and correlated subqueries
- [ ] EXISTS versus IN
- [ ] Second-highest and Nth-highest salary
- [ ] Duplicate detection and removal
- [ ] Window functions and ranking
- [ ] CTEs and CASE WHEN
- [ ] Primary and foreign keys
- [ ] Normalization
- [ ] Indexes and composite indexes
- [ ] ACID properties and isolation levels
- [ ] Transactions, rollback and deadlocks
- [ ] EXPLAIN and query optimization

**Preparation tip:** Practise writing queries from a blank editor. For each query, explain how joins, filters, grouping and indexes affect the result and performance.
