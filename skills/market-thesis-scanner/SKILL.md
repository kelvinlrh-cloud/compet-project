---
name: b1-market-thesis-scanner
description: Use when the user needs to define a track clearly and judge whether it is worth deeper study. Best for scanning why-now drivers, market maturity, structural tailwinds and headwinds, and deciding whether the track deserves further workflow attention.
---

# Market Thesis Scanner

## Overview

Use this skill to test whether a track is real enough and attractive enough to study further. This is not yet a product wedge choice; it is a track-worthiness scan.

## When To Use

Use this skill when the user asks to:

- evaluate whether a category or track is worth entering
- understand why a track exists now
- scan track maturity and structural drivers
- run stage 1 of the track workflow

## Required Inputs

Read:

- `docs/track-workflow/00-workflow-status.md`
- any track notes, competitor lists, or market observations the user has supplied

Write to:

- `docs/track-workflow/01-market-thesis-scanner.md`
- `docs/track-workflow/summaries/01-market-thesis-scanner.yaml`

Load these references before acting:

- `references/scanner-lens.md`
- `references/output-template.md`

## Workflow

1. Define the track in concrete terms.
2. Identify why-now drivers and maturity signals.
3. Name structural tailwinds and headwinds.
4. Judge whether this is a real track, a weak category, or temporary hype.
5. Produce the stage document and summary.
6. Set one final decision and update workflow status.
7. Stop and wait for confirmation.

## What This Stage Must Answer

- What exactly is the track?
- Why does it exist now?
- What is driving growth or attention?
- Is it a real market or a thin narrative?
- Is it worth deeper analysis?

## Decision Rules

- `go`: the track is real and worth deeper structure analysis
- `revise`: the track may matter, but definition or market logic is still fuzzy
- `stop`: the track is too weak, too premature, or too hype-driven
