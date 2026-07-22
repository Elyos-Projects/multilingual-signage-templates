# PLAN — multilingual-signage-templates

> Status: Draft · Version: 0.1.0 · Last updated: 2026-06-28 · Owner: TBD (maintainer) · Lane: donated

## Executive summary

When someone walks into an unfamiliar clinic, an emergency shelter, or a new school and does not
read the local language well, the building stops speaking to them. Where is registration? Which
door is the exit? Is this water safe to drink? Where do I wait, and what do I need to bring? In
exactly the places where stress, illness, displacement, or a language barrier are highest, the
ordinary signage that everyone else takes for granted becomes a wall. Small organisations —
free clinics, refugee and homeless shelters, under-resourced schools — rarely have a designer, a
translator, or a print budget, so they default to handwritten paper signs in one language, or none.

`multilingual-signage-templates` produces **open, accessible, print-ready signage templates** —
wayfinding, operational, and vetted safety/public-health messages — in many languages, free for
any clinic, shelter, or school to download, fill in their own details, and print on an ordinary
office printer. The output is **CC-BY** content built from **openly-licensed fonts and pictograms
only**, designed against accessibility standards (high contrast, large type, plain language,
universal icons, correct shaping for right-to-left and complex scripts), and rendered by a
deterministic toolchain into A4 **and** US-Letter, in **colour and grayscale** (low-ink), so a sign
prints correctly whether the language is English, Arabic, or Bengali.

Success is **not** "templates designed." It is **signs printed and deployed at real partner sites
that the intended readers actually understand** — measured by deployment and by lightweight
comprehension checks with native and low-literacy readers, not by download counts.

This project is **mostly low risk**, and that is exactly why it is easy to get wrong. Three hazards
carry real weight and are gated, not assumed away: **(1) translation accuracy** — a confidently
wrong translation on a safety sign is worse than no sign (every translation gets a native-speaker
review; this lifts translated content to *medium* risk per the Hee-Lee Oss definition); **(2) font and
pictogram licensing** — a sign is a redistributable artifact, so every glyph and icon must be
verifiably open/PD/CC, no exceptions; and **(3) high-stakes content** — any signage that states
legal rights or medical instructions is escalated to **high risk** behind a credentialed-expert
sign-off gate (licensed attorney for legal, clinician for medical), carries an "informational, not
advice" framing, and is jurisdiction-sourced — or it is declined.

This document is honest about what is not yet in place: **no deployment partner site is secured.**
M0 makes securing at least one partner a hard exit gate, so the project never produces signage with
no wall to hang it on.

## Problem & beneficiaries

**Who is helped (primary beneficiaries):**

- **People navigating clinics, shelters, and schools in a language they do not read fluently** —
  recently-arrived migrants and refugees, multilingual communities, and visitors. For them,
  undescribed space means missed appointments, wrong queues, avoidable anxiety, and — for safety
  messages — avoidable harm.
- **People with disabilities and low-literacy readers** who are excluded by small type, poor
  contrast, jargon, or text-only signs: low-vision readers, older adults, people with cognitive or
  learning disabilities, and anyone who reads better with a picture than a paragraph.
- **The small organisations themselves** — free/community clinics, emergency and refugee shelters,
  and under-resourced schools — staff who need to communicate clearly today and have neither a
  designer, a translator, nor a budget. The template removes all three barriers at once.

**Secondary beneficiaries:**

- **The broader open-knowledge commons** — other nonprofits, mutual-aid groups, public libraries,
  and humanitarian responders who can reuse CC-BY signage and the open content/translation catalog.

**The verified need (the general problem).** The underlying need is well established and not in
dispute: language access in healthcare and public services is a recognised equity and safety issue,
universal-design and wayfinding guidance (e.g. ISO 7001 public-information symbols, WCAG contrast
and text-alternative principles applied to print) exist precisely because text-only, single-language
signage excludes people. Small organisations demonstrably lack design/translation/print capacity.

**The partner gap (honest).** A documented general need is **not** a secured delivery channel. **No
specific partner site — no named clinic, shelter, or school — has yet agreed to co-design, deploy,
and let us measure outcomes**, and no specific sign set has been prioritised *with* the people who
will read it. **Partner org / deployment site: TO BE SECURED.** Until at least one site is confirmed,
task-level `verifiedNeed` is set conservatively to `false` for all deployment-dependent tasks.
Self-evident, channel-independent artifacts (the design system, the schema, license clearance) may
be `true`. Securing a first partner is an M0 exit criterion.

## Goals and non-goals

**Goals**

- Produce **accessible, print-ready, multilingual signage templates** for wayfinding, operational,
  and vetted safety/public-health messages, usable by a non-designer on an office printer.
- Make every template **fillable** (the org adds its own room names, hours, contacts) without
  breaking layout, accessibility, or translation.
- Keep the entire pipeline **open and provenance-clean**: CC-BY content, open/PD/CC fonts and
  pictograms only, with license + source recorded for every asset.
- Get correct, native-reviewed translations across scripts — including **right-to-left** (Arabic,
  Farsi, Urdu) and **complex scripts** (Devanagari, Bengali, Thai, etc.) — that *render* correctly,
  not just translate correctly.
