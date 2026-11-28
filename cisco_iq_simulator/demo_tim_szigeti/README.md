# Cisco IQ demo extraction: Quantum readiness walkthrough (for the Cisco IQ Simulator)

**Source:** Cisco Live on-demand recording, demo segment by Tim Szigeti. The user cut it from about 58:00 to 1:01:00 of the session (file `ciscoliveDemoCIscoIQ_Tim.mp4`, 2:24 long, 640×360, with audio).
**Recorded:** the Windows taskbar clock reads 11/9/2026, 11:00–11:03 PM. The assessment results inside the app are dated **Apr 21, 2026**.
**Tenant:** a demo dataset. The serial number `SIMDEMONC62` and device names like `Device_48_0_1_61` show the numbers are seeded demo data, not a real customer.
**Method:** frames sampled every 2 s and on every scene change, then read visually. The audio was **not** transcribed because the speech-to-text model host is blocked by this environment's network policy. Narration is therefore not captured; all labels below are read from the screen.

Screenshots are in [`screenshots/`](screenshots/). Each one is cropped to the app viewport (browser chrome and taskbar removed) and upscaled 2× (1280×556). The login frame is excluded because it shows the presenter's email.

---

## 1. Demo structure (storyboard)

Clip time is time in the uploaded clip. Session time assumes the clip starts at 58:00 of the original recording.

| # | Clip time | ≈ Session time | Screen / action | URL path (iq.cisco.com) | Screenshot |
|---|---|---|---|---|---|
| 1 | 0:00–0:07 | 58:00 | Cisco ID profile page (`id.cisco.com/ui/v1.0/profile-ui`) redirects to Cisco IQ | — | — |
| 2 | 0:07–0:12 | 58:07 | **Log In** page: "Email address" field, **Log in** button, "Don't have a Cisco IQ account? Create account", "© 2026 Cisco Systems, Inc." | `/login/` | (excluded: shows email) |
| 3 | 0:12–0:15 | 58:12 | "Loading…" spinner | `/ui/` | — |
| 4 | 0:15–0:17 | 58:15 | **Launchpad** (Home): Welcome, Get Started, Resilient Infrastructure Playbook, Applications | `/ui/platform-home/overview` | 01 |
| 5 | 0:17–0:19 | 58:17 | Opens the **Home module switcher** menu and selects **Assessments** | same | 02 |
| 6 | 0:19–0:23 | 58:19 | **Assessments › Overview › Summary** tab (1,290 evaluated / 94 with rule failures) | `/ui/assessments/…` | 03 |
| 7 | 0:23–0:27 | 58:23 | Clicks **Findings by Asset**; skeleton loader, then table of 5,332 results; hovers a truncated Product ID (tooltip `WS-C2960X-48TD-L`) | `/ui/assessments/evaluated-assets` | 04 |
| 8 | 0:27–0:34 | 58:27 | Clicks an asset name, opening **Device_48_0_1_61 Evaluation Results** › **Summary** tab | `/ui/assessments/evaluated-assets/SIMDEMONC62/summary` | 05 |
| 9 | 0:34–0:35 | 58:34 | Opens **More ▾ › Quantum Readiness** | same | 05 |
| 10 | 0:35–0:45 | 58:35 | **Quantum Readiness** tab: 3-pillar summary, results summary (9 / 7 / 0 / 0), scrolls to **Results by rule** | `/ui/assessments/evaluated-assets/SIMDEMONC62/quantum-readiness` | 06a, 06, 07 |
| 11 | 0:45–1:24 | 58:45 | Narrates each pillar by highlighting text: Secure communication → "Quantum ready (with future software release)"; Secure platform → "Not quantum ready"; Crypto agility → "Quantum ready". Scrolls the rule list (7 failed rules visible) | same | 06, 07 |
| 12 | 1:24–1:28 | 59:24 | Back to **Overview**, clicks the **Quantum** tab | `/ui/assessments/dashboards/risk-overview` | — |
| 13 | 1:28–2:05 | 59:28 | Scrolls to **Quantum-safe readiness › Infrastructure summary** pie and hovers each slice: Hardware refresh required 75% → Software upgrade required 10% → Feature activation required 10% → Quantum safe 5% | same | 08, 09, 10 |
| 14 | 2:05–2:24 | 1:00:05 | Scrolls up to **Quantum-safe infrastructure › Quantum-Safe Migration Roadmap** and **Quantum-safe pillars**; points at the **CNSA 2.0** standard selector | same | 11 |

