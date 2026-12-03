---
title: "Chimera Agent 0.92.0: clearer costs, configurable planning"
date: 2026-12-03
category: update
summary: "Version 0.92.0 brings transparent cost receipts, a configurable planner, and desktop settings fixes."
version: "0.92.0"
---

## Cost receipts you can actually read

Before this release, runs outside `serve` could leave you guessing about what a request would cost. The system relied on a price index that did not always match the model you were calling. If your agent used a specific model slug, you might see a generic rate. If a strict call was admitted at one price, the receipt could show another. That made it hard to audit a run or explain a bill.

Version 0.92.0 changes this. Runs outside `serve` now use OpenRouter's public price index. Exact model slugs get their own rates, so the receipt reflects the model you actually used. Strict calls retain the quote used at admission, which means the number you saw before the call is the number you see after it. The `gpt-oss-20b` catalogue entry has also been refreshed. If you were building cost-sensitive agents, this removes a source of silent drift between what you expected and what you paid.

## Planning where you need it

The planner was previously a global behavior. You could not turn it on for one Kanban lane and off for another, or control it per API run or workflow solve step. That forced a trade-off: either accept planning everywhere or avoid it entirely. For agents that mix quick, deterministic steps with longer reasoning tasks, that was the wrong shape.

Now `use_planner` is configurable on Kanban lanes, API runs, and workflow solve steps. The planner stays on by default, so existing behavior does not change unless you opt out. This matters because planning has a cost. A lane that just moves data between tools does not need the same overhead as a lane that decomposes a multi-step task. With this release, you can match the planning behavior to the work, not to the whole application.

## Desktop fixes that reduce friction

Settings search now finds the model-by-role routing table. Before, you could know the setting existed and still fail to locate it through search. That is fixed. Routing and receipt copy reads correctly in Brazilian Portuguese, which was broken in earlier builds. New conversations and answer-only turns show clearer status, so the UI no longer leaves you wondering whether a turn is running or finished.

## What to do now

Update to 0.92.0 and check the places where cost or planning behavior matters to you. If you run agents outside `serve`, review a receipt for an exact model slug and a strict call. If you use Kanban lanes or API runs, set `use_planner` where you need it and leave the default elsewhere. The full release notes are linked here: [Chimera Agent v0.92.0](https://github.com/brcampidelli/chimera-agent/releases/tag/v0.92.0).
