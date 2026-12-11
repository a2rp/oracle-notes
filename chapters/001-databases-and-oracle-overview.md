# 1. Databases and Oracle overview

## What is a database?

A database is an organized collection of information that software can store, find, change, and protect. A school might keep students, classes, and grades; an online shop might keep products, customers, and orders. A database management system (DBMS) is the software that manages this data. Oracle Database is a relational DBMS: it stores related data in tables and lets users work with it using SQL.

A **database** is the managed data environment. A **schema** is a named collection of objects owned by a user, such as tables, views, and procedures. An **instance** is the running Oracle memory and process environment that serves a database. These words describe different things; in everyday conversation people sometimes use “database” loosely for all of them.

## Oracle in a typical application

An application sends a SQL request through a driver or database tool. Oracle checks the request, reads or changes data, and returns results. For example:

```sql
SELECT product_name, price
FROM products
WHERE price < 25
ORDER BY price;
```

This asks Oracle to return affordable products in ascending price order. SQL describes *what* result is wanted; Oracle chooses how to obtain it. The database can also enforce rules, control access, coordinate simultaneous users, and recover data after failures.

## SQL and PL/SQL

SQL is used to define database objects and query or change rows. PL/SQL is Oracle’s procedural language. It adds variables, decisions, loops, and reusable program units around SQL. You can learn SQL first and add PL/SQL later.

## A safe learning path

Use a local or learning database and a non-production account. Run read-only queries first. Before `UPDATE` or `DELETE`, preview the matching rows with a `SELECT`; never practice destructive work on data you cannot restore. Oracle features vary by release and service, so check the documentation for your installed version.

## Check your understanding

1. **Exercise:** In a library app, name three kinds of data that could be stored.
2. **Challenge:** Explain the difference between SQL and PL/SQL in one sentence each.

### Answers

1. For example: books, borrowers, and loans. These can later become related tables.
2. SQL asks for or changes database data and objects; PL/SQL adds procedural logic such as variables, branches, loops, and reusable routines.

### Further reading

- [Oracle Database Concepts](https://docs.oracle.com/en/database/oracle/oracle-database/23/cncpt/)
- [Oracle SQL Language Reference](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/)
