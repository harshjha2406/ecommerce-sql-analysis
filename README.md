# E-Commerce Business Case Study (SQL)

Analyzed an e-commerce database using SQL to answer 10 real business questions across sales, customers, products, and operations.

## Tools Used
- SQL (SQLite)
- SQLite Online (sqliteonline.com)

## Database Structure
4 tables: `customers`, `products`, `orders`, `order_items`
- 12 customers across 6 cities
- 15 products across 5 categories
- 25 orders with real business scenarios

## Key Business Findings

### Revenue
- **Electronics dominates** with ₹5,27,995 revenue (8 orders) — far ahead of all other categories
- **Fashion** came second at ₹34,761 followed by **Furniture** at ₹25,650
- **December 2023** was the highest revenue month with ₹1,25,847 from 3 orders

### Top Products
| Product | Units Sold | Revenue |
|---------|-----------|---------|
| iPhone 14 | 3 | ₹2,31,997 |
| Dell Laptop | 2 | ₹1,26,750 |
| Samsung Galaxy | 2 | ₹1,16,998 |
| HP Laptop | 1 | ₹52,250 |
| Dining Table | 1 | ₹18,000 |

### Top Customers
| Customer | City | Orders | Total Spent |
|----------|------|--------|-------------|
| Rahul Sharma | Mumbai | 3 | ₹2,03,136 |
| Amit Singh | Bangalore | 3 | ₹1,16,880 |
| Kavya Reddy | Bangalore | 2 | ₹97,999 |
| Arjun Mehta | Delhi | 1 | ₹71,999 |
| Divya Pillai | Hyderabad | 1 | ₹59,999 |

### Customer Retention
- **6 out of 12 customers** placed repeat orders (ordered more than once)
- Top repeat customers: Rahul Sharma, Priya Patel, Amit Singh (3 orders each)

### City Performance
- **Bangalore** was the top city by revenue at ₹2,14,879 (5 orders)
- **Mumbai** came second at ₹2,11,458 (5 orders)
- **Delhi** third at ₹88,666 (4 orders)

### Order Health
- **88% of orders** were successfully delivered
- **8% cancelled**, **8% returned** — healthy fulfilment rate

### Discount Impact
- **Electronics lost ₹16,999** to discounts — the highest absolute loss
- **Kitchen category** had the highest avg discount at 7%
- **Books** had the lowest discount impact (₹179 lost)

### Average Order Value
- Highest AOV in **Feb 2023** at ₹61,750
- Lowest AOV in **Jun 2023** at ₹2,880
- **Dec 2023** closed strong at ₹41,949

## 10 SQL Queries Covered
1. Total revenue generated
2. Revenue by product category
3. Top 5 best-selling products
4. Monthly revenue trend
5. Top 5 customers by spend
6. Repeat customers analysis
7. Order cancellation and return rate
8. Revenue by city
9. Average order value by month
10. Discount impact by category

## Business Recommendations
1. **Double down on Electronics** — it contributes over 85% of revenue; expand product range
2. **Target Bangalore and Mumbai** customers for loyalty programs — highest order frequency
3. **Reduce Kitchen discounts** — highest discount rate (7%) with relatively low revenue
4. **Improve Q2 performance** — June showed lowest AOV (₹2,880); consider seasonal promotions
5. **Retain repeat customers** — 50% of customers reordered; a loyalty program could push this higher
