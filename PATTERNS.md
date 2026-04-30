# Supported Conversion Patterns

This table outlines every Oracle SQL pattern that the OracleToSpark engine currently parses and translates into Spark SQL syntax.

| Oracle Syntax | Spark SQL Equivalent | Notes |
| :--- | :--- | :--- |
| `SYSDATE` / `SYSTIMESTAMP` | `CURRENT_TIMESTAMP` | Direct replacement. |
| `NVL(x, y)` | `COALESCE(x, y)` | Identical behavior. |
| `NVL2(x, y, z)` | `IF(x IS NOT NULL, y, z)` | Spark's `IF` function mimics `NVL2` logic perfectly. |
| `DECODE(col, v1, r1, ..., def)` | `CASE WHEN col=v1 THEN r1 ... ELSE def END` | Parses arbitrary numbers of arguments and correctly assigns the `ELSE` fallback. |
| `TO_DATE(str, fmt)` | `TO_DATE(str, fmt)` | Retained, but issues a warning since Oracle format masks (`YYYY-MM-DD`) differ from Spark (`yyyy-MM-dd`). |
| `TO_CHAR(date, fmt)` | `DATE_FORMAT(date, fmt)` | Translates function call, but format strings must still be validated. |
| `TO_NUMBER(x)` | `CAST(x AS DECIMAL)` | Translates into a generic `DECIMAL` cast. |
| `TO_CLOB(x)` | `CAST(x AS STRING)` | Translates to unbounded Spark `STRING`. |
| `VARCHAR2(n)` | `STRING` | Drops the length constraint since Spark strings are unbounded. |
| `NUMBER(p, s)` | `DECIMAL(p, s)` | Preserves precision and scale. |
| `NUMBER(p)` | `DECIMAL(p)` | Preserves precision. |
| `NUMBER` | `BIGINT` | Bare `NUMBER` assumes a large integer. |
| `CLOB` | `STRING` | Translates directly. |
| `BLOB` | `BINARY` | Translates directly. |
| `DATE` (type definition) | `TIMESTAMP` | Converted to `TIMESTAMP` to preserve time components, which Oracle `DATE` includes but Spark `DATE` drops. |
| `FROM DUAL` | `FROM (SELECT 1)` | Replaces the Oracle dummy table. |
| `MINUS` | `EXCEPT` | Translates the set subtraction operator. |
| `SUBSTR(x, y, z)` | `SUBSTRING(x, y, z)` | Direct function rename; argument order matches. |
| `INSTR(str, sub)` | `LOCATE(sub, str)` | Function rename and argument order reversal. |
| `LENGTHB(x)` | `LENGTH(x)` | Converts byte-length to character-length. |
| `TRUNC(date)` | `DATE_TRUNC('day', date)` | Defaults to 'day' truncation for dates. |
| `TRUNC(number)` | `TRUNCATE(number, 0)` | Converts numerical truncation. |
| `MOD(x, y)` | `x % y` | Translates to the modulo operator. |
| `CEIL(x)` | `CEILING(x)` | Function rename. |
| `WHERE ROWNUM <= N` | `LIMIT N` | Removes `ROWNUM` from `WHERE` and appends `LIMIT` to the end of the query block. |
| `table.col = other.col(+)` | `LEFT/RIGHT JOIN` | Annotates Oracle outer join syntax to indicate necessary ANSI JOIN refactoring. |
| `CONNECT BY PRIOR` | `WITH RECURSIVE` CTE | Flags hierarchical queries and generates a recursive CTE template. |
| `ROWID`, `.NEXTVAL`, `.CURRVAL` | Unsupported / Warning | Generates actionable warnings for sequences and rowids. |
| `DBMS_OUTPUT.PUT_LINE` | Commented out | Warns developers to switch to `print()` or `display()` in Databricks notebooks. |
| `EXCEPTION / WHEN OTHERS` | Warning | Flags PL/SQL error handling blocks for rewrite. |
