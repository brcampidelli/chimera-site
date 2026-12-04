---
title: "Chimera Agent 0.92.0: Cost receipts, planner control, and settings search"
date: 2026-12-04
category: update
summary: "Runs outside serve now show accurate per-model costs, the planner can be disabled per lane or API call, and Desktop settings search finds the routing table."
version: "0.92.0"
---

## What changes for cost tracking

Before 0.92.0, cost receipts for runs executed outside `serve` relied on a static rate table that drifted from live pricing. If you used a specific model slug that wasn't in the table, the receipt showed a generic fallback rate or nothing at all. Strict admission calls recorded a quote but the receipt didn't surface it, so you couldn't verify what you were actually charged.

This release switches those runs to OpenRouter's public price index. Exact model slugs now resolve to their own rates instead of inheriting a family average. When a call goes through strict admission, the receipt retains the quote that was used at admission time. You get a line item that matches the decision the system made, not a post-hoc estimate. The `gpt-oss-20b` catalogue entry was also refreshed, so that model family reports current pricing.

The change matters when you run agents outside the served path—batch evaluations, one-off scripts, CI pipelines. You can now trust the receipt to reflect what the provider will bill, without cross-referencing a separate price list.

## Planner control moves to where you configure runs

The planner was always on. You couldn't turn it off for a specific Kanban lane, an API-submitted run, or a workflow solve step. If a lane contained deterministic tool chains that didn't benefit from an LLM planning pass, you paid for the planning tokens anyway. If you called the API with a pre-structured task, the planner still ran.

Version 0.92.0 adds `use_planner` as a configuration field on lanes, API runs, and solve steps. Set it to `false` and the planner is skipped for that scope. The default remains `true`, so existing setups don't change behavior. The field is scoped: a lane can disable planning while the workflow that owns it keeps planning enabled for other steps. An API call can override the lane default.

This is a cost and latency lever. Disable planning where your own code already structures the task. Leave it on where the agent needs to decompose ambiguous instructions. The control is now yours, not the framework's.

## Desktop settings become findable

Settings search previously indexed general preferences but skipped the model-by-role routing table. If you remembered the table existed, you had to scroll through the settings panel to locate it. If you didn't remember, you might not find it at all. Brazilian Portuguese users also saw broken labels in the routing and receipt copy screens.

Search now returns the routing table when you type a model name or role. The routing interface and receipt copy read correctly in Brazilian Portuguese. New conversation indicators and answer-only turn status messages are clearer, so you can tell what the agent is doing during single-response turns.

## What to do now

Upgrade with `pip install chimera-agent==0.92.0`. If you run agents outside `serve`, check your next receipt for per-model line items. If you have lanes or API calls that don't need planning, add `use_planner: false` to their configuration. Desktop users on macOS or Windows should note that installers remain unsigned and may trigger a warning on first launch; the app verifies signatures on updater bundles after that.

Full release notes: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
