---
title: "Chimera Agent 0.92.0: Cost receipts, configurable planner, and searchable settings"
date: 2026-12-08
category: update
summary: "Cost receipts now use OpenRouter's public price index for accurate rates, the planner is configurable per run, and Desktop settings search finds the routing table."
version: "0.92.0"
---

## What actually changed for agent builders

Three changes in 0.92.0 alter how you control cost, planning, and configuration. The rest are experiments that stay off by default.

**Cost receipts stopped guessing.** Before this release, runs outside `serve` could report inaccurate costs. The system lacked a reliable source for model pricing, so receipts were approximate. Now those runs query OpenRouter's public price index. Exact model slugs get their own rates instead of falling back to a generic entry. Strict calls retain the quote that was used at admission, so the receipt matches what was actually charged. The `gpt-oss-20b` catalogue entry was also refreshed. If you track cost per run or per workflow, the numbers you see are the numbers that matter.

**The planner is no longer always on.** The planner was a global default with no off switch. That forced every Kanban lane, every API run, and every workflow solve step through the same planning path, even when planning added latency without improving the result. Now `use_planner` is a parameter you set on lanes, API runs, or solve steps. The default remains on, so existing behavior does not change unless you opt out. If you have lanes that execute simple, deterministic steps, you can disable planning there and keep it where reasoning helps.

**Settings search finds the routing table.** The Desktop settings panel had a search function that did not index the model-by-role routing table. You had to scroll to it manually. Now search returns it. The same update fixes routing and receipt copy in Brazilian Portuguese, where translations were broken. New conversations and answer-only turns also show clearer status, so you know what the agent is doing without inspecting logs.

## Why these changes were made this way

The cost receipt change addresses a structural problem. OpenRouter exposes a public price index, but the agent was not consuming it outside `serve`. Using that index means receipts reflect real-time pricing per model slug, not a static fallback. The strict-call behavior closes a gap where the quote at admission could differ from what the receipt showed.

The planner change is about granularity. A global toggle forces a trade-off: accept planning overhead everywhere or lose it everywhere. Making `use_planner` a per-context parameter lets you keep planning on lanes that benefit from it and remove it from lanes that do not. The default-on preserves backward compatibility.

The settings search fix is straightforward. The routing table was not indexed, so search could not surface it. Indexing it makes the table discoverable through the same path as every other setting.

## What stays experimental

Three experiments are in this release, all opt-in and off by default. Memory extraction was benchmarked and the results were inconclusive; the 6,000-character cap and global model remain the defaults, with an explicit extraction model and deterministic pre-filter available as options. Cron model tiers were tested on synthetic jobs only—seven of eight were fully correct—but production jobs were not measured, and defaults are unchanged. Design refinement and prompt proportionality experiments remain off.

## What to do now

Upgrade with `pip install chimera-agent==0.92.0`. If you run agents outside `serve`, check your cost receipts against the new pricing. If you have Kanban lanes that do not need planning, add `use_planner: false` to their configuration. Open Desktop settings and search for "routing" to confirm the table appears. Full release notes are at [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
