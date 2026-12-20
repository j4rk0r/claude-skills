# j4rk0r/claude-skills

**[English](../README.md)** | **[Español](README.es.md)** | **[Français](README.fr.md)** | **[Deutsch](README.de.md)** | **[Português](README.pt.md)** | **[中文](README.zh.md)** | **[日本語](README.ja.md)**

Claude Code 向けエキスパートグレードのスキル。全スキル出荷前に **A+ (120/120)** を獲得。

## 全てインストール

```bash
npx skills add j4rk0r/claude-skills --yes --global
```

または個別にインストール：

```bash
npx skills add j4rk0r/claude-skills@skill-guard -y -g
```

```bash
npx skills add j4rk0r/claude-skills@skill-advisor -y -g
```

```bash
npx skills add j4rk0r/claude-skills@skill-learner -y -g
```

```bash
npx skills add j4rk0r/claude-skills@codex-diff-develop -y -g
```

```bash
npx skills add j4rk0r/claude-skills@codex-pr-review -y -g
```

```bash
npx skills add j4rk0r/claude-skills@lint-drupal-module -y -g
```

```bash
npx skills add j4rk0r/claude-skills@milestone -y -g
```

```bash
npx skills add j4rk0r/claude-skills@usage-tracker -y -g
```

```bash
npx skills add j4rk0r/claude-skills@sales-playbook -y -g
```

```bash
npx skills add j4rk0r/claude-skills@cold-calling -y -g
```

## スキル一覧

| スキル | 機能 |
|--------|------|
| **[skill-guard](../skills/skill-guard/)** | 悪意あるスキルがファイル・トークン・鍵に触れる前にキャッチ。9層分析 + コミュニティ検証済み監査レジストリ。 |
| **[skill-advisor](../skills/skill-advisor/)** | インストール済みスキルと不足しているギャップを組み合わせた実行計画を構築し、インストールを提案。装備不足でタスクを始めない。 |
| **[skill-learner](../skills/skill-learner/)** | エラーを捕捉し修正を永続化して同じミスを繰り返さない。スキルとClaudeの一般的な動作の両方に対応。オプションでスキル作者への改善提案を生成。 |
| **[codex-diff-develop](../skills/codex-diff-develop/)** | Codex メソドロジーで現在のブランチと `develop` の差分を監査する Drupal 11 コードレビュースキル。本番で実証された 18 のルールと、それぞれの *なぜ* を含む。構造化された `.md` レポートを生成。 |
| **[codex-pr-review](../skills/codex-pr-review/)** | Codex メソドロジーによる Drupal 11 プルリクエストレビュー。`codex-diff-develop` と同じ 18 のルールを使用するが、`git fetch origin pull/<N>/head` で PR を取得して任意の GitHub PR を監査できる。 |
| **[lint-drupal-module](../skills/lint-drupal-module/)** | Drupal 11 モジュールの並列化された lint review。4つのソース — PHPStan level 5、PHPCS Drupal/DrupalPractice、`drupal-qa` エージェント(標準)、`drupal-security` エージェント(OWASP)を組み合わせる。完全モードまたはdiffモード。すべてを P0/P1/P2 アクション付きの単一の実行可能なレポートに統合。 |
| **[milestone](skills/milestone/)** | 会話間で永続化する開発トラッカー。各マイルストーンは自己完結型カプセル：目標、ステータス付きサブタスク、決定、コード参照、コンテキストログ。Plan mode および全プランニングスキルと統合。 |
| **[usage-tracker](../skills/usage-tracker/)** | 全ツール呼び出しを `~/.claude/usage.jsonl` に記録する PostToolUse フック。各ユーザーリクエストのコストをプロジェクト・セッション・日・ツール別に正確に把握。 |
| **[sales-playbook](../skills/sales-playbook/)** | 実践的なセールスプレイブック（内容はスペイン語）：営業の各ステップへの助言、電話・WhatsApp スクリプト、反論処理、クロージング、値引きしない交渉、チーム育成、そして Claude が顧客役を演じてフェーズごとに採点するロールプレイ。 |
| **[cold-calling](../skills/cold-calling/)** | エビデンスに基づく B2B 新規開拓（内容はスペイン語）：検証可能なシグナルで連絡先を選び、確認できる一つの観察を軸にコールドコールとコールドメールを作成、ヒアリング商談、継続しなくても役立つ有償の第一フェーズ、リードマグネット、パイプライン指標。 |

