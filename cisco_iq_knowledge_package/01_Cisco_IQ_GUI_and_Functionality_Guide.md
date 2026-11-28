# Cisco IQ: GUI and Functionality Guide (with Quantum Readiness / PQC Assessment reference)

**Information as of:** 2026-11-28  ·  **Scope:** Cisco IQ SaaS (iq.cisco.com), Cisco IQ Virtual Appliance (VA) v1.3.0, and the Quantum Readiness (post-quantum cryptography) assessment.
**Audience:** builders of a "Cisco IQ Simulator" (UI mock) and anyone who needs an accurate picture of the product.
**Built from:** the files in `sources/` and `screenshots/` of this package only. No new research was done for this guide.

## Evidence tags used throughout

| Tag | Meaning | Reliability |
|---|---|---|
| **[Demo Nov-2026]** | Read from the Cisco Live on-demand demo (Tim Szigeti segment), screen recorded 2026-11-09. Most recent visual evidence. | Highest for current GUI look and labels. Demo tenant uses seeded data; some labels truncated at 640x360. |
| **[Docs screenshot]** | Seen in an official SaaS docs screenshot (iq.cisco.com Getting Started guide, `forge/oct-2026` image set). | High for labels and layout as of Oct 2026. Demo data, blurred names. |
| **[VA screenshot]** | Seen in an official VA v1.3.0 Operations Guide screenshot. | High for the VA build (Oct 2026). |
| **[Docs text]** | Stated in iq.cisco.com doc text (Getting Started, Release Notes, FAQ, Support Tiers, Supported Product List, IQ Link docs). | High for capability; text sometimes lags or leads the UI. |
| **[Video transcript]** | Stated in an official Cisco webinar/demo video, known from its auto-generated transcript or chapter list (frames not viewed). | Medium; transcription errors occur. |
| **[Secondary]** | Press, partner, analyst, community post; often search snippets only. | Low to medium. |
| **[Inferred]** | Reasoned by the package authors from layout, naming or numbers. | Hypothesis. |

**Stable IDs.** Every distinct screen has a kebab-case screen ID (e.g. `scr-assessments-overview-quantum`) shown in its heading; the same IDs are the `id` column of `data/screen_inventory.csv` and the `screen_id` field of `data/navigation_map.json`. Quantum Readiness rules have rule IDs (e.g. `qr-secure-boot`) matching `data/pqc_rules_catalog.csv`.

**Precedence rule.** For GUI appearance and labels, **[Demo Nov-2026] prevails** over docs screenshots (Oct 2026), which prevail over doc text, then video transcripts, then secondary sources. Where the demo tenant may be running a non-standard build (seeded lab data dated Apr 21, 2026; modules shown "(Not running)"; an extra "Automated Validation Framework" module), this guide flags the uncertainty.

---

## Contents

