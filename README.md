# CareNest – Healthcare Data Engineering Platform

## 1. Project Overview

CareNest is an end-to-end Data Engineering learning project that builds a centralized data platform for three hospitals.

Each hospital maintains its own PostgreSQL database. The platform collects data from all three hospitals and processes it to generate useful reports and insights.

## 2. Hospital Network

| Hospital   | Type                               |
| ---------- | ---------------------------------- |
| Hospital A | General Hospital                   |
| Hospital B | Multispecialty Hospital            |
| Hospital C | Emergency & Critical Care Hospital |

## 3. Project Goals

Through this project, we will learn how to:

- Collect data from multiple sources.
- Build batch and real-time data pipelines.
- Work with relational databases.
- Implement data lakes and lakehouses.
- Process large amounts of data.
- Transform and validate data.
- Schedule and orchestrate pipelines.
- Build analytics and dashboards.
- Apply real-world Data Engineering practices.

## 4. Technology Stack

The project will gradually introduce:

- Python
- SQL
- PostgreSQL
- Docker and Docker Compose
- Apache Kafka
- Debezium
- MinIO
- Apache Iceberg
- Apache Spark
- Apache Flink
- dbt
- Apache Airflow
- Great Expectations
- Trino
- Apache Superset
- GitHub Actions

## 5. High-Level Architecture

```text
Hospital A PostgreSQL ─┐
Hospital B PostgreSQL ─┼── Data Ingestion ── Data Lakehouse ── Data Processing ── Analytics
Hospital C PostgreSQL ─┘
```

## 6. Data Privacy

- We will use synthetic healthcare data only.
- We will not use real patient information.
- Sensitive information will not be stored in the public repository.

## 7. Learning Approach

- Build the project step by step.
- Divide work into small GitHub issues.
- Learn each technology through practical implementation.
- Use Git branches and pull requests.
- Document every important activity.
- Review and test completed work.

## 8. Team

This project is developed by a two-member team. Both members will learn and work with all technologies used in the project.

---

**CareNest – Learn Data Engineering by Building a Real-World Healthcare Data Platform.**

# Project Purpose

CareNest is a **hands-on learning project** focused on building a complete, end-to-end Data Engineering platform. Through this project, we will learn and implement real-world data engineering concepts step by step, using modern technologies to collect, ingest, process, transform, validate, store, and analyze data from three independent hospitals. The goal is to gain practical experience with the complete Data Engineering lifecycle, from source databases to analytics dashboards.