- **Deploy at real partner sites** and confirm the intended readers actually understand the signs.

**Non-goals**

- **Not** a print/shipping service, a hosted sign-builder SaaS, or an account-based web app. We ship
  files (source + print-ready PDFs), not infrastructure or logins.
- **Not** organisation-specific branding, logos, or marketing design.
- **Not** wayfinding *strategy* consulting (where to place signs, building floor planning) beyond
  basic placement guidance in the usage docs.
- **Not** legal or medical *advice*. Any legal-rights or medical-instruction signage is high-risk,
  expert-gated, "informational, not advice"-framed, jurisdiction-sourced — or it is out of scope.
- **Not** machine translation shipped unreviewed. No translation reaches a printable template
  without native-speaker human review.
- **Not** any content using a non-open font or pictogram, or any image of identifiable real people.
- **Not** partisan, political, religious-proselytising, or advocacy content (see civic guardrail).
- **Not** signage that collects, displays, or requires personal data about named individuals.

## Success metrics (outcomes)

Outcome-based and reader-centric. Download/template counts are explicitly **not** the headline metric;
**deployed-and-understood** is.

| Metric | Baseline | Target (first 2 quarters post-M0) |
|---|---|---|
| Signs **printed and deployed at real partner sites** | 0 | ≥ 1 site fully signed; ≥ 3 sites total |
| Distinct **sign templates** in the open library | 0 | ≥ 25 (wayfinding + operational + vetted safety) |
| **Languages** with native-reviewed translations | 0 | ≥ 6, including ≥ 1 RTL and ≥ 1 complex (non-Latin) script |
| **Reader-comprehension pass rate** (target readers correctly state what a sign means) | n/a | ≥ 90% on deployed safety/wayfinding signs |
| **Translation-correction rate** (strings edited by native reviewer before ship) | n/a | tracked; trending down; *meaning-changing* errors → 0 before ship |
| **Accessibility conformance** (contrast ratio, min type size, plain-language reading level) | n/a | 100% of shipped templates pass the automated a11y check |
| **Render fidelity** across scripts/paper/ink (no clipped glyphs, broken shaping, off-page text) | n/a | 100% of shipped PDFs verified in colour + grayscale, A4 + Letter |
| **License/provenance violations** (non-open font/icon/source used) | 0 | **0** (hard gate; any violation stops the line) |
| **High-risk content shipped without required expert sign-off** | 0 | **0** (hard gate) |
| Beneficiary validation (a target reader confirms a deployed set is usable) | none | ≥ 1 qualitative review per partner site |

**Comprehension-check method (reproducible, low-burden).** "Understood" is measured, not assumed:
for each deployed safety/wayfinding sign, ≥ 5 target readers (native speakers of the sign's language,
including low-literacy readers where relevant) are shown the sign and asked, in their language,
"what does this tell you to do / where does this take you?" A response is a **pass** if it matches
the intended meaning with no safety-relevant misreading. The denominator, language, site, and date
are recorded so results are comparable over time. This is a usability check, not human-subjects
research — no personal data is collected, participation is voluntary and anonymous (see Security &
privacy).

**Accessibility conformance (what the automated check enforces).** Minimum text contrast ratio
(WCAG-aligned, ≥ 4.5:1 body / ≥ 3:1 large text against background), minimum printed type size,
sans-serif/legible typeface from the approved open set, plain-language reading-level ceiling for the
source content, and presence of a pictogram where the sign type requires one. A template that fails
any check does not ship.

## Scope

**In scope**

- **Sign categories:** wayfinding (Exit, Restroom, Registration, Waiting Area, This Way →),
  operational (Opening Hours, Please Take a Number, Wash Your Hands, Quiet Please, Wi-Fi), and
  **vetted safety/public-health** messages that *faithfully paraphrase an official source*.
- Fillable fields (room names, hours, phone, free-text) with layout/a11y/translation preserved.
- Multilingual content: source-language canonical strings → native-reviewed translations across
  Latin, RTL, and complex scripts, with a shared **glossary / translation memory** for consistency.
- Accessible design system: contrast, type scale, plain language, open pictograms, RTL/complex-script
  shaping, low-ink grayscale variants, A4 + US-Letter.
- A deterministic **rendering toolchain** (content + catalog → print-ready PDF and editable SVG).
- Open pictogram/icon set (selected from, or contributed to, a CC0/CC-BY source) mapped to sign types.
- Usage/print docs (how to fill, print, and place signs; accessibility tips).

**Out of scope**

- Any non-open or unclear-license font, pictogram, or source content (hard exclusion).
- Print fulfilment, shipping, lamination, mounting hardware, or a hosted builder service.
- Org-specific branding/logo design; building floor-plan or wayfinding-strategy consulting.
- Digital signage / dynamic displays / kiosk software (this is print-first).
- Legal-rights or medical-instruction signage **in the default flow** — only via the high-risk,
  expert-gated path (see Quality, review & risk gates), or declined.
- Unreviewed machine translation; partisan/political/religious-proselytising content; any depiction
  of identifiable real individuals; any signage requiring personal data.

## Solution approach & architecture

