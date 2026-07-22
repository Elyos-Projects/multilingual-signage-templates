# TASKS — multilingual-signage-templates

> Status: Draft · Version: 0.1.0 · Last updated: 2026-06-28 · Owner: TBD (maintainer) · Lane: donated

Backlog for the `multilingual-signage-templates` good-deed project. Read alongside `PLAN.md` (same directory).

## How these tasks map to Hee-Lee Oss

Every task here becomes a **Task JSON** validated by `packages/schema/src/schemas.ts`. Field mapping:

- `id` — stable, e.g. `multilingual-signage-templates-design-001` (the table's ID column).
- `title` — the task title.
- `project` — `"multilingual-signage-templates"` for all tasks.
- `type` — one of `code | research | writing | data | design-spec | maintenance` (see each task).
- `lane` — `"donated"` for all tasks (the human runs their own agent; CLI preps workspace + PR).
  No `funded` tasks in this backlog, so `fundedBudgetUsd` is not required.
- `priority` — `high | medium | low`.
- `domain` — array, e.g. `["accessibility","language","health","education"]`.
- `riskTier` — `low | medium | high`. **Translated** content is `medium` (native-review needed);
  **legal-rights / medical-instruction** signage is `high` (credentialed-expert sign-off required).
- `urgent` — boolean (default `false`; nothing here is time-critical).
- `deliverable` — `pr | dataset | document | translation`. Style guide / usage docs → `document`;
  schema / catalogs / metrics → `dataset`; translated catalogs → `translation`; code/templates/render
  output committed via PR → `pr`.
- `tokenEstimate` — `small | medium | large` (the table's Size column).
- `status` — `open | in-progress | review | delivered | done` (all start `open`).
- `context`, `objective`, `acceptanceCriteria[]`, `resources[]`, `output` — task body fields.
- `requestor` — proposer/maintainer; `verifiedNeed` — **`false`** for deployment-dependent tasks until
  a partner site is secured (see PLAN "partner gap"); `true` only for self-evident, channel-independent
  artifacts (design system, schema, asset clearance).
- `outputLicense` — `MIT` for code/tooling; `CC-BY-4.0` for signage content/templates/catalogs;
  fonts/pictograms retain their own open license (recorded, not overridden).

At production scale this project fans out: **one sign × one language = one task**, drawn from a
milestone-scoped batch (the `*-translate-*` and `*-batch-*` tasks below are the templates for that fan-out).

---

## Milestone M0 — Foundation & cold-start

Prove one sign can travel from source content to *printed, deployed, and understood at a real site*.

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| multilingual-signage-templates-design-001 | Author accessible signage design system & style guide v1 | design-spec | medium | low | document | — | Maintainer |
| multilingual-signage-templates-data-001 | Define sign-spec + message-catalog schema (incl. license/provenance fields) | data | small | low | dataset | design-001 | Maintainer |
| multilingual-signage-templates-research-001 | Clear open fonts + pictograms; build script-coverage matrix + ATTRIBUTIONS | research | medium | low | document | — | Maintainer |
| multilingual-signage-templates-research-002 | Secure ≥1 deployment partner site (clinic/shelter/school) | research | medium | low | document | — | Maintainer + Steward |
| multilingual-signage-templates-content-001 | Author cold-start source-language sign set (≥5 signs, plain-language, safety item sourced) | writing | medium | low | document | design-001, data-001 | Content reviewer |
| multilingual-signage-templates-translate-001 | Translate + native-review cold-start set into ≥2 languages (≥1 non-Latin/RTL) | translation | medium | medium | translation | content-001, research-001 | Native-speaker reviewer |
| multilingual-signage-templates-render-001 | Hand-render cold-start set to print-ready PDF+SVG (A4+Letter, colour+grayscale) | design-spec | medium | low | pr | translate-001, data-001 | Maintainer + a11y reviewer |
| multilingual-signage-templates-deploy-001 | Print, deploy at partner site + run baseline comprehension check | maintenance | medium | low | pr | research-002, render-001 | Steward + Beneficiary |

**Sequencing — securing a partner site is a hard gate.** `research-002` blocks `deploy-001`: nothing is
printed or deployed until ≥1 site is confirmed. Channel-independent work (`design-001`, `data-001`,
`research-001`, `content-001`, `translate-001`, `render-001`) proceeds in parallel. **Kill/pivot:** if
the time-boxed partner-securing effort confirms no site, deployment pauses (the open templates may still
publish, but the outcome metric is deployment) — the project does not mass-produce signage with nowhere
to hang it.

**Key task acceptance criteria**

- **multilingual-signage-templates-design-001** (design system v1)
  - [ ] Defines a type scale + **minimum printed size**, an **approved open-typeface set** (Noto/OFL),
        and a **contrast rule** (≥4.5:1 body, ≥3:1 large) against background.
  - [ ] Defines plain-language rules (short, imperative, concrete) and a **reading-level ceiling**.
  - [ ] Defines pictogram usage (when required; meaning over decoration; abstract/generic figures only).
  - [ ] Covers **RTL + complex-script** layout rules (direction, mirroring, line-breaking, joining).
  - [ ] Specifies **A4 + US-Letter** and **colour + grayscale/low-ink** variants as requirements.
  - [ ] Published, versioned, licensed **CC-BY-4.0**.

- **multilingual-signage-templates-research-001** (asset license clearance)
  - [ ] Every candidate **font** verified as OFL/Apache/PD with documented script coverage; a coverage
        matrix maps scripts (Latin/RTL/complex) → cleared font.
  - [ ] Every candidate **pictogram/icon** verified CC0/CC-BY (or sourced for in-project CC0/CC-BY
        creation); traced proprietary art is excluded.
  - [ ] An `ATTRIBUTIONS` file records, per asset: SPDX-style license id, source URL, retrieval date,
        and required attribution string.
  - [ ] "Unknown license = excluded" applied; no unclear asset is carried forward.

- **multilingual-signage-templates-research-002** (secure partner site)
  - [ ] Evaluates candidate sites/sectors (free/community clinic → shelter → school) and applies the
        PLAN decision tree to pick the first to pursue.
  - [ ] Confirms ≥1 named site willing to **deploy signs** and **permit anonymous comprehension checks**.
  - [ ] Produces a pre-engagement artifact: the site's **priority sign set**, **language mix**, and
        agreement to host measurement.
  - [ ] States the time-box and kill/pivot criteria if no site is secured.
  - [ ] On success, flips `verifiedNeed=true` for that site's deployment tasks.

- **multilingual-signage-templates-translate-001** (cold-start translation)
  - [ ] Every string translated into ≥2 target languages, including **≥1 non-Latin or RTL script**.
  - [ ] Each language is **native-speaker reviewed**; safety-relevant or meaning-changing errors are
        fixed before sign-off (none ship).
  - [ ] For RTL/complex scripts the reviewer confirms the **rendered** output (shaping/joining/breaking),
        not just the text.
  - [ ] Terms recorded into the shared glossary/TM for cross-sign consistency.

- **multilingual-signage-templates-deploy-001** (deploy + baseline)
  - [ ] ≥5 signs **printed and physically deployed** at the confirmed partner site, license-clean.
  - [ ] Baseline **comprehension check** run with ≥5 target readers per deployed safety/wayfinding sign;
        pass = correct meaning, no safety-relevant misreading.
  - [ ] Results recorded anonymously (aggregate pass/total per sign/language/site/date; no personal data).
  - [ ] Any sign failing comprehension is flagged for revision, not left deployed.

**M0 Definition of Done:** design system v1 + schema published; fonts/pictograms cleared with
`ATTRIBUTIONS`; ≥1 partner site confirmed; cold-start set authored, native-reviewed, rendered (A4+Letter,
colour+grayscale) and passing a11y+render checks; ≥5 signs deployed and a baseline comprehension check
run; zero license/provenance violations.

---

## Milestone M1 — Templating pipeline

Turn the manual slice into a deterministic, checkable pipeline.

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| multilingual-signage-templates-code-001 | Rendering toolchain (content+catalog+template → PDF/SVG, A4+Letter, colour+grayscale, RTL-aware) | code | large | low | pr | data-001, research-001 | Maintainer |
| multilingual-signage-templates-code-002 | Automated a11y linter (contrast, min size, typeface, reading level, pictogram presence) | code | medium | low | pr | design-001, data-001 | Maintainer + a11y reviewer |
| multilingual-signage-templates-data-002 | Open pictogram set selection/contribution (CC0/CC-BY) mapped to sign types | design-spec | medium | low | dataset | research-001 | Maintainer |
| multilingual-signage-templates-doc-001 | Translation + native-review workflow + glossary/TM + reviewer checklist | writing | small | medium | document | translate-001 | Native-speaker reviewer |
| multilingual-signage-templates-batch-001 | First repeatable library run: ≥20 templates × ≥3 languages through the pipeline | design-spec | large | medium | pr | code-001, code-002, data-002, doc-001 | Reviewer rotation |

**Key task acceptance criteria**

- **multilingual-signage-templates-code-001** (rendering toolchain)
  - [ ] Composes content + catalog + template into **print-ready PDF** (A4 + US-Letter) and **editable
        SVG**, in **colour + grayscale/low-ink**.
  - [ ] Uses HarfBuzz-class shaping + cleared open fonts; **RTL and complex scripts render correctly**.
  - [ ] **Deterministic**: identical inputs → byte-stable output, so changes diff cleanly.
  - [ ] Embeds only cleared assets; emits per-output an `ATTRIBUTIONS` manifest; no secrets in logs.

- **multilingual-signage-templates-code-002** (a11y linter)
  - [ ] Fails any template below the contrast ratio, minimum type size, approved typeface, reading-level
        ceiling, or missing a required pictogram.
  - [ ] Checks the **grayscale** variant for legibility, not only colour.
  - [ ] Runs in CI and blocks ship on failure; emits a human-readable report.

- **multilingual-signage-templates-batch-001** (first repeatable run)
  - [ ] ≥20 templates × ≥3 languages pass through clearance → translate → native-review → render →
        a11y/render check.
  - [ ] Translation-correction rate measured; meaning-changing errors = 0 at ship.
  - [ ] 100% pass a11y + render checks; zero license violations.

**M1 Definition of Done:** deterministic toolchain + a11y linter operational and wired into CI; open
pictogram set mapped; translation/review workflow documented with ≥2 native reviewers onboarded; ≥20
templates × ≥3 languages produced through the full pipeline; zero license violations.

---

## Milestone M2 — Language & sign expansion

Widen languages and categories with accessibility and accuracy held.

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| multilingual-signage-templates-translate-002 | Add ≥3 languages incl ≥1 RTL + ≥1 complex script across the library | translation | large | medium | translation | batch-001 | Native-speaker reviewers |
| multilingual-signage-templates-content-002 | Expand sign categories (safety/public-health from official sources) | writing | medium | medium | document | content-001, doc-001 | Content + source reviewer |
| multilingual-signage-templates-research-003 | Beneficiary comprehension testing across ≥3 partner sites | research | small | low | document | deploy-001, batch-001 | Steward + Beneficiary |
| multilingual-signage-templates-data-003 | Quality metrics (comprehension pass, translation-correction rate, a11y pass) dashboard | data | small | low | dataset | batch-001 | Maintainer |

**Key task acceptance criteria**

- **multilingual-signage-templates-translate-002** (language expansion)
  - [ ] ≥3 new languages added, including ≥1 RTL and ≥1 complex script, all native-reviewed.
  - [ ] Rendered output for each new script confirmed by a native reader (no shaping/clipping faults).
  - [ ] Glossary/TM updated; cross-sign term consistency maintained.

- **multilingual-signage-templates-research-003** (beneficiary validation)
  - [ ] ≥1 comprehension check per partner site, including low-literacy readers where relevant.
  - [ ] ≥90% pass on deployed safety/wayfinding signs; failures fed back to content/design.

**M2 Definition of Done:** ≥6 languages (≥1 RTL, ≥1 complex script) and ≥25 templates live; deployment at
≥3 sites with ≥1 comprehension validation each; quality metrics dashboarded; zero license violations.

---

## Milestone M3 — High-risk gating, broaden & sustain

Stand up the expert-gated high-risk path and a durable maintenance model.

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| multilingual-signage-templates-research-004 | Design high-risk content gate (legal/medical signage: expert sign-off, "not advice", jurisdiction-sourced) | research | small | high | document | — | Licensed attorney + clinician |
| multilingual-signage-templates-maint-001 | Maintenance: source-freshness, font/script/printer updates, outcome dashboard | maintenance | medium | low | pr | data-003 | Maintainer + Steward |

**Key task acceptance criteria**

- **multilingual-signage-templates-research-004** (high-risk gate)
  - [ ] Defines the **credential bar**: which licensed-attorney qualification (per jurisdiction) clears
        legal content; which clinician/public-health authority clears medical content.
  - [ ] Requires **recorded expert sign-off before ship**, an **"informational, not [legal/medical]
        advice"** statement on the sign, and **jurisdiction-sourced** content.
  - [ ] Specifies that, absent sign-off, the item is **held or declined** (never shipped).
  - [ ] Provides a refuse-and-flag checklist for out-of-scope/harmful requests.

**M3 Definition of Done:** high-risk gate documented with ≥1 attorney and ≥1 clinician recruited before
any high-risk sign ships; ≥2 additional sites onboarded; outcome dashboard maintained; maintainer +
reviewer rotation and source-freshness plan in effect.

---

## Backlog / future (sized, unscheduled)

| ID | Title | Type | Size | Risk | Deliverable | Notes |
|---|---|---|---|---|---|---|
| multilingual-signage-templates-design-002 | Braille / tactile signage specification | design-spec | medium | medium | document | Accessibility extension; may be sibling project |
| multilingual-signage-templates-code-003 | Web preview tool (offline, static) for filling + previewing signs | code | large | low | pr | Convenience; must stay files-not-services |
| multilingual-signage-templates-doc-002 | Print + placement guide for non-designers (paper, scale, mounting) | writing | small | low | document | Last-mile usability |
| multilingual-signage-templates-translate-003 | Per-language reviewer recruitment + onboarding pack | writing | small | medium | document | Scales the bottleneck (review capacity) |
| multilingual-signage-templates-content-003 | ISO 7001 symbol-concept alignment notes for wayfinding set | research | small | low | document | Symbol meaning, not traced artwork |
| multilingual-signage-templates-maint-002 | Toolchain maintenance vs font/renderer/OS changes | maintenance | medium | low | pr | Ongoing post-delivery |

---

## Generated task index

_Auto-generated 2026-06-29 by the Hee-Lee Oss task-decomposition agent. All 25 task files are in `tasks/` and pass schema validation._

| File | Milestone | Title | Type | Deliverable | verifiedNeed |
|---|---|---|---|---|---|
| multilingual-signage-templates-design-001.json | M0 | Author accessible signage design system & style guide v1 | design-spec | document | true |
| multilingual-signage-templates-data-001.json | M0 | Define sign-spec + message-catalog schema (incl. license/provenance fields) | data | dataset | true |
| multilingual-signage-templates-research-001.json | M0 | Clear open fonts + pictograms; build script-coverage matrix + ATTRIBUTIONS | research | document | true |
| multilingual-signage-templates-research-002.json | M0 | Secure >=1 deployment partner site (clinic/shelter/school) | research | document | false |
| multilingual-signage-templates-content-001.json | M0 | Author cold-start source-language sign set (>=5 signs, plain-language, safety item sourced) | writing | document | false |
| multilingual-signage-templates-translate-001.json | M0 | Translate + native-review cold-start set into >=2 languages (>=1 non-Latin/RTL) | writing | translation | false |
| multilingual-signage-templates-render-001.json | M0 | Hand-render cold-start set to print-ready PDF+SVG (A4+Letter, colour+grayscale) | design-spec | pr | false |
| multilingual-signage-templates-deploy-001.json | M0 | Print, deploy at partner site + run baseline comprehension check | maintenance | pr | false |
| multilingual-signage-templates-code-001.json | M1 | Rendering toolchain (content+catalog+template → PDF/SVG, A4+Letter, colour+grayscale, RTL-aware) | code | pr | false |
| multilingual-signage-templates-code-002.json | M1 | Automated a11y linter (contrast, min size, typeface, reading level, pictogram presence) | code | pr | false |
| multilingual-signage-templates-data-002.json | M1 | Open pictogram set selection/contribution (CC0/CC-BY) mapped to sign types | design-spec | dataset | true |
| multilingual-signage-templates-doc-001.json | M1 | Translation + native-review workflow + glossary/TM + reviewer checklist | writing | document | false |
| multilingual-signage-templates-batch-001.json | M1 | First repeatable library run: >=20 templates x >=3 languages through the pipeline | design-spec | pr | false |
| multilingual-signage-templates-translate-002.json | M2 | Add >=3 languages incl >=1 RTL + >=1 complex script across the library | writing | translation | false |
| multilingual-signage-templates-content-002.json | M2 | Expand sign categories (safety/public-health from official sources) | writing | document | false |
| multilingual-signage-templates-research-003.json | M2 | Beneficiary comprehension testing across >=3 partner sites | research | document | false |
| multilingual-signage-templates-data-003.json | M2 | Quality metrics (comprehension pass, translation-correction rate, a11y pass) dashboard | data | dataset | false |
| multilingual-signage-templates-research-004.json | M3 | Design high-risk content gate (legal/medical signage: expert sign-off, "not advice", jurisdiction-sourced) | research | document | true |
| multilingual-signage-templates-maint-001.json | M3 | Maintenance: source-freshness, font/script/printer updates, outcome dashboard | maintenance | pr | false |
| multilingual-signage-templates-design-002.json | Backlog | Braille / tactile signage specification | design-spec | document | true |
| multilingual-signage-templates-code-003.json | Backlog | Web preview tool (offline, static) for filling + previewing signs | code | pr | true |
| multilingual-signage-templates-doc-002.json | Backlog | Print + placement guide for non-designers (paper, scale, mounting) | writing | document | true |
| multilingual-signage-templates-translate-003.json | Backlog | Per-language reviewer recruitment + onboarding pack | writing | document | true |
| multilingual-signage-templates-content-003.json | Backlog | ISO 7001 symbol-concept alignment notes for wayfinding set | research | document | true |
| multilingual-signage-templates-maint-002.json | Backlog | Toolchain maintenance vs font/renderer/OS changes | maintenance | pr | true |

---

## Example task JSON

Complete, schema-valid Task JSON for the first M0 task. `verifiedNeed` is `true` here: an accessible,
openly-licensed design system is a self-evidently useful artifact and does not depend on a deployment
site being secured (unlike the `deploy`/translation tasks targeting a specific site, which are `false`
until M0's partner is confirmed).

```json
{
  "id": "multilingual-signage-templates-design-001",
  "title": "Author accessible signage design system & style guide v1",
  "project": "multilingual-signage-templates",
  "type": "design-spec",
  "lane": "donated",
  "priority": "high",
  "domain": ["accessibility", "language", "health", "education", "open-culture"],
  "riskTier": "low",
  "urgent": false,
  "deliverable": "document",
  "tokenEstimate": "medium",
  "status": "open",
  "context": "Free clinics, emergency/refugee shelters, and under-resourced schools serve people who often do not read the local language well and frequently default to handwritten, single-language signs because they have no designer, translator, or print budget. Before any signage is produced at scale, the project needs one versioned design system so that templates from many parallel AI sessions are consistent, accessible, printable on an office printer, and correct across left-to-right, right-to-left, and complex scripts.",
  "objective": "Write and publish version 1 of the accessible signage design system and style guide that every content, translation, and rendering task will follow.",
  "acceptanceCriteria": [
    "Defines a type scale with a minimum printed size, an approved open-typeface set (e.g. Noto / SIL OFL), and a contrast rule (>=4.5:1 body, >=3:1 large text) against background.",
    "Defines plain-language rules (short, imperative, concrete) and a reading-level ceiling for source content.",
    "Defines pictogram usage rules (when required, meaning over decoration, abstract/generic figures only, open license only).",
    "Covers right-to-left and complex-script layout rules (direction, mirroring, line-breaking, joining).",
    "Specifies A4 and US-Letter, and colour and grayscale/low-ink variants, as hard requirements for every template.",
    "Is published, versioned, and licensed CC-BY-4.0."
  ],
  "resources": [
    "C:\\code\\hee-lee-oss\\planning\\projects\\multilingual-signage-templates\\PLAN.md",
    "WCAG 2.x contrast (1.4.3/1.4.11) and text-alternative (1.1.1) principles",
    "ISO 7001 public-information symbols (symbol concepts)",
    "SIL Open Font License and the Noto font family"
  ],
  "output": "A versioned design-system document (design-system/style-guide.md), CC-BY-4.0, covering typography and minimum size, contrast, plain language and reading level, pictogram usage, RTL/complex-script layout, and the A4/Letter + colour/grayscale variant requirements.",
  "requestor": "jdev1977",
  "verifiedNeed": true,
  "outputLicense": "CC-BY-4.0"
}
```
