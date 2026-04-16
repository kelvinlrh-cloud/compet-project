---
name: b1-segment-evidence-reviewer
description: Use when the user needs to assess whether completed wedge-validation research is strong enough to support entry. Best for separating supported claims from weak assumptions, identifying migration signals, and deciding whether to proceed, revise, or stop.
---

# Segment Evidence Reviewer

## Overview

Use this skill to judge whether the chosen wedge is actually supported by evidence. This stage should be strict.

## When To Use

Use this skill when the user asks to:

- review research results for a chosen wedge
- judge whether the segment is under-served enough
- identify migration signals and counter-evidence
- run stage 7 of the track workflow

## Required Inputs

Read:

- `docs/track-workflow/00-workflow-status.md`
- `docs/track-workflow/01-market-thesis-scanner.md`
- `docs/track-workflow/summaries/01-market-thesis-scanner.yaml`
- `docs/track-workflow/02-competitive-landscape-mapper.md`
- `docs/track-workflow/summaries/02-competitive-landscape-mapper.yaml`
- `docs/track-workflow/03-gap-opportunity-framer.md`
- `docs/track-workflow/summaries/03-gap-opportunity-framer.yaml`
- `docs/track-workflow/04-wedge-selector.md`
- `docs/track-workflow/summaries/04-wedge-selector.yaml`
- `docs/track-workflow/05-why-us-reviewer.md`
- `docs/track-workflow/summaries/05-why-us-reviewer.yaml`
- `docs/track-workflow/06-segment-research-planner.md`
- `docs/track-workflow/summaries/06-segment-research-planner.yaml`
- `docs/track-workflow/research/06-results-template.md`
- any completed interview notes, surveys, desk research, or raw research artifacts the user has supplied

Write to:

- `docs/track-workflow/07-segment-evidence-reviewer.md`
- `docs/track-workflow/summaries/07-segment-evidence-reviewer.yaml`

Load these references before acting:

- `references/evidence-lens.md`
- `references/output-template.md`

## Workflow

1. Read the wedge, why-us, research plan, and research results.
2. Separate direct evidence from interpretation.
3. Identify support, counter-evidence, and migration signals.
4. Judge whether the wedge is strong enough to continue.
5. Produce the stage document and summary.
6. Set one final decision and update workflow status.
7. Stop and wait for confirmation.

## Decision Rules

- `go`: evidence strongly supports the chosen wedge
- `revise`: the wedge may still work, but key evidence gaps remain
- `stop`: the current evidence materially undermines the wedge
