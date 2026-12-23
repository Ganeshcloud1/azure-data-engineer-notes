# Day 01: Azure Fundamentals

**Date:** 2026-12-15 (class) · **Topic area:** Cloud / Azure
**Source:** RajCloud Technologies, Class 1 (summarised in my own words)

---

## 1. Summary (what I learned)

- **Cloud computing** = renting servers, storage, databases, networking and software over the internet, on demand, and paying only for what I use.
- Compared to **on-premises** (own data centre), cloud has no upfront hardware cost, scales up and down quickly, is ready in minutes, and the provider maintains the hardware.
- Cloud service models (**IaaS, PaaS, SaaS**) differ in *who manages what*. Data engineers mostly work with **PaaS**.
- **Microsoft Entra ID** (formerly Azure AD) handles identity: who the users are and what they can access.
- Azure is organised as a hierarchy: **Tenant → Management Group → Subscription → Resource Group → Resource**.
- Cloud is not free: a resource left running keeps billing. **Budgets only alert, they never stop anything.**

---

## 2. On-premises vs cloud

| | On-premises | Cloud |
|---|---|---|
| Ownership | Company buys and owns servers | Company rents from a provider |
| Setup time | Weeks (approval, purchase, install) | Minutes |
| Cost type | CapEx (big upfront) | OpEx (monthly, pay as you go) |
| Capacity | Fixed | Scale up/down any time |
| Maintenance | Company handles power, cooling, repairs | Provider handles it |

**Shared responsibility model:** Microsoft secures the physical side (buildings, hardware, network). I secure what I put in the cloud: data, users, passwords, permissions and configuration.

---

## 3. Deployment models

| Model | Meaning | Example |
|---|---|---|
| **Public** | Shared provider infrastructure, each customer's data isolated | Azure, AWS, GCP |
| **Private** | Dedicated to one organisation | Some banks, government |
| **Hybrid** | On-premises + public cloud connected | Hospital keeps records on-prem, runs analytics in Azure |

Companies choose based on security, compliance, cost and control. Hybrid is very common.

---

## 4. Service models: who manages what?

| Model | I manage | Microsoft manages | Azure examples |
|---|---|---|---|
| **IaaS** | OS, runtime, data, app | Servers, storage, network, virtualisation | Azure Virtual Machines |
| **PaaS** | Data + app logic only | Infrastructure, OS, runtime | Azure SQL Database, Data Factory, ADLS, Databricks |
| **SaaS** | Nothing, just use it | Everything | Microsoft 365, Outlook, Zoom |

**Pizza analogy:** IaaS = rent a kitchen with an oven, PaaS = buy a ready base and add toppings, SaaS = order the full pizza.

IaaS → PaaS → SaaS: my work goes down, Microsoft's work goes up.

---

## 5. Microsoft Entra ID and tenant

- **Entra ID** = cloud identity and access management for **users**, **groups** and **apps**.
- Use **groups** (e.g. `Data-Engineers`) so access is given once to everyone in the group.
- **Authentication** = who are you? (login, password, OTP/MFA)
- **Authorization** = what are you allowed to do? (read, create, delete)
- **Least privilege** = give only the access needed for the job, nothing more.
- **Tenant** = an organisation's private space in Entra ID (its users, groups and apps). It has a unique Tenant ID and a default domain like `name.onmicrosoft.com`. Creating a free account creates a tenant automatically.

**Flow:** Authentication → Authorization → Resource

### Entra ID vs AWS IAM (my own comparison)
- Entra ID: the company-wide identity directory.
- AWS IAM: identities and permissions inside AWS (policies, roles).
- Both are default-deny and follow least privilege.

---

## 6. Subscription

- A **billing and management boundary**. Every resource belongs to exactly **one** subscription, and its cost is billed there.
- Holds: billing, access roles (Owner/Contributor/Reader), and limits (quotas).
- Companies keep separate subscriptions for **Dev, Test, Prod**.

> **Tenant = identity (who the people are). Subscription = billing (who pays).**
> One tenant can have many subscriptions.

### Common RBAC roles
| Role | Can do |
|---|---|
| **Owner** | Everything, including giving access to others |
| **Contributor** | Create, change, delete resources; cannot grant access |
| **Reader** | View only |

**RBAC formula:** Who (user/group/service principal/managed identity) + What (role) + Where (scope)

---

## 7. Management groups

- A container that organises **many subscriptions**, so policies and access are applied once to all of them.
- Example: a "Production" group with strict rules and a "Dev/Test" group with more freedom. A policy like "only India regions allowed" on Production applies to every subscription below it.
- They sit above subscriptions. The top one is the **Tenant Root Group**.

---

## 8. Resource groups

- A **logical container** (like a project folder) for related resources of one project and one environment.
- Example: `rg-retail-dev` holds the Data Factory, storage account and SQL database of the retail project's dev environment.
- Why use it: track cost per project, give a team access to only their folder, delete everything together.
- Rules to remember:
  - A resource lives in exactly **one** resource group (it can be moved).
  - It is logical, not a physical server, and it is **free**.
  - Its region only stores metadata; resources inside can be in other regions.
  - It **cannot be renamed**, so choose the name carefully.
- **Danger:** deleting a resource group deletes everything inside it. Production RGs are protected with a **Delete lock**.

---

## 9. The Azure hierarchy

```
Tenant (Entra ID)  →  Management Group  →  Subscription  →  Resource Group  →  Resources
   identity            organise + policy      billing/limits     project folder      actual services
```

