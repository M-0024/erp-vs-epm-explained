# 07. Tools Often Mistaken for ERPs

Some well-known finance and data tools are **not** ERPs. They are specialist systems that **connect to** an ERP.

| Tool | What it actually is | How it relates to ERP |
|---|---|---|
| **Bloomberg** | Market data, news and trading terminal | Prices and market data feed treasury, valuation and risk decisions; it does not run accounting |
| **Murex** | Capital markets trading and risk platform | Posts trade accounting results to the ERP general ledger |
| **Adenza** | Risk and regulatory software for capital markets and banks | Works alongside bank core systems and finance |
| **Kyriba** | Treasury management | Pulls bank and ERP data to manage cash and liquidity |
| **BlackLine** | Account reconciliation and financial close | Pulls ledger data from the ERP to reconcile and track close tasks |
| **Snowflake** | Cloud data platform | Stores ERP data for analytics at scale |
| **Databricks** | Data and AI platform | Processes and models data from many systems including ERP |
| **Power BI / Tableau / Cognos** | Business intelligence and reporting | Visualizes ERP and EPM data |
| **Salesforce** | CRM (customer relationship management) | Shares customer and order data with the ERP |
| **ServiceNow** | IT and workflow management | Handles service requests and workflows around business systems |
| **SAP Ariba / Coupa** | Procurement and spend management | Layers on top of ERP for sourcing and purchasing |
| **Core banking (Temenos, Finastra, Finacle)** | Runs bank accounts, loans, payments | Separate from the bank's own ERP for corporate finance and HR |
| **EHR (Epic, Oracle Health)** | Clinical patient records | Separate from the hospital's finance and supply chain ERP |

## A simple rule
Ask: **"Does it process the company's own transactions end to end (finance, purchasing, inventory, HR) on a shared database?"**
- Yes: probably an ERP.
- No, it specializes in one function or sits on top of the ERP: a specialist or adjacent system.

## Why it matters
Mixing these up in interviews or LinkedIn posts is a common red flag. Knowing the difference shows you understand the **application landscape** around an ERP, which is exactly what finance transformation roles require.

Next: [08. Interview Q&A](08-interview-qa.md)
