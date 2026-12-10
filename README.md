# Awesome-Cloud-Cost-Management-Finops

## Top Cloud Cost Management (FinOps) Tools, Kubernetes Cost Intelligence & Cloud Optimization Ecosystem

<div align="center">
  <img src="assets/banner.svg" alt="Awesome Cloud Cost Management & FinOps Banner" width="100%" />
  <br/><br/>
    <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-✔-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
    <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
    <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Cloud-Cost-Management-Finops?style=flat-square&logo=github&color=gold" alt="Stars"/>
    <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Cloud-Cost-Management-Finops?style=flat-square&logo=github&color=blue" alt="Forks"/>
    <img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Cloud-Cost-Management-Finops?style=flat-square&logo=github&color=green" alt="Issues"/>
    <img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Cloud-Cost-Management-Finops?style=flat-square&color=orange" alt="License"/>
    <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square&logo=github" alt="PRs Welcome"/>
    <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>

</div>

---

# 🚀 Awesome Cloud Cost Management (FinOps)

> 🌟 A curated directory of leading Cloud Cost Management & FinOps platforms, unit economics & Kubernetes cost intelligence suites, automated commitment/spot optimizers, and open-source FinOps (`OpenCost`, `Infracost`, `Komiser`, `Cloud Custodian`) repositories.

---

## 📌 Overview

As cloud infrastructure, Kubernetes clusters, SaaS data platforms (Snowflake, Databricks), and AI/GPU compute scale rapidly, unmonitored cloud spend erodes engineering margins. Modern **Cloud Cost Management (FinOps)** unites engineering, finance, and product teams through **real-time multi-cloud cost allocation**, **unit economics per customer/feature**, **automated commitment & Spot instance orchestration**, and **shift-left Infrastructure-as-Code (IaC) cost estimation**.

This repository tracks the modern FinOps and cloud cost optimization stack across two distinct layers:
- ☁️ **SaaS / Hosted Platforms**: Enterprise FinOps suites, Kubernetes & AI cost intelligence platforms, and automated commitment/spot optimization engines (e.g., Datadog Cloud Cost Management, Apptio Cloudability / Kubecost, Spot by NetApp, Harness CCM, Vantage, CloudZero, Finout, Ternary, Economize).
- 🛠️ **Open-Source GitHub Projects**: CNCF Kubernetes cost monitoring (`OpenCost`, `Goldilocks`, `KEDA`), shift-left Terraform/OpenTofu cost estimators (`Infracost`), multi-cloud asset & waste scanners (`Komiser`, `Cloud Custodian`, `Steampipe`), and FOCUS™ billing data toolkits.

---

## 📑 Table of Contents