This is a **content + design-system + tooling** project run in the **donated lane**: a human runs
their own agent to draft content, translations, and templates; Hee-Lee Oss prepares the task workspace and
opens PRs. The CLI never runs an agent headless and never authenticates a coding agent.

**Pipeline (per sign template)**

1. **Author source content** — a canonical source-language (English) message for the sign, written
   to the plain-language rules (short, concrete, imperative, reading-level capped). Safety/public-
   health messages cite an **official source** and faithfully paraphrase it (no invented guidance).
2. **License & asset clearance** — every typeface and pictogram the template uses is verified
   open/PD/CC and recorded (SPDX-style id + source + attribution) *before* use. Unknown = excluded.
3. **Translate** — produce target-language strings, keyed to the message catalog. The glossary /
   translation memory enforces consistent terms across signs.
4. **Native-speaker review (mandatory)** — a fluent reviewer checks each translation for meaning,
   register, and cultural appropriateness; safety-relevant errors block ship. For RTL/complex scripts
   the reviewer also confirms the rendered output (shaping, joining, line-breaking) is correct, not
   just the text.
5. **Render** — the toolchain composes content + catalog + layout + cleared assets into outputs:
   **print-ready PDF** (A4 and US-Letter; colour and grayscale/low-ink) plus an **editable source**
   (SVG/HTML) the org can adjust. Deterministic: same inputs → identical output (reviewable diffs).
6. **Accessibility + render check (automated, then human)** — the a11y linter enforces contrast,
   type size, typeface, reading level, and required pictogram; a human verifies render fidelity (no
   clipped glyphs, broken shaping, or off-page text) across both paper sizes and both ink modes.
7. **Deploy & validate** — the steward gets the set printed and placed at a partner site; target
   readers run the comprehension check. A deed is "done" only when **deployed and understood**.

**Components**

- `design-system/` — the published style guide: type scale, contrast rules, layout grid, plain-
  language rules, pictogram usage, RTL/complex-script rules, paper/ink variants.
- `content/` — canonical source-language messages per sign, with `source` citations for safety items.
- `catalog/` — per-language message catalogs (keyed strings) + the shared glossary / TM.
- `assets/` — cleared open fonts and pictograms, each with a `LICENSE`/provenance record.
- `templates/` — per-sign layout definitions (the editable source the renderer consumes).
- `tools/` (Hee-Lee Oss-conformant — all rendering/build logic here, no vendor lock-in) — the renderer
  (content + catalog + template → PDF/SVG, A4+Letter, colour+grayscale) and the a11y linter.
- `dist/` — generated print-ready PDFs + editable SVGs (the downloadable deliverable).
- `docs/` — usage, printing, and placement guidance for non-designers.

**Tech stack & conventions.** TypeScript, ESM, pnpm workspaces. Rendering via an HTML/CSS-to-PDF or
SVG toolchain with a **HarfBuzz-class shaping** engine (correct for RTL + complex scripts) and
**Noto-family open fonts** for broad script coverage; deterministic output for reviewable diffs.
Tooling/code **MIT**; signage content, templates, catalogs **CC-BY-4.0**; pictograms CC0/CC-BY as
their source requires. DCO sign-off (`git commit -s`) on all code and PRs. A changeset accompanies
user-facing changes.

**Sign-spec data model (draft)**

```
signId            stable id, e.g. "wayfinding.exit", "safety.handwashing"
category          wayfinding | operational | safety-public-health
riskTier          low | medium | high   (high = legal/medical, expert-gated)
sourceCitation    for safety/public-health: official source + retrieval date (nullable otherwise)
messageKey        catalog key(s) for the sign's text
fillableFields    [ {key, label, type, maxLen} ]  e.g. roomName, hours, phone
pictogram         { id, source, license }  open/PD/CC only (nullable for text-only)
languages         [ {lang, script, dir(ltr|rtl), reviewedBy, reviewStatus} ]
typography        { typeface, minSizePt, contrastRatio }  (typeface from approved open set)
readingLevel      measured reading-level grade of the source string
layout            template id + paper variants [A4, Letter] + ink variants [color, grayscale]
provenance        { tool, model, date, designer, reviewer }
outputs           [ generated PDF/SVG paths per paper×ink×language ]
license           "CC-BY-4.0" (content) / asset licenses recorded separately
```

**Key decisions**

- *Print-first, files not services.* We ship downloadable, self-contained files an org can use
  offline forever — no dependency on us staying online. No SaaS, no accounts, no telemetry.
- *Open assets only, verified before use.* Fonts and pictograms are part of the redistributed
  artifact; "unknown license = excluded" is a hard gate, like the content sources.
- *Translation correctness is a render problem too.* For RTL/complex scripts, "translated" is not
  "shipped" until the *rendered* sign is confirmed correct by a native reader.
- *Human native review is non-optional.* No machine translation reaches a printable template
  unreviewed — the difference between "helpful" and "confidently, dangerously wrong."
- *Risk rises with content, not format.* A blank wayfinding template is low risk; a translated one is
  medium; a legal/medical one is high and expert-gated. The pipeline routes by content.

## Data, licensing & compliance

**This is the critical, conservative section.**

**Allowed asset & source classes (only these).**

