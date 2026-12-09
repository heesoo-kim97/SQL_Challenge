# Service Request Resolution analysis

## Business Scenario

Company V has recently implemented a new customer service system. Management wants to evaluate how efficiently service requests are being resolved.

You have been asked to analyze service requests by department and identify which departments have the longest average resolution times.

### **Table 1:&#x20;**`Service_Requests`

| request_id | department_id | request_date | resolution_date | status |
| ---------- | ------------- | ------------ | --------------- | ------ |
| 5001       | 10            | 2026-10-01   | 2026-10-02      | Closed |
| 5002       | 10            | 2026-10-03   | 2026-10-07      | Closed |
| 5003       | 10            | 2026-10-05   | NULL            | Open   |
| 5004       | 20            | 2026-10-02   | 2026-10-03      | Closed |
| 5005       | 20            | 2026-10-04   | 2026-10-10      | Closed |
| 5006       | 20            | 2026-10-08   | NULL            | Open   |
| 5007       | 30            | 2026-10-06   | 2026-10-08      | Closed |
| 5008       | 30            | 2026-10-09   | 2026-10-12      | Closed |

### **Table 2:&#x20;**`Departments`

| department_id | department_name  |
| ------------- | ---------------- |
| 10            | Customer Service |
| 20            | IT Support       |
| 30            | Operations       |

## **Your task**

Write a SQL query that returns the following for each department:

- Total number of service requests
- Number of closed requests
- Average resolution time in days for closed requests only

Use the date difference between `resolution_date` and `request_date`.

**Expected output:**

| department_name  | total_requests | closed_requests | avg_resolution_days |
| ---------------- | -------------- | --------------- | ------------------- |
| Customer Service | ?              | ?               | ?                   |
| IT Support       | ?              | ?               | ?                   |
| Operations       | ?              | ?               | ?                   |


