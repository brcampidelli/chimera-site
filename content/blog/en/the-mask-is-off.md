---
title: "The Mask Is Off"
date: 2026-12-30
category: analysis
summary: "When AI leaders openly call humans stupid and markets price in geopolitical fracture, the builder’s job shifts from integration to sovereignty."
sources:
  - headline: "We dug, we pestered, we published: our favorite scoops of 2026"
    url: https://techcrunch.com/2026/12/29/we-dug-we-pestered-we-published-our-favorite-scoops-of-2026/
    outlet: "TechCrunch"
    published: 2026-12-29
  - headline: "Meta’s AI chief called humans ‘stupid’ and predicted a post-AI society where humans don’t work"
    url: https://www.theverge.com/ai-artificial-intelligence/1063402/meta-ai-alexandr-wang-recording
    outlet: "The Verge"
    published: 2026-12-29
  - headline: "Ações nos EUA fecham em baixa, com IA e alta dos rendimentos gerando cautela"
    url: https://www.infomoney.com.br/mercados/acoes-nos-eua-fecham-em-baixa-com-ia-e-alta-dos-rendimentos-gerando-cautela/
    outlet: "InfoMoney"
    published: 2026-12-29
dropped: "9 matérias examinadas de 397 reunidas, 3 lidas para este texto."
---

The polite fiction that AI is being built to augment human capability is eroding, and it’s eroding from the inside. When the people bankrolling and directing the frontier models speak without a script, they don’t describe a future of co-pilots and creative partnerships. They describe obsolescence. That shift in rhetoric isn’t just a PR problem for the labs — it changes what you’re actually building against. If the stated goal of the most capitalized players is a post-human workforce, then the agent you design today sits inside a power structure, not a toolchain.

A leaked recording of Meta’s AI chief, Alexandr Wang, captures him calling humans “stupid” and predicting a society where people don’t work [[2]](https://www.theverge.com/ai-artificial-intelligence/1063402/meta-ai-alexandr-wang-recording). This isn’t a slip from a junior researcher. It’s the internal logic of a system that treats labor as a cost to be engineered away. For anyone wiring together agents that operate on behalf of users, the implication is immediate: the models you depend on are being shaped by organizations that view your end-user as the problem to be solved, not the beneficiary. Every prompt you route, every chain you compose, sits downstream of that assumption.

## The supply chain is now a weapon

While the rhetoric exposes intent, policy is hardening the physical layer. President Trump allowed legislation restricting China’s access to advanced US technology to take effect without his signature, sending US stocks lower as investors recalibrated risk around the AI sector [[3]](https://www.infomoney.com.br/mercados/acoes-nos-eua-fecham-em-baixa-com-ia-e-alta-dos-rendimentos-gerando-cautela/). The market isn’t reacting to a tariff rumor; it’s pricing in a durable fracture in the semiconductor and model supply chain. For builders, this means the hardware and model weights you rely on are now explicitly instruments of state competition. The chip in your inference cluster and the license on your base model are governed by export controls, not just terms of service.

This isn’t theoretical. The same week, TechCrunch’s retrospective on its most impactful scoops of 2026 highlighted investigations spanning cybersecurity, defense, and AI [[1]](https://techcrunch.com/2026/12/29/we-dug-we-pestered-we-published-our-favorite-scoops-of-2026/). The through-line across those stories is structural: AI is now intertwined with national security apparatuses and venture capital timelines in ways that make neutrality impossible. When you choose a model provider, you’re also choosing a jurisdiction, an alignment regime, and a set of enforced silences.

## What you build now is a governance decision

The practical takeaway isn’t to stop building. It’s to recognize that agent architecture has become a site of governance. If the labs are explicit about replacing human judgment and the state is explicit about weaponizing the supply chain, then your agent’s design — which models it calls, where inference runs, how it evaluates its own outputs — is a set of counterweights or concessions to those forces.

Concretely, three things become non-optional. First, model routing must account for jurisdiction, not just latency or cost. If your agent can’t explain why a particular model was selected for a particular task, you’ve already ceded the decision to someone else’s policy. Second, evaluation has to test for alignment with your user’s interests, not the provider’s. The benchmarks that ship with models measure what the lab cares about. Your eval harness needs to measure what happens when the model’s incentives conflict with the human at the other end. Third, fallback paths matter more than happy paths. When a model is withdrawn, censored, or repriced overnight — and the recording from Meta and the export controls both suggest this is the direction — your agent either degrades gracefully or it breaks.

The mask is off. The people building the frontier are telling you what they think of your users, and the governments regulating the hardware are telling you who gets to compute. Building an agent today means accepting that and designing accordingly.