**Story in one line:** log in, go from Launchpad to Assessments, drill from the fleet to a single switch to see *why* it isn't quantum-safe (rule by rule), then zoom back out to the fleet-level quantum dashboard (remediation mix, migration roadmap to 2030, three pillars).

---

## 2. Global shell (every screen after login)

- **Theme:** dark navy/black background with a purple-blue radial gradient. Cards are translucent dark panels with rounded corners. The active nav item is a filled indigo/violet pill. Links are light blue.
- **Top bar (thin, full width):**
  - Left: `cisco IQ` logo.
  - Right: bell icon with a red count badge (`1`), help `?` icon, vertical divider, then user icon + **user name** over **account name** (`Cisco IQ External…`, truncated) + chevron (profile / account switcher).
  - No global search box and no AI icon in the header on this build. AI appears as the **Ask AI** button on the asset page.
- **Left rail (per module):**
  - At the top, a **module switcher** button: the module name plus `›`. Clicking it opens the **Home menu** popover (see 3.2).
  - Then the module's own nav items.
  - **Settings** sits at the bottom of the Assessments rail.
- **Right edge:** a vertical **Feedback** tab, fixed position, on every page.
- **Loading pattern:** full-page "Loading…" spinner after login. Within the app, **skeleton placeholders** (grey bars) appear while tables and pages load.

---

## 3. Screens

### 3.1 Launchpad (Home) — `01_launchpad_home.jpg`
Left rail: **Home ›** (switcher), **Launchpad** (active), **Dashboards** (with icon), **Cisco Support Tiers**.

Main column:
1. `Welcome, <User Name>`
2. **Get Started**: collapsible row with a chevron.
3. **✦ Resilient Infrastructure Playbook for the AI Era**: collapsible, subtitle "Follow each step to ensure your infrastructure is resilient to emerging threats."
4. **Applications** card: "Unlock personalized, proactive, and predictive insights to enhance decision-making and improve operational efficiency." It contains tiles:
   - **Assets** (cube icon)
   - **Support**: "Easily open, monitor, and resolve your Cisco support cases with intelligent insights and proactive recommendations to accelerate issue resolution."
   - Further tiles may sit below the fold.

### 3.2 Home menu (module switcher popover) — `02_home_menu_open.jpg`
Opens from the rail's top button and overlays the page.
- **Home** ✓ (current; highlighted pill)
- **Applications**
  - Assets
  - ⊘ (Not running) Support
  - Assessments
  - Automated Validation Framework
- **System**
  - ⊘ (Not running) System Settings

> Simulator note: modules can show a **"(Not running)"** state with a ⊘ icon. In this demo, Support and System Settings were not running. **Automated Validation Framework** is a module that does not appear in the public docs.

### 3.3 Assessments › Overview › Summary tab — `03_assessments_overview_summary_tab.jpg`
**Assessments left rail, in order:**
1. Assessments › (switcher)
2. Overview
3. Findings by Asset
4. divider
5. Security Advisories
6. Security Hardening
7. Configuration
8. Field Notices
9. Quantum-Safe Infrastructure
10. divider
11. Settings

Page title **Overview**, with tabs **Summary | Quantum | Core Network | +**. The `+` adds a custom dashboard tab.

Summary tab:
- **Assets** card with two KPI tiles: **1,290** Evaluated, **94** With rule failures.
- **Security assessments** section with two chart cards (side by side), each with a **View details** link:
  - "Security Advisories Rules With Failed Assets By Severity"
  - "Security Hardening Rules With Failed Assets By Severity"
  - These are severity bar charts; the axis starts at 10, and the bars render below the fold.

### 3.4 Findings by Asset — `04_findings_by_asset_table.jpg`
Title **Findings by Asset**.

Toolbar: 🔍 Search · **Product type ▾** · **Product family ▾** · **Filters** (funnel) · `5332 results` · **Export** (outlined button).

Columns, left to right (headers are truncated in the UI; ⚙ column settings at the far right):

