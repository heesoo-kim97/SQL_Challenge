# Inventory Reorder Analysis

## **Business scenario**

A distribution company wants to prevent inventory shortages. Management needs a report identifying products that have fallen below their reorder thresholds.

### **Table:&#x20;**`Inventory`

| product_id | product_name   | warehouse | quantity_on_hand | reorder_level |
| ---------- | -------------- | --------- | ---------------- | ------------- |
| P101       | Energy Drink A | Ontario   | 45               | 50            |
| P102       | Energy Drink B | Ontario   | 120              | 75            |
| P103       | Energy Drink C | Riverside | 30               | 40            |
| P104       | Energy Drink D | Riverside | 90               | 60            |
| P105       | Energy Drink E | Ontario   | 20               | 30            |
| P106       | Energy Drink F | Riverside | 55               | 55            |
| P107       | Energy Drink G | Ontario   | 15               | 25            |

## **Your task**

Write a SQL query that identifies products requiring replenishment.

Return:

- Product name
- Warehouse
- Quantity on hand
- Reorder level
- Units needed to reach the reorder level

**Expected output:**

| product_name | warehouse | quantity_on_hand | reorder_level | units_needed |
| ------------ | --------- | ---------------- | ------------- | ------------ |
| ?            | ?         | ?                | ?             | ?            |

**Solution**

```sql
SELECT
    product_name,
    warehouse,
    quantity_on_hand,
    reorder_level,
    reorder_level - quantity_on_hand AS units_needed
FROM Inventory
WHERE quantity_on_hand < reorder_level
ORDER BY units_needed DESC;
```

**Expected results:**

| Product        | Warehouse | On hand | Reorder | Needed |
| -------------- | --------- | ------- | ------- | ------ |
| Energy Drink A | Ontario   | 45      | 50      | 5      |
| Energy Drink C | Riverside | 30      | 40      | 10     |
| Energy Drink E | Ontario   | 20      | 30      | 10     |
| Energy Drink G | Ontario   | 15      | 25      | 10     |

**Business interpretation:** 

Four products require replenishment. Management can use this report to prioritize purchase orders and reduce the risk of stockouts.