- **Fonts:** open-licensed typefaces with broad script coverage — e.g. the **Noto** family (SIL OFL)
  and other **SIL Open Font License / Apache-2.0 / public-domain** fonts. No proprietary or
  unclear-license fonts are ever embedded or shipped.
- **Pictograms/icons:** **CC0 / Public Domain / CC-BY** symbol sets (and/or pictograms contributed
  by this project under CC0/CC-BY). ISO 7001 *concepts* are public-information symbols, but any
  specific drawing must itself be openly licensed — we use open renditions, not traced proprietary art.
- **Safety/public-health source text:** official, public-interest guidance (e.g. WHO, national/
  regional health authorities, recognised humanitarian standards) that is openly licensed or
  permitted for faithful paraphrase, with the source and retrieval date recorded. We paraphrase to
  plain language; we do not invent guidance or alter its meaning.

**Hard license gate.** Before *any* asset or source is used:

1. License verified as open/PD/CC and **compatible with CC-BY redistribution**. Unknown, "all rights
   reserved," or NC/ND terms that conflict with CC-BY output → **excluded** (no use, no caching).
2. SPDX-style license id + required attribution string + source URL + retrieval date recorded per
   asset and per safety source.
3. Provenance recorded: tool/model, date, designer, reviewer.

**Output licensing.** Signage **content, templates, and catalogs** are **CC-BY-4.0**. **Code/tooling**
is **MIT**. Embedded **fonts** retain and ship with their own license (e.g. OFL) and required notices;
**pictograms** keep their CC0/CC-BY terms. Each `dist/` bundle includes an `ATTRIBUTIONS` file listing
every font, pictogram, and source with its license — so a downstream org can comply with CC-BY by
simply redistributing the bundle.

**Privacy / PII stance.** Signage is generic by design.

- Templates use **placeholder fields** ("[Room name]", "[Phone]"), never real personal data. Filled
  examples in the repo use fictional placeholders only.
- **No images of identifiable real individuals**; pictograms are abstract/generic figures.
- The project collects no personal data from beneficiaries. Comprehension checks are anonymous and
  store no identifying information (see Security & privacy).

**Non-partisan / no-proselytising stance (civic guardrail).** Content is strictly operational and
neutral. No political, partisan, electoral, or religious-proselytising messaging; no advocacy. Where
a sign touches a civic topic (e.g. "your rights here"), it is treated as **high-risk legal content**
and gated accordingly — never editorialised.

**Robots / source-access policy.** Source guidance is obtained from official, public channels under
their terms; we do not scrape around access controls.

## Quality, review & risk gates

**Risk tier: low–medium by default, with a high-risk gated path.** (Per the proposal's "low"
headline, made honest: translation lifts content to medium; legal/medical lifts it to high.)

- **low** — wayfinding and operational templates in the source language; standard reviewer +
  automated a11y check.
- **medium** — any **translated** content (a wrong translation is a real harm), and any safety/
  public-health paraphrase → requires a **native-speaker reviewer** (translation) and a reviewer who
  checks the paraphrase against the cited official source (safety).
- **high** — any signage stating **legal rights** or **medical instructions** → **mandatory
  credentialed-expert sign-off before ship** (a **licensed attorney** for legal content; a **clinician
  / qualified public-health authority** for medical content), **"informational, not [legal/medical]
  advice" framing on the sign**, and **jurisdiction-sourced** content (the right applies to a stated
  place). Without the recorded expert sign-off, the item **does not ship** — it is held or declined.

**Required review before a deed is "done":**

1. **License/asset check passed** (every font, pictogram, and source cleared + recorded).
2. **Content review** — plain-language, accuracy, neutrality; safety items checked against the cited
   official source.
3. **Translation review (medium)** — native-speaker confirms meaning/register; safety-relevant errors
   block ship; for RTL/complex scripts the *rendered* output is confirmed correct.
4. **Accessibility + render check** — automated a11y linter passes (contrast, size, typeface, reading
   level, pictogram) **and** a human confirms render fidelity across A4/Letter and colour/grayscale.
5. **Expert sign-off (high)** — recorded credentialed sign-off for any legal/medical content, with the
   "not advice" framing and jurisdiction present, before ship.

**Definition of Shipped (project-level).** A template is **shipped** when it is (a) rendered to
print-ready PDF (A4+Letter, colour+grayscale) plus editable source, (b) passing the a11y + render
checks, (c) fully license-clean with an `ATTRIBUTIONS` bundle, and — for the outcome that actually
matters — (d) **printed and deployed at a partner site and confirmed understood** by target readers.
Designed-but-not-deployed ≠ shipped.

## Roadmap & milestones

Phased; each milestone has measurable exit criteria. M0 is a deliberately thin, manual, end-to-end
slice — it must prove a sign can travel from source content to *deployed and understood at a real
site* before anything scales.

**M0 — Foundation & cold-start (prove one end-to-end deed).**
Goal: publish the design system, clear assets, secure ≥ 1 partner site, and deploy a small
hand-built sign set in ≥ 2 languages, end-to-end.

