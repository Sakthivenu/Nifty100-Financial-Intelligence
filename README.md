# Financial Analytics Pipeline & API

## Overview
An end-to-end financial data engineering, machine learning, and API pipeline designed to process, analyze, and visualize data for 92 companies.

## Setup Instructions
1. Clone the repository and install dependencies: `pip install -r requirements.txt`
2. Run the ETL pipeline to ingest data.
3. Start the API: `python -m uvicorn src.api.main:app --port 8000`
4. Start the Dashboard: `streamlit run src/dashboard/app.py`

## Run Instructions
- **ETL:** `python src/etl/run_pipeline.py`
- **Tests:** `python -m pytest tests/`
