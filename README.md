# Guarded Text-to-SQL Retail Warehouse Agent

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-SQLite%20Star%20Schema-lightgrey)
![Security](https://img.shields.io/badge/Guardrails-SQLGlot%20AST-orange)
![Testing](https://img.shields.io/badge/Tested%20with-pytest-brightgreen)

A read-only natural-language SQL agent operating over a **3-table SQLite retail Star Schema** (`fact_sales`, `dim_customer`, `dim_product`), protected by multi-layer **AST (`sqlglot`)** and regex guardrails to block SQL injection and reject DDL/DML mutations.

## Architecture

```mermaid
flowchart LR
    A[Natural Language<br/>KPI Query] --> B[SQL Generation]
    B --> C[Multi-Layer Guardrails<br/>SQLGlot AST + Regex]
    C -->|Blocked: DDL/DML<br/>or Stacked Query| D[Reject Safely]
    C -->|Verified Read-Only<br/>SELECT| E[SQLite Star Schema<br/>fact_sales / dim_customer / dim_product]
    E --> F[Multi-Table JOIN<br/>KPI Result]
```

## Key Engineering Features

- **Star Schema Retail Analytics:** Executes multi-table `JOIN` KPI queries across a 3-table SQLite Star Schema (`fact_sales`, `dim_customer`, `dim_product`).
- **AST-Level Security Guardrails:** Uses **`sqlglot`** AST parsing paired with regex checks to block stacked SQL injection payloads.
- **Strict Read-Only Enforcement:** Rejects all DDL/DML mutations (`INSERT`, `UPDATE`, `DELETE`, `DROP`, `ALTER`), allowing only safe `SELECT` queries.
- **Automated Testing:** Backed by a `pytest` suite covering query execution and guardrail rejection cases.

## Local Testing

```bash
pip install -r requirements.txt
pytest -v
```

## Tech Stack

| Layer | Tools |
| :--- | :--- |
| Language & DB | Python, SQL, SQLite |
| Data Model | 3-Table Retail Star Schema |
| Security | `sqlglot` AST Parser, Regex Guardrails |
| Testing | `pytest` |

---

Built by **Begari Raju** — [github.com/rajub397](https://github.com/rajub397)
