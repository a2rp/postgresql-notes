# Chapter 013: Schema Design and Normalization

## Learning goals

You will turn a real-world description into tables, choose keys and relationships, identify common duplication problems, and apply the basic ideas of normalization.

## 1. Start with the facts and rules

Before creating tables, write down:

- What things must be stored? (entities)
- What facts describe each thing? (attributes)
- Which facts identify one thing? (candidate keys)
- How do things relate?
- Which values are required, unique, or allowed to repeat?
- What changes over time, and what history must be preserved?

For a shop, possible entities are customers, products, orders, and order items. A sentence such as “one order contains many products” suggests a many-to-many relationship between orders and products, represented by a linking table.

## 2. Problems caused by duplicated data

Suppose one table stores an order number, customer email, customer name, product name, and quantity for every order line. Repeating customer details on every line can cause:

- **Update anomaly:** an email changes in some rows but not others.
- **Insert anomaly:** you cannot record a customer until they place an order.
- **Delete anomaly:** deleting a customer's last order accidentally deletes the only stored customer details.

Separating customers, products, orders, and order items avoids much of this duplication.

## 3. Functional dependency and keys

A functional dependency describes when one value determines another. If each `customer_id` belongs to exactly one customer name, then:

```text
customer_id -> full_name
```

A primary or candidate key should determine the other facts in its row. If a table has key `(order_id, product_id)`, then `quantity` may depend on both values together. It does not depend on only `product_id`, because a product can appear in many orders.

Avoid storing facts that depend on only part of a composite key in the same table. For example, product_name depends on product_id, not the pair order_id/product_id; store it with the product.

## 4. Normal forms (practical introduction)

- **First Normal Form (1NF):** each field contains one value from its domain; do not pack repeated lists into columns such as `product_ids = '1,2,3'`.
- **Second Normal Form (2NF):** meet 1NF and ensure non-key attributes depend on the whole composite key, not just part of it.
- **Third Normal Form (3NF):** meet 2NF and avoid non-key attributes depending transitively on a key through another non-key attribute.

These are useful design guides, not a substitute for understanding the application's rules. Deliberate denormalization may be appropriate for performance or history, but measure and document it.

## 5. Model many-to-many with a link table

A basic learner/course design:

```sql
CREATE TABLE practice.learners (
  learner_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  full_name text NOT NULL
);

CREATE TABLE practice.courses (
  course_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  course_name text NOT NULL UNIQUE
);

CREATE TABLE practice.enrollments (
  learner_id integer NOT NULL REFERENCES practice.learners,
  course_id integer NOT NULL REFERENCES practice.courses,
  enrolled_on date NOT NULL DEFAULT current_date,
  PRIMARY KEY (learner_id, course_id)
);
```

The link table can contain facts about the relationship, such as enrollment date and final score. If one learner may enroll in the same course multiple times, the key must include an attempt number or use a separate enrollment ID with an appropriate uniqueness rule.

## 6. Optional relationships and NULL

A nullable foreign key can express an optional relationship. For example, an employee might not yet have a manager:

```sql
manager_id integer REFERENCES practice.employees(employee_id)
```

But NULL does not explain why the value is missing. If the business needs to distinguish “not assigned yet,” “not applicable,” and “unknown,” consider an explicit status field or separate model rather than overloading NULL.

## 7. Historical values and snapshots

Sometimes copying a value is correct because you are recording what was true at an event time. The shop `order_items.unit_price` stores the price charged on that order, even if `products.unit_price` changes later. That is a historical snapshot, not accidental duplication.

Similarly, a shipping address on an order may need to preserve the address used at purchase time. The design should state whether it references a mutable address record or snapshots the delivered-to address.

## 8. Naming and design review

Use consistent lowercase snake_case names. Choose singular or plural table names consistently. Name keys clearly and define constraints. Before deployment, review:

- Can every row be uniquely identified?
- Are relationships represented with foreign keys?
- Are lists stored as rows rather than comma-separated text?
- Are repeated facts intentionally duplicated?
- Do delete/update rules match business needs?
- Are nullable fields genuinely optional?
- Can common queries be expressed without fragile string parsing?

## Exercises

1. Identify the update anomaly in a table that repeats a customer's address in every order line.
2. Why is storing a comma-separated list of course IDs in one column awkward?
3. In `enrollments(learner_id, course_id, enrolled_on)`, what key prevents duplicate enrollment?
4. Does normalization mean never copying any data? Explain with the order price snapshot.
5. What is a functional dependency?
6. Give a situation where a foreign key may legitimately be NULL.
7. Identify the likely entities in a movie ticket booking application.

## Challenges

### Challenge A: Redesign a flat table

Given `order_report(order_id, order_date, customer_email, customer_name, product_name, quantity)`, split it into normalized tables and identify primary and foreign keys.

### Challenge B: Model repeated course attempts

Change the learner/course enrollment design to allow a learner to retake a course multiple times while preserving each attempt's date and score.

### Challenge C: State assumptions

For your redesign, write three business rules that affect the schema. For example: “A product can appear only once per order; quantity is aggregated per line.”

## Answer key

1. A changed address must be updated in every order-line row; missing one creates inconsistent copies.
2. It is difficult to enforce foreign keys, query one item, avoid duplicates, and index each list element reliably.
3. Composite key `(learner_id, course_id)`.
4. No. Copying an order-time price is intentional when history must preserve what was charged. Normalization reduces accidental duplication, not all snapshots.
5. It states that one attribute or set of attributes determines another attribute, such as `customer_id -> email`.
6. An employee without a manager yet, or an order with no assigned courier.
7. Movies, theaters/rooms, showtimes, seats, customers, and bookings/tickets.
8. **Challenge A sample:** `customers(customer_id, email UNIQUE, name)`, `orders(order_id, customer_id FK, order_date)`, `products(product_id, product_name UNIQUE)`, `order_items(order_id FK, product_id FK, quantity, unit_price_snapshot)`.
9. **Challenge B sample:** Add `attempt_no integer NOT NULL` and use primary key `(learner_id, course_id, attempt_no)`; store `enrolled_on` and score per attempt.
10. **Challenge C:** Answers vary; state assumptions about duplicate order lines, customer email uniqueness, and whether product/order history must survive deletion.

## Key takeaways

- Model entities and relationships before writing DDL.
- Keep facts with the key that determines them.
- Use link tables for many-to-many relationships.
- Normalization reduces update, insert, and delete anomalies.
- Historical snapshots can be intentional and should be documented.

## Further reading

- [Database Design](https://www.postgresql.org/docs/current/ddl.html)
- [Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
- [Foreign Keys](https://www.postgresql.org/docs/current/ddl-constraints.html#DDL-CONSTRAINTS-FK)
