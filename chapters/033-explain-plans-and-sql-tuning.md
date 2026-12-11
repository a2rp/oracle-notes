# 33. Explain plans and SQL tuning

A query execution plan describes operations Oracle may use, such as table access, index access, joins, and sorts. The optimizer estimates a plan using SQL text, statistics, constraints, and environment. An explained plan is an estimate; the actual cursor plan and runtime statistics provide evidence about what happened for a particular execution.

In SQL Developer you can use the explain-plan feature. In SQL*Plus-style environments, `EXPLAIN PLAN FOR ...` stores an estimated plan, and `DBMS_XPLAN.DISPLAY` can display it. Where permitted, `DBMS_XPLAN.DISPLAY_CURSOR` can show a cursor plan and available runtime statistics. Access and instrumentation settings vary by environment.

Tune in a deliberate order:

1. Confirm the query returns the right rows.
2. Measure with representative bind values and data volume.
3. Inspect the plan, row estimates, and actual row counts when available.
4. Check predicates, joins, statistics, indexes, and unnecessary conversions.
5. Change one thing, measure again, and keep the change only if it helps without breaking correctness.

Do not force an index because an index scan sounds faster. A full scan may be more efficient when most rows are needed. Avoid premature hints; hints can become stale as data changes. Query tuning is a measured process, not a formatting contest.

## Practice

1. **Exercise:** Which should you inspect: a query result or an execution plan? Why?
2. **Challenge:** What is one reason an estimated row count might differ from actual rows?

### Answers

1. Both. The result verifies correctness; the plan helps explain how Oracle obtains it and where cost may arise.
2. Statistics may be stale or data may be skewed; bind values can also produce different selectivity.

### Further reading

- [Oracle Database SQL Tuning Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/tgsql/)
- [Oracle DBMS_XPLAN reference](https://docs.oracle.com/en/database/oracle/oracle-database/23/arpls/DBMS_XPLAN.html)
