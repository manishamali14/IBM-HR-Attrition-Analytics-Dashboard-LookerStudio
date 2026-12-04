# IBM HR Attrition Analytics Dashboard (Looker Studio)

## About the Project

Employee attrition is a big cost for any company because hiring and training new people takes a lot of time and money. In this project I built an interactive two page dashboard in Google Looker Studio using the IBM HR Analytics dataset. My goal was to find out which employees are leaving, why they might be leaving, and what HR can do to keep them.

## Live Dashboard

You can view and interact with the dashboard here: [IBM HR Attrition Dashboard (Looker Studio)](https://datastudio.google.com/reporting/b53fb952-be57-4831-82cd-1b9e0f2b721a/page/p_kssavarv7d)

## Project Requirements

* Show the overall attrition rate and key HR numbers at a glance
* Compare attrition across departments, job roles, gender, age, income and travel
* Let users filter the data and explore it on their own
* Turn the findings into recommendations for HR

## Tools and Technologies

* Google Looker Studio
* Google Sheets (data source)
* IBM HR Analytics Employee Attrition dataset from Kaggle (1,470 employees, 35 columns)
* Calculated fields and CASE statements

## Process

1. Downloaded the IBM HR Attrition dataset from Kaggle and uploaded it to Google Sheets.
2. Checked the columns and data types. There were no missing or duplicate values.
3. Created calculated fields in Looker Studio like Attrition Rate %, Age Group (18 to 25, 26 to 35, 36 to 45, 46 to 60) and Income Bracket (Low, Mid, Upper Mid, High).
4. Built two pages, an HR Overview page and an Advanced Attrition Analysis page, with buttons to move between them.
5. Added filters for Department, Gender, OverTime, Job Role, Age Group and Income Bracket.
6. Went through the charts to find patterns and wrote down my insights and recommendations.

## Dashboard Pages

**HR Overview:** KPI cards (Total Employees, Employees Who Left, Avg Monthly Income, Avg Age), attrition split, attrition by department, gender distribution, attrition by business travel and employee count by job role.

**Advanced Attrition Analysis:** attrition rate by department, satisfaction level, age group and income bracket, plus a department and gender table. I added a company average line to some charts so it is easy to see which groups are above average.

![HR Overview](IBM%20Attrition%20Rate1.png)
![Advanced Analysis](IBM%20Attrition%20Rate2.png)

## Key Insights

* Out of 1,470 employees, 237 left, so the overall attrition rate is **16.1%**.
* Sales has the highest attrition rate at 20.6%, then HR (19.1%) and R&D (13.8%). R&D has the most leavers in number (133) but that is because it is the biggest department.
* Female employees in HR have 30% attrition, which is the highest in the department and gender table.
* Employees aged 18 to 25 leave the most at **35.8%**, more than double the company average. It drops to 9.2% for ages 36 to 45.
* Low income employees (below 3K) have nearly 30% attrition while the high income group is under 10%.
* Frequent travellers leave a lot more than people who don't travel.
* Low job satisfaction means higher attrition, and very high satisfaction has the lowest.
* Male attrition (17.0%) is a bit higher than female attrition (14.8%).

## Recommendations

* Review salaries for low income roles and give a clear path for pay growth.
* Start mentorship and career growth programs for younger employees, since the 18 to 25 group has very high attrition.
* Focus on keeping the Sales team with better incentives, realistic targets and recognition.
* Use exit interviews to understand why so many women are leaving the HR department.
* Cut down on frequent business travel where possible, or offer travel allowances and more online meetings.
* Run satisfaction surveys regularly and act on low scores early.

## Future Improvements

* Add a prediction model like logistic regression to find employees who might leave.
* Look deeper into factors like work life balance, years since last promotion and overtime.
* Connect the dashboard to live HR data so it updates automatically.

## Files in this Repository

* `IBM Attrition Rate1.png` : HR Overview page screenshot
* `IBM Attrition Rate2.png` : Advanced Analysis page screenshot
* `IBM_HR_Attrition_Analytics_Dashboard.pdf` : full dashboard export

## Author

**Manisha Mali**
GitHub: [manishamali14](https://github.com/manishamali14)
