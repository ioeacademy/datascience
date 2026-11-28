# Cisco IQ GUI and PQC (Quantum Readiness) Assessment: Videos and Demos Catalog

Research date: 2026-11-28. Method: web search plus fetching the cisco.com "Customer Success - Video" pages, which carry AI chapter lists and full auto-generated transcripts. No video was watched frame by frame, so all GUI detail comes from transcripts, chapter markers and page summaries. Transcripts are auto-generated and contain errors (flagged inline).

Hosts that could NOT be fetched (blocked by this session's network allowlist; they need to be allowed before anyone can verify them): video.cisco.com, techfieldday.com, fierce-network.com, biztechmagazine.com. iq.cisco.com (the release-notes docs) returned HTTP 403. YouTube was not searched directly.

## Which official Cisco videos exist?

### Takeaway
Nearly all Cisco IQ video content is official Cisco Customer Success material: a cluster of webinars (Aug to Oct 2026) and short demos hosted on cisco.com/c/en/us/customer-success/video/ and video.cisco.com. Two webinars walk through the PQC assessment in detail ("Cisco IQ in Action", 15:20; "Turning Insights into Action", 18:10). There is also a short dedicated clip, "Cisco IQ: Quantum ready assessment demo" (2:52), and a July-release demo, "Cisco IQ July 2026 Quantum Risk" (~2:29). I found no Cisco IQ Tech Field Day presentation and no Cisco Live breakout session ID dedicated to Cisco IQ.

### Cited Findings

**Catalog (ranked by usefulness for GUI and PQC detail)**

| # | Title | Channel/series | Date (upload) | Length | URL | PQC content |
|---|---|---|---|---|---|---|
| 1 | Cisco IQ in Action: Applications, Assessments, and Support | Cisco Customer Success; 4th session of the September "Cisco IQ Fundamentals" series; presenter Mike Jennings | 2026-09-25 | ~59 min+ | https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-in-action-applications-assessments-and-support.html | Yes, 15:20 to 24:50 |
| 2 | Cisco IQ Fundamentals: Turning Insights into Action | Cisco Customer Success, Expert Insights series (last of the October series); presenter "Jackie" | 2026-10-28 | ~49 min | https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-fundamentals-turning-insights-into-action.html | Yes, 18:10 to 25:35 (richest on the standards selector and saved reports) |
| 3 | Cisco IQ July 2026 Quantum Risk | Cisco Customer Success demo | 2026-09-03 | ~2:29 (inferred from the last transcript timestamp) | https://www.cisco.com/c/en/us/customer-success/video/demo/cisco-iq-july-2026-quantum-risk.html | Yes, 01:13 to end |
| 4 | Cisco IQ: Feature Overview and Business Value | Cisco Customer Success, APJC series; demo by "Anshul" | 2026-08-20 | ~54 min | https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-feature-overview-and-business-value.html | Yes, 17:47 (slides) and 36:49 to 37:10 (demo) |
| 5 | South Cisco IQ Office Hours - October | Cisco Customer Success | 2026-10-22 | ~35 min | https://www.cisco.com/c/en/us/customer-success/video/webinar/south-cisco-iq-office-hours-october.html | Yes, 20:17 to 20:58 (short) |
| 6 | Cisco IQ: Quantum ready assessment demo | Cisco Video Portal | not retrieved | 2:52 (per search snippet) | https://video.cisco.com/detail/video/6401931718112 | Yes, dedicated (page not fetchable) |
| 7 | Cisco IQ: Predictive Asset Insights | Cisco Video Portal (Services) | not retrieved | 3:20 (per search snippet) | https://video.cisco.com/detail/videos/services/video/6384301969112 | No; AI assistant and asset views |
| 8 | Cisco IQ: Proactive, precise, and tailored for you | Cisco Video Portal | not retrieved | not retrieved | https://video.cisco.com/detail/video/6393476532112 | Unknown |
| 9 | Getting Started with Cisco IQ - Intro | Cisco Customer Success demo | 2026-06-17 | short | https://www.cisco.com/c/en/us/customer-success/video/demo/getting-started-with-cisco-iq-intro.html | No; covers account creation, CX Cloud migration, data connectors, contracts, users |
| 10 | Cisco IQ Fundamentals Intro | Cisco Customer Success demo (April 2026 release) | 2026-06-24 | short | https://www.cisco.com/c/en/us/customer-success/video/demo/cisco-iq-fundamentals-intro.html | No |
| 11 | Cisco IQ Link Overview | Cisco Customer Success demo | 2026-10-20 | short | https://www.cisco.com/c/en/us/customer-success/video/demo/cisco-iq-link-overview.html | Indirect; IQ Link is the telemetry source the PQC assessment requires |
| 12 | Cisco IQ Fundamentals: Activate Cisco IQ (sessions 1 and 2) | Cisco Customer Success | not retrieved | not retrieved | https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-fundamentals-activate-cisco-iq.html ; https://www.cisco.com/c/en/us/customer-success/video/demo/cisco-iq-fundamentals-activate-cisco-iq-session-2.html | Live demo of Assets, Assessments and Support |
| 13 | Cisco IQ: Strategic Overview, Architecture and AI-driven Support | Cisco Customer Success | not retrieved | not retrieved | https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-strategic-overview-architecture-and-ai-driven-support.html | Architecture: SaaS, IQ Link, on-prem, hybrid |
| 14 | Cisco IQ Onboarding and Implementation | Cisco Customer Success | not retrieved | not retrieved | https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-onboarding-and-implementation.html | Covers enabling Security Assessment |
| 15 | Cisco IQ Fundamentals: Features and Capabilities | Cisco Customer Success | not retrieved | not retrieved | https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-fundamentals-features-and-capabilities.html | Unknown |

Sources for the catalog rows: the pages listed, plus search results for "Cisco IQ demo video" (video.cisco.com titles and lengths come from search snippets only).

- In "Cisco IQ in Action", the demo is built around five simulated internal requests. The PQC one comes from "Priya", a compliance auditor, and the CVE one from a CISO. The presenter warns that AI output must be verified ("generative AI, so we don't want to trust it at face value") — [Cisco IQ in Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-in-action-applications-assessments-and-support.html)
- "Turning Insights into Action" reuses the same "IT Manager's Inbox" scenario format: Jordan (CISO, CVE), Priya (PQC), Marcus (LDOS), Sam (AI readiness/playbook), Alex (ISR error troubleshooting) — [Turning Insights into Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-fundamentals-turning-insights-into-action.html)
- Cisco Live 2026: the newsroom keynote recap and the blog "What we're announcing at Cisco Live and why it couldn't wait" cover Cisco IQ. Coverage reports Cisco IQ as generally available with 2,000+ customers onboarded (one article cites 2,036 at keynote time). I found no Cisco IQ-specific BRK/PSO/DEVNET session ID. The only BRK code that surfaced, BRKCLD-1005, is a keynote-prep session — [Cisco newsroom](https://newsroom.cisco.com/c/r/newsroom/en/us/a/y2026/m06/cisco-live-u-s-leading-in-the-agentic-ai-age.html); [Cisco blog](https://blogs.cisco.com/news/what-were-announcing-at-cisco-live-and-why-it-couldnt-wait); [BRKCLD-1005 PDF](https://www.ciscolive.com/c/dam/r/ciscolive/global-event/docs/2026/pdf/BRKCLD-1005.pdf)
- BizTech Magazine published a Cisco Live 2026 video interview, "Cisco IQ helps organizations deliver better, more seamless customer [experience]" (dated Jun 17, 2026 in the search result). I could not fetch the page to see its contents — [BizTech](https://biztechmagazine.com/media/video/cisco-live-2026-cisco-iq-helps-organizations-deliver-better-more-seamless-customer)
- Tech Field Day: searches returned no Cisco IQ presentation. Results covered TFDx at Cisco Live US 2022 to 2026 and other Cisco products. One TFD link (techfieldday.com/?p=37106) surfaced in a Cisco IQ query, but I could not fetch it to check its topic — [TFD Cisco Live tag](https://techfieldday.com/tag/ciscolive/page/3); [TFD link](https://techfieldday.com/?p=37106)

### Inferences
- The best official sources for GUI detail are the hour-long Customer Success webinars, not marketing clips. They share a common demo lab and a common scenario script, so their GUI descriptions corroborate each other.
- The PQC capability is new (July 2026 release), which likely explains why it appears in Sept to Oct 2026 webinars but not in Cisco Live (June 2026) breakouts I could find.

### Gaps
- I could not confirm dates or contents for the video.cisco.com clips, including the dedicated 2:52 "Quantum ready assessment demo" (host blocked).
- I could not search the Cisco Live on-demand library (requires login) or YouTube directly. A Cisco Live 2026 Cisco IQ breakout may exist without being indexed.
- I could not verify whether techfieldday.com/?p=37106 is about Cisco IQ.

## Which unofficial videos exist?

### Takeaway
Unofficial content is thin. The only item found is one podcast (Technology Reseller News / cloudcommunications.com, with Cisco's Carlos Pereira), plus press video interviews from Cisco Live 2026 (BizTech). I found no partner demos, independent YouTube walkthroughs or Packet Pushers episodes specifically about Cisco IQ.

### Cited Findings
- Podcast: "Cisco IQ Moves CX from Support to Lifecycle Intelligence", with Cisco's Carlos Pereira, on how Cisco IQ identifies risky assets (devices past last day of support, software exposed to new vulnerabilities). It discusses the product rather than demoing the GUI — [cloudcommunications.com](https://www.cloudcommunications.com/podcasts/cisco-iq-moves-cx-from-support-to-lifecycle-intelligence-podcast)
- WWT blog "Cisco got serious about PQC at Cisco Live 2026" discusses Cisco's PQC push, including Post-Quantum Pre-Shared Keys as a bridge to ML-KEM. It is a written partner write-up, not a video — [WWT](https://www.wwt.com/blog/cisco-got-serious-about-pqc-at-cisco-live-2026)
- Press coverage with PQC-assessment specifics: Fierce Network, "Cisco IQ takes aim at aging infrastructure, quantum risk". Known only via a search snippet because the host was blocked — [Fierce Network](https://www.fierce-network.com/cloud/cisco-iq-takes-aim-aging-infrastructure-and-quantum-risk)

### Inferences
- A practitioner or reseller wanting third-party GUI footage will likely need YouTube searches from an unrestricted network, or partner portals.

### Gaps
- I did not search YouTube, Packet Pushers or reseller channels directly. "None found" here means none surfaced in web search, not that none exist.

## What GUI elements and flows are demonstrated? (General platform)

### Takeaway
The webinars show a consistent GUI. A landing page/Home has a guided journey. Top-level areas are Dashboards, Assets, Assessments, Support, AI Assistant, Reports and the Resilient Infrastructure Playbook, plus a Help menu. AI features ("AI Insights", "Full analysis", "Ask AI", "Browse prompts" / "Prompt Library") are embedded throughout. Feature depth is gated by each device's support tier (Basic/Standard/Signature) and by telemetry source (Cisco IQ Link vs cloud connectors).

### Cited Findings
**Navigation and landing page**
- The landing page includes a guided journey: explore Cisco IQ, generate a first AI report, self-help pages, AI assistant prompts (23:32 to 24:27). The navigation shown: Dashboards; Assets (Inventory, Service Contracts, EA Summary); Assessments; Support (Cases and RMAs); AI Assistant; Resilient Infrastructure Playbook — [Feature Overview](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-feature-overview-and-business-value.html)
- The Help button offers a getting started guide, learning videos, a supported product list, an offer disclosure and an AI transparency technical note. Home > Assessments covers security advisories and field notices at every tier (~11:37 to 12:16). A feedback control at the bottom of the page takes feature requests, UX feedback and issues (~32:11) — [Turning Insights into Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-fundamentals-turning-insights-into-action.html)
- To reach Assessments from the home screen: open the "top menu" and select Assessments. Release notes are in the "top help menu" — [July 2026 Quantum Risk](https://www.cisco.com/c/en/us/customer-success/video/demo/cisco-iq-july-2026-quantum-risk.html)

**Dashboards (Feature Overview, 24:27 to 27:29)**
- Telemetry status tile: enabled vs not enabled.
- LDOS buckets: within 12 months, 12 to 24 months, 24 to 36 months, past milestone.
- Support coverage: supported vs unsupported, past LDOS and vulnerable.
- Replacement priorities by product architecture, showing the top five families (example: Cisco 900 Series past LDOS).
- Peer benchmarking (example: 50.6% of peers telemetry-enabled vs 70% for the user, ~29:06).
- Source: [Feature Overview](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-feature-overview-and-business-value.html)
- Graphs cannot currently be downloaded; the presenter pointed to the in-product feedback form — [Cisco IQ in Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-in-action-applications-assessments-and-support.html)

**Assets**
- Inventory per-device details: chassis, serial, contract status, product family, last telemetry signal, data source (e.g., Catalyst Center). Views: with service contracts, with critical/high advisories, by criticality. Service Contracts show tier (Basic or Signature). EA Summary shows agreement dates and device counts over time (27:29 to 31:20) — [Feature Overview](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-feature-overview-and-business-value.html)
- The Assets overview has LDOS snapshot charts; clicking a chart filters Inventory. An End of Life tab filters HW vs SW. The device page shows product alerts, advisories, field notices and HW/SW EoL timelines, plus Ask AI and Open a case (with entitlement validation) (29:27 to 46:10) — [Turning Insights into Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-fundamentals-turning-insights-into-action.html)
- The office-hours demo shows "1396 devices out of support" and a Last Day of Support filter (past/12/24/36 months) (14:56 to 15:16). It also shows certificate expiration views (21:15 to 22:17) and software conformance against recommended versions (23:24 to 25:36) — [Office Hours Oct](https://www.cisco.com/c/en/us/customer-success/video/webinar/south-cisco-iq-office-hours-october.html)

**Assessments (general)**
- Landing tabs: Security Advisory, Security Hardening, Configuration Assessment, Quantum Safe Readiness, Certificate Expiration Outlook (~31:20 to 31:41). Filters: severity, software type, pass/fail (~38:29). Security hardening shows evaluated/passed/failed counts and an Insights panel. Configuration assessment example: "81 rules with 30 or more failing assets" — [Feature Overview](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-feature-overview-and-business-value.html)
- Security Advisory CVE detail: plain-English summary, severity, CVSS, publish/update dates, affected devices. A gear icon customizes table columns. The AI Insights panel has "view" and "full analysis" options. The full analysis can be customized (add content via natural language, "refocus", edit, delete/reorder sections) and output as PDF, a saved report (snapshots for trends) or CSV (06:54 to 15:20) — [Cisco IQ in Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-in-action-applications-assessments-and-support.html)
- Full-analysis customization is reviewed as tracked changes, then kept. Tables support drag-and-drop column reordering and a Settings menu — [Turning Insights into Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-fundamentals-turning-insights-into-action.html)
- July 2026 release: a "potentially affected" status where telemetry gaps prevent a definitive result, with contextual rationale in an Evidence section; three new assessment types (00:20 to 01:13) — [July 2026 Quantum Risk](https://www.cisco.com/c/en/us/customer-success/video/demo/cisco-iq-july-2026-quantum-risk.html)
- Security hardening example: flags Type 7 passwords and shows the config line as evidence. Signature-tier devices also get AI-recommended next steps. "Ask AI" opens an assistant chat with the assessment context preloaded — [Cisco IQ in Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-in-action-applications-assessments-and-support.html)

**AI Assistant**
- "Browse prompts" library prompt: "Generate a PowerPoint summary report for all last day of support assets" produced a downloadable PowerPoint. A 12-month LDOS prompt was re-run as 36 months (24:50) — [Cisco IQ in Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-in-action-applications-assessments-and-support.html)
- Prompt Library categories: configuration best practices, assets, case management, general information, troubleshooting. The assistant shows its task breakdown while working (27:13 to 28:37) — [Turning Insights into Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-fundamentals-turning-insights-into-action.html)
- The AI assistant can open a support case by asking for product, symptoms/error, software version and logs (42:14 to 43:00) — [Feature Overview](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-feature-overview-and-business-value.html)
- Troubleshooting comparison: a device connected through a cloud connector (Catalyst SD-WAN Manager) had partial telemetry and no live commands. A device connected through Cisco IQ Link allowed live read-only collection by the AI (45:09 to 51:05) — [Cisco IQ in Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-in-action-applications-assessments-and-support.html)
- For EMEA (Frankfurt) customers, an anonymized subset of CLI data is processed in the US region for LLM inference (33:03 to 33:22) — [Office Hours Oct](https://www.cisco.com/c/en/us/customer-success/video/webinar/south-cisco-iq-office-hours-october.html)

**Support and Playbook**
- Support module: org-wide and personal cases/RMAs. Case detail has a summary with escalation paths, notes and a Files tab whose first file is an auto-generated log set. Optional read-only remote access for TAC (54:14) — [Cisco IQ in Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-in-action-applications-assessments-and-support.html)
- The Resilient Infrastructure Playbook is described differently in the two webinars:
  - Turning Insights into Action (35:35 to 39:10): four steps — map the attack surface, prioritize with the Importance Tag (Critical/High/Medium/Low/Unassigned), upgrade software, modernize legacy. IQ Link software upgrades follow plan/prepare/execute/verify stages — [Turning Insights into Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-fundamentals-turning-insights-into-action.html)
  - Cisco IQ in Action (33:10): a cyclical three-step process. The guided IOS XE upgrade's steps are locked until confirmed — [Cisco IQ in Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-in-action-applications-assessments-and-support.html)

### Inferences
- The GUI appears to be organized as "applications" (Assets, Assessments, Support) plus cross-cutting Dashboards, Reports and AI Assistant. One webinar chapter is literally titled "Applications overview: Assets, Assessments, and Support".
- The three-step vs four-step playbook difference may reflect a product change between Sept and Oct 2026, or different presenter framing.

### Gaps
- No exact pixel-level layout (left nav vs top nav) can be confirmed without watching the videos. Transcripts mention both a "top menu" and a "left menu".

## How is the post-quantum assessment launched, and what do results look like?

### Takeaway
The PQC assessment ("Quantum Safe Readiness" / "Quantum Readiness", formally the "Cisco Quantum Safe Infrastructure Assessment") shipped in the July 2026 release. To launch it, go to Home > Assessments (Overview), which shows "Quantum Safe Readiness" and "Quantum Safe Pillars" dashboard tiles, then select Quantum Readiness in the left menu/tab. A standards/region selector (default US; options include CNSA 2.0, NSA CNSS, Australia, Canada, Japan, India) scopes the evaluation. The assessment checks eight criteria (rules), grouped into three pillars. Results show per-rule pass/fail device counts, per-device failure reasons with evidence and remediation buckets (e.g., hardware refresh, software update), and an AI "Full analysis" that can be refocused, saved and exported. Eligibility requires Standard or Signature support plus Cisco IQ Link telemetry.

### Cited Findings
**Launch and navigation**
- Home > Assessments overview shows "quantum safe readiness" and "quantum safe pillars" dashboards (the demo lab "needs some help"). Then go left menu > quantum readiness assessment. The top of the page shows the required support level and support types; the assessment relies on Cisco IQ Link telemetry, and CSPC/CX Agent are being phased toward IQ Link (15:20 to 24:50) — [Cisco IQ in Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-in-action-applications-assessments-and-support.html)
- Found under Assessments > Overview. A standards selector at the top lets you choose the framework, e.g., CNSA 2.0, NSA CNSS, Australia, Canada, Japan, India (18:10 to 25:35) — [Turning Insights into Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-fundamentals-turning-insights-into-action.html)
- The region selector defaults to the US and can be changed for sites in other countries; the view updates — [Cisco IQ in Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-in-action-applications-assessments-and-support.html)
- In the July 2026 demo, you click "quantum readiness". The video names eight criteria; clicking a rule name drills into its documentation (01:13 to 02:08) — [July 2026 Quantum Risk](https://www.cisco.com/c/en/us/customer-success/video/demo/cisco-iq-july-2026-quantum-risk.html)

**Pillars and criteria**
- The pillars are named differently across sources:
  - Turning Insights into Action: "quantum safe communications, quantum safe products, and crypto agility" — [Turning Insights into Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-fundamentals-turning-insights-into-action.html)
  - Feature Overview transcript (~21:41): "Secure communications, secure platform and crypto agility" — [Feature Overview](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-feature-overview-and-business-value.html)
  - Fierce Network (search snippet only): secure communications, secure platform, crypto agility — [Fierce Network](https://www.fierce-network.com/cloud/cisco-iq-takes-aim-aging-infrastructure-and-quantum-risk)
- Known individual rules: Secure Boot (rule list with per-device pass/fail counts, 36:49 to 37:10) — [Feature Overview](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-feature-overview-and-business-value.html). An SSH rule — [Office Hours Oct](https://www.cisco.com/c/en/us/customer-success/video/webinar/south-cisco-iq-office-hours-october.html). The full list of eight rule names was not stated in any transcript retrieved.
- The Feature Overview transcript mentions benchmarking against "TNSA 2.4", which is likely a transcription error for "CNSA 2.0". The Turning Insights webinar explicitly lists CNSA 2.0 as a selector option — [Feature Overview](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-feature-overview-and-business-value.html); [Turning Insights into Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-fundamentals-turning-insights-into-action.html)

**Eligibility**
- "that device needs to be on standard or signature level support" (~21:58); Cisco IQ Link telemetry is also required (~21:58 to 22:17) — [Turning Insights into Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-fundamentals-turning-insights-into-action.html)
- A "not eligible" device list at the bottom shows devices below the required tier; the assessment ignores them — [Cisco IQ in Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-in-action-applications-assessments-and-support.html)
- Supported platforms: IOS XE (excluding ASR 1000 and ISR 4000), IOS XR, NX-OS, ACI, FTD, ASA (01:47) — [July 2026 Quantum Risk](https://www.cisco.com/c/en/us/customer-success/video/demo/cisco-iq-july-2026-quantum-risk.html). The same list appears in the July 2026 release notes per the search summary — [Release notes PDF](https://www.cisco.com/c/en/us/support/docs/cx/cisco-iq/release-notes/cx226191-cisco-iq-release-notes-july-2026.pdf)

**Results and outputs**
- The results summary highlights devices failing specific criteria. Clicking a device name shows why it failed, and findings include actionable guidance (02:08) — [July 2026 Quantum Risk](https://www.cisco.com/c/en/us/customer-success/video/demo/cisco-iq-july-2026-quantum-risk.html)
- SSH rule drill-down: "this device cannot pass the quantum safe status". The reason shown is that the hardware needs replacement. The evidence panel lists matched attributes ("software product ID, [product] family and so on"). The full analysis can be exported. Presenter: "having the telemetry on point is a key... part" (20:17 to 20:58) — [Office Hours Oct](https://www.cisco.com/c/en/us/customer-success/video/webinar/south-cisco-iq-office-hours-october.html)
- Devices are bucketed into remediation categories, including software update and hardware refresh (bucket names garbled in the transcript) — [Feature Overview](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-feature-overview-and-business-value.html). Press coverage (search snippet; host blocked) lists four outcomes: needs hardware refresh, needs software update, needs configuration change, needs feature activation — [Fierce Network](https://www.fierce-network.com/cloud/cisco-iq-takes-aim-aging-infrastructure-and-quantum-risk)
- AI Insights > "full analysis" compiles a long report. The presenter "refocused" it to "priority order across all severity tiers" for the compliance auditor but did not show the output — [Cisco IQ in Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-in-action-applications-assessments-and-support.html)
- Save stores a named report. Reports offers a snapshot dropdown, Regenerate, Delete and PDF download — [Turning Insights into Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-fundamentals-turning-insights-into-action.html)
- Framing slides in the webinars: "Q Day", "harvest now, decrypt later", "trust now, forge later"; some regulated-industry deadlines at end of 2030, citing NIST — [Cisco IQ in Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-in-action-applications-assessments-and-support.html)
- The DevNet blog (2026-10-23, William Nellis) includes a screenshot captioned "Cisco IQ quantum ready assessments" but gives no detail. It references FIPS 203/204/205 without mapping them to the assessment — [Cisco DevNet blog](https://blogs.cisco.com/cisco-devnet/how-cisco-iq-powers-continuous-compliance-for-pci-dss-4-0-and-quantum-readiness/)

**Timestamps where PQC screens appear**
- Cisco IQ in Action: 15:20 (start of the PQC section; slides, then Assessments overview and the Quantum Readiness page) to 24:50.
- Turning Insights into Action: 18:10 to 25:35 (selector ~19 to 21 min; eligibility ~21:58 to 22:17; save/reports near the end of the segment).
- July 2026 Quantum Risk: 01:13 (Quantum Readiness), 01:47 (platforms and criteria), 02:08 (results summary and guidance).
- Feature Overview: 17:47 (slides on Quantum Safe), 36:49 to 37:10 (live rule list).
- Office Hours Oct: 20:17 to 20:58 (SSH rule drill-down and evidence).

### Inferences
- The two pillar naming sets probably describe the same framework: "secure platform" maps to "quantum safe products", and "crypto agility" appears in both. The Oct 2026 wording ("quantum safe communications, quantum safe products, crypto agility") may be the current UI label.
- Per the descriptions, the result model is rule-based (eight rules) with pass/fail per device plus a remediation-type classification. No numeric "quantum score" was mentioned in any transcript, though the "Quantum Safe Readiness" dashboard tile likely shows an aggregate (the lab was described as "needs some help").

### Gaps
- The exact eight rule names, any numeric readiness score or percentage, and actual AI full-analysis text were not available from transcripts.
- The dedicated 2:52 "Quantum ready assessment demo" on video.cisco.com, and the iq.cisco.com July 2026 release notes, could not be fetched (blocked host and 403), so I could not cross-check the criteria list against them.
- The four-outcome taxonomy (hardware refresh / software update / configuration change / feature activation) comes only from a search snippet of Fierce Network. Only two buckets (software update, hardware refresh) are corroborated by a Cisco transcript.

## Any Cisco Live session IDs about Cisco IQ, with PDF decks?

### Takeaway
I found none. No BRK/PSO/DEVNET/CISCOU session ID dedicated to Cisco IQ surfaced in searches. Cisco Live 2026 content about Cisco IQ appears only in keynote coverage and press.

### Cited Findings
- The search for "Cisco IQ" Cisco Live 2026 BRK returned only keynote/newsroom pieces and BRKCLD-1005, which prepares attendees for the keynote rather than covering Cisco IQ — [BRKCLD-1005 PDF](https://www.ciscolive.com/c/dam/r/ciscolive/global-event/docs/2026/pdf/BRKCLD-1005.pdf); [Cisco Live keynote summaries](https://www.ciscolive.com/global/broadcast/keynote-summaries.html)
- Keynote coverage: SiliconANGLE's five takeaways from the Cisco Live keynotes, Constellation Research on agentic AI ops via Cloud Control and Cisco IQ, and TechTarget on AI infrastructure services — [SiliconANGLE](https://siliconangle.com/2026/06/04/five-takeaways-cisco-live-keynotes/); [Constellation Research](https://www.constellationr.com/index%2Ephp/insights/news/cisco-outlines-agentic-ai-ops-plans-cloud-control-cisco-iq); [TechTarget](https://www.techtarget.com/it-infrastructure/opinion/Cisco-advances-AI-infrastructure-services-at-Cisco-Live)

### Inferences
- Any Cisco IQ breakouts likely sit behind the ciscolive.com on-demand login, or are filed under CX/Services track codes not indexed by search.

### Gaps
- I could not search the Cisco Live on-demand catalog, so no PDF decks or screenshot content could be extracted.
