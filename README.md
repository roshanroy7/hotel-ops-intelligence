# Hotel Ops Intelligence

A practical analytics project to help hotel teams monitor performance and make better operational decisions.

## Repo structure
- `data/raw/` raw inputs (not committed)
- `data/processed/` processed outputs (not committed)
- `notebooks/` analysis notebooks
- `src/` reusable Python code
- `sql/` SQL queries
- `dashboards/` dashboard files or exports
- `reports/` written outputs
- `docs/` project documentation

## Setup
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
### Step 3 Start next, create the business context doc
Run:

```bash
cat > docs/business_context.md << 'EOF'
# Business context

## Who the product is for
This project is for hotel operations and revenue teams, including a hotel general manager, an operations manager, a revenue manager, and front office leads. They need a single view of demand, occupancy, pricing, cancellations, and staffing pressure to act fast and avoid revenue loss.

## Business questions
1. Which dates in the next 30 days are at risk due to low occupancy or high cancellations?
2. Which room types and channels drive the best net revenue after cancellations and discounts?
3. Where are operational bottlenecks happening, for example high check in load, delayed room readiness, or service complaints?

## KPIs
1. Occupancy rate, daily and weekly.
2. ADR and RevPAR, with channel and room type breakdown.
3. Cancellation rate and no show rate, with lead time patterns.

## Decisions the dashboard will support
1. When to adjust prices or launch targeted promotions to fill low demand dates.
2. How to allocate inventory across channels to improve net revenue.
3. When to adjust staffing and shift planning based on forecasted arrivals and operational load.

## Project Progress

- Notebook 01: Data ingestion and quality profiling
- Notebook 02: Cancellation risk segmentation and business rules
