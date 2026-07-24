# ⛽ Oil & Gas Operations Intelligence Dashboard

## Overview

The Oil & Gas Operations Intelligence Dashboard is an end-to-end analytics solution designed to provide operational visibility, production insights, asset performance monitoring, and executive-level decision support.

This reporting solution leverages data processed through Databricks and Microsoft Fabric, transformed into a business-ready Semantic Model, and visualized through interactive Power BI dashboards.

The solution enables stakeholders to monitor oil production, gas production, water management, equipment reliability, operational efficiency, and well performance in near real-time.

---

# Solution Architecture

```text
Source Systems
      │
      ▼
 Databricks
(Data Processing &
Business Transformations)
      │
      ▼
Microsoft Fabric Lakehouse
(Bronze → Silver → Gold)
      │
      ▼
Semantic Model
(Relationships, Measures,
Business Logic)
      │
      ▼
Power BI Dashboard
(Visualization & Insights)
```

---

# Technology Stack

- Azure Databricks
- Microsoft Fabric Lakehouse
- Microsoft Fabric Semantic Model
- Power BI
- GitHub Version Control

---

# Business Objectives

The dashboard is designed to:

- Monitor oil and gas production performance
- Track well productivity
- Analyze operational efficiency
- Monitor equipment reliability
- Evaluate water handling processes
- Measure pipeline performance
- Support executive decision making
- Improve asset utilization
- Identify production bottlenecks
- Enable proactive maintenance planning

---

# Semantic Model Design

A centralized Semantic Model was developed in Microsoft Fabric to ensure consistency across reports and business users.

## Key Features

### Star Schema Architecture

The model follows a star schema approach consisting of:

#### Fact Tables

- FactProduction
- FactWellPerformance
- FactMaintenance
- FactPipelineOperations
- FactUtilityConsumption
- FactRefineryOEE

#### Dimension Tables

- Dim_Date
- Dim_Well
- Dim_Field
- Dim_equipment
- Dim_Pipeline_Segment


---

## Relationship Design

Relationships were carefully designed to:

- Ensure accurate filtering
- Support drill-through analysis
- Enable cross-functional reporting
- Improve query performance
- Maintain data integrity

### Relationship Types

- One-to-Many Relationships
- Active Relationships
- Date Intelligence Relationships
- Cross-filter optimized design

---

# Business Measures

The semantic model contains 25+ DAX measures used across operational and executive dashboards.

## Production Measures

### Total Oil Production (BBL)

Measures total oil produced across selected wells and periods.

### Total Gas Production

Tracks total gas output.

### Total Water Production

Monitors water production levels.

### BOE (Barrel of Oil Equivalent)

Converts oil and gas production into a common energy equivalent metric.

### Daily Production Rate

Calculates average daily production.

### Production Efficiency

Measures actual production compared to planned production.

---

## Water Management KPIs

### Water Percentage

Measures water cut percentage.

### Water-to-Oil Ratio

Evaluates water handling efficiency.

### Produced Water Volume

Tracks total produced water.

---

## Reliability KPIs

### MTTR (Mean Time To Repair)

Measures average repair duration after equipment failures.

### MTBF (Mean Time Between Failures)

Measures equipment reliability between failures.

### Equipment Downtime Hours

Tracks equipment unavailability.

### Failure Count

Monitors equipment breakdown frequency.

### Maintenance Compliance %

Measures scheduled maintenance completion rate.

---

## Gas Performance KPIs

### GOR (Gas Oil Ratio)

Measures gas produced per barrel of oil.

### Gas Utilization %

Tracks effective gas usage.

### Gas Collection Efficiency

Measures gas capture efficiency.

---

## Pipeline Performance KPIs

### Pipeline Pressure

Monitors pipeline operating pressures.

### Average Pipeline Pressure

Analyzes transportation performance.

### Pressure Variance

Identifies abnormal pipeline conditions.

### Flow Rate

Measures product movement through pipelines.

---

## Utility KPIs

### Utility Utilization %

Tracks utility consumption efficiency.

### Energy Consumption

Monitors energy usage.

### Power Consumption

Tracks electrical demand.

### Operational Efficiency %

Measures utilization performance.

---

# Dashboard Pages

## Executive Overview

Provides high-level business insights including:

- Total Oil Production
- Total Gas Production
- Total Water Production
- BOE
- Production Efficiency
- Operational KPIs
- Trending Analysis

---

## Well Production Analysis

Provides well-level visibility into:

- Oil Production
- Gas Production
- Water Production
- BOE
- Well Ranking
- Well Performance Trends

---

## Operations Intelligence

Supports operational monitoring through:

- Asset Performance
- Reliability Metrics
- Downtime Analysis
- Equipment Utilization
- Operational Efficiency

---

## Pipeline Monitoring

Tracks transportation infrastructure performance:

- Pipeline Pressure
- Flow Rates
- Performance Trends
- Operational Risks

---

## Utility Monitoring

Provides insights into:

- Utility Consumption
- Energy Efficiency
- Resource Utilization
- Cost Optimization Opportunities

---

# Key Business Insights

The dashboard enables business users to:

- Identify underperforming wells
- Monitor production trends
- Reduce operational downtime
- Improve maintenance planning
- Optimize water management processes
- Monitor pipeline health
- Improve utility utilization
- Support strategic production planning

---

# Performance Optimization

The solution incorporates:

- Optimized Star Schema Design
- Efficient DAX Measures
- Optimized Relationships
- Filter Context Management
- Query Performance Improvements
- Semantic Model Best Practices

---

# Version Control

This repository is managed using GitHub for:

- Source Control
- Version Management
- Collaboration
- Change Tracking
- Dashboard Release Management

---

# Future Enhancements

Planned enhancements include:

- Predictive Maintenance Analytics
- Production Forecasting
- Anomaly Detection
- AI-driven Insights
- Real-Time Monitoring
- Automated Alerting
- Executive Mobile Reporting

---

# Author

**Syed**

Data Analyst | Microsoft Fabric | Power BI | SQL | PySpark

End-to-End Analytics Solution:
Databricks → Microsoft Fabric → Semantic Model → Power BI
