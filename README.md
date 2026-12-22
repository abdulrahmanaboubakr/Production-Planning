# Production Planning Model (Excel)

An end-to-end production planning model for a **fictional office-chair factory**, built entirely in Excel with live formulas. It follows the planning chain from customer demand to a Master Production Schedule, material requirements, capacity check, job sequencing, shop floor tracking and KPIs.

The goal is learning: every step is visible in its own sheet, so you can change an input and watch the effect flow through, then rebuild the same model for a different company.

> **All data is synthetic.** Items, demand, costs, routings and shop floor records were generated for this project. Results say nothing about a real plant.

This is the third project in a series, following the *Inventory* and *Demand Forecasting* projects.

## Example results (with the default data)

- **Welding is the bottleneck**, loaded above 100% in several weeks and peaking around 150%. Try a second shift or moving production to a lighter week.
- **Sequencing:** EDD gives no late jobs in the example; SPT gives the lowest average flow time.
- **KPIs:** OEE is about 73% and schedule adherence about 60%, both below their targets. Downtime is led by machine breakdowns and material shortages.

## What it covers

| Topic | Where | What it does |
|---|---|---|
| Master Production Schedule | `MPS` | Plans end-item production with a demand time fence, projected available balance (PAB) and available-to-promise (ATP) |
| Multi-level BOM | `BOM`, `Explosion` | Two-level bill of materials with scrap %, exploded week by week |
| MRP | `MRP`, `Receipts`, `Purchase Plan` | Gross and net requirements, scheduled receipts, lot sizing, lead-time offsetting, planned order releases, purchase values |
| Capacity planning | `Work Centers`, `Capacity` | Available capacity vs. load per work center and week, with overload highlighting |
| Production scheduling | `Scheduling` | Compares FCFS, SPT, EDD and Critical Ratio on a queue of jobs |
| Shop floor control | `Shop Floor` | Planned vs. actual quantity, dates, downtime and reasons |
| Production KPIs | `KPIs` | OEE, Availability, Performance, Quality, Schedule Adherence, Utilization, downtime chart |

## The fictional company

- **Products:** Standard chair (`CH-STD`) and Manager chair (`CH-MGR`)
- **Planning horizon:** 12 weeks, starting Sunday 3 January 2027
- **Work centers:** Cutting, Welding, Painting, Upholstery, Assembly
- **Items:** 16 (2 finished goods, 5 sub-assemblies and purchased level-1 parts, 9 level-2 materials)

```
CH-STD  Standard chair
├── SEAT-S   upholstered seat      ── WOOD, FOAM, FABRIC
├── BACK-S   upholstered back      ── WOOD, FOAM, FABRIC
├── BASE     metal base            ── TUBE, POWDER
├── CASTER   wheels (x5)
└── SCREW    screws (x12)

CH-MGR  Manager chair  (same structure with leather and armrests)
```

## Workbook map

Follow the sheets in this order:

1. `Guide` – Guide: what each sheet answers, five practice exercises, and steps to adapt the model
2. `Items` – master data: Make/Buy, lead time, lot size, safety stock, on hand, unit cost
3. `BOM` – parent, component, quantity per unit, scrap %
4. `Demand` – forecast and confirmed customer orders per week
5. `Receipts` – scheduled receipts (open orders already placed)
6. `MPS` – master production schedule
7. `Explosion` – BOM explosion per week
8. `MRP` – time-phased MRP per component
9. `Purchase Plan` – weekly purchase quantities and values
10. `Work Centers` – machines, shifts, efficiency, and routings
11. `Capacity` – load vs. capacity per work center
12. `Scheduling` – priority rules comparison
13. `Shop Floor` – actual execution log
14. `KPIs` – performance indicators

Colour convention: **blue text on yellow = inputs you can change**, black = formulas.

## Key formulas

| Concept | Formula |
|---|---|
| Demand (MPS) | Inside the time fence: customer orders. After it: `MAX(forecast, customer orders)` |
| Projected available (PAB) | `previous PAB + MPS − demand` |
| MPS proposal | If PAB would fall below safety stock, produce enough to restore it, rounded up to the lot size |
| ATP (after safety stock) | `on hand + cumulative MPS − cumulative customer orders − safety stock`, computed per production batch |
| BOM requirement | `parent release × quantity per unit × (1 + scrap %)` |
| Net requirement | `MAX(0, gross + safety stock − previous projected − scheduled receipts)` |
| Planned order release | Planned receipt shifted back by the item's lead time |
| Capacity | `machines × shifts × hours × days × utilization × efficiency` |
| Load | `(setup + quantity × run time) ÷ 60` |
| OEE | `Availability × Performance × Quality` |



## How to use

1. Open the Excel file (Excel recommended).
2. Read the `Guide` sheet, then go through the sheets in order.
3. Change any yellow cell and follow the effect through MPS → MRP → Capacity.( Hidden Rows in MPS )



## Possible extensions

- Generate scheduling jobs and shop floor planned values from the MRP output
- Add a rough-cut capacity sheet before MRP
- Spread load over lead-time weeks
- Automate BOM explosion in Python (pandas)
- Build a Power BI dashboard on the KPI data
- Connect the Demand sheet to the real forecasting project

## License

AbdulRahman Ali
