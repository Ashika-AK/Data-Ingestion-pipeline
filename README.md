Advanced Data Ingestion & Validation Platform

A comprehensive data ingestion and validation system with real-time analytics, dynamic schema evolution, persistent job tracking, and interactive dashboards. Built with FastAPI, React, PostgreSQL, Redis, and Kafka.

🌟 Overview

This platform handles the full data lifecycle, including:

Intelligent Schema Inference: Automatic detection and evolution of data structures

Validation Engine: Business-specific rules, quality scoring, and error categorization

Real-time Analytics: Interactive dashboards with persistent PostgreSQL storage

Streaming Support: Batch and real-time Kafka integration

🚀 Key Features

Persistent Job Storage: Job history and validation results survive restarts

Interactive Reports: Quality metrics, error distribution, and historical trends

ETL & Data Warehouse: Automated extract-transform-load pipelines with dimensional modeling

Flexible Data Processing: CSV, JSON, Excel, Parquet, XML with robust error handling

📁 Project Structure
DataIngestion/
├── frontend/        # React dashboard
├── backend/         # FastAPI services & validation
├── infrastructure/  # Docker Compose stack (PostgreSQL, Redis, Kafka)
├── config/          # Configuration & requirements
└── data/            # Output, reports, temp uploads

⚡ Quick Start

Clone the repository

git clone https://github.com/Ashika-AK/Data-Ingestion-pipeline.git
cd DataIngestion


Install backend dependencies

pip install -r requirements.txt


Start frontend

cd frontend
npm install
npm run dev


Start backend API

uvicorn api:app --reload --host 0.0.0.0 --port 8000


Access

Frontend: http://localhost:8080

API Docs: http://localhost:8000/docs

PgAdmin: http://localhost:8081

🔧 Usage

Upload files via frontend or API (CSV, JSON, Excel, etc.)

Validate data, track job history, and generate reports

Run CLI for pipeline operations:

python data_ingestion_pipeline.py validate-file -i data.csv
python data_ingestion_pipeline.py full-pipeline -i data.csv --verbose

🤝 Contributing

Fork the repo, create a feature branch, add tests, and submit a PR

📄 License

MIT License
