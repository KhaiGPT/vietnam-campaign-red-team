# Vietnam Campaign Red Team

A Codex skill for checking whether a campaign is actually ready for Vietnam.

It reviews copy, visuals and campaign ideas for:

* awkward Vietnamese
* cultural mistakes
* weak localisation
* off-brand execution
* generic “could run in any SEA market” creative
* obvious social/backlash risks

It then gives you:

* a 0–100 readiness score
* what works
* what is risky
* what to fix first
* `SHIP` / `HUMAN REVIEW` / `BLOCK`

## Install

Copy the skill into your Codex skills folder:

```bash
mkdir -p ~/.codex/skills
cp -R vietnam-campaign-red-team ~/.codex/skills/
```

Or install it at project level:

```bash
mkdir -p .agents/skills
cp -R vietnam-campaign-red-team .agents/skills/
```

No backend or database required.

## How-tos

### Review a social post

```text
Review this Facebook post for Vietnam.

Check the Vietnamese copy, tone and whether anything feels awkward or overly translated.
```

### Review a design

```text
Red-team this creative for Vietnam.

Check the text, imagery, cultural references and whether it actually feels locally made.
```

### Review a campaign

```text
Review this campaign before launch in Vietnam.

Objective: drive Canva AI adoption
Audience: young professionals
Assets: attached

Tell me what works, what could go wrong and whether you would ship it.
```

### Check localisation quality

```text
This was adapted from a global campaign.

Tell me where the localisation feels genuine vs where it feels like simple translation.
```

### Check copy only

```text
Does this Vietnamese copy sound natural?

Don't rewrite everything. Only flag lines that actually need fixing and give better options.
```

### Check cultural accuracy

```text
Review this visual for Vietnamese cultural accuracy.

Separate factual mistakes from subjective creative opinions.
```

### Check backlash risk

```text
Red-team this campaign for possible social backlash in Vietnam.

Only flag realistic risks. Don't manufacture controversy.
```

### Compare two versions

```text
Compare these two Vietnam campaign versions.

Which one feels more locally relevant and why?
```

### Review an event idea

```text
Review this launch event concept for Vietnam.

Check whether the theme, experience and takeaways feel memorable or generic.
```

### Review a whole campaign set

```text
Review these 6 assets as one campaign.

Look for inconsistent tone, weak localisation, repeated creative problems and anything that should block launch.
```

## Improving it

The easiest way to make the skill better is to feed it better examples.

Add:

* good Vietnam campaigns
* bad localisation examples
* approved brand copy
* campaigns that got criticised
* examples where the skill made the wrong call

When it gets something wrong:

```text
bad output
→ identify why
→ update rule/reference
→ add an eval case
→ test again
```

You can also add brand-specific context such as tone, audience, previous campaigns and approved terminology.

## Later

If the skill proves useful, the same logic can later sit inside:

* a Canva App
* a campaign approval workflow
* a brand-specific marketing agent
* a multi-market localisation checker

For now, the skill itself is enough for a working demo.
