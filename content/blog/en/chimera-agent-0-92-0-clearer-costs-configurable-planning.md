---
title: "Chimera Agent 0.92.0: clearer costs, configurable planning"
date: 2026-12-22
category: update
summary: "Cost receipts now use public pricing, the planner can be set per lane or run, and Desktop settings search finds model routing."
version: "0.92.0"
---

## Cost receipts you can actually reconcile

Before 0.92.0, runs outside `serve` could produce receipts that did not match the price you expected. The framework had its own view of model costs, and when a model slug was not recognized, the receipt fell back to something generic. That made it hard to explain a run's cost to yourself or to someone reviewing an invoice.

This release changes where the numbers come from. Runs outside `serve` now use OpenRouter's public price index. Exact model slugs get their own rates instead of inheriting a fallback. Strict calls retain the quote used at admission, so the receipt reflects the price that was actually accepted for the run. The `gpt-oss-20b` catalogue entry has also been refreshed.

The practical effect is smaller: when you look at a receipt, the model line and the rate line now come from the same source. If you were maintaining a local price table or patching receipts after the fact, this removes that step for the covered paths.

## Planner control where the work is defined

The planner was previously a global behavior. You could not say "this lane plans, this one does not" without changing the whole setup. That forced people to choose between planning overhead everywhere or nowhere.

With 0.92.0, `use_planner` is a setting on Kanban lanes, API runs, and workflow solve steps. The planner stays on by default, so existing behavior does not shift. But now you can turn it off for a lane that runs a fixed sequence of tool calls, or turn it on for one API run where the task benefits from a plan before execution.

This matters because planning is not free. It adds a step before the agent acts. For deterministic work, that step is pure overhead. For open-ended work, it can be the difference between a focused run and a wandering one. Being able to set it per lane or per run means the decision lives next to the work, not in a global config file.

## Desktop settings that are easier to find

Settings search now finds the model-by-role routing table. That table existed before, but if you did not know its exact name, search would not surface it. Now it does.

There are also fixes for Brazilian Portuguese readers. Routing and receipt copy read correctly in that locale. New conversations and answer-only turns show clearer status, so the Desktop app no longer leaves you guessing whether a turn is still running or has finished.

## What to do now

Upgrade to 0.92.0 and check two things. First, run a task outside `serve` and look at the receipt. Confirm the model slug and rate match what you expect from the public price index. Second, open a lane or API run where planning is unnecessary and set `use_planner` to false. If the behavior is the same and the run is faster, keep it off there.

Full release notes: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
