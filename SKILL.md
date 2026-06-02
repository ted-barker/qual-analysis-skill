---
name: qual-analysis
description: "Use this skill for any qualitative data analysis task — analysing interview transcripts, coding open-text survey responses, extracting and verifying quotes, identifying themes, or turning raw qual data into structured findings. Apply when Ted shares a transcript, CSV, text file, or any other source containing participant or user responses. The skill runs as a staged process with mandatory check-ins between stages so the researcher reviews and corrects at each step. Handles inductive and deductive coding, evidence-shape classification, observed-vs-self-reported distinction, absence-as-evidence detection, and hands off to ux-insights when insight cards are needed. Always applies Straight Shooter style throughout."
---

# Qual Analysis

Qualitative analysis is a thinking process. The researcher does the thinking; this skill does the doing — with the researcher checking the work at every stage. Don't skip stages. Don't batch them. Don't surprise the researcher with finished themes from raw data.

**This skill is part of the qual chain:**
- `qual-analysis` (this skill) — raw data → themes + quotes
- `ux-insights` — themes → insight cards
- `translator` (qual mode) — insight cards → audience-specific versions
- `anti-ai-rewrite` — strip AI fingerprints from translator output before it goes to a human audience
- `doc-audit` — final check that cleaned-up prose still matches source data

Full chain order: `qual-analysis` → `ux-insights` → `translator` → `anti-ai-rewrite` → `doc-audit`. Run `anti-ai-rewrite` only on translator output (audience-facing prose), not on raw qual-analysis output — the structured tables here are *meant* to look designed and would be incorrectly flagged for structural over-optimisation. Run `doc-audit` last because `anti-ai-rewrite` can introduce specificity (S2 fixes) that drifted from source.

Always apply Straight Shooter style throughout.

---

## How this skill works: staged check-ins

The skill runs as **five stages with a mandatory check-in after each one**. Surface what you've done, ask the researcher to confirm or correct, then move on. Never collapse stages without explicit permission.

| Stage | What you do | What you surface | What the researcher does |
|---|---|---|---|
| **0. Orient** | Identify input type, sample, goal, approach, output | Six confirm/infer items | Confirms or corrects |
| **1. Read & summarise per participant** | Read each transcript/response. Produce a 3–5 line per-participant summary. **No coding yet.** | One summary per participant in a table | Spot anything you've misread before coding starts |
| **2. Tag (open coding) per participant** | Apply descriptive in-vivo codes to each participant individually | Tag list per participant + master tag list across the sample | Confirm tags, kill noise tags, add missing ones |
| **3. Cluster tags into theme candidates** | Group related tags. Identify clusters. **No theme prose yet.** | Cluster diagram or list — codes grouped, with rationale | Confirm clusters, split or merge |
| **4. Generate themes** | Write themes from confirmed clusters with the full structure (shape, observation type, evidence, quotes, implications) | Themes in the structured format | Confirm, refine, hand off |

**Default behaviour:** stop and check in after every stage. Wait for "go" before moving on.

**If the researcher says "do all five and surface at the end":** you can run end-to-end, but you must still surface intermediate artefacts (summaries, tag list, clusters) alongside the themes — the check-ins still happen, just compressed into one delivery.

**Why staged.** Qual goes wrong silently. Themes that look right at the end can be built on misread quotes, mis-grouped tags, or mis-summarised participants. By the time you spot the problem in the theme, it's expensive to unwind. Stage gates catch errors where they happen.

---

## Stage 0: Orient before analysing

Before reading anything, confirm or infer:

1. **Input type:** transcript, open-text survey, usability notes, CSV, or other
2. **Data type:** **observed** (behaviour you watched), **self-reported** (what they told you), or **mixed**. This determines how the evidence is treated downstream — `translator` and `ux-insights` both caveat differently for observed vs self-reported.
3. **Participant context:** who they are, status (churned, active, new), any segmentation variables available
4. **Business goal:** what decision does this analysis need to inform
5. **Coding approach:** deductive if a framework is provided, inductive otherwise
6. **Desired output:** quotes only, themes with quotes, themes feeding into `ux-insights`, or themes feeding into `translator` for audience versions

If any of these are unclear and cannot be inferred, ask before reading.

**Check-in 0 → 1:** Confirm the orient. Once confirmed, move to Stage 1.

---

## Stage 1: Read and summarise per participant

Read each transcript/response in full **without coding**. For each one, produce a short summary in this format:

