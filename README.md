# Migrating Existing Dashboards to Databricks AI/BI (Companion Dashboards)

This repo contains the **companion Databricks AI/BI Dashboards** used in my 3-part blog series on migrating *existing* (legacy BI) dashboards to Databricks AI/BI Dashboards—covering filter patterns, interactive analysis patterns, and governed user-based access patterns.

## What’s in this repo

- One or more exported AI/BI dashboards in **`.lvdash.json`** format (each file contains the dashboard layout **and** its datasets/widgets).
- The dashboards are built on the sample dataset **`samples.tpch`** so you can try everything quickly without loading your own data.

> Tip: If you want to adapt these dashboards to your own data model, start by cloning the datasets and updating the dataset SQL.

## Prerequisites

- A Databricks workspace with **AI/BI Dashboards** enabled.
- Access to **`samples.tpch`** (most workspaces have this).
- Permission to create/edit dashboards and run queries on a SQL warehouse.

## Import the dashboard (UI)

Databricks supports [importing dashboards](https://docs.databricks.com/aws/en/dashboards/#export-import-or-replace-a-dashboard) from an exported **`.lvdash.json`** file.

After import:
- Verify the dashboard runs on the intended **SQL warehouse**.
- Open the **Data** panel to inspect datasets and confirm they point to `samples.tpch`.

## License

MIT
