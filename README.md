# Aravinda Lakamapurmath

**Senior Data Engineer** · Bengaluru, India

I connect EHR and workforce systems to AWS data platforms, and build the data layer AI runs on.

Most of my work is getting clinical and operational data out of systems that were never designed
to share it — PointClickCare, Athenahealth, UKG, Sage — and landing it somewhere a dashboard or a
model can actually use. Before data I programmed PLC and SCADA systems in a steel plant, which is
where I learned that a pipeline nobody can observe is a pipeline nobody trusts.

---

## What I build

```mermaid
flowchart LR
    A["EHR and HR systems<br/>FHIR / REST / SFTP"] --> B["Ingestion<br/>Glue / Lambda / Python"]
    B --> C[("Redshift<br/>raw to curated")]
    C --> D["Dashboards<br/>QuickSight / Power BI"]
    C --> E["AI<br/>text-to-SQL / LLM apps"]
    F["Airflow / dbt<br/>orchestration and tests"] -.-> B
    F -.-> C
```

## Systems I have integrated

| System | How |
| --- | --- |
| PointClickCare | SFTP feeds, REST API, FHIR Bulk Data, Marketplace app |
| Athenahealth, ExaCare | REST API ingestion |
| Inspiren, ALIS | Sensor and clinical event feeds |
| UKG / UltiPro, ADP | Workforce and payroll extracts |
| Sage, NetSuite | Finance and ERP extracts |

The hard part is rarely the transform. It is auth that rotates, files that arrive late or twice,
and schemas that change without telling anyone.

## Stack

**Languages** Python · SQL · PySpark

**AWS** Glue · Redshift · S3 · Lambda · Step Functions · DMS · RDS · IAM · CloudWatch

**Orchestration** Airflow · dbt · Step Functions

**Integration** FHIR Bulk Data · REST APIs · SFTP · CDC · mTLS and JWT auth

**AI** LLM APIs · prompt engineering · FastAPI · Claude Code · Cursor

**BI** QuickSight · Power BI · Qlik

## Currently

- A natural-language-to-SQL engine that introspects a database schema and answers questions in
  plain English — FastAPI, React, LLM APIs
- FHIR Bulk Data ingestion: `$export`, NDJSON, mTLS and JWT auth
- Cost and performance tuning across Redshift and Glue

## Elsewhere

[LinkedIn](https://www.linkedin.com/in/aravinda-l-m) · aravind.lakamapurmath@gmail.com
