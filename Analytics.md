Here are some common queries that pull from the Analytics table:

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