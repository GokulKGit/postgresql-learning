# SQL Queries Quick Reference

## Basic Query Structure

```sql
SELECT column1, column2, ...
FROM table_name
WHERE condition
GROUP BY column1, column2, ...
HAVING condition
ORDER BY column1, column2, ...
LIMIT number;
```

## Data Types in PostgreSQL

### Numeric Types

- `SMALLINT` - 2 bytes, -32,768 to 32,767
- `INTEGER` - 4 bytes, -2,147,483,648 to 2,147,483,647
- `BIGINT` - 8 bytes, large range integers
- `DECIMAL(precision, scale)` - exact numeric
- `NUMERIC(precision, scale)` - exact numeric
- `REAL` - 4 bytes floating point
- `DOUBLE PRECISION` - 8 bytes floating point

### Character Types

- `CHAR(n)` - fixed-length character string
- `VARCHAR(n)` - variable-length character string
- `TEXT` - variable-length character string (unlimited)

### Date/Time Types

- `DATE` - date (year, month, day)
- `TIME` - time of day
- `TIMESTAMP` - date and time
- `TIMESTAMPTZ` - timestamp with timezone
- `INTERVAL` - time interval

### Boolean Type

- `BOOLEAN` - true/false/null

### JSON Types

- `JSON` - JSON data
- `JSONB` - Binary JSON (more efficient)

## Common SQL Operations

### CREATE TABLE

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE
);
```

### INSERT Data

```sql
-- Single insert
INSERT INTO users (username, email)
VALUES ('john_doe', 'john@example.com');

-- Multiple insert
INSERT INTO users (username, email)
VALUES
    ('jane_smith', 'jane@example.com'),
    ('bob_wilson', 'bob@example.com');
```

### SELECT Queries

```sql
-- Basic select
SELECT * FROM users;

-- Select with conditions
SELECT username, email
FROM users
WHERE is_active = TRUE;

-- Select with ordering
SELECT * FROM users
ORDER BY created_at DESC;

-- Select with grouping
SELECT is_active, COUNT(*)
FROM users
GROUP BY is_active;
```

### UPDATE Data

```sql
UPDATE users
SET email = 'newemail@example.com'
WHERE username = 'john_doe';
```

### DELETE Data

```sql
DELETE FROM users
WHERE is_active = FALSE;
```

## JOIN Operations

### INNER JOIN

```sql
SELECT u.username, p.title
FROM users u
INNER JOIN posts p ON u.id = p.user_id;
```

### LEFT JOIN

```sql
SELECT u.username, p.title
FROM users u
LEFT JOIN posts p ON u.id = p.user_id;
```

### Aggregate Functions

- `COUNT()` - count rows
- `SUM()` - sum values
- `AVG()` - average value
- `MIN()` - minimum value
- `MAX()` - maximum value

### Window Functions

```sql
SELECT username,
       created_at,
       ROW_NUMBER() OVER (ORDER BY created_at) as row_num,
       RANK() OVER (ORDER BY created_at) as rank
FROM users;
```

## Indexes

```sql
-- Create index
CREATE INDEX idx_username ON users(username);

-- Create unique index
CREATE UNIQUE INDEX idx_email ON users(email);

-- Create composite index
CREATE INDEX idx_name_email ON users(username, email);
```

## Common Table Expressions (CTEs)

```sql
WITH recent_users AS (
    SELECT * FROM users
    WHERE created_at > CURRENT_DATE - INTERVAL '30 days'
)
SELECT COUNT(*) FROM recent_users;
```
