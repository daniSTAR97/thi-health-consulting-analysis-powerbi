# THI Health Consulting — Sales & Performance Analysis (Power BI)

## Project Overview
An end-to-end multi-page Power BI analytics dashboard built for THI, a health
consulting business. The project analyses consult sales, program purchases, and
call booking performance to help the business track revenue, conversion rates,
and booking efficiency across their sales pipeline.

---

## Objectives
- Analyse consult purchase performance and revenue trends
- Track program sales and identify top-performing offerings
- Measure call booking efficiency including Show Rate and Close Rate
- Build a clean, scalable data model from raw CSV exports

---

## Tools & Concepts Used
- **Microsoft Power BI** — data modelling, DAX, and dashboard design
- **Power Query** — data cleaning and transformation across multiple tables
- **DAX** — dedicated `_Measures` table with custom KPI calculations
- **Star Schema** — fact and dimension table relationships via GHL ID
- **Date Table** — DAX-generated calendar table for time intelligence
- **Multi-page Dashboard** — three separate report pages

---

## Dataset
Three CSV source tables linked via GHL ID:
- **Consult Purchases** — consult sales records and revenue
- **Bookings** — call booking records including show and no-show data
- **Program Purchases** — health program sales records

---

## Dashboard Pages & Key Metrics

### Page 1 — Consult Analysis
Tracks consult sales performance and revenue breakdown

### Page 2 — Program Analysis
Tracks program purchase trends and revenue by program type

### Page 3 — Call Stats
Tracks booking and call performance with key conversion metrics:

| Metric | Description |
|---|---|
| Show Rate | % of booked calls where the prospect actually showed up |
| Close Rate | % of calls that converted to a sale |
| DPL Show Rate | Show rate specifically for DPL-sourced leads |

---

## Data Model
- Star schema with three fact/transaction tables linked through a shared **GHL ID**
- DAX-generated **Date Table** connected to all date fields for time intelligence
- Dedicated **`_Measures` table** housing all DAX calculations — keeping the
  model clean and easy to maintain

---

## Key Concepts Demonstrated
- Multi-table data modelling with a shared key
- Power Query cleaning across multiple CSV sources
- DAX measure organisation using a dedicated measures table
- Time intelligence using a custom Date Table
- Multi-page dashboard layout and design
- Business-specific KPI tracking (Show Rate, Close Rate, DPL Show Rate)

---

## Screenshot
![THI Health Consulting Dashboard](./screenshot.png)

---

## How to View
1. Download the `.pbix` file from this repository
2. Open with [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
3. Navigate between the three report pages using the page tabs at the bottom

---

## Notes
This project was developed as a personal analytics portfolio piece modelled on a
real-world health consulting business use case. It demonstrates end-to-end Power BI
skills including data cleaning, star schema modelling, DAX development, and
multi-page dashboard design.
