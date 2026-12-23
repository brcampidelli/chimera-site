---
title: "Chimera Agent 0.92.0: Cost receipts, planner control, and settings search"
date: 2026-12-23
category: update
summary: "Runs outside serve now show accurate OpenRouter costs, the planner can be toggled per-run, and Desktop settings search finds the routing table."
version: "0.92.0"
---

## What you pay is what you see

Cost tracking for runs outside `serve` was broken in a specific way: it relied on a stale internal catalogue. If you used a model slug that OpenRouter bills at a different rate than the generic entry, the receipt was wrong. You couldn't trust the numbers without cross-checking the provider dashboard. That friction made cost-aware development harder than it needed to be.

Version 0.92.0 switches to OpenRouter's public price index for those runs. When you pass an exact model slug, the receipt uses that model's actual rate. When you make a strict call, the receipt retains the quote that was in effect at admission time—so the number you see matches the number that was used to decide whether to proceed. The `gpt-oss-20b` catalogue entry also received a refresh to reflect current pricing.

The change matters because agent builders iterate on prompts and model choices outside `serve` constantly. Getting accurate cost feedback without leaving the terminal removes a step from the loop. You run, you see the real cost, you adjust. No dashboard tab required.

## Planner control where you need it

Before this release, the planner was a global switch. You turned it on or off for everything. That created a tension: some workflows benefit from planning, others degrade when the planner adds latency and token overhead to a task that doesn't need decomposition. You had to choose one mode and live with the trade-off.

Now `use_planner` is a per-context setting. You can set it on a Kanban lane, pass it in an API run, or configure it on a workflow solve step. The planner remains on by default, so existing behavior doesn't change unless you opt out. The difference is that you can opt out surgically. A lane that handles simple classification tasks can skip planning while the lane next to it, handling multi-step research, keeps it. API runs that call a single tool with a clear instruction can disable the overhead. Workflow steps that are already decomposed don't pay for decomposition again.

This is a control surface, not a performance claim. The planner still does what it did. You just get to decide where it runs.

## Desktop settings you can find

Settings search in the Desktop app previously missed the model-by-role routing table. If you typed "routing" or a role name into the search field, you got nothing. You had to know where the table lived and navigate to it manually. That's fixed. Search now indexes the routing table, so you can jump to it the same way you jump to any other setting.

Two localization fixes shipped alongside this. The routing table and receipt copy now read correctly in Brazilian Portuguese. New conversations and answer-only turns also show clearer status indicators, so you're not left guessing whether the agent is thinking or stuck.

## What to do now

Upgrade with `pip install chimera-agent --upgrade` and check your version with `chimera --version`. If you're on Desktop, download the latest installer from the releases page. The installers are unsigned and may prompt on first launch; the app verifies signatures on updater bundles after that.

Full release notes: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
