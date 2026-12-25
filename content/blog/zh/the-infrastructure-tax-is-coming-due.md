---
title: "基础设施税，到了该还的时候了"
date: 2026-12-25
category: analysis
summary: "芯片出口管制与让开放网络日渐枯竭的 AI 模型，这两股压力同时袭来，将迫使智能体开发者把基础设施视为一等架构约束，而非理所当然的背景假设。"
sources:
  - headline: "Trump diz que sancionará lei que restringe venda de chips de IA à China"
    url: https://exame.com/mundo/trump-diz-que-sancionara-lei-que-restringe-venda-de-chips-de-ia-a-china/
    outlet: "Exame"
    published: 2026-12-24
  - headline: "Meta employees knew AI answers might ‘drive traffic away from publishers’"
    url: https://www.theverge.com/ai-artificial-intelligence/1062683/meta-entrepreneur-lawsuit-unredacted-quotes
    outlet: "The Verge"
    published: 2026-12-24
  - headline: "Chip crunch expected to worsen in 2027 as Trump warns of “large-scale trade war”"
    url: https://arstechnica.com/tech-policy/2026/12/chip-crunch-expected-to-worsen-in-2027-as-trump-warns-of-large-scale-trade-war/
    outlet: "Ars Technica"
    published: 2026-12-23
dropped: "38 matérias examinadas de 384 reunidas, 3 lidas para este texto. Descartadas: publicado há 83h (2), publicado há 146h (2), publicado há 78h (1), publicado há 192h (1), publicado há 198h (1), publicado há 203h (1)"
---

算力会越来越便宜，网络会源源不断地为你的智能体输送新鲜数据——这个假设，是过去三年里每个 AI 项目隐形的补贴。现在，这笔补贴正从两个方向同时被收回，而最先感受到它的不是模型提供商，而是那些把模型拼装成必须实际运行的系统的人。

一项限制向中国销售 AI 芯片的法案已在国会一致通过，现正摆在总统案头等待签署 [[1]](https://exame.com/mundo/trump-diz-que-sancionara-lei-que-restringe-venda-de-chips-de-ia-a-china/)。另一边，Ars Technica 报道称芯片短缺预计将持续恶化至 2027 年，政府同时警告大规模贸易战可能引发中国限制稀土出口 [[3]](https://arstechnica.com/tech-policy/2026/12/chip-crunch-expected-to-worsen-in-2027-as-trump-warns-of-large-scale-trade-war/)。这两件事都不是遥远的政策抽象概念。它们共同勾勒出一条即将变得更窄、更昂贵的供应链，而此刻智能体架构对算力的渴求恰恰在急剧膨胀。

## 模型融合的隐性成本

这对任何运行多模型组合的人来说影响尤为严重。Chimera 的做法——融合多个模型的输出、评估它们、在它们之间路由——本质上是用延迟和算力换取可靠性。当推理成本趋近于零时，这种取舍是合理的。当支撑推理的物理基础被夹在地缘政治的虎钳中时，这种计算方式就变了。你不会停止融合模型，但你会开始格外关心融合哪些模型、调用它们的频率，以及你的评估层本身是否足够轻量以证明其存在的价值。

让这件事从周期性变成结构性的，是第二股压力。Entrepreneur 杂志起诉 Meta 一案中一份未经编辑的法庭文件显示，该公司明知其 AI 生成的回答可能会把流量从出版商那里引走 [[2]](https://www.theverge.com/ai-artificial-intelligence/1062683/meta-entrepreneur-lawsuit-unredacted-quotes)。这不止关乎 Meta 一家。它证实了智能体开发者已经感觉到的一件事：开放网络正变得越来越不可靠，不再是一个好的事实依据来源，不是因为信息变差了，而是因为生产这些信息的经济激励正在崩塌。如果你的智能体从网络上检索信息来验证声明或收集上下文，那它正在从一口整个行业都在主动抽干的井里打水。

## 什么会先出问题

这两者的结合非常具体。芯片供应收紧推高了本地或大规模运行大模型的成本。日益稀薄的开放网络推高了依赖检索增强生成作为深度推理廉价替代品的成本。六个月前看起来还合情合理的智能体流水线——调用一个前沿模型，回退到一个较小的模型，再用实时搜索结果进行验证——现在每一步都开始暴露出问题。

最先出问题的是评估层。当算力充裕、网络数据新鲜时，你负担得起运行一个慷慨的评估器，去复核输出、比对来源并在失败时重新路由。当这两种资源都收紧时，评估是团队最先砍掉的部分，因为它的价值是间接的。而这恰恰是最不该砍的地方。在一个模型更贵、网络数据更不可信的环境里，评估层退化的智能体会频繁且静默地失败。

## 现在该构建什么

务实的回应不是囤积硬件或放弃检索。而是让评估变得更便宜，让溯源变得更明确。这意味着评估模型要小到无需 GPU 也能运行，并且是专门为此任务调优的，而不是从通用检查点借用。这意味着在缓存检索结果时要理解其时效性，让你的智能体不仅知道它检索到了什么，还知道那个来源上次出现是什么时候，以及它是否还存在。这意味着把调用外部模型的决策视为一个产生成本的事件，需要记录、审计并最小化——不是因为有人按 token 向你收费，而是因为算力容量本身不再有保障。

智能体开发者花了两年时间优化能力。下一个阶段，是在约束下优化韧性。让这一切成为可能的工具——轻量级评估器、可感知来源的检索、尊重算力预算的模型路由——恰恰是一个框架需要提供的组件，而不是留给用户自己去解决的习题。
