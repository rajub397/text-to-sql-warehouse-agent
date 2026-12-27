# Guarded Text-to-SQL Retail Warehouse Agent

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-SQLite%20Star%20Schema-lightgrey)
![Security](https://img.shields.io/badge/Guardrails-SQLGlot%20AST-orange)
![Testing](https://img.shields.io/badge/Tested%20with-pytest-brightgreen)

A read-only natural-language SQL agent operating over a **3-table SQLite retail Star Schema** (`fact_sales`, `dim_customer`, `dim_product`), protected by multi-layer **AST (`sqlglot`)** and regex guardrails to block SQL injection and reject DDL/DML mutations.

## Architecture

```mermaid
flowchart LR
    A[Natural Language<br/>KPI Query] --> B[SQL Generation<br/>src/agent.py]
    B --> C[Multi-Layer Guardrails<br/>src/sql_guardrails.py]
    C -->|Blocked: DDL/DML<br/>or Stacked Query| D[Reject Safely]
    C -->|Verified Read-Only<br/>SELECT| E[SQLite Star Schema<br/>fact_sales / dim_customer / dim_product]
    E --> F[Multi-Table JOIN<br/>KPI Result]
```

## Key Engineering Features

- **Star Schema Retail Analytics:** Provisions a 3-table SQLite Star Schema (`fact_sales`, `dim_customer`, `dim_product`) via `src/warehouse_setup.py` and runs multi-table `JOIN` KPI queries.
- **AST-Level Security Guardrails:** Uses **`sqlglot`** AST parsing paired with regex checks in `src/sql_guardrails.py` to block stacked SQL injection payloads.
- **Strict Read-Only Enforcement:** Rejects all DDL/DML mutations (`INSERT`, `UPDATE`, `DELETE`, `DROP`, `ALTER`), allowing only safe `SELECT` queries.
- **Automated Testing & CI:** Verified with `pytest` (**2 passed in 0.46s** locally) and GitHub Actions CI.

## Verified Demo Output (`python src/agent.py`)

**Q:** *Which products generated the highest revenue?*

```sql
SELECT p.product_name, p.category, SUM(f.quantity) AS units_sold, SUM(f.net_revenue) AS revenue
FROM fact_sales f
JOIN dim_product p ON f.product_sk = p.product_sk
GROUP BY p.product_sk
ORDER BY revenue DESC;
```

| Product | Category | Units Sold | Revenue |
| :--- | :--- | ---: | ---: |
| Warm LED Chandelier 6-Arm | Luxury Fixtures | 2 | 17,800.0 |
| Antique Brass Pendant Lamp | Decorative Lighting | 6 | 16,200.0 |
| Matte Black Wall Sconce | Decorative Lighting | 3 | 5,100.0 |

**Revenue by City (5 orders, 39,100.0 total revenue):**

| City | Total Orders | Total Revenue |
| :--- | ---: | ---: |
| Hyderabad | 3 | 19,400.0 |
| Mumbai | 1 | 10,800.0 |
| Bengaluru | 1 | 8,900.0 |

## Project Structure

```text
text-to-sql-warehouse-agent/
├── .github/workflows/                # GitHub Actions CI workflow
├── src/
│   ├── warehouse_setup.py            # Builds SQLite Star Schema (data/retail_star_warehouse.db)
│   ├── sql_guardrails.py             # SQLGlot AST & regex read-only guardrails
│   └── agent.py                      # Natural-language-to-SQL KPI agent
├── tests/
│   └── test_guardrails_and_agent.py  # Guardrail rejection & query tests
├── requirements.txt                  # Python dependencies
├── .gitignore
└── README.md
```

## Quick Start & Usage

```bash
# Install dependencies
pip install -r requirements.txt

# 1. Build the local SQLite Star Schema database
python src/warehouse_setup.py

# 2. Run the Text-to-SQL agent
python src/agent.py
```

## Local Testing

```bash
pytest -v
# Verified output: 2 passed in 0.46s
```

## Tech Stack

| Layer | Tools |
| :--- | :--- |
| Language & DB | Python, SQL, SQLite |
| Data Model | 3-Table Retail Star Schema |
| Security | `sqlglot` AST Parser, Regex Guardrails |
| Testing & CI | `pytest`, GitHub Actions |

---

Built by **Begari Raju** — [github.com/rajub397](https://github.com/rajub397)
