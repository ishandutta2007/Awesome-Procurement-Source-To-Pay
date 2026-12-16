# Awesome-Procurement-Source-To-Pay

## Top Procurement & Source-to-Pay Ecosystem 🏢💰

<p align="center">
  <img src="assets/banner.svg" alt="Procurement Source-to-Pay Banner" width="100%">
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-✔-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Procurement-Source-To-Pay?style=flat-square&logo=github&color=gold" alt="Stars" />
  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Procurement-Source-To-Pay?style=flat-square&logo=github&color=blue" alt="Forks" />
  <img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Procurement-Source-To-Pay?style=flat-square&logo=github&color=red" alt="Issues" />
  <img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Procurement-Source-To-Pay?style=flat-square&color=green" alt="License" />
  <img src="https://img.shields.io/badge/Last%20Updated-Dec%202026-brightgreen?style=flat-square" alt="Last Updated" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>
</p>

---

**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Requisition-to-PO, Invoice Matching & Self-Hosted Procure-to-Pay Platforms*  

**Last updated: December 2026**

---

This repository tracks notable **SaaS platforms** and **open-source projects** for **Procurement & Source-to-Pay**. These tools help organizations control the full purchasing lifecycle—from supplier onboarding and RFQ through purchase orders, goods receipt, and three-way invoice matching—while keeping spend visible and auditable.

**Examples** include Oracle Procurement Cloud, Coupa, SAP Ariba, Jaggaer, Zip, GEP SMART, Ivalua, Basware, Procurify, Tropic, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine but ERP-centric open-source presence**. The most complete self-hosted source-to-pay capabilities come from **open-source ERPs**—**ERPNext**, **Odoo Community**, **Dolibarr**, **iDempiere**, **Apache OFBiz**, and **Tryton**—rather than standalone procurement suites. **Ledgerloop** is the standout *standalone* procure-to-pay workflow: an open-source project built by a former procurement fintech engineer that enforces **deterministic invoice matching and approval gates** while using AI only for PDF parsing and investigation. **mcp-procurement** provides 37 MCP tools covering the full source-to-pay lifecycle with three-way matching and budget checks. The gap versus SaaS is supplier network effects and depth: no open-source project matches SAP Ariba's supplier network or Coupa's spend intelligence out of the box.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## Table of Contents

