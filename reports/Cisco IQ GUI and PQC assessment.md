# Cisco IQ Maps Quantum Risk in Eight Rules

Cisco IQ, the successor to CX Cloud, has one consistent GUI layout. A thin global top bar holds the AI Assistant, notifications, Help and the profile/account switcher. A Home "Launchpad" offers module tiles. Each module (Assets, Assessments, Support) has its own left rail of pages. Every page follows the same path: Overview dashboard, then a filterable list, then a detail view with tabs. Each step carries an "Ask AI" button and AI "Insights" panels. The post-quantum assessment lives in the Assessments module. The left rail calls it **"Quantum Safe Infrastructure"**, but the page title is **"Quantum Readiness Assessment"**. It is a deterministic, telemetry-driven evaluation of **eight rules** grouped into **three pillars**:

- **Quantum Safe Products:** Secure Boot (Critical).
- **Crypto Agility:** Encryption Method Swapping (High).
- **Quantum Safe Communications:** SSH, TLS, IPsec RFC 9370, Wireless, SD-WAN and MACsec (all High). This pillar assignment is inferred from truncated labels.

Results come in four labels: Passed, Did Not Pass, Inconclusive/Unable to Evaluate, and Not Applicable. Drill-downs end in per-asset evidence ("Matched on Product Family/ID") and a remediation recommendation. The documented remediation is a hardware refresh that names a replacement platform. The Assessments Overview benchmarks the estate against a selectable standard; the default is "CNSA 2.0 - NSA /CNSS", with a target of Dec 31, 2030. Eligibility needs three things: Standard or Signature support on the asset, Cisco IQ Link CLI telemetry, and a supported OS (IOS-XE, IOS-XR, NX-OS, ACI, ASA, FTD). Signature adds AI "Deep Insights". Users cannot launch a run from the GUI: results refresh as telemetry is processed, and the GUI only displays them. Several widely repeated claims do not hold up against Cisco's own screenshots:

- No Cisco source confirms the "four outcomes" taxonomy from launch press (hardware refresh, software update, configuration change, feature activation).
- The only selectable standards confirmed are CNSA 2.0 (screenshot) and, from one auto-generated video transcript, Australia, Canada, Japan and India.
- The doc text's result names ("Pass, Fail, Warning, Error") and Deep Insight tags ("Critical, Opportunity, Trend, Positive") differ from what the screens show.

## How to read this report

