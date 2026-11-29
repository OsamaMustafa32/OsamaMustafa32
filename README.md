<div align="center">

# Hi, I'm Osama Mustafa 👋

**Data Engineer (2 YOE) • AWS • Databricks • PySpark • SQL**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/osamamustafa32/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:osamamustafa32@gmail.com)
![Status](https://img.shields.io/badge/Status-Immediate%20Joiner-2EA44F?style=for-the-badge)

</div>

---
### ⚙️ Production Engineering Focus
- **Hybrid Ingestion at Scale:** Real-time CDC & batch ingestion (`Kinesis`, `Glue`, `S3`) decoupling source DBs for 150+ GB/day telemetry.
- **Data Quality & Incident Prevention:** Automated `PySpark` validation gates + `S3/SQS DLQ` isolating malformed payloads and schema drift before BI.
- **Spark & Compute Optimization:** Modular `Databricks` pipelines resolving skew & shuffles (`AQE`, broadcast joins, `Delta Lake`) to lower cluster costs.
- **Orchestration & SLA Ownership:** `Step Functions` + `CloudWatch` CI/CD workflows, `Redshift` star schemas, reconciliation & idempotent `Delta MERGE` backfills.
---

### 🛠️ Tech Stack

<p align="left">
  <img src="https://skillicons.dev/icons?i=py,aws,kafka,docker,mysql,postgres,git,linux,githubactions" alt="Core Tech Icons" />
</p>

- **Data & Lakehouse:** Python, SQL, PySpark, Apache Spark, Databricks, Delta Lake, Delta Live Tables (DLT), Unity Catalog
- **AWS Ecosystem:** S3, Glue, Kinesis, Redshift, Step Functions, SQS, EventBridge, DynamoDB Streams, Lambda, Athena, CloudWatch
- **Streaming & Orchestration:** Apache Kafka, Apache Airflow, Snowflake, Docker, Git, CI/CD, Dimensional Modeling (Star Schema, SCD2)

---

### 🏗️ Featured Data Engineering Architectures

| Project | End-to-End Flow | Stack |
|---|---|---|
| 📅 [**Booking Event-Driven Pipeline**](https://github.com/OsamaMustafa32/Booking-Event-Driven-Data-Pipeline) | `S3 → EventBridge → Step Functions → Glue (PySpark DQ & Circuit Breaker) → Redshift` | AWS Glue, Step Functions, PySpark, Redshift, SNS |
| 🏬 [**Enterprise Retail Lakehouse**](https://github.com/OsamaMustafa32/Enterprise_Retail_Data_Lakehouse) | `Bronze → Silver (DQ Expectations & SCD2) → Gold` governed Medallion Lakehouse | Databricks, DLT, Delta Lake, Unity Catalog, PySpark |
| 💳 [**Real-Time Transaction CDC**](https://github.com/OsamaMustafa32/Realtime-Transaction-CDC-Pipeline) | `API Gateway → DynamoDB Streams → Kinesis → S3 Data Lake → Athena` | Kinesis, DynamoDB Streams, S3, Athena, Python |
| ⚡ [**Real-Time Profile Ingestion**](https://github.com/OsamaMustafa32/Realtime-Profile-Ingestion-Pipeline) | `REST API → Kafka → Spark Structured Streaming → Cassandra` (Containerized) | Kafka, Spark Streaming, Airflow, Docker, Cassandra |
