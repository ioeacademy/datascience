# Cisco IQ knowledge package

**Information as of:** 2026-11-28
**Subject:** Cisco IQ (iq.cisco.com), Cisco's AI-powered support and customer-experience portal and successor to CX Cloud, with in-depth coverage of the **Quantum Readiness (post-quantum cryptography) assessment**.

## Purpose

This package describes the Cisco IQ GUI and its functions as they are in the **latest observed version (November 2026)**. Its main use is to let developers build a simulator that is identical to that version. It also works as a reference for anyone who needs to understand the product.

It describes only what Cisco IQ does and shows. It proposes no features or designs. Anything the evidence does not show is listed as a gap, not filled in.

## How to read it

1. Start with **`01_Cisco_IQ_GUI_and_Functionality_Guide.md`**:
   - §1 is the executive summary.
   - §3 covers the global shell and the full navigation tree.
   - §4 goes screen by screen.
   - §6 is the complete Quantum Readiness reference.
   - §8 resolves contradictions between sources.
   - §9 lists the gaps.
2. Use the files in `data/` for machine-readable work. **Screen IDs** (`scr-…`) and **rule IDs** (`qr-…`) are stable and shared across the guide, `data/screen_inventory.csv`, `data/navigation_map.json`, `data/pqc_rules_catalog.csv` and `data/simulator_seed_data.json`.
3. Go to `sources/` when you need the underlying research notes and citations.

**The latest version is the spec.**
- The Nov 2026 Cisco Live demo defines GUI appearance and labels.
- The Nov 2026 release notes define capabilities.
- Where no Nov 2026 visual exists for a screen, the most recent official screenshot (Oct 2026) is given as the "last documented" state.
- Older variants appear only in "Superseded (older-version notes)" items.

## Folder tree

```
cisco_iq_knowledge_package/
├── 00_README.md                                  This index
├── AGENTS.md                                     Entry point and rules for AI agents (spec = latest version, no invented features)
├── MANIFEST.json                                 Every file with size, SHA-256 and description
├── exports/                                      Guide as self-contained HTML (images embedded) and PDF (74 pages)
├── 01_Cisco_IQ_GUI_and_Functionality_Guide.md    Master guide: context, shell, every screen, common controls,
│                                                 Quantum Readiness reference, timeline, contradictions, gaps, sources
├── data/
│   ├── navigation_map.json        App navigation tree (modules → rail → tabs → sub-views) with screen_id, URL paths, evidence
│   ├── screen_inventory.csv       One row per screen (78): id, module, screen, url_path, key elements, actions, screenshots, evidence
│   ├── pqc_rules_catalog.csv      Quantum Readiness rules (current 16-rule model + superseded 8-rule model), keyed by rule_id
│   ├── simulator_seed_data.json   Values seen in the demo and docs, shaped by screen; invented values listed under "_synthetic"
│   └── glossary.md                One-line definitions of Cisco IQ and PQC terms
├── screenshots/
│   ├── cisco_live_demo/           12 frames from the Cisco Live demo recorded 2026-11-09 (latest GUI; seeded demo tenant)
│   ├── official_docs_saas/        17 images from the iq.cisco.com SaaS Getting Started guide (Oct 2026 image set)
│   └── official_docs_virtual_appliance/  8 images from the Virtual Appliance v1.3.0 Operations Guide (Oct 2026)
└── sources/
    ├── research_report_docs_based.md          Docs, videos and blogs research report (Oct 2026 docs basis)
    ├── demo_extraction/cisco_live_demo_extraction.md   Screen-by-screen extraction of the Nov 2026 demo
    └── research_notes/
        ├── official_gui_docs.md               Official docs: navigation, pages, admin, release history
        ├── screenshots_and_pqc_rules.md       Layout read from official screenshots; the 8 quantum rules
        ├── pqc_assessment_functionality.md    Quantum assessment functionality (mostly search-snippet sources)
        ├── videos_and_demos.md                Official webinar/demo catalog with timestamps
        ├── platform_architecture_context.md   Lineage, data collection, access model, AI, APIs, residency
        └── unofficial_blogs_community.md      Press, partner, analyst and community sources
```

## Evidence tags

