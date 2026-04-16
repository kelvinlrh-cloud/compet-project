---
name: b1-gap-opportunity-framer
description: Use when the user needs to identify underserved opportunities inside an established track. Best for finding weakly served users, scenarios, or jobs and turning those gaps into a prioritized opportunity list.
---

# Gap Opportunity Framer

## Overview

Use this skill to find where the market is still weak. This stage turns a mapped market into a list of real opportunity gaps.

## When To Use

Use this skill when the user asks to:

- identify unmet opportunities in a track
- find underserved users or scenarios
- understand where current solutions are weak
- run stage 3 of the track workflow

## Required Inputs

Read:

- `docs/track-workflow/00-workflow-status.md`
- `docs/track-workflow/01-market-thesis-scanner.md`
- `docs/track-workflow/summaries/01-market-thesis-scanner.yaml`
- `docs/track-workflow/02-competitive-landscape-mapper.md`
- `docs/track-workflow/summaries/02-competitive-landscape-mapper.yaml`

Write to:

- `docs/track-workflow/03-gap-opportunity-framer.md`
- `docs/track-workflow/summaries/03-gap-opportunity-framer.yaml`

Load these references before acting:

- `references/gap-lens.md`
- `references/output-template.md`

## Workflow

1. Read the track and landscape outputs.
2. Identify underserved segments, weak scenarios, and fragile solution points.
3. Convert them into explicit opportunity gaps.
4. Prioritize the most promising gaps.
5. Produce the stage document and summary.
6. Set one final decision and update workflow status.
7. Stop and wait for confirmation.

## Decision Rules

- `go`: the opportunity gaps are clear enough to choose a wedge
- `revise`: gaps exist, but they are still too generic or weakly justified
- `stop`: no meaningful opportunity gap is visible under current assumptions
