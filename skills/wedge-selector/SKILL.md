---
name: b1-wedge-selector
description: Use when the user needs to choose the best narrow entry wedge inside a track. Best for selecting one initial cut, explaining why it beats other options, and defining the first entry hypothesis.
---

# Wedge Selector

## Overview

Use this skill to choose one entry wedge, not three. This stage is about focus and subtraction.

In a competitive market, a wedge is not empty whitespace. It is a small but claimable entry position with real demand, visible mismatch in current supply, and a realistic path for this team to win initial mindshare.

## When To Use

Use this skill when the user asks to:

- choose the best entry wedge
- narrow multiple gap options to one
- decide the first slice to enter with
- run stage 4 of the track workflow

## Required Inputs

Read:

- `docs/track-workflow/00-workflow-status.md`
- `docs/track-workflow/01-market-thesis-scanner.md`
- `docs/track-workflow/summaries/01-market-thesis-scanner.yaml`
- `docs/track-workflow/02-competitive-landscape-mapper.md`
- `docs/track-workflow/summaries/02-competitive-landscape-mapper.yaml`
- `docs/track-workflow/03-gap-opportunity-framer.md`
- `docs/track-workflow/summaries/03-gap-opportunity-framer.yaml`

Write to:

- `docs/track-workflow/04-wedge-selector.md`
- `docs/track-workflow/summaries/04-wedge-selector.yaml`

Load these references before acting:

- `references/wedge-lens.md`
- `references/output-template.md`

## Workflow

1. Read the opportunity gap pool.
2. Translate each candidate into a possible claimable entry position, not just a blank-space idea.
3. Compare candidates by sharpness, access, validation speed, expansion potential, and ability to be clearly claimed against competitors.
4. Pick one wedge.
5. Explain why it wins over the rejected wedges.
6. Produce the stage document and summary.
7. Set one final decision and update workflow status.
8. Stop and wait for confirmation.

## Decision Rules

- `go`: one wedge is clearly better than the others
- `revise`: there are candidates, but the selection logic is still weak
- `stop`: no wedge is currently strong enough to justify entry
