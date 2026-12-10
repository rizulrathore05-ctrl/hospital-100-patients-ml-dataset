Hospital Patient Management & Analytics Dashboard

## 1. Project Overview

The *Hospital Patient Management & Analytics Dashboard* is a healthcare data analytics project designed to help hospital administrators understand patient interactions, departmental workload, priority levels, patient experience, and operational performance.

The project uses a dataset of 100 patient interaction records containing 29 columns. It transforms raw healthcare data into meaningful information through data analysis, visualizations, and an Excel-based dashboard.

The primary objective is to support data-driven hospital management decisions and identify areas that may require operational improvement.

## 2. Project Objectives

- Organize and analyze hospital patient interaction records.
- Monitor department-wise patient issues and workload.
- Identify high, medium, and low-priority cases.
- Analyze patient experience and negative experience trends.
- Monitor patient information and structured handover compliance.
- Understand monthly and shift-wise interaction patterns.
- Generate useful insights for hospital administrators.

## 3. Dataset Description

*Dataset Name:* Hospital_100_Patients_ML_Dataset.csv

| Dataset Information | Details |
|---|---|
| Total Records | 100 |
| Total Columns | 29 |
| Data Type | Structured healthcare data |
| Date Range | January–December 2026 |
| Departments | 9 |
| Target Variable | Target_Is_Negative |

### Key Data Categories

*A. Patient and Record Information*
- Patient_ID
- Record_ID
- Record_Origin

*B. Interaction Details*
- Interaction_Date
- Month_Num
- Quarter
- Day_of_Week
- Is_Weekend
- Interaction_Hour
- Shift

*C. Clinical and Operational Information*
- Scenario
- Variant
- Main_Domain
- Sub_Category_1
- Sub_Category_2
- Responsible_Department

*D. Priority and SLA Information*
- Priority_Level
- Priority_Score
- Target_SLA_Minutes

*E. Communication and Handover*
- Nurse_Opening_Style
- Doctor_Opening_Style
- Dialogue_Word_Count
- Issue_Word_Count
- Patient_Informed_Flag
- Structured_Handover_Flag

*F. Patient Experience*
- Issue_Summary_Text
- Suggested_Follow_Up_Text
- Patient_Experience_Signal
- Target_Is_Negative

## 4. Tools and Technologies

The project uses the following tools and technologies:

| Tool | Purpose |
|---|---|
| Microsoft Excel | Dashboard creation and data visualization |
| CSV | Dataset storage |
| Data Analysis | Healthcare performance analysis |
| Charts and Graphs | Visual representation of findings |

Potential technologies for future development:
- Python
- Pandas
- NumPy
- SQL
- SQLite / MySQL
- Power BI
- Streamlit
- Scikit-learn

## 5. Dashboard Features

The Excel dashboard provides the following analytical sections:

### A. Executive Overview
Displays key performance indicators:
- Total patient records
- Negative patient experience records
- High-priority cases
- Number of departments
- Patient information compliance

### B. Department Analysis
- Department-wise patient interactions
- Department-wise workload
- Negative experience cases
- Negative experience percentage

### C. Priority and SLA Analysis
- High-priority cases
- Medium-priority cases
- Low-priority cases
- Average target SLA by priority level

### D. Patient Experience Analysis
- Patient experience distribution
- Positive and negative experience patterns
- Negative experience percentage

### E. Monthly Interaction Trends
- Monthly patient interactions
- Monthly negative experience records
- Changes in interaction patterns over time

### F. Process Compliance
- Patient informed percentage
- Structured handover percentage
- Negative patient experience percentage

## 6. Key Findings

Based on the supplied dataset:

| Metric | Result |
|---|---:|
| Total Patient Records | 100 |
| Negative Experience Records | 55 |
| Negative Experience Rate | 55% |
| Number of Departments | 9 |
| High-Priority Cases | 55 |

These findings provide an initial overview of patient interactions and operational performance.

*Note:* These are descriptive findings from the supplied dataset, not evidence of hospital-wide performance.

## 7. How to Use the Dashboard

1. Download the Excel dashboard file.
2. Open it using Microsoft Excel.
3. Navigate to the Dashboard worksheet.
4. Review the executive overview and key performance indicators.
5. Explore department-wise workload and priority analysis.
6. Review patient experience and monthly interaction charts.
7. Open the Patient Data worksheet to examine the original records.
8. Use the additional analysis worksheets for supporting information.

## 8. Important Data Interpretation Notes

- Target_SLA_Minutes represents the target response time, not actual response time.
- Target_Is_Negative is the target variable indicating negative patient experience.
- Patient identifiers should not be used as predictive machine-learning features.
- Patient_Experience_Signal should not be used to predict Target_Is_Negative because it directly corresponds to the target outcome.
- The dataset contains only 100 records, so conclusions should be interpreted cautiously.
- The dataset is not sufficient to establish clinically validated predictive models.

## 9. Future Scope

The project can be expanded into a complete healthcare analytics system through:

1. Relational database development using SQL.
2. Automated data cleaning using Python.
3. Interactive dashboards using Power BI or Streamlit.
4. Exploratory Data Analysis (EDA).
5. Machine-learning models using Logistic Regression, Decision Tree, and Random Forest.
6. Predictive analysis of negative patient experience.
7. Department-wise performance monitoring.
8. Automated hospital management reports.

## 10. Project Outcome

This project demonstrates how structured healthcare data can be converted into meaningful operational insights.

It provides practical exposure to:
- Healthcare data management.
- Hospital operations analysis.
- Patient experience monitoring.
- Departmental performance measurement.
- Healthcare data visualization.
- Data-driven decision-making.

## 11. Project Information

*Project Title:* Hospital Patient Management & Analytics Dashboard

*Domain:* Healthcare Management and Digital Health

*Project Type:* Healthcare Data Analytics

*Dataset Size:* 100 Patient Records

*Primary Deliverable:* Excel-Based Hospital Analytics Dashboard

*Purpose:* Academic learning, healthcare analytics training, and professional portfolio development.
