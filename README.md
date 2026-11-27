# Capstone Industry Projects

A portfolio of end-to-end data analytics projects focused on transforming raw business data into reliable, decision-oriented insights.

This repository contains two projects developed as part of the Capstone Industry Project:

1. **Customer 360 and Marketing Attribution Platform**
2. **Retail and Supply Chain Control Tower**

The projects demonstrate data preparation, analytical modeling, data quality validation, business metric development, and the use of analytics to investigate customer behavior and operational performance.

---

## Projects

### DA-02 | Customer 360 and Marketing Attribution Platform

**Objective:** Build a consolidated view of customer activity and analyze how marketing touchpoints contribute to purchases.

This project combines Google Analytics 4 (GA4) event data with customer identity and marketing campaign datasets. The transformation pipeline converts raw event-level data into structured customer, order, attribution, and campaign-performance models.

**Key work**
- Prepared and analyzed GA4 event data using BigQuery.
- Developed data transformation models with dbt.
- Implemented transaction validation and duplicate-event handling.
- Built customer-level datasets and RFM segmentation.
- Developed customer lifetime value and order attribution models.
- Compared first-touch, last-touch, linear, and time-decay attribution.
- Created campaign-performance outputs for marketing analysis.
- Added data quality tests and reconciled model outputs against source data.

**Selected results**
- Analyzed approximately 4.3 million GA4 events across 92 days.
- Identified 4,466 verified order records after transaction validation.
- Reconciled verified order revenue to approximately $308.8K.
- Implemented four attribution approaches using the verified order dataset.
- Developed customer, RFM, lifetime value, attribution, and campaign-performance models.

**Tools:** Google BigQuery, SQL, dbt, Python, GA4 public dataset

[Open the Customer 360 project](./DA-02_Customer_360_and_Marketing_Attribution_Platform/README.md)

---

### DA-03 | Retail and Supply Chain Control Tower

**Objective:** Analyze retail order and shipping data to identify delivery delays, cancellations, and operational performance patterns.

This project uses order-level data to build a supply chain performance analysis workflow. It focuses on understanding delivery outcomes, comparing shipping modes, and identifying areas where operational performance can be improved.

**Key work**
- Loaded and analyzed retail order data in PostgreSQL.
- Validated order identifiers, required fields, and shipping-duration values.
- Developed delivery-status and delay analysis.
- Examined late-delivery and cancellation patterns.
- Compared performance across shipping modes.
- Created analytical views and visualizations to support operational monitoring.

**Selected results**
- Analyzed 62,897 eligible orders.
- Found that approximately 57.31% of eligible orders were delivered late.
- Identified a cancellation rate of approximately 4.34%.
- Compared delivery performance across First Class, Same Day, Second Class, and Standard shipping.
- Completed data quality checks for order IDs, required fields, shipping durations, and late-delivery flags.

**Tools:** PostgreSQL, SQL, data visualization

[Open the Retail Supply Chain project](./DA-03_Retail_Supply_Chain_Control_Tower/README.md)

---

## Repository Structure

```text
Capstones-Industry-Project/
├── README.md
├── DA-02_Customer_360_and_Marketing_Attribution_Platform/
│   └── README.md
└── DA-03_Retail_Supply_Chain_Control_Tower/
    └── README.md
```

Each project folder contains its own documentation, implementation files, and relevant supporting materials.

---

## Skills Demonstrated

- SQL-based data analysis and transformation
- Data cleaning and validation
- Analytical data modeling
- Customer segmentation and metrics
- Marketing attribution analysis
- Supply chain and delivery performance analysis
- Data quality testing and reconciliation
- Business-focused reporting and visualization
- Project documentation and reproducible workflows

---

## Data and Interpretation Notes

The Customer 360 project uses the GA4 public sample dataset along with supporting customer identity and campaign data. Some supporting datasets are synthetic and are used to demonstrate customer matching and marketing analysis.

Reported results distinguish verified transactions from events that could not be reliably matched or validated. Attribution and campaign metrics should therefore be interpreted in the context of the available data and its limitations.

The Retail Supply Chain project reports delivery and cancellation metrics calculated from the eligible order dataset used in the analysis.

---

## Author

**Riddhima Agrawal**

Capstone Industry Project | Data Analytics

GitHub: [RiddhimaAgrawal](https://github.com/RiddhimaAgrawal)