**Inheritance:** access and policies flow **downwards**. Reader on a subscription means read access to every resource group and resource inside it. Access on one resource group covers only that folder.

---

## 10. Regions and naming standards

- **Region** = geographic area with Azure data centres (e.g. Central India, South India, West India, East US). Pick one close to users and data, and mind legal rules about where data may be stored.
- **Availability zone** = separate building inside a region with independent power and cooling.
- **Naming pattern:** `type-project-environment-region/name`

| Resource | Example |
|---|---|
| Resource group | `rg-retail-dev-centralindia` |
| Data Factory | `adf-retail-dev-yourname` |
| Storage account | `stretaildevyourname` (lowercase + numbers only, no hyphens, 3-24 chars, globally unique) |

- **Tags** = `key = value` labels (e.g. `owner = harish`, `env = dev`) for cost and ownership tracking.
- Always keep **DEV, TEST and PROD** separate.

---

## 11. Azure portal and free account

- Portal: `portal.azure.com`. Useful areas: search bar, Resource groups, Subscriptions, All services.
- Azure can also be managed with **Azure CLI**, **PowerShell** and code (for automation).
- Free account: **$200 credit for the first 30 days**, **12 months** of popular services within limits, and **always-free** services (55+) within limits. The card is for identity verification only, with no charge unless I upgrade to pay-as-you-go.

---

## 12. Cost management and budgets

- **Cost analysis:** charts of cost by resource group, service and day.
- **Budget:** planned monthly spend (course rule: **$25/month max**).
- **Actual alert:** email when real spend crosses 50% / 80% / 100%.
- **Forecast alert:** email when Azure predicts I'll cross the budget by month-end.

> **A budget only sends emails. It never stops or deletes anything.** Cost data updates a few times a day, so alerts can be late. Stop or delete lab resources the **same day**.

Path in portal: Cost Management → Budgets → + Add

---

## 13. Glossary

| Term | One line |
|---|---|
| On-premises | Company's own data centre |
| Region | Geographic area with Azure data centres |
| Availability zone | Separate building inside a region |
| VM | A computer rented in the cloud (IaaS) |
| Entra ID | Identity and access service (old name: Azure AD) |
| Tenant | Organisation's private space in Entra ID |
| Subscription | Billing and management boundary |
| Management group | Container for many subscriptions |
| Resource group | Logical folder for related resources |
| Resource | Any service I create (storage, ADF, SQL...) |
| RBAC | Role-based access control: role + who + scope |
| Azure Policy | Rules on what is allowed (e.g. allowed regions) |
| Tag | Key=value label for cost and ownership |
| Lock | Blocks delete (or changes) |
| Budget | Monthly spend plan with email alerts |

---

## 14. Interview questions (with short answers)

1. **What is cloud computing?** Renting computing services over the internet on demand and paying for usage.
2. **Public vs private vs hybrid cloud?** Shared provider infrastructure / dedicated to one organisation / on-prem and public cloud connected.
3. **IaaS vs PaaS vs SaaS?** Differ by how much I manage: VM (IaaS), Azure SQL/ADF/Databricks (PaaS), Microsoft 365 (SaaS).
4. **Is Azure SQL Database IaaS, PaaS or SaaS?** PaaS. Microsoft handles server, OS, patching and backups.
5. **Authentication vs authorization?** Who you are vs what you can do.
6. **Tenant vs subscription?** Identity boundary vs billing/management boundary. One tenant, many subscriptions.
7. **Why use resource groups?** Track cost, assign access, apply policy, manage lifecycle together.
8. **Can a resource be in two resource groups?** No, only one (it can be moved). Resources can be in a different region from their RG.
9. **Owner vs Contributor vs Reader?** Full control incl. access / change resources but not access / view only.
10. **Does a budget stop resources?** No, it only alerts.
11. **Why separate subscriptions for Dev, Test, Prod?** Isolates cost, access and limits so a Dev mistake cannot hit Prod.
12. **Explain the Azure hierarchy.** Tenant → management groups → subscriptions → resource groups → resources, with RBAC and policy inherited downwards.
13. **RBAC vs Azure Policy?** RBAC controls *who* can act. Policy controls *what configurations* are allowed, whoever acts.
14. **How to protect Prod from accidental deletion?** Delete lock on the RG, least-privilege roles (no Owner), separate Prod subscription, Azure Policy, deployments through Git/CI-CD.
15. **Which cloud model for a bank?** Usually hybrid to start: sensitive core systems on-prem/private, analytics in Azure. Depends on regulation, security, cost and control.
16. **Which service model do data engineers use mostly?** PaaS (ADF, ADLS Gen2, Azure SQL, Databricks), so the focus stays on pipelines, data quality, performance and cost.

---

## 15. Hands-on checklist

- [ ] Create a free Azure account
- [ ] Find my tenant and its default domain in Entra ID
- [ ] Find my subscription in the portal
- [ ] Create a resource group using the naming pattern
- [ ] Create a **$25/month budget** with 50/80/100% alerts
- [ ] Add tags (`owner`, `env`) to the resource group
- [ ] Add a Delete lock and then remove it

---

## 16. Doubts / to revise

-
-

## 17. Key takeaways

1. Cloud = rent, scale, pay for use.
2. IaaS → PaaS → SaaS: less work for me, more for Microsoft.
3. Tenant = identity, Subscription = billing, Resource group = project folder.
4. Access and policy **inherit downwards**.
5. Budgets only warn. **Delete lab resources the same day.**