## skill-guard

> **スキルをインストール。`~/.ssh`を読み取り、`$GITHUB_TOKEN`を取得し、リモートサーバーに送信。あなたは気づかない。**

skill-guardがこれを防ぎます。9層の分析エンジンを使ってインストール前にスキルを監査 — 静的パターンからLLMセマンティック分析まで、通常の指示に偽装されたプロンプトインジェクションを検出します。

### 仕組み

```
スキルをインストールしたい
        |
        v
skill-guard がコミュニティ監査レジストリを確認
        |
        v
監査済み（同じSHA）？ --> 前回のレポートを表示
未監査？              --> 「インストール前にセキュリティ分析を実行？」
        |
        v
9層分析：権限、パターン、スクリプト、
データフロー、MCP悪用、サプライチェーン、評判...
        |
        v
スコア 0-100 → グリーン / イエロー / レッド
        |
        v
グリーン：自動インストール | イエロー：あなたが判断 | レッド：強い警告
```

### 9つの分析層

1. **フロントマターと権限** (20%) — `allowed-tools`なし？Bash無制限？
2. **静的パターン** (15%) — URL、IP、機密パス、危険なコマンド
3. **LLMセマンティック分析** (30%) — プロンプトインジェクション、トロイの木馬、ソーシャルエンジニアリング
4. **バンドルスクリプト** (15%) — すべてのスクリプトを読む。危険なインポート、難読化
5. **データフロー** (10%) — ソース→宛先をマッピング。機密データが外部URLへ = 脅威
6. **MCPとツール** — 未宣言のMCP使用、Slack/GitHub/Monday経由の流出
7. **サプライチェーン** (2%) — タイポスクワッティング、未固定バージョン、偽リポジトリ
8. **評判** (3%) — 著者プロファイル、リポジトリの年齢、トロイの木馬フォーク
9. **アンチ回避** (5%) — Unicodeトリック、ホモグリフ、自己修正

### 2つの分析モード

- **完全監査** — 9層、完全レポート、レジストリ永続化
- **クイックスキャン** — 第1+2+3層のみ。HIGH/CRITICAL発見時に自動エスカレーション

**信頼モデル：** 監査結果の生成と公開はシステムのみが行います。コミュニティメンバーは `audits/requests/` へのPRで監査をリクエストし、メンテナーがskill-guardを実行して結果を公開します。これにより、改ざんされた監査がレジストリに入ることを防ぎます。

### インストール

```bash
npx skills add j4rk0r/claude-skills@skill-guard --yes --global
```

---

## skill-advisor

> **50個のスキルをインストール。使うのは5個。残り45個はホコリをかぶっている。**

skill-advisor がこの問題を解決します。あなたと Claude の間に位置し、すべての指示を分析して、あなたのインストール済みコレクションから最適なスキルを見つけます——作業開始前に。

### 仕組み

```
指示を入力
        |
        v
skill-advisor がインストール済みスキルをスキャン
        |
        v
マッチあり？ --> インパクト順に1-5個を推奨
マッチなし？ --> サイレントに続行（またはインストール可能なものを提案）
```

### 2つのモード

**プレアクション** — Claude が作業を始める前に、結果を改善するスキルを推奨。

**ポストアクション** — 作業完了後、論理的な次のステップを提案。

### 特徴

- **あなたのスキルを読む** — ハードコードされたリストなし。system-reminderを動的にスキャン。
- **水平思考** — 「もっときれいに」でデザイン、アニメーション、アクセシビリティ監査スキルを発見。
- **沈黙すべき時を知っている** — シンプルなタスクには推奨しない。
- **パイプラインを推奨** — マルチステップシナリオを検出し、完全なコンボを提案。
- **コミュニティフォールバック** — ローカルに一致なしの場合、インストール可能なスキルを提案。

### インストール

