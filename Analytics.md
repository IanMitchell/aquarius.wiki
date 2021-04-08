Here are some common queries that pull from the Analytics table:

## Unique users

```sql
SELECT
	count(DISTINCT context ->> 'userId')
FROM
	analytic_events
```

## Most active users

```sql
SELECT
	context ->> 'userId' AS userId,
	count(context ->> 'userId') AS value
FROM
	analytic_events
GROUP BY
	userId
ORDER BY
	value DESC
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