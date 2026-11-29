---
title: "Chimera Agent 0.92.0: Cost Clarity, Configurable Planning, and Sharper Settings"
date: 2026-11-29
category: update
summary: "Runs now get accurate OpenRouter costs, the planner is configurable per lane or run, and Desktop settings search finds the routing table."
version: "0.92.0"
---

## What changes for cost tracking

Before 0.92.0, cost receipts outside the `serve` command relied on whatever rate data happened to be available. That meant receipts could be missing, stale, or wrong—especially for exact model slugs that didn't match a generic catalogue entry. If you ran an agent with a specific fine-tune, the receipt might show the base model's rate or nothing at all. Strict calls, which lock in a quote at admission time, had no guarantee that the quote survived into the final receipt.

This release switches non-`serve` runs to OpenRouter's public price index. Exact model slugs now get their own rates pulled directly from that index. When a strict call is admitted with a quote, the receipt retains that quote instead of recalculating. The `gpt-oss-20b` catalogue entry has also been refreshed, so its rates reflect current pricing. The result is that the number you see at the end of a run matches what the provider actually charged, without manual reconciliation.

## Why the planner became configurable

The planner was always on. For most agent workflows that made sense—the planner decides which tool to call next, and removing it would leave the agent without a decision-making step. But not every run needs a planner. A Kanban lane that executes a single deterministic action, an API call that already knows its sequence, or a workflow solve step with a hardcoded path all paid the latency and token cost of a planning phase they didn't use.

Now `use_planner` is a setting you can attach to Kanban lanes, API runs, and workflow solve steps. The default stays on, so existing configurations don't break. When you know a lane or run doesn't need to decide anything, you turn it off and skip the planning overhead. The change is surgical: it doesn't remove the planner from the framework, it just lets you scope it to the parts of your agent that actually benefit from it.

## Desktop settings that don't hide

Settings search in the Desktop app used to miss the model-by-role routing table. You could type the name of a role and get no results, even though the routing table was right there in the settings panel. That's fixed. Search now indexes the routing table, so you can jump directly to the role you need to reconfigure.

Two other Desktop fixes ship in this release. Routing and receipt copy read correctly in Brazilian Portuguese—before, some strings fell back to English or broke the layout. New conversations and answer-only turns now show clearer status indicators, so you know whether the agent is thinking, waiting for input, or done without guessing from a spinner.

## What stays experimental

Several experiments ran during this cycle and remain opt-in. Memory extraction got an explicit extraction model option and a deterministic pre-filter, but the benchmark was inconclusive, so the 6,000-character cap and global model stay as defaults. Cron model tiers tested a cheaper model on synthetic jobs—it was fully correct on seven of eight—but production jobs weren't measured, and defaults are unchanged. The lean Design refinement and prompt proportionality experiments also stay off by default. None of these change how your agent runs unless you explicitly enable them.

## What to do now

Update with `pip install chimera-agent --upgrade` and check your receipts on the next non-`serve` run. If you have Kanban lanes or API runs that don't need planning, add `use_planner: false` to their configuration. Desktop users should open settings and search for a role name to confirm the routing table appears. The full release notes are at [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
