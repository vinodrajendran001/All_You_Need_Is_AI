---
title: "Sakana Code and Fugu Max v2: Closing the Loop for Evolving Agents"
source: "https://sakana.ai/sakana-code-release/?utm_source=tldrai"
author:
  - "[[Sakana AI]]"
published: 2026-12-14
created: 2026-12-16
description: "Sakana Code and Fugu Max v2: Closing the Loop for Evolving Agents"
tags:
  - "clippings"
---
![Fugu Max with Sakana Code](https://sakana.ai/assets/sakana-code-release/sakana-code-fugu-max-top.png)

*[（＊日本語は英文の後に）](#Japanese)*

Today, Sakana AI is excited to introduce **Sakana Code**, a high-performance, extensible open-source coding agent, alongside **Fugu Max v2**, our next-generation orchestration model. Together, they push the Pareto frontier for cost-efficiency and agentic performance. Built for transparency and deep customization, Sakana Code's core engine and CLI are available on GitHub under the Apache 2.0 license. Starting today, developers can access Sakana Code via a desktop application for macOS or a CLI for macOS and Linux (with Fugu Max v2 configured as the default model), while Fugu Max v2 (priced at $1.0/$4.5/$0.1 per 1M input/output/cached tokens) is also accessible directly through our API.

**Sakana Code:** [https://sakana.ai/code/](https://sakana.ai/code/)  
**Sakana Fugu:** [https://sakana.ai/fugu/](https://sakana.ai/fugu/)

## Co-Evolving Models and Harnesses

Since the release of the Fugu model series, developers have increasingly integrated our models into existing coding agents like Codex and Claude Code, and we want Fugu models to remain powerful wherever users work. However, unlocking a model’s full potential depends on the harness around it. That is, the layer that governs how context is managed, tools are invoked, and multi-step trajectories unfold. Open-sourcing this harness makes that layer transparent and extensible, laying the groundwork for co-evolution and closing the loop for recursive self-improvement (RSI). In this loop, execution signals from the harness continuously improve the model, while the model in turn refines and extends the harness itself.

This dynamic is even more powerful for an orchestration model like Fugu. In a multi-model system, improving performance goes beyond fine-tuning a single worker: it means refining how tasks are dispatched, evolving multi-agent workflows, and dynamically integrating or discovering new specialized workers as they emerge, as we recently demonstrated with [MASS](https://sakana.ai/mass/). Pairing an orchestration model with an open, extensible harness turns that entire stack into a single co-evolving system.

![Sakana Code (harness) and Sakana AI models, including Sakana Fugu and Sakana Namazu, improving each other in a loop](https://sakana.ai/assets/sakana-code-release/harness-models-loop.png)

## Sakana Code: Built for Extensibility and Fugu

To make this possible, we built Sakana Code, the agent we use for coding, document drafting, and research across the company, and the exact tool we are releasing to the public today. Simply describe your task, and the agent will analyze the code and reference files, providing a clear preview of proposed changes. With your permission, it executes commands on the fly, explaining each action and outcome in straightforward terms.

Sakana Code goes far beyond source code. Feed it your documents, datasets, or spreadsheets, and it transforms them into comprehensive reports complete with cited sources, in-depth analysis, and clear charts, saving them directly to your specified folder. You can also select individual files from Google Drive, providing only the context a task requires without granting access to your entire drive.

<video src="https://sakana.ai/assets/sakana-code-release/sakana-code-ui-demo-white.mp4" type="video/mp4" controls=""></video>

### What Makes Sakana Code Different

- **Designed around Fugu and Sakana AI's models.** Sakana Code is custom-tuned, from system instructions and tool presentation to output handling, to fit how Sakana AI's models work, including how Fugu orchestrates its agents.
- **Open source and extensible.** The core engine and CLI of Sakana Code are available on GitHub under the Apache 2.0 license. The control loop, toolset, middleware, and user interface can all be swapped out as plugins. The system prompts sent to the model are implemented as a template in the bundled middleware, so you can read it and rewrite it from the settings screen. You can even write your own middleware in WebAssembly to run right inside the harness.

## Fugu Max v2: Pushing the Cost-Performance Frontier

Powering Sakana Code is Fugu Max v2, a major upgrade built on the [Fugu Max](https://sakana.ai/fugu-max-release/) line of models designed for real-world use. Since the launch of our first-generation Sakana Fugu models in June and September 2026, we have made significant strides in efficiency and performance. Across the coding and agentic benchmarks we evaluated, Fugu Max v2 is stronger, faster, and cheaper: bringing together a diverse set of open, closed, and customized models, trained end-to-end to schedule each piece of work to the most suitable model for maximum efficiency.

### What Improves Fugu Max

- **Multi-stage training.** Training starts with pure performance maximization and progressively rewards more complex, cost-efficient orchestration strategies.
- **Rebuilt training pipeline.** The pipeline now supports stable, lower-precision training at a much larger scale.
- **Real-world training data.** The model is trained on more data and tasks based on real-world usage across diverse agentic scaffolds.
- **Adaptive mid-response re-routing.** When outages or terminal failures occur, requests are re-routed mid-response, eliminating reliance on any single provider.

## Results and Evaluations

To evaluate both halves of this release, we benchmarked Fugu Max v2 and Sakana Code along two dimensions: (1) how Fugu Max v2 compares against other frontier models in terms of performance and cost, and (2) how Sakana Code compares against other leading coding agents. In both evaluations, we measure performance against cost per task, hence positions further to the north-west are preferred.

### Pushing the Cost-Performance Pareto Frontier

When evaluated independently of its harness, Fugu Max v2 matches or exceeds the strongest models at a fraction of the cost. Across eight core benchmarks evaluated using the harness-agnostic protocol from [Artificial Analysis](https://artificialanalysis.ai/) and [OpenRouterBench](https://openrouter.ai/benchmarks/routers), our model consistently redefines the Pareto frontier across software development, terminal use, agentic execution, multi-modality, and beyond.

Software engineering

On Terminal-Bench 4.0, SWE-Atlas-QnA, and DeepSWE, Fugu Max v2 scores higher than GPT-6.2 Astra, Gemini 4 Neon, and Claude Fable 5.2, and does so despite an order of magnitude lower cost in some instances.

Beyond coding

Fugu Max v2 also tops MMMU-Pro (Vision), and ranks a close second on AutomationBench, Tau3-Banking, and our own internal SWE-Fish 2.0 benchmark of real-world agentic capabilities. On Terminal-Bench-Science 0.1, Fugu Max v2 comes within a few points of Gemini 4 Neon and Claude Fable 5.2 at roughly one-tenth to one-thirtieth of their cost per task, and stays on the cost-performance frontier; only GPT-6.2 Astra scores clearly higher.

**Benchmark details** (click to expand)

| **Benchmark** | **Fugu Max v2 score (%, effort)** | **Fugu Max v2 cost per task (USD)** | **Top compared model (score, cost per task)** | **Source for compared models** |
| --- | --- | --- | --- | --- |
| Terminal-Bench 4.0 | 72.2 (xhigh) / 67.7 (high) | 1.53 / 0.82 | Kimi K3.1 Pro 68.8 (max), $3.90 | OpenRouter |
| DeepSWE | 85.0 (high) | 0.56 | Gemini 4 Carbon 79.6 (high), $6.15 | OpenRouter |
| SWE-Atlas-QnA | 76.9 (xhigh) / 76.1 (high) | 0.89 / 0.46 | Gemini 4 Neon 71.8 (high), $1.57 | OpenRouter |
| MMMU-Pro (Vision) | 89.0 (high) | 0.03 | Claude Opus 5.5 81.8 (high), $0.026; Kimi K3.1 Pro 81.8 (high), $0.016 | OpenRouter |
| SWE-Fish 2.0 | 80.2 (xhigh) / 76.7 (high) | 0.29 / 0.16 | Gemini 4 Neon 83.6 (xhigh), $1.81 | OpenRouter |
| AutomationBench | 55.3 (xhigh) / 53.2 (high) | 0.29 / 0.14 | Gemini 4 Neon 56.3 (xhigh), $1.69 | Zapier |
| Tau3-Banking | 52.9 (high) | 0.27 | Kimi K3.1 Pro 54.6 (high), $0.66 | OpenRouter |
| Terminal-Bench-Science 0.1 | 69.0 (high) | 1.48 | GPT-6.2 Astra 78.6 (xhigh), $6.27 | Artificial Analysis |

Notes:

- Fugu Max v2 scores are from Sakana AI's runs, averaged over three repetitions of every task. Cost per task is computed from recorded token usage at $1.00 per 1M input tokens, $4.50 per 1M output tokens and $0.10 per 1M cached input tokens. The charts show only the Pareto frontier effort level for each benchmark.
- Scores and costs for other models are taken from published third-party evaluations (OpenRouter benchmark, Artificial Analysis, and Zapier's AutomationBench leaderboard), each under that source's own settings. The compared models are those shown in the figures (Gemini 4 Neon, Gemini 4 Carbon, GPT-6.2 Sol, GPT-6 Luna, GPT-6.2 Astra, Claude Opus 5.5, Claude Fable 5.2, Kimi K3.1 Pro, DeepSeek v4.1), and SWE-Fish 2.0 uses a different comparison set.
- All benchmarks were run in line with Artificial Analysis and OpenRouterBench: mini-swe-agent for the agentic benchmarks, and the same setup as those sources use for the others.

### Sakana Code vs. Other Coding Agents

To isolate the impact of the harness itself, we evaluated Sakana Code alongside Codex and Pi across multiple benchmarks.

Three takeaways stand out from our results:

1. **Sakana Code + Fugu Max v2 edges out competing setups**. It sits on the cost-performance frontier at both effort settings: at xhigh it reaches the highest average resolve rate of the harnesses we tested (75.4% at $0.57 per task), and at high it stays within 0.1 points of the best score at the lowest cost ($0.33). Pi shares the frontier at xhigh.
2. **A strong harness on its own**. Holding the model constant at GPT-6.2 Sol, Sakana Code still achieves higher resolve rates than Codex. This demonstrates that Sakana Code is a highly capable harness in its own right. Paired with its extensibility, Sakana Code gives users a strong foundation to boost everyday productivity regardless of the underlying model.
3. **Co-evolution pays off**. Holding the model constant at Fugu Max v2, Sakana Code achieves the highest scores of the harnesses we tested at xhigh effort, and at high effort it stays within 0.1 points of the best score at a lower cost per task. This serves as evidence that co-designing and co-evolving the model and harness together unlocks gains that generic harnesses leave on the table.
![](https://sakana.ai/assets/sakana-code-release/harness-en-legend.png) **Harness comparison details** (click to expand)

| **Harness + model (effort)** | **Terminal-Bench 4.0 (in-harness)** | **DeepSWE** | **Terminal-Bench 2.1** | **SWE-Bench Pro** | **SWE-Atlas-QnA** | **SWE-PolyBench Verified (reference only, not in average)** | **Average of 5 (%)** | **Cost per task (USD, all trials on 6 benchmarks)** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Sakana Code + Fugu Max v2 (xhigh) | 65.6 | 80.5 | 90.6 | 58.1 | 82.3 | 59.5 | 75.4 | 0.57 |
| Sakana Code + Fugu Max v2 (high) | 57.7 | 84.1 | 85.8 | 57.8 | 75.0 | 57.5 | 72.1 | 0.33 |
| Codex + Fugu Max v2 (xhigh) | 61.4 | 83.5 | 88.4 | 57.2 | 71.8 | 60.2 | 72.5 | 0.59 |
| Codex + Fugu Max v2 (high) | 59.3 | 81.7 | 82.4 | 57.9 | 79.8 | 59.0 | 72.2 | 0.38 |
| Pi + Fugu Max v2 (xhigh) | 65.6 | 82.0 | 86.1 | 53.7 | 79.8 | 62.0 | 73.4 | 0.55 |
| Pi + Fugu Max v2 (high) | 62.4 | 79.1 | 79.0 | 52.7 | 69.4 | 58.1 | 68.5 | 0.33 |
| Sakana Code + GPT-6.2 Sol (xhigh) | 57.0 | 70.8 | 82.8 | 56.0 | 62.1 | 61.3 | 65.7 | 0.65 |
| Sakana Code + GPT-6.2 Sol (high) | 58.2 | 73.2 | 81.0 | 56.5 | 63.7 | 57.9 | 66.5 | not measured |
| Codex + GPT-6.2 Sol (xhigh) | 59.3 | 69.9 | 79.8 | 56.0 | 58.9 | 62.0 | 64.8 | 0.61 |
| Codex + GPT-6.2 Sol (high) | 55.0 | 74.3 | 82.4 | 55.9 | 61.3 | 58.6 | 65.8 | 0.43 |

Notes:

- The same model was run inside each harness on the same task sets: three trials per task on Terminal-Bench 4.0, DeepSWE, Terminal-Bench 2.1 and SWE-Bench Pro, and one trial per task on SWE-Atlas-QnA (1,120 tasks; 3,112 trials for each harness and effort setting). The average is the unweighted mean of the five benchmarks.
- The result of SWE-PolyBench Verified is out of the table because the trial setting was not the same. SWE-PolyBench Verified runs for Sakana Code + Fugu Max v2, Codex + Fugu Max v2 and Codex + GPT-6.2 Sol did not isolate the agent's network, and some agents downloaded the task's reference fix. The Pi + Fugu Max v2 and Sakana Code + GPT-6.2 Sol runs were network-isolated.
- Cost per task is the total spend over all trials divided by the number of trials, computed from recorded token usage at each model's published prices (Atlas judge calls excluded).
- Terminal-Bench 4.0 scores differ from the model-level table because the model-level runs use the mini-swe-agent scaffold while the harness runs execute the benchmark inside each harness.

## What's Next for Sakana Code and Sakana Fugu

Today’s release of Sakana Code and Fugu Max v2 is just the first turn of the loop. Now that the harness and the orchestration model live side by side, we can truly co-evolve them. Because Sakana Code is open source, we want to evolve both Sakana Fugu and Sakana Code together with the community.

We are deeply grateful to the Sakana Fugu users and beta testers who use it day in and day out and helped make this release possible. If you have feedback or requests for Sakana Code, please send them through the in-app contact form. We would love to hear from you.

For now, the Sakana Code desktop app is available on macOS, and the CLI is compatible across macOS and Linux. We will let you know as soon as Windows support is ready.

**Sakana Code:** [https://sakana.ai/code/](https://sakana.ai/code/)  
**Sakana Fugu:** [https://sakana.ai/fugu/](https://sakana.ai/fugu/)

To get started with Sakana Code, log in to your Sakana AI account or sign up on the Sakana API Platform, where Fugu Max v2 is already configured as your default model. To help you explore, we’re offering $10 in credits for a limited time until January 31, 2027 (while supplies last; see the [Credit Supplemental Terms](https://console.sakana.ai/terms-of-service#credit-terms) for details).

**macOS download:** [https://dl.code.sakana.ai/v1/darwin-aarch64/0.2.1/Sakana%20Code.app.tar.gz](https://dl.code.sakana.ai/v1/darwin-aarch64/0.2.1/Sakana%20Code.app.tar.gz)  
**CLI install command:** `curl -fsSL https://dl.code.sakana.ai/cli/install.sh | sh`

## Sakana AI

Interested in joining us? Please see our [career opportunities](https://sakana.ai/careers/) for more information.

---

Japanese

## Sakana CodeとFugu Max v2：モデルとハーネスの共進化へ

*[Read in English](https://sakana.ai/sakana-code-release/)*

![Fugu Max with Sakana Code](https://sakana.ai/assets/sakana-code-release/sakana-code-fugu-max-top.png)

本日、Sakana AIは、コーディングエージェント「 **Sakana Code（サカナ・コード）** 」と「 **Fugu Max v2** 」を公開しました。Sakana Codeは、「Sakana Fugu（サカナ・フグ）」の最新モデルであるFugu Max v2と組み合わせることで、コストパフォーマンスにおいて、高性能と低コストをこれまでにない水準で両立しました。

Sakana Codeは、透明性と自由なカスタマイズを重視して設計したハーネスです。コアエンジンとCLI（コマンドラインツール）は、Apache 2.0ライセンスのもとGitHubで公開します。本日より、macOS向けデスクトップアプリとmacOS・Linux向けCLIとして提供を開始し、デフォルトのモデルにはFugu Max v2を設定しています。Fugu Max v2は、APIからも利用できます（100万トークンあたり入力1.0ドル／出力4.5ドル／キャッシュ入力0.1ドル）。

**Sakana Code:** [https://sakana.ai/code/](https://sakana.ai/code/)  
**Sakana Fugu:** [https://sakana.ai/fugu/](https://sakana.ai/fugu/)

## Sakana Code：Fuguに合わせて設計した、拡張可能なハーネス

今日のAIエージェントは、推論を担う言語モデルと、そのモデルを動かす「ハーネス」で構成されています。ハーネスとは、コンテキストの管理やツールの呼び出し、複数ステップにわたる作業の進め方を担う仕組みです。同じモデルでも、ハーネス次第で引き出せる力は大きく変わります。

Fuguはこれまで、主に開発者の方々に、CodexやClaude Codeといった他社のコーディングエージェント上で活用いただいてきました。今後もさまざまな環境で力を発揮できるようにしつつ、Fuguの力を最大限に引き出すために、Fuguに合わせたハーネスとしてSakana Codeを開発しました。

Sakana Codeは、やりたいことを自然言語で伝えるだけで、指定したコードやファイルを分析し、提案する変更を分かりやすい差分として表示します。許可を与えると、その場でコマンドを実行し、何をなぜ行ったのかを平易な言葉で報告します。

用途はソースコード生成にとどまりません。ドキュメント、データセット、スプレッドシートを渡せば、出典付きのレポート、詳細な分析、見やすいグラフにまとめ、指定したフォルダに保存できます。Google Driveから個別のファイルを選択できるため、ドライブ全体へのアクセスを許可することなく、タスクに必要なファイルだけを取り込めます。Sakana AIの社内では、コーディング、ドキュメント作成、リサーチといった幅広い業務に、Sakana Codeを日常的に活用してきました。

<video src="https://sakana.ai/assets/sakana-code-release/sakana-code-ui-demo-ja-white.mp4" type="video/mp4" controls=""></video>

### Sakana Codeの特徴

**Sakana AIのモデルに最適化された設計** 　Sakana Codeは、システム指示、ツールの提示方法、出力の扱いまで、Sakana FuguなどSakana AIのモデルの特性に合わせて調整しています。

**オープンソースかつ高い拡張性** Sakana CodeのコアエンジンとCLIは、Apache 2.0ライセンスのもとGitHubで公開しています。制御ループ、ツールセット、ミドルウェア、ユーザーインターフェースは、いずれもプラグインとして入れ替え可能です。モデルに送信されるシステムプロンプトは、同梱のミドルウェア内でテンプレートとして実装されており、設定画面から確認・書き換えができます。WebAssemblyで独自のミドルウェアを書き、ハーネス内で実行することも可能です。

## Fugu Max v2：性能とコストの新たなフロンティア

Sakana Fuguは、複数のAIモデルを編成して動くマルチエージェントシステムを、一つのモデルとして提供するオーケストレーションモデルです。Sakana Fuguは、2026年4月のベータ版を経て6月に正式リリースされました。9月には、多様なオープンモデルを束ね、処理の内容に応じて適したモデルに割り振ることで、性能とコスト効率の両立を目指した「Fugu Max」の提供を開始しています。

Fugu Max v2は、このFugu Maxの改良版であり、Sakana Codeのデフォルトモデルです。オープンモデル、クローズドモデル、独自にカスタマイズしたモデルを幅広く束ね、作業ごとに最適なモデルへ割り振るよう、エンドツーエンドで学習しています。私たちが評価したコーディングやエージェント関連のベンチマークでは、Fugu Max v1と比べて性能が高く、処理が速く、コストも低くなりました。

### Fugu Maxの改善点

Fugu Max v2は、アルゴリズムとインフラの両面にわたる次の改良によって実現しました。

- **多段階の学習：** 最初の段階では性能の最大化だけを目指し、段階が進むにつれて、より複雑でコスト効率の高いオーケストレーション戦略に報酬を与えています。
- **学習パイプラインの再構築：** より低い数値精度での安定した学習を、より大きな規模で行えるようにしました。
- **実利用に基づくデータ：** 多様なエージェント環境での実際の利用に基づく、より多くのデータとタスクで学習しています。
- **応答途中での切り替え：** 障害や回復不能なエラーを検知すると、応答の途中でも別のモデルに切り替えるため、特定のプロバイダーに依存しません。

## Sakana CodeとFugu Max v2の性能評価

Fugu Max v2とSakana Codeについて、以下2つの観点でベンチマーク評価を実施しました。

1. Fugu Max v2のコストパフォーマンスは他のフロンティアモデルと比べてどう位置づけられるか
2. Sakana Codeの性能は、他のコーディングエージェントと比べてどう位置づけられるか

いずれの評価でも、タスクあたりのコストに対する性能を測っており、グラフの左上に位置するほど低コストで高い性能を発揮できることを示しています。

### 性能とコストのパレートフロンティアを押し広げる

ハーネスから切り離してモデル単体で評価した場合でも、Fugu Max v2は、最上位の競合モデルに並ぶ、あるいはそれを上回る性能を、はるかに低いコストで実現しています。Artificial AnalysisとOpenRouterBenchのハーネスに依存しない評価プロトコルを用いた8つの主要ベンチマークで、Fugu Max v2は、ソフトウェア開発、ターミナル操作、エージェントとしてのタスク実行、マルチモーダルなどの領域にわたって、性能とコストのパレートフロンティアを更新しました。

ソフトウェア開発

Terminal-Bench 4.0、SWE-Atlas-QnA、DeepSWEでは、Fugu Max v2はGPT-6.2 Astra、Gemini 4 Neon、Claude Fable 5.2を上回るスコアを記録しました。一部のベンチマークでは、これらのモデルより1桁低いコストでこの結果を得ています。

コーディング以外

Fugu Max v2は、MMMU-Pro (Vision)でも最高スコアを記録しました。また、AutomationBench、Tau3-Banking、そして実世界でのエージェント能力を測る社内ベンチマークSWE-Fish 2.0では、僅差の2位です。Terminal-Bench-Science 0.1では、Gemini 4 NeonやClaude Fable 5.2に数ポイント差まで迫るスコアを、それらの10分の1から30分の1程度のタスクあたりコストで記録し、コストと性能のフロンティア上に位置しています。明確に上回っているのはGPT-6.2 Astraのみです。

ベンチマーク詳細（クリックで展開）

| **ベンチマーク** | **Fugu Max v2 スコア（%、エフォート）** | **Fugu Max v2 タスクあたりコスト（USD）** | **比較対象の最上位モデル（スコア、タスクあたりコスト）** | **比較対象の出典** |
| --- | --- | --- | --- | --- |
| Terminal-Bench 4.0 | 72.2（xhigh） / 67.7（high） | 1.53 / 0.82 | Kimi K3.1 Pro 68.8（max）、$3.90 | OpenRouter |
| DeepSWE | 85.0（high） | 0.56 | Gemini 4 Carbon 79.6（high）、$6.15 | OpenRouter |
| SWE-Atlas-QnA | 76.9（xhigh） / 76.1（high） | 0.89 / 0.46 | Gemini 4 Neon 71.8（high）、$1.57 | OpenRouter |
| MMMU-Pro (Vision) | 89.0（high） | 0.03 | Claude Opus 5.5 81.8（high）、$0.026；Kimi K3.1 Pro 81.8（high）、$0.016 | OpenRouter |
| SWE-Fish 2.0 | 80.2（xhigh） / 76.7（high） | 0.29 / 0.16 | Gemini 4 Neon 83.6（xhigh）、$1.81 | OpenRouter |
| AutomationBench | 55.3（xhigh） / 53.2（high） | 0.29 / 0.14 | Gemini 4 Neon 56.3（xhigh）、$1.69 | Zapier |
| Tau3-Banking | 52.9（high） | 0.27 | Kimi K3.1 Pro 54.6（high）、$0.66 | OpenRouter |
| Terminal-Bench-Science 0.1 | 69.0（high） | 1.48 | GPT-6.2 Astra 78.6（xhigh）、$6.27 | Artificial Analysis |

注記:

- Fugu Max v2のスコアは、Sakana AIによる計測で、全タスクを3回実行した平均です。タスクあたりのコストは、記録したトークン使用量をもとに、100 万トークンあたり入力 $1.00、出力 $4.50、キャッシュ入力 $0.10 で計算しています。図には、ベンチマークごとにパレートフロンティアなエフォートの点だけを表示しています。
- 他社モデルのスコアとコストは、公開されているOpenRouter のベンチマーク、Artificial Analysis、Zapier の AutomationBench リーダーボードから、それぞれの出典の設定のまま引用しています。比較対象は図に示したモデル（Gemini 4 Neon、Gemini 4 Carbon、GPT-6.2 Sol、GPT-6 Luna、GPT-6.2 Astra、Claude Opus 5.5、Claude Fable 5.2、Kimi K3.1 Pro、DeepSeek v4.1）で、SWE-Fish 2.0 のみ比較対象が異なります。
- すべてのベンチマークを、Artificial Analysis と OpenRouterBench と同じ設定で計測しています（エージェント系のベンチマークは mini-swe-agent、それ以外は各出典と同じセットアップ）。

### Sakana Codeと他のコーディングエージェントの比較

ハーネスそのものの効果を切り分けるため、複数のベンチマークでSakana CodeをCodexおよびPiとともに評価しました。

結果の概要は以下の通りです。

1. **Sakana CodeとFugu Max v2が他の構成をやや上回る** Sakana CodeとFugu Max v2の組み合わせは、2つのエフォート設定のいずれでもコストと性能のフロンティア上に位置しています。xhighでは、評価したハーネスの中で最も高い平均解決率（タスクあたり0.57ドルで75.4%）に到達し、highでは最も低いコスト（0.33ドル）で最高スコアとの差を0.1ポイント以内に抑えています。xhighでは、Piもフロンティア上に並んでいます。
2. **ハーネス単体でも高い性能** モデルをGPT-6.2 Solに固定した場合でも、Sakana CodeはCodexより高い解決率を示しました。Fugu以外のモデルを使う場合でも、拡張しやすいハーネスとして日常の作業に使えます。
3. **共進化の成果** モデルをFugu Max v2に固定した場合、Sakana Codeはxhighでは評価したハーネスの中で最も高いスコアを記録し、highでは最高スコアとの差を0.1ポイント以内に抑えつつ、タスクあたりのコストはより低くなっています。これは、モデルとハーネスを合わせて設計し、ともに改良していくことで、汎用的なハーネスでは得られない性能を引き出せることを示す結果です。
![](https://sakana.ai/assets/sakana-code-release/harness-ja-legend.png) ハーネス比較詳細（クリックして展開）

| **ハーネス + モデル（エフォート）** | **Terminal-Bench 4.0（ハーネス内）** | **DeepSWE** | **Terminal-Bench 2.1** | **SWE-Bench Pro** | **SWE-Atlas-QnA** | **SWE-PolyBench Verified（参考、平均に含まない）** | **5 本の平均（%）** | **タスクあたりコスト（USD、6 本全試行の平均）** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Sakana Code + Fugu Max v2（xhigh） | 65.6 | 80.5 | 90.6 | 58.1 | 82.3 | 59.5 | 75.4 | 0.57 |
| Sakana Code + Fugu Max v2（high） | 57.7 | 84.1 | 85.8 | 57.8 | 75.0 | 57.5 | 72.1 | 0.33 |
| Codex + Fugu Max v2（xhigh） | 61.4 | 83.5 | 88.4 | 57.2 | 71.8 | 60.2 | 72.5 | 0.59 |
| Codex + Fugu Max v2（high） | 59.3 | 81.7 | 82.4 | 57.9 | 79.8 | 59.0 | 72.2 | 0.38 |
| Pi + Fugu Max v2（xhigh） | 65.6 | 82.0 | 86.1 | 53.7 | 79.8 | 62.0 | 73.4 | 0.55 |
| Pi + Fugu Max v2（high） | 62.4 | 79.1 | 79.0 | 52.7 | 69.4 | 58.1 | 68.5 | 0.33 |
| Sakana Code + GPT-6.2 Sol（xhigh） | 57.0 | 70.8 | 82.8 | 56.0 | 62.1 | 61.3 | 65.7 | 0.65 |
| Sakana Code + GPT-6.2 Sol（high） | 58.2 | 73.2 | 81.0 | 56.5 | 63.7 | 57.9 | 66.5 | 実測なし |
| Codex + GPT-6.2 Sol（xhigh） | 59.3 | 69.9 | 79.8 | 56.0 | 58.9 | 62.0 | 64.8 | 0.61 |
| Codex + GPT-6.2 Sol（high） | 55.0 | 74.3 | 82.4 | 55.9 | 61.3 | 58.6 | 65.8 | 0.43 |

注記:

- 同じモデルを各ハーネスの中で、同じタスク群に対して実行しました。Terminal-Bench 4.0、DeepSWE、Terminal-Bench 2.1、SWE-Bench Pro はタスクごとに 3 回、SWE-Atlas-QnA は 1 回試行しています（1,120 タスク、ハーネスとエフォート設定の組み合わせごとに 3,112 回の試行）。平均はこの 5 本の単純平均です。
- SWE-PolyBench Verified は試行の条件が同じではなかったため、表の集計から外しています。Sakana Code + Fugu Max v2、Codex + Fugu Max v2、Codex + GPT-6.2 Sol の実行ではエージェントのネットワークを隔離しておらず、一部のエージェントがタスクの正解パッチをダウンロードしました。Pi + Fugu Max v2 と Sakana Code + GPT-6.2 Sol の実行は隔離しています。
- タスクあたりコストは、全試行の総支出を試行数で割った値で、記録したトークン使用量を各モデルの公開価格で計算しています（Atlas の判定呼び出しは除く）。
- Terminal-Bench 4.0 のスコアがモデル単体の表と異なるのは、モデル単体の計測が mini-swe-agent を使い、ハーネス比較は各ハーネスの中でベンチマークを実行しているためです。

## Sakana CodeとSakana Fuguのこれから

今回のSakana CodeとFugu Max v2のリリースは、モデルとハーネスの共進化に向けた第一歩です。ハーネスとオーケストレーションモデルの両方を自社で開発しているため、今後は両者を組み合わせて改良していくことができます。

Sakana Codeをオープンソースとして公開することで、誰もが中身を確認し、手を加えられるようにし、モデルとハーネスがともに進化する土台づくりを目指します。ハーネスでの実行から得たシグナルをモデルの改善に生かし、改善されたモデルでハーネスをさらに洗練・拡張していくことができるようになります。

この仕組みは、Sakana Fuguのように、複数のAIモデルを組み合わせて動かすシステムで、さらに大きな意味を持ちます。こうしたシステムでは、個々のモデルを改良するだけでなく、タスクの振り分け方やモデル同士の連携の仕方を見直したり、新たに登場したモデルを組み込んだりすることでも、性能を高められます。

先日発表した [MASS（Multi-Agent Self-Supervision）](https://sakana.ai/mass/) は、その一例です。MASSでは、一つの言語モデルが、タスクを解く役、マルチエージェントのワークフローを改良する役、結果を評価する役の三つを担います。そして、うまくいったワークフローの実行記録を使って、モデル自身を再学習します。ワークフローの改良とモデルの改善を一つのサイクルとして回す試みです。オーケストレーションモデルを、オープンで拡張可能なハーネスと組み合わせることで、モデルからハーネスまでを含む全体が、一つのシステムとして進化していけるようになります。

![ハーネスであるSakana Codeと、Sakana FuguやSakana NamazuなどのSakana AIのモデルが互いに改良し合う関係](https://sakana.ai/assets/sakana-code-release/harness-models-loop.png)

Sakana Fuguは今後もアップデートを続けていきます。ユーザーやコミュニティの皆さまからのご意見や貢献も取り入れながら、Sakana FuguとSakana Codeをともに改良していきたいと考えています。

日頃からSakana Fuguを使い、今回のリリースを支えてくださったユーザーおよびベータテスターの皆さまに、心より感謝申し上げます。Sakana Codeに関するご意見やご要望は、アプリ内のお問い合わせフォームからお寄せください。皆さまのフィードバックをお待ちしております。

### Sakana Codeの始め方

現在、Sakana CodeのデスクトップアプリはmacOS、CLIはmacOSとLinuxでご利用いただけます。Windowsへの対応も完了次第、お知らせいたします。

**Sakana Code:** [https://sakana.ai/code/](https://sakana.ai/code/)  
**Sakana Fugu:** [https://sakana.ai/fugu/](https://sakana.ai/fugu/)

Sakana Codeを利用するにはSakana APIプラットフォームへの登録が必要です。すでにアカウントをお持ちの場合は、ログインするだけで利用できます。デフォルトでFugu Max v2が使えます。 **2027年1月31日までの期間限定で、10ドル分のクレジットを特別に無償で提供しています** 。クレジット提供はなくなり次第終了となります。詳細は [クレジット補足規約](https://console.sakana.ai/terms-of-service#credit-terms) をご確認ください。

**macOSダウンロード：** [https://dl.code.sakana.ai/v1/darwin-aarch64/0.2.1/Sakana%20Code.app.tar.gz](https://dl.code.sakana.ai/v1/darwin-aarch64/0.2.1/Sakana%20Code.app.tar.gz)  
**CLIインストールコマンド：** `curl -fsSL https://dl.code.sakana.ai/cli/install.sh | sh`

## Sakana AI

日本でのAIの未来を、Sakana AIと一緒に切り拓いてくださる方を募集しています。当社の [募集要項](https://sakana.ai/careers/) をご覧ください。