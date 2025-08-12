# PostgreSQL Performance Optimization Guide

## 1. Query Performance Analysis

### Using EXPLAIN and EXPLAIN ANALYZE

#### EXPLAIN - Shows Query Plan

```sql
EXPLAIN SELECT * FROM users WHERE email = 'john@example.com';
```

#### EXPLAIN ANALYZE - Shows Actual Execution

```sql
EXPLAIN ANALYZE SELECT u.username, p.title
FROM users u
JOIN posts p ON u.id = p.user_id
WHERE u.created_at > '2024-01-01';
```

#### Understanding EXPLAIN Output

- **Seq Scan**: Sequential scan (bad for large tables)
- **Index Scan**: Using an index (good)
- **Index Only Scan**: Using covering index (best)
- **Nested Loop**: Join method for small datasets
- **Hash Join**: Join method for medium datasets
- **Merge Join**: Join method for large sorted datasets

### Query Performance Metrics

- **Cost**: Estimated query cost
- **Rows**: Estimated number of rows
- **Width**: Average row width in bytes
- **Actual Time**: Real execution time
- **Actual Rows**: Actual number of rows processed

## 2. Index Optimization Strategies

### B-Tree Indexes (Default)

```sql
-- Single column index
CREATE INDEX idx_users_email ON users(email);

-- Composite index (order matters!)
CREATE INDEX idx_orders_user_date ON orders(user_id, created_at);

-- Covering index (includes extra columns)
CREATE INDEX idx_users_email_covering ON users(email) INCLUDE (username, created_at);
```

### Hash Indexes

```sql
-- Only for equality comparisons
CREATE INDEX idx_users_id_hash ON users USING HASH(id);
```

### GIN Indexes (for arrays, JSONB, full-text search)

```sql
-- For JSONB columns
CREATE INDEX idx_users_metadata ON users USING GIN(metadata);

-- For array columns
CREATE INDEX idx_posts_tags ON posts USING GIN(tags);

-- For full-text search
CREATE INDEX idx_posts_content_fts ON posts USING GIN(to_tsvector('english', content));
```

### GiST Indexes (for geometric data, full-text search)

```sql
-- For geometric data
CREATE INDEX idx_locations_point ON locations USING GIST(coordinates);

-- For full-text search
CREATE INDEX idx_documents_content ON documents USING GIST(to_tsvector('english', content));
```

### Partial Indexes

```sql
-- Index only active users
CREATE INDEX idx_active_users ON users(username) WHERE is_active = TRUE;

-- Index only recent orders
CREATE INDEX idx_recent_orders ON orders(created_at)
WHERE created_at > CURRENT_DATE - INTERVAL '30 days';
```

### Expression Indexes

```sql
-- Index on computed values
CREATE INDEX idx_users_lower_email ON users(LOWER(email));

-- Index on function results
CREATE INDEX idx_orders_year ON orders(EXTRACT(YEAR FROM created_at));
```

## 3. Query Optimization Techniques

### WHERE Clause Optimization

```sql
-- Use indexes effectively
SELECT * FROM users WHERE email = 'john@example.com';  -- Uses index on email

-- Avoid functions in WHERE clause
-- Bad
SELECT * FROM users WHERE UPPER(email) = 'JOHN@EXAMPLE.COM';
-- Good
SELECT * FROM users WHERE email = 'john@example.com';

-- Use LIMIT for large result sets
SELECT * FROM users ORDER BY created_at DESC LIMIT 10;
```

### JOIN Optimization

```sql
-- Join on indexed columns
SELECT u.username, p.title
FROM users u
JOIN posts p ON u.id = p.user_id  -- Both columns should be indexed
WHERE u.is_active = TRUE;

-- Use appropriate join types
-- INNER JOIN when you need matching records from both tables
-- LEFT JOIN when you need all records from left table
-- EXISTS instead of IN for subqueries
SELECT * FROM users u
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id);
```

### Subquery Optimization

```sql
-- Use EXISTS instead of IN with subqueries
-- Bad
SELECT * FROM users WHERE id IN (SELECT user_id FROM orders);
-- Good
SELECT * FROM users u WHERE EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id);

-- Use window functions instead of correlated subqueries
-- Bad
SELECT username,
       (SELECT COUNT(*) FROM posts WHERE user_id = u.id) as post_count
FROM users u;
-- Good
SELECT u.username,
       COUNT(p.id) as post_count
FROM users u
LEFT JOIN posts p ON u.id = p.user_id
GROUP BY u.id, u.username;
```

## 4. Table Design for Performance

### Data Types Optimization

```sql
-- Use appropriate data types
CREATE TABLE optimized_table (
    id SERIAL PRIMARY KEY,
    status SMALLINT NOT NULL,           -- Instead of INTEGER for small ranges
    created_at TIMESTAMP NOT NULL,      -- Instead of VARCHAR for dates
    is_active BOOLEAN NOT NULL,         -- Instead of CHAR(1)
    metadata JSONB,                     -- Instead of TEXT for JSON data
    price DECIMAL(10,2)                 -- Instead of FLOAT for money
);
```

### Normalization vs. Denormalization

```sql
-- Normalized (good for write-heavy workloads)
CREATE TABLE orders (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE order_items (
    id SERIAL PRIMARY KEY,
    order_id INTEGER REFERENCES orders(id),
    product_id INTEGER REFERENCES products(id),
    quantity INTEGER,
    price DECIMAL(10,2)
);

-- Denormalized (good for read-heavy workloads)
CREATE TABLE order_summary (
    order_id INTEGER PRIMARY KEY,
    user_id INTEGER,
    total_amount DECIMAL(10,2),
    item_count INTEGER,
    created_at TIMESTAMP
);
```

