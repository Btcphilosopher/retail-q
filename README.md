# RetailIQ — Enterprise Retail Intelligence Platform

> Anglo-futurist, production-grade Python retail intelligence system.
> Inventory management · Demand forecasting · Customer analytics · Supply chain · Promotions.

---

## Architecture

```
retailIQ/
├── main.py                     # Streamlit dashboard entry point
├── requirements.txt
├── core/
│   ├── inventory.py            # SKU tracking, restock alerts, expiry risk
│   ├── customers.py            # RFM segmentation, LTV, basket analysis
│   ├── forecasting.py          # GBT demand model, scenario simulation
│   ├── supply_chain.py         # Route optimisation, warehouse allocation
│   ├── promotions.py           # Dynamic discounts, campaign generation, ROI
│   └── analytics.py            # Revenue trends, profit waterfall, KPIs
├── db/
│   └── database.py             # SQLite schema, data access, sample data
└── utils/
    ├── config.py               # Constants, store/warehouse definitions
    └── logger.py               # Rotating file + console logger
```

---

## Quick Start

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Launch the dashboard

```bash
cd retailIQ
streamlit run main.py
```

The database is created and sample data is seeded automatically on first run
(~35,000–50,000 synthetic UK retail transactions across 6 stores and 3 warehouses).

---

## Dashboard Pages

| Page | Description |
|------|-------------|
| ⬡ Executive Overview | 30-day KPIs, revenue trend, store performance, segment distribution |
| 📦 Inventory | Stock levels, restock/overstock/OOS alerts, transfer suggestions, expiry risk |
| 👤 Customers | RFM segments, LTV scoring, cohort retention matrix, basket combos |
| 📈 Forecasting | Per-SKU/store demand forecast with confidence bands + scenario comparison |
| 🚚 Supply Chain | Replenishment schedule, route optimisation, warehouse allocation, storage costs |
| 🎯 Promotions | Slow-mover identification, optimal discounting, campaign ROI, loyalty tiers |
| 📊 Analytics | Revenue BI, top products, profit waterfall, year-over-year comparison |

---

## ML Models

| Model | Purpose | Algorithm |
|-------|---------|-----------|
| Demand Forecasting | Per-SKU daily sales forecast | Gradient Boosting Regressor |
| Customer Segmentation | RFM-based cluster labelling | K-Means (k=4) |
| Anomaly Detection | Unusual purchase behaviour | Isolation Forest |

---

## Sample Data

Auto-generated on first run:
- **6 UK stores** (London, Manchester, Birmingham, Leeds, Edinburgh, Bristol)
- **3 warehouses** (Coventry, Leeds, Swindon)
- **70 SKUs** across 7 categories
- **800 customers** with loyalty tiers
- **365 days** of sales history with seasonal patterns (Christmas peak, Easter bump, summer lull)
- **8 suppliers** with variable lead times and reliability scores
- **12 sample promotions**

---

## Configuration

Edit `utils/config.py` to customise:
- Store and warehouse locations
- Restock/overstock thresholds
- ML model hyperparameters
- Category taxonomy and margins

---

## Python Requirements

- Python 3.11+
- All open-source dependencies (see `requirements.txt`)
