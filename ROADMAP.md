# Conversion Roadmap

While OracleToSpark handles the majority of straightforward dialect differences, there are complex structural patterns that are currently unsupported. The following are planned for future iterations or require a full Abstract Syntax Tree (AST) parser:

1. **PIVOT and UNPIVOT:** Translating Oracle's specific `PIVOT` syntax into Databricks SQL equivalent, handling dynamic column generation.
2. **MERGE INTO advanced matching:** Mapping Oracle's specific `MERGE` syntax (e.g., specific `DELETE` conditions inside `MERGE`) to Delta Lake's `MERGE INTO`.
3. **Analytic/Windowing Functions with KEEP:** Translating `DENSE_RANK() FIRST KEEP (DENSE_RANK LAST ORDER BY ...)` to standard window functions.
4. **LISTAGG to array_join/collect_list:** Handling the `WITHIN GROUP (ORDER BY ...)` clause of `LISTAGG`.
5. **JSON_TABLE and JSON_VALUE:** Converting Oracle JSON path expressions to Spark's `get_json_object` or `from_json`.
6. **MATCH_RECOGNIZE:** Finding standard SQL equivalents or PySpark workarounds for Oracle's row pattern matching.
7. **Ref Cursors:** Handling the conversion of Oracle `SYS_REFCURSOR` into Spark DataFrame returns.
8. **Materialized Views:** Translating `CREATE MATERIALIZED VIEW` statements with fast refresh into Databricks Delta Live Tables (DLT) equivalents.
