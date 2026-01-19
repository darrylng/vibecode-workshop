# Database Details

## ClickHouse Table Schema
```sql
CREATE TABLE sessions (
  session_id String,
  user_id String,
  session_start DateTime,
  session_end DateTime,
  is_bot UInt8,
  event_count UInt32,
  duration_sec UInt32,
  origin String,
  destination String,
  travel_kinds Array(String)
) ENGINE = ReplacingMergeTree(session_end)
ORDER BY session_id;
```