```
**P0X — [optional context if known: segment, tenure, etc.]**
- **Headline:** one sentence on what stood out about this participant
- **Themes hinted at:** 2–4 short phrases (not formal codes — your impressions)
- **Notable moments:** 1–2 specific moments worth re-reading later
- **Emotional tone:** the through-line of how they felt during the session/response
- **Anything missing or surprising:** what they didn't say that you'd expect, or what surprised you
```

Surface all summaries together as a table or list. **No tags. No themes.**

**Check-in 1 → 2:** Researcher reviews summaries. Common corrections:
- "You misread P03 — they weren't saying X, they were saying Y"
- "P05's headline is wrong; the bigger story is Z"
- "Add a column for [specific dimension that matters]"

Wait for confirmation before tagging. The summaries are the foundation — if they're wrong, every downstream stage compounds the error.

---

## Stage 2: Tag (open coding) per participant

For each participant, apply descriptive tags to specific moments in the transcript.

**Tag rules:**
- Stay close to the data. Use participants' own language where possible (in-vivo codes).
- Tags describe what's being said, not what you think it means. Save interpretation for Stage 3.
- Short phrases: "afraid to break something", "feels reassured by progress indicator", "doesn't trust the receipt"
- Avoid abstract tags ("user friction", "engagement") at this stage
- One tag = one moment. If a moment supports two tags, use both.

**Surface two artefacts:**

1. **Tag list per participant** — every tag applied to that person, with the location (timestamp or line number) of each instance
2. **Master tag list across the sample** — all tags used at least once, with a count of how many participants each tag appears in

Example master tag list:

| Tag | # participants | Notes |
|---|---|---|
| "afraid to break something" | 8 of 21 | Strong recurring tag, multiple segments |
| "doesn't trust the receipt" | 3 of 21 | Concentrated in churned segment |
| "feels reassured by progress indicator" | 12 of 21 | Most common positive tag |

**Check-in 2 → 3:** Researcher reviews tags. Common corrections:
- "These three tags are saying the same thing — merge them"
- "You missed [tag] — it came up in P04, P09, P15"
- "This tag is too interpretive — strip it back to what they said"
- "Drop this tag, it's noise"

Wait for confirmation before clustering.

---

## Stage 3: Cluster tags into theme candidates

Group related tags into clusters. **No theme prose yet** — clusters are scaffolding, not findings.

**Surface clusters in this format:**

```
**Cluster A: [working title — descriptive, not interpretive]**
- Tags in this cluster: [list]
- Rationale: one sentence on what holds these together
- Coverage: # of participants represented across all tags
- Notable: any tags you considered but excluded, and why
- Possible evidence shape: [single observation / recurring pattern / cross-segment convergence / said-vs-did contradiction / outlier / absence-as-evidence]

**Cluster B: ...**
```

Aim for 3–7 clusters. If you have more than 10, you're probably over-splitting; if you have fewer than 3, you're probably under-clustering or the data is thin.

**Also surface:**
- **Tags that don't cluster** — leftover tags that don't fit any cluster. These are signals worth flagging, not noise.
- **Absences** — anything you expected to see in clusters but didn't (see "Absence-as-evidence" below).

**Check-in 3 → 4:** Researcher reviews clusters. Common corrections:
- "Cluster A and Cluster C are the same thing — merge"
- "Cluster B is two distinct stories — split"
- "The tags in Cluster D don't actually go together — break it apart"
- "[Tag] is in the wrong cluster"

Wait for confirmation before writing themes.

---

## Stage 4: Generate themes from confirmed clusters

Now write themes. One theme per confirmed cluster (or merged cluster set). Use this structure:

```
**Theme: [user-centred sentence describing the pattern]**

- **Summary:** 1–2 sentences stating what the pattern is and when it appears
- **Evidence shape:** one of — single strong observation / recurring pattern / cross-segment convergence / said-vs-did contradiction / outlier / absence-as-evidence
- **Data type:** observed / self-reported / mixed
- **Supporting tags:** the tags from the cluster that fed this theme
- **Evidence:** participant count using descriptors ("most participants", "around half", "a few participants" — see frequency rules below). Counts in brackets ("most participants (17 of 21)") are fine for the researcher version.
- **Key quotes:** 2–4 verified quotes (see Quote rules)
- **Underlying need or tension:** what users are trying to achieve or avoid
- **Segment:** which group this applies to; note if it weakens or inverts in another group
- **Contradictions:** any participants who push against the theme
- **Confidence:** high / medium / low
  - High = appears clearly across many participants, multiple segments, observed evidence
  - Medium = consistent but limited (one segment only, or self-reported only, or fewer participants)
  - Low = early signal, weakly supported, worth flagging but not concluding
- **Implication ("so what"):** one sentence stating impact for product or business. Not a UI recommendation.
- **Limitations:** when this theme might not generalise (sample scope, recency, observed-vs-reported, segment limits)
```

