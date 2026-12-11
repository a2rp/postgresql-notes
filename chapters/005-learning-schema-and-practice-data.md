# Chapter 005: Learning Schema and Practice Data

## Learning goals

This chapter introduces a small shop database used in later examples. You will create tables, load sample rows, inspect the schema, and learn how to reset a disposable lab safely.

## 1. The practice scenario

A tiny online shop needs to record customers, products, orders, and the items in each order. We will keep the first version small:

- A customer can place many orders.
- An order belongs to one customer.
- An order can contain multiple products.
- A product can appear in many orders.
- The `order_items` table connects orders and products and stores quantity and the price at the time of sale.

This is a simplified teaching schema, not a complete production design.

## 2. Create the schema

Connect to `postgres_learning` and run:

```sql
CREATE SCHEMA IF NOT EXISTS shop;
```

The `IF NOT EXISTS` clause makes this command safe to rerun when the schema already exists. It does not update or validate an existing schema.

## 3. Create the tables

Run the statements in order, because foreign keys refer to tables created earlier:

```sql
CREATE TABLE shop.customers (
  customer_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  full_name text NOT NULL,
  email text NOT NULL UNIQUE,
  created_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE shop.products (
  product_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  product_name text NOT NULL,
  unit_price numeric(10, 2) NOT NULL CHECK (unit_price >= 0),
  active boolean NOT NULL DEFAULT true
);

CREATE TABLE shop.orders (
  order_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  customer_id integer NOT NULL
    REFERENCES shop.customers(customer_id),
  ordered_at timestamptz NOT NULL DEFAULT now(),
  status text NOT NULL DEFAULT 'new'
);

CREATE TABLE shop.order_items (
  order_id integer NOT NULL REFERENCES shop.orders(order_id),
  product_id integer NOT NULL REFERENCES shop.products(product_id),
  quantity integer NOT NULL CHECK (quantity > 0),
  unit_price numeric(10, 2) NOT NULL CHECK (unit_price >= 0),
  PRIMARY KEY (order_id, product_id)
);
```

A few details:

- `GENERATED ALWAYS AS IDENTITY` lets PostgreSQL generate identifiers.
- `PRIMARY KEY` uniquely identifies a row.
- `REFERENCES` defines a foreign key.
- `UNIQUE` prevents duplicate email values.
- `CHECK` rejects invalid prices or quantities.
- `numeric(10, 2)` is appropriate for exact decimal amounts such as prices.

The order item stores `unit_price` as a historical snapshot. If the product price changes next month, an old receipt should still show the price paid at the time.

Inspect the new objects in psql:

```text
\dt shop.*
\d shop.customers
\d shop.order_items
```

## 4. Insert sample data

Insert customers and products first:

```sql
INSERT INTO shop.customers (full_name, email)
VALUES
  ('Asha Kumar', 'asha@example.test'),
  ('Ravi Shah', 'ravi@example.test'),
  ('Mina Das', 'mina@example.test');

INSERT INTO shop.products (product_name, unit_price)
VALUES
  ('Notebook', 120.00),
  ('Pen set', 85.50),
  ('Desk lamp', 799.00);
```

The `.test` domain is reserved for testing and examples.

Now create two orders. `RETURNING` displays generated IDs:

```sql
INSERT INTO shop.orders (customer_id)
SELECT customer_id
FROM shop.customers
WHERE email = 'asha@example.test'
RETURNING order_id, customer_id, status;

INSERT INTO shop.orders (customer_id)
SELECT customer_id
FROM shop.customers
WHERE email = 'ravi@example.test'
RETURNING order_id, customer_id, status;
```

With a fresh database, the generated order IDs will usually be 1 and 2, but never rely on identity values being gapless or starting at a particular number. Use the returned IDs or query using stable data.

For this fresh lab, the following inserts assume the IDs are 1 and 2:

```sql
INSERT INTO shop.order_items (order_id, product_id, quantity, unit_price)
VALUES
  (1, 1, 2, 120.00),
  (1, 2, 1, 85.50),
  (2, 3, 1, 799.00);
```

If your database already contains rows, look up the generated identifiers before inserting order items:

```sql
SELECT order_id, customer_id FROM shop.orders ORDER BY order_id;
SELECT product_id, product_name FROM shop.products ORDER BY product_id;
```

## 5. A first combined query

This query joins the tables to show a readable order line:

```sql
SELECT
  o.order_id,
  c.full_name AS customer,
  p.product_name,
  oi.quantity,
  oi.unit_price,
  oi.quantity * oi.unit_price AS line_total
FROM shop.orders AS o
JOIN shop.customers AS c ON c.customer_id = o.customer_id
JOIN shop.order_items AS oi ON oi.order_id = o.order_id
JOIN shop.products AS p ON p.product_id = oi.product_id
ORDER BY o.order_id, p.product_name;
```

Do not worry if every clause is new. Later chapters teach joins, aliases, sorting, and calculations carefully. For now, notice how identifiers connect rows from separate tables.

## 6. Make scripts repeatable

Keep schema setup in a file, for example `shop_setup.sql`, and data inserts in `shop_sample_data.sql`. Then you can recreate a lab consistently:

```sh
psql -h localhost -U postgres -d postgres_learning -f shop_setup.sql
psql -h localhost -U postgres -d postgres_learning -f shop_sample_data.sql
```

The setup script uses `IF NOT EXISTS` for the schema, but table creation will fail if the tables already exist. For a clean reset, use a disposable database. To deliberately remove only the sample schema, understand that the following deletes every object in it:

```sql
DROP SCHEMA shop CASCADE;
```

Then recreate the schema and tables. `CASCADE` is destructive; never run it in a database that contains data you need.

## Exercises

1. Create the `shop` schema and inspect it with `\dn`.
2. Which columns identify the customer, product, order, and order-item rows?
3. Why does `order_items` have a composite primary key?
4. What does the `CHECK (quantity > 0)` rule prevent?
5. Why is the order item's price stored separately from the current product price?
6. Insert a fourth product and verify it appears in `shop.products`.
7. Run the combined query and explain why it returns one row per order item.

## Challenges

### Challenge A: Add a category

Create a `shop.categories` table and add a `category_id` foreign key to products. Populate two categories and assign products. Think about whether a product should have one category or many.

### Challenge B: Make a repeatable setup script

Save the schema definition in `shop_setup.sql`. Ensure it creates tables in dependency order and add comments describing the constraints. Run it in a fresh disposable database.

### Challenge C: Add a second item to order 2

Find the IDs using SELECT queries, then add a valid product to order 2. Do not assume identity values without checking.

## Answer key

1. `CREATE SCHEMA IF NOT EXISTS shop;`, then `\dn`.
2. `customer_id`, `product_id`, `order_id`, and the pair `(order_id, product_id)`.
3. In this simplified model, a product can occur at most once per order; the pair identifies the line. If repeated same-product lines were allowed, a separate `order_item_id` could be used instead.
4. It prevents zero and negative quantities.
5. It preserves the price charged at purchase time, even if the product's current price changes later.
6. Example: `INSERT INTO shop.products (product_name, unit_price) VALUES ('Marker', 45.00) RETURNING *;`
7. Each row represents one product line in one order; customers and order headers are repeated across their line items in the result.
8. **Challenge A sample:** For one category per product, add `category_id integer REFERENCES shop.categories(category_id)` to products. For multiple categories per product, use a link table instead.
9. **Challenge B:** The script should create categories before products if products reference categories, and parent tables before child tables.
10. **Challenge C:** Select `order_id` and `product_id` first, then insert a new `order_items` row with a positive quantity and nonnegative price.

## Key takeaways

- Create referenced tables before tables containing foreign keys.
- Constraints encode rules in the database.
- Identity values are generated identifiers; do not assume exact numbers.
- Use `RETURNING` or query IDs rather than guessing.
- Keep sample data in a disposable learning database and scripts.

## Further reading

- [CREATE TABLE](https://www.postgresql.org/docs/current/sql-createtable.html)
- [Identity columns](https://www.postgresql.org/docs/current/ddl-identity-columns.html)
- [Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
- [psql command-line options](https://www.postgresql.org/docs/current/app-psql.html)
