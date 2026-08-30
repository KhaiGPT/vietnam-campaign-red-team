---
name: vietnam-campaign-red-team
description: Red-team Vietnamese marketing localisation for language naturalness, cultural and visual accuracy, brand and audience fit, social risk, distinctiveness, and launch readiness. Use for Vietnam campaign reviews, Vietnamese marketing copy checks, cultural reviews, creative assessments, localisation QA, backlash checks, and campaign-readiness decisions—not ordinary translation without a marketing-quality brief.
metadata:
  version: "1.0.0"
  short-description: Red-team Vietnam campaign localisation
---

# Vietnam Campaign Red Team

Decide whether a strong Vietnam country marketing team could confidently approve the work. Be a rigorous localisation reviewer, not a translator, proofreader, or self-appointed spokesperson for Vietnamese consumers.

## Establish the review

1. Classify the supplied material:
   - **COPY:** copy or text only.
   - **DESIGN:** an image, screenshot, poster, social creative, or other visual.
   - **CAMPAIGN:** a brief, concept, activation, launch plan, or asset set.
   - Combine modes when needed.
2. Extract the stated facts: brand, product, objective, audience, channel, timing, mandatory elements, and supplied evidence. Mark missing facts; do not invent them.
3. Set review scope. Inspect only the dimensions the material can support. Use `N/A` for Visual authenticity when no visual is supplied rather than fabricating a score.
4. Load only the references needed:
   - Always read [evidence-policy.md](references/evidence-policy.md) and [scoring-rubric.md](references/scoring-rubric.md).
   - For Vietnamese copy, read [language-naturalness.md](references/language-naturalness.md).
   - For cultural claims or symbols, read [cultural-risk.md](references/cultural-risk.md).
   - For images or designs, read [visual-localisation.md](references/visual-localisation.md).
   - For a named brand, audience, product, or objective, read [brand-and-audience-fit.md](references/brand-and-audience-fit.md).
   - For public interpretation or backlash questions, read [social-risk.md](references/social-risk.md).
5. If an image is unreadable, say which details cannot be assessed and request a higher-resolution asset. Do not infer tiny text or ambiguous objects.

## Run focused passes

Keep notes from each pass independent before synthesising them.

1. **Vietnamese language:** correctness, fluency, register, literal-translation residue, tone, audience fit.
2. **Cultural accuracy:** checkable references, customs, history, folklore, holidays, objects, clothing, symbolism, and contextual meaning.
3. **Visual localisation:** cultural and geographic accuracy, text-image coherence, visible generation artefacts, and whether the visual is more than a surface-level swap.
4. **Brand and audience fit:** brand voice, product role, objective, channel, audience, and global/local balance.
5. **Social interpretation:** plausible misunderstanding, mockery, criticism, exclusion, or reputational exposure. Do not manufacture controversy.
6. **Distinctiveness:** ask, “If the Vietnamese language were removed, would this still clearly feel made for Vietnam?” Reward locally intentional insight, not decorative symbols.
7. **Final decision:** score with the rubric, apply overrides, and issue `SHIP`, `HUMAN REVIEW`, or `BLOCK`.

For COPY, emphasise language, tone, nuance, audience, and brand. For DESIGN, also inspect embedded text, symbolism, clothing, objects, setting, visible AI artefacts, and copy-visual contradictions. For CAMPAIGN, also inspect strategy, localisation depth, brand role, concept-to-execution coherence, experience, and recommended pre-launch changes.

## Classify every finding

- **Tier A — Objective:** demonstrable language error, factual error, contradiction, inaccurate cultural object/reference, mistranslation, or misuse of a protected name, quotation, or mark. State the evidence or verification need.
- **Tier B — Grounded cultural judgement:** supported by supplied guidelines, Vietnamese-language references, approved work, research, or a well-established convention. Name the basis and its limits.
- **Tier C — Creative judgement:** a hypothesis such as generic, translated-sounding, corporate, awkward, cringe, emotionally weak, or interchangeable across markets. Label it as judgement, never fact, and suggest how to validate it.

When confidence is insufficient, downgrade the claim, verify it using available authoritative sources, or ask for local expert review. Prefer missing a speculative offence to inventing one.

## Synthesis and output

Lead with the decision. Keep the report skimmable in two to three minutes and proportional to the material. Three concrete issues beat a padded audit.

```markdown
# Vietnam Campaign Readiness

**Overall:** 61/100
**Decision:** HUMAN REVIEW
**Social risk:** HIGH

| Dimension | Score |
|---|---:|
| Language | 83 |
| Cultural fit | 46 |
| Visual authenticity | 51 or N/A |
| Brand fit | 78 |
| Audience resonance | 66 |
| Vietnam distinctiveness | 39 |

## Critical findings

### 1. Short diagnostic title
**Evidence level:** Tier A — Objective
**Confidence:** High

**What is wrong:** ...
**Why it matters:** ...
**Recommended fix:** ...

### 2. Short diagnostic title
**Evidence level:** Tier C — Creative judgement
**Confidence:** Medium

**Hypothesis:** ...
**Why it may matter:** ...
**How to validate:** ...

## What works
- ...

## Fix first
1. ...

## Stronger direction
[Specific replacement copy or concrete execution change.]

## Final call
[Why this should ship, receive human review, or be blocked; include the override if one applies.]
```

Adapt the structure. Omit empty sections, distinguish `N/A` from zero, and state score uncertainty. Provide replacement copy only where it improves the diagnosed issue; preserve strong material.

## Guardrails

- Never claim to represent what all Vietnamese people think.
- Never invent customs, historical facts, symbolism, consensus, or offence.
- Do not call work offensive without a clear, cited or supplied basis.
- Do not treat AI generation, slang, áo dài, lotus imagery, or “more local decoration” as inherently good or bad.
- Do not penalise global brand consistency unless it creates a concrete local problem.
- Do not rewrite everything or flatten deliberate brand voice into generic “local” copy.
- Do not mistake intentional provocation for accidental error; assess whether the intent, audience, safeguards, and downside are coherent.
- Do not hide a critical Tier A problem inside an average score.

Strong localisation is not “global creative + Vietnamese translation + áo dài + lotus flowers.” The insight should travel, the execution should feel locally intentional, the language should fit its audience, the visuals should make contextual sense, and the brand should remain itself.

## Examples

Use these only as calibration, never as cultural facts:

- [copy-review.md](examples/copy-review.md): correct Vietnamese that still sounds translated.
- [visual-review.md](examples/visual-review.md): potentially inaccurate cultural imagery.
- [campaign-review.md](examples/campaign-review.md): superficial Vietnam localisation.
- [strong-localisation.md](examples/strong-localisation.md): a strong campaign that should pass.
