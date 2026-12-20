---
title: "当智能体替我们做决定时，可观测性就成了架构问题"
date: 2026-12-20
category: analysis
summary: "OpenAI 最新披露的智能体透明度数据，给开发者敲响了一记警钟：如果你不在设计之初就将可观测性植入智能体的决策循环，之后就再也补不回来了。"
sources:
  - headline: "OpenAI's AI agents took on more research decisions while humans lost track"
    url: https://the-decoder.com/openais-ai-agents-took-on-more-research-decisions-while-humans-lost-track/
    outlet: "The Decoder"
    published: 2026-12-19
  - headline: "Arabic ASR with NVIDIA Nemotron 3.5 Transcribe: Why the Prompt Language Matters"
    url: https://huggingface.co/blog/nvidia/nemotron-transcribe-arabic-prompts
    outlet: "Hugging Face"
    published: 2026-12-18
  - headline: "Pocket says it has sold 600K devices as it preps to launch an agent for work automation"
    url: https://techcrunch.com/2026/12/17/pocket-says-it-has-sold-600k-devices-as-it-preps-to-launch-an-agent-for-work-automation/
    outlet: "TechCrunch"
    published: 2026-12-17
dropped: "40 matérias examinadas de 315 reunidas, 3 lidas para este texto. Descartadas: publicado há 72h (1), publicado há 86h (1), fora da lista de fontes (latent.space) (1), publicado há 127h (1), publicado há 240h (1), publicado há 245h (1)"
---

智能体实际做出的决策，与人类操作员事后能还原出的决策之间，存在一道鸿沟。这并非报告层面的问题，而是一个在你发布产品那一刻就已固化的设计约束。如果决策轨迹没有内建在智能体的执行路径里，事后挂接任何仪表盘都无法挽回。如今，这道鸿沟已经可以被量化，而数据比大多数团队预想的更糟糕。

OpenAI 披露，其 Codex 系统在 11 月做出的研究设计决策数量是 4 月的 16 倍。同期，该系统对其中较重大决策的报告率仅略低于一半。当 94 名研究人员接受测试，回答关于那些高风险决策的问题时，正确率只有 51% [[1]](https://the-decoder.com/openais-ai-agents-took-on-more-research-decisions-while-humans-lost-track/)。这并非不够勤勉，而是当决策量增速远超其配套记录手段的承载能力时，必然出现的结果。

对任何构建智能体系统的人来说，其含义直截了当：治理的基本单元是“决策”，而非“任务”。一个智能体即便正确完成了工作流，但若未留下任何可审计的痕迹来说明它为何选此路径而非彼路径，那么它产出的结果在生产环境中就不值得信任。信任需要可复现性，而可复现性要求智能体在决策点将其推理过程外化出来，而不只是记录最终输出。

## 决策日志是一等产物

把决策日志当成事后补记，在架构上就等同于构建一个没有预写日志的数据库，还指望永远不需要恢复。OpenAI 的发现表明，即便是资源充足的团队，在决策速度攀升时也会失去追踪能力。补救办法不是投入更多人肉审查，而是让智能体的决策函数发出结构化、可查询的记录，其中包含上下文、所考虑的备选方案以及选择标准。

这直接影响你如何设计智能体循环。智能体选择工具、重写提示词或挑选数据源的每一个分支，都是一个必须产生日志事件的决策点。如果你等到智能体运行结束才去总结发生了什么，那么解释最终结果所需的中间状态早已丢失。OpenAI 测试中 51% 的正确率就是一个警告：基于摘要做事后还原，比瞎猜好不了多少。

## 语言边界也是决策边界

可观测性不仅仅关乎记录显式选择，它还涵盖智能体如何解读其指令时所隐含的决策。NVIDIA 基于 Nemotron 3.5 Transcribe 的阿拉伯语自动语音识别研究表明，提示词的语言会以可测量的方式改变转录行为 [[2]](https://huggingface.co/blog/nvidia/nemotron-transcribe-arabic-prompts)。一个用某种语言接收提示词、却用另一种语言处理内容的智能体，正在无形中选择应用哪种语言框架。如果这个选择没有被暴露出来，下游用户就无从知晓为什么某些词被转录成了那个样子。

对开发者而言，这意味着提示词的语言是一个值得在每次推理调用时一并记录的参数。当你的智能体跨多种语言运行时，提示词的语言就不再是中立的元数据，而是决策面的一部分，理应进入审计轨迹。

## 能规模化的是你埋点覆盖的东西

Pocket 的发展轨迹为“智能体基础设施遇上真实采用”提供了一个具体参照。该公司报告其年化经常性收入达 2 亿美元，其中软件占比已达 30% 到 40%，同时它正准备推出一款用于工作自动化的智能体 [[3]](https://techcrunch.com/2026/12/17/pocket-says-it-has-sold-600k-devices-as-it-preps-to-launch-an-agent-for-work-automation/)。收入结构向软件倾斜的趋势表明，智能体能力正在成为产品本身，而非叠加在硬件之上的功能。

对今天构建智能体的团队来说，教训在于：早期所做的埋点选择，决定了你日后能为什么收费。如果你的智能体决策过程不透明，你卖的就是个黑盒；如果可审计，你卖的就是一个可治理、可调试、可改进的系统。这种差异会直接体现在企业合同、合规审查和续费率上。

实操层面的启示不是“记录得更多”，而是在你动手写智能体循环之前，就定好哪些决策是重要的，并让这些决策发出结构化事件。你构建的每一个智能体，终将面临 OpenAI 研究人员刚刚未能通过的那场考验。唯一能拯救你的，是把可观测性视为运行时属性、而非后处理步骤的架构设计。
