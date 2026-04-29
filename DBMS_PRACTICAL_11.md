# DBMS Practical – Assignment 11 (Mixed Queries)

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

## 1. Delete those employees who joined the company before 31 dec-82 while there dept location is 'new york' or 'chicago'.

**SQL Query:**
```sql
DELETE FROM EMPLOYEE
    WHERE HIREDATE < '1982-12-31'
    AND DEPTNO IN (
        SELECT DEPTNO
        FROM DEPARTMENT
        WHERE LOC IN ('NEW YORK', 'CHICAGO')
    );
```

**Output:**
```
Query OK, 7 rows affected (0.005 sec)
```

---

## 2. Display employee name, job, deptname, location for all who are working as managers.

**SQL Query:**
```sql
SELECT E.ENAME, E.JOB, D.DNAME, D.LOC
    FROM EMPLOYEE E
    JOIN DEPARTMENT D ON E.DEPTNO = D.DEPTNO
    WHERE E.JOB = 'MANAGER';
```

**Output:**
```
+-------+---------+------------+--------+
| ENAME | JOB     | DNAME      | LOC    |
+-------+---------+------------+--------+
| JONES | MANAGER | ACCOUNTING | DALLAS |
| CLARK | MANAGER | ACCOUNTING | DALLAS |
+-------+---------+------------+--------+
2 rows in set (0.001 sec)
```

---

## 3. Display name and salary of ford if his sal is equal to high sal of his grade.

**SQL Query:**
```sql
SELECT E.ENAME, E.SAL
    FROM EMPLOYEE E
    JOIN SALGRADE S ON E.SAL BETWEEN S.LOSAL AND S.HISAL
    WHERE E.ENAME = 'FORD'
    AND E.SAL = (
        SELECT MAX(E2.SAL)
        FROM EMPLOYEE E2
        JOIN SALGRADE S2
        ON E2.SAL BETWEEN S2.LOSAL AND S2.HISAL
        WHERE S2.GRADE = S.GRADE
    );
```

**Output:**
```
+-------+---------+
| ENAME | SAL     |
+-------+---------+
| FORD  | 3000.00 |
+-------+---------+
1 row in set (0.001 sec)
```

---

## 4. Find out the top 5 earner of company.

**SQL Query:**
```sql
SELECT *
    FROM EMPLOYEE
    ORDER BY SAL DESC
    LIMIT 5;
```

**Output:**
```
+-------+-------+-----------+------+------------+---------+------+--------+
| empno | ename | job       | mgr  | hiredate   | sal     | comm | deptno |
+-------+-------+-----------+------+------------+---------+------+--------+
|  7839 | KING  | PRESIDENT | NULL | 1981-11-17 | 5000.00 | NULL |     20 |
|  7902 | FORD  | ANALYST   | 7566 | 1981-12-03 | 3000.00 | NULL |     20 |
|  7788 | SCOTT | ANALYST   | 7566 | 1982-12-09 | 3000.00 | NULL |     40 |
|  7566 | JONES | MANAGER   | 7839 | 1981-04-02 | 2975.00 | NULL |     20 |
|  7782 | CLARK | MANAGER   | 7839 | 1981-06-09 | 2450.00 | NULL |     20 |
+-------+-------+-----------+------+------------+---------+------+--------+
5 rows in set (0.001 sec)
```

---

## 5. Display the name of those employees who are getting highest salary.

**SQL Query:**
```sql
SELECT ENAME
    FROM EMPLOYEE
    WHERE SAL = (SELECT MAX(SAL) FROM EMPLOYEE);
```

**Output:**
```
+-------+
| ENAME |
+-------+
| KING  |
+-------+
1 row in set (0.001 sec)
```

---

## 6. Display those employees whose salary is equal to average of maximum and minimum.

**SQL Query:**
```sql
SELECT ENAME, SAL
    FROM EMPLOYEE
    WHERE SAL = (
        (SELECT MAX(SAL) FROM EMPLOYEE) +
        (SELECT MIN(SAL) FROM EMPLOYEE)
    ) / 2;
```

**Output:**
```
Empty set (0.001 sec)
```

---

## 7. Display dname where at least 3 are working and display only dname.

**SQL Query:**
```sql
SELECT D.DNAME
    FROM EMPLOYEE E
    JOIN DEPARTMENT D ON E.DEPTNO = D.DEPTNO
    GROUP BY D.DNAME
    HAVING COUNT(E.EMPNO) >= 3;
```

**Output:**
```
+------------+
| DNAME      |
+------------+
| ACCOUNTING |
+------------+
1 row in set (0.000 sec)
```

---

## 8. Display name of those managers names whose salary is more than average salary of company.

**SQL Query:**
```sql
SELECT ENAME
    FROM EMPLOYEE
    WHERE JOB = 'MANAGER'
    AND SAL > (SELECT AVG(SAL) FROM EMPLOYEE);
```

**Output:**
```
+-------+
| ENAME |
+-------+
| JONES |
+-------+
1 row in set (0.000 sec)
```

---

## 9. Display those managers name whose salary is more than an average salary of his employees.

**SQL Query:**
```sql
SELECT M.ENAME
    FROM EMPLOYEE M
    WHERE M.JOB = 'MANAGER'
    AND M.SAL > (
        SELECT AVG(E.SAL)
        FROM EMPLOYEE E
        WHERE E.MGR = M.EMPNO
    );
```

**Output:**
```
Empty set (0.001 sec)
```

---

## 10. Display employee name, sal, comm and net pay for those employees whose net pay are greater than or equal to any other employee salary of the company.

**SQL Query:**
```sql
SELECT ENAME, SAL, COMM, (SAL + IFNULL(COMM,0)) AS NET_PAY
    FROM EMPLOYEE
    WHERE (SAL + IFNULL(COMM,0)) >= ANY (
        SELECT SAL FROM EMPLOYEE
    );
```

**Output:**
```
+-------+---------+------+---------+
| ENAME | SAL     | COMM | NET_PAY |
+-------+---------+------+---------+
| SMITH |  800.00 | NULL |  800.00 |
| JONES | 2975.00 | NULL | 2975.00 |
| CLARK | 2450.00 | NULL | 2450.00 |
| SCOTT | 3000.00 | NULL | 3000.00 |
| KING  | 5000.00 | NULL | 5000.00 |
| ADAMS | 1100.00 | NULL | 1100.00 |
| FORD  | 3000.00 | NULL | 3000.00 |
+-------+---------+------+---------+
7 rows in set (0.001 sec)
```
