# AWS Certified Data Engineer – Associate (Udemy course)

- **Course:** AWS Certified Data Engineer Associate 2027 – Hands On! (Udemy)
- **Goal:** prepare for the AWS Certified Data Engineer – Associate (DEA-C01) exam, planned for February 2027
- **Track:** Cloud Engineering / Data Engineering

## Progress

| Section | Lectures | Length | Status |
|---------|----------|--------|--------|
| 1. Introduction | 4 of 4 | 14 min | Done (Dec 2026) |
| 2. Data Engineering Fundamentals | 22 of 22 | 1 h 26 min | Done (23 Dec 2026) |

**Total so far:** 1 h 40 min of course video.

## SQL practice from Section 2

I practised the SQL in this section on small sample datasets.

### 1. Aggregation with filters and NULL handling (Titanic sample)

Survival rate for passengers who are **not** women or children, written by me:

```sql
SELECT AVG(Survived) AS others_survival_rate
FROM titanic
WHERE NOT (Sex = 'female' OR Age <= 12)
  AND Age IS NOT NULL;
```

What I learned:
- `AVG()` on a 0/1 column gives a rate directly.
- `NOT (A OR B)` is the same as `NOT A AND NOT B` (De Morgan's law), so this keeps adult males.
- Comparisons with `NULL` return unknown, so rows with no age are dropped by the filter either way.
  `Age IS NOT NULL` makes that choice explicit for whoever reads the query.

### 2. GROUP BY: survival rate by passenger class

```sql
SELECT Pclass, AVG(Survived) AS survival_rate, COUNT(*) AS passengers
FROM titanic
GROUP BY Pclass
ORDER BY Pclass;
```

### 3. LEFT JOIN: products and their suppliers

```sql
SELECT p.ProductName, s.SupplierName
FROM Products p
LEFT JOIN Suppliers s ON p.SupplierID = s.SupplierID;
```

A `LEFT JOIN` keeps every product, even one without a matching supplier (its supplier columns come back `NULL`).
