# Customer Service Performance by Representative

## **Business scenario**

After implementing a new customer service platform, management wants to evaluate employee performance.

The goal is to identify representatives who resolve a high volume of customer requests while maintaining strong customer satisfaction.

### **Table 1:&#x20;**`Support_Tickets`

| ticket_id | representative_id | resolution_hours | status |
| --------- | ----------------- | ---------------- | ------ |
| T001      | 401               | 4                | Closed |
| T002      | 401               | 6                | Closed |
| T003      | 401               | 12               | Closed |
| T004      | 402               | 3                | Closed |
| T005      | 402               | 5                | Closed |
| T006      | 402               | NULL             | Open   |
| T007      | 403               | 8                | Closed |
| T008      | 403               | 10               | Closed |
| T009      | 403               | 14               | Closed |
| T010      | 403               | 6                | Closed |

### **Table 2:&#x20;**`Support_Representatives`

| representative_id | representative_name |
| ----------------- | ------------------- |
| 401               | Alex                |
| 402               | Jamie               |
| 403               | Taylor              |

### **Table 3:&#x20;**`Customer_Feedback`

| ticket_id | satisfaction_score |
| --------- | ------------------ |
| T001      | 5                  |
| T002      | 4                  |
| T003      | 3                  |
| T004      | 5                  |
| T005      | 4                  |
| T007      | 3                  |
| T008      | 4                  |
| T009      | 2                  |
| T010      | 5                  |

Satisfaction scores range from 1 (poor) to 5 (excellent).

## **Your task**

Write a SQL query that calculates the following for each representative:

1. Total number of closed tickets.
2. Average resolution time in hours.
3. Average customer satisfaction score.

Only include representatives who have resolved at least 3 tickets.

**Expected output:**

| representative_name | closed_tickets | avg_resolution_hours | avg_satisfaction |
| ------------------- | -------------- | -------------------- | ---------------- |
| ?                   | ?              | ?                    | ?                |

