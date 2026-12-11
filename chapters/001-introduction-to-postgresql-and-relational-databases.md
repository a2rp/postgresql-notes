# Chapter 001: Introduction to PostgreSQL and Relational Databases

## Learning goals

By the end of this chapter, you will be able to:

- Explain what a database and a database management system (DBMS) do.
- Describe PostgreSQL, a relational database, a table, a row, and a column.
- Recognize how primary keys and relationships help organize data.
- Run a few safe starter queries and explain their output.
- Set up the vocabulary used throughout this course.

## 1. What problem does a database solve?

Imagine keeping an online shop's information in separate text files:

- `customers.txt` contains names and email addresses.
- `orders.txt` contains order dates and customer names.
- `products.txt` contains product names and prices.

At first, this seems simple. But soon you must prevent duplicate customers, find all orders from one customer, update a price everywhere, and protect the files if two people edit them at once. A database gives programs a reliable, organized way to store and work with information.

A **database** is an organized collection of data. A **database management system (DBMS)** is the software that stores the data and lets people and applications query, change, protect, and back it up.

PostgreSQL (often called **Postgres**) is a free, open-source, object-relational DBMS. It speaks SQL, supports transactions, and includes features for data types, constraints, indexes, JSON, text search, and much more. PostgreSQL is a server program: client tools connect to it and send commands.

### Simple analogy

Think of a database as a well-run library:

- The database is the library's organized collection.
- Tables are shelves for related kinds of records.
- Rows are individual books or items.
- Columns describe the details recorded for each item.
- SQL is the request language used to find or change information.
- PostgreSQL is the librarian and catalog system that enforces the rules.

The analogy is not exact: a database can enforce rules and handle many simultaneous requests, while a shelf cannot.

## 2. Relational database vocabulary

A **relational database** stores data in relations, which are commonly presented as tables.

For a small bookstore, a `books` table might look like this:

| book_id | title | author | price |
| ---: | --- | --- | ---: |
| 101 | The Blue Planet | Mira Sen | 399.00 |
| 102 | Small SQL Lessons | Dev Rao | 250.00 |

- A **table** stores one kind of thing, such as books.
- A **row** (also called a record) represents one book.
- A **column** (also called a field) represents one property, such as title.
- A **value** is the content in one cell.
- A **schema** describes database objects and their structure.
- A **query** asks the database to return or change data.

A table should have a clear purpose. Avoid placing unrelated facts into one giant table. For example, customer details and product details are usually stored separately because customers and products are different kinds of things.

## 3. Keys and relationships

A **primary key** uniquely identifies each row. In the example, `book_id` is a suitable primary key: two books may share a title, but they should not share the same identifier.

A **foreign key** stores a reference to a row in another table. Suppose we have these tables:

```text
customers(customer_id, name)
orders(order_id, customer_id, ordered_at)
```

The `orders.customer_id` value can refer to `customers.customer_id`. This relationship lets us record many orders for one customer without copying the customer's name into every order row.

Common relationship shapes:

- **One-to-one:** one person has one profile.
- **One-to-many:** one customer can have many orders.
- **Many-to-many:** students can take many courses, and each course can have many students. A linking table such as `enrollments(student_id, course_id)` represents this relationship.

Later chapters will define these rules in SQL and show how PostgreSQL enforces them.

## 4. What is SQL?

**SQL** (Structured Query Language) is the standard language used to define, read, and change relational data. PostgreSQL implements SQL and adds PostgreSQL-specific features.

SQL commands are often grouped by purpose:

- **DQL:** query data, especially with `SELECT`.
- **DML:** insert, update, and delete rows.
- **DDL:** create or change database objects such as tables.
- **DCL:** control permissions.
- **TCL:** manage transactions.

These are useful learning labels; PostgreSQL documentation may organize commands differently.

Here is a tiny query:

```sql
SELECT 'Hello, PostgreSQL!' AS message;
```

It asks PostgreSQL to return a calculated text value. It does not require a table. The result has one column called `message` and one row containing `Hello, PostgreSQL!`.

A second example uses arithmetic:

```sql
SELECT 7 * 6 AS answer;
```

Expected result:

```text
 answer
--------
     42
```

The alias after `AS` gives a readable name to the output column.

## 5. PostgreSQL server and client

A typical setup has these pieces:

1. **PostgreSQL server:** runs the database service and manages stored data.
2. **Database:** a named container for objects such as schemas and tables.
3. **Schema:** a namespace inside a database. The default schema is commonly `public`.
4. **Client:** a tool that connects to the server. `psql` is PostgreSQL's terminal client; graphical clients are also available.
5. **Application:** your program, such as a web server, which connects through a database driver.

