---
name: b1-competitive-landscape-mapper
description: Use when the user needs to map the competitive structure of an established track. Best for confirming a competitor set first, then identifying major players, category layers, positioning clusters, value-chain structure, and whether the market has structurally open or closed slots.
---

# Competitive Landscape Mapper

## Overview

Use this skill to understand how the current market is actually structured. This stage is about player map, layering, and value-chain positions, not yet about choosing the wedge.

## When To Use

Use this skill when the user asks to:

- map the current competitors in a track
- understand category layers or value chain structure
- compare positioning and pricing clusters
- run stage 2 of the track workflow

## Required Inputs

Read:

- `docs/track-workflow/00-workflow-status.md`
- `docs/track-workflow/01-market-thesis-scanner.md`
- `docs/track-workflow/summaries/01-market-thesis-scanner.yaml`

Before formal analysis:

- always confirm the competitor list with the product manager first
- if the user has not provided a list, propose an initial competitor list and wait for confirmation
- allow the product manager to add, remove, or merge competitors before continuing
- if two items are likely the same brand family or product SKU, call that out explicitly and ask whether they should be analyzed separately

Write to:

- `docs/track-workflow/02-competitive-landscape-mapper.md`
- `docs/track-workflow/summaries/02-competitive-landscape-mapper.yaml`

Load these references before acting:

- `references/landscape-lens.md`
- `references/output-template.md`

## Workflow

1. Read the track thesis.
2. Confirm the competitor list with the product manager before analyzing anything.
3. Collect signals for the confirmed competitors from:
   - official webpages and app store pages
   - XiaoHongShu via the `agent-reach` route when available
   - Douyin via the `agent-reach` route when available
4. For XiaoHongShu, do not rely on a casual search sample. Default method:
   - use brand-intent queries such as `brand + app`
   - fetch multiple `popular` pages
   - deduplicate results
   - re-rank by `liked_count`
   - analyze the top 20 visible notes for each competitor
5. For XiaoHongShu, explicitly judge:
   - brand relevance rate inside the top 20
   - official-account presence inside the top 20
   - search pollution level, meaning how much unrelated generic content dominates the top 20
6. If a social channel is tool-limited or unavailable, state that explicitly and downgrade its evidentiary weight instead of pretending coverage is complete.
7. Identify major players and group them into clusters.
8. Map category layers, value-chain positions, and pricing bands.
9. Highlight structurally crowded and structurally open spaces.
10. Produce the stage document and summary.
11. Set one final decision and update workflow status.
12. Stop and wait for confirmation.

## Channel Rules

- Treat App Store pages, official product sites, and official brand pages as primary evidence for product structure and monetization.
- Treat XiaoHongShu as primary evidence for brand expression, topic framing, user discussion style, and whether there is a clear organic or semi-organic conversation layer.
- For XiaoHongShu, prefer brand-intent searches over generic category terms whenever the goal is competitor analysis. If the brand-intent top 20 is heavily polluted by generic content, treat that as a competitive finding rather than a search failure.
- Use Douyin when available, but do not overclaim. If the current tool only supports parsing share links rather than keyword search, say so directly in the output and treat Douyin as weak supplementary evidence unless the user provides share links.
- Do not silently expand the competitor list beyond what the product manager confirmed.
- Do not produce a flat competitor dump. The goal is a structured map, not a long list.

## Decision Rules

- `go`: the market structure is clear enough to search for gaps
- `revise`: some players or structural layers are still unclear
- `stop`: the track structure is too incoherent to support a useful wedge analysis