| Column (as shown) | Meaning / sample |
|---|---|
| Name | link, truncated: `BGL14…`, `CP-ST…`, `Devic…` |
| Imp ⓘ or… (Importance) | `Critical` |
| Product ID | `WS-C2…` (hover tooltip shows the full `WS-C2960X-48TD-L`), `C9300-…`, `C9300L…`, `C9606R`, `CDB-8U` |
| Securi ty… (Security Advisories count) | 60, 20, 32, 21, 30, 9 |
| Securi ty… (Security Hardening count) | 19, 27, 23, 25 |
| Configura… | 59, 55, 58, 53, 57 |
| Field Noti… | 1–3 |
| **Secure communication readiness** | status chip: ✔ "Quantum ready", ✖ "Not quantum ready", ◐ "Quantum ready (with future software release)" |
| Secure e… (Secure platform readiness) | ✖ "Not q…" (truncated) |
| (more columns off-screen, likely Crypto agility readiness) | |

Clicking a **Name** opens the asset evaluation page.

> 5,332 rows vs 1,290 evaluated assets on the Overview: the table seems to list more than the evaluated set (perhaps all inventory rows). This isn't explained on screen. The simulator can mirror it or reconcile it.

### 3.5 Asset evaluation page › Summary tab — `05_asset_evaluation_summary_more_menu.jpg`
- Breadcrumb/back link: **← Findings By Asset**
- Title: **Device_48_0_1_61 Evaluation Results**; subtitle: `Catalyst 9300L 48p data ,4×10G Uplink, Base Switch`
- **Ask AI** button (outlined, top right)
- Tabs: **Summary | Security Advisories | Security Hardening | Configuration | Field Notices | More ▾**. The **More** dropdown contains **Quantum Readiness**.
- **Asset Info** card (with a **View full asset details** link):

| Field | Value |
|---|---|
| Product ID | C9300L-48T-4X |
| Product type | Switches |
| IP address | 48.0.1.61 |
| Serial number | SIMDEMONC62 |
| Software version | 16.12.2 |
| Location | SANTA CLARA,CA,USA |
| Support tier | `Signature` (pink outlined pill) |
| Last collection ⓘ | 6 hours ago |

- **Quantum-readiness summary**: the same three pillar cards as in 3.6, repeated on the Summary tab.

### 3.6 Asset evaluation page › Quantum Readiness tab — `06a_…`, `06_…`, `07_…`
**Quantum-readiness summary** has three cards:

| Pillar card | Status shown | Icon |
|---|---|---|
| Secure communication | Quantum ready (with future software release) | teal half-filled circle ◐ |
| Secure platform | Not quantum ready | red ✖ |
| Crypto agility | Quantum ready | blue ✔ |

**Results for Apr 21, 2026**

**Summary** `16 results`: four tiles:
- **9** Passed (blue ✔)
- **7** Did not pass (red ✖)
- **0** Inconclusive (yellow ⚠)
- **0** Not applicable (grey ⊘)

**Results by rule**
- Toolbar: 🔍 Search · **Severity ▾** · **Result ▾** · **Audit focus ▾** · **Filters** · `16 results` · **Export**
- Columns: **Rule ↕** · **Severity ↕** · **Result** · **Audit focus** · ⚙
- Rule names are links to the rule detail page.

Rules visible in the demo (the 7 that did not pass; the 9 passed rules are never scrolled into view):

| Rule | Severity | Result | Audit focus |
|---|---|---|---|
| Secure boot | Critical | Did not pass | Secure platform |
| Secure Storage | Critical | Did not pass | Secure platform |
| Management Plane: TLS | Critical | Did not pass | Secure communic… |
| Management Plane: TLS (Server) | Critical | Did not pass | Secure communic… |
| Control Plane: Device-to-Device Authentication | Critical | Did not pass | Secure communic… |
| Data Plane: Layer 2: MACsec/MACSec | Critical | Did not pass | Secure communic… |
| Data Plane: Layer 2: WiFi | Critical | Did not pass | Secure communic… |

Result chip: red pill "✖ Did not pass". Severity: red dot + "Critical".

### 3.7 Assessments › Overview › Quantum tab — `08`–`11`
URL `/ui/assessments/dashboards/risk-overview`. Top to bottom:

**A. Quantum-safe infrastructure › Quantum-Safe Migration Roadmap** (`11`)
- Standard selector, top right: 🇺🇸 **CNSA 2.0 ▾**
- Left half:
  - ⚠ **Only 65 of 1,290 total assets are quantum-safe.**
  - "Today, only 5% of your assets meet quantum-safe standards. By 2030, 95% will require action to become quantum-safe."
  - Progress bar (current fill ≈5%, violet) with tick marks **0% · 25% by Jan 2027 · 50% by Jan 2028 · 75% by Jan 2029 · 100% by Jan 2030**.
- Right half:
  - pill **◉ Quantum safety alert**
  - **Most networking assets detected are not quantum-safe.**
  - "Connect with your Cisco account team to plan hardware refreshes and begin your transition to quantum-safe security."

**B. Quantum-safe pillars:** three cards, each with `ready / total`, a two-colour bar (teal = Ready, red = Not ready) and a legend with counts.

| Card | Ready / total | Ready | Not ready |
|---|---|---|---|
| Secure communication | 425 / 1290 | 425 | 865 |
| Secure platforms | 322 / 1290 | 322 | 968 |
| Crypto agility | 469 / 1290 | 469 | 821 |

**C. Quantum-safe readiness › Infrastructure summary:** a pie chart with outside labels plus percentage chips. Hovering a slice shows a tooltip with a colour swatch, label and percentage.

| Slice | % | Colour |
|---|---|---|
| Hardware refresh required | 75% | blue→violet gradient |
| Software upgrade required | 10% | teal |
| Feature activation required | 10% | purple |
| Quantum safe | 5% | coral/red |

---

## 4. Functional requirements for the simulator (derived from the demo)

1. **Auth flow (mock):** Log In page (email → Log in) → "Loading…" → Launchpad.
2. **Module switcher:** popover with Applications (Assets, Support, Assessments, Automated Validation Framework) and System (System Settings). Each module supports a "(Not running)" state.
3. **Assessments module** with the left rail in section 3.3, and Overview tabs Summary / Quantum / Core Network / `+`.
4. **Findings by Asset** table: search, Product type and Product family filters, a generic Filters panel, result count, Export (CSV), column settings, truncated cells with hover tooltips, row link to the asset page.
5. **Asset evaluation page:** header, Ask AI button, tabs including More ▾ › Quantum Readiness, Asset Info card, and the three-pillar quantum summary.
6. **Quantum Readiness tab:** results date, four outcome tiles (Passed / Did not pass / Inconclusive / Not applicable), and a rule table with Search, Severity, Result and Audit focus filters, sorting on Rule and Severity, and Export. Rule names link to rule detail (not shown in the demo).
7. **Pillar status logic per asset:** three states, *Quantum ready*, *Quantum ready (with future software release)* and *Not quantum ready*. A pillar is Not quantum ready if any of its rules did not pass. Exception: the demo device failed five Communication rules yet still showed "Quantum ready (with future software release)". This suggests failures fixable by a future software release roll up to that state, while hardware-bound failures (Secure boot, Secure Storage) give *Not quantum ready*. This is an inference.
8. **Fleet Quantum dashboard:** a migration roadmap with a standard selector (CNSA 2.0 at minimum), the % quantum-safe, a milestone bar running to Jan 2030 and an alert panel; pillar cards with ready / not-ready counts; an infrastructure-summary pie with four remediation buckets and hover tooltips.
9. **Global UI:** notification bell with badge, help, profile/account menu, Feedback tab, skeleton loaders.

