# Chapter 029: Full-Text Search

## Learning goals

You will convert text into searchable lexemes, build a query, find matches, rank results, and add a GIN index for larger datasets.

## 1. Search is more than LIKE

A pattern query such as `ILIKE '%database%'` searches characters. Full-text search tokenizes text, normalizes words, and can ignore common stop words. For example, English forms such as “run” and “running” may map to related lexemes depending on the dictionary.

PostgreSQL full-text search uses:

- `tsvector`: normalized searchable document.
- `tsquery`: parsed search expression.
- Functions such as `to_tsvector` and `websearch_to_tsquery`.

## 2. Search a text value

```sql
SELECT to_tsvector('english', 'PostgreSQL makes database search practical');
SELECT plainto_tsquery('english', 'database search');
SELECT to_tsvector('english', 'database search')
       @@ plainto_tsquery('english', 'database search') AS matches;
```

The `@@` operator tests whether the document matches the query. The language configuration affects stemming and stop words; choose a configuration suitable for the content.

## 3. Query styles

- `to_tsquery`: accepts PostgreSQL's tsquery syntax such as `database & search`; malformed syntax can raise an error.
- `plainto_tsquery`: converts plain words into an AND-style query.
- `phraseto_tsquery`: supports phrase-style matching.
- `websearch_to_tsquery`: accepts user-friendly web-search-like syntax, including quoted phrases and OR.

For user-entered search text, `websearch_to_tsquery` is often easier than exposing raw tsquery syntax.

## 4. Search a table

```sql
CREATE TABLE practice.articles (
  article_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  title text NOT NULL,
  body text NOT NULL
);

INSERT INTO practice.articles (title, body)
VALUES
  ('PostgreSQL search', 'Full text search can find normalized words in documents.'),
  ('SQL basics', 'Learn relational tables and safe query patterns.');
```

Search across title and body:

```sql
SELECT article_id, title
FROM practice.articles
WHERE to_tsvector('english', title || ' ' || body)
      @@ websearch_to_tsquery('english', 'full text search');
```

## 5. Rank and highlight

Rank matching rows by relevance:

```sql
SELECT article_id, title,
       ts_rank(
         to_tsvector('english', title || ' ' || body),
         websearch_to_tsquery('english', 'full text search')
       ) AS relevance
FROM practice.articles
WHERE to_tsvector('english', title || ' ' || body)
      @@ websearch_to_tsquery('english', 'full text search')
ORDER BY relevance DESC, article_id;
```

`ts_headline` can make a highlighted excerpt for display. Treat generated snippets as text to escape safely in your application; never inject them as trusted HTML without sanitization.

## 6. Index the search document

For repeated queries, create a GIN expression index:

```sql
CREATE INDEX articles_search_gin_idx
ON practice.articles
USING gin (to_tsvector('english', title || ' ' || body));
```

The query expression should match the indexed expression. If you need the configuration to be consistent, specify it explicitly. Another design stores a generated tsvector column and indexes it, but generated expression immutability requirements apply; check current docs.

## 7. Language, ranking, and limitations

Full-text search is not a full search-engine service. It does not automatically provide fuzzy spelling suggestions, distributed indexing, or every language's ideal linguistic behavior. Ranking is a relevance heuristic, not a truth measure. Test dictionaries and ranking against real content and users.

## Exercises

1. What is a tsvector?
2. Which operator checks whether a tsvector matches a tsquery?
3. Which query function is useful for web-style user input?
4. What does stemming do?
5. Why must the query expression align with the expression index?
6. Is ts_rank a guaranteed measure of user relevance?
7. Why should a generated headline be escaped before HTML rendering?

## Challenges

### Challenge A: Search article content

Search the practice articles for the phrase `relational tables` with websearch_to_tsquery and return the title.

### Challenge B: Rank results

Return matching articles sorted by ts_rank descending, then article ID.

### Challenge C: Add and inspect an index

Create the GIN expression index, run ANALYZE, and inspect EXPLAIN for the matching query with representative rows.

## Answer key

1. A normalized representation of document text for full-text search.
2. `@@`.
3. `websearch_to_tsquery`.
4. It reduces related word forms to a normalized lexeme for matching.
5. The planner must recognize that the query uses the indexed expression to use that index.
6. No. It is a ranking heuristic that should be evaluated against the use case.
7. Search result snippets contain source text, which may include markup or malicious content; output encoding prevents injection.
8. **Challenge A:** `WHERE to_tsvector('english', title || ' ' || body) @@ websearch_to_tsquery('english', '"relational tables"')`.
9. **Challenge B:** Calculate the same vector and query for filtering and rank, then ORDER BY relevance DESC, article_id.
10. **Challenge C:** Results depend on data size and selectivity; the planner may choose a sequential scan on small data even when the index exists.

## Key takeaways

- Full-text search uses tsvector documents and tsquery expressions.
- Choose query parser and language configuration deliberately.
- GIN can accelerate indexed full-text predicates.
- Ranking is a heuristic; test it with real searches.
- Escape search snippets before rendering them as HTML.

## Further reading

- [Full Text Search](https://www.postgresql.org/docs/current/textsearch.html)
- [Tables for Full Text Search](https://www.postgresql.org/docs/current/textsearch-tables.html)
- [Controls for Text Search](https://www.postgresql.org/docs/current/textsearch-controls.html)
- [Text Search Indexes](https://www.postgresql.org/docs/current/textsearch-indexes.html)
