🏥 Hospital Emergency Room Dashboard (Excel)
An interactive Excel dashboard that analyses Emergency Room (ER) operations: patient volume, wait times, admissions, demographics and department referrals, with filters for year and month.
![Hospital ER Dashboard](screenshots/Final_Dashboard_Of_Hospital_Emergency_Room.png)
---
📌 Project Overview
Hospital emergency rooms need to see quickly how many patients are arriving, how long they wait, and where they go next. This project turns raw ER records into a one-page dashboard that hospital managers can filter and read without touching the underlying data.
Goal: help hospital staff understand ER performance and spot areas to improve, such as long waits and delayed patient attendance.
---
🔍 Key Metrics & Visuals
Visual	What it shows
Number of Patients	Total patients for the selected year and month
Average Wait Time	Mean time (in minutes) before a patient is seen
Satisfaction Score	Average patient satisfaction rating
Patient Attend Status	Share of patients seen on time vs delayed (30-minute target)
Admission Status	Admitted vs not admitted, with count and %
Gender-Wise Analysis	Female vs male split
Patients by Age Group	Distribution across 10-year age bands (0–9 to 70–79)
Patients by Department Referral	Which departments patients are referred to (General Practice, Orthopedics, Cardiology, etc.)
Year & Month Slicers	Interactive filters for 2023 / 2024 and Jan–Dec
Sample snapshot (April 2024)
469 patients
35.04 minutes average wait time
4.63 average satisfaction score
57% of patients were attended with a delay, 43% on time
Gender split: 51% female, 49% male
Most patients had no department referral, followed by General Practice and Orthopedics
Patient volume was fairly even across age groups, peaking at 20–29
> These figures reflect the filters selected in the screenshot. Changing the slicers updates every visual.
---
🛠️ Tools & Techniques
Microsoft Excel
Power Query: extract, clean and transform the raw data
Power Pivot: build the data model and relationships between tables
DAX: calculated measures (patient count, average wait time, % seen within 30 minutes, etc.)
PivotTables & PivotCharts: aggregate the data for each visual
Slicers: interactive year and month filtering
Dashboard design: KPI cards, sparklines, pie/donut/bar/column charts
---
⚙️ How It Was Built
Import & transform data with Power Query (clean columns, fix data types, create helper fields).
Create the data model in Power Pivot and define relationships between tables.
Write DAX measures for the KPIs (total patients, average wait time, satisfaction, % on time).
Build PivotTables for each analysis (age, gender, admission status, department referral).
Create charts and KPI cards from the PivotTables.
Add slicers (year and month) and connect them to all PivotTables.
Assemble and format the final one-page dashboard.
---
📂 Repository Structure
```
├── README.md
├── Hospital\_ER\_Dashboard.xlsx      # Excel workbook with the dashboard
└── screenshots/
    └── Final\_Dashboard\_Of\_Hospital\_Emergency\_Room.png
```
(Adjust file names to match your repository.)
---
▶️ How to Use
Download the `.xlsx` file.
Open it in Microsoft Excel (desktop version recommended, since Power Pivot and Power Query are used).
Use the year and month slicers to explore the dashboard.
If the data does not refresh, go to Data → Refresh All.
---
🙏 Credits
This project was built by following the tutorial by Satish Dhawale (Skill Course) on YouTube:
▶️ [Add the video title and link here]
I followed the tutorial to learn the workflow and recreate the dashboard. The dataset and dashboard concept come from the tutorial.
---
👤 Author
Sujal Sharma
GitHub: @Sujalsharma745
