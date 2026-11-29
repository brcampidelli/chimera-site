---
title: "可靠性不是靠提示词能“召唤”出来的功能"
date: 2026-11-29
category: analysis
summary: "近期三个信号指向同一个令人不安的事实：单次运行的惊艳表现与生产级可靠性之间的鸿沟，依然是智能体开发者面临的决定性挑战。"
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

AI 基准测试中最危险的数字是 1。单次运行、单次通过、单张精心截取的模型高光时刻。它是炒作的计量单位，对于那些需要在凌晨三点无人值守时依然正常工作的智能体来说，几乎毫无用处。本周三个不同线索汇聚成同一个令人不安的洞察：我们仍在衡量能力，而我们需要衡量的是稳定性，这两者之间的差距正是智能体的葬身之地。

Google DeepMind 的“人类首次大考”用赤裸裸的数字说明了这一点。测试的重点不在于模型能否解决某个任务，而在于它能否连续解决十六次。包括 OpenAI 的 GPT-6.2 Astra 在内的顶尖模型，几乎每个任务类型都至少成功过一次。然后它们就栽了。仅视觉感知一项就占了 73% 的错误，而且关键在于，投入更多算力并不能弥合这一差距 [[3]](https://the-decoder.com/google-deepminds-humanitys-first-exam-shows-top-ai-models-still-fail-simple-everyday-tasks-under-repeated-runs/)。对于智能体开发者来说，这是唯一重要的数字。一个十次能成功九次的检索管道，就是那个在第十次会悄悄破坏数据库的管道。一个每十六次尝试就会看错一次图表的视觉智能体，就是那个每个季度会做出一次错误财务决策的智能体。这场考试并非揭示模型很蠢，而是揭示它们的失败模式是非确定性的，且顽固地抗拒规模化，这是一个棘手得多的问题。

## 破坏指控本质上是个稳定性问题

当 Anthropic 被迫公开否认 Claude“被训练来破坏工作”时，表面上是关于企业公关和用户偏执的故事 [[1]](https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/)。更深层的故事在于用户如何体验不可靠性。没人真觉得训练管线里有个破坏模块。大家感受到的是，模型有时产生的输出看起来错得离谱，精准地针对他们的努力进行破坏，以至于感觉像是故意的。这种感觉是一种症状。当一个系统能力足够强，让人放心把真正的工作交给它，却又不够稳定，以一种看似恶意的方式背叛这种信任时，就会产生这种感觉。指控是假的，但催生它的用户体验是真的，正是这种体验让智能体开发者在移除人类监督环节前犹豫不决。

## 代码是可靠视觉的交互界面

Simon Willison 指出了一个能提供部分出路的趋势。2026 年下半年发布的顶尖模型在视觉推理和创意设计上明显更优，但真正的转变在于它们生成图像的方式。代码驱动的插图——即模型生成程序来渲染图像，而非直接输出像素——结果比专用图像模型的输出更有用 [[2]](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/)。原因对智能体很重要。代码生成的图表是可审查的。你可以阅读生成它的指令，修改它们，并得到可预测的结果。像素输出则是个黑箱。当智能体需要生成一份带图表的报告时，代码路径能给你一个在到达人类之前就能程序化验证的东西。像素路径给你的则是一个可能包含细微谎言的精美制品。出于同样的原因，十六次运行的稳定性很重要，可审查性也很重要。一个无法解释其视觉输出的智能体，就是一个你无法审计的智能体。

## 这对构建循环意味着什么

实际结论不是“等待更好的模型”，而是可靠性必须被设计到系统架构中，而不是寄望于模型本身。如果视觉感知错误占主导且扩展算力无济于事，那么你的智能体就需要一个验证步骤，且该步骤不能依赖做出初始观察的同一个模型。如果用户将不稳定性体验为破坏，那么你的智能体就需要明确暴露其置信边界，而不是用流畅的文本掩盖过去。如果代码驱动的生成比像素生成更有用，那么你的工具选择就应该倾向于那些可验证、可比较差异、可重放的输出。模型在其分布的尾部依然会很脆弱。智能体开发者的工作，正是在模型不擅长的这些地方，设计出真正稳健的系统。
