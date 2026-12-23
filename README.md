# 50 Days of SQL

![Progress](https://img.shields.io/badge/Progress-1%20%2F%2050%20Days-blue?style=flat-square)
![Language](https://img.shields.io/badge/Language-SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![Source](https://img.shields.io/badge/Problems-LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=black)

A structured **50-day daily SQL challenge** documenting solutions to real-world and interview-style database problems—primarily sourced from [LeetCode](https://leetcode.com/problemset/database/). Each solution includes the table schemas, problem statement, and query implementation for easy reference and review.

---

## 🎯 Objectives

- Build strong fluency in writing clean, readable, and accurate SQL queries.
- Master core relational database concepts through consistent daily practice:
  - **Joins & Set Operations** (`LEFT JOIN`, `INNER JOIN`, `SELF JOIN`, `UNION`)
  - **Filtering & Aggregations** (`GROUP BY`, `HAVING`, `CASE`, aggregate functions)
  - **Subqueries & CTEs** (Common Table Expressions, correlated subqueries)
  - **Window Functions** (`ROW_NUMBER()`, `RANK()`, `DENSE_RANK()`, `LEAD()`, `LAG()`)
  - **Data Transformation & Edge Cases** (`NULL` handling, duplicates, date manipulation)

---

## 📁 Repository Structure

Each problem is saved as a standalone `.sql` file containing the table definitions, problem prompt, and query solution:

```text
50days-SQL/
├── 175-CombineTwoTables.sql
└── README.md
```

### Naming Convention
Files follow the format `<ProblemNumber>-<ProblemTitle>.sql` (e.g., `175-CombineTwoTables.sql`) to keep solutions searchable and aligned with their corresponding problem IDs.

---

## 📅 Progress Log

| Day | Problem | Key Concepts | Solution |
| :---: | :--- | :--- | :--- |
| 01 | [#175 — Combine Two Tables](https://leetcode.com/problems/combine-two-tables/) | `LEFT JOIN`, `NULL` handling | [175-CombineTwoTables.sql](./175-CombineTwoTables.sql) |

> **Current Status:** `1 / 50` days completed. New solutions are added daily as the challenge progresses.

---

## 🚀 Usage

You can inspect or run any `.sql` file in your preferred relational database environment (MySQL, PostgreSQL, SQLite, or SQL Server) after creating the corresponding tables described in each file's header comments, or paste the query directly into the LeetCode SQL editor.

```bash
# Clone the repository
git clone https://github.com/rakasuryakusuma/50days-SQL.git

# Navigate into the project directory
cd 50days-SQL
```

---

## 👤 Author

**[@rakasuryakusuma](https://github.com/rakasuryakusuma)**
