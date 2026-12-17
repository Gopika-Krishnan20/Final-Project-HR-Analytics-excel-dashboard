# 📊 HR Data Analytics - Excel Final Project

An interactive Excel dashboard that analyses HR data for **12,000 employees** across five departments, covering headcount, salary, bonus, performance, overtime, gender mix and education.

![Dashboard preview](https://github.com/Gopika-Krishnan20/Final-Project-HR-Analytics-excel-dashboard/blob/main/Screenshot%202026-12-17%20165120.png)

## 🎯 Objective
Turn raw HR data into a clean, interactive dashboard that helps answer:
- Which departments are the largest and how do they differ in pay and bonus?
- How does performance vary by department?
- Is overtime balanced across teams?
- How do salary and gender distribution look across the workforce?

## 🗂️ Dataset
- **Rows:** 12,000 employees
- **Columns (22):** Emp_ID, Name, Department, Experience, Salary, Performance, Age, Gender, City, State, Joining_Date, Last_Promotion_Date, Education, Marital_Status, Work_Mode, Manager, Team, Bonus, Leave_Balance, Attrition, Overtime_Hours, Training_Hours
- **Departments:** Finance, HR, IT, Marketing, Operations

## 🧹 Data Cleaning
- Removed misaligned and inconsistent rows from the raw sheet
- Standardised dates (Joining_Date, Last_Promotion_Date) to a proper date format
- Filled missing/invalid values (e.g. "Unknown" where no value was available)
- Derived `City` from `State` using an `IFS` formula
- Kept the cleaned data in the `HR_Data_Advanced` sheet and the raw data in `Sheet1`

## 🛠️ Tools & Excel Features Used
- Pivot Tables and Pivot Charts
- Slicers for interactive filtering (Department, Gender, Education)
- KPI cards (`GETPIVOTDATA`)
- `IFS` formula, data cleaning and formatting
- Dashboard design in a consistent green theme

## 📈 Dashboard Contents
| KPI / Chart | What it shows |
|---|---|
| Total Employee Count | 12,000 |
| Average Salary | ≈ 109,408 |
| Total Bonus | ≈ 329.4M |
| Employees by Department | Headcount per department |
| Average Salary by Department | Pay comparison |
| Department-wise Total Bonus | Bonus spend per department |
| Gender Distribution | Female / Male / Unknown split |
| Average Overtime Hours | Overtime per department |
| Average Performance | Performance score per department |
| Maximum Salary by Education | BSc, BTech, MBA, MSc |

## 🔍 Key Insights
1. **Marketing** has the most employees (5,052); **HR** has the fewest (1,707).
2. **Marketing** has the highest total bonus (≈ 139.6M of 329.4M).
3. Average salary is similar across departments (≈ 108K–111K), with **Operations** the highest.
4. **Marketing** has the highest average performance (≈ 3.53); **IT** the lowest (≈ 3.41).
5. Overtime is almost the same across departments (≈ 22.4–22.9 hours).
6. **BTech** employees have the highest maximum salary, followed by MBA, MSc and BSc.
7. Gender distribution is nearly even (Female 4,008 · Male 3,994 · Unknown 3,998).

## 💡 Recommendations
- Improve IT performance through training and skill-development programs.
- Review Marketing's workload, as it has the largest headcount.
- Maintain fair salary and bonus policies across departments.
- Monitor overtime to avoid burnout.
- Offer career development based on education and performance.
- Improve employee engagement across all departments.
- Use the dashboard regularly to track performance, salary, overtime and employee trends.

## ▶️ How to Use
1. Download `excel/HR_Analytics_Dashboard.xlsx`.
2. Open it in Microsoft Excel (desktop recommended, as slicers and pivot charts work best there).
3. Click **Enable Content** if prompted, then go to the **DASH BOARD** sheet.
4. Use the slicers to filter by department, gender or education.

## 🚀 Future Improvements
- Add attrition and training-hours analysis
- Add a year-wise joining/promotion trend
- Rebuild the dashboard in Power BI

## 👤 Author
*Gopika-Krishnan20* [GitHub](https://github.com/Gopika-Krishnan20)

*This was my first Excel project. Feedback is welcome!*
