# 📅 Class 2: Azure Storage & Data Lake
**Course:** Azure Data Engineering, Azure Databricks & Generative AI

---

## 1. Types of Data
* **Structured:** Fixed rows and columns (e.g., SQL tables, CSV).
* **Semi-structured:** Flexible, self-describing tags/keys (e.g., JSON, XML, logs).
* **Unstructured:** No row/column format (e.g., Images, videos, audio, PDFs).

---

## 2. Database vs. Data Warehouse vs. Data Lake

| Feature | Database | Data Warehouse | Data Lake |
| :--- | :--- | :--- | :--- |
| **Purpose** | Run live apps (transactions) | Reporting & BI analytics | Store all data in any format |
| **Workload** | OLTP | OLAP | Big Data, ML, Analytics |
| **Schema** | Schema-on-write | Schema-on-write | Schema-on-read |
| **Cost** | Medium | High | Low |
| **Azure Service** | Azure SQL Database | Azure Synapse | ADLS Gen2 |

* **💡 Lakehouse:** Combines Data Warehouse features (tables, ACID transactions, SQL) directly on top of a Data Lake (e.g., **Delta Lake on Databricks**).

---

## 3. Azure Storage Account & ADLS Gen2
* **Storage Account:** Provides a globally unique namespace (lowercase letters & numbers, 3–24 characters) to store cloud data.
* **Core Services:**
  * **Blob Storage:** Unstructured/any files (primary tool for data engineers).
  * **Azure Files:** Managed file shares (SMB/NFS).
  * **Queue Storage:** App-to-app messaging.
  * **Table Storage:** NoSQL key-value data.
* **ADLS Gen2 (Azure Data Lake Storage Gen2):**
  * **Formula:** `ADLS Gen2 = Blob Storage + Hierarchical Namespace (HNS)`.
  * **Why it matters:** Enables real folders (instead of flat name prefixes), atomic folder rename/delete, folder-level security (ACLs), and faster analytics for Spark/Databricks.
  * **Endpoint:** Uses `abfss://` (`<name>.dfs.core.windows.net`).
  * **Important Rule:** Enable Hierarchical Namespace **at creation time** (cannot simply be switched off later).

---

## 4. Containers & Medallion Architecture
* **Container (File System):** Top-level folder in a storage account (lowercase, 3–63 chars, hyphens allowed).
* **Recommended Folder Path:** `zone / source / entity / yyyy / mm / dd / file`.
  * *Benefit:* **Date partitioning** allows partition pruning (engines only read matching date folders, saving time and cost).
* **Data Lake Zones (Medallion Architecture):**
  1. **Raw (Bronze):** Exact data from source. **Rule:** Immutable (never edited).
  2. **Processed (Silver):** Cleaned, deduplicated, typed, and validated. **Rule:** Rebuildable from raw.
  3. **Curated (Gold):** Aggregated, business-ready data for Power BI / ML.

---

## 5. Redundancy & Access Tiers
### Redundancy (Data Protection)
* **LRS (Locally Redundant):** 3 copies in 1 datacenter (Lowest cost — best for Dev/Training).
* **ZRS (Zone Redundant):** 3 copies across 3 availability zones.
* **GRS (Geo Redundant):** LRS + 3 copies in a paired region.
* **GZRS (Geo-Zone Redundant):** ZRS + 3 copies in a paired region (Highest protection).
* *(Note: **RA-GRS / RA-GZRS** add read access to the secondary region.)*

### Access Tiers (Cost vs. Frequency)
* **Hot:** Frequent access (Highest storage cost, lowest access cost).
* **Cool:** Infrequent access (Min. 30 days retention).
* **Cold:** Rare access (Min. 90 days retention).
* **Archive:** Long-term offline (Min. 180 days retention; requires **rehydration** up to ~15 hours before reading).
* **Lifecycle Management:** Automates moving or deleting blobs based on file age.

---

## 6. Storage Security & Cost Optimization
* **Security Best Practices:**
  * **Managed Identity:** Preferred for services (ADF, Databricks) — zero stored secrets.
  * **Entra ID + RBAC:** Best for users/groups (coarse-grained account/container access).
  * **ACLs:** POSIX-style fine-grained permissions on specific folders/files.
  * **SAS Token:** Temporary, signed URL with limited permissions and expiry.
  * **Access Keys:** Master keys — never share; store in Key Vault.
  * **Network & Protection:** Disable public access, use Private Endpoints, HTTPS, soft delete, versioning, and resource locks.
* **Cost Optimization:** Use lifecycle tiers, delete temp files, store data in compressed columnar formats (**Parquet / Delta**), compact small files, and use date partitioning.

---

## 7. Quick Interview Cheat Sheet
* **Q: RBAC vs. ACLs?**
  * **A:** RBAC controls access at the account/container level (evaluated first). ACLs control fine-grained permissions at the folder/file level.
* **Q: Why keep the Raw (Bronze) zone immutable?**
  * **A:** It acts as the single source of truth so you can reprocess data if pipeline bugs happen without re-extracting from the source.
* **Q: What is partition pruning?**
  * **A:** When queries filter on a partitioned column (like `yyyy/mm/dd`), the engine skips irrelevant folders, cutting I/O, time, and cost.
