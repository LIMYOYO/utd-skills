# utd-skills

Claude Code skills for writing papers targeting **UTD24** business journals
(finance, accounting, management, marketing, operations management,
management science, information systems).

> Inspired by [`nature-skills`](https://github.com/Yuan1z0825/nature-skills),
> but redesigned around the parts of a business-school paper where AI tools
> are weakest today: **theory development**, **hypothesis grammar**,
> **regression-table rhetoric**, and **identification narratives**.

## Status

Early. **v0.1** ships one hero skill — `utd-theory-hypotheses` — plus the
plugin scaffolding. More skills land as the design is validated against real
manuscripts.

## Why a separate repo from `nature-skills`?

Business top journals are structurally different from *Nature*-family
journals. Five differences that matter for skill design:

| Dimension | *Nature*-family | UTD24 business |
|---|---|---|
| Theoretical contribution | Optional, mechanism-as-bonus | **Often the deciding factor** (AMR is theory-only) |
| Standard structure | Intro → Methods → Results → Discussion | Adds a dedicated **Theory & Hypotheses** chapter |
| Headline artifact | Multi-panel SVG figure | **Regression table** (threeparttable / estout / modelsummary) |
| Methods discourse | Reagents, sequencing, models | **Identification strategy** (IV, DiD, RDD, PSM, FE) |
| R&R cycle | 1–2 rounds, short rebuttal | 2–4 rounds, **100+ page response** common |

A Nature-style skill that polishes ≤ 30-word sentences cannot help a junior
PhD student turn "I have a story about why platforms with X behave
differently" into a defensible AMJ Theory section. That is the gap this
repo targets.

## Installation

### Claude Code (primary target)

`utd-skills` is published as a Claude Code plugin via marketplace manifest.

```bash
# Add the marketplace (one-time)
/plugin marketplace add LIMYOYO/utd-skills

# Install
/plugin install utd-skills

# Reload
/reload-plugins
```

All shipped skills become available automatically. Invoke naturally
("help me develop the theory section for this paper") or by name
("use utd-theory-hypotheses to ...").

### Codex (secondary)

Each `skills/utd-*` folder is a self-contained skill directory.

```bash
git clone https://github.com/LIMYOYO/utd-skills.git
mkdir -p ~/.codex/skills
cp -R utd-skills/skills/utd-theory-hypotheses ~/.codex/skills/
```

Restart Codex to pick up the new skill.

### Other agents / manual use

The minimum portable unit is one `skills/utd-<topic>/` directory. Copy the
whole folder — `SKILL.md` depends on `references/` files that are loaded
on demand.

## Skill index

| Skill | Status | Purpose | Trigger keywords |
|-------|--------|---------|-----------------|
| [`utd-theory-hypotheses`](skills/utd-theory-hypotheses/README.md) | Alpha (v0.1) | Build the Theory & Hypotheses chapter: construct map → mechanism → hypothesis ladder, with anti-tautology and falsifiability checks | "theory section", "hypothesis development", "build construct", "mechanism", "H1", "AMJ theory" |

### Roadmap (planned, not yet shipped)

The following skills are on the roadmap; PRs and issues welcome to shape
their scope before they land:

- `utd-regression-tables` — Stata `esttab` / R `modelsummary` → `threeparttable` LaTeX with publication-standard notes, significance stars, fixed-effects rows
- `utd-identification` — Identification-strategy prose for DiD, IV, RDD, PSM, FE, with assumption-disclosure and threat-to-validity templates
- `utd-discussion-contribution` — Discussion chapter packaging: theoretical contribution + boundary conditions + managerial/policy implications + future research
- `utd-rebuttal` — Structured response-to-reviewer letter for 100-page R&Rs, with claim-evidence alignment and risk triage
- `utd-polishing-empirical` — Empirical-paper prose polish: hedging calibration, identification verbs, robustness vocabulary
- `utd-cover-letter` — Editor cover letter and contribution paragraph
- `utd-figures-conceptual` — TikZ / matplotlib conceptual model diagrams, coefficient plots, interaction plots

## Contributing

Issues and PRs welcome. When proposing a new skill, please open an issue
first describing:

- which UTD24 subfield(s) it targets,
- what existing skill ([`nature-skills`](https://github.com/Yuan1z0825/nature-skills)
  or otherwise) does *not* already cover the same need,
- which `references/` files you anticipate and what published source each
  one is grounded in.

## License

MIT. See [LICENSE](LICENSE).

## Acknowledgements

- [`nature-skills`](https://github.com/Yuan1z0825/nature-skills) by Yizhe
  Yuan (SJTU) — the structural template and progressive-disclosure pattern.
- Anthropic Skills documentation — packaging and frontmatter conventions.
