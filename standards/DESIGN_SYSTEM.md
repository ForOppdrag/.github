# Oppdrag Design System — ODS

Version 0.1.0 — proposed common design baseline, 2026-12-14. Product interfaces must preserve the identity of Oppdrag.tech while adapting layouts to their actual workflows. This document does not grant trademark rights or constitute an accessibility certification.

## 1. Brand source of truth
Use the original SVGs and palette from [Oppdrag brand assets](https://github.com/ForOppdrag/oppdrag-brand-assets). Keep proportions, colors and clear space intact. Use the transparent icon for small product marks, the official light/dark horizontal variants for suitable document or web headers. Do not redraw the logo, imply a third-party endorsement, or add unapproved taglines to the brand asset. The brand assets retain their separate license.

| Token | Value | Role |
|---|---|---|
| Night | #0A111F | Navigation, dark canvas |
| Navy | #121821 | Dark panels |
| Ink | #1B232F | Text on light surfaces, outlines |
| Copper | #C16A3E | Brand accent, rules and non-text decorations |
| Ivory | #F2ECE0 | Light canvas, dark-theme text |
| Sand | #CDB592 | Secondary dark-theme labels |
| Cyan | #36C5D0 | Dark-theme focus, analytical emphasis |
| Green | #45B97C | Success indicator where contrast is sufficient |

## 2. Two product profiles
- **Professional workspace (default for new long-form operational applications):** Night navigation, Ivory workspace, warm off-white cards (#FFFDF8), Ink outlines and restrained hard-edged shadows. Copper accents, accessible darker copper (#A4502A) with light button text, #9A4A23 for copper text on light surfaces, #0F7680 for focus on light backgrounds. Dark navigation uses visible Cyan focus.
- **Open-source calculators:** the established Night/Navy/Ink theme with Ivory text and Copper/Cyan accents. Do not force migration of working applications merely to unify layouts.
- A product may document a justified variant. Avoid introducing a conflicting palette or decorative gradients merely to distinguish it.

## 3. Typography and components
Professional workspace: Oswald for product titles, Geist Sans for UI/body, Geist Mono for IDs and numerical references. Existing calculator profile may retain Instrument Sans. Bundle approved font resources locally when licensed and available; include license notices and system fallbacks. No runtime font CDN for confidential or offline applications.

Provide consistent navigation, headings, cards, buttons, forms, data tables, status messages, empty/loading/error states and chart legends. Use semantic color tokens; do not convey status by color alone. Prefer clear text labels, visible focus, consistent spacing and responsive layouts. Preserve user input and workflow when restyling.

## 4. Reports and charts
Use the same identity in printable reports and presentation templates: readable light paper, Ink text, restrained Copper accents, original authorized logo, clear units, sources, version and status. Print views omit application controls; avoid clipped content or reliance on background printing. Quantitative charts require units, accessible labels and clear uncertainty where relevant. Draft, synthetic and unvalidated results must be labeled.

## 5. Acceptance checklist
Before official delivery:
- [ ] Verify palette and original mark against the brand repository; record source revision.
- [ ] Check contrast against the applicable WCAG 2.2 AA criteria (including normal text 4.5:1, large text 3:1 and relevant non-text controls 3:1). Test actual foreground/background pairs, not token names.
- [ ] Check keyboard access, focus, form labels and errors, responsive layouts, reduced motion and zoom/reflow.
- [ ] Inspect desktop/mobile screenshots and print/export output using synthetic data.
- [ ] Run functional regression tests; check no unexpected network calls for local/offline profiles.
- [ ] Record deviations, review status, exact candidate and evidence; apply the [OSRS](../RELEASE_STANDARD.md) independently. This checklist is not proof of full accessibility conformance.

## 6. Governance
Each product records its chosen profile, tokens, asset references and justified deviations in its design documentation. Version shared guidance, review meaningful changes and preserve compatibility. Do not commit client data, private implementation details, or restricted assets to public repositories. Initial adoption is documentation-first; no compulsory mass redesign or new CI jobs are introduced by this proposal.

Public examples: [AI maturity](https://github.com/ForOppdrag/oppdrag-ai-maturity), [LLM calculator](https://github.com/ForOppdrag/oppdrag-llm-calculator).
