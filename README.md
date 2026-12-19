<div align="right">

<img src="https://komarev.com/ghpvc/?username=AmanagantiKranthi&label=Profile%20views&color=6b7280&style=flat-square" alt="Profile views">

</div>

<div align="center">

# Kranthi Kumar Amanaganti

### Data Engineer · AWS Data Engineering · Generative AI

Lakehouses on AWS, PySpark pipelines and SQL data models, built so that every number can be traced and reconciled back to its source.

[LinkedIn](https://www.linkedin.com/in/kranthi-kumar-a-b75b9965/) · [Email](mailto:kranthiamanaganti@gmail.com) · Hyderabad, India

<a href="https://www.credly.com/badges/c844057f-0bb9-48f4-8944-9f55b54602d2/public_url"><img src="https://img.shields.io/badge/AWS%20Certified-Data%20Engineer%20%E2%80%93%20Associate-FF9900?style=flat-square&labelColor=232F3E" alt="AWS Certified Data Engineer – Associate"></a>

</div>

<br>

## About

I'm a data engineer with 7+ years in IT, including 5 years of AWS data engineering: ETL on S3, Glue and PySpark, SQL development on SQL Server and PostgreSQL, and analytics on Athena and Redshift. I also build Generative AI applications, mainly retrieval-augmented generation (RAG) with LangChain and vector databases.

The projects below are public and reproducible. Each one documents its architecture, its data-quality rules and the evidence that its outputs are correct.

<br>

## Selected work

### Healthcare lakehouse: EHR and claims to OMOP CDM 5.4

[**enterprise-healthcare-omop-rwe**](https://github.com/AmanagantiKranthi/enterprise-healthcare-omop-rwe) · PySpark · PostgreSQL · AWS · Terraform

**Problem.** Hospital records, FHIR resources and insurance claims each arrive in a different shape. Outcomes research needs them in one standard model, OMOP CDM 5.4, with proof that nothing was dropped or changed on the way.

```mermaid
flowchart LR
  A["EHR CSV<br/>FHIR R4<br/>Claims"] --> B["Bronze"]
  B --> C["Silver<br/>typed, quarantine"]
  C --> D["OMOP CDM 5.4"]
  D --> E["Quality gate<br/>reconciliation, DQD"]
  E --> F["Gold marts"]
  D -. same code .-> G["AWS<br/>Glue, S3, Redshift"]
```

- MIMIC-IV demo EHR data (as CSV and as FHIR R4) and CMS DE-SynPUF claims move Bronze → Silver → OMOP CDM 5.4 in PySpark, driven by versioned source-to-target mapping specs. The claims CDM holds 63 million rows.
- Every ETL is restated independently in SQL and compared row by row (0 differing rows), and the CSV-built and FHIR-built CDMs are reconciled against each other. Achilles and DataQualityDashboard run on each CDM, with every failed check explained.
- The same code ran on AWS: Glue 5.1, S3 with KMS, a Redshift Serverless Gold warehouse, CloudTrail and alerts, all provisioned with Terraform and removed with `terraform destroy` once the project was complete. AWS outputs reproduced the local build's fingerprints.
- 323 tests in GitHub Actions (including PostgreSQL and Delta Lake tests, ruff, mypy, pip-audit and Terraform validate), Dagster orchestration with retries and restart from the failed step, Silver snapshots that keep each CDM build's inputs consistent, incremental Silver tables merged by key in Delta Lake (tested on synthetic change sets), and 11 architecture decision records.

**Stack:** PySpark · Delta Lake · PostgreSQL · AWS Glue · S3 · Redshift Serverless · Terraform · Dagster · OHDSI ATLAS, Achilles, DQD · GitHub Actions

### Financial lakehouse on AWS: mutual-fund analytics

[**enterprise-financial-data-lakehouse**](https://github.com/AmanagantiKranthi/enterprise-financial-data-lakehouse) · PySpark · AWS Glue · Apache Iceberg · Terraform · Power BI

**Problem.** A mutual-fund registrar (synthetic data) needs investor, folio, transaction and NAV feeds cleaned and turned into AUM and portfolio reporting, with problem positions surfaced for review instead of silently corrected.

- Medallion lakehouse on S3: four Glue PySpark jobs take Bronze CSV to Silver Parquet, and four Glue validation jobs run 13 checks each and fail the run on any breach.
- Athena builds the Gold layer: as-of-NAV portfolio valuation and AUM by investor, scheme and AMC. All four levels reconcile to the same total, and 1,635 negative positions are kept as reconciliation exceptions.
- The Glue jobs run on one tested PySpark package with no hard-coded paths, and their output was checked to match the original scripts.
- An Apache Iceberg CDC merge applies AWS DMS-format change files safely when batches are replayed or arrive out of order.
- Terraform provisions the stack, with Step Functions orchestration. CI runs 92 tests, including Iceberg, plus Terraform checks.
- A two-page Power BI report, an Athena SQL validation pack, KYC exception reporting and reproducible synthetic data generators.

**Stack:** Python · PySpark · AWS Glue · Apache Iceberg · S3 · Athena · Terraform · Step Functions · GitHub Actions · Power BI

<sub>The batch pipeline ran in AWS. The CDC merge and the Terraform stack are tested in CI but not yet deployed; streaming is not built.</sub>

### RAG knowledge assistant: grounded answers over private documents

[**ai-rag-knowledge-assistant**](https://github.com/AmanagantiKranthi/ai-rag-knowledge-assistant) · Python · PostgreSQL + pgvector · LangGraph · FastAPI

**Problem.** Answer questions over internal documents without sending them to a hosted model, cite where each answer came from, and say so when the documents do not contain the answer.

- Hybrid retrieval: pgvector cosine search and PostgreSQL full-text search, merged with reciprocal rank fusion.
- A LangGraph flow answers only from numbered passages with citations, and refuses without calling the model when the evidence is weak.
- Served through a REST API, an MCP server and a CLI, with an evaluation harness (Hit@k, MRR, refusal accuracy) and 53 tests against pgvector in CI.

**Stack:** Python · PostgreSQL / pgvector · LangGraph · LangChain · Ollama · FastAPI · MCP · Docker

<sub>Prototype. Evaluated so far with an offline baseline; results with neural embeddings are not yet published.</sub>

### Also on GitHub

| Repository | What it shows |
|---|---|
| [access-hub](https://github.com/AmanagantiKranthi/access-hub) | User management web app on Node.js, Express and PostgreSQL: role-based access, session auth, CSP, CSRF checks and rate limiting, with an OpenAPI 3.1 spec, 48 API and contract tests and CI |

<br>

## Stack

| Area | Tools |
|---|---|
| **Data engineering** | Python · SQL · PySpark / Apache Spark · ETL/ELT · Parquet · medallion architecture · data-quality and reconciliation checks |
| **AWS** | S3 · Glue · Athena · Redshift · Lambda · IAM · KMS · CloudWatch · CloudTrail |
| **Databases** | PostgreSQL · SQL Server · Amazon Redshift |
| **Generative AI** | LangChain · LangGraph · RAG · Qdrant · pgvector · Ollama · MCP |
| **APIs** | FastAPI · REST · Node.js / Express |
| **Engineering** | Terraform · Docker · GitHub Actions · Dagster · pytest · Git |

<br>