1. [Executive summary](#1-executive-summary)
2. [Product context](#2-product-context)
3. [Global UI shell and navigation](#3-global-ui-shell-and-navigation)
4. [Module-by-module, screen-by-screen reference](#4-module-by-module-screen-by-screen-reference)
5. [Common controls and behaviours](#5-common-controls-and-behaviours)
6. [Quantum Readiness / PQC assessment: complete reference](#6-quantum-readiness--pqc-assessment-complete-reference)
7. [Release and feature timeline (Apr to Nov 2026)](#7-release-and-feature-timeline-apr-to-nov-2026)
8. [Reconciled contradictions](#8-reconciled-contradictions)
9. [Known gaps and open questions](#9-known-gaps-and-open-questions)
10. [Source catalog](#10-source-catalog)

---

## 1. Executive summary

**What it is.** Cisco IQ is Cisco's AI-powered customer-experience and support portal at **iq.cisco.com**: "the customer-facing, AI-powered experience that connects the entire customer journey with Cisco Services" [Docs text]. It is the successor to **CX Cloud** (customer telemetry updates to CX Cloud stopped **Aug 14, 2026**) [Docs text]. It is included at no extra cost with a Cisco Support contract; what a user sees is **entitled per asset by support tier** (No Support / Basic / Standard / Signature, cumulative) [Docs text].

**Key facts**

| Item | Fact | Evidence |
|---|---|---|
| Announced | Nov 4, 2025, Cisco Partner Summit | [Docs text] [Secondary] |
| First dated release notes | Apr 23, 2026 (Fierce reports platform GA Apr 24, 2026) | [Docs text] [Secondary] |
| Deployment modes | SaaS (+ on-prem Cisco IQ Link collector VM); On-Prem Air-Gapped Virtual Appliance (since Jul 2026); On-Prem Tethered; APIs (GA Oct 2026) | [Docs text] |
| Main modules | Assets, Assessments, Support (+ System Settings for admins). Home area: Launchpad, Dashboards, Playbooks, Reports, Data Lens (beta). AI Assistant everywhere. Demo also shows "Automated Validation Framework". | [Docs text] [Demo Nov-2026] |
| Look | Dark navy-to-magenta/purple gradient, translucent rounded cards, thin top bar, per-module left rail with module switcher, "Ask AI" button, Feedback control | [Docs screenshot] [Demo Nov-2026] |
| AI | "AI Assistant" (full-screen chat, Prompt Library, threads), "Ask AI" contextual entry, AI "Insights" banners with "Full Analysis", Signature-only "Deep Insights". Assessments themselves are deterministic, not LLM-based. | [Docs text] [Docs screenshot] |
| Quantum Readiness | In the Assessments module. Rail label "Quantum Safe Infrastructure" (docs) / "Quantum-Safe Infrastructure" (demo); page title "Quantum Readiness Assessment". Shipped Jul 2026 (SaaS), VA v1.3.0 Oct 2026. | [Docs screenshot] [Demo Nov-2026] [Docs text] |
| PQC pillars | Docs: Quantum Safe Communications / Quantum Safe Products / Crypto Agility. Demo: Secure communication / Secure platform(s) / Crypto agility. | [Docs screenshot] [Demo Nov-2026] |
| PQC rules | Oct 2026 docs: **8 rules** (Secure Boot, SSH, TLS, IPsec RFC 9370, Encryption Method Swapping, Wireless, SD-WAN, MACsec). Nov 2026 demo: **16 rules per asset**, plane-based names (e.g., "Management Plane: TLS", "Data Plane: Layer 2: WiFi"), plus Secure boot and Secure Storage. | [VA screenshot] [Demo Nov-2026] |
| PQC eligibility | Standard or Signature tier + Cisco IQ Link CLI telemetry + supported OS (IOS-XE, IOS-XR, NX-OS, NX-OS ACI, ASA, FTD; plus Catalyst/SD-WAN Edge per product list) | [Docs screenshot] [Docs text] |
| PQC benchmark | Standard selector; only **CNSA 2.0** confirmed on screen ("CNSA 2.0 - NSA /CNSS" in docs; flag + "CNSA 2.0" in demo). Target 2030. | [Docs screenshot] [Demo Nov-2026] |
| PQC remediation buckets (fleet pie) | Demo: Hardware refresh required / Software upgrade required / Feature activation required / Quantum safe. Docs: Hardware refresh required / To be determined / Not eligible. | [Demo Nov-2026] [Docs screenshot] |
| Running an assessment | No "Run" button in the UI. Evaluations happen during telemetry processing (IQ Link collection every 24 h or more); API can run point-in-time analyses. | [Docs text] |

---

## 2. Product context

### 2.1 Lineage

| Date | Event | Evidence |
|---|---|---|
| pre-2025 | SNTC portal, Success Tracks, CX Cloud (SaaS only; asset lists, EOL, advisories; CSPC / CX Agent collectors) | [Docs text] [Secondary] |
| Nov 4, 2025 | Cisco IQ announced at Partner Summit ("H2 FY2026" GA expected); early field trials | [Secondary] |
| Apr 23, 2026 | First SaaS release notes (Assets, Assessments, Support "applications", AI Assistant) | [Docs text] |
| Jun 2, 2026 | Cisco Live: Quantum Ready Assessment, Resilient Infrastructure Services (RIS), on-prem air-gapped announced; "over 1,500 customers onboarded in six weeks" | [Docs text] (Cisco blog) |
| Jul 2026 | "Applications" renamed "modules" in docs; Quantum Safe Infrastructure, Peer Benchmarking, RIS Playbooks, Executive Reports; VA air-gapped available | [Docs text] |
| Aug 14, 2026 | CX Cloud customer telemetry updates cease ("only a portal change", no impact to Support offers). CX Cloud stays for partners briefly. | [Docs text] |
| Oct 2026 | APIs GA, Partner Experience (Oct 23), Data Lens beta, Priority Bugs, VA v1.3.0 with Quantum Readiness | [Docs text] |
| Nov 2026 | Increased asset visibility; de-duplicated findings (lower counts) | [Docs text] |

Migration: CX Cloud accounts migrate in place via a banner; Cisco IQ checks whether a user is a CX Cloud Super User Administrator. **No direct migration from SNTC** [Docs text]. Cisco IQ does not replace product dashboards (Nexus, M7) and is the "strategic advisory" counterpart to Cisco Cloud Control (operations console) [Docs text].

### 2.2 Deployment modes

| Mode | Description | GUI implications | Evidence |
|---|---|---|---|
| **SaaS** | iq.cisco.com; regional data centre chosen at account creation (AMER us-west-2, EMEA eu-central-1, APJC ap-southeast-2). Lightweight on-prem **Cisco IQ Link** VM for device telemetry. | Full feature set; notifications bell; AI Assistant. | [Docs text] |
| **On-Prem Air-Gapped (Virtual Appliance)** | No external connectivity; updates, rules packages and entitlement bundles moved in manually. Available since Jul 2026. Up to 20,000 devices or 20 Catalyst Centers; Catalyst Center by API only. | Own UI per VA instance (no cross-instance view). No bell in header [VA screenshot]. **No Ask AI without a GPU node**; GPU node = local inference. SAML IdPs (Okta, ADFS, Entra ID), PKI/CBA. Text console for appliance admin. Target SaaS parity "within a 90-day fast-follow". | [Docs text] [VA screenshot] |
| **On-Prem Tethered** | Outbound-only connection for updates; only VA identity and health go to SaaS. Added from SaaS via System Settings > Virtual Appliances > "Add Cisco IQ Tethered". | As VA. | [Docs text] |
| **APIs** | GA Oct 2026: Assessments, Assets Management, IAM, Product, System. Docs in-product at Launchpad > Resources > "Cisco IQ API Docs". | Service accounts and personal tokens. | [Docs text] |

### 2.3 Support tiers and what each unlocks

Capabilities are cumulative. Most Standard/Signature insights also require telemetry (IQ Link, Intersight, Meraki, SD-WAN Manager or Webex Control Hub) [Docs text].

| Area | All tiers (incl. No Support) | Basic adds | Standard adds | Signature adds |
|---|---|---|---|---|
| Home | Hardware Planning Dashboard; Resilient Infrastructure Playbook | | Peer Benchmarking; Software Upgrades (IOS-XE) | Executive Reports (Service Review Reports) |
| Assets | Asset Inventory, Asset Tagging, End-of-Life, File Upload | Service Coverage | Asset Criticality / Inventory / EoL / Coverage insights; Services EA Summary | |
| Assessments | Security Advisories, Field Notices | | Insights for Certificates, Configuration, Field Notices, Priority Bugs, **Quantum Readiness**, Security Advisories, Security Hardening, Software Conformance | Configuration deep insights + recommendations; **Quantum Readiness deep insights**; Security Hardening recommendations |
| Support | | Case and RMA creation, Case Management, Rapid Problem Resolution, Self-Serve Troubleshooting (generic), TAC Remote Access | Case insights; Contextual Self-Serve Troubleshooting; AI device-level troubleshooting (IQ Link v1.2.5+) | Service Review Reports |

Source: [Docs text] (Cisco Support Tiers page). In the GUI, tiers appear as outlined pills: **"Signature"** magenta/pink outline, **"Standard"** blue-violet outline [Docs screenshot] [Demo Nov-2026]. Users without Cisco-branded coverage get "only a basic experience" [Secondary]. The Home rail in the demo has a **"Cisco Support Tiers"** item [Demo Nov-2026].

### 2.4 Data collection

| Source | What / how | Cadence | Evidence |
|---|---|---|---|
| Contract / install-base data | Baseline inventory with no collector; contracts selected from those the user's CCO ID is entitled to | Assets appear in about 1 h | [Docs text] |
| **Cisco IQ Link** | On-prem VM (ESXi 8.0+, Hyper-V, KVM, Nutanix AHV); SSH/SNMP to devices; Catalyst Center via API (up to 20 per instance); co-packages RADKit; ~1,488 published show commands; sizes 10k/20k/50k devices | Collection schedule "24 hours or more" | [Docs text] |
| Cloud connectors | Intersight, Meraki Dashboard (API key), Catalyst SD-WAN Manager (v20.6+, Smart Account), Webex Control Hub | First collection ~1 h; daily refresh; SD-WAN hourly | [Docs text] |
| CSV File Upload | Serial required; software version, hostname, location optional; data source "Customer Upload"; treated as telemetry since Nov 2026 | On upload | [Docs text] |
| Legacy CSPC / CX Agent | Only in accounts migrated from CX Cloud; End-of-Support coming. Some assessments list them as telemetry sources (e.g., Security Hardening pre-conditions show "Cisco IQ Link", "CSPC", "CX Cloud Agent"); Quantum Readiness lists only "Cisco IQ Link". | | [Docs text] [Docs screenshot] |

De-duplication: if a device is seen via cloud controller and Direct Device Connection, DDC wins [Docs text].

### 2.5 Roles and access

- Self-service onboarding: any customer user with a Cisco.com (CCO) ID creates the account ("Enter a company account name", choose primary data storage region AMER/EMEA/APJC) and becomes **Account Administrator**. Cisco staff cannot create it [Docs text].
- Roles: **Account Administrator**, **Account Viewer / Viewer**; service accounts and PATs use Viewer/Administrator; partner roles **Partner Administrator**, **Partner Viewer**. Scope narrowed by **Resource Groups** ("dynamic collections" of assets). No full customer RBAC matrix is published [Docs text].
- System Settings is visible only to Account Administrators [Docs text].
- Login: "Log In" page with "Email address" and **Log in** (demo), "Log in with SSO" (docs); multiple accounts go to the last-used one; switch via profile menu > **Change** [Demo Nov-2026] [Docs text].

### 2.6 Partners

| Model | Description | Evidence |
|---|---|---|
| Cisco Support Resale | Partner works inside the customer's account, invited via System Settings > Identity & Access > Partners; sees only assets/cases on its resale contract unless granted more; **no AI Assistant**; read-only Data Connectors | [Docs text] |
| Cisco Partner Support | Partner's own account, auto-created from PSS; limited capability set; no Peer Benchmarks; read-only Users page | [Docs text] |
| Account selection | When a user spans partner and customer accounts, the account selection screen shows an **"Account Type"** column; Assets gains "Customer Name" filtering (Oct 2026) | [Docs text] |
| Quantum scoping | "Quantum Readiness assessment results are scoped to your organization only" | [Docs text] |

### 2.7 AI layer

- **AI Assistant** ("Cisco IQ Assistant" in the FAQ) routes to domain agents (Assets, Configuration, Security Advisories, Security Hardening, Priority Bugs, Certificates, Software Conformance, Quantum Readiness, Cases/RMA, Troubleshooting, Validation, Cisco IQ product help) [Docs text].
- Assessments are **"deterministic, not LLM-based"**. The LLM writes Insights banners, Deep Insights cards, Full Analysis and chat answers [Docs text].
- Inference centralized in Cisco's RTP data centre; stateless; no PII to the LLM; prompts not used for training. **EMEA/APJC: a subset of CLI data is sent to the US for inference** [Docs text] [Video transcript].
- Model vendor not disclosed [Docs text] [Secondary].

### 2.8 APIs

Five families (GA Oct 2026) [Docs text]: **Assessments** ("runs point-in-time analyses for selected assets and reports the findings, insights, and recommendations"), **Assets Management**, **IAM**, **Product** (advisories, field notices, bugs, EoL), **System** (schema, resource groups, structured queries, feedback). Auth via service-account tokens (one-time secret), personal access tokens (User Settings > Personal Token Management > "Add New"), OAuth 2.0 clients. Partners also get an MCP server [Secondary]. ITSM/ServiceNow, Webex, email delivery and CMDB reconciliation are roadmap [Docs text].

### 2.9 Data residency

Region fixed at account creation (Account Details shows "Data storage region"). IQ Link endpoints: us-west-2 / eu-central-1 / ap-southeast-2 under iq.cisco.com. Air-gapped: no customer data leaves. Tethered: identity and health only. AI inference exception as above [Docs text].

---

## 3. Global UI shell and navigation

### 3.1 Visual language

| Element | Description | Evidence |
|---|---|---|
| Background | Dark navy/black with purple-blue to magenta radial gradient | [Docs screenshot] [Demo Nov-2026] |
| Cards | Translucent dark panels, rounded corners, thin light border | same |
| Active rail item | Filled indigo/violet rounded pill | [Demo Nov-2026] [VA screenshot] |
| Links | Light blue ("View details", "Open in Assets", rule names) | same |
| Primary buttons | Filled blue (e.g., "Add identity provider"); secondary = outlined blue ("Ask AI", "Customize", "Saved Filters ▾", "Download SP metadata") | [Docs screenshot] [VA screenshot] |
| Severity glyphs | Critical: red hexagon with × (docs) / red dot + "Critical" (demo). High: orange diamond with "!". Low: blue circle with dash. | [Docs screenshot] [Demo Nov-2026] |
| Result glyphs | Passed: blue check. Did not pass: red ×/hexagon pill. Inconclusive: yellow/amber warning triangle. Not applicable: grey ⊘. Quantum ready (with future software release): teal half-filled circle. | [Docs screenshot] [VA screenshot] [Demo Nov-2026] |
| Colour semantics | Red = not ready / didn't pass / hardware refresh; amber = inconclusive; blue = passed; grey = not eligible / N/A; pillar "ready" bar = yellow (Oct-2026 docs) or teal (Nov-2026 demo) | [Inferred] from screenshots |
| Charts | Vertical bar charts with gradient fills (teal, blue-to-violet, magenta), value labels on bars, dotted gridlines; pies with leader-line labels and % chips; hover tooltip with swatch + label + % | [Docs screenshot] [Demo Nov-2026] |
| Theme toggle | None observed (dark only) | [Inferred] |

### 3.2 Top bar (global, thin, full width)

Left: **"cisco IQ"** logo. Right side, in order:

| Docs (SaaS, Oct 2026) | Demo (Nov 2026) | VA v1.3.0 |
|---|---|---|
| AI Assistant icon (teal/blue IQ ring) | (no AI icon) | AI icon |
| Notifications bell (in landing-page crop; absent in `ai-assistant-icon.png` crop) | **Bell with red count badge "1"** | (no bell) |
| Help "?" | Help "?" | "?" |
| divider | divider | divider |
| Person icon + user name + chevron | Person icon + **user name over account name** ("Cisco IQ External…", truncated) + chevron | Person icon + name + chevron |

**No global search box** in any build [Docs screenshot] [Demo Nov-2026].

![Top-right icons: AI Assistant ring, Help, profile](screenshots/official_docs_saas/ai-assistant-icon.png)
*Top-bar right side in the docs: AI Assistant ring icon, Help "?", divider, profile with chevron. [Docs screenshot]*

#### Help menu `scr-help-menu`, Profile menu `scr-profile-menu`, Notifications `scr-notifications-panel`

**Help menu ("?")** [Docs text] [Video transcript]: "Open a case" > "Cisco IQ Issue" / "Asset Issue"; "Report an Issue" (Jul 2026; form fields Affected product, Issue type, Issue description, Preferred contact method, Include recipients); Getting Started guide; learning videos; Supported Product List; Offer Disclosure; AI Transparency technical note; Release notes / What's New. Exact item order not documented.

**Profile menu** [Docs text]: **User Settings** (tabs **Personal Token Management** with "Add New", **Support Case Preferences**); **Change** (switch account; account selection screen, "Account Type" column for mixed accounts); **Language** drop-down (English, Japanese, Korean, Mandarin, Spanish).

**Notifications bell**: count badge observed [Demo Nov-2026]; panel contents not documented (June 2026 "Advance Notifications" feature) [Docs text] [Inferred].

### 3.3 Left rail and module switcher

- Every module page, including Home in the demo, has a left rail. Top item is a boxed **module switcher** showing the current module name and "›" (e.g., "Home ›", "Assessments ›" with an alarm-bell icon) [Demo Nov-2026] [VA screenshot].
- Clicking the switcher opens the **Home menu** popover [Demo Nov-2026] (the docs never show it open; they call it "Home menu").
- Rail items are icon + label; dividers separate groups; **Settings** sits at the bottom of the Assessments rail [Demo Nov-2026].
- The docs' Launchpad screenshot shows no rail; the demo's Launchpad does. Treat the rail as present (demo prevails) [Demo Nov-2026] [Inferred: docs image was cropped].

![Home menu popover opened from the rail's module switcher](screenshots/cisco_live_demo/02_home_menu_open.jpg)
*Home menu popover: "Home ✓", Applications (Assets, "(Not running) Support", Assessments, Automated Validation Framework), System ("(Not running) System Settings"). Note the Home rail behind it: Launchpad, Dashboards, Cisco Support Tiers; and the right-edge "Feedback" tab. [Demo Nov-2026]*

#### Home menu popover `scr-home-menu`

**Home menu content** [Demo Nov-2026]:

```
Home  ✓                      (current, highlighted pill)
Applications
  Assets
  ⊘ (Not running) Support
  Assessments
  Automated Validation Framework     <- not in public docs
System
  ⊘ (Not running) System Settings     <- admins only per docs
```

Modules can show a **"(Not running)"** state with a ⊘ icon [Demo Nov-2026]. This state is not described in the docs; it may be specific to the demo tenant [Inferred].

### 3.4 Other global elements

| Element | Description | Evidence |
|---|---|---|
| **Ask AI** button | Outlined button with IQ ring icon, top right of most pages (Overview, Inventory, assessment pages, asset evaluation pages). Opens the AI Assistant with page context preloaded. | [Docs screenshot] [Demo Nov-2026] [Video transcript] |
| **Feedback** | Docs: floating round purple thumbs-up/down button bottom right. Demo: vertical **"Feedback"** tab fixed on the right edge. Used for feature requests, UX feedback, issues. | [Docs screenshot] [Demo Nov-2026] [Video transcript] |
| Loading | Full-page "Loading…" spinner after login; **skeleton placeholders** (grey bars) while tables/pages load | [Demo Nov-2026] |
| Back links / breadcrumbs | "← Findings By Asset", "← Quantum Readiness Assessment", "Quantum Readiness Assessment › Secure Boot" | [Demo Nov-2026] [Docs screenshot] |
| Info icons ⓘ | Next to section headings and column headers (tooltips) | [Docs screenshot] |
| Truncation | Long cell values and headers truncate with "…"; hover shows full value in a tooltip (e.g., Product ID `WS-C2960X-48TD-L`) | [Demo Nov-2026] |

### 3.5 Navigation tree (consolidated)

Legend: `[D]` docs text, `[S]` docs/VA screenshot, `[N]` Nov-2026 demo, `[I]` inferred. URL paths are those observed in the demo; others unknown.

```
LOGIN  /login/  ("Log In", Email address, Log in, "Don't have a Cisco IQ account? Create account")  [N]
  └─ "Loading…"  /ui/  [N]
TOP BAR (global): cisco IQ logo | AI Assistant icon [S] | Bell (badge) [N] | Help ? | Profile ▾ (User Settings, Change, Language) [S][D]
FLOATING: Ask AI (per page) [S][N] | Feedback (button [S] / right-edge tab [N])

HOME  (module switcher "Home ›")
├─ Launchpad                      /ui/platform-home/overview [N]
│   ├─ Welcome, <name>
│   ├─ Get Started (collapsible journey)                         [S][N]
│   ├─ AI Assistant card (embedded)                              [S]  (not seen in demo)
│   ├─ Resilient Infrastructure Playbook for the AI Era (collapsible) [N]
│   ├─ Modules card [S] / "Applications" card [N]: Assets, Assessments, Support tiles
│   ├─ Resources > Cisco IQ API Docs                             [D]
│   └─ Data Lens entry (beta)                                    [D]
├─ Dashboards                                                    [N rail][D]
│   ├─ Hardware Planning (tab)                                   [S]
│   └─ Peer Benchmarks (tab; SaaS, not partners)                 [S][D]
├─ Cisco Support Tiers                                           [N rail]
├─ Playbooks > Resilient Infrastructure Playbook                 [S][D] (entry point placement [I])
│   ├─ Exposure Assessment (Map the Attack Surface; Remediate Critical and High Exposures; Modernize Legacy Systems / Future-Proof Your Infrastructure)
│   ├─ Infrastructure Modernization (IOS-XE upgrade workflow: Plan > Prepare > Execute > Verify)
│   └─ Defense Resiliency
├─ Reports                                                       [S][D]
│   ├─ Your Reports (Saved Reports table; report detail with snapshots)
│   └─ Executive Reports (Signature, account admins)
└─ Data Lens (beta, Oct 2026): landing stats > Estate Composition (Sankey)  [D]

ASSETS  (module switcher "Assets ›")                             [D]; rail order [I]
├─ Overview
├─ Inventory  → Asset detail (Details | Product Alerts | Hardware | Software)
├─ Service Contracts
├─ Services EA Summary
└─ End of Life (Hardware End of Life | Software End of Life)

ASSESSMENTS  (module switcher "Assessments ›")
├─ Overview                       /ui/assessments/dashboards/risk-overview (Quantum tab) [N]
│   ├─ Tabs [N]: Summary | Quantum | Core Network | +   (docs: one long page [S])
├─ Findings by Asset              /ui/assessments/evaluated-assets [N]   (page title "Asset Findings" in docs [S])
│   └─ <asset> Evaluation Results /ui/assessments/evaluated-assets/<serial>/summary [N]
│       Tabs: Summary | Security Advisories | Security Hardening | Configuration | Field Notices | More ▾ (Quantum Readiness …)
│             └─ /ui/assessments/evaluated-assets/<serial>/quantum-readiness [N]
├─ ─────────
├─ Security Advisories
├─ Security Hardening
├─ Configuration
├─ Quantum Safe Infrastructure [S] / Quantum-Safe Infrastructure [N]  → page "Quantum Readiness Assessment"
│   └─ Rule detail → Asset readiness (Readiness | Asset and Rule Info)
├─ Field Notices
├─ Software Release Conformance   [S] (absent from demo rail)
├─ Certificate Expiration         [S] (absent from demo rail)
├─ Priority Bugs                  [D] (below crop; absent from demo rail)
├─ ─────────
└─ Settings                       [N] (content not shown)
   (Demo rail order: Overview, Findings by Asset, —, Security Advisories, Security Hardening, Configuration,
    Field Notices, Quantum-Safe Infrastructure, —, Settings)
   (Docs/VA rail order: Overview, Findings by Asset, —, Security Advisories, Security Hardening, Configuration,
    Quantum Safe Infrastructure, Field Notices, Software Release Conformance, Certificate Expiration, …)

SUPPORT  (module switcher "Support ›")                           [D]
├─ Overview
├─ Cases → Case detail (Summary | Notes | Files | Associated bugs | Associated RMAs)
├─ Your Cases
├─ RMAs → RMA detail
└─ Your RMAs

AUTOMATED VALIDATION FRAMEWORK                                   [N] (menu entry only; no content known)

SYSTEM SETTINGS  (admins only; "Home > System Settings" opens Account Details)  [D]
├─ Account Details
├─ Data Connectors (cloud connectors; Add Cisco IQ Link; legacy collectors)
├─ Service Contracts
├─ Identity & Access: Users | User Groups | Resource Groups | Service Accounts | Partners
├─ Tags
├─ File Upload (Files | Assets tabs)
├─ Package Catalog
└─ Virtual Appliances

AI ASSISTANT (overlay / full screen; from top-bar icon, Ask AI, or Launchpad card)  [S][D]
├─ New thread
├─ Prompt library
└─ Threads (grouped Today / by month)

VIRTUAL APPLIANCE (v1.3.0) extras: Identity Providers page [S]; text console Main Menu [S]
```

The machine-readable version is `data/navigation_map.json`.


---

## 4. Module-by-module, screen-by-screen reference

Format per screen: purpose, layout, exact labels, widgets/columns/filters/actions, drill-downs, screenshot(s). Numbers in screenshots are demo data.

### 4.1 Login and Home

#### Log In `scr-login` and Loading `scr-loading`

- Path `/login/` [Demo Nov-2026]. Cisco ID profile page (`id.cisco.com`) redirects here.
- Labels: **"Log In"**, field **"Email address"**, button **"Log in"**, link "Don't have a Cisco IQ account? **Create account**", footer "© 2026 Cisco Systems, Inc." [Demo Nov-2026]. Docs call the button "Log in with SSO" [Docs text].
- Account creation flow: "Create an account" → CCO email → Next → Password → Verify → **"Create a Cisco IQ Account"** page ("Enter a company account name", primary data storage region radio buttons AMER/EMEA/APJC) → "Create account" → Launchpad [Docs text].
- After login: full-page **"Loading…"** spinner at `/ui/` [Demo Nov-2026]. Users with several accounts land in the last-used one [Docs text].
- Screenshot intentionally excluded (it shows the presenter's email address).

#### Account selection `scr-account-selection`

Shown at login for multi-account users and via Profile > **Change**. List of accounts; **"Account Type"** column when partner and customer accounts are mixed [Docs text]. No screenshot.

#### Launchpad (Home) `scr-launchpad`

- Path `/ui/platform-home/overview` [Demo Nov-2026]. Default landing page.
- Rail [Demo Nov-2026]: **Home ›** (switcher), **Launchpad** (active), **Dashboards**, **Cisco Support Tiers**.
- Main column, top to bottom:

| # | Docs (Oct 2026) [Docs screenshot] | Demo (Nov 2026) [Demo Nov-2026] |
|---|---|---|
| 1 | "Welcome, <name>" | "Welcome, <User Name>" |
| 2 | "⌄ Get Started" collapsible card (guided journey) | **Get Started** collapsible row |
| 3 | **"AI Assistant"** card: IQ ring + "How can I help today?", 2x2 suggested prompt tiles ("Summarize assets past Last Date of Support (LDOS).", "Show me my open cases", a syslog `%ROUTING-BGP-5-ADJCHANGE` question, "Are there any advisories related to DHCP?"), input "Ask the AI Assistant a question" with paperclip and send, footer "Assistant can make mistakes. Verify responses." | (not visible) |
| 4 | **"Modules"** card, tiles with icons in purple squares | **"✦ Resilient Infrastructure Playbook for the AI Era"** collapsible, subtitle "Follow each step to ensure your infrastructure is resilient to emerging threats." |
| 5 | | **"Applications"** card: "Unlock personalized, proactive, and predictive insights to enhance decision-making and improve operational efficiency." Tiles: **Assets** (cube icon), **Support**, (more below fold) |

- Tile descriptions [Docs screenshot]: **Assets** "Up-to-date visibility and comprehensive view of assets to optimize utilization, reduce risk, and improve planning"; **Assessments** "Automated security assessments that evaluate device configurations and advisories to identify vulnerable assets"; **Support** "Easily open, monitor, and resolve your Cisco support cases with intelligent insights and proactive recommendations to accelerate issue resolution."
- **Get Started journey** (varies by RBAC) [Docs text]. Admin steps: Connecting Cisco Cloud Products → Adding Service Contracts → Connecting Cisco IQ Link → Managing User Access (at least two users) → Exploring Cisco IQ. General users: Exploring Cisco IQ → Generating Your First AI Report → Asking the AI Assistant a Question.
- Also on Launchpad per docs: **Resources > "Cisco IQ API Docs"**, **Data Lens** entry [Docs text].

![Launchpad in the Nov 2026 demo](screenshots/cisco_live_demo/01_launchpad_home.jpg)
*Launchpad: Welcome, Get Started, Resilient Infrastructure Playbook for the AI Era, Applications card. [Demo Nov-2026]*

![Launchpad with embedded AI Assistant and Modules card](screenshots/official_docs_saas/embedded-ai-assistant.png)
*Launchpad in docs: embedded AI Assistant card and Modules tiles. [Docs screenshot]*

#### Cisco Support Tiers `scr-cisco-support-tiers`

Home rail item [Demo Nov-2026]. Content not shown in any image; presumably the tier/capability matrix from the docs' "Cisco Support Tiers" page (see §2.3) [Inferred].

### 4.2 Dashboards

Rail item "Dashboards" under Home [Demo Nov-2026]. Page title **"Dashboards"** with tabs **"Hardware Planning"** | **"Peer Benchmarks"** [Docs screenshot].

#### Hardware Planning `scr-dashboards-hardware-planning`

Available at all tiers [Docs text]. Widgets [Docs screenshot]:

| Widget | Content (demo values) |
|---|---|
| KPI pair | **29,135** "Hardware assets"; **61,417** "Total hardware items" |
| "Assets With Telemetry Data" | 27,730 Hardware assets; 95% Of hardware assets |
| "Assets Without Telemetry Data" | 1,405 Hardware assets; 5% Of hardware assets |
| "Support Coverage" (pie) | "Covered by s…" 8.4%; "Not covered" 91.6% |
| "Hardware Last Date of Support (LDOS) Outlook" (bar) | Past milestone 1,798; Within 12 months 444; Within 12-24 months 38; Within 24-36 months 2,906 |
| "Assets Past LDOS and Vulnerable" (bubble) | "Assets past LDOS" vs "Vulnerable assets" |
| "LDOS Asset Replacement Priorities" (horizontal bar) | Currently unsupported 1,798; Unsupported in 1… 444; legend Currently unsupported / Approaching LDOS within 12 months / Extended support ending within 12 months |
| "LDOS Asset Replacement Priorities by Product Family" (stacked bar) | Cisco UCS C-Seri… 1,009; Cisco Desk Serie… 546; Cisco Nexus 9000… 123+292; Nexus 2000, Policy and Autom…, 3500, TelePresen… |
| "Top 5 Product Families With Assets Past LDOS" | UCS C 1,009; Desk 546; Nexus 9000 123; Policy and Autom… 37; Nexus 2000 33 |

Every widget has **"Open in Assets"** (opens Inventory pre-filtered) [Docs screenshot] [Docs text].

![Hardware Planning dashboard](screenshots/official_docs_saas/hardware-planning-dashboard.png)
*Dashboards > Hardware Planning. [Docs screenshot]*

#### Peer Benchmarks `scr-dashboards-peer-benchmarks`

Standard+; SaaS only; not for partners [Docs text]. Widgets: **"Your Company Profile"** (filter peers by market segment or vertical), "Telemetry-Enabled Assets", "LDOS Outlook", "Assets with Critical or High-Severity Security Advisories", "Assets with Critical and High-Severity Field Notices", "Assets Past LDOS Affected by Security Advisories"; Filters control; insights typed contextual / gap analysis / goals [Docs text]. Example from a webinar: 50.6% of peers telemetry-enabled vs 70% for the user [Video transcript]. No screenshot.

### 4.3 Playbooks: Resilient Infrastructure Playbook

Entry: "From the Cisco IQ Home page, click Playbooks. The Exposure Assessment tab displays." [Docs text]. In the demo, the playbook appears as a collapsible Launchpad card "Resilient Infrastructure Playbook for the AI Era" [Demo Nov-2026]. Page subtitle: "Three pillars that work as a continuous cycle to keep your infrastructure ready for AI-era threats, grounded in Zero Trust principles. Learn more" [Docs screenshot]. Tabs with icons: **Exposure Assessment** | **Infrastructure Modernization** | **Defense Resiliency** [Docs screenshot].

#### Exposure Assessment tab `scr-playbook-exposure-assessment`

Step cards [Docs screenshot] [Docs text]:
- **"Map the Attack Surface"**: "What to focus on" KPI tiles (e.g., "2,871 (68% of 4,226) Assets without telemetry", "1,387 … Assets without support coverage"), bulleted "Suggested actions" (blue links), pie **"Asset Telemetry Status"**, stacked bar **"Asset Coverage by Importance"** (legend Basic blue, Standard cyan, Signature purple, No support pink-red).
- **"Remediate Critical and High Exposures"**: Critical and High Advisories Count, Affected Assets, "Assets Affected by Importance" chart.
- **"Modernize Legacy Systems"**: KPIs "606 Hardware assets past LDOS", "294 Assets past End of Vulnerability / Security Support"; "Hardware LDOS Outlook" bar; support pie; by-importance bar split by IOS-XE/NX-OS [Docs screenshot].
- **"Future-Proof Your Infrastructure"** (VA guide text): KPI **"Not quantum-ready"**, pie **"Quantum Safe Readiness Status"** (quantum-ready, hardware refresh required, software upgrade required, to be determined, missing asset information, not eligible), bar **"Assets Not-Quantum Ready by Importance"** [Docs text]. The SaaS image named `future-proof-your-infrastructure.png` shows only the "Modernize Legacy Systems" card [Docs screenshot].
- Webinars describe it as a 3-step cycle or as 4 steps (map, prioritize by Importance Critical/High/Medium/Low/Unassigned, upgrade, modernize) [Video transcript]; the four steps are probably cards inside the tabs [Inferred].

![Resilient Infrastructure Playbook](screenshots/official_docs_saas/resilient-infrastructure-playbook.png)
*Playbook tabs and "Map the Attack Surface" card. [Docs screenshot]*

![Future-proof / Modernize Legacy Systems card](screenshots/official_docs_saas/future-proof-your-infrastructure.png)
*"Modernize Legacy Systems" card (SaaS image named future-proof-your-infrastructure). [Docs screenshot]*

#### Infrastructure Modernization tab `scr-playbook-infrastructure-modernization` and IOS-XE upgrade workflow `scr-playbook-iosxe-upgrade-workflow`

Software Upgrade workflow (IOS-XE only, Standard+): **"View upgradeable assets"** → page **"Upgrade IOS-XE Software to Resolve Critical Advisories"** → **"Review"**; four stages **Plan, Prepare, Execute, Verify**; buttons **"Run selected checks"**, **"Run baseline capture"**, **"Re-run post-check"**; confirmation check boxes; later steps locked until confirmed [Docs text] [Video transcript]. Oct 2026 added automation/OS visibility, End of Vulnerability/Security Support chart, automated upgrade checks, IQ Link SCP/SFTP file transfer [Docs text].

#### Defense Resiliency tab `scr-playbook-defense-resiliency`

Tab exists [Docs screenshot]; content not documented.

### 4.4 Reports

Page **"Reports"**, tabs **"Your Reports ⓘ"** | **"Executive Reports ⓘ"** [Docs screenshot].

#### Your Reports `scr-reports-your-reports`

- Card **"Saved Reports"**; toolbar Search, **Filters**, "1 result"; columns **Report Name**, **Description**, **Created**, **Created from**, gear [Docs screenshot].
- Example row: "Non-PHONE Chassis Asset…", "Analysis of 35 assets past Last Dat…", "Apr 24, 2026, 8:17 PM", "Home (AI Assistant)"; row expand chevron and "…" menu (More Options > "Remove") [Docs screenshot] [Docs text].
- Reports are created from AI Assistant "Analyze response" → "Save" → "Save report" window → "View Report" link, or from Insights → "Full Analysis" → "Save" [Docs text].

![Reports page](screenshots/official_docs_saas/reports.png)
*Reports > Your Reports > Saved Reports. [Docs screenshot]*

#### Report detail `scr-reports-report-detail`

Actions [Docs text] [Video transcript]: **"Regenerate"** (creates a snapshot), snapshot date/time **version drop-down**, **"Delete snapshot"**, **"Customize"** (reorder/remove widgets, AI-assisted editing with suggested prompts, review as tracked changes, **"Keep"**), **"Download PDF"**. No screenshot.

#### Executive Reports `scr-reports-executive-reports`

Signature-tier account admins. Growth and Service Review (SR/PSR) PDF reports kept 12 months; SR sections Executive Summary, Case KPIs, SMW Analysis, SLA Analysis [Docs text].

### 4.5 Data Lens (beta, Oct 2026)

#### Data Lens landing `scr-data-lens` and Estate Composition `scr-data-lens-estate-composition`

Entry: "click Data Lens from the Launchpad" [Docs text]. All [Docs text]; no screenshot.
- Landing: summary stats (total hardware assets, without coverage, at/past end of support, without telemetry); **"Estate Composition"** card with **"Explore"**.
- Sankey (Stages / Bands / Ribbons). **Stages** panel: drag to reorder, × to remove, **"Add stage"** drop-down. Default stages: Support Tier, Telemetry Status, Importance, Hardware LDOS Outlook. Optional: Product Family, Coverage Status, Product Type, Role, Location.
- **"Outlook projection"** slider (Today → 3 years, 3 mo / 6 mo milestones) with Play/Pause.
- Filters panel: Match All / Any / None / Not all; Condition / Group / Related records (Data Source Mappings, Coverages); live **CEL** preview; Text mode.
- Band actions: **"Filter on selection"**, **"View Assets"** (opens Inventory pre-filtered).

### 4.6 AI Assistant

#### AI Assistant (full screen / overlay) `scr-ai-assistant`

- Opened from the top-bar AI icon, any **"Ask AI"** button (with page context), or the Launchpad card [Docs text]. Default view full screen; chosen view persists [Docs text].
- Layout [Docs screenshot]: title **"AI Assistant"**; top-right icons new-thread (pencil), view-size toggle ⌄, close ×. Left panel: **"New thread"**, **"Prompt library"**, **"Threads"** grouped by **"Today"** and month (e.g., "August": "Asset Explorer conversation", "Summarize assets past Last Date…"). Centre: IQ ring, "How can I help today?", disclaimer "Start typing to get started. I have limitations and won't always get it right…", 2x2 prompt tiles, input bar at bottom.
- Capabilities [Docs text]: file upload (.txt, .xls, .csv, .jpg, .pdf, .zip, .rar, .7z, .gz, .tar; 100 MB/file, 500 MB/thread); **"Analyze Response"** → chart summary with "Download PDF", "Customize", "Save" (to Your Reports); CSV export of large results (Assets, Configuration, Security Advisories, Security Hardening, Priority Bugs, Certificates, Software Conformance; **not Quantum Readiness**); background tasks for long requests; chat history server-side 1 year (Oct 2026); shows its task breakdown while working [Video transcript]; can create cases and RMAs; PowerPoint output seen in a webinar [Video transcript].
- Restrictions: not available to Cisco Support Resale partners; device-level troubleshooting needs Standard+ and IQ Link v1.2.5+; VA needs a GPU node [Docs text].

![Full-screen AI Assistant](screenshots/official_docs_saas/landing-page.png)
*AI Assistant full screen with threads panel. [Docs screenshot]*

#### Prompt Library `scr-ai-prompt-library`

- Heading **"Prompt library"** with drop-downs **"All ▾"** (Availability: New / All) and **"All topics ▾"**; search **"Try searching for a use case"**; **"Sort by"** (Newest / Most popular) [Docs screenshot] [Docs text].
- 3-column grid of prompt cards; each has title, optional teal **"New"** pill, **copy** and **edit** icons. Examples: "Associate service contracts to my Cisco.com user profile", "Check the status of my RMA.", "Create an RMA.", "Which Cisco product families have the most deviations from configuration best practices?", "What are recommended baseline hardening settings for Cisco devices?" [Docs screenshot].
- Topics [Docs text]: Assessments - Configuration, - Security Advisories, - Security Hardening, - Certificates, - Priority Bugs, **- Quantum** (three pillars "and cryptographic inventory (CBOM) visibility"), - Software Conformance; Assets; Cases; General; Cisco IQ; RMA; Troubleshooting; Validation.

![Prompt library](screenshots/official_docs_saas/prompt-library.png)
*AI Assistant > Prompt library. [Docs screenshot]*

### 4.7 Assets module

Entry: Home menu > Assets, or Launchpad tile [Docs text]. Rail pages (order inferred): Overview, Inventory, Service Contracts, Services EA Summary, End of Life [Docs text].

#### Assets Overview `scr-assets-overview`

Title **"Overview"**, buttons **"Ask AI"** and **"Customize"** top right [Docs screenshot]. Sections and widgets (demo values) [Docs screenshot]:

| Section / widget | Content |
|---|---|
| **Inventory** | 29,189 "Hardware assets"; 61,504 "Total hardware items" |
| **Key Asset Metrics**: "Covered Assets" / "Uncovered Assets" | 2,484 Covered (9% of hardware assets) / 26,705 Uncovered (91%) |
| "Assets Covered by Service Contracts" (bar by Support tier) | Basic 20; Standard 1,131; Signature 628; No support 27,410 |
| "LDOS Outlook" (bar) | Past milestone 1,802; Within 12 months 445; 12-24 mo 38; 24-36 mo 2,909 |
| "Assets With Telemetry Data" / "Assets Without Telemetry Data" | 27,778 (95%) / 1,411 (5%) |
| "Assets With Critical or High Security Advisories" (gauge) | 1% — "Of the 27,778 assets with telemetry data, 369 have critical or high Security Advisories" |
| "Assets by Importance" | "Importance can be evaluated for 306 assets." Low 24, Medium 2, High 5, Critical 275 |
| **Asset Breakdown**: "Top 5 Product Families", "Top 5 Software Versions", "Top 5 Asset Roles" (horizontal bars), plus Top 5 Install-At Locations [Docs text] | e.g., Cisco Desk Serie… 13,7xx; RoomOS 26… 9,589; Roles Core 173, Access 96, Wireless LAN con… 28, DC access 4, Catalyst SD-WAN… 3 ("Roles can be evaluated for 306 assets.") |

Each widget has **"View details"** (opens Inventory filtered) [Docs screenshot] [Docs text]. Customize: drag widgets, delete, "Reset to default", "Save" → "Dashboard Saved" [Docs text].

![Assets Overview](screenshots/official_docs_saas/assets-overview.png)
*Assets > Overview. [Docs screenshot]*

#### Inventory `scr-assets-inventory`

- Title **"Inventory"**, **"Ask AI"** [Docs screenshot].
- Toolbar: Search, **"Filters ▾"**, "61345 results", **"Export"**, **"Saved Filters ▾"** [Docs screenshot].
- AI banner: "✦ Insights  To receive insights, filter your selection to 25,000 Physical Assets or fewer." [Docs screenshot].
- Chart filters row above the table (bar lists for Product Type, Location City; donuts for Role, Importance, Support Tier, Physical Type, with "Other") that stack with search and Filters; toggled via Table Settings "Charts" [Docs text].
- Columns (headers truncated): checkbox, **Name**, Prod… ×3 (Product ID, Product type, Product family [Inferred]), Seri… (Serial), Loca… ×3 (location fields [Inferred]), Tele… (Telemetry, blue check), Cov… (Coverage, blue check), Soft… (Software), R… (Role [Inferred]), gear; row "…" menu [Docs screenshot].
- Default filter "Equipment Type = CHASSIS" (clear it to export everything) [Docs text].
- Actions: **"Edit assets"** → "Edit Selected Assets" panel (admin override of Role/Importance, "Reset to default"); **"Manage Tags"**; row More Options → "Edit tags", **"Create a case"** [Docs text]. Partner accounts: "Customer Name" filter [Docs text].

![Inventory](screenshots/official_docs_saas/inventory.png)
*Assets > Inventory with Insights banner and floating feedback button. [Docs screenshot]*

#### Asset detail `scr-asset-detail`

Tabs **"Details"**, **"Product Alerts"** (Security Advisories, Field Notices), **"Hardware"** (EOL timeline: End of Sale, Last Ship, LDOS), **"Software"** (software EOL timeline); "Ask AI"; "Create a case" (entitlement-validated) [Docs text] [Video transcript]. Details include chassis, serial, contract status, product family, last telemetry signal, data source (e.g., Catalyst Center) [Video transcript]. Reached also via "View full asset details" / "View evaluated asset" links in Assessments [Demo Nov-2026] [Docs screenshot]. No screenshot.

#### In-app case creation `scr-case-create-flow`

Side-panel wizard (Oct 2026). Entry points: Assets > Inventory row/detail, Support > Cases / Your Cases, Help > Open a case > Asset Issue [Docs text]. Steps: **"Select Asset"** → **"Describe Issue"** ("What's wrong with the asset?", check box "Request replacement (RMA)", "Ask AI about this case") → **"Review Case"** (Case Title, auto Severity, Communication Preferences "As soon as possible" / "Scheduled time" / "On standby", "Include recipients") → **"Submit"** [Docs text]. Meraki and non-serialized devices unsupported [Docs text].

#### Service Contracts `scr-assets-service-contracts`, Services EA Summary `scr-assets-services-ea-summary`, End of Life `scr-assets-eol-hardware` / `scr-assets-eol-software`

- Service Contracts: contract summaries and details; tier per contract (Basic / Signature …) [Docs text] [Video transcript]. Known issue Nov 2026: split asset count [Docs text].
- Services EA Summary (Standard+): "Assets Added", "Net Change", "Asset Growth", date-range drop-down [Docs text]. Known issue Nov 2026: "Enterprise Agreement menu is not available" [Docs text].
- End of Life: **Hardware End of Life** and **Software End of Life** pages, each with an Insights panel; LDOS filter past / 12 / 24 / 36 months [Docs text] [Video transcript].

No screenshots for these.

### 4.8 Support module

Entry: Home > Support or Launchpad tile [Docs text]. Rail: Overview, Cases, Your Cases, RMAs, Your RMAs [Docs text]. Shown "(Not running)" in the demo tenant [Demo Nov-2026].

#### Support Overview `scr-support-overview`

Widgets [Docs text]: **Cases Pending Customer Action** (S1/S2 vs S3/S4), **RMAs Pending Returns**, **Draft RMAs**, **Open Cases by Severity**, **Open Cases by Case Status**, **Opened and Closed Cases** (trend). Clicking a bar opens Cases with filters applied (e.g., Case State "Open", Severity "S1"). Support tier filter (Jul 2026). No screenshot.

#### Cases `scr-support-cases` / Your Cases `scr-support-your-cases`

Account-wide vs personal lists. Default filter **"Case State: Open"** (default 90-day filter removed Jul 2026); Case Number column fixed; Search; **"Open a case"** > "Asset issue" / "Cisco IQ issue"; **"Export"** (CSV, max 10,000 rows); More Options → **"Close case"** / **"Reopen case"** (within 14 days) [Docs text].

#### Case detail `scr-support-case-detail`

Tabs **"Summary"**, **"Notes"** ("Add note"; notes cannot be deleted), **"Files"** ("Attach file" redirects to SCM; first file may be an auto-generated log set from Rapid Problem Resolution), **"Associated bugs"** (links to Bug Search Tool), **"Associated RMAs"** ("Contact Cisco logistics"). AI-generated fields carry a **star icon**. "Ask AI" opens the assistant with case context [Docs text] [Video transcript].

#### RMAs `scr-support-rmas` / Your RMAs `scr-support-your-rmas` / RMA detail `scr-support-rma-detail`

Lists with RMA State / Status columns (Jul 2026); detail lets users contact Logistics, see tracking numbers and schedule pickups [Docs text].

#### Report an Issue form `scr-report-issue-form`

From Help > Open a case > Cisco IQ Issue / "Report an Issue": Affected product, Issue type, Issue description, Preferred contact method, Include recipients [Docs text].


### 4.9 Assessments module

Entry: Home menu > Assessments, or Launchpad tile [Docs text] [Demo Nov-2026]. Purpose: "Automated security assessments that evaluate device configurations and advisories to identify vulnerable assets" [Docs screenshot]. Assessment types: Security Advisories, Field Notices, Security Hardening, Configuration, Software (Release) Conformance, Certificates (TLS expiry), Priority Bugs (Oct 2026), Quantum Readiness [Docs text]. Concepts: Assessment (triggered "on demand, on a schedule, or by an event"), Assessment Execution, Finding, Insight, Recommendation, Report [Docs text].

**Rail** (two observed variants):

| # | Docs / VA (Oct 2026) [VA screenshot] | Demo (Nov 2026) [Demo Nov-2026] |
|---|---|---|
| 1 | Assessments › (switcher, alarm-bell icon) | Assessments › |
| 2 | Overview | Overview |
| 3 | Findings by Asset | Findings by Asset |
| — | divider | divider |
| 4 | Security Advisories | Security Advisories |
| 5 | Security Hardening | Security Hardening |
| 6 | Configuration | Configuration |
| 7 | **Quantum Safe Infrastructure** | Field Notices |
| 8 | Field Notices | **Quantum-Safe Infrastructure** |
| 9 | Software Release Conformance | — divider |
| 10 | Certificate Expiration | **Settings** |
| 11 | (Priority Bugs, below crop [Docs text]) | |

Simulator recommendation: use the demo order and labels, optionally exposing Software Release Conformance, Certificate Expiration and Priority Bugs behind a tenant flag (they exist in docs; the demo tenant simply does not show them) [Inferred].

#### Assessments Overview, docs single-page layout `scr-assessments-overview`

Title **"Assessments Overview"**; one long scrolling page [Docs screenshot] [VA screenshot]. Section order: **Security Assessments** → **Quantum Readiness ⓘ** → **Quantum Safe Pillars ⓘ** → **Infrastructure Summary** card → **Other Assessments**.
- Security Assessments: "Security Advisories" (bar, x "Severity" Critical/High, y "Rule violations"; e.g., VA 4 / 53) and "Security Hardening" (bar, Critical…Informational; VA High 12, Medium 55, Low 15), each with **"View details"**.
- Quantum sections: see §6.6.
- Other Assessments: "Configuration" (bar by severity; VA High 27, Medium 201, Low 115, Informational 3), "Field Notices" (Critical 2, High 2, Medium 3, No severity 13), **"Certificate Expiration Outlook"** (x "Expiration timeframe": Expired, Expires in < 3 d…, 4-7 d…, 8-30…, 31-90…, 91-18…, 180+…; y "Certificates expiring"), **"Software Conformance"** (stacked bar by Software type IOS / IOS-XE / IOS XR / NX-OS; legend Conformant, Non-conformant, Inconclusive, Not applicable), "Priority Bugs with Affected Assets by Severity" (SaaS) — each with "View details"; clicking a bar opens the page pre-filtered [Docs screenshot] [VA screenshot] [Docs text].

![Assessments Overview (SaaS docs)](screenshots/official_docs_saas/assessments-overview.png)
*Assessments Overview single-page layout (SaaS, Oct 2026). [Docs screenshot]*

![Assessments Overview (VA)](screenshots/official_docs_virtual_appliance/va-assessments-overview.png)
*Assessments Overview on VA v1.3.0 including Certificate Expiration Outlook and Software Conformance charts. [VA screenshot]*

#### Assessments Overview › Summary tab `scr-assessments-overview-summary`

Demo layout [Demo Nov-2026]: page title **"Overview"**, tabs **Summary | Quantum | Core Network | +** (the "+" adds a custom dashboard tab [Inferred from icon]).
- **Assets** card: two KPI tiles **1,290 "Evaluated"**, **94 "With rule failures"**.
- **Security assessments** section: two side-by-side chart cards with **"View details"**: "Security Advisories Rules With Failed Assets By Severity", "Security Hardening Rules With Failed Assets By Severity" (severity bar charts; bars below the fold).

![Assessments Overview Summary tab](screenshots/cisco_live_demo/03_assessments_overview_summary_tab.jpg)
*Assessments > Overview > Summary tab. [Demo Nov-2026]*

#### Assessments Overview › Quantum tab `scr-assessments-overview-quantum`

Path `/ui/assessments/dashboards/risk-overview` [Demo Nov-2026]. Fully described in §6.6.

#### Assessments Overview › Core Network tab `scr-assessments-overview-core-network`

Tab label seen [Demo Nov-2026]; content never shown. Possibly a custom dashboard created with "+" [Inferred].

#### Findings by Asset `scr-findings-by-asset`

Rail label "Findings by Asset"; docs page title **"Asset Findings"**, demo page title **"Findings by Asset"**. Path `/ui/assessments/evaluated-assets` [Demo Nov-2026]. Lists assets evaluated by any assessment [Docs text].

| Aspect | Docs (Oct 2026) [Docs screenshot] | Demo (Nov 2026) [Demo Nov-2026] |
|---|---|---|
| Toolbar | Search, Filters ▾, N results, Export, Saved Filters ▾, gear | 🔍 Search · **Product type ▾** · **Product family ▾** · **Filters** (funnel) · "5332 results" · **Export** (outlined) |
| Columns | Name, Serial Number, IP Address, Importance ⓘ, Support Tier, Configuration…, Security…, Field Notices…, Security… ⓘ, Prio[rity Bugs]…, more behind gear | **Name** (link), **Imp… ⓘ** (Importance, e.g., "Critical"), **Product ID** (truncated; hover tooltip), **Securi ty…** (Security Advisories count: 60, 20, 32, 21, 30, 9), **Securi ty…** (Security Hardening count: 19, 27, 23, 25), **Configura…** (59, 55, 58, 53, 57), **Field Noti…** (1–3), **Secure communication readiness** (status chip), **Secure e…** (Secure platform readiness), more off-screen (likely Crypto agility readiness [Inferred]), gear |
| Readiness chips | — | ✔ "Quantum ready", ✖ "Not quantum ready", ◐ "Quantum ready (with future software release)" |
| Row action | Name link → asset evaluation page | same; skeleton loader while loading |

Sample Product IDs [Demo Nov-2026]: `WS-C2960X-48TD-L`, `C9300-…`, `C9300L-…`, `C9606R`, `CDB-8U`. Sample names truncated `BGL14…`, `CP-ST…`, `Devic…`. Row count (5,332) exceeds the Overview's 1,290 evaluated assets; unexplained (probably all inventory rows) [Inferred].

![Findings by Asset table](screenshots/cisco_live_demo/04_findings_by_asset_table.jpg)
*Findings by Asset with per-pillar quantum readiness columns. [Demo Nov-2026]*

![Asset Findings (docs)](screenshots/official_docs_saas/asset-findings.png)
*Asset Findings list in the Oct 2026 docs. [Docs screenshot]*

#### Asset evaluation page › Summary tab `scr-asset-evaluation-summary`

Path `/ui/assessments/evaluated-assets/<serial>/summary` (e.g., `SIMDEMONC62`) [Demo Nov-2026].
- Back link **"← Findings By Asset"**; title **"<asset name> Evaluation Results"** (e.g., "Device_48_0_1_61 Evaluation Results"); subtitle = product description ("Catalyst 9300L 48p data ,4×10G Uplink, Base Switch"); **Ask AI** top right.
- Tabs: **Summary | Security Advisories | Security Hardening | Configuration | Field Notices | More ▾** (More contains **Quantum Readiness**; docs list further tabs Software Version, Certificates, Priority Bugs, which presumably sit in More [Inferred]).
- **Asset Info** card with **"View full asset details"** link: Product ID (C9300L-48T-4X), Product type (Switches), IP address (48.0.1.61), Serial number (SIMDEMONC62), Software version (16.12.2), Location (SANTA CLARA,CA,USA), Support tier (`Signature` pink outlined pill), Last collection ⓘ ("6 hours ago").
- **Quantum-readiness summary**: three pillar cards (same as the Quantum Readiness tab, §6.8).

![Asset evaluation Summary tab with More menu](screenshots/cisco_live_demo/05_asset_evaluation_summary_more_menu.jpg)
*Asset evaluation page, Summary tab, More ▾ open showing Quantum Readiness. [Demo Nov-2026]*

#### Asset evaluation page › other assessment tabs `scr-asset-evaluation-assessment-tab`

Tabs Security Advisories, Security Hardening, Configuration, Field Notices (and in More: Software Version, Certificates, Priority Bugs) show that assessment's results for one asset [Docs text]. Content not captured. Simulator: reuse the "Results by rule" pattern of §6.8 with the assessment's own result vocabulary [Inferred].

#### Asset evaluation page › Quantum Readiness tab `scr-asset-quantum-readiness`

See §6.8.

#### Assessment pages (shared template)

All assessment pages share one template [Docs screenshot] [Docs text]: H1 "<Name> Assessment" + "Ask AI"; collapsible **"About the Assessment"** (description + "Show more"); **"Assessment Pre-Conditions"** chip groups "Support Tiers", "Software Types" (with "+N"), "Telemetry Sources"; heading **"Execution Outcome"**; **"Summary"** card ("Rule Evaluation Count", "Entitled Asset Count"); optional **"Deep Insights"** (Signature); **"Rule Evaluations"** card (subtext "The number of assets evaluated by a rule may differ based on its pre-checks.", toolbar, AI Insights banner, table). Drill-down: rule → **rule detail** (`scr-assessment-rule-detail`) → asset → **asset result** page with tabs "Result" + "Asset and Rule Info" (`scr-assessment-asset-result`).

| Screen ID | Assessment | Result vocabulary | Notable columns / features | Evidence |
|---|---|---|---|---|
| `scr-assessment-security-advisories` | Security Advisories (PSIRT; all tiers) | Affected / Potentially Affected (Potentially Affected when telemetry gaps; rationale in Evidence) | CVE detail: plain-English summary, severity, CVSS, CVE, publish/update dates, affected devices | [Docs text] [Video transcript] |
| `scr-assessment-security-hardening` | Security Hardening (vs Cisco OS hardening guides and CISA; Standard/Signature) | Did Not Pass / Passed / Inconclusive / Not Applicable | Columns: Rule ⓘ, Severity ⓘ, **Software Type** (pill e.g. "iosxe"), **Assets Evaluated**, Did Not Pass ⇅, Passed, Inconclusive, Not Applicable, Last Evalua…, gear. Pre-conditions: Standard, Signature; IOS, IOS-XE, AireOS, +2; **Cisco IQ Link, CSPC, CX Cloud Agent**. Summary: Rule Evaluation Count 90, Entitled Asset Count 1768. Evidence shows config line (e.g., Type 7 passwords). Signature: recommendations. | [Docs screenshot] [Video transcript] |
| `scr-assessment-configuration` | Configuration best practices (Standard/Signature) | Did Not Pass / Passed / Inconclusive / Not Applicable | e.g., "81 rules with 30 or more failing assets" | [Docs text] [Video transcript] |
| `scr-assessment-field-notices` | Field Notices (all tiers) | Affected / not | Severity Critical/High/Medium/No severity on Overview | [Docs text] [VA screenshot] |
| `scr-assessment-software-conformance` | Software Release Conformance (vs Cisco Suggested Release; Jul 2026) | Conformant / Non-Conformant / Inconclusive / Not Applicable | Recommended version | [Docs text] |
| `scr-assessment-certificates` | Certificate Expiration (X.509/TLS; Jul 2026) | Expiration within timeframe | "Last Evaluated" column documented here | [Docs text] |
| `scr-assessment-priority-bugs` | Priority Bugs (Sev 1/2 shown Critical/High; daily from BST; Oct 2026) | Affected | Click a severity bar on Overview to filter | [Docs text] |
| `scr-quantum-readiness-assessment` | Quantum Readiness | Did Not Pass / Passed / Unable To Evaluate (Inconclusive) / Not Applicable | See §6.7 | [Docs screenshot] |

![Security Hardening assessment page](screenshots/official_docs_saas/security-hardening.png)
*Security Hardening Assessment: the shared assessment template. [Docs screenshot]*

![Asset and Rule Info tab (Security Hardening example)](screenshots/official_docs_saas/asset-and-rule-information.png)
*Generic asset result page, "Asset and Rule Info" tab. [Docs screenshot]*

#### Assessments Settings `scr-assessments-settings`

Rail item **"Settings"** at the bottom of the Assessments rail [Demo Nov-2026]. Content never shown; not in docs.

### 4.10 Automated Validation Framework `scr-automated-validation-framework`

Listed under "Applications" in the demo's Home menu [Demo Nov-2026]. Not in any public doc. The Prompt Library has a "Validation" topic and the AI Assistant a "Validation" capability [Docs text], which may be related [Inferred]. Content unknown.

### 4.11 System Settings (Account Administrators only)

Entry: Home > System Settings → opens **Account Details** [Docs text]. Shown "(Not running)" in the demo tenant's Home menu [Demo Nov-2026]. **No System Settings screenshots exist; all [Docs text].**

| Screen ID | Page | Content and actions |
|---|---|---|
| `scr-settings-account-details` | Account Details | Account name (only editable field, "Edit"), Account type, Data storage region, Users, Create date, Account admins, Account ID, Last login date |
| `scr-settings-data-connectors` | Data Connectors | Cloud connectors with **"Connect"**: Intersight / Webex (check accounts/orgs → "Connect accounts" / "Connect organizations"), Meraki ("Enter the API Key" → "Connect"), SD-WAN Manager. Cisco IQ Link instances with Edit (rename) and More Options: "Remove Cisco IQ Link", "Edit maintenance", "Edit update schedule" ("Update now"/"Update later"), "Accelerated Support Access" (toggles "Cisco IQ Link Rapid Resolution", "TAC Remote Access"). Legacy collectors (CSPC, CX Agent) only for migrated accounts. Partners: read-only. Community wording "Connections / Data Sources / IQ Link" and status "Connected, Input required" [Secondary]. |
| `scr-settings-add-iq-link` | Add Cisco IQ Link (flow) | "Add Cisco IQ Link" → choose Hypervisor and Version → "Download" OVA/VHD → "Review the full documentation" → "I am ready to pair" → name + Device ID + Claim Code (valid 5 minutes) |
| `scr-settings-service-contracts` | Service Contracts | Choose from contracts the CCO ID is entitled to (no typing numbers): "Add contract and continue", "Add contracts"; one-time GUID consent; assets appear in ~1 h; GUID mismatch detection (Oct 2026) |
| `scr-settings-users` | Identity & Access > Users | "Add User" (User radio, Email, "Select user groups", Role, resource group, "Send invitation email") → Save. More Options: "Edit access", "Send invitation email", "Activate user", "Deactivate user", "Delete". Migrated CX Cloud users must be activated. Read-only for Partner Support accounts. |
| `scr-settings-user-groups` | Identity & Access > User Groups | Default "All account users" (not editable). "Create User Group" → Name/Description → "Manage users" → Role → Resource group → Save |
| `scr-settings-resource-groups` | Identity & Access > Resource Groups | "Create resource group" → "Manage assets"; dynamic collections; not for partners |
| `scr-settings-service-accounts` | Identity & Access > Service Accounts | "Add service account" → one-time secret token; Viewer/Administrator role |
| `scr-settings-partners` | Identity & Access > Partners | "Add partner" → optional "Share administrator contact information" → "Grant login access?" → "I agree…" → "Grant login access". More Options: "Manage sharing preferences", "Revoke access" |
| `scr-settings-tags` | Tags | "Create tag" (key:value) |
| `scr-settings-file-upload` | File Upload | Files tab ("Add File", "Download template", "Upload"; append/delete Oct 2026); Assets tab with Processing Status; data source "Customer Upload" |
| `scr-settings-package-catalog` | Package Catalog | Availability cards; "Download options > Installation packages / Upgrade packages" for IQ Link and Virtual Appliance; ESXi, Hyper-V, KVM/Nutanix |
| `scr-settings-virtual-appliances` | Virtual Appliances | "Add Cisco IQ Tethered" |

### 4.12 User Settings `scr-user-settings`

Profile menu > User Settings: tabs **"Personal Token Management"** ("Add New") and **"Support Case Preferences"** (Oct 2026) [Docs text]. No screenshot.

### 4.13 Virtual Appliance (v1.3.0) differences

| Topic | VA behaviour | Evidence |
|---|---|---|
| Header | Logo, AI icon, "?", divider, profile; **no bell** | [VA screenshot] |
| AI | Ask AI only with a GPU node | [Docs text] |
| Quantum page | Title + blue **"✓ Active"** pill; pre-condition labels "Support tier", "Supported software types", "Telemetry requirements"; "Execution Outcome for Oct 16, 2026, 02:47 AM"; Summary "Rule evaluations 8", "Entitled assets ⓘ 2235"; rule table without "Last Evaluated" | [VA screenshot] |
| Rule detail | "Evaluated on: …"; tiles "Passed", "Didn't pass", "Inconclusive", "Not applicable"; asset table titled "Asset Findings" with Quantum Safe Status as 3rd column | [VA screenshot] |
| Asset result | Breadcrumb "Quantum Readiness Assessment > Evaluation: <Rule>"; H1 "<asset> Result" + "Didn't pass" pill; subtitle "Quantum Readiness: <Rule>"; tabs **"Result"** / **"Asset and Rule Information"**; "Based on inventory collected on …" | [VA screenshot] |
| Overview | Same single-page layout as SaaS docs; 78-asset example | [VA screenshot] |
| Identity | **Identity Providers** page `scr-va-identity-providers`: buttons "Download SP public certificate", "Download SP metadata"; empty state "No identity provider added yet" / "Add an identity provider to get started" / **"Add identity provider"**. SAML (Okta, ADFS, Entra ID), PKI/CBA | [VA screenshot] [Docs text] |
| Appliance console | Text UI `scr-va-console-main-menu`: "Navigation Main Menu"; SYSTEM STATUS "Cisco IQ On-Prem Installed"; CONFIGURATION SETTINGS (IP Address/Mask, Gateway IP, DNS List, Search Domain, NTP List, Hostname); MAIN MENU [1] Configure Network Settings (DISABLED because the platform is installed), [2] Configure System Orchestrator (DISABLED…), [3] System Diagnostics, [4] Help, [5] About, [q] Quit | [VA screenshot] |
| Collection | Wait 5–10 minutes after adding entitlements before starting collection; SLA < 24 h for up to 20,000 devices | [Docs text] |

![VA Identity Providers page](screenshots/official_docs_virtual_appliance/va-idp-home-page.png)
*VA Identity Providers (empty state). [VA screenshot]*

![VA console main menu](screenshots/official_docs_virtual_appliance/va-main-menu.png)
*VA appliance text console. [VA screenshot]*

---

## 5. Common controls and behaviours

| Control | Behaviour (exact labels) | Evidence |
|---|---|---|
| **List toolbar** | Search · "Filters ▾" · "N results" · "Export" · "Saved Filters ▾" · gear. Demo pages add quick-filter drop-downs (e.g., "Product type ▾", "Product family ▾", "Severity ▾", "Result ▾", "Audit focus ▾") before "Filters". | [Docs screenshot] [Demo Nov-2026] |
| **Filters** | Builder: Attribute (e.g., Support Tier, Importance) + Operator ("Contains", "Is", "Is not", "Is empty", "Is not empty") + Value → **"Apply Filter"** | [Docs text] |
| **Saved filters** | "Save filter" → "Name saved filter" window → "Save Filter"; manage via "Saved Filters > Manage saved filters" (Edit / Delete icons); stored per user, per account | [Docs text] |
| **Table Settings (gear)** | Toggle **Charts** and **Insights**; density **"Condensed", "Compact", "Comfy", "Spacious"**; column check boxes; drag-and-drop column order; "The Name column cannot be removed." | [Docs text] |
| **Sorting** | ⇅ on sortable headers (e.g., Severity, Did Not Pass, Rule) | [Docs screenshot] [Demo Nov-2026] |
| **Export** | Export → File type (**.xls** or **.csv**) → row option → File name → column check boxes → Export. Cases export CSV max 10,000. Dashboard graphs cannot be downloaded directly. | [Docs text] [Video transcript] |
| **Chart drill-down** | "View details" / "Open in Assets" / clicking a bar or slice opens the list pre-filtered | [Docs text] [Docs screenshot] |
| **Customize dashboards** | "Customize" → drag-and-drop widgets, Delete icon, "Reset to default", "Save" → toast "Dashboard Saved"; per user across devices. Demo Overview tabs + "+" suggest custom dashboard tabs [Inferred]. | [Docs text] [Demo Nov-2026] |
| **AI Insights banner** | Gradient-bordered banner "✦ Insights:" with AI text (red highlights for problem phrases), expand chevron, thumbs feedback, **"Full Analysis"**; only on select pages; size limits (e.g., ≤ 25,000 physical assets) | [Docs screenshot] [Docs text] |
| **Full Analysis** | Opens graphs/charts/narrative; customize in natural language ("refocus", add, edit, delete, reorder sections) reviewed as tracked changes → "Keep"; **"Download PDF"**; **"Save"** to Your Reports (named; snapshots on "Regenerate") | [Docs text] [Video transcript] |
| **Ask AI** | Opens AI Assistant with page/asset/case context preloaded | [Docs text] [Video transcript] |
| **Deep Insights** | Signature only; up to five AI insight cards; tag "Problem" seen (docs text says Critical/Opportunity/Trend/Positive); detail shows "Deep Insight", "Recommendations", "Source findings" | [Docs screenshot] [Docs text] |
| **Tooltips** | Hover truncated cells/headers to see full text; ⓘ icons explain columns | [Demo Nov-2026] [Docs screenshot] |
| **Skeleton loading** | Grey bar placeholders during table/page loads | [Demo Nov-2026] |
| **Pagination** | Not observed in any image; infinite/virtual scroll or paging unknown | [Inferred] |


---

## 6. Quantum Readiness / PQC assessment: complete reference

**One-line definition.** A deterministic, telemetry-driven capability audit of Cisco hardware and software against Cisco's own post-quantum (PQC) support matrix, grouped into three pillars, benchmarked against a selectable standard (CNSA 2.0 confirmed), producing per-rule pass/fail results, per-asset pillar statuses and a fleet-level remediation mix [Docs text] [Docs screenshot] [Demo Nov-2026] [Inferred]. It answers "which boxes can never become quantum-safe, and what replaces them" well; it does not inspect live traffic flows [Inferred].

### 6.1 Names and aliases

| Name | Where it appears | Evidence |
|---|---|---|
| **Quantum Safe Infrastructure** | Assessments rail item (docs/VA); Jul/Aug 2026 release notes | [VA screenshot] [Docs text] |
| **Quantum-Safe Infrastructure** | Assessments rail item (hyphenated, 2 lines) | [Demo Nov-2026] |
| **Quantum Readiness Assessment** | Assessment page title (SaaS, VA); breadcrumbs; Supported Product List; VA release notes | [Docs screenshot] [VA screenshot] [Docs text] |
| **Quantum Readiness** | Overview heading (docs); asset tab in "More ▾" (demo); Support Tiers; Prompt Library category | [Docs screenshot] [Demo Nov-2026] [Docs text] |
| **Quantum** | Overview tab label | [Demo Nov-2026] |
| **Quantum-safe infrastructure / Quantum-safe pillars / Quantum-safe readiness** | Section headings on the Overview › Quantum tab | [Demo Nov-2026] |
| **Quantum Safe Network Infrastructure Assessment** | First words of "About the Assessment"; an Aug resolved issue | [Docs screenshot] [Docs text] |
| **Quantum Safe Readiness** | Oct 2026 release notes; Feature Overview webinar tab name | [Docs text] [Video transcript] |
| **Quantum Ready Assessment(s)** | FAQ; Cisco Live Jun 2026 blog and press | [Docs text] [Secondary] |
| "Assessments - Quantum" | Prompt Library topic | [Docs text] |

**Simulator labels:** rail "Quantum-Safe Infrastructure"; page title "Quantum Readiness Assessment"; Overview tab "Quantum"; asset tab "Quantum Readiness".

### 6.2 Timeline

| Date | Event | Evidence |
|---|---|---|
| Jun 2, 2026 | Cisco Live: "Quantum Ready Assessment" announced; "evaluates secure communications and secure platforms to determine crypto-agility"; "practical roadmap of recommended actions"; GA planned Jul 2026 | [Docs text] (blog) [Secondary] |
| Jul 2026 | SaaS release: IOS-XE (excl. ASR 1000 / ISR 4000), IOS-XR, NX-OS, ACI, FTD, ASA. **CBOM beta**. | [Docs text] |
| Aug 2026 | + ISR 4000, ASR 1000 ("select models supporting Pre-Shared Keys as an interim migration option"), Catalyst 2960 / 2960-Plus / 2960-CX / 2960-X, Catalyst 6800, 17 more Nexus (NX-OS and ACI). Communication protocols "Not Supported" on hardware now show **hardware refresh + suggested replacement platform** (before: Secure Boot only). Metadata now returns supported software types, tiers, data sources. | [Docs text] |
| Sep 2026 | Fixed generic "To be determined" status. Known issue: rule pages show the asset's overall status (Passed / N/A rules may show "Hardware Refresh Required"). | [Docs text] |
| Oct 2026 | CBOM extended to ASA/FTD; Quantum Readiness prompt category in AI Assistant; VA v1.3.0 ships Quantum Readiness Assessment; docs screenshots (8 rules) | [Docs text] [Docs screenshot] [VA screenshot] |
| Nov 2026 | De-duplication: "noticeably lower finding counts". Cisco Live demo (recorded Nov 9) shows plane-based 16-rule model, Quantum Overview tab, 4-bucket remediation pie, milestone roadmap. | [Docs text] [Demo Nov-2026] |

### 6.3 Eligibility

All three must hold for an asset to be evaluated [Docs screenshot] [Docs text] [Video transcript]:

1. **Tier:** asset on **Standard** or **Signature** support ("that device needs to be on standard or signature level support"). Below that: "not eligible" list [Video transcript]. Signature adds Deep Insights [Docs text].
2. **Telemetry:** **Cisco IQ Link** CLI telemetry (pre-condition chip "Telemetry Sources: Cisco IQ Link"). Legacy CSPC/CX Agent qualification unconfirmed; webinars steer to IQ Link [Docs screenshot] [Video transcript].
3. **Platform / OS:** pre-condition chips "Software Types: IOS-XE, IOS-XR, ASA, +3" = IOS XE, IOS XR, ASA, FTD, NX-OS, NX-OS ACI [Docs screenshot] [Docs text]. Supported Product List: ASA; Catalyst 9000 + older Catalyst 2000/3000/4000/6000; Nexus; IOS-XE; IOS-XR; NX-OS; NX-OS (ACI mode); "SD-WAN Edge (Catalyst 8000 / IOS-XE cEdge; legacy vEdge)"; FTD. **Not listed:** Catalyst 9800 WLC, Industrial Wireless (odd given a Wireless/WiFi rule) [Docs text].

Partners: results "scoped to your organization only" [Docs text]. Infrastructure Summary pie "displays only for higher-tiered assets" [Docs text].

### 6.4 Pillars

| Docs UI label (Oct 2026) | Demo label (Nov 2026) | FAQ / press | Demo "Audit focus" value | Evidence |
|---|---|---|---|---|
| **Quantum Safe Communications** | **Secure communication** (asset and fleet) | secure communications | "Secure communic…" (assumed "Secure communication") | [Docs screenshot] [Demo Nov-2026] [Docs text] |
| **Quantum Safe Products** | **Secure platform** (asset) / **Secure platforms** (fleet) | secure platform | "Secure platform" | same |
| **Crypto Agility** | **Crypto agility** | crypto agility | (not visible; presumably "Crypto agility") [Inferred] | same |

Ordering: docs Communications, Products, Crypto Agility; demo Secure communication, Secure platform(s), Crypto agility.

### 6.5 Rule catalog and its evolution

**Oct 2026 model: 8 rules** (Rule Evaluations table, "8 results") [VA screenshot] [Docs screenshot]:

| Rule (exact label) | Severity | Category | Rule ID |
|---|---|---|---|
| Secure Boot | Critical | Quantum Safe Products | `qr-secure-boot` |
| Secure Shell (SSH) | High | "Quantum Safe …" (Communications [Inferred]) | `qr-ssh` |
| Transport Layer Security (TLS) | High | "Quantum Safe …" | `qr-mgmt-plane-tls` |
| IPsec RFC 9370 | High | "Quantum Safe …" | `qr-ipsec-rfc9370` |
| Encryption Method Swapping | High | **Crypto Agility** | `qr-encryption-method-swapping` |
| Wireless | High | "Quantum Safe …" | `qr-data-plane-l2-wifi` |
| SD-WAN | High | "Quantum Safe …" | `qr-sdwan` |
| MACsec | High | "Quantum Safe …" | `qr-data-plane-l2-macsec` |

**Nov 2026 model: 16 results per asset**, named by network plane [Demo Nov-2026]. Only the 7 failed rules of the demo asset were visible (all **Critical**); the 9 passed rules were never scrolled into view:

| Rule (exact label, demo) | Severity | Result | Audit focus | Rule ID | Likely Oct-2026 ancestor |
|---|---|---|---|---|---|
| Secure boot | Critical | Did not pass | Secure platform | `qr-secure-boot` | Secure Boot |
| Secure Storage | Critical | Did not pass | Secure platform | `qr-secure-storage` | (new) |
| Management Plane: TLS | Critical | Did not pass | Secure communic… | `qr-mgmt-plane-tls` | Transport Layer Security (TLS) |
| Management Plane: TLS (Server) | Critical | Did not pass | Secure communic… | `qr-mgmt-plane-tls-server` | split from TLS [Inferred] |
| Control Plane: Device-to-Device Authentication | Critical | Did not pass | Secure communic… | `qr-ctrl-plane-device-auth` | (new) |
| Data Plane: Layer 2: MACsec/MACSec | Critical | Did not pass | Secure communic… | `qr-data-plane-l2-macsec` | MACsec |
| Data Plane: Layer 2: WiFi | Critical | Did not pass | Secure communic… | `qr-data-plane-l2-wifi` | Wireless |
| 9 passed rules | unknown | Passed | unknown (at least one must be Crypto agility, since that pillar is "Quantum ready" and no failed rule has that focus [Inferred]) | `qr-unknown-passed-01..05` + candidates below | |

**How the two models relate [Inferred].** The demo reorganises the Communications pillar by plane (Management / Control / Data, with Data split by layer), adds platform rules (Secure Storage; Cisco's migration guide also names "trust anchors" alongside secure boot and secure storage [Secondary]) and raises severities to Critical. Of the 8 Oct rules, four map visibly (Secure Boot, TLS, MACsec, Wireless). The other four (SSH, IPsec RFC 9370, SD-WAN, Encryption Method Swapping) are **candidates** for the 9 passed rules, probably renamed by plane (e.g., a management-plane SSH rule; a data-plane Layer 3 IPsec rule). That leaves at least 5 fully unknown rules. Press described secure communications as covering "control plane, management plane and data plane" as early as June 2026 [Secondary], supporting the plane model. Full per-rule data, including IDs for unknown rules, is in `data/pqc_rules_catalog.csv`.

**Rule semantics known.**
- **Secure Boot** description: "Secure Boot serves as the foundation of device integrity, designed to verify that only authenticated, vendor-signed software executes during the startup process. Traditional digital signature schemes used in these checks are vulnerable to quantum computing, which could theoretically allow an attacker to forge signature[s]…" Failure finding: "PQC-based quantum-resistant Secure Boot is not supported." Recommendation: "Secure Boot (PQC Chain of Trust) is not supported. Hardware refresh required for compliance." [Docs screenshot]
- **Encryption Method Swapping** description: "Efficient encryption method swapping facilitates the deployment of new, quantum-resistant algorithms across your network elements through centralized configuration management. As quantum threats evolve, the ability to quickly update your cryptographic primitives is vital to maintaining a robust and modern…" Failure finding: "Efficient Encryption Method Swapping is not supported. Hardware refresh is required." [VA screenshot]
- **IPsec RFC 9370**: RFC 9370 = IKEv2 Multiple Key Exchanges (hybrid ML-KEM); Aug 2026 ASR 1000 PSK "interim migration option" relates [Inferred].
- Pass criteria and algorithm lists (RSA, ECDH, ML-KEM, ML-DSA…) are **not documented** for any rule [Docs text].
- Evidence lines are "Matched on Software Type / Product Family / Product ID": rules behave as **capability lookups** by hardware/software, not configured-cipher inspection (NX-OS ACI collects no crypto commands at all) [Docs screenshot] [VA screenshot] [Inferred].

### 6.6 Fleet dashboard: Assessments Overview › Quantum

This is `scr-assessments-overview-quantum` (demo tab) and the quantum sections of `scr-assessments-overview` (docs single page).

**Demo layout, top to bottom** [Demo Nov-2026]:

**A. Section "Quantum-safe infrastructure" › card "Quantum-Safe Migration Roadmap"**
- Standard selector top right: 🇺🇸 flag + **"CNSA 2.0 ▾"**.
- Left half: ⚠ **"Only 65 of 1,290 total assets are quantum-safe."**; "Today, only 5% of your assets meet quantum-safe standards. By 2030, 95% will require action to become quantum-safe."; progress bar (violet fill ≈5%) with ticks **0% · 25% by Jan 2027 · 50% by Jan 2028 · 75% by Jan 2029 · 100% by Jan 2030**.
- Right half (after divider): pill **"◉ Quantum safety alert"**; **"Most networking assets detected are not quantum-safe."**; "Connect with your Cisco account team to plan hardware refreshes and begin your transition to quantum-safe security."

**B. Section "Quantum-safe pillars"**: three cards, each "ready / total", two-colour bar (teal = Ready, red = Not ready), legend with counts:

| Card | Ready / total | Ready | Not ready |
|---|---|---|---|
| Secure communication | 425 / 1290 | 425 | 865 |
| Secure platforms | 322 / 1290 | 322 | 968 |
| Crypto agility | 469 / 1290 | 469 | 821 |

**C. Section "Quantum-safe readiness" › card "Infrastructure summary"**: pie with outside labels and % chips; hover tooltip (swatch, label, %):

| Slice | % | Colour |
|---|---|---|
| Hardware refresh required | 75% | blue→violet gradient |
| Software upgrade required | 10% | teal |
| Feature activation required | 10% | purple |
| Quantum safe | 5% | coral/red |

**Docs layout (Oct 2026)** [Docs screenshot] [VA screenshot]: heading "Quantum Readiness ⓘ" › card **"Quantum Safe Migration Progress"**, selector **"CNSA 2.0 - NSA /CNSS ⌄"** (blue text); "0 of 1,778 total assets are quantum-ready."; "0% of your assets currently meet quantum-ready standards. 100% will require action to become quantum-ready by 2030."; bar ticks 0/25/50/75/100% captioned **"by Dec 31, 2030"**; pill **"★ Quantum Safe alert"**, "0% of your networking assets are quantum-ready.", "Connect with your Cisco account team to plan hardware refreshes and begin your transition to quantum-ready security." Heading "Quantum Safe Pillars ⓘ": cards "X / Y quantum-ready" (SaaS 0/1,778, 0/1,778, 315/1,454; VA 0/78, 0/78, 32/78) with yellow "Quantum-ready" / red "Not quantum-ready / undetermined" bars. Card "Infrastructure Summary ⓘ" pie: SaaS Hardware refresh required 36% (red) / Not eligible 64% (grey-blue) / To be determined 0%; VA 87% / 8% / 5%.

**Standard selector.** Only CNSA 2.0 is confirmed on screen. A webinar transcript lists "CNSA 2.0, NSA CNSS, Australia, Canada, Japan, India" and says a region selector "defaults to the US" [Video transcript]; Fierce says users "select the applicable standard" per geography [Secondary]. The demo's US flag supports a country-keyed selector [Inferred]. The selection presumably changes target dates and percentages [Inferred]. No doc names ASD, BSI, ANSSI, NCSC or Asian standards.

**Aggregation logic [Inferred].** An asset is "quantum-safe" only if it passes every applicable pillar: demo 65 ≤ min(425, 322, 469); docs 0 quantum-ready although 315 pass Crypto Agility. The demo's "Hardware refresh required 75%" equals Secure platforms not ready (968/1290 = 75.0%), consistent with "secure-platform failure ⇒ hardware refresh". "Quantum safe 5%" = 65/1290. Demo pie has no "Not eligible" slice, so the demo denominator is the evaluated set only.

![Quantum tab: Migration Roadmap and pillars](screenshots/cisco_live_demo/11_overview_quantum_migration_roadmap_pillars.jpg)
*Overview › Quantum tab: Quantum-Safe Migration Roadmap with CNSA 2.0 selector and milestone bar; Quantum-safe pillars. [Demo Nov-2026]*

![Quantum pillar counts and pie (Quantum safe slice)](screenshots/cisco_live_demo/10_overview_quantum_pillar_counts_pie_quantum_safe.jpg)
*Pillar legends with counts and pie tooltip "Quantum safe 5%". [Demo Nov-2026]*

![Infrastructure summary pie, hardware refresh](screenshots/cisco_live_demo/08_overview_quantum_infra_summary_pie_hw_refresh.jpg)
*Infrastructure summary pie, "Hardware refresh required 75%" hovered. [Demo Nov-2026]*

![Infrastructure summary pie, feature activation](screenshots/cisco_live_demo/09_overview_quantum_pie_feature_activation.jpg)
*Infrastructure summary pie, "Feature activation required" hovered. [Demo Nov-2026]*

### 6.7 Quantum Readiness Assessment page `scr-quantum-readiness-assessment`

Reached from the rail item "Quantum Safe Infrastructure" / "Quantum-Safe Infrastructure". The demo never opened this page, so its Nov-2026 look is unknown; the layout below is Oct 2026 [Docs screenshot] [VA screenshot].

1. **Header:** H1 **"Quantum Readiness Assessment"** (VA adds blue "✓ Active" pill); "Ask AI" top right.
2. **"About the Assessment"** (collapsible): "The Quantum Safe Network Infrastructure Assessment provides an automated, comprehensive analysis of your network environment to determine its readiness for the quantum era. As quantum computing introduces emerging threat vectors — including the "Harvest Now, Decrypt Later" risk to data-in-transit and the "Trust[ Now, Forge Later]…" + **"Show more"**.
3. **"Assessment Pre-Conditions ⓘ"**: chips "Support Tiers": Standard, Signature · "Software Types": IOS-XE, IOS-XR, ASA, +3 · "Telemetry Sources": Cisco IQ Link. (VA labels: "Support tier", "Supported software types", "Telemetry requirements".)
4. **"Execution Outcome"** heading (VA: "Execution Outcome for Oct 16, 2026, 02:47 AM").
5. **"Summary"** card: **"Rule Evaluation Count 8"**, **"Entitled Asset Count 1690"** (VA "Rule evaluations 8", "Entitled assets ⓘ 2235"). Doc text says "Rules evaluated, Assets evaluated" (outdated).
6. **"Deep Insights"** (Signature only) with grey "Signature" pill: "Insights are based on data from your 599 Signature tier assets." Horizontal cards with **"Problem"** tag, e.g. "Quantum Safe Products pillar reveals hardware unable to support PQC-based Secure Boot"; "Hardware refresh required for quantum-safe communication protocols due to unsupported capabilities." Up to five insights; docs text says tags Critical / Opportunity / Trend / Positive [Docs text].
7. **"Rule Evaluations"**: subtext "The number of assets evaluated by a rule may differ based on its pre-checks."; toolbar (Search, Filters ⌄, "8 results", Export, Saved Filters ⌄); AI banner "✦ Insights:" (e.g., "The Secure Boot rule, the only Critical severity control among the 8 Findings, has the highest number of assets that did not pass…"; "the Transport Layer Security (TLS) rule records the highest passed asset count… making it the only secure communication con[trol]…"). **Columns (SaaS):** Rule (blue link), Severity ⇅, Category, Did Not Pass, Passed, Unable To Evaluate, Not Applicable, **Last Evaluated** ("Oct 23, 2026"), gear. VA omits Last Evaluated. "Unable To Evaluate" is identical across rules (SaaS 9, VA 329), suggesting assets lacking CLI telemetry [Inferred].

#### Deep Insight detail `scr-qr-deep-insight-detail`

Clicking a Deep Insight card opens a detail view with "Deep Insight", "Recommendations" and "Source findings" (expand a rule to see assets that did not pass) [Docs text]. No screenshot.

![Quantum Readiness Assessment page (SaaS)](screenshots/official_docs_saas/quantum-readiness.png)
*Quantum Readiness Assessment: About, Pre-Conditions, Summary, Deep Insights, Rule Evaluations. [Docs screenshot]*

![Quantum Readiness Assessment page (VA)](screenshots/official_docs_virtual_appliance/va-quantum-readiness-assessment.png)
*VA version with "Active" pill and per-run Execution Outcome timestamp. [VA screenshot]*

![VA rule table with Assessments rail](screenshots/official_docs_virtual_appliance/va-quantum-readiness-rule-filtering.png)
*VA: Assessments rail with "Quantum Safe Infrastructure" selected and the full 8-rule table. [VA screenshot]*

### 6.8 Asset-level Quantum Readiness tab `scr-asset-quantum-readiness`

Path `/ui/assessments/evaluated-assets/<serial>/quantum-readiness`; reached via Findings by Asset › asset › **More ▾ › Quantum Readiness** [Demo Nov-2026]. Header as `scr-asset-evaluation-summary`.

- **"Quantum-readiness summary"**: three cards:

| Card | Status | Icon |
|---|---|---|
| Secure communication | Quantum ready (with future software release) | teal half-filled circle ◐ |
| Secure platform | Not quantum ready | red ✖ |
| Crypto agility | Quantum ready | blue ✔ |

- **"Results for Apr 21, 2026"**.
- **"Summary"** "16 results": tiles **9 Passed** (blue ✔), **7 Did not pass** (red ✖), **0 Inconclusive** (yellow ⚠), **0 Not applicable** (grey ⊘).
- **"Results by rule"**: toolbar 🔍 Search · **Severity ▾** · **Result ▾** · **Audit focus ▾** · **Filters** · "16 results" · **Export**; columns **Rule ↕ · Severity ↕ · Result · Audit focus · ⚙**; rule names link to rule detail (not shown in demo). Result chip red pill "✖ Did not pass"; severity red dot + "Critical".

**Asset pillar status logic [Inferred].** Three states: *Quantum ready*, *Quantum ready (with future software release)*, *Not quantum ready*. The demo device failed 5 communication rules yet shows "Quantum ready (with future software release)", while hardware-bound failures (Secure boot, Secure Storage) give "Not quantum ready". Hypothesis: a pillar is Not quantum ready if any rule failure needs hardware; "with future software release" if all failures are fixable by a future software release; Quantum ready if all pass. Note also that a WiFi rule failed on a wired C9300L switch, which a simulator should mirror rather than "correct".

![Asset Quantum Readiness tab, top](screenshots/cisco_live_demo/06a_asset_quantum_readiness_tab_top.jpg)
*Asset evaluation › Quantum Readiness: pillar summary cards. [Demo Nov-2026]*

![Asset Quantum Readiness summary tiles](screenshots/cisco_live_demo/06_asset_quantum_readiness_summary.jpg)
*Results for Apr 21, 2026: 9 Passed / 7 Did not pass / 0 / 0. [Demo Nov-2026]*

![Asset results by rule](screenshots/cisco_live_demo/07_asset_results_by_rule.jpg)
*Results by rule: the 7 failed plane-based rules, all Critical. [Demo Nov-2026]*

### 6.9 Rule detail `scr-qr-rule-detail`

[Docs screenshot] [VA screenshot]
- Back link **"← Quantum Readiness Assessment"**; H1 rule name ("Secure Boot", "Encryption Method Swapping"); VA "Evaluated on: Oct 7, 2026, 01:24 PM"; Ask AI.
- **"About the Rule"** (collapsible): description + "Show more"; "Severity" (icon + label); "Category" (bold).
- **"Results Summary"** "N results": four stat tiles. SaaS "Did Not Pass", "Passed" (blue ✓), "Inconclusive", "Not Applicable"; VA "Passed ✓", "Didn't pass ⊗" (red), "Inconclusive ⚠" (yellow), "Not applicable ⦸". (Doc text "Pass, Fail, Warning, Error, Not applicable" is outdated.)
- Asset table (VA title "Asset Findings"), standard toolbar. Columns: **Asset ⓘ, Result ⓘ ⇅, Product ID ⓘ, Serial Number ⓘ, IP Address ⓘ, Support Tier ⓘ, Quantum Safe Status ⓘ**, gear (VA order: Asset, Result, Quantum Safe Status, Product ID, Serial Number, IP Address, Support Tier). Result pills: amber "⚠ Inconclusive", red "⊗ Didn't pass". Tier pills outlined: magenta "Signature", blue-violet "Standard". Quantum Safe Status: "Hardware re[fresh required]" or "—".
- Known issue (Sep 2026): Quantum Safe Status column shows the asset's overall status, not the rule's [Docs text].

![Rule detail: Secure Boot (SaaS)](screenshots/official_docs_saas/rule-evaluation-details-for-quantum-readiness.png)
*Rule detail for Secure Boot. [Docs screenshot]*

![Rule detail: Encryption Method Swapping (VA)](screenshots/official_docs_virtual_appliance/va-quantum-readiness-rule-details.png)
*VA rule detail for Encryption Method Swapping. [VA screenshot]*

### 6.10 Asset readiness drill-down, evidence and recommendation

#### Readiness tab `scr-qr-asset-readiness`

SaaS [Docs screenshot]:
- Breadcrumb **"Quantum Readiness Assessment › Secure Boot"**; H1 **"<asset name> Readiness"** + red pill **"⊗ Not ready"**; subtitle **"Quantum Readiness Assessment: Hardware refresh required"**; **"Evaluated on: Oct 19, 2026, 12:26 PM"**.
- Tabs **"Readiness"** (active) | **"Asset and Rule Info"**.
- **"Finding Details"** card: "Based on telemetry collected on Oct 19, 2026, 12:26 PM"; finding "PQC-based quantum-resistant Secure Boot is not supported."; **"Evidence"**: "**Matched on Product Family:** Cisco 4000 Series Integrated Services Routers", "**Matched on Product ID:** <blurred>".
- **"Recommendation"** card: "Secure Boot (PQC Chain of Trust) is not supported. Hardware refresh required for compliance."; sub-panel **"✦ Suggested Actions"**: **"Hardware Refresh Guidance"**, "• **Recommended Platform:** Cisco 8000 Series Secure Router".

VA variant [VA screenshot]: breadcrumb "Quantum Readiness Assessment > Evaluation: Encryption Method Swapping"; H1 "<asset> **Result**" + red "Didn't pass"; subtitle "Quantum Readiness: Encryption Method Swapping"; "Evaluated on: Oct 7, 2026, 1:24 PM"; tabs **"Result"** | **"Asset and Rule Information"**; "Based on inventory collected on Oct 7, 2026, 1:24 PM"; "Efficient Encryption Method Swapping is not supported. Hardware refresh is required."; Evidence "Matched on Software Type: IOS XR", "Matched on Product Family: Cisco ASR 9000 Series Aggregation Services Routers", "Matched on Product ID: ASR-9906".

Webinar corroboration: SSH rule drill-down "this device cannot pass the quantum safe status", hardware needs replacement, evidence matched "software product ID, [product] family and so on" [Video transcript].

![Asset readiness: evidence and recommendation (SaaS)](screenshots/official_docs_saas/asset-finding-details-for-quantum-readiness.png)
*Asset Readiness tab: Finding Details, Evidence, Recommendation, Suggested Actions. [Docs screenshot]*

![Asset result (VA)](screenshots/official_docs_virtual_appliance/va-quantum-readiness-asset-details.png)
*VA asset Result tab for Encryption Method Swapping. [VA screenshot]*

#### Asset and Rule Info tab `scr-qr-asset-rule-info`

"About the Asset": Product ID, Product type, Management IP / IP address, Serial / Serial number, Software Version, Asset Location / Location, Effective Entitlement Tier / Support tier (pill), **"View evaluated asset"** link. "About the Rule": description + "Show more", Severity, Category, Software Type, "References" [Docs screenshot] [VA screenshot].

![Asset and Rule Information (VA)](screenshots/official_docs_virtual_appliance/va-quantum-readiness-asset-and-rule-info.png)
*VA "Asset and Rule Information" tab. [VA screenshot]*

### 6.11 Result states, pillar statuses and remediation buckets

| Layer | Values on screen | Other sources | Evidence |
|---|---|---|---|
| Rule-level counts (assessment page table) | Did Not Pass / Passed / Unable To Evaluate / Not Applicable | same in doc text | [Docs screenshot] |
| Per asset per rule (tiles, pills) | Passed / Did not pass (SaaS "Did Not Pass", VA "Didn't pass") / Inconclusive / Not applicable | doc text "Pass, Fail, Warning, Error, Not applicable" (outdated) | [Docs screenshot] [VA screenshot] [Demo Nov-2026] |
| Asset readiness badge (rule drill-down) | "Not ready" (red) | | [Docs screenshot] |
| Asset pillar status | Quantum ready / Quantum ready (with future software release) / Not quantum ready | | [Demo Nov-2026] |
| Fleet pillar bar | Ready / Not ready (demo); Quantum-ready / Not quantum-ready / undetermined (docs) | | [Demo Nov-2026] [Docs screenshot] |
| Asset Quantum Safe Status / remediation | Hardware refresh required (column, subtitle, pie) | VA guide six statuses: quantum-ready, hardware refresh required, software upgrade required, to be determined, missing asset information, not eligible. SaaS doc: hardware refresh required, to be determined, undetermined, not eligible | [Docs screenshot] [Docs text] |
| Fleet remediation pie | Demo: Hardware refresh required / Software upgrade required / **Feature activation required** / Quantum safe. Docs: Hardware refresh required / To be determined / Not eligible | Press (Fierce): hardware refresh, software update, configuration change, feature activation. FAQ: "safe, need updates or refresh" | [Demo Nov-2026] [Docs screenshot] [Secondary] |

**Simulator remediation model (recommended):** `quantum_safe`, `hardware_refresh_required`, `software_upgrade_required`, `feature_activation_required` (shown in demo pie), plus `to_be_determined`, `missing_asset_information`, `not_eligible` (docs/VA; exclude from the demo-style pie or show as extra slices). **"Configuration change"** has never appeared in any Cisco GUI; keep it out of the UI [Demo Nov-2026] [Docs text] [Secondary].

Documented triggers: hardware refresh for Secure Boot failure, and for communication protocols "Not Supported" on that hardware (with suggested replacement platform) [Docs text]. Software upgrade = capable hardware, release lacks PQC [Inferred]. Feature activation = capability exists but not enabled/licensed [Inferred].

### 6.12 CBOM (beta)

Device cryptographic bill of materials: beta since Jul 2026; Oct 2026 adds ASA/FTD "cipher suites, IKEv1/IKEv2 transform sets and proposals, and ISAKMP policy details" [Docs text]. **No screenshot, page or entry point is documented in any build**, and the demo shows none. Reachable via the AI Assistant "Assessments - Quantum" prompts ("cryptographic inventory (CBOM) visibility") and probably the API [Docs text] [Inferred]. Simulator: if mocked, label it "Beta" and mark it as speculative.

### 6.13 Telemetry commands per OS (IQ Link)

Published by Cisco without any command-to-rule mapping [Docs text]:

| OS family | Crypto-relevant commands collected |
|---|---|
| IOS-XE routers (98) / switches (101) / VSS (69) / Cat4500E (77) | `show crypto ikev2 sa`, `show crypto ipsec sa`, `show crypto pki certificates verbose`, `show crypto session brief`, `show ip http server secure status`, `show ip ssh`, `show license all`/`feature`/`right-to-use`, `show sdwan running-config`, `show platform integrity sign nonce …`, `show system integrity all compliance/measurement/trust_chain nonce …`, `show running-config`, `show version`, `show inventory` |
| C9800 WLC (92) | pki, ssh, integrity commands + `show wireless …` |
| IOS-XR | `show crypto isakmp sa`, `show crypto session`, `show crypto ikev2 sa`, `show crypto ipsec sa`, `show macsec mka session detail`, `show macsec mka summary`, `show ssh server` (NCS + `show ssh session detail`), `show license all` |
| NX-OS | `show ssh ciphers`, `show ssh kexalgos`, `show ssh key types`, `show macsec mka session`, `show macsec policy`, `show license usage` |
| NX-OS (ACI) | only `show inventory`, `show version` |
| ASA (29) | `show crypto ca certificates`, `show crypto ikev2/ipsec/isakmp sa detail`, `show crypto ipsec ikev1 transform set`, `show crypto ipsec ikev2 ipsec proposal`, `show ssl`, `show ssl ciphers` |
| FTD (22) | as ASA (IKE/IPsec/SSL) + `show version system` |
| IOS classic | `show ip ssh`, `show license feature`, `show idprom all` |

Likely rule ↔ command mapping is given per rule in `data/pqc_rules_catalog.csv` [Inferred].

### 6.14 How runs are triggered and how fresh results are

- **No "Run assessment" button.** "Evaluations are performed during telemetry processing; there is no on-demand 'run assessment from the UI' option today"; ad hoc runs tentatively 2HFY27 [Docs text].
- The **Assessments API** "runs point-in-time analyses for selected assets" [Docs text].
- IQ Link collection "24 hours or more" ⇒ a device fix shows up after a day or more [Docs text] [Inferred].
- Freshness signals: SaaS "Last Evaluated" column; VA "Execution Outcome for <timestamp>"; "Evaluated on: …" and "Based on telemetry collected on …" on drill-downs; demo "Results for Apr 21, 2026" and "Last collection 6 hours ago" [Docs screenshot] [VA screenshot] [Demo Nov-2026].

### 6.15 Export, reports and AI

- Table **Export** (.xls/.csv) on Rule Evaluations, rule-detail asset tables, Results by rule, Findings by Asset [Docs screenshot] [Demo Nov-2026]. This is the reliable export path [Inferred].
- **Insights › "Full Analysis"**: refocus (webinar example: "priority order across all severity tiers" for a compliance auditor), save as named report with snapshots, Download PDF [Video transcript] [Docs text].
- **AI Assistant**: "Quantum Readiness" prompt category (Oct 2026); CSV export from chat **omits** Quantum Readiness [Docs text]. EMEA/APJC CLI data goes to US inference [Docs text].
- **Deep Insights** (Signature): see §6.7.
- **Ask AI** on asset and assessment pages preloads context [Demo Nov-2026] [Video transcript].

### 6.16 Known issues and caveats

| When | Issue | Evidence |
|---|---|---|
| Aug 2026 (fixed) | Inconsistent / indeterminate rule status instead of a clear recommendation | [Docs text] |
| Sep 2026 (fixed) | Generic "To be determined" status shown where a definite recommendation was due | [Docs text] |
| Sep 2026 (known) | Rule pages show the asset's overall Quantum Safe status; Passed / N/A rules may display "Hardware Refresh Required" | [Docs text] |
| Nov 2026 | De-duplication lowers finding counts; older screenshots overstate counts | [Docs text] |
| Ongoing | Wireless rule exists, but C9800 WLC is not on the Supported Product List | [Docs text] |
| Ongoing | Large uniform "Unable To Evaluate" counts (missing CLI telemetry) | [Docs screenshot] [Inferred] |
| Demo | Findings by Asset row count (5,332) > evaluated assets (1,290) | [Demo Nov-2026] |

### 6.17 End-to-end workflows

**W1. Assess fleet quantum readiness** (`scr-launchpad` → `scr-home-menu` → `scr-assessments-overview-summary` → `scr-assessments-overview-quantum`)
1. Log in → Launchpad. 2. Click "Home ›" switcher → Applications › **Assessments**. 3. Overview opens on **Summary** (1,290 evaluated / 94 with rule failures). 4. Click tab **Quantum**. 5. Read the **Quantum-Safe Migration Roadmap** (65 of 1,290 quantum-safe; milestones to Jan 2030); choose the standard in **🇺🇸 CNSA 2.0 ▾**. 6. Compare **Quantum-safe pillars** (425 / 322 / 469 of 1,290 ready). 7. Hover the **Infrastructure summary** pie to size the remediation mix (75% hardware refresh, 10% software upgrade, 10% feature activation, 5% safe).

**W2. Drill from rule to device** (`scr-quantum-readiness-assessment` → `scr-qr-rule-detail` → `scr-qr-asset-readiness` → `scr-qr-asset-rule-info` → `scr-asset-detail`)
1. Rail › **Quantum-Safe Infrastructure** → "Quantum Readiness Assessment". 2. Check pre-conditions and Summary; read Deep Insights (Signature). 3. In **Rule Evaluations**, sort by Severity, click **Secure Boot**. 4. In the rule's asset table filter Result = Did not pass; click an asset. 5. **Readiness** tab: Finding Details, Evidence ("Matched on Product Family/ID"), Recommendation, Suggested Actions (Recommended Platform). 6. **Asset and Rule Info** › "View evaluated asset" for inventory context.

**W3. Drill from device to rules** (demo path: `scr-findings-by-asset` → `scr-asset-evaluation-summary` → `scr-asset-quantum-readiness`)
1. Rail › **Findings by Asset**; filter by Product type / Product family; scan the readiness columns. 2. Click a **Name** → "<asset> Evaluation Results". 3. **More ▾ › Quantum Readiness**. 4. Read pillar cards, the 4 outcome tiles, then **Results by rule** filtered by Result / Audit focus; click a rule link for detail.

**W4. Plan remediation and report**
1. From W1/W2, **Export** the failing-asset list (.csv/.xls). 2. On the Rule Evaluations Insights banner choose **Full Analysis**; refocus ("prioritise by Importance and severity"); **Save** as a report; later **Regenerate** to create snapshots and track progress; **Download PDF**. 3. **Ask AI** for a hardware refresh plan (Prompt Library › Assessments - Quantum). 4. "Connect with your Cisco account team" per the alert panel; for refresh candidates the suggested platform (e.g., Cisco 8000 Series Secure Router) is on the Readiness tab. 5. After changes, wait for the next telemetry collection (≥ 24 h) and confirm via Last Evaluated / Evaluated on.

### 6.18 Simulator notes for the quantum feature

- Keep the three label families distinct: rail "Quantum-Safe Infrastructure", page "Quantum Readiness Assessment", tab "Quantum"/"Quantum Readiness".
- Use the demo (16-rule, plane-based, Critical) model as default; optionally offer an "Oct-2026 docs" mode with the 8-rule model and docs labels.
- Enforce consistency: fleet quantum-safe ≤ each pillar's ready count; pie percentages sum to 100; asset pillar statuses derive from rule results (see §6.8 hypothesis).
- Show "Unable To Evaluate / Inconclusive" for assets without IQ Link CLI telemetry, and exclude Basic/No-support assets as not eligible.
- Seed data: `data/simulator_seed_data.json`.


---

## 7. Release and feature timeline (Apr to Nov 2026)

Focus on GUI-visible changes. Source: monthly SaaS release notes and What's New [Docs text], unless tagged otherwise. No May 2026 notes exist.

| Month | GUI-visible changes |
|---|---|
| **Apr 2026** (Rev 1.0, Apr 23) | "Applications": Assets (Asset Criticality Insights, Service Contracts, LDOS Dashboard, Asset Tagging); Assessments (Security Advisories, Security Hardening, Configuration, Field Notices); Support (Case Reporting, Case Lists, Communication Preference Management, Case Notes, Files, Associated Bugs, Associated RMAs, RMA Lists); AI Assistant (free text, contextual, prompt categorization, LDOS summarization, Fast Track Case Resolution, troubleshooting). Report in docs screenshot dated Apr 24, 2026. |
| **Jun 2026** | Advance Notifications; Enhanced Contract Data Availability (Jun 15); **Your Reports** (Jun 12); Customizing Reports. Jun 2: Cisco Live announcements (Quantum Ready Assessment, RIS, air-gapped). |
| **Jul 2026** | "Modules" terminology; **Executive Reports** (PSR PDFs, 12 months); **Peer Benchmarking**; languages (EN/JA/KO/Mandarin/ES via Profile > Language); **Resilient Infrastructure Playbooks** (Jul 24); CSV inventory upload; Services EA Summary; Role/Importance override ("Edit assets"); **Quantum Safe Infrastructure** assessment + CBOM beta; Software Release Conformance; TLS Certificate Expiration; Support: tier filter, default 90-day filter removed, new widgets + Case Trend chart, RMA State/Status columns; Help menu **"Report an Issue"** and reordering; AI Assistant file upload and Cisco IQ feature Q&A; "Potentially affected" advisory status with Evidence [Video transcript]; homepage AI Assistant panel [Video transcript]. VA air-gapped available. |
| **Aug 2026** | Self-service **Webex** data connector (Aug 31); streamlined contract addition; Quantum expanded platforms + hardware-refresh recommendation for "Not Supported" protocols; faster Intersight/Webex/Meraki first collection (1 h); Rapid Problem Resolution via IQ Link. Aug 14: CX Cloud customer telemetry ends. |
| **Sep 2026** | AI Assistant **Prompt Library** (Sep 30); quantum status fixes and known issue (overall status on rule pages). |
| **Oct 2026** (rollout before Nov 17) | **Partner Experience** (Oct 23; Account Type column; Customer Name filter); **APIs GA** (Launchpad > Resources > Cisco IQ API Docs); **Data Lens** beta; playbook enhancements (automation/OS visibility, End of Vulnerability/Security Support chart, automated upgrade checks, SCP/SFTP); **Priority Bugs**; CBOM for ASA/FTD; file upload append/delete; GUID mismatch detection; **User Settings** tabs (Personal Token Management, Support Case Preferences); **in-app case creation** wizard; AI: RMA creation, device-level troubleshooting, 1-year server-side history, long-running tasks, full CSV export, Quantum Readiness prompt category; What's New page redesign. VA v1.3.0 with Quantum Readiness Assessment. Docs screenshot set `forge/oct-2026`. |
| **Nov 2026** (Nov 17/24) | Increased asset visibility (modules, cards, PSUs); File Upload assets treated as telemetry; **de-duplication** of findings (Quantum Readiness, Configuration, Security Hardening). Known issues: Enterprise Agreement menu unavailable; Data Source empty for Installed Base assets; split asset count in Service Contracts. Nov 9 Cisco Live demo shows: Overview tabs (Summary / Quantum / Core Network / +), Findings by Asset quantum columns, asset More › Quantum Readiness tab, 16 plane-based rules, 4-bucket pie, milestone roadmap, flag-based standard selector, right-edge Feedback tab, "(Not running)" module states, Automated Validation Framework [Demo Nov-2026]. |

---

## 8. Reconciled contradictions

Rule: for GUI appearance, the Nov 2026 demo prevails; uncertainty flagged where the demo tenant may be atypical.

| # | Topic | Docs say | Demo / video says | Resolution |
|---|---|---|---|---|
| 1 | Feature name | Rail "Quantum Safe Infrastructure"; page "Quantum Readiness Assessment"; also Quantum Safe Readiness / Quantum Ready Assessment | Rail "Quantum-Safe Infrastructure"; Overview tab "Quantum"; asset tab "Quantum Readiness" | Use demo rail label + docs page title. |
| 2 | Number of rules | 8 rules [VA screenshot] | 16 results per asset, plane-based names [Demo]; webinar "eight criteria" [Video] | 16-rule model is current; 8-rule model is Oct 2026. 9 passed rule names unknown. |
| 3 | Rule severity | Secure Boot Critical, others High | All 7 visible failed rules Critical | Demo prevails; severities of unseen rules unknown. |
| 4 | Rule table column | "Category" | "Audit focus" (asset view) | Demo uses "Audit focus" on the asset tab; assessment-page table in Nov 2026 not seen (flag). |
| 5 | Pillar names | Quantum Safe Communications / Products / Crypto Agility | Secure communication / Secure platform(s) / Crypto agility | Demo labels; same concepts. FAQ/press already used "secure platform". |
| 6 | Overview layout | One long page; quantum sections under "Quantum Readiness" | Tabs Summary / Quantum / Core Network / + | Demo prevails. Docs text even placed quantum widgets inside "Security Assessments". |
| 7 | Roadmap card | "Quantum Safe Migration Progress", "quantum-ready", bar "by Dec 31, 2030" | "Quantum-Safe Migration Roadmap", "quantum-safe", milestones 25% Jan 2027 → 100% Jan 2030 | Demo prevails. Target year 2030 consistent; exact date differs (Dec 31 vs Jan). |
| 8 | Alert pill | "★ Quantum Safe alert"; "0% of your networking assets are quantum-ready." | "◉ Quantum safety alert"; "Most networking assets detected are not quantum-safe." | Demo prevails (text may be data-driven). |
| 9 | Standard selector | "CNSA 2.0 - NSA /CNSS ⌄" on the card | 🇺🇸 "CNSA 2.0 ▾"; transcripts: Australia, Canada, Japan, India; "defaults to US" | Only CNSA 2.0 confirmed; country list [Video]-only. Flag supports country keying [Inferred]. |
| 10 | Pillar bar colours / legend | Yellow "Quantum-ready" / red "Not quantum-ready / undetermined" | Teal "Ready" / red "Not ready" | Demo prevails. |
| 11 | Infrastructure Summary pie | Hardware refresh required / To be determined / Not eligible (docs text adds "undetermined") | Hardware refresh required / Software upgrade required / Feature activation required / Quantum safe | Demo prevails; docs buckets kept as additional statuses. "Feature activation" is now GUI-confirmed; "configuration change" still never seen. |
| 12 | Asset status taxonomy | VA guide: six statuses incl. "software upgrade required", "missing asset information" | Asset pillar states incl. "Quantum ready (with future software release)" | Both layers exist (remediation status vs pillar status). |
| 13 | Rule-level results | Doc text "Pass, Fail, Warning, Error, Not applicable" | Screens: Passed / Did not pass / Inconclusive / Not applicable | Screen labels. "Unable To Evaluate" (table) ≈ "Inconclusive" (tiles) [Inferred]. |
| 14 | Summary labels | Doc text "Rules evaluated / Assets evaluated" | Screens "Rule Evaluation Count / Entitled Asset Count" (VA "Rule evaluations / Entitled assets") | Screen labels. |
| 15 | Deep Insight tags | Critical / Opportunity / Trend / Positive | Screenshot "Problem" | "Problem" observed; full set unverified. |
| 16 | Assessments rail | Includes Software Release Conformance, Certificate Expiration, Priority Bugs; Quantum before Field Notices | Omits those three; Field Notices before Quantum-Safe Infrastructure; adds "Settings" | Demo order; flag that the demo tenant may hide modules (tenant config) [Inferred]. |
| 17 | Asset findings naming | Rail "Findings by Asset", page "Asset Findings" | Rail and page "Findings by Asset"; back link "← Findings By Asset" | Demo prevails. |
| 18 | Launchpad cards | "Modules" card; embedded AI Assistant card; no left rail | "Applications" card; Resilient Infrastructure Playbook card; left rail (Launchpad, Dashboards, Cisco Support Tiers) | Demo prevails, but "Applications" contradicts the Jul 2026 docs rename to "modules": possible demo/lab build (flag). |
| 19 | Header AI icon | AI ring icon in top bar | No AI icon; AI via "Ask AI" | Demo prevails; flag as possible tenant/config difference. |
| 20 | Feedback control | Floating round purple thumbs button | Vertical "Feedback" tab on right edge | Demo prevails. |
| 21 | Home menu | "Home menu > Assets / Assessments / Support / System Settings" | Popover: Home; Applications (Assets, Support, Assessments, Automated Validation Framework); System (System Settings); "(Not running)" states | Demo prevails; AVF and "(Not running)" undocumented. |
| 22 | Asset drill-down tabs | Docs: Readiness / Asset and Rule Info (SaaS); Result / Asset and Rule Information (VA) | Asset evaluation page with More ▾ › Quantum Readiness | Both exist: rule-centric vs asset-centric routes. |
| 23 | Telemetry pre-condition | Quantum page: Cisco IQ Link only; tier footnote names cloud connectors too | Webinars steer to IQ Link | IQ Link required for full coverage. |
| 24 | Wireless coverage | WiFi/Wireless rule exists; C9800 WLC not in product list | WiFi rule failed on a wired C9300L in demo | Unresolved; verify in tenant. |
| 25 | On-demand runs | FAQ: no UI run; concept doc: "triggered on demand…"; API runs point-in-time | — | No UI button; API only. |
| 26 | Results date | Docs results Oct 2026 | Demo results "Apr 21, 2026" though recorded Nov 9, 2026 | Demo tenant uses seeded/static data (flag). |
| 27 | Findings counts | Overview evaluated 1,290 | Findings by Asset 5,332 rows | Unexplained; probably all inventory rows [Inferred]. |
| 28 | Recommended software version | Jul 2026 note snippet ties "recommended version" to quantum assessment | — | Likely belongs to Software Release Conformance [Inferred]. |
| 29 | FAQ staleness | FAQ: partner roles and programmatic export "FY27" | Oct 2026 notes: both shipped | Oct 2026 notes win. |
| 30 | Playbook structure | 3 tabs with step cards | Webinars: 3-step cycle vs 4 steps | Steps are cards inside tabs [Inferred]. |

---

## 9. Known gaps and open questions

1. **Nine passed rule names** of the 16-rule model, their severities and audit focus; whether the assessment page's Rule Evaluations table also changed to 16 plane-based rules in Nov 2026.
2. **Pass criteria** for every rule (algorithms, protocol modes, capability vs configured use).
3. **Full standards list** and each standard's milestones/target date; what the flag selector offers.
4. **Remediation bucket logic** (exact triggers for software upgrade vs feature activation).
5. **Asset pillar status logic** (why five communication failures still give "Quantum ready (with future software release)").
6. **CBOM** UI (none documented anywhere).
7. **Asset "risk score"** mentioned in docs for the asset Quantum Readiness tab; never seen.
8. **Core Network** tab, **Assessments › Settings**, **Automated Validation Framework**, **"(Not running)"** semantics.
9. **Notifications panel** content; **Help menu** exact order; **System Settings** visuals (no images).
10. Whether the demo tenant reflects production SaaS (seeded Apr 2026 data, "Applications" wording, missing rail items, no header AI icon).
11. Pagination behaviour, empty states (other than VA IdP), error states, toasts other than "Dashboard Saved".
12. Rule detail and Export output in the Nov 2026 build; Ask AI responses for quantum.
13. Unretrieved sources likely to settle several gaps: video "Cisco IQ: Quantum ready assessment demo" (2:52), Cisco Live deck BRKCX-1007, demo narration audio (not transcribed).

---

## 10. Source catalog

**Official docs (iq.cisco.com, read 2026-11-28, doc build 2.22.6)**: [Assessments Module](https://iq.cisco.com/docs/saas/getting-started/modules/assessments.html) · [Common Capabilities](https://iq.cisco.com/docs/saas/getting-started/modules/common.html) · [AI Assistant](https://iq.cisco.com/docs/saas/getting-started/modules/ai-assistant.html) · [Assets](https://iq.cisco.com/docs/saas/getting-started/modules/assets.html) · [Support](https://iq.cisco.com/docs/saas/getting-started/modules/support.html) · [Dashboards](https://iq.cisco.com/docs/saas/getting-started/dashboards.html) · [Playbooks](https://iq.cisco.com/docs/saas/getting-started/playbooks.html) · [Data Lens](https://iq.cisco.com/docs/saas/getting-started/data-lens.html) · [Reports](https://iq.cisco.com/docs/saas/getting-started/reports.html) · [Getting Started](https://iq.cisco.com/docs/saas/getting-started/getting-started.html) · [Partner Getting Started](https://iq.cisco.com/docs/saas/getting-started/partner-getting-started.html) · [Onboarding](https://iq.cisco.com/docs/saas/getting-started/onboarding.html) · [User Settings](https://iq.cisco.com/docs/saas/getting-started/user-settings.html) · [System Settings](https://iq.cisco.com/docs/saas/getting-started/system-settings/index.html) (+ sub-pages) · [Support Tiers](https://iq.cisco.com/docs/saas/support-tiers.html) · [FAQ](https://iq.cisco.com/docs/faq.html) · [Supported Product List](https://iq.cisco.com/docs/supported-product-list.html) · [IQ Link Getting Started](https://iq.cisco.com/docs/link/getting-started/link-getting-started.html) · [IQ Link Telemetry Commands](https://iq.cisco.com/docs/link/link-telemetry-commands.html) · Release notes [Apr](https://iq.cisco.com/docs/saas/release-notes/april-2026.html), [Jun](https://iq.cisco.com/docs/saas/release-notes/june-2026.html), [Jul](https://iq.cisco.com/docs/saas/release-notes/july-2026.html), [Aug](https://iq.cisco.com/docs/saas/release-notes/august-2026.html), [Sep](https://iq.cisco.com/docs/saas/release-notes/september-2026.html), [Oct](https://iq.cisco.com/docs/saas/release-notes/october-2026.html), [Nov](https://iq.cisco.com/docs/saas/release-notes/november-2026.html) · [What's New](https://iq.cisco.com/docs/saas/whats-new/index.html) · [VA Ops Guide v1.3.0](https://iq.cisco.com/docs/virtual-appliance/operations/operations-guide-v1.3.0.html) · [VA RN v1.3.0](https://iq.cisco.com/docs/virtual-appliance/release-notes/release-notes-v1.3.0.html) · [CX Cloud EoA notice (PDF)](https://www.cisco.com/c/dam/en/us/support/docs/cx/cx-cloud/CX-Cloud-End-of-Availability-Announcement.pdf).

**Official screenshots (local copies)**: `screenshots/official_docs_saas/` (17 PNGs, prefix `https://iq.cisco.com/docs/assets/images/saas/getting-started/forge/oct-2026/`), `screenshots/official_docs_virtual_appliance/` (8 PNGs, prefix `https://iq.cisco.com/docs/assets/images/virtual-appliance/operations-v1.3.0/`).

**Cisco Live demo**: on-demand session recording, demo segment by Tim Szigeti (~58:00–1:01:00), recorded 2026-11-09; extraction in `sources/demo_extraction/cisco_live_demo_extraction.md`; 12 frames in `screenshots/cisco_live_demo/`. Audio not transcribed.

**Videos (official; transcripts/chapters only)**

| Video | Date | Quantum timestamps |
|---|---|---|
| [Cisco IQ in Action: Applications, Assessments, and Support](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-in-action-applications-assessments-and-support.html) | 2026-09-25 | 15:20–24:50 (pillars, pre-conditions, region selector, not-eligible list, Full Analysis refocus) |
| [Cisco IQ Fundamentals: Turning Insights into Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-fundamentals-turning-insights-into-action.html) | 2026-10-28 | 18:10–25:35 (standards selector ~19–21 min; eligibility ~21:58); Help 11:37; Playbook 35:35–39:10 |
| [Cisco IQ July 2026 Quantum Risk](https://www.cisco.com/c/en/us/customer-success/video/demo/cisco-iq-july-2026-quantum-risk.html) | 2026-09-03 | 01:13, 01:47 (eight criteria), 02:08 |
| [Cisco IQ: Feature Overview and Business Value](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-feature-overview-and-business-value.html) | 2026-08-20 | 17:47 slides; 36:49–37:10 live rule list |
| [South Cisco IQ Office Hours – October](https://www.cisco.com/c/en/us/customer-success/video/webinar/south-cisco-iq-office-hours-october.html) | 2026-10-22 | 20:17–20:58 SSH drill-down; 33:03 EMEA inference |
| [Cisco IQ: Quantum ready assessment demo](https://video.cisco.com/detail/video/6401931718112) | n/a (2:52) | not retrieved |

**Press, partner, analyst, community [Secondary]**: [Cisco Blogs 2026-06-02](https://blogs.cisco.com/customerexperience/cisco-iq-scaling-secure-resilience) (Cisco, read in full) · [Cisco DevNet blog 2026-10-23](https://blogs.cisco.com/cisco-devnet/how-cisco-iq-powers-continuous-compliance-for-pci-dss-4-0-and-quantum-readiness/) · [Cisco Newsroom Jun 2026](https://newsroom.cisco.com/c/r/newsroom/en/us/a/y2026/m06/cisco-unveils-agentic-platform-for-operating-and-defending-critical-it-infrastructure.html) · [Fierce Network](https://www.fierce-network.com/cloud/cisco-iq-takes-aim-aging-infrastructure-and-quantum-risk) · [Network World Oct 2026](https://www.networkworld.com/article/4240556/cisco-taps-ai-partners-to-modernize-it-operations-and-fortify-network-security.html) · [WWT](https://www.wwt.com/blog/cisco-got-serious-about-pqc-at-cisco-live-2026) · [HyperFRAME](https://hyperframeresearch.com/2026/06/03/cisco-live-2026-cisco-cloud-control-agenticops-securing-and-automating-the-modern-ai-enterprise/) · [Techzine](https://www.techzine.eu/blogs/infrastructure/136039/cisco-iq-adds-brains-and-a-face-to-cx/) · [Packet Pushers](https://packetpushers.net/blog/cisco-iq-brings-ai-to-cisco-tech-support-professional-services-and-vars/) · [Diginomica](https://diginomica.com/trust-word-cisco-positions-growth-europe) · [Cisco Design Zone Quantum-Ready Migration Guide](https://www.cisco.com/c/en/us/td/docs/solutions/CVD/Campus/Quantum-Ready-Migration-Guide.html) · [Cisco Community: IQ Link failure](https://community.cisco.com/t5/cisco-iq/cisco-iq-link-failure/m-p/5561278/highlight/true).

Full source notes: `sources/research_report_docs_based.md` and `sources/research_notes/*.md`.
