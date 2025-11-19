CODE:
-- AGGREGATE FUNCTIONS
SELECT COUNT(*) AS total_customers FROM customers;
SELECT AVG(age) AS average_age FROM customers;
SELECT SUM(age) AS total_age FROM customers;
SELECT MIN(age) AS youngest FROM customers;
SELECT MAX(age) AS oldest FROM customers;

-- GROUP BY
SELECT city, COUNT(*) AS total_people
FROM customers
GROUP BY city;

-- GROUP BY with AGGREGATE
SELECT city, AVG(age) AS avg_age
FROM customers
GROUP BY city;

-- HAVING (filter groups)
SELECT city, COUNT(*) AS total_people
FROM customers
GROUP BY city
HAVING COUNT(*) > 1;

-- HAVING with AVG
SELECT city, AVG(age) AS avg_age
FROM customers
GROUP BY city
HAVING AVG(age) > 20;
... readme file venum

Here is a README file explaining the SQL queries you provided, which cover aggregate functions, GROUP BY, and HAVING clauses:

***

# README: SQL Aggregate Functions, GROUP BY and HAVING Examples

This document explains SQL queries that demonstrate the usage of aggregate functions, GROUP BY, and HAVING clauses commonly used for data aggregation and analysis.

***

## Aggregate Functions

Aggregate functions perform calculations on multiple rows to return a single summary value.

- *COUNT(): Counts the total number of rows in the table.
  sql
  SELECT COUNT(*) AS total_customers FROM customers;
  
- *AVG(age)*: Calculates the average age, ignoring NULLs.
  sql
  SELECT AVG(age) AS average_age FROM customers;
  
- *SUM(age)*: Calculates the sum of all ages.
  sql
  SELECT SUM(age) AS total_age FROM customers;
  
- *MIN(age)*: Finds the youngest age in the table.
  sql
  SELECT MIN(age) AS youngest FROM customers;
  
- *MAX(age)*: Finds the oldest age in the table.
  sql
  SELECT MAX(age) AS oldest FROM customers;
  

***

## GROUP BY Clause

The GROUP BY clause groups rows with the same values in specified columns, allowing aggregate functions to operate on each group.

- Counting people per city:
  sql
  SELECT city, COUNT(*) AS total_people
  FROM customers
  GROUP BY city;
  
- Calculating average age per city:
  sql
  SELECT city, AVG(age) AS avg_age
  FROM customers
  GROUP BY city;
  

***

## HAVING Clause

The HAVING clause filters groups created by GROUP BY based on aggregate criteria.

- Cities with more than one person:
  sql
  SELECT city, COUNT(*) AS total_people
  FROM customers
  GROUP BY city
  HAVING COUNT(*) > 1;
  
- Cities with an average age above 20:
  sql
  SELECT city, AVG(age) AS avg_age
  FROM customers
  GROUP BY city
  HAVING AVG(age) > 20;
  

***

## Summary

- Aggregate functions like COUNT, AVG, SUM, MIN, and MAX summarize numeric data.
- GROUP BY allows these functions to be applied to subsets of data grouped by column(s).
- HAVING filters these aggregated groups based on conditions applied to aggregated values.

These SQL commands are fundamental for data analysis, reporting, and summarizing large datasets efficiently.

***

OUTPUT:

<img width="1649" height="712" alt="Screenshot 2025-11-19 204251" src="https://github.com/user-attachments/assets/8bcee010-e57b-4442-b310-8cf10a9227bc" />



