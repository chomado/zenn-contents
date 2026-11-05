---
title: "AI モデル自動ルーティング機能 GitHub Copilot Fusion 登場！複数モデルの「いいとこ取り」で、低コストと高性能を両立へ"
emoji: "🤖"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: [CSharp, Azure, AzureFunctions, AI, Copilot]
published: true
publication_name: microsoft
---

先週 (10/27 - 30)、サンフランシスコにて、GitHub 公式カンファレンス GitHub Universe が今年も開催されました！

https://githubuniverse.com/

そこでいくつか新機能が発表されましたが、  
この記事ではその中の **Copilot Fusion** について書いていこうと思います。

https://x.com/chomado/status/2117920358795968754

### GitHub Universe 2026 まとめ簡易版

他の発表内容はこちらの記事に簡単にまとめました

https://qiita.com/chomado/items/ce32e402cc4f14145a6c#%E6%96%B0%E7%99%BA%E8%A1%A8%E3%81%BE%E3%81%A8%E3%82%81-%E7%B0%A1%E6%98%93%E7%89%88

# Copilot Fusion 　とは

Copilot Fusionは、タスクに応じて「どのAIモデルを使うか」「複数モデルをどう組み合わせるか」を自動で決める仕組みです。 単独の新モデルではなく、モデルの選択と実行を調整するシステムで、Universe 2026で一般提供（GA）になりました。

https://github.blog/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion/

## 処理の深さレベル

ユーザーはモデル名を毎回選ぶ代わりに、Standard／High／Maxという処理の深さを指定します。

| レベル | 方針 | 向いている作業 |
|---|---|---|
| **Standard** | コスト・品質・速度のバランス。タスクごとに1モデルを選択 | 日常的な実装や質問 |
| **High** | 必要に応じて複数モデルによる処理を追加 | 複雑なバグ修正、複数ファイルの変更 |
| **Max** | 深い推論と詳細な分析を優先 | 特に難しい問題や、入念に検討したい変更 |

![](https://static.zenn.studio/user-upload/57b344124cd2-20261104.png)

↑ 私の手元の GitHub Copilot App のモデル選択のところ。`Copilot Fusion` のトグルを有効にすると、下にレベルの選択ができる。  
（私は `Max` が（組織のポリシーによって）選べないけどw）(お客様優先のため、社員は贅沢モデルが封じられているw)

### Copilot プランごとの選択可能レベル表

![](https://static.zenn.studio/user-upload/b92ac4f7e610-20261104.png)

### 料金・企業での制御

Fusion専用の追加料金はなく、実際に使った各モデルの利用料金が積み上がります。   
有料Copilotプランには、2026 年 11 月 30 日までモデル料金の 30 ％ 割引が案内されています。

企業のモデルポリシーも適用されます。管理者は Fusion が使えるモデルを制限したり、任意の処理レベルを既定値に設定したりできます。（私が Max 使えないのもこの機能のため）

## 内部では何をしている？

Fusion は必要に応じて、次の実行パターンを選びます。

| パターン | 処理の流れ |
|---|---|
| **Single** | 1つのモデルがタスクを処理 |
| **Cascade** | 効率のよいモデルが案を作成 → 評価 → 必要なら高性能モデルに引き継ぐ |
| **Critique** | モデルが案を作成 → 別モデルがレビュー → 元のモデルが修正 |

![](https://static.zenn.studio/user-upload/e34f589fb15e-20261104.png)

つまり、「軽い仕事は効率よく処理し、難しい仕事には追加の検討を投入する」という設計です。

## 性能についての公式発表

![](https://static.zenn.studio/user-upload/c445ae687974-20261104.png)

GitHub によると、Artificial Analysis Coding Agent Index (AI コーディングエージェント (LLM と実行ハーネスの組み合わせ) の性能を測るベンチマーク) では 
Fusion Max が 60 点を記録。  

Claude Code ＋ Opus 5.5 Max との差は 2 点以内で、  
比較対象に対して次の結果だったとしています。

* タスクあたりの平均 **API コスト：約半分** (すご！)
* 使用 **トークン数：約半分** (すご！)
* タスクあたりの **所要時間：約 40 ％ 短縮** (安い上に早いってどういうこと！？)

![](https://static.zenn.studio/user-upload/6addb298ee55-20261104.png)

↑ 私も聞いてて全く同じ表情したわ（右）

### 参考）GitHub Copilot benchmarks

ベンチマークが公開されています

https://benchmarks.github.com/

![](https://static.zenn.studio/user-upload/0791047700f1-20261105.png)

![](https://static.zenn.studio/user-upload/d3f7659be94e-20261105.png)

## 使い始め方と注意点

VS Code、Copilot CLI、GitHub Copilot app、JetBrains IDEsで、クライアントを更新し、モデル選択から Copilot Fusion → 処理レベルを選びます。
Fusion は全 Copilot プランで提供されますが、使えるモデルは契約と管理者設定に従います。

実際の運用では、まず Standard を普段使いにして、難しい修正で High、深い検討が必要な場面で Max へ上げる、という使い方が合理的だと思います。(私は Max 使えないけどね (しつこい)、皆はぜひ使ってみてね！)

# Q and A

## ① モデルルーティング機能、なんか「Auto」っていうのが無かったっけ

GitHub Copilot App に、自動モデルルーティング機能「Auto」というのがありました。

私も最初 発表聞いて「被ってるじゃん」「Auto どうするの？」と思いました。

でも、Auto は「処理レベル選択」とかできなかったし、複数モデル組み合わせ処理もできなかったので、
今回の Fusion のほうが より進化していますね。

そして、UI 上も、Auto が消えて、こちらの Fusion に置き換わっていました。

| 比較項目 | 従来のAuto | Copilot Fusion |
|---|---|---|
| 自動化すること | モデルの選択 | **モデルの選択＋実行方式の選択** |
| 基本的な動作 | 選んだモデルで処理 | 単一モデルで処理するか、複数モデルを組み合わせるか判断 |
| 別モデルによる評価・修正 | Autoのモデル選択には含まれない | 必要に応じて実行 |
| ユーザーが選ぶもの | Auto | **Standard／High／Max** |
| 関係 | Fusionに統合された従来機能 | Autoのモデル選択を引き継いで拡張 |

## ② HydraFusion はどうなったの

HydraFusion は、複数の AI モデルを連携させて回答の質を高める、research preview であったプロジェクトです。

https://docs.github.com/en/early-access/copilot/hydrafusion

その技術が従来の Auto と統合され、現在の Copilot Fusion になりました。

たとえば現在の Fusion には、あるモデルが案を作り、別のモデルがレビューし、元のモデルが修正する仕組みがあります。

HydraFusion から引き継いだのは、このような複数モデルのオーケストレーション（役割分担・実行の調整）の技術です。

(今から別途 HydraFusion を導入する必要はありません。 研究プレビューで HydraFusion／HydraFusion Max を使っていたユーザーも、対応する Fusion の処理レベルへ移行する案内になっています。)

# Reference

公式 change log:
Route and orchestrate models with GitHub Copilot Fusion

https://github.blog/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion/

公式ドキュメント：
About GitHub Copilot Fusion
Automatically select the right models and execution pattern for each task.

https://docs.github.com/en/copilot/concepts/models/copilot-fusion

Everything announced at GitHub Universe 2026: opening keynote recap

https://youtu.be/xbCa0aa4tRM?si=IkcBtXHAzGVOJ7nn

Copilot Fusion の話は 1:26 あたりから
