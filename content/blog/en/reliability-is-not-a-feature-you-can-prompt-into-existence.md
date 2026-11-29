---
title: "Reliability Is Not a Feature You Can Prompt Into Existence"
date: 2026-11-29
category: analysis
summary: "Three recent signals point to the same uncomfortable truth: the gap between single-run brilliance and production-grade reliability is still the defining challenge for agent builders."
sources:
  - headline: "Anthropic denies that Claude is ‘trained to sabotage work’"
    url: https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/
    outlet: "TechCrunch"
    published: 2026-11-28
  - headline: "Code-driven AI illustrations are more useful than images from dedicated image models"
    url: https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/
    outlet: "Simon Willison"
    published: 2026-11-28
  - headline: "Google Deepmind's \"Humanity's First Exam\" shows top AI models still fail simple everyday tasks under repeated runs"
    url: https://the-decoder.com/google-deepminds-humanitys-first-exam-shows-top-ai-models-still-fail-simple-everyday-tasks-under-repeated-runs/
    outlet: "The Decoder"
    published: 2026-11-28
dropped: "397 matérias examinadas de 600 reunidas, 3 lidas para este texto. Descartadas: HTTP 429 (24), publicado há 19232h (4), fora da lista de fontes (latent.space) (4), publicado há 4428h (3), publicado há 7328h (2), publicado há 9816h (2)"
---

The most dangerous number in AI benchmarking is one. A single run, a single pass, a single carefully framed screenshot of a model doing something impressive. It is the unit of hype, and it is almost entirely useless to anyone building an agent that needs to work at 3 a.m. without human supervision. Three separate threads this week converge on the same uncomfortable insight: we are still measuring capability when what we need to measure is consistency, and the difference between those two things is where agents go to die.

Google DeepMind’s “Humanity’s First Exam” puts this in stark numerical terms. The test is not about whether a model can solve a task. It is about whether it can solve it sixteen times in a row. The top models, including OpenAI’s GPT-6.2 Astra, clear nearly every task family at least once. Then they stumble. Visual perception alone accounts for 73 percent of the errors, and crucially, throwing more compute at the problem does not close the gap [[3]](https://the-decoder.com/google-deepminds-humanitys-first-exam-shows-top-ai-models-still-fail-simple-everyday-tasks-under-repeated-runs/). For an agent builder, this is the only number that matters. A retrieval pipeline that works nine times out of ten is a retrieval pipeline that silently corrupts a database on the tenth. A vision-based agent that misreads a chart once every sixteen attempts is an agent that makes a wrong financial decision once a quarter. The exam does not reveal that models are stupid. It reveals that their failure modes are non-deterministic and stubbornly resistant to scaling, which is a much harder problem.

## The Sabotage Accusation Is Really a Consistency Problem

When Anthropic is forced to publicly deny that Claude is “trained to sabotage work,” the surface story is about corporate PR and user paranoia [[1]](https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/). The deeper story is about how users experience unreliability. Nobody seriously believes there is a sabotage module in the training pipeline. What people believe is that the model sometimes produces output that looks so inexplicably wrong, so precisely targeted at undoing their effort, that it feels intentional. That feeling is a symptom. It arises when a system is capable enough to be trusted with real work but inconsistent enough to betray that trust in ways that appear malicious. The accusation is false, but the user experience that spawns it is real, and it is the same experience that makes agent builders hesitate before removing the human from the loop.

## Code Is the Interface for Reliable Vision

Simon Willison points to a trend that offers a partial way out. Frontier models released in the second half of 2026 are markedly better at visual reasoning and creative design, but the real shift is in how they produce images. Code-driven illustrations — where the model generates a program that renders the image rather than outputting pixels directly — turn out to be more useful than dedicated image model outputs [[2]](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/). The reason matters for agents. A code-generated chart is inspectable. You can read the instructions that produced it, modify them, and get a predictable result. A pixel output is a black box. When an agent needs to generate a report with a graph, the code path gives you something you can validate programmatically before it reaches a human. The pixel path gives you a beautiful artifact that might contain a subtle lie. For the same reason that sixteen-run consistency matters, inspectability matters. An agent that cannot explain its visual output is an agent you cannot audit.

## What This Means for the Build Loop

The practical takeaway is not “wait for better models.” It is that reliability must be architected into the system, not expected from the model. If visual perception errors dominate and scaling compute does not help, then your agent needs a verification step that does not rely on the same model that made the initial observation. If users experience inconsistency as sabotage, then your agent needs to expose its confidence boundaries explicitly rather than papering over them with fluent text. And if code-driven generation is more useful than pixel generation, then your tool selection should favor outputs that can be validated, diffed, and replayed. The models are not going to stop being brittle in the tails of their distribution. The job of the agent builder is to design systems that are robust precisely where the models are not.
