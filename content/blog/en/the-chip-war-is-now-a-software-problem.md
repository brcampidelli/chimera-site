---
title: "The Chip War Is Now a Software Problem"
date: 2026-12-29
category: analysis
summary: "Export controls on chipmaking tools reveal that the real bottleneck for AI agents isn't model size—it's the physical substrate, and that changes how we design software."
sources:
  - headline: "Por que as máquinas da ASML são tão disputadas na corrida da IA"
    url: https://exame.com/tecnologia/por-que-maquinas-asml-disputadas-chips-ia/
    outlet: "Exame"
    published: 2026-12-28
  - headline: "Trump refuses to sign tougher AI export control bill — but will let it become law"
    url: https://www.theverge.com/ai-artificial-intelligence/1062867/trump-export-controls-modernization-act
    outlet: "The Verge"
    published: 2026-12-28
  - headline: "Trump warns tighter US chip export controls could trigger World War III and a Taiwan attack"
    url: https://the-decoder.com/trump-warns-tighter-us-chip-export-controls-could-trigger-world-war-iii-and-a-taiwan-attack/
    outlet: "The Decoder"
    published: 2026-12-28
dropped: "44 matérias examinadas de 395 reunidas, 3 lidas para este texto. Descartadas: publicado há 127h (2), publicado há 154h (2), publicado há 106h (1), publicado há 126h (1), publicado há 150h (1), publicado há 174h (1)"
---

The most important constraint on your next agent isn't a benchmark score or a context window. It's a mirror. Specifically, the ultra-flat, multilayer mirrors inside an ASML lithography machine that shape extreme ultraviolet light to print transistors a few atoms wide [[1]](https://exame.com/tecnologia/por-que-maquinas-asml-disputadas-chips-ia/). When the political machinery around chip exports seizes up, as it just did, the lesson for builders isn't about geopolitics. It's about the hard physical ceiling on the hardware our software assumes will keep scaling.

President Trump has refused to sign the Export Controls Modernization Act, a bill designed to restrict China's access to advanced AI chips, calling it "misguided" [[2]](https://www.theverge.com/ai-artificial-intelligence/1062867/trump-export-controls-modernization-act). He went further, warning that tighter controls could trigger a conflict over Taiwan and push Beijing toward chipmaking self-sufficiency [[3]](https://the-decoder.com/trump-warns-tighter-us-chip-export-controls-could-trigger-world-war-iii-and-a-taiwan-attack/). The bill will likely become law without his signature. The immediate story is a split in US policy. The lasting story is that the tools which make leading-edge logic—the kind that trains frontier models—are now a recognized chokepoint, and that chokepoint is being actively, chaotically managed.

## The substrate is not a given

For years, agent development treated compute as an elastic, if expensive, resource. You picked a model, optimized prompts, maybe fine-tuned. The assumption was that next year's hardware would be denser, faster, cheaper. That assumption now has an asterisk. The machines that produce that hardware are made by a single company, using a process that requires an almost absurd level of precision in a vacuum [[1]](https://exame.com/tecnologia/por-que-maquinas-asml-disputadas-chips-ia/). Export controls don't just limit who can buy finished chips; they target the tools to make them. This means the supply of cutting-edge inference compute is not just a market variable—it's a geopolitical one, subject to sudden, non-technical disruption.

## Designing for a fragmented substrate

If the hardware pipeline is brittle, the practical response for builders is to treat compute heterogeneity as a first-class design constraint, not a fallback. An agent architecture that assumes a single, massive model running on a single, massive cluster is betting on a supply chain that is visibly strained. The alternative is to design systems that can reason across multiple, smaller models, potentially running on different generations of hardware from different foundries. This isn't a downgrade; it's a different engineering discipline. It means investing in orchestration logic that can partition tasks, evaluate outputs from weaker models, and fuse results. It means taking model evaluation and governance—knowing exactly what each component can and cannot do—from a nice-to-have to a core requirement. If you can't guarantee access to a monolithic super-model, you need a federation of verifiable, specialized ones.

What remains practical is this: the physical process of printing transistors is now a visible, volatile input to software design. Builders who inspect their agent's dependency chain all the way down to the mirror will make different choices than those who stop at the API endpoint. The former will build systems that degrade gracefully, run on heterogeneous hardware, and don't assume tomorrow's chip will arrive on time. The latter will be surprised when it doesn't.
