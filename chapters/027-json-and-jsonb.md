# Chapter 027: JSON and JSONB

## Learning goals

You will store JSON documents, distinguish json from jsonb, extract values, filter with JSONB operators, update documents, and create a GIN index when a measured query needs it.

## 1. JSON in PostgreSQL

PostgreSQL provides `json` and `jsonb` types:

- `json` stores the input text and reparses it when processed.
- `jsonb` stores a decomposed binary representation, usually faster to query and index, but it does not preserve whitespace, object-key order, or duplicate keys.

For most application data that needs querying, `jsonb` is the common choice. Use relational columns for core facts and constraints; JSONB is useful for flexible or evolving attributes, not a reason to put the whole database into one document.

## 2. Create and insert a JSONB value

```sql
CREATE TABLE practice.products_with_metadata (
  item_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  item_name text NOT NULL,
  metadata jsonb NOT NULL DEFAULT '{}'::jsonb
);

INSERT INTO practice.products_with_metadata (item_name, metadata)
VALUES
  ('Notebook', '{"color":"blue","tags":["school","paper"],"weight_grams":250}'),
  ('Pen', '{"color":"black","tags":["school"],"refillable":true}');
```

The JSON document has objects, arrays, strings, numbers, booleans, and null. JSON null is a JSON value and differs from SQL NULL for the whole column.

## 3. Extract values

Operators:

- `->`: get a JSON/JSONB object field or array element.
- `->>`: get a field or element as text.
- `#>`: get a nested JSON path.
- `#>>`: get a nested path as text.

```sql
SELECT
  metadata -> 'color' AS color_json,
  metadata ->> 'color' AS color_text,
  metadata #>> '{tags,0}' AS first_tag
FROM practice.products_with_metadata;
```

Array indexes are zero-based in JSON. Cast extracted text when numeric operations are needed:

```sql
SELECT (metadata ->> 'weight_grams')::integer
FROM practice.products_with_metadata
WHERE metadata ? 'weight_grams';
```

Guard casts when the document might contain unexpected types or invalid strings.

## 4. Filter with JSONB operators

Common operators:

- `?`: top-level key or string-array element exists.
- `?| array[...]`: any listed top-level key exists.
- `?& array[...]`: all listed top-level keys exist.
- `@>`: left JSONB contains right JSONB.
- `<@`: left JSONB is contained by right JSONB.

```sql
SELECT item_name
FROM practice.products_with_metadata
WHERE metadata @> '{"color":"blue"}'::jsonb;

SELECT item_name
FROM practice.products_with_metadata
WHERE metadata ? 'refillable';
```

Containment and key existence are structural operations; compare the exact JSON shapes and types.

## 5. Update JSONB

Use concatenation `||` to merge top-level objects (it is not a deep recursive merge):

```sql
UPDATE practice.products_with_metadata
SET metadata = metadata || '{"featured":true}'::jsonb
WHERE item_name = 'Notebook';
```

Use `jsonb_set` to set a path:

```sql
UPDATE practice.products_with_metadata
SET metadata = jsonb_set(metadata, '{color}', '"green"'::jsonb)
WHERE item_name = 'Notebook';
```

The new JSON string value must be valid JSON text, hence the quoted JSON string `'"green"'::jsonb`. For missing paths, consider the function's create-missing option and verify behavior.

Removing a top-level key:

```sql
UPDATE practice.products_with_metadata
SET metadata = metadata - 'featured'
WHERE item_name = 'Notebook';
```

## 6. Index JSONB queries

A GIN index can accelerate supported JSONB operators:

```sql
CREATE INDEX products_metadata_gin_idx
ON practice.products_with_metadata
USING gin (metadata);
```

The default jsonb_ops operator class supports a broad set of operations. `jsonb_path_ops` supports a narrower set, often with a smaller index for containment/jsonpath queries. Choose by query patterns and verify with EXPLAIN.

## 7. Design advice

- Put frequently filtered, joined, constrained, or sorted attributes in typed columns.
- Use JSONB for flexible attributes whose shape can vary.
- Validate document shape in the application or with appropriate constraints.
- Avoid huge unbounded documents when rows need frequent partial updates.
- Never trust arbitrary user JSON without validation.

## Exercises

1. What does JSONB sacrifice compared with JSON?
2. What is the difference between `->` and `->>`?
3. How do you get the first array element in JSON?
4. What does the `?` operator test?
5. Is `metadata || '{"nested":...}'` a deep merge?
6. Which index type is commonly used for JSONB containment?
7. Why should stable, frequently joined attributes often be ordinary columns?

## Challenges

### Challenge A: Find a tag

Query for rows whose metadata tags array contains `school`.

### Challenge B: Add a flag

Add `"featured": true` to one document and return the updated metadata.

### Challenge C: Compare index plans

Load enough practice rows, create a GIN index, and compare EXPLAIN plans for a containment predicate before/after. Explain why a tiny table might still use a sequential scan.

## Answer key

1. JSONB does not preserve original whitespace, key order, or duplicate object keys; it is optimized for processing and indexing.
2. `->` returns JSON/JSONB; `->>` returns text.
3. `metadata #>> '{tags,0}'` for text, or `metadata #> '{tags,0}'` for JSONB.
4. It tests for a top-level object key or string-array element.
5. No. It merges top-level object keys; it is not a recursive deep merge.
6. GIN.
7. Typed columns support clear constraints, indexes, joins, and validation.
8. **Challenge A:** `WHERE metadata -> 'tags' @> '["school"]'::jsonb` or `WHERE metadata @> '{"tags":["school"]}'::jsonb`.
9. **Challenge B:** `UPDATE practice.products_with_metadata SET metadata = metadata || '{"featured":true}'::jsonb WHERE item_name = 'Notebook' RETURNING metadata;`
10. **Challenge C:** Plans depend on table size and selectivity. A sequential scan can be cheaper for a small table; record actual plans rather than forcing index use.

## Key takeaways

- JSONB supports flexible structured attributes and indexing.
- Extraction operators return JSON or text depending on operator.
- JSONB updates can rewrite the containing row value.
- GIN indexes help supported document searches but have write/storage costs.
- Keep core relational facts in typed columns.

## Further reading

- [JSON Types](https://www.postgresql.org/docs/current/datatype-json.html)
- [JSON Functions and Operators](https://www.postgresql.org/docs/current/functions-json.html)
- [GIN Indexes](https://www.postgresql.org/docs/current/gin.html)
