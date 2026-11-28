# Cisco IQ: GUI Layout from Official Doc Screenshots, and Quantum Readiness Rules

Method note (read first). Research date: 2026-11-28.
- I downloaded the doc pages from iq.cisco.com with curl using a browser user-agent. The screenshot images are embedded from `cdn.usw2.prod.cxp.cisco.com`, which this session's proxy blocks (HTTP 403). The same files are served at `https://iq.cisco.com/docs/assets/images/...`, and that path worked.
- I viewed 26 PNGs: 21 from the SaaS Getting Started pages (in the `forge/oct-2026/` folder) and 5 Quantum Readiness screenshots from the Virtual Appliance (VA) v1.3.0 Operations Guide. They are saved in `/tmp/claude-0/-home-user-datascience/01d6191b-ed0e-5c54-9d42-765651d3a40f/scratchpad/iq_images/`.
- All screenshots use demo data, and names, IPs and serials are blurred. Counts are illustrative only.
- Image URLs cited below have the form `https://iq.cisco.com/docs/assets/images/saas/getting-started/forge/oct-2026/<name>.png`, abbreviated as "img: <name>". The VA images live at `https://iq.cisco.com/docs/assets/images/virtual-appliance/operations-v1.3.0/<name>.png`, abbreviated as "VA img: <name>".
- Host pages: [Assessments Module](https://iq.cisco.com/docs/saas/getting-started/modules/assessments.html) and [VA Operations Guide v1.3.0](https://iq.cisco.com/docs/virtual-appliance/operations/operations-guide-v1.3.0.html).
- This file adds to official_gui_docs.md and pqc_assessment_functionality.md. It also corrects them in a few places, each marked **CORRECTION**.

---

## 1. What does each main screen look like (layout, navigation, header, charts, columns, badges)?

### Takeaway
Cisco IQ uses a dark theme: a navy-to-magenta/purple gradient background with rounded translucent cards. It has both a **thin global top bar** and a **per-module left rail**.
- **Top bar.** The "cisco IQ" logo sits at the top left. The top right holds the AI Assistant icon, a notifications bell, a Help "?", a divider, and a user-profile icon with the user/account name and a chevron (the account switcher). No global search box is visible.
- **Left rail.** Inside a module, the rail starts with a module-switcher button (for example "Assessments ›"), followed by that module's pages. The Home/Launchpad screen has no left rail.
- **Common page elements.** Every page has an outlined **"Ask AI"** button at the top right and a floating round purple feedback (thumbs) button at the bottom right.
- **List pages.** Lists share the same toolbar: Search, Filters ▾, "N results", Export, Saved Filters ▾, and a gear icon for column settings.

### Cited Findings

**Global header and shell**
- **Top bar.** The "cisco IQ" logo is at the top left. The top-right icons, in order, are:
  - the AI Assistant icon (the blue/teal Cisco IQ ring logo),
  - a bell (notifications),
  - a "?" in a circle (Help),
  - a vertical divider,
  - a person icon followed by a blurred name block and a "⌄" chevron.

  There is no search field in the header. — img: landing-page; img: embedded-ai-assistant ([AI Assistant page](https://iq.cisco.com/docs/saas/getting-started/modules/ai-assistant.html))
- **VA header.** The VA v1.3.0 header is the same except it has no bell: logo, AI icon, "?", divider, profile and name ⌄. — VA img: quantum-readiness-rule-filtering ([VA Ops Guide v1.3.0](https://iq.cisco.com/docs/virtual-appliance/operations/operations-guide-v1.3.0.html))
- **Left rail in the Assessments module.** The rail is a vertical list of icon and label pairs. From the top:
  1. a boxed module-switcher button with an alarm-bell icon, "Assessments ›";
  2. "Overview";
  3. "Findings by Asset";
  4. a horizontal divider;
  5. "Security Advisories";
  6. "Security Hardening";
  7. "Configuration";
  8. "Quantum Safe Infrastructure" (selected state: a filled blue-violet rounded highlight);
  9. "Field Notices";
  10. "Software Release Conformance";
  11. "Certificate Expiration".

  The list may continue below the crop; for example "Priority Bugs" is not visible. — VA img: quantum-readiness-rule-filtering
  - **CORRECTION / nuance.** In the nav the item is labelled **"Quantum Safe Infrastructure"**, but the page title is **"Quantum Readiness Assessment"**. The rail says "Findings by Asset", while the SaaS doc text says "Asset Findings". The SaaS Asset Findings page title reads "Asset Findings". — img: asset-findings; [Assessments Module](https://iq.cisco.com/docs/saas/getting-started/modules/assessments.html)
- **Home / Launchpad.** The page header reads "Welcome, <name>", followed by stacked full-width cards and no left rail:
  - a collapsible "⌄ Get Started" card;
  - an "AI Assistant" card. It shows the IQ ring logo with "How can I help today?", four suggested-prompt tiles in a 2×2 grid ("Summarize assets past Last Date of Support (LDOS).", "Show me my open cases", a syslog %ROUTING-BGP-5-ADJCHANGE question, "Are there any advisories related to DHCP?"), the input "Ask the AI Assistant a question" with paperclip and send icons, and the footer "Assistant can make mistakes. Verify responses.";
  - a "Modules" card with three tiles, each with an icon in a purple square:
    - **Assets**: "Up-to-date visibility and comprehensive view of assets to optimize utilization, reduce risk, and improve planning"
    - **Assessments**: "Automated security assessments that evaluate device configurations and advisories to identify vulnerable assets"
    - **Support**: "Easily open, monitor, and resolve your Cisco support cases…"

  — img: embedded-ai-assistant ([AI Assistant page](https://iq.cisco.com/docs/saas/getting-started/modules/ai-assistant.html))
  - Inferred: the Dashboards, Playbooks and Reports tabs are not visible in this crop.
- **AI Assistant (full-screen view).**
  - Page title "AI Assistant". The top-right icons are new-thread, a view-size toggle ⌄, and close ×.
  - The left panel has "New thread" and "Prompt library", then "Threads" grouped by month (for example "August" with entries like "Asset Explorer conversation").
  - The centre shows the same "How can I help today?" layout, the disclaimer "Start typing to get started. I have limitations and won't always get it right…", and the 2×2 prompt tiles. The input bar is at the bottom.

  — img: landing-page ([AI Assistant page](https://iq.cisco.com/docs/saas/getting-started/modules/ai-assistant.html))

**Assessments Overview** (one long scrolling page; img: assessments-overview, 2516×7674 px) — [Assessments Module](https://iq.cisco.com/docs/saas/getting-started/modules/assessments.html)
- The title is "Assessments Overview", followed by section headings in this order: **Security Assessments → Quantum Readiness ⓘ → Quantum Safe Pillars ⓘ → (Infrastructure Summary card) → Other Assessments**.
- **Security Assessments** has two side-by-side cards, each with a "View details" link at the top right.
  - "Security Advisories": a vertical bar chart (teal gradient). The x-axis is "Severity" (Critical, High) and the y-axis is "Rule violations". Values are labelled on the bars.
  - "Security Hardening": a vertical bar chart (blue-to-violet gradient) with x-axis Critical, High, Medium, Low, Informational.
- **Quantum Readiness** has one full-width card titled **"Quantum Safe Migration Progress"**. A **standards drop-down** at the top right of the card reads **"CNSA 2.0 - NSA /CNSS ⌄"** in blue link text. The card has two columns.
  - **Left column:**
    - bold "0 of 1,778 total assets are quantum-ready.";
    - "0% of your assets currently meet quantum-ready standards. 100% will require action to become quantum-ready by 2030.";
    - a horizontal progress bar with ticks 0%, 25%, 50%, 75%, 100%, captioned **"by Dec 31, 2030"**.
  - **Right column** (after a vertical divider):
    - a blue pill badge "★ Quantum Safe alert";
    - bold "0% of your networking assets are quantum-ready.";
    - "Connect with your Cisco account team to plan hardware refreshes and begin your transition to quantum-ready security."
- **Quantum Safe Pillars** has three equal cards: "Quantum Safe Communications", "Quantum Safe Products" and "Crypto Agility".
  - Each card shows a large "X / Y quantum-ready" figure. The demo values are 0 / 1,778, 0 / 1,778 and 315 / 1,454, so Crypto Agility uses a different denominator.
  - Below the figure is a single horizontal stacked bar, **yellow = "Quantum-ready"** and **red = "Not quantum-ready / undetermined"**, with a legend.
- **Infrastructure Summary** is a full-width card with a **pie chart** and leader-line labels: "Hardware refresh required (36%)" in **red**, "Not eligible (64%)" in **grey-blue**, and "To be determined (0%)".
- **Other Assessments** contains "Configuration" (bar chart, y-axis "Rule violations") and "Priority Bugs with Affected Assets by Severity" (teal bar chart), each with "View details". The rest of the long image was not reviewed.

**Quantum Readiness Assessment page** (img: quantum-readiness; VA img: quantum-readiness-assessment) — [Assessments Module](https://iq.cisco.com/docs/saas/getting-started/modules/assessments.html); [VA Ops Guide v1.3.0](https://iq.cisco.com/docs/virtual-appliance/operations/operations-guide-v1.3.0.html)
- The title is "Quantum Readiness Assessment". The VA version has a blue "✓ Active" pill next to the title. An outlined "Ask AI" button sits at the top right.
- **Collapsible card "About the Assessment".** It opens with: "The Quantum Safe Network Infrastructure Assessment provides an automated, comprehensive analysis of your network environment to determine its readiness for the quantum era. As quantum computing introduces emerging threat vectors — including the "Harvest Now, Decrypt Later" risk to data-in-transit and the "Trust…" followed by a "Show more" link (truncated).
  - Under it is **"Assessment Pre-Conditions ⓘ"** with three chip groups:
    - "Support Tiers": Standard, Signature;
    - "Software Types": IOS-XE, IOS-XR, ASA, "+3";
    - "Telemetry Sources": Cisco IQ Link.
  - The VA labels are "Support tier", "Supported software types" and "Telemetry requirements".
- **"Execution Outcome" heading.** The VA version reads "Execution Outcome for Oct 16, 2026, 02:47 AM", which suggests a per-run timestamp.
- **"Summary" card.** It shows "Rule Evaluation Count **8**" and "Entitled Asset Count **1690**". The VA labels are "Rule evaluations 8" and "Entitled assets ⓘ 2235".
  - **CORRECTION** to official_gui_docs.md: the doc text says "Rules evaluated, Assets evaluated", but the on-screen labels are as above.
- **"Deep Insights" card** with a grey "Signature" pill and the line "Insights are based on data from your 599 Signature tier assets." It holds horizontal insight cards, each with a "Problem" tag. Examples:
  - "Quantum Safe Products pillar reveals hardware unable to support PQC-based Secure Boot"
  - "Hardware refresh required for quantum-safe communication protocols due to unsupported capabilities."

  **CORRECTION / nuance:** the doc text lists the tags as "Critical, Opportunity, Trend, Positive", but the screenshot shows "Problem".
- **"Rule Evaluations" card.** It carries the subtext "The number of assets evaluated by a rule may differ based on its pre-checks."
  - Toolbar: Search, "Filters ⌄", "8 results", "Export", "Saved Filters ⌄".
  - Below the toolbar is a gradient-bordered **AI "✦ Insights:" banner**, for example: "The Secure Boot rule, the only Critical severity control among the 8 Findings, has the highest number of assets that did not pass…" and "the Transport Layer Security (TLS) rule records the highest passed asset count… making it the only secure communication con[trol]…".
  - **Table columns (SaaS):** Rule, Severity ⇅, Category, Did Not Pass, Passed, Unable To Evaluate, Not Applicable, **Last Evaluated** (e.g. "Oct 23, 2026"), and a gear icon. The "Last Evaluated" column is not in the doc text.
  - The VA table has the same columns without Last Evaluated.
  - Rule names are blue links.
  - Severity icons: a red hexagon with × for "CRITICAL", and an orange diamond with "!" for "HIGH".

**Rule detail page** (img: rule-evaluation-details-for-quantum-readiness; VA img: quantum-readiness-rule-details)
- The page has a back link "← Quantum Readiness Assessment" and an H1 with the rule name ("Secure Boot" / "Encryption Method Swapping"). The VA version adds "Evaluated on: Oct 7, 2026, 01:24 PM". "Ask AI" sits at the top right.
- **"About the Rule"** (collapsible) has the description with "Show more", then "Severity" (icon and label) and "Category" (bold).
- **"Results Summary N results"** shows four stat tiles: "Did Not Pass" (purple ⓘ), "Passed" (blue ✓ check), "Inconclusive" (purple ⓘ), and "Not Applicable".
  - The VA tiles are "Passed ✓", "Didn't pass ⊗" (red), "Inconclusive ⚠" (yellow) and "Not applicable ⦸".
  - **CORRECTION:** the doc text listed "Pass, Fail, Warning, Error, Not applicable". The on-screen labels are as above.
- **Asset table.** The VA version titles it "Asset Findings". Toolbar: Search, Filters, "N results", Export, Saved Filters.
  - Columns: **Asset ⓘ, Result ⓘ ⇅, Product ID ⓘ, Serial Number ⓘ, IP Address ⓘ, Support Tier ⓘ, Quantum Safe Status ⓘ**, plus a gear icon. The VA column order is Asset, Result, Quantum Safe…, Product ID, Serial Number, IP Address, Support…
  - **Result badges:** "⚠ Inconclusive" is an amber/orange filled pill; "⊗ Didn't pass" is a red filled pill.
  - **Support-tier badges:** "Signature" has a magenta/pink outline; "Standard" has a blue-violet outline.
  - **Quantum Safe Status** values seen: "Hardware re…" (hardware refresh required), or "—" when there is none.

**Asset readiness drill-down** (img: asset-finding-details-for-quantum-readiness)
- Breadcrumb: "Quantum Readiness Assessment › Secure Boot". The H1 is "<asset name> Readiness" with a red pill "⊗ **Not ready**".
- The subtitle reads "Quantum Readiness Assessment: Hardware refresh required" and "Evaluated on: Oct 19, 2026, 12:26 PM".
- Tabs: **"Readiness"** (underlined, active) and **"Asset and Rule Info"**.
- **"Finding Details"** card: "Based on telemetry collected on Oct 19, 2026, 12:26 PM", then "PQC-based quantum-resistant Secure Boot is not supported."
  - **"Evidence"** bullets: "**Matched on Product Family:** Cisco 4000 Series Integrated Services Routers" and "**Matched on Product ID:** <blurred>".
- **"Recommendation"** card: "Secure Boot (PQC Chain of Trust) is not supported. Hardware refresh required for compliance."
  - A sub-panel "✦ **Suggested Actions**" contains "**Hardware Refresh Guidance**" and "• **Recommended Platform:** Cisco 8000 Series Secure Router".
- The **"Asset and Rule Info"** tab, shown in the docs for a Security Hardening example (img: asset-and-rule-information) and the same template as the VA quantum version:
  - **"About the Asset"**: Product ID, Product type, Management IP, Serial, Software Version, Asset Location, Effective Entitlement Tier (tier pill), and a "View evaluated asset" link.
  - **"About the Rule"**: description, Severity, Category, Software Type, and "References" links.
  - The Security Hardening version labels its first tab "Result" with a red "⊗ Didn't pass" pill. The quantum version labels it "Readiness" with "Not ready".

**Asset Findings list** (img: asset-findings)
- Title "Asset Findings", with the same toolbar.
- Columns: Name, Serial Number, IP Address, Importance ⓘ, Support Tier, Configuration…, Security…, Field Notices…, Security… ⓘ, Prio[rity Bugs]…, and more off to the right behind the gear icon.
- The Quantum Readiness column is not visible in this crop.

**Resilient Infrastructure Playbook** (img: resilient-infrastructure-playbook) — [Playbooks](https://iq.cisco.com/docs/saas/getting-started/playbooks.html)
- Title, with the subtitle "Three pillars that work as a continuous cycle to keep your infrastructure ready for AI-era threats, grounded in Zero Trust principles. Learn more".
- Horizontal tabs with icons: "Exposure Assessment" (active, underlined), "Infrastructure Modernization", "Defense Resiliency".
- The **"Map the Attack Surface"** card has:
  - KPI tiles under "What to focus on" ("2,871 (68% of 4,226) Assets without telemetry", "1,387 … Assets without support coverage");
  - bulleted "Suggested actions" with blue links;
  - a pie chart "Asset Telemetry Status";
  - a stacked bar chart "Asset Coverage by Importance", with legend Basic (blue), Standard (cyan), Signature (purple), No support (pink-red).
- The **VA ops guide text** says the **"Future-Proof Your Infrastructure"** step adds a KPI "Not quantum-ready".
  - It has a **"Quantum Safe Readiness Status" pie** with categories "quantum-ready, hardware refresh required, software upgrade required, to be determined, missing asset information, not eligible".
  - It also has an "Assets Not-Quantum Ready by Importance" bar chart.
  - — [VA Ops Guide v1.3.0](https://iq.cisco.com/docs/virtual-appliance/operations/operations-guide-v1.3.0.html)
  - The SaaS image "future-proof-your-infrastructure.png" shows only a "Modernize Legacy Systems" card: KPIs "606 Hardware assets past LDOS" and "294 Assets past End of Vulnerability / Security Support", a "Hardware LDOS Outlook" bar chart, a support pie, and a by-importance bar chart split by IOS-XE/NX-OS. No quantum chart was visible in that image.

### Inferences
- The colour language is consistent across screens:
  - red = not ready / didn't pass / hardware refresh;
  - yellow = quantum-ready (pillar bars only) and amber = inconclusive;
  - blue check = passed;
  - grey = not eligible.
- Severity uses a red hexagon for Critical and an orange diamond for High.
- The rail item label "Quantum Safe Infrastructure" and the page title "Quantum Readiness Assessment" coexist. A replica GUI should use both.
- The standards drop-down sits on the Overview "Quantum Safe Migration Progress" card, not on the Quantum Readiness assessment page. Its default value, "CNSA 2.0 - NSA /CNSS", appears to drive the target date "by Dec 31, 2030" and the % figures (inferred from layout).

### Gaps
- No screenshot shows the Home "menu" open, the Launchpad tab strip (Launchpad / Dashboards / Playbooks / Reports / Data Lens), or System Settings. The System Settings doc pages contain no images.
- The Reports, Assets Overview, Inventory, Prompt Library and Hardware Planning images were downloaded but not described in detail here. They are not quantum-related, and the text docs already cover them.
- No screenshot shows the open standards drop-down list.

---

## 2. Exact names of the Quantum Readiness rules, their pillar, severity and remediation mapping

### Takeaway
There are **8 rules**, all confirmed by the VA v1.3.0 screenshot:
1. **Secure Boot** (Critical; Quantum Safe Products)
2. **Secure Shell (SSH)** (High)
3. **Transport Layer Security (TLS)** (High)
4. **IPsec RFC 9370** (High)
5. **Encryption Method Swapping** (High; **Crypto Agility**)
6. **Wireless** (High)
7. **SD-WAN** (High)
8. **MACsec** (High)

Rules 2–4 and 6–8 show a Category of "Quantum Safe …" truncated in the screenshots. They are almost certainly **Quantum Safe Communications**. Only Secure Boot is documented with an explicit remediation, which is hardware refresh. Other categories come from the readiness status taxonomy, not from per-rule docs.

### Cited Findings
- **Rule list** (VA "Rule Evaluations" table, "8 results"), with columns Rule / Severity / Did Not Pass / Passed / Unable to Evaluate / Not Applicable / Category:

  | Rule | Severity | Category (as shown) |
  |---|---|---|
  | Secure Boot | Critical | Quantum Safe … |
  | Secure Shell (SSH) | High | Quantum Safe … |
  | Transport Layer Security (TLS) | High | Quantum Safe … |
  | IPsec RFC 9370 | High | Quantum Safe … |
  | Encryption Method Swapping | High | **Crypto Agility** |
  | Wireless | High | Quantum Safe … |
  | SD-WAN | High | Quantum Safe … |
  | MACsec | High | Quantum Safe … |

  — VA img: quantum-readiness-rule-filtering ([VA Ops Guide v1.3.0](https://iq.cisco.com/docs/virtual-appliance/operations/operations-guide-v1.3.0.html))
- The SaaS screenshot shows the same first rows in severity order: "Secure Boot" (CRITICAL, Quantum Safe …), "Encryption …" (HIGH, Crypto Agility), "Transport La…" (HIGH, Quantum Safe …) and "Secure Shell …" (HIGH, Quantum Safe …). The summary reads "Rule Evaluation Count 8". — img: quantum-readiness ([Assessments Module](https://iq.cisco.com/docs/saas/getting-started/modules/assessments.html))
- **Secure Boot.**
  - Category "**Quantum Safe Products**", Severity "Critical".
  - Description: "Secure Boot serves as the foundation of device integrity, designed to verify that only authenticated, vendor-signed software executes during the startup process. Traditional digital signature schemes used in these checks are vulnerable to quantum computing, which could theoretically allow an attacker to forge signature…" — img: rule-evaluation-details-for-quantum-readiness
  - Fail logic and evidence: Finding "PQC-based quantum-resistant Secure Boot is not supported." The evidence is "Matched on Product Family" / "Matched on Product ID", so the result is a lookup of the hardware PID or family against a capability table.
  - Recommendation: "Secure Boot (PQC Chain of Trust) is not supported. Hardware refresh required for compliance." The Hardware Refresh Guidance gives "Recommended Platform: Cisco 8000 Series Secure Router" for an ISR 4000.
  - — img: asset-finding-details-for-quantum-readiness
- **Encryption Method Swapping.**
  - Category "**Crypto Agility**", Severity "High".
  - Description: "Efficient encryption method swapping facilitates the deployment of new, quantum-resistant algorithms across your network elements through centralized configuration management. As quantum threats evolve, the ability to quickly update your cryptographic primitives is vital to maintaining a robust and modern…"
  - Assets that "Didn't pass" show a Quantum Safe Status of "Hardware re[fresh required]".
  - — VA img: quantum-readiness-rule-details
- **Communication rules → hardware refresh.** "Devices with quantum safe communication capabilities marked as "Not Supported" — meaning the hardware can never support quantum resistance for that communication protocol — now correctly display a hardware refresh recommendation with the suggested replacement platform." Before this, the refresh recommendation was shown only for Secure Boot. — [Release Notes August 2026](https://iq.cisco.com/docs/saas/release-notes/august-2026.html)
- **ASR 1000 PSK.** ASR 1000 support was added "with select models supporting Pre-Shared Keys as an interim migration option". This is relevant to the IPsec RFC 9370 rule (inferred link). — [Release Notes August 2026](https://iq.cisco.com/docs/saas/release-notes/august-2026.html)
- **Asset-level readiness status taxonomy.** "quantum-ready, hardware refresh required, software upgrade required, to be determined, missing asset information, not eligible". — [VA Ops Guide v1.3.0](https://iq.cisco.com/docs/virtual-appliance/operations/operations-guide-v1.3.0.html)
  - The SaaS Overview pie shows "Hardware refresh required", "To be determined" and "Not eligible". — img: assessments-overview
  - The SaaS doc text lists "hardware refresh is required, to be determined, undetermined, or not eligible". — [Assessments Module](https://iq.cisco.com/docs/saas/getting-started/modules/assessments.html)
- **Known issues.**
  - September 2026: "individual rule assessment pages display an asset's overall Quantum Safe status instead of the status for the selected rule… rules with a "Passed" or "Not Applicable" status may incorrectly display as "Hardware Refresh Required"."
  - Also resolved in September: a generic "To be determined" status was shown where a definite recommendation was due.
  - — [Release Notes September 2026](https://iq.cisco.com/docs/saas/release-notes/september-2026.html)
- **Per-rule result values:** Passed / Didn't pass (Did Not Pass) / Inconclusive (in the main table this is "Unable to Evaluate") / Not applicable. The asset-level badge reads "Not ready". — img: rule-evaluation-details-for-quantum-readiness; VA img: quantum-readiness-rule-details; img: asset-finding-details-for-quantum-readiness
- The FAQ wording is "three (3) critical quantum safe criteria — secure communications, secure platform, and crypto agility", and "which assets are safe, need updates or refresh". — [FAQ](https://iq.cisco.com/docs/faq.html)

### Inferences
- **Pillar mapping** (inferred where truncated):
  - **Quantum Safe Products** (the FAQ's "secure platform"): Secure Boot.
  - **Crypto Agility**: Encryption Method Swapping.
  - **Quantum Safe Communications**: SSH, TLS, IPsec RFC 9370, Wireless, SD-WAN, MACsec.

  Supporting evidence: the deep-insight card "Hardware refresh required for quantum-safe communication protocols", and the AI banner calling TLS "the only secure communication con[trol]".
- **Remediation mapping.**
  - Documented: hardware refresh for Secure Boot, and for communication protocols that are "Not Supported" on the hardware.
  - Inferred: "software upgrade required" when the hardware is capable but the release lacks PQC. "Configuration change" and "feature activation" (wording from Fierce/launch coverage in pqc_assessment_functionality.md) do **not** appear in any Cisco IQ doc or screenshot found. The documented asset statuses use "software upgrade required" rather than "software update", and contain no configuration or feature-activation category.
- **"IPsec RFC 9370"** names the IKEv2 "Multiple Key Exchanges" standard used for hybrid ML-KEM. The rule likely checks whether IKEv2 can or does use an additional PQC key exchange (inferred from the RFC name).
- **"Unable to Evaluate"** counts are large and identical across rules (329 in the VA demo, 9 in the SaaS demo). This suggests the count reflects assets that lack the needed telemetry (for example no IQ Link CLI collection) and is computed per asset, not per rule (inferred).

### Gaps
- The full "Show more" descriptions and the exact pass/fail criteria are not in the doc text for: SSH, TLS, IPsec RFC 9370, Wireless, SD-WAN, MACsec. Example criteria would be which algorithms count as quantum-safe, or whether the check is on capability or on configured use.
- Severity per rule is visible, but no scoring weight or "risk score" scale is documented. The Asset Findings tab text mentions a "risk score".

---

## 3. Which standards can be selected, and how is the selector presented?

### Takeaway
The only standard visible in any official screenshot is **"CNSA 2.0 - NSA /CNSS"**. It appears as a blue text drop-down with a chevron at the top right of the Overview's "Quantum Safe Migration Progress" card, with a target "by Dec 31, 2030". No official doc text lists the other selectable standards (Australia, Canada, Japan, India, and so on).

### Cited Findings
- Selector label "CNSA 2.0 - NSA /CNSS ⌄", with the progress-bar caption "by Dec 31, 2030" and the text "…will require action to become quantum-ready by 2030." — img: assessments-overview ([Assessments Module](https://iq.cisco.com/docs/saas/getting-started/modules/assessments.html))
- The FAQ benchmarks the assessment "against regulatory requirements such as CNSA v2.0". — [FAQ](https://iq.cisco.com/docs/faq.html)
- Searches of every fetched page (Assessments, AI Assistant, release notes Jul–Nov 2026, What's New, FAQ, Supported Product List, VA Ops Guide v1.3.0, IQ Link docs) found no mention of CNSS other than the screenshot label, and none of Australia/ASD, Canada, Japan, India, BSI, ANSSI or NCSC. — the pages above.
- Fierce Network (secondary) says users can "select the applicable standard" per geography. — see pqc_assessment_functionality.md

### Inferences
- The ⌄ chevron implies a list of more than one standard. The date "Dec 31, 2030" probably changes with the selection (inferred).

### Gaps
- The full list of selectable standards and their target dates is not in the official docs. The country list in the assignment (Australia, Canada, Japan, India) could not be verified from iq.cisco.com.

---

## 4. Eligible platforms and IQ Link show commands relevant to crypto

### Takeaway
Quantum Readiness is listed for ASA, FTD, Catalyst 9000 and older Catalyst switches, Nexus/NX-OS, NX-OS ACI mode, IOS-XE, IOS-XR, and SD-WAN Edge (C8000/cEdge, legacy vEdge). It needs Standard or Signature tier and Cisco IQ Link telemetry. The published IQ Link telemetry list includes clear crypto inputs: Secure Boot/trust-chain integrity, SSH, HTTPS/SSL, IKEv1/IKEv2/IPsec, PKI certificates, MACsec and SD-WAN config.

### Cited Findings
- **Supported Product List.** "Quantum Readiness Assessment" appears as a capability for:
  - Adaptive Security Appliance (ASA);
  - "Catalyst 9000 Series Switches, and older Catalyst 2000, 3000, 4000, 6000 series";
  - DC Switching (Nexus series);
  - IOS-XE; IOS-XR; NX-OS; NX-OS (ACI Mode);
  - "SD-WAN Edge (Catalyst 8000 / IOS-XE cEdge; legacy vEdge)";
  - Secure Firewall Threat Defense (FTD).

  It is **not** listed for Catalyst 9800 WLC or Industrial Wireless. — [Supported Product List](https://iq.cisco.com/docs/supported-product-list.html)
- **Pre-conditions on the page:** Standard and Signature tiers; software types IOS-XE, IOS-XR, ASA, +3; telemetry source Cisco IQ Link. — img: quantum-readiness. The full software-type list is "IOS XE, IOS XR, ASA, FTD, NX-OS, and NX-OS ACI". — [Release Notes August 2026](https://iq.cisco.com/docs/saas/release-notes/august-2026.html)
- **Release history.**
  - July: IOS-XE (excluding ASR 1000/ISR 4000), IOS-XR, NX-OS, ACI, FTD, ASA. — [Release Notes July 2026](https://iq.cisco.com/docs/saas/release-notes/july-2026.html)
  - August: added ISR 4000, ASR 1000 (PSK interim), Catalyst 2960/2960-Plus/2960-CX/2960-X, Catalyst 6800, and 17 more Nexus platforms (NX-OS and ACI). — [Release Notes August 2026](https://iq.cisco.com/docs/saas/release-notes/august-2026.html)
- **IQ Link telemetry commands** relevant to crypto, by OS, as published at [Cisco IQ Link Telemetry Commands](https://iq.cisco.com/docs/link/link-telemetry-commands.html). That page covers "Direct Connect and Catalyst Center Commands", and its section headings include command counts.
  - **IOS-XE (Routers, 98 commands):**
    - IPsec/IKE and PKI: `show crypto ikev2 sa`, `show crypto ipsec sa`, `show crypto pki certificates verbose`, `show crypto session brief`
    - Management protocols: `show ip http server secure status`, `show ip ssh`
    - Licensing and config: `show license all`, `show license feature`, `show license right-to-use`, `show sdwan running-config`, `show running-config`, `show version`, `show inventory`
    - Integrity / Secure Boot: `show platform integrity sign nonce 60759`, `show system integrity all compliance nonce 60759`, `show system integrity all measurement nonce 60759`, `show system integrity all trust_chain nonce 60759`
  - **IOS-XE (Switches, 101), (VSS Switches, 69), (Catalyst 4500E, 77):** same family: crypto ikev2/ipsec sa, pki certificates verbose, `show ip http server secure status`, `show ip ssh`, licence commands, platform/system integrity commands. The C9800 set (92) has pki, ssh and integrity commands plus `show wireless …` commands.
  - **IOS-XR (8000 / ASR9K / NCS / XRv):** `show crypto isakmp sa`, `show crypto session`, `show crypto ikev2 sa`, `show crypto ipsec sa`, `show macsec mka session detail`, `show macsec mka summary`, `show ssh server` (NCS adds `show ssh session detail`), `show license all`, `admin show version` / `show version`, `show running-config`.
  - **NX-OS (N3K/N5K/N6K/N7K/N9K/N1K/VDC):** `show ssh ciphers`, `show ssh kexalgos`, `show ssh key types`, `show macsec mka session`, `show macsec policy`, `show license usage`, `show running-config`, `show version`. **NX-OS (ACI)** has only `show inventory` and `show version` among the relevant commands.
  - **ASA (29):** `show crypto ca certificates`, `show crypto ikev2 sa detail`, `show crypto ipsec sa detail`, `show crypto isakmp sa detail`, `show crypto ipsec ikev1 transform set`, `show crypto ipsec ikev2 ipsec proposal`, `show ssl`, `show ssl ciphers`, `show running-config`, `show version`.
  - **FTD (22):** `show crypto ikev2 sa detail`, `show crypto ipsec sa detail`, `show crypto isakmp sa detail`, `show crypto ipsec ikev1 transform set`, `show crypto ipsec ikev2 ipsec proposal`, `show ssl`, `show ssl ciphers`, `show version system`.
  - **IOS classic (51/69/62):** `show ip ssh`, `show license feature`, `show idprom all`, `show running-config`, `show version`.
  - Note on the page: "For other Cisco operating systems not listed below… Cisco IQ Link and Cisco IQ Virtual Appliance may still collect additional CLI commands."

### Inferences
- Likely mapping of rules to collected data (inferred, not documented):
  - **Secure Boot** → PID/family lookup, plus `show platform integrity` / `show system integrity … trust_chain`.
  - **SSH** → `show ip ssh`, `show ssh server`, `show ssh kexalgos/ciphers/key types`.
  - **TLS** → `show ip http server secure status`, `show ssl`, `show ssl ciphers`, `show crypto pki certificates`.
  - **IPsec RFC 9370** → `show crypto ikev2 sa`, ipsec sa, isakmp sa, ikev2 proposals/transform sets.
  - **MACsec** → `show macsec mka …`, `show macsec policy`.
  - **SD-WAN** → `show sdwan running-config`.
  - **Wireless** → C9800 `show wireless …` commands.
  - **Encryption Method Swapping** → software version and licence data plus running-config.
- Two observations support that some rules are capability lookups by hardware and release, not live session inspection: ACI mode collects no crypto commands, and the Secure Boot evidence is "Matched on Product Family/ID".

### Gaps
- The docs do not map any command to any rule.
- The "17 additional Nexus platforms" are not enumerated.

---

## 5. What does the CBOM view show?

### Takeaway
No official screenshot or UI description of a CBOM view was found. The docs mention CBOM only in release-note text (beta since July 2026; extended to ASA/FTD in October 2026) and in the AI Assistant prompt-library topic. The only documented CBOM fields are, for ASA/FTD: cipher suites, IKEv1/IKEv2 transform sets and proposals, and ISAKMP policy details.

### Cited Findings
- "The device cryptographic bill of materials (CBOM) feature is in beta." — [Release Notes July 2026](https://iq.cisco.com/docs/saas/release-notes/july-2026.html)
- "Quantum Safe Readiness now extends device cryptographic bill of materials (CBOM) collection to Cisco ASA and Firepower Threat Defense (FTD) devices, including cipher suites, IKEv1/IKEv2 transform sets and proposals, and ISAKMP policy details… See the Supported Product List for the current list of supported platforms." — [Release Notes October 2026](https://iq.cisco.com/docs/saas/release-notes/october-2026.html); [What's New](https://iq.cisco.com/docs/saas/whats-new/index.html)
- The AI Assistant Prompt Library topic "Assessments - Quantum" covers "cryptographic inventory (CBOM) visibility". — [AI Assistant](https://iq.cisco.com/docs/saas/getting-started/modules/ai-assistant.html)
- Neither the Assessments module doc (SaaS) nor the VA v1.3.0 Ops Guide has a CBOM section or image. The quantum asset drill-down shows only the "Readiness" and "Asset and Rule Info" tabs. — [Assessments Module](https://iq.cisco.com/docs/saas/getting-started/modules/assessments.html); [VA Ops Guide v1.3.0](https://iq.cisco.com/docs/virtual-appliance/operations/operations-guide-v1.3.0.html)

### Inferences
- The ASA/FTD CBOM fields line up one-to-one with the telemetry commands `show ssl ciphers`, `show crypto ipsec ikev1 transform set`, `show crypto ipsec ikev2 ipsec proposal` and `show crypto isakmp sa detail` (inferred).
- Because no UI page is documented, the beta CBOM may be reachable mainly through the AI Assistant, the Assessments API, or Quantum Readiness evidence rather than as a standalone screen (inferred).

### Gaps
- The CBOM UI layout, its columns and its entry point are undocumented in official sources. The CBOM fields for IOS-XE/XR/NX-OS are also not listed.