| Tag | Meaning |
|---|---|
| **[Demo Nov-2026]** | Read from the Cisco Live demo recording (2026-11-09). This is the spec for GUI appearance. |
| **[Docs screenshot]** | Official SaaS docs screenshot (Oct 2026 image set) |
| **[VA screenshot]** | Official Virtual Appliance v1.3.0 screenshot |
| **[Docs text]** | iq.cisco.com doc text (Getting Started, release notes, FAQ, Support Tiers, product list, IQ Link docs) |
| **[Video transcript]** | Official Cisco webinar/demo, known from its auto-generated transcript or chapters |
| **[Secondary]** | Press, partner, analyst or community source |
| **[Inferred]** | Reasoning about observed data by the package authors. Never an invented feature. |

## Top 10 key facts

1. **Cisco IQ replaced CX Cloud.** It was announced on Nov 4, 2025, and CX Cloud customer telemetry stopped on Aug 14, 2026. It is free with a Cisco Support contract. Features are entitled **per asset by support tier**: No Support, Basic, Standard or Signature.
2. **Deployment modes:** SaaS (with the on-prem **Cisco IQ Link** collector), an on-prem air-gapped or tethered **Virtual Appliance** (v1.3.0, own UI, AI only with a GPU node), and **APIs** (GA Oct 2026).
3. **Shell (Nov 2026):**
   - The top bar has the "cisco IQ" logo, a bell with a badge, Help "?", and the profile showing user name over account name. There is no global search and no AI icon.
   - Every page has a left rail. Its top button is the module switcher, which opens the **Home menu** (Home; Applications: Assets, Support, Assessments, Automated Validation Framework; System: System Settings).
   - Each page has an **Ask AI** button, and a **Feedback** tab sits on the right edge.
4. **Assessments rail (Nov 2026):** Overview, Findings by Asset | Security Advisories, Security Hardening, Configuration, Field Notices, **Quantum-Safe Infrastructure** | Settings. The Overview has tabs **Summary / Quantum / Core Network / +**.
5. **Quantum assessment names:**
   - The rail label is "Quantum-Safe Infrastructure", the Overview tab is "Quantum", and the asset tab is "Quantum Readiness" (under More ▾).
   - The assessment page title is "Quantum Readiness Assessment".
   - Other names in docs and press include Quantum Safe Readiness and Quantum Ready Assessment.
6. **Pillars:** **Secure communication**, **Secure platform(s)** and **Crypto agility**. The asset-level statuses are Quantum ready, Quantum ready (with future software release) and Not quantum ready.
7. **Rules:** each asset has **16 rules**, named by network plane:
   - Seven names have been seen, all Critical: Secure boot; Secure Storage; Management Plane: TLS; Management Plane: TLS (Server); Control Plane: Device-to-Device Authentication; Data Plane: Layer 2: MACsec/MACSec; Data Plane: Layer 2: WiFi.
   - The other nine names are unknown.
   - These 16 rules replaced the 8-rule model of Oct 2026.
8. **Fleet quantum dashboard** (Overview › Quantum):
   - A **Quantum-Safe Migration Roadmap** card with a 🇺🇸 **CNSA 2.0** standard selector. CNSA 2.0 is the only standard confirmed.
   - Milestones run from 25% by Jan 2027 to 100% by Jan 2030.
   - The pillar cards show ready and not-ready counts.
   - An **Infrastructure summary** pie shows Hardware refresh required, Software upgrade required, Feature activation required and Quantum safe.
9. **Eligibility and running:**
   - An asset needs Standard or Signature tier, Cisco IQ Link CLI telemetry and a supported OS (IOS-XE, IOS-XR, NX-OS, NX-OS ACI, ASA, FTD, plus Catalyst and SD-WAN Edge per the product list).
   - The engine is deterministic, and there is no "Run" button: results refresh during telemetry processing, with IQ Link collecting every 24 hours or more.
   - Signature adds AI **Deep Insights**.
10. **Evidence and remediation:**
    - Findings show evidence lines such as "Matched on Product Family / Product ID / Software Type", so rules act as capability lookups.
    - Hardware-refresh recommendations name a replacement platform, for example "Cisco 8000 Series Secure Router".
    - The CBOM has been in beta since Jul 2026, but no CBOM screen is documented.