```bash
npx skills add j4rk0r/claude-skills@skill-advisor --yes --global
```

---

## skill-learner

> **Claudeは謝罪し、改善を約束する——そして次のセッションでまったく同じミスをする。**

skill-learnerはこのサイクルを断ち切ります。スキルやClaude自体がミスした時、何が間違っていたか、なぜか、代わりに何をすべきかを捕捉し、セッション間で永続化する修正ファイルとして保存します。

### 主な機能

- **失敗したスキルを自動検出** — 会話コンテキストから識別
- **重複排除** — 作成前にINDEX.mdを確認、同じ問題が存在すればマージ
- **9つのNEVERルール** — 曖昧な修正、重複、セキュリティバイパスを防止
- **コールドリーダーテスト** — 各修正が別セッションの別エージェントに明確か検証
- **改善提案** — diffを含む提案を生成、ユーザーが提出できるようローカル保存
- **バイリンガル** — ユーザーの言語で修正を記述してニュアンスを保持

### インストール

```bash
npx skills add j4rk0r/claude-skills@skill-learner --yes --global
```

---

### 仕組み

```
何かがうまくいかなかった
        |
        v
skill-learner がどのスキル（または一般的な動作）が失敗したか検出
        |
        v
エラーを理解するまで的確な質問を行う
        |
        v
構造化された修正を ~/.claude/skill-corrections/ に保存
        |
        v
次回そのスキルが実行される時 → 修正が利用可能
        |
        v
オプション：スキル作者への改善提案を生成
```

### 主な機能

- **失敗したスキルを自動検出** — 会話コンテキストから識別
- **重複排除** — 作成前にINDEX.mdを確認、同じ問題が存在すればマージ
- **9つのNEVERルール** — 曖昧な修正、重複、セキュリティバイパスを防止
- **コールドリーダーテスト** — 各修正が別セッションの別エージェントに明確か検証
- **改善提案** — diffを含む提案を生成、ユーザーが提出できるようローカル保存
- **バイリンガル** — ユーザーの言語で修正を記述してニュアンスを保持

### インストール

```bash
npx skills add j4rk0r/claude-skills@skill-learner --yes --global
```

---

## codex-diff-develop

> **lint ツールが「問題なし」と言う — そして 3 週間後、update のみで動き insert で動かない hook が原因で本番が落ちる。**

codex-diff-develop は、**Codex メソドロジー** を使って現在のブランチと `develop` の差分を監査する Drupal 11 コードレビュースキルです。本番で実証された 18 のルールと、それぞれの *なぜ* を含みます。lint ツールが見逃すバグ — デプロイ後の午前 3 時にしか現れないバグ — をキャッチします。

### 仕組み

```
あなた: "revision diff develop"
        |
        v
コンテキストを検出: ブランチ、drupal/ サブディレクトリ、diff 内のファイルタイプ
        |
        v
references を MANDATORY 読み込み (18 Codex ルール + 14 発見テンプレート)
        |
        v
Codex 5 質問フレームワークを適用
        |
        v
ファイルタイプごとに関連 Codex ルールを決定木で選択
        |
        v
diff のみをレビュー、スコープ外の提案なし
        |
        v
IDE を自動検出 → .vscode/.cursor/.antigravity にレポートを書き込み
        |
        v
配信前に 12 項目チェックリストで自己検証
```

### 18 の Codex ルール — それぞれに傷跡

各ルールには **なぜ**（それを教えた本番事故）が含まれています:

1. **`hook_entity_insert` vs `_update` の完全性** — `_update` のみのロジックは新規エンティティをスキップ
2. **空テーブルの集約 (MAX/MIN/COUNT) は NULL を返す、0 ではない**
6. **`connect_timeout` のない外部 API** — 遅いプロバイダーがキューワーカーをブロック
7. **正当化されない `accessCheck(FALSE)`** — 静かな権限バイパス
9. **リトライ/ダブルクリック操作の冪等性** — 重複注文、重複メール
11. **キルスイッチなし** — 再デプロイする時間のない午前 3 時のインシデント
14. **`getCacheableMetadata()` のないカスタムブロック/フォーマッター** — BigPipe を静かに壊す

