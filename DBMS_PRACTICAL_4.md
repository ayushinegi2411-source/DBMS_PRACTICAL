# DBMS Practical – Assignment 4

---

## 1. Display the list of employees who have joined the company before 30th June 80 or after 31st Dec 81.

**SQL Query:**
```sql
SELECT ename FROM employee
WHERE hiredate < '1980-06-30' OR hiredate > '1981-12-30';
```

**Output:**
```
+--------+
| ename  |
+--------+
| SCOTT  |
| ADAMS  |
| MILLER |
+--------+
3 rows in set (0.078 sec)
```

---

## 2. Display the names of employees whose names have second alphabet A in their names

**SQL Query:**
```sql
SELECT ename FROM employee WHERE ename LIKE '_a%';
```

**Output:**
```
+--------+
| ename  |
+--------+
| WARD   |
| MARTIN |
| JAMES  |
+--------+
3 rows in set (0.002 sec)
```

---

## 3. Display the names of employees whose name is exactly five characters in length.

**SQL Query:**
```sql
SELECT ename FROM employee WHERE LENGTH(ename) = 5;
```

**Output:**
```
+-------+
| ename |
+-------+
| SMITH |
| ALLEN |
| JONES |
| BLAKE |
| CLARK |
| SCOTT |
| ADAMS |
| JAMES |
+-------+
8 rows in set (0.009 sec)
```

---

## 4. Display the names of employees whose names have second alphabet A in their names.

**SQL Query:**
```sql
SELECT ename FROM employee WHERE SUBSTR(ename, 2, 1) = 'a';
```

**Output:**
```
+--------+
| ename  |
+--------+
| WARD   |
| MARTIN |
| JAMES  |
+--------+
3 rows in set (0.009 sec)
```

---

## 5. Display the names of employees who are not working as salesman or clerk or analyst.

**SQL Query:**
```sql
SELECT ename FROM employee
WHERE job NOT IN ('salesman', 'clerk', 'analyst');
```

**Output:**
```
+-------+
| ename |
+-------+
| JONES |
| BLAKE |
| CLARK |
| KING  |
+-------+
4 rows in set (0.008 sec)
```

---

## 6. Display the name of the employee along with their annual salary (sal\*12). The name of the employee earning highest salary should appear first.

**SQL Query:**
```sql
SELECT ename, (sal * 12) AS annual_sal
FROM employee ORDER BY sal DESC;
```

**Output:**
```
+--------+------------+
| ename  | annual_sal |
+--------+------------+
| KING   |      60000 |
| SCOTT  |      36000 |
| FORD   |      36000 |
| JONES  |      35700 |
| BLAKE  |      34200 |
| CLARK  |      29400 |
| ALLEN  |      19200 |
| TURNER |      18000 |
| MILLER |      15600 |
| MARTIN |      15000 |
| WARD   |      15000 |
| ADAMS  |      13200 |
| JAMES  |      11400 |
| SMITH  |       9600 |
+--------+------------+
14 rows in set (0.007 sec)
```

---

## 7. Display name, sal, hra, pf, da, totalsal for each employee. HRA = 15% of sal, DA = 10% of sal, PF = 5% of sal. Total salary = (sal + hra + da) - pf.

**SQL Query:**
```sql
SELECT ename, sal,
  (sal + sal*0.15 + sal*0.10) - sal*0.05 AS total_sal,
  sal*0.15 AS hra,
  sal*0.10 AS da,
  sal*0.05 AS pf
FROM employee;
```

**Output:**
```
+--------+------+-----------+--------+--------+--------+
| ename  | sal  | total_sal | hra    | da     | pf     |
+--------+------+-----------+--------+--------+--------+
| SMITH  |  880 |   1056.00 | 132.00 |  88.00 |  44.00 |
| ALLEN  | 1600 |   1920.00 | 240.00 | 160.00 |  80.00 |
| WARD   | 1250 |   1500.00 | 187.50 | 125.00 |  62.50 |
| JONES  | 3273 |   3927.60 | 490.95 | 327.30 | 163.65 |
| MARTIN | 1250 |   1500.00 | 187.50 | 125.00 |  62.50 |
| BLAKE  | 3135 |   3762.00 | 470.25 | 313.50 | 156.75 |
| CLARK  | 2695 |   3234.00 | 404.25 | 269.50 | 134.75 |
| SCOTT  | 3300 |   3960.00 | 495.00 | 330.00 | 165.00 |
| KING   | 5500 |   6600.00 | 825.00 | 550.00 | 275.00 |
| TURNER | 1500 |   1800.00 | 225.00 | 150.00 |  75.00 |
| ADAMS  | 1210 |   1452.00 | 181.50 | 121.00 |  60.50 |
| JAMES  | 1045 |   1254.00 | 156.75 | 104.50 |  52.25 |
| FORD   | 3300 |   3960.00 | 495.00 | 330.00 | 165.00 |
| MILLER | 1430 |   1716.00 | 214.50 | 143.00 |  71.50 |
+--------+------+-----------+--------+--------+--------+
14 rows in set (0.010 sec)
```

---

## 8. Update the salary of each employee by 10% increment who are not eligible for commission.

**SQL Query:**
```sql
UPDATE employee SET sal = sal * 1.10 WHERE comm IS NULL;
```

**Output:**
```
Query OK, 10 rows affected (0.009 sec)
Rows matched: 10  Changed: 10  Warnings: 0
```

---

## 9. Display those employees whose salary is more than 3000 after giving 20% increment.

**SQL Query:**
```sql
SELECT ename, sal FROM employee WHERE sal * 1.20 > 3000;
```

**Output:**
```
+-------+------+
| ename |  sal |
+-------+------+
| JONES | 3273 |
| BLAKE | 3135 |
| CLARK | 2695 |
| SCOTT | 3300 |
| KING  | 5500 |
| FORD  | 3300 |
+-------+------+
6 rows in set (0.007 sec)
```

---

## 10. Display those employees whose salary contains at least 3 digits.

**SQL Query:**
```sql
SELECT ename FROM employee WHERE LENGTH(sal) = 3;
```

**Output:**
```
+-------+
| ename |
+-------+
| SMITH |
+-------+
1 row in set (0.001 sec)
```
