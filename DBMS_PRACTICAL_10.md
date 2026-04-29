# DBMS Practical – Assignment 10 (Subqueries with ANY / ALL)

## Table Structure

### EMPLOYEE Table

| Column Name | Data Type | Size | Attributes   |
|-------------|-----------|------|--------------|
| EMPNO       | Number    | 4    | Primary Key  |
| ENAME       | Varchar2  | 20   | Not Null     |
| JOB         | Varchar2  | 20   |              |
| MGR         | Number    | 4    |              |
| HIREDATE    | Date      |      |              |
| SAL         | Number    | 10   |              |
| COMM        | Number    | 7    |              |
| DEPTNO      | Number    | 2    | Foreign Key  |

### DEPARTMENT Table

| Column Name | Data Type | Size | Attributes  |
|-------------|-----------|------|-------------|
| DEPTNO      | Number    | 2    | Primary Key |
| DNAME       | Varchar2  | 15   | Not Null    |

---

## 1. Display the names of employees from department number 10 with salary greater than that of any employee working in other departments.

**SQL Query:**
```sql
SELECT ENAME
    FROM EMPLOYEE
    WHERE DEPTNO = 10
    AND SAL > ANY (
        SELECT SAL
        FROM EMPLOYEE
        WHERE DEPTNO <> 10
    );
```

**Output:**
```
+--------+
| ENAME  |
+--------+
| MILLER |
+--------+
1 row in set (0.001 sec)
```

---

## 2. Display the names of employee from department number 10 with salary greater than that of all employee working in other departments.

**SQL Query:**
```sql
SELECT ENAME
    FROM EMPLOYEE
    WHERE DEPTNO = 10
    AND SAL > ALL (
        SELECT SAL
        FROM EMPLOYEE
        WHERE DEPTNO <> 10
    );
```

**Output:**
```
Empty set (0.001 sec)
```

---

## 3. Display the details of employees who are in sales dept and grade is 3.

**SQL Query:**
```sql
SELECT E.*
    FROM EMPLOYEE E
    JOIN DEPARTMENT D ON E.DEPTNO = D.DEPTNO
    JOIN SALGRADE S ON E.SAL BETWEEN S.LOSAL AND S.HISAL
    WHERE D.DNAME = 'SALES'
    AND S.GRADE = 3;
```

**Output:**
```
+-------+--------+----------+------+------------+---------+--------+--------+
| empno | ename  | job      | mgr  | hiredate   | sal     | comm   | deptno |
+-------+--------+----------+------+------------+---------+--------+--------+
|  7499 | ALLEN  | SALESMAN | 7698 | 1981-02-20 | 1600.00 | 300.00 |     30 |
|  7844 | TURNER | SALESMAN | 7698 | 1981-09-08 | 1500.00 |   0.00 |     30 |
+-------+--------+----------+------+------------+---------+--------+--------+
2 rows in set (0.001 sec)
```

---

## 4. Display those who are not managers and who are managers anyone.

**SQL Query:**
```sql
SELECT *
    FROM EMPLOYEE
    WHERE JOB <> 'MANAGER';
```

**Output:**
```
+-------+--------+-----------+------+------------+---------+---------+--------+
| empno | ename  | job       | mgr  | hiredate   | sal     | comm    | deptno |
+-------+--------+-----------+------+------------+---------+---------+--------+
|  7369 | SMITH  | CLERK     | 7902 | 1980-12-17 |  800.00 |    NULL |     20 |
|  7499 | ALLEN  | SALESMAN  | 7698 | 1981-02-20 | 1600.00 |  300.00 |     30 |
|  7521 | WARD   | SALESMAN  | 7698 | 1981-02-22 | 1250.00 |  300.00 |     30 |
|  7654 | MARTIN | SALESMAN  | 7698 | 1981-09-28 | 1250.00 | 1400.00 |     30 |
|  7788 | SCOTT  | ANALYST   | 7566 | 1982-12-09 | 3000.00 |    NULL |     40 |
|  7839 | KING   | PRESIDENT | NULL | 1981-11-17 | 5000.00 |    NULL |     20 |
|  7844 | TURNER | SALESMAN  | 7698 | 1981-09-08 | 1500.00 |    0.00 |     30 |
|  7876 | ADAMS  | CLERK     | 7788 | 1983-01-12 | 1100.00 |    NULL |     20 |
|  7900 | JAMES  | CLERK     | 7698 | 1981-12-03 |  950.00 |    NULL |     30 |
|  7902 | FORD   | ANALYST   | 7566 | 1981-12-03 | 3000.00 |    NULL |     20 |
|  7934 | MILLER | CLERK     | 7782 | 1982-01-23 | 1300.00 |    NULL |     10 |
+-------+--------+-----------+------+------------+---------+---------+--------+
11 rows in set (0.001 sec)
```

