# Track Workflow

Track Workflow is a standalone Codex plugin that packages the staged track-entry workflow built around `track-workflow-orchestrator`.

## What It Includes

- `track-workflow-orchestrator` as the control-plane skill
- nine stage skills for track scanning, wedge selection, validation, GTM review, and entry MVP planning
- copied `agents/` and `references/` folders for each packaged skill
- plugin manifest, assets, and legal docs for local installation

## Included Skills

- `track-workflow-orchestrator`
- `market-thesis-scanner`
- `competitive-landscape-mapper`
- `gap-opportunity-framer`
- `wedge-selector`
- `why-us-reviewer`
- `segment-research-planner`
- `segment-evidence-reviewer`
- `business-model-and-gtm-reviewer`
- `entry-mvp-planner`

## Workflow Stages

1. Market thesis scan
2. Competitive landscape mapping
3. Gap opportunity framing
4. Wedge selection
5. Why-us review
6. Segment research planning
7. Segment evidence review
8. Business model and GTM review
9. Entry MVP planning

## Workspace Output

This plugin writes workflow artifacts under `docs/track-workflow/`, including:

- `00-workflow-status.md`
- one Markdown file per stage
- YAML summaries per stage
- research artifacts under `docs/track-workflow/research/` for the segment research stage

## Install Or Reuse

1. Place this folder where Codex can load local plugins.
2. Install the plugin.
3. Invoke `track-workflow-orchestrator` to start or resume the workflow.

## Note

This plugin packages the track-entry workflow only. It is separate from the `0-1 project start` workflow that writes to `docs/product-workflow/`.
