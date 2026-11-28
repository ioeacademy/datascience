# Cisco IQ glossary

As of 2026-11-28. Labels in **bold** are exact on-screen or doc labels. Tags as in the main guide ([Demo Nov-2026], [Docs screenshot], [VA screenshot], [Docs text], [Video transcript], [Secondary], [Inferred]).

| Term | Definition |
|---|---|
| **Cisco IQ** | Cisco's AI-powered customer-experience and support portal at iq.cisco.com; successor to CX Cloud; included with a Cisco Support contract [Docs text]. |
| **CX Cloud** | Predecessor portal (SaaS only). Customer telemetry updates stopped Aug 14, 2026 [Docs text]. |
| **SNTC** | Smart Net Total Care; legacy portal with no direct migration path to Cisco IQ [Docs text]. |
| **Module** / **Application** | A top-level area (Assets, Assessments, Support, …). Docs say "modules" (Jul 2026 on); the Nov-2026 Home menu and Launchpad say **"Applications"** [Docs text] [Demo Nov-2026]. |
| **Home menu** | Popover opened from the rail's module switcher; groups Home, Applications, System [Demo Nov-2026]. |
| **Module switcher** | Boxed top item of every left rail ("Home ›", "Assessments ›") that opens the Home menu [Demo Nov-2026]. |
| **(Not running)** | State shown with ⊘ next to a module in the Home menu; meaning undocumented [Demo Nov-2026]. |
| **Launchpad** | Default Home landing page (`/ui/platform-home/overview`) [Demo Nov-2026]. |
| **Get Started** | Collapsible guided journey on the Launchpad; steps vary by role [Docs text]. |
| **Automated Validation Framework** | Application listed in the Nov-2026 Home menu; not in public docs; content unknown [Demo Nov-2026]. |
| **Dashboards** | Home area with tabs **Hardware Planning** (LDOS planning, all tiers) and **Peer Benchmarks** (Standard+, SaaS) [Docs screenshot] [Docs text]. |
| **Cisco Support Tiers** | Home rail item [Demo Nov-2026]; also the docs page listing capabilities per tier. |
| **Support tier** | Per-asset entitlement level: No Support, Basic, Standard, Signature; cumulative [Docs text]. |
| **Signature** | Highest tier; adds deep insights, recommendations, Executive Reports. Shown as a magenta outlined pill [Docs text] [Demo Nov-2026]. |
| **Standard** | Tier adding most AI insights, incl. Quantum Readiness insights; blue-violet outlined pill [Docs text]. |
| **Resilient Infrastructure Playbook** | Guided playbook with tabs Exposure Assessment, Infrastructure Modernization, Defense Resiliency; Launchpad card "Resilient Infrastructure Playbook for the AI Era" [Docs screenshot] [Demo Nov-2026]. |
| **RIS** | Resilient Infrastructure Services, the Cisco services offer behind the playbook (Jul 2026) [Docs text]. |
| **Data Lens** | Beta (Oct 2026) estate explorer with an "Estate Composition" Sankey and "Outlook projection" slider [Docs text]. |
| **CEL** | Common Expression Language; Data Lens filters show a live CEL preview [Docs text]. |
| **Your Reports** | Saved AI analyses with snapshots (Regenerate, Delete snapshot, Customize, Download PDF) [Docs screenshot] [Docs text]. |
| **Executive Reports** | Signature-only PDF Growth and Service Review reports, kept 12 months [Docs text]. |
| **Snapshot** | Version of a saved report created by **Regenerate** [Docs text]. |
| **AI Assistant** | Conversational assistant (full screen) with New thread, Prompt library, Threads [Docs screenshot]. |
| **Ask AI** | Outlined page-level button that opens the AI Assistant with page context [Demo Nov-2026]. |
| **Prompt library** | Catalog of reusable prompts with topic filter (incl. "Assessments - Quantum"), New/All, Sort by, copy/edit [Docs screenshot]. |
| **Insights** | AI banner ("✦ Insights:") summarising the data on a page; offers **Full Analysis** [Docs screenshot]. |
| **Full Analysis** | Expanded AI report from an Insights banner; customizable in natural language, savable to Your Reports, downloadable as PDF [Docs text] [Video transcript]. |
| **Deep Insights** | Signature-only AI insight cards on assessment pages (e.g., tag "Problem"); detail shows Deep Insight, Recommendations, Source findings [Docs screenshot] [Docs text]. |
| **Analyze Response** | AI Assistant action that builds a chart summary from an answer (Download PDF, Customize, Save) [Docs text]. |
| **Assessment** | Deterministic rule-based evaluation of assets (not LLM-based) run during telemetry processing [Docs text]. |
| **Findings by Asset** | Assessments page listing evaluated assets with per-assessment counts and quantum readiness columns (`/ui/assessments/evaluated-assets`) [Demo Nov-2026]. Older title "Asset Findings". |
| **Evaluation Results** | Per-asset page "<asset> Evaluation Results" with assessment tabs [Demo Nov-2026]. |
| **Rule Evaluations** | Table of rules on an assessment page with pass/fail counts [Docs screenshot]. |
| **Audit focus** | Column/filter in the asset Quantum Readiness rule table giving a rule's pillar [Demo Nov-2026]. Older column name "Category". |
| **Execution Outcome** | Section heading on assessment pages; VA shows "Execution Outcome for <timestamp>" [Docs screenshot] [VA screenshot]. |
| **Entitled Asset Count** | Number of assets entitled to an assessment (Summary card) [Docs screenshot]. |
| **Unable To Evaluate / Inconclusive** | Result when an asset could not be evaluated (likely missing telemetry) [Docs screenshot] [Inferred]. |
| **Quantum Readiness** | Cisco IQ's post-quantum cryptography assessment; rail "Quantum-Safe Infrastructure", Overview tab "Quantum", asset tab "Quantum Readiness" [Demo Nov-2026]. |
| **Quantum-Safe Infrastructure** | Assessments rail label for the quantum assessment [Demo Nov-2026]. |
| **Quantum Readiness Assessment** | Title of the quantum assessment page [Docs screenshot]. |
| **Quantum Ready Assessment** | Launch (Jun 2026) / FAQ name for the same feature [Docs text]. |
| **PQC** | Post-quantum cryptography: algorithms believed secure against quantum computers. |
| **Harvest Now, Decrypt Later** | Threat of recording encrypted traffic today for future quantum decryption; cited on the assessment page [Docs screenshot]. |
| **Trust Now, Forge Later** | Threat of future forged signatures (e.g., boot images); cited on the assessment page [Docs screenshot] [Video transcript]. |
| **Secure communication** | Quantum pillar covering management-, control- and data-plane protocols [Demo Nov-2026]. Older label "Quantum Safe Communications". |
| **Secure platform(s)** | Quantum pillar covering hardware trust (Secure boot, Secure Storage) [Demo Nov-2026]. Older label "Quantum Safe Products". |
| **Crypto agility** | Quantum pillar for the ability to swap cryptographic algorithms [Demo Nov-2026]. |
| **Quantum ready (with future software release)** | Asset pillar status shown with a teal half-filled circle [Demo Nov-2026]. |
| **Quantum-Safe Migration Roadmap** | Card on the Overview › Quantum tab with % quantum-safe and milestones to Jan 2030 [Demo Nov-2026]. |
| **Infrastructure summary** | Pie of remediation buckets: Hardware refresh required, Software upgrade required, Feature activation required, Quantum safe [Demo Nov-2026]. |
| **CNSA 2.0** | NSA Commercial National Security Algorithm Suite 2.0; the only standard confirmed in the quantum standard selector [Demo Nov-2026] [Docs screenshot]. |
| **NSA / CNSS** | US National Security Agency / Committee on National Security Systems; appeared in the older selector label "CNSA 2.0 - NSA /CNSS" [Docs screenshot]. |
| **RFC 9370** | IKEv2 Multiple Key Exchanges; named in the older rule "IPsec RFC 9370" [VA screenshot]. |
| **ML-KEM** | NIST post-quantum key-encapsulation standard (FIPS 203); relevant context, not named in the Cisco IQ GUI. |
| **PPK** | Post-quantum pre-shared key (RFC 8784); Aug 2026 notes mention pre-shared keys as an interim option for ASR 1000 [Docs text]. |
| **MACsec** | IEEE 802.1AE Layer 2 encryption; rule "Data Plane: Layer 2: MACsec/MACSec" [Demo Nov-2026]. |
| **Secure Boot** | Hardware/firmware integrity check of signed software at start-up; rule "Secure boot" [Demo Nov-2026]. |
| **Matched on Product Family / Product ID / Software Type** | Evidence lines on quantum findings, showing capability lookups [Docs screenshot] [VA screenshot]. |
| **Hardware Refresh Guidance** | Suggested Actions sub-panel naming a "Recommended Platform" [Docs screenshot]. |
| **CBOM** | Cryptographic Bill of Materials; device crypto inventory, beta since Jul 2026, ASA/FTD fields added Oct 2026; no GUI screen documented [Docs text]. |
| **Cisco IQ Link** | On-prem VM collector (SSH/SNMP, Catalyst Center API); required telemetry source for Quantum Readiness [Docs text] [Docs screenshot]. |
| **Data Connectors** | System Settings page for cloud connectors and IQ Link instances [Docs text]. |
| **Cloud connectors** | Intersight, Meraki Dashboard, Catalyst SD-WAN Manager, Webex Control Hub integrations [Docs text]. |
| **CSPC / CX Agent** | Legacy CX Cloud collectors, kept only for migrated accounts [Docs text]. |
| **DDC** | Direct Device Connection; wins de-duplication over controller data [Docs text]. |
| **Rapid Problem Resolution** | IQ Link auto-collection of diagnostics attached to new cases [Docs text]. |
| **TAC Remote Access** | Read-only show-command access for TAC on open cases, toggled per IQ Link [Docs text]. |
| **RADKit** | Cisco remote-access toolkit co-packaged with IQ Link [Docs text]. |
| **Resource Group** | Dynamic asset collection limiting a role's data scope [Docs text]. |
| **Service Account** | Machine identity with a one-time secret token for APIs [Docs text]. |
| **Personal Token Management** | User Settings tab for personal access tokens ("Add New") [Docs text]. |
| **Cisco Support Resale / Cisco Partner Support** | The two partner delivery models (inside the customer account vs separate partner account) [Docs text]. |
| **PSS** | Partner Self Service; source of partner accounts and roles [Docs text]. |
| **Virtual Appliance (VA)** | On-prem Cisco IQ (air-gapped or tethered), v1.3.0 in Oct 2026; own UI; AI only with GPU node [Docs text] [VA screenshot]. |
| **Tethered** | VA mode with outbound-only link to SaaS for updates ("Add Cisco IQ Tethered") [Docs text]. |
| **Package Catalog** | System Settings page with IQ Link and VA install/upgrade packages [Docs text]. |
| **LDOS** | Last Date of Support; central to Hardware Planning and Assets [Docs screenshot]. |
| **Importance** | Asset criticality attribute (Critical, High, Medium, Low, Unassigned) [Docs screenshot] [Video transcript]. |
| **Services EA Summary** | Assets page for Enterprise Agreement growth (Standard+) [Docs text]. |
| **Priority Bugs** | Assessment of Sev 1/2 bugs (Oct 2026) [Docs text]. |
| **Software Release Conformance** | Assessment vs Cisco Suggested Release [Docs text]. |
| **Feedback** | Right-edge tab for feature requests, UX feedback and issues [Demo Nov-2026]. |
