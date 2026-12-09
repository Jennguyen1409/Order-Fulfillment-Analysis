
## Business Goal

Analyze order fulfillment performance by joining orders with order details to calculate KPIs like fulfillment rate, average delivery time, and revenue per order.

---

## Datasets

| File | Rows | Description |
|------|------|-------------|
| `orders.csv` | 2,000 | Order headers |
| `order_details.csv` | 5,000 | Order line items |

### orders.csv Columns

| Column | Type | Description |
|--------|------|-------------|
| order_id | INT | Primary key |
| customer_id | INT | Customer reference |
| order_date | DATE | Order date |
| ship_date | DATE | Ship date |
| ship_mode | TEXT | Standard, Express, Same Day |
| status | TEXT | Delivered, Shipped, Processing, Cancelled |
| total_amount | DECIMAL | Order total (USD) |

### order_details.csv Columns

| Column | Type | Description |
|--------|------|-------------|
| order_detail_id | INT | Primary key |
| order_id | INT | Foreign key → orders |
| product_id | INT | Product reference |
| quantity | INT | Quantity ordered |
| unit_price | DECIMAL | Price per unit |
| discount | DECIMAL | Discount rate (0-0.3) |
| line_total | DECIMAL | Line total (USD) |

---

## Skills Practiced

- Table relationships (1:many)
- SQL JOINs
- Power BI data modeling
- Calculated columns
- DAX measures with RELATED

