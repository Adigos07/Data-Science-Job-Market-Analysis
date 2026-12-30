# Data-Science-Job-Market-Analysis
Analysis of data science job market trends, salaries and remote work patterns (2020–2023).
# Data Science Job Market Analysis (2020–2023)

## Project Overview

This project investigates trends in the global data science job market between 2020 and 2023, focusing on salary patterns, experience levels, geographical differences, remote working arrangements and company characteristics.

The analysis was originally undertaken as part of my MSc dissertation in Business Analytics and Management Science at the University of Southampton.

Two datasets were consolidated to create a combined dataset of **4,362 job records**. Python was used for data cleaning, exploratory data analysis and statistical testing, while Power BI was used to develop an interactive dashboard.

## Research Objectives

The project addresses five research questions:

1. **Salary Trends:** How have average and median salaries in the data science job market changed between 2020 and 2023?
2. **Experience and Job Titles:** How do salaries differ across experience levels and job titles?
3. **Geographical Differences:** How does geographical location influence data science salaries?
4. **Remote Work and Compensation:** What relationship exists between remote working arrangements and salary levels?
5. **Company Characteristics:** How do company size and employment type influence salary differences?

## Tools and Technologies

- **Python:** Data cleaning, exploratory data analysis and statistical analysis.
- **Pandas and NumPy:** Data manipulation and numerical operations.
- **Matplotlib:** Data visualisation.
- **SciPy:** Statistical hypothesis testing.
- **Scikit-posthocs:** Post-hoc statistical comparisons.
- **Power BI:** Interactive dashboard development.
- **Jupyter Notebook:** Analytical workflow and documentation.

## Dataset

This project uses two publicly available Kaggle datasets containing data science job salary records from 2020 to 2023.

The original Excel files are included in this repository:

| Dataset | File | Description |
|---|---|---|
| Dataset 1 | [ds_salaries 2020.xlsx](./ds_salaries%202020.xlsx) | Data science job salary records from 2020 |
| Dataset 2 | [ds_salaries.xlsx](./ds_salaries.xlsx) | Additional job salary records covering 2021–2023 |

The two datasets were consolidated into a combined dataset containing **4,362 records** for further analysis.

### Dataset Attributes

The datasets contain the following information:

- Work year
- Experience level
- Employment type
- Job title
- Salary and salary currency
- Salary in USD
- Employee residence
- Remote work ratio
- Company location
- Company size

## Methodology

The analysis followed these stages:

1. Data loading and consolidation.
2. Data cleaning and preprocessing.
3. Exploratory data analysis.
4. Salary analysis across years, experience levels, job titles and geographical regions.
5. Statistical testing to examine differences between groups.
6. Post-hoc comparisons where appropriate.
7. Data visualisation using Python and Power BI.

Statistical techniques included descriptive statistics, ANOVA, Shapiro-Wilk normality testing, Kruskal-Wallis testing and post-hoc comparisons.

## Power BI Dashboard

The interactive Power BI dashboard provides an overview of salary trends, job titles, experience levels and remote working patterns.

![Power BI Dashboard](Evolving%20Data%20Science%20Landscape.png)

## Research Question Visualisations

The following visualisations were developed to investigate the five research questions.

### Research Question 1: Salary Trends (2020–2023)

Examines changes in average and median salaries over time, including salary distributions and experience-level patterns.

- [Average and Median Salary Trends](average_and_median_salary_trends.webp)
- [Salary Distribution by Year](salary_distribution_by_year_boxplot.webp)
- [Experience Level Distribution by Year](experience_level_distribution_by_year.webp)

### Research Question 2: Salary by Experience and Job Title

Explores salary differences across experience levels and data science job roles.

- [Salary Distribution by Experience Level](salary_distribution_by_experience_level.webp)
- [Salary Distribution by Role Category](salary_distribution_by_role_category.webp)
- [Mean Salary by Role Category and Experience](mean_salary_by_role_category_and_experience.webp)

### Research Question 3: Geographical Salary Differences

Investigates salary variations across geographical regions and continents.

- [Average Salary by Continent](average_salary_by_continent.webp)
- [Salary Distribution by Continent](salary_distribution_by_continent.webp)
- [Salary Distribution Histogram by Continent](salary_distribution_histogram_by_continent.webp)
- [Country Record Counts](country_record_counts.webp)

### Research Question 4: Remote Work and Compensation

Examines the relationship between remote working arrangements and salary patterns.

- [Salary Distribution by Remote Work Category](salary_distribution_by_remote_work_category.webp)
- [Average Salary Trends by Remote Work Category](average_salary_trends_by_remote_work_category.webp)
- [Salary by Role and Remote Status](average_salary_by_role_and_remote_status.webp)
- [Remote Work Group Comparisons](tukey_hsd_remote_work_groups.png)

### Research Question 5: Company Size and Employment Type

Examines salary differences across company sizes and employment arrangements.

- [Salary Summary by Company Size](salary_summary_by_company_size.webp)
- [Company Size Record Counts](company_size_record_counts.webp)
- [Salary Distribution by Employment Type](salary_distribution_by_employment_type.webp)
- [Salary Summary by Employment Type](salary_summary_by_employment_type.png)
- [Company Size Post-hoc Comparisons](company_size_tukey_hsd.webp)
- [Employment Type Post-hoc Comparisons](employment_type_tukey_hsd.webp)

## Key Findings

The dissertation identified several important trends:

- Mean annual salary increased from **$94,010.38 in 2020 to $149,045.54 in 2023**.
- Median annual salary increased from **$74,130 in 2020 to $143,860 in 2023**.
- AI and Computer Vision roles experienced substantial salary growth over the study period.
- Remote working patterns varied across geographical regions, with India showing a different pattern from the overall global dataset.
- Salary differences were also examined across experience levels, job titles, company sizes and employment types.

## Limitations

- The analysis covers a four-year period from 2020 to 2023.
- Geographical analysis was conducted primarily at country level rather than city level.
- The study relies on quantitative secondary data and does not incorporate qualitative perspectives.
- Findings are dependent on the coverage and quality of the source datasets.

## Repository Contents

- `data_science_job_market_analysis.ipynb` – Reconstructed Python analysis based on the original datasets.
- `requirements.txt` – Python dependencies.
- Excel datasets – Original source datasets.
- Visualisation files – Charts and statistical outputs from the dissertation.
- `Evolving Data Science Landscape.png` – Power BI dashboard screenshot.

## Acknowledgement

This project is based on secondary datasets sourced from Kaggle and was developed as part of my MSc dissertation in Business Analytics and Management Science.
