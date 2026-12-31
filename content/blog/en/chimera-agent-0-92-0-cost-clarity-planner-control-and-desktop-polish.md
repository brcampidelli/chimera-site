---
title: "Chimera Agent 0.92.0: Cost clarity, planner control, and desktop polish"
date: 2026-12-31
category: update
summary: "Runs outside serve now use OpenRouter's live price index for accurate receipts, the planner is configurable per lane, and desktop settings search finds the routing table."
version: "0.92.0"
---

## What you pay is what you see

Cost receipts for runs outside `serve` were built on a static price catalogue that drifted from reality. The catalogue entry for `gpt-oss-20b` was stale, and exact model slugs—the ones you actually pass—did not carry their own rates. If you ran a strict call, the receipt showed the admission quote, but the underlying calculation used whatever the catalogue had at that moment. The numbers didn't match, and you couldn't trace them.

Release 0.92.0 switches those runs to OpenRouter's public price index. The index is live, so receipts reflect the rates that applied when your run executed. Exact model slugs now resolve to their own rates instead of falling back to a fuzzy match. Strict calls retain the quote used at admission, and the receipt prints that quote. You can finally reconcile what you approved with what you were charged. The `gpt-oss-20b` entry has been refreshed to match the current index. The change is in the receipt path only—it does not alter model selection or routing.

## Planner where you need it

Before this release, the planner was a global switch. You turned it on for everything or off for everything. That forced a trade-off: accept the planner's overhead on simple lanes to get its structure on complex ones, or drop it entirely and hand-craft every step. Workflow solve steps and API runs had no toggle at all—they inherited whatever the server default was.

The `use_planner` flag is now a first-class setting on Kanban lanes, API runs, and workflow solve steps. Each lane can decide independently. The planner remains on by default, so existing lanes keep their behavior. New lanes you create can opt out without affecting others. API runs and solve steps accept the flag directly in their configuration. The flag is a boolean; there is no partial planner mode. If you set it to `false`, the agent proceeds without a planning phase. If you omit it, the default applies.

## Desktop settings you can find

Settings search in the desktop app previously skipped the model-by-role routing table. You could search for a model name and get no result, even though it was assigned to a role on the routing screen. That forced you to click through every settings category to locate the assignment. The search index now includes the routing table. Type a model slug, and the search returns the routing entry.

Two localization fixes ship in this release. The routing table and receipt copy now read correctly in Brazilian Portuguese. Previous builds showed English fallback strings for those labels. New conversations and answer-only turns also show clearer status indicators, so you can tell whether a turn is still streaming or has completed.

## Experiments: what's opt-in

Three experiment groups received updates, and all remain off by default. The memory extraction benchmark was inconclusive; the 6,000-character cap and global model stay as defaults. You can opt into an explicit extraction model and a deterministic pre-filter if you want to test them. The cron model tiers experiment showed the cheaper tier was fully correct on seven of eight synthetic jobs, but the benchmark did not cover production workloads. Defaults are unchanged. The lean Design refinement and prompt proportionality experiments are still off by default and have not graduated.

## What to do now

Upgrade with `pip install chimera-agent==0.92.0`. If you run outside `serve`, your next receipt will pull from the live price index—no configuration required. To set the planner per lane, add `use_planner: false` to the lane definition. Desktop users on macOS or Windows should download the new build; the app will verify the updater bundle signature on first launch. Full release notes are at [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
