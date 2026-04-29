# DBMS Practical – Assignment 12 (Advanced Subqueries & DML)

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

## 1. Display those employees whose salary is less than his manager but more than salary of any other managers.

**SQL Query:**
```sql
SELECT E.ENAME
    FROM EMPLOYEE E
    JOIN EMPLOYEE M ON E.MGR = M.EMPNO
    WHERE E.SAL < M.SAL
    AND E.SAL > ANY (
        SELECT SAL FROM EMPLOYEE WHERE JOB = 'MANAGER'
    );
```

**Output:**
```
+-------+
| ENAME |
+-------+
| JONES |
+-------+
1 row in set (0.001 sec)
```

---

## 2. Find out the number of employees whose salary is greater than their manager salary.

**SQL Query:**
```sql
SELECT COUNT(*)
    FROM EMPLOYEE E
    JOIN EMPLOYEE M ON E.MGR = M.EMPNO
    WHERE E.SAL > M.SAL;
```

**Output:**
```
+----------+
| COUNT(*) |
+----------+
|        2 |
+----------+
1 row in set (0.000 sec)
```

---

## 3. Display those managers who are not working under president but they are working under any other manager.

**SQL Query:**
```sql
SELECT ENAME
    FROM EMPLOYEE
    WHERE JOB = 'MANAGER'
    AND MGR <> (
        SELECT EMPNO FROM EMPLOYEE WHERE JOB = 'PRESIDENT'
    );
```

**Output:**
```
Empty set (0.001 sec)
```

---

## 4. Delete those department where no employee working.

**SQL Query:**
```sql
DELETE FROM DEPARTMENT
    WHERE DEPTNO NOT IN (
        SELECT DISTINCT DEPTNO FROM EMPLOYEE
    );
```

**Output:**
```
Query OK, 2 rows affected (0.004 sec)
```

---

## 5. Delete those records from emp table whose deptno not available in dept table.

**SQL Query:**
```sql
DELETE FROM EMPLOYEE
    WHERE DEPTNO NOT IN (
        SELECT DEPTNO FROM DEPARTMENT
    );
```

**Output:**
```
Query OK, 0 rows affected (0.001 sec)
```

---

## 6. Display those earners whose salary is out of the grade available in sal grade table.

**SQL Query:**
```sql
SELECT ENAME, SAL
    FROM EMPLOYEE
    WHERE SAL NOT BETWEEN 700 AND 9999;
```

**Output:**
```
Empty set (0.001 sec)
```

---

## 7. Display employee name, sal, comm. And whose net pay is greater than any other in the company.

**SQL Query:**
```sql
SELECT ENAME, SAL, COMM, (SAL + IFNULL(COMM,0)) AS NET_PAY
    FROM EMPLOYEE
    WHERE (SAL + IFNULL(COMM,0)) > ALL (
        SELECT (SAL + IFNULL(COMM,0)) FROM EMPLOYEE
    );
```

**Output:**
```
Empty set (0.000 sec)
```

---

## 8. Display those employees who are working in sales or research.

**SQL Query:**
```sql
SELECT E.ENAME
    FROM EMPLOYEE E
    JOIN DEPARTMENT D ON E.DEPTNO = D.DEPTNO
    WHERE D.DNAME IN ('SALES', 'RESEARCH');
```

**Output:**
```
Empty set (0.000 sec)
```

---

## 9. Display the grade of jones.

**SQL Query:**
```sql
SELECT S.GRADE
    FROM EMPLOYEE E
    JOIN SALGRADE S
    ON E.SAL BETWEEN S.LOSAL AND S.HISAL
    WHERE E.ENAME = 'JONES';
```

**Output:**
```
+-------+
| GRADE |
+-------+
|     4 |
+-------+
1 row in set (0.000 sec)
```

---

## 10. Display the department name the no of characters of which is equal to no of employees in any other department.

**SQL Query:**
```sql
SELECT D.DNAME
    FROM DEPARTMENT D
    WHERE LENGTH(D.DNAME) IN (
        SELECT COUNT(*)
        FROM EMPLOYEE
        GROUP BY DEPTNO
    );
```

**Output:**
```
Empty set (0.001 sec)
```
