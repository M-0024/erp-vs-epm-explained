# 01. What is ERP?

## Definition
**ERP (Enterprise Resource Planning)** is software that runs a company's core day-to-day operations on **one shared database**. Finance, procurement, inventory, sales, manufacturing, HR and projects all post to the same place, so everyone works from a single version of the truth.

ERP is the company's **system of record**: if a transaction happened (an invoice was paid, a part was received, a salary was run), it lives in the ERP.

## A short history
| Era | Name | Focus |
|---|---|---|
| 1960s-70s | MRP (Material Requirements Planning) | Inventory and parts planning |
| 1980s | MRP II | Added capacity, shop floor, finance |
| 1990s | ERP | Whole enterprise on one system (SAP R/3, Oracle, Baan, PeopleSoft) |
| 2000s | ERP II / extended ERP | Added CRM, SCM, web access |
| 2010s-today | Cloud ERP | SaaS, subscription, continuous updates, embedded analytics and AI |

## Core modules
| Module | What it does | Typical examples |
|---|---|---|
| **Financial accounting** | General ledger, AP, AR, fixed assets, cash, close | Posting a vendor invoice, month-end close |
| **Controlling / management accounting** | Cost centers, profitability, internal allocation | Cost per department |
| **Procurement (P2P)** | Requisition, PO, goods receipt, invoice verification, payment | Buying raw materials |
| **Sales and distribution (O2C)** | Quote, order, delivery, billing, collections | Shipping to a customer |
| **Inventory and warehouse** | Stock levels, movements, valuation | Goods receipt |
| **Manufacturing** | BOM, routing, production orders, MRP | Making a finished product |
| **Human capital (HCM/HR)** | Employee records, payroll, time, talent | Running payroll |
| **Project management** | Budgets, time and expense, billing by project | Construction or consulting projects |
| **Supply chain** | Planning, logistics, transportation | Delivery routing |
| **Reporting and analytics** | Operational reports, dashboards | Aging reports, hold reports |

## The end-to-end processes ERP connects
- **Procure to Pay (P2P):** requisition → purchase order → goods receipt → invoice → payment
- **Order to Cash (O2C):** quote → sales order → delivery → invoice → cash receipt
- **Record to Report (R2R):** journals → subledger close → general ledger → financial statements
- **Hire to Retire (H2R):** recruit → onboard → pay → exit
- **Plan to Produce:** demand plan → production plan → manufacture → inventory

Each process crosses several modules. That cross-module integration is the main value of ERP.

## Deployment models
| Model | Description | Pros | Cons |
|---|---|---|---|
| **On-premise** | Installed on the company's own servers | Full control, deep customization | High upfront cost, slow upgrades |
| **Cloud / SaaS** | Vendor-hosted subscription | Faster to start, automatic updates | Less customization, ongoing fees |
| **Hybrid / two-tier** | Core ERP at HQ, lighter cloud ERP at subsidiaries | Balance of control and speed | Integration complexity |

## ERP tiers (industry convention)
Tiers are an informal market grouping, not an official standard. Boundaries blur.

| Tier | Typical customers | Examples |
|---|---|---|
| **Tier 1** | Large multinationals, complex global operations | SAP S/4HANA, Oracle Fusion Cloud ERP, Microsoft Dynamics 365 Finance and Supply Chain, Workday |
| **Tier 2** | Mid-size to large single-country or regional firms | Infor, Epicor, IFS, Sage X3, QAD, Oracle NetSuite |
| **Tier 3** | Small and growing businesses | Odoo, Acumatica, Business Central, Zoho, Sage Intacct (finance-first) |

## Benefits
- One source of truth and fewer spreadsheets
- Automated, auditable processes and controls
- Faster close and better visibility
- Standardized processes across countries and entities

## Risks and challenges
- Expensive and long implementations; failures usually come from poor change management and data quality, not just software
- Over-customization makes upgrades painful
- Dirty master data (vendors, materials, chart of accounts) breaks everything downstream
- User adoption and training are often under-budgeted

## Implementation approaches
| Approach | Meaning |
|---|---|
| **Big bang** | Everything goes live at once |
| **Phased** | Go live by module, region or entity |
| **Greenfield** | New system, redesign processes from scratch |
| **Brownfield** | Convert the existing system, keep customizations and history |
| **Bluefield** | Selective mix of both |

## Simple example: one invoice across the ERP
1. A vendor sends an invoice for goods already received.
2. AP posts it; the ERP does a 3-way match against the PO and goods receipt.
3. If it matches, it posts to the general ledger and creates a payable.
4. The payment run pays it on the due date.
5. The cost shows up in cost-center reports and, at month end, in the financial statements.

Next: [02. ERP by domain](02-erp-by-domain.md)
