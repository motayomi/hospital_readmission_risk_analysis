# <p align="center">HOSPITAL READMISSION RISK ANANLYSISI</p>
# <p align="center">![Pic](https://static.vecteezy.com/system/resources/previews/025/756/283/non_2x/flat-design-healthcare-hospital-icon-medical-concept-with-hospital-building-vector.jpg)</p>



## Business Problem: 
Hospital readmissions within 30 days of discharge represent a significant challenge for healthcare organisations, leading to increased operational costs, potential financial penalties, and concerns about the quality of patient care.
This project analyses 10 years of healthcare data from 130 hospitals across the United States to identify key factors associated with patient readmissions, including patient demographics, medical diagnoses, treatment patterns, and healthcare utilisation.
The primary objective is to generate actionable, data-driven insights that enable healthcare providers to identify high-risk patients, improve post-discharge care, optimise resource allocation, reduce avoidable readmissions, and ultimately improve patient outcomes while minimising financial losses.


## Data & Tools:
- **Dataset**: Diabetes 130-US Hospitals for Years 1999-2008 (UCI Machine Learning Repository, CC BY 4.0) ~100,000 patient encounters across 130 hospitals, 1999-2008
- **Database**: MySQL Workbench
- **Techniques Used**: CTEs, Window Functions (RANK, NTILE), CASE-based risk tiering, correlated subqueries, and multi-table joins

## Approach/Methodology
- **Cleaning**: Replaced placeholder missing values with NULLS, removed a column with about 97% missing data, kept only one encounter per patient to avoid duplicate bias, and removed patients who were inactive or were discharged to hospice.
- **Exploratory analysis**: Established baseline readmission rates by age, admission type, and diagnosis category.
- **Advanced analysis**: Built a reusable high-risk patient group with a CTE, applied window function to rank patients by risk, grouped them by medication use and number of diagnoses, and found diagnosis categories with above average readmission rates.
- **Findings**: Summarized the results into four key findings that connect back to the main business problem.


## Key SQL Techniques Used 
- CTEs to stage a clean, reusable risk cohort across multiple queries.
- Window functions: RANK() OVER (PARTITION BY) to rank medication burden within age groups, NTILE(4) to build risk quartiles.
- CASE-based tiering to convert continuous variables into business-readable risk categories.
- Correlated subqueries with HAVING to isolate diagnosis categories performing above the population-wide average.
- Multi-table joins against ID-mapping reference tables to convert numeric codes into readable labels.

## Findings
- Circulatory and diabetes diagnoses had the highest readmission rates among all diagnosis categories, and both exceeded the average readmission rate.
- Patients with more prior inpatient visits in the prior year showed a substantially elevated readmission risk, supporting prior-utilization as a strong predictive signal.
- Discharge disposition mattered significantly. Patients discharged to certain facility types showed measurably different readmission rates than those discharged home.
- Findings around medication changes at discharge and A1C testing during the stay both align with the original clinical research question this dataset was collected to investigate.

## Recommendations
- Focus discharge planning and follow-up on patients with the highest risk based on past hospital visits.
- Give extra care coordination to patients with heart/circulatory conditions and diabetes, given they have higher readmission rates.
- Review discharge processes at facilities with high readmission rates to find areas that could be improved.
