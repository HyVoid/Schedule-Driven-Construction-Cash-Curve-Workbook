[ 🌐 عربي ](README.ar.md) | [ 🇩🇪 Deutsch ](README.de.md) | [ 🇫🇷 Français ](README.fr.md) | [ 🇳🇱 Nederlands ](README.nl.md) | [ 🇪🇸 Español ](README.sp.md) | [ 🇬🇧 English ](README.md)

# Construction Cash Flow Excel Template & Schedule-Driven S-Curve Workbook

<img width="1920" height="828" alt="Construction Cash Flow Excel Template and S-Curve Dashboard Preview" src="https://github.com/user-attachments/assets/3dedcabb-bf31-4cc6-8f10-513988fa20ed" />

> **Expert-level construction project controls, simplified into a ready-to-use Excel workbook.** Turn your Schedule of Values (bid items) and job dates into an automated **Gantt Schedule**, **Time-Phased Cash Flow Forecast**, and **Audited Project S-Curve** in minutes — built for solo contractors, small-to-midsize businesses, and newer project managers who need confident, client-ready answers without paying for complex enterprise software.

![Apache License 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)
![Platform](https://img.shields.io/badge/Platform-Browser%20Demo%20%2B%20Microsoft%20Excel-informational.svg)
![Tool Type](https://img.shields.io/badge/Tool-Project%20Controls%20%26%20Cash%20Flow%20Forecasting-success.svg)

> **Explore how schedule-driven cash flow works in the free 2-minute browser sandbox below. When you are ready to run real jobs offline, keep private bid data on your own PC, and reuse a battle-tested master template across every project, get the full Excel workbook.**
>
> **🌐 Test the Logic Free (2-Min Web Sandbox)** → [Launch the Interactive Construction Cash Flow Web Demo](https://hyvoid.github.io/Schedule-Driven-Construction-Cash-Curve-Workbook/)
>
> **📥 Get the Full Reusable Excel Workbook (.xlsx)** → [View Full Details & Download on Theseus Workshop](https://theseusworkshop.com/l/cfiphb?utm_source=github&utm_medium=github_readme&utm_campaign=cash_curve) *(One-time purchase · No monthly SaaS fees · Actively maintained & bug-fixed)*

---

## The Industry Law Behind Construction Cash Flow (And 3 Costly Beginner Blind Spots)

If you have ever won a profitable job on paper — only to feel a sudden working-capital squeeze halfway through construction — you have already run into the first law of construction finance:

> **Cash flow follows overlapping trade schedules, never calendar averages.**

Whether you are an independent contractor managing your first commercial build, a small business owner wearing five hats, or a project manager stepping up to larger bids, hand-built spreadsheets routinely fail because of **three predictable blind spots**:

### 1. The "Flat Average" Blind Spot (Why Dividing by Months Hides the Cash Cliff)

Imagine winning a **$600,000, 6-month project**. Intuitively, it feels natural to budget **$100,000 per month** in work and expected billing.

In real construction, project value almost always moves along a **Construction S-Curve**:

- **Early Phase (Mobilization & Permits):** Slow spend and light billings.
- **Middle Phase (Peak Trade Overlap):** Sitework, concrete, framing, and MEP rough-in run side by side. A single month can easily demand **$180,000–220,000** in labor, subcontractors, and material float.
- **Late Phase (Finishes & Punch List):** Activity tapers down toward 100% completion.

When you forecast with flat monthly averages, you do not see your **peak cash month** coming until subcontractor invoices are already sitting on your desk.

### 2. The "Two-File Drift" Blind Spot (Schedule Here, Cash Forecast There)

On an active jobsite, start dates slip and change orders happen. When your Gantt schedule lives in one sheet and your cash curve lives in another, pushing *"Foundation"* back by two weeks never updates your monthly cash forecast. Within a month, your schedule tells one story, your cash sheet tells another, and your working-capital decisions are based on stale numbers.

### 3. The "Smooth Fake Curve" Blind Spot (Visuals That Hide Broken Math)

Dragging formulas manually across 20+ weekly or monthly columns is tedious and fragile. One missed cell, shifted reference, or overlooked bid item can quietly drop **$25,000** from your forecast — or double-count a milestone. The chart still *looks* like a clean S-curve, until an owner, lender, or senior reviewer notices your time-phased numbers no longer add up to 100% of the contract.

---

## Why "Understanding the Theory" Is Easy — But Building It Yourself Breaks

Once you see those three blind spots, the core principle sounds deceptively simple: *"Just spread each bid item's dollar value across the weeks or months it runs, and sum each column."*

So why do so many smart contractors and project managers lose an entire weekend trying to build this in Excel — only to end up with a fragile sheet they still do not fully trust?

**Because construction cash flow looks like a single decision, yet getting it right requires 7 interacting factors to stay perfectly synchronized at the same time:**

| Cross-Interacting Factor | What Goes Wrong in a DIY Spreadsheet | How This Workbook Handles It Automatically |
| :--- | :--- | :--- |
| **1. Partial Period Overlaps** | A task running from *Jan 24 to Mar 5* touches 3 calendar months (or 7 weeks). Manual `IF` formulas frequently miscount boundary days or drop partial periods. | Evaluates strict interval-overlap logic (`Period End >= Item Start` AND `Period Start <= Item Finish`) across every item and period. |
| **2. Weekly vs. Monthly Boundaries** | Switching a 14-week job to a 14-month job forces you to rebuild column headers, date math (`+7` vs. `EOMONTH`), and chart ranges from scratch. | One setting in `00_CONFIG` dynamically regenerates the entire timeline and recalculates every matrix cell without touching a formula. |
| **3. Different Billing / Release Rules** | Some jobs bill linearly across active periods; milestone-heavy tasks release 100% at completion. Hardcoding one rule breaks when contract terms change. | Supports instant switching between **Rule 1 (Linear Pro-Rata)** and **Rule 2 (Lump-Sum at Completion)** centrally. |
| **4. Dynamic Project Scaling** | Adding 15 new bid rows or extending the finish date by 2 months silently breaks fixed `SUM` ranges and leaves new rows outside the S-curve. | Modern Excel dynamic arrays (`MAKEARRAY`, `SCAN`, `BYCOL`) auto-expand vertically and horizontally as your project grows. |
| **5. Value-Based vs. Manual Progress Weights** | Calculating physical planned progress (%) alongside dollar cash flow usually requires maintaining a second parallel weighting table. | Automatically normalizes period dollars into planned progress (`0%` to `100%`), with optional manual weight overrides when required. |
| **6. Dirty Input Protection** | One accidentally inverted date (Finish < Start), missing amount, or blank description can quietly poison downstream sums without raising an alarm. | Built-in row-level validation flags malformed rows immediately in `01_INPUT` before they corrupt your forecast. |
| **7. Penny-Exact Bid Reconciliation** | Rounding across dozens of periods can cause your time-phased total to drift from the signed contract value — hurting credibility with owners or banks. | Continuously audits `Original Bid Total = Time-Phased Engine Total` and `Final Cumulative Progress = 100.00%`, outputting a clear **`PASS / CHECK`** badge. |

This is the exact gap between **knowing a concept** and **having a dependable decision tool**. You do not need to become an Excel formula engineer just to know when your cash will get tight — you need expert-level logic already wired, tested, and ready to use the moment a new bid hits your desk.

---

## How the Schedule-Driven Architecture Works

Instead of maintaining separate schedule and finance spreadsheets, this workbook treats your **bid-item register and planned dates** as the **Single Source of Truth**. Enter your job data once, and one protected calculation engine drives both management views and the audit check simultaneously:

```text
Your Bid List (Schedule of Values) + Planned Start & End Dates
                            │
                            ▼
          Automated Schedule-Driven Excel Engine
                            │
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
  Gantt Schedule      Cash Flow S-Curve    100% Bid Audit
 (When work runs)    (Peak cash periods)  (PASS / CHECK)
```

### Everyday DIY Spreadsheets vs. This Workbook

| Real-World Challenge | Hand-Built Spreadsheets | This Schedule-Driven Workbook |
| :--- | :--- | :--- |
| **Spotting Peak Cash Demand** | Flat averages hide trade overlap until cash is already tight. | **Peak Period Callout:** Instantly pinpoints the exact week or month with the highest cash/value demand. |
| **Updating After Schedule Slips** | Moving one start date means manually re-editing cash columns. | **Instant Propagation:** Change a date once; Gantt bars, cash forecast, and S-curve update together. |
| **Reusing on Different Job Sizes** | Rebuilding columns and dragging formulas for every new estimate. | **Plug-and-Play Scaling:** Paste a 6-week job or an 18-month job and the timeline adapts automatically. |
| **Presenting to Owners & Banks** | Messy working tabs and hidden formula errors undermine trust. | **Executive-Ready Dashboards:** Clean, printable Gantt & S-Curve views backed by an explicit `Audit: PASS` check. |
| **Software Cost & Complexity** | $300–1,000+/month enterprise platforms packed with unused features. | **Accessible, One-Time Excel Tool:** No subscriptions, no macros, no 3-week onboarding. |

---

## From Raw Bid Sheet to Client-Ready S-Curve in 4 Steps

Designed so you can open it on a busy morning and walk into an afternoon review looking completely prepared:

1. **Set Your Job Rules (`00_CONFIG`)**  
   Pick your currency symbol, reporting granularity (**Weekly** or **Monthly**), and billing allocation rule (**Linear Pro-Rata** vs. **Lump-Sum at Completion**).

2. **Paste Your Schedule of Values (`01_INPUT`)**  
   Drop in your project header and bid list: *Item Code, Description, Contract Amount, Planned Start Date,* and *Planned Completion Date*. Automatic row checks flag typos or inverted dates immediately.

3. **Review Your Auto-Generated Dashboards (`03_MODULE_A` & `04_MODULE_B`)**  
   - **Module A (Schedule & Gantt View):** Displays active trade timelines, dynamic Gantt bars, period progress weights, and cumulative planned progress (%).
   - **Module B (Cash Flow & S-Curve View):** Summarizes Total Contract Value, Project Duration, **Peak Period Planned Value**, and a clean vertical S-curve reporting table ready for print or PDF export.

4. **Confirm `Audit: PASS` & Reuse Across Every Bid**  
   Verify the built-in reconciliation check shows **`PASS`** and **`100.00%`**, save a clean project baseline, and keep the master file ready for your next estimate.

---

## Try the Free Demo vs. Get the Full Excel Workbook (.xlsx)

Want to verify how the schedule-to-cash engine behaves before committing? Test the logic in your browser first, or inspect the tab layout in Google Sheets.

| Capability | Free Browser Web Demo | Google Sheets Layout Preview | Full Excel Workbook (`.xlsx`) |
| :--- | :--- | :--- | :--- |
| **Best For** | Testing the S-curve logic in 2 minutes | Quick visual look at tabs & layout | Real bids, active jobs & client/lender reports |
| **Offline Bid & Margin Privacy** | Runs in browser | Cloud read-only preview | **100% Offline — confidential pricing stays on your PC** |
| **Save & Reuse Unlimited Projects** | Session-only sandbox | Read-only preview | **Yes — unlimited local project copies** |
| **Complete Dynamic Array Engine** | Simplified web version | Static preview\* | **Full native Excel engine + automated audit controls** |
| **Printable Gantt & S-Curve Views** | Basic screen view | Preview only | **Yes — clean views for owners, lenders & AIA prep** |
| **Pricing & Maintenance** | Free | Free | **One-time purchase · Ongoing bug fixes & updates** |

- **🌐 Test the Logic Free:** [Launch Interactive Browser Sandbox](https://hyvoid.github.io/Schedule-Driven-Construction-Cash-Curve-Workbook/)
- **👀 Inspect the Tab Structure:** [View Read-Only Preview on Google Sheets](https://docs.google.com/spreadsheets/d/1cosaKeNFCte7ThkHfIxc985elPG_3twP/edit?usp=sharing&ouid=108770714531989318327&rtpof=true&sd=true)
  > *\*Compatibility Note: To eliminate manual formula dragging, the real `.xlsx` workbook uses modern Microsoft Excel dynamic array functions (`MAKEARRAY`, `SCAN`, `LET`, `HSTACK`). Google Sheets does not support all of these native Excel functions in preview mode, which may cause `#NAME?` warnings in the read-only link. In **Microsoft Excel 365 or Excel 2021+ (Windows/Mac)**, all formulas calculate cleanly and automatically.*
- **📥 Ready to Run This on Real Jobs?** → [**Get the Complete Reusable Excel Workbook (.xlsx)**](https://theseusworkshop.com/l/cfiphb?utm_source=github&utm_medium=github_readme&utm_campaign=cash_curve)

---

## Who This Tool Is Built For (And What It Is Not)

This workbook is built for practitioners doing real work without a corporate project-controls department behind them:

- **Solo Contractors & Independent Builders:** Protect your working capital by seeing exactly when subcontractor payouts and material orders will peak — before you sign the contract.
- **Small & Midsize General Contractors:** Align trade schedules with expected progress billings and present clean, professional S-curves to owners and lenders.
- **Newer & Growing Project Managers:** Step into project reviews with executive-grade, reconciled reports in 10 minutes — gaining confidence without burning weekends troubleshooting formulas.
- **Estimators & Pre-Construction Leads:** Stress-test whether a bid's timeline creates an unmanageable mid-project cash crunch before submitting your number.

> **Honest Scope Check:** This workbook is deliberately focused — one project, one bid-item source, one calculation engine, and two clear management views. It is **not** designed to replace Primavera P6, QuickBooks, or a full construction ERP. It exists for the exact real-world gap where a project has too many moving parts to eyeball in your head, yet not enough complexity to justify a $300+/month software subscription.

---

## About Theseus Workshop

**Theseus Workshop** was founded on a simple mission: **turn expert-level industry frameworks into straightforward, affordable Excel tools that everyday business owners, solo operators, and growing teams can use immediately.**

Professional commercial decisions — whether forecasting construction cash flow, auditing supply chain landed costs, balancing shop-floor capacity, or verifying operational compliance — should not be locked behind enterprise software budgets or years of spreadsheet engineering.

Every workbook in our catalog is built around three commitments:

1. **Built on Real Industry Logic:** Grounded in practitioner workflows, audit invariants, and edge-case protection — not cosmetic templates.
2. **Ready Out of the Box:** Paste your operational numbers and get clear, decision-ready answers in minutes, so you spend a little and get real leverage.
3. **Actively Maintained for Long-Term Trust:** We continuously refine workflows and fix reported edge cases so your toolkit remains reliable job after job.

---

## Technical Details & Formula Transparency

<details>
<summary><strong>Click to expand: Full 5-sheet architecture, dynamic array formulas, data flow & audit logic (for technical reviewers & Excel practitioners)</strong></summary>

### Workbook Architecture

The workbook uses a **1-1-2 architecture**:

- **1 configuration/control layer** — `00_CONFIG`
- **1 input layer** — `01_INPUT`
- **1 calculation engine** — `02_ENGINE`
- **2 presentation views** — `03_MODULE_A` and `04_MODULE_B`

The central design principle is that the calculation engine acts as the **Single Source of Truth (SSOT)** for the time-phased project model. Module A and Module B do not independently reconstruct the schedule or cash curve; they consume the engine outputs directly.

```text
                    External Bid / Schedule Data
                              │
                              ▼
                 ┌──────────────────────────┐
                 │       01_INPUT           │
                 │   Bid Items & Dates      │
                 └────────────┬─────────────┘
                              │
                              │ referenced
                              ▼
        ┌───────────────────────────────────────────┐
        │                02_ENGINE                   │
        │                                             │
        │  Unified Timeline                           │
        │  Time-Phased Allocation                     │
        │  Progress Aggregation                       │
        │  Reconciliation & Integrity Checks          │
        └───────────────────┬─────────────────────────┘
                            │
                 ┌──────────┴──────────┐
                 ▼                     ▼
       ┌──────────────────┐   ┌─────────────────────┐
       │ 03_MODULE_A      │   │ 04_MODULE_B         │
       │ Schedule / Gantt │   │ Value / Cash Curve  │
       │ Planned Progress │   │ Period Value / S    │
       └──────────────────┘   └─────────────────────┘

                 ▲
                 │
       ┌─────────┴─────────┐
       │    00_CONFIG      │
       │ Currency          │
       │ Time Scale        │
       │ Allocation Rule   │
       │ Tolerance         │
       │ Warning Limit     │
       └───────────────────┘
```

### Workbook Layers

| Sheet | Role | Primary User | Core Responsibility |
| :--- | :--- | :--- | :--- |
| `00_CONFIG` | Control Layer | Model maintainer / analyst | Central parameters and audit thresholds |
| `01_INPUT` | Data Input Layer | Project manager / estimator | Project metadata and bid-item schedule |
| `02_ENGINE` | Calculation Layer | Protected backend | Timeline, allocation matrix, aggregation, reconciliation |
| `03_MODULE_A` | Presentation Layer | Project manager / superintendent / reviewer | Schedule and Gantt-style progress view |
| `04_MODULE_B` | Presentation Layer | Management / owner / finance | Planned value, peak period, and S-curve view |

The source blueprint explicitly separates these five sheets to prevent cross-layer contamination and duplicate data entry.

### Core Data Flow

```text
Configuration
     │
     ▼
Input & Validation
     │
     ▼
Timeline Generation
     │
     ▼
Item × Period Allocation Matrix
     │
     ├───────────────┐
     ▼               ▼
Progress View     Cash/Value View
     │               │
     └───────┬───────┘
             ▼
       Audit / Reconciliation
```

### `00_CONFIG` — Control Layer

The configuration layer centralizes five model parameters so business constants are never hardcoded into downstream formulas:

| Parameter | Purpose | Example |
| :--- | :--- | :--- |
| `CFG_CURRENCY` | Reporting currency symbol | `$` |
| `CFG_TIME_SCALE` | Timeline granularity | `Weekly` |
| `CFG_ALLOC_RULE` | Time-phasing method | `1` |
| `CFG_ROUND_TOLER` | Reconciliation tolerance | `0.01` |
| `CFG_WARN_LIMIT` | Warning threshold | `0.00` |

### `01_INPUT` — Project and Bid-Item Input

Project-level metadata includes `Project_Name`, `Contract_Number`, `County_Location`, `Contractor_Name`, and `Schedule_Data_Date`.

The bid-item table contains `Bid_Item_Code`, `Bid_Item_Description`, `Bid_Item_Amount`, `Planned_Start_Date`, `Planned_Completion_Date`, and optional `Manual_Weight_Pct`. The sheet automatically derives `Calculated_Duration_Days`, `Calculated_Weight_Pct`, and `Row_Validation_Status`.

### Input Validation

```text
Missing description
        │
        ├── FAIL → "Item description missing"
        │
Valid amount?
        │
        ├── FAIL → "Amount must be > 0"
        │
Valid dates?
        │
        ├── FAIL → "Start/end date missing"
        │
Completion >= Start?
        │
        ├── FAIL → "Completion before start"
        │
        ▼
      PASS
```

### `02_ENGINE` — Single Calculation Source

The engine determines the project's earliest start and latest completion date, generates the dynamic weekly or monthly timeline, allocates every valid bid item across active periods, calculates period/cumulative totals and progress percentages, and runs continuous reconciliation checks.

#### Dynamic Timeline Generation

```excel
=SEQUENCE(1, $C$3, 1, 1)
```

```excel
=LET(
    p_seq, I8#,
    scale, '00_CONFIG'!$C$4,
    IF(
        scale="Weekly",
        $B$3 + (p_seq - 1) * 7,
        EDATE(DATE(YEAR($B$3), MONTH($B$3), 1), p_seq - 1)
    )
)
```

#### Time-Phased Allocation Logic

A period is active for a bid item when `Period End >= Item Start` AND `Period Start <= Item Finish`.

- **Rule 1 — Linear Pro-Rata:** `Period Allocation = Bid Item Amount ÷ Number of Active Periods`
- **Rule 2 — Lump-Sum at Completion:** `100%` of item amount in the completion period; `0` otherwise.

#### Two-Dimensional Allocation Matrix & Period Aggregation

The item-by-period matrix is built dynamically with `MAKEARRAY`, aggregated per period via `BYCOL`, and accumulated into the S-curve via `SCAN`:

```excel
=LET(
    n_cols, COLUMNS(I8#),
    n_rows, ROWS(A17#),
    matrix, TAKE(
        I17:INDEX(17:1048576, 17+n_rows-1, 9+n_cols-1),
        n_rows,
        n_cols
    ),
    BYCOL(matrix, LAMBDA(col, SUM(col)))
)
```

```excel
=LET(
    p_vals, I11#,
    SCAN(0, p_vals, LAMBDA(prev, curr, prev + curr))
)
```

```excel
=LET(
    cum_vals, I13#,
    total_val, $B$6,
    IF(total_val>0, cum_vals / total_val, 0)
)
```

### `03_MODULE_A` & `04_MODULE_B` — Dynamic Reporting Views

- **Module A (`03_MODULE_A`)** renders a dynamic text-matrix Gantt chart that expands automatically with additional bid items and project periods — no manually positioned drawing shapes.
- **Module B (`04_MODULE_B`)** transforms horizontal engine arrays into a vertical management report using a single dynamic-array formula:

```excel
=LET(
    p_seq, TRANSPOSE('02_ENGINE'!$I$8#),
    p_starts, TRANSPOSE('02_ENGINE'!$I$9#),
    p_ends, TRANSPOSE('02_ENGINE'!$I$10#),
    period_vals, TRANSPOSE('02_ENGINE'!$I$11#),
    cum_vals, TRANSPOSE('02_ENGINE'!$I$13#),
    cum_pcts, TRANSPOSE('02_ENGINE'!$I$14#),
    p_labels, "Week " & p_seq,
    date_ranges,
        TEXT(p_starts, "yyyy-mm-dd")
        & " ~ "
        & TEXT(p_ends, "yyyy-mm-dd"),
    HSTACK(
        p_labels,
        date_ranges,
        period_vals,
        cum_vals,
        cum_pcts
    )
)
```

### Audit Architecture

The workbook enforces two invariants simultaneously (`Original Bid Total = Time-Phased Engine Total` within configured tolerance, and `Final Cumulative Progress = 100.00%`):

```text
                    ┌───────────────────────┐
                    │ Original Bid Total    │
                    └──────────┬────────────┘
                               │
                               ▼
                    ┌───────────────────────┐
                    │ Time-Phased Total     │
                    └──────────┬────────────┘
                               │
                               ▼
                    ┌───────────────────────┐
                    │ Variance within       │
                    │ configured tolerance? │
                    └──────────┬────────────┘
                               │
                               ▼
                    ┌───────────────────────┐
                    │ Final cumulative      │
                    │ progress = 100%?      │
                    └──────────┬────────────┘
                               │
                     ┌─────────┴─────────┐
                     ▼                   ▼
                  PASS                 CHECK
```

</details>

---

## Complete Your Commercial Decision Toolkit

**Theseus Workshop** builds ready-to-use Excel decision toolkits across **Construction, Cash Flow Management, Supply Chain, Lean Manufacturing, and Operational Compliance** — so small businesses and everyday operators can solve real workflow bottlenecks without enterprise software overhead.

### Construction & Project Cash Flow Series

- **[commercial-hvac-plumbing-bid-estimator](https://github.com/HyVoid/commercial-hvac-plumbing-bid-estimator)** — *What is a defensible, auditable bid price for this commercial MEP project?* — Estimate and track commercial MEP project costs cleanly from takeoff to final bid submission.
- **[crew-scheduling-excel-template](https://github.com/HyVoid/crew-scheduling-excel-template)** — *Will my current crew handle the workload when project dates shift and overlap?* — Forecast field crew demand and staffing gaps across a 12-month horizon.
- **[project-time-tracking-excel-template](https://github.com/HyVoid/project-time-tracking-excel-template)** — *Which active jobs are drifting on labor cost or margin?* — Analyze project labor cost allocation and real profitability across active project portfolios.
- **[workforce-planning-payroll-excel-dashboard](https://github.com/HyVoid/workforce-planning-payroll-excel-dashboard)** — *Are we burning through contracted hours faster than planned before overtime spirals?* — Consolidate payroll spending, contracted hours, overtime ratios, and workforce utilization.

<details>
<summary><strong>Explore More Theseus Workshop Toolkits (Supply Chain · Lean Manufacturing · Compliance & SMB Operations)</strong></summary>

#### Supply Chain & Lean Manufacturing
- **[landed-cost-calculator-excel](https://github.com/HyVoid/landed-cost-calculator-excel)** — *Why does SKU-level landed cost differ from freight quotes, and which allocation method is eroding margin?* — Reconcile landed cost calculations to their underlying accounting logic.
- **[warehouse-billing-excel-template](https://github.com/HyVoid/warehouse-billing-excel-template)** — *Are warehouse billing charges accurate and traceable to operational records?* — Convert storage, handling, and transport records into auditable customer billing statements.
- **[shop-floor-mrp-kanban-excel-system](https://github.com/HyVoid/shop-floor-mrp-kanban-excel-system)** — *Will our shift-level production schedule run without line-stop material shortages?* — Calculate BOM-driven material requirements and Kanban replenishment signals from shift schedules.
- **[manufacturing-capacity-planning-template](https://github.com/HyVoid/manufacturing-capacity-planning-template)** — *Is labor capacity being utilized efficiently or do we need different staffing?* — Turn production plans and labor data into capacity utilization and staffing decisions.
- **[cin7-excel-reporting-template](https://github.com/HyVoid/cin7-excel-reporting-template)** — *What does Cin7 inventory and operations data say about true business performance?* — Translate Cin7 exports into actionable commercial insights.

#### Compliance, Audits & Small Business Operations
- **[Caf-audit-tool-for-efficient-reviews](https://github.com/HyVoid/Caf-audit-tool-for-efficient-reviews)** — *Which operational dimension is leaking the most revenue and needs immediate action?* — Turn structured cafe audit observations into weighted scores and corrective action lists.
- **[hoa-budget-accounting-spreadsheet](https://github.com/HyVoid/hoa-budget-accounting-spreadsheet)** — *Are HOA funds allocated accurately and staying compliant with the approved budget?* — Categorize transactions and generate budget variance reports for HOA financial governance.
- **[Restaurant-Menu-Configuration-Modifier-Pricing-Toolkit](https://github.com/HyVoid/Restaurant-Menu-Configuration-Modifier-Pricing-Toolkit)** — *Is the menu priced consistently across every modifier combination and size?* — Govern menu configuration, modifier pricing rules, and POS-ready data in one source of truth.
- **[rental-property-management-excel-template](https://github.com/HyVoid/rental-property-management-excel-template)** — *Which rental units are quietly losing revenue through undetected vacancy?* — Turn booking records into live occupancy status and turnover alerts.
- **[employee-performance-dashboard-excel](https://github.com/HyVoid/employee-performance-dashboard-excel)** — *Which projects and deliverables are at risk before deadlines pass?* — Connect annual planning, execution tracking, and weighted performance evaluation.
- **[homeowner-management-excel-template](https://github.com/HyVoid/homeowner-management-excel-template)** — *What is the true total cost of homeownership including hidden expenses?* — Integrate mortgage, utilities, maintenance, and capital improvements into one cash view.
- **[wedding-planner](https://github.com/HyVoid/wedding-planner)** — *Which vendor tasks, costs, and timelines need coordination?* — Manage vendors, task schedules, and budget control in one structured workbook.

</details>

---

## Questions, Bug Reports & Product Updates

We actively maintain **Schedule-Driven Construction Cash Curve Workbook** so every formula stays dependable on real-world projects. Use the channels below so reproducible defects stay separate from general workflow questions and feature ideas:

- **Report a reproducible technical issue:** [Open a bug report](https://github.com/HyVoid/Schedule-Driven-Construction-Cash-Curve-Workbook/issues/new?template=bug-report.yml). Include the affected workflow, Excel version, and steps to reproduce.
- **Ask a usage question:** [Theseus Workshop community Q&A](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions).
- **Suggest an improvement or request a new workflow tool:** [Share an idea](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas).
- **Follow version releases & product announcements:** [Product Updates](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates).

### Privacy & Safe Examples

Do not publish customer, supplier, employee, property-owner, traveler, tenant, transaction, booking, payment, or other confidential business information in public GitHub Issues or Discussions. Do not attach unredacted accounting exports, bank statements, invoices, contracts, identity documents, credentials, or complete operational datasets.

Use synthetic examples wherever possible. If a real-world example is necessary, remove direct and indirect identifiers and commercially sensitive values. Column names, fabricated sample rows, approximate row counts, exact error messages, and expected-versus-actual results are usually enough to reproduce a problem.

For any free browser-based demo, do not upload production data until you have independently reviewed the demo's current privacy and data-handling information and confirmed that its use is appropriate. This README does not claim that browser data is processed only on your device or is never transmitted or retained.

## License

This repository (documentation and open web demo source) is released under the **Apache License 2.0**.

See the [`LICENSE`](LICENSE) file for the full license text.
