# Reading EXPLAIN ANALYZE

## Usage
```sql
EXPLAIN ANALYZE SELECT * FROM orders WHERE user_id = 42;
```

## Key Metrics
- **actual time** — real execution time in ms
- **rows** — estimated vs actual (big gap = stale stats)
- **loops** — how many times node executed

## Node Types

| Node | Meaning | When to Worry |
|---|---|---|
| Seq Scan | Full table scan | On large tables |
| Index Scan | Uses index | Generally good |
| Index Only Scan | Index only | Best case |
| Nested Loop | Row-by-row join | Bad on large tables |
| Sort | Sorting | Needs work_mem |

## Warning Signs
```
Seq Scan on large_table  → missing index
rows=1 actual rows=50000 → run ANALYZE
Sort spilling to disk    → increase work_mem
```

## Useful Queries
```sql
-- Update stats
ANALYZE tablename;

-- Slow queries (needs pg_stat_statements)
SELECT query, mean_exec_time, calls
FROM pg_stat_statements
ORDER BY mean_exec_time DESC LIMIT 10;

-- Kill slow query
SELECT pg_cancel_backend(pid) FROM pg_stat_activity
WHERE query_start < NOW() - INTERVAL '5 minutes';
```
