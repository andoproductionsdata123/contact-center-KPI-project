# ⚡ Energy Plus Contact Centre KPI Dashboard

## 📌 Project Overview

This project simulates a real-world contact centre for **Energy Plus**, a fictional electricity provider. The business relied on manual spreadsheets and inconsistent reporting, making it difficult for leadership to monitor operational performance, sales activity, service levels, and agent productivity.

To address this challenge, I designed and developed an interactive **Power BI dashboard** using **SQL Server** as the data source. The solution provides a centralized view of contact centre performance, enabling managers to monitor KPIs, track sales and service metrics, identify performance trends, and make data-driven decisions.

---

# 🚨 Business Problem

Energy Plus lacked a centralized reporting solution to monitor contact centre performance.

This made it difficult to:

- Monitor service level compliance
- Track sales performance and conversion rates
- Identify high and low-performing agents
- Compare team performance
- Support operational decision-making

---

# ✅ Solution

Using **SQL Server** and **Power BI**, I built a reporting solution that:

- Integrates call, sales, and agent data
- Accurately tracks agents who move between teams using effective date logic
- Calculates key contact centre KPIs
- Provides interactive dashboards for executives, managers, and team leaders
- Supports daily refreshes through a live SQL connection

---

# 🛠 Tech Stack

- SQL Server
- Microsoft SQL Server Management Studio (SSMS)
- Power BI
- DAX
- Power Query

---

# 🗄 Database Schema

The project uses three tables:

- **call_stats** – Call handling metrics
- **connection_stats** – Sales and connection metrics
- **agent_info** – Agent information and team assignments

These tables are joined together using SQL to create a single reporting dataset for Power BI.


One of the key challenges was ensuring agent performance remained attributed to the correct team after team transfers.

This was solved by using the **effective_start_date** and **effective_end_date** fields within the SQL join logic.


# 📊 Power BI Dashboard

The solution contains six report pages:

- Executive Summary
- Contact Centre Operations
- Agent Operations
- Team Operations
- Cross-Team Performance
- Raw Data


---

# ⭐ Key Features

- KPI scorecards
- Service Level tracking
- Abandonment Rate monitoring
- Sales and Conversion reporting
- Agent performance analysis
- Team comparisons
- Historical trend analysis
- Interactive slicers
- Drill-through reporting

---

# 📈 Project Outcomes

The dashboard provides Energy Plus with a centralized view of contact centre performance, replacing manual spreadsheets with interactive reporting.

Business users can now:

- Monitor KPIs in real time
- Compare team and agent performance
- Track service levels and sales
- Identify performance trends
- Support coaching and operational planning
- Make faster, data-driven decisions

---

# 📁 Files Included

```text
📂 SQL Scripts
│── agent_create_table_script.sql
│── agent_insert_script.sql
│── agent_update_script.sql
│── call_stats_create_table_script.sql
│── call_stats_insert_script.sql
│── connection_create_table_script.sql
│── connection_insert_script.sql
│── energy_plus_powerbi_script.sql

📂 Power BI
│── Energy Plus Contact Centre KPI Dashboard.pbix

📂 Documentation
│── README.md
```

---

# 🎯 Skills Demonstrated

- SQL
- Data Modelling
- ETL
- Power BI
- DAX
- KPI Reporting
- Dashboard Design
- Business Analysis
- Data Visualization
- Performance Reporting
