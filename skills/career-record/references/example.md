# Worked example

An invented person, employers and figures, written in the layout of [structure.md](structure.md). It shows one current role with two projects in full, an earlier role kept short, and a sample of each other section. A real record has every role and project written this way.

```markdown
## Experience

### Head of Operations Analytics, Northbank Grocers

- **Company:** Northbank Grocers, an online grocery retailer delivering to about 400,000 households in the UK from four fulfilment centres.
- **Title:** Head of Operations Analytics
- **Location:** Manchester, UK
- **Dates:** Mar 2023 to Present
- **Reporting line:** Reports to the Chief Operating Officer

**Scope and remit:** Priya leads a team of 9 (2 analytics managers and 7 analysts) across Manchester and Leeds, owning demand forecasting, delivery slot planning, and operations reporting for all four fulfilment centres. In January 2025 the remit grew to include the picking-labour planning team of 3, which moved from Finance.

#### Demand Forecasting Rebuild

- **Problem and context:** In 2023 the weekly demand forecast was a spreadsheet model that missed actual orders by 18% on average, which left fresh produce wasted on quiet days and orders short on busy ones. Waste of fresh produce cost about £2.1M a year.
- **Role and division of work:** Priya set the target and the evaluation method, chose the modelling approach with the analytics managers, and agreed the rollout plan with the four fulfilment centre managers. Two analysts built and tested the models.
- **Approach and technology:** The team replaced the spreadsheet with a gradient-boosted tree model (LightGBM) per product category, trained in Python on three years of order history, weather and promotion calendars, and scheduled in Airflow. The team ran the old and new forecasts side by side for eight weeks before switching.
- **Results:**
  - Forecast error fell from 18% to 9% mean absolute percentage error, measured over the eight-week side-by-side run in autumn 2023.
  - Fresh produce waste fell by about £600k in 2024 compared with 2023, as estimated by Finance.
- **Status:** In production since November 2023.
- **Challenges, stakeholder alignment, and lessons:** Two fulfilment centre managers trusted their own adjustments over the model. Priya agreed that managers could still override the forecast and that every override would be logged and reviewed monthly; after three months, overrides had dropped from about 30% of lines to under 5%. Lesson: keep a visible override path when replacing a tool people rely on.

#### Delivery Slot Pricing Pilot (Stopped)

- **Problem and context:** Evening delivery slots sold out days ahead while daytime slots ran half empty.
- **Role and division of work:** Priya proposed the pilot and designed the experiment; one analyst ran the analysis and the product team built the price display.
- **Approach and technology:** A four-week test in one fulfilment centre charged £1 more for evening slots and £1 less for daytime slots, with a matched centre as the control.
- **Results:** Daytime slot use rose by 6%, but customers in the test centre placed 3% fewer orders than the control, so the pilot did not pay for itself.
- **Status:** Stopped in June 2024.
- **Challenges, stakeholder alignment, and lessons:** The pilot was stopped on Priya's recommendation once the order drop was clear. Lesson: measure the effect on orders, not only on the behaviour being targeted.

---

### Senior Analyst, Fairway Travel

- **Company:** Fairway Travel, an online package holiday company.
- **Title:** Senior Analyst
- **Location:** Leeds, UK
- **Dates:** Jun 2018 to Feb 2023

**Scope and remit:** Priya ran pricing and booking analysis for short-haul holidays and mentored two junior analysts.

#### Booking Funnel Reporting

- **Contribution:** Built the company's first daily booking funnel dashboard in Tableau from the web analytics and booking databases, used by the trading team every morning from 2020.

## Skills

### Analytics and Modelling

- **Demand Forecasting:** Category-level LightGBM forecasting for four fulfilment centres (Northbank Grocers).
- **Experiment Design:** Matched-site pricing pilot with a control centre (Northbank Grocers).

### Tools

- **Python, SQL, Airflow, Tableau:** Forecast pipelines (Northbank Grocers); booking funnel dashboard (Fairway Travel).

## Education

- **M.Sc. in Operational Research**, University of Lancaster, Lancaster, UK | Sep 2017 to Sep 2018

## Other notes

- **Location:** Based in Manchester, UK.
- **Right to work:** UK citizen.
- **Working principle:** Keep a visible override path when replacing a tool people rely on, as with the forecast rollout at Northbank Grocers.
```
