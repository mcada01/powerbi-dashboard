# Power BI Management Dashboard: Dulce Armonia Bakery

Interactive 2025 dashboard for a bakery, covering sales, production, waste, branches and staff. Built as a Power BI course project using a dataset provided in class. The report is in Spanish. [See the full report (PDF)](dashboard-report.pdf).

## Pages

| Page | What it shows |
|---|---|
| Sales overview | Net sales, units sold, gross margin, monthly trend and top 5 products. Filters by branch and quarter |
| Production and waste | Planned vs. produced units, order status, waste cost by product |
| Branches and channels | Net sales and budget achievement by branch and sales channel |
| Staff | Net sales by employee. Filter by role |

## Screenshots

![Main menu](screenshots/01-menu.png)

![Sales overview](screenshots/02-ventas.png)

![Production and waste](screenshots/03-produccion.png)

![Branches and channels](screenshots/04-sucursales.png)

![Staff performance](screenshots/05-empleados.png)

## Data work

- **Power Query cleaning:** trimmed and standardized text, converted prices stored as text into numbers, removed duplicate records and filtered empty rows
- **Data model:** sales and production tables linked to products, branches, employees and a calendar
- **DAX measures:** net sales, gross margin, production efficiency, waste cost, budget achievement and sales per employee

## Notes on the data

- 18 sales have no sales channel in the source and appear as blank.
- Budget achievement compares the recorded sales with 12 months of each branch's monthly budget.

## Tools

Power BI Desktop, Power Query, DAX

Open [`bakery-dashboard.pbix`](bakery-dashboard.pbix) with Power BI Desktop to explore the report.
