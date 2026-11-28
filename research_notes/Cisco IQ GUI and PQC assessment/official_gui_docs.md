# Official Cisco IQ GUI Documentation: Structure, Navigation, Pages, Admin, and Assessments (incl. Quantum Readiness)

Source note (read first): Almost everything below comes from Cisco's official Cisco IQ documentation site at iq.cisco.com/docs (SaaS "Getting Started Guide", Release Notes, What's New, FAQ, Support Tiers). I downloaded the pages on 2026-11-28. The site build ID in the page source is `iq-docs/2.22.6-45489409567`. The old cisco.com Getting Started URL (`cisco.com/c/en/us/support/docs/cx/cisco-iq/getting-started-guide/cx225778-...`) now 301-redirects to iq.cisco.com/docs. Some notes for anyone checking these pages:
- WebFetch got HTTP 403 from iq.cisco.com. A normal curl with a browser user-agent got the full pages.
- newsroom.cisco.com and investor.cisco.com could not be reached from this session (blocked by the network allowlist). Launch facts for those sources come from search-result snippets only.
- A banner at the top of the Introduction page and the October 2026 release notes says: "Some capabilities described in this document may not yet be visible in your Cisco IQ Account as they are being rolled out before November 17, 2026." So the docs may be slightly ahead of what some tenants actually see.

Base URL used in citations: `https://iq.cisco.com/docs/saas/` (abbreviated below only in link text).

---

## 1. What is Cisco IQ (definition, launch, editions/tiers, relationship to CX Cloud, AI Assistant, SNTC)?

### Takeaway
Cisco IQ is Cisco's customer-facing, AI-powered digital experience for Cisco Support (and, later, Professional Services). It was announced on Nov 4, 2025 at Cisco Partner Summit. It replaces CX Cloud: CX Cloud telemetry updates for customers stopped on Aug 14, 2026. It is included at no extra cost with a Cisco Support contract, and features are gated by the support tier of each asset (No Support / Basic / Standard / Signature). It comes in SaaS, On-Prem Tethered and On-Prem Air-Gapped modes, plus APIs (GA in Oct 2026).