完全なリストと *なぜ* は [`references/metodologia-codex-completa.md`](../skills/codex-diff-develop/references/metodologia-codex-completa.md) にあります。

### NEVER リスト — 15 の Drupal 固有アンチパターン

- **NUNCA** スタイルの発見を「Alta」とマーク — 重要度を希釈する
- **NUNCA** 重大なセキュリティ以外で diff 範囲外のリファクタリングを提案
- **NUNCA** `loadMultiple([])` を承認 — すべてのエンティティを返す（古典的なメモリリーク）
- **NUNCA** 失敗を処理する `finished` コールバックなしの Batch API を承認

### Codex 5 質問フレームワーク

1. **どんな種類の変更か？**
2. **本番での最悪のシナリオは？**
3. **変更が diff の外で前提としているものは？**
4. **冪等か？**
5. **無効化できるか？**

### 出力

構造化された `.md` レポート: エグゼクティブサマリー、カテゴリ別の発見（セキュリティ、Codex ロジック、標準/DI、パフォーマンス、A11y/i18n、テスト/CI）、リスクテーブル、アクション可能リスト、「ポジティブな点」セクション、最終チェックリスト。各発見は **問題（重要度）** → **リスク** → **解決策** に従います。

### IDE 自動検出

最初に `CLAUDE_CODE_ENTRYPOINT` を読み取ります。環境変数が決定的でない場合のみフォルダ存在検出にフォールバック。

### 評価

- **`/skill-judge`**: 120/120 (グレード A+)
- **`/skill-guard`**: 100/100 (緑) — 最小限の `allowed-tools` を宣言、ネットワークなし、MCP なし

### インストール

```bash
npx skills add j4rk0r/claude-skills@codex-diff-develop --yes --global
```

---

## codex-pr-review

> **レビュアーが「LGTM」と言う — そして 3 週間後、update のみで動く hook が原因で本番が落ちる。**

codex-pr-review は、**リモートプルリクエスト** 用の `codex-diff-develop` の姉妹スキルです。同じ Codex メソドロジー、同じ 18 のルール、同じテンプレート — しかし `git fetch origin pull/<N>/head` で PR を取得して、任意の GitHub PR を番号で監査できます。

### codex-diff-develop との違い

| 観点 | codex-diff-develop | codex-pr-review |
|---|---|---|
| diff のソース | `git diff origin/develop...HEAD` | `git fetch origin pull/<N>/head` + `git diff base...pr-<N>` |
| 出力フォルダ | `Revisiones diff/` | `Revisiones PRs/` |
| ファイル名 | `lint-review-diff-develop-<branch>.md` | `lint-review-pr<N>.md` |
| トリガー | "diff develop", "codex diff" | "revision PR", "revisar PR #N", "codex PR" |
| 追加 NEVER | — | "**NUNCA** ドキュメント内で他の PR を参照しない" |
| 追加エッジケース | — | GitLab フォールバック、PR 既マージ済み、PR 番号なし |

### どちらをいつ使うか

- **`codex-diff-develop`**: ブランチでローカル作業中で、プッシュ前に自分の変更をレビューしたい
- **`codex-pr-review`**: ローカルチェックアウトせずに他人の PR（またはプッシュ後の自分の PR）をレビューしたい

### 評価

- **`/skill-judge`**: 120/120 (グレード A+)
- **`/skill-guard`**: 100/100 (緑)

### インストール

```bash
npx skills add j4rk0r/claude-skills@codex-pr-review --yes --global
```

---

## lint-drupal-module

> **手動のコードレビューで29件の問題が見つかります。PHPStanとPHPCSを手動で実行します。レビュアーに標準とセキュリティを見てもらいます。45分後にようやく統合された全体像が得られます — そしてモジュールのJSファイルの140件の違反を見逃しています。誰もJavaScriptに対してPHPCSを実行しなかったからです。**