This report combines six research note sets compiled on 2026-11-28. Where they disagree, the newest set wins. That set was built from 26 official screenshots downloaded from iq.cisco.com: 21 from the SaaS Getting Started guide (October 2026 image set) and 5 from the Virtual Appliance (VA) v1.3.0 Operations Guide. All screenshots use demo data with blurred names, so counts are illustrative. The docs carry a banner warning that some capabilities "may not yet be visible in your Cisco IQ Account as they are being rolled out before November 17, 2026" ([Release Notes October 2026](https://iq.cisco.com/docs/saas/release-notes/october-2026.html)). Every substantive claim carries an evidence tag:

| Tag | Meaning | Reliability |
|---|---|---|
| **[S]** | Seen in an official Cisco screenshot on iq.cisco.com (exact on-screen label) | Highest for labels and layout |
| **[D]** | Stated in official doc text (iq.cisco.com: Getting Started, Release Notes, FAQ, Support Tiers, Supported Product List) | High; text sometimes lags or leads the UI |
| **[V]** | Stated in an official Cisco video, known from its auto-generated transcript or chapter list (frames not viewed) | Medium; transcription errors occur |
| **[P]** | Press, partner, analyst or community source, often seen only as a search snippet | Low to medium; usually repeats Cisco briefings |
| **[I]** | Inferred by the research team from layout, naming or telemetry | Hypothesis; not documented |

## Cisco IQ replaced CX Cloud as a tier-gated, AI-first support portal

Cisco announced Cisco IQ at Partner Summit on **Nov 4, 2025**. It is "the customer-facing, AI-powered experience that connects the entire customer journey with Cisco Services" and comes at no extra cost with a Cisco Support contract ([FAQ](https://iq.cisco.com/docs/faq.html)) [D]. It has replaced CX Cloud: **telemetry updates to customer CX Cloud instances stopped on Aug 14, 2026**. Cisco calls this "only a portal change" with "no impact to our Support Offers" ([CX Cloud EoA notice](https://www.cisco.com/c/dam/en/us/support/docs/cx/cx-cloud/CX-Cloud-End-of-Availability-Announcement.pdf)) [D]. CX Cloud accounts migrate in place through a banner flow. Smart Net Total Care users get no direct migration ([FAQ](https://iq.cisco.com/docs/faq.html)) [D]. The earliest dated release notes are from April 23, 2026 ([Release Notes April 2026](https://iq.cisco.com/docs/saas/release-notes/april-2026.html)) [D]. Fierce Network separately puts platform GA at April 24, 2026 ([Fierce Network](https://www.fierce-network.com/cloud/cisco-rides-mythos-effect-ai-threats-age-out-old-gear)) [P].

The GUI has no product editions. Features are **entitled per asset by support tier**: No Support, Basic, Standard and Signature, with capabilities cumulative across tiers ([Cisco Support Tiers](https://iq.cisco.com/docs/saas/support-tiers.html)) [D]. That one rule explains much of what a user sees. Security Advisories and Field Notices appear at every tier. "Quantum Readiness insights" need Standard. "Quantum Readiness deep insights" need Signature. Most Standard and Signature insights also need telemetry ([Support Tiers](https://iq.cisco.com/docs/saas/support-tiers.html)) [D]. Cisco IQ runs as SaaS (with the on-prem Cisco IQ Link collector VM), as an On-Prem Air-Gapped Virtual Appliance (available since July 2026), or On-Prem Tethered. Each VA instance has its own UI. Without a GPU node, a VA has no Ask AI ([FAQ](https://iq.cisco.com/docs/faq.html)) [D]. The docs changed vocabulary from "applications" (April–June 2026) to **"modules"** (July 2026 onward) ([FAQ](https://iq.cisco.com/docs/faq.html); [Release Notes July 2026](https://iq.cisco.com/docs/saas/release-notes/july-2026.html)) [D]. That is why one webinar chapter is titled "Applications overview: Assets, Assessments, and Support" ([Cisco IQ in Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-in-action-applications-assessments-and-support.html)) [V].

## A thin top bar and per-module left rails frame every screen

### The global shell

The screenshots resolve a question the text docs leave open: Cisco IQ has **both** a global top bar and a per-module left rail [S]. The visual style is a dark navy-to-magenta/purple gradient with rounded translucent cards [S]. The **top bar** has the "cisco IQ" logo at the left. On the right, in order, sit:

- the AI Assistant icon (the teal/blue Cisco IQ ring),
- a notifications bell,
- a Help "?" icon,
- a divider,
- a person icon with the user/account name and a chevron that opens the profile and account switcher.

**There is no global search box** ([screenshot: landing-page](https://iq.cisco.com/docs/assets/images/saas/getting-started/forge/oct-2026/landing-page.png); [screenshot: embedded-ai-assistant](https://iq.cisco.com/docs/assets/images/saas/getting-started/forge/oct-2026/embedded-ai-assistant.png)) [S]. The VA v1.3.0 header is the same minus the bell ([VA screenshot: quantum-readiness-rule-filtering](https://iq.cisco.com/docs/assets/images/virtual-appliance/operations-v1.3.0/quantum-readiness-rule-filtering.png)) [S].

Inside a module, the **left rail** starts with a boxed **module-switcher button** that shows the current module name and a chevron (for example "Assessments ›"), followed by that module's pages [S]. The Home/Launchpad has no left rail [S]. Two more controls appear on every page: an outlined **"Ask AI"** button at the top right, and a floating round purple **feedback (thumbs) button** at the bottom right [S]. A webinar describes the feedback control as the route for feature requests, UX feedback and issues ([Turning Insights into Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-fundamentals-turning-insights-into-action.html), ~32:11) [V].

The text docs describe navigation as a **"Home menu"** with entries Home > Assets, Home > Assessments, Home > Support and Home > System Settings (admins only). Module pages are reached from the "left-hand panel" ([Assessments Module](https://iq.cisco.com/docs/saas/getting-started/modules/assessments.html); [Support Module](https://iq.cisco.com/docs/saas/getting-started/modules/support.html); [System Settings](https://iq.cisco.com/docs/saas/getting-started/system-settings/index.html)) [D]. Videos speak of both a "top menu" and a "left menu" ([July 2026 Quantum Risk](https://www.cisco.com/c/en/us/customer-success/video/demo/cisco-iq-july-2026-quantum-risk.html)) [V]. This fits the screenshots if the Home menu opens from the module switcher or the logo. No screenshot shows the Home menu open, so its exact trigger is **[I]**.

### Global menus

The **Help menu** has four documented functions:

- "Open a case > Cisco IQ Issue or Asset Issue" ([Common Capabilities](https://iq.cisco.com/docs/saas/getting-started/modules/common.html)) [D].
- "Report an Issue", added in July 2026 ([Release Notes July 2026](https://iq.cisco.com/docs/saas/release-notes/july-2026.html)) [D].
- Reference documents: the Getting Started guide, learning videos, the Supported Product List, the Offer Disclosure and the AI Transparency technical note ([Turning Insights into Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-fundamentals-turning-insights-into-action.html), ~11:37) [V].
- Release notes, which are also reached through Help ([July 2026 Quantum Risk](https://www.cisco.com/c/en/us/customer-success/video/demo/cisco-iq-july-2026-quantum-risk.html)) [V].

The **User Profile menu** holds three things:

- **User Settings**, with tabs **Personal Token Management** ("Add New") and **Support Case Preferences**.
- **Change**, which switches accounts. The account selection screen gains an "Account Type" column when a user spans partner and customer accounts.
- A **Language** drop-down: English, Japanese, Korean, Mandarin, Spanish.

Sources: ([User Settings](https://iq.cisco.com/docs/saas/getting-started/user-settings.html); [Onboarding](https://iq.cisco.com/docs/saas/getting-started/onboarding.html); [What's New](https://iq.cisco.com/docs/saas/whats-new/index.html); [Common Capabilities](https://iq.cisco.com/docs/saas/getting-started/modules/common.html)) [D]. Supported browsers are the latest Chrome, Edge, Safari and Firefox ([Onboarding](https://iq.cisco.com/docs/saas/getting-started/onboarding.html)) [D].

### Reconstructed navigation tree

| Area | Entry path | Pages / tabs (exact labels where confirmed) | Evidence |
|---|---|---|---|
| Home > Launchpad | Default landing after SSO login | "Welcome, <name>"; collapsible "Get Started" card; embedded "AI Assistant" card; "Modules" card with tiles Assets, Assessments, Support; Resources > "Cisco IQ API Docs"; Data Lens entry | [S] for cards; [D] for Resources and Data Lens |
| Home > Dashboards | Dashboards tab | Hardware Planning; Peer Benchmarks (SaaS only, not for partners) | [D] |
| Home > Playbooks | "From the Cisco IQ Home page, click Playbooks" | Resilient Infrastructure Playbook with tabs "Exposure Assessment", "Infrastructure Modernization", "Defense Resiliency" | [S] [D] |
| Home > Reports | "Your Reports" from Home | Tabs "Your Reports", "Executive Reports" | [D] |
| Home > Data Lens (beta, Oct 2026) | "click Data Lens from the Launchpad" | Estate Composition Sankey explorer | [D] |
| Assets | Home menu > Assets, or Launchpad tile | Overview, Inventory, Service Contracts, Services EA Summary, End of Life (Hardware / Software) | [D] |
| Assessments | Home menu > Assessments, or Launchpad tile | Overview, "Findings by Asset" (rail) / "Asset Findings" (page title), *divider*, Security Advisories, Security Hardening, Configuration, **Quantum Safe Infrastructure**, Field Notices, Software Release Conformance, Certificate Expiration, Priority Bugs (below crop) | [S] for order through Certificate Expiration; [D] for Priority Bugs |
| Support | Home > Support, or Launchpad tile | Overview, Cases, Your Cases, RMAs, Your RMAs | [D] |
| System Settings (Account Admins only) | Home > System Settings (opens Account Details) | Account Details, Data Connectors, Service Contracts, Identity & Access (Users, User Groups, Resource Groups, Service Accounts, Partners), Tags, File Upload, Package Catalog, Virtual Appliances | [D] |
| Global | Top bar / every page | AI Assistant icon, bell, Help, Profile menu; "Ask AI" button; feedback button | [S] |

Sources for the tree: ([Getting Started for Customers](https://iq.cisco.com/docs/saas/getting-started/getting-started.html); [Getting Started for Partners, permission matrix](https://iq.cisco.com/docs/saas/getting-started/partner-getting-started.html); [Assessments Module](https://iq.cisco.com/docs/saas/getting-started/modules/assessments.html); [Playbooks](https://iq.cisco.com/docs/saas/getting-started/playbooks.html); [Dashboards](https://iq.cisco.com/docs/saas/getting-started/dashboards.html); [Reports](https://iq.cisco.com/docs/saas/getting-started/reports.html); [Data Lens](https://iq.cisco.com/docs/saas/getting-started/data-lens.html); [VA screenshot: quantum-readiness-rule-filtering](https://iq.cisco.com/docs/assets/images/virtual-appliance/operations-v1.3.0/quantum-readiness-rule-filtering.png)).

### Shared controls

Nearly every list page uses one **toolbar**: Search, "Filters" (drop-down), "N results", "Export", "Saved Filters" (drop-down), and a gear icon for column settings [S]. The docs specify how these behave ([Common Capabilities](https://iq.cisco.com/docs/saas/getting-started/modules/common.html)) [D]:

- **Filters** are built from Attribute, Operator ("Contains", "Is", "Is not", "Is empty", "Is not empty") and Value. "Apply Filter", then "Save filter" names and stores a filter per user and per account. "Saved Filters > Manage saved filters" edits or deletes them.
- **Table Settings** toggles Charts and Insights, offers densities "Condensed", "Compact", "Comfy" and "Spacious", and lets users pick columns and drag to reorder them. "The Name column cannot be removed."
- **Export** goes to .xls or .csv. The flow is: file type, row option, file name, column checkboxes, Export.
- **Customize** on dashboards allows drag-and-drop of widgets, deletion, "Reset to default", and "Save", which shows "Dashboard Saved". Layouts are stored per user.
- The **AI Insights panel** ("AI-driven analysis of the data on that page") has Expand, thumbs feedback and **"Full Analysis"**. Full Analysis can be customized in natural language, "refocused", reordered, then saved to Your Reports or downloaded as PDF.

The webinars show this AI customization working as tracked changes that the user reviews and "Keep"s ([Turning Insights into Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-fundamentals-turning-insights-into-action.html)). They also note that dashboard graphs could not be downloaded directly ([Cisco IQ in Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-in-action-applications-assessments-and-support.html)) [V]. Colours follow one scheme [I from S]: red means not ready, didn't pass or hardware refresh; amber means inconclusive; a blue check means passed; grey means not eligible; yellow marks the "Quantum-ready" segment of the pillar bars. Critical severity uses a red hexagon with an ×, and High an orange diamond with "!" [S].

## Four modules and five Home areas carry the pages and widgets

### Home / Launchpad and the AI Assistant

The Launchpad shows a header "Welcome, <name>" followed by stacked full-width cards [S]:

- A collapsible **"Get Started"** card. It is a guided journey that varies by role. For admins the steps are Connecting Cisco Cloud Products, Adding Service Contracts, Connecting Cisco IQ Link, Managing User Access (at least two users) and Exploring Cisco IQ ([Getting Started](https://iq.cisco.com/docs/saas/getting-started/getting-started.html)) [D].
- An embedded **"AI Assistant"** card with the prompt "How can I help today?". It shows four suggested-prompt tiles in a 2×2 grid, such as "Summarize assets past Last Date of Support (LDOS)." and "Are there any advisories related to DHCP?". Below them are the input "Ask the AI Assistant a question" with paperclip and send icons, and the footer "Assistant can make mistakes. Verify responses." ([screenshot: embedded-ai-assistant](https://iq.cisco.com/docs/assets/images/saas/getting-started/forge/oct-2026/embedded-ai-assistant.png)) [S].
- A **"Modules"** card with three tiles. Assessments is described as "Automated security assessments that evaluate device configurations and advisories to identify vulnerable assets" [S].

The full-screen **AI Assistant** has three parts [S]:

- A left panel with "New thread", "Prompt library", and "Threads" grouped by month.
- A centre prompt area.
- Top-right controls for new thread, view size and close.

The docs add several capabilities ([AI Assistant](https://iq.cisco.com/docs/saas/getting-started/modules/ai-assistant.html); [Release Notes October 2026](https://iq.cisco.com/docs/saas/release-notes/october-2026.html)) [D]:

- File upload: .txt, .xls, .csv, .jpg, .pdf, .zip and archive formats, 100 MB per file and 500 MB per thread.
- "Analyze Response", which builds a chart summary with "Download PDF", "Customize" and "Save" (to Your Reports).
- CSV export of large result sets. Long requests run as background tasks.
- Chat history kept server-side for one year (October 2026).

The **Prompt Library** has filters for Availability (New/All) and "All topics", plus a search field "Try searching for a use case", "Sort by" Newest/Most popular, and Copy/Edit on each card. The topic list includes **"Assessments - Quantum"**, which covers the three pillars "and cryptographic inventory (CBOM) visibility" ([AI Assistant](https://iq.cisco.com/docs/saas/getting-started/modules/ai-assistant.html)) [D]. Cisco Support Resale partners cannot use the assistant, and device-level troubleshooting needs Standard or higher plus IQ Link v1.2.5+ (same source) [D].

### Assets, Support, Dashboards, Playbooks, Data Lens and Reports

| Module / area | Key widgets and controls | Evidence and source |
|---|---|---|
| **Assets Overview** | Total Assets; Key Asset Metrics; Covered / Uncovered Assets; Assets Covered by Service Contracts; LDOS Outlook; Assets with / without Telemetry Data; Assets with Critical or High Security Advisories; Assets by Importance; Asset Breakdown (Top 5 Product Families, Install-At Locations, Software Versions, Asset Roles). "View Details" opens Inventory. | [D] [Assets Module](https://iq.cisco.com/docs/saas/getting-started/modules/assets.html) |
| **Inventory** | A row of chart filters (bar lists for high-cardinality fields, donuts for Role, Importance, Support Tier, Physical Type) that stack with search and Filters; Insights panel; "Edit assets" (admin override of Role/Importance); "Manage Tags"; More Options > "Create a case". Asset detail tabs: Details, Product Alerts, Hardware, Software. | [D] same source |
| **In-app case flow** | "Select Asset" > "Describe Issue" ("What's wrong with the asset?", "Request replacement (RMA)", "Ask AI about this case") > "Review Case" (auto severity; "As soon as possible" / "Scheduled time" / "On standby") > Submit | [D] same source |
| **Support Overview** | Cases Pending Customer Action (S1/S2 vs S3/S4); RMAs Pending Returns; Draft RMAs; Open Cases by Severity; Open Cases by Case Status; Opened and Closed Cases trend. Clicking a bar opens Cases with filters already applied. | [D] [Support Module](https://iq.cisco.com/docs/saas/getting-started/modules/support.html) |
| **Cases / RMAs** | Default filter "Case State: Open"; CSV export (max 10,000 rows); close or reopen (within 14 days). Case tabs: Summary, Notes, Files, Associated bugs, Associated RMAs. AI-generated fields carry a star icon. | [D] same source |
| **Dashboards** | Hardware Planning (LDOS metrics, "Open in Assets"); Peer Benchmarks ("Your Company Profile", Telemetry-Enabled Assets, LDOS Outlook, advisories / field notices comparisons) | [D] [Dashboards](https://iq.cisco.com/docs/saas/getting-started/dashboards.html) |
| **Resilient Infrastructure Playbook** | Subtitle "Three pillars that work as a continuous cycle…". Tabs Exposure Assessment / Infrastructure Modernization / Defense Resiliency. "Map the Attack Surface" card with "What to focus on" KPI tiles, "Suggested actions", an "Asset Telemetry Status" pie and an "Asset Coverage by Importance" stacked bar. IOS-XE upgrade workflow has stages Plan, Prepare, Execute, Verify. | [S] [screenshot](https://iq.cisco.com/docs/assets/images/saas/getting-started/forge/oct-2026/resilient-infrastructure-playbook.png); [D] [Playbooks](https://iq.cisco.com/docs/saas/getting-started/playbooks.html) |
| **Data Lens (beta)** | Summary stats; "Estate Composition" Sankey with Stages (drag, remove, "Add stage"); "Outlook projection" slider (today to three years) with Play/Pause; filters with live CEL preview; "Filter on selection" / "View Assets" | [D] [Data Lens](https://iq.cisco.com/docs/saas/getting-started/data-lens.html) |
| **Reports** | "Your Reports": saved AI analyses with "Regenerate" (creates a snapshot), a snapshot version drop-down, "Delete snapshot", "Customize". "Executive Reports" (Signature account admins): growth and service-review PDFs kept 12 months. | [D] [Reports](https://iq.cisco.com/docs/saas/getting-started/reports.html) |

The webinars describe the Playbook in two ways: as a three-step cycle ([Cisco IQ in Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-in-action-applications-assessments-and-support.html), 33:10) and as a four-step flow: map, prioritize by Importance, upgrade, modernize ([Turning Insights into Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-fundamentals-turning-insights-into-action.html), 35:35–39:10) [V]. The screenshot shows three tabs, each holding several step cards [S]. That suggests the "four steps" are cards inside the tabs, not a different structure [I].

### Assessments: one template for nine assessment types

The Assessments module hosts Security Advisories, Field Notices, Security Hardening, Configuration, Software Release Conformance, Certificates (TLS expiry), Priority Bugs (added October 2026) and Quantum Readiness. Asset Findings gives a per-asset view across all of them ([Assessments Module](https://iq.cisco.com/docs/saas/getting-started/modules/assessments.html)) [D]. Each assessment page uses the same template: About the Assessment, then Assessment Pre-Conditions, Execution Outcome / Summary, Deep Insights, and a Rule Evaluations table. From there users drill down to Rule detail, and then to Asset detail with a result tab plus an "Asset and Rule Info" tab [S][D]. The result vocabulary varies by type ([Assessments Module](https://iq.cisco.com/docs/saas/getting-started/modules/assessments.html)) [D]:

- Security Advisories: Affected / Potentially Affected.
- Software Conformance: Conformant / Non-Conformant / Inconclusive / Not Applicable.
- Hardening and Configuration: Did Not Pass / Passed / Inconclusive / Not Applicable.

The **Asset Findings** list has the columns Name, Serial Number, IP Address, Importance, Support Tier, then one column per assessment (Configuration, Security, Field Notices, Priority Bugs and more, behind the gear icon) ([screenshot: asset-findings](https://iq.cisco.com/docs/assets/images/saas/getting-started/forge/oct-2026/asset-findings.png)) [S]. Each asset's "Quantum Readiness" tab "provides the risk score and security metrics" ([Assessments Module](https://iq.cisco.com/docs/saas/getting-started/modules/assessments.html)) [D]. No screenshot shows that risk score, and its scale is undocumented.

## Admins configure tenants, collectors and access under System Settings

System Settings is "only available to Account Administrators" and opens on **Account Details**. That page shows Account name (the only editable field), Account type, Data storage region, Users, Create date, Account admins, Account ID and Last login date ([System Settings](https://iq.cisco.com/docs/saas/getting-started/system-settings/index.html); [Account Details](https://iq.cisco.com/docs/saas/getting-started/system-settings/account-details.html)) [D]. None of the System Settings doc pages contains screenshots, so everything below is **[D]** only.

**Onboarding** is self-service. A user with a Cisco.com (CCO) ID creates the account, enters a company account name, chooses the primary data storage region (AMER, EMEA or APJC), and becomes Account Administrator. Cisco staff cannot create accounts for customers ([Onboarding](https://iq.cisco.com/docs/saas/getting-started/onboarding.html); [FAQ](https://iq.cisco.com/docs/faq.html)).

**Data Connectors** has two kinds of entry:

- **Cloud connectors** for Intersight, Meraki Dashboard (API key), SD-WAN Manager (v20.6+, tied to a Smart Account) and Webex Control Hub. First collection takes about an hour, then refreshes run daily (hourly for SD-WAN).
- **"Add Cisco IQ Link"**. The admin picks a hypervisor and version, downloads the OVA/VHD, then pairs the VM with a Device ID and Claim Code valid for five minutes. Each Link instance has More Options for "Edit maintenance", "Edit update schedule" and "Accelerated Support Access". The last one toggles "Cisco IQ Link Rapid Resolution" and "TAC Remote Access". Each instance supports up to 20 Catalyst Centers.

Legacy CSPC and CX Agent collectors appear only in accounts migrated from CX Cloud ([Data Connectors](https://iq.cisco.com/docs/saas/getting-started/system-settings/data-connectors.html)). A community thread records the pairing state "Connected, Input required" under a path the poster called Connections / Data Sources / IQ Link ([Cisco Community](https://community.cisco.com/t5/cisco-iq/cisco-iq-link-failure/m-p/5561278/highlight/true)) [P]. That label differs from the documented "Data Connectors", so treat it as informal wording [I].

The other pages:

- **Service Contracts** lets admins pick contracts their CCO ID is entitled to. No contract numbers are typed in ([Service Contracts](https://iq.cisco.com/docs/saas/getting-started/system-settings/service-contracts.html)).
- **Identity & Access > Users** offers "Add User" (email, user groups, role, resource group, invitation email) and the row actions Edit access, Activate, Deactivate and Delete ([Users](https://iq.cisco.com/docs/saas/getting-started/system-settings/users.html)).
- **User Groups** includes the default group "All account users", which cannot be edited ([User Groups](https://iq.cisco.com/docs/saas/getting-started/system-settings/user-groups.html)).
- **Resource Groups** are "dynamic collections" of assets that limit a role's data scope ([Resource Groups](https://iq.cisco.com/docs/saas/getting-started/system-settings/resource-groups.html)).
- **Service Accounts** are API identities with a one-time secret token ([Service Accounts](https://iq.cisco.com/docs/saas/getting-started/system-settings/service-accounts.html)).
- **Partners** grants partner access: "Add partner", then "Grant login access" ([Partners](https://iq.cisco.com/docs/saas/getting-started/system-settings/partners.html)).
- **Tags** creates key:value tags.
- **File Upload** has a CSV template; uploaded rows appear with the "Customer Upload" data source.
- **Package Catalog** provides IQ Link and VA install and upgrade packages for ESXi, Hyper-V and KVM/Nutanix.
- **Virtual Appliances** has "Add Cisco IQ Tethered".

Sources for Tags, File Upload, Package Catalog and Virtual Appliances: ([Tags](https://iq.cisco.com/docs/saas/getting-started/system-settings/tags.html); [File Upload](https://iq.cisco.com/docs/saas/getting-started/system-settings/file-upload.html); [Package Catalog](https://iq.cisco.com/docs/saas/getting-started/system-settings/package-catalog.html); [Virtual Appliances](https://iq.cisco.com/docs/saas/getting-started/system-settings/virtual-appliances.html)).

**Roles** follow a two-role model: Account Administrator and Account Viewer/Viewer, scoped by resource groups. Partner roles are Partner Administrator and Partner Viewer. A full customer RBAC matrix is not published ([Getting Started](https://iq.cisco.com/docs/saas/getting-started/getting-started.html); [Getting Started for Partners](https://iq.cisco.com/docs/saas/getting-started/partner-getting-started.html)). The **APIs** reached GA in October 2026 in five families: Assessments, Assets Management, IAM, Product and System. Their documentation sits in the product at Launchpad > Resources > Cisco IQ API Docs. The Assessments API "runs point-in-time analyses for selected assets" ([Release Notes October 2026](https://iq.cisco.com/docs/saas/release-notes/october-2026.html); [User Settings](https://iq.cisco.com/docs/saas/getting-started/user-settings.html)) [D].

## The Quantum Readiness assessment runs eight deterministic rules across three pillars

### One capability, six names

Cisco calls this feature by six different names, and anyone searching its docs will meet all of them. In order of how likely a user is to see them:

| Name | Where it appears | Evidence |
|---|---|---|
| **Quantum Safe Infrastructure** | Assessments left-rail item; July/August 2026 release notes | [S] [D] |
| **Quantum Readiness Assessment** | Page title (SaaS and VA); Supported Product List; VA release notes | [S] [D] |
| **Quantum Readiness** | Overview section heading; Support Tiers; Asset Findings tab | [S] [D] |
| **Quantum Safe Network Infrastructure Assessment** | First line of the on-page "About the Assessment" text; an August resolved issue | [S] [D] |
| **Quantum Safe Readiness** | October 2026 release notes; Feature Overview webinar tab name | [D] [V] |
| **Quantum Ready Assessment(s)** | FAQ; Cisco Live June 2026 launch blog and press | [D] [P] |

Sources: ([VA screenshot: quantum-readiness-rule-filtering](https://iq.cisco.com/docs/assets/images/virtual-appliance/operations-v1.3.0/quantum-readiness-rule-filtering.png); [screenshot: quantum-readiness](https://iq.cisco.com/docs/assets/images/saas/getting-started/forge/oct-2026/quantum-readiness.png); [Release Notes August 2026](https://iq.cisco.com/docs/saas/release-notes/august-2026.html); [FAQ](https://iq.cisco.com/docs/faq.html); [Cisco Blogs, 2026-06-02](https://blogs.cisco.com/customerexperience/cisco-iq-scaling-secure-resilience)). A faithful description or replica should use **"Quantum Safe Infrastructure" as the rail label and "Quantum Readiness Assessment" as the page title** [S].

### Timeline

| Date | Event | Evidence |
|---|---|---|
| Jun 2, 2026 | Cisco Live: "Quantum Ready Assessment" announced. It "evaluates secure communications and secure platforms to determine crypto-agility" and yields "a practical roadmap of recommended actions" ([Cisco Blogs](https://blogs.cisco.com/customerexperience/cisco-iq-scaling-secure-resilience)); global availability planned for July 2026 ([Cisco Newsroom](https://newsroom.cisco.com/c/r/newsroom/en/us/a/y2026/m06/cisco-unveils-agentic-platform-for-operating-and-defending-critical-it-infrastructure.html)) | [D] blog read in full; [P] press release snippet |
| Jul 2026 | Shipped in SaaS for IOS-XE (excluding ASR 1000/ISR 4000), IOS-XR, NX-OS, ACI, FTD and ASA; "device cryptographic bill of materials (CBOM) feature is in beta" ([Release Notes July 2026](https://iq.cisco.com/docs/saas/release-notes/july-2026.html)) | [D] |
| Aug 2026 | Added ISR 4000, ASR 1000 ("select models supporting Pre-Shared Keys as an interim migration option"), Catalyst 2960 family, Catalyst 6800 and 17 more Nexus platforms. Communication protocols marked "Not Supported" now show a hardware refresh recommendation with a suggested replacement platform; before this, only Secure Boot did ([Release Notes August 2026](https://iq.cisco.com/docs/saas/release-notes/august-2026.html)) | [D] |
| Sep 2026 | Fixed the generic "To be determined" status. Known issue: rule pages show the asset's overall status, so "Passed" or "Not Applicable" rules may display "Hardware Refresh Required" ([Release Notes September 2026](https://iq.cisco.com/docs/saas/release-notes/september-2026.html)) | [D] |
| Oct 2026 | CBOM extended to ASA/FTD; Quantum Readiness added as an AI Assistant prompt category; VA v1.3.0 ships the "Quantum Readiness Assessment" ([Release Notes October 2026](https://iq.cisco.com/docs/saas/release-notes/october-2026.html); [VA Release Notes v1.3.0](https://iq.cisco.com/docs/virtual-appliance/release-notes/release-notes-v1.3.0.html)) | [D] |
| Nov 2026 | De-duplication removed duplicate and invalid findings, "resulting in noticeably lower finding counts" ([Release Notes November 2026](https://iq.cisco.com/docs/saas/release-notes/november-2026.html)) | [D] |

### Assessments Overview: progress card, standards selector, pillars and infrastructure pie

The **Assessments Overview** is one long scrolling page. Its section headings run in this order: **Security Assessments, Quantum Readiness, Quantum Safe Pillars, an Infrastructure Summary card, Other Assessments** ([screenshot: assessments-overview](https://iq.cisco.com/docs/assets/images/saas/getting-started/forge/oct-2026/assessments-overview.png)) [S]. The text docs put the quantum widgets inside the "Security Assessments" group ([Assessments Module](https://iq.cisco.com/docs/saas/getting-started/modules/assessments.html)) [D]. On screen they are separate headings with info icons.

The **Quantum Readiness** section is one full-width card titled **"Quantum Safe Migration Progress"**. At its top right is a blue text drop-down reading **"CNSA 2.0 - NSA /CNSS"** with a chevron [S]. The card has two columns:

- **Left column:** the demo reads "0 of 1,778 total assets are quantum-ready." and "0% of your assets currently meet quantum-ready standards. 100% will require action to become quantum-ready by 2030." Below is a progress bar with ticks at 0/25/50/75/100% and the caption **"by Dec 31, 2030"**.
- **Right column:** a blue pill "Quantum Safe alert" with a star icon, the text "0% of your networking assets are quantum-ready.", and the call to action "Connect with your Cisco account team to plan hardware refreshes and begin your transition to quantum-ready security." [S]

**Quantum Safe Pillars** has three equal cards: **"Quantum Safe Communications"**, **"Quantum Safe Products"** and **"Crypto Agility"**. Each shows a large "X / Y quantum-ready" figure (demo: 0 / 1,778, 0 / 1,778 and 315 / 1,454) above a stacked bar, yellow for "Quantum-ready" and red for "Not quantum-ready / undetermined" [S]. Two things stand out:

- Crypto Agility uses a smaller denominator than the other pillars.
- 315 assets pass Crypto Agility, yet the headline reads 0 quantum-ready.

Together these imply that an asset counts as quantum-ready only if it passes every applicable pillar [I]. The **Infrastructure Summary** card is a pie with leader-line labels: "Hardware refresh required (36%)" in red, "Not eligible (64%)" in grey-blue, and "To be determined (0%)" [S]. The docs say it "displays only for higher-tiered assets" ([Assessments Module](https://iq.cisco.com/docs/saas/getting-started/modules/assessments.html)) [D].

The standards drop-down is the most misreported control.

- **Location.** The official screenshot puts it on the Overview's Migration Progress card, not on the assessment page [S].
- **Options shown or stated.** The only value visible anywhere official is "CNSA 2.0 - NSA /CNSS" [S]. One webinar transcript says a selector "at the top" lets users choose "CNSA 2.0, NSA CNSS, Australia, Canada, Japan, India" ([Turning Insights into Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-fundamentals-turning-insights-into-action.html), ~19–21 min) [V]. Another says a region selector "defaults to the US" and updates the view ([Cisco IQ in Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-in-action-applications-assessments-and-support.html)) [V].
- **Reading the transcript.** The screenshot label suggests the transcript split one option, "CNSA 2.0 - NSA/CNSS", into two [I].
- **Corroboration.** Fierce Network reports users can "select the applicable standard" for each geography ([Fierce Network](https://www.fierce-network.com/cloud/cisco-iq-takes-aim-aging-infrastructure-and-quantum-risk)) [P]. The FAQ names only "regulatory requirements such as CNSA v2.0" ([FAQ](https://iq.cisco.com/docs/faq.html)) [D]. No iq.cisco.com page mentions ASD, BSI, ANSSI, NCSC or any Australian, Canadian, Japanese or Indian standard.
- **Effect of a change.** The selection most likely changes the target date and the percentages on the card [I].

### The assessment page: pre-conditions, summary, Deep Insights and the rule table

Clicking the rail item "Quantum Safe Infrastructure" opens **"Quantum Readiness Assessment"**, with "Ask AI" at the top right. The VA version also shows a blue "Active" pill with a check icon ([screenshot: quantum-readiness](https://iq.cisco.com/docs/assets/images/saas/getting-started/forge/oct-2026/quantum-readiness.png); [VA screenshot: quantum-readiness-assessment](https://iq.cisco.com/docs/assets/images/virtual-appliance/operations-v1.3.0/quantum-readiness-assessment.png)) [S]. The page stacks four cards.

1. **"About the Assessment"** (collapsible). It begins: "The Quantum Safe Network Infrastructure Assessment provides an automated, comprehensive analysis of your network environment to determine its readiness for the quantum era," citing the "Harvest Now, Decrypt Later" and "Trust [Now, Forge Later]" risks, with a "Show more" link [S]. Under it, **"Assessment Pre-Conditions"** shows three chip groups [S]:
   - "Support Tiers": Standard, Signature.
   - "Software Types": IOS-XE, IOS-XR, ASA, "+3". The full list is IOS XE, IOS XR, ASA, FTD, NX-OS and NX-OS ACI ([Release Notes August 2026](https://iq.cisco.com/docs/saas/release-notes/august-2026.html)) [D].
   - "Telemetry Sources": Cisco IQ Link.

   The VA labels these "Support tier", "Supported software types" and "Telemetry requirements" [S].

2. **"Execution Outcome"** heading and **"Summary"** card. The VA shows a per-run timestamp ("Execution Outcome for Oct 16, 2026, 02:47 AM"). The SaaS Summary reads **"Rule Evaluation Count 8"** and **"Entitled Asset Count 1690"**; the VA reads "Rule evaluations 8" and "Entitled assets 2235" [S]. The doc text instead says "Rules evaluated, Assets evaluated" ([Assessments Module](https://iq.cisco.com/docs/saas/getting-started/modules/assessments.html)) [D].

3. **"Deep Insights"** (Signature only). It carries a grey "Signature" pill and the note "Insights are based on data from your 599 Signature tier assets." Horizontal insight cards each carry a **"Problem"** tag [S]. Examples:
   - "Quantum Safe Products pillar reveals hardware unable to support PQC-based Secure Boot"
   - "Hardware refresh required for quantum-safe communication protocols due to unsupported capabilities."

   The docs describe "up to five AI-generated insights", tagged "Critical, Opportunity, Trend, or Positive", whose detail view shows "Deep Insight", "Recommendations" and "Source findings" ([Assessments Module](https://iq.cisco.com/docs/saas/getting-started/modules/assessments.html)) [D]. The tier matrix says Signature deep insights "surface strategic guidance on hardware-level quantum-readiness gaps, software remediation priorities, and refresh planning needs" ([Support Tiers](https://iq.cisco.com/docs/saas/support-tiers.html)) [D].

4. **"Rule Evaluations"**. Subtext: "The number of assets evaluated by a rule may differ based on its pre-checks." The card has the standard toolbar ("8 results") and a gradient-bordered **AI "Insights:" banner** with a sparkle icon. In the demo the banner notes that Secure Boot, "the only Critical severity control among the 8 Findings, has the highest number of assets that did not pass", and that the TLS rule "records the highest passed asset count" [S]. **SaaS columns:** Rule (blue link), Severity (sortable), Category, Did Not Pass, Passed, Unable To Evaluate, Not Applicable, **Last Evaluated** (e.g., "Oct 23, 2026"), and a gear icon. The VA omits Last Evaluated [S].

### The eight rules

| # | Rule (exact label) | Severity | Category / pillar | Status of mapping | Likely telemetry inputs [I] |
|---|---|---|---|---|---|
| 1 | **Secure Boot** | Critical | Quantum Safe Products | [S] confirmed | PID / product-family lookup; `show platform integrity`, `show system integrity … trust_chain` |
| 2 | **Secure Shell (SSH)** | High | "Quantum Safe …" (truncated), almost certainly Quantum Safe Communications | [S] rule and severity; pillar [I] | `show ip ssh`, `show ssh server`, NX-OS `show ssh kexalgos/ciphers/key types` |
| 3 | **Transport Layer Security (TLS)** | High | "Quantum Safe …", likely Communications | [S] / [I] | `show ip http server secure status`, `show ssl`, `show ssl ciphers`, `show crypto pki certificates` |
| 4 | **IPsec RFC 9370** | High | "Quantum Safe …", likely Communications | [S] / [I] | `show crypto ikev2 sa`, `show crypto ipsec sa`, `show crypto isakmp sa`, IKEv2 proposals / transform sets |
| 5 | **Encryption Method Swapping** | High | **Crypto Agility** | [S] confirmed | Software version, licence data, running-config |
| 6 | **Wireless** | High | "Quantum Safe …", likely Communications | [S] / [I] | C9800 `show wireless …` commands |
| 7 | **SD-WAN** | High | "Quantum Safe …", likely Communications | [S] / [I] | `show sdwan running-config` |
| 8 | **MACsec** | High | "Quantum Safe …", likely Communications | [S] / [I] | `show macsec mka session/summary`, `show macsec policy` |

Rule list, severities and categories: ([VA screenshot: quantum-readiness-rule-filtering](https://iq.cisco.com/docs/assets/images/virtual-appliance/operations-v1.3.0/quantum-readiness-rule-filtering.png); [screenshot: quantum-readiness](https://iq.cisco.com/docs/assets/images/saas/getting-started/forge/oct-2026/quantum-readiness.png)). Telemetry command names: ([Cisco IQ Link Telemetry Commands](https://iq.cisco.com/docs/link/link-telemetry-commands.html)) [D]. Cisco publishes the commands but **never maps a command to a rule**; the mapping column is the research team's inference.

Only two rule descriptions are visible, each truncated at "Show more":

- **Secure Boot** "serves as the foundation of device integrity… Traditional digital signature schemes used in these checks are vulnerable to quantum computing, which could theoretically allow an attacker to forge signature[s]" ([screenshot: rule-evaluation-details-for-quantum-readiness](https://iq.cisco.com/docs/assets/images/saas/getting-started/forge/oct-2026/rule-evaluation-details-for-quantum-readiness.png)) [S].
- **Encryption Method Swapping** "facilitates the deployment of new, quantum-resistant algorithms across your network elements through centralized configuration management" ([VA screenshot: quantum-readiness-rule-details](https://iq.cisco.com/docs/assets/images/virtual-appliance/operations-v1.3.0/quantum-readiness-rule-details.png)) [S].

The name "IPsec RFC 9370" refers to the IKEv2 Multiple Key Exchanges standard used for hybrid ML-KEM, so the rule likely tests whether IKEv2 can carry an additional post-quantum key exchange [I]. The August note about ASR 1000 pre-shared keys "as an interim migration option" ties into this rule ([Release Notes August 2026](https://iq.cisco.com/docs/saas/release-notes/august-2026.html)) [D/I]. Two observations suggest that several rules are **capability lookups by hardware and software release**, not inspections of live sessions or configured ciphers [I]:

- NX-OS ACI mode collects no crypto commands at all.
- The only visible evidence is "Matched on Product Family/ID".

Cisco documents neither the algorithm lists nor the exact pass criteria for SSH, TLS, IPsec, Wireless, SD-WAN or MACsec.

### Drill-down: rule detail, then asset readiness with evidence and recommendation

Clicking a rule opens a **rule detail page** ([screenshot: rule-evaluation-details-for-quantum-readiness](https://iq.cisco.com/docs/assets/images/saas/getting-started/forge/oct-2026/rule-evaluation-details-for-quantum-readiness.png); [VA screenshot: quantum-readiness-rule-details](https://iq.cisco.com/docs/assets/images/virtual-appliance/operations-v1.3.0/quantum-readiness-rule-details.png)) [S]. It contains:

- **Header.** A back link "← Quantum Readiness Assessment", an H1 with the rule name, and in the VA "Evaluated on: Oct 7, 2026, 01:24 PM".
- **"About the Rule".** Description, Severity and Category.
- **"Results Summary N results".** Four stat tiles. SaaS: "Did Not Pass", "Passed", "Inconclusive", "Not Applicable". VA: "Passed" (check icon), "Didn't pass" (red), "Inconclusive" (yellow warning), "Not applicable".
- **Asset table.** The VA titles it "Asset Findings". Columns: **Asset, Result, Product ID, Serial Number, IP Address, Support Tier, Quantum Safe Status**, plus a gear icon. The VA moves Quantum Safe Status to third place.
- **Badges.** Result badges are filled pills: amber "Inconclusive" and red "Didn't pass". Support-tier badges are outlined: magenta "Signature" and blue-violet "Standard". Quantum Safe Status shows values such as "Hardware re[fresh required]" or a dash.

Clicking an asset opens the **asset readiness page** ([screenshot: asset-finding-details-for-quantum-readiness](https://iq.cisco.com/docs/assets/images/saas/getting-started/forge/oct-2026/asset-finding-details-for-quantum-readiness.png)) [S]:

- **Header.** Breadcrumb "Quantum Readiness Assessment › Secure Boot"; H1 "<asset name> Readiness" with a red pill **"Not ready"**; subtitle "Quantum Readiness Assessment: Hardware refresh required" and "Evaluated on: Oct 19, 2026, 12:26 PM".
- **Tabs.** **"Readiness"** (active) and **"Asset and Rule Info"**.
- **"Finding Details".** "Based on telemetry collected on Oct 19, 2026, 12:26 PM", then the finding "PQC-based quantum-resistant Secure Boot is not supported." An **"Evidence"** list follows: "Matched on Product Family: Cisco 4000 Series Integrated Services Routers" and "Matched on Product ID".
- **"Recommendation".** "Secure Boot (PQC Chain of Trust) is not supported. Hardware refresh required for compliance." Below it is a **"Suggested Actions"** sub-panel (sparkle icon) with "Hardware Refresh Guidance" and "Recommended Platform: Cisco 8000 Series Secure Router".
- **"Asset and Rule Info" tab.** Same template as other assessments. "About the Asset" lists Product ID, Product type, Management IP, Serial, Software Version, Asset Location, Effective Entitlement Tier and "View evaluated asset". "About the Rule" lists description, Severity, Category, Software Type and "References" ([screenshot: asset-and-rule-information](https://iq.cisco.com/docs/assets/images/saas/getting-started/forge/oct-2026/asset-and-rule-information.png)) [S].

The webinars match this flow. An office-hours demo opened the SSH rule and said "this device cannot pass the quantum safe status", because the hardware needs replacement. The evidence listed matched "software product ID, [product] family and so on" ([South Cisco IQ Office Hours – October](https://www.cisco.com/c/en/us/customer-success/video/webinar/south-cisco-iq-office-hours-october.html), 20:17–20:58) [V]. That fits the August change that extended hardware-refresh recommendations to communication protocols. The July demo shows clicking a rule name to open its documentation and clicking a device to see why it failed ([July 2026 Quantum Risk](https://www.cisco.com/c/en/us/customer-success/video/demo/cisco-iq-july-2026-quantum-risk.html), 01:13–02:08) [V].

### Result vocabulary and the remediation taxonomy

The assessment uses three layers of status. Sources describe each layer differently:

| Layer | Values as shown on screen | Values in other sources | Evidence |
|---|---|---|---|
| Rule-level counts (Rule Evaluations table) | Did Not Pass / Passed / Unable To Evaluate / Not Applicable | Same in doc text | [S] [D] |
| Rule-detail tiles and asset Result badges | Did Not Pass (SaaS) or Didn't pass (VA) / Passed / **Inconclusive** / Not Applicable | Doc text: "Pass, Fail, Warning, Error, Not applicable" | [S] wins; doc text outdated |
| Asset-level readiness badge | "Not ready" (red) | — | [S] |
| Asset Quantum Safe Status / remediation | "Hardware refresh required" (pie, subtitle, column) | VA guide: quantum-ready, hardware refresh required, **software upgrade required**, to be determined, missing asset information, not eligible. SaaS doc: hardware refresh required, to be determined, undetermined, not eligible | [S] [D] |
| Device outcome buckets (press) | Not seen on any screen | Fierce: needs hardware refresh, needs software update, needs configuration change, needs feature activation | [P] only |

Sources: ([VA Ops Guide v1.3.0](https://iq.cisco.com/docs/virtual-appliance/operations/operations-guide-v1.3.0.html); [Assessments Module](https://iq.cisco.com/docs/saas/getting-started/modules/assessments.html); [Fierce Network](https://www.fierce-network.com/cloud/cisco-iq-takes-aim-aging-infrastructure-and-quantum-risk)). The best-supported model has six statuses at the asset level: quantum-ready, hardware refresh required, software upgrade required, to be determined, missing asset information and not eligible. Only **hardware refresh** has documented triggers: Secure Boot failure, and any communication protocol marked "Not Supported" on that hardware ([Release Notes August 2026](https://iq.cisco.com/docs/saas/release-notes/august-2026.html)) [D]. "Software upgrade required" most likely covers capable hardware running a release without PQC [I]. The FAQ summarizes outcomes as "which assets are safe, need updates or refresh" ([FAQ](https://iq.cisco.com/docs/faq.html)) [D]. That wording matches the six-status model and **does not support** the press's "configuration change" or "feature activation" buckets. A Feature Overview webinar transcript names only software update and hardware refresh among garbled bucket names ([Feature Overview and Business Value](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-feature-overview-and-business-value.html)) [V]. The "Unable to Evaluate" count is identical across all rules in both demos (329 in the VA, 9 in SaaS). That points to assets missing the required CLI telemetry rather than rule-specific failures [I].

### Eligibility: tier, telemetry and platform

All three filters must pass before an asset reaches the assessment.

**Tier.** The asset needs Standard or Signature. The on-page pre-conditions say so [S], as does a webinar ("that device needs to be on standard or signature level support", [Turning Insights into Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-fundamentals-turning-insights-into-action.html), ~21:58) [V]. Assets below that tier land in a "not eligible" list ([Cisco IQ in Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-in-action-applications-assessments-and-support.html)) [V].

**Telemetry.** The page lists only "Cisco IQ Link" [S], and IQ Link is documented as supporting "Quantum Safe Assessments" ([IQ Link Getting Started](https://iq.cisco.com/docs/link/getting-started/link-getting-started.html)) [D]. The generic tier footnote also names Intersight, Meraki, SD-WAN Manager and Webex telemetry ([Support Tiers](https://iq.cisco.com/docs/saas/support-tiers.html)) [D]. Whether legacy CSPC or CX Agent data qualifies is unconfirmed. The webinar steers users to IQ Link ([Cisco IQ in Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-in-action-applications-assessments-and-support.html), 15:20–24:50) [V].

**Platform.** The Supported Product List shows "Quantum Readiness Assessment" for:

- ASA and FTD;
- Catalyst 9000 and older Catalyst 2000/3000/4000/6000;
- Nexus, NX-OS and NX-OS (ACI mode);
- IOS-XE and IOS-XR;
- "SD-WAN Edge (Catalyst 8000 / IOS-XE cEdge; legacy vEdge)".

It does **not** list Catalyst 9800 WLC or Industrial Wireless ([Supported Product List](https://iq.cisco.com/docs/supported-product-list.html)) [D]. That sits oddly next to a "Wireless" rule and should be verified in-tenant.

The IQ Link telemetry page shows which crypto-relevant CLI is collected on each OS ([IQ Link Telemetry Commands](https://iq.cisco.com/docs/link/link-telemetry-commands.html)) [D]:

| OS family | Crypto-relevant commands collected |
|---|---|
| IOS-XE routers (98 cmds) and switches | `show crypto ikev2 sa`, `show crypto ipsec sa`, `show crypto pki certificates verbose`, `show crypto session brief`, `show ip http server secure status`, `show ip ssh`, `show license all/feature/right-to-use`, `show sdwan running-config`, `show platform integrity sign nonce …`, `show system integrity all compliance/measurement/trust_chain nonce …` |
| IOS-XR | `show crypto isakmp sa`, `show crypto session`, `show crypto ikev2 sa`, `show crypto ipsec sa`, `show macsec mka session detail`, `show macsec mka summary`, `show ssh server` |
| NX-OS | `show ssh ciphers`, `show ssh kexalgos`, `show ssh key types`, `show macsec mka session`, `show macsec policy`, `show license usage` |
| NX-OS (ACI) | Only `show inventory` and `show version` among the relevant commands |
| ASA (29) | `show crypto ca certificates`, `show crypto ikev2/ipsec/isakmp sa detail`, `show crypto ipsec ikev1 transform set`, `show crypto ipsec ikev2 ipsec proposal`, `show ssl`, `show ssl ciphers` |
| FTD (22) | Same IKE/IPsec/SSL set as ASA, plus `show version system` |

### How it runs, exports, talks to AI, and differs on the VA

**Execution.** There is no "Run assessment" button. The FAQ says: "Evaluations are performed during telemetry processing; there is no on-demand 'run assessment from the UI' option today," with ad hoc runs tentatively planned for 2HFY27 ([FAQ](https://iq.cisco.com/docs/faq.html)) [D]. The Assessments concept doc says assessments can be "triggered on demand, on a schedule, or by an event" ([Assessments Module](https://iq.cisco.com/docs/saas/getting-started/modules/assessments.html)) [D]. On-demand runs currently go through the Assessments API ([Release Notes October 2026](https://iq.cisco.com/docs/saas/release-notes/october-2026.html)) [D]. IQ Link collection is set to run every 24 hours or more ([IQ Link Getting Started](https://iq.cisco.com/docs/link/getting-started/link-getting-started.html)) [D], so a fix made on a device shows up in the GUI only after a day or more [I]. The VA's "Execution Outcome for <timestamp>" heading and the SaaS "Last Evaluated" column are the user's only signals of freshness [S].

**Export and reports.** Users have three routes:

- The table **Export** button (.xls or .csv).
- AI Insights "Full Analysis", which can be refocused (a demo refocused it to "priority order across all severity tiers" for a compliance auditor), then saved as a named report with snapshots or downloaded as PDF ([Cisco IQ in Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-in-action-applications-assessments-and-support.html); [Turning Insights into Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-fundamentals-turning-insights-into-action.html)) [V].
- The AI Assistant. Its full CSV export list of domain agents (October 2026) **omits Quantum Readiness**, even though Quantum Readiness is a prompt category ([Release Notes October 2026](https://iq.cisco.com/docs/saas/release-notes/october-2026.html)) [D]. The table Export is therefore the reliable path [I].

**AI layer.** The assessments are "deterministic, not LLM-based" ([FAQ](https://iq.cisco.com/docs/faq.html)) [D]. The LLM writes the Insights banner, the Deep Insights cards and the Assistant answers. Inference is centralized in Cisco's RTP data center. For EMEA and APJC tenants, "a subset of data (specifically CLI data required for the LLMs to function) is sent to the U.S. region for inferencing" (same source) [D]. Crypto show output is CLI data, so this matters for quantum queries [I].

**CBOM.** The device cryptographic bill of materials has been in beta since July 2026. In October it gained ASA/FTD "cipher suites, IKEv1/IKEv2 transform sets and proposals, and ISAKMP policy details" ([Release Notes July 2026](https://iq.cisco.com/docs/saas/release-notes/july-2026.html); [Release Notes October 2026](https://iq.cisco.com/docs/saas/release-notes/october-2026.html)) [D]. **No official screenshot or UI description of a CBOM view exists.** The quantum asset drill-down shows only the "Readiness" and "Asset and Rule Info" tabs [S]. CBOM is probably reached through the AI Assistant's "Assessments - Quantum" prompts or the API [I].

**Partners and the VA.** Partner-supported accounts see Quantum Readiness results "scoped to your organization only" ([Assessments Module](https://iq.cisco.com/docs/saas/getting-started/modules/assessments.html)) [D]. VA v1.3.0 has the full page with minor label differences ([VA Ops Guide v1.3.0](https://iq.cisco.com/docs/virtual-appliance/operations/operations-guide-v1.3.0.html)) [S]. That resolves an older FAQ capability list that omitted it. The VA guide also documents a Playbook step, **"Future-Proof Your Infrastructure"**, with three quantum elements: a "Not quantum-ready" KPI, a **"Quantum Safe Readiness Status"** pie using the six-status taxonomy, and an "Assets Not-Quantum Ready by Importance" bar chart [D]. The SaaS image of the same step showed only a "Modernize Legacy Systems" card with no quantum chart ([screenshot: future-proof-your-infrastructure](https://iq.cisco.com/docs/assets/images/saas/getting-started/forge/oct-2026/future-proof-your-infrastructure.png)) [S]. Network World's report of "AI-driven playbooks" that assess quantum readiness ([Network World](https://www.networkworld.com/article/4240556/cisco-taps-ai-partners-to-modernize-it-operations-and-fortify-network-security.html)) [P] most likely refers to this step [I].

**Strategic context.** Cisco positions the assessment as the "discover and assess" front end of PQC migration. Its Quantum-Ready Migration Guide uses Cisco IQ to find "quantum-vulnerable hotspots" before moving WAN edges to Cisco 8000 Series Secure Routers ([Cisco Design Zone](https://www.cisco.com/c/en/us/td/docs/solutions/CVD/Campus/Quantum-Ready-Migration-Guide.html)) [P]. That matches the screenshot's recommended platform. HyperFRAME Research says it will watch whether these assessments "translate into actual enterprise migration activity or remain advisory tooling" ([HyperFRAME](https://hyperframeresearch.com/2026/06/03/cisco-live-2026-cisco-cloud-control-agenticops-securing-and-automating-the-modern-ai-enterprise/)) [P]. No independent accuracy testing of results has been published.

## Nineteen contradictions remain across Cisco's own sources

| # | Topic | Conflict | Resolution in this report |
|---|---|---|---|
| 1 | Feature name | Six names (see table above) | Rail "Quantum Safe Infrastructure", page "Quantum Readiness Assessment" [S] |
| 2 | Asset findings page | Rail "Findings by Asset" vs page title / doc "Asset Findings" | Both exist on screen [S] |
| 3 | Summary labels | Doc "Rules evaluated / Assets evaluated" vs screen "Rule Evaluation Count / Entitled Asset Count" (VA "Rule evaluations / Entitled assets") | Screen labels [S] |
| 4 | Rule-detail results | Doc "Pass, Fail, Warning, Error, Not applicable" vs screen "Did Not Pass / Passed / Inconclusive / Not Applicable" | Screen labels [S] |
| 5 | Inconclusive naming | Rule table "Unable To Evaluate" vs tiles and badges "Inconclusive" | Both used; probably the same state [I] |
| 6 | Deep Insight tags | Doc "Critical, Opportunity, Trend, Positive" vs screen "Problem" | Screen shows "Problem"; the full tag set is unverified |
| 7 | "Last Evaluated" | Doc: Certificates only; SaaS quantum rule table shows it; VA omits it | SaaS has it (Oct 2026) [S] |
| 8 | Overview grouping | Doc puts quantum widgets inside "Security Assessments"; screen shows separate headings | Separate headings [S] |
| 9 | Standards list | Video transcript: CNSA 2.0, NSA CNSS, Australia, Canada, Japan, India; screenshot shows "CNSA 2.0 - NSA /CNSS" only; docs list none besides CNSA | Only CNSA 2.0 confirmed; others [V]-only |
| 10 | Selector default and location | Video: "defaults to US", "at the top"; screenshot: on the Migration Progress card | Card location [S]; "US" = CNSA (NSA) [I] |
| 11 | Remediation buckets | Press: 4 outcomes incl. configuration change and feature activation; VA guide: 6 statuses; SaaS doc: 4 pie values incl. "undetermined" | Six-status VA taxonomy [D]; press buckets unconfirmed |
| 12 | Pillar names | UI "Quantum Safe Communications / Products / Crypto Agility" vs FAQ and press "secure communications / secure platform / crypto agility" vs Support Tiers "quantum readiness communication" | UI names [S]; "secure platform" = Quantum Safe Products |
| 13 | Telemetry pre-condition | Page lists only Cisco IQ Link; tier footnote also names cloud connectors | Treat IQ Link as required for full coverage [S] |
| 14 | Wireless coverage | A "Wireless" rule exists, but Supported Product List omits C9800 WLC for Quantum Readiness | Unresolved; verify in tenant |
| 15 | Platform list | July list (6 OS families) vs current Supported Product List (adds Catalyst 9000/legacy Catalyst, SD-WAN Edge) | Product list is current [D] |
| 16 | On-demand runs | FAQ: no UI run, ad hoc in 2HFY27; concept doc: "triggered on demand…"; Assessments API runs point-in-time | No UI button; API only [D] |
| 17 | Recommended software version | A July release-note snippet attributes "recommended version" output to the quantum assessment | Likely belongs to Software Release Conformance, shipped the same month [I] |
| 18 | Stale FAQ items | FAQ says partner roles and programmatic export are "scheduled for FY27"; October 2026 notes say both shipped | October 2026 notes win [D] |
| 19 | Timing claims | WWT: quantum assessments "available… today" (June) vs "next month"; Fierce: GA alongside RIS | July 2026 SaaS release [D] |

## Source catalog

### Official Cisco documentation (iq.cisco.com, read in full on 2026-11-28; doc build 2.22.6)

| Source | What it contributes |
|---|---|
| [Assessments Module](https://iq.cisco.com/docs/saas/getting-started/modules/assessments.html) | Overview widgets, Quantum Readiness page sections, Deep Insights, rule and asset drill-downs, partner scoping; hosts most quantum screenshots |
| [VA Operations Guide v1.3.0](https://iq.cisco.com/docs/virtual-appliance/operations/operations-guide-v1.3.0.html) | Five VA quantum screenshots (full 8-rule list); six-status readiness taxonomy; "Future-Proof Your Infrastructure" quantum charts |
| [Support Tiers](https://iq.cisco.com/docs/saas/support-tiers.html) | Tier matrix: Quantum Readiness insights (Standard) and deep insights (Signature) |
| [FAQ](https://iq.cisco.com/docs/faq.html) | Three criteria, CNSA v2.0, deterministic engine, no UI run button, AI data handling, deployment modes |
| [Supported Product List](https://iq.cisco.com/docs/supported-product-list.html) | Platforms with Quantum Readiness Assessment |
| [IQ Link Telemetry Commands](https://iq.cisco.com/docs/link/link-telemetry-commands.html) | Crypto-relevant CLI collected per OS |
| [IQ Link Getting Started](https://iq.cisco.com/docs/link/getting-started/link-getting-started.html) | Collector requirements, schedule, "Quantum Safe Assessments" support |
| Release notes: [Apr](https://iq.cisco.com/docs/saas/release-notes/april-2026.html), [Jun](https://iq.cisco.com/docs/saas/release-notes/june-2026.html), [Jul](https://iq.cisco.com/docs/saas/release-notes/july-2026.html), [Aug](https://iq.cisco.com/docs/saas/release-notes/august-2026.html), [Sep](https://iq.cisco.com/docs/saas/release-notes/september-2026.html), [Oct](https://iq.cisco.com/docs/saas/release-notes/october-2026.html), [Nov](https://iq.cisco.com/docs/saas/release-notes/november-2026.html) 2026; [What's New](https://iq.cisco.com/docs/saas/whats-new/index.html); [VA RN v1.3.0](https://iq.cisco.com/docs/virtual-appliance/release-notes/release-notes-v1.3.0.html) | Feature timeline, platform expansion, known issues, CBOM |
| [Common Capabilities](https://iq.cisco.com/docs/saas/getting-started/modules/common.html), [AI Assistant](https://iq.cisco.com/docs/saas/getting-started/modules/ai-assistant.html), [Assets](https://iq.cisco.com/docs/saas/getting-started/modules/assets.html), [Support](https://iq.cisco.com/docs/saas/getting-started/modules/support.html), [Dashboards](https://iq.cisco.com/docs/saas/getting-started/dashboards.html), [Playbooks](https://iq.cisco.com/docs/saas/getting-started/playbooks.html), [Data Lens](https://iq.cisco.com/docs/saas/getting-started/data-lens.html), [Reports](https://iq.cisco.com/docs/saas/getting-started/reports.html) | GUI pages, widgets and controls |
| [Getting Started](https://iq.cisco.com/docs/saas/getting-started/getting-started.html), [Partner Getting Started](https://iq.cisco.com/docs/saas/getting-started/partner-getting-started.html), [Onboarding](https://iq.cisco.com/docs/saas/getting-started/onboarding.html), [User Settings](https://iq.cisco.com/docs/saas/getting-started/user-settings.html), [System Settings](https://iq.cisco.com/docs/saas/getting-started/system-settings/index.html) and its sub-pages | Navigation paths, admin/settings, roles |
| [CX Cloud EoA notice (PDF)](https://www.cisco.com/c/dam/en/us/support/docs/cx/cx-cloud/CX-Cloud-End-of-Availability-Announcement.pdf) | CX Cloud retirement, IQ Link-only capabilities |

### Official screenshots (demo data; prefix `https://iq.cisco.com/docs/assets/images/`)

| Image | Shows |
|---|---|
| [saas/…/oct-2026/landing-page.png](https://iq.cisco.com/docs/assets/images/saas/getting-started/forge/oct-2026/landing-page.png) | Top bar; full-screen AI Assistant |
| [saas/…/oct-2026/embedded-ai-assistant.png](https://iq.cisco.com/docs/assets/images/saas/getting-started/forge/oct-2026/embedded-ai-assistant.png) | Launchpad cards and Modules tiles |
| [saas/…/oct-2026/assessments-overview.png](https://iq.cisco.com/docs/assets/images/saas/getting-started/forge/oct-2026/assessments-overview.png) | Migration Progress card, standards drop-down, pillars, Infrastructure Summary pie |
| [saas/…/oct-2026/quantum-readiness.png](https://iq.cisco.com/docs/assets/images/saas/getting-started/forge/oct-2026/quantum-readiness.png) | Assessment page: pre-conditions, Summary, Deep Insights, Rule Evaluations |
| [saas/…/oct-2026/rule-evaluation-details-for-quantum-readiness.png](https://iq.cisco.com/docs/assets/images/saas/getting-started/forge/oct-2026/rule-evaluation-details-for-quantum-readiness.png) | Secure Boot rule detail and asset table |
| [saas/…/oct-2026/asset-finding-details-for-quantum-readiness.png](https://iq.cisco.com/docs/assets/images/saas/getting-started/forge/oct-2026/asset-finding-details-for-quantum-readiness.png) | Asset Readiness: evidence, recommendation, Suggested Actions |
| [saas/…/oct-2026/asset-and-rule-information.png](https://iq.cisco.com/docs/assets/images/saas/getting-started/forge/oct-2026/asset-and-rule-information.png) | "Asset and Rule Info" tab template |
| [saas/…/oct-2026/asset-findings.png](https://iq.cisco.com/docs/assets/images/saas/getting-started/forge/oct-2026/asset-findings.png) | Asset Findings list |
| [saas/…/oct-2026/resilient-infrastructure-playbook.png](https://iq.cisco.com/docs/assets/images/saas/getting-started/forge/oct-2026/resilient-infrastructure-playbook.png), [future-proof-your-infrastructure.png](https://iq.cisco.com/docs/assets/images/saas/getting-started/forge/oct-2026/future-proof-your-infrastructure.png) | Playbook tabs and cards |
| [virtual-appliance/operations-v1.3.0/quantum-readiness-rule-filtering.png](https://iq.cisco.com/docs/assets/images/virtual-appliance/operations-v1.3.0/quantum-readiness-rule-filtering.png) | Assessments left rail; full 8-rule table |
| [virtual-appliance/operations-v1.3.0/quantum-readiness-assessment.png](https://iq.cisco.com/docs/assets/images/virtual-appliance/operations-v1.3.0/quantum-readiness-assessment.png), [quantum-readiness-rule-details.png](https://iq.cisco.com/docs/assets/images/virtual-appliance/operations-v1.3.0/quantum-readiness-rule-details.png) | VA page, "Active" pill, Execution Outcome, Encryption Method Swapping detail |

### Videos (official Cisco; known from auto-generated transcripts and chapters, not frame-by-frame viewing)

| Video | Date / length | Quantum timestamps and content |
|---|---|---|
| [Cisco IQ in Action: Applications, Assessments, and Support](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-in-action-applications-assessments-and-support.html) | 2026-09-25, ~59 min | **15:20–24:50**: framing slides ("harvest now, decrypt later", "trust now, forge later"), Overview tiles, left menu to Quantum Readiness, tier and IQ Link pre-conditions, region selector, "not eligible" list, Full Analysis refocus. Also 06:54–15:20 (advisory AI analysis), 45:09–51:05 (IQ Link vs cloud-connector troubleshooting) |
| [Cisco IQ Fundamentals: Turning Insights into Action](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-fundamentals-turning-insights-into-action.html) | 2026-10-28, ~49 min | **18:10–25:35**: standards selector (~19–21 min), eligibility (~21:58–22:17), saved reports with snapshots. Also 11:37 (Help menu), 35:35–39:10 (Playbook) |
| [Cisco IQ July 2026 Quantum Risk](https://www.cisco.com/c/en/us/customer-success/video/demo/cisco-iq-july-2026-quantum-risk.html) | 2026-09-03, ~2:29 | 00:20–01:13 (July assessment additions), **01:13** (open Quantum Readiness), **01:47** (platforms, eight criteria), **02:08** (results summary, failure reasons) |
| [Cisco IQ: Feature Overview and Business Value](https://www.cisco.com/c/en/us/customer-success/video/webinar/cisco-iq-feature-overview-and-business-value.html) | 2026-08-20, ~54 min | **17:47** (quantum slides; "TNSA 2.4" is a mistranscription of CNSA 2.0), ~21:41 (pillars), ~31:20 (Assessments tabs), **36:49–37:10** (live rule list with Secure Boot) |
| [South Cisco IQ Office Hours – October](https://www.cisco.com/c/en/us/customer-success/video/webinar/south-cisco-iq-office-hours-october.html) | 2026-10-22, ~35 min | **20:17–20:58** (SSH rule drill-down, hardware-refresh reason, evidence); 33:03 (EMEA AI inference in US) |
| [Cisco IQ: Quantum ready assessment demo](https://video.cisco.com/detail/video/6401931718112) | 2:52 (search snippet) | Dedicated clip; not retrievable (host blocked) |
| [Cisco IQ July 2026 Homepage Update](https://www.cisco.com/c/en/us/customer-success/video/demo/cisco-iq-july-2026-homepage-update.html); [Cisco IQ July 2026 Release – Assessments Module (Community)](https://community.cisco.com/t5/services-videos/cisco-iq-july-2026-release-assessments-module/ba-p/5573725) | Jul 2026 | Home AI panel; Assessments module release video (content not retrieved) |
| [Getting Started with Cisco IQ – Intro](https://www.cisco.com/c/en/us/customer-success/video/demo/getting-started-with-cisco-iq-intro.html); [Data Connectors](https://www.cisco.com/c/en/us/customer-success/video/demo/cisco-iq-fundamentals-data-connectors.html); [IQ Link Overview](https://www.cisco.com/c/en/us/customer-success/video/demo/cisco-iq-link-overview.html) | Jun–Oct 2026 | Onboarding, connectors, collector (no quantum content) |

No Tech Field Day presentation or Cisco Live breakout dedicated to Cisco IQ surfaced. The public deck [BRKCX-1007](https://www.ciscolive.com/c/dam/r/ciscolive/global-event/docs/2026/pdf/BRKCX-1007.pdf), on quantum-safe CX services, was identified but not reviewed. No independent YouTube or practitioner walkthroughs were found.

### Blogs, press, analyst and community (mostly search snippets; host access was limited)

| Source | Type | Contribution |
|---|---|---|
| [Cisco Blogs: Scaling Secure Resilience (2026-06-02)](https://blogs.cisco.com/customerexperience/cisco-iq-scaling-secure-resilience) | Cisco, read in full | Launch of Quantum Ready Assessment; roadmap framing |
| [Cisco DevNet: Continuous compliance for PCI DSS 4.0 and quantum readiness (2026-10-23)](https://blogs.cisco.com/cisco-devnet/how-cisco-iq-powers-continuous-compliance-for-pci-dss-4-0-and-quantum-readiness/) | Cisco | Screenshot captioned "Cisco IQ quantum ready assessments"; FIPS 203/204/205 references |
| [Cisco Newsroom, Jun 2026](https://newsroom.cisco.com/c/r/newsroom/en/us/a/y2026/m06/cisco-unveils-agentic-platform-for-operating-and-defending-critical-it-infrastructure.html); [Nov 2025](https://newsroom.cisco.com/c/r/newsroom/en/us/a/y2025/m11/cisco-launches-cisco-iq-the-unified-ai-powered-experience-that-connects-the-entire-customer-journey.html) | Cisco press (snippets) | July availability; harvest-now-decrypt-later framing; Cisco IQ launch |
| [Fierce Network: aging infrastructure, quantum risk](https://www.fierce-network.com/cloud/cisco-iq-takes-aim-aging-infrastructure-and-quantum-risk) | Press (snippet) | Four outcome buckets; selectable standard by geography; three planes |
| [Network World, Oct 2026](https://www.networkworld.com/article/4240556/cisco-taps-ai-partners-to-modernize-it-operations-and-fortify-network-security.html) | Press | AI playbooks assessing quantum readiness |
| [WWT: Cisco Got Serious About PQC](https://www.wwt.com/blog/cisco-got-serious-about-pqc-at-cisco-live-2026); [WWT: Quantum-Safe Foundation](https://www.wwt.com/article/building-a-quantum-safe-foundation-wwt-and-cisco-accelerate-post-quantum-readiness) | Partner | Harvest-now-decrypt-later exposure; PPK bridge; WWT advisory workshop |
| [HyperFRAME, 2026-06-03](https://hyperframeresearch.com/2026/06/03/cisco-live-2026-cisco-cloud-control-agenticops-securing-and-automating-the-modern-ai-enterprise/); [HyperFRAME, 2026-06-10](https://hyperframeresearch.com/2026/06/10/cisco-live-2026-cisco-iq-driving-autonomous-resilience-and-quantum-age-defense-through-unified-infrastructure-intelligence/) | Analyst | "Advisory tooling" skepticism |
| [Techzine](https://www.techzine.eu/blogs/infrastructure/136039/cisco-iq-adds-brains-and-a-face-to-cx/); [Packet Pushers](https://packetpushers.net/blog/cisco-iq-brings-ai-to-cisco-tech-support-professional-services-and-vars/); [Diginomica](https://diginomica.com/trust-word-cisco-positions-growth-europe) | Press | Early dashboard screenshots with right-docked chat; model opacity; customer quote ("doesn't give us uptime metrics") |
| [Cisco Design Zone: Quantum-Ready Migration Guide](https://www.cisco.com/c/en/us/td/docs/solutions/CVD/Campus/Quantum-Ready-Migration-Guide.html) | Cisco CVD (snippet) | Cisco IQ as assessment step before 8000 Secure Router migration |
| [Cisco Community: IQ Link failure](https://community.cisco.com/t5/cisco-iq/cisco-iq-link-failure/m-p/5561278/highlight/true); [CSPC vs CX Agent thread](https://community.cisco.com/t5/smart-net-total-care-portal-and-collector-discussions/cspc-collector-or-cx-agent-or-cx-connector/m-p/5551349) | Practitioner | Pairing state "Connected, Input required"; "basic experience" without coverage; IQ Link DNS-case bug |

## What remains unknown

Several facts are missing from every source reviewed:

- **Rule criteria.** The full descriptions and pass criteria for six of the eight rules are not public. Nobody has documented which algorithms (RSA, ECDH, ML-KEM, ML-DSA) or protocol modes count as quantum-safe, or whether rules check capability or configured use.
- **Standards.** The complete drop-down list and each standard's target date are not documented.
- **CBOM.** No screen of the CBOM has been documented, and its fields for IOS-XE, IOS-XR and NX-OS are unlisted.
- **Risk score.** The Asset Findings "risk score" scale is undocumented.
- **Deep Insights tags.** The real tag set is unconfirmed beyond "Problem".
- **Home menu.** No screenshot shows how the Home menu opens. The System Settings pages have no images.
- **Overview layout.** Whether the "Quantum Safe Readiness" name used in an August webinar was a since-renamed Overview tab is unclear.
- **Unretrieved sources.** The dedicated 2:52 quantum demo clip and the BRKCX-1007 deck are the most likely public sources to settle the standards list and the rule criteria.

## Conclusion

Treat the Cisco IQ quantum assessment as a **capability audit of Cisco hardware and software against Cisco's own PQC support matrix**, not as a cryptographic traffic scanner. The visible evidence on each finding is a product-family or PID match, the documented remediation is a hardware refresh pointing to a named Cisco platform, and the engine is deterministic and fed by daily-or-slower telemetry. The assessment is very good at answering "which boxes can never become quantum-safe, and what replaces them". It does not yet answer "which flows are exposed today". Its blind spots follow from that design. Non-Cisco gear, Basic-tier assets, devices without IQ Link telemetry, and probably wireless controllers fall outside it. The large, uniform "Unable to Evaluate" counts in Cisco's own demos show how much of a real estate may land there.

For readers building on this material, three rules follow. First, **trust the screenshots over the prose**. Cisco's doc text lags its UI on result names, summary labels and insight tags. Press summaries add remediation categories ("configuration change", "feature activation") and standards that no Cisco screen shows. Second, **expect counts to drift**. The September status-display bug and the November de-duplication both changed what the same tenant would show. Third, **CNSA 2.0 with a Dec 31, 2030 target is the only confirmed benchmark**. Any claim that the tool supports specific national standards beyond it rests on a single auto-generated transcript and should be checked in a live tenant before anyone quotes it.
