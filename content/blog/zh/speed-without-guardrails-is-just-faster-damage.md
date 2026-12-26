---
title: "没有护栏的速度，只是更快的破坏"
date: 2026-12-26
category: analysis
summary: "同一周内的三件事，暴露了智能体开发的真正瓶颈：不是模型能力，而是我们部署速度与治理速度之间的巨大鸿沟。"
sources:
  - headline: "2026 was the year AI pace-quitting became a thing"
    url: https://techcrunch.com/2026/12/25/2026-was-the-year-ai-pace-quitting-became-a-thing/
    outlet: "TechCrunch"
    published: 2026-12-25
  - headline: "Coreia do Sul investiga uso de IA em ataque que expôs dados de 860 mil viajantes"
    url: https://www.infomoney.com.br/mundo/coreia-do-sul-ataque-cibernetico-ia-vazamento-dados-viajantes/
    outlet: "InfoMoney"
    published: 2026-12-25
  - headline: "FlashCUA is a fast, open-source alternative to OpenAI's Skydive for computer use"
    url: https://the-decoder.com/flashcua-is-a-fast-open-source-alternative-to-openais-skydive-for-computer-use/
    outlet: "The Decoder"
    published: 2026-12-25
dropped: "9 matérias examinadas de 333 reunidas, 3 lidas para este texto."
---

智能体开发的瓶颈已经转移。它不再是模型智能或推理速度，而是部署速度与治理成熟度之间的距离——这个鸿沟正在以某种方式扩大，并将决定哪些智能体能在现实世界中存活下来。

同一周内的三个信号让这一点变得具体。研究人员离开实验室，不是因为工作太难，而是因为他们相信能力进步的速度已经超过了旨在约束它的结构 [[1]](https://techcrunch.com/2026/12/25/2026-was-the-year-ai-pace-quitting-became-a-thing/)。与此同时，韩国当局正在调查一起 AI 辅助的网络攻击，该攻击泄露了 86 万名旅客的个人数据 [[2]](https://www.infomoney.com.br/mundo/coreia-do-sul-ataque-cibernetico-ia-vazamento-dados-viajantes/)。而在卡内基梅隆大学，一个团队刚刚发布了 FlashCUA，这是一个开源工具包，能让开放模型实时操作计算机——速度大约是 OpenAI Skydive 的两倍，使用 Qwen4-35B-A3B 在单张 B300 GPU 上每步响应时间约为 100 毫秒 [[3]](https://the-decoder.com/flashcua-is-a-fast-open-source-alternative-to-openais-skydive-for-computer-use/)。

这些故事没有一个关乎能力上限。它们关乎的是速度及其后果。

## 速度离职信号

“速度离职”这个词捕捉到了一些具体的东西：研究人员离开，不是因为他们反对 AI 发展，而是因为他们相信进步的速度已经让有意义的安全工作变得不可能 [[1]](https://techcrunch.com/2026/12/25/2026-was-the-year-ai-pace-quitting-became-a-thing/)。这不是哲学上的反对，而是一种操作层面的诊断。当最接近系统的人得出结论认为监督无法跟上时，我们其他人应该将其视为先行指标，而不是一个脚注。

对于智能体构建者来说，其含义很直接。如果构建前沿模型的研究人员发出信号，表明内部治理不足，那么单纯依赖模型层面的安全保证就是一个脆弱的策略。你今天部署的智能体，将在这些保证从未测试过的环境中运行。

## 不仅仅是数据泄露的事件

韩国的调查增加了更多细节。一次 AI 辅助的攻击泄露了 86 万名旅客的数据 [[2]](https://www.infomoney.com.br/mundo/coreia-do-sul-ataque-cibernetico-ia-vazamento-dados-viajantes/)。攻击方法的细节仍在调查中，但模式比具体细节更重要。AI 辅助的攻击并不新鲜。正在改变的是这种不对称性：攻击者现在可以使用以机器速度运行的智能体，将侦察、利用和数据窃取串联起来。相比之下，防御者仍然在很大程度上受限于人工速度的审批流程和静态规则集。

这不是反对智能体部署的论据。这是支持部署带有审计追踪、步骤级日志记录，以及在行为偏离预期时暂停或回滚操作能力的智能体的论据。如果你的智能体框架不把这些当作一等公民来对待，那你就是在沙子上建城堡。

## 速度是倍增器，不是功能

FlashCUA 确实很有趣。让开放模型在单张 GPU 上实时操作计算机——每步 100 毫秒——是一项工程成就 [[3]](https://the-decoder.com/flashcua-is-a-fast-open-source-alternative-to-openais-skydive-for-computer-use/)。这也让治理问题变得更加尖锐。当部署快速、强大的计算机使用智能体的门槛降低到单张 GPU 和一个开源工具包时，在没有监督的情况下运行的智能体数量将会增加。不是可能增加，而是将会增加。

速度是一个倍增器。它会放大你现有的任何治理措施。如果你没有治理，它就会放大破坏半径。如果你有步骤级的可追溯性、人机协同的检查点，以及持续运行而非仅在部署前运行一次的模型评估，速度就会变成优势，而不是负担。

## 对构建者来说，什么才是关键

三件事。第一，将研究人员的流失视为系统性风险的信号，而不是人事问题。当“速度离职”成为一个被命名的现象时，治理鸿沟就是真实存在的 [[1]](https://techcrunch.com/2026/12/25/2026-was-the-year-ai-pace-quitting-became-a-thing/)。第二，假设你的智能体会以你未曾预料到的方式被使用——包括被对手使用——并据此构建日志记录和干预点 [[2]](https://www.infomoney.com.br/mundo/coreia-do-sul-ataque-cibernetico-ia-vazamento-dados-viajantes/)。第三，像 FlashCUA 这样的开源速度提升是基础设施的胜利，但只有当你的评估和治理工具能跟上这个节奏时，它们才会让你受益 [[3]](https://the-decoder.com/flashcua-is-a-fast-open-source-alternative-to-openais-skydive-for-computer-use/)。

能存活下来的智能体，不会是速度最快的。它们将是那些构建者明白“没有护栏的速度，只是更快的破坏”的智能体。