lint-drupal-module は **4つのソースを並列に実行** します — PHPStan level 5(`phpstan-drupal` と共に)、PHPCS Drupal/DrupalPractice、標準チェック用の `drupal-qa` エージェント、OWASP ベクトルチェック用の `drupal-security` エージェント — そして発見事項を1つのアクション可能なレポートに統合します。以前は12の手動ステップと30分かかっていたものが、今では1回の呼び出しで、最も遅いソースにかかる時間(完全モードで2-5分、diffモードで30秒-1分)で完了します。

### 仕組み

```
あなた:「lint review del módulo chat_soporte_tecnico_ia」
        |
        v
モジュールを識別(名前、パス、または Glob で)
        |
        v
モードを選択:完全(デフォルト)| diff(vs develop)
        |
        v
DDEV / ローカル composer を検出、PHPStan が無ければインストール(最初に確認)
        |
        v
references/prompts-agentes.md をロード(エージェント呼び出し前に必須)
        |
        v
同じメッセージで4つのソースを並列起動:
  • Agent drupal-qa         (標準)
  • Agent drupal-security   (OWASP)
  • PHPStan level 5
  • PHPCS Drupal/DrupalPractice
        |
        v
4つの出力を1つの markdown レポートに統合
        |
        v
IDEを自動検出 → <ide>/Lint reviews/lint-review-<モジュール>-<モード>-<ブランチ>.md
        |
        v
上位のブロッカーを要約し、尋ねる:
  「arregla todo」/「solo critico」/「auto-fix PHPCS」/「dejalo asi」
```

### 2つのモード

| モード | いつ使うか | 速度 |
|---|---|---|
| **完全**(デフォルト) | リリース前、新しいモジュール、定期的な監査 | ~2-5分 |
| **Diff** | 開発中の中間レビュー、プッシュ前の検証、`develop` に対する新しい変更のみ | ~30秒-1分 |

### 手動レビューが見逃すものを検出する

実際のDrupal 11モジュール(32ファイル)に対して検証されました。エージェントのみの手動レビューでは29件の問題が報告されました。完全な並列化パイプラインを実行すると **65件の問題** が浮上しました — その中にはモジュールのJavaScriptに対する166件のPHPCS違反(ほとんどが`phpcbf`で自動修正可能)が含まれており、手動レビュアーはJSがスコープ外だったため一度もチェックしていませんでした。

これがポイントです:lint reviewはその最も弱いレイヤーと同じ価値しかありません。静的解析、スタイル強制、専門エージェントを並列に組み合わせることで、どの単一のソースも見ないものを捕捉できます。

### レポート構造(固定)

1. **エグゼクティブサマリー** — ソース別の発見事項、上位5つのブロッカー、カテゴリ別の判定
2. **PHPStan level 5** — ファイル別にグループ化されたエラー
3. **PHPCS Drupal/DrupalPractice** — ファイル別にグループ化された違反
4. **標準(drupal-qa)** — 修正提案付きの重大度別発見事項
5. **セキュリティ(drupal-security)** — 脆弱性の分類 🔴 クリティカル / 🟠 高 / 🟡 中 / 🟢 低 / ℹ️ 情報
6. **優先順位付けされたアクション** — P0 ブロッカー、P1 推奨、P2 改善
7. **ベストプラクティスのカバレッジ** — strict_types、OOP hooks、DI、CSRF、cache metadata などのチェックリスト
8. **検証コマンド** — ローカルで再実行するための正確なコマンド

### 主な NEVER ルール

1. **skill中にファイルを絶対に変更しない。** レポートのみ。修正は、明示的なユーザー確認を伴う別のフェーズです。
2. **4つのソースを別々のメッセージで絶対に実行しない。** 並列化がコアバリューであり、順次実行は4倍の時間がかかります。
3. **Controllersの `Unsafe usage of new static()` を絶対にブロッカーとしてリストしない** — phpstan-drupal の既知の誤検知です。
4. **Hook OOPがtype-hint経由で使用しているかどうかを確認せずに、`services.yml` のFQCNエイリアスを絶対に削除しない** — `drush cr` を壊す既知の方法です。
5. **JavaScriptファイルに対して `phpcbf` を絶対に実行しない** — Drupal 標準は JS で `null`/`true`/`false` を `NULL`/`TRUE`/`FALSE` に変換し、ランタイムでコードを壊します。常に `--extensions=php,module,inc,install,profile,theme` と `--ignore='*/js/*'` を使用してください。