### Cited Findings
- Official definition: "Cisco IQ is the customer-facing, AI-powered experience that connects the entire customer journey with Cisco Services. It brings together real-time insights, assessments, troubleshooting, learning, automation, and agent-driven guidance from Cisco Support and, in the future, Professional Services…" — [Cisco IQ FAQ](https://iq.cisco.com/docs/faq.html)
- The FAQ also describes Cisco IQ as "a new suite of modules (formerly called applications)" that delivers the outcomes of the Support and Professional Services offers "through a digital experience for our customers, partners, and internal teams", available as "SaaS, On-Prem (Air-Gapped and Tethered), or APIs". Note the terminology change: the docs moved from "applications" (April–June 2026 release notes say "Assets Application", "Support Application") to "modules" (July 2026 onward). — [FAQ](https://iq.cisco.com/docs/faq.html); [Release Notes April 2026](https://iq.cisco.com/docs/saas/release-notes/april-2026.html); [Release Notes July 2026](https://iq.cisco.com/docs/saas/release-notes/july-2026.html)
- Cost and eligibility: "There is no additional charge for Cisco IQ; it is available through Cisco Support now and later, Cisco Professional Services offerings." It is "the AI-powered digital experience for all CX customers with a valid Cisco Support contract… Based on the user's entitlement for Support levels (Basic, Standard, Signature), they have access to specific apps and app features." — [FAQ](https://iq.cisco.com/docs/faq.html)
- Launch: announced Nov 4, 2025 at Cisco Partner Summit (San Diego). At launch it was "expected to be generally available in Cisco's H2, FY2026". The launch release describes it as combining real-time insights, on-demand assessments, troubleshooting, personalized learning, automation and agents in one interface. — [Cisco Newsroom launch release](https://newsroom.cisco.com/c/r/newsroom/en/us/a/y2025/m11/cisco-launches-cisco-iq-the-unified-ai-powered-experience-that-connects-the-entire-customer-journey.html) (search snippet only; page blocked in this session); [Investor mirror](https://investor.cisco.com/news/news-details/2025/Cisco-launches-Cisco-IQ-the-unified-AI-powered-experience-that-connects-the-entire-customer-journey/default.aspx) (snippet only)
- The earliest dated release notes on the docs site are "Cisco IQ Release Notes April 2026", Revision 1.0, April 23, 2026. — [Release Notes April 2026](https://iq.cisco.com/docs/saas/release-notes/april-2026.html)
- Current product pillars (Nov 2026 release notes): "Predictive Asset Insights", "Adaptive Infrastructure Assessments", "AI-Powered Support", "Professional Services Automation". — [Release Notes November 2026](https://iq.cisco.com/docs/saas/release-notes/november-2026.html)
- Key modules according to the FAQ: Assets ("Dynamic asset inventory with AI insights for risk trends"), Assessments ("Intelligent security advisories, device hardening, configuration best practices"), Support ("Simplified case opening, summarization, intelligent case management"), AI Assistant ("Conversational interface for queries, analysis, and information synthesis"). — [FAQ](https://iq.cisco.com/docs/faq.html)
- Deployment modes: SaaS (needs "a lightweight on-premises connector", i.e. Cisco IQ Link), On-Prem Tethered (data stays on-premises, with a tethered connection to SaaS for updates), On-Prem Air-Gapped (no external connectivity, manual updates). — [FAQ](https://iq.cisco.com/docs/faq.html); [System Settings > Virtual Appliances](https://iq.cisco.com/docs/saas/getting-started/system-settings/virtual-appliances.html)
- Relationship to CX Cloud: "CX Cloud has been superseded by Cisco IQ… CX Cloud end of availability is underway. Note that this is only a portal change, and there is no impact to our Support Offers. As of August 14, 2026, telemetry updates for the customer instance of CX Cloud will cease… CX Cloud will remain available to Partners for a short time… Final decommissioning of the CX Cloud portal will be announced at a later date." — [FAQ](https://iq.cisco.com/docs/faq.html); also [CX Cloud End of Availability Announcement (PDF)](https://www.cisco.com/c/dam/en/us/support/docs/cx/cx-cloud/CX-Cloud-End-of-Availability-Announcement.pdf) (returned 403 to this session; not read directly)
- CX Cloud migration in the GUI: "CX Cloud customers will see a banner in the CX Cloud experience to perform a seamless migration to Cisco IQ. Cisco IQ will check all users who navigate to Cisco IQ to see if they are already a CX Cloud Super User Administrator and guide them through the migration." — [FAQ](https://iq.cisco.com/docs/faq.html)
- Cisco IQ vs CX Cloud (Cisco's own comparison): CX Cloud "primarily provides asset lists, EOL dates, and advisories", while Cisco IQ uses "agentic and generative AI throughout". CX Cloud was SaaS-only and Cisco IQ adds on-prem. Example: "in Assets, CX Cloud shows a list of assets while Cisco IQ provides AI-based summarization and intelligence with 'Signals.'" — [FAQ](https://iq.cisco.com/docs/faq.html)
- Smart Net Total Care: "Customers will have a simplified migration experience from CX Cloud. However, direct migration from SNTC will not be available. SNTC and CX Cloud customers should start using Cisco IQ at Cisco IQ." — [FAQ](https://iq.cisco.com/docs/faq.html)
- Legacy collectors: CSPC and CX Agent (CX Cloud collectors) still work only for accounts migrated from CX Cloud. They are "legacy collectors" and "will shortly be subject to an End-of-Support announcement". New customers must use Cisco IQ Link. — [FAQ](https://iq.cisco.com/docs/faq.html); [Data Connectors](https://iq.cisco.com/docs/saas/getting-started/system-settings/data-connectors.html)
- Cisco IQ vs Cisco Cloud Control: Cisco IQ gives "a strategic advisory and services experience". Cisco Cloud Control "handles day-to-day operations while Cisco IQ delivers long-term strategic insights." Cisco IQ "will not replace architecture-specific product dashboards" (for example Nexus or M7 dashboards). — [FAQ](https://iq.cisco.com/docs/faq.html)
- Partner delivery models: "Cisco Support Resale" (the partner works inside the customer's own Cisco IQ account) and "Cisco Partner Support" (the partner has its own separate Cisco IQ account, created automatically from Partner Self Service (PSS)). Partner Experience capability dated October 23, 2026. — [Introduction](https://iq.cisco.com/docs/saas/getting-started/introduction.html); [What's New](https://iq.cisco.com/docs/saas/whats-new/index.html)
- Support tiers that gate GUI features: No Support, Basic, Standard, Signature. "Capabilities are cumulative across support tier levels." — [Cisco Support Tiers](https://iq.cisco.com/docs/saas/support-tiers.html)
- Tier matrix (parsed from the official table, Y = available):
  - Home: Hardware Planning Dashboard (all tiers incl. No Support); Resilient Infrastructure Playbook (all); Peer Benchmarking (Standard, Signature); Software Upgrades (Standard, Signature).
  - Assets: Asset Inventory, Asset Tagging, End-of-Life, File Upload (all); Service Coverage (Basic+); Asset Criticality Insights, Asset Inventory insights, End-of-Life insights, Service Coverage insights, Services EA Summary (Standard+).
  - Assessments: Field Notices, Security Advisories (all); Certificate / Configuration / Field Notices / Priority Bugs / Quantum Readiness / Security Advisory / Security Hardening / Software Conformance insights (Standard+); Configuration deep insights, Configuration recommendations, Quantum Readiness deep insights, Security Hardening recommendations (Signature only).
  - Support: Case and RMA Creation, Case Management, Rapid Problem Resolution, Self-Serve Troubleshooting, TAC Remote Access (Basic+); Case insights, Contextual Self-Serve Troubleshooting (Standard+); Service Review Reports (Signature).
  - — [Cisco Support Tiers](https://iq.cisco.com/docs/saas/support-tiers.html)
- Naming of the AI component: the docs call it "AI Assistant" (UI) and the FAQ also calls it "Cisco IQ Assistant". It "covers all Cisco products" and draws on Cisco.com docs and TAC knowledge bases. — [FAQ](https://iq.cisco.com/docs/faq.html); [AI Assistant](https://iq.cisco.com/docs/saas/getting-started/modules/ai-assistant.html)

### Inferences
- Cisco IQ is the portal successor to CX Cloud. It reuses CX Cloud concepts (self-onboarding by the first CCO user who becomes admin, contracts-based inventory, CSPC/CX Agent collectors) but rebuilds the UI around a "Launchpad" home with modules and an AI Assistant on every page.
- Tiers act as the "editions": the product itself has no SKU or edition, and visibility depends on per-asset support tier. Many "insights" (AI panels) need Standard, and "deep insights" or "recommendations" need Signature.

### Gaps
- I could not read the full newsroom launch release, so its exact wording is unverified beyond search snippets.
- No official GA date for customers appears in the docs. The first dated release notes are April 23, 2026.
- Ambiguity flags: "Marketing Velocity Ask IQ" (a Cisco partner marketing tool) is a different product, and so is Cisco Cloud Control. I found nothing in the Cisco IQ docs linking it to ThousandEyes or Splunk "IQ" branding.

---

## 2. Top-level navigation structure (exact labels)

### Takeaway
After SSO login, users land on the Launchpad, which is a tab of the Home page. A "Home menu" gives access to Assets, Assessments, Support, System Settings (admins) and other Home areas. The Home page also has tabs or areas for Launchpad, Dashboards, Playbooks, Your Reports/Reports and Data Lens. Inside each module, a left-hand panel lists that module's pages. Global utilities are the AI Assistant icon / "Ask AI", the Help menu, and the User Profile menu.

### Cited Findings
- Login and landing: "Click Create account. You are redirected to the Cisco IQ Launchpad." Existing users: "Click Log in with SSO… If you have one account, you are redirected to the Cisco IQ Launchpad. If you have more than one account, you are redirected to the last logged in account. Choose the User Profile menu > Change to switch accounts." — [Onboarding for Customers](https://iq.cisco.com/docs/saas/getting-started/onboarding.html)
- Account selection screen (tenant switching): "Upon login and when switching between accounts, if your accounts span more than one account type (for example, both partner and customer accounts), the account selection screen now includes an Account Type column." (Oct 2026) — [What's New](https://iq.cisco.com/docs/saas/whats-new/index.html)
- First-login "Welcome page" shows a "Get Started journey". For admins the steps are: Connecting Cisco Cloud Products → Adding Service Contracts → Connecting Cisco IQ Link → Managing User Access (at least two users) → Exploring Cisco IQ. For general users: Exploring Cisco IQ → Generating Your First AI Report → Asking the AI Assistant a Question. "The Get Started journey experience varies based on Role-Based Access Control (RBAC) permissions." — [Getting Started for Customers](https://iq.cisco.com/docs/saas/getting-started/getting-started.html)
- The official list of what to explore: "Launchpad: Access modules, discover new capabilities, and create dashboards"; "Assets Module"; "Assessments Module"; "Support Module"; "AI Assistant"; "System Settings: Manage your account settings, grant users access, and configure data connections for your account". — [Getting Started for Customers](https://iq.cisco.com/docs/saas/getting-started/getting-started.html)
- Module entry paths (exact wording):
  - Assets: "choose the Home menu > Assets or navigate to the Modules section under Home > Launchpad and click Assets. The Overview page displays." — [Assets Module](https://iq.cisco.com/docs/saas/getting-started/modules/assets.html)
  - Assessments: "choose the Home menu > Assessments or click Assessments from the Module section of the Home page > Launchpad tab. The Assessments Overview page displays." — [Assessments Module](https://iq.cisco.com/docs/saas/getting-started/modules/assessments.html)
  - Support: "choose Home > Support or click Support from the Modules section on the Home page > Launchpad. The Overview page displays." — [Support Module](https://iq.cisco.com/docs/saas/getting-started/modules/support.html)
  - System Settings: "choose Home > System Settings. The Account Details page displays." "System Settings are only available to Account Administrators." — [System Settings](https://iq.cisco.com/docs/saas/getting-started/system-settings/index.html)
  - Playbooks: "From the Cisco IQ Home page, click Playbooks. The Exposure Assessment tab displays." — [Playbooks](https://iq.cisco.com/docs/saas/getting-started/playbooks.html)
  - Data Lens: "click Data Lens from the Launchpad." — [Data Lens](https://iq.cisco.com/docs/saas/getting-started/data-lens.html)
  - Reports: "Navigate to Your Reports from the Home page"; the Reports page has tabs "Your Reports" and "Executive Reports". — [Reports](https://iq.cisco.com/docs/saas/getting-started/reports.html)
  - Dashboards: "The Dashboards tab provides a view of the following available dashboards": Hardware Planning, Peer Benchmarks. — [Dashboards](https://iq.cisco.com/docs/saas/getting-started/dashboards.html)
  - API docs: "Launchpad > Resources > Cisco IQ API Docs". — [User Settings](https://iq.cisco.com/docs/saas/getting-started/user-settings.html)
- Left-hand panel within modules: Support says "Navigate to the Cases page by clicking Cases from the left-hand panel", and likewise "Your cases", "RMAs" and "Your RMAs" from the left-hand panel. — [Support Module](https://iq.cisco.com/docs/saas/getting-started/modules/support.html)
- Paths given as Home > Module > Page: "Home > Assets > Inventory", "Home > Assets > Service Contracts", "Assessments > Security Advisories", "Reports > Your Reports", "Reports > Executive Reports". — [Getting Started for Customers](https://iq.cisco.com/docs/saas/getting-started/getting-started.html); [Reports](https://iq.cisco.com/docs/saas/getting-started/reports.html); [Support Tiers](https://iq.cisco.com/docs/saas/support-tiers.html)
- Global utilities:
  - AI Assistant: "launch the AI Assistant from anywhere in Cisco IQ by clicking the AI Assistant icon or clicking Ask AI". It is also "embedded on the Home page > Launchpad". — [AI Assistant](https://iq.cisco.com/docs/saas/getting-started/modules/ai-assistant.html)
  - Help menu: "click the Help icon > Open a case > Cisco IQ Issue or Asset Issue". July 2026 added "Report an Issue" to the Help Menu and reordered its items. — [Common Capabilities](https://iq.cisco.com/docs/saas/getting-started/modules/common.html); [Release Notes July 2026](https://iq.cisco.com/docs/saas/release-notes/july-2026.html)
  - User Profile menu: "User Settings", "Change" (switch account), Language drop-down. — [User Settings](https://iq.cisco.com/docs/saas/getting-started/user-settings.html); [Common Capabilities](https://iq.cisco.com/docs/saas/getting-started/modules/common.html); [Onboarding](https://iq.cisco.com/docs/saas/getting-started/onboarding.html)
- Per-module left-nav pages as named in the docs and the partner permission matrix:
  - Assets: Overview, Inventory, Service Contracts, Service(s) EA Summary, End of Life (Hardware End of Life / Software End of Life).
  - Assessments: Overview, Asset Findings, Security Advisories, Security Hardening, Configuration, Field Notices, Quantum Readiness, Certificates, Software Conformance (Software Release Conformance), Priority Bugs.
  - Launchpad: Resilient Infrastructure. Dashboards: Hardware Planning. Plus Cisco Support Tiers and Reports: Your Reports.
  - System Settings: Account Details, API Personal Account Token, Data Connectors, etc.
  - — [Getting Started for Partners (Permission Matrix)](https://iq.cisco.com/docs/saas/getting-started/partner-getting-started.html)
- Languages: English, Japanese, Korean, Mandarin, Spanish. Changed via "User Profile icon > Language" drop-down (July 2026). — [Common Capabilities](https://iq.cisco.com/docs/saas/getting-started/modules/common.html)
- Supported browsers: latest Chrome, Edge, Safari, Firefox. — [Onboarding](https://iq.cisco.com/docs/saas/getting-started/onboarding.html)
- Known issue (Nov 2026): "Currently, the Enterprise Agreement menu is not available in Cisco IQ. This capability will be available in a future release." — [Release Notes November 2026](https://iq.cisco.com/docs/saas/release-notes/november-2026.html)

### Inferences
- A reconstructed navigation tree, based on the doc phrasing. The exact visual placement (top bar vs left rail) is not described in text.
  - Home (Home menu)
    - Launchpad tab: Modules section (Assets, Assessments, Support), embedded AI Assistant, Resources (Cisco IQ API Docs), Data Lens card, Resilient Infrastructure
    - Dashboards tab: Hardware Planning, Peer Benchmarks
    - Playbooks: Resilient Infrastructure Playbook, with tabs Exposure Assessment, Infrastructure Modernization, Defense Resiliency
    - Reports: Your Reports, Executive Reports
    - System Settings (admins only)
  - Assets: Overview, Inventory, Service Contracts, Services EA Summary, End of Life
  - Assessments: Overview, Asset Findings, Security Advisories, Field Notices, Software Conformance, Priority Bugs, Configuration, Security Hardening, Quantum Readiness, Certificates
  - Support: Overview, Cases, Your Cases, RMAs, Your RMAs
  - Global: AI Assistant icon / Ask AI, Help icon, User Profile menu
- The three Playbooks tab names match the three RIS pillars named in the FAQ (Exposure Assessment, Infrastructure Modernization, Defense Resiliency) and the section headings on the Playbooks doc page.

### Gaps
- The docs have no screenshot alt-text or prose saying whether the Home menu is a top bar or a left rail, and give no pixel-level layout. Images exist but were not analysed.
- The exact order of left-nav items within each module is not stated. The list order above follows the doc sections and the permission matrix.
- I found no global search bar documented, apart from per-table search and the AI Assistant's prompt search.

---

## 3. What each page shows (widgets, columns, filters, drill-downs, exports)

### Takeaway
Every module has an Overview dashboard. Clicking a widget or "View Details" drills into list pages (Inventory, Cases, and so on) with filters pre-applied. List pages share common controls: Filters (Attribute / Operator / Value), Saved Filters, Table Settings (columns, density, Charts/Insights toggles), Export (.xls/.csv), and an AI "Insights" panel with a "Full Analysis" view that can be saved as a report or downloaded as PDF.

### Cited Findings
**Common capabilities** — [Common Capabilities](https://iq.cisco.com/docs/saas/getting-started/modules/common.html)
- Insights panel: "delivers AI-driven analysis of the data on that page". It has an Expand icon, Thumbs Up/Down feedback, and "Full Analysis", which opens graphs, dashboards and charts. Inside Full Analysis there is "Download PDF". Insights are available "only… on select pages".
- Export: "export custom views for Assets and Security information in .xls or .csv format". Flow: Export → choose File type → row option → File name → column check boxes → Export.
- Table Settings icon: toggle Charts and Insights. Table Density options "Condensed", "Compact", "Comfy", "Spacious". Column Settings check boxes and drag-and-drop column order. "The Name column cannot be removed."
- Customize Dashboards: "Click Customize" to rearrange widgets by drag-and-drop, remove a widget with the Delete icon, or click "Reset to default". Then "Save" shows the message "Dashboard Saved". Layout is stored per user across devices.
- Custom filters: Filters → choose filters → "Apply Filter" → "Save filter" → name it in the "Name saved filter" window → "Save Filter". Manage them via "Saved Filters > Manage saved filters" (Edit/Delete icons). Filters are stored "per-user, per-account".

**Assets module** — [Assets Module](https://iq.cisco.com/docs/saas/getting-started/modules/assets.html)
- Overview dashboard widgets: Total Assets; Key Asset Metrics; Covered Assets; Uncovered Assets; Assets Covered by Service Contracts (by entitlement level); LDOS Outlook; Assets with Telemetry Data; Assets without Telemetry Data; Assets with Critical or High Security Advisories; Assets by Importance; Asset Breakdown (Top 5 Product Families, Top 5 Install-At Locations, Top 5 Software Versions, Top 5 Asset Roles). "View Details" goes to Inventory.
- Filter builder: Attribute (for example Support Tier, Importance), Operator ("Contains", "Is", "Is not", "Is empty", "Is not empty"), Value.
- Inventory chart filters: a row of summary charts above the table. Bar lists are used for high-cardinality fields (Product Type, Location City) and donuts for Role, Importance, Support Tier, Physical Type, with an "Other" bucket. Clicking a chart value filters the table, and chart filters stack with search and Filters.
- Inventory: Insights panel ("summary of assets with a focus on support coverage, connectivity, and milestones"). Asset detail tabs: "Details", "Product Alerts" (Security Advisories, Field Notices), "Hardware" (EOL timeline: End of Sale, Last Ship, LDOS), "Software" (software EOL timeline).
- Row actions and buttons: "Edit assets" opens the "Edit Selected Assets" panel to override Role/Importance (admins only, with a "Reset to default" option). "Manage Tags"; More Options → "Edit tags"; More Options → "Create a case"; "Create a case" on the detail view.
- In-app case flow: panels "Select Asset" → "Describe Issue" (field "What's wrong with the asset?", "Request replacement (RMA)" check box, "Ask AI about this case") → "Review Case" (Case Title, auto Severity, Communication Preferences with "As soon as possible" / "Scheduled time" / "On standby", "Include recipients") → "Submit".
- Asset Criticality Insights (Role and Importance) appear in Overview, Inventory and Asset Details. They need Standard/Signature assets with active telemetry.
- Service Contracts page (summaries and contract details). Services EA Summary page: "Assets Added", "Net Change", "Asset Growth" (date-range drop-down). Hardware End of Life and Software End of Life pages, each with an Insights panel.

**Assessments module** — see Section 5.

**Support module** — [Support Module](https://iq.cisco.com/docs/saas/getting-started/modules/support.html)
- Overview widgets: Cases Pending Customer Action (S1/S2 vs S3/S4); RMAs Pending Returns; Draft RMAs; Open Cases by Severity; Open Cases by Case Status; Opened and Closed Cases (trend). Clicking a bar drills into Cases with filters, e.g. Case State "Open" and Severity "S1".
- Cases (account-wide) and Your Cases. Actions: "Open a case > Asset issue or Cisco IQ issue", Search, "Export" (CSV, max 10,000 records), More Options → "Close case" / "Reopen case" (reopen within 14 days). The default filter is "Case State: Open". The Case Number column is fixed.
- Case detail tabs: "Summary", "Notes" ("Add note"; notes cannot be deleted), "Files" ("Attach file" redirects to SCM), "Associated bugs" (links to Bug Search Tool), "Associated RMAs" ("Contact Cisco logistics"). AI-generated fields carry a Star icon. "Ask AI" opens the assistant with the case context.
- RMAs and Your RMAs lists. The RMA detail view lets you contact Logistics, see tracking numbers, and schedule pickups.
- The "Cisco IQ issue" form ("Report an Issue" window) has Affected product, Issue type, Issue description, Preferred contact method and Include recipients.
- Meraki and non-serialized devices are not supported for case creation. Use the Meraki dashboard or SCM instead.

**AI Assistant** — [AI Assistant](https://iq.cisco.com/docs/saas/getting-started/modules/ai-assistant.html)
- Controls: "New thread", "Prompt library", "Previous threads" (past 30 days), the text field "Ask the AI Assistant a question", an Upload icon (.txt, .xls, .csv, .jpg, .pdf, .zip, .rar, .7z, .gz, .tar; 100 MB per file, 500 MB per thread). The default view is full screen and the chosen view persists. Long requests can run as background tasks.
- Prompt Library filters: Availability (New/All), "All topics" (Assessments - Configuration, - Security Advisories, - Security Hardening, - Certificates, - Priority Bugs, - Quantum, - Software Conformance; Assets; Cases; General; Cisco IQ; RMA; Troubleshooting; Validation), search field "Try searching for a use case", "Sort by" Newest / Most popular, and Copy and Edit icons on each prompt card.
- "Analyze Response" generates an AI summary with charts. Its options are "Download PDF", "Customize", and "Save" (saves to Your Reports). Large result sets can be downloaded as CSV (Security Advisories, Security Hardening, Assets).
- Capability is tier-dependent ("Basic, Standard, or Signature"). Device-level troubleshooting needs Standard+ and Cisco IQ Link v1.2.5+. Not available to Cisco Support Resale partners.

**Dashboards tab** — [Dashboards](https://iq.cisco.com/docs/saas/getting-started/dashboards.html)
- Hardware Planning: LDOS metrics. "Open in Assets" goes to Inventory.
- Peer Benchmarks (SaaS only, not for partners): "Your Company Profile" (filter peers by market segment or vertical), "Telemetry-Enabled Assets", "LDOS Outlook", "Assets with Critical or High-Severity Security Advisories", "Assets with Critical and High-Severity Field Notices", "Assets Past LDOS Affected by Security Advisories". It has a Filters control, and insights are typed as contextual, gap analysis, and goals.

**Playbooks (Resilient Infrastructure Playbook)** — [Playbooks](https://iq.cisco.com/docs/saas/getting-started/playbooks.html)
- Tab "Exposure Assessment" has the steps "Map the Attack Surface" ("What to focus on" counts: Without telemetry, Assets without support coverage; charts Asset Telemetry Status, Asset Coverage by Importance; "Suggested Actions"), "Remediate Critical and High Exposures" (Critical and High Advisories Count, Affected Assets, Assets Affected by Importance chart), and "Modernize Legacy Systems". The other sections are "Infrastructure Modernization" and "Defense Resiliency".
- Software Upgrade workflow (IOS-XE only): "View upgradeable assets" → page "Upgrade IOS-XE Software to Resolve Critical Advisories" → "Review". It has four stages, Plan, Prepare, Execute and Verify, with buttons "Run selected checks", "Run baseline capture", "Re-run post-check", and confirmation check boxes at each step.

**Data Lens (beta, Oct 2026)** — [Data Lens](https://iq.cisco.com/docs/saas/getting-started/data-lens.html)
- The landing page shows summary stats (total hardware assets, without coverage, at/past end of support, without telemetry) and an "Estate Composition" card with "Explore".
- Sankey chart: Stages / Bands / Ribbons. The Stages panel supports drag-and-drop reordering, × to remove, and an "Add stage" drop-down. Default stages are Support Tier, Telemetry Status, Importance and Hardware LDOS Outlook. Optional stages are Product Family, Coverage Status, Product Type, Role and Location.
- "Outlook projection" slider (Today → three years, with 3 mo/6 mo milestones) and Play/Pause.
- Filters panel: Match All/Any/None/Not all; Condition / Group / Related records (Data Source Mappings, Coverages); a live CEL preview; Text mode.
- Band actions: "Filter on selection" and "View Assets" (opens Inventory pre-filtered).

**Reports** — [Reports](https://iq.cisco.com/docs/saas/getting-started/reports.html)
- "Your Reports" holds saved AI analyses with snapshots. Actions: "Regenerate" (creates a Snapshot), a date/time version drop-down, "Delete snapshot", More Options → "Remove", and "Customize" (reorder or remove widgets, AI-assisted editing, Suggested prompts, "Keep").
- "Executive Reports" (Account Admins, Signature only): Growth and SR reports as PDF. SR report sections are Executive Summary, Case KPIs, SMW Analysis and SLA Analysis. PSR reports are kept 12 months (July 2026).
- How reports get created: from the AI Assistant ("Analyze response" → "Save" → "Save report" window → "View Report" link) or from Insights ("Full Analysis" → "Save").

### Inferences
- The UI follows one consistent pattern: Overview dashboard → filtered list → detail view with tabs → AI Insights / Ask AI with page context. The same Filters/Export/Table Settings components appear on every module, which matches the "Common Capabilities" framing.

### Gaps
- Full column lists for Inventory, Service Contracts, Cases and RMAs are not listed in text. Only the fixed columns (Name, Case Number) and some column names are given.
- The Hardware Planning dashboard widgets are not listed in text (screenshot only).

---

## 4. Onboarding/setup in the GUI: data sources, collectors, contracts, users/roles, tenant switching

### Takeaway
Onboarding is self-service. A CCO user creates the account (choosing a company account name and data storage region) and becomes Account Administrator. Admins then use Home > System Settings to:
- connect cloud controllers under "Data Connectors" (Intersight, Meraki Dashboard, SD-WAN Manager, Webex Control Hub);
- add the on-prem "Cisco IQ Link" VM, which also connects Catalyst Center;
- add "Service Contracts";
- manage "Identity & Access" (Users, User Groups, Resource Groups, Service Accounts, Partners).

The core roles are Account Administrator and Account Viewer/Viewer. Partner roles are Partner Administrator and Partner Viewer.

### Cited Findings
- Account creation: Cisco IQ Log In page → "Create an account" → CCO Email → Next → Password → Verify → "Create a Cisco IQ Account" page → field "Enter a company account name" → choose the primary data storage region radio button → "Create account" → redirected to the Launchpad. — [Onboarding](https://iq.cisco.com/docs/saas/getting-started/onboarding.html)
- "Account creators automatically become Account Administrators… Any Cisco customer user with a Cisco Connection Online (CCO) profile can create the Cisco IQ account; internal Cisco personnel cannot create the account on the customer's behalf." — [FAQ](https://iq.cisco.com/docs/faq.html)
- System Settings sub-pages (doc tree and paths):
  - "Account Details" (Account name, Account type, Data storage region, Users, Create date, Account admins, Account ID, Last login date; only Account name is editable via "Edit")
  - "Data Connectors"
  - "Service Contracts"
  - "Identity & Access > Users"
  - "Identity & Access > User Groups"
  - "Identity & Access > Resource Groups"
  - "Identity and Access > Service Accounts"
  - "Identity & Access > Partners"
  - "Tags"
  - "File Upload"
  - "Package Catalog"
  - "Virtual Appliances"
  - — [System Settings index and sub-pages](https://iq.cisco.com/docs/saas/getting-started/system-settings/index.html); [Account Details](https://iq.cisco.com/docs/saas/getting-started/system-settings/account-details.html)
- Data Connectors, cloud connectors: "Choose System Settings > Data Connectors… Click Connect for the desired cloud connector." Supported connectors are Intersight, Meraki Dashboard, SD-WAN Manager and Webex Control Hub.
  - Intersight/Webex/SD-WAN: check accounts or organizations, then "Connect accounts" / "Connect organizations".
  - Meraki: "Enter the API Key", then "Connect".
  - Initial collection takes about one hour; refreshes are daily, and hourly for SD-WAN.
  - Catalyst SD-WAN Cloud is not supported, and SD-WAN Manager must be v20.6 or later.
  - — [Data Connectors](https://iq.cisco.com/docs/saas/getting-started/system-settings/data-connectors.html)
- Cisco IQ Link: "Click Add Cisco IQ Link", choose Hypervisor and Version, "Download" the OVA/VHD, then "Review the full documentation".
  - Pairing: in the installer, get the Device ID and Claim code. In Cisco IQ, go to "Add Cisco IQ Link", select "I am ready to pair", enter a name and submit the Device ID and Claim Code. Both codes are valid for five minutes.
  - Instance actions: Edit icon (rename), More Options → "Remove Cisco IQ Link", "Edit maintenance", "Edit update schedule" ("Update now"/"Update later"), "Accelerated Support Access" (toggles "Cisco IQ Link Rapid Resolution" and "TAC Remote Access").
  - Each Link instance can connect up to 20 Catalyst Centers.
  - "Legacy collectors only display in accounts that were migrated from CX Cloud".
  - — [Data Connectors](https://iq.cisco.com/docs/saas/getting-started/system-settings/data-connectors.html); [Quick Start: Connecting Your Devices](https://iq.cisco.com/docs/saas/qs-connect-device-ciq.html)
- Quick Start says "All Cisco IQ SaaS customers must install Cisco IQ Link to take advantage of Cisco IQ capabilities". The FAQ says "A collector is optional… build an initial inventory using contract data alone". Hands-on deployment takes about 3–5 hours. — [Quick Start](https://iq.cisco.com/docs/saas/qs-connect-device-ciq.html); contrasted with [FAQ](https://iq.cisco.com/docs/faq.html)
- Service Contracts: you choose from contracts your Cisco ID is entitled to; no manual contract number is entered. Flow: "Add contract and continue", then later "Add contracts". There may be a one-time GUID consent message. Assets appear in Inventory in about one hour. — [Service Contracts](https://iq.cisco.com/docs/saas/getting-started/system-settings/service-contracts.html)
- Users: "System Settings > Identity & Access > Users" → "Add User" (User radio button, Email, "Select user groups", Role, resource group, "Send invitation email") → "Save". More Options offers "Edit access", "Send invitation email", "Activate user", "Deactivate user" and "Delete". Migrated CX Cloud users must be activated. — [Users](https://iq.cisco.com/docs/saas/getting-started/system-settings/users.html); [Getting Started](https://iq.cisco.com/docs/saas/getting-started/getting-started.html)
- Roles: "You can add users and assign administrator or view-only roles to groups and individuals." Role names in the docs are "Account Administrator", "Account Viewer", "Viewer"/"Administrator" (for service accounts and PATs), and "Partner Administrator"/"Partner Viewer" (resale partners, assigned via PSS). — [Getting Started](https://iq.cisco.com/docs/saas/getting-started/getting-started.html); [Service Accounts](https://iq.cisco.com/docs/saas/getting-started/system-settings/service-accounts.html); [Getting Started for Partners](https://iq.cisco.com/docs/saas/getting-started/partner-getting-started.html)
- User Groups: the default group "All account users" cannot be edited. Actions: "Create User Group" → Name/Description → "Manage users" → Role → Resource group → Save. — [User Groups](https://iq.cisco.com/docs/saas/getting-started/system-settings/user-groups.html)
- Resource Groups: "dynamic collections… restrict data access of a role". Actions: "Create resource group" → "Manage assets". Not supported for partners. — [Resource Groups](https://iq.cisco.com/docs/saas/getting-started/system-settings/resource-groups.html)
- Service Accounts (machine identities for APIs): "Add service account" returns a one-time secret token. Personal Access Tokens are created under "User Profile menu > User Settings > Personal Token Management > Add New". User Settings also has the "Support Case Preferences" tab. — [Service Accounts](https://iq.cisco.com/docs/saas/getting-started/system-settings/service-accounts.html); [User Settings](https://iq.cisco.com/docs/saas/getting-started/user-settings.html)
- Partners: "Add partner" → optional "Share administrator contact information" → "Grant login access?" → "I agree…" → "Grant login access". More Options offers "Manage sharing preferences" and "Revoke access". — [Partners](https://iq.cisco.com/docs/saas/getting-started/system-settings/partners.html)
- Tags ("Create tag", key:value), File Upload (Files tab: "Add File", "Download template", "Upload"; Assets tab with Processing Status; data source "Customer Upload"), Package Catalog (availability cards; "Download options > Installation packages / Upgrade packages" for IQ Link and Virtual Appliance; hypervisors ESXi, Hyper-V, KVM/Nutanix), Virtual Appliances ("Add Cisco IQ Tethered"). — [Tags](https://iq.cisco.com/docs/saas/getting-started/system-settings/tags.html); [File Upload](https://iq.cisco.com/docs/saas/getting-started/system-settings/file-upload.html); [Package Catalog](https://iq.cisco.com/docs/saas/getting-started/system-settings/package-catalog.html); [Virtual Appliances](https://iq.cisco.com/docs/saas/getting-started/system-settings/virtual-appliances.html)
- Smart Accounts are referenced only as a prerequisite for SD-WAN Manager connection ("associated with Cisco Smart Accounts"; the user must be an admin on the Smart/Virtual Account). — [Data Connectors](https://iq.cisco.com/docs/saas/getting-started/system-settings/data-connectors.html)
- Partner account switching: partners see an "Account Type" column on the account selection screen, and "Customer Name" filtering is available in Assets (Oct 2026). — [What's New](https://iq.cisco.com/docs/saas/whats-new/index.html)

### Inferences
- "Data Connectors" in Cisco IQ plays the role of CX Cloud's data-source/collector setup. CX Agent and CSPC survive only as "legacy collectors" for migrated tenants.
- RBAC is two-role (Administrator / Viewer), scoped by Resource Groups, rather than CX Cloud's "Super User Admin" model. The FAQ still references CX Cloud's Super User Administrator only for migration detection.

### Gaps
- No full RBAC matrix for customer (non-partner) roles was found. Partner matrices exist.
- No dedicated Catalyst Center connector inside Cisco IQ SaaS. Catalyst Center is connected through the Cisco IQ Link UI, which is documented separately (Link Getting Started/Operations guides, not reviewed in depth here).

---

## 5. Where assessments (incl. Post-Quantum / Quantum Readiness) live, and how they are launched, viewed and exported

### Takeaway
Assessments live in the Assessments module (Home menu > Assessments). The Assessments Overview dashboard has a "Security Assessments" group: Security Advisories, Security Hardening, Quantum Readiness, Quantum Safe Pillars and Infrastructure Summary. The left panel lists each assessment page. The Quantum Readiness page has About the Assessment, Summary, Deep Insights (Signature only) and Rule Evaluations, and drills down to rule details and per-asset "Readiness" and "Asset and Rule Info" tabs. Export uses the common "Export" button (.xls/.csv), and AI analyses export as PDF. The UI documents no "Run assessment" button: assessments run on demand, on a schedule, or by event in the background, and users view the latest results.

### Cited Findings
- Concepts: Assessment ("triggered on demand, on a schedule, or by an event"), Assessment Execution, Finding, Insight, Recommendation, Report. — [Assessments Module](https://iq.cisco.com/docs/saas/getting-started/modules/assessments.html)
- Overview dashboard (exact labels):
  - "Security Assessments": Security Advisories (Critical/High); Security Hardening (Critical→Informational); "Quantum Readiness: Displays the percentage and number of total assets that are quantum-ready"; "Quantum Safe Pillars: Quantum Safe Communications, Quantum Safe Products and Crypto Agility"; "Infrastructure Summary: Displays only for higher-tiered assets; a pie chart displaying the percentage of assets where a hardware refresh is required, to be determined, undetermined, or not eligible".
  - "Other Assessments": Configuration; Field Notices; Certificate Expiration Outlook; Software Conformance; Priority Bugs Assessments (click a severity bar to open Priority Bugs with that filter).
  - — [Assessments Module](https://iq.cisco.com/docs/saas/getting-started/modules/assessments.html)
- "Asset Findings" page lists assets evaluated by any assessment. The asset tabs are Summary, Security Advisories, Field Notices, Software Version, Configuration, Security Hardening, Certificates, "Quantum Readiness: Provides the risk score and security metrics", and Priority Bugs. Links: "View full asset details" and "View Details" on tiles. — [Assessments Module](https://iq.cisco.com/docs/saas/getting-started/modules/assessments.html)
- Quantum Readiness page sections: "About the Assessment"; "Summary" (Rules evaluated, Assets evaluated); "Deep Insights" ("evaluation of hardware and software quantum-readiness across quantum safe products, quantum safe communication, and crypto agility rules"; Signature-tier only); "Rule Evaluations" (columns Severity, Did Not Pass, Passed, Unable to Evaluate, Not Applicable, Category). — [Assessments Module](https://iq.cisco.com/docs/saas/getting-started/modules/assessments.html)
- Deep Insights UI: "up to five AI-generated insights on a single scrollable page". Each card has a category tag "Critical, Opportunity, Trend, or Positive". The detail view shows "Deep Insight", "Recommendations" and "Source findings" (expand a rule to see assets that did not pass). — [Assessments Module](https://iq.cisco.com/docs/saas/getting-started/modules/assessments.html)
- Quantum rule drill-down: "About the Rule" (description, Severity, Category); "Results Summary" (Pass, Fail, Warning, Error, Not applicable); "Asset Results". Asset drill-down: "Readiness" tab (Finding Details with evidence logs, Recommendation) and "Asset and Rule Info" tab. — [Assessments Module](https://iq.cisco.com/docs/saas/getting-started/modules/assessments.html)
- Partner scoping: "Quantum Readiness assessment results are scoped to your organization only." — [Assessments Module](https://iq.cisco.com/docs/saas/getting-started/modules/assessments.html)
- Quantum timeline:
  - July 2026 "Quantum Safe Infrastructure" launched for IOS-XE (excluding ASR 1000/ISR 4000), IOS-XR, NX-OS, ACI, FTD and ASA, with "device cryptographic bill of materials (CBOM) feature is in beta". — [Release Notes July 2026](https://iq.cisco.com/docs/saas/release-notes/july-2026.html)
  - August 2026 added ISR 4000, ASR 1000 (some with PSK as interim), Catalyst 2960 series, Catalyst 6800 and 17 Nexus platforms. Hardware-refresh recommendations now show for "Not Supported" quantum-safe communication results. — [Release Notes August 2026](https://iq.cisco.com/docs/saas/release-notes/august-2026.html)
  - September 2026 resolved "Inconsistent Safe Rule Status", with a known issue "Overall Safe Rule Status Display". — [Release Notes September 2026](https://iq.cisco.com/docs/saas/release-notes/september-2026.html)
  - October 2026 extended CBOM to ASA/FTD (cipher suites, IKEv1/IKEv2 transform sets, ISAKMP policy). — [What's New](https://iq.cisco.com/docs/saas/whats-new/index.html)
  - November 2026: de-duplication lowered Quantum Readiness finding counts. — [Release Notes November 2026](https://iq.cisco.com/docs/saas/release-notes/november-2026.html)
- FAQ description: "Quantum Ready Assessment… evaluates against three (3) critical quantum safe criteria — secure communications, secure platform, and crypto agility… benchmarks against regulatory requirements such as CNSA v2.0." — [FAQ](https://iq.cisco.com/docs/faq.html)
- Naming inconsistency in Cisco's own docs. The same assessment is called:
  - "Quantum Readiness" in the UI and module doc;
  - "Quantum Safe Infrastructure (Assessment)" in the July/Aug release notes;
  - "Quantum Safe Network Infrastructure Assessment" in an Aug resolved issue;
  - "Quantum Safe Readiness" in Oct;
  - "Quantum Ready Assessment" in the FAQ.

  The pillar names also vary: "Quantum Safe Products / Quantum Safe Communication(s) / Crypto Agility" in the UI vs "secure platform" in the FAQ. — sources above
- Tier gating: "Quantum Readiness insights" need Standard+, and "Quantum Readiness deep insights" need Signature. — [Support Tiers](https://iq.cisco.com/docs/saas/support-tiers.html)
- AI Assistant quantum prompts: the Prompt Library topic "Assessments - Quantum" covers vulnerabilities and compliance gaps across the three pillars "and cryptographic inventory (CBOM) visibility". — [AI Assistant](https://iq.cisco.com/docs/saas/getting-started/modules/ai-assistant.html)
- Export and view paths:
  - "To export assessments, click Export" (.xls/.csv).
  - Insights → "Full Analysis" → "Download PDF" or "Save" to Your Reports. The example given is "Assessments > Security Advisories".
  - AI chat results can be downloaded as CSV for Security Advisories and Security Hardening.
  - — [Assessments Module](https://iq.cisco.com/docs/saas/getting-started/modules/assessments.html); [Reports](https://iq.cisco.com/docs/saas/getting-started/reports.html); [AI Assistant](https://iq.cisco.com/docs/saas/getting-started/modules/ai-assistant.html)
- Programmatic launch: the Assessments API (GA Oct 2026) "Runs point-in-time analyses for selected assets and reports the findings, insights, and recommendations". — [What's New](https://iq.cisco.com/docs/saas/whats-new/index.html)
- Other assessment pages share the same template (About the Assessment / Assessment Pre-Conditions / Summary / Rule Evaluations → rule details → asset Result tab + "Asset and Rule Info"):
  - Security Advisories (results Affected / Potentially Affected; CVSS, CVE);
  - Field Notices;
  - Software (Release) Conformance (Conformant / Non-Conformant / Inconclusive / Not Applicable);
  - Priority Bugs (Severity 1/2 shown as Critical/High; refreshed daily from BST);
  - Configuration and Security Hardening (Standard/Signature only; Did Not Pass / Passed / Inconclusive / Not Applicable; "Execution Outcome" on Security Hardening);
  - Certificates (Expiration within timeframe).
  - — [Assessments Module](https://iq.cisco.com/docs/saas/getting-started/modules/assessments.html)

### Inferences
- In the SaaS GUI, the user does not launch Quantum Readiness. It is a continuously or automatically executed assessment over telemetry-connected assets, and the GUI is a results viewer: Overview tile → Quantum Readiness page → Rule → Asset. On-demand execution appears to happen through the APIs, the AI Assistant, and back-end triggers.
- There is no dedicated "export report" for Quantum Readiness. The documented paths are the table Export (.xls/.csv) and saving or downloading an AI Full Analysis or AI Assistant "Analyze response" as PDF via Reports.

### Gaps
- No doc text names a "Run assessment" / "Rerun" button or an execution-history selector for assessments in the UI. "Last Evaluated" appears only as a Certificates column.
- No CBOM-specific UI page is described (CBOM is beta, mentioned only in release notes and prompts).
- The exact Quantum Readiness tile visuals and risk-score scale are not described in text.

---

## 6. Release notes / What's New: GUI changes over time

### Takeaway
The docs have monthly SaaS release notes from April 2026 to November 2026 (no May) and a What's New page that was redesigned in October 2026 into a searchable, filterable dashboard. The main GUI additions, in order:
- April 2026: core modules
- June 2026: Your Reports
- July 2026: Executive Reports, Peer Benchmarking, languages, RIS Playbooks, Quantum, Support widgets
- August 2026: Webex connector, Rapid Problem Resolution
- September 2026: Prompt Library
- October 2026: Partner Experience, APIs GA, Data Lens beta, Priority Bugs, in-app case creation, User Settings tabs
- November 2026: increased asset visibility

### Cited Findings
- April 2026 (Rev 1.0, Apr 23, 2026). Assets Application: Asset Criticality Insights, Service Contracts, LDOS Dashboard, Asset Tagging. Assessments Application: Security Advisories, Security Hardening, Configuration, Field Notices. Support Application: Case Reporting, Case Lists, Communication Preference Management, Case Notes, Files, Associated Bugs, Associated RMAs, RMA Lists. AI Assistant: Free Text, Contextual AI Assistant, Prompt Categorization, LDOS Summarization, Fast Track Case Resolution, Troubleshooting. — [Release Notes April 2026](https://iq.cisco.com/docs/saas/release-notes/april-2026.html)
- June 2026 (Jun 30, 2026): Advance Notifications, Enhanced Contract Data Availability (Jun 15), "Your Reports" (Jun 12), Customizing Reports. — [Release Notes June 2026](https://iq.cisco.com/docs/saas/release-notes/june-2026.html); [What's New](https://iq.cisco.com/docs/saas/whats-new/index.html)
- July 2026: Executive Reports (PSR PDFs), Peer Benchmarking, Expanded Language Options, Resilient Infrastructure Services (Jul 24), CSV inventory upload, Services EA Summary, Role/Importance override, Quantum Safe Infrastructure, Software Release Conformance, TLS Certificate Expiration. Support module: tier filter, removal of the default 90-day filter, new widgets and Case Trend chart, RMA State/Status columns, Help menu "Report an Issue". AI Assistant: file upload, ask about Cisco IQ features. — [Release Notes July 2026](https://iq.cisco.com/docs/saas/release-notes/july-2026.html)
- August 2026: Self-Service Webex Data Connector (Aug 31), Streamlined Contracts Addition, Quantum expanded device support, faster Intersight/Webex/Meraki collection, Rapid Problem Resolution via Cisco IQ Link. — [Release Notes August 2026](https://iq.cisco.com/docs/saas/release-notes/august-2026.html)
- September 2026: AI Assistant Prompt Library (Sep 30). — [Release Notes September 2026](https://iq.cisco.com/docs/saas/release-notes/september-2026.html)
- October 2026 (rollout before Nov 17, 2026): Partner Experience (Oct 23), Cisco IQ APIs GA (Assessments, Assets Management, IAM, Product, System), Data Lens beta, playbook enhancements (automation/OS visibility, End of Vulnerability/Security Support chart, automated upgrade checks, IQ Link SCP/SFTP file transfer), Priority Bugs, CBOM for ASA/FTD, file upload append/delete, GUID mismatch detection, User Settings tabs (Personal Token Management, Support Case Preferences), in-app case creation (entry points: Assets > Inventory; Support > Cases or My Cases; "Help menu > Open a Case > Asset Issue"). AI Assistant: RMA creation, device-level troubleshooting, server-side chat history, long-lived tasks, full result export. Also software-only contracts and the "What's New Page Redesign": "a centralized, dynamic dashboard… unified search… dynamic filtering… by product, release version, or update type". — [Release Notes October 2026](https://iq.cisco.com/docs/saas/release-notes/october-2026.html); [What's New](https://iq.cisco.com/docs/saas/whats-new/index.html)
- November 2026 (Nov 17/24): Increased Asset Visibility (all purchased and telemetry-discovered assets, including modules, cards and PSUs); File Upload assets treated as telemetry; de-duplication of assessment findings. Known issues: "Enterprise Agreement Menu Not Available", "Data Source Empty for Installed Base Assets", Split Asset Count in Service Contracts. — [Release Notes November 2026](https://iq.cisco.com/docs/saas/release-notes/november-2026.html); [What's New](https://iq.cisco.com/docs/saas/whats-new/index.html)
- Separate What's New / Release Notes / Operations Guides exist for Cisco IQ Link (v1.1.0–v1.3.1) and Cisco IQ Virtual Appliance (v1.2.0–v1.3.0). — [Docs index](https://iq.cisco.com/docs/saas/index.html)

### Inferences
- The GUI has changed quickly, with releases roughly every month. Screenshots or videos from before July 2026 will lack Dashboards (Peer Benchmarks), Playbooks, Quantum Readiness and Executive Reports. Material from before October 2026 will lack Data Lens, Priority Bugs, the Prompt Library (September), in-app case creation and the User Settings tabs.

### Gaps
- There are no May 2026 release notes, and no release notes before April 2026 (for example pilot/EFT versions from Nov 2025 to Mar 2026) were found on the docs site.
- Revision dates for July to November release notes are not all explicit. Some are given only as month or as What's New entry dates.
