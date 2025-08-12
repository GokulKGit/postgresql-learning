# Database Design Principles and Best Practices

## 1. Database Normalization

### First Normal Form (1NF)

- Each column contains atomic (indivisible) values
- Each column contains values of a single type
- Each column has a unique name
- The order in which data is stored doesn't matter

**Example:**

```sql
-- Bad (not 1NF)
CREATE TABLE students (
    id INTEGER,
    name VARCHAR(100),
    subjects TEXT  -- Contains multiple values: "Math, Science, English"
);

-- Good (1NF compliant)
CREATE TABLE students (
    id INTEGER PRIMARY KEY,
    name VARCHAR(100)
);

CREATE TABLE student_subjects (
    student_id INTEGER,
    subject VARCHAR(50),
    FOREIGN KEY (student_id) REFERENCES students(id)
);
```

### Second Normal Form (2NF)

- Must be in 1NF
- All non-key attributes are fully functionally dependent on the primary key
- No partial dependencies

**Example:**

```sql
-- Bad (not 2NF) - course_name depends only on course_id, not the full key
CREATE TABLE enrollments (
    student_id INTEGER,
    course_id INTEGER,
    course_name VARCHAR(100),  -- Partial dependency
    grade CHAR(1),
    PRIMARY KEY (student_id, course_id)
);

-- Good (2NF compliant)
CREATE TABLE courses (
    course_id INTEGER PRIMARY KEY,
    course_name VARCHAR(100)
);

CREATE TABLE enrollments (
    student_id INTEGER,
    course_id INTEGER,
    grade CHAR(1),
    PRIMARY KEY (student_id, course_id),
    FOREIGN KEY (course_id) REFERENCES courses(course_id)
);
```

### Third Normal Form (3NF)

- Must be in 2NF
- No transitive dependencies (non-key attributes depend only on the primary key)

**Example:**

```sql
-- Bad (not 3NF) - department_head depends on department, not employee_id
CREATE TABLE employees (
    employee_id INTEGER PRIMARY KEY,
    name VARCHAR(100),
    department VARCHAR(50),
    department_head VARCHAR(100)  -- Transitive dependency
);

-- Good (3NF compliant)
CREATE TABLE departments (
    department_id INTEGER PRIMARY KEY,
    department_name VARCHAR(50),
    department_head VARCHAR(100)
);

CREATE TABLE employees (
    employee_id INTEGER PRIMARY KEY,
    name VARCHAR(100),
    department_id INTEGER,
    FOREIGN KEY (department_id) REFERENCES departments(department_id)
);
```

## 2. Naming Conventions

### Table Names

- Use plural nouns: `users`, `orders`, `products`
- Use lowercase with underscores: `user_profiles`, `order_items`
- Be descriptive but concise

### Column Names

- Use lowercase with underscores: `first_name`, `created_at`
- Use descriptive names: `email_address` instead of `email`
- Avoid abbreviations unless commonly understood

### Primary Keys

- Use `id` for single-column primary keys
- Use `table_name_id` for foreign keys: `user_id`, `order_id`

### Indexes

- Prefix with `idx_`: `idx_username`, `idx_email`
- Include table name for clarity: `idx_users_email`

## 3. Data Integrity Constraints

