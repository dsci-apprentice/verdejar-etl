# Verdejar ETL & Data Audit Pipeline

Python 3.12 and SQLite ETL, reconciliation, and read-only audit pipeline processing 1,000 customers, 12 products, 5,000 unique orders (100 duplicates removed), and 12,455 order items with 0 foreign-key violations and R$ 0.0000 reconciliation delta (R$ 311,228.75 total; 238 divergent orders flagged).

## Highlights & Quality Controls
- Automated tests: 7 passing unit tests in tests/test_transformar.py covering A1-A6 transformations, deduplication, and financial reconciliation.
- Idempotent SQLite load: 03_transformar.py clears dependent tables in reverse order before reloading verdejar.db with PRAGMA foreign_keys = ON.
- Auditability: 04_auditar.py generates auditoria_verdejar.md (and incremental quality checks) comparing source records, referential integrity, and totals (|valor_total - valor_itens| > 0.01).
- AI usage note: Decisions, rejected suggestions, and manual checks are logged in COMO_USEI_IA.md.

## Architecture & Rules
- Schema: insumos/schema_sqlite.sql (clientes, produtos, pedidos, itens_pedido).
- Transformations (A1-A6): ISO dates (YYYY-MM-DD), 2-letter uppercase UFs, blank/whitespace emails to NULL, numeric/monetary normalization, keep-first order deduplication.
- Validation SQL: consultas_validacao.sql (monthly revenue, financial consistency, orders by UF, divergent orders).

## Pipeline Layout
- 01_extrair.py: Paginated local API extraction (/clientes, /pedidos) and produtos.csv copy to brutos/
- 02_inspecionar.py: Raw profiling and anomaly counts
- 03_transformar.py: A1-A6 transforms, deduplication, reconciliation, idempotent SQLite load
- 04_auditar.py: Read-only audit and report generation (auditoria_verdejar.md)
- tests/test_transformar.py: pytest suite for transforms and reconciliation
- CONTRATO_DE_DADOS.md: Field contracts, types, nullability, and rules

## Quick Start (Windows PowerShell)
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install pytest

# terminal 1: local API
python .\insumos\api_verdejar.py --dados .\insumos\dados

# terminal 2: pipeline + tests
python .\01_extrair.py
python .\02_inspecionar.py
python .\03_transformar.py
python .\04_auditar.py
pytest -v

## Validation Results
- Extraction: 1,000 customers (5 pages), 5,100 orders (26 pages), produtos.csv OK.
- Load & Audit: 1,000 customers, 12 products, 5,000 unique orders, 100 duplicates dropped, 12,455 items, 238 divergent orders, 0 FK violations, R$ 311,228.75 (0.0000 delta).
- Monthly SQL check: 311228.75 vs 311228.75 (0.0 diff).
- Tests: 7 passed.

Background note: originally built as the SQLite contingency track ("Caminho C") for the Verdejar technical assessment.

About: Idempotent Python/SQLite ETL, financial reconciliation, and read-only data audit pipeline with automated tests.
Topics: python, sqlite, etl, data-quality, sql, pytest