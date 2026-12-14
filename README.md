# Awesome-Procurement-Source-To-Pay

# Top Procurement & Source-to-Pay Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Requisition-to-PO, Invoice Matching & Self-Hosted Procure-to-Pay Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Procurement & Source-to-Pay**. These tools help organizations control the full purchasing lifecycle—from supplier onboarding and RFQ through purchase orders, goods receipt, and three-way invoice matching—while keeping spend visible and auditable.

**Examples** include Oracle Procurement Cloud, Coupa, SAP Ariba, Jaggaer, Zip, GEP SMART, Ivalua, Basware, Procurify, Tropic, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine but ERP-centric open-source presence**. The most complete self-hosted source-to-pay capabilities come from **open-source ERPs**—**ERPNext**, **Odoo Community**, **Dolibarr**, **iDempiere**, **Apache OFBiz**, and **Tryton**—rather than standalone procurement suites . **Ledgerloop** is the standout *standalone* procure-to-pay workflow: an open-source project built by a former procurement fintech engineer that enforces **deterministic invoice matching and approval gates** while using AI only for PDF parsing and investigation . **mcp-procurement** provides 37 MCP tools covering the full source-to-pay lifecycle with three-way matching and budget checks . The gap versus SaaS is supplier network effects and depth: no open-source project matches SAP Ariba's supplier network or Coupa's spend intelligence out of the box.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Procurement Cloud](https://www.oracle.com/)**  
  Enterprise procurement within Oracle Fusion Cloud, covering requisitions, purchase orders, supplier management, and sourcing. Deep integration with Oracle ERP and supply chain modules.

- **[Coupa](https://www.coupa.com/)**  
  Business spend management platform covering procurement, invoicing, expenses, and treasury. Strong on spend visibility and savings tracking; widely adopted by mid-market and enterprise companies.

- **[SAP Ariba](https://www.ariba.com/)**  
  The benchmark enterprise procurement network, combining sourcing, contracts, purchasing, and supplier management with a vast supplier network. Deep integration with SAP ERP.

- **[Jaggaer](https://www.jaggaer.com/)**  
  AI-powered procurement and supplier management platform serving 1,400+ enterprises, managing $2.9 trillion in annual spend and connecting 13 million suppliers globally. Exposes REST APIs for sourcing, contracts, and supplier management.

- **[Zip](https://ziphq.com/)**  
  Intake-to-procure platform that orchestrates purchase requests, approvals, and vendor management across existing ERP and procurement systems. Positioned as a modern front door for procurement.

- **[GEP SMART](https://www.gep.com/)**  
  Unified procurement platform covering sourcing, contracts, purchasing, and spend analytics; positioned for enterprises wanting end-to-end source-to-pay.

- **[Ivalua](https://www.ivalua.com/)**  
  Enterprise AI-powered procurement platform offering unified source-to-pay for all categories of spend and suppliers. Exposes a REST API built on open standards supporting JSON and XML.

- **[Basware](https://www.basware.com/)**  
  Accounts payable automation and procurement platform focused on invoice processing, matching, and spend visibility.

- **[Procurify](https://www.procurify.com/)**  
  Cloud e-procurement software-as-a-service aimed at making purchasing easy and compatible across operating systems.

- **[Tropic](https://www.tropicapp.io/)**  
  Procurement platform positioned as a modern alternative to legacy suites, with intake, approvals, and vendor management.

## Open-Source GitHub Projects

- **[Ledgerloop](https://github.com/DylanMerigaud/ledgerloop)**  
  Open-source procure-to-pay workflow (AGPL-3.0) built by a former procurement fintech engineer. **Critical design principle**: invoice matching and approval gates are **deterministic code**, never a model's guess. Matching compares quantities and unit prices line-by-line against PO and goods receipt with a 1% price tolerance, returning clean/exception/duplicate verdicts . The approval engine walks a graph of gates; a bill posts only when every active gate has human approval. AI is confined to reading vendor PDFs into structured invoices and an "investigator" agent that proposes recommendations—never holds the pen on outcomes. **Best for**: teams wanting a self-hosted procure-to-pay workflow where payment decisions are exact and repeatable.

- **[mcp-procurement (zavora-ai)](https://github.com/zavora-ai/mcp-procurement)**  
  Procurement MCP server (Apache-2.0) with **37 tools covering the full source-to-pay lifecycle**: supplier management, purchase orders, RFQs, contracts, goods receipt, three-way matching, budgets, diversity tracking, and 10 intelligence tools . Governance gates include `po_approve` requiring authorization and `budget_check` before approval. Three-way match compares PO vs receipt vs invoice and flags discrepancies. **Best for**: AI-agent-driven procurement workflows with enforced quality and budget discipline.

- **[ERPNext Procurement](https://github.com/frappe/erpnext)**  
  Open-source ERP (GPL-3.0) with **material requests, RFQs with a supplier portal, and scorecards** in one system . Multi-level workflows and budget controls are documented. Frappe Cloud hosting from $5/month. **Best for**: SMBs wanting procurement inside a complete open-source ERP with a path to managed hosting.

- **[Odoo Purchase](https://github.com/odoo/odoo)**  
  Open-source ERP (LGPL-3.0) with purchase orders, approvals, receiving, and supplier invoices. Two-step approval with optional third above an amount threshold . Odoo Community is free to self-host; hosted plans start around $20/user/month. **Best for**: organizations wanting modular procurement alongside CRM, inventory, and accounting.

- **[Dolibarr ERP & CRM](https://github.com/Dolibarr/dolibarr)**  
  Open-source ERP/CRM (GPL-3.0) for small and mid-sized firms wanting POs, approvals, receiving, and supplier invoices in one modular app . Lightweight deployment reduces training and implementation effort for small companies. **Best for**: SMBs wanting a lightweight, modular procurement and ERP stack.

- **[iDempiere](https://github.com/idempiere/idempiere)**  
  Open-source ERP (EPL) with requisitions, purchase orders, and three-way matching. Supports multi-organization, multi-accounting-standard, multi-currency, and multi-warehouse environments . Purchasing is documented mainly in wiki and source code. **Best for**: multi-entity firms with complex approval and financial controls.

- **[Apache OFBiz](https://github.com/apache/ofbiz-framework)**  
  Open-source ERP (Apache-2.0) where purchasing is driven by MRP and stock requirements . Java-based; self-hosted only. **Best for**: Java teams and integrators building ERP where purchasing is tightly coupled to manufacturing and inventory.

- **[Tryton](https://github.com/tryton/tryton)**  
  Open-source modular ERP (GPL-3.0) with procurement modules; listed among OSI-approved procurement options . **Best for**: technical teams wanting a clean, modular Python-based ERP foundation.

### Additional Strong Open-Source Options

- **aribaiq** — MIT-licensed Python library for AI-powered procurement analytics: supplier intelligence scoring (on-time rate, defect rate, ESG, spend concentration), spend analytics, ESG scoring, responsible AI checks, and GenAI-ready prompts. CLI included . **Best for**: analytics teams wanting procurement intelligence without a full platform.
- **aribacortex** — MIT-licensed Python library for SAP Ariba procurement intelligence: supplier scoring, spend optimization, risk analytics, ESG evaluation, and P2P workflow health insights (touchless rate, exception rate, cycle time) . **Best for**: teams in SAP Ariba environments wanting analytics add-ons.
- **Enterprise-DNA-OS Spend Analysis** — MIT-licensed spend analysis system that is "just a database and Claude Code." Answers supplier concentration, price variance, missing PO references, duplicate invoice lines, and data freshness questions with traceable numbers. 36 CLI commands . **Best for**: teams wanting spend analytics with AI-agent access to a database they own.

**Frameworks for building custom systems**: For **procurement inside a complete ERP**, **ERPNext** (material requests, RFQs, supplier portal) or **Odoo** (POs, approvals, receiving) are the primary open-source choices . For **a standalone procure-to-pay workflow with deterministic matching and human approval gates**, **Ledgerloop** is the only open-source project explicitly designed around "the model never holds the pen" . For **AI-agent-driven procurement with MCP tools**, **mcp-procurement** provides 37 tools covering RFQ-to-three-way-match . For **multi-entity firms with complex controls**, **iDempiere** supports multi-organization and multi-accounting-standard requirements . None of these match SAP Ariba's supplier network or Coupa's spend intelligence out of the box—open-source gives you workflow and data ownership, not the network effect.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Open-source source-to-pay comes from ERPs, not standalone suites**: ERPNext, Odoo, Dolibarr, iDempiere, OFBiz, and Tryton are ERP platforms where purchasing is one module . **Ledgerloop** is the notable standalone procure-to-pay workflow . **mcp-procurement** is an MCP server for agent-driven procurement .
- **Deterministic matching vs. AI**: Ledgerloop's core design principle is that invoice matching and approval gates must be exact, repeatable code—AI only parses PDFs and proposes recommendations . Evaluate AI-procurement tools against this standard before trusting them with payment decisions.
- **Approval workflows vary significantly**: ERPNext documents multi-level workflows and budget controls; Odoo documents two-step approval with optional third above an amount threshold . Verify approval capabilities against your controls requirements.
- **Open source removes the license fee, not the cost**: Hosting, implementation, upgrades, and support remain. Only Frappe and Odoo publish prices for their hosted services .

---

**Made for procurement leaders, finance teams, and developers evaluating source-to-pay and spend management infrastructure.**  
Let's be honest about the gap between enterprise procurement networks and open-source ERP modules.
