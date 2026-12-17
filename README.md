# Local Snowflake SQL Transpiler

Built a local Snowflake SQL environment by transpiling queries to DuckDB, enabling fast, cost-free query testing.

**Tech:** Python · Snowflake · SQLGlot · DuckDB · Parquet · Streamlit

## Overview

Testing Snowflake SQL against the cloud warehouse is slow and spends compute credits. This tool pulls Snowflake tables down as local Parquet files, transpiles Snowflake SQL into DuckDB-compatible SQL with SQLGlot, and runs it locally, so engineers can iterate on complex logic instantly and for free before deploying to production.

## Key Features

- **Snowflake connection:** securely pulls live tables for local development.
- **Parquet caching:** saves tables as optimized local Parquet files, reducing data footprint while keeping performance high.
- **Auto-transpiled SQL:** translates Snowflake-specific syntax (such as `IFF`) into standard SQL for DuckDB.
- **Fast, free execution:** returns sub-second results with DuckDB, without spending Snowflake credits.
- **Local scanner:** detects previously downloaded tables, so you can switch datasets without re-downloading.

## Architecture

```
Snowflake → Parquet (local) → SQLGlot transpilation → DuckDB → Streamlit UI
```

## Repository Structure

```
├─ app.py            # Streamlit interface with a dynamic workspace
├─ core.py           # Snowflake connectivity, SQLGlot transpilation, DuckDB execution
└─ requirements.txt
```

## Getting Started

1. Create a `.env` file in the root directory with your Snowflake credentials:
   ```plaintext
   SNOWFLAKE_USER=
   SNOWFLAKE_PASSWORD=
   SNOWFLAKE_ACCOUNT=
   SNOWFLAKE_WAREHOUSE=
   SNOWFLAKE_DATABASE=
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the app:
   ```bash
   streamlit run app.py
   ```
4. Enter a **Schema** and **Table** in the sidebar and click **Download New Table**, select it from **Select Downloaded Table**, write your Snowflake SQL and click **Run Local Execution**.
