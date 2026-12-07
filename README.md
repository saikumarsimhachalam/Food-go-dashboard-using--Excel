# Food_Go Sales Dashboard

An interactive, formula-driven Excel dashboard for a food delivery business. It tracks orders, net sales, customer behaviour, the ordering funnel, and an A/B test across six Indian cities from **1 Aug to 29 Oct 2026**. All amounts are in Indian Rupees (₹).

You don't need macros, VBA, Power Query, or pivot tables. Every KPI, table, and chart is built from native Excel formulas and updates as soon as you change a filter.

![Food_Go Sales Dashboard overview](assets/dashboard_overview.png)

---

## Table of Contents

- [Highlights](#highlights)
- [Dashboard Features](#dashboard-features)
- [Key Insights](#key-insights)
- [Workbook Structure](#workbook-structure)
- [Data Model](#data-model)
- [Data Dictionary](#data-dictionary)
- [Metric Definitions](#metric-definitions)
- [How the Filters Work](#how-the-filters-work)
- [Data Quality Checks](#data-quality-checks)
- [Getting Started](#getting-started)
- [Repository Structure](#repository-structure)
- [Tools and Skills Demonstrated](#tools-and-skills-demonstrated)
- [Limitations](#limitations)
- [Future Improvements](#future-improvements)
- [Author](#author)
- [License](#license)

---

## Highlights

| Metric | Value |
|---|---|
| Total orders | 1,800 |
| Gross order value | ₹13,79,509 |
| Net sales | ₹11,13,147 (80.7% of gross) |
| Average order value | ₹766 |
| Customers who ordered | 493 of 500 |
| Completed orders | 82% |
| Cancel + refund rate | 18.3% (169 cancelled, 160 refunded) |
| Visit → order conversion | 30.0% (1,800 orders from 6,000 sessions) |
| Top city by net sales | Chennai (₹2,16,588) |

These numbers are the unfiltered values, with every filter set to `All`.

---

## Dashboard Features

### Five interactive filters
Pick a value from the orange dropdown cells at the top of the `Summary` sheet. Choose `All` to clear a filter.

| Filter | Options |
|---|---|
| City | All, Chennai, Hyderabad, Delhi, Mumbai, Kolkata, Bengaluru |
| Customer segment | All, premium, standard |
| Month | All, August, September, October |
| Order status | All, Completed, Cancelled, Refunded |
| Food category | All, Biryani, Burger, Chinese, Desserts, Pizza, South Indian |

### Seven KPI cards
Total Orders · Net Sales · Average Order Value · Customers Who Ordered · Cancel + Refund Rate · Visit → Order Conversion · Top City (Net Sales)

### Seven charts
| # | Chart | Type |
|---|---|---|
| 1 | Order status | Doughnut |
| 2 | Net sales by month (₹) | Column |
| 3 | Orders per week | Line |
| 4 | Net sales by city (₹) | Bar |
| 5 | Item revenue by category (₹) | Bar |
| 6 | Sales funnel (sessions) | Bar |
| 7 | A/B test conversion rate | Column |

### Five analysis sections
1. **Overview**: key metrics and orders by month
2. **Weekly trend**: orders and net sales by week (weeks start on Monday)
3. **Cities and food categories**: city performance, plus units and revenue by category
4. **Customer journey and A/B test**: five-step funnel and Control vs Variant conversion
5. **Top customers**: top 10 customers by net sales, ranked dynamically

<details>
<summary><b>View the full dashboard</b></summary>

![Full dashboard](assets/dashboard_full.png)

</details>

---

## Key Insights

- **Growth:** Monthly orders went from 241 in August to 760 in September and 799 in October. Net sales grew from ₹1.49 lakh to ₹4.96 lakh.
- **Weekly peak:** Order volume peaked at 210 orders in the week of 28 Sep 2026, then settled at around 180–200 a week. (The first and last weeks are partial.)
- **City performance:** Chennai leads on net sales (₹2,16,588 from 330 orders), followed by Hyderabad and Delhi. Bengaluru has the lowest net sales (₹1,47,256).
- **Categories:** South Indian (₹2,91,913) and Biryani (₹2,89,983) bring in the most item revenue. Burger sells the most units (728). Desserts brings in the least revenue (₹1,28,095).
- **Revenue leakage:** About 19% of gross order value is lost to cancellations and refunds, which makes it the biggest lever for growing net sales.
- **Funnel:** The largest drop-off is from add-to-cart to checkout (66.1% continue). The other steps run between 73% and 82%.
- **A/B test:** Variant converts at 99.2% and Control at 98.0% (250 customers each). Both groups are close to 100%, so the difference is **not meaningful**.

---

## Workbook Structure

| Sheet | Rows | Purpose |
|---|---:|---|
| `Summary` | — | Interactive dashboard with filters, KPIs, tables, charts, and notes |
| `customers` | 500 | Customer details: city, signup date, and segment |
| `products` | 24 | Menu items with category, price, and restaurant |
| `orders` | 1,800 | Order-level transactions: status, charges, refunds, and net sales |
| `order_items` | 3,628 | Line items for each order |
| `events` | 18,945 | Session-level clickstream events (funnel steps) |
| `ab_test` | 500 | A/B test group assignment and outcome for each customer |
| `row_counts` | 6 | Row-count reference for each table |
| `validation` | 9 | Automated data-integrity checks (all PASS) |
| `Filter_calc` | — | **Hidden** helper sheet that holds the filter logic. **Do not delete it.** |

---

## Data Model

```
customers (customer_id) ──┬──< orders (order_id) ──< order_items >── products (product_id)
                          ├──< events (session_id, order_id)
                          └─── ab_test (customer_id)
```

- `orders.customer_id` → `customers.customer_id`
- `order_items.order_id` → `orders.order_id`
- `order_items.product_id` → `products.product_id`
- `events.customer_id` → `customers.customer_id`, and `events.order_id` → `orders.order_id` (only on `order` events)
- `ab_test.customer_id` → `customers.customer_id` (one row per customer)

---

## Data Dictionary

<details>
<summary><b>customers</b></summary>

| Column | Description |
|---|---|
| `customer_id` | Unique customer identifier |
| `customer_name` | Customer name (anonymised, e.g. `Customer_1`) |
| `city` | Customer's home city |
| `signup_date` | Date the customer signed up |
| `segment` | `premium` or `standard` |
</details>

<details>
<summary><b>products</b></summary>

| Column | Description |
|---|---|
| `product_id` | Unique product identifier |
| `product_name` | Menu item name |
| `category` | Biryani, Burger, Chinese, Desserts, Pizza, or South Indian |
| `price` | Unit price (₹) |
| `restaurant` | Restaurant name |
</details>

<details>
<summary><b>orders</b></summary>

| Column | Description |
|---|---|
| `order_id` | Unique order identifier |
| `customer_id` | Customer who placed the order |
| `session_id` | Session that led to the order |
| `order_date` | Order timestamp |
| `amount` | Gross order value (₹) |
| `status` | `Completed`, `Cancelled`, or `Refunded` |
| `city` | Delivery city |
| `charged_amount` | Amount charged (0 for cancelled orders) |
| `refund_amount` | Amount refunded |
| `net_sales` | `charged_amount − refund_amount` |
</details>

<details>
<summary><b>order_items</b></summary>

| Column | Description |
|---|---|
| `order_id` | Parent order |
| `product_id` | Product ordered |
| `quantity` | Units ordered |
| `unit_price` | Price per unit (₹) |
| `line_total` | `quantity × unit_price` |
</details>

<details>
<summary><b>events</b></summary>

| Column | Description |
|---|---|
| `event_id` | Unique event identifier |
| `customer_id` | Customer |
| `session_id` | Session identifier |
| `event_time` | Event timestamp |
| `event_name` | `visit`, `view_restaurant`, `add_to_cart`, `checkout`, or `order` |
| `order_id` | Linked order (only on `order` events) |
| `event_date` | Event date |
</details>

<details>
<summary><b>ab_test</b></summary>

| Column | Description |
|---|---|
| `customer_id` | Customer |
| `ab_group` | `Control` or `Variant` |
| `converted` | 1 if the customer converted |
| `purchased` | 1 if the customer purchased |
| `exposed` | 1 if the customer was exposed to the test |
</details>

---

## Metric Definitions

| Metric | Formula |
|---|---|
| Total orders | Count of orders that match the active filters |
| Gross order value | Sum of `orders.amount` |
| Refunds | Sum of `orders.refund_amount` |
| Net sales | Sum of `orders.net_sales` (charged − refunded) |
| Net as % of gross | Net sales ÷ gross order value |
| Average order value (AOV) | Gross order value ÷ total orders |
| Customers who ordered | Distinct customers with at least one order that matches the filters |
| Cancel + refund rate | (Cancelled + Refunded orders) ÷ total orders |
| Funnel step % | Sessions at a step ÷ sessions at the previous step |
| Visit → order | Order sessions ÷ visit sessions |
| A/B conversion rate | Converted customers ÷ customers in the group |
| Item revenue (gross) | Sum of `order_items.line_total` |

---

## How the Filters Work

The hidden `Filter_calc` sheet gives every row in each data table a flag of `1` (row is in the filter) or `0` (row is out of the filter). It builds these flags from `IF`, `AND`, `OR`, `INDEX/MATCH`, and `COUNTIFS`. The `Summary` sheet then adds up only the flagged rows with `COUNTIFS` and `SUMIFS`, and ranks the top customers with `LARGE` and `MATCH`.

Which filters each section responds to:

| Section | City | Segment | Month | Status | Category |
|---|:-:|:-:|:-:|:-:|:-:|
| KPIs, monthly/weekly trend, cities, top customers | ✓ | ✓ | ✓ | ✓ | ✓ |
| Food category table | ✓ | ✓ | ✓ | ✓ | ✓ |
| Sales funnel | ✓ | ✓ | ✓ | — | — |
| A/B test | ✓ | ✓ | — | — | — |

Notes:
- **Food category** keeps orders that contain at least one item from the chosen category. The category table then shows only that category's items.
- **City** means the delivery city in the order sections. In the funnel, A/B test, and top customers sections, it means the customer's home city.

---

## Data Quality Checks

The `validation` sheet records these integrity checks. All of them pass:

| Check | Result |
|---|:-:|
| Orders occur after signup | PASS |
| All customer references valid | PASS |
| All product references valid | PASS |
| Order amounts match item totals | PASS |
| Exactly one order event per order | PASS |
| Every funnel is a valid ordered prefix | PASS |
| A/B conversion matches orders | PASS |
| Cancelled orders have no charge | PASS |
| Net sales equal charges minus refunds | PASS |

---

## Getting Started

1. Clone or download this repository:
   ```bash
   git clone https://github.com/<your-username>/food-go-dashboard.git
   ```
2. Open `Food_Go_Dashboard.xlsx` in **Microsoft Excel 2019, 2021, or Microsoft 365**. Excel for the web also works.
3. Go to the `Summary` sheet and pick values from the orange filter cells.
4. If the numbers don't update, check that calculation is set to automatic: **Formulas → Calculation Options → Automatic**.

The raw tables are also in `data/` as CSV files, so you can analyse them in Python, SQL, Power BI, or Tableau without opening Excel.

---

## Repository Structure

```
food-go-dashboard/
├── Food_Go_Dashboard.xlsx      # Interactive Excel dashboard
├── README.md                   # Project documentation
├── LICENSE                     # MIT License
├── .gitignore                  # Ignores Excel temp/lock files and OS clutter
├── assets/
│   ├── dashboard_overview.png  # Screenshot of the dashboard's top half
│   └── dashboard_full.png      # Full-page dashboard screenshot
└── data/
    ├── customers.csv
    ├── products.csv
    ├── orders.csv
    ├── order_items.csv
    ├── events.csv
    └── ab_test.csv
```

---

## Tools and Skills Demonstrated

- **Microsoft Excel**: dynamic dashboard design, data validation dropdowns, conditional formatting (data bars), and charts
- **Formulas**: `COUNTIFS`, `SUMIFS`, `INDEX/MATCH`, `LARGE`, `EDATE`, `IFERROR`, `TEXT`, and array formulas
- **Analytics**: KPI design, funnel analysis, cohort and segment comparison, A/B test reading, and revenue leakage analysis
- **Data modelling**: a relational multi-table design with validated foreign keys
- **Data quality**: automated integrity checks

---

## Limitations

- The dataset is **synthetic**. It was generated for practice and portfolio use and does not represent a real company.
- The data covers about three months (1 Aug – 29 Oct 2026), and the first and last weeks are partial.
- The A/B test has very high conversion in both groups (~98–99%), so the difference between them isn't meaningful.
- The month filter has fixed values for August–October. New months need the dropdown and month formulas updated.

---

## Future Improvements

- Rebuild the dashboard in Power BI or Tableau for comparison
- Add a SQL version of the analysis using the CSV files
- Add statistical significance testing for the A/B test
- Add a customer retention and cohort analysis
- Use Excel Tables and dynamic ranges so new data is picked up automatically

---

## Author

**Akshit Reddy**
- GitHub: [@your-username](https://github.com/saikumarsimhachalam/Food-go-dashboard-using--Excel)
- LinkedIn: [your-linkedin]([[https://www.linkedin.com/in/saikumar-simhachalam)

---

## License

This project is licensed under the [MIT License](LICENSE).
