# Hi, I'm Hemanth B

AI / Data Engineer (B.E. Data Science, 2026). I build AI agents and data pipelines, and measure how well they really work.
Open to AI Engineer and Data Engineer roles (remote or Bengaluru).

## Projects

| Project | What it does | Result |
|---|---|---|
| [Gloss](https://github.com/Hemanth4994/gloss) | MCP server and LangGraph agent that answer business questions over DuckDB using a company's own metric definitions | 27 of 30 unseen questions right vs 10 of 30 with only the table layout; refused all 5 unanswerable ones. 135 tests, CI |
| [Rung](https://github.com/Hemanth4994/RUNG) | Safety gate that lets an AI agent act alone only where its past mistakes stay under a set limit | On 500 unseen GitHub issues: 20.6% handled automatically at 2.9% mistakes (13.4% if the agent acted on everything). 78 tests, CI |
| [Mend](https://github.com/Hemanth4994/Mend) | Self-healing data pipeline: an AI agent proposes a fix when source data changes, a sandbox tests it, a person approves | On 60 synthetic schema-drift cases dbt's own tests missed 12 of 46 broken ones; the agent made the right call on 26 of 30 unseen cases vs 20 of 30 with the table schema only. 275 tests, CI |
| [QueryPilot](https://github.com/Hemanth4994/QueryPilot) | Multi-user text-to-SQL service (FastAPI, PostgreSQL + pgvector, Redis) with per-user roles and read-only queries | 30-query golden eval, CI |
| [Enterprise Data Platform](https://github.com/Hemanth4994/Enterprise-Data-Platform) | Airflow + dbt + CDC (Debezium, Kafka) pipeline on the Olist e-commerce dataset | 99,441 orders; 5 dbt models, 16 tests |
| [Analytics Warehouse](https://github.com/Hemanth4994/Analytics-Warehouse-ML-Features) | dbt star schema with SCD Type 2, Dagster, Feast feature store | 112,650 sales rows; 19 dbt tests |

## Tools
Python, SQL, LangGraph, MCP, dbt, Airflow, Dagster, Kestra, PostgreSQL, DuckDB, Docker, Terraform, GitHub Actions

## Contact
[LinkedIn](https://linkedin.com/in/hemanth-b-reddy) · hemanth.b7483@gmail.com
