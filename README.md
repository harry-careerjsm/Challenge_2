# 📦 Code Challenge: E-Commerce Order Report Generator

> **Languages:** JavaScript · Python · Ruby (pick one)

---

## Scenario

You work for an e-commerce company. At the end of each day, the order management
system exports a JSON file containing every order placed that day. The business
team needs a summary report generated from this data so they can track
performance without digging through raw records.

Your job is to write a program that
reads from `orders.json` and produces `report.json`.

---

## Rules

**1. Total Revenue**
Report the total revenue generated for the day. Only orders that have been
fulfilled should contribute to this number. Revenue values must be rounded to 2
decimal places.

**2. Top Products**
Report the 3 products that had the highest number of units sold across all
orders. The list must be ordered from most sold to least sold.

**3. Pending Count**
Report how many orders are still awaiting fulfilment.

**4. Top Accounts by Transaction Type**
For each transaction type (`purchase`, `refund`, `exchange`), report the top 3
accounts by total value spent on that transaction type across completed orders
only. Each list must be sorted from highest to lowest.

---

## Output

Your program must produce a file named `report.json` in the same directory. The
file must be valid JSON and match this structure exactly:

```json
{
  "total_revenue": 48291.75,
  "top_products": [
    { "name": "Laptop",   "total_sold": 18 },
    { "name": "Monitor",  "total_sold": 14 },
    { "name": "Keyboard", "total_sold": 11 }
  ],
  "pending_count": 24,
  "top_accounts_by_transaction_type": {
    "purchase": [
      { "account_number": "ACC-10042", "total_spent": 12750.88 },
      { "account_number": "ACC-10093", "total_spent": 10890.45 },
      { "account_number": "ACC-10019", "total_spent": 9340.20 }
    ],
    "refund": [
      { "account_number": "ACC-10055", "total_spent": 2499.90 },
      { "account_number": "ACC-10087", "total_spent": 1899.95 },
      { "account_number": "ACC-10031", "total_spent": 1299.99 }
    ],
    "exchange": [
      { "account_number": "ACC-10078", "total_spent": 3299.85 },
      { "account_number": "ACC-10067", "total_spent": 2109.93 },
      { "account_number": "ACC-10011", "total_spent": 1759.94 }
    ]
  }
}
```

---

## Requirements

- You may use JavaScript, Python, or Ruby
- Input file: `orders.json`
- Output file: `report.json`

---

## Submitting

- [ ] `report.json` is present and contains valid JSON
- [ ] All four fields are correct
- [ ] `top_products` is sorted descending by units sold
- [ ] `account_summary` excludes accounts at or under $100, sorted descending
- [ ] `top_accounts_by_transaction_type` contains all types, sorted descending

