Here are some common queries that pull from the Analytics table:

## Most popular commands

```sql
SELECT
	action,
	COUNT(action) AS value_occurrence
FROM
	analytic_events
GROUP BY
	action
ORDER BY
	value_occurrence DESC
LIMIT 10;
```