### Primary Key Constraints

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,  -- Auto-incrementing primary key
    username VARCHAR(50) NOT NULL
);
```

### Foreign Key Constraints

```sql
CREATE TABLE orders (
    id SERIAL PRIMARY KEY,
    user_id INTEGER NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

### Unique Constraints

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL
);
```

### Check Constraints

```sql
CREATE TABLE products (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    price DECIMAL(10,2) CHECK (price > 0),
    stock_quantity INTEGER CHECK (stock_quantity >= 0)
);
```

### NOT NULL Constraints

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

## 4. Index Design Strategies

### Single Column Indexes

```sql
-- For frequently queried columns
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_orders_status ON orders(status);
```

### Composite Indexes

```sql
-- For queries with multiple WHERE conditions
CREATE INDEX idx_orders_user_status ON orders(user_id, status);
CREATE INDEX idx_products_category_price ON products(category_id, price);
```

### Partial Indexes

```sql
-- For filtering specific subsets
CREATE INDEX idx_active_users ON users(username) WHERE is_active = TRUE;
```

## 5. Schema Design Patterns

### One-to-Many Relationship

```sql
CREATE TABLE authors (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

CREATE TABLE books (
    id SERIAL PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    author_id INTEGER NOT NULL,
    FOREIGN KEY (author_id) REFERENCES authors(id)
);
```

### Many-to-Many Relationship

```sql
CREATE TABLE students (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

CREATE TABLE courses (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

CREATE TABLE enrollments (
    student_id INTEGER,
    course_id INTEGER,
    enrollment_date DATE NOT NULL,
    PRIMARY KEY (student_id, course_id),
    FOREIGN KEY (student_id) REFERENCES students(id),
    FOREIGN KEY (course_id) REFERENCES courses(id)
);
```

### Inheritance Pattern (Table Per Type)

```sql
-- Base table
CREATE TABLE contacts (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100),
    contact_type VARCHAR(20) NOT NULL CHECK (contact_type IN ('customer', 'supplier'))
);

-- Specific tables
CREATE TABLE customers (
    id INTEGER PRIMARY KEY,
    loyalty_points INTEGER DEFAULT 0,
    FOREIGN KEY (id) REFERENCES contacts(id)
);

CREATE TABLE suppliers (
    id INTEGER PRIMARY KEY,
    company_name VARCHAR(100),
    FOREIGN KEY (id) REFERENCES contacts(id)
);
```

## 6. Performance Considerations

### Denormalization When Appropriate

Sometimes breaking normalization rules can improve performance:

```sql
-- Store frequently accessed calculated values
CREATE TABLE order_summaries (
    order_id INTEGER PRIMARY KEY,
    total_amount DECIMAL(10,2),
    item_count INTEGER,
    last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (order_id) REFERENCES orders(id)
);
```

### Partitioning Large Tables

```sql
-- Partition by date range
CREATE TABLE sales (
    id SERIAL,
    sale_date DATE NOT NULL,
    amount DECIMAL(10,2),
    customer_id INTEGER
) PARTITION BY RANGE (sale_date);

CREATE TABLE sales_2024 PARTITION OF sales
FOR VALUES FROM ('2024-01-01') TO ('2025-01-01');
```

## 7. Common Anti-Patterns to Avoid

### 1. EAV (Entity-Attribute-Value) Pattern

```sql
-- Avoid this flexible but problematic design
CREATE TABLE entity_attributes (
    entity_id INTEGER,
    attribute_name VARCHAR(50),
    attribute_value TEXT
);

-- Prefer structured tables instead
CREATE TABLE products (
    id INTEGER PRIMARY KEY,
    name VARCHAR(100),
    price DECIMAL(10,2),
    category_id INTEGER
);
```

### 2. Storing Delimited Values

```sql
-- Avoid storing comma-separated values
CREATE TABLE bad_design (
    id INTEGER PRIMARY KEY,
    tags TEXT  -- "tag1,tag2,tag3"
);

-- Use proper many-to-many relationship
CREATE TABLE items (
    id INTEGER PRIMARY KEY,
    name VARCHAR(100)
);

CREATE TABLE tags (
    id INTEGER PRIMARY KEY,
    name VARCHAR(50)
);

CREATE TABLE item_tags (
    item_id INTEGER,
    tag_id INTEGER,
    PRIMARY KEY (item_id, tag_id)
);
```

### 3. Generic Foreign Keys

```sql
-- Avoid generic reference columns
CREATE TABLE bad_comments (
    id INTEGER PRIMARY KEY,
    object_type VARCHAR(20),  -- 'post', 'photo', etc.
    object_id INTEGER,
    comment TEXT
);

-- Use specific foreign keys or polymorphic associations
CREATE TABLE comments (
    id INTEGER PRIMARY KEY,
    post_id INTEGER,
    photo_id INTEGER,
    comment TEXT,
    CHECK ((post_id IS NOT NULL AND photo_id IS NULL) OR
           (post_id IS NULL AND photo_id IS NOT NULL))
);
```
