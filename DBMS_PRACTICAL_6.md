# DBMS Practical – Assignment 6

---

## 1. Display empno, ename, deptno from employee table. Instead of display department numbers display the related department name (Use decode function).

**SQL Query:**
```sql
SELECT empno, ename,
  CASE deptno
    WHEN 10 THEN 'research'
    WHEN 20 THEN 'accounting'
    WHEN 30 THEN 'sales'
    WHEN 40 THEN 'operation'
  END AS dname
FROM employee;
```

**Output:**
```
+-------+--------+------------+
| empno | ename  | dname      |
+-------+--------+------------+
|  7369 | SMITH  | accounting |
|  7499 | ALLEN  | sales      |
|  7521 | WARD   | sales      |
|  7566 | JONES  | accounting |
|  7654 | MARTIN | sales      |
|  7698 | BLAKE  | sales      |
|  7782 | CLARK  | accounting |
|  7788 | SCOTT  | operation  |
|  7839 | KING   | accounting |
|  7844 | TURNER | sales      |
|  7876 | ADAMS  | accounting |
|  7900 | JAMES  | sales      |
|  7902 | FORD   | accounting |
|  7934 | MILLER | research   |
+-------+--------+------------+
14 rows in set (0.068 sec)
```

---

## 2. Display your age in days.

**SQL Query:**
```sql
SELECT DATEDIFF(CURDATE(), '2006-11-24') AS days;
```

**Output:**
```
+------+
| days |
+------+
| 7019 |
+------+
1 row in set (0.008 sec)
```

---

## 3. Display your age in months.

**SQL Query:**
```sql
SELECT TIMESTAMPDIFF(MONTH, '2006-11-24', CURDATE()) AS months;
```

**Output:**
```
+--------+
| months |
+--------+
|    230 |
+--------+
1 row in set (0.063 sec)
```

---

## 4. Display the current date as 15th August Friday Nineteen Ninety-Seven.

**SQL Query:**
```sql
SELECT DATE_FORMAT('1997-08-15', '%D %M %W %Y') AS format_day;
```

**Output:**
```
+-------------------------+
| format_day              |
+-------------------------+
| 15th August Friday 1997 |
+-------------------------+
1 row in set (0.002 sec)
```

---

## 7. Find the date for nearest Saturday after current date.

**SQL Query:**
```sql
SELECT DATE_ADD(CURDATE(), INTERVAL (7 - DAYOFWEEK(CURDATE())) DAY) AS next_saturday;
```

**Output:**
```
+---------------+
| next_saturday |
+---------------+
| 2026-02-14    |
+---------------+
1 row in set (0.012 sec)
```

---

## 8. Display current time.

**SQL Query:**
```sql
SELECT CURTIME();
```

**Output:**
```
+-----------+
| CURTIME() |
+-----------+
| 16:36:38  |
+-----------+
1 row in set (0.004 sec)
```

---

## 9. Display the date three months before the current date.

**SQL Query:**
```sql
SELECT DATE_SUB(CURDATE(), INTERVAL 3 MONTH);
```

**Output:**
```
+----------------------------------------+
| DATE_SUB(CURDATE(), INTERVAL 3 MONTH) |
+----------------------------------------+
| 2025-11-11                             |
+----------------------------------------+
1 row in set (0.000 sec)
```

---

## 10. Display those employees who joined in the company in the month of Dec.

**SQL Query:**
```sql
SELECT ename FROM employee WHERE MONTH(hiredate) = 12;
```

**Output:**
```
+-------+
| ename |
+-------+
| SMITH |
| SCOTT |
| JAMES |
| FORD  |
+-------+
4 rows in set (0.001 sec)
```

---

## 13. Display those employees who joined the company before 15 of the months.

**SQL Query:**
```sql
SELECT ename, hiredate FROM employee WHERE DAY(hiredate) < 15;
```

**Output:**
```
+--------+------------+
| ename  | hiredate   |
+--------+------------+
| JONES  | 1981-04-02 |
| BLAKE  | 1981-05-01 |
| CLARK  | 1981-06-09 |
| SCOTT  | 1982-12-09 |
| TURNER | 1981-09-08 |
| ADAMS  | 1983-01-12 |
| JAMES  | 1981-12-03 |
| FORD   | 1981-12-03 |
+--------+------------+
8 rows in set (0.001 sec)
```
