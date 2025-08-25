# ERP in Higher Education + SAP S/4HANA Case — MS211 Group Project (2023)

**Course:** MS211 Managing Business Processes & Information Systems  
**Type:** Group report + hands-on SAP S/4HANA (Global Bike)  
**Focus:** (1) ERP in universities (benefits, risks, success factors) • (2) SAP PP end‑to‑end case (MRP, production, costing)

## TL;DR
- **Part 1 — ERP & Universities:** ERP can streamline admin, data visibility, and cross‑functional processes (HR, finance, student records). Risks include cost overruns, poor fit, customisation debt, change resistance, and weak governance.
- **Part 2 — SAP Case:** Completed a full **Production Planning & Execution (PP)** cycle in S/4HANA (Global Bike): master data → SOP → MPS/MRP → production order → GI/GR → settlement.

## Part 1 — ERP in Higher Education (Summary)
**Benefits**
- Single source of truth; fewer silos (HR, Finance, Student, Research).
- Standardised processes; faster reporting; auditability and compliance.
- Improved decision‑making via real‑time data; self‑service portals.

**Challenges / Risks**
- Complex implementation; fit vs. customisation tension; integration with legacy.
- High TCO; overruns and delays without strong PMO and executive sponsorship.
- Change management & training are decisive; adoption fails without them.

**Critical Success Factors**
- Clear vision & scope; phased rollout; minimal customisations (adopt best practice).
- Strong **top management support** and cross‑department governance.
- Data migration quality; testing; user training; post‑go‑live support.

## Part 2 — SAP S/4HANA Global Bike Case (Hands‑on)
**Goal:** Experience an integrated PP cycle and understand master data, BOM, routings, and cost flow.

**Key Steps completed**
1) **Change Material Master** — MRP/Forecast parameters for DXTR bikes (DL00 plant).  
2) **Routing Updates** — assign components (frame, seat kit, wheels, etc.) to ops (0020…0100).  
3) **Display Product Group** — PG‑DXTR### with 40/30/30 split (black/silver/red).  
4) **Sales & Operations Plan** — 12‑month SOP using historical consumption; target day’s supply.  
5) **Transfer to Demand Management** — disaggregate PIRs to individual bikes.  
6) **Run MPS/MRP** — generate planned orders; review pegging and availability.  
7) **Convert to Production Order** — scheduling + reservations + release.  
8) **Post Goods Receipt (561)** — seed inventory for components to start production.  
9) **Goods Issue to Order (261)** — consume components; actual cost capture.  
10) **Confirm Order** — yield quantity; labor costs recorded.  
11) **Goods Receipt from Order (101)** — finished goods to FG; add actual value.  
12) **Cost Review & Settlement** — analyze Actual/Plan/Variance; KO88 settlement.

**What we learned**
- How MRP proposals translate to executable production orders.
- How movements (261/101) drive inventory and controlling documents.
- How settlement closes costs to cost objects and reveals variances.

## Results (Illustrative)
- Validated that correct routing/component allocation reduces delays.
- SOP + targeted day’s supply smoothed plan vs. forecast.
- Identified training/governance as top risks for ERP success in universities.

## Limitations & Next Steps
- University context varies (governance, regulation, funding); avoid one‑size‑fits‑all.
- Extend the case: add procurement (MM), capacity planning (CRP), and analytics.
- For portfolio: add screenshots of Fiori apps and stock/requirements list.

## How to use this repo
- Place any **public** report PDFs in `report/`. Remove confidential data.
- Add Simul8/SAP screenshots in `figures/`. (No student/PII data.)
- Optionally include anonymised notes of the case execution.

## Project Structure
```
.
├── README.md
├── data/               # public or synthetic data only
├── figures/            # screenshots of Fiori apps/flows
├── report/             # final report (if shareable)
└── notes/              # execution notes, checklists
```


## Acknowledgements
MS211 brief; SAP UCC Global Bike S/4HANA PP case materials.
# [README.md](https://github.com/user-attachments/files/21967510/README.md)
