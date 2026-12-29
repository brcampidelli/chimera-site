---
title: "チップ戦争はソフトウェア問題になった"
date: 2026-12-29
category: analysis
summary: "半導体製造装置への輸出規制が浮き彫りにしたのは、AIエージェントの真のボトルネックはモデルサイズではなく物理的な基盤であり、それがソフトウェア設計の考え方を変えるということだ。"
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

あなたの次のエージェントを最も強く制約するのは、ベンチマークスコアでもコンテキストウィンドウでもない。鏡だ。具体的には、ASMLのリソグラフィー装置内部にある超平坦で多層構造のミラーであり、原子数個分の幅のトランジスタを描画するために極端紫外光を成形している [[1]](https://exame.com/tecnologia/por-que-maquinas-asml-disputadas-chips-ia/)。半導体輸出を巡る政治的駆け引きが、今回のように機能不全に陥ったとき、開発者が学ぶべき本質は地政学ではない。我々のソフトウェアが当然のようにスケールし続けると前提しているハードウェアに、物理的な限界が厳然と存在するということだ。

トランプ大統領は、中国の先端AIチップへのアクセスを制限するために設計された「輸出管理近代化法案」への署名を拒否し、これを「見当違い」と呼んだ [[2]](https://www.theverge.com/ai-artificial-intelligence/1062867/trump-export-controls-modernization-act)。さらに踏み込み、規制強化は台湾を巡る紛争を引き起こし、北京を半導体自給へと駆り立てる可能性があると警告した [[3]](https://the-decoder.com/trump-warns-tighter-us-chip-export-controls-could-trigger-world-war-iii-and-a-taiwan-attack/)。法案は大統領の署名なしで成立する見込みだ。目先のニュースは米国政策の分裂だが、長期的に見て重要なのは、最先端モデルを学習させるような最先端ロジックを生み出す「装置」が、今や明確なチョークポイントとして認識され、そのチョークポイントが混乱の中で場当たり的に管理されているという事実だ。

## 基盤は所与のものではない

長年、エージェント開発は計算資源を、高価ではあるが弾力的なリソースとして扱ってきた。モデルを選び、プロンプトを最適化し、場合によってはファインチューニングする。その前提には、来年のハードウェアはより高密度で、高速で、安価になるという想定があった。その想定に、今や注釈が付いた。そのハードウェアを製造する装置は、単一の企業によって、真空中でほとんど馬鹿げたレベルの精度を要求するプロセスで作られている [[1]](https://exame.com/tecnologia/por-que-maquinas-asml-disputadas-chips-ia/)。輸出規制は、完成したチップを誰が買えるかだけを制限するのではない。それを作るための「装置」を標的にしているのだ。これは、最先端の推論用計算資源の供給が、単なる市場変数ではなく、突発的で非技術的な混乱の影響を受ける地政学的変数であることを意味する。

## 断片化した基盤のための設計

ハードウェアのパイプラインが脆弱であるならば、開発者にとって現実的な対応は、計算資源の異種混合性を、後付けの代替策ではなく、設計上の最重要制約として扱うことだ。単一の巨大なクラスタ上で動作する単一の巨大なモデルを前提とするエージェントアーキテクチャは、目に見えてひずみが生じているサプライチェーンに賭けているようなものだ。代替案は、異なるファウンドリの異なる世代のハードウェア上で動作する可能性のある、複数のより小さなモデル群を横断して推論できるシステムを設計することだ。これはダウングレードではない。異なる工学分野なのだ。タスクを分割し、より弱いモデルからの出力を評価し、結果を融合できるオーケストレーションロジックへの投資を意味する。それは、モデル評価とガバナンス（各コンポーネントが何ができて何ができないかを正確に把握すること）を、「あれば良いもの」から中核的要件へと引き上げることを意味する。モノリシックな超モデルへのアクセスを保証できないなら、検証可能で特化されたモデル群の連合が必要になる。

依然として現実的なのは、トランジスタを物理的に描画するプロセスが、今やソフトウェア設計における可視化された不安定な入力変数になったということだ。エージェントの依存関係チェーンをミラーに至る最下層まで精査する開発者は、APIエンドポイントで思考を止める開発者とは異なる選択をするだろう。前者は、優雅に機能を低下させ、異種混合のハードウェア上で動作し、明日のチップが予定通りに到着するとは想定しないシステムを構築する。後者は、それが到着しなかったときに不意を突かれることになる。