### Sample seed data (matches the demo numbers)
```json
{
  "tenant": {"user": "Demo User", "account": "Cisco IQ External Demo", "notifications": 1},
  "overview": {"evaluated": 1290, "withRuleFailures": 94, "findingsByAssetRows": 5332},
  "quantum": {
    "standard": "CNSA 2.0",
    "quantumSafeAssets": 65, "totalAssets": 1290,
    "milestones": [{"pct": 25, "by": "Jan 2027"}, {"pct": 50, "by": "Jan 2028"}, {"pct": 75, "by": "Jan 2029"}, {"pct": 100, "by": "Jan 2030"}],
    "pillars": {
      "secureCommunication": {"ready": 425, "notReady": 865},
      "securePlatforms": {"ready": 322, "notReady": 968},
      "cryptoAgility": {"ready": 469, "notReady": 821}
    },
    "infrastructureSummary": {
      "hardwareRefreshRequired": 75, "softwareUpgradeRequired": 10,
      "featureActivationRequired": 10, "quantumSafe": 5
    }
  },
  "asset": {
    "name": "Device_48_0_1_61",
    "description": "Catalyst 9300L 48p data ,4x10G Uplink, Base Switch",
    "productId": "C9300L-48T-4X", "productType": "Switches",
    "ip": "48.0.1.61", "serial": "SIMDEMONC62", "software": "16.12.2",
    "location": "SANTA CLARA,CA,USA", "supportTier": "Signature", "lastCollection": "6 hours ago",
    "quantumSummary": {
      "secureCommunication": "Quantum ready (with future software release)",
      "securePlatform": "Not quantum ready",
      "cryptoAgility": "Quantum ready"
    },
    "resultsDate": "2026-04-21",
    "counts": {"passed": 9, "didNotPass": 7, "inconclusive": 0, "notApplicable": 0},
    "failedRules": [
      {"rule": "Secure boot", "severity": "Critical", "auditFocus": "Secure platform"},
      {"rule": "Secure Storage", "severity": "Critical", "auditFocus": "Secure platform"},
      {"rule": "Management Plane: TLS", "severity": "Critical", "auditFocus": "Secure communication"},
      {"rule": "Management Plane: TLS (Server)", "severity": "Critical", "auditFocus": "Secure communication"},
      {"rule": "Control Plane: Device-to-Device Authentication", "severity": "Critical", "auditFocus": "Secure communication"},
      {"rule": "Data Plane: Layer 2: MACsec/MACSec", "severity": "Critical", "auditFocus": "Secure communication"},
      {"rule": "Data Plane: Layer 2: WiFi", "severity": "Critical", "auditFocus": "Secure communication"}
    ]
  }
}
```
"Audit focus" values are truncated to "Secure communic…" on screen; "Secure communication" is the assumed full text.

---

## 5. Differences from the docs-based research report

Compared with `reports/Cisco IQ GUI and PQC assessment.md`, which is based on the iq.cisco.com docs and their screenshots:

| Topic | Docs / earlier report | This demo (Nov 2026 recording) |
|---|---|---|
| Number of quantum rules | 8 (VA v1.3.0 screenshot) | **16 results** per asset, named by plane (Management / Control / Data Plane), plus Secure boot and Secure Storage |
| Rule severity | Secure Boot Critical, others High | All 7 visible failed rules **Critical** |
| Rule table column | "Category" | **"Audit focus"** |
| Rule page entry point | Quantum Readiness page › Rule Evaluations | Also per asset: **Findings by Asset › asset › More › Quantum Readiness** |
| Outcome buckets | "Feature activation" seen only in press | **"Feature activation required" is shown in the GUI pie.** "Configuration change" was still not seen |
| Pie buckets | Hardware refresh required / Not eligible / To be determined | Hardware refresh required / Software upgrade required / Feature activation required / Quantum safe |
| Migration target | progress bar "by Dec 31, 2030" | milestone bar **25% Jan 2027 → 100% Jan 2030** |
| Standard selector label | "CNSA 2.0 - NSA /CNSS" | 🇺🇸 "CNSA 2.0" |
| Overview layout | Overview page with quantum tiles | Overview has **tabs: Summary / Quantum / Core Network / +** |
| Assessments rail | also Software Release Conformance, Certificate Expiration | Not present in this tenant's rail |
| Home menu | Assets, Assessments, Support, System Settings | adds **Automated Validation Framework**; "(Not running)" module state |
| Pillar label | Secure platform / Quantum Safe Products | "Secure platform" (asset) and "Secure platforms" (fleet) |

The demo is the most recent visual evidence (November 2026). For the simulator, prefer it where it conflicts with the docs. Treat its numbers as demo data.

## 6. Gaps

- No audio transcript, so the presenter's narration (rationale, roadmap remarks) isn't captured. To add it, allow the speech-model download host (Hugging Face) in the environment, or provide a transcript.
- The 9 passed rules, the rule detail page, the Export output, Ask AI output, the Core Network tab and the Quantum-Safe Infrastructure rail page are not shown.
- Video resolution is 640×360. Small text was read from 2× upscales, so a few truncated labels ("Imp… or…", "Secure e…") are inferred.