### Partitioning

```sql
-- Range partitioning by date
CREATE TABLE sales (
    id SERIAL,
    sale_date DATE NOT NULL,
    amount DECIMAL(10,2),
    customer_id INTEGER
) PARTITION BY RANGE (sale_date);

-- Create partitions
CREATE TABLE sales_2024_q1 PARTITION OF sales
FOR VALUES FROM ('2024-01-01') TO ('2024-04-01');

CREATE TABLE sales_2024_q2 PARTITION OF sales
FOR VALUES FROM ('2024-04-01') TO ('2024-07-01');

-- Hash partitioning for even distribution
CREATE TABLE user_activity (
    id SERIAL,
    user_id INTEGER NOT NULL,
    activity_type VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) PARTITION BY HASH (user_id);

CREATE TABLE user_activity_0 PARTITION OF user_activity
FOR VALUES WITH (modulus 4, remainder 0);
```

## 5. Configuration Tuning

### Memory Settings

```sql
-- Check current settings
SHOW shared_buffers;
SHOW work_mem;
SHOW maintenance_work_mem;

-- Recommended settings (adjust based on available RAM)
-- In postgresql.conf:
-- shared_buffers = 256MB          # 25% of RAM
-- work_mem = 4MB                  # Per operation
-- maintenance_work_mem = 64MB     # For maintenance operations
-- effective_cache_size = 1GB      # OS cache estimate
```

### Connection Settings

```sql
-- Connection pooling settings
-- max_connections = 100           # Adjust based on application needs
-- shared_preload_libraries = 'pg_stat_statements'  # For query analysis
```

### Checkpoint and WAL Settings

```sql
-- Write-Ahead Logging optimization
-- wal_buffers = 16MB
-- checkpoint_completion_target = 0.7
-- checkpoint_timeout = 10min
```

## 6. Monitoring and Maintenance

### Query Statistics

```sql
-- Enable pg_stat_statements extension
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;

-- Find slow queries
SELECT query,
       calls,
       total_time,
       mean_time,
       rows
FROM pg_stat_statements
ORDER BY total_time DESC
LIMIT 10;

-- Find queries with high I/O
SELECT query,
       shared_blks_read,
       shared_blks_hit,
       shared_blks_hit::float / (shared_blks_read + shared_blks_hit) as hit_ratio
FROM pg_stat_statements
WHERE shared_blks_read > 0
ORDER BY shared_blks_read DESC;
```

### Index Usage Analysis

```sql
-- Check index usage
SELECT schemaname, tablename, indexname, idx_scan, idx_tup_read, idx_tup_fetch
FROM pg_stat_user_indexes
ORDER BY idx_scan DESC;

-- Find unused indexes
SELECT schemaname, tablename, indexname, idx_scan
FROM pg_stat_user_indexes
WHERE idx_scan = 0;

-- Check index size
SELECT indexname, pg_size_pretty(pg_relation_size(indexrelid)) as size
FROM pg_stat_user_indexes
ORDER BY pg_relation_size(indexrelid) DESC;
```

### Table Statistics

```sql
-- Update table statistics
ANALYZE;

-- Update statistics for specific table
ANALYZE users;

-- Check when statistics were last updated
SELECT schemaname, tablename, last_analyze, last_autoanalyze
FROM pg_stat_user_tables;
```

### Vacuum and Maintenance

```sql
-- Manual vacuum (reclaim space)
VACUUM users;

-- Vacuum with analyze (update statistics)
VACUUM ANALYZE users;

-- Full vacuum (locks table, reclaims more space)
VACUUM FULL users;

-- Check bloat in tables
SELECT schemaname, tablename,
       pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) as size,
       n_dead_tup, n_live_tup,
       round(n_dead_tup::float / (n_live_tup + n_dead_tup) * 100, 2) as dead_ratio
FROM pg_stat_user_tables
WHERE n_live_tup > 0
ORDER BY dead_ratio DESC;
```

## 7. Connection Pooling

### PgBouncer Configuration

```ini
# pgbouncer.ini
[databases]
myapp = host=localhost port=5432 dbname=myapp

[pgbouncer]
listen_port = 6432
listen_addr = localhost
auth_type = md5
auth_file = userlist.txt
pool_mode = transaction
max_client_conn = 100
default_pool_size = 20
```

### Application-Level Pooling

```python
# Example with SQLAlchemy
from sqlalchemy import create_engine
from sqlalchemy.pool import QueuePool

engine = create_engine(
    'postgresql://user:password@localhost/mydb',
    poolclass=QueuePool,
    pool_size=20,
    max_overflow=30,
    pool_pre_ping=True,
    pool_recycle=3600
)
```

## 8. Performance Testing

### Load Testing Queries

```sql
-- Generate test data
INSERT INTO users (username, email, created_at)
SELECT
    'user_' || generate_series,
    'user_' || generate_series || '@example.com',
    CURRENT_TIMESTAMP - (random() * INTERVAL '365 days')
FROM generate_series(1, 100000);

-- Test query performance
\timing on
SELECT COUNT(*) FROM users WHERE created_at > CURRENT_DATE - INTERVAL '30 days';
\timing off
```

### Benchmark Tools

- **pgbench**: Built-in PostgreSQL benchmarking tool
- **Apache JMeter**: Web application testing
- **Artillery**: Load testing toolkit

```bash
# pgbench example
pgbench -i -s 10 mydb                    # Initialize with scale factor 10
pgbench -c 10 -j 2 -t 1000 mydb         # 10 clients, 2 threads, 1000 transactions each
```
