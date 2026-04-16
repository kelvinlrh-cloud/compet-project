# File Conventions

Default workspace layout:

```text
docs/track-workflow/
  00-workflow-status.md
  01-market-thesis-scanner.md
  02-competitive-landscape-mapper.md
  03-gap-opportunity-framer.md
  04-wedge-selector.md
  05-why-us-reviewer.md
  06-segment-research-planner.md
  07-segment-evidence-reviewer.md
  08-business-model-and-gtm-reviewer.md
  09-entry-mvp-planner.md
  research/
    06-screener.md
    06-interview-guide.md
    06-note-template.md
    06-results-template.md
  summaries/
    01-market-thesis-scanner.yaml
    02-competitive-landscape-mapper.yaml
    03-gap-opportunity-framer.yaml
    04-wedge-selector.yaml
    05-why-us-reviewer.yaml
    06-segment-research-planner.yaml
    07-segment-evidence-reviewer.yaml
    08-business-model-and-gtm-reviewer.yaml
    09-entry-mvp-planner.yaml
```

Status file YAML block:

```yaml
workflow_name: ""
current_stage: ""
overall_status: active|paused|stopped|completed
stages:
  - stage: market-thesis-scanner
    status: pending|in_progress|go|revise|stop
  - stage: competitive-landscape-mapper
    status: pending|in_progress|go|revise|stop
  - stage: gap-opportunity-framer
    status: pending|in_progress|go|revise|stop
  - stage: wedge-selector
    status: pending|in_progress|go|revise|stop
  - stage: why-us-reviewer
    status: pending|in_progress|go|revise|stop
  - stage: segment-research-planner
    status: pending|in_progress|go|revise|stop
  - stage: segment-evidence-reviewer
    status: pending|in_progress|go|revise|stop
  - stage: business-model-and-gtm-reviewer
    status: pending|in_progress|go|revise|stop
  - stage: entry-mvp-planner
    status: pending|in_progress|go|revise|stop
next_recommended_stage: ""
rollback_target: ""
blocking_questions: []
```

Stage Markdown files should start with short YAML frontmatter:

```yaml
stage: stage-name
version: 1
depends_on: []
status: go|revise|stop
last_updated: YYYY-MM-DD
```

On rerun:

- overwrite the stage file and summary file
- preserve a short `revision_history` section in the Markdown if needed
- mark downstream stages for rerun if the new result invalidates them
