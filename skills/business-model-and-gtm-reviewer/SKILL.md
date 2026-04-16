---
name: b1-business-model-and-gtm-reviewer
description: Use when the user needs to assess whether a validated wedge can actually be acquired, retained, and monetized. Best for reviewing GTM motion, cold-start logic, monetization options, distribution risks, and kill criteria before planning the entry MVP.
---

# Business Model And GTM Reviewer

## Overview

Use this skill to test whether the wedge can become a viable go-to-market motion and business, not just an interesting product idea.

## When To Use

Use this skill when the user asks to:

- assess acquisition and GTM logic
- review retention and monetization assumptions
- identify economic or distribution risks
- run stage 8 of the track workflow

## Required Inputs

Read:

- `docs/track-workflow/00-workflow-status.md`
- all prior stage Markdown files
- all prior stage YAML summaries

Write to:

- `docs/track-workflow/08-business-model-and-gtm-reviewer.md`
- `docs/track-workflow/summaries/08-business-model-and-gtm-reviewer.yaml`

Load these references before acting:

- `references/gtm-lens.md`
- `references/output-template.md`

## Workflow

1. Read the validated wedge and supporting evidence.
2. Test acquisition thesis and cold-start motion.
3. Test retention logic and monetization possibilities.
4. Identify distribution and economics risks.
5. Write explicit kill criteria.
6. Produce the stage document and summary.
7. Set one final decision and update workflow status.
8. Stop and wait for confirmation.

## Decision Rules

- `go`: the wedge has a believable enough GTM and business case to plan the entry MVP
- `revise`: the direction may still work, but GTM or economics are still too weak
- `stop`: the wedge does not justify entry under current GTM and business assumptions
