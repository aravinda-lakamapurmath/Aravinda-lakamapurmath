![Aravinda Lakamapurmath — data infrastructure, AI systems, distributed compute](github-header.png)

**Senior Data Engineer** · Bengaluru, India

I build data platforms and the pipelines that feed AI systems.

Most of my work is getting data out of systems that were never designed to share it, and landing it somewhere a dashboard or a model can actually use. Before data I programmed PLC and SCADA systems in a steel plant, which is where I learned that a pipeline nobody can observe is a pipeline nobody trusts.

---

## Shipped

**[bulkfhir](https://github.com/aravinda-lakamapurmath/bulkfhir)** — a resumable, streaming Python client for FHIR Bulk Data `$export`. Retry-After parsed in both legal forms, token refresh mid-export, resume after a crash, SMART Backend Services auth.

49 tests · Python 3.10–3.13 · MIT

## In progress

**fhirlake** — incremental ingestion into an Apache Iceberg lakehouse with no Spark, no JVM and no cluster. Atomic upserts, deletion reconciliation, watermarks that cannot move backwards, and lineage from every row back to the manifest that produced it.

46 tests · 96% coverage · pre-release

## Researching

- An MCP server for lakehouse metadata. The stateless 2026-07-28 spec turns this into an infrastructure problem rather than an AI one
- - Catalog-in-files versus catalog-in-SQL, measured on identical data instead of quoted from announcements
  - - The single-node vector ceiling, reproduced rather than cited
   
    - ## Writing
   
  - [What the FHIR Bulk Data spec doesn't tell you](https://www.linkedin.com/pulse/what-fhir-bulk-data-spec-doesnt-tell-you-aravinda-lakamapurmath-u0lmf/) — eight things that break in production, including a bug I shipped myself and the test that caught it.
- ---

## Systems I have integrated

| System | How |
| --- | --- |
| PointClickCare | SFTP feeds, REST API, FHIR Bulk Data, Marketplace app |
| Athenahealth, ExaCare | REST API ingestion |
| Inspiren, ALIS | Sensor and clinical event feeds |
| UKG / UltiPro, ADP | Workforce and payroll extracts |
| Sage, NetSuite | Finance and ERP extracts |

The hard part is rarely the transform. It is auth that rotates, files that arrive late or twice, and schemas that change without telling anyone.

## Stack

**Languages** Python · SQL · PySpark

**AWS** Glue · Redshift · S3 · Lambda · Step Functions · DMS · RDS · IAM · CloudWatch

**Orchestration** Airflow · dbt · Step Functions

**Data** Apache Iceberg · DuckDB · CDC · REST APIs · SFTP · mTLS and JWT auth

**AI** LLM APIs · RAG · MCP · embeddings and vector search · FastAPI

**BI** QuickSight · Power BI · Qlik

## Elsewhere

[LinkedIn](https://www.linkedin.com/in/aravinda-l-m) · aravind.lakamapurmath@gmail.com
