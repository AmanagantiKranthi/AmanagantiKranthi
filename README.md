<div align="center">

<img src="https://raw.githubusercontent.com/AmanagantiKranthi/AmanagantiKranthi/main/profile-banner-v2.svg" alt="Colorful data engineering pipeline banner" width="100%">

</div>

<div align="right">

<img src="https://komarev.com/ghpvc/?username=AmanagantiKranthi&label=Profile%20views&color=6b7280&style=flat-square" alt="Profile views">

</div>

<div align="center">

**AWS Data Engineering · PySpark · SQL · Applied AI**

Batch lakehouses with traceable quality checks, reconciled outputs and clear run evidence.

Hyderabad, India · <a href="https://www.linkedin.com/in/kranthi-kumar-a-b75b9965/"><img src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.7.2/svgs/brands/linkedin.svg" alt="LinkedIn" width="18" height="18"></a> · <a href="https://mail.google.com/mail/?view=cm&fs=1&to=kranthiamanaganti%40gmail.com"><img src="https://cdn.simpleicons.org/gmail/EA4335" alt="Gmail" width="18" height="18"></a>

<a href="https://www.credly.com/badges/c844057f-0bb9-48f4-8944-9f55b54602d2/public_url"><img src="https://img.shields.io/badge/AWS%20Certified-Data%20Engineer%20%E2%80%93%20Associate-FF9900?style=flat-square&labelColor=232F3E" alt="AWS Certified Data Engineer – Associate"></a>

<p>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=FF9900" alt="AWS">
<img src="https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white" alt="PySpark">
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
<img src="https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white" alt="Terraform">
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
</p>

</div>

<div align="center">

<a href="https://github.com/AmanagantiKranthi/enterprise-healthcare-omop-rwe/blob/main/docs/portfolio_demo.md"><img src="https://raw.githubusercontent.com/AmanagantiKranthi/AmanagantiKranthi/main/portfolio-evidence-v2.svg" alt="Portfolio evidence: 63 million synthetic claims rows, zero independent restatement differences, and 323 healthcare CI tests" width="680"></a>

</div>

## About

Data engineer with 7+ years in IT, including 5 years in AWS data engineering. I build batch lakehouses and data products with S3, Glue, PySpark, SQL, Athena and Redshift. My public portfolio documents the architecture, tests, data-quality rules and evidence behind each result.

Portfolio projects use de-identified or synthetic data. Each repository states what ran in AWS and what is tested but not deployed.

## Featured work

### [Healthcare lakehouse: EHR and claims to OMOP CDM 5.4](https://github.com/AmanagantiKranthi/enterprise-healthcare-omop-rwe)

MIMIC-IV demo EHR, FHIR R4 and CMS DE-SynPUF claims flow through Bronze, Silver, OMOP CDM and Gold.

- 63 million claims rows; independent SQL restatement found 0 differing rows.
- CSV and FHIR builds reconcile; the same pipeline ran locally and on AWS with matching output fingerprints.
- AWS Glue 5.1 portfolio run: MIMIC Silver completed in 207s and OMOP in 455s on 2 G.1X Flex workers. [See reconciliation, runtime, cost and teardown evidence](https://github.com/AmanagantiKranthi/enterprise-healthcare-omop-rwe/blob/main/docs/portfolio_demo.md).
- 323 CI tests, with PostgreSQL and Delta Lake integration coverage.

**Stack:** PySpark · PostgreSQL · Delta Lake · AWS Glue · S3 · Redshift · Terraform · Dagster

### [Financial lakehouse: mutual-fund analytics](https://github.com/AmanagantiKranthi/enterprise-financial-data-lakehouse)

Synthetic investor, transaction and NAV data flow through an AWS batch lakehouse into portfolio and AUM reporting.

- Portfolio totals reconcile across four reporting levels; 1,635 negative positions are retained as exceptions for review.
- 92 CI tests cover the data jobs, Iceberg CDC merge and infrastructure checks.
- The AWS batch MVP ran. The newer Terraform stack and Iceberg CDC work are tested but not deployed.

**Stack:** Python · PySpark · AWS Glue · S3 · Athena · Apache Iceberg · Terraform · Power BI

### [RAG knowledge assistant](https://github.com/AmanagantiKranthi/ai-rag-knowledge-assistant)

Local document question answering with hybrid pgvector and PostgreSQL full-text search, grounded citations and an evidence-based refusal path.

- 53 tests exercise the evaluation harness and PostgreSQL/pgvector integration.
- A real-embedding vector-only run using nomic-embed-text scored Hit@1 0.96, Hit@4 0.96 and MRR 0.96 on 30 questions over a small fictional corpus.
- [Read the evaluation and limits](https://github.com/AmanagantiKranthi/ai-rag-knowledge-assistant/blob/main/eval/results/nomic_embed_text_vector.md): exact in-memory cosine retrieval; PostgreSQL hybrid retrieval and generated-answer accuracy are not measured.

**Stack:** Python · PostgreSQL · pgvector · LangGraph · FastAPI · MCP · Ollama

## More work

[access-hub](https://github.com/AmanagantiKranthi/access-hub) — Node.js and PostgreSQL user-management API with role-based access, session security, an OpenAPI contract and 48 automated tests.

## Toolkit

**Data:** Python · SQL · PySpark / Spark · Delta Lake · Parquet · data quality and reconciliation  
**AWS:** S3 · Glue · Athena · Redshift · IAM · KMS · CloudWatch · CloudTrail  
**Engineering:** PostgreSQL · Terraform · Dagster · Docker · GitHub Actions  
**AI:** LangChain · LangGraph · RAG · pgvector · Ollama · MCP