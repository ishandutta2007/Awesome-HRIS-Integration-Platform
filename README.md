![Awesome HRIS Integration Platform](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome-HRIS-Integration-Platform

## 🌐 Top HRIS Integration Platform Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Unified HRIS APIs, Employee Directory & Org-Chart Sync, SCIM User Lifecycle Provisioning, Payroll/Benefits Data Pipelines & Enterprise iPaaS*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **HRIS Integration Platforms**. These systems connect core Human Resource Information Systems (Workday, BambooHR, ADP, Rippling, Gusto, HiBob, SAP SuccessFactors, Frappe HR, Odoo) with downstream IT identity providers, payroll engines, benefits carriers, ATS recruiting tools, and internal apps—providing unified REST/GraphQL employee schemas, real-time webhook event sync, SCIM 2.0 user provisioning, and automated onboarding/offboarding workflows.



**Examples** include ADP Integrations (ADP Marketplace), Workato, Tray.io (Tray.ai), Merge, Finch, Kombo, Boomi, MuleSoft (Salesforce), Celigo, and Zapier (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for open-source Unified API & embedded integration platforms (`Panora`, `Nango`, `Truto-style open connectors`), self-hosted visual iPaaS & workflow engines (`n8n`, `Activepieces`, `Windmill`, `Apache Camel`, `Kestra`), SCIM 2.0 / Identity lifecycle sync engines (`Authentik`, `Keycloak`, `MidPoint`, `Apache Syncope`), and ELT HR data connectors (`Airbyte`, `dlt`, `Meltano`) — ideal for HR-tech builders, IT automation engineers, SaaS integration architects, and open-source contributors.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The global HRIS and enterprise integration (iPaaS / Unified API) market is estimated at **$15B–$25B+** and continues to grow rapidly as organizations connect core HR systems with payroll, identity (SCIM), benefits, and AI-driven workflows. The sector is **moderately fragmented**: enterprise iPaaS giants (MuleSoft, Boomi, Workato) and legacy HCM ecosystems (ADP) hold significant share at the high end, while specialized Unified APIs (Merge, Finch, Kombo) and open-source orchestrators (n8n, Airbyte, Panora, Nango) compete aggressively for developer-first and mid-market adoption.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[MuleSoft Anypoint Platform (Salesforce)](https://mulesoft.com)** | Enterprise API-led connectivity and integration platform linking SAP SuccessFactors, Workday, and ServiceNow with reusable HR data graphs and enterprise security policies. | $2,000/month (billed annually, backed by Mule Credits) | 30-day free trial with full Anypoint Platform access (no credit card required) | ~$124B market cap (~$41.5B–$46B annual revenue, Salesforce) |
| **[ADP Integrations (ADP Marketplace & API Central)](https://adp.com)** | Enterprise HR and payroll integration ecosystem offering pre-built connectors, REST APIs, and event notifications syncing worker demographics, payroll, and time data across business apps. | Core RUN starts around ~$79/month base + ~$4/employee/month (PEPM); Marketplace apps vary by vendor | Partner apps on ADP Marketplace offer vendor-configured free trials (typically 14–30 days) | ~$121B–$125B market cap (~$20B annual revenue) |
| **[Workato](https://workato.com)** | Enterprise iPaaS and workflow automation platform connecting Workday, BambooHR, ADP, Okta, Slack, and ERP systems with low-code recipes and governance controls. | $75/month (Workato Pro self-service, scaling by credit tier) | Free plan with a one-time grant of 50,000 credits (core Pro features until credits are exhausted) | ~$5.7B valuation (~$150M est. ARR) |
| **[Zapier](https://zapier.com)** | No-code workflow automation platform connecting BambooHR, Gusto, Rippling, and 7,000+ SaaS apps for rapid HR notifications, Slack onboarding, and spreadsheet/ATS syncing. | $19.99/month billed annually ($29.99/month monthly) for Professional (750 tasks/mo) | Free forever plan: 100 tasks/month, 2-step Zaps only, 15-min polling, standard apps only | ~$5B valuation (~$310M est. ARR) |
| **[Boomi Enterprise Platform](https://boomi.com)** | Cloud-native iPaaS uniting HRIS data integration, Master Data Hub (employee golden records), API management, and event-driven automation across hybrid enterprise landscapes. | $99/month (Pay-As-You-Go) + ~$0.05 per Boomi Message | 30-day free trial with full access to core Boomi Enterprise Platform features | ~$4B valuation (~$500M+ ARR) |
| **[Celigo](https://celigo.com)** | iPaaS platform offering pre-built integration apps and visual flows connecting HRIS platforms with NetSuite, ERP, finance, and IT service desk tools. | ~$600–$1,200/month (~$7,000–$15,000+/year for entry paid tiers) | 30-day full-feature free trial; then permanent free plan limited to 2 endpoints and 1 active flow | ~$1.1B–$1.6B est. valuation (~$92M+ ARR) |
| **[Tray.ai (formerly Tray.io)](https://tray.ai)** | Low-code composable integration and AI agent platform enabling HR and IT teams to orchestrate complex multi-step employee onboarding, offboarding, and compensation syncs. | ~$50/month baseline entrypoint; Tray Pro starts at ~$500/month | Free tier with a permanent $100 one-time starter credit (no expiration clock) | ~$600M valuation (~$30M–$70M+ est. ARR) |
| **[Finch](https://tryfinch.com)** | Unified Employment API delivering real-time read and write access to HRIS, payroll, and benefits systems for automated directory sync, payroll deductions, and benefits administration. | $65/connection/month (Starter plan, 24 providers, max 15 connections, <500 employees) | Free developer sandbox ($0): up to 5 provider demo accounts and 100 mock connections | ~$135M–$190M est. valuation (~$27M est. ARR) |
| **[Merge](https://merge.dev)** | Leading Unified API platform providing a single normalized REST endpoint and common data model across 60+ HRIS, payroll, and directory providers (Workday, BambooHR, Rippling, Gusto, HiBob). | $650/month (Launch plan, includes 10 production Linked Accounts; $65/mo each additional) | Free forever Launch tier: up to 3 production Linked Accounts, 3 test accounts, 100 req/min | ~$134M–$188M est. valuation (~$14M–$27M est. ARR) |
| **[Kombo](https://kombo.dev)** | Unified HRIS, ATS, and Payroll API built for B2B SaaS teams with deep European and global HR platform coverage (Personio, SAP SuccessFactors, Workday, Datev) and GDPR compliance. | ~$500+/month est. (flat annual platform fee + variable per-customer connection fee) | Free Proof of Concept / Sandbox tier ($0): test end-to-end flows & initial test instances | ~$3M–$8.6M est. ARR (~$28M–$30M total funding) |



## 🛠️ Open-Source GitHub Projects

- **[n8n (`n8n-io/n8n`)](https://github.com/n8n-io/n8n)** [![GitHub_Stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Fair-code self-hostable workflow automation platform (Workato/Zapier alternative) featuring 400+ nodes, custom Python/JS code blocks, and webhook triggers for HRIS-to-IT/Slack/Payroll orchestration.

- **[Odoo Community HR (`odoo/odoo`)](https://github.com/odoo/odoo)** [![GitHub_Stars](https://img.shields.io/github/stars/odoo/odoo?style=social&color=white)](https://github.com/odoo/odoo/stargazers)  
  LGPL-3.0 modular open-source ERP and HCM platform offering XML-RPC/JSON-RPC APIs, LDAP/OAuth connectors, and OCA integration modules for external payroll and time-tracking sync.

- **[Keycloak (`keycloak/keycloak`)](https://github.com/keycloak/keycloak)** [![GitHub_Stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers)  
  Apache-2.0 open-source Identity and Access Management (IAM) solution supporting SCIM 2.0 user provisioning, LDAP federation, and SSO/RBAC group sync from HRIS directories.

- **[Kestra (`kestra-io/kestra`)](https://github.com/kestra-io/kestra)** [![GitHub_Stars](https://img.shields.io/github/stars/kestra-io/kestra?style=social&color=white)](https://github.com/kestra-io/kestra/stargazers)  
  Apache-2.0 declarative YAML workflow and event-driven orchestrator connecting HRIS webhooks, SFTP payroll files, and REST APIs with built-in retries and lineage.

- **[Authentik (`goauthentik/authentik`)](https://github.com/goauthentik/authentik)** [![GitHub_Stars](https://img.shields.io/github/stars/goauthentik/authentik?style=social&color=white)](https://github.com/goauthentik/authentik/stargazers)  
  MIT-licensed open-source Identity Provider supporting SCIM 2.0 user provisioning, LDAP federation, and webhook event triggers to sync HRIS directory changes into SSO/RBAC groups.

- **[Activepieces (`activepieces/activepieces`)](https://github.com/activepieces/activepieces)** [![GitHub_Stars](https://img.shields.io/github/stars/activepieces/activepieces?style=social&color=white)](https://github.com/activepieces/activepieces/stargazers)  
  MIT-licensed open-source no-code business and HR automation platform with a visual builder, TypeScript connector framework, and self-hosted Docker deployment.

- **[Temporal (`temporalio/temporal`)](https://github.com/temporalio/temporal)** [![GitHub_Stars](https://img.shields.io/github/stars/temporalio/temporal?style=social&color=white)](https://github.com/temporalio/temporal/stargazers)  
  MIT-licensed durable execution engine orchestrating multi-step employee joiner-mover-leaver (JML) sagas across HRIS, Okta/Authentik, Snipe-IT, Slack, and payroll APIs with guaranteed retries.

- **[Prefect (`PrefectHQ/prefect`)](https://github.com/PrefectHQ/prefect)** [![GitHub_Stars](https://img.shields.io/github/stars/PrefectHQ/prefect?style=social&color=white)](https://github.com/PrefectHQ/prefect/stargazers)  
  Apache-2.0 Python-native workflow orchestration platform for scheduling, monitoring, and retrying HRIS-to-warehouse data pipelines and automated people-ops syncs.

- **[Airbyte (`airbytehq/airbyte`)](https://github.com/airbytehq/airbyte)** [![GitHub_Stars](https://img.shields.io/github/stars/airbytehq/airbyte?style=social&color=white)](https://github.com/airbytehq/airbyte/stargazers)  
  ELv2 / MIT open-source data integration platform featuring incremental connectors for BambooHR, Workday, Greenhouse, Lever, Gusto, and ADP into data warehouses and analytics lakes.

- **[Windmill (`windmill-labs/windmill`)](https://github.com/windmill-labs/windmill)** [![GitHub_Stars](https://img.shields.io/github/stars/windmill-labs/windmill?style=social&color=white)](https://github.com/windmill-labs/windmill/stargazers)  
  AGPL-3.0 open-source developer platform turning Python, TypeScript, and Go scripts into scheduled HRIS sync jobs, approval workflows, and internal people-ops portals.

- **[Dagster (`dagster-io/dagster`)](https://github.com/dagster-io/dagster)** [![GitHub_Stars](https://img.shields.io/github/stars/dagster-io/dagster?style=social&color=white)](https://github.com/dagster-io/dagster/stargazers)  
  Apache-2.0 asset-centric data orchestrator for building, testing, and monitoring people-analytics, compensation, and HRIS-to-BI data pipelines.

- **[Ory Kratos (`ory/kratos`)](https://github.com/ory/kratos)** [![GitHub_Stars](https://img.shields.io/github/stars/ory/kratos?style=social&color=white)](https://github.com/ory/kratos/stargazers)  
  Apache-2.0 cloud-native identity and user management system with webhook-driven lifecycle hooks for syncing employee onboarding/offboarding events.

- **[Automatisch (`automatisch/automatisch`)](https://github.com/automatisch/automatisch)** [![GitHub_Stars](https://img.shields.io/github/stars/automatisch/automatisch?style=social&color=white)](https://github.com/automatisch/automatisch/stargazers)  
  AGPL-3.0 self-hosted Zapier alternative automating webhook and SaaS workflows inside private infrastructure.

- **[Nango (`NangoHQ/nango`)](https://github.com/NangoHQ/nango)** [![GitHub_Stars](https://img.shields.io/github/stars/NangoHQ/nango?style=social&color=white)](https://github.com/NangoHQ/nango/stargazers)  
  Elastic-licensed open-source product integration platform managing OAuth flows, token refreshes, rate limits, and bidirectional data sync scripts across 250+ HRIS and SaaS APIs.

- **[Presidio (`microsoft/presidio`)](https://github.com/microsoft/presidio)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/presidio?style=social&color=white)](https://github.com/microsoft/presidio/stargazers)  
  MIT-licensed SDK for detecting and anonymizing sensitive employee PII (SSNs, national IDs, bank accounts, addresses) in HRIS integration logs and analytics pipelines.

- **[Frappe HR (`frappe/hrms`)](https://github.com/frappe/hrms)** [![GitHub_Stars](https://img.shields.io/github/stars/frappe/hrms?style=social&color=white)](https://github.com/frappe/hrms/stargazers)  
  GPL-3.0 100% open-source HR and payroll suite exposing comprehensive REST APIs, webhooks, and Frappe Data Migration connectors for syncing employee records with external payroll and ERP apps.

- **[Benthos / Redpanda Connect (`redpanda-data/connect`)](https://github.com/redpanda-data/connect)** [![GitHub_Stars](https://img.shields.io/github/stars/redpanda-data/connect?style=social&color=white)](https://github.com/redpanda-data/connect/stargazers)  
  Apache-2.0 declarative stream processor and connector bridge ideal for transforming, PII-redacting, and routing real-time HRIS webhook events into Kafka, Postgres, or S3.

- **[Apache Camel (`apache/camel`)](https://github.com/apache/camel)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/camel?style=social&color=white)](https://github.com/apache/camel/stargazers)  
  Apache-2.0 enterprise integration framework implementing Enterprise Integration Patterns (EIPs) with 300+ components for SAP, Workday, LDAP, and REST/SOAP HR pipelines.

- **[dlt - data load tool (`dlt-hub/dlt`)](https://github.com/dlt-hub/dlt)** [![GitHub_Stars](https://img.shields.io/github/stars/dlt-hub/dlt?style=social&color=white)](https://github.com/dlt-hub/dlt/stargazers)  
  Apache-2.0 lightweight Python ELT library enabling data and people-analytics engineers to build schema-evolving incremental pipelines from HRIS and ATS REST APIs.

- **[RudderStack (`rudderlabs/rudder-server`)](https://github.com/rudderlabs/rudder-server)** [![GitHub_Stars](https://img.shields.io/github/stars/rudderlabs/rudder-server?style=social&color=white)](https://github.com/rudderlabs/rudder-server/stargazers)  
  AGPL-3.0 open-source customer and employee event data pipeline for routing HRIS/ATS events into warehouses and downstream SaaS tools.

- **[GraphQL Mesh (`ardatan/graphql-mesh`)](https://github.com/ardatan/graphql-mesh)** [![GitHub_Stars](https://img.shields.io/github/stars/ardatan/graphql-mesh?style=social&color=white)](https://github.com/ardatan/graphql-mesh/stargazers)  
  MIT-licensed gateway for federating multiple heterogeneous HRIS, ATS, and payroll REST/SOAP/gRPC APIs into a single unified GraphQL endpoint.

- **[Meltano (`meltano/meltano`)](https://github.com/meltano/meltano)** [![GitHub_Stars](https://img.shields.io/github/stars/meltano/meltano?style=social&color=white)](https://github.com/meltano/meltano/stargazers)  
  MIT-licensed CLI-first DataOps platform wrapping 600+ open-source Singer taps and targets for version-controlled HRIS, ATS, and payroll data extraction.

- **[Panora (`panoratech/Panora`)](https://github.com/panoratech/Panora)** [![GitHub_Stars](https://img.shields.io/github/stars/panoratech/Panora?style=social&color=white)](https://github.com/panoratech/Panora/stargazers)  
  MIT-licensed open-source Unified API platform (Merge/Kombo alternative) providing a single normalized REST/GraphQL schema, webhook engine, and OAuth/API-key vault across HRIS, ATS, CRM, and Accounting tools.

- **[Apache Camel Karavan (`apache/camel-karavan`)](https://github.com/apache/camel-karavan)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/camel-karavan?style=social&color=white)](https://github.com/apache/camel-karavan/stargazers)  
  Apache-2.0 low-code visual designer for Apache Camel, simplifying SAP, Workday, LDAP, and REST/SOAP HR integration flows.

- **[Evolveum midPoint (`Evolveum/midpoint`)](https://github.com/Evolveum/midpoint)** [![GitHub_Stars](https://img.shields.io/github/stars/Evolveum/midpoint?style=social&color=white)](https://github.com/Evolveum/midpoint/stargazers)  
  AGPL-3.0 comprehensive open-source Identity Governance and Administration (IGA) platform synchronizing HRIS authoritative employee feeds into Active Directory, LDAP, SCIM, and SaaS apps.

- **[Apache Syncope (`apache/syncope`)](https://github.com/apache/syncope)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/syncope?style=social&color=white)](https://github.com/apache/syncope/stargazers)  
  Apache-2.0 enterprise open-source digital identity and provisioning engine automating joiner-mover-leaver (JML) account lifecycles from HRIS sources to downstream systems.

### 🧩 Additional Strong Open-Source Options

- **[SCIM 2.0 Server & Client Libraries (`topics/scim`)](https://github.com/topics/scim)** for open-source Go, Python, Node.js, and Java implementations of RFC 7643/7644 SCIM user and group provisioning endpoints.

- **[X12 EDI 834 & ISO 20022 Parsers (`topics/edi-834`)](https://github.com/topics/edi-834)** for exchanging standardized benefits enrollment and bank payroll disbursement files between HRIS platforms and carriers/banks.


## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-HRIS-Integration-Platform&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-HRIS-Integration-Platform&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-HRIS-Integration-Platform&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-HRIS-Integration-Platform&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-HRIS-Integration-Platform**! 🙏 If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your network

You can also support ongoing maintenance and curation by buying me a coffee via the **[GitHub Sponsor Dashboard](https://github.com/sponsors/ishandutta2007)** ☕.
