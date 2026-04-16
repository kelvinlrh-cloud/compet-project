# Workflow Overview

This workflow moves a product manager from a track thesis to an entry MVP through nine gated stages:

1. `b1-market-thesis-scanner`
2. `b1-competitive-landscape-mapper`
3. `b1-gap-opportunity-framer`
4. `b1-wedge-selector`
5. `b1-why-us-reviewer`
6. `b1-segment-research-planner`
7. `b1-segment-evidence-reviewer`
8. `b1-business-model-and-gtm-reviewer`
9. `b1-entry-mvp-planner`

State model:

- `go`: advance to the next stage after confirmation
- `revise`: rerun the current stage or roll back to an earlier stage
- `stop`: end the workflow round

Default operating pattern:

- the orchestrator initializes or resumes the workflow
- a stage skill produces the current stage output
- the orchestrator updates status and stops
- the product manager decides whether to continue

This workflow is separate from the demand-first workflow under `docs/product-workflow/`.
