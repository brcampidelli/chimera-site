---
title: "Chimera Agent 0.92.0: Cost receipts, planner control, and settings search"
date: 2026-12-25
category: update
summary: "Cost receipts now use OpenRouter's public price index for runs outside serve, the planner is configurable per lane or API run, and Desktop settings search finds the model routing table."
version: "0.92.0"
---

## What changes for cost receipts

Before 0.92.0, cost tracking for runs executed outside `serve` relied on a static internal catalogue. That catalogue drifted from live provider pricing, so receipts could show inaccurate figures. The mismatch was most visible when a model slug changed its rate or when a provider introduced a new model that the catalogue did not know about yet. Users who monitor spend per run had to cross-check receipts against the provider dashboard, which defeated the purpose of showing the cost inline.

This release switches those runs to OpenRouter's public price index. The index is queried at runtime, so receipts reflect the rate that was actually in effect when the run executed. Exact model slugs get their own rates pulled directly from the index instead of falling back to a family-level estimate. Strict calls—runs that enforce a specific model with no fallback—now retain the quote that was used at admission. That means the receipt matches the decision the system made when it accepted the run, even if the index updates between admission and completion. The `gpt-oss-20b` catalogue entry was also refreshed to align with current pricing.

The practical effect is that a run outside `serve` now produces a receipt you can trust without opening a separate billing page. If you were scripting cost reports from agent logs, those numbers are now consistent with what the provider charges.

## Planner control moves to where you configure work

The planner was always on. That was the right default for interactive use, but it created friction in two places: automated workflows where the extra reasoning step added latency with no benefit, and Kanban lanes where a lane's work is narrow enough that planning is unnecessary overhead. Before this release, you could not turn the planner off per lane or per API run. You either accepted the planning step everywhere or you did not use the planner at all.

Version 0.92.0 exposes `use_planner` as a configuration option on Kanban lanes, API runs, and workflow solve steps. The default remains `true`, so existing setups do not change behavior. When you know a lane handles a single, well-defined task—say, triaging incoming issues by label—you can set `use_planner: false` and skip the planning call entirely. The same applies to API runs where the caller already provides a fully specified plan. Workflow solve steps gain the same toggle, so a multi-step workflow can disable planning on steps that execute a known sequence.

This is not a planner rewrite. It is a control surface that was missing. The planner still runs the same way when enabled. The change is that you now decide where it runs.

## Desktop settings that are easier to find

Settings search in the Desktop app previously missed the model-by-role routing table. If you typed "routing" or the name of a role, the search returned nothing, even though the table existed under a different navigation path. Users had to know exactly where to click, which made onboarding slower and made the routing table feel hidden.

Search now indexes the routing table entries. A search for a role name or "routing" returns the relevant settings row. The same update fixes two localization issues: routing labels and receipt copy now read correctly in Brazilian Portuguese, where the previous translations were incomplete. New conversations and answer-only turns also show clearer status text, so the UI reflects what the agent is doing rather than displaying a generic label.

## What to do now

Upgrade with `pip install chimera-agent --upgrade` and restart the Desktop app if you use it. Check a recent run receipt from outside `serve` to confirm the cost line matches your provider dashboard. If you have Kanban lanes or automated workflows that do not benefit from planning, add `use_planner: false` to their configuration. The full list of changes is in the [release notes][Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
