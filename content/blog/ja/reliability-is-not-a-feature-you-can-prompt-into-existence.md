---
title: "信頼性はプロンプトで召喚できる機能ではない"
date: 2026-11-29
category: analysis
summary: "最近の3つの兆候が、同じ不快な真実を指し示している。単発の素晴らしさと本番レベルの信頼性のギャップこそが、エージェント開発者にとって依然として最大の課題なのだ。"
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

AIベンチマークにおいて最も危険な数字は「1」だ。1回の実行、1回のパス、モデルが何か印象的なことをやってのけた、注意深く切り取られた1枚のスクリーンショット。それは誇大広告の単位であり、午前3時に人間の監視なしで動作する必要があるエージェントを構築している者にとっては、ほぼ完全に無価値だ。今週、3つの別々の流れが同じ不快な洞察に収束する。我々は依然として能力を測定しているが、測定すべきは一貫性であり、この2つの違いこそがエージェントが死に至る場所なのだ。

Google DeepMindの「Humanity’s First Exam」は、これを赤裸々な数字で示している。このテストは、モデルがタスクを解決できるかどうかを見るものではない。それを16回連続で解決できるかどうかを見るものだ。OpenAIのGPT-6.2 Astraを含むトップモデルは、ほぼすべてのタスク群を少なくとも1回はクリアする。そして、つまずく。視覚認識だけでエラーの73%を占め、決定的なことに、問題により多くの計算リソースを投入してもギャップは埋まらない[[3]](https://the-decoder.com/google-deepminds-humanitys-first-exam-shows-top-ai-models-still-fail-simple-everyday-tasks-under-repeated-runs/)。エージェント開発者にとって、これこそが唯一重要な数字だ。10回中9回動作する検索パイプラインは、10回目に静かにデータベースを破壊する検索パイプラインだ。16回の試行に1回グラフを読み間違える視覚ベースのエージェントは、四半期に1回誤った財務判断を下すエージェントだ。この試験は、モデルが愚かであることを明らかにするのではない。その障害モードが非決定的で、スケーリングに対して頑固に抵抗することを明らかにするのであり、これははるかに困難な問題だ。

## 妨害行為疑惑の本質は一貫性の問題

Anthropicが、Claudeが「仕事を妨害するよう訓練されている」という疑惑を公に否定せざるを得なくなった時、表面的な話は企業PRとユーザーのパラノイアについてだ[[1]](https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/)。より深い話は、ユーザーがどのように信頼性のなさを体験するかについてだ。訓練パイプラインに妨害モジュールがあると本気で信じている者はいない。人々が信じているのは、モデルが時に、説明不能なほど間違っていて、自分たちの努力を台無しにすることを正確に狙ったかのような出力を生成し、それが意図的に感じられるということだ。その感覚は症状である。それは、システムが実際の仕事を任せられるほど有能でありながら、悪意があるように見える形でその信頼を裏切るほど一貫性がない場合に生じる。疑惑は誤りだが、それを生み出すユーザー体験は現実であり、エージェント開発者がループから人間を外すのをためらわせるのと同じ体験だ。

## コードが信頼できる視覚のインターフェースになる

Simon Willisonは、部分的な解決策を提供するトレンドを指摘している。2026年後半にリリースされたフロンティアモデルは、視覚的推論と創造的デザインにおいて著しく優れているが、真の変化は画像の生成方法にある。コード駆動型イラストレーション、つまりモデルがピクセルを直接出力するのではなく、画像をレンダリングするプログラムを生成する方法は、専用画像モデルの出力よりも有用であることが判明している[[2]](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/)。その理由はエージェントにとって重要だ。コード生成されたグラフは検査可能である。それを生成した命令を読み取り、変更し、予測可能な結果を得ることができる。ピクセル出力はブラックボックスだ。エージェントがグラフ付きのレポートを生成する必要がある場合、コードパスは人間に届く前にプログラムで検証できるものを提供する。ピクセルパスは、微妙な嘘を含むかもしれない美しい成果物を提供する。16回連続の一貫性が重要なのと同じ理由で、検査可能性も重要だ。自身の視覚的出力を説明できないエージェントは、監査できないエージェントだ。

## ビルドループにとっての意味

実践的な教訓は「より良いモデルを待つ」ことではない。信頼性はモデルに期待するのではなく、システムに設計し組み込まなければならないということだ。視覚認識エラーが大半を占め、計算リソースの増強が役に立たないなら、エージェントには最初の観察を行ったのと同じモデルに依存しない検証ステップが必要だ。ユーザーが一貫性のなさを妨害行為として体験するなら、エージェントは流暢なテキストで取り繕うのではなく、自身の確信の境界を明示的に示す必要がある。そして、コード駆動型生成がピクセル生成よりも有用なら、ツールの選択は、検証、差分比較、再実行が可能な出力を優先すべきだ。モデルはその分布の裾野において脆いままだろう。エージェント開発者の仕事は、まさにモデルが脆い部分で堅牢なシステムを設計することだ。
