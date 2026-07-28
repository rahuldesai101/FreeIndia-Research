```
███████╗██████╗ ███████╗███████╗██╗███╗   ██╗██████╗ ██╗██████╗ 
██╔════╝██╔══██╗██╔════╝██╔════╝██║████╗  ██║██╔══██╗██║██╔══██╗
█████╗  ██████╔╝█████╗  █████╗  ██║██╔██╗ ██║██║  ██║██║██████╔╝
██╔══╝  ██╔══██╗██╔══╝  ██╔══╝  ██║██║╚██╗██║██║  ██║██║██╔══██╗
██║     ██║  ██║███████╗███████╗██║██║ ╚████║██████╔╝██║██║  ██║
╚═╝     ╚═╝  ╚═╝╚══════╝╚══════╝╚═╝╚═╝  ╚═══╝╚═════╝ ╚═╝╚═╝  ╚═╝
```

> **The zero-friction, open-source knowledge & tools portal for the Global Indian.**  
> *AI-native, privacy-first, content-as-code platform built for high-intent pSEO, tax/visa calculation, and automated affiliate monetization.*

---

## 🚀 System Status & Badges

[![Project Status: Active Phase 0-1](https://img.shields.io/badge/Status-Phase_0--1_(Foundation)-0052CC?style=for-the-badge&logo=rocket&logoColor=white)](#6-build-sequencing--step-by-step)
[![Architecture: Content--as--Code](https://img.shields.io/badge/Architecture-Content--as--Code-10B981?style=for-the-badge&logo=markdown&logoColor=white)](#2-system-architecture)
[![Monetization: Automated Affiliate](https://img.shields.io/badge/Monetization-Automated_Affiliate-8B5CF6?style=for-the-badge&logo=cashapp&logoColor=white)](#34-monetization-flow)
[![Security: RLS & Privacy First](https://img.shields.io/badge/Security-RLS_&_Privacy_First-EF4444?style=for-the-badge&logo=shieldsdotio&logoColor=white)](#25-security-and-data-protection)

<br />

<!-- 🤝 SINGULAR COLLABORATION BADGE -->
[![Seeking AI & Engineering Collaborators](https://img.shields.io/badge/🤝_Seeking_Collaborators-AI,_Code_&_Legal/Tax_Contributors-FF6B6B?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rahuldesai101/)

---

## 0. Decisions & Assumptions Log

This project operates on explicit constraints to maximize leverage and eliminate operational overhead.

| Aspect | Confirmed Stance | Operational Reasoning |
| :--- | :--- | :--- |
| **Builder Model** | **Solo-Builder (AI-Augmented)** | Low-maintenance, high-leverage tooling over multi-team systems. |
| **Monetization** | **Automated Affiliate Primary** | Wise, SafetyWing, Razorpay linkouts. Eliminates manual lead routing for v1. |
| **v1 Vertical Scope** | **Global Indian (P1 Expat + P4 NRI)** | Merged high-intent, low-competition target; shared content backbone. |
| **CMS Architecture** | **Content-as-code (MDX + Frontmatter)** | Flat files in Git repository; zero operational cost or CMS overhead. |
| **Authentication** | **Lightweight Auth (Save & Compare)** | Unlocks saving calculator outputs and checklist state without blocking anonymous SEO traffic. |
| **Security** | **Database-level RLS + Privacy First** | Zero raw PAN/Passport storage; strict row-level policies on user/lead tables. |

---

## 1. Operating Principles for the Solo Builder

1. **No Managed Backend Unless Forced:** Leverage managed serverless execution, managed relational databases (Supabase/Neon), and third-party auth engines.
2. **Content-as-Code First:** Draft content directly in repository MDX. Revisions, review dates, and audit trails live in Git history.
3. **Structured AI Pipelines with Mandatory Human Fact-Checking:** AI drafts articles from structured briefs; human verification is strictly required for all tax, visa, and legal data prior to production deployment.

---

## 2. System Architecture

### 2.1 Stack Requirements

The system remains framework-agnostic while enforcing strict capability requirements:

* **Rendering Layer:** Mixed Static/ISR rendering for pSEO content pages combined with client-side interactive calculators.
* **Content Layer:** Version-controlled MDX files tracking `last_reviewed_date` and `financial_year_tag` in frontmatter.
* **Structured Data:** Relational DB (Postgres) handling directory listings, user auth state, saved calculations, and passive lead logs.
* **Calculators:** Zero-hardcoding paradigm. Formulas and tax slabs pull from centralized, version-controlled JSON/YAML config files. Client-side state reflects to URL query parameters for shareability.

### 2.2 System Flow Topology

```text
                        ┌─────────────────────────┐
                        │   Single Web App Engine │
                        │  (Serverless / ISR)     │
                        └────────────┬────────────┘
                                     │
        ┌────────────────────────────┼─────────────────────────────┐
        │                            │                             │
┌───────▼────────┐        ┌──────────▼──────────┐        ┌─────────▼───────────┐
│  Static/ISR    │        │ Client-side Tools   │        │ Server-side Reads   │
│  MDX Articles  │        │ Calculators (Config │        │ Directory Search,   │
│  (Git History) │        │ & URL State Driven) │        │ Auth, User State    │
└───────┬────────┘        └─────────────────────┘        └─────────┬───────────┘
        │                                                          │
        │                                               ┌──────────▼──────────┐
        │                                               │   Relational DB     │
        │                                               │ - Directory Listings│
        │                                               │ - Users & Auth      │
        │                                               │ - Saved Checklists  │
        │                                               │ - Passive Lead Logs │
        │                                               └──────────┬──────────┘
        │                                                          │
        │                                               ┌──────────▼──────────┐
        │                                               │   Scheduled Jobs    │
        │                                               │ - Data Refresh      │
        │                                               │ - Cache Warmup      │
        │                                               └─────────────────────┘
        │
┌───────▼────────┐
│ Affiliate CTAs │ ──► Automated conversion path (Wise, SafetyWing, Razorpay)
└────────────────┘

```

### 2.3 Security and Data Protection

* **Row-Level Security (RLS):** Database-level security policies enforce that unauthenticated users or standard requests can only read/write authorized rows.
* **Zero Sensitive PII:** Raw identity numbers (PAN, Passport numbers, Aadhaar) are **never** stored.
* **Explicit Consent:** Lead collection forms explicitly declare partner follow-up policies prior to submission.
* **Standard Hashing & Sessions:** Managed authentication providers execute rate-limiting, session management, and password hashing.

---

## 3. Data & Pipeline Flows

### 3.1 Content Pipeline (pSEO / Know Articles)

```text
[ Topic Brief ] ──► [ AI Draft (Claude/GPT) ] ──► [ Human Fact-Check (Primary .gov.in) ]
                                                              │
[ Production ISR / Git Deployment ] ◄── [ Frontmatter & Review Tagging ] ◄┘

```

**Quality & Differentiation Standard:** Every published page must include at least one:

* Scenario-specific worked numeric calculation.
* Proprietary context comparison table.
* Maintained source attribution (`last_verified_date` with direct primary source link).

### 3.2 Calculator Execution Flow

```text
User Input ──► Formula Engine (Config JSON) ──► URL Parameter Sync
                                                    │
    ┌───────────────────────────────────────────────┴───────────────────────────────────────────────┐
    │                                                                                               │
[ Logged-In User: "Save Result" ]                                                 [ Direct Contextual CTA ]
    │                                                                                               │
    ▼                                                                                               ▼
Postgres DB (`saved_calculations`)                                              Automated Affiliate Conversion

```

### 3.3 Monetization Flow

* **Primary Path (v1 Production):** Fully automated inline affiliate CTAs (Wise, SafetyWing, Razorpay). Zero manual lead intervention.
* **Secondary Path (High-Ticket Deferred):** Passive lead log accumulation in Postgres for edge cases (e.g., complex GIFT City corporate setups). Partner outreach occurs only after establishing traffic volume metrics.

---

## 4. User Flows (Global Indian Focus)

```text
┌──────────────────────────────────────────────────────────────────────────────────┐
│ Flow A: Organic Search ──► MDX Article ──► Automated Affiliate Link (Wise/etc.) │
└──────────────────────────────────────────────────────────────────────────────────┘
┌──────────────────────────────────────────────────────────────────────────────────┐
│ Flow B: Search ──► Calculator Engine ──► URL State Share / Save ──► High-Tier CTA │
└──────────────────────────────────────────────────────────────────────────────────┘
┌──────────────────────────────────────────────────────────────────────────────────┐
│ Flow C: Directory Search (FRRO) ──► Location Match ──► Direct Verification Steps │
└──────────────────────────────────────────────────────────────────────────────────┘

```

---

## 5. Scope Matrix (v1 Launch)

| Status | Feature / Module | Route / Details |
| --- | --- | --- |
| 🟢 **In Scope** | Know Articles | `/know/*` (Visas, Taxes, GIFT City, Custom Rules) |
| 🟢 **In Scope** | Salary Calculator | `/finance-tools/salary-calculator` (NRI & Domestic take-home) |
| 🟢 **In Scope** | Tax & Wealth Tools | `/finance-tools/tax-calculators` & `/investment-calculators` |
| 🟢 **In Scope** | Directory-Lite | `/india-gateway/*` (FRRO locations & requirements) |
| 🟢 **In Scope** | Saved State | Lightweight user accounts for saving calculations & checklists |
| 🔴 **Out of Scope** | Non-P1/P4 Modules | Education, Senior Care, Agri-Hub, Citizen-Hub |
| 🔴 **Out of Scope** | Manual Partner Ops | Live routing workflows, manual email dispatches |

---

## 6. Build Sequencing Roadmap

### Phase 0: Foundation (Weeks 1–2)

* [x] Establish framework skeleton, repository config, and CI/CD pipeline.
* [x] Configure DB schema with strict Row-Level Security policies.
* [x] Integrate authentication mechanics (session handling, magic links/passwordless).
* [x] Build MDX engine and frontmatter parsing utility.

### Phase 1: Core Vertical Skeleton (Weeks 3–6)

* [ ] Build reusable modular Calculator UI wrapper component.
* [ ] Ship **Salary Calculator** with URL state sync and "Save Result" auth action.
* [ ] Draft, fact-check, and publish initial 5 core Know articles (NRE/NRO, 182-day rule, OCI, GIFT City, Moving Customs).
* [ ] Integrate primary automated affiliate link tracking.

### Phase 2: Depth & Content Expansion (Weeks 7–12)

* [ ] Deliver remaining ~13 Global Indian vertical MDX guides.
* [ ] Launch Tax Calculator (financial-year tagged slabs) & Investment Calculators (SIP/EMI).
* [ ] Deploy static FRRO directory hub (`/india-gateway/frro-offices`).
* [ ] Integrate secondary affiliate links (Razorpay, Zoho, corporate tooling).

### Phase 3: Validation & Metric Checkpoint (Weeks 13–16)

* [ ] Analyze search performance, organic traffic flow, and affiliate conversion rates.
* [ ] Evaluate accumulated passive high-ticket leads in database.
* [ ] **Decision Checkpoint:** Maintain 100% automated affiliate stream OR establish manual partner contracts with CAs/Immigration lawyers based on proven lead volume.

---

## 🤝 Contributing & Collaboration

**FreeIndia.com is actively seeking collaborators!**

Whether you are a developer, an AI engineer, a tax expert, or a content strategist, you can contribute to building open, zero-friction tooling for the global Indian community.

### Areas Where We Need Help:

* 🧮 **Financial & Tax Logic (Domain Experts):** Reviewing calculator config files (`.yaml`/`.json`) for Indian Income Tax, NRE/NRO rules, and double-taxation treaties (DTAA).
* 📝 **Content Verification:** Fact-checking MDX guides against official government sources (`.gov.in`).
* 💻 **Frontend & DX:** Enhancing client-side calculators, responsive UI elements, and performance metrics.
* 🤖 **AI Pipeline Engineering:** Improving structured brief-to-MDX generation prompts and automated validation scripts.

### How to Get Started:

1. Check the [Phase Milestones](https://www.google.com/search?q=%236-build-sequencing--step-by-step) above or view the open issues.
2. Fork the repository and create a feature branch (`git checkout -b feature/amazing-calculator`).
3. Submit a Pull Request detailing your changes.

For core contributions or partnership discussions, open an issue tagged with `[Collaboration]` or reach out directly through the project repository.

---

## 📄 License

Distributed under the Apache License 2.0. See `LICENSE` for details.
