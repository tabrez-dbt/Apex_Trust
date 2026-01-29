# 🛠️ Apex Trust: Technical Specifications & Implementation Guide

**Document Owner:** Data Engineering Team
**Context:** Detailed implementation steps for the Apex Trust Platform.

---

## 🏗️ 1. Architecture Decisions (The "Why" & "How")

### 1.1 Ingestion Strategy (The Hybrid Model)
We utilize two distinct paths to handle different data latencies:
* **Path A (Real-Time):** Event-driven JSON logs via **Snowpipe**.
    * *Resilience:* Uses a "Split Landing Zone" to isolate POS data from Mobile App data.
* **Path B (Secure Batch):** Private Postgres extraction via **Fivetran**.
    * *Security:* Uses an **SSH Tunnel** through an EC2 Bastion Host to avoid public exposure.



### 1.2 Failure Recovery (The Dead Letter Queue)
To prevent data loss from schema drift, we implement an **ELT Router Pattern**:
1.  **Ingest:** Load all raw data into a `VARIANT` column (never fails on schema mismatch).
2.  **Route:** Use dbt logic to check data validity (`TRY_CAST`).
3.  **Split:**
    * Valid Data $\rightarrow$ `SILVER_CLEAN` table.
    * Invalid Data $\rightarrow$ `DLQ_FAILURES` table.
4.  **Alert:** Stream on `DLQ` triggers immediate Slack notification.



### 1.3 Secrets Management Policy
* **Problem:** Hardcoded credentials in git are a security vulnerability.
* **Solution:**
    * **Storage:** All SSH Keys and Service Account passwords are stored in **GitHub Secrets** (Encrypted).
    * **Rotation:** Keys are rotated every **90 Days** (Manual procedure defined in Runbook).
    * **Access:** Only `SEC_ADMIN` role can alter user credentials.

---

## 📋 2. Execution Plan (Step-by-Step)

### Epic 1: Platform Foundation
* **Step 1.1:** Provision `LOADING_WH`, `TRANSFORM_WH`, `REPORTING_WH` with 60s Auto-Suspend.
* **Step 1.2:** Create Databases (`BANK_DEV`, `BANK_UAT`, `BANK_PROD`).
* **Step 1.3:** Implement RBAC (`DATA_ENGINEER`, `DATA_ANALYST`, `SEC_ADMIN`, `SA_DBT_ROLE`).

### Epic 2: Secure Connectivity
* **Step 2.1:** Launch AWS EC2 (t2.micro) Bastion Host in Public Subnet.
* **Step 2.2:** configure Security Groups (Allow Port 22 from Fivetran IP only).
* **Step 2.3:** Generate SSH Key Pair (`id_rsa`) and upload Public Key to EC2.

### Epic 3: Real-Time Ingestion (with DLQ)
* **Step 3.1:** Create S3 Buckets (`/pos`, `/mobile`).
* **Step 3.2:** Configure Storage Integration & File Formats (`TYPE = JSON`).
* **Step 3.3:** Build the `BRONZE_RAW` table with `VARIANT` column.
* **Step 3.4:** Create Snowpipes with `AUTO_INGEST = TRUE`.

### Epic 4: Transformation & CI/CD
* **Step 4.1:** Initialize dbt project. Configure `profiles.yml` for `SA_DBT_ROLE`.
* **Step 4.2:** Build Silver Models with "Router Logic" (DLQ implementation).
* **Step 4.3:** Configure GitHub Actions for "Slim CI" (Run modified models on PR).

### Epic 5: Operations & Governance
* **Step 5.1:** Apply Dynamic Data Masking (`CONFIDENTIALITY='PII'`).
* **Step 5.2:** Create Operational Runbooks (`OPS_RUNBOOK.md`).
* **Step 5.3:** Set up Resource Monitors (Credit Limits).

---

## 🚨 3. Operational Gap Triage
*Strategies for "Day 2" items that are not in the initial build:*

| Gap Item | Strategy | Owner |
| :--- | :--- | :--- |
| **Disaster Recovery** | Documented Policy (RPO/RTO) | SEC_ADMIN |
| **Performance SLAs** | Baseline Dashboard (Phase 5) | DATA_ENGINEER |
| **Cost Forecasting** | Resource Monitor Alerts | FIN_OPS |
| **Schema Evolution** | Handled via Variant Ingestion | DATA_ENGINEER |
