# Worked example

An invented person, employers and figures, written in the structure of [structure.md](structure.md), as [writing.md](writing.md) asks. It shows one current role with two projects in full, an earlier role kept short, and a sample of each other section. A real record has every role and project written this way.

````markdown
## Experience

```xml
<role>
  <company>Northbank Grocers, an online grocery retailer delivering to about 400,000 households in the UK from four fulfilment centres.</company>
  <title start="2023-03" end="present">Head of Operations Analytics</title>
  <location>Manchester, UK</location>
  <dates start="2023-03" end="present">Mar 2023 to Present</dates>
  <reporting_line>Reports to the Chief Operating Officer.</reporting_line>
  <scope>Priya leads a team of 9 (2 analytics managers and 7 analysts) across Manchester and Leeds, owning demand forecasting, delivery slot planning, and operations reporting for all four fulfilment centres. In January 2025 the remit grew to include the picking-labour planning team of 3, which moved from Finance.</scope>
  <project name="Demand forecasting rebuild">
    <problem>In 2023 the weekly demand forecast was a spreadsheet model that missed actual orders by 18% on average, which left fresh produce wasted on quiet days and orders short on busy ones. Waste of fresh produce cost about £2.1M a year.</problem>
    <contribution>Priya set the target and the evaluation method, chose the modelling approach with the analytics managers, and agreed the rollout plan with the four fulfilment centre managers. Two analysts built and tested the models.</contribution>
    <approach>The team replaced the spreadsheet with a gradient-boosted tree model (LightGBM) per product category, trained in Python on three years of order history, weather and promotion calendars, and scheduled in Airflow. The team ran the old and new forecasts side by side for eight weeks before switching.</approach>
    <results>
      <result>Forecast error fell from 18% to 9% mean absolute percentage error, measured over the eight-week side-by-side run in autumn 2023.</result>
      <result>Fresh produce waste fell by about £600k in 2024 compared with 2023, as estimated by Finance.</result>
    </results>
    <status>In production since November 2023.</status>
    <lessons>Two fulfilment centre managers trusted their own adjustments over the model. Priya agreed that managers could still override the forecast and that every override would be logged and reviewed monthly; after three months, overrides had dropped from about 30% of lines to under 5%. Keep a visible override path when replacing a tool people rely on.</lessons>
  </project>
  <project name="Delivery slot pricing pilot (stopped)">
    <problem>Evening delivery slots sold out days ahead while daytime slots ran half empty.</problem>
    <contribution>Priya proposed the pilot and designed the experiment; one analyst ran the analysis and the product team built the price display.</contribution>
    <approach>A four-week test in one fulfilment centre charged £1 more for evening slots and £1 less for daytime slots, with a matched centre as the control.</approach>
    <results>
      <result>Daytime slot use rose by 6%, but customers in the test centre placed 3% fewer orders than the control, so the pilot did not pay for itself.</result>
    </results>
    <status>Stopped in June 2024 on Priya's recommendation, once the order drop was clear.</status>
    <lessons>Measure the effect on orders, not only on the behaviour being targeted.</lessons>
  </project>
</role>
<role>
  <company>Fairway Travel, an online package holiday company.</company>
  <title start="2018-06" end="2023-02">Senior Analyst</title>
  <location>Leeds, UK</location>
  <dates start="2018-06" end="2023-02">Jun 2018 to Feb 2023</dates>
  <scope>Priya ran pricing and booking analysis for short-haul holidays and mentored two junior analysts.</scope>
  <project name="Booking funnel reporting">
    <contribution>Built the company's first daily booking funnel dashboard in Tableau from the web analytics and booking databases, used by the trading team every morning from 2020.</contribution>
    <status>In use from 2020.</status>
  </project>
</role>
```

## Skills

```xml
<skill_group name="Analytics and modelling">
  <skill name="Demand forecasting">Category-level LightGBM forecasting for four fulfilment centres (Northbank Grocers).</skill>
  <skill name="Experiment design">Matched-site pricing pilot with a control centre (Northbank Grocers).</skill>
</skill_group>
<skill_group name="Tools">
  <skill name="Python, SQL and Airflow">Forecast pipelines (Northbank Grocers).</skill>
  <skill name="Tableau">Booking funnel dashboard (Fairway Travel).</skill>
</skill_group>
```

## Education

```xml
<degree>
  <qualification>M.Sc. in Operational Research</qualification>
  <institution>University of Lancaster</institution>
  <location>Lancaster, UK</location>
  <dates start="2017-09" end="2018-09">Sep 2017 to Sep 2018</dates>
</degree>
```

## Other notes

- Location: based in Manchester, UK.
- Right to work: UK citizen.
- Working principle: keep a visible override path when replacing a tool people rely on, as with the forecast rollout at Northbank Grocers.
````
