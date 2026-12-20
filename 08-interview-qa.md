# 08. Interview Q&A: ERP and EPM

## Basics

**1. What is ERP?**
Software that integrates core business processes (finance, procurement, inventory, sales, HR, manufacturing) on a single database, acting as the company's system of record.

**2. What is EPM?**
Software and processes for planning, budgeting, forecasting, consolidation and performance reporting. It looks forward, using actuals from the ERP as its starting point.

**3. What is the difference between ERP and EPM in one line?**
ERP records what happened; EPM plans what should happen next.

**4. Can EPM replace ERP?**
No. EPM does not process transactions such as invoices, receipts or payroll.

**5. Do you always need both?**
No. Small businesses can run on ERP plus spreadsheets. Companies with many entities, frequent reforecasting or complex consolidation benefit from EPM.

## ERP

**6. Name the main ERP modules.**
Financials (GL, AP, AR, assets), procurement, inventory and warehouse, sales and distribution, manufacturing, HR and payroll, project management, supply chain, reporting.

**7. What is Procure to Pay?**
The process from purchase requisition and PO to goods receipt, invoice, three-way match and payment.

**8. What is a three-way match?**
Matching the purchase order, goods receipt and supplier invoice before approving payment.

**9. Explain ERP tiers.**
An informal grouping: Tier 1 for large global enterprises (SAP, Oracle, Dynamics, Workday), Tier 2 for mid-size firms (Infor, Epicor, IFS, NetSuite), Tier 3 for small businesses (Odoo, Acumatica, Business Central).

**10. On-premise vs cloud ERP?**
On-premise is hosted and controlled by the company, with deep customization but heavy upfront cost. Cloud is vendor-hosted, subscription-based, with faster deployment and automatic updates but less customization.

**11. What is SAP ECC to S/4HANA migration?**
Moving from SAP's older ERP (ECC) to S/4HANA. Approaches include greenfield (new build), brownfield (convert existing system) and bluefield (selective). ECC mainstream maintenance is scheduled to end in 2027, so many companies are migrating.

**12. What is master data and why does it matter?**
Core reference data such as vendors, customers, materials and the chart of accounts. Bad master data causes errors in every downstream transaction and report.

**13. Why do ERP projects fail?**
Weak change management, poor data quality, unclear scope, too much customization, insufficient testing and training, and lack of executive sponsorship.

**14. What is a chart of accounts?**
The structured list of general ledger accounts used to record and report financial transactions.

## EPM

**15. What are the main types of EPM?**
Budgeting and forecasting, consolidation and close, reporting and disclosure, profitability and cost management, workforce planning, scenario modeling, supply chain and sales planning, reconciliation, tax and ESG reporting, and connected planning (xP&A).

**16. What is driver-based planning?**
Building plans from underlying business drivers (volume, price, headcount) so changing a driver updates the whole plan automatically.

**17. What is a rolling forecast?**
A forecast that is continuously extended (for example, always looking 12 months ahead) rather than set once a year.

**18. What is financial consolidation?**
Combining the results of multiple legal entities into group financials, including intercompany eliminations, currency translation and minority interests.

**19. What is variance analysis?**
Comparing actual results to budget or forecast and explaining the differences.

**20. What is xP&A or connected planning?**
Extending planning beyond finance so sales, HR, supply chain and operations plans share one model and data.

**21. Why do companies move from Excel to EPM?**
Version-control issues, formula errors, no audit trail, slow consolidation, limited collaboration and weak scenario modeling.

## Comparison and landscape

**22. How does data flow between ERP and EPM?**
Actuals load from ERP into EPM; approved plans and budgets flow back to ERP. Integration is via connectors, APIs, scheduled loads or a data warehouse.

**23. ERP vs BI vs EPM?**
ERP records transactions, BI reports and visualizes data, EPM plans and consolidates.

**24. Is Bloomberg an ERP?**
No. It is a market data and trading terminal. Likewise Kyriba (treasury), BlackLine (reconciliation), Snowflake (data platform) and Power BI (BI) are not ERPs.

**25. Name some top ERPs and EPMs.**
ERPs: SAP S/4HANA, Oracle Fusion, NetSuite, Dynamics 365, Workday, Infor, Epicor, Sage Intacct, IFS, Odoo/Acumatica. EPMs: Oracle EPM, SAP Analytics Cloud and Group Reporting, Anaplan, OneStream, Workday Adaptive Planning, CCH Tagetik, IBM Planning Analytics, Board, Planful, Vena and others.

## Scenario questions

**26. A month-end close is taking 10 days. How can ERP and EPM help?**
Standardize and automate journals and reconciliations in the ERP, add close-management and reconciliation tools, automate consolidation and intercompany matching in EPM, and clean up master data causing manual rework.

**27. Actuals in the EPM do not match the ERP trial balance. What do you check?**
Period and entity filters, account mapping between ERP and EPM, currency conversion, unposted or reversed entries, timing of the data load, and manual adjustments made in only one system.

**28. How would you decide whether a company needs EPM?**
Look at the number of entities, forecasting frequency, spreadsheet risk, consolidation effort, and how long budgeting and close cycles take.

**29. Management wants a "single source of truth." How do ERP and EPM contribute?**
ERP is the source of truth for transactions; EPM is the source of truth for plans, forecasts and consolidated results; both share governed master data and mapped hierarchies.

**30. What trends matter for ERP and EPM in 2027?**
Cloud migration (including SAP ECC end of mainstream maintenance), AI assistants and predictive forecasting, connected planning, continuous close, and tighter ERP-EPM integration.

Next: [09. Glossary](09-glossary.md)