**Check-in 4 → handoff:** Researcher reviews themes. Common corrections:
- "Theme 2 is too broad — it's actually two themes"
- "The implication for Theme 3 is wrong — it's about retention, not acquisition"
- "Drop Theme 5, it's not strong enough"
- "Promote the absence finding to its own theme, not a footnote"

Once confirmed, hand off (see "Handoff" section).

---

## Theme extraction rules (apply throughout Stages 2–4)

These are the rules that hold across coding, clustering, and theme generation. They override anything else.

**1. Frequency across participants is the signal.** Frequency within one participant is not. A participant who mentions something five times is one data point, not five.

**2. Themes describe experiences, needs, and tensions.** Not UI components. Not internal org structures. Not solutions.
- Strong: "New users feel lost in the navigation and rely on trial-and-error to find key actions."
- Weak: "The navigation menu is confusing."
- Bad: "We should redesign the nav." (That's a recommendation.)

**3. Keep themes distinct.** Each must have a clear centre of gravity. Someone reading only theme titles should see how they differ. No two themes that both say "users are confused" in slightly different words.

**4. Evidence threshold.** A minimum of 2–3 converging participants for any pattern claim. Single-participant moments are signals to flag, not themes to write.

**5. No false precision.** Use frequency descriptors, not percentages. "Most participants in this study" not "57% of users" or even "57% of participants." See `translator/references/qual-frequency-language.md` for the full descriptor table.

| Count (n=21) | Descriptor |
|---|---|
| 19–21 | All / nearly all participants |
| 14–18 | Most participants / the majority |
| 9–13 | Around half / a recurring pattern |
| 5–8 | Several participants / a meaningful minority |
| 2–4 | A few participants / a small number |
| 1 | One participant (never "users" or "people") |
| 0 | No participant raised this — preserve as absence-as-evidence |

**6. Tie themes to research goals and segments.** Explicitly connect each theme to the question it answers and the segment where it applies. A theme that only holds in one segment is a different finding from one that holds across all.

**7. Preserve the user's voice.** Attach 2–4 representative quotes per theme. Quotes carry the evidence; descriptors don't.

**8. Make themes actionable but don't prescribe.** Each theme has a "so what" that states implication for product or business. Not a UI recommendation — that's the next step.

---

## Evidence shape: classify every theme

Every theme must be classified as one of these six shapes. The classification carries downstream into `translator` and `ux-insights`.

| Shape | What it is | Translation rule |
|---|---|---|
| **Single strong observation** | One participant did/said something vivid; not a pattern | Translate as "one participant" — never "users" |
| **Recurring pattern** | Many participants doing/saying similar things in different ways | Use frequency descriptors; preserve quotes |
| **Cross-segment convergence** | Same finding in segments you'd expect to differ | Name the segments — the convergence is the evidence |
| **Said-vs-did contradiction** | Reported behaviour ≠ observed behaviour | Preserve both; the gap is the point |
| **Outlier** | One participant whose behaviour was meaningfully different | Mark as flag, not finding |
| **Absence-as-evidence** | Something expected didn't appear | Preserve explicitly; never soften |

If a theme doesn't fit any of these shapes, it's probably not a theme — it's an interpretation. Push back to the researcher.

See `translator/references/qual-evidence-shapes.md` for the fuller table with translation examples.

---

## Absence-as-evidence: explicit step

After Stage 3 (clustering) and again at Stage 4 (theme generation), explicitly check:

> What did I expect to see in this data that didn't appear?

Common absences worth surfacing:
- A topic the brief asked about that participants didn't raise
- A pain point the team assumed exists that no one mentioned
- A feature the team thought was prominent that no participant noticed
- A segment difference the team predicted that didn't materialise

Surface absences as their own theme, not a footnote. Often the most useful finding in a study.

---

## Observed vs self-reported: explicit step

For every theme, label the data type:

- **Observed:** behaviour you watched (usability tests, ride-alongs, recorded sessions)
- **Self-reported:** what participants told you (interviews, surveys, focus groups)
- **Mixed:** a session that combined both

Self-reported is weaker evidence than observed. Themes built on self-reported data carry that caveat into `translator` and `ux-insights`. If reported and observed disagree, that disagreement is itself a theme (the said-vs-did shape).

---

## Quote extraction rules

### Selection
- Start where the thought begins; continue until fully expressed
- Include reasoning, not just conclusions
- Keep hedges and qualifiers; they signal uncertainty
- Include emotional language when present
- Cite with participant ID and approximate timestamp or line number (P02, ~14:30)
- Do not combine statements from different parts of the same transcript
- Do not combine statements from different participants
- If a quote would exceed 3 sentences, break into separate quotes
- Flag quotes doing too much work (one quote used to support multiple separate claims)

### Surfacing vs archiving
- Pick **3 quotes maximum** to surface in the body. Cover different participants where possible.
- Keep the rest of the verified pool available (collapsible block, appendix, source matrix) so reviewers can audit.
- Don't pad with quotes that say the same thing. One strong quote beats three repetitive ones.

### Verification
For every quote used in analysis:
1. Confirm it exists verbatim in the source
2. If it's a close paraphrase but not exact, flag it and provide the actual wording
3. If it cannot be located, mark as NOT FOUND

```
- Quote: [the quote]
- Status: VERIFIED / PARAPHRASE / NOT FOUND
- If paraphrase: Actual wording: [what they said]
- Location: [Participant ID, timestamp or line number]
```

Verify quotes at the **individual transcript stage** (Stage 2 onwards), not at synthesis. Quotes used in themes (Stage 4) must already be verified.

---

## Quality checks (apply throughout)

**Thin evidence.** Flag any theme or claim supported by a single data point. Label it explicitly: "Signal to explore, not a confirmed finding. n=1."

**No false precision.** Themes use frequency descriptors. Percentages of the sample are misleading and banned inside themes.

**Contradictions.** Surface; don't smooth out. If two participants express opposite experiences, both belong in the analysis. Note the frequency of each position.

**Segmentation.** If participant metadata is available, check whether themes hold across segments or are concentrated in one group. A theme that only appears in one segment is a different finding from one that appears across all.

**Signal vs noise in open-text.** For open-text survey data:
- Discard responses that are too vague to code ("it was fine", "good product")
- Flag responses that are ambiguous but potentially meaningful; surface separately, don't code
- Do not infer meaning not present in the text

---

## Multi-transcript analysis (4+ transcripts)

Use the staged process. Specifically:

1. **Stage 1 individual.** Summarise each transcript on its own. Don't compare yet.
2. **Stage 2 individual then collated.** Tag each transcript individually. After all are tagged, collate the master list across the sample.
3. **Stage 3 across.** Cluster only after every transcript is tagged.
4. **Verify quotes at Stage 2.** Don't leave verification until synthesis.
5. **Apply the evidence threshold (2–3 participants) at Stage 3.** It's a cross-participant test, not a per-transcript test.

For very large samples (20+), batch Stage 1 in groups of 5 and check in after each batch — the researcher will catch misreads earlier and the cost of correction stays low.

---

## Flagging gaps

If the data is insufficient to support a claim, say so explicitly. Use [FLAG: ...] inline rather than papering over the gap.

Common gaps:
- [FLAG: single data point, treat as signal not finding]
- [FLAG: quote unverified, cannot locate in source]
- [FLAG: segment breakdown not possible, no metadata available]
- [FLAG: contradicting evidence present, see below]
- [FLAG: self-reported only, no observed data]
- [FLAG: absence-as-evidence — expected to see X, did not]

---

## Handoff

When themes are confirmed at Check-in 4, hand off based on the desired output specified at Stage 0:

### To `ux-insights`
Pass each theme with:
- Theme summary as candidate **Insight** (headline)
- Cluster narrative + 3 selected quotes as candidate **Skinny**
- Underlying need/tension as candidate **Underlying need**
- "So what" as candidate **Implications**
- Evidence shape and data type carried in metadata
- Contradictions noted alongside

### To `translator` (qual mode)
Pass each theme with the full structured fields. The translator will produce researcher / PM / dev / exec versions using:
- Frequency descriptors (already applied at Stage 4)
- Evidence shape (already classified at Stage 4)
- Data type (already labelled at Stage 4)
- Caveats (already in Limitations field)

### To `anti-ai-rewrite`
Never pass raw qual-analysis output here. Only run `anti-ai-rewrite` on the audience-facing prose produced by `translator`. The structured Stage 4 tables, evidence-shape classifications, and frequency descriptors in this skill's output are deliberately structured and will trip the smoothness audit (S1: structural over-optimisation) for the wrong reason.

### To audit (`doc-audit`)
If the researcher is auditing existing themes someone else wrote, run them through `doc-audit` with the qual flag. In the standard chain, `doc-audit` runs *after* `anti-ai-rewrite` so it can catch any S2 "specificity" insertions that drifted from the underlying source.

---

## What good looks like

**Stage 1 (per-participant summary):**

> **P04 — UK SMB owner, 12-year customer of high-street bank, churned from Wise after 2 months**
> - **Headline:** Wants to switch but can't afford the migration time, not the migration risk
> - **Themes hinted at:** "already set up elsewhere", time/admin cost, accountant integration, reluctance not refusal
> - **Notable moments:** ~8:45 talks about weekend admin trade-off; ~14:20 mentions accountant as the lock-in
> - **Emotional tone:** wistful and slightly defensive — knows Wise is cheaper, doesn't feel guilty about staying
> - **Anything missing:** never mentions price comparison numbers, despite it being the obvious driver

**Stage 4 (theme):**

> **Theme: Switching feels riskier than staying, regardless of how good the alternative looks**
>
> - **Summary:** SMBs consistently cite existing setup as the reason not to switch, even when they acknowledge Wise's advantages. The perceived cost of migration outweighs the perceived benefit of switching.
> - **Evidence shape:** Recurring pattern across segments
> - **Data type:** Self-reported
> - **Supporting tags:** "already set up elsewhere", "accountant integration locked in", "no weekend to spend on it", "knows Wise is cheaper but"
> - **Evidence:** Most participants (around half, 11 of 21) cited "already set up elsewhere" as their reason to stay. The pattern held across UK and US segments and across both new and established business owners.
> - **Key quotes:**
>   > *"We're already set up with our bank for everything. Moving it all over feels like a lot of work for something that might not make that much difference."* — P04
>   > *"It's not that I don't want to. It's that I don't have a weekend to spend on it."* — P07
>   > *"My accountant has the bank wired into her system. Switching means switching her too."* — P11
> - **Underlying need or tension:** SMBs need switching to feel low-risk and low-effort; their primary goal is continuity, not optimisation.
> - **Segment:** Holds across UK + US, across new + established. No clear segment difference.
> - **Contradictions:** A few participants (3 of 21) switched after a specific trigger event (bank fee increase, service failure). Inertia has a threshold; it's not immovable.
> - **Confidence:** High
> - **Implication:** Acquisition messaging focused on features or pricing won't move this segment. The blocker is the cost of change, not the value of Wise.
> - **Limitations:** Self-reported. Recency: data from H1 2026. UK + US samples only.

---

## When to stop and ask

- **Fewer than 4 transcripts/responses** — call out that this is signal-finding, not theme generation. Ask whether to proceed on that basis.
- **No segmentation metadata when segments matter** to the research question — ask whether to proceed without segment cuts, or pause and gather metadata.
- **Quotes that look strong but you can't verify** — flag and ask whether to drop or chase.
- **Contradictions that change the headline finding** — surface and ask which reading takes priority before writing themes.
- **The researcher asks you to skip a stage** — confirm explicitly. Skipping check-ins should be a deliberate choice, not a default.
- **Halfway through Stage 4 you realise a Stage 3 cluster is wrong** — stop, surface the problem, go back to Stage 3. Don't push forward with a broken foundation.

---

## JSON output (on request only)

When the researcher asks for JSON output, return a ThemeSet object. Do not output JSON by default.

```json
{
  "themes": [
    {
      "theme_label": "string",
      "evidence_shape": "single_observation | recurring_pattern | cross_segment_convergence | said_vs_did | outlier | absence_as_evidence",
      "data_type": "observed | self_reported | mixed",
      "research_question": "string",
      "user_segment": "string",
      "context_scenario": "string",
      "supporting_tags": ["string"],
      "supporting_quotes": [
        {
          "quote": "string",
          "participant_id": "string",
          "session_id": "string",
          "verification_status": "verified | paraphrase | not_found",
          "location": "string"
        }
      ],
      "summary_statement": "string",
      "underlying_need_or_tension": "string",
      "so_what_implication": "string",
      "confidence_level": "high | medium | low",
      "applies_to_segments": ["string"],
      "contradictions": "string",
      "notes_limitations": "string"
    }
  ]
}
```

Rules for JSON output:
- Return valid JSON only. No markdown, no explanations outside the JSON object.
- Every field is required. Use empty string or empty array if not applicable; do not omit fields.
- Do not include UI recommendations inside the JSON. `so_what_implication` describes product or business impact, not design solutions.
- Frequency descriptors live inside text fields (`summary_statement`, `notes_limitations`); the structured fields use counts only.