The words *server*, *database*, and *schema* describe different layers. A server can host multiple databases; each database can contain multiple schemas; schemas can contain tables and other objects.

## 6. First safe SQL examples

These examples only calculate values; they do not change stored data:

```sql
SELECT current_date AS today;
SELECT current_user AS connected_as;
SELECT version() AS postgres_version;
```

The output depends on your computer, PostgreSQL installation, and account.

You can combine expressions:

```sql
SELECT
  12 AS quantity,
  49.50 AS unit_price,
  12 * 49.50 AS line_total;
```

Expected values:

| quantity | unit_price | line_total |
| ---: | ---: | ---: |
| 12 | 49.50 | 594.00 |

SQL keywords are conventionally written in uppercase for readability, but PostgreSQL accepts lowercase keywords too. Whitespace and line breaks help humans read a query; they do not usually change its meaning.

## 7. How the database helps keep data trustworthy

A database can enforce rules instead of relying only on every application screen to behave correctly. Examples include:

- A primary key prevents duplicate identifiers.
- A `NOT NULL` rule requires a value.
- A `CHECK` rule can prevent a negative quantity.
- A foreign key can prevent an order from referring to a missing customer.
- A transaction can make a group of changes succeed or fail together.

These safeguards are essential when multiple applications, scripts, or people work with the same data.

## 8. Practice: reason about a tiny system

Suppose a community library tracks members and loans.

Possible tables:

```text
members(member_id, full_name, email)
books(book_id, title, author)
loans(loan_id, member_id, book_id, borrowed_on, returned_on)
```

Questions to consider:

- Why is `loan_id` useful even if a member and book are known?
- Which columns in `loans` should refer to other tables?
- Can a member have multiple loans?
- Should a book title be copied into every loan row?

The design separates the entities (members and books) from the event (a loan). This reduces repeated data and makes relationships clear.

## Exercises

Try answering before reading the answer key.

1. In your own words, distinguish a database from a DBMS.
2. In a `products(product_id, name, price)` table, what is a row? What is a column?
3. Which field is a better primary key for a book: its title or a generated `book_id`? Why?
4. In `orders(order_id, customer_id, ordered_at)`, what relationship does `customer_id` probably represent?
5. What does this query return?
   ```sql
   SELECT 10 + 5 AS total;
   ```
6. Name the PostgreSQL client commonly used from a terminal.
7. A table stores `student_name`, `course_name`, and `instructor_email` all in every enrollment row. What kind of maintenance problem might appear?

## Challenges

### Challenge A: Model a playlist

Write down table names and columns for a music playlist where:

- A user can create several playlists.
- A playlist contains several songs.
- A song can appear in multiple playlists.
- The order of songs in a playlist matters.

Do not write SQL yet; focus on entities, identifiers, and relationships.

### Challenge B: Predict a result

Without running it, predict the output column name and value:

```sql
SELECT 3 * (4 + 2) AS result;
```

Then run it in PostgreSQL or another SQL practice environment and compare.

### Challenge C: Explain the layers

In one or two sentences, explain how a client, server, database, and schema fit together.

## Answer key

1. A database is the organized data; a DBMS is the software that stores and manages that data.
2. A row is one product record. A column is one property, such as `name` or `price`.
3. A generated `book_id` is more dependable: titles can change and different books can share a title.
4. It likely links each order to the customer who placed it, using a foreign-key relationship.
5. One row with a column named `total` and the value `15`.
6. `psql`.
7. Repeated facts can become inconsistent. If an instructor email changes, many rows may need updating, and some may be missed. Separating related entities reduces that risk.
8. **Challenge A sample design:** `users(user_id, name)`, `playlists(playlist_id, user_id, title)`, `songs(song_id, title, artist)`, and `playlist_songs(playlist_id, song_id, position)`. The linking table handles many-to-many membership and stores the order.
9. **Challenge B:** column `result`, value `18`, because parentheses are evaluated first: `4 + 2 = 6`, then `3 * 6 = 18`.
10. **Challenge C sample:** A client connects to the PostgreSQL server and selects a database. Within that database, it can use a schema to organize and address tables and other objects.

## Key takeaways

- PostgreSQL is a relational DBMS that accepts SQL.
- Tables organize related records into rows and columns.
- Primary keys identify rows; foreign keys connect related tables.
- A PostgreSQL server can host databases, and databases contain schemas and objects.
- Constraints and transactions help keep data reliable.
- Practice every query in a disposable learning database before using it on important data.

## Further reading

- [PostgreSQL Tutorial](https://www.postgresql.org/docs/current/tutorial.html)
- [PostgreSQL SQL Commands](https://www.postgresql.org/docs/current/sql-commands.html)
- [PostgreSQL Data Definition](https://www.postgresql.org/docs/current/ddl.html)