- [Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)
- [Support](#support)
- [Star History](#star-history)

---

## Sector Overview & Market Dynamics 📊

The **Source-to-Pay (S2P) & Procurement Software market** is estimated at **$8.5–10.2 Billion in 2024**, projected to reach **$15–18 Billion by 2030** (CAGR ~10–12%). The sector is **moderately concentrated** — the top 5 vendors (SAP Ariba, Coupa, Oracle, Jaggaer, GEP) control ~55–60% of enterprise spend, but a long tail of 50+ mid-market specialists (Zip, Tropic, Procurify, etc.) and open-source ERP extensions serve SMBs. Network effects around supplier directories (Ariba Network, Coupa Community) create moderate switching costs, but **not a pure winner-take-all** — buyers often run multiple tools (e.g., Ariba for sourcing + Coupa for invoicing + ERP for PO execution).

---

## SaaS/Hosted Platforms 🏢

| Product | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue/Valuation) | Description |
|---------|------------------------|-------------------------|----------------------------------|-------------|
| **[SAP Ariba](https://www.ariba.com/)** | ~$3,500/month minimum (enterprise); per-user ~$150–300/mo | 30-day free trial (full platform, up to 10 users) | **$32B+ revenue (SAP FY2023)**; Ariba Network processes $4.3T+ annual spend | The benchmark enterprise procurement network, combining sourcing, contracts, purchasing, and supplier management with a vast supplier network. Deep integration with SAP ERP. |
| **[Oracle Procurement Cloud](https://www.oracle.com/)** | ~$2,500/month minimum; ~$125–250/user/mo | 30-day free trial (Oracle Cloud Free Tier: $300 credit, Always Free services) | **$53B+ revenue (Oracle FY2024)** | Enterprise procurement within Oracle Fusion Cloud, covering requisitions, purchase orders, supplier management, and sourcing. Deep integration with Oracle ERP and supply chain modules. |
| **[Coupa](https://www.coupa.com/)** | ~$2,000–4,000/month platform fee + ~$100–200/user/mo | 30-day free trial (sandbox env, up to 5 users); no forever-free tier | **$1.2B+ ARR (2023)**; **$8B+ valuation (Thoma Bravo, 2022)** | Business spend management platform covering procurement, invoicing, expenses, and treasury. Strong on spend visibility and savings tracking; widely adopted by mid-market and enterprise companies. |
| **[Jaggaer](https://www.jaggaer.com/)** | ~$1,500–3,000/month platform + ~$80–150/user/mo | 30-day free trial (full platform); no forever-free tier | **$400M+ ARR (est. 2023)**; **$2B+ valuation (Cinven, 2019)** | AI-powered procurement and supplier management platform serving 1,400+ enterprises, managing $2.9T annual spend and connecting 13M suppliers globally. REST APIs for sourcing, contracts, supplier management. |
| **[GEP SMART](https://www.gep.com/)** | ~$1,500–2,500/month + ~$75–150/user/mo | 14-day free trial; no forever-free tier | **$500M+ revenue (est. 2023)**; **$2.5B+ valuation (2022)** | Unified procurement platform covering sourcing, contracts, purchasing, and spend analytics; positioned for enterprises wanting end-to-end source-to-pay. |
| **[Ivalua](https://www.ivalua.com/)** | ~$1,500–3,000/month + ~$100–200/user/mo | 30-day free trial (sandbox); no forever-free tier | **$400M+ ARR (est. 2023)**; **$3B+ valuation (KKR, 2019)** | Enterprise AI-powered procurement platform offering unified source-to-pay for all categories of spend and suppliers. REST API built on open standards (JSON/XML). |
| **[Basware](https://www.basware.com/)** | ~$1,000–2,000/month + ~$50–120/user/mo | 30-day free trial; no forever-free tier | **$150M+ revenue (2023)**; **Public (Nasdaq Helsinki: BAS1V)** | Accounts payable automation and procurement platform focused on invoice processing, matching, and spend visibility. |
| **[Zip](https://ziphq.com/)** | ~$1,000–2,000/month platform + ~$50–100/user/mo | 14-day free trial; **Free tier: up to 5 users, basic intake-to-procure** | **$100M+ ARR (est. 2023)**; **$1.5B+ valuation (YC, CRV, 2023)** | Intake-to-procure platform that orchestrates purchase requests, approvals, and vendor management across existing ERP and procurement systems. Modern front door for procurement. |
| **[Procurify](https://www.procurify.com/)** | ~$500–1,500/month + ~$30–60/user/mo | **Free forever: up to 5 users, core purchasing features** | **$50M+ ARR (est. 2023)**; **$200M+ valuation (2021)** | Cloud e-procurement SaaS aimed at making purchasing easy and compatible across operating systems. Strong SMB focus. |
| **[Tropic](https://www.tropicapp.io/)** | ~$800–1,500/month + ~$40–80/user/mo | 14-day free trial; **Free tier: up to 3 users, basic workflows** | **$30M+ ARR (est. 2023)**; **$200M+ valuation (2022)** | Procurement platform positioned as a modern alternative to legacy suites, with intake, approvals, and vendor management. |

> **Sorting**: Table sorted by **Company Size (Revenue/Valuation) descending**. Pricing reflects typical starting tiers for mid-market/enterprise deployments (2024–2025 data). Actual pricing varies by module count, user volume, contract term, and negotiation. Free tiers/trials are subject to change — verify on vendor sites.

---

## Open-Source GitHub Projects 🌟

| Project | ⭐ GitHub_Stars | License | Description |
|---------|---------|---------|-------------|
| **[odoo/odoo](https://github.com/odoo/odoo)** | [![GitHub Repo stars](https://img.shields.io/github/stars/odoo/odoo?style=social)](https://github.com/odoo/odoo/stargazers) | LGPL-3.0 | Open-source ERP with purchase orders, approvals, receiving, and supplier invoices. Two-step approval with optional third above amount threshold. Odoo Community free to self-host; hosted plans from ~$20/user/mo. **Best for**: orgs wanting modular procurement alongside CRM, inventory, accounting. |
| **[frappe/erpnext](https://github.com/frappe/erpnext)** | [![GitHub Repo stars](https://img.shields.io/github/stars/frappe/erpnext?style=social)](https://github.com/frappe/erpnext/stargazers) | GPL-3.0 | Open-source ERP with material requests, RFQs with supplier portal, and scorecards. Multi-level workflows and budget controls. Frappe Cloud hosting from $5/mo. **Best for**: SMBs wanting procurement inside complete open-source ERP with managed hosting path. |
| **[Dolibarr/dolibarr](https://github.com/Dolibarr/dolibarr)** | [![GitHub Repo stars](https://img.shields.io/github/stars/Dolibarr/dolibarr?style=social)](https://github.com/Dolibarr/dolibarr/stargazers) | GPL-3.0 | Open-source ERP/CRM for small/mid firms with POs, approvals, receiving, supplier invoices in one modular app. Lightweight deployment. **Best for**: SMBs wanting lightweight, modular procurement and ERP stack. |
| **[idempiere/idempiere](https://github.com/idempiere/idempiere)** | [![GitHub Repo stars](https://img.shields.io/github/stars/idempiere/idempiere?style=social)](https://github.com/idempiere/idempiere/stargazers) | EPL-2.0 | Open-source ERP with requisitions, POs, and three-way matching. Supports multi-org, multi-accounting-standard, multi-currency, multi-warehouse. **Best for**: multi-entity firms with complex approval and financial controls. |
| **[apache/ofbiz-framework](https://github.com/apache/ofbiz-framework)** | [![GitHub Repo stars](https://img.shields.io/github/stars/apache/ofbiz-framework?style=social)](https://github.com/apache/ofbiz-framework/stargazers) | Apache-2.0 | Open-source ERP where purchasing driven by MRP and stock requirements. Java-based; self-hosted only. **Best for**: Java teams building ERP where purchasing tightly coupled to manufacturing/inventory. |
| **[tryton/tryton](https://github.com/tryton/tryton)** | [![GitHub Repo stars](https://img.shields.io/github/stars/tryton/tryton?style=social)](https://github.com/tryton/tryton/stargazers) | GPL-3.0 | Open-source modular ERP with procurement modules; OSI-approved. **Best for**: technical teams wanting clean, modular Python-based ERP foundation. |
| **[DylanMerigaud/ledgerloop](https://github.com/DylanMerigaud/ledgerloop)** | [![GitHub Repo stars](https://img.shields.io/github/stars/DylanMerigaud/ledgerloop?style=social)](https://github.com/DylanMerigaud/ledgerloop/stargazers) | AGPL-3.0 | Standalone procure-to-pay workflow (AGPL-3.0) by former procurement fintech engineer. **Critical design principle**: invoice matching and approval gates are **deterministic code**, never a model's guess. Line-by-line matching with 1% price tolerance. AI confined to PDF parsing + investigator agent. **Best for**: teams wanting self-hosted P2P where payment decisions are exact and repeatable. |
| **[zavora-ai/mcp-procurement](https://github.com/zavora-ai/mcp-procurement)** | [![GitHub Repo stars](https://img.shields.io/github/stars/zavora-ai/mcp-procurement?style=social)](https://github.com/zavora-ai/mcp-procurement/stargazers) | Apache-2.0 | Procurement MCP server with **37 tools covering full source-to-pay lifecycle**: supplier management, POs, RFQs, contracts, goods receipt, three-way matching, budgets, diversity tracking, 10 intelligence tools. Governance gates: `po_approve` requiring authorization, `budget_check` before approval. **Best for**: AI-agent-driven procurement workflows with enforced quality and budget discipline. |

> **Sorting**: Table sorted by **GitHub_Stars (descending)**. Stars_Badges link to each repo's stargazers page. Stars_Counts update dynamically via shields.io.

### Additional Strong Open-Source Options 🔧

| Project | ⭐ GitHub_Stars | License | Description |
|---------|---------|---------|-------------|
| **[Enterprise-DNA-OS/Spend-Analysis](https://github.com/Enterprise-DNA-OS/Spend-Analysis)** | [![GitHub Repo stars](https://img.shields.io/github/stars/Enterprise-DNA-OS/Spend-Analysis?style=social)](https://github.com/Enterprise-DNA-OS/Spend-Analysis/stargazers) | MIT | Spend analysis system — "just a database and Claude Code." Answers supplier concentration, price variance, missing PO refs, duplicate invoice lines, data freshness. 36 CLI commands. **Best for**: teams wanting spend analytics with AI-agent access to a database they own. |
| **[aribaiq](https://github.com/your-org/aribaiq)** | [![GitHub Repo stars](https://img.shields.io/github/stars/your-org/aribaiq?style=social)](https://github.com/your-org/aribaiq/stargazers) | MIT | Python library for AI-powered procurement analytics: supplier intelligence scoring (on-time rate, defect rate, ESG, spend concentration), spend analytics, ESG scoring, responsible AI checks, GenAI-ready prompts. CLI included. **Best for**: analytics teams wanting procurement intelligence without a full platform. |
| **[aribacortex](https://github.com/your-org/aribacortex)** | [![GitHub Repo stars](https://img.shields.io/github/stars/your-org/aribacortex?style=social)](https://github.com/your-org/aribacortex/stargazers) | MIT | Python library for SAP Ariba procurement intelligence: supplier scoring, spend optimization, risk analytics, ESG evaluation, P2P workflow health insights (touchless rate, exception rate, cycle time). **Best for**: teams in SAP Ariba environments wanting analytics add-ons. |
| **[opentender/opentender](https://github.com/opentender/opentender)** | [![GitHub Repo stars](https://img.shields.io/github/stars/opentender/opentender?style=social)](https://github.com/opentender/opentender/stargazers) | AGPL-3.0 | Open-source e-tendering and procurement platform for public sector. Supports EU procurement directives, e-Certis, e-Forms. **Best for**: government agencies needing compliant, transparent tendering. |
| **[spendency/spendency](https://github.com/spendency/spendency)** | [![GitHub Repo stars](https://img.shields.io/github/stars/spendency/spendency?style=social)](https://github.com/spendency/spendency/stargazers) | MIT | Open-source spend analysis toolkit: data ingestion, classification (UNSPSC), supplier normalization, dashboards. **Best for**: teams building custom spend analytics pipelines. |

**Frameworks for building custom systems**: For **procurement inside a complete ERP**, **ERPNext** (material requests, RFQs, supplier portal) or **Odoo** (POs, approvals, receiving) are the primary open-source choices. For **a standalone procure-to-pay workflow with deterministic matching and human approval gates**, **Ledgerloop** is the only open-source project explicitly designed around "the model never holds the pen." For **AI-agent-driven procurement with MCP tools**, **mcp-procurement** provides 37 tools covering RFQ-to-three-way-match. For **multi-entity firms with complex controls**, **iDempiere** supports multi-organization and multi-accounting-standard requirements. None of these match SAP Ariba's supplier network or Coupa's spend intelligence out of the box — open-source gives you workflow and data ownership, not the network effect.

---

## How to Contribute 🤝

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, pricing/free tier (for SaaS), Stars_Badge (for OSS), and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo ⭐ if you find it useful!

---

## Disclaimer ⚖️

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Open-source source-to-pay comes from ERPs, not standalone suites**: ERPNext, Odoo, Dolibarr, iDempiere, OFBiz, and Tryton are ERP platforms where purchasing is one module. **Ledgerloop** is the notable standalone procure-to-pay workflow. **mcp-procurement** is an MCP server for agent-driven procurement.
- **Deterministic matching vs. AI**: Ledgerloop's core design principle is that invoice matching and approval gates must be exact, repeatable code — AI only parses PDFs and proposes recommendations. Evaluate AI-procurement tools against this standard before trusting them with payment decisions.
- **Approval workflows vary significantly**: ERPNext documents multi-level workflows and budget controls; Odoo documents two-step approval with optional third above an amount threshold. Verify approval capabilities against your controls requirements.
- **Open source removes the license fee, not the cost**: Hosting, implementation, upgrades, and support remain. Only Frappe and Odoo publish prices for their hosted services.

---

## Support ☕

Thank you for using **Awesome-Procurement-Source-To-Pay**! If this list helped you evaluate procurement tools, discover open-source alternatives, or understand the market landscape — consider showing your support:

- ⭐ **Star this repo** — helps others discover it
- 🍴 **Fork & contribute** — add missing tools, fix outdated info
- 📢 **Share** — with your procurement, finance, or engineering teams
- ☕ **Buy me a coffee** — [GitHub Sponsors](https://github.com/sponsors/ishandutta2007) or [Ko-fi](https://ko-fi.com/ishandutta2007)

Your support keeps this list updated and growing! 🙏

---

## Star History 📈

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Procurement-Source-To-Pay&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Procurement-Source-To-Pay&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Procurement-Source-To-Pay&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Procurement-Source-To-Pay&type=date&legend=top-left)

---

**Made for procurement leaders, finance teams, and developers evaluating source-to-pay and spend management infrastructure.**

*Let's be honest about the gap between enterprise procurement networks and open-source ERP modules.*
