# 🚕 Uber End-to-End Real-Time & Batch Data Engineering Project

An end-to-end scalable data engineering pipeline built on **Microsoft Azure** and **Databricks**. This project demonstrates how to ingest, process, and model both **real-time streaming ride events** and **batch master data** using the **Medallion Architecture (Bronze, Silver, Gold)** and **Delta Live Tables (DLT)**.

---

## 🏗️ System Architecture

<img width="1920" height="1080" alt="System Architecture" src="https://github.com/user-attachments/assets/c4fcfab1-ccd9-4d92-ae4c-1545a024bb3c" />


*(Note: Upload your `architecture_clean.png` file to the root of your GitHub repository so it displays automatically here!)*

---

## 🔄 End-to-End Data Workflow

### 1️⃣ Real-Time Data Ingestion (Producer to Azure Event Hubs)
* **Web Application (`api.py`):** Built a live Ride Booking WebApp using **FastAPI** and **Python (`Faker`)** that simulates real-time user ride bookings.
* **Streaming Producer (`connection.py`):** Integrated `EventHubProducerClient` to push real-time ride confirmation events (JSON payload) directly into **Azure Event Hubs** (`ubertopic`).

### 2️⃣ Batch Data Ingestion (GitHub to ADLS Gen2)
* **Azure Data Factory (`HTTPtoADLS`):** Designed a dynamic, metadata-driven ADF pipeline utilizing `Lookup` (`files_array.json`) and `ForEach` activities.
* **Storage:** Automatically fetches master/lookup JSON datasets (cities, payment methods, vehicle types, etc.) via HTTP from GitHub and lands them into **Azure Data Lake Storage Gen2 (ADLS Gen2)**.

### 3️⃣ Data Processing & Modeling (Databricks & Delta Live Tables)
Implemented a declarative **Delta Live Tables (DLT)** pipeline (`uber_rides_ingestion`) following the **Medallion Architecture**:
* **🥉 Bronze Layer (`ingest.py`):** Ingests raw streaming data from Azure Event Hubs (`rides_raw`) and raw batch master data from ADLS Gen2 into Delta tables.
* **🥈 Silver Layer (`silver.py` & `silver_obt.sql`):** Performs data cleansing, schema enforcement, deduplication, and joins streaming ride events with master lookup tables to build a unified **One Big Table (OBT)** (`silver_obt`).
* **🥇 Gold Layer (`model.py`):** Transforms curated Silver data into a **Star Schema** optimized for BI and analytics, featuring Fact and Dimension tables (such as `Dim_Location`, `Dim_Payment`, etc.).

---

## 🛠️ Tech Stack

* **Programming & API:** Python, FastAPI, Uvicorn, Faker, SQL
* **Cloud & Ingestion:** Azure Event Hubs, Azure Data Factory (ADF), Azure Data Lake Storage (ADLS Gen2)
* **Data Processing & Warehousing:** Azure Databricks, Apache Spark (PySpark, Spark SQL), Delta Lake, Delta Live Tables (DLT)
* **Version Control:** Git & GitHub


---

## 🤝 Connect With Me
Feel free to reach out for feedback, collaboration, or data engineering discussions!
