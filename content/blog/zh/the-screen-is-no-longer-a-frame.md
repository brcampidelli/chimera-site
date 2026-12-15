---
title: "屏幕不再是一个框"
date: 2026-12-15
category: analysis
summary: "当智能体不再截屏，而是直接观看实时画面时，瓶颈就从感知转向了判断——而这会改变你构建的一切。"
sources:
  - headline: "OpenAI launches Skydive to let ChatGPT control computers via live video"
    url: https://the-decoder.com/openai-launches-skydive-to-let-chatgpt-control-computers-via-live-video/
    outlet: "The Decoder"
    published: 2026-12-14
  - headline: "OpenAI claims ChatGPT will use your computer faster than you can with Skydive"
    url: https://www.theverge.com/ai-artificial-intelligence/1055846/openai-skydive-chatgpt-computer-use
    outlet: "The Verge"
    published: 2026-12-14
  - headline: "The free Gemini Agent begins rolling out in Gemini app today"
    url: https://arstechnica.com/ai/2026/12/the-free-gemini-agent-begins-rolling-out-in-gemini-app-today/
    outlet: "Ars Technica"
    published: 2026-12-14
dropped: "359 matérias examinadas de 548 reunidas, 3 lidas para este texto. Descartadas: HTTP 429 (27), publicado há 19616h (4), publicado há 4812h (3), publicado há 301h (2), publicado há 7712h (2), publicado há 10200h (2)"
---

截屏和实时画面之间的区别，不在于速度，而在于“停顿”的消失。如今每一个操控计算机的智能体，都继承了一种为人类设计的节奏：看屏幕、判断发生了什么变化、执行操作、等待、再看一眼。这种节奏从来不是特性，而是为只能消化静态图像的模型所打的补丁。当这个限制消失时，计算机使用智能体的架构也会随之改变。

OpenAI 的 Skydive 让 ChatGPT 从逐帧分析截屏，转变为持续观看 macOS 桌面的实时画面 [[1]](https://the-decoder.com/openai-launches-skydive-to-let-chatgpt-control-computers-via-live-video/)。该公司声称，这套系统能在“人类所需时间的零头内”完成复杂的桌面任务 [[2]](https://www.theverge.com/ai-artificial-intelligence/1055846/openai-skydive-chatgpt-computer-use)。措辞本身不如其背后的含义重要。实时视频流意味着智能体不再需要从离散的快照中重建状态，而是直接感知运动、过渡和时间上下文。对于构建者来说，集成方式将从轮询循环转向事件驱动。

## 无停顿的感知改变了失败模式

当智能体基于截屏工作时，它的错误往往是空间性的：因为截屏过期而点错了按钮，或者误读了在帧与帧之间发生位移的 UI 元素。实时画面减少了这类错误，但引入了另一种。智能体现在必须决定何时行动，而不仅仅是在哪里行动。时机本身成了一等公民问题。一个在动画中只出现 200 毫秒的按钮，对 1 fps 的截屏循环来说是不可见的，但对 30 fps 的画面来说完全可见——前提是模型知道要去找它。

这意味着围绕静态屏幕理解构建的评估套件已经不够用了。你无法通过给智能体一个装满 PNG 的文件夹、然后检查边界框，来衡量它在实时桌面上的能力。你需要时间维度的基准测试：在这些任务中，正确的操作取决于某事何时发生，而不仅仅是在哪里出现。而构建这类基准测试的工具几乎还不存在。

## 免费的智能体改变了默认假设

同一天，Google 开始在移动端、网页端、macOS 和 Windows 上逐步推出 Gemini Agent，它存在于一个持续不断的单一对话中 [[3]](https://arstechnica.com/ai/2026/12/the-free-gemini-agent-begins-rolling-out-in-gemini-app-today/)。这个智能体是免费的。这个细节重新配置了所有在这些平台上构建的人的格局。当计算机使用能力是一个付费层级时，构建者假设用户已经做出了承诺。当它是免费的时候，智能体就变成了环境般的存在。用户会为了小而一次性的任务调用它。能存活下来的集成，是那种在用户投入几乎为零时依然能工作的集成。

这也意味着智能体的上下文窗口变成了一个持久的工作空间。一个跨设备持续存在的单一对话不是会话，而是记忆。把每次调用都当作无状态来处理的构建者，会造出健忘的智能体——相比之下，一个记得一小时前在你手机上看到过什么、现在在你笔记本上采取行动的智能体，会显得聪明得多。

## 你在这之上构建什么

实际的启示不在于采用 Skydive 或 Gemini，而在于你自己的智能体继承了哪些假设。如果你的系统在轮询屏幕，你是在为一个已经终结的世界构建。如果你的评估套件没有时间维度，你就是在测量错误的东西。如果你的集成期望一个付费且有耐心的用户，你就是在为少数人优化。

六个月后依然有效的智能体，将建立在三个前提之上：画面是实时的，记忆是跨设备的，用户的注意力是最稀缺的资源。其他一切都是实现细节。
