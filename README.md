# Business-Insights-360
**🚀 Business Insights 360** – AtliQ Hardwares Edition (Power BI)
Business Insights 360 is an end-to-end Power BI solution built to replace slow, Excel-based reporting with a single, interactive dashboard that connects **Finance**, **Sales**, **Marketing**, **Supply Chain**, and **Executive** leadership into one consistent story.

AtliQ Hardwares was scaling fast, and decision-making needed to be faster than spreadsheets. This dashboard is designed to give leaders answers at a glance—with drilldowns, dynamic KPIs, and business-ready views across functions.

**📌 Project Overview**
The EV industry isn’t the only space moving fast—hardware distribution is a high-velocity business where late insights = lost money.
<img width="1346" height="750" alt="Screenshot 2026-12-01 114307" src="https://github.com/user-attachments/assets/9e20c9b7-5a3f-4bb6-a855-26cd74fb9b54" />

This project consolidates key business dimensions into one Power BI report:

**Executive View** (top-level insights across the business)
**Finance View** (P&L, profitability, trends)
**Sales View** (customer performance + growth vs profitability)
**Marketing View** (product performance + growth vs profitability)
**Supply Chain View** (forecast accuracy, net error, risk indicators)
The report includes navigation-style pages and a “home/info” layout similar to a business tool interface.

🧩 **Data Model (Relationships)**
This report uses a structured data model with fact + dimension tables to enable cross-functional analysis across Finance, Sales, Marketing, and Supply Chain.

Data Model <img width="1455" height="645" alt="Data Model" src="https://github.com/user-attachments/assets/5c82a1e2-884f-43f7-9ea5-ad71cba95597" />


**🧠 Data Modeling Notes**
Built a star-schema style model using fact tables (sales/forecast/expenses) and dimension tables (date, customer, product, market).
Relationships were designed to support filter flow across all views.
Added helper tables like refresh date / key measures to improve usability and reporting clarity.
**🎯 Problem Statement**
AtliQ Hardwares needed to transition from Excel-heavy reporting to a scalable BI system that could:

reduce reporting time,
provide consistent KPIs across teams,
enable fast drilldowns by customer/product/region,
track profitability, growth, and supply risks,
support decision-making across leadership and operations.
🧩 Dashboard Views (What’s Inside)
**1) 🏢 Executive View**
A top-level dashboard consolidating insights from all business dimensions to support leadership decision-making.

📌 Add screenshot:
<img width="1366" height="771" alt="Screenshot 2026-12-01 114524" src="https://github.com/user-attachments/assets/21f91f03-c3d4-4807-b8f6-60fd0aca8dba" />

**2) 💰 Finance View (P&L + Performance Over Time)**
Designed for financial analysis with filters for customer / product / country / region and flexible time selections.

Includes:

Profit & Loss statement
Net Sales performance over time
GM% and Net Profit% tracking
Top/Bottom products & customers by Net Sales
Example KPIs shown in the report:
**Net Sales**: 3,736.17M
**GM%**: 38.08%
**Net Profit%**: -13.98% :contentReference[oaicite:4]{index=4}
📌 Add screenshot:
<img width="1347" height="738" alt="Screenshot 2026-12-01 114338" src="https://github.com/user-attachments/assets/bcea2f02-af6d-4ef1-8667-52925cfea929" />

**3) 📈 Sales View (Customer Performance + Profitability/Growth Lens)**
Focuses on customer performance using core metrics like Net Sales, Gross Margin, and a profitability vs growth matrix.

Includes:

Customer performance table (NS$, GM$, GM%)
Growth vs profitability positioning (matrix style)
Unit economics breakdown visuals :contentReference[oaicite:5]{index=5}
📌 Add screenshot:
<img width="1349" height="751" alt="Screenshot 2026-12-01 114417" src="https://github.com/user-attachments/assets/dd4b06d0-87ce-4d16-bf3f-d02706f040ab" />

**4) 📣 Marketing View (Product Performance + Profitability/Growth Lens)**
Analyzes product performance across segments/categories with a similar profitability/growth analysis lens.

Includes:

Product performance table (NS$, GM$, GM%, Net Profit%)
Segment and region performance breakdowns
Performance metric visuals for decision-ready insights
📌 Add screenshot:
<img width="1354" height="747" alt="Screenshot 2026-12-01 114440" src="https://github.com/user-attachments/assets/7e4e3f53-a9ff-463f-94fb-ed4776937a70" />

**5) 🚚 Supply Chain View (Forecast Accuracy + Risk Signals)**
Built to track operational accuracy and identify risk areas across customers/products/segments.

Key metrics shown:

Forecast Accuracy %
Net Error
ABS Error
Risk classification indicators (e.g., OOS / EI)
📌 Add screenshot:
<img width="1371" height="766" alt="Screenshot 2026-12-01 114505" src="https://github.com/user-attachments/assets/384ec3e0-3c45-4870-8f0d-8cf369880117" />

**ℹ️ Info**
Info
<img width="1374" height="770" alt="image" src="https://github.com/user-attachments/assets/228ff170-558e-42ef-96fd-609b3922df45" />


**🛟 Support**
<img width="1373" height="773" alt="Screenshot 2026-12-01 114542" src="https://github.com/user-attachments/assets/345d2ed2-9bac-4656-a406-60338e7b06e7" />

**📊 Key Metrics Included (Examples from Report)**
Net Sales, GM%, Net Profit%
Customer/Product/Segment performance tables
Forecast Accuracy, Net Error, ABS Error
Market share and channel/division revenue breakdowns (as shown in Executive insights layout)

**🔧 Workflow (What I Did)**
Collected and prepared datasets (multiple business domains)
Cleaned and transformed data using Power Query
standardized columns, types, and structures
automated repeatable steps for refresh-ready pipelines
Built a robust data model
relationships across finance, sales, product, and supply chain entities
Developed optimized DAX measures
dynamic KPIs, YoY comparisons, growth metrics, profitability measures
Designed a multi-view dashboard experience
navigation buttons, slicers, drill-through, and consistent UX patterns
Performance tuning
improved model efficiency and refresh performance
Published and deployment readiness (Power BI Service style workflow)
structured for scheduled refresh + secure sharing (concept reflected in tool-style design)

**🧠 Skills & Tools Used**
Power BI (dashboarding, modeling, publishing-ready design)
DAX (measures, KPIs, time intelligence, growth metrics)
Power Query (data prep, cleaning, automation)
SQL + Excel (supporting extraction/validation and source prep)

**💡 Business Value**
This dashboard helps:
Executives track overall company health with one unified view
Finance teams monitor profitability and performance trends
Sales teams identify customer growth vs profitability trade-offs
Marketing teams evaluate product contribution and positioning
Supply chain teams track forecast accuracy and reduce stock risk
