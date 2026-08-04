# Customer SLA Reporting Accelerator

## Overview

An end-to-end SLA analytics engine built on Snowflake. Connects to your raw shipment, customer, carrier, and route data and automatically computes SLA compliance rates, breach cost analysis, carrier performance rankings, trend analytics, and customer risk scoring — entirely within your Snowflake account.

## How It Works

This app connects to your **existing shipment and dimension tables** via Snowflake's secure reference binding. When you click "Run SLA Analysis," the app executes a computation engine that:

1. **Computes SLA compliance per customer** — on-time vs breach rates by tier and region
2. **Generates trend analytics** — monthly and weekly compliance, breach volumes, and penalty costs
3. **Calculates breach cost impact** — penalty amounts, breach freight costs, and cost impact percentages per customer
4. **Ranks carrier performance** — compliance rates, delay averages, and breach counts by carrier and type
5. **Scores customer performance** — tier assignments (Excellent/Good/Needs Improvement/Critical) based on compliance thresholds
6. **Builds customer rankings** — ordered by SLA compliance for quick identification of at-risk accounts

All computation runs inside the app's own database. No data leaves your environment.

## Features

- **Executive Summary** — KPIs (total shipments, compliance %, breach rate, avg delay), tier breakdown, performance distribution
- **SLA Compliance** — Best/worst performing customers, compliance heatmap by tier and region
- **Carrier Performance** — Carrier compliance comparison by type, service mode analysis
- **Breach & Penalty** — Total penalty costs, top customers by penalty, breach freight impact
- **Trend Analysis** — Monthly/weekly compliance trends, breach volume over time
- **AI Insights** — Natural language Q&A powered by Snowflake Cortex (mistral-large2)

## Consumer Setup

1. **Install the application** from the Marketplace listing
2. **Bind your tables** — grant SELECT on shipments, customers, carriers, and routes
3. **Map your columns** — use the sidebar wizard to map column names
4. **Click "Run SLA Analysis"** — the engine computes all KPIs and populates all tabs

No CREATE DATABASE or CREATE WAREHOUSE privileges required.

## Required Data — Column Specifications

### Fact Shipments Table (Required)

| Column | Type | Required | Description |
|--------|------|----------|-------------|
| SHIPMENT_SK | NUMBER(38,0) | Yes | Shipment surrogate key |
| CUSTOMER_SK | NUMBER(38,0) | Yes | Foreign key to customer dimension |
| CARRIER_SK | NUMBER(38,0) | Yes | Foreign key to carrier dimension |
| ROUTE_SK | NUMBER(38,0) | Yes | Foreign key to route dimension |
| STATUS | VARCHAR | Yes | Delivery status (Delivered, In Transit, etc.) |
| SLA_STATUS | VARCHAR | Yes | SLA outcome (OnTime or Breach) |
| DELAY_DAYS | NUMBER(38,2) | Yes | Number of days delayed (0 if on time) |
| FREIGHT_COST | NUMBER(38,2) | Yes | Freight cost for shipment |
| SERVICE_MODE | VARCHAR | No | Service type (Express, Standard, Economy) |
| ACTUAL_TRANSIT_DAYS | NUMBER(38,0) | No | Actual transit duration in days |
| FULFILMENT_STATUS | VARCHAR | No | Fulfilment status (Full, Partial) |
| RESPONSE_HOURS | NUMBER(38,2) | No | Response time in hours |
| SHIP_DATE | DATE | No | Shipment date for trend analysis |

### Customer Dimension Table (Required)

| Column | Type | Required | Description |
|--------|------|----------|-------------|
| CUSTOMER_SK | NUMBER(38,0) | Yes | Customer surrogate key |
| CUSTOMER_NAME | VARCHAR | Yes | Customer display name |
| SLA_TIER | VARCHAR | Yes | SLA tier (Gold, Silver, Bronze) |
| IS_CURRENT | BOOLEAN | Yes | SCD Type-2 current record flag |
| REGION | VARCHAR | No | Geographic region |
| CONTRACT_VALUE | NUMBER(38,2) | No | Annual contract value |

### Carrier Dimension Table (Required)

| Column | Type | Required | Description |
|--------|------|----------|-------------|
| CARRIER_SK | NUMBER(38,0) | Yes | Carrier surrogate key |
| CARRIER_NAME | VARCHAR | Yes | Carrier display name |
| CARRIER_TYPE | VARCHAR | Yes | Type (Ground, Air, Ocean) |
| IS_CURRENT | BOOLEAN | Yes | SCD Type-2 current record flag |

### Route Dimension Table (Required)

| Column | Type | Required | Description |
|--------|------|----------|-------------|
| ROUTE_SK | NUMBER(38,0) | Yes | Route surrogate key |
| ORIGIN_CITY | VARCHAR | Yes | Origin city name |
| DESTINATION_CITY | VARCHAR | Yes | Destination city name |
| ORIGIN_REGION | VARCHAR | No | Origin region |
| DESTINATION_REGION | VARCHAR | No | Destination region |

### Shipment Legs Table (Optional)

| Column | Type | Required | Description |
|--------|------|----------|-------------|
| SHIPMENT_SK | NUMBER(38,0) | Yes | Foreign key to shipment |
| LEG_NUMBER | NUMBER(38,0) | Yes | Leg sequence number |
| TRANSPORT_MODE | VARCHAR | Yes | Transport mode (Road, Air, Rail) |
| LEG_ORIGIN | VARCHAR | No | Leg origin location |
| LEG_DESTINATION | VARCHAR | No | Leg destination location |
| IS_BREACH_LEG | BOOLEAN | No | Whether this leg caused a breach |
| DELAY_HOURS | NUMBER(38,2) | No | Delay hours on this leg |
| LEG_COST | NUMBER(38,2) | No | Cost for this leg |
| DWELL_HOURS | NUMBER(38,2) | No | Dwell time at hub |

## What the App Computes

| Output | Description |
|--------|-------------|
| SLA Compliance | Per-customer compliance rates with tier and region breakdowns |
| SLA Trends | Monthly and weekly compliance, breach volumes, penalty costs |
| Breach Cost Impact | Penalty amounts (15% of freight cost for breached shipments) per customer |
| Carrier Performance | Compliance rates and delay averages per carrier and type |
| Route Performance | Breach rates, delay averages, and freight costs per route corridor |
| Service Mode Breakdown | Compliance and transit times by service mode (Express/Standard/Economy) |
| Leg Breach Analysis | Breach rates and dwell times by transport mode and leg corridor (if legs table provided) |
| Customer SLA Scores | Performance tier assignments with fulfilment rates and response times |
| Customer Rankings | Ordered by compliance for identifying at-risk accounts |

## Penalty Calculation

Breach penalties are computed as **15% of freight cost** for each breached shipment. This standard rate is applied consistently across all customers and tiers.

## Data Privacy

- Data never leaves your account — all computation runs within the app's database
- The app requests only SELECT privileges on your tables
- Computed results are stored in the app's internal schema (APP_DATA)
- No data is copied or transmitted externally

## Version History

- **2.0** — Computation engine: derives all KPIs from raw shipment data
- **1.0** — Initial release (visualization only)

## Support

For issues or questions, contact Boolean Data at support@booleandata.io