**Sequencing — securing a partner site is a hard gate.** The partner-securing research task is a
**blocking prerequisite**: no deploy task starts until ≥ 1 site is confirmed. Design-system, schema,
and asset-clearance work (channel-independent) proceed in parallel. **Kill/pivot criteria:** if, after
the time-boxed partner-securing effort, no clinic/shelter/school will co-deploy and let us measure,
the project **pivots** (next candidate site/sector) or **pauses** deployment work — it does not mass-
produce templates with nowhere to hang them. (Channel-independent open templates may still be
published, but the outcome metric is explicitly deployment.)

**M0 sign-set selection (must exercise every path, not 6 trivial signs).** The cold-start set spans
classes: ≥ 2 **wayfinding**, ≥ 2 **operational**, ≥ 1 **safety/public-health** (paraphrasing an
official source), in ≥ 2 languages including **≥ 1 non-Latin or RTL script** (to prove shaping early).
A set of 6 easy English-only text signs is explicitly disallowed — it would not prove the pipeline.

Exit criteria:
- Design system / style guide v1 published (CC-BY-4.0).
- Sign-spec + message-catalog schema finalised and applied to the cold-start set.
- Font + pictogram license clearance complete with a script-coverage matrix; `ATTRIBUTIONS` bundle.
- ≥ 1 partner site **confirmed** (named clinic/shelter/school willing to deploy + allow measurement)
  — closes the partner gap for at least one site; **gates** all deploy work; flips `verifiedNeed=true`
  for that site's tasks.
- Cold-start set authored, translated, **native-reviewed**, rendered (A4+Letter, colour+grayscale),
  and passing the a11y + render checks.
- **≥ 6 signs printed and deployed at the partner site**, each license-clean.
- Baseline comprehension check run with ≥ 5 target readers per deployed safety/wayfinding sign.

**M1 — Templating pipeline (make it repeatable).**
Goal: turn the manual slice into a deterministic, checkable pipeline.
Exit criteria:
- Rendering toolchain working: content + catalog + template → PDF/SVG, A4+Letter, colour+grayscale,
  RTL/complex-script-correct; deterministic output.
- Automated a11y linter operational (contrast, size, typeface, reading level, pictogram) and wired in.
- Translation + native-review workflow + glossary/TM documented; ≥ 2 native reviewers onboarded.
- Open pictogram set selected/contributed (CC0/CC-BY) and mapped to sign types.
- ≥ 1 repeatable library run: ≥ 20 templates × ≥ 3 languages through the full pipeline.

**M2 — Language & sign expansion (breadth with quality held).**
Goal: meaningfully widen languages and categories while holding accessibility and accuracy.
Exit criteria:
- ≥ 6 languages with native-reviewed translations, including ≥ 1 RTL and ≥ 1 complex script.
- ≥ 25 distinct templates across wayfinding/operational/vetted-safety.
- Deployment at ≥ 3 partner sites; ≥ 1 beneficiary comprehension validation per site.
- Quality metrics dashboarded (comprehension pass, translation-correction rate, a11y pass).
- Zero license/provenance violations.

**M3 — High-risk gating, broaden & sustain.**
Goal: stand up the expert-gated high-risk path and a durable maintenance model.
Exit criteria:
- High-risk content gate operational: documented attorney (legal) / clinician (medical) sign-off flow,
  "informational, not advice" framing, jurisdiction sourcing — with ≥ 1 expert recruited per domain
  *before* any high-risk sign ships (or the category stays out of scope).
- ≥ 2 additional partner sites / sectors onboarded.
- Outcome-tracking dashboard (deployed + understood counts per site/language) maintained.
- Documented maintainer + reviewer rotation; font/script/printer maintenance plan in effect.

## Work breakdown

The itemised, schema-mapped backlog lives in **`TASKS.md`** (same directory). It is organised by the
milestones above, with one task per work unit, stable IDs (`multilingual-signage-templates-<area>-NNN`),
a size/risk/reviewer table per milestone, acceptance criteria for the key tasks, and a complete example
Task JSON for the first M0 task. The production backlog fans out naturally: at scale, **one
sign × one language = one task**, drawn from a milestone-scoped batch.

## Governance, roles & stakeholders

- **Maintainer (Owner):** TBD — owns the design system, schema, toolchain, and quality bar.
- **Reviewers / rotation:** a pool covering (a) **native-speaker translation reviewers** per language,
  (b) an **accessibility reviewer**, and (c) a **content/source reviewer** for safety paraphrases.
  Rotation documented in M1.
- **Steward (last-mile owner):** owns the relationship with each partner site and shepherds signs to
  *printed, deployed, and understood* — accountable for "delivered, not merged."
- **Partner / requestor:** TO BE SECURED — the clinic/shelter/school(s) that deploy signs, prioritise
  the sign set, and host comprehension checks.
- **Expert reviewers (risk tiers):** native-speaker reviewer (medium/translation); **licensed
  attorney** (high/legal) and **clinician or qualified public-health authority** (high/medical),
  recruited before any high-risk content ships.
- **Beneficiary validators:** target readers (native speakers, incl. low-literacy) who confirm
  deployed sets are understood.

## Dependencies & integrations

- **Open font sources** — SIL OFL fonts (Noto family and others) for Latin/RTL/complex-script coverage;
  shipped with their license notices.
