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
- The same code runs on AWS: Glue 5.1, S3 with KMS, a Redshift Serverless Gold warehouse, CloudTrail and alerts, all provisioned with Terraform. AWS outputs reproduce the local build's fingerprints.
- 287 tests in GitHub Actions (including PostgreSQL integration tests, ruff, mypy, pip-audit and Terraform validate), Dagster orchestration with retries and restart from the failed step, and 10 architecture decision records.

**Stack:** PySpark · PostgreSQL · AWS Glue · S3 · Redshift Serverless · Terraform · Dagster · OHDSI ATLAS, Achilles, DQD · GitHub Actions

<sub>Built with an AI coding assistant under my direction. Who decided, wrote and reviewed what is recorded in <code>docs/project_roles.md</code>.</sub>

### Financial lakehouse on AWS: mutual-fund analytics

[**enterprise-financial-data-lakehouse**](https://github.com/AmanagantiKranthi/enterprise-financial-data-lakehouse) · PySpark · AWS Glue · Athena · Power BI

**Problem.** A mutual-fund registrar (synthetic data) needs investor, folio, transaction and NAV feeds cleaned and turned into AUM and portfolio reporting, with problem positions surfaced for review instead of silently corrected.

- Medallion lakehouse on S3: four Glue PySpark jobs take Bronze CSV to Silver Parquet, and four Glue validation jobs run 13 checks each and fail the run on any breach.
- Athena builds the Gold layer: as-of-NAV portfolio valuation and AUM by investor, scheme and AMC. All four levels reconcile to the same total, and 1,635 negative positions are kept as reconciliation exceptions.
- A two-page Power BI report, an Athena SQL validation pack, KYC exception reporting and reproducible synthetic data generators with unit tests.

**Stack:** Python · PySpark · AWS Glue · Glue Data Catalog · S3 · Athena · Parquet · Power BI

<sub>Batch implementation. CDC and streaming are on the roadmap and not yet built.</sub>

### RAG knowledge assistant: a local LLM over private documents

[**ai-rag-knowledge-assistant**](https://github.com/AmanagantiKranthi/ai-rag-knowledge-assistant) · Python · LangChain · Qdrant

**Problem.** Answer questions over internal PDFs without sending them to a hosted model, and show where each answer came from.

- Ingests PDF and text files, splits them into overlapping chunks and stores Ollama embeddings in Qdrant.
- Answers only from the retrieved passages, at temperature 0, and lists the source file, page and similarity score behind each answer.

**Stack:** Python · LangChain · Ollama · Qdrant · Docker Compose

<sub>Prototype.</sub>

### Also on GitHub

| Repository | What it shows |
|---|---|
| [access-hub](https://github.com/AmanagantiKranthi/access-hub) | User management web app on Node.js, Express and PostgreSQL: role-based access, session auth, CSP, CSRF checks and rate limiting, 43 API tests |
| [aws-serverless-data-lake](https://github.com/AmanagantiKranthi/aws-serverless-data-lake) | A compact AWS Glue orders ETL with rejected-row handling and Athena quality checks |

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

<div align="center">
<img src="https://komarev.com/ghpvc/?username=AmanagantiKranthi&label=Profile%20views&color=6b7280&style=flat-square" alt="Profile views">
</div>