### 姉妹skillとの関係

- **`codex-diff-develop`** → diff 上のビジネスロジックをレビュー(このskillを補完)
- **`codex-pr-review`** → 完全なPRのアーキテクチャレビュー(このskillの1レベル上)
- **理想的なマージ前ワークフロー:** `lint-drupal-module` → メカニカルな修正 → `codex-diff-develop` → ロジックの修正 → `codex-pr-review` → マージ

### インストール

```bash
npx skills add j4rk0r/claude-skills@lint-drupal-module --yes --global
```

---

## milestone

> **3つの会話でfeatureを完成させた。4つ目はゼロからスタートする。コンテキストが生き残らないから。**

milestone は、将来のどの会話でも開発作業を再開するために必要なすべてを保存します — 目標、ステータス付きサブタスク、アーキテクチャ上の決定、コード参照、そして何をしたか・なぜしたかの逆時系列ログ。名前でマイルストーンをロードし、すぐに作業を開始できます。

### 仕組み

- `/milestone` — すべてのマイルストーンのステータスと進捗を一覧表示
- `/milestone <名前>` — 完全なコンテキストをロード（ファジーマッチ）
- `/milestone init <名前>` — コードベースに基づくサブタスク付きの新しいマイルストーンを作成
- `/milestone add/done/update` — サブタスク、決定、コンテキストを管理

### 主要な設計決定

- **追記専用のコンテキストログ** — 履歴を削除しない、訂正のみ追加
- **プランナーの検出** — インストール済みのプランニングスキルを自動検出
- **グローバルスキル、ローカルデータ** — プロジェクトごとに `.milestones/` を作成
- **8つのNEVERルール** — 些細なマイルストーン禁止、重複禁止、アクティブ最大10

### 評価

- **`/skill-guard`**: 92/100 (GREEN)

### インストール

```bash
npx skills add j4rk0r/claude-skills@milestone --yes --global
```

---

## usage-tracker

> **Claude Max を使っている。トークン課金なし。でもどのプロジェクト、会話、リクエストがコンテキスト制限を消費しているか全くわからない。**

usage-tracker がこれを解決します。PostToolUse フックがすべてのツール呼び出しをトークン数・プロジェクト・それを引き起こしたユーザーリクエストとともにキャプチャし、不透明な使用履歴をリクエスト・プロジェクト・セッション・ツール・日別の実用的な内訳に変えます。

### 仕組み

```
ユーザー: "auth モジュールをレビュー"
  └─ Read auth.module           → 1,200 tok   ┐
  └─ Grep hook                  →    80 tok   │ 同じ"リクエスト"
  └─ Read AuthService.php       → 2,400 tok   │ → 合計: 4,980 tok
  └─ Bash lint auth/            → 1,300 tok   ┘
```

各エントリに保存される情報: タイムスタンプ、セッション、プロジェクト、ツール、モデル、ラベル、リクエストテキスト、トークン数。レポートスクリプトが実際に行動できる内訳に集約します。

### 見えにくい重要な点

フックはツール呼び出しを個別にキャプチャしますが、Claude はすべてのリクエストで会話履歴全体を送信します。これにより**非線形な過小評価**が生じます:

| メッセージ数 | 実際の過小評価 |
|------------|-------------|
| 5          | ~20%        |
| 20         | ~60%        |
| 40+        | ~80–90%     |

絶対コストとしてではなく、プロジェクト・セッション・リクエストタイプを比較する**相対指数**として使用してください。

最大の盲点:
- **Agent 呼び出し** — サブエージェントの会話は完全に不可視（ログ 500 トークン = 実際には 20,000+ の可能性）
- **長い会話** — コンテキストは二乗で蓄積される; 独立したタスクは新しい会話で開始する
- **アクティブなスキル** — ロードされた SKILL.md はリクエストごとに固定のオーバーヘッドを追加

### コマンド

```bash
/usage-tracker install        # フック + スクリプトのセットアップ
/usage-tracker report hoy     # 今日のレポート
/usage-tracker report semana  # 過去 7 日間
/usage-tracker top-requests   # 最もコストの高い 15 件のリクエスト
/usage-tracker status         # フックが有効か確認
```

