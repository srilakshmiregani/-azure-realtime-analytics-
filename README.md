# -azure-realtime-analytics-
End-to-end real-time data pipeline on Azure.
# Real-Time E-Commerce Event Analytics on Azure

This project implements a cloud-native, real-time data engineering pipeline on Azure. It simulates e-commerce events, streams them into Azure Event Hubs, processes them with Azure Databricks (Bronze → Silver → Gold), and visualizes KPIs in Power BI in near real time using DirectQuery.

---

## Architecture Overview

**Data Flow:**

1. **Event Producer (Python app)**  
   Generates synthetic events such as `page_view`, `add_to_cart`, `checkout`, and `payment_success` and sends them to Azure Event Hubs.

2. **Azure Event Hubs**  
   Acts as the high-throughput message bus for real-time ingestion.

3. **Azure Databricks (Structured Streaming)**  
   - **Bronze layer**: Raw JSON events stored in Delta.  
   - **Silver layer**: Cleaned, deduplicated, validated events.  
   - **Gold layer**: Aggregated KPIs (e.g., events per 5 minutes, revenue, active users) by event type and country.

4. **Azure Data Lake Storage Gen2**  
   Stores all Delta tables and streaming checkpoints.

5. **Power BI**  
   Connects to Gold layer via DirectQuery to display near real-time dashboards [web:20][web:63][web:66].

---

## Key Features

- End-to-end real-time data pipeline on Azure.
- Infrastructure-as-Code with Terraform (resource group, Event Hubs, Databricks, ADLS, Key Vault).
- Medallion architecture (Bronze/Silver/Gold) using Delta Lake and Structured Streaming.
- Secure credential management using Azure Key Vault-backed secret scopes.
- Power BI dashboard with live KPIs and event-level detail.
- Easy to extend for IoT, clickstream, or any streaming use case.

---

## Repository Structure

```text
azure-realtime-analytics/
│
├── producer/
│   ├── event_generator.py
│   ├── requirements.txt
│   └── sample_events.json
│
├── databricks/
│   ├── 01_bronze_ingest.py
│   ├── 02_silver_transform.py
│   ├── 03_gold_kpis.py
│   └── utils.py
│
├── infra/
│   └── terraform/
│       ├── providers.tf
│       ├── variables.tf
│       ├── main.tf
│       ├── storage.tf
│       ├── eventhub.tf
│       ├── keyvault.tf
│       ├── databricks.tf
│       ├── iam.tf
│       ├── outputs.tf
│       └── terraform.tfvars.example
│
├── sql/
│   ├── create_tables.sql
│   └── powerbi_queries.sql
│
├── dashboards/
│   └── powerbi_design.md
│
├── docs/
│   ├── architecture.md
│   └── runbook.md
│
└── notebooks/
    └── realtime_streaming_demo.ipynb
