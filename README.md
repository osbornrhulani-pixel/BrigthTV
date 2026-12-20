# # BrightTV Viewership Analytics Case Study

* **Overview of the Case Study**
  * Role: Data Analyst supporting the CVM (Customer Value Management) team to help BrightTV's CEO grow the company's subscription base for the financial year.
  * Dataset: `Brighttv (2).xlsx` (`result` sheet with **10,000 session records** and **19 columns**, alongside `Pivots and Graphs`, `Pivots and Graphs 2`, `Pivots and Graphs 3`, and `Dashboard`).
  * Core objectives: Uncover user and usage trends, identify factors influencing consumption, recommend content to boost viewership on low-consumption days, and propose initiatives to grow the user base.
  * Key note: Raw timestamps were supplied in UTC and converted to South African Standard Time (SAST); each record represents one viewing session.

* **How the Case Study Was Executed**
  * Data preparation & schema audit: Inspected user profile and viewing session fields (`Name`, `Surname`, `Email`, `Province`, `Age`, `Sex`, `Ethnicity`, `tv_channels`, `UserID`, `number_of_day_of_week`, `day_name`, `month_name`, `month_id`, `actual_date`, `day_classification`, `Viewing_Time`, `ViewingHours`, `watch_time`, `watch_time_classification`).
  * Time conversion & categorization: Converted UTC viewing timestamps to SA time and grouped sessions by day of week, weekday vs. weekend (`day_classification`), time-of-day (`watch_time_classification`), and session duration (`Viewing_Time`).
  * Pivot analysis & visualization: Built pivot tables and graphs across subscriber demographics/geography, daily viewing hours, and top-performing channels to support a 20-minute CEO/CVM presentation.

* **Insights Found**
  * Geographic distribution: `Pivots and Graphs` confirms **Gauteng** is a major subscriber base (**3,654** subscribers shown in the top row of the province pivot).
  * Top-performing content: `Pivots and Graphs 3` highlights **ICC Cricket World Cup 2011** as a leading channel/program with **412.13 ViewingHours**.
  * Daily consumption trends: `Pivots and Graphs 2` tracks total viewing hours by day of the week (e.g., **Sun: 194.88 ViewingHours** in the opening row), enabling targeted programming for slower days.
  * Consumption drivers: Sessions span multiple demographics (`Province`, `Age`, `Sex`, `Ethnicity`), watch times (e.g., `Morning`, `Evening`), and duration tiers (`Short span`, `Medium span`), showing how timing and audience segments shape usage.

* **Summary of What Was Done and Found**
  * Done: Audited the BrightTV case study brief and Excel workbook structure, verified the **10,000-row** cleaned `result` table and pivot summaries, and organized findings for the 20-minute presentation.
  * Found: Live sports/events (such as ICC Cricket World Cup 2011) drive heavy viewing hours, Gauteng leads subscriber presence in the province breakdown, and session timing/day-of-week patterns reveal clear opportunities to lift low-consumption days.
  * Recommended next steps: Schedule compelling live/sports and family-friendly programming on low-consumption days, personalize CVM retention and win-back campaigns by province/age/watch-time segments, and run referral or promotional bundle initiatives to expand the subscriber base.

* **Tools Used**
  * Data cleaning & exploration: Python (`pandas`, `openpyxl`), SQL (for dataset extraction/transformation leading into the `result` sheet).
  * Data analysis & visualization: Microsoft Excel (Pivot Tables, Charts, Dashboard).
  * Presentation & version control: Microsoft PowerPoint (20-minute executive presentation), GitHub.
