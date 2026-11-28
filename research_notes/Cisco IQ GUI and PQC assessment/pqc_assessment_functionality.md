# Cisco IQ Post-Quantum (Quantum Ready / Quantum Safe Infrastructure) Assessment: Functionality

Research date: 2026-11-28. Method note: in this session, WebFetch could reach only blogs.cisco.com. iq.cisco.com returned HTTP 403, and the network could not resolve community.cisco.com, newsroom.cisco.com, fierce-network.com or wwt.com. Many findings below therefore come from search-engine summaries of the cited pages, not from full-page reads. Quoted wording that comes from those summaries is marked "(per search snippet)". The report writer should treat these as reliable pointers, not verified verbatim quotes. The only page read in full was the Cisco blog of 2026-06-02.

## 1. Official name, introduction date, availability status, entitlement

### Takeaway
Cisco previewed the feature at Cisco Live in June 2026 as the "Quantum Ready Assessment(s)". It shipped in the Cisco IQ SaaS July 2026 release, inside the **Assessments** module. Cisco IQ docs now call it the "**Quantum Safe Infrastructure Assessment**", and trade press calls the GA offer "Quantum Safe Infrastructure". The name in Cisco IQ Virtual Appliance v1.3.0 is "Quantum Readiness Assessment". Some sources treat it as GA. One sub-feature, the device CBOM, was labeled beta. No source found states a license tier or entitlement requirement.

