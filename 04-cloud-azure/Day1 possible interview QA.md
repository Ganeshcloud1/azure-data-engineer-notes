
## Interview Questions – Day 01 (Relevant to Today's Notes)

### 1. Where do you apply policies across multiple subscriptions vs. grouping resources for one project?
- **Management Group:** Organizes subscriptions and applies policies/access at scale.
- **Resource Group:** Logical project folder for related resources; access and policies inherit from top to bottom.

### 2. In the shared responsibility model, what is Microsoft responsible for vs. the customer?
- **Microsoft:** Secures the underlying infrastructure.
- **Customer:** Secures data, users, and permissions.

### 3. When comparing On-Premises vs. Cloud (and IaaS vs. PaaS vs. SaaS), what's the core trade-off?
- **On-prem vs. Cloud:** CapEx vs. OpEx, fixed vs. scalable capacity, and weeks vs. minutes to set up.
- **Service models:** IaaS (Azure VM), PaaS (Azure SQL, ADF, ADLS, Databricks — most used by data engineers), SaaS (Microsoft 365).

### 4. What is the difference between Authentication and Authorization in Microsoft Entra ID?
- **Authentication:** Who you are (identity in the tenant).
- **Authorization:** What you can do (RBAC roles: Owner, Contributor, Reader).

### 5. What are the two gotchas with Resource Groups and Cost Management budgets from today's lab?
- **Resource Group:** Cannot be renamed; deleting it deletes everything inside.
- **Budget:** Only sends alerts—it never stops resources, so delete lab resources the same day.

```
