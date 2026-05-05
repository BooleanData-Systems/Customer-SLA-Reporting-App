# Customer SLA Reporting Accelerator

End-to-end SLA visibility for logistics operations — Compliance, Breach Analysis, Carrier Performance, Penalty Costs, and AI-powered insights via Snowflake Cortex. Built as a Snowflake Native App.

## Features

### Executive Summary
- Real-time KPIs: total shipments, SLA compliance, breach rate, average delay
- Compliance by SLA tier and region with target thresholds
- Customer performance distribution and operational metrics (OTIF, fulfilment rate)

### SLA Compliance Deep Dive
- Best and worst performing customers ranked by compliance
- Compliance heatmap (tier vs region)
- Customer churn risk scoring (Critical/High/Medium/Low/Minimal)

### Carrier Performance
- Carrier compliance comparison by type (Ground, Air, Ocean)
- Service mode analysis (Express, Standard, Economy)
- Carrier-route underperformance identification

### Breach & Penalty Analysis
- Total penalty costs with tier-level breakdown
- Breach reasons by transport mode
- Penalty-to-revenue ratio analysis
- Multi-leg shipment breach identification

### AI Insights (Cortex)
- Natural language Q&A powered by Snowflake Cortex (mistral-large2)
- Suggested questions for immediate actionable insights
- Context-aware answers grounded in actual SLA metrics

## Required Data Tables

After installing, bind these 11 table references:

| Reference | Key Columns |
|-----------|-------------|
| Fact Shipments | SHIPMENT_SK, CUSTOMER_SK, CARRIER_SK, ROUTE_SK, SERVICE_MODE, STATUS, SLA_STATUS, DELAY_DAYS, FREIGHT_COST |
| Dim Customer | CUSTOMER_SK, CUSTOMER_NAME, SLA_TIER, REGION, CONTRACT_VALUE, IS_CURRENT |
| Dim Carrier | CARRIER_SK, CARRIER_NAME, CARRIER_TYPE, IS_CURRENT |
| Dim Route | ROUTE_SK, ORIGIN_CITY, ORIGIN_REGION, DESTINATION_CITY, DESTINATION_REGION |
| Shipment Legs | SHIPMENT_SK, LEG_NUMBER, TRANSPORT_MODE, IS_BREACH_LEG, DELAY_HOURS, LEG_COST, DWELL_HOURS |
| KPI SLA Compliance | CUSTOMER_SK, TOTAL_SHIPMENTS, ONTIME_SHIPMENTS, BREACH_SHIPMENTS, SLA_COMPLIANCE_PCT |
| KPI SLA Trend | PERIOD_TYPE, PERIOD_START, TOTAL_SHIPMENTS, SLA_COMPLIANCE_PCT, TOTAL_PENALTY |
| KPI Breach Cost | CUSTOMER_SK, TOTAL_PENALTY, BREACH_SHIPMENTS, BREACH_FREIGHT_COST |
| KPI Carrier Performance | CARRIER_NAME, CARRIER_TYPE, TOTAL_SHIPMENTS, SLA_COMPLIANCE_PCT |
| KPI Customer SLA | CUSTOMERNAME, SLATIER, REGION, TOTALSHIPMENTS, SLACOMPLIANCEPCT, PERFORMANCETIER |
| KPI Customer Ranking | CUSTOMERNAME, SLATIER, SLACOMPLIANCEPCT |

## Permissions

The app requests SELECT access on bound tables. Cortex AI features require the `SNOWFLAKE.CORTEX.COMPLETE` function to be accessible. All analytics run in-place on your Snowflake warehouse.

## Version History

| Version | Date | Notes |
|---------|------|-------|
| 1.0.0 | 2026-05-05 | Initial marketplace release |
