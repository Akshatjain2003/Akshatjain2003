# Hi, I'm Akshat Jain

I'm a data engineer in Delhi NCR, India. I build and run data pipelines with Python, SQL, PySpark and AWS, and I care most about whether the numbers that come out are right.

At ZS Associates I work on around 200 production pipelines for a US-based pharma client, and have maintained about 70 of them myself. I'm open to data engineering roles in India and abroad.

[LinkedIn](https://www.linkedin.com/in/akshat-jain-7ba680253) · [Email](mailto:akshatjainofficial20@gmail.com)

## Projects

### [Payments CDC lakehouse](https://github.com/Akshatjain2003/payments-cdc-lakehouse)

A live copy of a payments database in a lakehouse, where the money adds up in every version a reader can see, even while the pipeline is being killed.

- In the latest full test run, it captured 55,514 transactions while processes were killed on purpose. The books balanced in all 28 published versions.
- The final state matched the source database across 110,033 rows, with no differences.
- The data is synthetic, and everything runs on a laptop with Docker.

`Postgres` `Debezium` `Kafka` `Spark` `Iceberg` `dbt` `Docker`

### [NYC taxi lakehouse pipeline](https://github.com/Akshatjain2003/nyc-taxi-lakehouse-pipeline)

A batch pipeline that turns raw New York taxi trip files into clean, tested tables ready for a dashboard.

- It processes 9.55 million trips (January to March 2024) in 3.6 minutes on 4 cores.
- 348K bad rows (3.6%) went to a quarantine table, each with the reason it failed.
- Rerunning a month replaces it instead of adding duplicates, and a test proves it.

`PySpark` `Delta Lake` `Airflow` `pytest` `GitHub Actions`

## Some of my work at ZS

- **Patient marketing dashboard:** moved about 80 web analytics tables across 4 brands from full to incremental loads, and corrected how the dashboard's percentages were calculated.
- **CRM integrations:** built 5 pipelines that load validated files from S3 into Veeva CRM through Amazon AppFlow, with the flows defined in Terraform.
- **Data quality dashboard:** built the data model and the Tableau dashboard that bring together data quality results, pipeline performance and vendor file deliveries.
- **Data recovery:** traced a backup error that had doubled 11 months of history in 4 pipelines, and restored more than 550K rows.

## Tools I use

| | |
|---|---|
| **Languages** | Python, SQL, PySpark |
| **Data engineering** | AWS Glue, Databricks, Delta Lake, Airflow |
| **Cloud** | S3, Athena, AppFlow, Lake Formation, CloudWatch |
| **Quality, BI and DevOps** | pytest, Tableau, Terraform, GitHub Actions |
| **In my own projects** | Kafka, Debezium, Iceberg, dbt, Docker |

## Education

B.Tech in Computer Science and Engineering, SRM Institute of Science and Technology, Delhi NCR (2021 – 2025), CGPA 9.4/10.

Databricks Academy accreditations: Generative AI Fundamentals and AI Agent Fundamentals (July 2026).
