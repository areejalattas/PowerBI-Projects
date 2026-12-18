# AdventureWorks Sales & Orders Dashboard (Power BI)

An interactive **Power BI** dashboard analyzing **AdventureWorks** sales data, tracking orders, revenue, taxes, freight, and performance by territory and time.

## Dashboard Preview
![AdventureWorks Sales Dashboard](./<IMAGE_FILE_NAME>)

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
* **Tables:** `OrderDetails`, `Orders`, `Products`, `ProductSubcategories`, `ProductCategories`, `ShipMethods`, `Territories`, `Table`.
* **DAX Measures:** `Order`, `Order Details`, `Subtotal Amount`, `total Due`, `total freight`, `Total Tax Amount`.
