<div align="center">

# Onelogica

### Architecting the transition to the autonomous enterprise

**Agentic AI · Cloud-native platforms · Enterprise intelligence**

<br />

[![Website](https://img.shields.io/badge/Website-onelogica.com-2563EB?style=for-the-badge&logo=google-chrome&logoColor=white)](https://onelogica.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Onelogica-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/company/onelogica)
[![GitHub Org](https://img.shields.io/badge/GitHub-onelogica--com-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/onelogica-com)
[![NASSCOM](https://img.shields.io/badge/NASSCOM-GenAI_Foundry_Cohort_3-6366F1?style=for-the-badge)](https://onelogica.com)

<br />

<img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=22&duration=4000&pause=1200&color=2563EB&center=true&vCenter=true&width=720&lines=Agentic+workflows+that+execute%2C+not+just+suggest;Cloud-native+apps+built+for+scale;Private+RAG+%26+LLMOps+for+the+enterprise;From+data+fabric+to+digital+transformation" alt="Onelogica tagline animation" />

</div>

---

## Who we are

**Onelogica** helps enterprises design, build, and ship modern cloud-native experiences powered by **agentic AI**. We bridge the gap between complex AI capabilities and practical, scalable business applications — from intelligent automation to full-stack workplace platforms.

Founded in **2023**, we combine senior architects, data engineers, and AI specialists into one team that delivers from **discovery to production**.

| | |
| :--- | :--- |
| **Mission** | Bridge complex AI capabilities with practical, scalable enterprise applications |
| **Vision** | Intelligent automation as the backbone of every successful digital transformation |
| **Focus** | Smart applications · Data analytics · ML/AI · Generative AI · Cloud modernization |

---

## Product ecosystem

The **Onelogica Intelligence Mesh** — modular platforms designed to plug into your ecosystem.

```mermaid
flowchart TB
  subgraph Trust["Trust Layer"]
    NV["NEURALVOUCH AI"]
    VACH["VACH"]
    ESG["ESG"]
  end

  subgraph Core["Trust + Operations Platforms"]
    ISAM["iSAM 2.O"]
    ICRM["iCRM"]
  end

  subgraph Intel["Intelligence Layer"]
    GLAM["GLAM"]
    DOOT["DOOT"]
    KENSHO["KENSHO"]
  end

  subgraph Ops["Operations Layer"]
    PITSTOP["PITSTOP"]
    EAS["EAS"]
  end

  NV --> VACH
  VACH --> ISAM
  VACH --> ICRM
  ESG --> ISAM
  ESG --> ICRM

  GLAM --> ISAM
  DOOT --> ISAM
  DOOT --> ICRM
  KENSHO --> ICRM
  KENSHO --> PITSTOP

  ISAM --> PITSTOP
  ICRM --> EAS
  ISAM --> EAS
  PITSTOP --> EAS
```

| Layer | iSAM 2.O | iCRM |
| :--- | :--- | :--- |
| **Trust** | SSO · MFA · RBAC · tenant isolation · audit | CRM data governance · access control · compliance trails |
| **Operations** | HR · payroll · timesheets · helpdesk · workplace | Pipeline · accounts · opportunities · revenue ops |

<br />

<table>
  <tr>
    <td width="50%" valign="top">

### iSAM 2.O — Workplace OS

Onelogica's **multi-tenant workspace platform** — people, pay, projects, and operations in one product.

- Shared-schema multi-tenancy with Salesforce-style RBAC
- HR suite: ESS, attendance, leave, payroll, performance, learning
- Work modules: timesheets, CRM, helpdesk, compliance
- SSO, MFA, custom domains, and per-tenant module licensing

[![Live UAT](https://img.shields.io/badge/Demo-isam.onelogica.com-0A2540?style=flat-square&logo=vercel&logoColor=white)](https://isam.onelogica.com)

**Stack:** Django 5 · Next.js 15 · PostgreSQL · Redis · Celery

    </td>
    <td width="50%" valign="top">

### GLAM — Behavioral Intelligence

AI-driven lifestyle and media intelligence for modern brands.

- Decode audience behavior with ML and predictive analytics
- Track cultural shifts and emerging trends in real time
- Actionable insights for content, campaigns, and engagement

[![Repo](https://img.shields.io/badge/Code-glam__ARM-2563EB?style=flat-square&logo=github)](https://github.com/onelogica-com/glam_ARM)

**Stack:** Cloud-native · ARM-optimized deployments

    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">

### iCRM — Revenue & Relationship OS

Onelogica's **CRM platform** — pipeline, accounts, and customer operations with enterprise-grade trust.

- Pipeline funnel, leads, opportunities, and partner management
- Role-based access, audit trails, and governed customer data
- Salesforce-style workflows with modern cloud-native delivery

[![Live](https://img.shields.io/badge/Demo-iCRM-0A2540?style=flat-square&logo=salesforce&logoColor=white)](https://onelogica.com)

**Stack:** Cloud-native · CRM · Analytics · Integrations

    </td>
    <td width="50%" valign="top">

### DOOT — Conversational AI

Intelligent bots and automation for customer and workplace engagement.

- Multi-channel conversational experiences
- ARM template deployments for scalable rollout

[![Repo](https://img.shields.io/badge/Code-DootBot__arm-2563EB?style=flat-square&logo=github)](https://github.com/onelogica-com/DootBot_arm)

    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">

### PITSTOP — Service Operations

Operational tooling and templates for service-delivery teams.

[![Repo](https://img.shields.io/badge/Code-PitStopArmtemplate-2563EB?style=flat-square&logo=github)](https://github.com/onelogica-com/PitStopArmtemplate)

    </td>
    <td width="50%" valign="top">

### KENSHO — Decision Intelligence

AI-driven decision support across sales, service, and operations workflows.

    </td>
  </tr>
</table>

<details>
<summary><strong>More platforms in the mesh</strong></summary>

<br />

| Platform | Focus |
| :--- | :--- |
| **EAS** | Enterprise application suite |
| **ESG** | Sustainability and compliance intelligence |
| **VACH** | Voice and identity experiences |
| **TALENT-SYNC AI** | AI-powered talent workflows |
| **KENSHO** | Decision intelligence |
| **NEURALVOUCH AI** | AI verification and trust |

</details>

---

## What we build

<table align="center">
  <tr>
    <td align="center" width="200">
      <br />
      <strong>Agentic Workflows</strong>
      <br /><br />
      AI agents that execute — not just suggest — across your business processes.
      <br /><br />
    </td>
    <td align="center" width="200">
      <br />
      <strong>RAG & LLMOps</strong>
      <br /><br />
      Private, secure intelligence grounded in your proprietary enterprise data.
      <br /><br />
    </td>
    <td align="center" width="200">
      <br />
      <strong>Adaptive Data Fabric</strong>
      <br /><br />
      Real-time orchestration across hybrid-cloud environments.
      <br /><br />
    </td>
    <td align="center" width="200">
      <br />
      <strong>Cloud Modernization</strong>
      <br /><br />
      Custom apps on AWS, Azure, GCP, and Salesforce ecosystems.
      <br /><br />
    </td>
  </tr>
</table>

---

## Open source & tools

Public repositories maintained by the Onelogica engineering team.

| Repository | Description |
| :--- | :--- |
| [`glam_ARM`](https://github.com/onelogica-com/glam_ARM) | GLAM platform — ARM deployment |
| [`DootBot_arm`](https://github.com/onelogica-com/DootBot_arm) | DOOT conversational bot |
| [`DootArmTemplate`](https://github.com/onelogica-com/DootArmTemplate) | DOOT ARM infrastructure templates |
| [`PitStopArmtemplate`](https://github.com/onelogica-com/PitStopArmtemplate) | PITSTOP ARM templates |
| [`Fashion-Agent-Autonomous`](https://github.com/onelogica-com/Fashion-Agent-Autonomous) | Autonomous fashion industry agent |
| [`sf-migration-toolkit`](https://github.com/onelogica-com/sf-migration-toolkit) | Salesforce migration utilities |
| [`ContactlessFP-App`](https://github.com/onelogica-com/ContactlessFP-App) | Contactless fingerprint scanner |
| [`csv_merger`](https://github.com/onelogica-com/csv_merger) · [`pdfmerger`](https://github.com/onelogica-com/pdfmerger) | Data utility tools |
| [`onelogicians`](https://github.com/onelogica-com/onelogicians) | Internal engineering resources |

> Private repositories (including **iSAM 2.O** and **iCRM_updated**) are available to authorized team members and partners.

---

## Technology partners

<div align="center">

**Azure** · **AWS** · **Google Cloud** · **Oracle** · **Salesforce** · **Snowflake** · **dbt** · **Aerospike**

<br />

[![SOC 2](https://img.shields.io/badge/SOC_2-Certified-10B981?style=flat-square)](https://onelogica.com)
[![GDPR](https://img.shields.io/badge/GDPR-Compliant-10B981?style=flat-square)](https://onelogica.com)
[![ISO 27001](https://img.shields.io/badge/ISO_27001-Aligned-10B981?style=flat-square)](https://onelogica.com)
[![HIPAA](https://img.shields.io/badge/HIPAA-Ready-10B981?style=flat-square)](https://onelogica.com)

</div>

---

## By the numbers

<div align="center">

| | | | |
| :---: | :---: | :---: | :---: |
| **100+** | **10+** | **20+** | **50+** |
| Years collective expertise | Cloud & AI products | End-to-end solutions | Experts, one vision |

</div>

---

## Industries

Automotive · Retail · Finance · Healthcare · Manufacturing · Energy · Education · IT Services

We deliver sector-specific AI and cloud solutions — from autonomous systems and fraud detection to patient analytics and smart manufacturing.

---

## Get in touch

<div align="center">

**Ready to architect your agentic solution?**

<br />

[![Contact Us](https://img.shields.io/badge/Contact-onelogica.com-2563EB?style=for-the-badge&logo=mail&logoColor=white)](https://onelogica.com)
[![Email](https://img.shields.io/badge/Email-info@onelogica.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:info@onelogica.com)

<br />

**Hope Tower, 18th Floor · Galaxy Blue Sapphire Mall**  
Greater Noida 201309 · India

</div>

---

<div align="center">

<br />

**Onelogica** — *Sovereign. Secure. Scalable.*

<br />

© 2023–2026 Onelogica. All rights reserved.

<br />

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2563EB,100:0A2540&height=120&section=footer&text=Built%20with%20precision.%20Designed%20for%20scale.&fontSize=16&fontColor=ffffff&animation=twinkling" width="100%" />

</div>
