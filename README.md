# 🏛️ Liberty Bank: Municipal Deposits & Liquidity Monitoring Dashboard

<img width="1833" height="1063" alt="image" src="https://github.com/user-attachments/assets/cbe4c1de-008d-4c72-8763-9f0d2c043465" />



An enterprise-grade, daily automated Business Intelligence solution built to monitor municipal account deposits, track institutional concentration risk, and ensure regulatory alignment. The system processes dense transactional layers to calculate key financial metrics—such as the **State Company Ratio**—and evaluate liquidity safeguards across the banking system.

> 🔒 **Privacy & Data Security Notice:** To protect corporate governance and banking confidentiality, all numbers, financial figures, client names, and regulatory identification codes have been fully masked, anonymized, and decoded. All trends reflect structural logic rather than real commercial values.

---

## 🎯 Project Overview & Objectives

In commercial banking, municipal accounts represent significant volume, making risk-concentration tracking crucial. This dashboard serves as a high-frequency tactical tool to:
1. **Monitor System Reliance:** Evaluate the bank's dependency on municipal funds relative to total equity (State Company Ratio).
2. **Track Liquidity Buffers:** Provide real-time operational visibility into deposit buffers and volume distributions across amount buckets.
3. **Audit Client-Level Variations:** Run automated variance analyses on a daily grain to trace changes in positioning, pricing, and interest rates.

---

## 🛠️ Technical Stack

The architecture scales across modern database management, data validation scripts, and advanced analytical modeling engines:

* **Database & Engine:** Oracle Database (Complex stored procedures, dynamic views, multi-table structural schemas for daily snapshots).
* **Data Scraping & Validation Automation:** VS Code, Excel, VBA (Visual Basic for Applications), and robust spreadsheet logic for structural scraping, external equity inputs, and pre-load validation checks.
* **ETL & Data Transformation:** Power Query (Data shaping, indexing, and schema enforcement).
* **Analytical Modeling:** Advanced DAX (Data Analysis Expressions) for complex, dynamic filter behaviors, time-series overlays, and matrix calculations.

---

## 🔄 Daily Automation Architecture

Because liquidity management relies on immediate data, this entire pipeline runs on a continuous daily loop:
1. **Database Staging:** Transaction and position histories are captured through specialized Oracle database procedures running across internal infrastructure tables.
2. **Scraping & Validation:** VBA-driven routines automatically gather external components (like shifting equity baselines and depositor-specific indices), processing them through automated checking scripts to flag and validate formatting anomalies before ingestion.
3. **Data Transformations:** Power Query parses the validated structures, converting rows into dynamic tabular dimensions.
4. **Dynamic Modeling:** Highly responsive DAX measures compute changes on the fly based on user-selected filter sets.

---

## 📊 Core Pages & Analytical Capabilities

The report contains target functional views designed for treasury, liquidity risk managers, and executive stakeholders:

### 1. State Company Ratio & Buffer Management
* **Concentration Benchmarking:** Automatically tracks the State Company Ratio (Municipal Depositor Balances vs. Bank Equity) over a daily timeline.
* **Granular Amount Buckets:** Segregates institutional cash pools into structural buckets to trace underlying volume layers.
* **Buffer Visibility:** Computes real-time deposit buffers to protect against sudden funding drawdowns.

### 2. LCR (Liquidity Coverage Ratio) Reporting
* **Strategic Liquidity Layer:** A dedicated workspace grouping municipal and corporate deposit concentrations.
* **Multi-Dimensional Ingestion Filters:** Deep slicing by Deposit Type, Base/Foreign Currency (GEL/FX), and Operational Account Status.

<img width="770" height="1065" alt="image" src="https://github.com/user-attachments/assets/16a2a9a7-a0f4-416a-9d00-45b2191cefea" />


### 3. High-Frequency Micro-Analytics & Variance Views
Provides an exhaustive matrix detailing daily positions for each independent depositor alongside specialized time-intelligence variances:
* **DoD:** Day-over-Day changes.
* **DoW:** Day-over-Week adjustments.
* **MTD:** Month-to-Date cumulative velocity.
* **DOEM:** Day-over-End-of-Month comparison to isolate monthly cyclical shifts.
* **Pricing Monitoring:** Detailed oversight of interest rate variations across target depositors to avoid yield leakages.

### 4. Top 100 Clients Overlapping Trend Engine
* **Advanced Visual Overlay:** A custom line chart where each line isolates an individual month across a normalized **31-day horizon**.
* **Client Isolation:** Tracks the top 100 depositors by volume, allowing managers to instantly detect anomalies, run behavioral comparisons, and see seasonal payment trends.

### 5. Multi-Scope Context Cards
* **Isolated Focus:** Selecting an entity from the Top 100 dynamically populates KPI cards tailored to that unique client.
* **Systemic View:** When unselected, cards roll up to provide systemic averages and aggregated summaries.
* **Universal Slicing:** All cards automatically adapt to custom date filters, asset status, and currency ranges.

### 6. Deep Depositor Deep-Dives
* Multi-page sub-modules optimized for rigorous, client-by-client profile auditing, historical drawdowns, and compliance monitoring.

---
_Note: This README acts as the system documentation for the static layout and framework captured in the provided PDF portfolio export._
