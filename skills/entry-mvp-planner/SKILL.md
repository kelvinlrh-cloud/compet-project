---
name: b1-entry-mvp-planner
description: Use when the user needs to turn an approved track-entry thesis into a narrow entry MVP. Best for selecting the first target user and scenario, defining must-have features, naming explicit non-goals, and planning the first launch experiment.
---

# Entry MVP Planner

## Overview

Use this skill to compress the validated wedge into a first entry product. This stage should cut aggressively.

## When To Use

Use this skill when the user asks to:

- define the first version for entering a track
- turn the wedge and GTM logic into an MVP
- decide what must and must not be built first
- run stage 9 of the track workflow

## Required Inputs

Read:

- `docs/track-workflow/00-workflow-status.md`
- all prior stage Markdown files
- all prior stage YAML summaries

Write to:

- `docs/track-workflow/09-entry-mvp-planner.md`
- `docs/track-workflow/summaries/09-entry-mvp-planner.yaml`

Load these references before acting:

- `references/mvp-lens.md`
- `references/output-template.md`

## Workflow

1. Read the full upstream workflow.
2. Define the exact target user and target scenario for entry.
3. Name the core problem the MVP must solve.
4. Derive a minimal must-have feature set.
5. Write a clear should-not-build list.
6. Define success metrics and first launch experiment.
7. Produce the stage document and summary.
8. Set one final decision and update workflow status.
9. Stop and wait for confirmation.

## Decision Rules

- `go`: the entry MVP is focused enough to build and test
- `revise`: the MVP still carries too much scope or unclear validation logic
- `stop`: the workflow has not produced a coherent entry MVP worth building
