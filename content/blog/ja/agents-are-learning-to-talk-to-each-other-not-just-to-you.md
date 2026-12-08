---
title: "エージェントはあなただけと話すのではなく、互いに会話することを学びつつある"
date: 2026-12-08
category: analysis
summary: "今週発表された3つのニュースは、孤立したエージェントのデモから、エージェント間通信、音声、物理世界でのアクションのためのインフラへの移行を示している。これは、あなたが構築すべきものを変える。"
sources:
  - headline: "Instinct and DoorDash team up for agent-led deliveries"
    url: https://techcrunch.com/2026/12/07/instinct-and-doordash-team-up-for-agent-led-deliveries/
    outlet: "TechCrunch"
    published: 2026-12-07
  - headline: "Nvidia, Microsoft, and OpenAI team up to connect AI agents"
    url: https://www.theverge.com/ai-artificial-intelligence/1051371/nvidia-microsoft-openai-ai-agents-connect
    outlet: "The Verge"
    published: 2026-12-07
  - headline: "Cohere's Transcribe 2 tops open-weight speech recognition benchmarks"
    url: https://the-decoder.com/coheres-transcribe-2-tops-open-weight-speech-recognition-benchmarks/
    outlet: "The Decoder"
    published: 2026-12-07
dropped: "90 matérias examinadas de 599 reunidas, 3 lidas para este texto. Descartadas: publicado há 74h (2), publicado há 171h (2), fora da lista de fontes (latent.space) (2), publicado há 170h (1), publicado há 188h (1), publicado há 276h (1)"
---

あなたが今日構築するエージェントは、単独では動作しない。他のエージェントにタスクを引き継ぎ、人間の音声を聞き、物理世界でのアクションをトリガーするようになる。その未来は今週、憶測の域を出た。連携されたものではないが、すべて同じ方向を指している3つの個別の発表は、マルチエージェントシステムの基盤がまさに今組み立てられていることを示している。そして、プロトコル、モデル、統合面に関するあなたの選択が、そのエコシステムに参加できるか、締め出されるかを決定する。

## プロトコル層が形成されつつある

Nvidia、Microsoft、OpenAIは、異なるプロバイダーのエージェント同士が会話できるようにすることを目的とした「Interoperable Context」と呼ばれる共同取り組みを発表した。この計画には、既存の相互運用性標準の採用と、ギャップが残る部分での新標準の開発が含まれる[[2]](https://www.theverge.com/ai-artificial-intelligence/1051371/nvidia-microsoft-openai-ai-agents-connect)。これは製品発表ではない。普及の数ヶ月から数年前に先行して行われる、インフラストラクチャの作業だ。構築者にとって、シグナルは明確だ。他のエージェントとコンテキストを交換できないエージェントは、レガシーアーティファクトになる。今日エージェントを設計しているなら、自分が構築していないものに構造化された状態を渡せるかどうかを自問すべきだ。その答えは、プロンプトエンジニアリングの品質よりもすぐに重要になる。

## 音声がデフォルトのインターフェースになる

Cohereは、現在のベンチマークでトップとなる2つのオープンウェイト自動音声認識モデル、Transcribe 2とTranscribe 2 Nanoをリリースした[[3]](https://the-decoder.com/coheres-transcribe-2-tops-open-weight-speech-recognition-benchmarks/)。オープンウェイトとは、ローカルで実行し、ファインチューニングし、コールごとのコストなしで統合できることを意味する。エージェント構築者にとって、これは入力面を変える。音声はもはや、プロプライエタリAPIの背後にゲートされたプレミアム機能ではない。会議、工場の現場、キッチンでの会話を聞くエージェントは、調達の決定ではなく、週末のプロジェクトになる。現実的な意味合いとして、あなたのエージェントがテキストしか受け付けないなら、それは安価でコモディティ化しつつあるモダリティを除外するという意図的な選択をしていることになる。

## エージェントが物理世界に越境する

InstinctとDoorDashは、エージェント主導の食事配達を可能にする提携を発表した[[1]](https://techcrunch.com/2026/12/07/instinct-and-doordash-team-up-for-agent-led-deliveries/)。この発表は、エージェントを通じてブリトーを注文するという目新しさとして片付けられやすいが、その基盤にあるアーキテクチャが重要だ。エージェントがトランザクションを開始し、その結果、物理的な商品が玄関に届く。それには、支払い、住所解決、リアルタイムのステータス追跡、レストランが閉まっているかドライバーが遅れている場合のエラーハンドリングが必要となる。これらの各ステップは、純粋なデジタルエージェントが決して直面しない障害点だ。エージェントを物理世界で動作させたい構築者は、レイテンシ、フォールバックパス、ヒューマンインザループのチェックポイントを設計する必要がある。DoorDashの統合は、そのインターフェースがどのようなものになるかの初期の例だ。

## これがあなたのスタックにとって意味すること

3つの流れが収束する。相互運用性は、エージェントが共通言語を話さなければならないことを意味する。オープンウェイト音声モデルは、彼らが聞かなければならないことを意味する。物理世界との統合は、彼らが行動しなければならないことを意味する。これらが組み合わさり、最小限の実行可能なエージェントを再定義する。あなたが構築しているエージェントは、たとえまだ会話する相手がいなくても、コンテキスト共有インターフェースを公開すべきだろう。最初のユーザーがタイプするとしても、音声入力を受け付けるべきだろう。そして、トランザクションに関わるなら、人間がノーと言える明確な境界を持つべきだろう。これには、より大きなモデルは必要ない。必要なのは、プロトコルが他者の前提の上で固まる前に、早期に行う異なるアーキテクチャ上の決定だ。
