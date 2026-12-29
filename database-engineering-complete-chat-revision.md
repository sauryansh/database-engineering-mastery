# Database Engineering Mastery — June 2027

## SQL Foundations | Complete conversation examples and revision notes

**Scope:** reconstructed foundations, all available original examples in this conversation, and the next pending exercise (032)  
**Compiled:** 29 December 2026  
**Primary database:** PostgreSQL  
**Focus:** database correctness, SQL reasoning, production debugging and Java/Spring Boot integration.

> **Record integrity:** The original statements, datasets, submissions and individual scores for Problems 001–029 could not be recovered from the available conversation history or project/library search. Session-level checkpoints are preserved below. The 29 exercises marked `REV-01`–`REV-29` are newly reconstructed revision examples covering the earlier topics; they are **not** the original numbered problems or evidence of independently solved work. Problems 030, 030R, 030R2 and 031, both three-valued logic assessments, and other examples in this conversation are preserved with their original datasets and requirements. Recorded learner submissions and reference answers are distinguished. Problem 032 and the unsubmitted final mastery questions are preserved as pending prompts without solutions, to avoid spoiling the next independent assessment. Corrected answers are for revision, not additional mastery credit.

**Start with the original conversation exercises:** [Problem 030](#7-problem-030--original-production-incident), [030R](#9-problem-030r--original-practical-reassessment), [030R2](#10-problem-030r2--original-practical-reassessment), [031](#11-problem-031--original-cumulative-mastery-challenge).

## How to use these notes on GitHub

1. Read the visible problem and dataset.
2. Write your own SQL, predict the results and explain the edge cases.
3. Click **Show answer and explanation** to reveal the reference solution.
4. Click the same heading again to collapse the answer.

The exercises use native HTML `<details>` / `<summary>` elements supported by GitHub's rendered Markdown. Answers start collapsed; raw Markdown and editors without this rendering support still display the source. Conceptual study notes remain visible for revision.

## Contents

- [1. Recorded progress](#1-recorded-progress)
- [2. Session 001 — SELECT / FROM](#2-session-001--select--from)
- [3. Session 002 — WHERE and comparison operators](#3-session-002--where-and-comparison-operators)
- [4. Session 003 — Boolean operators and precedence](#4-session-003--boolean-operators-and-precedence)
- [5. Session 004 — BETWEEN, IN and NOT IN](#5-session-004--between-in-and-not-in)
- [6. Reconstructed revision exercises (REV-01–REV-29)](#6-reconstructed-revision-exercises-rev-01rev-29)
- [7. Problem 030 — original production incident](#7-problem-030--original-production-incident)
- [8. Three-valued logic reassessments](#8-three-valued-logic-reassessments)
- [9. Problem 030R — original practical reassessment](#9-problem-030r--original-practical-reassessment)
- [10. Problem 030R2 — original practical reassessment](#10-problem-030r2--original-practical-reassessment)
- [11. Problem 031 — original cumulative mastery challenge](#11-problem-031--original-cumulative-mastery-challenge)
- [12. PostgreSQL regression labs and performance preview](#12-postgresql-regression-labs-and-performance-preview)
- [13. Java and Spring Boot production notes](#13-java-and-spring-boot-production-notes)
- [14. Quick revision and interview checklist](#14-quick-revision-and-interview-checklist)
- [15. Pending exercises](#15-pending-exercises)
- [16. Portable checkpoint](#16-portable-checkpoint)
- [17. Local SQL fixtures for original exercises](#17-local-sql-fixtures-for-original-exercises)

## 1. Recorded progress

| Session | Topic | Recorded score | Recorded status |
| --- | --- | ---: | --- |
| 001 | SELECT / FROM | 97.5% | Completed (checkpoint) |
| 002 | WHERE / comparisons | 94.4% | Completed (checkpoint) |
| 003 | AND / OR / NOT, precedence | 97% | Completed (checkpoint) |
| 003 | Targeted conceptual reassessment | 19/20 | Completed (checkpoint) |
| 004 | BETWEEN / IN / NOT IN | — | In progress |

Average of completed session scores: **96.3%** (rounded).

| Problem reference | Evidence available |
| --- | --- |
| 001–025 | Original individual questions, answers and scores unavailable. Do not infer them from session scores. |
| 026 | Earlier checkpoint: pending at the time BETWEEN was introduced; original question/solution unavailable. |
| 027–029 | Original individual questions and answers unavailable. |
| 029R | Prior summary recorded 9/10; original submission unavailable. |
| 030 | Original task and answer evaluation recovered: 6.5/10. |
| Three-valued logic reassessment | 7/8, then targeted check 3/3. |
| 030R | Original task and answer evaluation recovered: 4/10; one hint used. |
| 030R2 | Original task and answer evaluation recovered: 7.5/10. |
| 031 | Original task and submitted answer recovered: 10/10; one independent practical mastery credit. |
| 032 | Assigned; no submission or assessment recorded. |

The user-supplied 21 December checkpoint reported nine cumulative independent solutions. A later summary reported twelve but the underlying submissions are unavailable; these counts are not added together or treated as proof that all numbered problems were solved.

**Scope and verification:** The SQL solutions below are reference answers for learning. No PostgreSQL execution by the learner is established. Expected results for the reconstructed dataset were mechanically cross-checked using SQLite for this limited common-SQL subset; that is not PostgreSQL execution or a substitute for a PostgreSQL regression test. The recovered original assessments are based on static SQL reasoning.

## 2. Session 001 — SELECT / FROM

### Core syntax

```sql
SELECT column_1, column_2
FROM table_name;
```

- `FROM` identifies the source relation.
- `SELECT` specifies the output expressions, their order and optional aliases.
- A projection does not itself filter or deduplicate rows. `DISTINCT` is required when deduplication is intended.
- Select exactly the columns the business requirement specifies, even if extra columns appear useful.
- `SELECT *` is convenient for exploratory work, but explicit columns are preferable for stable API contracts, avoiding unnecessary transfers and reducing accidental exposure of unrelated data.
- Without `ORDER BY`, result order is not guaranteed. Examples in this document display rows in ID order only for easy checking.
- Column aliases change the result label, not the underlying column or stored data.
- Logical query processing is not the same as physical execution. The optimizer may choose a different implementation.

## 3. Session 002 — WHERE and comparison operators

```sql
SELECT policy_id, premium
FROM revision_policies
WHERE premium >= 10000;
```

| Operator | Meaning |
| --- | --- |
| `=` | Equal |
| `<>` (or `!=`) | Not equal |
| `<` | Strictly less than |
| `<=` | Less than or equal |
| `>` | Strictly greater than |
| `>=` | Greater than or equal |

`WHERE` keeps only rows whose predicate evaluates to TRUE. A FALSE or UNKNOWN result is excluded. SQL `NULL` is a marker for missing/unknown information; normal comparisons with it evaluate to UNKNOWN, not automatically FALSE. Use `IS NULL` and `IS NOT NULL` to test nullness.

Use single quotes for string literals (`'ACTIVE'`); use appropriate numeric or date types and bind variables. Avoid implicit conversion where possible. A string comparison can depend on data type and collation; ordinary case-sensitive text comparisons should not be assumed for all types or collations.

## 4. Session 003 — Boolean operators and precedence

Precedence for ordinary logical predicates: **NOT → AND → OR**. Use parentheses to express business grouping explicitly. The `AND` inside a `BETWEEN ... AND ...` expression is part of that operator's syntax, not an independent top-level Boolean connector.

```sql
WHERE (status = 'ACTIVE' OR status = 'PENDING')
  AND country = 'US'
```

Each Boolean operator needs a complete predicate (or another Boolean-valued expression):

```sql
-- Wrong: the second operand is a string, not a Boolean comparison.
WHERE status = 'ACTIVE' OR 'PENDING'

-- Correct:
WHERE status = 'ACTIVE' OR status = 'PENDING'
```

Parentheses define logical meaning; they do **not** force PostgreSQL to evaluate expressions in the written order. Do not rely on Java-like short-circuit evaluation to protect unsafe SQL expressions. For example, use `NULLIF(denominator, 0)` for a safe divisor where the business contract permits a NULL result, rather than relying on a preceding `denominator <> 0` predicate to always run first.

### SQL three-valued logic

TRUE (T), FALSE (F), UNKNOWN (U). In PostgreSQL, an UNKNOWN Boolean expression is represented as SQL NULL.

| AND | T | F | U |
| --- | --- | --- | --- |
| T | T | F | U |
| F | F | F | F |
| U | U | F | U |

| OR | T | F | U |
| --- | --- | --- | --- |
| T | T | T | T |
| F | T | F | U |
| U | T | U | U |

| Expression | Result |
| --- | --- |
| `NOT TRUE` | FALSE |
| `NOT FALSE` | TRUE |
| `NOT UNKNOWN` | UNKNOWN |
| `NULL = NULL` | UNKNOWN |
| `NULL <> NULL` | UNKNOWN |
| `NULL IS NULL` | TRUE |

**Memory aid:** FALSE dominates AND; TRUE dominates OR; NOT preserves UNKNOWN. The presence of a NULL operand does not automatically make an entire compound predicate UNKNOWN.

## 5. Session 004 — BETWEEN, IN and NOT IN

### Inclusive ranges

```sql
premium BETWEEN 10000 AND 30000
-- Equivalent:
premium >= 10000 AND premium <= 30000

premium NOT BETWEEN 10000 AND 30000
-- Equivalent:
premium < 10000 OR premium > 30000
```

Both endpoints belong to `BETWEEN`. They are excluded by `NOT BETWEEN`. With known non-NULL bounds, a NULL tested value evaluates to UNKNOWN in either form. The ordinary `BETWEEN` operator assumes the bounds in the supplied order; validate reversed ranges if they are not intended. PostgreSQL also supports `BETWEEN SYMMETRIC`, a distinct operator form.

For timestamp intervals, prefer a half-open range when the business requirement covers a full calendar period, e.g. `created_at >= :start AND created_at < :next_start`. Do not assume that `BETWEEN` with an end-date midnight includes the entire last day.

### Membership and exclusion

```sql
status IN ('ACTIVE', 'PENDING')
-- Logically equivalent to:
status = 'ACTIVE' OR status = 'PENDING'

status NOT IN ('FAILED', 'CANCELLED')
-- Logically equivalent to:
status <> 'FAILED' AND status <> 'CANCELLED'
```

| Tested value | `IN ('A', NULL)` | `NOT IN ('A', NULL)` |
| --- | --- | --- |
| `'A'` | TRUE | FALSE |
| `'B'` | UNKNOWN | UNKNOWN |
| NULL | UNKNOWN | UNKNOWN |

For a `WHERE` clause:

- A NULL in a nonempty scalar `NOT IN` list causes every row to evaluate to either FALSE or UNKNOWN; none can qualify from that predicate alone.
- Even if the exclusion list contains no NULL, a NULL column value normally produces UNKNOWN for `NOT IN` with a nonempty list.
- If NULL column values must be accepted, express that business rule explicitly: `(status NOT IN ('FAILED', 'CANCELLED') OR status IS NULL)`.
- If NULL column values must be rejected, ordinary `NOT IN` with a nonempty NULL-free list already rejects them; `AND status IS NOT NULL` can make the requirement more explicit.
- Do not emit a literal empty `IN ()` or `NOT IN ()` in PostgreSQL. Define empty-list semantics in application code.
- Do not confuse NULL list entries, NULL database values, NULL collections, and empty collections.

## 6. Reconstructed revision exercises (REV-01–REV-29)

These examples replace unavailable historical exercises for **revision only**. Their labels intentionally differ from the original problem numbers. Each includes a visible prompt and a collapsed SQL answer, expected result and key note. Attempt the question first, then expand the answer to compare your work.

### Shared synthetic dataset

```sql
CREATE TEMP TABLE revision_policies (
    policy_id   integer PRIMARY KEY,
    policy_type text NOT NULL,
    premium     numeric(12, 2),
    status      text,
    country     text
);

INSERT INTO revision_policies (policy_id, policy_type, premium, status, country)
VALUES
    (101, 'Term Life', 10000, 'ACTIVE', 'IN'),
    (102, 'Health', 15000, 'PENDING', 'US'),
    (103, 'Endowment', 30000, 'EXPIRED', 'IN'),
    (104, 'Term Life', 9999, 'ACTIVE', 'US'),
    (105, 'Health', 30001, 'ACTIVE', 'IN'),
    (106, 'ULIP', 20000, NULL, 'US'),
    (107, 'Health', NULL, 'ACTIVE', 'IN'),
    (108, 'Endowment', 25000, 'CANCELLED', 'UK'),
    (109, 'ULIP', 18000, 'ACTIVE', NULL),
    (110, 'Term Life', 30000, 'ACTIVE', 'US'),
    (111, 'Health', 10000, NULL, 'IN'),
    (112, 'ULIP', 5000, 'PENDING', 'UK');
```

| policy_id | policy_type | premium | status | country |
| --- | --- | --- | --- | --- |
| 101 | Term Life | 10000 | ACTIVE | IN |
| 102 | Health | 15000 | PENDING | US |
| 103 | Endowment | 30000 | EXPIRED | IN |
| 104 | Term Life | 9999 | ACTIVE | US |
| 105 | Health | 30001 | ACTIVE | IN |
| 106 | ULIP | 20000 | NULL | US |
| 107 | Health | NULL | ACTIVE | IN |
| 108 | Endowment | 25000 | CANCELLED | UK |
| 109 | ULIP | 18000 | ACTIVE | NULL |
| 110 | Term Life | 30000 | ACTIVE | US |
| 111 | Health | 10000 | NULL | IN |
| 112 | ULIP | 5000 | PENDING | UK |

All output lists below are presented in ascending ID order for revision; the queries do not guarantee ordering. Add `ORDER BY policy_id` if ordered results are required.

### Session 001 practice — Projection

#### REV-01 — Select a single column

**Problem:** Return only policy_id for every policy.

<details>
<summary>Show answer and explanation</summary>

```sql
SELECT policy_id
FROM revision_policies;
```

**Expected IDs:** 101, 102, 103, 104, 105, 106, 107, 108, 109, 110, 111, 112. **Count:** 12.

**Revision note:** Projection changes columns, not the number of source rows.

</details>

#### REV-02 — Select two specified columns

**Problem:** Return policy_id and status only.

<details>
<summary>Show answer and explanation</summary>

```sql
SELECT policy_id, status
FROM revision_policies;
```

**Expected output (12 rows):**

| policy_id | status |
| --- | --- |
| 101 | ACTIVE |
| 102 | PENDING |
| 103 | EXPIRED |
| 104 | ACTIVE |
| 105 | ACTIVE |
| 106 | NULL |
| 107 | ACTIVE |
| 108 | CANCELLED |
| 109 | ACTIVE |
| 110 | ACTIVE |
| 111 | NULL |
| 112 | PENDING |

**Revision note:** Keep NULL status values in the projection; SELECT by itself does not filter them.

</details>

#### REV-03 — Projection without the identifier

**Problem:** Return policy_type and premium only, without DISTINCT.

<details>
<summary>Show answer and explanation</summary>

```sql
SELECT policy_type, premium
FROM revision_policies;
```

**Expected output (12 rows):**

| policy_type | premium |
| --- | --- |
| Term Life | 10000 |
| Health | 15000 |
| Endowment | 30000 |
| Term Life | 9999 |
| Health | 30001 |
| ULIP | 20000 |
| Health | NULL |
| Endowment | 25000 |
| ULIP | 18000 |
| Term Life | 30000 |
| Health | 10000 |
| ULIP | 5000 |

**Revision note:** Do not add policy_id when it is not requested. Duplicate projected rows remain unless explicitly deduplicated.

</details>

#### REV-04 — Explicit projection for an API

**Problem:** Return all five named fields in the order policy_id, policy_type, premium, status, country.

<details>
<summary>Show answer and explanation</summary>

```sql
SELECT policy_id, policy_type, premium, status, country
FROM revision_policies;
```

**Expected output (12 rows):**

| policy_id | policy_type | premium | status | country |
| --- | --- | --- | --- | --- |
| 101 | Term Life | 10000 | ACTIVE | IN |
| 102 | Health | 15000 | PENDING | US |
| 103 | Endowment | 30000 | EXPIRED | IN |
| 104 | Term Life | 9999 | ACTIVE | US |
| 105 | Health | 30001 | ACTIVE | IN |
| 106 | ULIP | 20000 | NULL | US |
| 107 | Health | NULL | ACTIVE | IN |
| 108 | Endowment | 25000 | CANCELLED | UK |
| 109 | ULIP | 18000 | ACTIVE | NULL |
| 110 | Term Life | 30000 | ACTIVE | US |
| 111 | Health | 10000 | NULL | IN |
| 112 | ULIP | 5000 | PENDING | UK |

**Revision note:** Explicit output columns give a stable API contract. SELECT * could be useful for ad hoc inspection, not necessarily for a production interface.

</details>

#### REV-05 — Aliases

**Problem:** Return policy_id as id and premium as amount.

<details>
<summary>Show answer and explanation</summary>

```sql
SELECT policy_id AS id, premium AS amount
FROM revision_policies;
```

**Expected output (12 rows):**

| id | amount |
| --- | --- |
| 101 | 10000 |
| 102 | 15000 |
| 103 | 30000 |
| 104 | 9999 |
| 105 | 30001 |
| 106 | 20000 |
| 107 | NULL |
| 108 | 25000 |
| 109 | 18000 |
| 110 | 30000 |
| 111 | 10000 |
| 112 | 5000 |

**Revision note:** Aliases affect result labels, not stored column names.

</details>

### Session 002 practice — Comparisons

#### REV-06 — Equality filter

**Problem:** Return IDs of ACTIVE policies.

<details>
<summary>Show answer and explanation</summary>

```sql
SELECT policy_id
FROM revision_policies
WHERE status = 'ACTIVE';
```

**Expected IDs:** 101, 104, 105, 107, 109, 110. **Count:** 6.

**Revision note:** A NULL status is UNKNOWN under equality comparison, not TRUE.

</details>

#### REV-07 — Inequality filter

**Problem:** Return IDs of policies whose status is not ACTIVE. Do not explicitly include NULL.

<details>
<summary>Show answer and explanation</summary>

```sql
SELECT policy_id
FROM revision_policies
WHERE status <> 'ACTIVE';
```

**Expected IDs:** 102, 103, 108, 112. **Count:** 4.

**Revision note:** Inequality does not treat NULL as different from a known string.

</details>

#### REV-08 — Greater than or equal

**Problem:** Return IDs with premium at least 30000.

<details>
<summary>Show answer and explanation</summary>

```sql
SELECT policy_id
FROM revision_policies
WHERE premium >= 30000;
```

**Expected IDs:** 103, 105, 110. **Count:** 3.

**Revision note:** The value 30000 is included; NULL premiums are excluded.

</details>

#### REV-09 — Strict lower comparison

**Problem:** Return IDs with premium less than 10000.

<details>
<summary>Show answer and explanation</summary>

```sql
SELECT policy_id
FROM revision_policies
WHERE premium < 10000;
```

**Expected IDs:** 104, 112. **Count:** 2.

**Revision note:** 10000 is excluded by a strict comparison.

</details>

#### REV-10 — Inclusive upper comparison

**Problem:** Return IDs with premium at most 10000.

<details>
<summary>Show answer and explanation</summary>

```sql
SELECT policy_id
FROM revision_policies
WHERE premium <= 10000;
```

**Expected IDs:** 101, 104, 111, 112. **Count:** 4.

**Revision note:** 10000 is included regardless of status because status is not a filter.

</details>

#### REV-11 — Country equality

**Problem:** Return IDs whose country is US.

<details>
<summary>Show answer and explanation</summary>

```sql
SELECT policy_id
FROM revision_policies
WHERE country = 'US';
```

**Expected IDs:** 102, 104, 106, 110. **Count:** 4.

**Revision note:** NULL country is not equal to US.

</details>

#### REV-12 — Exact numeric value

**Problem:** Return IDs with premium exactly 10000.

<details>
<summary>Show answer and explanation</summary>

```sql
SELECT policy_id
FROM revision_policies
WHERE premium = 10000;
```

**Expected IDs:** 101, 111. **Count:** 2.

**Revision note:** Both matching policies qualify, including a policy whose status is NULL.

</details>

#### REV-13 — Filter by policy type

**Problem:** Return IDs of Health policies.

<details>
<summary>Show answer and explanation</summary>

```sql
SELECT policy_id
FROM revision_policies
WHERE policy_type = 'Health';
```

**Expected IDs:** 102, 105, 107, 111. **Count:** 4.

**Revision note:** NULL in a different, unfiltered column does not prevent the row from qualifying.

</details>

#### REV-14 — Numeric inequality and missing values

**Problem:** Return IDs with premium not equal to 10000.

<details>
<summary>Show answer and explanation</summary>

```sql
SELECT policy_id
FROM revision_policies
WHERE premium <> 10000;
```

**Expected IDs:** 102, 103, 104, 105, 106, 108, 109, 110, 112. **Count:** 9.

**Revision note:** A NULL premium is not a known value unequal to 10000, so it is excluded.

</details>

### Session 003 practice — Boolean logic

#### REV-15 — AND: mandatory conditions

**Problem:** Return ACTIVE policies in IN.

<details>
<summary>Show answer and explanation</summary>

```sql
SELECT policy_id
FROM revision_policies
WHERE status = 'ACTIVE'
  AND country = 'IN';
```

**Expected IDs:** 101, 105, 107. **Count:** 3.

**Revision note:** Both conditions must be TRUE; no restriction is imposed on premium.

</details>

#### REV-16 — OR: alternatives

**Problem:** Return ACTIVE or PENDING policies.

<details>
<summary>Show answer and explanation</summary>

```sql
SELECT policy_id
FROM revision_policies
WHERE status = 'ACTIVE'
   OR status = 'PENDING';
```

**Expected IDs:** 101, 102, 104, 105, 107, 109, 110, 112. **Count:** 8.

**Revision note:** Either TRUE operand is sufficient. NULL status yields UNKNOWN OR UNKNOWN.

</details>

#### REV-17 — NOT: negate a predicate

**Problem:** Return policies whose status is not EXPIRED, using NOT.

<details>
<summary>Show answer and explanation</summary>

```sql
SELECT policy_id
FROM revision_policies
WHERE NOT (status = 'EXPIRED');
```

**Expected IDs:** 101, 102, 104, 105, 107, 108, 109, 110, 112. **Count:** 9.

**Revision note:** NOT UNKNOWN remains UNKNOWN. NOT is not a mechanism for accepting missing values.

</details>

#### REV-18 — Grouped alternatives with a mandatory country

**Problem:** Return ACTIVE or PENDING policies, but only in US.

<details>
<summary>Show answer and explanation</summary>

```sql
SELECT policy_id
FROM revision_policies
WHERE (status = 'ACTIVE' OR status = 'PENDING')
  AND country = 'US';
```

**Expected IDs:** 102, 104, 110. **Count:** 3.

**Revision note:** Grouping applies the country rule to both alternative statuses.

</details>

#### REV-19 — Predict a precedence bug

**Problem:** Predict the rows from an unparenthesized active-or-pending filter with AND country=US.

```sql
SELECT policy_id
FROM revision_policies
WHERE status = 'ACTIVE'
   OR status = 'PENDING' AND country = 'US';
```

<details>
<summary>Show answer and explanation</summary>

**Expected IDs:** 101, 102, 104, 105, 107, 109, 110. **Count:** 7.

**Revision note:** AND binds more tightly than OR. ACTIVE rows bypass the country filter; the correction is REV-18.

</details>

#### REV-20 — Two inclusive bounds plus status

**Problem:** Return ACTIVE policies with premiums from 10000 through 30000.

<details>
<summary>Show answer and explanation</summary>

```sql
SELECT policy_id
FROM revision_policies
WHERE status = 'ACTIVE'
  AND premium >= 10000
  AND premium <= 30000;
```

**Expected IDs:** 101, 109, 110. **Count:** 3.

**Revision note:** Both lower and upper conditions must be TRUE. NULL premium does not qualify.

</details>

#### REV-21 — Exclude two statuses using full operands

**Problem:** Return policies with status other than EXPIRED and CANCELLED.

<details>
<summary>Show answer and explanation</summary>

```sql
SELECT policy_id
FROM revision_policies
WHERE status <> 'EXPIRED'
  AND status <> 'CANCELLED';
```

**Expected IDs:** 101, 102, 104, 105, 107, 109, 110, 112. **Count:** 8.

**Revision note:** Use AND for simultaneous exclusions. OR between the two inequalities would incorrectly accept known excluded statuses.

</details>

#### REV-22 — NOT over an OR expression

**Problem:** Return policies outside countries US and IN; unknown country is not accepted.

<details>
<summary>Show answer and explanation</summary>

```sql
SELECT policy_id
FROM revision_policies
WHERE NOT (country = 'US' OR country = 'IN');
```

**Expected IDs:** 108, 112. **Count:** 2.

**Revision note:** De Morgan: NOT (A OR B) = NOT A AND NOT B. This also holds under SQL three-valued logic.

</details>

#### REV-23 — Negated outside-range predicate

**Problem:** Return policies whose premiums are not below 10000 and not above 30000.

<details>
<summary>Show answer and explanation</summary>

```sql
SELECT policy_id
FROM revision_policies
WHERE NOT (premium < 10000 OR premium > 30000);
```

**Expected IDs:** 101, 102, 103, 106, 108, 109, 110, 111. **Count:** 8.

**Revision note:** This is equivalent to an inclusive range. NULL premium is still UNKNOWN.

</details>

#### REV-24 — Debug an incomplete Boolean operand

**Problem:** Fix `WHERE status = 'ACTIVE' OR 'PENDING'` so that both allowed statuses qualify.

<details>
<summary>Show answer and explanation</summary>

```sql
SELECT policy_id
FROM revision_policies
WHERE status = 'ACTIVE'
   OR status = 'PENDING';
```

**Expected IDs:** 101, 102, 104, 105, 107, 109, 110, 112. **Count:** 8.

**Revision note:** Each side of OR must be a Boolean-valued expression; a status literal by itself is not a complete comparison.

</details>

### Session 004 practice — Ranges and membership

#### REV-25 — BETWEEN inclusive boundaries

**Problem:** Return policies with premiums between 10000 and 30000 inclusive.

<details>
<summary>Show answer and explanation</summary>

```sql
SELECT policy_id
FROM revision_policies
WHERE premium BETWEEN 10000 AND 30000;
```

**Expected IDs:** 101, 102, 103, 106, 108, 109, 110, 111. **Count:** 8.

**Revision note:** Both endpoints qualify; NULL premium does not. Compare REV-23.

</details>

#### REV-26 — NOT BETWEEN outside a range

**Problem:** Return policies strictly outside 10000 through 30000; unknown premiums are not included.

<details>
<summary>Show answer and explanation</summary>

```sql
SELECT policy_id
FROM revision_policies
WHERE premium NOT BETWEEN 10000 AND 30000;
```

**Expected IDs:** 104, 105, 112. **Count:** 3.

**Revision note:** Equivalent to premium < 10000 OR premium > 30000. Both endpoints are excluded.

</details>

#### REV-27 — IN membership

**Problem:** Return policies whose country is IN or US.

<details>
<summary>Show answer and explanation</summary>

```sql
SELECT policy_id
FROM revision_policies
WHERE country IN ('IN', 'US');
```

**Expected IDs:** 101, 102, 103, 104, 105, 106, 107, 110, 111. **Count:** 9.

**Revision note:** IN expands logically to equality comparisons joined by OR. NULL country is excluded.

</details>

#### REV-28 — NOT IN with a clean list

**Problem:** Return policies whose status is neither EXPIRED nor CANCELLED.

<details>
<summary>Show answer and explanation</summary>

```sql
SELECT policy_id
FROM revision_policies
WHERE status NOT IN ('EXPIRED', 'CANCELLED');
```

**Expected IDs:** 101, 102, 104, 105, 107, 109, 110, 112. **Count:** 8.

**Revision note:** NOT IN expands to inequalities joined by AND. NULL statuses are not included even with a clean list.

</details>

#### REV-29 — NULL inside an exclusion list

**Problem:** Predict the IDs returned by NOT IN when the exclusion list includes NULL.

```sql
SELECT policy_id
FROM revision_policies
WHERE status NOT IN ('EXPIRED', NULL)
  AND premium BETWEEN 10000 AND 30000;
```

<details>
<summary>Show answer and explanation</summary>

**Expected IDs:** None. **Count:** 0.

**Revision note:** Matching EXPIRED gives FALSE; nonmatching known statuses and NULL statuses give UNKNOWN. The full predicate can never be TRUE. Problem 030 explores the same class of defect.

</details>

## 7. Problem 030 — Original production incident

**Recovered original exercise.** Score: **6.5/10**, no hints used. This is an assessed attempt, not a fully mastered solution.

### Dataset: `policies`

| policy_id | policy_type | premium | status |
| ---: | --- | ---: | --- |
| 1001 | Term Life | 12000 | ACTIVE |
| 1002 | Health | 18000 | ACTIVE |
| 1003 | Endowment | 25000 | EXPIRED |
| 1004 | Term Life | 15000 | PENDING |
| 1005 | Health | 22000 | NULL |
| 1006 | ULIP | 30000 | ACTIVE |
| 1007 | Health | 10000 | CANCELLED |
| 1008 | Endowment | 15000 | NULL |

### Problem statement

A nightly insurance batch returns zero records after a configuration change, without an application exception. Retrieve exactly `policy_id`, `policy_type`, `premium`, `status` for policies with known statuses other than EXPIRED and CANCELLED and premiums between 10000 and 30000 inclusive. Explain the cause, correct the query, predict the output and propose a Java/Spring Boot safeguard.

### Original assignment (10 marks)

1. **Root cause analysis (3):** Why does the deployed query return zero records? Explain using complete Boolean operands and three-valued logic.
2. **Corrected SQL (3):** Implement the business requirements, returning exactly the four requested columns.
3. **Expected output (2):** Identify qualifying IDs, total count and boundary behaviour.
4. **Preventive engineering (2):** Explain how Java 21 / Spring Boot could prevent the defect.

### Defective query

```sql
SELECT policy_id, policy_type, premium, status
FROM policies
WHERE status NOT IN ('EXPIRED', 'CANCELLED', NULL)
  AND premium BETWEEN 10000 AND 30000;
```

<details>
<summary>Show solution, explanation and assessment feedback</summary>

### Original learner submission (no hints)

**Root cause:** `NOT IN(record1, record2, null)` is equivalent to `NOT IN(record1) AND NOT IN(record1) AND NOT IN(null)` and ANDing with NULL will return false or unknown.

**SQL:**

```sql
SELECT policy_id, policy_type, premium, status
FROM policies
WHERE status NOT IN (
    'EXPIRED', 'CANCELLED'
)
AND premium BETWEEN 10000 AND 30000;
```

**Predicted output:** 1001, 1002, 1004, 1005, 1006, 1008; count 6; 1006 is on the boundary.

**Prevention:** Explicitly pick the column and avoid NULL when ANDing them.

### Root cause and corrected SQL

`NOT IN` expands logically to a conjunction:

```sql
WHERE status <> 'EXPIRED'
  AND status <> 'CANCELLED'
  AND status <> NULL
  AND premium BETWEEN 10000 AND 30000;
```

| Status | `<> EXPIRED` | `<> CANCELLED` | `<> NULL` | Combined status result |
| --- | --- | --- | --- | --- |
| ACTIVE | TRUE | TRUE | UNKNOWN | UNKNOWN |
| EXPIRED | FALSE | TRUE | UNKNOWN | FALSE |
| CANCELLED | TRUE | FALSE | UNKNOWN | FALSE |
| PENDING | TRUE | TRUE | UNKNOWN | UNKNOWN |
| NULL | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN |

No status predicate is TRUE. The additional amount predicate cannot turn FALSE or UNKNOWN into TRUE under AND. Hence zero rows qualify.

```sql
SELECT policy_id, policy_type, premium, status
FROM policies
WHERE status NOT IN ('EXPIRED', 'CANCELLED')
  AND premium BETWEEN 10000 AND 30000;
```

`AND status IS NOT NULL` is optional here because the nonempty NULL-free exclusion list already rejects NULL statuses. It may make the business rule clearer.

### Expected result

| policy_id | policy_type | premium | status |
| ---: | --- | ---: | --- |
| 1001 | Term Life | 12000 | ACTIVE |
| 1002 | Health | 18000 | ACTIVE |
| 1004 | Term Life | 15000 | PENDING |
| 1006 | ULIP | 30000 | ACTIVE |

**Count: 4.** Policy 1006 qualifies at the upper boundary; 1007 meets the lower boundary but is excluded by status. The learner originally predicted six rows, incorrectly including 1005 and 1008. Their statuses are NULL, so the corrected query still rejects them.

### Recorded evaluation

| Component | Score | Feedback |
| --- | ---: | --- |
| Root cause | 2/3 | Correct AND expansion idea; repeated the first operand and needed clearer UNKNOWN reasoning. |
| SQL implementation | 3/3 | Correct SQL. |
| Output prediction | 1/2 | Incorrectly included NULL statuses. |
| Production engineering | 0.5/2 | Selecting specific columns does not prevent NULL exclusion-list defects. |
| Total | **6.5/10** | Reassessment required. |

### Production safeguards

Validate input exclusions before building SQL; define empty-list behavior; parameterize values; test nullable columns and boundaries using PostgreSQL Testcontainers; monitor abnormal zero-record results. Choosing explicit output columns is a separate concern and does not fix this predicate defect.

</details>

## 8. Three-valued logic reassessments

### Conceptual reassessment — 7/8 (87.5%)

Predict each truth value and explain the full Boolean expression before opening the answer.

| # | Expression |
| ---: | --- |
| 1 | TRUE AND UNKNOWN |
| 2 | FALSE AND UNKNOWN |
| 3 | TRUE OR UNKNOWN |
| 4 | FALSE OR UNKNOWN |
| 5 | NOT UNKNOWN |
| 6 | `'ACTIVE' NOT IN ('EXPIRED', NULL)` |
| 7 | `NULL NOT IN ('EXPIRED', 'CANCELLED')` |
| 8 | `'EXPIRED' NOT IN ('EXPIRED', NULL)` |

<details>
<summary>Show correct answers, reasoning and assessment feedback</summary>

| # | Expression | Learner answer | Correct answer |
| ---: | --- | --- | --- |
| 1 | TRUE AND UNKNOWN | UNKNOWN | UNKNOWN |
| 2 | FALSE AND UNKNOWN | FALSE | FALSE |
| 3 | TRUE OR UNKNOWN | TRUE | TRUE |
| 4 | FALSE OR UNKNOWN | UNKNOWN | UNKNOWN |
| 5 | NOT UNKNOWN | UNKNOWN | UNKNOWN |
| 6 | `'ACTIVE' NOT IN ('EXPIRED', NULL)` | UNKNOWN | UNKNOWN |
| 7 | `NULL NOT IN ('EXPIRED', 'CANCELLED')` | UNKNOWN | UNKNOWN |
| 8 | `'EXPIRED' NOT IN ('EXPIRED', NULL)` | UNKNOWN | **FALSE** |

The only error was #8. Expand the expression:

```sql
'EXPIRED' <> 'EXPIRED' AND 'EXPIRED' <> NULL
-- FALSE AND UNKNOWN = FALSE
```

The known matching excluded status makes the entire conjunction definitely FALSE, regardless of the unknown comparison. The learner knew the truth table but initially did not consistently transfer it into SQL membership predicates.

</details>

### Targeted mastery check — 3/3 (100%)

Predict each truth value and explain the full Boolean expression before opening the answer.

| Expression |
| --- |
| `'FAILED' NOT IN ('SUCCESS', 'FAILED', NULL)` |
| `'PENDING' NOT IN ('SUCCESS', 'FAILED', NULL)` |
| `'SUCCESS' IN ('SUCCESS', NULL)` |

<details>
<summary>Show correct answers, reasoning and assessment feedback</summary>

| Expression | Complete logical reasoning | Result |
| --- | --- | --- |
| `'FAILED' NOT IN ('SUCCESS', 'FAILED', NULL)` | TRUE AND FALSE AND UNKNOWN | FALSE |
| `'PENDING' NOT IN ('SUCCESS', 'FAILED', NULL)` | TRUE AND TRUE AND UNKNOWN | UNKNOWN |
| `'SUCCESS' IN ('SUCCESS', NULL)` | TRUE OR UNKNOWN | TRUE |

All three results and explanations were correct. Use `TRUE OR UNKNOWN` rather than joining a string abbreviation and a truth value: Boolean operators operate on predicates/truth values.

</details>

## 9. Problem 030R — Original practical reassessment

**Recovered original exercise.** Score: **4/10**, one hint used.

### Dataset: `transactions`

| transaction_id | amount | status |
| ---: | ---: | --- |
| 201 | 500 | SUCCESS |
| 202 | 1000 | NULL |
| 203 | 1500 | FAILED |
| 204 | 2000 | PENDING |
| 205 | 2500 | NULL |
| 206 | 499 | SUCCESS |
| 207 | 2501 | SUCCESS |
| 208 | 500 | CANCELLED |
| 209 | 2500 | SUCCESS |

### Problem statement

Return only `transaction_id` and `amount` for amounts between 500 and 2500 inclusive. Exclude FAILED and CANCELLED statuses, but **include** NULL statuses.

### Original assignment (10 marks)

1. **SQL implementation (3):** Write the correct PostgreSQL query; select exactly the requested columns.
2. **Output prediction (3):** List qualifying transaction IDs and count; explain boundary cases.
3. **Conceptual reasoning (2):** Why is NOT IN alone insufficient even without NULL in the exclusion list?
4. **Production engineering (2):** Handle a dynamic exclusion list containing NULL entries or an empty collection in Spring Boot.

<details>
<summary>Show solution, explanation and assessment feedback</summary>

### Learner attempt — incorrect

```sql
SELECT transaction_id, amount
FROM transactions
WHERE amount BETWEEN 500 AND 2500
  AND status NOT IN ('FAILED', 'CANCELLED')
  AND status IS NULL;
```

The learner also submitted the following attempted expansion for output prediction:

```sql
-- Original attempt, intentionally invalid:
SELECT transaction_id, amount
FROM transactions
WHERE amount BETWEEN 500 AND 2500
  AND status NOT IN ('FAILED')
  AND NOT IN ('CANCELLED')
  AND IS NULL;
```

**Original prediction:** 6 rows; FAILED and CANCELLED remove two and 207 is outside the amount range. **Conceptual answer:** NULL must be added separately because it should be included. **Production answer:** Use two filters, one for exclusion and another for status.

The two status predicates cannot both be TRUE:

| Status | NOT IN | IS NULL | AND | OR |
| --- | --- | --- | --- | --- |
| SUCCESS / PENDING | TRUE | FALSE | FALSE | TRUE |
| FAILED / CANCELLED | FALSE | FALSE | FALSE | FALSE |
| NULL | UNKNOWN | TRUE | UNKNOWN | TRUE |

The attempt returns zero records. The learner also predicted six instead of five, missing the 499 lower-bound violation, and wrote an invalid expansion with omitted left-hand operands (`AND NOT IN(...)`, `AND IS NULL`). Each predicate needs its operand.

### Reference solution

```sql
SELECT transaction_id, amount
FROM transactions
WHERE amount BETWEEN 500 AND 2500
  AND (
      status NOT IN ('FAILED', 'CANCELLED')
      OR status IS NULL
  );
```

The business rule is `amount_in_range AND (allowed_status OR unknown_status)`. Parentheses ensure both status alternatives are subject to the amount rule. Compare to Java's equivalent business grouping: `amountInRange && (allowedStatus || unknownStatus)` (Java primitive Boolean expressions do not themselves implement SQL three-valued logic).

| transaction_id | amount |
| ---: | ---: |
| 201 | 500 |
| 202 | 1000 |
| 204 | 2000 |
| 205 | 2500 |
| 209 | 2500 |

**Count: 5.** IDs 203 and 208 fail status; 206 and 207 fail the amount range. Both boundaries qualify when status is permitted.

### Recorded evaluation

| Component | Score | Feedback |
| --- | ---: | --- |
| SQL implementation | 1.5/3 | AND instead of OR for alternative status conditions. |
| Output prediction | 1/3 | Incorrect count; missed 206; no qualifying IDs listed. |
| Conceptual reasoning | 1/2 | Identified separate NULL condition, but needed UNKNOWN/WHERE explanation. |
| Production engineering | 0.5/2 | Did not specify NULL/empty exclusion-list handling. |
| Total | **4/10** | Reassessment required. |

</details>

## 10. Problem 030R2 — Original practical reassessment

**Recovered original exercise.** Score: **7.5/10**, no hints in the supplied assessment.

### Dataset: `payments`

| payment_id | amount | status |
| ---: | ---: | --- |
| 301 | 100 | SUCCESS |
| 302 | 99 | NULL |
| 303 | 500 | NULL |
| 304 | 501 | NULL |
| 305 | 300 | FAILED |
| 306 | 500 | PENDING |
| 307 | 100 | CANCELLED |
| 308 | NULL | SUCCESS |
| 309 | 250 | SUCCESS |
| 310 | NULL | NULL |

### Problem statement

Return only `payment_id`, `amount`. Require amount between 100 and 500 inclusive. Exclude FAILED and CANCELLED, but allow NULL status if the amount qualifies.

### Original assignment (10 marks)

1. **SQL implementation (3):** Write the complete SQL query.
2. **Output prediction (3):** List qualifying payment IDs and count; evaluate every row.
3. **Debugging (2):** What happens when parentheses are removed? Identify affected payment IDs.
4. **Production engineering (2):** How should NULL entries and an empty exclusion collection be handled before constructing the SQL predicate?

<details>
<summary>Show solution, explanation and assessment feedback</summary>

### Learner SQL — correct

```sql
SELECT payment_id, amount
FROM payments
WHERE amount BETWEEN 100 AND 500
  AND (
      status NOT IN ('FAILED', 'CANCELLED')
      OR status IS NULL
  );
```

### Original learner prediction and explanation

- Predicted IDs: 301, 303, 306, 308, 309, 310; count 6.
- Debugging: Without parentheses, SQL operator precedence could allow NULL-status transactions to bypass the amount restriction.
- Production: Filter out NULL values and handle an empty collection in application code before constructing NOT IN.

### Evaluate all rows

| ID | Amount predicate | Status predicate | Final result | Included? |
| ---: | --- | --- | --- | --- |
| 301 | TRUE | TRUE | TRUE | Yes |
| 302 | FALSE | TRUE | FALSE | No |
| 303 | TRUE | TRUE | TRUE | Yes |
| 304 | FALSE | TRUE | FALSE | No |
| 305 | TRUE | FALSE | FALSE | No |
| 306 | TRUE | TRUE | TRUE | Yes |
| 307 | TRUE | FALSE | FALSE | No |
| 308 | UNKNOWN | TRUE | UNKNOWN | No |
| 309 | TRUE | TRUE | TRUE | Yes |
| 310 | UNKNOWN | TRUE | UNKNOWN | No |

**Correct result:**

| payment_id | amount |
| ---: | ---: |
| 301 | 100 |
| 303 | 500 |
| 306 | 500 |
| 309 | 250 |

**Count: 4.** The learner predicted six, incorrectly adding 308 and 310. `NULL BETWEEN 100 AND 500` is UNKNOWN, so `UNKNOWN AND TRUE` is still UNKNOWN. Correct handling of NULL status does not imply acceptance of NULL amount.

### Debugging parentheses

```sql
-- Incorrect grouping:
WHERE amount BETWEEN 100 AND 500
  AND status NOT IN ('FAILED', 'CANCELLED')
   OR status IS NULL

-- Logical interpretation:
WHERE (
    amount BETWEEN 100 AND 500
    AND status NOT IN ('FAILED', 'CANCELLED')
)
OR status IS NULL
```

The defective query returns seven instead of four rows, incorrectly including IDs 302 (below range), 304 (above range), and 310 (NULL amount). The learner correctly identified the general bypass but did not list these affected IDs. This is a logical grouping error, not evidence of a physical evaluation order.

### Recorded evaluation

| Component | Score | Feedback |
| --- | ---: | --- |
| SQL implementation | 3/3 | Correct including OR and parentheses. |
| Output prediction | 1.5/3 | Missed nullable amount values. |
| Debugging | 1.5/2 | Explained precedence but omitted IDs. |
| Production engineering | 1.5/2 | Recognized NULL/empty exclusions, but contract needed specificity. |
| Total | **7.5/10** | Practical consistency still developing. |

</details>

## 11. Problem 031 — Original cumulative mastery challenge

**Recovered original exercise.** Score: **10/10**, independently correct, no hints. Counts as the first of two required practical mastery solutions for Session 004.

### Dataset: `orders`

| order_id | amount | status | country |
| ---: | ---: | --- | --- |
| 401 | 1000 | COMPLETED | IN |
| 402 | 5000 | PENDING | US |
| 403 | NULL | COMPLETED | IN |
| 404 | 2500 | NULL | IN |
| 405 | 3000 | CANCELLED | US |
| 406 | 999 | COMPLETED | IN |
| 407 | 5001 | NULL | US |
| 408 | 2000 | COMPLETED | NULL |
| 409 | 1500 | FAILED | UK |
| 410 | 5000 | NULL | US |
| 411 | 3000 | PENDING | UK |
| 412 | NULL | NULL | NULL |

### Business requirements

Retrieve only `order_id`, `amount`, and `country`. All conditions must hold:

- Amount between 1000 and 5000 inclusive.
- Status neither FAILED nor CANCELLED; unknown statuses are allowed.
- Country IN or US; unknown countries are not allowed.

### Original assignment (10 marks)

1. **SQL implementation (3):** Write the complete PostgreSQL query.
2. **Output prediction (3):** List qualifying order IDs and count.
3. **Predicate evaluation (3):** For orders 403, 404, 408 and 412, explain the amount, status, country and final truth values independently.
4. **Production engineering (1):** Identify at least four edge cases for a PostgreSQL integration test.

<details>
<summary>Show original solution, complete reasoning and assessment feedback</summary>

### Learner SQL — correct

```sql
SELECT order_id, amount, country
FROM orders
WHERE amount BETWEEN 1000 AND 5000
  AND (status NOT IN ('FAILED', 'CANCELLED') OR status IS NULL)
  AND country IN ('IN', 'US');
```

### Learner prediction — correct

IDs **401, 402, 404, 410**. Total: **4**.

### Full row-by-row explanation

| ID | Amount predicate | Status predicate | Country predicate | Final truth value | Included? |
| ---: | --- | --- | --- | --- | --- |
| 401 | TRUE | TRUE | TRUE | TRUE | Yes |
| 402 | TRUE | TRUE | TRUE | TRUE | Yes |
| 403 | UNKNOWN | TRUE | TRUE | UNKNOWN | No |
| 404 | TRUE | TRUE | TRUE | TRUE | Yes |
| 405 | TRUE | FALSE | TRUE | FALSE | No |
| 406 | FALSE | TRUE | TRUE | FALSE | No |
| 407 | FALSE | TRUE | TRUE | FALSE | No |
| 408 | TRUE | TRUE | UNKNOWN | UNKNOWN | No |
| 409 | TRUE | FALSE | FALSE | FALSE | No |
| 410 | TRUE | TRUE | TRUE | TRUE | Yes |
| 411 | TRUE | TRUE | FALSE | FALSE | No |
| 412 | UNKNOWN | TRUE | UNKNOWN | UNKNOWN | No |

The learner correctly explained the four requested rows: 403 = UNKNOWN AND TRUE AND TRUE; 404 = TRUE AND TRUE AND TRUE; 408 = TRUE AND TRUE AND UNKNOWN; 412 = UNKNOWN AND TRUE AND UNKNOWN. Only 404 is returned among these four.

### Exact expected output

| order_id | amount | country |
| ---: | ---: | --- |
| 401 | 1000 | IN |
| 402 | 5000 | US |
| 404 | 2500 | IN |
| 410 | 5000 | US |

Display order is for revision; SQL does not guarantee ordering without ORDER BY.

### Original learner production reasoning

- Inclusive boundaries: amounts 1000 and 5000 qualify, while 999.99 and 5000.01 do not (for a NUMERIC column of appropriate scale).
- NULL status: return the row when all other rules pass; catches a missing `status IS NULL`.
- NULL amount or country: exclude when either is the only unknown value; include an all-NULL test row.
- Operator precedence: a NULL status with an invalid amount or country (e.g. 407 or a NULL status with UK) must be excluded.
- Excluded statuses: FAILED and CANCELLED with valid amount and country must not be returned.
- Dirty values: test `failed`, `FAILED `, `in` and empty strings; establish intended comparison and normalization rules, enforce with constraints or normalization.
- Run on PostgreSQL; assert the exact set of IDs, not only row count. A count can match even when the wrong rows are returned.

### Assessment and refinements

| Component | Score |
| --- | ---: |
| SQL implementation | 3/3 |
| Output prediction | 3/3 |
| Predicate evaluation | 3/3 |
| Production engineering | 1/1 |
| Total | **10/10** |

Ordinary case-sensitive text comparison may differ for `citext`, case-insensitive collations or fixed-length character types. A CHECK constraint allows UNKNOWN; add NOT NULL if missing values must be prohibited. In the learner's previous attempt, NULL amounts were incorrectly included. This solution demonstrates correction across several predicates, not just an isolated truth table. This was assessed by static reasoning, not execution.

</details>

## 12. PostgreSQL regression labs and performance preview

These labs were assigned in this conversation; execution evidence is not available. The expected results below are revision answers, not completed lab credit.

### Boolean basics

```sql
SELECT
    TRUE AND NULL       AS test_1,
    FALSE AND NULL      AS test_2,
    TRUE OR NULL        AS test_3,
    FALSE OR NULL       AS test_4,
    NOT NULL::boolean   AS test_5,
    NULL = NULL         AS test_6,
    NULL IS NULL        AS test_7;
```

<details>
<summary>Show expected results</summary>

| Test | Expected logical value |
| --- | --- |
| 1 | UNKNOWN |
| 2 | FALSE |
| 3 | TRUE |
| 4 | UNKNOWN |
| 5 | UNKNOWN |
| 6 | UNKNOWN |
| 7 | TRUE |

</details>

### Boundary regression (Lab 002)

```sql
SELECT
    9999 BETWEEN 10000 AND 30000 AS test_1,
    10000 BETWEEN 10000 AND 30000 AS test_2,
    30000 BETWEEN 10000 AND 30000 AS test_3,
    30001 BETWEEN 10000 AND 30000 AS test_4,
    'ACTIVE' NOT IN ('EXPIRED', NULL) AS test_5,
    'EXPIRED' NOT IN ('EXPIRED', NULL) AS test_6,
    NULL::text NOT IN ('EXPIRED') AS test_7,
    NULL::numeric BETWEEN 10000 AND 30000 AS test_8;
```

<details>
<summary>Show expected results</summary>

| Test | Expected logical value |
| --- | --- |
| 1 | FALSE |
| 2 | TRUE |
| 3 | TRUE |
| 4 | FALSE |
| 5 | UNKNOWN |
| 6 | FALSE |
| 7 | UNKNOWN |
| 8 | UNKNOWN |

</details>

### Diagnostic pattern: expose predicates as columns

For debugging, use SELECT expressions to inspect intermediate truth values before applying a WHERE filter. This is a new illustration of the technique using the reconstructed dataset:

```sql
SELECT policy_id,
       premium,
       status,
       premium BETWEEN 10000 AND 30000 AS amount_ok,
       status NOT IN ('FAILED', 'CANCELLED') AS allowed_status,
       status IS NULL AS unknown_status,
       (premium BETWEEN 10000 AND 30000)
         AND (status NOT IN ('FAILED', 'CANCELLED') OR status IS NULL)
         AS eligible
FROM revision_policies
ORDER BY policy_id;
```

Inspect TRUE, FALSE and NULL rather than trying to infer results from aggregate counts. This makes overlapping exclusion reasons visible.

### Original performance challenge — predicate shape

Assume a synthetic PostgreSQL table containing 10 million policies with the following index:

```sql
CREATE INDEX idx_policies_premium ON policies (premium);
```

**Query A:**

```sql
SELECT policy_id FROM policies
WHERE premium BETWEEN 10000 AND 30000;
```

**Query B:**

```sql
SELECT policy_id FROM policies
WHERE premium + 0 BETWEEN 10000 AND 30000;
```

Which is more likely to use the existing B-tree directly? Why might PostgreSQL still choose a sequential scan? How would you verify your assumptions? No learner submission is recorded for this optional preview.

<details>
<summary>Show reference explanation and local experiment</summary>

A B-tree on `premium` may directly support a plain range predicate. Wrapping the column in an expression generally changes what the plain index can support.

```sql
CREATE INDEX idx_revision_policies_premium
ON revision_policies (premium);

EXPLAIN SELECT policy_id FROM revision_policies
WHERE premium BETWEEN 10000 AND 30000;

EXPLAIN SELECT policy_id FROM revision_policies
WHERE premium + 0 BETWEEN 10000 AND 30000;
```

Do not conclude that the first query must use an index. The planner considers cost, table size, selectivity, statistics and other factors. On this tiny dataset, a sequential scan may be appropriate. A matching expression index is a separate design option. Use a representative larger dataset, current statistics and `EXPLAIN (ANALYZE, BUFFERS)` for a read-only lab when appropriate. `ANALYZE` in EXPLAIN executes the query; it is not just an estimate. No plans or timings were recorded in this conversation.

</details>

## 13. Java and Spring Boot production notes

### Define an explicit exclusion-list contract

A reasonable proposed contract (the domain owner must approve it):

| Input / data condition | Expected behavior |
| --- | --- |
| Nonempty list with valid statuses | Bind values and apply NOT IN. |
| List contains NULL | Reject invalid configuration (or deliberately remove NULL with validation/logging if the contract permits). |
| Empty list | Exclude no statuses; omit the exclusion predicate. Preserve any independent known/unknown-status rule. |
| Collection reference is NULL | Reject invalid input or explicitly define it as omitted; do not accidentally treat it as empty. |
| Database status is NULL | Include or reject according to the business rule, independently of the supplied list. |
| Database amount is NULL | Define independently. An ordinary range rejects it. |

Example Java 21 validation for a strict contract:

```java
import java.util.List;
import java.util.Objects;

public final class ExclusionPolicy {
    private ExclusionPolicy() {}

    public static List<String> validate(List<String> supplied) {
        Objects.requireNonNull(supplied, "Exclusion list is required");
        if (supplied.stream().anyMatch(Objects::isNull)) {
            throw new IllegalArgumentException(
                "Exclusion list must not contain null entries");
        }
        return supplied.stream().distinct().toList();
    }
}
```

For an empty list, no exclusion predicate is necessary; a separate `status IS NOT NULL` remains necessary if the business requires known statuses even in that case. Do not simply construct `NOT IN ()`.

### Example: JPA Criteria API predicate construction

Illustrative implementation for the case where unknown statuses may be allowed, and amount must be known and within a valid non-NULL range. Adapt to the entity model; this snippet has not been compiled or integration tested in the user's application.

```java
import jakarta.persistence.criteria.Predicate;
import java.math.BigDecimal;
import java.util.List;
import org.springframework.data.jpa.domain.Specification;

public final class PaymentSpecifications {
    private PaymentSpecifications() {}

    public static Specification<Payment> eligible(
            BigDecimal min,
            BigDecimal max,
            List<String> suppliedExclusions,
            boolean includeUnknownStatus) {
        if (min == null || max == null || min.compareTo(max) > 0) {
            throw new IllegalArgumentException("Invalid amount range");
        }
        var exclusions = ExclusionPolicy.validate(suppliedExclusions);

        return (root, query, cb) -> {
            var amount = root.<BigDecimal>get("amount");
            var status = root.<String>get("status");
            Predicate amountOk = cb.between(amount, min, max);
            Predicate statusOk;

            if (exclusions.isEmpty()) {
                statusOk = includeUnknownStatus
                    ? cb.conjunction()
                    : cb.isNotNull(status);
            } else {
                Predicate notExcluded = cb.not(status.in(exclusions));
                statusOk = includeUnknownStatus
                    ? cb.or(notExcluded, cb.isNull(status))
                    : cb.and(notExcluded, cb.isNotNull(status));
            }
            return cb.and(amountOk, statusOk);
        };
    }
}
```

`Payment` is a placeholder JPA entity with `amount` and `status` attributes. Inspect generated SQL/bind behavior and test with PostgreSQL. Parameter binding reduces injection risk but does not automatically correct NULL semantics or grouping errors. Use `BigDecimal` for decimal monetary values where appropriate; define scale and rounding with the business.

### Regression testing checklist

- Lower boundary, upper boundary, immediately below and above each.
- NULL values for every predicate column, individually and in combination.
- Allowed and excluded known status values.
- NULL status with invalid amount, detecting precedence regressions.
- NULL entries inside dynamic lists, empty lists, and NULL collection references.
- Case, whitespace and invalid domain values; normalize or enforce explicitly when needed.
- Compare exact expected IDs, not merely counts. Test output columns and ordering where the contract specifies them.
- Run on the real database engine using Testcontainers, rather than relying solely on H2/SQLite semantics.

### Original production incident practice — a nightly batch suddenly returns zero rows

Yesterday, a nightly batch processed 50,000 policies. Today it returns zero after a configuration change, without an application exception. Describe your investigation sequence, evidence to collect, how to isolate the failing layer and how to safely validate the correction before production deployment. No learner submission is recorded for this optional exercise.

<details>
<summary>Show reference investigation playbook</summary>

1. Confirm the incident using run ID, input count, returned count and historical baseline; distinguish legitimate zero results from anomalous ones.
2. Review configuration changes, exclusion-list values (including NULL), date/range binds and deployments. Mask sensitive data in logs.
3. Capture generated SQL and parameter metadata. Verify connection target and schema; do not assume the database is unavailable simply because zero rows were returned.
4. Reproduce with synthetic or approved sanitized data. Evaluate individual predicate columns, then the full Boolean condition.
5. Correct the business logic, validate inputs, and write a regression test reproducing the defect. Compare exact expected records.
6. Use a controlled read-only validation and representative data before release; monitor row counts and downstream impact after release. Follow the team's approval and rollback procedures.

</details>

## 14. Quick revision and interview checklist

### Rules worth remembering

- What does WHERE accept?
- Is NULL equal to NULL with `=`?
- Does `NOT` turn UNKNOWN into TRUE?
- What dominates AND / OR?
- How is IN expanded?
- How is NOT IN expanded?
- Is BETWEEN inclusive?
- Is NOT BETWEEN inclusive of endpoints?
- Does a clean NOT IN list accept a NULL column?
- Why can a NULL in NOT IN return no records?
- Does using parentheses enforce physical execution order?
- Does parameter binding prevent NULL bugs?
- Does a matching row count prove correctness?
- Does a SELECT guarantee row order?

<details>
<summary>Show interview answers and explanations</summary>

| Question | Answer |
| --- | --- |
| What does WHERE accept? | Only TRUE. FALSE and UNKNOWN are excluded. |
| Is NULL equal to NULL with `=`? | No known truth value; result is UNKNOWN. Use `IS NULL` to test nullness. |
| Does `NOT` turn UNKNOWN into TRUE? | No. NOT UNKNOWN remains UNKNOWN. |
| What dominates AND / OR? | FALSE dominates AND; TRUE dominates OR. |
| How is IN expanded? | Equality comparisons joined by OR. |
| How is NOT IN expanded? | Inequality comparisons joined by AND. |
| Is BETWEEN inclusive? | Yes, both boundaries. |
| Is NOT BETWEEN inclusive of endpoints? | No, the endpoints are excluded. |
| Does a clean NOT IN list accept a NULL column? | Not for a nonempty list unless explicitly handled. |
| Why can a NULL in NOT IN return no records? | The predicate never becomes TRUE for any tested value in a scalar nonempty list containing NULL. |
| Does using parentheses enforce physical execution order? | No. It defines logical grouping. |
| Does parameter binding prevent NULL bugs? | No. Correct input validation and query semantics are still required. |
| Does a matching row count prove correctness? | No. Check exact result sets. |
| Does a SELECT guarantee row order? | No, not without an appropriate ORDER BY. |

</details>

### Translate requirements into predicates before coding

Write each mandatory rule separately. For each alternative, use OR inside a parenthesized group. Decide what should happen with unknown values for **each** involved column. Then evaluate every row and its final truth value. Do not subtract counts for overlapping rejection categories.

```text
eligible = mandatory_amount_rule
           AND (allowed_status OR explicitly_allowed_unknown_status)
           AND other_mandatory_rules
```

Before submitting a query:

- [ ] Exact required output columns (names/aliases/order if specified).
- [ ] All business filters present, with full operands.
- [ ] Correct AND/OR grouping; do not rely on physical evaluation order.
- [ ] Inclusive/exclusive boundaries verified.
- [ ] NULL behavior checked for each column and each input-list entry.
- [ ] Exact qualifying IDs and count predicted independently.
- [ ] Test cases cover failure and overlap, not just the happy path.
- [ ] Production explanation includes root cause, impact, prevention and safe validation.

## 15. Pending exercises

### Problem 032 — Financial reconciliation incident

**Original assigned problem; not yet attempted.** 10 marks, 15 minutes, no hints. The solution is intentionally not included: this is the second independent practical mastery opportunity.

| settlement_id | amount | status | channel |
| ---: | ---: | --- | --- |
| 501 | 1000 | COMPLETED | API |
| 502 | 5000 | PENDING | BATCH |
| 503 | 999 | COMPLETED | API |
| 504 | 5001 | NULL | API |
| 505 | 3000 | REVERSED | BATCH |
| 506 | NULL | COMPLETED | API |
| 507 | 2500 | NULL | BATCH |
| 508 | 2000 | COMPLETED | NULL |
| 509 | 4000 | FAILED | MANUAL |
| 510 | 1000 | PENDING | MANUAL |
| 511 | 5000 | NULL | NULL |
| 512 | 2500 | COMPLETED | MANUAL |
| 513 | NULL | NULL | NULL |
| 514 | 3000 | FAILED | API |

Retrieve only `settlement_id` and `amount`. All of the following conditions must hold:

- Amount is outside the inclusive range of 1000 to 5000, or unknown (manual investigation).
- Status is neither FAILED nor REVERSED; unknown statuses allowed.
- Channel is API or BATCH; unknown channels not allowed.

Defective query:

```sql
SELECT settlement_id, amount
FROM settlements
WHERE amount NOT BETWEEN 1000 AND 5000
   OR amount IS NULL
  AND status NOT IN ('FAILED', 'REVERSED')
  AND channel IN ('API', 'BATCH');
```

1. **SQL implementation (3):** Correct the query to meet the business requirements.
2. **Output prediction (3):** Identify qualifying IDs, exact count and both boundary values.
3. **Root cause analysis (2):** Explain the defects and identify incorrectly included or missing IDs in this dataset.
4. **Production engineering (2):** Explain how to detect and safely validate the regression before deployment.

### Session 004 final conceptual assessment — assigned, no submission recorded

1. Explain inclusive BETWEEN boundaries and rewrite NOT BETWEEN using comparison operators.
2. Explain NOT IN with NULL for both matching and nonmatching values.
3. Explain why logical grouping does not guarantee physical predicate evaluation order.
4. Design a Java filtering API contract for empty collections, NULL collection entries and nullable database columns.

These are pending prompts, not completed assessments. The boundary regression lab in Section 12 also remains unverified.

## 16. Portable checkpoint

```text
Project: Database Engineering Mastery — June 2027
Target date: 20 June 2027
Phase: 1 — PostgreSQL Foundations
Checkpoint date: 29 December 2026
Completed checkpoint sessions: 001 (97.5%), 002 (94.4%), 003 (97%)
Session 003 conceptual reassessment: 19/20
Session 004: BETWEEN, IN, NOT IN — in progress
Original problems 001–029: unavailable individually; no invented historical scores
Problem 029R: prior summary 9/10; original response unavailable
Problem 030: 6.5/10, no hints
Three-valued logic: 7/8, then targeted mastery check 3/3
Problem 030R: 4/10, one hint
Problem 030R2: 7.5/10, corrected SQL but missed NULL amounts
Problem 031: 10/10, independently correct
Practical mastery gate: 1/2 verified independent solutions
Strengths: exact projection, inclusive boundaries, IN/NOT IN expansion,
  grouping, multiple nullable predicates, exact output prediction,
  production regression test design demonstrated in 031.
Remaining verification: transfer to NOT BETWEEN and alternative rules,
  precise dynamic exclusion contracts, practical lab execution.
Next exercise: Problem 032 (not attempted).
Other pending work: final conceptual assessment, Lab 002.
Next session: 005 — NULL-safe comparisons, after mastery.
No learner PostgreSQL execution verified; reconstructed REV exercises
  earn no historical credit.
```

## 17. Local SQL fixtures for original exercises

The following setup is newly written from the original datasets above so you can replay the exact questions in a disposable PostgreSQL session. All values are synthetic. Run only in a local practice database; these are temporary tables, not production schema changes. No execution by the learner is recorded. Reconnect or remove the temporary tables before rerunning the setup.

<details>
<summary>Show SQL setup for Problems 030, 030R, 030R2 and 031</summary>

```sql
CREATE TEMP TABLE policies (
    policy_id integer PRIMARY KEY,
    policy_type text,
    premium numeric(12,2),
    status text
);
INSERT INTO policies VALUES
    (1001, 'Term Life', 12000, 'ACTIVE'),
    (1002, 'Health', 18000, 'ACTIVE'),
    (1003, 'Endowment', 25000, 'EXPIRED'),
    (1004, 'Term Life', 15000, 'PENDING'),
    (1005, 'Health', 22000, NULL),
    (1006, 'ULIP', 30000, 'ACTIVE'),
    (1007, 'Health', 10000, 'CANCELLED'),
    (1008, 'Endowment', 15000, NULL);

CREATE TEMP TABLE transactions (
    transaction_id integer PRIMARY KEY,
    amount numeric(12,2),
    status text
);
INSERT INTO transactions VALUES
    (201, 500, 'SUCCESS'),
    (202, 1000, NULL),
    (203, 1500, 'FAILED'),
    (204, 2000, 'PENDING'),
    (205, 2500, NULL),
    (206, 499, 'SUCCESS'),
    (207, 2501, 'SUCCESS'),
    (208, 500, 'CANCELLED'),
    (209, 2500, 'SUCCESS');

CREATE TEMP TABLE payments (
    payment_id integer PRIMARY KEY,
    amount numeric(12,2),
    status text
);
INSERT INTO payments VALUES
    (301, 100, 'SUCCESS'),
    (302, 99, NULL),
    (303, 500, NULL),
    (304, 501, NULL),
    (305, 300, 'FAILED'),
    (306, 500, 'PENDING'),
    (307, 100, 'CANCELLED'),
    (308, NULL, 'SUCCESS'),
    (309, 250, 'SUCCESS'),
    (310, NULL, NULL);

CREATE TEMP TABLE orders (
    order_id integer PRIMARY KEY,
    amount numeric(12,2),
    status text,
    country text
);
INSERT INTO orders VALUES
    (401, 1000, 'COMPLETED', 'IN'),
    (402, 5000, 'PENDING', 'US'),
    (403, NULL, 'COMPLETED', 'IN'),
    (404, 2500, NULL, 'IN'),
    (405, 3000, 'CANCELLED', 'US'),
    (406, 999, 'COMPLETED', 'IN'),
    (407, 5001, NULL, 'US'),
    (408, 2000, 'COMPLETED', NULL),
    (409, 1500, 'FAILED', 'UK'),
    (410, 5000, NULL, 'US'),
    (411, 3000, 'PENDING', 'UK'),
    (412, NULL, NULL, NULL);
```

</details>

---

**Repository note:** All tables and IDs in this file are synthetic learning examples. Keep production SQL, customer data, real credentials and internal connection details out of a public repository. Suggested repository path: `notes/01-postgresql-foundations/sql-foundations-revision.md`.
