[ 🌐 عربي ](README.ar.md) | [ 🇩🇪 Deutsch ](README.de.md) | [ 🇫🇷 Français ](README.fr.md) | [ 🇳🇱 Nederlands ](README.nl.md) | [ 🇪🇸 Español ](README.sp.md) | [ 🇬🇧 English ](README.md)

# Construction Cash Flow Excel Template & Automated S-Curve Workbook

<img width="1920" height="828" alt="image" src="https://github.com/user-attachments/assets/3dedcabb-bf31-4cc6-8f10-513988fa20ed" />

> **Turn your Schedule of Values (bid items) and job dates into an automated Construction Cash Flow Forecast, Gantt Schedule, and Project S-Curve in minutes.** Built for small-to-midsize contractors, estimators, and project managers who want clear, client-ready financial baselines in Excel — without paying $300+/month for complex enterprise software.

![Apache License 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)
![Platform](https://img.shields.io/badge/Platform-Excel%20%2B%20Free%20Web%20Demo-informational.svg)
![Tool Type](https://img.shields.io/badge/Tool-Construction%20Cash%20Flow%20%26%20S--Curve-success.svg)

> **Start by testing the schedule-to-cash logic in the free browser demo below. Ready to run real jobs offline, keep local audit trails, and reuse the tool across every bid? Grab the complete Excel workbook.**
>
> **🌐 Test the Logic Free (2-Min Web Sandbox)** → [Launch the Interactive Construction Cash Flow Web Demo](https://hyvoid.github.io/Schedule-Driven-Construction-Cash-Curve-Workbook/)
> 
> **📥 Get the Full Excel Workbook (.xlsx)** → [View Full Features & Download the Reusable Excel Template on Theseus Workshop](https://theseusworkshop.com/l/cfiphb?utm_source=github&utm_medium=GitHub%20README) *(One-time purchase · No monthly SaaS fees · Continuously maintained)*

---

## Why Most Construction Cash Flow Spreadsheets Fail (3 Costly Blind Spots)

If you have ever won a profitable job on paper — only to feel a sudden cash crunch halfway through construction — you have already met the hardest rule in construction finance: **cash follows the schedule, not the calendar average.**

Many growing contractors and newer project managers rely on hand-built spreadsheets that fall into three predictable traps:

### 1. The "Flat Average" Trap (Why Dividing Contract Value by Months Causes Cash Crunches)
Suppose you win a **$600,000, 6-month project**. A common mistake is planning for $100,000 of work and billing every month.

In real construction, work never happens in a straight line — it follows a **Construction S-Curve**:
- **Early phase (Mobilization & Permits):** Slow spend and low billings.
- **Middle phase (Peak Overlap):** Sitework, concrete, framing, and MEP rough-in collide at the same time. A single month can easily demand **$180,000–$220,000** in labor, subcontractors, and material float.
- **Late phase (Finishes & Punch List):** Activity tapers off toward 100% completion.

If you forecast with flat averages, you do not see the **peak cash month** coming until subcontractor invoices are already sitting on your desk.

### 2. The "Two-File Drift" Trap (Schedule in One Sheet, Cash Flow in Another)
On an active jobsite, dates slip and change orders happen. When your Gantt schedule lives in one file and your cash flow forecast lives in a separate spreadsheet, pushing *"Foundation"* back two weeks never updates your monthly cash curve. Before long, your schedule says one thing, your cash forecast says another, and you are making working-capital decisions on outdated numbers.

### 3. The "Fake Smooth Curve" Trap (Hidden Math That Breaks Owner & Lender Trust)
Dragging formulas across 20+ weekly or monthly columns is tedious and fragile. One missed cell or broken range can quietly drop $25,000 off your forecast — or double-count a milestone. The chart still *looks* like a smooth S-curve, until an owner, bank, or project reviewer notices your time-phased numbers no longer add up to 100% of the contract.

---

## How This Workbook Solves It (The Schedule-Driven Principle)

You do not need Primavera P6, Procore, or an accounting degree to fix this. You just need one clean rule: **enter your bid items and dates once, and let one calculation engine drive both your schedule and your cash curve.**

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

- **Zero double entry:** Change a start date or bid amount once, and your Gantt chart, monthly/weekly cash curve, and progress percentages update instantly.
- **Built for real billing rules:** Switch between **Linear Pro-Rata** (spread evenly across active weeks/months) or **Lump-Sum at Completion** (release 100% when the item finishes) with a single setting.
- **Automatic reconciliation check:** The workbook continuously verifies that your time-phased forecast equals your exact original bid total and lands at `100.00%` completion — giving you a clear **`PASS / CHECK`** badge before you ever share the report.

---

## Manual Spreadsheets vs. This Schedule-Driven Excel Workbook

| Everyday Contractor Struggle | DIY Manual Spreadsheets | This Schedule-Driven Workbook |
| :--- | :--- | :--- |
| **Surprise Working-Capital Crunches** | Flat monthly averages hide when heavy trades overlap. | **Peak Cash Spotlight:** Automatically highlights the exact weeks or months with the highest value and cash demand. |
| **Schedule vs. Cash Flow Mismatch** | Moving a start date breaks the financial forecast until you manually fix it. | **Single Source of Truth:** Gantt schedule and cash flow S-curve pull dynamically from the same bid-item table. |
| **Rebuilding Columns for Every New Job** | Copy-pasting formulas for 12-week vs. 18-month jobs wastes hours. | **Auto-Expanding Timeline:** Switches cleanly between Weekly and Monthly views and scales automatically with your project dates. |
| **Embarrassing Math Errors in Meetings** | Smooth charts can hide broken sums or dropped bid items. | **Built-In Audit Status:** Automatically checks Bid Total vs. Forecast Total and flags variances before you send it out. |
| **Guessing Physical Progress (%)** | Tracking planned % complete requires a separate manual weighting sheet. | **Auto-Weighted Progress:** Converts period dollar values into cumulative planned progress (`0%` to `100%`) automatically. |
| **Paying for Enterprise Software Bloat** | $300–$1,000+/month subscriptions with features small teams never touch. | **Simple, Cost-Friendly Excel:** Pay once, open in Microsoft Excel, and get client-ready output in minutes. |

---

## From Raw Bid Sheet to Client-Ready S-Curve in 4 Steps

No macros to fight, no formulas to write, and no steep learning curve:

1. **Set Your Job Basics (`00_CONFIG`)**  
   Choose your currency symbol, timeline scale (**Weekly** or **Monthly**), and allocation rule (**Linear Pro-Rata** vs. **Lump-Sum at Completion**).

2. **Paste Your Bid Items & Dates (`01_INPUT`)**  
   Drop in your Schedule of Values: *Item Code, Description, Contract Amount, Planned Start Date,* and *Planned Completion Date*. Built-in row validation immediately catches missing dates or typos before they affect your numbers.

3. **Review Your Auto-Generated Schedule & S-Curve (`03_MODULE_A` & `04_MODULE_B`)**  
   - **Module A (Schedule & Gantt View):** Visualizes active trade windows alongside weekly/monthly planned progress (%).
   - **Module B (Cash Flow & S-Curve View):** Summarizes total contract value, project duration, **peak period cash requirement**, and cumulative S-curve tables ready for management or lender review.

4. **Check `Audit: PASS` & Reuse on Your Next Bid**  
   Confirm your reconciliation status is green, save a clean baseline copy for your project records, and reuse the master template on every future estimate.

---

## Free Web Demo vs. Full Reusable Excel Workbook (.xlsx)

Not sure if the workflow fits your project? Test the logic right now, then decide if you want the full offline Excel workbook for daily business use.

| Feature | Free Web App Demo | Google Sheets Layout Preview | Full Excel Workbook (`.xlsx`) |
| :--- | :--- | :--- | :--- |
| **Best For** | Testing the S-curve concept in 2 minutes | Quick visual look at tabs & layout | Real bids, active jobs & client/lender reports |
| **Save & Reuse Unlimited Projects** | Browser session only | Read-only preview | **Yes — unlimited local project copies** |
| **100% Offline Data Privacy** | Runs in browser | Cloud preview | **Yes — bid pricing stays on your PC** |
| **Full Dynamic Array Engine** | Simplified web version | Static preview* | **Full native Excel formulas & audit controls** |
| **Client-Ready Gantt & S-Curve Printouts** | Basic view | Preview only | **Yes — formatted for owners, banks & AIA prep** |
| **Pricing & Updates** | Free | Free | **One-time purchase · Ongoing bug fixes & updates** |

- **🌐 Try the Free Web Demo:** [Launch Browser Sandbox](https://hyvoid.github.io/Schedule-Driven-Construction-Cash-Curve-Workbook/)
- **👀 Preview the Spreadsheet Layout:** [View Read-Only Preview on Google Sheets](https://docs.google.com/spreadsheets/d/1cosaKeNFCte7ThkHfIxc985elPG_3twP/edit?usp=sharing&ouid=108770714531989318327&rtpof=true&sd=true)
  > *\*Compatibility Note: Because the real `.xlsx` workbook uses modern Microsoft Excel dynamic array functions (`MAKEARRAY`, `SCAN`, `LET`, `HSTACK`) so you never have to drag formulas manually, Google Sheets may display `#NAME?` in the read-only preview. This is strictly a Google Sheets preview limitation — all formulas calculate cleanly in Microsoft Excel (365 / 2021+).*
- **📥 Ready for Real Jobs?** → **[Get the Full Construction Cash Flow Excel Workbook (.xlsx)](https://theseusworkshop.com/l/cfiphb?utm_source=github&utm_medium=GitHub%20README)**

---

## Who This Template Is Built For

This workbook is designed for people wearing multiple hats on real construction projects — where looking organized, protecting cash flow, and making fast decisions matter more than mastering enterprise software:

- **Small & Midsize General Contractors:** Forecast subcontractor payouts against expected progress billings so you know your exact working-capital needs weeks ahead of time.
- **New & Growing Construction Project Managers:** Walk into owner, superintendent, or bank meetings with a clean, reconciled Gantt schedule and cash flow S-curve — without spending your weekend wrestling Excel formulas.
- **Estimators & Pre-Construction Teams:** Stress-test whether a bid's cash flow curve is sustainable *before* signing the contract.
- **Owners, Lenders & Project Reviewers:** Verify that a contractor's submitted schedule actually ties out to 100% of the Schedule of Values.

> **Honest Scope Check:** This tool is deliberately focused — one project, one bid-item source, one calculation engine, and two clean management dashboards. It is **not** meant to replace full accounting suites (like QuickBooks/Sage) or heavy enterprise schedulers (like Primavera P6). It bridges the practical gap between them so you can get reliable answers in 10 minutes instead of 10 weeks.

---

## About Theseus Workshop

**Theseus Workshop** builds practical, ready-to-use Excel decision toolkits for small and midsize businesses.

Our philosophy is simple: **you should not have to pay thousands of dollars a year for bloated enterprise software just to solve a clear, everyday business decision.** Every workbook in our catalog is built to be:
- **Fast to adopt:** Paste your real numbers and get decision-ready output immediately.
- **Cost-friendly:** Pay once for a tool that pays for itself on your very first project.
- **Built to last:** Actively maintained, refined, and bug-fixed based on real-world user feedback.

The central question behind every tool we build:
> **What information needs to be in one clear place so you can make your next business decision with confidence?**

---

## Technical Details & Formula Transparency

<details>
<summary>Under the Hood: Workbook Architecture, Dynamic Array Formulas & Audit Logic (For Excel Pros & Reviewers)</summary>

### Workbook Architecture

The workbook uses a **1-1-2 architecture**:

- **1 input layer** — `01_INPUT`
- **1 calculation engine** — `02_ENGINE`
- **2 presentation views** — `03_MODULE_A` and `04_MODULE_B`
- **1 configuration/control layer** — `00_CONFIG`

The central design principle is that the calculation engine acts as the **Single Source of Truth (SSOT)** for the time-phased project model. Module A and Module B do not independently reconstruct the schedule or cash curve. They consume the engine outputs.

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
| `03_MODULE_A` | Presentation Layer | Project manager / superintendent / DOT reviewer | Schedule and Gantt-style progress view |
| `04_MODULE_B` | Presentation Layer | Management / owner / finance | Planned value, peak period, and S-curve view |

The source blueprint explicitly separates these five sheets to prevent cross-layer contamination and duplicate data entry.

### Core Data Flow

The model follows a one-directional pipeline:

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
Item x Period Allocation Matrix
     │
     ├───────────────┐
     ▼               ▼
Progress View     Cash/Value View
     │               │
     └───────┬───────┘
             ▼
       Audit / Reconciliation
```

The input layer contains project metadata and bid-item information. Each input row is validated before entering the calculation layer. The engine then determines the global project timeline and allocates each bid item's contract value to active periods according to the configured allocation rule.

### `00_CONFIG` — Control Layer

The configuration layer centralizes five model parameters:

| Parameter | Purpose | Example |
| :--- | :--- | :--- |
| `CFG_CURRENCY` | Reporting currency symbol | `$` |
| `CFG_TIME_SCALE` | Timeline granularity | `Weekly` |
| `CFG_ALLOC_RULE` | Time-phasing method | `1` |
| `CFG_ROUND_TOLER` | Reconciliation tolerance | `0.01` |
| `CFG_WARN_LIMIT` | Warning threshold | `0.00` |

The design principle is to avoid embedding business constants throughout downstream formulas. Configuration values are referenced from the control layer instead.

### `01_INPUT` — Project and Bid-Item Input

The input sheet is the routine operating interface.

Project-level metadata includes:

- `Project_Name`
- `Contract_Number`
- `County_Location`
- `Contractor_Name`
- `Schedule_Data_Date`

The bid-item table contains:

- `Bid_Item_Code`
- `Bid_Item_Description`
- `Bid_Item_Amount`
- `Planned_Start_Date`
- `Planned_Completion_Date`
- `Manual_Weight_Pct`

The system then derives:

- `Calculated_Duration_Days`
- `Calculated_Weight_Pct`
- `Row_Validation_Status`

The manual weight is optional. When it is left blank, the model derives the effective weight from bid-item value.

### Input Validation

The row-level validation layer checks for:

```text
Missing description
        │
        ├── FAIL -> "Item description missing"
        │
Valid amount?
        │
        ├── FAIL -> "Amount must be > 0"
        │
Valid dates?
        │
        ├── FAIL -> "Start/end date missing"
        │
Completion >= Start?
        │
        ├── FAIL -> "Completion before start"
        │
        ▼
      PASS
```

This prevents malformed rows from silently propagating into the time-phased calculation matrix.

### `02_ENGINE` — Single Calculation Source

The calculation engine performs four core functions:

1. Determine the project's earliest planned start date.
2. Determine the project's latest planned completion date.
3. Generate the weekly or monthly project timeline.
4. Allocate every valid bid item across the resulting periods.

It also aggregates period values, calculates cumulative values and progress percentages, and maintains the reconciliation controls.

The resulting engine outputs include:

```text
Project_Min_Start
Project_Max_Finish
Project_Total_Periods

Timeline_Period_Index
Timeline_Period_Start
Timeline_Period_End

Period_Total_Planned_Value
Period_Total_Planned_Weight

Cumulative_Planned_Value
Cumulative_Progress_Pct

Audit_Bid_Total
Audit_Engine_Total
Audit_Variance_Amount
Audit_Final_Pct
Audit_System_Status
```

### Dynamic Timeline Generation

The project timeline is generated horizontally using dynamic arrays.

```excel
=SEQUENCE(1, $C$3, 1, 1)
```

The start date of each period is then derived from the configured time scale:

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

Weekly periods use seven-day increments. Monthly periods advance by calendar month. Period end dates are then derived using either `+6` days for weekly periods or `EOMONTH` for monthly periods.

### Time-Phased Allocation

Each bid item is evaluated against each project period using interval-overlap logic.

For a bid item:

```text
Item Start ───────────────────── Item Finish
                 │
                 │ overlap
                 ▼
Period Start ─────────────── Period End
```

A period is considered active when:

```text
Period End   >= Item Start
AND
Period Start <= Item Finish
```

The engine counts the number of active periods for each item and uses that count as the denominator for linear allocation.

Two allocation rules are supported:

**Rule 1 — Linear Pro-Rata**

```text
Period Allocation = Bid Item Amount / Number of Active Periods
```

**Rule 2 — Lump-Sum at Completion**

```text
If the item's completion date falls within the period:
    Period Allocation = 100% of Item Amount
Otherwise:
    Period Allocation = 0
```

The allocation rule is controlled centrally through `CFG_ALLOC_RULE`.

### Two-Dimensional Allocation Matrix

The core engine uses `MAKEARRAY` to construct the item-by-period matrix.

Conceptually:

```text
                         Project Period
                 W1       W2       W3       W4
              ┌────────┬────────┬────────┬────────┐
Item 001      │ value  │ value  │ value  │   0    │
              ├────────┼────────┼────────┼────────┤
Item 002      │   0    │ value  │ value  │ value  │
              ├────────┼────────┼────────┼────────┤
Item 003      │ value  │ value  │   0    │   0    │
              └────────┴────────┴────────┴────────┘
```

The actual implementation dynamically determines the number of rows and columns from the input and timeline arrays, avoiding manual formula expansion.

### Period-Level Aggregation

Once the item-by-period matrix exists, the engine aggregates each column into total planned project value for that period.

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

The resulting period values are then normalized against total contract value to derive planned period progress contribution.

### Cumulative S-Curve Data

Cumulative planned value is generated using `SCAN`:

```excel
=LET(
    p_vals, I11#,
    SCAN(0, p_vals, LAMBDA(prev, curr, prev + curr))
)
```

Cumulative planned progress is then calculated by dividing cumulative planned value by the total contract value:

```excel
=LET(
    cum_vals, I13#,
    total_val, $B$6,
    IF(total_val>0, cum_vals / total_val, 0)
)
```

This produces the underlying data for the project's cumulative planned-value and planned-progress S-curves.

### `03_MODULE_A` — Schedule / Gantt View

Module A converts the engine's time-phased schedule into a construction-oriented presentation.

It contains:

- project and contract headers;
- data date;
- audit status;
- period timeline;
- planned period progress;
- cumulative planned progress;
- bid-item schedule;
- dynamic Gantt bars.

The Gantt visualization is generated as a dynamic text matrix rather than a collection of manually positioned drawing objects.

The core rendering logic is conceptually:

```text
If Period overlaps Item Schedule:
    render Gantt block
Otherwise:
    render blank
```

The resulting array expands both vertically with additional bid items and horizontally with additional project periods.

### `04_MODULE_B` — Planned Value / Cash Curve View

Module B is the management-facing financial view.

Its principal KPIs are:

- Total contract value
- Project duration
- Peak period planned value
- Audit health status

Its detailed reporting table contains:

- period label;
- period date range;
- planned period value;
- cumulative planned value;
- cumulative planned percentage.

The horizontal engine output is transformed into a vertical management table so that it can be read more naturally, exported, or used as a chart source.

### Dynamic Reporting Transformation

The Module B reporting table uses a single dynamic-array construction:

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

This keeps the management report synchronized with the underlying project timeline rather than requiring a separately maintained reporting table.

### Audit Architecture

The model treats reconciliation as part of the calculation rather than as a final manual review.

The principal invariant is:

```text
Original Bid Total = Time-Phased Engine Total
```

The model additionally expects the cumulative planned progress to converge to `100.00%`.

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

The central status indicator combines the value-reconciliation test with the final-progress convergence test.

### Workbook Dependency Map

```text
00_CONFIG
    │
    ├── Currency
    ├── Time Scale
    ├── Allocation Rule
    ├── Reconciliation Tolerance
    └── Warning Threshold
             │
             ▼
01_INPUT
    │
    ├── Project Metadata
    └── Bid Items
             │
             ▼
02_ENGINE
    │
    ├── Global Dates
    ├── Timeline
    ├── Active Period Counts
    ├── Allocation Matrix
    ├── Period Planned Value
    ├── Cumulative Value
    ├── Cumulative Progress
    └── Audit Status
             │
       ┌─────┴─────┐
       ▼           ▼
03_MODULE_A   04_MODULE_B
 Schedule      Planned Value
 Gantt         Cash Curve
 Progress      S-Curve
```

</details>

---

## Complete Your Construction Decision Toolkit

Cash flow forecasting is just one step in running profitable jobs. Explore other lightweight, plug-and-play Excel templates in our **Construction & Project Operations** series:

- **[commercial-hvac-plumbing-bid-estimator](https://github.com/HyVoid/commercial-hvac-plumbing-bid-estimator)** — *What is a defensible, auditable bid price for this commercial MEP project?* — Estimate and track commercial MEP project costs from takeoff to final bid submission.
- **[crew-scheduling-excel-template](https://github.com/HyVoid/crew-scheduling-excel-template)** — *Will my current crew handle the workload when project dates shift and overlap?* — Forecast crew demand and staffing gaps across a 12-month horizon to support field capacity planning.
- **[project-time-tracking-excel-template](https://github.com/HyVoid/project-time-tracking-excel-template)** — *Which active jobs are drifting on labor cost or margin?* — Analyze project labor cost allocation and profitability across active project portfolios.
- **[workforce-planning-payroll-excel-dashboard](https://github.com/HyVoid/workforce-planning-payroll-excel-dashboard)** — *Are we burning through contracted hours faster than planned before overtime spirals?* — Consolidate payroll spending, contracted hours, overtime ratios, and workforce utilization.

<details>
<summary>Explore More SMB Decision Toolkits from Theseus Workshop (Operations, Finance, Hospitality & Property)</summary>

- **[Caf-audit-tool-for-efficient-reviews](https://github.com/HyVoid/Caf-audit-tool-for-efficient-reviews)** — Which operational dimension is costing the most revenue and does the financial leakage demand immediate intervention? — Convert structured cafe observations into a weighted diagnostic score, financial leakage estimate, and prioritized corrective action list.
- **[Restaurant-Menu-Configuration-Modifier-Pricing-Toolkit](https://github.com/HyVoid/Restaurant-Menu-Configuration-Modifier-Pricing-Toolkit)** — Is the menu consistently priced across all modifier combinations and sizes or are there hidden pricing errors waiting to surface? — Centralize restaurant menu configuration, modifier pricing rules, and POS-ready menu data into one governed source of truth.
- **[wedding-planner](https://github.com/HyVoid/wedding-planner)** — Which wedding planning tasks, costs, and timelines need coordination? — Coordinate vendor management, task tracking, and budget control across wedding planning workflows.
- **[manufacturing-capacity-planning-template](https://github.com/HyVoid/manufacturing-capacity-planning-template)** — Is labor capacity being utilized efficiently or does the operation need different staffing or scheduling? — Transform production plans and labor data into capacity utilization, labor cost allocation, and staffing decisions.
- **[cin7-excel-reporting-template](https://github.com/HyVoid/cin7-excel-reporting-template)** — What does Cin7 operating data say about business performance? — Translate Cin7 inventory and operations data into actionable business performance insights.
- **[employee-performance-dashboard-excel](https://github.com/HyVoid/employee-performance-dashboard-excel)** — Which employees and projects are at risk of delivery failure and where should management intervene before deadlines pass? — Connect annual work planning, execution tracking, weighted performance evaluation, and management reporting into one continuous operational workflow.
- **[rental-property-management-excel-template](https://github.com/HyVoid/rental-property-management-excel-template)** — Which units are losing revenue through undetected vacancy and which turnovers need immediate action? — Transform booking records into live occupancy status, vacancy intelligence, and operational alerts across an entire rental portfolio.
- **[warehouse-billing-excel-template](https://github.com/HyVoid/warehouse-billing-excel-template)** — Are warehouse billing charges accurate and traceable to underlying operational records? — Calculate warehouse storage, handling, and transport charges into auditable customer billing statements.
- **[landed-cost-calculator-excel](https://github.com/HyVoid/landed-cost-calculator-excel)** — Why does the SKU-level landed cost from my ERP differ from the freight forwarder's API, and which allocation method is causing the margin erosion? — Reconcile and benchmark landed cost calculations against a practitioner template to trace SKU-level cost allocation differences to their underlying accounting logic.
- **[hoa-budget-accounting-spreadsheet](https://github.com/HyVoid/hoa-budget-accounting-spreadsheet)** — Are our HOA funds being allocated correctly and are we on track with our budget? — Categorize transactions and generate budget variance reports for HOA financial management.
- **[homeowner-management-excel-template](https://github.com/HyVoid/homeowner-management-excel-template)** — What is my true total cost of homeownership, including all hidden expenses? — Calculate the total cost of homeownership by integrating mortgage, utilities, maintenance, and capital improvements.
- **[shop-floor-mrp-kanban-excel-system](https://github.com/HyVoid/shop-floor-mrp-kanban-excel-system)** — Will our shift-level welding schedule run without line-stop material shortages? — Calculate BOM-driven material requirements and Kanban replenishment signals from shift-level production schedules.

</details>

---

## Questions, Bug Reports & Product Updates

We actively maintain **Schedule-Driven Construction Cash Curve Workbook** to fix edge cases and keep every formula reliable across real-world jobs. Use the channels below so reproducible defects stay separated from general questions and feature ideas:

- **Report a reproducible technical issue:** [Open a bug report](https://github.com/HyVoid/Schedule-Driven-Construction-Cash-Curve-Workbook/issues/new?template=bug-report.yml). Include the affected workflow, Excel version, and steps to reproduce.
- **Ask a usage question:** [Theseus Workshop community Q&A](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions).
- **Suggest an improvement or discuss a use case:** [Share an idea](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas).
- **Follow product announcements & version updates:** [Product Updates](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates).

### Privacy & Safe Examples

Do not publish customer, supplier, employee, property-owner, traveler, tenant, transaction, booking, payment, or other confidential business information in public GitHub Issues or Discussions. Do not attach unredacted accounting exports, bank statements, invoices, contracts, identity documents, credentials, or complete operational datasets.

Use synthetic examples wherever possible. If a real-world example is necessary, remove direct and indirect identifiers and commercially sensitive values. Column names, fabricated sample rows, approximate row counts, exact error messages, and expected-versus-actual results are usually enough to reproduce a problem.

For any free browser-based demo, do not upload production data until you have independently reviewed the demo's current privacy and data-handling information and confirmed that its use is appropriate. This README does not claim that browser data is processed only on your device or is never transmitted or retained.

## License

This repository (documentation and open web demo source) is released under the **Apache License 2.0**. See the [`LICENSE`](LICENSE) file for the full license text.
