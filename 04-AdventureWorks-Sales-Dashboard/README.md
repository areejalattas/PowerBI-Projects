# 📊 AdventureWorks Sales & Orders Dashboard (Power BI)

Interactive Power BI report tracking sales, orders (`31K`), order details (`121.32K`), revenue (`123.22M` total due), subtotal (`109.85M`), tax (`10.19M`), shipping (`3.18M`), regional performance, and time trends.

![AdventureWorks Sales Dashboard](./AdventureWorks-Sales-Dashboard.png)

## Key Metrics (KPIs)
* **Orders:** `31K`
* **Order Details:** `121.32K`
* **Subtotal Amount:** `109.85M`
* **Total Due:** `123.22M`
* **Total Tax Amount:** `10.19M`
* **Total Freight:** `3.18M`

## Visuals Included
* **Treemap:** Order Details by territory.
* **Pie Chart:** Order share by territory (led by Australia at `21.75%`).
* **Line Chart:** Order trend over time (Jul 2011 – 2014).
* **Bar Chart:** Total Orders ranked by territory.

## Data Model & Measures
* **Tables:** `OrderDetails`, `Orders`, `Products`, `ProductSubcategories`, `ProductCategories`, `ShipMethods`, `Territories`, `Table`
* **DAX Measures:** `Order`, `Order Details`, `Subtotal Amount`, `total Due`, `total freight`, `Total Tax Amount`

## Repository Files
* `Sales#006.pbix` — Power BI report file
* `supermarket_sales - Sheet1.csv` — Source dataset file
* `AdventureWorks-Sales-Dashboard.png` — Dashboard preview image (verify exact filename/extension inside `04-AdventureWorks-Sales-Dashboard`)[cite: 11, 12]
