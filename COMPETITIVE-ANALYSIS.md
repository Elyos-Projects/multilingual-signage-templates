# Competitive + Improvement Analysis — `multilingual-signage-templates`

> Scope: open, translatable, accessible, print-ready signage/wayfinding templates for clinics,
> shelters, schools, public services and emergencies, with open pictograms. Reviewed against
> `PLAN.md` v0.1.0 + `TASKS.md` (M0–M3). Web-grounded competitor research with cited sources.
> Author: research agent. Date: 2026-06-29.

---

## 1. Correctness & completeness review of PLAN.md

The plan is unusually strong: 17 sections, an honest partner gap, outcome-over-output metrics,
and three correctly-identified hazards (translation accuracy, asset licensing, high-stakes
legal/medical). The risk re-tiering (translation → medium, legal/medical → high, expert-gated) is
right and rare. Below are the substantive correctness findings, ordered by importance.

**(A) ARASAAC and the NonCommercial trap — the single most important sourcing finding.** The most
attractive multilingual pictogram set on the planet for this exact use case (clinics, hospitals,
elder care, signage, ~5,000 symbols, names translated into 17+ languages including Arabic) is
**ARASAAC** — but it is licensed **CC BY-NC-SA**
([ARASAAC via Open Symbols](https://www.opensymbols.org/repositories/arasaac);
[Global Symbols](https://globalsymbols.com/symbolsets/arasaac)). The **NC (NonCommercial)** and
**SA (ShareAlike)** clauses are *incompatible* with the plan's stated "compatible with CC-BY
redistribution" hard gate. The plan's rule "Unknown, 'all rights reserved,' or NC/ND terms that
conflict with CC-BY output → excluded" is correct and *catches this*, but the plan never names
ARASAAC. Because contributors will be powerfully tempted to reach for ARASAAC (it is the obvious
first hit for "multilingual AAC pictograms"), the plan should add ARASAAC to an **explicit
named-exclusions list** with the reason ("NC conflicts with CC-BY commercial redistribution; SA
would force the whole bundle to CC-BY-SA"). This is a correctness gap, not a wording nit: a
well-meaning agent that pulls ARASAAC would silently violate the licensing gate.

**(B) ISO 7001 / ISO 7010 — concept vs. drawing distinction is right but under-specified, and a
safety-colour gap exists.** The plan correctly states ISO 7001 *concepts* are public-information
symbols but any specific drawing must be independently open-licensed (the standard itself is
paywalled at CHF 227, 177 registered symbols;
[ISO 7001:2023](https://www.iso.org/standard/77442.html);
[Wikipedia](https://en.wikipedia.org/wiki/ISO_7001)). Good. **But** the plan's accessibility/render
linter checks contrast, size, typeface, reading level, and "presence of a pictogram" — it does
**not** check **safety-colour semantics**. Safety signage is governed by **ISO 3864** (red =
prohibition, yellow = warning, blue = mandatory; green = safe-condition/emergency-escape)
([ISO 3864-1](https://www.iso.org/standard/51021.html);
[Seton](https://www.seton.com/iso-3864-regulations)), and emergency-exit iconography diverges by
jurisdiction — the **ISO 7010 green running-man** internationally vs. the US **red "EXIT"**. A
"this way → exit" sign that is correct in text but wrong in colour/convention for the deployment
country is a *safety-relevant* error the current pipeline would not catch. **Recommendation:** add
a safety-colour + jurisdiction-convention rule to the design system and a check to the linter for
any `category: safety-public-health` or exit/egress wayfinding sign.

**(C) "Accessibility" is claimed broadly but ADA tactile/Braille is silently out of scope.** The
plan enforces WCAG-style contrast (≥4.5:1 / ≥3:1) and minimum type size. But ADA-compliant signage
for permanent rooms additionally requires **tactile raised characters + Grade 2 Braille**,
non-glare finish, mounting **48–60 inches** to baseline, and character heights 5/8"–2"
([US Access Board, Chapter 7](https://www.access-board.gov/ada/guides/chapter-7-signs/)). A
print-on-office-printer paper sign is inherently **not** ADA-tactile-compliant. The plan defers
Braille/tactile to an open question (good), but since the project markets "accessible" signage to
clinics/schools (regulated US environments), it should **state the limitation explicitly in the
usage docs** ("these are visual-access aids, not ADA-compliant permanent room signage") so a
partner does not assume legal compliance it does not have.

**(D) Contrast metric mismatch: WCAG luminance ratio vs. print LRV, and viewing distance.** The
plan applies WCAG 1.4.3 "4.5:1" to print. WCAG contrast is a screen-luminance construct; ADA print
guidance uses **light-reflectance-value (LRV) ~70% differential** under ambient lighting, and ink
mode (the plan's grayscale/low-ink variant) materially changes measured contrast on paper. Also,
signage legibility is fundamentally a **viewing-distance** problem — a fixed `minSizePt` is
insufficient without a distance assumption (rule of thumb ~ character height scales with reading
distance). **Recommendation:** the design system should specify (a) a print-validated contrast
method (not just a CSS-computed ratio), explicitly re-checked on the grayscale variant, and (b) a
size-by-viewing-distance table rather than a single minimum point size.

**(E) Plain-language paraphrase of safety guidance can itself introduce meaning errors.** The
pipeline requires safety signs to "faithfully paraphrase an official source" with a content
reviewer checking against the source. This is correct in spirit, but paraphrasing WHO/health-
authority text to plain language is exactly where meaning drifts (a documented patient-safety
hazard — e.g. the Épinal radiotherapy mistranslation overdoses;
[Excel Translations](https://exceltranslations.com/translation-errors-impact-patient-safety/)).
**Recommendation:** add **back-translation** (target → source by an independent reviewer) for
safety/medical strings as a concrete check, and require the source citation + retrieval date to be
*rendered on or with the sign* (the data model has `sourceCitation` but the DoS doesn't require it
to be visible).

**(F) Reading-level metric is English-centric — already flagged.** The plan honestly lists this as
an open question. Worth elevating: Flesch-Kincaid-style grades do not transfer across scripts;
consider a language-agnostic proxy (sentence length + concrete-imperative checklist + native-
reviewer judgment) rather than a numeric grade for non-English.

**Completeness:** All 17 H2 sections present. Schema/`verifiedNeed=false`-until-partner discipline
is correct. Determinism-for-reviewable-diffs is a good call. The main *additions* needed are:
named-exclusions list (A), safety-colour/jurisdiction check (B), explicit ADA-tactile disclaimer
(C), print-contrast + distance method (D), and back-translation for safety strings (E).

---

## 2. Competitive landscape (researched, cited)

| Competitor / source | What it is | Strengths | Weaknesses for this use case |
|---|---|---|---|
| **AIGA / DOT Symbols** | 50 PD transportation/wayfinding pictograms (Cook & Shanosky, 1970s) | **Public domain**, universal, battle-tested in transit | Only 50 symbols; transport-centric; no clinic/shelter/school coverage; no multilingual *text*; no print templates ([AIGA](https://www.aiga.org/resources/symbol-signs); [SEGD](https://segd.org/resources/aiga-dot-symbols-for-transportation/)) |
| **ISO 7001 / ISO 7010** | 177 registered public-info symbols; 7010 safety symbols | Authoritative, internationally recognized *concepts* | Standard + drawings are **paywalled/ISO-copyright** (CHF 227); cannot ship the official artwork; concepts only ([ISO 7001:2023](https://www.iso.org/standard/77442.html)) |
| **ARASAAC** | ~5,000 AAC pictograms, 17+ languages, used in hospitals/signage | Huge, multilingual, accessibility-/low-literacy-oriented | **CC BY-NC-SA — unusable** under a CC-BY redistribution gate (NC + SA conflict) ([Open Symbols](https://www.opensymbols.org/repositories/arasaac)) |
| **The Noun Project** | ~10M icons; mixed CC BY + paid royalty-free + some PD | Enormous coverage; some genuinely CC-BY/PD | **Mixed licensing** — must filter to CC-BY/PD only; attribution burden; easy to grab a paid/RF icon by mistake ([pricing](https://thenounproject.com/pricing/); [licenses](https://help.thenounproject.com/hc/en-us/articles/200509798)) |
| **Google Material Symbols** | Open icon system, SVG, ~3,000+ glyphs | **Apache-2.0** (cleanly open), consistent, free, easy to embed ([GitHub LICENSE](https://github.com/google/material-design-icons/blob/master/LICENSE)) | UI/app-oriented iconography, not public-information/safety pictograms; not designed for legibility at signage distance |
| **UN OCHA Humanitarian Icons** | ~500 humanitarian icons | Free, domain-relevant (shelter, water, relief), on ReliefWeb + Noun Project; attribution "Source: OCHA" ([ReliefWeb](https://reliefweb.int/report/world/world-humanitarian-and-country-icons-2012)) | Crisis-response framing; license should be verified per-icon (CC-BY commonly cited but confirm) |
| **UNHCR Humanitarian Font** | Icon font of humanitarian symbols, built on Font Awesome | **CC BY 3.0** (confirmed on source), directly reusable ([unhcr.github.io/Humanitarian-Font](https://unhcr.github.io/Humanitarian-Font/)) | Limited set; font-glyph form factor; humanitarian-specific |
| **IOM (UN Migration)** | Migrant-communication guidance + info hubs | Authoritative guidance: translate, simplify, use pictograms/visuals for low-literacy ([IOM G-06](https://eca.iom.int/resources/micic-guidelines-action-g-06-communicate-effectively-migrants)) | No open downloadable pictogram/sign **kit**; brand guidelines proprietary |
| **Legible London / Bristol Legible City** | Municipal pedestrian wayfinding systems | Gold-standard design patterns, evidence-based ([TfL](https://tfl.gov.uk/info-for/boroughs-and-communities/legible-london); [Wikipedia](https://en.wikipedia.org/wiki/Legible_London)) | **Proprietary/commercial** — not an open, reusable, multilingual kit; city-scale, not small-org print |

**Synthesis of the landscape gap.** There are excellent open *icon libraries* (Material Symbols,
AIGA/DOT, OCHA, UNHCR), excellent *concept standards* (ISO 7001/7010), and excellent *municipal
design systems* (Legible London) — but **no open project combines (a) accessible, print-ready
sign templates, (b) native-reviewed multilingual content across RTL/complex scripts, (c) clean
CC-BY/open-asset provenance, and (d) a deployment + comprehension-validation loop** aimed at small
clinics/shelters/schools. The strongest substitutes are humanitarian icon sets, which are
icon-only and crisis-framed, not fillable accessible bilingual *signs* with a translation-accuracy
gate.

---

## 3. Gaps we can fill

1. **The "last mile" no one ships: a finished, fillable, print-ready *sign*** — not an icon, not a
   standard, not a design treatise. A non-designer downloads, fills room name/hours, prints A4 or
   Letter, in colour or low-ink grayscale.
2. **Translation *accuracy* as a first-class, gated property** — native review + (proposed)
   back-translation for safety strings. Competitors ship icons or English templates; none guarantee
   safety-correct translations.
3. **RTL + complex-script *render* correctness** (HarfBuzz-class shaping + Noto/OFL). Most template
   libraries break Arabic joining / Devanagari conjuncts; "translated ≠ shipped until rendered
   correctly" is a genuine differentiator. Noto's OFL coverage across Arabic/Bengali/Devanagari is
   exactly the right backbone ([Noto fonts](https://en.wikipedia.org/wiki/Noto_fonts)).
4. **Provenance-clean bundles** — a per-`dist/` `ATTRIBUTIONS` file so any downstream org complies
   with CC-BY by simply redistributing. Solves the Noun-Project/ARASAAC licensing minefield *for*
   the user.
5. **Outcome validation** — comprehension checks with native + low-literacy readers. No competitor
   measures whether the sign is *understood*; they measure downloads or ship a style guide.
6. **Grayscale/low-ink as first-class** — under-resourced orgs print B&W; nobody else treats this
   as a ship gate.
7. **A curated mapping from open icon sets → sign types** (Material Symbols + AIGA/DOT + OCHA/UNHCR
   for humanitarian concepts), saving every small org from re-doing license clearance.

---

## 4. Differentiators to win

- **"Deployed and understood," not "designed."** The headline metric is comprehension at a real
  partner site — structurally different from icon libraries and template galleries.
- **Safety-accuracy gating** (native review + source-paraphrase check + proposed back-translation),
  grounded in the documented patient-safety harm of mistranslation.
- **Render-correct RTL/complex scripts**, verified by a native reader on the *rendered* output.
- **License-clean by construction** — the project does the asset-clearance work (incl. the ARASAAC
  trap) so users never have to.
- **Files, not a service** — offline, no accounts, no telemetry; survives the project.
- **Dual paper × dual ink × multi-script** matrix as a hard render gate — a breadth of "actually
  prints correctly" that ad-hoc Canva/Visual.ly templates don't guarantee.

---

## 5. Claude API leverage — where it helps, and where it must NOT decide

Claude (Anthropic; default `claude-opus-4-8`) is a strong *drafting and triage* engine here, in the
donated lane (human runs their own agent) and optionally a small funded-lane batch step. Use it to
**produce candidates for human review**, never to decide a safety-critical fact.

**High-leverage, allowed (with human gate):**
1. **Source-content drafting** — turn an official safety/health source into plain-language,
   short-imperative candidate strings at a capped reading level, *with the citation attached*. Human
   content reviewer checks against the source. Adaptive thinking on; structured output to emit the
   sign-spec JSON directly (`output_config.format` + the schema) so drafts validate against
   `taskSchema`.
2. **Translation *drafts*** keyed to the message catalog — high-throughput first passes across many
   languages. The **Batch API (50% cost, async)** is ideal for fanning out one-string-×-one-language
   units; **prompt caching** the glossary/TM + style guide as a stable prefix keeps per-call cost
   and term-consistency high. **Every draft is mandatory native-reviewed before it can ship.**
3. **Pictogram matching / sign-type mapping** — propose which open icon (from the cleared set) fits
   a sign concept, and draft alt-text/usage notes. Human verifies fit *and* license.
4. **Layout/template assistance** — generate deterministic template/CSS scaffolding for the
   renderer, fillable-field constraints (`maxLen`, type), and the A4/Letter × colour/grayscale
   variants.
5. **a11y + render triage (vision)** — read a rendered PDF/PNG and *flag* likely clipped glyphs,
   broken RTL joining, low apparent contrast, or off-page text for a human to confirm. A
   pre-screen, not the gate.
6. **License/provenance assistant** — draft `ATTRIBUTIONS` entries (SPDX id, source URL, retrieval
   date) for human verification.

**Claude must NOT be the deciding authority on:**
- **Translation accuracy for safety-critical signage** — a confidently-wrong MT string is the core
  harm; native/fluent human review is non-optional, and no raw MT reaches a printable template.
- **Pictogram license verification** — license status is a legal fact a human verifies against the
  source; do not trust a model's license claim (the ARASAAC NC trap is exactly this failure mode).
- **Accessibility/safety-colour conformance** — contrast/size/ISO-3864 semantics are
  measured/standard-checked, not vibe-judged by a model.
- **Cultural appropriateness** — native-speaker/cultural reviewer decides; the model only flags.
- **High-stakes legal/medical content** — the credentialed-expert (attorney/clinician) gate is
  mandatory; the model neither writes nor signs off such content.

This split keeps Claude on the *throughput* side (drafts, fan-out, triage, scaffolding) and humans
on the *correctness* side (accuracy, licenses, accessibility, culture, legal/medical) — consistent
with CLAUDE.md guardrails.

---

## 6. Ten concrete optimizations

1. **Add a named-exclusions list to `research-001`** — ARASAAC (CC BY-NC-SA), Noun-Project paid/RF
   icons, ISO official artwork, all-rights-reserved fonts — each with the reason. Prevents the most
   likely licensing violation.
2. **Add ISO 3864 safety-colour + jurisdiction-convention rules** to the design system and a check
   to the a11y linter for safety/egress signs (red/yellow/blue/green semantics; ISO-7010 green
   running-man vs. US red EXIT).
3. **Adopt a concrete open-icon stack**: Material Symbols (Apache-2.0) for generic wayfinding/
   operational + AIGA/DOT (PD) for universal facilities + UNHCR Humanitarian Font (CC BY 3.0) /
   OCHA for humanitarian concepts — and verify each per-icon. Map to sign types in `data-002`.
4. **Add back-translation** for safety/medical strings (independent target→source reviewer) to the
   medium-risk review step; require `sourceCitation` to render on/with the sign.
5. **Replace single `minSizePt` with a viewing-distance size table** and a **print-validated
   contrast method** re-checked on the grayscale variant (not just a CSS-computed WCAG ratio).
6. **Ship an explicit "not ADA-tactile-compliant / visual-access aid" disclaimer** in the usage
   docs; scope Braille/tactile as a sibling effort.
7. **Use the Batch API + prompt-cached glossary/TM** for translation-draft fan-out (one
   sign×language = one task), cutting cost ~50% while holding term consistency — drafts still
   native-reviewed.
8. **Emit sign-spec JSON via structured outputs** so authoring/translation drafts validate against
   `packages/schema` automatically; reject malformed drafts before review.
9. **Add a Claude-vision render pre-screen** that flags clipped glyphs / broken shaping / off-page
   text on rendered PDFs as a fast first pass before the human render-fidelity gate.
10. **Define the cross-lingual plain-language proxy now** (sentence-length cap + concrete-imperative
    checklist + native-reviewer sign-off) so the reading-level gate is enforceable beyond English.

---

## 7. Parallel & perpendicular spin-offs

- **`open-pictograms` (parallel, tight coupling)** — this project's curated, license-cleared,
  sign-type-mapped icon set (Material/AIGA/OCHA/UNHCR + any CC0 originals) is the natural seed for a
  shared Hee-Lee Oss open-pictogram library. Resolves the plan's open question about contribute-vs-reuse:
  *contribute the mapping + any gaps under CC0, reuse cleared upstream sets.*
- **`vital-info-translations` / `emergency-phrasebooks` (parallel)** — share the message catalog,
  glossary/TM, and native-reviewer pool. Safety/public-health strings authored here feed both;
  emergency-phrasebook strings become emergency *signs*.
- **`translation-memory-commons` (perpendicular infrastructure)** — the glossary/TM built here is a
  reusable cross-project asset; "Exit/Registration/Wash your hands" render identically everywhere.
- **`community-resource-maps` (perpendicular)** — wayfinding signs + maps share pictograms and the
  "you-are-here / this-way" vocabulary; a shelter map and shelter signage should look like one system.
- **Reusable `signage-generation engine` (spin-off product)** — the deterministic content+catalog+
  template→PDF/SVG renderer with HarfBuzz shaping, a11y linter, and ATTRIBUTIONS emitter is valuable
  *standalone* to any org generating multilingual print artifacts (not just signage).
- **An MCP server (`signage-mcp`)** — expose tools like `render_sign(signId, lang, paper, ink)`,
  `lint_accessibility(template)`, `check_asset_license(assetId)`, `lookup_glossary(term, lang)`,
  and `match_pictogram(concept)` so any agent (Claude or otherwise) can generate/validate signs
  through the agent-neutral core — fits the Hee-Lee Oss "tooling lives in `tools/`, no vendor lock-in"
  rule, with the renderer/linter as the backing implementation.

---

## 8. Open questions

1. **Which open-icon base wins for safety/wayfinding at distance** — Material Symbols (clean, open,
   but UI-shaped) vs. AIGA/DOT (PD, distance-legible, narrow) vs. commissioning CC0 originals for
   gaps? Likely a blend; needs a legibility test, not just license screening.
2. **Per-icon license verification at scale** — Noun Project and OCHA mix licenses; what is the
   workflow to verify *each* icon (not each set) and record provenance without bottlenecking?
3. **Jurisdiction model for safety conventions** — how does the project encode "this sign's exit
   colour/convention depends on the deployment country" in the schema, and who owns that mapping?
4. **Cross-lingual reading-level metric** — what concrete, reviewer-usable proxy replaces grade
   level across scripts (and who validates it per language)?
5. **Back-translation cost/capacity** — is independent back-translation feasible for every safety
   string given the already-flagged reviewer-capacity bottleneck in rarer languages?
6. **ADA / local-code exposure** — do any partner sites *need* legal compliance (tactile/Braille,
   mounting) that paper signs can't provide, and does that change scope or just the disclaimer?
7. **First partner site + its priority sign set and language mix** — still the M0 blocker; it
   determines which scripts must render first and which safety messages matter.
8. **CC0 vs CC-BY for project-originated pictograms** — CC0 maximizes downstream reuse and avoids
   attribution-chaining; does the project standardize on CC0 for its own icons?

---

### Sources
- AIGA Symbol Signs — https://www.aiga.org/resources/symbol-signs ; SEGD — https://segd.org/resources/aiga-dot-symbols-for-transportation/
- ISO 7001:2023 — https://www.iso.org/standard/77442.html ; https://en.wikipedia.org/wiki/ISO_7001
- ISO 3864-1 safety colours — https://www.iso.org/standard/51021.html ; https://www.seton.com/iso-3864-regulations
- ARASAAC license (CC BY-NC-SA) — https://www.opensymbols.org/repositories/arasaac ; https://globalsymbols.com/symbolsets/arasaac
- The Noun Project pricing/licensing — https://thenounproject.com/pricing/ ; https://help.thenounproject.com/hc/en-us/articles/200509798
- Google Material Symbols (Apache-2.0) — https://github.com/google/material-design-icons/blob/master/LICENSE
- UN OCHA Humanitarian Icons — https://reliefweb.int/report/world/world-humanitarian-and-country-icons-2012 ; https://thenounproject.com/ochavisual/collection/ocha-humanitarian-icons/
- UNHCR Humanitarian Font (CC BY 3.0) — https://unhcr.github.io/Humanitarian-Font/
- IOM communicate-with-migrants guidance — https://eca.iom.int/resources/micic-guidelines-action-g-06-communicate-effectively-migrants
- Legible London — https://tfl.gov.uk/info-for/boroughs-and-communities/legible-london ; https://en.wikipedia.org/wiki/Legible_London
- Noto fonts (OFL, broad script coverage) — https://en.wikipedia.org/wiki/Noto_fonts
- ADA signage (tactile/Braille/mounting/contrast) — https://www.access-board.gov/ada/guides/chapter-7-signs/
- Translation errors & patient safety — https://exceltranslations.com/translation-errors-impact-patient-safety/
