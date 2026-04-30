# OracleToSpark.io

OracleToSpark is a browser-based developer tool that instantly converts Oracle PL/SQL syntax to Databricks Spark SQL. 

## The Problem
Oracle-to-Databricks migrations are notoriously slow because of dialect differences. Converting Oracle SQL (which is highly proprietary) into Spark SQL requires tedious manual translation of functions like `NVL`, `DECODE`, `ROWNUM`, and `SYSDATE`. This manual translation is error-prone and severely bottlenecks data engineering teams during a migration.

## How It Works
The entire conversion engine is a custom JavaScript parser running client-side. It takes raw Oracle SQL input and applies a series of regex-based structural transformations and function argument re-mappings to produce valid Spark SQL. 

### Why a Single-File Client-Side Tool?
I built this deliberately as a single HTML/JS file without a backend.
**Trade-offs accepted:**
* **Pros:** Zero server costs, instant deployment via Vercel, blazing-fast execution (no network latency), and total data privacy (proprietary SQL queries never leave the user's browser).
* **Cons:** Limited to syntax-level translations. It cannot validate against a live database schema or handle deeply nested, multi-statement PL/SQL procedural logic (which requires a full Abstract Syntax Tree parser).

## 5 Most Common Conversions
| Oracle Syntax | Spark SQL Equivalent | Reason |
| --- | --- | --- |
| `SYSDATE` | `CURRENT_TIMESTAMP` | Spark natively uses `CURRENT_TIMESTAMP` for current server time. |
| `NVL(col, 0)` | `COALESCE(col, 0)` | `NVL` is Oracle specific; `COALESCE` is ANSI standard supported by Spark. |
| `WHERE ROWNUM <= 10` | `LIMIT 10` | Spark does not support `ROWNUM` pseudocolumns; limits are applied at the end of the query. |
| `DECODE(col, 1, 'A', 'B')` | `CASE WHEN col=1 THEN 'A' ELSE 'B' END` | Spark lacks `DECODE`; we transpile it to a standard `CASE` statement. |
| `INSTR(str, sub)` | `LOCATE(sub, str)` | Spark's `LOCATE` uses the exact opposite argument order from Oracle's `INSTR`. |

## Live Demo
Try the tool live at: [oracletospark.io](https://oracletospark.io/)