- **Open pictogram sources** — CC0/CC-BY symbol sets, and/or pictograms contributed by this project
  under CC0/CC-BY; ISO 7001 concepts referenced for symbol *meaning*, not traced artwork.
- **Official safety/public-health guidance** — WHO, national/regional health authorities, recognised
  humanitarian standards, used under their terms with source + date recorded.
- **Rendering toolchain** — an HTML/CSS-to-PDF or SVG engine with HarfBuzz-class shaping (RTL/complex
  scripts) and deterministic output; runs locally/offline (no third-party service dependency).
- **Reading-level / contrast libraries** — for the automated a11y linter (open-source).
- **Hee-Lee Oss platform pieces** — `packages/cli` (task workspace + PR prep, donated lane), the Task schema
  (`packages/schema`), and `tools/` for all build/render logic. The CLI never runs an agent headless.
- **Adjacent Hee-Lee Oss projects** (reuse/overlap) — `open-pictograms` (icon set), `easy-read-plus` (plain
  language), `emergency-phrasebooks` and `vital-info-translations` (safety content + translation),
  `translation-memory-commons` (shared glossary/TM), `open-accessible-fonts` (script/low-vision fonts).

## Risks & mitigations

| Risk | Likelihood | Impact | Mitigation | Owner |
|---|---|---|---|---|
| Inaccurate translation (esp. on a safety sign) deployed | Medium | High | Mandatory native-speaker review; safety-relevant errors block ship; glossary/TM for consistency; comprehension check at deployment catches residual misreads | Reviewers / Steward |
| Non-open / unclear-license font, pictogram, or source used | Low | High | Hard pre-use license gate ("unknown = excluded"); per-asset SPDX id + attribution; `ATTRIBUTIONS` bundle; stop-the-line on any violation | Maintainer |
| RTL / complex script renders wrong (broken shaping, clipping) | Medium | High | HarfBuzz-class shaping + Noto fonts; render-fidelity human check across paper/ink; native reviewer confirms *rendered* output, not just text | Maintainer / Reviewers |
| No partner site secured → nothing deploys | Medium | High | M0 exit gate is a confirmed site; `verifiedNeed=false` until secured; outcome metric is deployment, not downloads; kill/pivot criteria | Maintainer / Steward |
| Legal/medical content shipped without expert sign-off | Low | High | High-risk gate: mandatory attorney/clinician sign-off recorded before ship; "not advice" framing; jurisdiction-sourced; else declined; default flow excludes these | Steward / Expert |
| Sign misunderstood despite "correct" translation (cultural/literacy) | Medium | Medium | Plain-language rules + universal pictograms; comprehension check with target + low-literacy readers; iterate on failures | Reviewers / Beneficiary |
| Accessibility regression (low contrast, tiny type, grayscale unreadable) | Medium | High | Automated a11y linter blocks ship; grayscale/low-ink variant tested explicitly; min size/contrast enforced | Maintainer |
| Org edits a template and breaks layout/a11y/translation | Medium | Medium | Fillable fields with maxLen + constrained layout; usage docs; a11y tips; keep source editable but guard-railed | Maintainer |
| Partisan / proselytising / advocacy content creeps in | Low | High | Strict neutrality rule; civic-touching content routed to high-risk legal gate; content review checklist | Maintainer / Reviewers |
| Reviewer capacity (esp. rarer languages) becomes the bottleneck | High | Medium | Reviewer rotation; glossary/TM reuse; size fan-out to review capacity; recruit per-language reviewers early | Maintainer |
| Official source guidance changes (safety signs go stale) | Medium | Medium | Record source + retrieval date; maintenance task re-checks sources; version + date on safety signs | Steward |
| Printer/paper variance ruins legibility in the field | Medium | Medium | A4 + Letter + grayscale/low-ink variants; print-test guidance; render check at real print scale | Maintainer / Steward |

## Security & privacy

- **Threat surface.** Mostly content-integrity, licensing, and accessibility rather than classic
  security: wrong translations, license violations, illegible/inaccessible output, and high-stakes
  (legal/medical) misinformation. The toolchain is local/offline and ships static files — minimal
  network attack surface.
- **Secrets handling.** No platform secrets are required to produce templates. Any host tokens used
  for PRs come from the human's own environment and are never written to logs, receipts, records, or
  committed files (per CLAUDE.md).
- **PII / privacy.** Templates carry placeholder fields only; no real personal data, no images of
  identifiable individuals. Comprehension checks are **anonymous and store no identifying data** —
  only an aggregate pass/total per sign/language/site/date. No human-subjects data is retained.
- **Abuse / misuse prevention.** Refuse and flag (per Hee-Lee Oss guardrails): requests for partisan/
  proselytising/deceptive signage, for legal/medical content without the expert gate, for non-open
  assets, or for signage that would surveil, target, or expose individuals. No legal/medical claim
  ships without recorded credentialed sign-off and "not advice" framing.

## Sustainability & maintenance

- **Post-delivery ownership.** Deployed signs are physical artifacts owned by the partner site; the
  open template library lives in the repo under CC-BY and is reusable indefinitely with no dependence
  on Hee-Lee Oss staying online (files, not a service).
