---
name: b1-why-us-reviewer
description: Use when the user needs to judge whether the team has a credible right to win in a chosen wedge. Best for examining unfair advantages, missing capabilities, and realistic win conditions before investing further.
---

# Why Us Reviewer

## Overview

Use this skill to test whether the team should be in this wedge at all. This stage is deliberately skeptical.

## When To Use

Use this skill when the user asks to:

- assess whether we can credibly win
- write or pressure-test a why-us argument
- identify true advantages versus wishful thinking
- run stage 5 of the track workflow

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

Write to:

- `docs/track-workflow/05-why-us-reviewer.md`
- `docs/track-workflow/summaries/05-why-us-reviewer.yaml`

Load these references before acting:

- `references/why-us-lens.md`
- `references/output-template.md`

## Workflow

1. Read the chosen wedge.
2. Inventory real advantage sources and real capability gaps.
3. Distinguish unfair advantage from generic competence.
4. Judge whether there is a credible path to win.
5. Produce the stage document and summary.
6. Set one final decision and update workflow status.
7. Stop and wait for confirmation.

## Decision Rules

- `go`: the team has a credible right to enter and win this wedge
- `revise`: the wedge may be good, but the why-us case is still weak or incomplete
- `stop`: the wedge is not credible for this team under current assumptions
