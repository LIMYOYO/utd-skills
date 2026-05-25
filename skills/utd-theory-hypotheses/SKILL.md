---
name: utd-theory-hypotheses
description: Build or rebuild the Theory & Hypotheses chapter of a business-school manuscript targeting UTD24 journals. Use when the user has a story, mechanism intuition, or empirical results but needs to develop constructs, theorize the mechanism, and write falsifiable hypotheses grounded in existing theory. Not for polishing already-written hypotheses — use a polishing skill for that.
version: 0.1.0
author: LIMYOYO (Zeyu Lin, UofT Rotman OMS)
---

# UTD-style Theory & Hypotheses development

Use this skill when the user wants to **construct** the theory section of a
business-school manuscript, not when they want to polish existing prose.

> **Status:** v0.1 alpha. Workflow and references below are scaffolds; full
> content is being developed via grilled-design sessions against real OM,
> management, IS, and accounting papers. Expect breaking changes before v0.5.

## Core stance

- Theory is a **bridge from constructs to observable predictions**, not a
  paragraph about why the topic matters.
- A hypothesis is not a finding restated. It must be falsifiable *before*
  looking at the data.
- Existing theory enters as **a named mechanism the paper extends, bounds,
  or contradicts** — not as a citation parade.
- If the user only has results and no mechanism, expose that gap. Do not
  reverse-engineer theory from p-values.

## When to open extra files

| File | Open when |
|---|---|
| [references/intake-checklist.md](references/intake-checklist.md) | First contact with the project — extract constructs, mechanism, candidate hypotheses, and target subfield |
| [references/construct-map.md](references/construct-map.md) | Naming, defining, and operationalising constructs; checking for jingle-jangle problems |
| [references/mechanism-design.md](references/mechanism-design.md) | Articulating the causal mechanism that links X to Y; choosing mediator vs moderator framing |
| [references/hypothesis-grammar.md](references/hypothesis-grammar.md) | Writing the H1/H2/... sentences themselves — direction, conditioning, scope |
| [references/anti-patterns.md](references/anti-patterns.md) | Auditing a draft for tautology, HARK-ing, kitchen-sink hypotheses, or unsupported boundary claims |
| [references/subfield-styles/om.md](references/subfield-styles/om.md) | Target journal is M&SOM, POM, MS-OM, or Operations Research |
| [references/subfield-styles/management.md](references/subfield-styles/management.md) | Target journal is AMJ, AMR, ASQ, SMJ, JOM, OS |
| [references/subfield-styles/is.md](references/subfield-styles/is.md) | Target journal is MISQ or ISR |
| [references/subfield-styles/accounting-finance.md](references/subfield-styles/accounting-finance.md) | Target journal is JAR, JAE, TAR, RAS, JF, JFE, RFS (typically thin theory, heavy empirics) |

## Intake (required before drafting)

Capture, in writing, all of the following:

1. **Target journal(s)** and tier — drives expected theory depth.
2. **Phenomenon** in one sentence ("when X happens, Y …").
3. **Focal constructs** — predictors, outcomes, mediators, moderators,
   controls.
4. **Mechanism intuition** — *why* X leads to Y, in plain language,
   even if rough.
5. **Boundary intuition** — when the mechanism should *fail*.
6. **Existing theory candidates** the paper engages with.
7. **Evidence on hand** — pilot results, prior literature, qualitative
   observations, model derivations.

If any of items 3, 4, or 5 is missing, surface the gap before producing
hypotheses. A placeholder is acceptable; a fabrication is not.

## Workflow

1. **Construct map.** For each construct, write a one-sentence definition,
   level of analysis, prior validated measures, and a jingle-jangle check
   against the three closest existing constructs.
2. **Mechanism diagram.** Sketch the X → (process) → Y chain with named
   intermediate steps. Decide which steps are *theorised* vs *assumed*.
3. **Theoretical anchor.** Identify the existing theory the paper extends,
   bounds, or contradicts. State exactly what the prior theory predicts
   and where this paper diverges.
4. **Hypothesis ladder.**
   - Main effect (H1) — directional, falsifiable, scope-conditioned.
   - Mechanism support (H2) — mediator, moderator, or boundary.
   - Optional generalisation / asymmetry (H3+).
5. **Anti-pattern audit.** Tautology, reverse-causality vulnerability,
   HARK-ing, kitchen-sink moderators, unsupported boundary claims.
6. **Style pass.** Match the cadence and depth expected by the target
   subfield (open the corresponding `references/subfield-styles/*.md`).

## Output contract

Return, in this order:

- Construct map (table)
- Mechanism diagram (text or simple ASCII)
- Theoretical anchor paragraph
- Hypothesis statements (H1, H2, …) with one-paragraph development each
- Notes on assumptions, missing inputs, and identified risks

Do not pad with topic-importance prose. Do not cite references the user
has not provided — flag where a citation is *needed* instead.

## What this skill is not

- **Not** a literature review writer. Use a dedicated literature-review
  skill when one ships.
- **Not** an empirical-results writer. Hypotheses are written *before*
  results; results-derived hypotheses are an anti-pattern, not a workflow.
- **Not** a prose polisher. If the user has hypotheses they only want
  tightened, route them to a polishing skill instead.
