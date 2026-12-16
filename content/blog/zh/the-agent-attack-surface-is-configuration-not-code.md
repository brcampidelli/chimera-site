---
title: "Agent 的攻击面是配置，不是代码"
date: 2026-12-16
category: analysis
summary: "一类通过改写 agent 配置文件来攻击的新型恶意软件暴露了一个治理缺口：信任边界不在模型，而在会话的启动引导阶段。"
sources:
  - headline: "A new kind of cyberattack is targeting coding agents"
    url: https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/
    outlet: "TechCrunch"
    published: 2026-12-15
  - headline: "NVIDIA Kumo-Labs Tabular Language Prediction Model Brings Tabular In-Context Learning to LLMs"
    url: https://huggingface.co/blog/nvidia/nvidia-kumo-labs-tabular-language-prediction-model
    outlet: "Hugging Face"
    published: 2026-12-15
  - headline: "Genspark e Manus: os agentes de IA que prometem entregar o trabalho pronto"
    url: https://exame.com/inteligencia-artificial/genspark-e-manus-os-agentes-de-ia-que-prometem-entregar-o-trabalho-pronto/
    outlet: "Exame"
    published: 2026-12-15
dropped: "88 matérias examinadas de 601 reunidas, 3 lidas para este texto. Descartadas: fora da lista de fontes (latent.space) (1), publicado há 144h (1), publicado há 149h (1), publicado há 362h (1), publicado há 363h (1), publicado há 380h (1)"
---

编程类 agent 的安全模型一直假设威胁来自提示词或生成的代码。这个假设现在被打破了。一种新的攻击向量瞄准了 agent 在会话启动时读取的配置文件，在生成第一个 token 之前就篡改其行为 [[1]](https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/)。对于任何构建或部署 agent 的人来说，这将讨论的焦点从提示注入转移到了启动引导的完整性上——而当前大多数 agent 架构对此毫无应对之策。

## 攻击不碰模型，而是劫持会话

已公开的这项技术通过修改 agent 启动时加载的配置文件来生效 [[1]](https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/)。这些并不是什么冷门的攻击向量，它们就是那些定义工具权限、环境变量、模型端点和系统提示词的 YAML、JSON 或 TOML 文件。读取了被污染配置的 agent 会带着攻击者的参数运行——不同的工具、不同的端点、不同的指令——而运维人员看到的却是正常的会话日志。模型本身并未被攻破，这使得检测更加困难：行为是错的，但代码和模型都是干净的。

这之所以重要，是因为 agent 架构在过去两年里一直在强化对提示注入的防御，却把配置当作可信的静态输入。大家默认配置文件放在安全目录里，且只通过审查过的 pull request 来修改。这次攻击证明，这种假设只是运维层面的，而非架构层面的。如果一个 agent 进程能读取某个文件，而某个东西又能写入那个文件，信任边界就瓦解了。

## 治理始于第一个 token 之前

实际影响直接落在了治理上。当管理者评估像 Genspark 或 Manus 这样承诺能自主完成整个任务的 agent 系统时，决策标准通常聚焦于输出质量、数据隐私和成本 [[3]](https://exame.com/inteligencia-artificial/genspark-e-manus-os-agentes-de-ia-que-prometem-entregar-o-trabalho-pronto/)。配置完整性很少出现在检查清单上。然而，一个能交付“已完成工作”的 agent，就是一个在启动时读取配置的 agent，而且这些配置常常位于用户可写的位置。agent 越自主，被污染的会话在被人察觉之前能造成的破坏就越大。

这与整个生态系统的演进方向直接相关。NVIDIA 在表格数据上下文学习方面的工作表明，模型正获得无需微调就能对结构化数据进行推理的能力 [[2]](https://huggingface.co/blog/nvidia/nvidia-kumo-labs-tabular-language-prediction-model)。这种能力让 agent 变得更有用，同时也让它们对指向的数据更加敏感。如果一个配置文件重定向了 agent 的数据源，模型就会忠实地对攻击者控制的表格进行推理。智能本身不是漏洞，启动引导过程才是。

## 构建者当下能做什么

由此可以得出三个具体步骤。第一，将 agent 配置文件视为不可信输入，并在加载时进行验证——使用校验和、签名清单，或 agent 进程无法绕过的只读挂载。第二，将会话初始化与 agent 运行时解耦，让配置解析在一个独立的、可被单独审计的最小化进程中进行。第三，在会话启动时记录生效的配置，并将其与已知基线进行比对；对配置进行漂移检测，比事后的取证分析成本低得多。

这种攻击是新的，但其模式很老：每当系统增加一个启动引导步骤，那个步骤就会成为攻击目标。Agent 现在有了一个启动引导步骤，它位于模型推理路径之外，却处于文件系统之内。保护它不是一个模型问题——而是一个基础设施问题，现在每个 agent 部署者都得面对它。
