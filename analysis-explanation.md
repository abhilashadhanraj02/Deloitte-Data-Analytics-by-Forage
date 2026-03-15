# Analysis Explanation

This document explains the analytical approach used in the Deloitte Data Analytics Job Simulation provided by Forage.

## Project Context
The simulation was designed by Deloitte to replicate a real-world consulting scenario where analysts are asked to investigate operational inefficiencies and organizational issues using data.

The project consisted of two main analytical tasks.

---

## Task 1: Machine Downtime Analysis

### Objective
Identify which factory experiences the most machine downtime.

### Method

A calculated field called **"Unhealthy"** was created in Tableau.

Logic used:

If machine status = "Unhealthy", assign a value of **10 minutes** of downtime.

IF [Status] = "unhealthy" THEN 10
ELSE 0
END

This allowed each unhealthy machine record to represent **10 minutes of potential downtime**.

### Visualization

Two visualizations were created in Tableau:

1. **Down Time per Factory (Bar Chart)**
   - Displays the total downtime for each factory.

2. **Machine Downtime Breakdown**
   - Shows the downtime by machine within the selected factory.

### Dashboard

Both charts were combined into an **interactive dashboard**.

Feature:
Selecting a factory in the first chart filters the second chart to show only machines within that factory.

This interaction helps quickly identify which machines are contributing most to downtime.

---

## Task 2: Gender Pay Equality Analysis

### Objective
Investigate gender pay equality across job roles and factory locations.

The dataset contained the following columns:

- Factory
- Job Role
- Equality Score

The equality score ranged from **-100 to +100**, where **0 indicates perfect equality**.

### Classification

A new column called **Equality Class** was created in Excel to categorize the equality score.

Rules used:

| Equality Score Range | Classification |
|--------------------|---------------|
| -10 to +10 | Fair |
| 11 to 20 or -11 to -20 | Unfair |
| >20 or <-20 | Highly Discriminative |

Excel formula used:
=IF(ABS(C2)<=10,"Fair",IF(ABS(C2)<=20,"Unfair","Highly Discriminative"))

The **ABS() function** ensures both positive and negative inequality values are treated equally.

---

## Key Skills Demonstrated

- Data Visualization
- Dashboard Design
- Excel Data Classification
- Business Data Interpretation
- Problem-Solving with Data

Tools used:

- Tableau
- Microsoft Excel

---

## Business Impact

The analysis enables Daikibo Industrials to:

- Identify factories with operational inefficiencies
- Detect machines contributing to downtime
- Identify job roles with potential gender pay inequality
- Support data-driven decision-making
