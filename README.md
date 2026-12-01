# The Grill — Sales & Inventory Manager

## Business Problem

The Grill needs a simple way to track inventory, record sales, and
identify popular items. This app saves records between runs and helps
the manager plan restocking. Included sales are sample demo data.

## Business Question

At what stock level should we reorder each menu item so we rarely run out?

The simulation tests this question for burgers.

## How to Run

Install Python 3 and Git, then run:

```bash
git clone https://github.com/bristonflug/python_project.git
cd python_project
python -m pip install matplotlib
python main.py
```

On Mac, use `python3` instead of `python`.

Run the app from the project folder. Close each chart window to
continue, and choose **7** to save and exit.

## Menu Options

1. View inventory
2. Add or restock an item
3. Record a sale
4. Show low-stock alerts
5. Sales report
6. Run 30-day simulation
7. Save and exit
8. Show sales charts

## Files

- `main.py` — menu and program flow.
- `inventory.py` — inventory, sales, validation, and CSV operations.
- `reports.py` — sales summaries and charts.
- `simulation.py` — burger reorder simulation.
- `inventory.csv` — item prices, stock, and reorder levels.
- `sales.csv` — recorded transactions.
- `units_by_item.png` — units sold by item.
- `units_by_day.png` — units sold by date.
- `simulation_results.png` — comparison of reorder levels.
- `.gitignore` — excludes temporary files.
- `README.md` — project instructions and explanation.

## Charts

![Units sold by item](units_by_item.png)

Shows the most popular items to help prioritize inventory monitoring.

![Units sold by date](units_by_day.png)

Shows sales volume across recorded dates to help identify busy periods.
Dates without recorded sales are omitted.

Choose **8** to refresh these charts after adding sales.

## Simulation

**Question:** When should The Grill reorder burgers?

**Method:** Each month starts with 30 burgers and lasts 30 days.
Random daily demand ranges from 5–20 burgers. When closing stock reaches
the reorder level, 30 burgers arrive the next morning. A shortage day
occurs when demand exceeds stock.

The simulation runs 1,000 months for each reorder level of
5, 10, 15, 20, and 25. It recommends the lowest level averaging
fewer than 0.5 shortage days per month.

![Reorder simulation results](simulation_results.png)

**Recommendation:** Reorder at **20 burgers or fewer**. Under these
settings, this is the lowest tested level meeting the target,
with zero shortage days.

**Trade-off:** Earlier ordering reduces shortages but increases stock
on hand. Storage costs, spoilage, and delivery fees are not modeled.

**Assumption:** Deliveries always arrive the next morning. Delays or
different demand patterns could change the recommendation.

The simulation uses separate stock values and leaves saved inventory
and sales unchanged.

## Author

Briston Flug