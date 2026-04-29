# DBMS Practical – Assignment 8 (Joins)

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

## 1. Display all employees with their dept name.

**SQL Query:**
```sql
SELECT E.ENAME, D.DNAME
    FROM EMPLOYEE E
    JOIN DEPARTMENT D
    ON E.DEPTNO = D.DEPTNO;
```

**Output:**
```
+-------+------------+
| ENAME | DNAME      |
+-------+------------+
| SMITH | ACCOUNTING |
| JONES | ACCOUNTING |
| CLARK | ACCOUNTING |
| SCOTT | OPERATIONS |
| KING  | ACCOUNTING |
| ADAMS | ACCOUNTING |
| FORD  | ACCOUNTING |
+-------+------------+
7 rows in set (0.002 sec)
```

---

## 2. Display those employees whose manager name is jones, and also display their manager name.

**SQL Query:**
```sql
SELECT E.ENAME AS EMPLOYEE, M.ENAME AS MANAGER
    FROM EMPLOYEE E
    JOIN EMPLOYEE M
    ON E.MGR = M.EMPNO
    WHERE M.ENAME = 'JONES';
```

**Output:**
```
+----------+---------+
| EMPLOYEE | MANAGER |
+----------+---------+
| SCOTT    | JONES   |
| FORD     | JONES   |
+----------+---------+
2 rows in set (0.001 sec)
```

---

## 3. Display employee name, his job, his dept name, his manager name, his grade and make out of an under department wise.

**SQL Query:**
```sql
SELECT E.ENAME, E.JOB, D.DNAME,
        M.ENAME AS MANAGER,
        S.GRADE
    FROM EMPLOYEE E
    JOIN DEPARTMENT D ON E.DEPTNO = D.DEPTNO
    LEFT JOIN EMPLOYEE M ON E.MGR = M.EMPNO
    JOIN SALGRADE S ON E.SAL BETWEEN S.LOSAL AND S.HISAL
    ORDER BY D.DNAME;
```

**Output:**
```
+-------+-----------+------------+---------+-------+
| ENAME | JOB       | DNAME      | MANAGER | GRADE |
+-------+-----------+------------+---------+-------+
| ADAMS | CLERK     | ACCOUNTING | SCOTT   |     1 |
| JONES | MANAGER   | ACCOUNTING | KING    |     4 |
| FORD  | ANALYST   | ACCOUNTING | JONES   |     4 |
| CLARK | MANAGER   | ACCOUNTING | KING    |     4 |
| KING  | PRESIDENT | ACCOUNTING | NULL    |     5 |
| SMITH | CLERK     | ACCOUNTING | FORD    |     1 |
| SCOTT | ANALYST   | OPERATIONS | JONES   |     4 |
+-------+-----------+------------+---------+-------+
7 rows in set (0.002 sec)
```

---

## 4. List out all the employees name, job, and salary grade and department name for everyone in the company except 'clerk'. Sort on salary display the highest salary.

**SQL Query:**
```sql
SELECT E.ENAME, E.JOB, E.SAL, D.DNAME, S.GRADE
    FROM EMPLOYEE E
    JOIN DEPARTMENT D ON E.DEPTNO = D.DEPTNO
    JOIN SALGRADE S ON E.SAL BETWEEN S.LOSAL AND S.HISAL
    WHERE E.JOB <> 'CLERK'
    ORDER BY E.SAL DESC;
```

**Output:**
```
+-------+-----------+---------+------------+-------+
| ENAME | JOB       | SAL     | DNAME      | GRADE |
+-------+-----------+---------+------------+-------+
| KING  | PRESIDENT | 5000.00 | ACCOUNTING |     5 |
| FORD  | ANALYST   | 3000.00 | ACCOUNTING |     4 |
| SCOTT | ANALYST   | 3000.00 | OPERATIONS |     4 |
| JONES | MANAGER   | 2975.00 | ACCOUNTING |     4 |
| CLARK | MANAGER   | 2450.00 | ACCOUNTING |     4 |
+-------+-----------+---------+------------+-------+
5 rows in set (0.001 sec)
```

---

## 5. Display employee name, his job and his manager. Display also employees who are without manager.

**SQL Query:**
```sql
SELECT E.ENAME, E.JOB,
        IFNULL(M.ENAME, 'NO MANAGER') AS MANAGER
    FROM EMPLOYEE E
    LEFT JOIN EMPLOYEE M
    ON E.MGR = M.EMPNO;
```

**Output:**
```
+-------+-----------+------------+
| ENAME | JOB       | MANAGER    |
+-------+-----------+------------+
| SMITH | CLERK     | FORD       |
| JONES | MANAGER   | KING       |
| CLARK | MANAGER   | KING       |
| SCOTT | ANALYST   | JONES      |
| KING  | PRESIDENT | NO MANAGER |
| ADAMS | CLERK     | SCOTT      |
| FORD  | ANALYST   | JONES      |
+-------+-----------+------------+
7 rows in set (0.000 sec)
```

---

## 6. List the employee name, job, annual salary, deptno, dept name and grade who earn 36000 a year or who are not clerks.

