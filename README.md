# Warehouse Forecast & Variance Analytics

> A 4-page, 25-widget analytics dashboard pairing 18 months of demand forecasts (with 90% confidence bands) against budget — $28.3M of historical revenue, $7.9M forecast, and item-level inventory risk across 10K SKUs.

**Role demonstrated:** Business / Operations Analyst (forecasting, planning & performance review)
**Platform:** Databricks · SQL · Python · Unity Catalog · AI/BI (Lakeview) Dashboards
**Data:** Built on simulated warehouse data — 100K transactions (Jan 2024 – Aug 2025), 5 warehouses, 5 categories, 10K inventory items

---

## The Business Problem

Planning cycles fail when forecast, budget, and inventory live in different tools. This project builds the full decision stack in one place: **what demand is coming (forecast), how it compares to plan (variance), and whether the network can serve it (inventory)**.

## What I Built

**Six new Unity Catalog tables** (in `workspace.default`):

| Table | Rows | Contents |
|-------|------|----------|
| `warehouse_forecast_monthly` | 190 | Historical + 18-month forecast by warehouse, with 90% confidence intervals |
| `warehouse_variance_analysis` | 190 | Budget vs. actual with status flags |
| `warehouse_category_forecast` | 950 | Category-level monthly forecast |
| `warehouse_inventory_forecast` | 10K | Item-level inventory with 30/60/90-day stock projections |
| `warehouse_kpi_summary` | 18 | KPIs across Financial, Operations, Variance, Warehouse categories |
| `warehouse_comparison` | 5 | Warehouse-level performance comparison |

**A 4-page dashboard (25 widgets, 7 metric views):**

1. **Executive Summary** — 6 KPI counters, revenue & GP trends, warehouse comparison, variance status
2. **Forecast Analysis** — revenue & GP forecasts with confidence bands, category forecast, orders vs. returns, warehouse forecast comparison
3. **Variance Analysis** — revenue/GP variance by warehouse, variance % trend, budget vs. actual, variance summary table
4. **Inventory Operations** — reorder urgency, category inventory value, stock projections, top-20 critical items, warehouse inventory summary

## Methodology

Forecast = linear trend + seasonal factors + 3.5% monthly growth + 5% noise, with 90% confidence bands. Variance flags compare actuals to budget by threshold; inventory risk projects stock cover 30/60/90 days ahead.

## Key Results (verified from the build)

| Metric | Value |
|--------|--------|
| Historical revenue analyzed | $28.3M |
| Forecast revenue (18 months) | $7.9M |
| Items needing reorder | 7,842 |
| Inventory value monitored | $550M |

## Databricks Assets

* 📊 Dashboard: [Warehouse Forecast & Variance Analytics](https://dbc-875ac339-91d1.cloud.databricks.com/dashboards/01f1cb2943e01f19bb4fa970dab3161f)
* 🗄️ Tables: `workspace.default.warehouse_forecast_monthly`, `warehouse_variance_analysis`, `warehouse_category_forecast`, `warehouse_inventory_forecast`, `warehouse_kpi_summary`, `warehouse_comparison`
* ℹ️ The dashboard definition (`Warehouse Forecast & Variance Analytics.lvdash.json`) is tracked in this repository at the root, with page images in `images/`.

## Dashboard Screenshots

Rendered from the live Unity Catalog tables behind the dashboard (`images/`):

### Page 1 — Executive Summary

![Executive Summary](images/executive_summary.png)

### Page 2 — Forecast Analysis

![Forecast Analysis](images/forecast_analysis.png)

### Page 3 — Variance Analysis

![Variance Analysis](images/variance_analysis.png)

### Page 4 — Inventory Operations

![Inventory Operations](images/inventory_operations.png)

> Note: these images are programmatic re-renders of the dashboard's widgets from the live `warehouse_*` tables (same aggregations, chart types and layout), not pixel-level UI captures — the interactive dashboard itself is linked under Databricks Assets.

## Skills Demonstrated

Time-series forecasting with confidence intervals · Budget variance analysis · Inventory planning (reorder urgency, stock projections) · Multi-page dashboard architecture · SQL metric views · Unity Catalog table design

---

*Simulated dataset — figures are illustrative of method, not actual company results.*