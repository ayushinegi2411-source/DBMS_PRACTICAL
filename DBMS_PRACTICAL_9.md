# DBMS Practical – Assignment 9 (Subqueries)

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

## 1. Display the name of emp name who earns highest salary.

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

## 2. Display the employee number and name of employee working as clerk and earning highest salary among clerks.

**SQL Query:**
```sql
SELECT EMPNO, ENAME
    FROM EMPLOYEE
    WHERE JOB = 'CLERK'
    AND SAL = (SELECT MAX(SAL) FROM EMPLOYEE WHERE JOB = 'CLERK');
```

**Output:**
```
+-------+--------+
| EMPNO | ENAME  |
+-------+--------+
|  7934 | MILLER |
+-------+--------+
1 row in set (0.000 sec)
```

---

## 3. Display the names of the salesman who earns a salary more than the highest salary of any clerk.

**SQL Query:**
```sql
SELECT ENAME
    FROM EMPLOYEE
    WHERE JOB = 'SALESMAN'
    AND SAL > (SELECT MAX(SAL) FROM EMPLOYEE WHERE JOB = 'CLERK');
```

**Output:**
```
+--------+
| ENAME  |
+--------+
| ALLEN  |
| TURNER |
+--------+
2 rows in set (0.001 sec)
```

---

## 4. Display the names of clerks who earn salary more than that of james of that of sal lesser than that of scott.

**SQL Query:**
```sql
SELECT ENAME
    FROM EMPLOYEE
    WHERE JOB = 'CLERK'
    AND SAL > (SELECT SAL FROM EMPLOYEE WHERE ENAME = 'JAMES')
    AND SAL < (SELECT SAL FROM EMPLOYEE WHERE ENAME = 'SCOTT');
```

**Output:**
```
+--------+
| ENAME  |
+--------+
| ADAMS  |
| MILLER |
+--------+
2 rows in set (0.001 sec)
```

---

## 5. Display the names of employees who earn a sal more than that of james or that of salary greater than that of scott.

**SQL Query:**
```sql
SELECT ENAME
    FROM EMPLOYEE
    WHERE SAL > (SELECT SAL FROM EMPLOYEE WHERE ENAME = 'JAMES')
    OR SAL > (SELECT SAL FROM EMPLOYEE WHERE ENAME = 'SCOTT');
```

**Output:**
```
+--------+
| ENAME  |
+--------+
| ALLEN  |
| WARD   |
| JONES  |
| MARTIN |
| BLAKE  |
| CLARK  |
| SCOTT  |
| KING   |
| TURNER |
| ADAMS  |
| FORD   |
| MILLER |
+--------+
12 rows in set (0.000 sec)
```

---

## 6. Display the names of the employees who earn highest salary in their respective departments.

**SQL Query:**
```sql
SELECT ENAME, DEPTNO, SAL
    FROM EMPLOYEE E
    WHERE SAL = (
        SELECT MAX(SAL)
        FROM EMPLOYEE
        WHERE DEPTNO = E.DEPTNO
    );
```

**Output:**
```
+--------+--------+---------+
| ENAME  | DEPTNO | SAL     |
+--------+--------+---------+
| BLAKE  |     30 | 2850.00 |
| SCOTT  |     40 | 3000.00 |
| KING   |     20 | 5000.00 |
| MILLER |     10 | 1300.00 |
+--------+--------+---------+
4 rows in set (0.001 sec)
```

---

## 7. Display the names of employees who earn highest salaries in their respective job groups.

**SQL Query:**
```sql
SELECT ENAME, JOB, SAL
    FROM EMPLOYEE E
    WHERE SAL = (
        SELECT MAX(SAL)
        FROM EMPLOYEE
        WHERE JOB = E.JOB
    );
```

**Output:**
```
+--------+-----------+---------+
| ENAME  | JOB       | SAL     |
+--------+-----------+---------+
| ALLEN  | SALESMAN  | 1600.00 |
| JONES  | MANAGER   | 2975.00 |
| SCOTT  | ANALYST   | 3000.00 |
| KING   | PRESIDENT | 5000.00 |
| FORD   | ANALYST   | 3000.00 |
| MILLER | CLERK     | 1300.00 |
+--------+-----------+---------+
6 rows in set (0.001 sec)
```

---

## 8. Display the employee names who are working in accounting dept.

**SQL Query:**
```sql
SELECT ENAME
    FROM EMPLOYEE
    WHERE DEPTNO = (
        SELECT DEPTNO
        FROM DEPARTMENT
        WHERE DNAME = 'ACCOUNTING'
    );
```

**Output:**
```
+-------+
| ENAME |
+-------+
| SMITH |
| JONES |
| CLARK |
| KING  |
| ADAMS |
| FORD  |
+-------+
6 rows in set (0.001 sec)
```

---

## 9. Display the employee names who are working in chicago.

**SQL Query:**
```sql
SELECT ENAME
    FROM EMPLOYEE
    WHERE DEPTNO = (
        SELECT DEPTNO
        FROM DEPARTMENT
        WHERE LOC = 'CHICAGO'
    );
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
6 rows in set (0.001 sec)
```

---

## 10. Display the job groups having total salary greater than the maximum salary for managers.

**SQL Query:**
```sql
SELECT JOB, SUM(SAL) AS TOTAL_SAL
    FROM EMPLOYEE
    GROUP BY JOB
    HAVING SUM(SAL) > (
        SELECT MAX(SAL)
        FROM EMPLOYEE
        WHERE JOB = 'MANAGER'
    );
```

**Output:**
```
+-----------+-----------+
| JOB       | TOTAL_SAL |
+-----------+-----------+
| ANALYST   |   6000.00 |
| CLERK     |   4150.00 |
| MANAGER   |   8275.00 |
| PRESIDENT |   5000.00 |
| SALESMAN  |   5600.00 |
+-----------+-----------+
5 rows in set (0.001 sec)
```
