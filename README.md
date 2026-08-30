# Vietnam Campaign Red Team

An Agent Skill for reviewing marketing campaigns before they launch in Vietnam.

It acts like a **localisation red team** rather than a translator: reviewing Vietnamese copy, creative assets, campaign concepts and activations for language quality, cultural accuracy, local relevance, brand fit and potential backlash.

The core question it tries to answer is:

> **Would a strong Vietnam country marketing team confidently approve this before it goes live?**

## What it reviews

The skill can work with:

* Vietnamese marketing copy
* Social posts and ads
* Images and design screenshots
* Campaign briefs and concepts
* Launch activations and events
* Global campaigns being adapted for Vietnam

It reviews campaigns across six dimensions:

* **Language** — correctness, naturalness, tone and translated-sounding copy
* **Cultural fit** — references, customs, history, symbolism and context
* **Visual authenticity** — whether imagery makes sense in the Vietnamese context
* **Brand fit** — whether localisation still feels like the original brand
* **Audience resonance** — whether the execution makes sense for the intended Vietnamese audience
* **Vietnam distinctiveness** — whether the campaign feels genuinely made for Vietnam rather than globally produced creative with Vietnamese decoration added

It then returns:

`SHIP` / `HUMAN REVIEW` / `BLOCK`

alongside scores, critical findings and recommended fixes.

## How it works

The skill performs several independent review passes rather than asking the model for one generic opinion.

```text
Campaign
   ↓
Vietnamese language review
   ↓
Cultural accuracy review
   ↓
Visual localisation review
   ↓
Brand + audience review
   ↓
Social/backlash red team
   ↓
Vietnam distinctiveness review
   ↓
Readiness decision
```

Every issue is also classified by evidence quality:

* **Tier A — Objective:** factual, linguistic or demonstrable errors
* **Tier B — Grounded:** supported cultural or brand judgement
* **Tier C — Subjective:** creative judgement or hypothesis

This prevents subjective opinions such as “this feels cringe” from being presented as cultural fact.

## Installation

### Codex

Copy the entire skill folder into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R vietnam-campaign-red-team ~/.codex/skills/
```

Or keep it as a project-level Agent Skill if your environment uses `.agents/skills/`:

```bash
mkdir -p .agents/skills
cp -R vietnam-campaign-red-team .agents/skills/
```

Restart/reload your agent session if necessary.

No backend, database or API key is required for the base skill.

## Usage

Attach your campaign assets and ask naturally:

```text
Red-team this campaign for Vietnam before it ships.
```

Or provide more context:

```text
Review this Canva Vietnam campaign.

Objective: Increase Canva AI adoption.
Audience: Vietnamese young professionals.

Check the attached copy and creative for localisation quality,
cultural risk and campaign readiness.
```

The skill automatically determines whether it is reviewing **copy, design, campaign strategy, or a combination of them**.

## Improving the skill

The skill is intentionally designed to improve through better context rather than more complicated infrastructure.

The highest-value improvements are:

### 1. Add real examples

Add examples of:

* campaigns that performed well locally
* campaigns that received criticism
* awkward localisation
* strong Vietnamese copy
* culturally inaccurate visuals
* campaigns approved by experienced local marketers

Positive examples matter just as much as failures.

### 2. Improve reference files

Update the files inside `/references` when you discover better rules, research or recurring failure patterns.

Avoid adding broad claims such as:

> “Vietnamese consumers prefer X.”

Prefer specific, evidence-backed guidance with clear limitations.

### 3. Add brand context

For a specific company, add:

```text
references/brand-context.md
```

Include:

* positioning
* brand voice
* target audiences
* approved terminology
* previous campaigns
* visual principles
* global vs local constraints

This substantially improves brand-fit evaluation.

### 4. Expand evals

Whenever the skill produces a bad judgement, turn that failure into an eval case.

For example:

```text
Problem:
Skill incorrectly flagged intentional slang as bad Vietnamese.

Expected:
Recognise intentional informal register and evaluate whether it fits
the stated audience instead of treating it as an error.
```

Over time, the eval set should become the main protection against the skill becoming overconfident or generic.

### 5. Use human feedback

The strongest refinement loop is:

```text
AI review
→ local marketer reviews AI judgement
→ record disagreement
→ identify why
→ update reference/rule/example
→ add eval
→ retest
```

The goal is **not to teach the model everything about Vietnamese culture**.

The goal is to progressively encode the judgement patterns that a strong local marketing team actually uses.

## Future extensions

The base version deliberately has no backend.

If the workflow proves useful, it can later become:

* a Canva App that reviews selected designs
* a campaign approval workflow
* a shared internal localisation knowledge base
* a brand-specific review agent
* a system that learns from approved/rejected campaigns
* a multi-market red-team framework for other countries

The Agent Skill should remain the core reasoning layer even if interfaces are added later.

## Philosophy

Good localisation is not:

**Global campaign + Vietnamese translation + áo dài + lotus flowers.**

Good localisation preserves what makes the brand distinctive while making the **insight, language and execution feel intentionally relevant to the market**.
