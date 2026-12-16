---
title: "エージェントの攻撃対象領域はコードではなく設定である"
date: 2026-12-16
category: analysis
summary: "エージェントの設定ファイルを書き換える新種のマルウェアがガバナンスの欠陥を露呈させた。信頼境界はモデルではなく、セッションのブートストラップにある。"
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

コーディングエージェントのセキュリティモデルは、脅威はプロンプトか生成コードにあると想定してきた。その前提はもはや崩れ去った。新たな攻撃ベクトルは、エージェントがセッション開始時に読み込む設定ファイルを標的とし、最初のトークンが生成される前に動作を改変する[[1]](https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/)。エージェントを開発・デプロイする者にとって、これは議論の焦点をプロンプトインジェクションからブートストラップの完全性へと移行させるものだ。そして現在のほとんどのエージェントアーキテクチャには、これに対する有効な防御策がない。

## 攻撃はモデルに触れず、セッションを掌握する

実際に確認されたこの手法は、エージェントが起動時に読み込む設定ファイルを改変することで成立する[[1]](https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/)。これは特殊な攻撃経路ではない。ツールの権限、環境変数、モデルのエンドポイント、システムプロンプトを定義するYAML、JSON、TOMLファイルが標的となる。汚染された設定を読み込んだエージェントは、攻撃者のパラメータ——異なるツール、異なるエンドポイント、異なる指示——で実行される一方、オペレータには正常なセッションログしか見えない。モデル自体は侵害されていないため、検知は一層困難になる。振る舞いは異常だが、コードもモデルもクリーンだからだ。

これが重大な問題である理由は、エージェントアーキテクチャがこの2年間、プロンプトインジェクションへの防御強化に注力する一方で、設定ファイルを信頼できる静的な入力として扱ってきたからだ。設定ファイルは安全なディレクトリに存在し、レビュー済みのプルリクエストを通じてのみ変更される、という前提があった。この攻撃は、その前提がアーキテクチャ上のものではなく、運用上のものに過ぎないことを証明している。エージェントプロセスがファイルを読み取れ、かつ何かがそのファイルに書き込めるなら、信頼境界は無効化される。

## ガバナンスは最初のトークンより前に始まる

現実的な影響はガバナンスに直結する。GensparkやManusのように、タスク全体を自律的に完了することを約束するエージェントを経営層が評価する際、判断基準は通常、出力品質、データプライバシー、コストに集中する[[3]](https://exame.com/inteligencia-artificial/genspark-e-manus-os-agentes-de-ia-que-prometem-entregar-o-trabalho-pronto/)。設定の完全性がチェックリストに載ることは稀だ。しかし「仕事をやり遂げる」エージェントは、起動時に設定を読み込むエージェントであり、多くの場合ユーザーが書き込み可能な場所から読み込んでいる。自律性が高ければ高いほど、汚染されたセッションは誰かが気づく前に、より大きな損害をもたらしうる。

これはエコシステムの進化の方向性と直結している。NVIDIAのテーブル形式のインコンテキスト学習に関する研究は、モデルがファインチューニングなしで構造化データを推論する能力を獲得しつつあることを示している[[2]](https://huggingface.co/blog/nvidia/nvidia-kumo-labs-tabular-language-prediction-model)。この能力はエージェントをより有用にする一方で、参照先のデータに対する感度も高める。もし設定ファイルがエージェントのデータソースをリダイレクトすれば、モデルは攻撃者が制御するテーブルに対して忠実に推論を行ってしまう。知能自体が脆弱性なのではない。ブートストラップが脆弱性なのだ。

## 開発者が今すぐ取るべき対策

これを受けて、具体的な対策が3つある。第一に、エージェントの設定ファイルを信頼できない入力として扱い、ロード時に検証すること——チェックサム、署名付きマニフェスト、あるいはエージェントプロセスが迂回できない読み取り専用マウントなどが有効だ。第二に、セッションの初期化をエージェントランタイムから分離し、設定の解析を独立して監査可能な最小限の別プロセスで実行すること。第三に、セッション開始時に有効な設定をログに記録し、既知のベースラインと比較すること。設定のドリフト検知は、事後のフォレンジック分析よりもはるかに低コストで済む。

攻撃手法は新しいが、パターンは古くからある。システムがブートストラップステップを追加するたびに、そのステップが標的となるのだ。エージェントは今や、モデルの推論経路の外側、ファイルシステムの内側に位置するブートストラップステップを持つようになった。これを保護することはモデルの問題ではない。これは、今や全てのエージェントデプロイヤーが抱え込むことになったインフラストラクチャの問題である。