- **Source freshness.** Safety/public-health signs carry their source + date; a recurring maintenance
  task re-checks cited official sources and re-versions signs when guidance changes.
- **Toolchain maintenance.** The maintainer keeps fonts, pictogram sets, and the renderer current with
  font/script updates and reviewer rotation alive; deterministic output keeps changes auditable.
- **Outcome tracking.** A lightweight dashboard tracks deployed + understood counts per site and
  language over time, so impact stays visible after the active push ends.
- **Wind-down.** If a partner relationship ends, deployed signs remain usable; the library and
  provenance records persist; in-flight high-risk items without sign-off are held or withdrawn.

## Open questions

- Which **partner site** is secured first — a free clinic, a shelter, or a school — and what is its
  actual priority sign set and language mix? (Blocks M0 exit.)
- Which **rendering toolchain** best balances RTL/complex-script shaping fidelity, deterministic
  output, offline operation, and reviewable diffs (HTML/CSS-to-PDF vs SVG vs a typesetting engine)?
- What **reading-level ceiling** and which plain-language metric are right across languages (grade
  level is English-centric; what is the cross-lingual equivalent)?
- What **credential bar** clears each high-risk gate — which attorney qualification per jurisdiction
  for legal content, and which clinician/authority for medical content?
- For **comprehension checks**, what minimum sample size and pass threshold per sign are credible
  without becoming burdensome human-subjects research?
- Should the project **contribute its own open pictogram set** (CC0/CC-BY) or rely on an existing one,
  and how does that relate to the `open-pictograms` Hee-Lee Oss project?
- Should **Braille/tactile** signage and **digital/dynamic** variants be in-scope later or split into
  sibling projects?
- How is **fillable content** best constrained so non-designers cannot accidentally break
  accessibility, layout, or translation?

## References

- `C:\code\hee-lee-oss\CLAUDE.md` — Hee-Lee Oss work rules, lanes, quality bar, refusal guardrails.
- `C:\code\hee-lee-oss\docs\good-deed-definition.md` — good-deed criteria and risk tiers.
- `C:\code\hee-lee-oss\packages\schema\src\schemas.ts` — Task JSON schema.
- `C:\code\hee-lee-oss\planning\ROADMAP.md` — portfolio roadmap (this project: Track 4).
- WCAG 2.x — contrast (1.4.3/1.4.11) and text-alternative (1.1.1) principles applied to print.
- ISO 7001 — public-information symbols (graphical symbol *concepts* for wayfinding).
- SIL Open Font License (OFL) and the Noto font family — open, broad-script typefaces.
- Creative Commons license suite (CC-BY-4.0, CC0-1.0) and Public Domain.
- WHO / national & regional public-health authorities — official safety/health source guidance.

---

## Appendix A — Improvements applied

The following 25 specific improvements were identified against the first draft and are **applied** in
the body above. Each names the change and where it landed.

1. **Outcome metric reframed from downloads to "deployed + understood."** The headline metric is signs
   *deployed at real sites and comprehended by target readers* (Success metrics table + DoS §d), not
   template counts — closing the classic "we made assets nobody uses" trap.
2. **Honest risk re-tiering.** The proposal's "low" was made precise: translation → **medium**,
   legal/medical → **high** (Quality, review & risk gates). Calling everything "low" would have been
   dishonest given translation and safety hazards.
3. **High-risk legal/medical gate fully specified.** Mandatory licensed-attorney (legal) / clinician
   (medical) sign-off *before ship*, "informational, not advice" framing on the sign, and
   jurisdiction-sourcing — recruited *before* any high-risk sign ships, else declined (gates + roadmap M3).
4. **License gate extended to fonts and pictograms, not just text.** Because a sign redistributes its
   glyphs and icons, "unknown = excluded" now covers typefaces and symbols, with an `ATTRIBUTIONS`
   bundle per `dist/` (Data, licensing & compliance).
5. **RTL + complex-script correctness elevated to a render problem.** Added HarfBuzz-class shaping +
   Noto fonts and a rule that "translated ≠ shipped until the *rendered* sign is confirmed by a native
   reader" (pipeline step 4, key decisions, risks).
6. **Partner-gap honesty + hard M0 gate.** "Deployment site: TO BE SECURED," `verifiedNeed=false` for
   deploy tasks, and a blocking partner-securing prerequisite with kill/pivot criteria (Problem,
   roadmap M0).
7. **Reproducible comprehension-check method.** Defined sample size (≥5), the question asked, the
   pass rule (no safety-relevant misreading), and a fixed denominator/date — so the outcome is
   measurable, not vibes (Success metrics).
8. **Automated accessibility linter as a ship gate.** Concrete enforceable thresholds (contrast ≥4.5:1,
   min type size, approved typeface, reading-level ceiling, required pictogram) that block ship
   (Success metrics + gates + M1).
9. **Grayscale / low-ink variant treated as first-class.** Because under-resourced orgs print B&W,
   every template ships colour *and* grayscale, and grayscale legibility is explicitly tested (scope,
   pipeline, risks).
10. **Dual paper sizes (A4 + US-Letter).** Avoids excluding either hemisphere's printers; baked into
    outputs and the render check (architecture, gates).
