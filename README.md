# Ride-Sharing & Trip Analytics | Multi-Platform Data Engineering

## Overview
A data engineering bootcamp project exploring ride-sharing analytics across Azure Synapse, Azure Databricks and Microsoft Fabric. The notebooks demonstrate ingestion, transformation and analytics using a Bronze, Silver and Gold architecture.

## Architecture
```mermaid
flowchart TD
    A[CSV and JSON source data] --> B[Azure Synapse]
    A --> C[Azure Databricks]
    A --> D[Microsoft Fabric]
    B --> E[Bronze / Silver / Gold]
    C --> F[Bronze / Silver / Gold]
    D --> G[Bronze / Silver / Gold]
    E --> H[Trip analytics]
    F --> H
    G --> H
```

## Platform implementations
| Platform | Included notebooks |
|---|---|
| Azure Synapse | Bronze ingestion and pipeline, Silver transformation and pipeline, Gold analytics and pipeline |
| Azure Databricks | ADLS test, Bronze ingestion, Silver transformation, Gold analytics, Delta optimization, data masking and governance |
| Microsoft Fabric | Bronze ingestion, Silver transformation, Gold analytics, streaming checkpoint demonstration, Lakehouse table creation |

## Source data
The datasets directory contains ride bookings, drivers, support tickets, user profiles, pricing rules and streaming trip events. The pricing file is a saved API response, not a live API integration. Confirm that the data is synthetic and authorized for public redistribution before publishing.

## Analytics scope
The Synapse Gold analytics notebook includes user and driver dimensions, trip and support ticket facts, city-level trip summaries, trip status summaries, driver performance, customer segments and daily trip trends.

## Repository structure
- `synapse/notebooks/` — six notebooks
- `databricks/notebooks/` — six notebooks
- `fabric/notebooks/` — five notebooks
- `datasets/` — six original source files
- `documentation/` — implementation summary

## Running the project
1. Configure the appropriate Synapse Spark, Databricks or Fabric Lakehouse environment and authorized storage access.
2. Replace `yourstorageaccount` in notebook paths with your own storage account name and configure the expected source paths.
3. Import the relevant platform notebooks and run ingestion, transformation and analytics in dependency order. The separate pipeline and exploratory notebooks may overlap; inspect their write targets before running.
4. Configure platform-specific optimization, governance or streaming demonstrations as appropriate.

## Scope and limitations
This is a bootcamp portfolio project, not a production deployment or a controlled performance benchmark. The notebooks have not been execution-tested during packaging. Saved outputs and environment-specific metadata were removed, and the original screenshot-based report is not included. No comparative speed or cost results are claimed.

## Author
Kriti Komati — Data Engineering Bootcamp Project
