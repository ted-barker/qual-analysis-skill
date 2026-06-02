# qual-analysis

A Claude skill for qualitative data analysis — analysing interview transcripts, coding open-text survey responses, extracting and verifying quotes, identifying themes, and turning raw qual data into structured findings.

## What it does

Qualitative analysis is a thinking process. The researcher does the thinking; this skill does the doing — with the researcher checking the work at every stage. The skill runs as a five-stage process with mandatory check-ins between stages:

| Stage | What it does |
|---|---|
| **0. Orient** | Identify input type, sample, goal, approach, output |
| **1. Read & summarise per participant** | Per-participant summary — no coding yet |
| **2. Tag (open coding) per participant** | Descriptive in-vivo codes per participant + master tag list |
| **3. Cluster tags into theme candidates** | Group related tags; no theme prose yet |
| **4. Generate themes** | Write themes from confirmed clusters with shape, evidence, quotes, implications |

Default behaviour: stop and check in after every stage. Researcher confirms or corrects before moving on.

## When to use

Apply when sharing a transcript, CSV, text file, or any other source containing participant or user responses. Handles:

- Inductive and deductive coding
- Evidence-shape classification
- Observed-vs-self-reported distinction
- Absence-as-evidence detection
- Quote extraction and verification

## Where this fits in the qual chain

```
qual-analysis → ux-insights → translator → anti-ai-rewrite → doc-audit
```

Run `anti-ai-rewrite` only on translator output (audience-facing prose), not on raw qual-analysis output — the structured tables here are meant to look designed and would be incorrectly flagged for structural over-optimisation.

## Install

Drop the skill into your Claude skills directory (e.g. `~/.claude/skills/qual-analysis/`) or invoke directly via the Skill tool.

## License

MIT — see [LICENSE](LICENSE).
