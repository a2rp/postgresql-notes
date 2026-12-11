# Chapter 026: Triggers and Event Functions

## Learning goals

You will understand trigger timing and level, write a trigger function, attach it to a table, and recognize when a trigger is useful or surprising.

## 1. What is a trigger?

A trigger runs a function automatically when a specified event occurs on a table, view, or other supported object. Triggers can run before or after INSERT, UPDATE, DELETE, or TRUNCATE, depending on trigger definition.

Triggers are useful for audit records, derived values, and enforcing rules that cannot be expressed as constraints. They can also hide behavior from application code, so document them and keep them small.

## 2. Row-level and statement-level triggers

- **FOR EACH ROW:** runs once for every affected row. Row triggers can access OLD and/or NEW values.
- **FOR EACH STATEMENT:** runs once per statement, even if that statement changes zero rows. It does not provide one OLD/NEW record per affected row.

A bulk UPDATE affecting 1,000 rows can call a row-level trigger 1,000 times.

## 3. BEFORE trigger: validate or adjust NEW

A trigger function returns the special type `trigger`:

```sql
CREATE OR REPLACE FUNCTION practice.normalize_product_name()
RETURNS trigger
LANGUAGE plpgsql
AS $$
BEGIN
  NEW.product_name := trim(NEW.product_name);
  RETURN NEW;
END;
$$;

CREATE TRIGGER products_trim_name_before
BEFORE INSERT OR UPDATE OF product_name
ON shop.products
FOR EACH ROW
EXECUTE FUNCTION practice.normalize_product_name();
```

For a BEFORE row trigger, return NEW to proceed with the row; returning NULL skips that row operation. For DELETE triggers, OLD is the row being removed.

## 4. AFTER trigger: write an audit record

Create an audit table:

```sql
CREATE TABLE practice.product_price_audit (
  audit_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  product_id integer NOT NULL,
  old_price numeric(10, 2),
  new_price numeric(10, 2),
  changed_at timestamptz NOT NULL DEFAULT now()
);
```

Trigger function:

```sql
CREATE OR REPLACE FUNCTION practice.audit_product_price()
RETURNS trigger
LANGUAGE plpgsql
AS $$
BEGIN
  IF OLD.unit_price IS DISTINCT FROM NEW.unit_price THEN
    INSERT INTO practice.product_price_audit
      (product_id, old_price, new_price)
    VALUES
      (OLD.product_id, OLD.unit_price, NEW.unit_price);
  END IF;

  RETURN NEW;
END;
$$;

CREATE TRIGGER products_price_audit_after
AFTER UPDATE OF unit_price
ON shop.products
FOR EACH ROW
EXECUTE FUNCTION practice.audit_product_price();
```

The audit insert runs in the same transaction as the update. If the transaction rolls back, the audit row rolls back too. If the audit insert fails, the update statement fails.

## 5. OLD, NEW, and trigger conditions

For INSERT, NEW is available. For DELETE, OLD is available. For UPDATE, both are available. Trigger WHEN conditions can avoid calling a row trigger function when a condition is false:

```sql
CREATE TRIGGER ...
AFTER UPDATE ON shop.products
FOR EACH ROW
WHEN (OLD.unit_price IS DISTINCT FROM NEW.unit_price)
EXECUTE FUNCTION practice.audit_product_price();
```

Use null-safe `IS DISTINCT FROM` when nullable fields are compared.

## 6. Avoid recursion and hidden costs

A trigger that updates the same table can cause trigger chains or recursion. Understand all triggers on a table before adding another. Triggers also add work to writes and can complicate bulk imports, debugging, and migrations.

Prefer a constraint for a simple row validity rule. Prefer explicit application logic when it is easier to understand and maintain there.

## 7. Trigger order and maintenance

Multiple triggers for the same event may run in a defined name order for triggers of the same kind, but do not build fragile behavior around accidental ordering. Inspect with psql `\d table_name` and document dependencies.

Dropping a table drops its triggers, but trigger functions can remain. Manage both objects in migrations.

## Exercises

1. What is the difference between a row-level and statement-level trigger?
2. Which special record represents a new row in a BEFORE INSERT trigger?
3. What should a BEFORE UPDATE row trigger return to continue the operation?
4. Does an AFTER trigger run in a separate transaction?
5. Why might a trigger be harder to debug than explicit application code?
6. Which is preferable for a simple nonnegative-price rule: CHECK constraint or trigger?
7. What does IS DISTINCT FROM handle better than <> when values can be NULL?

## Challenges

### Challenge A: Audit status changes

Create an audit table and trigger that records order ID, old status, new status, and timestamp only when status actually changes.

### Challenge B: Normalize a value

Create a BEFORE INSERT trigger that trims leading/trailing spaces from a customer name. Explain why this does not replace application validation.

### Challenge C: Observe rollback

Update a price inside a transaction, inspect the audit row, then roll back. Verify both price and audit entry return to their prior state.

## Answer key

1. A row trigger runs per affected row; a statement trigger runs once per SQL statement.
2. NEW.
3. Return NEW to accept the updated row.
4. No. It runs as part of the transaction that performed the triggering statement.
5. The behavior happens automatically and may not be visible in the calling code; triggers can chain and add hidden writes.
6. CHECK constraint, because it directly expresses a row-level rule.
7. It treats NULL as a comparable value and can report whether values differ without unknown results.
8. **Challenge A:** An AFTER UPDATE OF status row trigger inserts OLD.status and NEW.status when they are IS DISTINCT FROM each other.
9. **Challenge B:** Set `NEW.full_name := trim(NEW.full_name);` in a BEFORE INSERT trigger and return NEW. The app still should validate meaningful content and present friendly errors.
10. **Challenge C:** An audit row inserted by the trigger shares the transaction and is rolled back together with the product update.

## Key takeaways

- Triggers run automatically in response to events.
- Row triggers can inspect OLD and NEW; statement triggers operate once per statement.
- BEFORE triggers can adjust a row; AFTER triggers commonly record side effects.
- Trigger work is part of the same transaction.
- Use constraints for simple validation and document trigger behavior.

## Further reading

- [Triggers](https://www.postgresql.org/docs/current/triggers.html)
- [CREATE TRIGGER](https://www.postgresql.org/docs/current/sql-createtrigger.html)
- [Trigger Functions](https://www.postgresql.org/docs/current/plpgsql-trigger.html)