---

## 5. Display those employees whose manager name is jones.

**SQL Query:**
```sql
SELECT E.ENAME
    FROM EMPLOYEE E
    JOIN EMPLOYEE M ON E.MGR = M.EMPNO
    WHERE M.ENAME = 'JONES';
```

**Output:**
```
+-------+
| ENAME |
+-------+
| SCOTT |
| FORD  |
+-------+
2 rows in set (0.000 sec)
```

---

## 6. Display ename who are working in sales dept.

**SQL Query:**
```sql
SELECT E.ENAME
    FROM EMPLOYEE E
    JOIN DEPARTMENT D ON E.DEPTNO = D.DEPTNO
    WHERE D.DNAME = 'SALES';
```

**Output:**
```
+--------+
| ENAME  |
+--------+
| ALLEN  |
| WARD   |
| MARTIN |
| BLAKE  |
| TURNER |
| JAMES  |
+--------+
6 rows in set (0.000 sec)
```

---

## 7. Display employee name, deptname, salary and comm. For those sal in between 2000 to 5000 while location is chicago.

**SQL Query:**
```sql
SELECT E.ENAME, D.DNAME, E.SAL, E.COMM
    FROM EMPLOYEE E
    JOIN DEPARTMENT D ON E.DEPTNO = D.DEPTNO
    WHERE E.SAL BETWEEN 2000 AND 5000
    AND D.LOC = 'CHICAGO';
```

**Output:**
```
+-------+-------+---------+------+
| ENAME | DNAME | SAL     | COMM |
+-------+-------+---------+------+
| BLAKE | SALES | 2850.00 | NULL |
+-------+-------+---------+------+
1 row in set (0.000 sec)
```

---

## 8. Display those employees whose salary greater than his manager salary.

**SQL Query:**
```sql
SELECT E.ENAME
    FROM EMPLOYEE E
    JOIN EMPLOYEE M ON E.MGR = M.EMPNO
    WHERE E.SAL > M.SAL;
```

**Output:**
```
+-------+
| ENAME |
+-------+
| SCOTT |
| FORD  |
+-------+
2 rows in set (0.001 sec)
```

---

## 9. Display those employees who are working in the same dept where his manager is working.

**SQL Query:**
```sql
SELECT E.ENAME
    FROM EMPLOYEE E
    JOIN EMPLOYEE M ON E.MGR = M.EMPNO
    WHERE E.DEPTNO = M.DEPTNO;
```

**Output:**
```
+-------+
| ENAME |
+-------+
| SMITH |
| ALLEN |
| WARD  |
| JONES |
| MARTIN|
| CLARK |
| TURNER|
| JAMES |
| FORD  |
+-------+
9 rows in set (0.001 sec)
```

---

## 10. Display grade and employees name for the dept no 10 or 30 but grade is not 4, while joined the company before 31-dec-82.

**SQL Query:**
```sql
SELECT E.ENAME, S.GRADE
    FROM EMPLOYEE E
    JOIN SALGRADE S ON E.SAL BETWEEN S.LOSAL AND S.HISAL
    WHERE E.DEPTNO IN (10, 30)
    AND S.GRADE <> 4
    AND E.HIREDATE < '1982-12-31';
```

**Output:**
```
+--------+-------+
| ENAME  | GRADE |
+--------+-------+
| ALLEN  |     3 |
| WARD   |     2 |
| MARTIN |     2 |
| TURNER |     3 |
| JAMES  |     1 |
| MILLER |     2 |
+--------+-------+
6 rows in set (0.001 sec)
```
