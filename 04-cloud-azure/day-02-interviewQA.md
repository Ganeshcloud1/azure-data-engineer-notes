Here are the top interview questions you can expect based directly on your Day 2 topics, organized from foundational checks to real-world scenario questions that interviewers ask Azure Data Engineers.

1. Core Concepts (Warm-Up Questions)

Q1: What is the difference between Azure Blob Storage and ADLS Gen2?
• Strong Answer: ADLS Gen2 is built on top of Blob Storage with Hierarchical Namespace (HNS) enabled. While standard Blob Storage uses a flat namespace (folders are just part of the file name), ADLS Gen2 provides real directories, atomic folder rename/delete operations, POSIX-style folder/file permissions (ACLs), and much faster analytics performance for Spark and Databricks via the abfss:// driver.
Q2: Explain the difference between OLTP (Database), OLAP (Data Warehouse), and a Data Lake.
• Strong Answer:
	• Database (OLTP): Handles real-time, day-to-day application transactions (e.g., Azure SQL). Uses schema-on-write.
	• Data Warehouse (OLAP): Stores cleaned, structured, historical data optimized for BI reporting and dashboards (e.g., Azure Synapse). Uses schema-on-write.
	• Data Lake: Stores massive volumes of structured, semi-structured, and unstructured raw data at low cost (e.g., ADLS Gen2). Uses schema-on-read.
Q3: What is the Medallion Architecture, and why do we keep the Bronze (Raw) layer immutable?
• Strong Answer: It organizes data into three quality tiers: Bronze (raw data as-is), Silver (cleaned, deduplicated, validated), and Gold (aggregated, business-ready for Power BI/ML). We keep Bronze immutable (never edited) so it acts as a single source of truth—if a transformation bug happens in Silver or Gold, we can reprocess from Bronze without re-extracting data from the source systems.

2. Scenario & Architecture Questions (Most Common in Interviews)

Q4: How do you design the folder structure inside an ADLS Gen2 Data Lake?
• Strong Answer: Create separate containers (or top-level zones) for raw (bronze), processed (silver), and curated (gold). Inside each zone, follow a consistent lowercase hierarchy:
zone / source-system / entity / yyyy / mm / dd / file
Using yyyy/mm/dd enables date partitioning, which allows engines like Spark to perform partition pruning (reading only the required date folders, reducing I/O and cost).
Q5: How do you secure ADLS Gen2 in a real production environment?
• Strong Answer:
	• Disable public/anonymous access and restrict network access using Private Endpoints or firewalls.
	• Use Managed Identity for service-to-service authentication (so Azure Data Factory and Databricks connect without storing passwords/keys).
	• Use Microsoft Entra ID + RBAC for user groups, combined with ACLs for fine-grained folder-level permissions.
	• Avoid sharing Access Keys (store them in Azure Key Vault if ever needed) and use short-lived SAS tokens for temporary external sharing.
	• Enable soft delete, versioning, and resource locks against accidental deletion.
Q6: How do RBAC and ACLs work together in ADLS Gen2?
• Strong Answer: RBAC grants coarse-grained permissions at the entire storage account or container level, while ACLs grant fine-grained POSIX permissions (Read, Write, Execute) on specific folders and files. Azure evaluates RBAC first; if RBAC does not already grant access, it checks ACLs.

3. Cost & Operations Questions (Tricky Follow-Ups)

Q7: Explain Azure Storage Access Tiers. When would you use each, and what is the catch with Archive?
• Strong Answer:
	• Hot: Frequent daily access (highest storage cost, lowest read cost).
	• Cool: Infrequent access, stored for at least 30 days.
	• Cold: Rare access, stored for at least 90 days.
	• Archive: Long-term offline backup, stored for at least 180 days (lowest storage cost, highest read cost).
	• The Catch: You cannot read Archive data immediately—it must first be rehydrated to an online tier (Hot/Cool/Cold), which takes up to 15 hours at standard priority, and moving data out before the minimum retention period triggers an early-deletion fee.
Q8: How do you choose between LRS, ZRS, GRS, and GZRS for a project?
• Strong Answer:
	• LRS (3 copies in 1 datacenter): Dev/testing or easily reproducible data.
	• ZRS (3 copies across 3 availability zones): Production workloads needing high availability against a single datacenter outage.
	• GRS / GZRS (6 copies across primary + paired secondary region): Mission-critical production data that must survive a full regional disaster.
Q9: Can you enable Hierarchical Namespace (ADLS Gen2) after creating a Blob Storage account?
• Strong Answer: Best practice is to enable it at creation time. While Microsoft offers a one-way upgrade path for certain accounts, it has prerequisites and cannot be disabled once turned on.
