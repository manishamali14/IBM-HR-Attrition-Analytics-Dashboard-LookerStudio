# IBM HR Attrition Analytics Dashboard (Looker Studio)

## About the Project

Employee attrition is a big cost for any company because hiring and training new people takes a lot of time and money. In this project I built an interactive two page dashboard in Google Looker Studio using the IBM HR Analytics dataset. My goal was to find out which employees are leaving, why they might be leaving, and what HR can do to keep them.

## Project Requirements

* Show the overall attrition rate and key HR numbers at a glance
* Compare attrition across departments, job roles, gender, age, income and travel
* Allow users to filter the data and explore it on their own
* Turn the findings into clear recommendations for HR

## Tools and Technologies

* **Google Looker Studio** for building the dashboard
* **Google Sheets** as the data source
* **IBM HR Analytics Employee Attrition dataset** (Kaggle, 1,470 employees, 35 columns)
* Calculated fields and CASE statements for custom metrics and groups

## Process

1. **Data Collection:** Downloaded the IBM HR Attrition dataset from Kaggle and uploaded it to Google Sheets.
2. **Data Understanding:** Checked columns, data types and confirmed there were no missing or duplicate values.
3. **Data Preparation:** Created calculated fields in Looker Studio such as Attrition Rate %, Age Group (18 to 25, 26 to 35, 36 to 45, 46 to 60) and Income Bracket (Low, Mid, Upper Mid, High).
4. **Dashboard Design:** Built two pages, an HR Overview page and an Advanced Attrition Analysis page, with navigation buttons between them.
5. **Interactivity:** Added filter controls for Department, Gender, OverTime, Job Role, Age Group and Income Bracket.
6. **Analysis:** Studied the charts to find patterns and wrote down insights and recommendations.

## Dashboard Pages

**Page 1: HR Overview** shows KPI cards (Total Employees, Employees Who Left, Avg Monthly Income, Avg Age), attrition split, attrition by department, gender distribution, attrition by business travel and employee count by job role.

**Page 2: Advanced Attrition Analysis** shows attrition rate by department, satisfaction level, age group, income bracket and a department by gender heatmap table, with a company average reference line.

![HR Overview](IBM%20Attrition%20Rate1.png)
![Advanced Analysis](IBM%20Attrition%20Rate2.png)

## Key Insights

* Out of **1,470 employees, 237 left**, giving an overall attrition rate of **16.1%**.
* **Sales has the highest attrition rate (20.6%)**, followed by Human Resources (19.1%) and R&D (13.8%). R&D has the most leavers in number (133) only because it is the largest department.
* **Female employees in HR show 30% attrition**, the highest of any group in the heatmap.
* **Young employees aged 18 to 25 have 35.8% attrition**, more than double the company average. Attrition drops to 9.2% for ages 36 to 45.
* **Low income employees (below 3K) leave the most** at nearly 30%, while the high income group is under 10%.
* Employees who **travel frequently** leave much more often than those who do not travel.
* Employees with **low job satisfaction** have the highest attrition, while very high satisfaction has the lowest.
* Overall, male attrition (17.0%) is slightly higher than female attrition (14.8%).

## Recommendations

* **Review pay for low income roles** and introduce clear salary growth plans, since low income is strongly linked with leaving.
* **Create mentorship and career growth programs for young employees** to reduce the very high attrition in the 18 to 25 group.
* **Focus retention efforts on the Sales team** through better incentives, realistic targets and recognition.
* **Look into the 30% female attrition in HR** using exit interviews and feedback to understand the root cause.
* **Reduce frequent business travel** where possible or offer travel allowances and remote meeting options.
* **Run regular satisfaction surveys** and act quickly on low scores before employees decide to leave.

## Future Improvements

* Add a predictive model (like logistic regression) to flag employees at high risk of leaving.
* Include more factors such as work life balance, years since last promotion and overtime in deeper analysis.
* Connect the dashboard to live HR data so it updates automatically.

## Files in this Repository

* `IBM Attrition Rate1.png` : screenshot of the HR Overview page
* `IBM Attrition Rate2.png` : screenshot of the Advanced Analysis page
* `IBM_HR_Attrition_Analytics_Dashboard.pdf` : full dashboard export

## Author

**Manisha Mali**
GitHub: [manishamali14](https://github.com/manishamali14)
