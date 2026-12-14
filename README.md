# 🔄 Data Engineering Pipeline

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?logo=apachespark&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

An end-to-end data engineering starter project: ingest data from **PostgreSQL, CSV files and REST APIs**, process it with **Apache Spark**, and explore it in **Jupyter** — all running locally with Docker Compose.

## 🏗️ Architecture
```
 Sources                    Ingestion                  Processing            Analysis
┌──────────────┐     ┌────────────────────────┐     ┌──────────────┐     ┌──────────────┐
│ PostgreSQL   │──┐  │ src/ingestion/         │     │ Apache Spark │     │ Jupyter      │
│ CSV files    │──┼─▶│ connector.py           │────▶│ (master)     │────▶│ notebooks    │
│ REST APIs    │──┘  │                        │     │              │     │              │
└──────────────┘     └────────────────────────┘     └──────────────┘     └──────────────┘
```

## 📁 Project structure
```
data-engineering-pipeline/
├── src/ingestion/connector.py   # PostgreSQL, CSV and REST API connectors
├── docker-compose.yml           # PostgreSQL, Spark and Jupyter services
└── requirements.txt             # pandas, pyspark, sqlalchemy, airflow, pytest
```

## 🚀 Getting started
```bash
git clone https://github.com/akshayytondak/data-engineering-pipeline.git
cd data-engineering-pipeline
cp .env.example .env          # then set your own password and token
docker compose up -d          # starts PostgreSQL (5432), Spark (8080/7077), Jupyter (8888)
pip install -r requirements.txt
```

| Service | URL / port |
|---|---|
| Spark master UI | http://localhost:8080 |
| Jupyter | http://localhost:8888 |
| PostgreSQL | localhost:5432 |

> 🔐 Credentials are read from a local `.env` file (ignored by Git). Never commit real passwords or tokens.

## 🧰 Tech stack
pandas · PySpark · SQLAlchemy · Apache Airflow · pytest · Docker Compose

## 🗺️ Roadmap
- [x] Source connectors (PostgreSQL, CSV, REST API)
- [ ] Spark transformation jobs
- [ ] Airflow DAG for orchestration
- [ ] Data-quality tests with pytest

## 👤 Author
**Akshay Tondak** · [LinkedIn](https://www.linkedin.com/in/akshay-tondak)