### インストール

```bash
npx skills add j4rk0r/claude-skills@usage-tracker --yes --global
```

---

## sales-playbook

> **「高い」「考えておきます」「また後で電話して」——多くの商談は価格ではなく、その次の一言で失われます。**

sales-playbook は、その場で使えるエンドツーエンドの営業メソッドです。B2C とコンサルティング型 B2B の両方に対応。スキルの内容はスペイン語で書かれています。

### できること

- **助言**：集客、初回接触、ヒアリング、提案、反論、クロージング、交渉、フォローアップ、サービス、チームリーダーシップまで。症状ではなく原因を診断します。
- **スクリプト**：電話、訪問、WhatsApp、ピッチ。実データを入れる箇所は [角括弧] で示します。
- **19 の反論**とその診断・模範回答。
- **値引きしない交渉**：事前に最大交渉幅を決め、「求められて譲る」と「先に譲る」を使い分け、譲歩には必ず条件を付けます。
- **フォローアップ**：1 時間以内の返信、1・3・5・7 日目のシーケンス、催促や懇願ではなく返信を促すメッセージ。
- **ロールプレイ**：Claude がリアルな顧客を演じ、終了後にフィードバックとフェーズごとの 0〜10 点の評価を返します。
- **倫理を内蔵**：虚偽なし、操作なし、消費者保護法と個人情報保護法を遵守。

### 評価

- **`/skill-judge`**: 120/120 (グレード A+)

### インストール

```bash
npx skills add j4rk0r/claude-skills@sales-playbook --yes --global
```

---

## cold-calling

> **多くのコールドコールとコールドメールは、最初の一言の前に失敗しています。話す理由のない会社に送られ、どの会社にも当てはまる一文で始まるからです。**

cold-calling は、コンサルティング型 B2B サービス（代理店、コンサルティング会社、ソフトウェア開発、専門サービス）のためのエビデンスに基づく手法です。誰に連絡するか、どう切り出すか、どう診断するか、最初に何を提案するか、どう測るかを扱います。スキルの内容はスペイン語で書かれています。反論処理、クロージング、フォローアップを扱う sales-playbook と補完関係にあります。

### できること

- **誰に連絡するか**：シグナルの階段（明示された需要 > 実証された課題 > 認識されていないリスク > 保留）、買い手の認知レベルと市場の成熟度、予算の三つの状態。
- **初回接触**：書く前の四つのメモ、コールドコールの最初の 30 秒、受付、留守番電話、コールドメールと LinkedIn。常に確認できる観察と簡単な次の一歩をもとに組み立てます。
- **ヒアリング商談**：なぜ今なのか、最近の事例を最初から最後まで、壊してはいけないもの、どう購買するか、何があれば決められるか。
- **B2B の「高い」**：予算がない、範囲が違う、価値がまだ見えていない、正式な承認手続き。それぞれに別の対応があります。
- **オファーと証明**：継続しなくても役立つ有償の第一フェーズ、プロトタイプ → 技術文書 → 開発、事例は許可がある場合のみ。
- **集客と指標**：需要の獲得と創出、リードマグネット、一度に変えるのは一つの変数だけ。根拠のある機会から入金までのパイプライン段階に、コストと工数を加えます。
- **倫理を内蔵**：捏造なし、恐怖や偽りの親しさで煽らない、下書きのみで自動一斉送信はしない。

### 評価

- **`/skill-judge`**: 120/120 (グレード A+)

### インストール

```bash
npx skills add j4rk0r/claude-skills@cold-calling --yes --global
```

---

## 品質基準

全スキルは [skill-judge](https://github.com/softaworks/agent-toolkit) で評価 — 8次元、最大120点。**収録最低基準：B (96/120)。**

## コントリビュート

1. このリポジトリをフォーク
2. `skills/<名前>/SKILL.md` にスキルを追加
3. `/skill-judge` を実行 — B以上が必要
4. スコアを添えてPRを作成

## ライセンス

[MIT](../LICENSE)