**SQL Query:**
```sql
SELECT E.ENAME, E.JOB, (E.SAL*12) AS ANNUAL_SAL,
        E.DEPTNO, D.DNAME, S.GRADE
    FROM EMPLOYEE E
    JOIN DEPARTMENT D ON E.DEPTNO = D.DEPTNO
    JOIN SALGRADE S ON E.SAL BETWEEN S.LOSAL AND S.HISAL
    WHERE (E.SAL*12) = 36000
    OR E.JOB <> 'CLERK';
```

**Output:**
```
+-------+-----------+------------+--------+------------+-------+
| ENAME | JOB       | ANNUAL_SAL | DEPTNO | DNAME      | GRADE |
+-------+-----------+------------+--------+------------+-------+
| JONES | MANAGER   |   35700.00 |     20 | ACCOUNTING |     4 |
| CLARK | MANAGER   |   29400.00 |     20 | ACCOUNTING |     4 |
| SCOTT | ANALYST   |   36000.00 |     40 | OPERATIONS |     4 |
| KING  | PRESIDENT |   60000.00 |     20 | ACCOUNTING |     5 |
| FORD  | ANALYST   |   36000.00 |     20 | ACCOUNTING |     4 |
+-------+-----------+------------+--------+------------+-------+
5 rows in set (0.000 sec)
```

---

## 7. List ename, job, annual sal, deptno, dname and grade who earn 30000 per year and who are not clerks.

**SQL Query:**
```sql
SELECT E.ENAME, E.JOB, (E.SAL*12) AS ANNUAL_SAL,
        E.DEPTNO, D.DNAME, S.GRADE
    FROM EMPLOYEE E
    JOIN DEPARTMENT D ON E.DEPTNO = D.DEPTNO
    JOIN SALGRADE S ON E.SAL BETWEEN S.LOSAL AND S.HISAL
    WHERE (E.SAL*12) = 30000
    AND E.JOB <> 'CLERK';
```

**Output:**
```
Empty set (0.001 sec)
```

---

## 8. List out all employees by name and number along with their manager's name and number also display 'no manager' who has no manager.

**SQL Query:**
```sql
SELECT E.ENAME, E.EMPNO,
        IFNULL(M.ENAME, 'NO MANAGER') AS MANAGER_NAME,
        M.EMPNO AS MANAGER_NO
    FROM EMPLOYEE E
    LEFT JOIN EMPLOYEE M
    ON E.MGR = M.EMPNO;
```

**Output:**
```
+-------+-------+--------------+------------+
| ENAME | EMPNO | MANAGER_NAME | MANAGER_NO |
+-------+-------+--------------+------------+
| SMITH |  7369 | FORD         |       7902 |
| JONES |  7566 | KING         |       7839 |
| CLARK |  7782 | KING         |       7839 |
| SCOTT |  7788 | JONES        |       7566 |
| KING  |  7839 | NO MANAGER   |       NULL |
| ADAMS |  7876 | SCOTT        |       7788 |
| FORD  |  7902 | JONES        |       7566 |
+-------+-------+--------------+------------+
7 rows in set (0.001 sec)
```

---

## 9. Select dept name, dept no and sum of sal.

**SQL Query:**
```sql
SELECT D.DNAME, D.DEPTNO, SUM(E.SAL) AS TOTAL_SALARY
    FROM EMPLOYEE E
    JOIN DEPARTMENT D ON E.DEPTNO = D.DEPTNO
    GROUP BY D.DNAME, D.DEPTNO;
```

**Output:**
```
+------------+--------+--------------+
| DNAME      | DEPTNO | TOTAL_SALARY |
+------------+--------+--------------+
| ACCOUNTING |     20 |     15325.00 |
| OPERATIONS |     40 |      3000.00 |
+------------+--------+--------------+
2 rows in set (0.001 sec)
```

---

## 10. Display employee number, name and location of the department in which he is working.

**SQL Query:**
```sql
SELECT E.EMPNO, E.ENAME, D.LOC
    FROM EMPLOYEE E
    JOIN DEPARTMENT D ON E.DEPTNO = D.DEPTNO;
```

**Output:**
```
+-------+-------+--------+
| EMPNO | ENAME | LOC    |
+-------+-------+--------+
|  7369 | SMITH | DALLAS |
|  7566 | JONES | DALLAS |
|  7782 | CLARK | DALLAS |
|  7788 | SCOTT | BOSTON |
|  7839 | KING  | DALLAS |
|  7876 | ADAMS | DALLAS |
|  7902 | FORD  | DALLAS |
+-------+-------+--------+
7 rows in set (0.000 sec)
```

---

## 11. Display employee name and department name for each employee.

**SQL Query:**
```sql
SELECT E.ENAME, D.DNAME
    FROM EMPLOYEE E
    JOIN DEPARTMENT D
    ON E.DEPTNO = D.DEPTNO;
```

**Output:**
```
+-------+------------+
| ENAME | DNAME      |
+-------+------------+
| SMITH | ACCOUNTING |
| JONES | ACCOUNTING |
| CLARK | ACCOUNTING |
| SCOTT | OPERATIONS |
| KING  | ACCOUNTING |
| ADAMS | ACCOUNTING |
| FORD  | ACCOUNTING |
+-------+------------+
7 rows in set (0.001 sec)
```
