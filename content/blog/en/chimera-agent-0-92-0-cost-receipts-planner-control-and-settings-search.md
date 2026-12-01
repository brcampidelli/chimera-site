---
title: "Chimera Agent 0.92.0: Cost receipts, planner control, and settings search"
date: 2026-12-01
category: update
summary: "Cost receipts now use public pricing, the planner is configurable per lane, and Desktop settings search finds the routing table."
version: "0.92.0"
---

## What changes for cost receipts

Before 0.92.0, cost tracking outside `serve` relied on a static, internal price map that drifted from real provider rates. You could not trust the numbers in your receipt, especially when using exact model slugs or strict admission calls. The receipt was a rough estimate, not a record.

This release switches runs outside `serve` to OpenRouter's public price index. Exact model slugs now resolve to their own rates instead of falling back to a fuzzy match. Strict calls preserve the quote they received at admission, so the receipt matches the cost you were shown before the run started. The `gpt-oss-20b` catalogue entry has also been refreshed to reflect current pricing.

For anyone running agents against paid endpoints, this removes a source of budget drift. You no longer need to cross-reference receipts against provider dashboards to understand what a run actually cost. The number on the receipt is the number that matters.

## Planner control moves to where you need it

The planner was always on, everywhere. If you wanted a fast lane that skipped planning, or an API run that went straight to execution, you could not configure that. The planner toggle existed only in the global settings, which forced an all-or-nothing choice across every lane, API call, and workflow solve step.

Version 0.92.0 adds `use_planner` as a per-context setting. You can set it on individual Kanban lanes, on API runs, and on workflow solve steps. The planner stays on by default, so existing setups do not change behavior. But now you can turn it off where it adds latency without value—simple retrieval lanes, deterministic tool chains, or any path where the model does not benefit from an explicit planning phase.

This matters because planning has a real cost in tokens and time. A lane that fetches a document and summarizes it does not need a plan. A lane that orchestrates five tools across three rounds of reasoning does. Before, you paid the planning tax on both. Now you decide.

## Desktop settings become findable

Settings search in the Desktop app previously ignored the model-by-role routing table. You could search for "routing" or a role name and get no results, even though the table existed in the settings panel. You had to know where to scroll.

Search now indexes the routing table. Typing a role name or "routing" brings you directly to the assignment controls. This is a small change in code but a real reduction in friction for anyone managing multiple models across roles.

The same Desktop update fixes two localization issues. Routing labels and receipt copy now read correctly in Brazilian Portuguese, where they previously fell back to English or showed broken strings. New conversation indicators and answer-only turn statuses are also clearer, removing ambiguity about whether a turn is still running or has completed.

## What to do now

Upgrade with `pip install chimera-agent --upgrade` and restart your Desktop app if you use it. Review your Kanban lanes and API runs for places where planning adds cost without benefit—you can now set `use_planner: false` on those contexts. Check your cost receipts against the new public pricing; they should match without manual adjustment.

Full release notes: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
