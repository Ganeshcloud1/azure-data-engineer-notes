# 📅 Day 2 Synopsis: Azure Storage & Data Lake (ADLS Gen2)
**Date:** December 24, 2026

---

## 1. Data Types in Azure Data Engineering
* **Structured Data:** Fixed rows and columns (e.g., SQL tables, Excel, CSV).
* **Semi-Structured Data:** Key-value or tag-based format (e.g., JSON, XML, logs).
* **Unstructured Data:** No fixed schema (e.g., Images, videos, audio, PDFs).

---

## 2. Database vs. Data Warehouse vs. Data Lake
* **Database (OLTP):** Online Transaction Processing for live apps and shops (e.g., Azure SQL, MySQL, PostgreSQL).
* **Data Warehouse (OLAP):** Online Analytical Processing for cleaned, historical data and BI reporting (e.g., Azure Synapse, Snowflake).
* **Data Lake:** Low-cost storage holding all formats of raw and processed data (e.g., ADLS Gen2).

---

## 3. Azure Storage Account & ADLS Gen2
* **Storage Account:** Must have a **globally unique** name (lowercase letters & numbers, 3–24 chars).
* **4 Core Services:**
  1. **Blob Storage (Binary Large Object):** Stores files of any type.
  2. **Azure Files:** Managed cloud file shares.
  3. **Queue Storage:** Messaging between applications.
  4. **Table Storage:** NoSQL key-value storage.
* **Enabling ADLS Gen2:** Check the **Hierarchical Namespace (HNS)** box during storage account creation to get real folders, faster Spark/Databricks performance, and folder-level security.

---

## 4. Medallion Architecture (Data Lake Zones)
Data flows from **Sources** (Files, DBs, APIs) through three zones before reaching **Power BI** reports:
1. **Raw (Bronze):** Exact copy of source data (immutable/never edited).
2. **Processed (Silver):** Cleaned, deduplicated, and validated data.
3. **Curated (Gold):** Business-ready, aggregated data for reporting and ML.

---

## 5. Redundancy Options
* **LRS (Locally Redundant):** 3 copies in 1 datacenter (cheapest — good for dev/learning).
* **ZRS (Zone Redundant):** 3 copies across 3 availability zones in 1 region.
* **GRS (Geo Redundant):** 6 copies total (3 in primary region + 3 in paired region).
* **GZRS (Geo-Zone Redundant):** 6 copies total (ZRS in primary + 3 in paired region).
* *Real-world tip:* Production systems commonly use **ZRS, GRS, or GZRS** based on business criticality.

---

## 6. Access Tiers (Corrected Rule)
* **Hot (Daily use):** Highest storage cost, **lowest read/access cost**.
* **Cool (30+ days):** Lower storage cost, higher read cost.
* **Cold (90+ days):** Even lower storage cost, higher read cost.
* **Archive (180+ days):** Lowest storage cost, highest read cost + requires **rehydration** before reading.

---

## 7. Security & Access Best Practices
* **Access Keys:** Master keys with full access — never share; store in Azure Key Vault.
* **SAS Token (Shared Access Signature):** Time-limited URL with restricted permissions for temporary/external sharing.
* **Microsoft Entra ID + RBAC:** Best practice for human users and AD groups.
* **Managed Identity:** Best practice for Azure services (like **ADF** and **Databricks**) to connect securely without passwords or secrets.
