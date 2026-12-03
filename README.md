# HR Analytics Dashboard: Employee Attrition (Tableau)

An interactive Tableau dashboard that shows how many employees leave, who they are and what they have in common, so HR can focus retention work where it matters.

## Data
1,470 employees (IBM HR attrition dataset) with 39 fields: department, job role, age band, gender, education field, marital status, overtime, monthly income, job satisfaction, work-life balance, years at company, years since last promotion, and attrition (yes/no).

## What the dashboard shows
- Headline KPIs: total employees, attrition count and rate, active employees, average age
- Attrition by department, job role, education field, age band and gender
- Job satisfaction by job role
- Drill-down filters for department and other dimensions

## Key findings
Overall, **237 of 1,470 employees left (16.1%)**. Average age is 36.9.

| Factor | Highest attrition | Lowest attrition |
|---|---|---|
| Overtime | Works overtime: **30.5%** | No overtime: 10.4% |
| Age band | Under 25: **39.2%** | 35–44: 10.1% |
| Job role | Sales Representative: **39.8%** | Research Director: 2.5% |
| Job level | Level 1 (entry): **26.3%** | Level 4: 4.7% |
| Marital status | Single: **25.5%** | Divorced: 10.1% |
| Business travel | Travels frequently: **24.9%** | No travel: 8.0% |
| Department | Sales: **20.6%** | R&D: 13.8% |

**What this means for HR:** attrition is concentrated in young, entry-level, single employees who work overtime or travel often, especially in sales roles. Overtime is the strongest lever HR controls: people who work overtime leave about 3 times as often as those who don't.

## Tools
Tableau (calculated fields, filters, dashboard actions) · Excel for data preparation

## Files
| File | What it is |
|---|---|
| `HR ANALYTICS DASHBOARD.twbx` | Packaged Tableau workbook (opens in Tableau Public / Desktop) |
| `HR Data.xlsx - HR data.csv` | Source data |
