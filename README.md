# Phakapol Jantararuangtong

**Data Engineer** · Multi-cloud data pipelines · Bangkok 🇹🇭

B.Eng. in Information & Communication Engineering (International Program), Chulalongkorn University (GPAX 3.57). I build production-style data platforms — streaming + batch, Kimball warehousing, and quality-first ELT — across **AWS, GCP, and Azure**.

Currently targeting a Data Engineer role. Three engineering internships and two end-to-end pipeline projects below.

---

## 🏗️ Featured Projects

### [dw-bigdata-project](https://github.com/LMondd/dw-bigdata-project) — Lambda architecture, end-to-end
Production-style Lambda architecture on AWS: real-time anomaly detection alongside a Kimball warehouse over **26M+ rows**.

- **Hot path:** Kafka (KRaft on EC2) → DynamoDB → sub-minute anomaly detection → Streamlit
- **Cold path:** S3 medallion → 9 Glue PySpark jobs → Kimball warehouse (SCD2, conformed dimensions) → Athena → QuickSight
- **Engineering:** boto3 IaC, tests, documented cost tradeoffs (Kafka vs MSK, Glue Workflow vs MWAA), hot/cold anomaly reconciliation for correctness
- `AWS` · `Kafka` · `PySpark` · `Glue` · `Athena` · `DynamoDB` · `Streamlit`

### [bkk-food-data-platform](https://github.com/LMondd/bkk-food-data-platform) — Hybrid-cloud ELT
End-to-end ELT on Airflow (Dockerized), spanning GCP and Azure with data-quality enforcement.

- GCS → BigQuery **and** Azure Databricks PySpark → Delta Lake
- Thai-localized data with deliberately injected dirty records + UTF-8 / quality checks
- `Airflow` · `BigQuery` · `Databricks` · `Delta Lake` · `Docker` · `GCP` · `Azure`

---

## 🛠️ Tech Stack

| | |
|---|---|
| **Languages** | SQL · Python · C# · JavaScript · Bash |
| **Data / Orchestration** | Spark · Kafka · Airflow · PostgreSQL · Databricks · Delta Lake |
| **Cloud** | AWS (Glue, Athena, S3, DynamoDB, EC2) · GCP (BigQuery, GCS) · Azure (Databricks) |
| **Modeling & BI** | Kimball / SCD2 · Medallion · Power BI · Tableau · QuickSight |

---

## 💼 Experience

- **AI Engineer Intern** — Botnoi Group · data-preprocessing pipelines for a RAG README.mdchatbot, vector-DB optimization, data validation
- **BI Developer Intern** — Unilode Aviation · Power BI, star-schema modeling, automated pipelines (Power Automate/SharePoint) — cut manual reporting ~40%
- **Software Engineer Intern** — Asia Energy Technology · SQL, C#/SQL Server monitoring application

---

## 📫 Reach me

- **LinkedIn:** https://www.linkedin.com/in/phakapolj/
- **Email:** mond.phakapol@gmail.com
- **Languages:** Thai (native) · English (IELTS 7.0)
