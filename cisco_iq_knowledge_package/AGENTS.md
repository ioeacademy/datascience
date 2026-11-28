# AGENTS.md: how to use this package

This package specifies the **latest Cisco IQ** (iq.cisco.com, as of 2026-11-28) so that a simulator can be built **identical** to it.

## Rules for agents
1. **Spec = latest version.**
   - GUI appearance and labels come from the Nov 2026 Cisco Live demo (`[Demo Nov-2026]`).
   - Capabilities come from the Nov 2026 release notes.
   - Where no Nov 2026 visual exists, the guide gives the Oct 2026 "last documented" state.
   - Items marked **Superseded** are history. Do not implement them.
2. **Do not add features.** Implement only what the guide and `data/` describe. Anything listed under gaps (guide §9) is unknown. Leave it unimplemented or ask a human; do not invent it.
3. **Use exact labels.** Copy UI text verbatim from the guide and the screenshots, including capitalisation and truncation behaviour.
4. **Respect evidence tags.**
   - `[Demo Nov-2026]`, `[Docs screenshot]` and `[VA screenshot]` are observed.
   - `[Docs text]` and `[Video transcript]` are described.
   - `[Secondary]` is third-party.
   - `[Inferred]` is not confirmed. Prefer observed over described over inferred.
5. **Use stable IDs.** Screen IDs (`scr-…`) and rule IDs (`qr-…`) are the join keys across all files.

## Where to look
| Need | File |
|---|---|
| Full narrative spec (shell, every screen, Quantum Readiness, contradictions, gaps) | `01_Cisco_IQ_GUI_and_Functionality_Guide.md` (HTML/PDF copies in `exports/`) |
| Navigation tree (modules → left rail → tabs → views, URL paths) | `data/navigation_map.json` |
| One row per screen: elements, actions, screenshots, evidence | `data/screen_inventory.csv` |
| Quantum Readiness rule catalog | `data/pqc_rules_catalog.csv` |
| Data values seen in the product (plus disclosed `_synthetic` fillers) | `data/simulator_seed_data.json` |
| Terminology | `data/glossary.md` |
| Visual reference | `screenshots/cisco_live_demo/` (Nov 2026, latest), `screenshots/official_docs_saas/` (Oct 2026), `screenshots/official_docs_virtual_appliance/` (VA v1.3.0) |
| Raw research and citations | `sources/` |
| Every file with size, checksum and description | `MANIFEST.json` |

## Suggested reading order
1. `00_README.md`
2. Guide §3 (global shell and navigation tree)
3. Guide §4 for the screens you are building, cross-checked with `data/screen_inventory.csv` and the screenshots
4. Guide §6 and `data/pqc_rules_catalog.csv` for Quantum Readiness
5. Guide §8 (contradictions) and §9 (gaps) before finalising anything
