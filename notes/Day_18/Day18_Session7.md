## Day 18 – Session 7: Final Interview Gym & Assessment

### Overview

This session focused on revising and evaluating the MongoDB indexing and query performance concepts covered throughout Day 18.

The objective was to understand how MongoDB executes queries, how compound indexes support query patterns, how to analyze execution statistics, and why indexes involve performance trade-offs.

---

### 1. Collection Scan (COLLSCAN)

When MongoDB does not have a suitable index for a query, it may perform a Collection Scan.

- MongoDB examines documents in the collection to find matching records.
- This can become expensive as the collection grows.
- `COLLSCAN` is the execution stage associated with scanning collection documents.

Example:

```javascript
Prompt.find({ category: "Java" });
```

Without a suitable index, MongoDB may examine a large number of documents to find matching records.

### 2. Compound Index Design

A compound index contains multiple fields in a specific order.

Example:

```javascript
promptSchema.index({
  category: 1,
  likes: -1
});
```

Consider this query:

```javascript
Prompt.find({ category: "Java" })
  .sort({ likes: -1 })
  .limit(10);
```

The compound index is a good fit because:

- `category` is used for filtering.
- `likes` is used for sorting.
- The index follows the query's access pattern.

**Key takeaway:** Design compound indexes according to frequently executed query patterns.

### 3. Leftmost Prefix Rule

The Leftmost Prefix Rule determines which query patterns can efficiently use a compound index.

For an index:

```javascript
{ category: 1, likes: -1 }
```

Potentially supported query patterns:

- `category` alone
- `category + likes`

A query using only `likes` generally cannot efficiently use this index because `category` is the leftmost field.

**Key takeaway:** Field order matters in compound indexes.

### 4. Covered Queries

A Covered Query occurs when MongoDB can satisfy a query entirely using an index without fetching the actual documents.

Example index:

```javascript
{ category: 1, likes: -1 }
```

Example query:

```javascript
Prompt.find({ category: "Java" })
  .select("category likes -_id");
```

All required fields are available in the index, so MongoDB may avoid the `FETCH` stage.

Conceptual execution:

```text
Query
  |
  v
IXSCAN
  |
  v
Results
(No FETCH required)
```

**Benefits:**
- Avoids fetching actual documents.
- Can reduce disk and document-access work.
- Can improve query performance.

### 5. Query Performance Analysis

MongoDB provides execution statistics through:

```javascript
.explain("executionStats");
```

Important metrics:

| Metric | Meaning |
|---|---|
| `nReturned` | Number of documents returned |
| `totalKeysExamined` | Number of index entries examined |
| `totalDocsExamined` | Number of documents examined |

Example comparison:

**Plan A:**

```text
COLLSCAN
nReturned: 100
totalDocsExamined: 1,000,000
```

**Plan B:**

```text
IXSCAN → FETCH
nReturned: 100
totalKeysExamined: 100
totalDocsExamined: 100
```

Plan B performs significantly less examination work for the same result count.

**Important:** Using an index does not automatically guarantee an efficient query. Always inspect execution statistics.

### 6. Index Trade-offs

Indexes improve read performance but introduce additional costs.

**Storage overhead**
- Indexes consume additional disk space.
- They are stored separately from actual collection documents.

**Write overhead**
- MongoDB must maintain relevant indexes when documents are inserted, updated or deleted.
- More indexes can increase write-operation overhead.

**Maintenance overhead**
- Index structures must be maintained as the underlying data changes.

**Key takeaway:** Avoid creating indexes on every field. Create indexes based on actual query patterns and application workload.

### 7. Redundant Indexes

Consider these two indexes:

```javascript
{ category: 1 }

{ category: 1, likes: -1 }
```

The compound index can support queries using the `category` prefix.

Therefore, the separate `{ category: 1 }` index may be redundant.

However, before removing an index:
- Check actual index usage.
- Analyze query performance.
- Consider the application's workload.
- Verify that removing it will not negatively affect other queries.

**Key takeaway:** Avoid unnecessary indexes to reduce storage and write-maintenance overhead.

### 8. Where MongoDB Stores Indexes

MongoDB uses the WiredTiger storage engine by default.

- Indexes are separate data structures from collection documents.
- They are stored on disk.
- WiredTiger manages their storage and maintenance.
- Frequently accessed index data may also be cached in RAM.

Conceptual architecture:

```text
MongoDB
   |
   |--- Collections (Documents)
   |
   |--- Indexes
          |
          v
      WiredTiger
          |
      Disk + RAM Cache
```

### Interview Takeaways

1. `COLLSCAN` means MongoDB scans collection documents.
2. `IXSCAN` means MongoDB scans index entries.
3. Compound index field order matters.
4. The Leftmost Prefix Rule determines which query patterns an index can support efficiently.
5. Covered queries can avoid the `FETCH` stage.
6. `explain("executionStats")` helps analyze actual query execution.
7. Too many indexes increase storage and write-maintenance costs.
8. Redundant indexes should be evaluated before removal.
9. MongoDB uses WiredTiger to manage index and document storage.

### Core Principle

**Good indexing is not about creating more indexes. It is about designing the right indexes for actual query patterns, validating them through execution statistics, and balancing read performance against storage and write overhead.**