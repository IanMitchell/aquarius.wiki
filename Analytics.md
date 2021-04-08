Here are some common queries that pull from the Analytics table:

## Unique users

```sql
SELECT
	count(DISTINCT context ->> 'userId')
FROM
	analytic_events
```

## Most popular commands

```sql
SELECT
	category,
	COUNT(category) AS value_occurrence
FROM
	analytic_events
GROUP BY
	category
ORDER BY
	value_occurrence DESC
LIMIT 10;
```