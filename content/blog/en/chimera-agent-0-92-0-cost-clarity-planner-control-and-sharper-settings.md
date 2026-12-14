---
title: "Chimera Agent 0.92.0: Cost Clarity, Planner Control, and Sharper Settings"
date: 2026-12-14
category: update
summary: "Release 0.92.0 brings accurate per-model cost receipts, a configurable planner, and a searchable settings UI, fixing opaque billing and rigid agent behavior."
version: "0.92.0"
---

## What was wrong with costs

Before 0.92.0, cost tracking outside the `serve` command relied on stale or mismatched pricing data. A run could report a cost that did not match the actual model used, because the system lacked a direct mapping between exact model slugs and their rates. The `gpt-oss-20b` catalogue entry was outdated, so any run referencing it showed an incorrect figure. Strict calls—where the agent must use a specific model—recorded a cost, but that cost was not necessarily the quote accepted when the call was admitted. The receipt was a number without a verifiable source.

This release fixes that. Runs outside `serve` now pull from OpenRouter's public price index. When a model slug is an exact match, the system applies its own rate instead of falling back to a generic tier. Strict calls preserve the quote from admission, so the receipt reflects the price that was actually approved. The `gpt-oss-20b` entry is refreshed. The result is a receipt you can trace back to a public source and a specific model, without manual cross-checking.

## Why the planner needed a switch

The planner was always on. For Kanban lanes, API runs, and workflow solve steps, there was no way to disable it. If a lane handled a simple, deterministic task, the planner still ran, adding latency and token consumption with no benefit. The same happened in API calls where the caller already knew the sequence of steps. The framework assumed every run needed planning, and that assumption was wrong for a class of use cases.

Version 0.92.0 introduces `use_planner` as a configuration flag. Set it on a Kanban lane, pass it in an API run, or toggle it in a workflow solve step. The planner remains on by default, so existing setups do not change behavior. When you know a task does not need planning, you turn it off and save the overhead. The change is small in surface area but removes a fixed cost that had no off switch.

## Settings you can find

The Desktop settings panel had a search field that did not index the model-by-role routing table. You could search for a model name and get no result, even though the routing table was the place where model assignments lived. Finding a routing rule meant scrolling through the full list. Brazilian Portuguese users saw broken text in the routing and receipt copy sections—labels were truncated or misaligned. New conversations and answer-only turns displayed status messages that were ambiguous: a turn could appear stuck when it was actually waiting for a model response.

Search now covers the routing table. Type a model name, and the matching role assignment appears. The routing and receipt copy sections read correctly in Brazilian Portuguese. Status indicators for new conversations and answer-only turns show distinct states—idle, waiting, streaming—so you know what the agent is doing without inspecting logs.

## What to do now

Update with `pip install chimera-agent --upgrade`. If you use the Desktop app, download the installer from the releases page. The installers are unsigned and may trigger a prompt on first launch; the app verifies signatures on updater bundles after that. To disable the planner on a lane, add `use_planner: false` to its configuration. Cost receipts now include the rate source, so check a run that uses an exact model slug to see the difference. [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
