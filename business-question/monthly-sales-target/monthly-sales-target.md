# Monthly Sales Target Performance

## Business Scenario

A's commercial services team tracks monthly revenue by sales representative. Management wants to identify which representatives met their monthly revenue targets.

You are asked to create a report showing each representative's total revenue, target, and performance status.

### **Table 1:&#x20;**`Sales_Transactions`

| transaction_id | sales_rep_id | transaction_date | revenue |
| -------------- | ------------ | ---------------- | ------- |
| 1              | 301          | 2026-10-03       | 1200    |
| 2              | 301          | 2026-10-12       | 1800    |
| 3              | 302          | 2026-10-05       | 2500    |
| 4              | 302          | 2026-10-18       | 1700    |
| 5              | 303          | 2026-10-08       | 900     |
| 6              | 303          | 2026-10-21       | 1100    |
| 7              | 304          | 2026-10-10       | 4000    |
| 8              | 304          | 2026-10-25       | 1500    |

### **Table 2:&#x20;**`Sales_Rep_Targets`

| sales_rep_id | sales_rep_name | monthly_target |
| ------------ | -------------- | -------------- |
| 301          | Alex           | 3000           |
| 302          | Jamie          | 4500           |
| 303          | Taylor         | 2500           |
| 304          | Morgan         | 5000           |


## **Your task**

Write a SQL query that returns each sales representative's:

- Total revenue for October 2026
- Monthly revenue target
- Revenue variance (actual revenue minus target)
- Performance status

Performance status should be:

- `Met Target` if revenue is greater than or equal to the target
- `Below Target` if revenue is less than the target

### **Expected output**

| sales_rep_name | total_revenue | monthly_target | revenue_variance | performance_status |
| -------------- | ------------- | -------------- | ---------------- | ------------------ |
| Alex           | ?             | ?              | ?                | ?                  |
| Jamie          | ?             | ?              | ?                | ?                  |
| Taylor         | ?             | ?              | ?                | ?                  |
| Morgan         | ?             | ?              | ?                | ?                  |

## Result

```sql
SELECT
    r.sales_rep_name,
    SUM(t.revenue) AS total_revenue,
    r.monthly_target,
    SUM(t.revenue) - r.monthly_target
        AS revenue_variance,
    CASE
        WHEN SUM(t.revenue) >= r.monthly_target
            THEN 'Met Target'
        ELSE 'Below Target'
    END AS performance_status
FROM Sales_Transactions t
JOIN Sales_Rep_Targets r
    ON t.sales_rep_id = r.sales_rep_id
WHERE t.transaction_date >= '2026-10-01'
  AND t.transaction_date < '2026-11-01'
GROUP BY
    r.sales_rep_id,
    r.sales_rep_name,
    r.monthly_target
ORDER BY total_revenue DESC;
```

## Business interpretation
Morgan exceeded the monthly target by $500, while Alex met the target exactly. Jamie and Taylor fell short by $300 and $500, respectively.

A Business Analyst could use this report to help management identify performance gaps, investigate trends, and support sales planning.
