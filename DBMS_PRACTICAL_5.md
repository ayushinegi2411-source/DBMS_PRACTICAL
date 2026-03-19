# DBMS Practical – Assignment 5

---

## 1. Display the total number of employees working in the company.

**SQL Query:**
```sql
SELECT COUNT(*) AS totaal_emp FROM employee;
```

**Output:**
```
+------------+
| totaal_emp |
+------------+
|         14 |
+------------+
1 row in set (0.013 sec)
```

---

## 2. Display the total salary being paid to all employees.

**SQL Query:**
```sql
SELECT SUM(sal) AS total_salary FROM employee;
```

**Output:**
```
+--------------+
| total_salary |
+--------------+
|        31368 |
+--------------+
1 row in set (0.001 sec)
```

---

## 3. Display the maximum salary from employee table.

**SQL Query:**
```sql
SELECT MAX(sal) FROM employee;
```

**Output:**
```
+----------+
| max(sal) |
+----------+
|     5500 |
+----------+
1 row in set (0.001 sec)
```

---

## 4. Display the minimum salary from employee table.

**SQL Query:**
```sql
SELECT MIN(sal) FROM employee;
```

**Output:**
```
+----------+
| min(sal) |
+----------+
|      880 |
+----------+
1 row in set (0.001 sec)
```

---

## 5. Display the average salary from employee table.

**SQL Query:**
```sql
SELECT AVG(sal) FROM employee;
```

**Output:**
```
+-----------+
| avg(sal)  |
+-----------+
| 2240.5714 |
+-----------+
1 row in set (0.001 sec)
```

---

## 6. Display the maximum salary being paid to clerk.

**SQL Query:**
```sql
SELECT MAX(sal) FROM employee WHERE job = 'clerk';
```

**Output:**
```
+----------+
| max(sal) |
+----------+
|     1430 |
+----------+
1 row in set (0.001 sec)
```

---

## 7. Display the maximum salary being paid in dept no 20.

**SQL Query:**
```sql
SELECT MAX(sal) FROM employee WHERE deptno = 20;
```

**Output:**
```
+----------+
| max(sal) |
+----------+
|     5500 |
+----------+
1 row in set (0.010 sec)
```

---

## 8. Display the minimum salary paid to any salesman.

**SQL Query:**
```sql
SELECT MIN(sal) FROM employee WHERE job = 'salesman';
```

**Output:**
```
+----------+
| min(sal) |
+----------+
|     1250 |
+----------+
1 row in set (0.009 sec)
```

---

## 9. Display the average salary drawn by managers.

**SQL Query:**
```sql
SELECT AVG(sal) FROM employee WHERE job = 'manager';
```

**Output:**
```
+-----------+
| avg(sal)  |
+-----------+
| 3034.3333 |
+-----------+
1 row in set (0.002 sec)
```

---

## 10. Display the total salary drawn by analyst working in dept no 40.

**SQL Query:**
```sql
SELECT SUM(sal) AS total_sal FROM employee
WHERE job = 'analyst' AND deptno = 40;
```

**Output:**
```
+-----------+
| total_sal |
+-----------+
|      3300 |
+-----------+
1 row in set (0.011 sec)
```

---

## 11. Display the names of the employee in Uppercase.

**SQL Query:**
```sql
SELECT UPPER(ename) FROM employee;
```

**Output:**
```
+---------------+
| upper(ename)  |
+---------------+
| SMITH         |
| ALLEN         |
| WARD          |
| JONES         |
| MARTIN        |
| BLAKE         |
| CLARK         |
| SCOTT         |
| KING          |
| TURNER        |
| ADAMS         |
| JAMES         |
| FORD          |
| MILLER        |
+---------------+
14 rows in set (0.012 sec)
```

---

## 12. Display the names of the employee in Lowercase.

**SQL Query:**
```sql
SELECT LOWER(ename) FROM employee;
```

**Output:**
```
+---------------+
| lower(ename)  |
+---------------+
| smith         |
| allen         |
| ward          |
| jones         |
| martin        |
| blake         |
| clark         |
| scott         |
| king          |
| turner        |
| adams         |
| james         |
| ford          |
| miller        |
+---------------+
14 rows in set (0.008 sec)
```

---

## 13. Display the names of the employee in Proper Case.

**SQL Query:**
```sql
SELECT CONCAT(
  UPPER(SUBSTRING(ename, 1, 1)),
  LOWER(SUBSTRING(ename, 2))
) AS proper_name
FROM employee;
```

**Output:**
```
+-------------+
| proper_name |
+-------------+
| Smith       |
| Allen       |
| Ward        |
| Jones       |
| Martin      |
| Blake       |
| Clark       |
| Scott       |
| King        |
| Turner      |
| Adams       |
| James       |
| Ford        |
| Miller      |
+-------------+
14 rows in set (0.009 sec)
```

---

## 14. Display the length of your name using appropriate function.

**SQL Query:**
```sql
SELECT LENGTH('ayushi negi') AS name_len;
```

**Output:**
```
+----------+
| name_len |
+----------+
|       11 |
+----------+
1 row in set (0.001 sec)
```

---

## 15. Display the length of all the employee names.

**SQL Query:**
```sql
SELECT ename, LENGTH(ename) AS len_ename FROM employee;
```

**Output:**
```
+--------+-----------+
| ename  | len_ename |
+--------+-----------+
| SMITH  |         5 |
| ALLEN  |         5 |
| WARD   |         4 |
| JONES  |         5 |
| MARTIN |         6 |
| BLAKE  |         5 |
| CLARK  |         5 |
| SCOTT  |         5 |
| KING   |         4 |
| TURNER |         6 |
| ADAMS  |         5 |
| JAMES  |         5 |
| FORD   |         4 |
| MILLER |         6 |
+--------+-----------+
14 rows in set (0.001 sec)
```
