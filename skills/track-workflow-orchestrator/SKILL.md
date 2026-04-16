---
name: b1-track-workflow-orchestrator
description: Use when the user wants to start, continue, or manage a staged track-entry workflow that moves from track thesis to entry MVP. Coordinates workflow state, initializes files under docs/track-workflow, routes to the correct stage skill, and enforces stop-and-confirm behavior after each stage.
---

# Track Workflow Orchestrator

## Overview

Use this skill as the control plane for the track-entry workflow. It manages workflow state, keeps outputs in `docs/track-workflow/`, and ensures the product manager confirms each stage before the workflow advances.

Load these references before acting:

- `references/workflow-overview.md`
- `references/stage-contracts.md`
- `references/file-conventions.md`

## When To Use

Use this skill when the user asks to:

- start a new track-entry workflow
- continue a paused track workflow
- analyze a category from the perspective of entering it
- move from track thesis to entry MVP through staged review
- inspect current workflow status or decide the next stage

Do not use this skill when the user only wants a single stage review. In that case, use the relevant stage skill directly.

## Core Responsibilities

This skill does exactly six things:

1. Check whether `docs/track-workflow/` exists in the current workspace.
2. If missing, initialize the workflow directory, status file, stage files, research files, and summary files using the conventions in `references/file-conventions.md`.
3. Read `docs/track-workflow/00-workflow-status.md`.
4. Determine the current stage, next recommended stage, and rollback target.
5. Tell the product manager what the active stage must accomplish, what inputs it needs, and what outputs it must produce.
6. After a stage completes, update workflow status and stop for confirmation.

## Operating Procedure

### 1. Startup Or Resume

- If no workflow exists, initialize it.
- If a workflow exists, read the status file first.
- Always trust the current status file rather than memory.

### 2. Identify The Active Stage

Pick the active stage using this order:

1. `current_stage` if it is `in_progress`
2. `next_recommended_stage` if present
3. the first stage whose status is `pending`
4. if a stage is `revise`, route to the rollback or rerun target

### 3. Brief The Product Manager

Before the stage runs, tell the user:

- what the stage is for
- what files it reads
- what file(s) it writes
- what a passing result looks like
- what decisions are possible: `go`, `revise`, `stop`

### 4. Enforce Gatekeeping

After a stage skill finishes:

- record the stage result in the status file
- set `next_recommended_stage` only if the result is `go`
- set `rollback_target` if the result is `revise`
- set `overall_status` to `stopped` if the result is `stop`
- stop and wait for explicit product manager confirmation

Never auto-run the next stage.

## Guardrails

- Do not replace a stage skill's strategic work with your own summary.
- Do not skip stages because the answer “seems obvious.”
- Do not reinterpret `revise` as `go`.
- Do not keep advancing after a stage result.
- If a stage was rerun directly and downstream outputs are stale, say so explicitly and recommend which later stages should be rerun.

## User-Facing Output Pattern

When orchestrating, keep the message short and structured:

- `Current Stage`
- `Why This Stage`
- `Required Inputs`
- `Expected Output`
- `Pass Condition`
- `Possible Decisions`

## Completion Rule

The workflow completes only when:

- `b1-entry-mvp-planner` returns `go`
- the entry MVP feature list is present in `09-entry-mvp-planner.md`
- `overall_status` is updated to `completed`

If `b1-entry-mvp-planner` returns `revise` or `stop`, the workflow is not complete.
