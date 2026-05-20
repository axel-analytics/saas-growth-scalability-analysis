# SaaS Growth Scalability Analysis

## Detecting Hidden Scalability Risks Behind SaaS Revenue Growth

End-to-end business analysis project focused on identifying structural growth weaknesses hidden beneath positive SaaS revenue expansion using **SQL, Python, and Power BI**.

![SaaS Business Overview](https://github.com/axel-analytics/saas-growth-scalability-analysis/blob/main/Power%20BI-SaaS/SaaS%20Business%20Overview.png?raw=true)


# Executive Summary

At first glance, the company appeared to be scaling successfully:

- Monthly Recurring Revenue (MRR) increased consistently
- Customer volume continued growing
- Revenue performance looked healthy across most periods

However, deeper analysis revealed a very different reality beneath the surface.

Although revenue continued increasing, customer acquisition efficiency deteriorated sharply, paid acquisition channels collapsed, and growth became increasingly dependent on organic momentum.

The objective of this project was to determine whether the company’s growth remained truly scalable — or if positive revenue trends were masking structural business fragility.

---

# Business Questions

This project was designed to answer several critical business questions:

- Was revenue growth still sustainable?
- Were paid acquisition channels still effective?
- Was customer growth slowing down?
- Which acquisition sources were deteriorating fastest?
- Was the business becoming overly dependent on specific channels?
- Which customer segments represented the highest revenue risk?

---

# Tools Used

- SQL (MySQL)
- Python (Pandas, NumPy)
- Power BI
- DAX

---

# Project Workflow

## 1. Data Preparation & Feature Engineering (Python)

The analysis started with a customer-level SaaS dataset containing:

- subscription activity
- acquisition channels
- customer usage behavior
- churn indicators
- monthly recurring revenue (MRR)

The raw dataset required significant preprocessing before business analysis could begin.

### Data Cleaning

Main preprocessing tasks included:

- validating raw SaaS snapshots
- converting date and numeric columns
- removing duplicated records
- handling missing values
- standardizing analytical structures

### Feature Engineering

Additional business-focused variables were created to improve analytical depth:

- engagement score
- revenue segmentation
- customer activity metrics
- monthly aggregation structures

This stage transformed operational SaaS data into a structured analytical model suitable for large-scale business analysis.

---

## 2. Business Analysis (SQL)

SQL was used to perform the core business investigation and identify hidden structural weaknesses behind the company’s apparent growth.

The analysis focused on five major areas.

### Monthly Business Performance

Monthly SaaS KPIs were analyzed to establish the company’s overall growth trajectory:

- active customers
- Monthly Recurring Revenue (MRR)
- churned customers
- churn rate

Although MRR continued increasing over time, early signals of scalability deterioration started appearing beneath headline growth metrics.

---

### MRR Growth Trend Analysis

Window functions were used to analyze month-over-month MRR evolution.

The analysis measured:

- absolute MRR growth
- monthly growth acceleration
- revenue momentum changes
- slowdown periods

The results showed that revenue continued growing, but growth velocity weakened progressively over time.

This indicated that the business was still expanding, but losing growth efficiency.

---

### New Customer Acquisition Analysis

Customer acquisition performance was analyzed using first-seen customer logic.

This revealed one of the project’s most important findings:

- new customer generation slowed substantially over time
- acquisition efficiency deteriorated despite positive revenue growth
- scalability became increasingly dependent on existing momentum

Although the company still generated revenue growth, customer expansion quality weakened significantly.

![Customer Growth Decline Analysis](Power%20BI-SaaS/Customer%20Growth%20Decline%20Analysis%20(2025).png)


### Acquisition Channel Dependency Analysis

Acquisition channels were compared across periods to evaluate long-term growth sustainability.

The analysis revealed severe deterioration across nearly all paid acquisition channels.

### Key findings:

- Paid Search customer acquisition fell by more than 79%
- LinkedIn Ads acquisition dropped over 70%
- Organic Search became the dominant acquisition source
- Referral channels concentrated an increasing share of customer generation

By late 2025, paid acquisition channels had become nearly irrelevant for scalable growth generation.

![SQL Acquisition Channel Decline](SQL-SaaS/sql_acquisition_channel_decline.png)


This created a major structural business risk:

> the company could still grow temporarily, but growth predictability and scalability became increasingly fragile.

---

### Revenue Downgrade Risk Analysis

Customer downgrade behavior was analyzed by company size using SQL window functions.

The analysis showed that:

- Enterprise customers generated the highest downgrade-related revenue losses
- Enterprise downgrades produced disproportionate financial impact
- revenue concentration risk increased operational fragility

Enterprise downgrade events alone represented nearly 50k in lost recurring revenue.

This suggested that revenue quality was significantly less stable than total MRR growth initially implied.

---

## 3. Dashboard Development (Power BI)

A complete Power BI dashboard was developed to communicate the full business narrative visually.

The dashboard focused on:

- MRR growth evolution
- customer acquisition slowdown
- paid acquisition collapse
- acquisition channel dependency
- downgrade-related revenue risk
- long-term scalability deterioration

The objective was not simply to visualize KPIs, but to explain why positive revenue growth alone can become misleading in SaaS businesses.

---

# Key Findings

## Revenue growth remained positive

The company continued increasing Monthly Recurring Revenue across most periods.

However, revenue growth alone failed to reflect underlying business deterioration.

---

## Customer acquisition slowed dramatically

New customer generation weakened progressively over time, reducing long-term scalability potential.

---

## Paid acquisition channels collapsed

Paid Search and LinkedIn Ads experienced severe acquisition deterioration and became increasingly ineffective.

Paid Search acquisition declined by more than 79%.

---

## Growth became increasingly dependent on organic acquisition

Organic Search and Referral channels gradually concentrated most customer acquisition activity.

While cheaper, this increased growth fragility and reduced scalability predictability.

---

## Enterprise downgrades created disproportionate revenue risk

Enterprise downgrade events generated the largest revenue losses, increasing concentration risk and reducing revenue stability.

---

# Final Business Conclusion

Although the company continued reporting positive revenue growth, the analysis revealed multiple structural weaknesses hidden beneath the surface.

The business became increasingly dependent on organic acquisition while paid acquisition efficiency collapsed across nearly every major channel.

At the same time:

- customer acquisition slowed significantly
- growth momentum weakened
- downgrade-related revenue losses increased
- scalability predictability deteriorated

The analysis suggests that future growth may become increasingly fragile unless:

- acquisition diversification improves
- paid acquisition efficiency recovers
- retention quality strengthens
- customer growth stabilizes

This project demonstrates how positive SaaS revenue growth can hide serious structural deterioration beneath surface-level KPIs.

---

# Technical Skills Demonstrated

## SQL

- CTEs
- Window Functions
- LAG() analysis
- Aggregations
- Business KPI calculations
- Cohort-style logic
- Multi-step analytical queries
- Revenue movement tracking

---

## Python

- Data cleaning
- Data transformation
- Feature engineering
- Business metric preparation
- Pandas workflows
- Monthly aggregation pipelines

---

## Power BI

- Dashboard design
- DAX
- Business storytelling
- KPI visualization
- Executive-style presentation
- Strategic insight communication

---

# Repository Structure

```bash
SaaS-project/
│
├── Power BI-SaaS/
├── Python-SaaS/
├── SQL-SaaS/
├── presentation/
├── README.md
└── requirements.txt
```

---

# Author

## Axel Gravagno

Data Analyst focused on business-driven analytics, scalability analysis, and structural risk detection.
