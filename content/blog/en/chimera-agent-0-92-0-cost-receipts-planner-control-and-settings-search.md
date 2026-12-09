---
title: "Chimera Agent 0.92.0: Cost receipts, planner control, and settings search"
date: 2026-12-09
category: update
summary: "Runs outside serve now use real-time OpenRouter pricing for cost receipts, the planner is configurable per run, and Desktop settings search finds the routing table."
version: "0.92.0"
---

## What changes for cost receipts

Before 0.92.0, cost tracking for runs executed outside `serve` relied on a static catalogue that drifted from live provider pricing. The receipt you saw after a run could be wrong—sometimes by a small margin, sometimes by enough to make capacity planning unreliable. The system had no way to know that a provider changed rates yesterday.

This release connects those runs to OpenRouter's public price index. When you use an exact model slug, the receipt now reflects the rate for that specific model at the time of the call. Strict calls—those where you pinned a particular provider or configuration—preserve the quote that was active when the run was admitted. You get a receipt that matches what the provider actually charged, not what the catalogue thought it should charge.

The `gpt-oss-20b` catalogue entry was also refreshed. If you were using that entry and noticed discrepancies, they should be gone.

## Planner is no longer always-on

The planner was a global default with no off switch. If you ran a workflow solve step, a Kanban lane, or an API call, the planner activated whether you wanted it or not. For deterministic pipelines where planning adds latency without improving output, this was friction you couldn't remove.

You can now set `use_planner` on Kanban lanes, API runs, and workflow solve steps. The default remains on—existing behavior doesn't change unless you opt out. But when you have a lane that executes a known sequence of tool calls, or a solve step where the path is already clear, you can disable planning and skip the overhead.

This matters most in production pipelines where latency is part of a service-level objective. Planning can add seconds to a run. If those seconds don't buy you a better result, you now have the control to remove them.

## Desktop settings that are actually findable

The model-by-role routing table existed in settings but didn't appear in search results. You had to know where it was and navigate to it manually. If you wanted to check which model handles summarization versus tool selection, you scrolled through a flat list of settings entries.

Settings search now indexes the routing table. Type "routing" or a role name, and the table surfaces. The same update fixes routing and receipt copy in Brazilian Portuguese, where labels were previously broken. New conversations and answer-only turns also show clearer status indicators, so you can tell whether a turn is still streaming or has completed without guessing.

## What to do now

Upgrade with `pip install chimera-agent --upgrade` and restart any running `serve` instances. If you use Desktop, download the latest installer from the releases page. The installer is unsigned and may trigger a prompt on first launch; the app verifies signatures on updater bundles after that.

Full release notes: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0)
