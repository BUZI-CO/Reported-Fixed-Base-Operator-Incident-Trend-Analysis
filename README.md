# Fixed Base Operator Human Factor Trend Analysis (2016–2025)

## Project Overview

An analysis of human factor trends in Fixed Base Operator (FBO)
operations using data from NASA's Aviation Safety Reporting System
(ASRS). This repository documents the technical workflow, from
initial data exploration and transformation in SQL Server to
visualization in Power BI.

**Tools & Technologies:** SQL Server | SSMS | Power BI | Excel

---

## 1. Data Acquisition

The original dataset was obtained from NASA's Aviation Safety
Reporting System (ASRS) and contains aviation incident records
relevant to the analysis of human factors in FBO operations.

<img width="959" height="530" alt="ASRS Excel" src="https://github.com/user-attachments/assets/78bfddfc-7a50-4715-a78b-5ed2896ed264" />

---

## 2. Data Exploration

Used SQL Server to explore the dataset and extract relevant
variables, including event date, reporter organization,
primary problem, and contributing human factors.

[Download Data Exploration Script (.sql)](https://github.com/user-attachments/files/35476672/ASRS.Query.1.sql)

<img width="959" height="565" alt="ASRS SQL 2" src="https://github.com/user-attachments/assets/f5c546c6-1bb9-4c4a-8ab7-1c9ebb25fd30" />

---

## 3. Human Factor Extraction and Analysis

Used SQL to examine individual human factor categories,
apply conditional aggregations, and prepare multi-value
human factor records for further analysis.

[Download Human Factor Analysis Script (.sql)](https://github.com/user-attachments/files/35476686/SQLQuery3.sql)

<img width="955" height="367" alt="ASRS SQL 3" src="https://github.com/user-attachments/assets/b923b8cc-c40e-4839-a4df-b39c3a27bdd5" />

---

## 4. Data Preparation

Structured the dataset so that each row represented an
individual human factor occurrence, enabling analysis
across human factor categories and reporting periods.

<img width="959" height="528" alt="ASRS Excel 2" src="https://github.com/user-attachments/assets/374a5163-1a54-4d8a-9c98-0e25ce833b02" />

---

## 5. Power Query Transformation

Imported the cleaned dataset into Power BI and used
Power Query to transform event dates and prepare
the data for annual and quarterly trend analysis.

<img width="959" height="563" alt="Power BI 1" src="https://github.com/user-attachments/assets/4d1cc00c-b3c8-4394-8608-ce43ac4dce84" />

---

## 6. Power BI Dashboard

Developed an interactive dashboard to visualize 3,473
human factor occurrences across 12 categories.

The dashboard enables analysis of:

- Annual human factor trends from 2016 to 2025
- Total occurrences by human factor category
- Quarterly totals and annual averages
- Category-specific trends through interactive filtering

<img width="713" height="401" alt="Screenshot 2026-11-21 232857" src="https://github.com/user-attachments/assets/eb96f822-4fb2-42c3-890d-6174f30b5bbb" />

<img width="714" height="399" alt="Screenshot 2026-11-21 232144" src="https://github.com/user-attachments/assets/85a61f49-a93f-4828-96ba-69597c88a775" />

<img width="713" height="401" alt="Screenshot 2026-11-21 232124" src="https://github.com/user-attachments/assets/95a7840e-82d5-471b-b417-da4bc52bf195" />

<img width="713" height="400" alt="Screenshot 2026-11-21 232100" src="https://github.com/user-attachments/assets/1c35adfc-337a-400f-aeca-93e8b5198245" />

<img width="713" height="401" alt="Screenshot 2026-11-21 232034" src="https://github.com/user-attachments/assets/3d66e6a6-066c-4f8d-a19e-07b222b66e90" />

<img width="713" height="400" alt="Screenshot 2026-11-21 232015" src="https://github.com/user-attachments/assets/af320317-d82e-4780-94ca-264e3edb1e0b" />

<img width="714" height="401" alt="Screenshot 2026-11-21 231946" src="https://github.com/user-attachments/assets/59e41472-cead-4cb6-9071-ba86437a5525" />

<img width="715" height="398" alt="Screenshot 2026-11-21 231914" src="https://github.com/user-attachments/assets/2a42ae93-ed9d-43e8-b574-13d8e6d8493e" />

<img width="713" height="399" alt="Screenshot 2026-11-21 231846" src="https://github.com/user-attachments/assets/b9d2f9a5-ad51-45ef-9a9e-10f2ac622a5b" />

<img width="713" height="400" alt="Screenshot 2026-11-21 231818" src="https://github.com/user-attachments/assets/347c3ebc-e992-4e82-98e0-87eb4f15f701" />

<img width="713" height="400" alt="Screenshot 2026-11-21 231750" src="https://github.com/user-attachments/assets/d859523e-b159-46f7-808a-dbb741151051" />

<img width="713" height="401" alt="Screenshot 2026-11-21 231723" src="https://github.com/user-attachments/assets/8ac0b65a-a8cd-432e-bb80-1dfaa0a133b4" />

<img width="713" height="397" alt="Screenshot 2026-11-21 231656" src="https://github.com/user-attachments/assets/e94be24b-d939-446b-9908-b57b16ec0481" />

---

## Data Source

[NASA Aviation Safety Reporting System (ASRS)](https://asrs.arc.nasa.gov/search/database.html)

ASRS reports are voluntarily submitted. Reported occurrences
should not be interpreted as definitive aviation incident rates.
