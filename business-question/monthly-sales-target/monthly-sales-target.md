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