11. **Fillable-field guard-rails.** `fillableFields` with `maxLen`/type and constrained layout so a
    non-designer cannot break accessibility/translation when adding room names/hours (data model,
    risks, open questions).
12. **Non-partisan / no-proselytising rule made explicit + routed.** Civic-touching ("your rights")
    content is forced into the high-risk legal gate rather than editorialised (compliance, non-goals,
    risks).
13. **Privacy stance for a low-PII project still stated.** Placeholder-only fields, no identifiable
    people, anonymous aggregate-only comprehension data (compliance, Security & privacy).
14. **Safety content must paraphrase an official source.** `sourceCitation` is required for safety
    signs, with source + retrieval date, and a content reviewer checks the paraphrase (pipeline,
    compliance, data model).
15. **Source-freshness maintenance loop.** Safety signs carry source + date and a recurring task
    re-checks official sources so signs don't silently go stale (sustainability, risks, M3).
16. **Cold-start set forced to exercise hard paths.** M0 set must include ≥1 non-Latin/RTL script and
    a safety sign — not 6 easy English text signs (roadmap M0) — mirroring the exemplar's anti-trivial rule.
17. **Deterministic rendering for reviewable diffs.** Same inputs → identical output, so reviewers can
    diff template changes (architecture, key decisions).
18. **Reuse of adjacent Hee-Lee Oss projects called out.** `open-pictograms`, `easy-read-plus`,
    `emergency-phrasebooks`/`vital-info-translations`, `translation-memory-commons`,
    `open-accessible-fonts` — avoids duplication and an icon-set fork (Dependencies).
19. **Glossary / translation memory for cross-sign consistency.** Shared TM so "Exit" / "Registration"
    render identically across the whole library and languages (scope, catalog component, pipeline).
20. **Offline, no-telemetry, files-not-services decision.** Explicitly no SaaS/accounts/telemetry so
    the artifact survives Hee-Lee Oss and respects org constraints (key decisions, non-goals, sustainability).
21. **Render-fidelity human check distinct from a11y check.** Separate gate for clipped glyphs / broken
    shaping / off-page text across paper×ink (pipeline step 6, gates, Success metrics).
22. **Reviewer roles split by competency.** Native-speaker (translation), accessibility, and
    content/source reviewers are distinct pools with rotation (governance) — not one generic reviewer.
23. **Translation-correction-rate + meaning-changing-errors→0 metric.** Tracks *how* translation fails
    and forbids shipping meaning-changing errors (Success metrics), paralleling the exemplar's error taxonomy.
24. **Refusal guardrails instantiated for this project.** Concrete refuse-and-flag list (partisan,
    ungated legal/medical, non-open assets, surveillance/targeting) tying CLAUDE.md to this domain
    (Security & privacy).
25. **Sustainability + wind-down made concrete.** Who owns deployed signs, how outcomes stay tracked,
    and how in-flight high-risk items are held/withdrawn if a partner exits (Sustainability & maintenance).

## Review sign-off

**Reviewed against:** the PLAN_SPEC 17-section structure, `CLAUDE.md` (lanes, quality bar, refusal
guardrails), `good-deed-definition.md` (5 criteria + risk tiers), the task schema, and the task's
guardrails (license/provenance, privacy/PII, non-partisan, high-risk legal attorney gate).

**Completeness:** All 17 required H2 sections are present and in order. The five good-deed criteria are
satisfied: (1) tangible public benefit — accessible multilingual signage for vulnerable people in
clinics/shelters/schools; (2) freely available — CC-BY content, MIT tooling, open fonts/pictograms;
(3) no primary for-profit benefit — beneficiaries are under-resourced nonprofits and the people they
serve; (4) no harm/discrimination/misinformation — native-review, expert gates, non-partisan rule,
official-source paraphrase; (5) executable by AI sessions with the required human/expert review.

**Correctness fixes applied during review:**
- Confirmed every `TASKS.md` task carries all schema-required fields and that the example JSON
  validates against `taskSchema` (no `additionalProperties`; enums respected; `acceptanceCriteria`
  non-empty; donated tasks omit `fundedBudgetUsd`).
- Verified `verifiedNeed=false` on all deployment-dependent tasks (no partner secured) and `true` only
  on channel-independent artifacts (design system, schema, asset clearance).
- Reconciled the "low risk" proposal label with reality by tiering translation as medium and
  legal/medical as high, with the attorney/clinician gate enforced and the high-risk path kept out of
  the default flow until experts are recruited.
- Ensured licensing is conservative end-to-end: content CC-BY-4.0, code MIT, fonts/pictograms retain
  their own open licenses, and a per-bundle `ATTRIBUTIONS` file makes downstream CC-BY compliance trivial.

**Outstanding human decisions** (also in Open questions): pick the first partner site; choose the
rendering toolchain; set the cross-lingual reading-level metric; define the per-jurisdiction attorney
and clinician credential bars for the high-risk gate.

**Verdict:** Approved as a Draft (v0.1.0) baseline. Safe to begin M0 channel-independent work (design
system, schema, asset clearance) immediately; **deployment work is blocked** until a partner site is
secured.
