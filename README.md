# **HR Analytics Dashboard | Meridian Global Workforce Intelligence**

An executive-level HR analytics dashboard that tracks headcount, attrition, tenure, job satisfaction and gender mix for **Meridian Global**. The Executive Overview page gives leadership a single-screen view of who is leaving, when, why, and where, across departments and countries.

------------------------------------------------------------------

## **Dashboard Preview**

![Dashboard Screenshot](https://github.com/AdeniyiEmmanuel1/MERIDANHR_ANALYTICS/blob/main/docs/meridan%20HR%20DASHBOARD.png)

------------------------------------------------------------------

## **Project Overview**

This project delivers a 12-month view of workforce health (1 Nov 2025 – 31 Oct 2026, data as of 31 Oct 2026). It answers the core questions HR leadership asks: How many people do we have? How fast are we losing them? Why are they leaving? Which departments, countries and demographics are most affected?

A shared filter panel (Country and Department) controls every visual on the page, with a one-click **Reset filters** button. An "About this report" panel documents the reporting period, the attrition methodology and the data source so every number can be interpreted consistently.

## **Executive Overview - Features & KPIs**

- **Active Headcount KPI:** 232 employees
- **Attrition Rate KPI:** 12.0%
- **Employee Exits KPI:** 28 exits in the period
- **Avg Tenure KPI:** 5.0 years
- **Avg Job Satisfaction KPI:** 3.39
- **Employee Exits by Month:** smooth area chart with data labels; exits peak in October (5), followed by February (4), and drop to their lowest points in May and September (1 each)
- **Gender Breakdown Cards:**
  - Male Employees: 73, with a 9.46% attrition rate, 31.47% share of workforce and 7 exits
  - Female Employees: 42, with a 16.87% attrition rate (highlighted in red as a concern), 18.10% share of workforce and 7 exits
- **Attrition Rate by Department:** horizontal bar chart ranking departments from highest to lowest
  - Operations 20.9% · Technology 15.1% · Marketing 13.6% · Finance 12.7% · Customer Support 10.7% · Sales 5.3% · Human Resources 3.8%
- **Employee Exits by Exit Reason:** horizontal bar chart of the 28 exits
  - Career Growth 7 · Compensation 6 · Other 5 · Management 4 · Relocation 3 · Work-Life Balance 3
- **Attrition Rate by Country:** ranked bar chart across 12 countries, with the selected country highlighted (United Kingdom, 12.0%)
  - Highest: Brazil 16.1%, Nigeria 14.9%, Germany 13.9%
  - Lowest: United Arab Emirates 9.4%
- **Dynamic filter panel:** Country, Department, Reset filters
- **Date context badges:** reporting window and "Data as of" stamp in the header

## **Key Insights**

- Overall attrition sits at **12.0%** (28 exits against an average headcount of roughly 233).
- **Operations** has the highest departmental attrition at **20.9%**, nearly four times that of Sales (5.3%) and over five times that of Human Resources (3.8%).
- **Career Growth and Compensation** account for 13 of the 28 exits (46%), pointing to promotion paths and pay as the main retention levers.
- **Female attrition (16.87%)** is notably higher than male attrition (9.46%).
- **Brazil, Nigeria and Germany** lead country-level attrition, all above 13%.
- Exits spike sharply in **October**, the most recent month in the window.

## **Navigation & Interactivity**

All visuals are cross-filtered. Selecting a country in the Attrition Rate by Country chart highlights it and re-scopes the rest of the page, while the Country and Department slicers in the left panel filter every KPI and chart at once. The **Reset filters** button restores the default view. Each visual also supports focus mode and filter/ellipsis options from its hover toolbar.

## **Attrition Methodology**

> **Attrition Rate = Exits ÷ Average Headcount**, where **Average Headcount = (Start + End) ÷ 2**

Reporting period: **Last 12 months (1 Nov 2025 – 31 Oct 2026)**.
Source: Meridian Global HR extract (synthetic training data).

## **Tools & Technologies**

- **Power BI Desktop:** data modelling, DAX measures, KPI cards, area and bar charts, slicers, cross-filtering and report layout
- **SQL Server / Excel:** source data preparation, cleaning and validation *(adjust to match your workflow)*
- **DAX:** measures for headcount, exits, attrition, tenure and satisfaction

## **Dataset**

Synthetic HR extract for Meridian Global, containing employee-level records such as:

- Employee ID, gender, country, department
- Hire date, exit date, active status
- Exit reason
- Tenure and job satisfaction score

## **Dashboard Design Process**

**This project followed a structured dashboard design approach:**

- **Step 1: Analyse Requirements:** Defined the questions HR leadership needs answered, selected KPIs (headcount, attrition, exits, tenure, satisfaction) and chose chart types suited to each question.
- **Step 2: Build Data Source:** Loaded and cleaned the HR extract, validated data types, handled nulls, and built the data model with a date table.
- **Step 3: Build Measures & Charts:** Created the DAX measures, built each visual, then formatted them with consistent colours, data labels and clean axes.
- **Step 4: Assemble Dashboard:** Laid out the KPI row, trend, demographic cards and breakdown charts in a grid, added the filter panel, the methodology note and the reset button.

## **Key Measures (DAX)**

```DAX
Active Headcount = CALCULATE ( DISTINCTCOUNT ( Employees[EmployeeID] ), Employees[IsActive] = TRUE () )

Employee Exits = CALCULATE ( DISTINCTCOUNT ( Employees[EmployeeID] ), NOT ISBLANK ( Employees[ExitDate] ) )

Average Headcount = ( [Start Headcount] + [End Headcount] ) / 2

Attrition Rate = DIVIDE ( [Employee Exits], [Average Headcount] )

Avg Tenure (Years) = AVERAGE ( Employees[TenureYears] )

Avg Job Satisfaction = AVERAGE ( Employees[JobSatisfaction] )

Male Attrition Rate = CALCULATE ( [Attrition Rate], Employees[Gender] = "Male" )

Female Attrition Rate = CALCULATE ( [Attrition Rate], Employees[Gender] = "Female" )

Share of Workforce = DIVIDE ( [Active Headcount], CALCULATE ( [Active Headcount], ALL ( Employees[Gender] ) ) )
```

> Table and column names are illustrative. Update them to match your data model.

## **Project File Structure**

- `HR_Executive_Overview.png`: Dashboard screenshot
- `Meridian_Global_HR.pbix`: Power BI report file
- `Meridian_Global_HR.csv`: HR dataset
- `README.md`: Project documentation

## **How to Explore This Project**

> Clone the repository: `git clone https://github.com/YOUR-USERNAME/YOUR-REPO.git`

> Open the `.pbix` file in Power BI Desktop (or connect to the dataset in your BI tool).

> Review the data model and the DAX measures listed above.

> Use the Country and Department slicers, click bars to cross-filter, and press **Reset filters** to return to the default view.

## **Author**

Created by **Aden Emmanuel**

LinkedIn: https://www.linkedin.com/in/aden-emmanuel-117440142/