### Cited Findings
- Cisco blog "Cisco IQ: Scaling Secure Resilience" (2026-06-02, Bhaskar Jayakrishnan, SVP Engineering, Cisco CX) introduces the "Quantum Ready Assessment". It says the assessment "evaluates secure communications and secure platforms to determine crypto-agility" at the device and infrastructure level, and that Cisco IQ generates "a practical roadmap of recommended actions" to help customers prepare for "Harvest Now, Decrypt Later" threats. The blog does not clearly tie a July 2026 date to this assessment. — [Cisco Blogs, 2026-06-02](https://blogs.cisco.com/customerexperience/cisco-iq-scaling-secure-resilience)
- Cisco's June 2026 Cisco Live press release, "Cisco Unveils Agentic Platform for Operating and Defending Critical IT Infrastructure", announced the Quantum Ready Assessments with "global availability planned for July 2026" (per search snippet). — [Cisco Newsroom, June 2026](https://newsroom.cisco.com/c/r/newsroom/en/us/a/y2026/m06/cisco-unveils-agentic-platform-for-operating-and-defending-critical-it-infrastructure.html); [Cisco Investor Relations copy](https://investor.cisco.com/news/news-details/2026/Cisco-Unveils-Agentic-Platform-for-Operating-and-Defending-Critical-IT-Infrastructure/default.aspx)
- The Cisco IQ SaaS July 2026 release notes say that "the Assessments module now checks your environment against emerging post-quantum cryptography standards to identify vulnerabilities to quantum-enabled threats" (per search snippet). The docs use the name "Quantum Safe Infrastructure Assessment". — [Cisco IQ Docs, July 2026 release notes](https://iq.cisco.com/docs/saas/release-notes/july-2026.html); [Cisco.com copy of the July 2026 release notes](https://www.cisco.com/c/en/us/support/docs/cx/cisco-iq/release-notes/cx226191-cisco-iq-release-notes-july-2026.html)
- A Cisco Community video post, "Cisco IQ July 2026 Release – Assessments Module", describes the new assessment as helping organizations "evaluate and mitigate post-quantum cryptographic risks across supported platforms" (per search snippet). — [Cisco Community, July 2026](https://community.cisco.com/t5/services-videos/cisco-iq-july-2026-release-assessments-module/ba-p/5573725)
- The Cisco IQ Virtual Appliance v1.3.0 release notes list a "Quantum Readiness Assessment", and the search snippet dated that release to October 2026. — [Cisco IQ VA Release Notes v1.3.0](https://iq.cisco.com/docs/virtual-appliance/release-notes/release-notes-v1.3.0.html)
- Fierce Network ("Cisco rides 'Mythos effect'…", about Aug/Sep 2026) reports that Cisco shipped "Quantum Safe Infrastructure", previewed at Cisco Live in June as the Quantum Ready Assessments, to general availability alongside Resilient Infrastructure Services (per search snippet). The same outlet reports that the Cisco IQ platform itself reached GA on April 24, 2026. — [Fierce Network](https://www.fierce-network.com/cloud/cisco-rides-mythos-effect-ai-threats-age-out-old-gear)
- A Cisco partner blog adds a "Quantum Safe assessment" to Cisco IQ's Resilient Infrastructure capabilities, delivered by partners alongside Cisco Partner Support – Standard (per search snippet). — [Cisco Blogs: The New Partner Operating Model](https://blogs.cisco.com/customerexperience/the-new-partner-operating-model-turning-intelligence-into-action-with-cisco-iq)
- The July 2026 release notes list the device CBOM (cryptographic bill of materials) as beta. The Getting Started Guide describes CBOM visibility as a current feature (per search snippet). — [Cisco IQ July 2026 release notes](https://iq.cisco.com/docs/saas/release-notes/july-2026.html); [Cisco IQ Getting Started Guide](https://iq.cisco.com/docs/saas/saas-getting-started.html)
- Cisco IQ as a whole launched in November 2025 as the "unified AI-powered experience that connects the entire customer journey". — [Cisco Newsroom, Nov 2025](https://newsroom.cisco.com/c/r/newsroom/en/us/a/y2025/m11/cisco-launches-cisco-iq-the-unified-ai-powered-experience-that-connects-the-entire-customer-journey.html)

### Inferences
- The naming has shifted over time: "Quantum Ready Assessment" (launch marketing, June 2026), then "Quantum Safe Infrastructure Assessment" (SaaS docs), "Quantum Safe Infrastructure" (GA offer name in press) and "Quantum Readiness Assessment" (VA v1.3.0). All appear to refer to the same capability.
- The feature appears to have shipped first in the SaaS edition (July 2026). It reached the on-prem/air-gapped Virtual Appliance later, in v1.3.0 (around October 2026).
- The press release and partner blog link the feature to Resilient Infrastructure Services. It may therefore be packaged with Cisco CX services or support tiers rather than with basic Cisco IQ access, but this is unconfirmed.

### Gaps
- No source found states a license, support-tier or entitlement requirement, for example whether Cisco Partner Support – Standard or a Resilient Infrastructure Services contract is needed.
- Fierce gives an exact GA date for "Quantum Safe Infrastructure", but no Cisco primary source confirming it was found.

## 2. Data collected, collection method, device coverage

### Takeaway
The assessment runs on telemetry that Cisco IQ already collects through its connectors. It covers IOS XE (excluding ASR 1000 and ISR 4000), IOS XR, NX-OS, ACI, Secure Firewall Threat Defense (FTD) and Secure Firewall ASA, and Cisco expanded platform coverage in August 2026. No source mentions Meraki coverage. The exact show commands and data fields used are not documented in anything found.

### Cited Findings
- July 2026 coverage list: "IOS-XE (excluding ASR 1000 and ISR 4000), IOS-XR, NX-OS, ACI, Cisco Secure Firewall Threat Defense (FTD), and Cisco Secure Firewall Adaptive Security Appliance (ASA)" (per search snippet). — [Cisco IQ July 2026 release notes](https://iq.cisco.com/docs/saas/release-notes/july-2026.html); [Cisco IQ VA v1.3.0 release notes](https://iq.cisco.com/docs/virtual-appliance/release-notes/release-notes-v1.3.0.html)
- The August 2026 release notes add more supported platforms for the Quantum Safe Infrastructure assessment. The snippet did not list them. — [Cisco IQ August 2026 release notes](https://iq.cisco.com/docs/saas/release-notes/august-2026.html); [Cisco.com copy](https://www.cisco.com/c/en/us/support/docs/cx/cisco-iq/release-notes/cx226291-cisco-iq-release-notes-august-2026.html)
- Per the snippets, the assessment metadata includes "supported software types, support tiers, and data sources". An August fix corrected that metadata. The docs separate two concepts. **Telemetry** means Cisco IQ can assess an asset. **Automation enablement** means Cisco IQ can act on it through Cisco IQ Link or Virtual Appliance connectivity. — [Cisco IQ What's New (SaaS)](https://iq.cisco.com/docs/saas/whats-new/index.html); [Cisco IQ August 2026 release notes](https://iq.cisco.com/docs/saas/release-notes/august-2026.html)
- Cisco IQ Virtual Appliance general collection model: the VA's "Cisco IQ Connector" collects telemetry from direct device connections and from devices managed by Cisco Catalyst Center. It reaches Catalyst Center by API only, with no SNMP polling of devices that Catalyst Center manages. — [Cisco IQ VA Operations Guide v1.2.0](https://www.cisco.com/c/en/us/support/docs/cx/cisco-iq-virtual-appliance/cx226187-cisco-iq-virtual-appliance-operations.html); [Cisco IQ FAQ](https://iq.cisco.com/docs/faq.html)
- The same VA Operations Guide says to wait 5–10 minutes after adding entitlements before starting device telemetry collection. — [Cisco IQ VA Operations Guide v1.2.0](https://www.cisco.com/c/en/us/support/docs/cx/cisco-iq-virtual-appliance/cx226187-cisco-iq-virtual-appliance-operations.html)
- The Cisco IQ FAQ says that, for the related Security Hardening capability, evaluations happen during telemetry processing and there is no on-demand "run assessment" button in the UI (per search snippet). It is not confirmed whether the same applies to the quantum assessment. — [Cisco IQ FAQ (PDF)](https://www.cisco.com/c/en/us/support/docs/cx/cisco-iq/faq/cx225779-cisco-iq-frequently-asked-questions.pdf)

### Inferences
- The assessment probably uses the same inventory, software-version, hardware-PID and configuration telemetry that feeds other Cisco IQ assessments, such as Security Hardening and software recommendations. This would explain how it reports software versions, Secure Boot status and configuration-change needs. This is inferred, not documented.
- Meraki, Catalyst Center-only or SD-WAN Manager-specific coverage is not listed. Absence from the list suggests Meraki was not covered at launch.

### Gaps
- The exact data elements are not documented in the sources found: show commands, running-config parsing, certificate inventory, crypto library or SBOM data.
- The platforms added in August 2026 are not listed in the snippets.
- No source documents how the CBOM is generated.

## 3. What the assessment evaluates

### Takeaway
Cisco IQ scores assets on three quantum-safe criteria or pillars: **Secure (Quantum Safe) Communications**, **Secure Platform / Quantum Safe Products**, and **Crypto Agility**. It benchmarks them against a selectable regulatory standard, with CNSA 2.0 named explicitly. It also checks platform security features (trust anchor, Secure Boot, secure storage), whether the running software supports quantum-safe protocols, and whether control-, management- and data-plane traffic uses quantum-safe encryption. No source found lists the specific algorithm and protocol checks it performs, such as ML-KEM in IKEv2, SSH or TLS, or flagging RSA/DH groups.

### Cited Findings
- Cisco IQ FAQ: the assessment "evaluates against three (3) critical quantum safe criteria — secure communications, secure platform, and crypto agility. It provides full landscape clarity of which assets are safe, need updates or refresh", benchmarked against "regulatory requirements such as CNSA v2.0" (per search snippet). — [Cisco IQ FAQ](https://iq.cisco.com/docs/faq.html); [Cisco IQ FAQ (PDF)](https://www.cisco.com/c/en/us/support/docs/cx/cisco-iq/faq/cx225779-cisco-iq-frequently-asked-questions.pdf)
- The Getting Started Guide and What's New describe three pillars named **Quantum Safe Products, Quantum Safe Communications, and Crypto Agility**. They also describe a **Quantum Safe Migration Timeline**, "deep insights with recommendations" and device **CBOM** visibility (per search snippet). — [Cisco IQ Getting Started Guide](https://iq.cisco.com/docs/saas/saas-getting-started.html); [Cisco IQ What's New](https://iq.cisco.com/docs/saas/whats-new/index.html)
- Launch coverage defines secure communications as "whether traffic — control plane, management plane and data plane — uses encryption protocols safe against quantum decryption" (per search snippet). — [Fierce Network, June 2026](https://www.fierce-network.com/cloud/cisco-iq-takes-aim-aging-infrastructure-and-quantum-risk)
- Fierce: "Cisco IQ's Quantum Ready Assessment lets organizations select the applicable standard", so multinational organizations can plan against each geography's compliance requirements (per search snippet). — [Fierce Network, June 2026](https://www.fierce-network.com/cloud/cisco-iq-takes-aim-aging-infrastructure-and-quantum-risk)
- Cisco's Quantum-Ready Migration Guide (Design Zone CVD) says Cisco IQ analyzes "platform-level features—such as trust anchors, secure boot, and secure storage—alongside the cryptographic agility and communication protocols" (per search snippet). — [Cisco Design Zone: Quantum-Ready Migration Guide](https://www.cisco.com/c/en/us/td/docs/solutions/CVD/Campus/Quantum-Ready-Migration-Guide.html)
- The July 2026 release notes say the assessment also identifies devices running software versions Cisco does not recommend and gives a recommended version (per search snippet). — [Cisco IQ July 2026 release notes](https://iq.cisco.com/docs/saas/release-notes/july-2026.html)
- Per the August 2026 release notes, devices failing **Secure Boot** already produced a hardware refresh recommendation. — [Cisco IQ August 2026 release notes (cisco.com)](https://www.cisco.com/c/en/us/support/docs/cx/cisco-iq/release-notes/cx226291-cisco-iq-release-notes-august-2026.html)
- A Cisco blog says the platform "identifies quantum-susceptible algorithms" and supports "a phased transition plan mapping your path to crypto agility" (per search snippet). — [Cisco Blogs: From Vision to Reality: Intelligence in Action with Cisco IQ](https://blogs.cisco.com/customerexperience/from-vision-to-reality-intelligence-in-action-with-cisco-iq)
- The sources disagree on structure. The FAQ also describes three pillars named Exposure Assessment, Infrastructure Modernization and Defense Resiliency, but the press release attaches those to Resilient Infrastructure Services, not to the quantum assessment (per search snippet). — [Cisco IQ FAQ (PDF)](https://www.cisco.com/c/en/us/support/docs/cx/cisco-iq/faq/cx225779-cisco-iq-frequently-asked-questions.pdf); [Cisco Newsroom, June 2026](https://newsroom.cisco.com/c/r/newsroom/en/us/a/y2026/m06/cisco-unveils-agentic-platform-for-operating-and-defending-critical-it-infrastructure.html)

### Inferences
- The "Secure Platform / Quantum Safe Products" pillar likely assesses hardware: trust anchor, Secure Boot, secure storage and whether the platform can run PQC. The "Secure Communications" pillar likely checks per-protocol support and configuration across control, management and data planes. "Crypto Agility" likely checks whether software and hardware can be upgraded to new algorithms. This mapping is inferred from the pillar names and from the Migration Guide wording.
- "Quantum safe communication capability … per communication protocol" (Section 4) implies results broken out per protocol, likely IPsec/IKEv2, SSH, TLS/HTTPS and MACsec, but the protocol list is not confirmed.

### Gaps
- No source lists the specific algorithms checked (RSA, ECDH, DH groups, SHA-1, 3DES, ML-KEM, ML-DSA), the protocols checked (hybrid IKEv2 per RFC 9370, RFC 8784 PPK, SKIP, TLS 1.3 hybrid, SSH PQC, MACsec), or the exact CNSA 2.0 rules applied.
- The standards available besides CNSA 2.0 are unknown, for example NIST IR 8547, EU or UK NCSC timelines.
- The sources do not settle whether the assessment inspects running-config usage of vulnerable algorithms or only capability (hardware and software support).

## 4. Scoring, categorization and recommendations

### Takeaway
Each device is mapped to a remediation outcome: **needs hardware refresh, needs software update, needs configuration change, or needs feature activation**, or else it is quantum safe. The FAQ summarizes this as assets that are "safe, need updates or refresh". Recommendations include a recommended software version and, since August 2026, a named replacement platform for hardware that can never support quantum-safe communication. The output is framed as a prioritized roadmap with a migration timeline.

### Cited Findings
- "The assessment maps each device to one of four outcomes: needs hardware refresh, needs software update, needs configuration change or needs feature activation" (per search snippet). — [Fierce Network, June 2026](https://www.fierce-network.com/cloud/cisco-iq-takes-aim-aging-infrastructure-and-quantum-risk)
- The FAQ describes "full landscape clarity of which assets are safe, need updates or refresh" (per search snippet). — [Cisco IQ FAQ](https://iq.cisco.com/docs/faq.html)
- August 2026: devices whose quantum-safe communication capability is "Not Supported", meaning the hardware can never support quantum resistance for that communication protocol, now get a hardware refresh recommendation that names a replacement platform. Before this, the refresh recommendation applied only to Secure Boot failures (per search snippet). — [Cisco IQ August 2026 release notes](https://iq.cisco.com/docs/saas/release-notes/august-2026.html); [cisco.com copy](https://www.cisco.com/c/en/us/support/docs/cx/cisco-iq/release-notes/cx226291-cisco-iq-release-notes-august-2026.html)
- August 2026 fix: some results earlier showed "inconsistent or indeterminate rule status" instead of a clear recommendation, which implies a per-rule status model (per search snippet). — [Cisco IQ August 2026 release notes](https://iq.cisco.com/docs/saas/release-notes/august-2026.html)
- July 2026: the assessment recommends a software version for devices running versions Cisco does not recommend (per search snippet). — [Cisco IQ July 2026 release notes](https://iq.cisco.com/docs/saas/release-notes/july-2026.html)
- The output is "a practical roadmap of recommended actions" so customers can "focus where they matter most". — [Cisco Blogs, 2026-06-02](https://blogs.cisco.com/customerexperience/cisco-iq-scaling-secure-resilience)
- The press release says the assessments identify "the assets most exposed to 'harvest now, decrypt later' attacks — and where to start" (per search snippet). — [Cisco Investor Relations, June 2026](https://investor.cisco.com/news/news-details/2026/Cisco-Unveils-Agentic-Platform-for-Operating-and-Defending-Critical-IT-Infrastructure/default.aspx)
- The Cisco Design Zone Quantum-Ready Migration Guide treats Cisco IQ as the discovery and assessment starting point for finding "quantum-vulnerable hotspots", followed by migration to Cisco 8000 Series Secure Routers (G2) through paths such as "Hot Swap". A related SRv6 CVD uses a three-phase framework: readiness audit with Cisco IQ, then in-place hybrid, then enforced PQC (per search snippet). — [Cisco Design Zone: Quantum-Ready Migration Guide](https://www.cisco.com/c/en/us/td/docs/solutions/CVD/Campus/Quantum-Ready-Migration-Guide.html); [Cisco Design Zone: Building Quantum-Resilient Mission-Critical Networks with SRv6](https://www.cisco.com/c/en/us/td/docs/solutions/CVD/Campus/Building_Quantum-Resilient_Mission-Critical_Networks_with_SRv6.html)

### Inferences
- The likely triggers for each category are as follows (inferred, not documented). Hardware refresh: Secure Boot or trust anchor failure, or protocol capability "Not Supported". Software update: the hardware is capable but the release lacks PQC. Configuration change: the release is capable but configured with classical-only algorithms. Feature activation: the capability exists but is not enabled or licensed.
- No numeric score or risk rating is documented. Results appear to be categorical, per rule and per device.

### Gaps
- No source documents numeric scores, risk severities, or how assets are prioritized (for example by data sensitivity or exposure).
- No source shows example configuration-change recommendations, such as specific CLI.

## 5. GUI flow, AI assistant and export

### Takeaway
In the GUI, the feature is part of Cisco IQ's **Assessments** module, alongside assessments such as Security Hardening. Documented views include the three pillars, a Quantum Safe Migration Timeline, insights with recommendations, a device-level CBOM (beta) and per-device recommendations. No source found documents detailed navigation steps, filters, chart types or PDF/CSV export for this assessment, and none documents quantum-specific prompts for the AI Assistant.

### Cited Findings
- The assessment lives in the Assessments module of Cisco IQ. — [Cisco IQ July 2026 release notes](https://iq.cisco.com/docs/saas/release-notes/july-2026.html); [Cisco Community: July 2026 Release – Assessments Module](https://community.cisco.com/t5/services-videos/cisco-iq-july-2026-release-assessments-module/ba-p/5573725)
- Documented UI elements are the three pillar views, a Quantum Safe Migration Timeline, "deep insights with recommendations" and device CBOM (per search snippet). — [Cisco IQ Getting Started Guide](https://iq.cisco.com/docs/saas/saas-getting-started.html)
- Per the FAQ, custom compliance rules are on the roadmap but not yet available (per search snippet; context is assessments generally). — [Cisco IQ FAQ (PDF)](https://www.cisco.com/c/en/us/support/docs/cx/cisco-iq/faq/cx225779-cisco-iq-frequently-asked-questions.pdf)
- Known AI Assistant issue in August 2026: the assistant "does not respond to prompts asking for an exportable list of devices affected by a vulnerability", may run indefinitely, and has no workaround. This concerns vulnerability lists, not quantum results specifically (per search snippet). — [Cisco IQ August 2026 release notes](https://www.cisco.com/c/en/us/support/docs/cx/cisco-iq/release-notes/cx226291-cisco-iq-release-notes-august-2026.html)
- A Cisco blog says the Cisco IQ AI Assistant can generate visuals such as topology maps and timelines (per search snippet). — [Cisco Blogs: From Vision to Reality](https://blogs.cisco.com/customerexperience/from-vision-to-reality-intelligence-in-action-with-cisco-iq)
- A Cisco demo video covers the Cisco IQ July 2026 homepage update. Its content was not retrieved. — [Cisco: Cisco IQ July 2026 Homepage Update (video)](https://www.cisco.com/c/en/us/customer-success/video/demo/cisco-iq-july-2026-homepage-update.html)

### Inferences
- The likely user path is Cisco IQ, then Assessments, then Quantum Safe Infrastructure, then standard selection, then pillar or summary views, then device list, then device detail with recommendations and CBOM. This is a reasonable reconstruction but not documented step by step in any source retrieved.
- Assessment results may refresh with telemetry processing rather than through an on-demand run, by analogy with Security Hardening, but this is unconfirmed.

### Gaps
- No source found covers navigation labels, filters, chart types, drill-down layout, PDF/CSV export or report generation for the quantum assessment.
- No source found documents natural-language AI Assistant queries about quantum readiness.
- The Cisco Community "July 2026 Release – Assessments Module" video and the July homepage demo likely show the GUI but could not be accessed (host blocked in this session).

## 6. Relationship to Cisco's broader quantum-safe strategy and standards

### Takeaway
The Cisco IQ assessment is the "discover and assess" front end of Cisco's quantum-safe migration story. Cisco Validated Designs position Cisco IQ as the first step before migrating to PQC-capable platforms such as the Cisco 8000 Series Secure Routers (G2), and Cisco benchmarks the assessment against CNSA 2.0. Product-level PQC features (ML-KEM in IKEv2, and so on) are separate platform capabilities and are not part of the assessment itself.

### Cited Findings
- The assessment is benchmarked against regulatory requirements "such as CNSA v2.0" (per search snippet). — [Cisco IQ FAQ](https://iq.cisco.com/docs/faq.html)
- NSA CNSA 2.0 FAQ: NSS is "only considered compliant and quantum resistant when using CNSA 2.0" algorithms. — [NSA CNSA 2.0 FAQ (PDF)](https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0__FAQ_v2.2.PDF)
- CNSA 2.0 algorithm selections are ML-KEM-1024 for key establishment and ML-DSA-87 for signatures, with VPN support targeted by 2026 and exclusive use by 2030 (third-party summary). — [PostQuantum.com CNSA 2.0 guide](https://postquantum.com/cnsa-2-0/complete-guide/)
- Cisco blog series "Safeguard Your WAN from Quantum Threats, Part 2: The CNSA 2.0 Blueprint" covers the platform side of CNSA 2.0 for WAN. Its content was not retrieved. — [Cisco Blogs](https://blogs.cisco.com/networking/safeguard-your-wan-from-quantum-threats-part-2-the-cnsa-2-0-blueprint)
- The Quantum-Ready Migration Guide covers moving legacy SD-Routing-managed IOS XE WAN (and SD-WAN) to Cisco 8000 Series Secure Routers (G2), with Cisco IQ as the starting assessment (per search snippet). — [Cisco Design Zone: Quantum-Ready Migration Guide](https://www.cisco.com/c/en/us/td/docs/solutions/CVD/Campus/Quantum-Ready-Migration-Guide.html)
- General PQC protocol context from the companion webinar knowledge base, which is not Cisco IQ-specific: RFC 8784 post-quantum preshared keys (PPK) mix an out-of-band key into IKEv2 key derivation. PPK needs no new algorithms and so works on equipment lacking ML-KEM, which makes it "a practical bridge while ML-KEM support rolls out". — PQC_Knowledge_Base [ikev2-pqc § RFC 8784: post-quantum preshared keys (PPK)]
- The same knowledge base says harvest-now-decrypt-later is the reason to prioritize key exchange over signatures. — PQC_Knowledge_Base [slide 1 § Speaker notes]

### Inferences
- The "needs feature activation" and "needs configuration change" outcomes plausibly map to enabling platform PQC features such as hybrid ML-KEM IKEv2 or PPK on capable IOS XE releases. No source confirms which features Cisco IQ recommends.

### Gaps
- This session did not access Cisco Trust Center PQC pages, Cisco Quantum Labs material, or Cisco Live 2026 session PDFs (BRK/LTR) on the Cisco IQ PQC assessment. WWT's "Cisco Got Serious About PQC at Cisco Live 2026" summary and HyperFRAME Research's analysis were also blocked. — [WWT](https://www.wwt.com/blog/cisco-got-serious-about-pqc-at-cisco-live-2026); [HyperFRAME Research, 2026-06-10](https://hyperframeresearch.com/2026/06/10/cisco-live-2026-cisco-iq-driving-autonomous-resilience-and-quantum-age-defense-through-unified-infrastructure-intelligence/)
- To close the gaps above, a follow-up with access to community.cisco.com, newsroom.cisco.com, www.cisco.com and fierce-network.com should fetch: the July and August 2026 release notes (full text), the Cisco IQ FAQ PDF, the Getting Started Guide, the Assessments module video, and the Quantum-Ready Migration Guide.