- [💡 Core Cloud Cost Management (FinOps) Concepts](#-core-cloud-cost-management-finops-concepts)
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 💡 Core Cloud Cost Management (FinOps) Concepts

| Concept / Standard | Full Form / Mechanism | Primary Focus |
|:---|:---|:---|
| **FOCUS™ Specification** | FinOps Open Cost and Usage Specification | 📊 Vendor-neutral open billing schema normalizing AWS CUR, Azure Cost, GCP Billing, Oracle, and SaaS spend into a single SQL-queryable model. |
| **Unit Economics & Virtual Tagging** | Cost per Customer, Tenant, API Call & GPU Hour | 🎯 Mapping untagged shared Kubernetes, Snowflake, and Datadog costs to business KPIs and product margins without re-tagging every resource. |
| **Commitment & Shift-Left FinOps** | Automated RI/Savings Plans, Spot & IaC PR Diffs | ⚡ Maximizing effective savings rates via automated commitment portfolios while catching costly Terraform/OpenTofu changes in pull requests. |

---

## 📊 Sector Overview & Market Dynamics

> The global Cloud FinOps and Cloud Cost Management market is valued at approximately **$14.8 billion–$16.5 billion** in 2026 and is projected to exceed **$32 billion by 2033** (**11.8%+ CAGR**), accelerated by multi-cloud AI/GPU spend, Kubernetes containerization, and SaaS/Data warehouse FinOps. The sector is **moderately fragmented** rather than winner-take-all: enterprise FinOps suites (**IBM Apptio Cloudability & Kubecost**, **Datadog CCM**, **Flexera / Spot**, **Harness CCM**) coexist with agile unit-economics SaaS innovators (**Vantage**, **CloudZero**, **Finout**, **Ternary**) and CNCF open-source standards (**OpenCost**, **Infracost**, **Cloud Custodian**, **Komiser**).

---

## ☁️ SaaS / Hosted Platforms

Below is a detailed comparison of commercial Cloud Cost Management (FinOps) and Kubernetes/AI Cost Intelligence platforms. Platforms are **sorted by size (market cap/valuation/parent scale, descending)**:

| Product | Company Size (Valuation / Funding / Scale) | Focus & Core Features | Cloud, K8s & SaaS Support | Pricing & Starting Tiers | Free Tier & Free Trial Limits |
|:---|:---|:---|:---|:---|:---|
| **[Apptio Cloudability (IBM)](https://apptio.com)** | **~$200B+ Parent Market Cap** (NYSE: IBM; $4.6B Apptio acquisition) | 🏛️ Enterprise FinOps platform for multi-cloud budgeting, chargeback/showback, RI/Savings Plan optimization, and IT financial management. | AWS, Azure, GCP, OCI, Kubernetes, SaaS billing | **Quote-based** (Enterprise percentage of managed cloud spend, typically ~1%–3%) | **No permanent free tier**; **14-day free trial** and tailored enterprise FinOps assessment |
| **[Kubecost (IBM)](https://kubecost.com)** | **~$200B+ Parent Market Cap** (Acquired by IBM / Apptio) | ☸️ Real-time Kubernetes cost visibility, namespace/pod allocation, cluster right-sizing, and unified multi-cloud FinOps built on OpenCost. | EKS, GKE, AKS, OpenShift, on-prem K8s, AWS/Azure/GCP out-of-cluster spend | **$499/month** (Business tier up to 100 nodes; Enterprise custom-quoted) | **Permanent Free Tier**: Free forever for single-cluster monitoring + upstream **OpenCost** OSS |
| **[Datadog Cloud Cost Management](https://datadoghq.com)** | **~$40B+ Market Cap** (NASDAQ: DDOG) | 🐕 Unifies cloud billing data directly with real-time APM, container, and infrastructure observability metrics for engineer-level cost attribution. | AWS, Azure, GCP, Kubernetes, Datadog usage, custom SaaS cost ingestion | **Per-host / spend-based** (Starts around **$7.50/host/mo** alongside Datadog Infrastructure) | **Permanent Free Tier** (core platform limits) + **14-day full-feature free trial** including CCM |
| **[Spot by NetApp (Flexera)](https://spot.io)** | **~$25B+ Parent Scale** (NetApp / Flexera FinOps portfolio) | ⚡ Automated cloud infrastructure optimization orchestrating Spot instances, Savings Plans/RIs (**Eco**), and serverless container scaling (**Ocean**). | AWS, Azure, GCP, Kubernetes (EKS, AKS, GKE) | **Percentage of realized savings** (Typically **15%–28%** of verified cloud cost savings) | **No permanent free tier**; **14-day free trial** and complimentary cloud savings analysis |
| **[Harness Cloud Cost Management](https://harness.io)** | **$3.7B Valuation** ($425M+ raised, Series D unicorn) | 🚀 Developer-first FinOps featuring **Cloud AutoStopping** (idle environment shutoff), Kubernetes/GPU visibility, and commitment orchestrator. | AWS, Azure, GCP, Kubernetes, ECS, Snowflake, OpenAI/LLM API spend | **Starts at $0/mo (Free)**; paid tiers scale by **% of managed cloud spend** above $250K/yr | **Permanent Free Tier**: Free for up to **$250K/year** in managed cloud spend (up to 2 K8s clusters, 10 AutoStopping rules, 30-day retention) |
| **[CloudZero](https://cloudzero.com)** | **~$350M+ Est. Valuation** ($119M+ raised, Series B/C) | 🎯 Cloud cost intelligence platform specializing in **unit economics** (cost per customer, feature, and AI model) via code-driven telemetry. | AWS, Azure, GCP, Kubernetes, Snowflake, Databricks, Datadog, MongoDB, OpenAI | **Quote-based** (Tiered by monthly managed cloud spend, starting ~$24,000–$36,000+/yr) | **No permanent free tier**; customized FinOps ROI assessment & live sandbox walkthrough |
| **[Vantage](https://vantage.sh)** | **~$250M+ Est. Valuation** ($25M+ raised, Series A; a16z backed) | ⚡ Modern multi-cloud & SaaS FinOps platform with **Autopilot** commitment management, Virtual Tagging, FOCUS™ exports, and FinOps as Code. | AWS, Azure, GCP, Kubernetes, Snowflake, Databricks, Datadog, OpenAI, Anthropic, GitHub | **$30/month** (Pro for <$10K/mo spend) • **$250/month** (Business up to $50K/mo spend) | **Permanent Free Tier**: Free forever for organizations with up to **$2,500/month** in cloud spend |
| **[Finout](https://finout.io)** | **~$200M+ Est. Valuation** ($45M+ raised, Series B) | 🧩 Enterprise **MegaBill** FinOps platform unifying cloud, Kubernetes, Snowflake, Databricks, and AI tokens with virtual tagging & unit economics. | AWS, Azure, GCP, OCI, Kubernetes, Snowflake, Databricks, OpenAI, Datadog | **Starts ~$1,000/month** (Business plan billed annually, up to ~$500K/yr spend; unlimited seats) | **No permanent free tier**; **14-day free trial** with full MegaBill & Virtual Tagging access |
| **[Ternary](https://ternary.app)** | **~$100M+ Est. Valuation** ($25M+ raised, Series A) | 🌐 Multi-cloud FinOps platform built natively on the **FOCUS™** open standard for enterprises and Managed Service Providers (MSPs). | GCP, AWS, Azure, OCI, Kubernetes, Snowflake, Datadog, custom FOCUS ingestion | **Starts ~$25,000/year** (Up to $1M/yr managed cloud spend; ~$67.5K/yr up to $3M spend) | **No permanent free tier**; personalized FinOps demo and trial workspace upon request |

---

## 🛠️ Open-Source GitHub Projects

### Top Open-Source Repositories (Ranked by Stars)
Below are the leading open-source Cloud Cost Management, Kubernetes FinOps, Shift-Left IaC, and Cloud Governance repositories, **sorted by GitHub Stars_Count (descending)**:
| Repository | GitHub_Stars | Primary Focus | Key Capabilities |
|:---|:---|:---|:---|
| **[infracost/infracost](https://github.com/infracost/infracost)** | [![GitHub_Stars](https://img.shields.io/github/stars/infracost/infracost?style=social&color=white)](https://github.com/infracost/infracost/stargazers) | 🏗️ Shift-Left IaC Cost Estimation | Calculates cloud cost estimates for Terraform & OpenTofu directly in pull requests before infrastructure is provisioned. |
| **[kedacore/keda](https://github.com/kedacore/keda)** | [![GitHub_Stars](https://img.shields.io/github/stars/kedacore/keda?style=social&color=white)](https://github.com/kedacore/keda/stargazers) | ⚡ Kubernetes Event-Driven Autoscaling | CNCF graduated project enabling scale-to-zero and event-driven pod autoscaling to eliminate idle K8s compute waste. |
| **[turbot/steampipe](https://github.com/turbot/steampipe)** | [![GitHub_Stars](https://img.shields.io/github/stars/turbot/steampipe?style=social&color=white)](https://github.com/turbot/steampipe/stargazers) | 🔍 SQL-Based Cloud Asset & Cost Querying | Queries AWS, Azure, GCP, Kubernetes, and SaaS APIs using live SQL to detect unattached volumes, idle instances, and misconfigurations. |
| **[opencost/opencost](https://github.com/opencost/opencost)** | [![GitHub_Stars](https://img.shields.io/github/stars/opencost/opencost?style=social&color=white)](https://github.com/opencost/opencost/stargazers) | ☸️ CNCF Kubernetes Cost Monitoring | Vendor-neutral open-source cost allocation engine for Kubernetes clusters, namespaces, pods, and multi-cloud billing. |
| **[cloud-custodian/cloud-custodian](https://github.com/cloud-custodian/cloud-custodian)** | [![GitHub_Stars](https://img.shields.io/github/stars/cloud-custodian/cloud-custodian?style=social&color=white)](https://github.com/cloud-custodian/cloud-custodian/stargazers) | 🛡️ Automated Cloud Governance & Waste Policy | CNCF rules engine for automated off-hours resource scheduling, tag enforcement, and orphaned asset cleanup across AWS, Azure, and GCP. |
| **[robusta-dev/krr](https://github.com/robusta-dev/krr)** | [![GitHub_Stars](https://img.shields.io/github/stars/robusta-dev/krr?style=social&color=white)](https://github.com/robusta-dev/krr/stargazers) | 🎯 Kubernetes Resource Recommender | CLI tool using Prometheus metrics to recommend optimal CPU and memory requests/limits for Kubernetes workloads. |
| **[tailwarden/komiser](https://github.com/tailwarden/komiser)** | [![GitHub_Stars](https://img.shields.io/github/stars/tailwarden/komiser?style=social&color=white)](https://github.com/tailwarden/komiser/stargazers) | 🌐 Multi-Cloud Resource & Cost Inspector | Cloud-agnostic inventory and cost dashboard helping teams uncover hidden cloud spend and zombie resources. |
| **[FairwindsOps/goldilocks](https://github.com/FairwindsOps/goldilocks)** | [![GitHub_Stars](https://img.shields.io/github/stars/FairwindsOps/goldilocks?style=social&color=white)](https://github.com/FairwindsOps/goldilocks/stargazers) | ⚖️ Kubernetes Right-Sizing Utility | Uses Vertical Pod Autoscaler (VPA) recommendations to help teams right-size Kubernetes CPU/memory requests. |
| **[cloud-carbon-footprint/cloud-carbon-footprint](https://github.com/cloud-carbon-footprint/cloud-carbon-footprint)** | [![GitHub_Stars](https://img.shields.io/github/stars/cloud-carbon-footprint/cloud-carbon-footprint?style=social&color=white)](https://github.com/cloud-carbon-footprint/cloud-carbon-footprint/stargazers) | 🌱 GreenOps & Cloud Carbon Estimation | Estimates energy usage and carbon emissions alongside cloud cost across AWS, GCP, and Azure. |
| **[FinOps-Open-Cost-and-Usage-Spec/FOCUS_Spec](https://github.com/FinOps-Open-Cost-and-Usage-Spec/FOCUS_Spec)** | [![GitHub_Stars](https://img.shields.io/github/stars/FinOps-Open-Cost-and-Usage-Spec/FOCUS_Spec?style=social&color=white)](https://github.com/FinOps-Open-Cost-and-Usage-Spec/FOCUS_Spec/stargazers) | 📊 Open Billing Data Standard | Official FinOps Foundation specification for normalizing multi-cloud and SaaS billing datasets into a unified schema. |

---

## 📈 Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Cloud-Cost-Management-Finops&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Cloud-Cost-Management-Finops&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Cloud Cost Management & FinOps**! 🙏 If you find this directory helpful, please consider supporting the project:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** and **Share** it with your FinOps, DevOps, and Cloud Engineering teams
- ☕ **Buy me a coffee** via the [GitHub Sponsor Dashboard](https://github.com/sponsors/ishandutta2007)
- 💬 **Join our [Discord community](https://discord.gg/jc4xtF58Ve)** to discuss Cloud Cost Management & FinOps

---

## 🤝 How to Contribute

Contributions are welcome! Please check [CONTRIBUTING.md](CONTRIBUTING.md) before submitting a pull request. When adding a new SaaS or open-source FinOps tool, please include:
- Accurate pricing & free tier/trial limits (for SaaS platforms)
- Company size/valuation or GitHub repository link (for open-source projects)
- Clear description of supported clouds, Kubernetes, or data platforms

---

## ⚖️ Disclaimer

Pricing, free tier limits, company valuations, and GitHub Stars_Counts are compiled from public sources and vendor documentation for informational purposes and may change over time. Always verify directly with the respective vendor or repository.
