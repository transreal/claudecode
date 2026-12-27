### 動作環境

- Wolfram Mathematica 13.x 以降
- Windows 11(macOS/Linux ではパス区切りやシェルコマンドを適宜読み替えてください)
- Claude Code CLI がインストール済みで、パスが通っていること(Opus 5.5 など新しいモデルを使う場合は CLI も新しい版が必要です。詳細は「CLI の API エラー本文の表示」を参照)
- ChatGPT Codex CLI(オプション、`chatgptcodex` provider 利用時。`npm install -g @openai/codex` でインストール。Windows では 0.153 以降の AppContainer ベースのサンドボックスを PC ごとに検証します。詳細は「Codex の Windows サンドボックス検証」を参照)
- Node.js(node-pty によるインタラクティブ CLI 実行に使用)
- [NBAccess](https://github.com/transreal/NBAccess) パッケージ(`NBAccess.wl`)
- [GitHubREST](https://github.com/transreal/github) パッケージ(`github.wl`)— オプション、GitHub 連携時に必要

### インストール

基盤パッケージ(`claudecode.wl`, `NBAccess.wl`, `github.wl`)は `$packageDirectory` に直接配置します。

```mathematica
(* $Path に $packageDirectory を追加 *)
AppendTo[$Path, $packageDirectory]

(* パッケージの読み込み (UTF-8 環境で) *)
Block[{$CharacterEncoding = "UTF-8"},
  Needs["ClaudeCode`", "claudecode.wl"]];
```

claudecode を使用している場合、`$Path` は自動的に設定されます。

ディレクティブ管理機能を使用する場合は、[claudecode_directives](https://github.com/transreal/claudecode_directives) パッケージ(`claudecode_directives.wl`)をオプションでロードします。

```mathematica
(* ディレクティブ管理機能を使用する場合(オプション) *)
Block[{$CharacterEncoding = "UTF-8"},
  Needs["ClaudeCodeDirectives`", "claudecode_directives.wl"]];
```

### 基本設定

```mathematica
(* 使用するモデルの指定(空文字列で Claude Code のデフォルトモデル) *)
$ClaudeModel = "claude-sonnet-5-5"

(* $ClaudeModel を LM Studio に直接設定する例(Web 検索等を LM Studio で実行したい場合) *)
$ClaudePrivateModel = {"lmstudio", "qwen3.6-27b", "http://127.0.0.1:1234"}
$ClaudeModel = $ClaudePrivateModel

(* LM Studio 使用時に有効にする MCP インテグレーション *)
(* mcp.json に登録済みの MCP サーバー ID を指定する。LM Studio がサーバー側で tool-call を自動実行する。 *)
$ClaudeLMStudioIntegrations = {"mcp/exa"}

(* フォールバックモデルの設定 *)
$ClaudeFallbackModels = {
  {"chatgptcodex", "gpt-6.3-astra"},
  {"anthropic", "claude-opus-5"},
  {"openai", "gpt-6.3-astra"}
}

(* 機密データ処理用ローカルモデル *)
$ClaudePrivateModel = {"lmstudio", "qwen3.6-27b", "http://127.0.0.1:1234"}

(* タイムアウト(秒) *)
$ClaudeTimeout = 1200

(* ClaudeEval 再帰深度上限 *)
$ClaudeEvalMaxDepth = 5

(* 反復エージェント (ClaudeEval / ClaudeRuntime) の継続プロンプトに載せる、直近ターンの
   評価結果 (RedactedResult) とツール結果 1 件の最大文字数(デフォルト 6000)。
   古いターンは従来どおり Summary(200 文字)のまま。詳細は「反復エージェントの継続
   プロンプトの文字数制御($ClaudeAgentResultMaxChars)」を参照 *)
$ClaudeAgentResultMaxChars = 6000

(* ドキュメント生成用モデル *)
$ClaudeDocModel = "claude-sonnet-5-5"

(* 分離検証用モデル *)
$ClaudeTestModel = $ClaudeModel

(* 画像生成モデル優先順位 *)
$ClaudeImageModels = {{"openai", "gpt-image-1"}, {"openai", "dall-e-3"}}

(* 音声生成モデル優先順位 *)
$ClaudeTTSModels = {{"openai", "tts-1-hd"}, {"openai", "tts-1"}}

(* アクセス可能ディレクトリ *)
$ClaudeAccessibleDirs = {$packageDirectory, "C:\\Users\\...\\作業フォルダ"}

(* 作業ディレクトリ *)
$ClaudeWorkingDirectory = FileNameJoin[{$HomeDirectory, "Claude Working"}]

(* パッケージキーワード自動注入マップ *)
$ClaudePackageKeywordMap = <||>

(* LLMGraph カテゴリ別並列度 (デフォルト値を変更する場合)
   ※ ClaudeUpdateDocumentation の並列ドキュメント更新(20+ ファイル時)の並列度制御にも使用される *)
$LLMGraphMaxConcurrency["cli"] = 4        (* CLI テキスト呼び出し・並列ドキュメント更新 *)
$LLMGraphMaxConcurrency["cli-vision"] = 1 (* CLI 画像付き呼び出し *)

(* ドキュメント更新チェーンの stale 上限(秒)。
   この秒数を超えたら異常終了とみなして再スケジュールを許可する。
   デフォルト: 1800 秒(30 分) *)
$ClaudeDocUpdateStaleSeconds = 1800

(* ドキュメント更新パイプライン全体を外部 wolframscript ワーカーで実行するかどうか
   (デフォルト True)。False にすると従来のカーネル内非同期経路に戻る。
   詳細は「ドキュメント更新の外部プロセス実行」を参照 *)
ClaudeCode`$ClaudeDocUpdateExternal = True

(* ClaudeRuntime の有効/無効 (ClaudeRuntime ロード時に True が自動設定される。
   従来モードに戻したい場合のみ手動で False を設定) *)
$UseClaudeRuntime = True

(* SourceVault PromptRouter ブリッジの制御フラグ *)
(* Automatic (デフォルト): PromptRouter を試行し NotDispatched なら自然言語ルーターへ
   False: PromptRouter を一切使わず常に自然言語ルーターで処理 *)
$ClaudeEvalPromptRouterDispatch = Automatic

(* True (デフォルト): PromptRouter が自然言語ルーターより先に走る
   False: 自然言語ルーターを先に試し、未マッチのときのみ PromptRouter を試す *)
$ClaudeEvalPromptRouterPreemptsNatural = True

(* 仕様審査ワークフローのアドバイザリーロール用モデル
   実装者ロール: $ClaudeModel (ultra 利用可能かつ $ClaudeUltraEnabled = True の場合のみ ClaudeUltraModelSpec で解決)
   審査者(アドバイザリー)ロール: $ClaudeAdvisaryModel
   $ClaudeModel と同じ {provider, model} タプル形式で指定する
   デフォルト: {"chatgptcodex", Automatic}(Codex CLI の既定モデルを使用)
   後方互換として "chatgptcodex" のようなベア文字列も受け入れる
   例: $ClaudeAdvisaryModel = {"chatgptcodex", "gpt-6.3-astra"} *)
$ClaudeAdvisaryModel = {"chatgptcodex", Automatic}

(* ultra モデルクラスへのアップグレード制御 (デフォルト False)
   True:  仕様生成・実装ワークフローで $ClaudeModel を ultra モデルクラス
          (SourceVault モデルレジストリの "code-ultra"/"ultra" インテント、例: claude-fable-5)
          に自動アップグレードする。
   False (デフォルト): 常に $ClaudeModel をそのまま使用し、ultra へのアップグレードを行わない。
          2026-08-03: 暗黙のアップグレードが共有 fable セッションの使用枠を意図せず消費してしまう
          事故が発生したため、既定を無効化する方針に変更された(オーナー指示)。
   アドバイザリーロール ($ClaudeAdvisaryModel) は常に影響を受けない。 *)
$ClaudeUltraEnabled = False

(* パレットのプロバイダ循環順序(既知プロバイダとその並び順) *)
(* "claudecode" | "chatgptcodex" | "anthropic" | "openai" | "zai" | "kimi" | "lmstudio" | "freetoken" | "llamacpp" *)
$iPaletteProviderOrder = {"claudecode", "chatgptcodex", "anthropic", "openai", "zai", "kimi", "lmstudio", "freetoken", "llamacpp"}

(* パレットの P: ボタンで実際に選択できるプロバイダの登録簿。ここに登録していない
   プロバイダはトグル候補に出ない。API キー未設定のメーター制プロバイダや、選んだ
   瞬間にローカル推論サーバへ接続してしまうプロバイダを環境ごとに締め出すための設定。
   zai / kimi / lmstudio / freetoken / llamacpp は opt-in。
   All で既知プロバイダをすべて解禁。詳細は「パレットの provider 登録簿」を参照 *)
$ClaudePaletteProviders = {"claudecode", "chatgptcodex", "anthropic", "openai"}

(* 秘密モデル枠(赤枠 P:)の登録簿。プライバシーレベル 1.0 のローカルプロバイダのみが対象 *)
$ClaudePalettePrivateProviders = {"lmstudio"}

(* パレットの lmstudio モデル一覧を「現在ロード済みのモデルのみ」に絞るか「LM Studio が
   把握している全モデル」まで含めるかを制御する。LM Studio サーバーに到達できない場合は
   SourceVault のカタログ、それも取得できない場合は静的リストに自動フォールバックする。 *)
$ClaudeLMStudioPaletteLoadedOnly = True

(* llama.cpp (llama-server) をベースにしたローカルプロバイダの既定ベース URL
   (デフォルト "http://127.0.0.1:8080")。$ClaudeModel / $ClaudePrivateModel の
   第 3 要素(カスタム URL)で呼び出しごとに上書き可能。詳細は「llamacpp プロバイダ」を参照 *)
$ClaudeLlamaCppBaseURL = "http://127.0.0.1:8080"

(* このマシン自身 (localhost) で動かすローカル LLM エンジンの明示指定 (2026-09-08)。
   "lmstudio" | "llamacpp" | "freetoken" のいずれか 1 つ、または All (排他を解除)。
   Automatic (既定) は $ClaudeMachineLocalLLMProvider の対応表 → 既定 "lmstudio" の順で解決する。
   詳細は「ローカル LLM エンジンのマシン別排他」を参照 *)
$ClaudeLocalLLMProvider = Automatic

(* マシン名 → そのマシン自身で動かすローカル LLM エンジンの対応表 (2026-09-08、localInit.wl 推奨)。
   キーは $MachineName (大文字小文字は無視)。表に無いマシンは既定 "lmstudio"。
   "pc-a" / "pc-b" は各マシンの $MachineName に置き換える *)
ClaudeCode`$ClaudeMachineLocalLLMProvider = <|
  "pc-a" -> "lmstudio", "pc-b" -> "llamacpp"|>

(* /api/v1/chat のようなサーバー側ツールループ用エンドポイントを持たないローカル
   OpenAI 互換プロバイダ (freetoken・llamacpp) 向けの、クライアント側非同期ツールループの制御。
   Automatic (デフォルト): 該当プロバイダにのみ自動適用し、サーバー側ループを持つ lmstudio は対象外。
   True: lmstudio を含め常にクライアント側ツールループを使う。 False: 常に無効。
   詳細は「ローカルプロバイダの非同期ツールループ」を参照 *)
$ClaudeLocalToolLoop = Automatic

(* 上記ツールループの最大往復回数(デフォルト 8)。上限到達時は最後の 1 往復のみ
   ツール定義を外して問い合わせ、必ず本文で応答を終わらせる(無限ループ防止) *)
$ClaudeLocalToolLoopMaxIterations = 8

(* ローカルツールループの 1 ツール呼び出しあたりの実行時間上限(秒、既定 60) *)
$ClaudeLocalToolLoopToolTimeoutSeconds = 60

(* ローカルツールループのメッセージ窓への表示レベル (2026-10-14)。
   Automatic (既定): 告知すべき事象 (ツールがタイムアウト / Abort / 例外で結果がエラー文字列に
                     置き換わった) だけを警告として出す。
   True: 1 呼び出しごとの情報行 "[ToolLoop] name -> N chars" も出す (デバッグ用)。
   False: 何も出さない。
   詳細は「ローカルプロバイダの非同期ツールループ」を参照 *)
$ClaudeLocalToolLoopVerbose = Automatic

(* クラウド API プロバイダ(openai/zai/kimi)にディレクティブ専用ツールループを与えるか
   (デフォルト Automatic = SourceVault ロード時のみ有効。openai は True のときだけ)。
   詳細は「ディレクティブ強度制御(DirectiveLevel)」を参照 *)
ClaudeCode`$ClaudeCloudToolLoop = Automatic
```

### パッケージキーワード自動注入システム

ClaudeCode は `$ClaudePackageKeywordMap` を通じて、各外部パッケージが独自のキーワードを登録し、プロンプト中にそれらのキーワードが含まれる場合に自動的にそのパッケージの API ドキュメントをコンテキストに注入する機能を提供します。

```mathematica
(* パッケージキーワードの登録例 *)
$ClaudePackageKeywordMap["maildb"] = {"メール", "mail", "切"}
$ClaudePackageKeywordMap["github"] = {"GitHub", "プルリク", "コミット"}

(* 登録後、プロンプトに "メール" が含まれると maildb の api.md が自動注入される *)
ClaudeQuery["メールデータベースの操作方法を教えて"]
```

このシステムにより、各パッケージが自身のロード時にキーワードを登録することで、claudecode.wl はパッケージ非依存を保ちつつ、必要な API ドキュメントを自動的に提供できます。

#### 補助 API ドキュメントのキーワード制御(\$ClaudePackageAuxKeywordMap)

パッケージによっては `api.md` 本体とは別に、機能単位の補助 API ドキュメント(`api_<aux>.md`、例: `api_eagle.md`)を持つ場合があります。`$ClaudePackageAuxKeywordMap` は、これら補助ドキュメントの注入条件をパッケージ単位よりも細かい粒度(補助ドキュメント単位)で登録するための Association です。

```mathematica
(* 形式: $ClaudePackageAuxKeywordMap[パッケージ名] = <|補助名 -> {キーワード...}|> *)
(* 補助名は api_<補助名>.md のファイル名部分に対応する *)
$ClaudePackageAuxKeywordMap["SourceVault"] = <|"eagle" -> {"Eagle", "Exif"}|>
```

- 補助名(`api_eagle.md` なら `"eagle"`)が登録されている場合、**その補助名またはキーワードがタスク文に含まれるときのみ** `api_eagle.md` がコンテキストに注入されます。
- 未登録の補助 API は従来どおり常に注入されます(後方互換)。
- 登録済みだがキーワードが一致しない補助 API は注入対象から除外されます。これにより、パッケージが多数の補助ドキュメントを持つ場合でも、無関係なタスクでコンテキストが不必要に肥大化することを防ぎます。

`$ClaudePackageKeywordMap` がパッケージ単位の注入条件を制御するのに対し、`$ClaudePackageAuxKeywordMap` は同一パッケージ内の個々の補助ドキュメントごとに注入条件を制御します。両者は補完的に併用できます。

#### 複数パッケージ言及時の注入順序とコンテキスト予算(2026-07-13)

タスク文が複数のパッケージ名やキーワードに一致する場合、各パッケージの `api.md` / 補助 API ドキュメントは以下の方針でプロンプトに注入されます。

1. **言及順序を優先**: パッケージは、タスク文中で最初に名前または登録キーワードが一致した文字位置の早い順に注入されます。これにより、ドキュメント量の多いパッケージ(数万文字規模の `api.md` を持つパッケージ等)が先に注入されて後続パッケージの `api.md` が丸ごと予算から外れてしまう、という 2026-07-13 以前の不具合(ディレクトリスキャン順に近いアルファベット順で全パッケージ分を連結し、コンテキスト予算を単純な先頭切り詰めで適用していたために発生していた)が解消されます。
2. **2 パス注入**: まず全パッケージについて「キーワード一致した補助 API + `api.md` 本体」を予算内に注入し、その後に「未登録(既定で常時注入される)補助 API」をまとめて注入します。これにより、1 つのパッケージが持つ大量の補助ドキュメントが、他パッケージの `api.md` 本体を予算から追い出してしまう事態を防ぎます。
3. **ファイル単位の予算管理**: コンテキスト予算(既定 24,000 文字、`ClaudeCode\`$ClaudeEvalPackageDocsCharBudget` で変更可能)はファイル単位で消費されます。予算に収まらないファイルは(まだ何も注入されていない最初の 1 件を除き)ファイルの途中で切り詰めるのではなく丸ごと除外され、除外されたファイル名がプロンプト末尾に一覧表示されます(LLM は必要であればツール経由でそのファイルを読むことができます)。
4. `ClaudeCode\`$ClaudeEvalContextPlanning -> "LegacyFull"`(または `False`)を設定すると、このファイル単位の予算制御を無効化し、従来の無制限連結・先頭切り詰め方式に戻せます。

### クイックスタート

```mathematica
(* 同期的に Claude に問い合わせ(テキスト応答) *)
ClaudeQuery["Mathematicaでフィボナッチ数列を生成する方法を教えてください"]

(* 非同期でコードを生成・実行 *)
ClaudeEval["素数判定関数を書いてください"]

(* 会話を継続 *)
ContinueEval["もう少し効率的な方法はありますか?"]

(* フォールバック付きで実行 *)
ClaudeEval["データ分析コードを書いて", Fallback -> True]

(* 機密データの自動ルーティング *)
成績 = Confidential[First @ Import[FileNameJoin[{Quiet @ Check[NotebookDirectory[], $packageDirectory], "成績.xlsx"}], {"Dataset"}]]
ClaudeEval["この成績データを分析してください", AutoPrivate -> True]

(* パッケージの更新 *)
ClaudeUpdatePackage["MyPackage", "エラーハンドリングを改善"]

(* ドキュメント生成 *)
ClaudeCreateDocumentation["MyPackage"]

(* ドキュメント生成 + 英語版 docs/en/ も作る *)
ClaudeCreateDocumentation["MyPackage", "EnglishDocs" -> True, "LicenseHolder" -> "Taro Yamada"]

(* AI 画像生成 *)
ClaudeImageGenerate["桜の満開の写真、フォトリアル"]

(* AI 音声生成 *)
ClaudeSpeech["こんにちは、世界"]

(* GitHub コミット準備 *)
ClaudePrepareCommit["MyPackage"]
```

### 主な機能

| カテゴリ | 機能 | 説明 |
|---|---|---|
| **問い合わせ** | `ClaudeQuery` | 同期的にテキスト応答を取得 |
| | `ClaudeQueryAsync` | 非同期に問い合わせ(`{文字列, Image[…], File[path], …}` 形式の画像付き問い合わせ、失敗時の `"CallbackOnFailure"` 通知に対応) |
| | `ClaudeEval` | 非同期でコード生成・実行 |
| | `ContinueEval` | 会話の継続・エラー修正 |
| | `ClaudeSpec` | 仕様書の生成 |
| | `MarkdownToCells` | markdown 文字列をノートブックセル式のリストに変換 |
| **パッケージ管理** | `ClaudeCreatePackage` | 新規パッケージ作成 |
| | `ClaudeUpdatePackage` | バックアップ付きパッケージ更新 |
| | `ContinueUpdate` | 直前の更新を継続・バグ修正 |
| | `ClaudeRestorePackage` | バックアップからの復元 |
| | `ClaudeConvertToPaclet` | Paclet 形式への変換 |
| **ドキュメント** | `ClaudeCreateDocumentation` | ドキュメント一式の自動生成(`"EnglishDocs"` による英語版 `docs/en/` の同時生成、`"LicenseHolder"` による著作権者指定に対応) |
| | `ClaudeUpdateDocumentation` | 差分検出による自動更新・モード制御・Baseline 切替(直近更新／GitHub コミット版)・`TargetFiles` による部分更新対象の指定(`"api.md"`/`"examples/*"` 等のマーカー展開含む)・並列更新・サイクル再開(resumption)・失敗分類(システム的失敗/品質ゲート失敗)・RETRY NOTICE 付き自動リトライ・サイズ退行ガード・API doc 書き込みゲート(項目消失・縮小・末尾の地の文の検査と、大きすぎる API doc のスキップ)・docs/docs 重複検出・外部プロセス実行(docext)・認証切れ投入前ゲート・英語版 `docs/en/` の自動追従(`"EnglishDocs"`)・日英切替行の自動付与 |
| **バックアップ** | `ClaudeBackupDataset` | バックアップ履歴の管理・復元 |
| | `ClaudeMigrateBackupHistory` | 生バックアップを差分形式に変換 |
| **機密データ** | `Confidential` / `NonConfidential` | 変数の秘匿・解除 |
| | `MarkConfidential` / `UnmarkConfidential` | セルの秘匿マーク |
| | `ScanConfidentialCells` | 依存セルの自動検出・マーク |
| **プライバシー** | `$ClaudePrivateModel` | ローカルモデル設定 |
| | `AutoPrivate -> True` | 機密データ自動ルーティング |
| | `PrivacySpec` オプション | アクセスレベル明示指定 |
| | `PrivacyLevel` オプション | `ClaudeQuery` に渡すデータの PrivacyLevel を Web egress guard へ申告(1 回で消費) |
| **ローカル/クラウド実行制御** | `$ClaudeLocalLLMProvider` | このマシンで動かすローカル LLM エンジンの明示指定(マシン別排他) |
| | `$ClaudeMachineLocalLLMProvider` | マシン名 → ローカル LLM エンジンの対応表 |
| | `ClaudeLocalLLMProvider` | 実効ローカル LLM provider の取得 |
| | `ClaudeSetLocalLLMProvider` | ローカル LLM provider をこのカーネルで切替 |
| | `$ClaudeLocalToolLoop` | クライアント側ツールループの有効/無効 |
| | `$ClaudeLocalToolLoopVerbose` | ローカルツールループのメッセージ窓への表示レベル(Automatic / True / False) |
| | `$ClaudeCloudToolLoop` | クラウド API プロバイダのディレクティブオンデマンド取得の有効/無効 |
| | `$ClaudeCloudToolLoopTools` | クラウド API プロバイダに許可する SourceVault MCP ツール名 |
| | `ClaudeLlamaCppForgetModalities` | llamacpp/freetoken サーバの画像入力可否(vision)判定キャッシュを破棄 |
| **ChatGPT Codex** | `ClaudeCodexSandboxStatus` | Codex の Windows サンドボックス(mxc)の PC ごとの検証状態の確認・検証の実行 |
| | `ClaudeCodexHealthProbe` | SystemDoctor 向けの Codex 健全性 probe(ローカルファイルのみ参照、プロセスは起動しない) |
| **セッション** | `CreateClaudeSession` | 名前付きセッション作成 |
| | `ClaudeShowHistory` | 履歴表示 |
| | `ClaudeCompactHistory` | 履歴コンパクション |
| | `ClaudeHistorySize` | 履歴サイズ診断 |
| | `ClaudeAttach` / `ClaudeDetach` | 参考資料のアタッチ |
| | `$ClaudeAgentResultMaxChars` | 反復エージェントの継続プロンプトに載せる直近ターン結果の最大文字数 |
| **認証・利用制限** | `ClaudeRateLimitStatus` | レート制限状態の確認 |
| | `ClaudeRateLimitClear` | レート制限記録のクリア |
| | `ClaudeAuthStatus` | claude CLI の OAuth 認証状態確認 |
| | `ClaudeAuthClear` | 認証エラー記録の手動クリア |
| **ディレクティブ** | `ClaudeAddDirective` | ルール・スキルの追加 |
| | `ClaudeUpdateDirective` | ディレクティブの自動整合・テキスト指示更新 |
| | `ClaudeSyncDirectives` | 外部フォルダからの同期 |
| | `ClaudeDirectiveBackupDataset` | ディレクティブ更新履歴の管理 |
| | `ClaudeInitProject` | プロジェクト固有ディレクティブの初期化 |
| | `ClaudePromoteProjectDirectives` | ローカルディレクティブをグローバルに昇格 |
| **ディレクティブ投影** | `ClaudeResolveDirectiveBundle` | task/role/model 別の directive bundle 解決 |
| | `ClaudeBuildDirectivePromptForSingle` | 単一エージェント用 directive 投影 |
| | `ClaudeResolveDirectiveLevel` | モデル世代に応じた DirectiveLevel(Minimal/Standard/Full)解決 |
| | `ClaudeSetDirectiveLevelOverride` | DirectiveLevel の明示上書きを登録 |
| | `ClaudeEffectiveDirectiveLevel` | 現在のターンで実際に使われる DirectiveLevel を確認 |
| | `ClaudeDirectiveMaterializeCodexHarness` | Codex 用ハーネスの生成 |
| | `ClaudeDirectiveMaterializeClaudeHarness` | Claude CLI 用ハーネスの生成 |
| | `ClaudeDirectiveMigrationReport` | 正規/従来ハーネスの移行ゲート(他 API は専用セクション参照) |
| **AI 生成** | `ClaudeImageGenerate` | OpenAI Images API で画像生成 |
| | `ClaudeSpeech` | OpenAI TTS API で音声生成 |
| **Web** | `ClaudeWebSearch` | Web 検索(Claude Code 組み込み) |
| | `ClaudeWebFetch` | URL 内容取得・要約(Anthropic API) |
| **パレット統合** | `ClaudeRegisterPaletteServiceControl` | パレットのサービストグルを登録 |
| | `ClaudeUnregisterPaletteServiceControl` | パレットのサービストグルを登録解除 |
| | `$ClaudePaletteServiceControls` | 登録済みサービストグルのリスト |
| **CLI MCP 統合** | `ClaudeRegisterCLIMCPServer` | ヘッドレス CLI 実行用 MCP サーバーを登録 |
| | `$ClaudeCLIMCPServers` | 登録済み CLI MCP サーバーのレジストリ |
| **ClaudeRuntime** | `ClaudeStartRuntime` | ランタイムの起動 |
| | `ClaudeEvalViaRuntime` | ランタイム経由での評価 |
| | `ClaudeUpdatePackageViaRuntime` | ランタイム経由でのパッケージ更新 |
| | `ClaudeApproveProposal` | 承認待ち提案の承認 |
| | `ClaudeRuntimeDecide` | ノートブック外の UI から AwaitingApproval の runtime に応答(承認/拒否/タイムアウト延長/中止) |
| | `ClaudeRuntimeSnapshot` | ランタイムのスナップショット保存 |
| | `ClaudeRuntimeRestore` | スナップショットからの復元 |
| | `ClaudeRuntimeRetry` | 失敗ターンの再試行 |
| | `ClaudeRuntimeListSnapshots` | スナップショット一覧 |
| | `ClaudeBuildRuntimeAdapter` | ランタイムアダプタの構築 |
| | `ClaudeBuildTransactionAdapter` | トランザクションアダプタの構築 |
| | `$UseClaudeRuntime` | ランタイム有効/無効の切り替え |
| | `$ClaudeLastRuntimeId` | 最後に使用したランタイム ID |
| | `$ClaudeRuntimeDisplayHook` | ノートブック外 UI が runtime の生結果を受け取るフック |
| **SourceVault 連携** | `$ClaudeEvalPromptRouterDispatch` | PromptRouter ブリッジの有効/無効 |
| | `$ClaudeEvalPromptRouterPreemptsNatural` | 自然言語ルーターとの実行順序制御 |
| | `$ClaudeAdvisaryModel` | 仕様審査アドバイザリーロールのモデル指定 |
| | `$ClaudeUltraEnabled` | ultra モデルクラスへの自動アップグレード制御フラグ(デフォルト False) |
| | `ClaudeUltraModelSpec` | ultra クラスモデルの {provider, modelId} 解決 |
| | `ClaudeSpecStatus` | spec/consensus 状態の確認 |
| | `ClaudeSpecVersions` | spec/review バージョン一覧 |
| | `ClaudeSpecText` | sv:// URI から spec/review 本文を取得 |
| | `ClaudeOpenSourceVaultURI` | sv:// URI を新規ノートブックで開く |
| | `CreateImplementationWorkflow` | 承認済み仕様からワークフローを実装(proven-code ゲート付き) |
| | `LaunchImplementationWorkflow` | 生成ワークフローの起動 |
| | `ClaudeImplStatus` | spec-impl ワークフロー実行状況の確認 |
| | `ClaudeImplMonitor` | 実行状況の自動更新パネル |
| **[実験的] LLMGraph** | `NotebookLLMGraphPlot` | DAG 可視化 |
| | `NotebookLLMGraphNodes` | 全ノード取得 |
| | `NotebookLLMGraphSummary` | Status/L2 統計 Dataset |
| | `NotebookLLMGraphValidate` | 整合性検証 |
| | `NotebookLLMGraphExtractThread` | 実行スレッド抽出 |
| | `NotebookLLMGraphApplyThread` | Thread を別対象に再適用 |
| | `NotebookLLMGraphRerun` | ノード再実行 |
| | `LLMGraphDAGCreate` | DAG ジョブの作成 |
| | `LLMGraphDAGStatus` | DAG ジョブのステータス取得 |
| | `LLMGraphDAGCancel` | DAG ジョブのキャンセル |
| | `LLMGraphDAGStop` | DAG ジョブの停止 |
| | `LLMGraphDAGRetry` | DAG ジョブの再試行 |
| | `LLMGraphDAGRebuild` | 指定ノードを差し替えた新 DAG の構成・起動 |
| | `LLMGraphExecute` | LLMGraph ジョブの実行 |
| | `LLMGraphExecuteStatus` | LLMGraph ジョブのステータス取得 |
| | `LLMGraphExecuteCancel` | LLMGraph ジョブのキャンセル |
| | `$LLMGraphMaxConcurrency` | カテゴリ別並列度の制御(並列ドキュメント更新にも適用) |
| **[実験的] ファイル処理** | `ClaudeProcessFile` | プライバシー分割並列処理 |
| **分離検証** | `ClaudeCheckSeparation` | NBAccess 分離原則の違反検査(実行記録・実行管理付き。詳細は「分離検査の実行記録と実行管理」) |
| | `ClaudeFixSeparation` | 違反の自動修正(書く前の検査・一時ファイル経由の書き込み・実行記録からの元に戻す) |
| **Git 連携** | `ClaudePrepareCommit` | 変更履歴収集・コミット準備 |
| **ユーティリティ** | `ShowClaudePalette` | 操作パレット表示 |
| | `ClaudeStatus` | 実行中タスクの状態表示 |
| | `ClaudeProcessList` | 実行中タスクのインタラクティブ一覧(一時停止/再開・停止操作付き) |
| | `ClaudeCommand` | CLI スラッシュコマンド実行 |

### 操作パレット

`ShowClaudePalette[]` を実行すると、Claude Code の主要操作をワンクリックで呼び出せるパレットが表示されます。

```mathematica
ShowClaudePalette[]
```

![ソースコードの現在の状態に合わせて更新。そのとき、$Languageが日本語ではないときは英語に切り替わることを追加。また、添付しているパレットの図を挿入してパレットの使い方も説明も追加。](img_20260323_185321_1.png)

パレットは上から以下のセクションに分かれています。

#### 機密セル セクション

| ボタン | 説明 |
|---|---|
| **秘匿1 0.95** | 選択中のセルを、その場でセキュリティキーの鍵で暗号化します(先に確認の窓が出ます)。0.95 は、セキュリティキーの鍵を使う最小の PL です。 |
| **ローカル 0.6** | ローカルの LLM だけに使わせるセルです。クラウドの LLM には渡しません。その場で OS の鍵で暗号化します(セルの見出しは「秘匿 2」。この PC の LocalState に置いたノートでは平文のまま)。開くときにセキュリティキーは要りません。 |
| **制限 0.26** | 選択中のセルを平文のまま PL 0.26 にします。`ClaudeEval` は、Claude・GPT には渡し、kimi・GLM には渡しません。赤い機密の印は外れます。 |
| **要確認 0.1** | 選択中のセルを平文のまま PL 0.1 にします。kimi・GLM も含めて、どの LLM にも渡せます。確かめずに Web に出してはいけない印です。赤い機密の印は外れます。 |
| **公開 0.0** | 選択中のセルを平文のまま公開(PL 0)にし、機密の印を外します。確かめずに Web に出してよいセルに使います。 |
| **▷ スキャン** | ノートブック全体をスキャンして機密の印を付け直し(`ScanConfidentialCells[]` に相当)、印の付いた平文のセル(入力・本文・出力)をセキュリティキーの鍵(秘匿 1)か OS の鍵(秘匿 2)で暗号化します。暗号化の前に数を見せて尋ね、結果を窓で知らせます。「やめる」を選ぶと印だけが付きます。 |

0.9 のボタンはありません。送り先も保管のしかたも、0.6 と同じになるためです。前に 0.9 を付けたセルは、そのまま使えます。

制限・要確認・公開のセルは、ノートの置き場所に関係なく(保存していないノートでも)平文のままです。すでに暗号化されている PL 0.5 以下のセルは、もう一度ボタンを押すと、セキュリティキーと PIN で確かめたうえで平文に戻ります。

暗号化したセルは、ローカルの LLM にも中身が見えません。LLM の文脈に入るのは、PL・大きさ・列名などの見出しの 1 行だけです。

`ClaudeEval`・`ClaudeQuery`・`ContinueEval` を書いたセルの PL がモデルの上限を超えると、依頼は `$ClaudePrivateModel`(ローカルのモデル)で動きます。そのモデルを `Model` で指定していたときは断ります。上限は、Claude・GPT・Codex が 0.5、kimi・GLM が 0.25 です。

| 依頼を書いたセル | Claude・GPT・Codex | kimi・GLM |
|---|---|---|
| 秘匿1 0.95・ローカル 0.6 | ローカルのモデルに替わる | ローカルのモデルに替わる |
| 制限 0.26 | そのまま動く | ローカルのモデルに替わる |
| 要確認 0.1・公開 0.0・印なし | そのまま動く | そのまま動く |

ランタイムを使わない `ClaudeQuery`・`ContinueEval` の経路では、ノートのほかのセルのうち PL 0.5 までのものが、kimi・GLM にも文脈として渡ります(制限 0.26 のセルも入ります)。

暗号化した入力セルを評価すると、その出力も評価の終わりに自動で同じ区分に暗号化されます(`$SourceVaultNBEncReplaceOutputs` が True のとき)。結果は、セルを開いている間はそのまま見えます。大きすぎるなどで、OS の鍵(秘匿 2)で暗号化するはずの出力を暗号化できなかったときは、機密の印の付いた平文で残るので、「スキャン」で暗号化してください。

#### サービス・トグル(拡張ポイント、プライバシーの下)

プライバシー(Save NB)セクションの直下に、**外部パッケージが登録したサービスの起動/停止トグル**が表示されます。claudecode 自身はどのパッケージにも依存せず、`$ClaudePackageKeywordMap` と同様に**汎用の登録窓口だけ**を提供します(パッケージ側が自分でトグルを登録する)。

- ラベル・ボタン色は登録側が供給し、**現在の稼働状態に追従**します(稼働中は色が変わり「停止」系ラベル、停止中は「起動」系ラベル)。状態は一定間隔で再確認されます。
- 登録が 1 つも無ければ、この領域には何も表示されません。

例として **SourceVault** をロードすると、MCP サーバの起動/停止トグルがここに出ます(押すと WL service + MCP proxy を起動/停止し、ラベルは実状態に追従)。

登録 API(外部パッケージ向け):

| 関数 / 変数 | 説明 |
|---|---|
| `ClaudeRegisterPaletteServiceControl[spec]` | トグルを登録(`spec["Id"]` で一意。同じ Id の再登録は置換)。`spec` は `<\|"Id", "RunningQ" -> (Function[] が True/False/Missing を返す), "Start" -> Function[], "Stop" -> Function[], "RunningLabel", "StoppedLabel", "UnknownLabel", (任意) "RunningColor"/"StoppedColor"\|>`。 |
| `ClaudeUnregisterPaletteServiceControl[id]` | Id を指定して登録解除。 |
| `$ClaudePaletteServiceControls` | 登録済みトグルのリスト(レジストリ本体、既定 `{}`)。 |

> 各パッケージは自身のロード時に `Names` で `ClaudeRegisterPaletteServiceControl`(`ClaudeCode` コンテキスト)の存在を soft-probe してから登録します(claudecode は外部パッケージに依存しません)。ラベル文字列・起動/停止・状態判定のコールバックはすべて登録側が供給するため、claudecode 側に特定パッケージ固有のロジックは入りません。新規登録を既に開いているパレットへ反映するには `ShowClaudePalette[]` を再実行してください。

#### Claude セクション

| ボタン | 説明 |
|---|---|
| **▷ ClaudeQuery** | 選択中のセル内容またはノートブックコンテキストをもとに `ClaudeQuery` を実行します。同期的にテキスト応答を返します。 |
| **▷ 選択→Query** | 現在選択中のセルの内容を取得して `ClaudeQuery` に渡します。 |
| **■ 実行停止** | 実行中の全 Claude タスクを停止します(`ClaudeAbort[]` に相当)。 |

#### 設定セクション

パレット下部の設定エリアでは、以下のパラメータをノートブックごとに保存・変更できます。設定はノートブックの TaggingRules に永続化されます。

| 設定項目 | 説明 |
|---|---|
| **P:** | プロバイダを切り替えます。クリックするたびに `claudecode → chatgptcodex → anthropic → openai → zai → kimi → lmstudio → freetoken → llamacpp` の順で循環しますが、循環候補になるのは**登録簿 `$ClaudePaletteProviders` に登録したプロバイダだけ**です(既定は `claudecode` / `chatgptcodex` / `anthropic` / `openai` の 4 つ。詳細は「パレットの provider 登録簿」を参照)。ローカル provider を複数登録している場合でも、**このマシン自身を指す接続は `$ClaudeLocalLLMProvider` によるマシン別排他でさらに 1 つに絞られます**(詳細は「ローカル LLM エンジンのマシン別排他」を参照)。選択中のプロバイダ名がボタンラベルに表示されます。各プロバイダの特性は下表を参照してください。 |
| **M:** | 選択中のプロバイダ内でモデルを切り替えます。クリックするたびに対応するモデル一覧を循環します。短縮名(例: Opus 5、Fable 5)で表示されます。`Automatic` は Codex CLI の既定モデルを使用します(chatgptcodex プロバイダの場合)。SourceVault のモデルレジストリがロードされている場合は、そこからモデル一覧が取得されます。特に `claudecode` / `anthropic` プロバイダの既定モデル(候補一覧の先頭に来るモデル)は、SourceVault がロードされていれば `ClaudeResolveModel` 経由で動的に解決されるため、SourceVault 側でモデルの世代が更新されてもパレット側のコード変更なしに追従します(SourceVault 未ロード時は静的な既定値 `claude-opus-5` にフォールバック)。`lmstudio` / `freetoken` / `llamacpp` プロバイダでは、それぞれのサーバーへの実問い合わせによる候補一覧が優先され、取得できない場合は SourceVault のカタログ、それも無ければ静的リストへ順にフォールバックします(`$ClaudeLMStudioPaletteLoadedOnly` 参照)。 |
| **エフォート** | 標準モデル (**M:** の直下) の思考量です。`claudecode` では Low / Medium / High / Max で Think トリガーの強度を設定します(Low は思考なし、Medium は `think hard`、High は `think harder`、Max は `ultrathink`)。`lmstudio` を選んでいるときは **Off** が加わって Off / Low / Medium / High / Max の 5 段になり、LM Studio の `reasoning` パラメータに写ります。**Off = thinking 無効**です(思考を切れない Muse Glimmer では Off は出ません)。Off のまま `claudecode` に戻した場合、CLI には `--effort` を渡さず Medium 相当で動きます。`freetoken`(2026-08-24 追加)でも同様に Off / Low / Medium / High / Max の 5 段になり、モデル別の推奨 Effort 表を lmstudio と共有した上で `reasoning_effort` パラメータとして送信されます(値が文字列型のときのみ送信され、Automatic 等は従来どおり送られません)。`llamacpp`(2026-08-29 追加)を選んでいるときだけは **Off がありません**(Low/Medium/High/Max の 4 段)。これは llama-server のサンプリング・thinking 設定がサーバー起動時に固定され、リクエスト単位で無効化できないためです。 |
| **E:**(秘密モデル枠内) | 秘密モデル `$ClaudePrivateModel` の思考量です。標準モデルのエフォートとは独立に保持され、Off / Low / Medium / High / Max を循環します。既定は Medium(thinking 有効)。 |
| **課金API** | 禁止 / 許可 — `Fallback -> True/False` を制御します。「禁止」では Claude Code CLI または Codex CLI(課金なし扱い)のみ使用し、「許可」では CLI 利用不可時に Anthropic API・z.ai API 等へフォールバックします。 |

**パレットの provider 登録簿(2026-08-30 追加)**

`P:` ボタンで選択できるプロバイダは**登録簿に登録したものだけ**です。登録していないプロバイダはトグル候補に現れず、選択できません。API キーを設定していないメーター制プロバイダ(z.ai を契約していない環境など)や、選んだ瞬間にローカル推論サーバへ接続しにいくプロバイダ(`freetoken` / `llamacpp` など、常駐サーバを起こしたくない場合がある)を、環境ごとに候補から締め出すための仕組みです。

| 変数 | 対象 | 既定値 |
|---|---|---|
| `$ClaudePaletteProviders` | 標準モデル枠の `P:` | `{"claudecode", "chatgptcodex", "anthropic", "openai"}` |
| `$ClaudePalettePrivateProviders` | 秘密モデル枠(赤枠)の `P:` | `{"lmstudio"}` |

`zai` / `kimi` / `lmstudio` / `freetoken` / `llamacpp` は **opt-in** です。使う環境で明示的に登録してください(恒久化する場合は `localInit.wl` 等の初期化ファイルに記述します)。

```mathematica
ClaudeCode`$ClaudePaletteProviders =
  {"claudecode", "chatgptcodex", "anthropic", "openai", "zai", "lmstudio"};
ClaudeCode`$ClaudePalettePrivateProviders = {"lmstudio", "llamacpp"};

(* 既知プロバイダをすべて解禁する場合 *)
ClaudeCode`$ClaudePaletteProviders = All;
```

- 循環の**並び順は登録簿の記述順ではなく** `$iPaletteProviderOrder`(既知プロバイダの並び順)に従い、そこから登録済みのものだけを抜き出した順になります。
- 未登録のプロバイダは、ノートブックに保存された設定(TaggingRules)からも復元されません。登録簿を迂回して未登録プロバイダが選択状態になり、意図せずローカルサーバへ接続することを防ぐためです。
- 登録簿が空・不正値・既知プロバイダと 1 つも一致しない場合は、パレットが操作不能にならないよう標準枠は `{"claudecode"}`、秘密枠は `{"lmstudio"}` にフォールバックします。
- この制御は**パレット UI の選択候補にのみ**効きます。`Model -> {"zai", "glm-5.2"}` のような明示指定、`$ClaudeFallbackModels` / `$ClaudePrivateModel` への直接代入、ワークフローからの呼び出しは登録簿の影響を受けません。
- 現在有効な候補は `GetPaletteProviderOrder[]`(秘密枠は `GetPalettePrivateProviderOrder[]`)、既知プロバイダの全一覧は `GetPaletteKnownProviders[]` で確認できます(いずれも `ClaudeCode` コンテキスト)。

**ローカル LLM エンジンのマシン別排他($ClaudeLocalLLMProvider、2026-09-08)**

`$ClaudePaletteProviders` の登録簿は「この環境に *存在する* provider」を列挙するものであり、「このマシン自身で *動かす* provider」を意味しません。たとえば LM Studio 専用機で `lmstudio` と `llamacpp` の両方を登録簿に登録していると、パレットの `P:` を回すことで誤って `llamacpp` を選んでしまい、実際には起動していない自機の localhost:8080 を叩いてしまう(あるいは別の意図しないローカルサーバに繋がってしまう)事故が起こり得ます。`$ClaudeLocalLLMProvider` はこれを防ぐための、**「自機の localhost / 自機 IP を指す接続」だけに効く排他指定**です。

- `$ClaudeLocalLLMProvider`(既定 `Automatic`): `"lmstudio"` | `"llamacpp"` | `"freetoken"` のいずれか 1 つを明示指定します。`Automatic` は次の優先順で解決されます。
  1. `$ClaudeMachineLocalLLMProvider`(マシン別対応表)に現在の `$MachineName` のエントリがあればそれ
  2. 表に無ければ既定 `"lmstudio"`
  `All` を指定すると排他そのものを解除し、従来どおり複数のローカル provider を自由に選べる動作に戻ります。
- `$ClaudeMachineLocalLLMProvider`(既定 `<||>`): マシン名 → provider の対応表。キーは `$MachineName`(大文字小文字は無視)。`localInit.wl` の `Needs["ClaudeCode\`"]` より前に置くことを想定しています。

  ```mathematica
  (* localInit.wl の例: 2 台のマシンでそれぞれ異なるローカルエンジンを動かす
     ("pc-a" / "pc-b" は各マシンの $MachineName に置き換える) *)
  ClaudeCode`$ClaudeMachineLocalLLMProvider = <|
    "pc-a" -> "lmstudio", "pc-b" -> "llamacpp"|>;
  ```

- 排他の対象は**あくまで「自機の localhost を指す接続」だけ**です。接続先ホストは URL のホスト部(`localhost` / `127.*` / `::1` / `$MachineAddresses` / `$MachineName`)で判定されます。指定外のローカル provider であっても、接続先が LAN 上の別マシン(例: `192.168.x.x` の `llama-server`)であれば従来どおり利用できます(可否は URL と NBAccess の信頼判定に従う、詳細は「サブネット信用トグル」を参照)。`claudecode` / `chatgptcodex` / `anthropic` / `openai` / `zai` / `kimi` のようなクラウド provider は対象外です。
- 自機を指す指定外のローカル provider は以下のように扱われます。
  - パレットの `P:` / 秘密 `P:` の循環候補から消えます(ノートブックに保存済みの設定からも復元されません)。
  - preflight(`ClaudeBackendAvailableQ`)が理由 `"ProviderNotDesignated"` とともに `Available -> False` を返します。
  - 同期(`ClaudeQuery` 等)・非同期(`ClaudeQueryAsync`、ClaudeRuntime 経由の非同期実行)いずれの送信経路も、実際に HTTP を送信する前に停止します。
  - フォールバック候補表(`$ClaudeLLMTierTable`)にあれば、指定 provider へ自動的に読み替えられます(`{prov, Automatic}`)。

```mathematica
(* 現在の実効ローカル provider を確認 *)
ClaudeLocalLLMProvider[]
(* → "lmstudio" (または "llamacpp" | "freetoken" | All) *)

(* このカーネルセッション限りで切り替える(preflight キャッシュを破棄し、
   パレットの P: が指定外のローカル provider を指していれば寄せ直す) *)
ClaudeSetLocalLLMProvider["llamacpp"]
(* → 実効 provider、不正な値は $Failed (設定は変えない) *)

(* 恒久設定はマシン別対応表に書く (localInit.wl) *)
ClaudeCode`$ClaudeMachineLocalLLMProvider["pc-a"] = "lmstudio";
```

`ClaudeSetLocalLLMProvider[prov]` はカーネルセッション限りの切替であり、次回カーネル起動時には `$ClaudeMachineLocalLLMProvider` の対応表(または既定 `"lmstudio"`)に戻ります。恒久的に切り替えたい場合は対応表を編集してください。

**プロバイダ一覧**

下表は claudecode が「知っている」プロバイダの一覧です。パレットで選択できるようにするには、上記の登録簿への登録が別途必要です。

| プロバイダ | 説明 | 課金 |
|---|---|---|
| `claudecode` | Claude Code CLI(Anthropic、Pro/Max サブスクリプション) | なし |
| `chatgptcodex` | ChatGPT Codex CLI(OpenAI、サブスクリプション) | なし |
| `anthropic` | Anthropic API(直接) | あり |
| `openai` | OpenAI API(直接) | あり |
| `zai` | z.ai API(GLM シリーズ) | あり |
| `kimi` | Kimi API(Moonshot AI、OpenAI 互換) | あり |
| `lmstudio` | LM Studio(ローカル LLM) | なし |
| `freetoken` | freetoken(ローカルの無料エンドポイント、既定 `http://localhost:1919` / `gpt-oss-120b`) | なし |
| `llamacpp` | llama.cpp(llama-server、LAN 内の別マシンでの運用を想定、既定 `http://127.0.0.1:8080`、要認証) | なし |

**z.ai プロバイダ**

`zai` は z.ai が提供する GLM シリーズモデルへのアクセスを提供します。OpenAI 互換 API 形式を採用しており、内部的には既存の OpenAI API 経路(base URL のみ z.ai エンドポイントに差し替え)を利用します。利用可能なモデルは glm-5.2、glm-5.1、glm-5、glm-5-turbo、glm-4.7、glm-4.6、glm-4.5-air、glm-4.5 等です。API キーは NBAccess の SystemCredential 管理機能で登録します。課金 API のため、パレットの「課金API: 許可」設定が必要です。

**Kimi プロバイダ**

`kimi` は Moonshot AI が提供する Kimi シリーズモデルへのアクセスを提供します。z.ai と同様に OpenAI 互換 API 形式を採用しており、内部的に既存の OpenAI API 経路(base URL を Kimi エンドポイントに差し替え)を利用します。利用可能なモデルは kimi-k3、kimi-k2.7-code、kimi-k2.7-code-highspeed、kimi-k2.6 等です。API キーは NBAccess の SystemCredential 管理機能で登録します。課金 API のため、パレットの「課金API: 許可」設定が必要です。

**freetoken プロバイダ(2026-08-24 追加)**

`freetoken` は、ローカルネットワーク上で動作する無料の OpenAI 互換 chat/completions エンドポイント(既定 `http://localhost:1919`、既定モデル `gpt-oss-120b`)へのアクセスを提供する軽量プロバイダです。LM Studio と同じく課金は発生しません。

- パレットの `M:` ボタンで循環するモデル候補と、`エフォート` で選択した Effort 値は、いずれも接続先(base URL)ごとにキャッシュされます。パッケージリロード時や設定変更時にはこのキャッシュも同時に破棄されます。この base URL 別キャッシュの仕組みは、2026-08-29 に追加された `llamacpp` プロバイダとも共有されています。
- Effort(Off / Low / Medium / High / Max)は、モデル別の推奨値表を LM Studio 経路と共有した上で `reasoning_effort` パラメータとして送信されます。値が文字列型の場合のみ `reasoning_effort` キーが付与され、`Automatic` 等の場合は付与されません。
- `$ClaudeModel` に `{"freetoken", "gpt-oss-120b"}` のように明示的に指定することもできます(カスタム URL を第 3 要素として指定可能)。

**llamacpp プロバイダ(2026-08-29 追加)**

`llamacpp` は `llama-server`(llama.cpp のサーバーモード)へのアクセスを提供するプロバイダで、LAN 内の別マシンで常時起動しているサーバーに接続する運用を主眼に置いています。LM Studio と同様に OpenAI 互換の `/v1/chat/completions` エンドポイントを使用しますが、LM Studio 固有の `/api/v0`・`/api/v1` のような拡張エンドポイントは持たない、素の OpenAI 互換サーバーです。

- **既定 URL**: `$ClaudeLlamaCppBaseURL`(既定 `http://127.0.0.1:8080`)。`$ClaudeModel` / `$ClaudePrivateModel` の第 3 要素(カスタム URL)で呼び出しごとに上書きできます(lmstudio・freetoken と同じ規則)。

  ```mathematica
  (* LAN 内の別機で動作する llama-server に接続する例 *)
  $ClaudePrivateModel = {"llamacpp", "qwen3.8-flash-next", "http://192.168.x.x:8080"};
  ```

- **認証が必須です**(認証任意の freetoken とは異なる点です)。llama-server は通常 `--api-key-file` オプション付きで起動されており、API キーが無いと `/health` 以外のすべてのエンドポイントが 401 を返します。API キーは NBAccess の SystemCredential 管理機能に登録します。

  ```mathematica
  (* llama.cpp の API キーを登録する例 *)
  NBAccess`NBStoreLocalLLMAPIKey["llamacpp", $ClaudeLlamaCppBaseURL, "LLAMACPP_API_KEY", "your-api-key"];
  ```

  未登録の場合はダミーキー(`"lm-studio"`)にフォールバックしますが、認証必須サーバーに対してはこれが 401 エラーとして明示的に返るため、失敗の原因が分からず無音でハングすることはありません。
- **モデル名の指定は事実上装飾的**です。llama-server は起動時にロードした単一モデルのみを常駐させるため、リクエストの `model` フィールドに何を指定しても、その常駐モデルが応答します。既定候補は `"qwen3.8-flash-next"` です。
- **稼働状態の判定**: llama-server が公開する health 用エンドポイントは `/health` のみのため、まずそこに問い合わせて未起動(`NotRunning`)・503(モデルロード中、`ModelLoading`。100GB 級の大きなモデルは再起動後 3〜5 分ロードにかかることがあります)を判定し、続いて認証キー付きで `/v1/models` に問い合わせて認証切れ(`Unauthorized`、401)を判定します。パレットのプロバイダ状態表示や `ClaudeQueryBg` 等の内部プリフライトはこの判定結果を利用します。
- **thinking の Off 切り替えはできません**。llama-server のサンプリング・思考設定はサーバー起動時に固定されるため、パレットの `エフォート` は llamacpp 選択時のみ Off を除いた Low/Medium/High/Max の 4 段になります(前掲の「設定セクション」表を参照)。

**llamacpp/freetoken の画像入力可否検出(NoVision 検出、2026-09-11〜12 追加)**

llama-server は `--mmproj`(multimodal projector、`mmproj-*.gguf`)を指定せずに起動すると、画像を含むリクエストに対して `{"error":{"code":500,"message":"image input is not supported - hint: ..."}}` という形の 500 エラーを返します。これは Qwen3.8-Flash-Next のように本来 vision 対応のモデルであっても、mmproj 無しで起動されていれば同じく発生します。この 500 エラーがそのまま得体の知れないエラーとしてユーザーに見えてしまう問題への対策として、画像を送る前に入力可否(vision)を確認し、実送信の結果からも学習する仕組みが `llamacpp` / `freetoken` プロバイダに追加されました。

- **事前チェック(`GET /props`)**: 画像を base64 で送信する前に、`llamacpp` / `freetoken` プロバイダは接続先サーバーの `GET /props` に問い合わせ、`"modalities": {"vision": bool}` を確認します。`false` が確定していれば(= `--mmproj` 無しで起動されていることが分かっていれば)画像を送信せず、即座に `"Error: NoVision: ..."` を返します(LM Studio の `capabilities.vision` チェックと同じ扱いです)。古い build で `modalities` フィールドが存在しない場合や、401・サーバー不通などで確認できない場合は「不明」(`$Failed`)として扱われ、送信そのものは止めずに従来どおり試行されます。
- **キャッシュ**: この判定結果は server root(接続先ホスト)単位でキャッシュされ、既定 300 秒間は再確認しません。TTL を過ぎると次回送信時に `GET /props` から確認し直します。
- **実送信結果からの学習**: 事前チェックが「不明」だった場合でも、実際に画像付きリクエストを送って `"image input is not supported"` を含む 500 エラーが返ってきた場合は、その事実を server root 単位で記憶し、以後キャッシュ TTL 内は同じサーバへの画像送信を自動的に止めます。
- **エラーメッセージと接続先の明示**: 画像入力が拒否された場合に返る `"Error: NoVision: ..."` メッセージには、`llama-server が multimodal projector 無しで起動されています。--mmproj <mmproj-*.gguf> を指定するか、対応する起動設定(例: `/etc/llm-server.env` の `MMPROJ=`)を設定してサーバを再起動してください` という案内に加え、実際に問い合わせた接続先(base URL)も必ず含まれます。接続先が意図せず `localhost` になっている場合(LAN 上のサーバーを使うつもりが `localInit.wl` での上書きが効いておらず既定の `127.0.0.1` を指してしまっている等)に気づけるようにするためです。外部パッケージ(documentation_paper2nb.wl 等)はこの `"Error: NoVision: "` という接頭辞を見て、以後の同じ問い合わせをテキストのみに切り替える設計を想定できます。
- **接続失敗時の接続先表示(2026-09-12)**: OpenAI 互換 API への接続自体が失敗した場合のエラー(`Error: OpenAI API 接続失敗 (url=...)`)にも接続先 URL が含まれます。接続先が `127.0.0.1` / `localhost` の場合は、`$ClaudeLlamaCppBaseURL` / `$ClaudeLMStudioBaseURL` やパレットの URL を確認するよう促す案内が付きます。

```mathematica
(* サーバーを --mmproj 付きで再起動した直後、キャッシュされた「vision 不可」判定を
   即座に破棄して再問い合わせしたい場合に呼ぶ *)
ClaudeLlamaCppForgetModalities[]
```

キャッシュは既定 300 秒の TTL 経過後に自然に更新されますが、`ClaudeLlamaCppForgetModalities[]` を呼べば即座に見直せます。この機能は `llamacpp` / `freetoken` の両プロバイダに共通で適用されます。

**ローカルプロバイダの非同期ツールループ(lmstudio/freetoken/llamacpp、2026-08-29)**

LM Studio は `/api/v1/chat` エンドポイント経由でサーバー側が MCP 等のツール呼び出しループを自動実行しますが、`freetoken` や `llamacpp` はそのような拡張エンドポイントを持たない素の `/v1/chat/completions` のみを提供します。これらのプロバイダで SourceVault MCP 等のツールを使わせたい場合、claudecode.wl 側(クライアント側)がツール呼び出しループ(ツール実行 → 結果を会話に追加 → 再送信)を駆動する必要があります。

- `$ClaudeLocalToolLoop`(既定 `Automatic`): `Automatic` は、`/api/v1/chat` のようなサーバー側ツールループ用エンドポイントを持たないプロバイダ(freetoken・llamacpp)にのみクライアント側ツールループを自動適用します。既にサーバー側ループを持つ lmstudio は既定では対象外です。`True` を指定すると lmstudio を含め常にクライアント側ツールループが使われ、`False` では常に無効になります。
- `$ClaudeLocalToolLoopMaxIterations`(既定 `8`): ツール呼び出し→実行→再送信の往復回数の上限です。上限に達すると、最後の 1 往復だけツール定義を送らずに問い合わせ、必ず本文で応答を終わらせます(無限ループ防止)。
- `$ClaudeLocalToolLoopToolTimeoutSeconds`(既定 `60`): ツール呼び出し 1 件あたりの実行時間上限(秒)です。単一のツール実行がこれを超えて応答しない場合、ループ全体が無期限に止まることを防ぎます。
- `$ClaudeLocalToolLoopVerbose`(既定 `Automatic`、2026-10-14 追加): ツールループがメッセージ窓へ出す表示のレベルを制御します。従来の既定(`True` 相当)では、ツール呼び出しのたびに `[ToolLoop] name -> 結果` の情報行が出ていました。1 ターンで十数行の情報行がメッセージ窓に並び、本当の警告が埋もれてしまうため、既定を変更しました。

  | 値 | 動作 |
  |---|---|
  | `Automatic`(既定) | **告知すべき事象だけ**を警告として出します。すなわち、ツールが制限時間内に終わらなかった・Abort された・例外が発生したことで、ツール結果がエラー文字列に置き換わったとき(`⚠ [ToolLoop] <ツール名>: <エラー内容>`、オレンジ色)のみ表示します。 |
  | `True` | 上記の警告に加え、1 呼び出しごとの情報行 `[ToolLoop] name -> N chars`(結果の文字数)も出します。デバッグ用です。 |
  | `False` | 何も出しません。 |

  ```mathematica
  (* ツール呼び出しごとの情報行も見たい(デバッグ) *)
  $ClaudeLocalToolLoopVerbose = True

  (* 何も表示しない *)
  $ClaudeLocalToolLoopVerbose = False

  (* 既定に戻す *)
  $ClaudeLocalToolLoopVerbose = Automatic
  ```

  この変数はパッケージ読み込み時に未設定の場合のみ `Automatic` に初期化されるため、`localInit.wl` 等で先に設定した値は上書きされません。
- 内部実装は `URLSubmit` ベースの非同期往復(応答をハンドラで受け取り、ツールを実行して次の往復を自動送信する)で、カーネルをブロックしません。応答本文は `"BodyBytes"` から UTF-8 で復号されるため、日本語が Latin-1 として誤復号されて化けることもありません。カーネルをブロックする同期的な実装(`RunProcess` 相当)も内部に残されており状況に応じて使い分けられますが、いずれも上記の公開変数で制御されるため、ユーザーから見た挙動・設定方法は共通です。
- **ツール結果の切り詰め**: 1 回のツール呼び出しの戻り値は既定で 8000 文字を超えると切り詰められます。SourceVault のようなツールはカタログや検索結果を丸ごと返すことがあり、切り詰めずに履歴へ積み続けると 128k トークンの文脈を圧迫したうえ、モデルの出力が壊れて(未収束のツール呼び出し表現が繰り返される等)応答が収束しなくなる不具合が実際に確認されたための対策です。切り詰めが発生した場合は「切り詰めた事実」がモデルにも明示され、必要であればより絞り込んだクエリで再度ツールを呼び出すよう促されます。
- **Web egress guard への文脈申告**: ツールループは実行を開始する際、これから渡すデータの PrivacyLevel を SourceVault の Web egress guard へ申告します(詳細は次項「Web egress guard への文脈 PrivacyLevel の申告」を参照)。

**終端往復の契約(2026-09-02 強化、2026-09-09 拡張)**

上記ツールループが往復上限に達した場合や、モデルが有用な情報を得られないまま同じ検索を繰り返す場合に、無限に近い往復を消費してしまう不具合(実測: 0 件検索を 5 回繰り返して 8 往復すべてを使い切り、最後に `<tool_call>` の生テキストがそのまま「本文」として応答に採用されてしまう事故)への対策として、以下の終端契約が追加されました。

- **重複呼び出しの検出**: 直前までに実行済みのツール呼び出しと同一の呼び出し(同じツール名・同じ引数)を再度要求した場合、実行はせずに「重複呼び出しである」旨をツール結果として返し、同じ検索の連打による往復の浪費を防ぎます。
- **無益な結果の連続による早期終端**: ツール結果が ERROR・0 件・空のいずれかである状態が既定回数連続すると、残りの往復予算を使い切るのを待たずに、往復上限時と同じ終端往復(ツール定義を外し、必ず本文で回答させる)へ早期に切り替えます。
- **本文としてのツール呼び出しテキストの拒否**: モデルの最終応答が `<tool_call>...` のような「テキストとして書かれたツール呼び出し」であった場合、これは正規の回答として受理されません。「直前の出力はツール呼び出しのテキストであり回答ではない」ことを明示した上で 1 回だけ再問い合わせを行い(ツールは使用不可・最終回答のみを書くよう指示)、それでも同じ違反が続く場合は型付きの `Failure` を返します(壊れた生テキストがそのままユーザーへの回答として採用されることを防ぎます)。
- **LM Studio の plugin 拒否(HTTP 400)への対応**: LM Studio が API 経由の plugin(MCP integrations)利用を拒否する決定的な 400 エラーを返した場合、1 回だけ integrations/tools を外して即座に再送信します。再送信後も同じ拒否が再発した場合は、この種の 400 は決定的でありバックオフしても解決しないため、バックオフを挟まず次のフォールバック候補へ進みます。
- **thinking runaway ガード(2026-09-09 追加)**: 実機で、ローカルモデル(LM Studio 上の qwen3.8-27b)が「フォトンの二重スリットシミュレーションコード」というタスクに対して 22,430 reasoning トークン(約 35 分、10.8 tok/s)を消費し、本文もツール呼び出しも一切生成しないまま終了する事例が確認されました。この対策として、API 応答の `finish_reason` が `"length"` であり、かつ本文(content)・ツール呼び出し(tool_calls)のいずれも空である状態(= 出力予算がすべて内部の reasoning に費やされた状態)を検出すると、「思考だけで出力上限を使い切り回答が得られなかった」ことを明示するメッセージを会話に追加した上で、reasoning effort を `"none"` に強制して 1 回だけ再問い合わせを行います。再度同じ状態になった場合は、非同期ジョブ経路ではウォッチャー/DAG が最大寿命まで待ち続けずに次へ進めるよう型付きの `Failed` として扱われます。
- **ハンドラ例外の封じ込め(2026-09-02)**: 非同期ツールループの応答ハンドラ内で Abort や Throw が起きた場合も、前面の評価へ漏らさずジョブを `Failed` として終了させ、監視側が即座に次のフォールバック候補へ進めるようにしています。
- **中断時の接続切断(2026-09-09)**: ジョブを中止・破棄するときは HTTP 接続を先に abort してから台帳を消すため、ローカルサーバ(llama.cpp / LM Studio)側も生成を止め、スロットが占有されたままになることを防ぎます。

これらはいずれもクライアント側ツールループ(`$ClaudeLocalToolLoop`)の内部的な信頼性強化であり、新しい公開 API の追加はありません(`$ClaudeLocalToolLoopVerbose` による表示制御のみ、2026-10-14 に追加されました)。

**Web egress guard への文脈 PrivacyLevel の申告(2026-10-14)**

SourceVault の Web egress guard(`SourceVault_webguard.wl`)は、モデルが `web_search` / `get_document` で外部へ出す URL やクエリを判定します(SourceVault 側の webguard 仕様 §5)。この判定には「いま会話に載っているデータの機密度」が必要です。たとえば PrivacyLevel の高いデータを扱っている最中に、モデルが機密情報を埋め込んだ URL を外部へ送ろうとしても、関所側が止められるようにするためです。claudecode は、プロンプトを LLM へ送る直前に、渡しているデータの PrivacyLevel の最大値を関所へ**申告**します。

- **申告のタイミング**: ローカル LLM(lmstudio / freetoken / llamacpp)へプロンプトを送る直前、クライアント側ツールループの開始時、クラウド API プロバイダ向けの送信時に、その `provider` / `model` / 接続先 URL とともに申告されます。
- **申告する PrivacyLevel は次の 3 つの最大値です**:

  | 要素 | 内容 |
  |---|---|
  | 評価セルの PL | 現在評価中のセルの PrivacyLevel(未設定なら 0.0) |
  | `ClaudeQuery` の `PrivacyLevel` オプション | その呼び出しで明示指定した値。**1 回の申告で消費**され、申告後は 0.0 に戻ります(次の呼び出しへ持ち越されません) |
  | 評価スコープの透かし | SourceVault の `SourceVaultEvaluationPrivacy[]` が返す、評価スコープ内で読み出されたデータの最大 PL |

- **関所側の扱い**: 関所は申告された値(TTL 内の最大値)を**文脈 PL** として保持し、モデルの `web_search` / `get_document` の URL・クエリを判定する際に参照します。申告にはあわせて PrivacyLevel・Provider・Model・URL・SessionId が含まれます。
- **弱結合**: この申告は SourceVault(`SourceVaultWebGuardDeclareContext` と `SourceVaultEvaluationPrivacy`)がロードされている場合にのみ行われ、未ロードの環境では何もしません(claudecode は SourceVault に依存しません)。申告処理で例外が起きても本来の LLM 呼び出しは妨げられません。ユーザー側で設定する変数はなく、通常は意識する必要がありません。

```mathematica
(* PrivacyLevel を明示して問い合わせる例: この値が web guard の文脈 PL に反映される(1 回で消費) *)
ClaudeQuery["この内容を踏まえて調べて", PrivacyLevel -> 0.75]
```

**サブネット信用トグル**

パレットには `Subnet: 信用する` / `Subnet: Untrusted` と表示されるトグルボタンがあり、既定は「信用しない」です。ローカル LLM プロバイダ(lmstudio・freetoken・llamacpp)は、ノートブックが起動時と異なるサブネットに接続していると判定された場合、たとえ実際には同一サブネット上のサーバーに到達できていてもプライバシーレベルが 0.25 に強制されます。このトグルを明示的に「信用する」に切り替えることで、その場限り制限を緩和できます。

この信用状態は **セッション(ノートブックのランタイム)限りの値であり、ノートブックファイルには保存されません**。これは意図的な設計です。もし「信用する」をノートブックの TaggingRules 等に永続化してしまうと、後から別のネットワーク(同じ IP アドレス帯を割り当てる別の LAN 等)でそのノートブックを開いた瞬間に「信用する」設定が黙って復活し、意図しないデータ露出につながる恐れがあるためです。現在接続しているサブネットの識別情報が変化するたびに再評価されるため、ネットワークを切り替える(例: 自宅と大学で同じノートブックを開く)たびに信用トグルは自動的に「信用しない」へ戻り、カーネル再起動時も常に「信用しない」から始まります。

**LM Studio プロバイダのモデル一覧**

`lmstudio` プロバイダでは、パレットの `M:` ボタンで循環するモデル候補として、静的な既定リストの代わりに LM Studio サーバーへの実問い合わせ結果(実際に利用可能なモデルのカタログ)が優先的に使用されます。`$ClaudeLMStudioPaletteLoadedOnly` により、以下のいずれかを選択できます。

- `True`(デフォルト): LM Studio に現在ロード済みのモデルのみを候補とします。すぐに応答可能なモデルだけを一覧したい場合に適しています。
- `False`: LM Studio が把握している全モデル(未ロードのものを含む)を候補とします。切り替え時に自動ロードされるモデルまで含めて選びたい場合に使用します。

LM Studio サーバーに到達できない環境では、SourceVault のモデルカタログ、さらにそれも取得できない場合は `$iPaletteModelsByProvider` の静的リスト(`{"qwen3.6-27b", "qwen3.5-27b", "qwen3-coder-30b", "gpt-oss-120b"}`)へ自動的にフォールバックするため、LM Studio が起動していなくてもパレット自体は問題なく動作します。

#### ステータス表示

パレット最下部には現在のノートブックにおける機密セル数と機密依存セル数がリアルタイムで表示されます(例: `機密: 0, 依存: 0`)。

#### 言語切り替え

パレットの表示言語は `$Language` 設定に連動します。`$Language` が `"Japanese"` の場合は日本語で表示され、それ以外の場合(英語環境など)は英語に切り替わります。たとえば英語環境では「機密マーク」は "Mark Confidential"、「実行停止」は "Abort" のように表示されます。

### CLI MCP サーバー登録システム

`ClaudeRegisterCLIMCPServer` は、ヘッドレスの claude CLI 実行(`ClaudeQueryBg` / `queryProvider`)に MCP サーバーを組み込むための登録 API です。パレットのサービストグル(`ClaudeRegisterPaletteServiceControl`)が UI 側の登録窓口であるのに対し、こちらは **CLI ヘッドレス実行側**の登録窓口です。claudecode.wl はいずれのパッケージにも依存せず、汎用の登録窓口のみを提供します。

#### 動作の概要

登録された MCP サーバーが稼働中の場合、`ClaudeQueryBg` 等のヘッドレス CLI 実行時に以下が自動的に行われます。

1. `ConfigFn` を呼び出してサーバーの URL と認証ヘッダーを取得します(サーバー停止時は `None` を返すため自動的にスキップ)。
2. `AllowedTools` に列挙されたツールを `--allowedTools mcp__<id>__<tool>` 形式で claude CLI に渡します(`--print` モードの非対話実行では事前許可が必要)。`AllowedTools` にはツール名のリストのほか、引数なしの `Function[]` も指定できます(2026-09-22 追加、詳細は後述)。
3. `PromptDirective` に設定された MCP 優先ポリシーテキストをクエリプロンプトに自動注入します。

#### 登録 API

```mathematica
(* MCP サーバーを登録する *)
ClaudeRegisterCLIMCPServer["my-mcp", <|
  "ConfigFn"       -> Function[
    (* サーバー稼働中のみ Association を返し、停止時は None を返す *)
    If[iServerRunning[],
      <|"Url" -> "http://localhost:8080/mcp",
        "Headers" -> <|"Authorization" -> "Bearer " <> iGetToken[]|>|>,
      None]],
  "AllowedTools"   -> {"search", "read_file", "write_file"},
  "PromptDirective" -> "利用可能な MCP ツールを優先的に使用してください。"
|>]

(* 登録解除 *)
(* ClaudeRegisterCLIMCPServer に同じ id で再登録すると置換される *)
```

#### spec キー一覧

| キー | 説明 |
|---|---|
| `"ConfigFn"` | 引数なし Function。サーバー稼働中は `<\|"Url" -> ..., ("Headers" -> <\|...\|>)\|>` を返し、停止中は `None` を返す。`/health` プローブ等を含むことができる。 |
| `"AllowedTools"` | ツール名のリスト、または引数なしの `Function[]`(2026-09-22 追加)。`--allowedTools mcp__<id>__<tool>` として CLI に渡される。`--print` モードはインタラクティブに承認できないため、使用するツールをすべて列挙すること。`Function[]` を指定した場合は呼び出し結果(リストであることを想定)がそのまま使われ、戻り値がリストでない場合・評価が失敗した場合は空リストとして扱われる。 |
| `"PromptDirective"` | `String` または引数なし Function。サーバー稼働中にクエリプロンプトへ自動注入される MCP 優先ポリシーテキスト。 |

`"AllowedTools"` の `Function[]` 形式は、登録側の外部ツール(例: SourceVault MCP の `SourceVaultMCPRegisterTools`)が実行時にツールを動的に登録・変更する場合に使われます。静的なリストではなく Function を渡しておくことで、毎回の CLI 呼び出し時点で最新のツール一覧が反映されます。

#### レジストリ変数

| 変数 | 説明 |
|---|---|
| `$ClaudeCLIMCPServers` | 登録済み CLI MCP サーバーのレジストリ(`<\|id -> spec\|>` 形式)。外部パッケージ(SourceVault MCP 等)が自身のロード時に登録する。claudecode はパッケージ非依存を保つ。 |

> SourceVault をロードすると、SourceVault MCP サーバーがパレットトグル(`ClaudeRegisterPaletteServiceControl`)と CLI MCP 登録(`ClaudeRegisterCLIMCPServer`)の両方を自動的に行います。これにより、SourceVault MCP はパレットから起動/停止でき、かつ `ClaudeQueryBg` 等のヘッドレス CLI 実行でも MCP ツールが利用できるようになります。

### プライバシー考慮型モデルルーティング

ClaudeCode は機密データを含むタスクに対して、自動的にローカルモデルへルーティングする機能を備えています。

- **`$ClaudePrivateModel`**: ローカル LLM(LM Studio 等)のモデル仕様を設定します
- **`AutoPrivate -> True`**: 機密変数にアクセスするタスクで自動的にローカルモデルを使用します
- **`PrivacySpec`**: アクセスレベルを明示的に制御します
- **3段階フォールバック**: Claude Code CLI → アクセスレベル対応フォールバックモデル → エラーの順で試行します。次のフォールバック候補への切替は、429(レート制限)や過負荷エラーが連続発生する事態を避けるため、指数バックオフ(1秒→2秒→4秒を上限とする遅延)で行われます。
- **サブネット信用トグル**: ローカルプロバイダ(lmstudio・freetoken・llamacpp)は、ノートブックが起動時と異なるサブネットで開かれていると判定されるとプライバシーレベルが 0.25 に強制されます。パレットの「Subnet: 信用する」トグルで一時的に緩和できますが、この状態はノートブックには保存されません(詳細は「操作パレット」の「サブネット信用トグル」を参照)。
- **ローカル LLM エンジンのマシン別排他**: `$ClaudeLocalLLMProvider` / `$ClaudeMachineLocalLLMProvider` により、複数台のマシンで異なるローカル LLM エンジンを併用している環境でも、各マシンが「自機の localhost」に対しては常に指定した 1 つのエンジンだけに接続するよう強制できます(詳細は「操作パレット」の「ローカル LLM エンジンのマシン別排他」を参照)。
- **Web egress guard への文脈申告(2026-10-14)**: プロンプトを LLM へ送る直前に、渡しているデータの PrivacyLevel の最大値(評価セルの PL・`PrivacyLevel` オプション・評価スコープ透かしの最大)を SourceVault の Web egress guard へ申告し、モデルが `web_search` / `get_document` で機密を外へ出すのを関所が判定できるようにします(詳細は「操作パレット」の「Web egress guard への文脈 PrivacyLevel の申告」を参照)。

### LM Studio の直接使用

`$ClaudeModel` に LM Studio のモデル仕様(リスト形式)を設定することで、Claude Code CLI を使わずに LM Studio をメインの推論エンジンとして直接使用できます。これにより、ローカル LLM を用いた Web 検索や MCP ツール連携が可能になります。同様の「$ClaudeModel をローカル OpenAI 互換サーバーのタプルに直接設定する」方式は `freetoken` や `llamacpp`(LAN 内の llama-server、詳細は「操作パレット」の「llamacpp プロバイダ」を参照)でも利用できます。

#### 基本設定例

```mathematica
(* LM Studio をメインモデルとして設定 *)
$ClaudePrivateModel = {"lmstudio", "qwen3.6-27b", "http://127.0.0.1:1234"};
$ClaudeModel = $ClaudePrivateModel;

(* MCP インテグレーションを設定(mcp.json に登録済みの ID を指定) *)
$ClaudeLMStudioIntegrations = {"mcp/exa"};

(* Web 検索を伴う質問を実行 — LM Studio が exa で検索して回答 *)
ClaudeEval["Claude Code について最新の情報を調べてほしい。"]
```

`$ClaudeLMStudioIntegrations` に MCP サーバー ID を指定すると、LM Studio がサーバー側で tool-call ループを自動実行します。フロントエンドをブロックせずに MCP ツール(exa による Web 検索等)を利用できます。MCP 使用時はコンテキスト長として 16000 以上を推奨します。

`ClaudeQuery` / `ClaudeQueryAsync` には `Integrations` オプションもあり、`$ClaudeLMStudioIntegrations`(既定は `Automatic`、SourceVault の順に解決)の代わりにその呼び出しだけ MCP サーバー・plugin リストを明示的に指定できます(lmstudio モデル使用時のみ有効)。

```mathematica
(* この呼び出しだけ MCP サーバーを明示指定する例 *)
ClaudeQueryAsync["最新ニュースを調べて", Integrations -> {"mcp/exa"}]
```

#### $ClaudeLMStudioIntegrations の指定形式

| 形式 | 例 | 説明 |
|---|---|---|
| 文字列リスト | `{"mcp/exa"}` | `mcp.json` に登録済みの MCP サーバー ID を指定 |
| Plugin 形式 | `{<|"type"->"plugin","id"->"mcp/exa",...|>}` | 詳細オプション付きで指定 |
| Ephemeral MCP 形式 | `{<|"type"->"ephemeral_mcp",...|>}` | 一時的な MCP サーバーをインライン定義 |

#### ContextPlan の ToolDefinitions ゲートと \$ClaudeEvalToolIntegrations(2026-08-30)

`ClaudeEval` のコンテキスト予算管理(ContextPlan)は、状況に応じてツール定義自体の送信を止める `Mode -> "None"` のゲートを持っています。これは主に、`mcp/exa` のようなツールスキーマ(実測で約 31,000 トークン)を `ClaudeEval` の通常送信のたびに毎回送信しないようにするためのものです。

このゲートをそのまま適用すると、`mcp/sourcevault` のような軽量な integrations まで一律に締め出されてしまい、パレットの対話セルから MCP が一切使えなくなる不具合が 2026-08-30 に実機で確認されました。この対策として `$ClaudeEvalToolIntegrations`(既定 `{"mcp/sourcevault"}`)が導入され、このゲートが効いている間でも、ここに列挙された integrations だけは LM Studio へ送信されるようになりました。

- `{}` に設定すると従来どおりゲート中は全 integrations を抑止します。
- 個別呼び出しで `Integrations -> {...}` を明示した場合は、このゲートより常に優先されます(従来どおり)。

```mathematica
(* ゲート中でも許可する integrations を追加する *)
ClaudeCode`$ClaudeEvalToolIntegrations = {"mcp/sourcevault", "mcp/exa"}
```

#### 認証設定(Require Authentication)

LM Studio の **Server Settings** で **Require Authentication** を有効にすると、API キーが要求されます。このキーは NBAccess が管理する `SystemCredential` に登録することで、ClaudeCode が自動的に取得して使用します。

**設定手順:**

1. LM Studio を起動し、**Server Settings** を開く
2. **Require Authentication** を **On** に切り替える
3. 表示された API キーをコピーする
4. Mathematica で以下を実行して登録する:

```mathematica
(* LM Studio の API キーを SystemCredential に登録 *)
(* キー名は接続先 URL を含む形式: "lmstudio-<URL>" *)
SystemCredential["lmstudio-http://127.0.0.1:1234"] = "your-lm-studio-api-key";
```

登録後は `ClaudeEval` 等の呼び出し時に API キーが自動取得されます。未登録の場合は認証なしのダミーキー(`"lm-studio"`)にフォールバックするため、Require Authentication が Off の通常利用では登録不要です。

**注意**: キー名に含まれる URL は `$ClaudeModel` の第3要素(カスタム URL)と一致させてください。リモートの LM Studio サーバーを使用する場合はそのサーバーの URL に合わせてキー名を変更してください。`llamacpp` プロバイダは常時認証が必須で、登録方法は `NBAccess`NBStoreLocalLLMAPIKey`(詳細は「llamacpp プロバイダ」を参照)を使う点が LM Studio と異なります。

#### モデル別推奨 temperature(2026-08-16)

LM Studio 経由のリクエストでは、送信するモデルごとにあらかじめ用意された推奨 temperature が自動的に付与されるようになりました。値が数値のときのみリクエスト本文に `"temperature"` キーとして含まれ、`Automatic` / `None` の場合は従来どおり temperature パラメータ自体を送信しません。この推奨値は Claude Code CLI 以外の従来経路(zai / kimi / openai 等の OpenAI 互換経路)でも尊重されます。

#### モデルごとの呼び出し方の違いと Muse Glimmer(2026-12-27)

ローカル LLM は、同じ API でもモデルごとに流儀が違います(推奨のサンプリング値、思考の深さの伝え方、前の往復の思考を履歴に残してよいか)。ClaudeCode はこの違いを「呼び出しプロファイル」の表にまとめ、`ClaudeEval` などが LLM に送る直前に当てます。使う側の操作は変わりません。いま何が送られるかは、次の式で確かめられます。

```mathematica
ClaudeModelCallProfile["muse-glimmer-1.5-30b"]
```

**Muse Glimmer 1.5** では、パレットの Effort が次のように効きます。

| Effort | 思考の強さ | 使いどころ |
|---|---|---|
| Low | 8 | 短い質問、検索してまとめるだけの依頼 |
| Medium(既定) | 32 | ふだんの `ClaudeEval` |
| High | 256 | 込み入ったコード、手順の多い依頼(公式がコードに勧める段。毎秒 7〜8 トークンの PC では 1 回に 5 分以上かかることがあります) |
| Max | 512 | 時間をかけてよい難問 |

このモデルは思考を完全には切れないため、Effort に Off は出ません。

LM Studio 側の設定の目安は次のとおりです。

- **LM Studio は 0.4.32 以降**に更新します(Glimmer の発言の解析が直っています)。
- **コンテキスト長**は 131072 程度まで伸ばせます。このモデルは大半の層が直近 2,048 トークンだけを見るため、伸ばしてもメモリの増え方は小さく済みます。
- **速さは量子化の大きさでほぼ決まります**。1 語を作るたびにモデル全体をメモリから読むためです。30GB の Q6 で毎秒 7〜8 トークンの PC なら、16GB 前後の Q4 でおよそ 2 倍が見込めます(Q4 は未測定。答えの質は少し下がります)。同時に送った依頼はまとめて計算されるので、4 件を並べたときの合計は 1 件のときの約 3 倍でした(Q6 で測定)。Max Concurrent は 4 のままで構いません。
- **K/V キャッシュの量子化はしない**、Flash Attention はオン、Context Checkpoints は既定(32)のままにします。
- サンプリング値と思考の深さは ClaudeCode が送るので、LM Studio の画面で合わせる必要はありません。
- モデル設定の画面に出る「Jinja テンプレートの解析に失敗しました」は、画面側の検査がこのテンプレートの書き方に対応していないだけで、推論には影響しません。

値を変えたいときは、変える項目だけを書きます。

```mathematica
$ClaudeModelCallProfiles["*muse-glimmer*"] = <|"Effort" -> <|"Default" -> "high"|>|>
```

### ChatGPT Codex の直接使用

`$ClaudeModel` を `{"chatgptcodex", Automatic}` に設定することで、Claude Code CLI の代わりに OpenAI の ChatGPT Codex CLI を provider として使用できます。

#### 事前準備

ChatGPT Codex CLI を npm でインストールし、OpenAI アカウントでログインします。

```bash
npm install -g @openai/codex
codex --version
codex login
```

`codex login` で作成される認証情報(`auth.json`)は既定の `CODEX_HOME`(`~/.codex`)に保存されます。ClaudeCode は Codex 実行ごとに一時的な `CODEX_HOME` を作成しますが、この認証情報を自動的に引き継ぐため、一度 `codex login` を実行しておけば ClaudeCode 経由の Codex 実行でも認証が通ります。ログイン情報の写しは実行後に残されません。

#### 基本使用例

```mathematica
(* provider を ChatGPT Codex に切り替え(モデルは CLI 既定) *)
$ClaudeModel = {"chatgptcodex", Automatic}

(* Codex 経由でコード生成 *)
ClaudeEval["1 から 100 までの和を求めてください"]

(* provider を Claude Code に戻す *)
$ClaudeModel = {"claudecode", "claude-opus-5"}
```

Codex provider は Claude CLI と同じ非同期実行経路で動作します。内部的には専用の非同期ブリッジ(`iLaunchCodexExecAsync`)を経由しており、Codex 実行ごとに一時的な作業ディレクトリと`CODEX_HOME` を作成し、`codex exec` をバックグラウンドで起動して `--output-last-message` で指定した出力ファイル(作業ディレクトリ内の `codex_answer_<runId>.txt`)をポーリングするため、実行中にカーネルがブロックされることはありません。起動失敗・タイムアウト時はコールバックに `"Error: ..."` 文字列が渡され、エラーセルが書き出されます。

Claude Code CLI も Codex CLI もサブスクリプション契約に基づく CLI であり、メーター制 API(`anthropic` / `openai` provider)とは課金体系が異なります。claudecode の課金 API ガードは `chatgptcodex` provider を無課金扱いとするため、課金 API を許可しない設定でも Codex 経由のコード生成が利用できます。

#### モデルの選択

ChatGPT Codex のモデル名は SourceVault が一元管理します。具体的な LLM モデル ID をパッケージソースに直書きせず、SourceVault のモデルレジストリから解決する設計です。詳細は「SourceVault 連携」の「ChatGPT Codex モデルレジストリ」を参照してください。

`$ChatgptCodexModel` に具体的なモデル名を設定するか、操作パレットの `M:` ボタンで選択できます。`Automatic` を選ぶと Codex CLI の既定モデルが使われます。

#### 主な設定変数

| 変数 | 既定値 | 説明 |
|---|---|---|
| `$ChatgptCodexExe` | `Automatic` | Codex CLI 実行ファイルのパス。`Automatic` は PATH から解決 |
| `$ChatgptCodexModel` | `Automatic` | Codex のモデル名。`Automatic` は config.toml の model キーを省略し CLI 既定モデルを使用 |
| `$ChatgptWorkingDirectory` | `Automatic` | Codex 実行のベース作業ディレクトリ。`Automatic` は `$TemporaryDirectory` 配下の `claudecode-chatgpt-codex` |
| `$ChatgptCodexApprovalPolicy` | `"never"` | Codex の承認ポリシー。`"never"` は非対話で実行 |

#### Codex の Windows サンドボックス検証(ClaudeCodexSandboxStatus、2026-10-02)

Codex CLI 0.153 以降、Windows では非昇格(non-elevated)のサンドボックス方式が使われます。このうち **AppContainer ベースの `mxc` だけが、許可リスト型の読取制限(サンドボックスの外にあるユーザープロファイル内の機密ファイルを読ませない設定)を守れます**。どの方式で動くかは PC ごとに異なるため、claudecode は Codex を実行する前に、その PC でサンドボックスが期待どおり動くことを確認します。

- **未検証・失敗・変更時は Codex を起動しません**。次のいずれかの場合、Codex は起動されず、ノートブックに理由を示すメッセージが出ます。
  - この PC でまだ検証されていない(`NotVerified`)。
  - 前回の検証で、この PC ではサンドボックスが動かないと判明している(理由付き)。
  - 前回の検証以降に Codex CLI のバージョンまたはサンドボックスのバックエンドが変わった(再検証が必要)。
  - Codex CLI そのものを実行できない(インストールや `codex login` の確認を促すメッセージ)。
- **検証の内容(自己テスト)**: 検証用に最小権限の権限設定(`AgentsWrite`・`WorkspaceEnvRead` などを `DENIED` にしたもの)で Codex を起動し、(1) サンドボックスの外から読めるはずのユーザープロファイル内の実ファイルを読めないこと、(2) サンドボックスの外からは届くネットワークが遮断されていること、を確認します。ネットワーク遮断は、まずサンドボックスの外から到達できることを確かめてから判定されます。自己テストが通った後は、それ以前のサンドボックス起因の失敗は解決済みとして数えません。
- **結果の保存**: 検証結果は PC 名(`$MachineName`)ごとに、Codex CLI のバージョン・サンドボックス方式(`Mode`)・検証時刻などとともに保存されます(状態は ASCII のみで保存され、理由は英語で記録されて表示時に日本語へ変換されます)。成功時は「Codex のサンドボックス(…)が権限設定どおりに動くことを確認しました」、失敗時は「Codex のサンドボックスを確認できませんでした。Codex は使えません」と理由が表示されます。
- **実行結果の記録と健全性 probe**: Codex の実行結果は、(1) SIEM spool への `LLMCall`(Provider `"chatgptcodex"`)と、(2) 作業ベースの小さな台帳(直近 200 件)の両方に残ります。probe は台帳を 7 日窓で読み、サンドボックス起因の失敗が続いていないかを判定します。

```mathematica
(* この PC のサンドボックスの検証状態を確認する *)
ClaudeCodexSandboxStatus[]
(* → 検証済み / 未検証 / 失敗 (理由付き) などの状態 *)
```

Codex を使えない状態になったときは、まず `ClaudeCodexSandboxStatus[]` で状態を確認してください。Codex CLI を更新した後は、再検証が完了するまで Codex は起動しません。

#### Codex 健全性 probe(ClaudeCodexHealthProbe)

`ClaudeCodexHealthProbe[]` は、SourceVault_diagnostics を通じて SystemDoctor に `"Codex"` として登録される、この PC の Codex 向け健全性 probe です。ローカルファイル(Codex の実行結果の台帳、最近の `codex_stderr_*.log`、サンドボックスの検証状態)だけを読み、プロセスは一切起動しません。

- 結果は `Health`(`"OK"` / `"Degraded"` / `"Failing"`)と `ReasonCode` を含む Association です。Codex を使っていない PC では問題なしとして扱われます。
- Codex を使っているのに 7 日窓で成功が無く失敗が続く場合や、サンドボックスが使えない・未検証の場合は、それぞれ `Degraded` / `Failing` になります。サンドボックスの自己テストが通った後は、それ以前のサンドボックス起因の失敗は解決済みとして数えません。
- 結果は 10 分間キャッシュされます。オプション `"WindowDays"`(既定 7)と `"UseCache"`(既定 True)で窓の長さとキャッシュの利用を制御できます。
- probe の本体はメッセージの漏れを検出して印を付け、`CheckedAt`(地方時の ISO 文字列)付きで結果を返します。SystemDoctor の tick から呼ばれても、FrontEnd カーネルへ余計なメッセージを出さないように作られています(2026-10-17〜20 の改訂)。結果が不正な形(`Health` が上の 3 値以外)の場合は採用されません。
- 認証切れなど、サンドボックスの再検証では直らない原因による失敗は、検証後も失敗として残ります。

```mathematica
ClaudeCodexHealthProbe[]
ClaudeCodexHealthProbe["WindowDays" -> 3, "UseCache" -> False]
```

### 多言語対応($Language ベースの言語切り替え)

ClaudeCode は Wolfram Language の `$Language` 変数を参照して、Claude への応答言語指示を自動生成します。

- **`$Language = "Japanese"`** の場合: Claude に対して日本語で応答するよう指示します。
- **`$Language` が `"Japanese"` 以外**(例: `"English"`、その他の言語)の場合: 英語で応答するよう指示します。

この切り替えはプロンプト生成時に自動で行われるため、ユーザーが明示的に設定する必要はありません。Mathematica の言語設定に合わせて適切な応答言語が選択されます。

ドキュメント生成・更新(`ClaudeCreateDocumentation` / `ClaudeUpdateDocumentation`)を外部ワーカーで実行する場合も、FrontEnd の出力言語(`$Language`)がワーカーへ引き渡されます(2026-10-08)。headless の `wolframscript` は `$Language` が既定の英語になってしまうため、これを渡さないと日本語環境でも英語の文言でドキュメントが生成されてしまうことへの対策です。

### ディレクティブ強度制御(DirectiveLevel)とクラウド API のディレクティブオンデマンド取得(2026-09-08)

[claudecode_directives](https://github.com/transreal/claudecode_directives)(ClaudeDirectives)は 2026-09-08 の改訂で、rules/skills の投影モード(Full / Summary / Index / Lazy)とは別に、モデルの世代・能力に応じて**ディレクティブの投影の厳格さそのもの**を切り替える DirectiveLevel という軸を導入しました。投影モードが「どれだけの量を渡すか」を制御するのに対し、DirectiveLevel は「どこまで詳しく渡すか(判断を任せてよいか)」を制御します。

2026-10-01 には、モデル能力テーブル(`$ClaudeModelCapabilities`)に **Sonnet 5.5**(`claude-sonnet-5-5`、Claude 5 世代)が `{"anthropic", "claude-sonnet-5-5"}` と `{"claudecode", "claude-sonnet-5-5"}` の 2 エントリとして追加されました。値は Sonnet 5 のものをコピーしているため、DirectiveLevel の解決結果(能力テーブル経由)も Sonnet 5 と同じになります。

#### DirectiveLevel の3段階

`$ClaudeDirectiveLevels`(既定 `{"Minimal", "Standard", "Full"}`)がこの順序を定義します。

| レベル | 方針 |
|---|---|
| `"Minimal"` | 判断力ベース。安全系ルール(tier: `safety`)は全文投影するが、ガードレール系(tier: `guardrail`)は 1 行索引のみ渡し、本文は必要な時にツール経由で取得させる。手順(`procedure`)・スタイル(`style`)系ルールは渡さない。Claude 5 系のような高性能な生成モデル向け。 |
| `"Standard"` | 安全系 + ガードレール系 + タスクに一致した手順系ルールを投影。 |
| `"Full"` | スタイル系ルールを含めすべてを投影。小型・旧世代・ローカルモデル向け。 |

#### レベルの解決順序

`ClaudeResolveDirectiveLevel[modelSpec]` は以下の優先順で DirectiveLevel を決定し、`<|"Level" -> level, "Source" -> "override"|"resolver"|"capability"|"class"|"default", "Provider" -> ..., "Model" -> ...|>` を返します。`modelSpec` は `{provider, model}`・`{provider, model, url}`・`"provider/model"` 文字列・素のモデル名のいずれでも指定できます。

1. **`$ClaudeDirectiveLevelOverrides`**: `{provider, model}` | provider 単体 | model 単体をキーとする明示上書き Association。最優先。`ClaudeOrchestrator`TurnWiki`` のような適応的チューニング層が `ClaudeSetDirectiveLevelOverride` 経由で書き込む想定です。
2. **`$ClaudeDirectiveLevelResolver`**(既定 `None`): `f[{provider, model}] -> level | None` という関数を設定すると、適応的なレベル決定ロジックを差し込めます。
3. **モデル能力テーブル**(`$ClaudeModelCapabilities` の各エントリが持つ `"DirectiveLevel"` フィールド)。
4. **モデルクラス**(能力テーブルに `"DirectiveLevel"` が無い場合、`"Class"` から導出)。
5. **`$ClaudeDirectiveDefaultLevel`**(既定 `"Standard"`)。

```mathematica
(* 特定モデルの DirectiveLevel を手動で固定する *)
ClaudeDirectives`ClaudeSetDirectiveLevelOverride[{"lmstudio", "qwen3.6-27b"}, "Full"]

(* 上書きを解除する (level に None を渡す) *)
ClaudeDirectives`ClaudeSetDirectiveLevelOverride[{"lmstudio", "qwen3.6-27b"}, None]

(* 現在のターンで実際に使われる DirectiveLevel を claudecode.wl 側から確認する
   (実効モデル仕様を自動解決し、ClaudeResolveDirectiveLevel の結果に
   ToolAccess・ModelSpec・LastPrompt を付加して返す) *)
ClaudeEffectiveDirectiveLevel[]
(* → <|"Level"->"Minimal", "Source"->"capability",
       "ModelSpec"->{"claudecode","claude-opus-5"}, "ToolAccess"->True, ...|> *)
```

#### ルールの tier とレベルポリシー

各 rule の frontmatter の `tier:` キー(`safety` | `guardrail` | `procedure` | `style` | `evolved`)がそのルールの重要度区分を表します。`tier:` が無いルールは `$ClaudeDefaultRuleTier`(既定 `"guardrail"`)として扱われます。`$ClaudeRuleTierPolicy`(Association: level -> `<|tier -> "Full" | "Index" | None|>`)が、各 DirectiveLevel でどの tier をフル投影・索引のみ・完全除外にするかを定義します。`ClaudeDirectiveRuleTier[ruleAssoc]` で個々のルールの tier を取得できます。

`ClaudeApplyDirectiveLevel[rules, level]` はこのポリシーに従ってルール一覧をフィルタし、各ルールに `"Projection"`(`"Full"` | `"Index"`)キーを付与して返す純関数です。この処理は `ClaudeResolveDirectiveBundle` の内部でも自動的に適用されます。

ルールの frontmatter に `models:` / `exclude_models:`(要素は `"provider:model"` | `"provider:*"` | `"*:model"` | `"model"` の形式)を指定すると、特定モデルにのみ適用・除外することもできます。`ClaudeDirectiveRuleAppliesToModelQ[ruleAssoc, modelSpec]` で判定できます。

#### モデル仕様の正規化と診断

`ClaudeNormalizeModelSpec[spec]` は `{provider, model}` タプル・`"provider/model"` 文字列・タプルを文字列化したもの・素のモデル名のいずれからも `{provider | None, model}` を正規化します。DirectiveLevel の解決・上書きキーの生成などで内部的に使われます。

`ClaudeDirectiveBundleDiagnostics[modelSpec, taskHint, opts]` は実際にプロンプトへ投影する前に、解決される DirectiveLevel・投影モード・採用/除外されたルール名(tier 付き)・推定トークン数を確認できます。ディレクティブが期待どおりに絞り込まれているかのデバッグに使用します。

#### クラウド API プロバイダのディレクティブオンデマンド取得(\$ClaudeCloudToolLoop)

openai / zai / kimi のような課金 API 経由のクラウドプロバイダには、SourceVault のデータ系ツール(メール本文・セッションログ・ノートブックセル等、機密性を伴うもの)は意図的に一切公開されません。しかし CLAUDE.md / rules / skills などのディレクティブ本体は設計上 PrivacyLevel 0.0(公開可能)であり、Claude Code CLI・Codex(AGENTS.md)・LM Studio(`mcp/sourcevault` integration)には既に渡っています。DirectiveLevel `"Minimal"` のモデルにガードレール系ルールを「名前だけ」渡す設計と対になる形で、この非対称を埋めるため、2026-09-08 の改訂でクラウド API プロバイダにも同じクライアント側ツールループが、ディレクティブ専用ツールのみに絞ったアローリストで有効になりました。

- **`$ClaudeCloudToolLoop`**(既定 `Automatic`): `Automatic` は SourceVault ロード時のみ有効で、openai には使いません(2026-12-23。OpenAI の Chat Completions が推論モデルへのツール付きの依頼を HTTP 400 で拒否するため。openai はツールなしで送り、ディレクティブは本文をプロンプトに入れます)。`True` で常時有効(openai も)、`False` で常時無効。
- **`$ClaudeCloudToolLoopTools`**(既定 `{"sourcevault_directives", "sourcevault_directive_body"}`、いずれも PrivacyLevel 0.0): クラウドモデルが呼び出せる SourceVault MCP ツール名のアローリストです。このアローリストはツール定義(スキーマ)段階だけでなく実行時(`iExecSourceVaultToolCall`)にも強制されるため、モデルがスキーマ外のツール名を偽って呼び出そうとしても実行されません。SourceVault のデータ系ツールはこの経路には決して含まれません。

```mathematica
(* クラウド API プロバイダのディレクティブオンデマンド取得を無効化する *)
ClaudeCode`$ClaudeCloudToolLoop = False

(* 許可するツールを絞り込む *)
ClaudeCode`$ClaudeCloudToolLoopTools = {"sourcevault_directives"}
```

モデル側への案内は ClaudeDirectives の `"ToolAccess"` プロンプト断片経由で行われます。DirectiveLevel `"Minimal"` のモデルは、ガードレール系ルールをまず名前だけの索引として受け取り、必要と判断した場合のみツール経由で本文を取得する形になります。前述の `ClaudeEffectiveDirectiveLevel[]` の `"ToolAccess"` フィールドで、現在のターンでオンデマンドツールアクセスが有効かどうかを確認できます。

### CLI の API エラー本文の表示(2026-09-24)

Claude Code CLI は、API がエラー(4xx など)を返したとき、ストリーミング JSON の `result` 行の本文(`"result"`)にそのエラー文言を文字列として入れて返します。たとえば、古い CLI(2.1.278 等)で Opus 5.5 のような新しいモデルを指定すると、API は `400 claude_code_version_too_old` を返します。

- 従来は失敗理由の分類(`ReasonClass`)だけが使われ、「TransportTransient」のような分類名しか表示されなかったため、原因(CLI のバージョンが古い)が分かりませんでした。
- 現在は、`result` 行が API エラーであればその文言がそのまま失敗理由として返され、ノートブックに表示されます。新しいモデルを選んで失敗した場合は、まずメッセージ本文を確認し、必要なら Claude Code CLI を更新してください。

#### 同期 CLI 呼び出しの出力形式(JSON、2026-10-23)

同期の CLI 呼び出し(`ClaudeQuery` などが使う `iClaudeQueryRaw` / `iClaudeQueryRawNonBlocking`)は、これまで `--print` のプレーンテキスト出力を使っていたため、トークン使用量(usage)が得られず、LLM 呼び出しログに「LLMLogGap」(記録の欠落)が出ることがありました。

- 2026-10-23 の改訂で、これらの同期経路だけが CLI の出力形式を `json` にして、usage つきの `result` オブジェクトを 1 つ受け取るようになりました。本文はその `result` から取り出され、同時に LLM 呼び出しの記録(emit)にも渡されます。
- `2>&1` で混ざる stderr の行(CLI の警告など)は JSON ではないため読み飛ばされます。
- 出力形式の既定は従来どおり(プレーンテキストの `--print`)です。非同期・ストリーミング経路の挙動は変わりません。
- ユーザーが設定する変数や新しい公開 API はありません。応答として返る文字列は従来と同じ形です。

### 自動実行安全ガード(NBAutoEvalProhibitedPatterns)

`ClaudeEval` の `AutoEvaluate -> True`(デフォルト)では、LLM が生成したコードが自動的に実行されます。安全性を確保するため、`NBAutoEvalProhibitedPatterns` に定義された禁止パターンに該当するコードの自動実行はブロックされます。

禁止パターンに該当するコードが生成された場合、そのコードブロックは Input セルとしてノートブックに書き込まれますが、自動実行はスキップされます。ユーザーがコードの内容を確認した上で、手動で実行するかどうかを判断できます。

この機構により、ファイル削除やシステム操作など、意図しない副作用を持つ可能性のあるコードが自動実行されるリスクを軽減します。内部的には `iAutoEvalProhibitedPatterns` によって禁止パターンの照合が行われます。

### ClaudeRuntime の二重実行防止ガード(2026-09-18)

`$UseClaudeRuntime = True` の ClaudeRuntime 経路では、`iRuntimeDisplayResult` が LLM 応答テキストからコードブロックを再抽出して Input セルに書き込みます。この再抽出処理と、runtime 自身がすでに実行済みのコードとの間に取り違えが起きると、同じ式が二重に自動実行されてしまう不具合がありました。実際に 2026-09-17、`result.nb` で `GitHubCreateRepository` が 2 回実行され、2 回目が `422 name already exists` エラーになる事故が発生しています。副作用のあるコードでは実害が出ますが、冪等な式ではこの二重実行自体に気付けない点が問題でした。

原因は ClaudeRuntime.wl の非同期実行経路統一(2026-05-15)の際、この二重実行を抑止する Phase 32c 由来のガード変数がロード時に `False` へ固定されてしまい、以後ずっとガードが機能せず素通りしていたことでした。2026-09-18 の改訂で根治され、判定材料が「非同期モードかどうか」ではなく「runtime state が保持する実行済みコード集合」に変更されました。

- **`iRuntimeExecutedCodes[st]`**: runtime state から、これまでに実行済みのコードを収集する内部関数です。`ConversationState["Messages"]` 中の `ExecutionResult` が付与されたターンの `ProposedCode`、および `LastProposal["RawCode"]` + `LastExecutionResult`(実行が完了したものの何らかの理由で Messages へ追記されていないターンを拾うための保険)の両方から集約します。
- **`iRuntimeCodeAlreadyExecutedQ[executed, blk]`**: 提案されたコードブロック `blk` が、実行済みコード集合 `executed` に含まれる(完全一致、または `iMergeDependentBlocks` で結合された式の一部として含まれる)かどうかを判定します。比較の前に `iRuntimeNormalizeCodeForCompare`(空白文字の除去)で正規化するため、整形・改行の違いによる誤判定を避けます。
- コードブロックが実行済みと判定された場合、その Input セルはノートブックに書き込まれますが、自動評価はスキップされます。代わりに以下の案内メッセージが表示され、必要であればユーザーが手動で Shift+Enter して実行できます。
  - 日本語: 「ℹ️ runtime が実行済みの式です。Input セルは書かれましたが自動評価はされません(二重実行防止)。必要なら手動で Shift+Enter してください。」
  - 英語: "ℹ️ Already executed by the runtime. Input cells written but not auto-evaluated (double-execution guard). Press Shift+Enter manually if needed."
- 誤判定は常に「自動評価しない」側に倒れるよう設計されています。実行済みと誤って判定されなかった場合はユーザーが手動実行すれば済みますが、逆に未実行のコードを誤って「実行済み」と判定してしまうと本来実行すべきコードがスキップされてしまうため、判定はやや保守的(実行済みコード集合との一致を厳密に確認する)に行われます。

この改善は内部的な信頼性強化であり、新しい公開 API の追加はありません。通常の `ClaudeEvalViaRuntime` 等の利用フローの中で自動的に適用されます。

### 定義の無い関数を呼ぶ提案の扱い(2026-10-01)

ClaudeRuntime が提案したコードの呼び出しが、「定義の無い関数」のまま評価結果として返ってきた場合(例: 読み込まれていないパッケージの関数 `ClaudeUpdatePackage[...]` がそのまま未評価で返る場合)、従来は式が評価エラーなく返ったため成功扱いになっていました。現在は、返り値が呼び出しそのもの(定義の無い関数)であれば成功とは扱われません。

- 同名で定義を持つ記号が別のコンテキストにある場合は、「A defined symbol with the same name exists: …」という手掛かりがメッセージに添えられ、パッケージの読込順や名前空間の修飾漏れに気づきやすくなります。
- `ClaudeUpdatePackage` / `ClaudeCreatePackage` / `ClaudeRestorePackage` など、ClaudePackageManager へ移管された公開関数もこの判定の対象です。

### ClaudeRuntime のノートブック外操作(ClaudeRuntimeDecide / \$ClaudeRuntimeDisplayHook、2026-09-22)

ClaudeRuntime の承認フロー(`AwaitingApproval`)は、これまでノートブックの承認セル上のボタン操作を前提としていました。ResoniteRealtime のワールド内タブレットのように、ノートブックの外側にある UI から同じ操作(承認・拒否・タイムアウト延長・実行中止)をプログラムから行い、runtime の生の実行結果も横取りできるようにする 2 つの API が 2026-09-22 に追加されました。

#### `ClaudeRuntimeDecide[runtimeId, decision]`

`ClaudeRuntimeDecide` は、ノートブックの承認セルのボタンと**まったく同じ処理**(承認/拒否/タイムアウト延長 + 結果セル表示 + Job 終了)をダイアログ無しで行います。対象の Notebook / Tag / JobId は runtime 自身の Metadata から取得されるため、呼び出し側はセルの位置などを一切意識する必要がありません。

```mathematica
(* 承認 *)
ClaudeRuntimeDecide[runtimeId, "Approve"]

(* 拒否 *)
ClaudeRuntimeDecide[runtimeId, "Deny"]

(* タイムアウトを延長して承認する(秒数指定、Infinity も可) *)
ClaudeRuntimeDecide[runtimeId, {"ApproveTimeout", 300}]

(* 実行中の runtime を中止する *)
ClaudeRuntimeDecide[runtimeId, "Cancel"]
```

`decision` に指定できる値と、それぞれが行う処理は以下のとおりです。

| decision | 動作 |
|---|---|
| `"Approve"` | `ClaudeApproveProposal` と同じ処理で提案を承認し、runtime を再開して結果セルを表示、Job を終了する。 |
| `"Deny"` | `ClaudeDenyProposal` と同じ処理で提案を拒否する。拒否通知(日本語:「⛔ ユーザーが式の実行を拒否しました(ワールド内タブレット)。」/ 英語: "⛔ User denied the proposed expression (in-world tablet)."）をノートブックに書き込み、Job を終了する。 |
| `{"ApproveTimeout", seconds \| Infinity}` | `ClaudeApproveProposalWithTimeout` と同じ処理でタイムアウトを延長したうえで承認する。 |
| `"Cancel"` | `ClaudeRuntimeCancel` で実行中の runtime を停止する。中止通知(日本語:「⛔ ユーザーが実行を中止しました(ワールド内タブレット)。」/ 英語: "⛔ User cancelled the run (in-world tablet)."）をノートブックに書き込み、Job を終了する。 |

戻り値は次のいずれかです。

| 戻り値 | 意味 |
|---|---|
| `"Approved"` | 承認処理が完了した |
| `"Denied"` | 拒否処理が完了した |
| `"Cancelled"` | 中止処理が完了した |
| `"NotAwaiting"` | 指定した runtime が `AwaitingApproval` 状態ではなかった |
| `"NotFound"` | 指定した runtimeId の runtime が見つからなかった |

主な想定利用者は ResoniteRealtime のワールド内タブレット(在室 UI 上の承認ボタン)ですが、同じ規約に従う限り任意の外部 UI から呼び出せます。

タブレットからの操作がノートブックへ反映されるときは、次の通知が書かれます(2026-09-23〜)。

- 承認: 「✅ ワールド内タブレットから承認されました。runtime が実行します。」(英語: "✅ Approved from the in-world tablet. The runtime executes it.")。タイムアウト延長付きの承認では「(タイムアウト N 秒)」が付きます(`"✅ Approved from the in-world tablet (timeout Ns)."`)。
- 通知は**ジョブのアンカー直後**(結果セルと同じ場所)に書かれます。従来は現在の選択位置に書かれていたため、別の場所を操作していると通知が見当たらないことがありました。

**処理済みの承認に対するノートブックの承認ボタン(2026-09-23)**

ノートブックの承認ボタン(承認・中止)が、すでにタブレット等で処理済みの承認(承認済み・実行中・完了)に対して押された場合、二重に処理せず、案内だけを表示します。

- 日本語: 「ℹ️ この承認は既に処理されています(runtime status: …)。ワールド内タブレット等で承認済みか、実行が進行中です。結果はこのノートブックに表示されます。」
- 英語: "ℹ️ This approval was already handled (runtime status: …)."

ノートブック側の承認 UI(❓ 通知 / NeedsApproval セル / 承認・中止ボタン)とタブレット側の操作が競合しても、実行が二重に走ることはありません。

#### `$ClaudeRuntimeDisplayHook`

`$ClaudeRuntimeDisplayHook`(既定 `None`)は、runtime がターンの結果を表示する際に、生の結果をノートブック外の UI へ渡すための接合点(seam)です。

```mathematica
(* None (既定): フックなし *)
$ClaudeRuntimeDisplayHook = None

(* Function を設定すると、結果表示のたびに呼び出される *)
$ClaudeRuntimeDisplayHook = Function[info,
  (* info: <|"RuntimeId"->..., "Turn"->..., "Raw"->生の結果, "Privacy"->0-1, "Code"->...|> *)
  If[Head[info["Raw"]] === Graphics3D,
    (* 例: ResoniteRealtime のタブレットが Graphics3D を拾って3D生成に使う *)
    MyExternalUI3DGenerate[info["Raw"]]]]
```

フックに渡される Association は `"RuntimeId"`・`"Turn"`・`"Raw"`(生の実行結果)・`"Privacy"`(0-1 のプライバシーレベル)・`"Code"` を含みます。ResoniteRealtime のタブレットは、このフックで `Graphics3D` を拾って「3D生成」に用いる想定です。フックの呼び出し自体は重い処理を想定しておらず(通常の実行経路の中で同期的に呼ばれるため)、3D モデル生成のような重い処理はフック内から別途非同期にディスパッチしてください。フック内で例外が発生してもエラーは握りつぶされ(`Quiet @ Check[..., Null]`)、通常のノートブックへの結果表示は妨げられません。

#### 大きい結果・図を含む結果の縮退方法の改善(2026-09-22)

ClaudeRuntime が結果セルに書き込む boxes が `$iRuntimeDisplayMaxBoxBytes` を超える場合、従来は `Shallow[raw, {4, 30}]` で内容を刈り込んでいましたが、`Graphics` の中身が `Skeleton` に置き換わることで `GraphicsBox` が壊れ、FrontEnd が「GraphicsBox の書式が不正です」「GraphicsComplexBox は 1 個の引数で呼ばれました」といったエラーとともにピンクの空セルを表示してしまう不具合が実測で確認されました(Resonite タブレットから送られた 60×60 の `ContourPlot` で発生)。

この対策として、`Graphics` / `Graphics3D` / `Image` / `Legended` / `Graph` / `GeoGraphics` / `Image3D` / `Dataset` のいずれかを含む(= 図を含む)結果は、まずラスタライズして画像化してから縮退させるようになりました。

- 96 dpi 固定・幅 1000 px 上限・Byte 型の `Image` に変換してから boxes 化します。画面の DPI 倍率をそのまま使うと、600 pt の図が 1410 px・約 10 MB の RasterBox になり、かえって元の boxes より重くなっていた実測結果(2026-09-22)を踏まえた設定です。
- ラスタライズしても `$iRuntimeDisplayMaxBoxBytes` に収まらない場合、または図を含まない結果の場合は、従来どおり `Shallow` へフォールバックします。ただし `Shallow` の結果に `Skeleton` が残っている(= `GraphicsBox` が壊れる可能性がある)場合はそれを表示せず、代わりに「(型, バイト数, 表示するには大きすぎます)」という注記(斜体・グレー)を表示します。

この改善は内部的な信頼性強化であり、新しい公開 API の追加はありません。通常の `ClaudeEvalViaRuntime` 等の利用フローの中で自動的に適用され、`ClaudeRuntimeDecide` / `$ClaudeRuntimeDisplayHook` 経由でノートブック外から結果を表示する場合にも同じ縮退ロジックが使われます。

### 非同期 LLM 呼び出しの最終結果の記録と通知位置(2026-10-02)

LLMGraph の DAG ジョブやチャンクジョブのような非同期 LLM 呼び出しの最終結果は、次のように扱われます。

- **記録**: 結果は SIEM(失敗の場合は分類コードだけ)と作業ベースの台帳の両方へ記録されます。結果が分からないまま失敗が見えなくなることを防ぎます。
- **通知位置**: 従来は `NBWriteCell` でノートブックの「現在の選択位置」に書いていたため、利用者が別の場所を操作していると結果が思わぬ場所に出たり、行方不明になったりしました。現在は、通知はジョブのアンカー直後(結果セルと同じ場所)に書かれます。進行表示と失敗行の位置が揃うため、ノードの失敗行しか見えないといった状況が避けられます。

これらは内部的な信頼性強化であり、新しい公開 API の追加はありません。

### ClaudeQueryAsync の画像付き問い合わせと失敗通知(2026-10-20)

`ClaudeQueryAsync` は、カーネルをブロックしない非同期の LLM 問い合わせです。2026-10-20 の改訂で、画像つきの問い合わせと、失敗時の callback 通知が追加されました。

#### 画像つきの非同期問い合わせ

`ClaudeQuery` / `ClaudeQueryBg` と同じく、プロンプトに `{文字列, Image[…], File[path], …}` 形式のリストを渡せます。リストの問い合わせは、本文と画像を正規化したうえで各経路へ渡されます。

```mathematica
img = Import[FileNameJoin[{Quiet @ Check[NotebookDirectory[], $packageDirectory], "screenshot.png"}]];

(* nb と callback を渡す形式 *)
ClaudeQueryAsync[{"この画像を説明してください", img},
  Function[text, Print[text]], EvaluationNotebook[]]
```

- メディアを含む問い合わせの経路は provider によって異なります。`claudecode` は CLI 経由(画像は一時 PNG に保存して参照)、`chatgptcodex` は画像ファイルを `--add-dir` で Codex に読ませ、課金 API が許可されているときは画像つきで API へ送ります。`lmstudio` / `freetoken` / `llamacpp` は OpenAI 互換のマルチモーダル形式で送信します(`llamacpp` / `freetoken` では送信前に画像入力可否が確認されます)。
- 画像を含まないリスト(文字列のみ)は、従来どおりテキストとして結合されて送られます。

#### 失敗時の callback 通知(`"CallbackOnFailure"`)

従来は、見えているノートブックで CLI のタイムアウト・空応答・利用上限・Fallback 全滅などが起きても、赤字のエラー表示が出るだけで、`ClaudeQueryAsync` の呼び出し元の callback は呼ばれませんでした。callback の中で状態を戻す呼び出し元(例: PresentationListener の `llmBusy`)は、失敗後も「処理中」のまま固まってしまう問題がありました。

- `"CallbackOnFailure" -> True`(見えるノートブックでの既定): 失敗しても、callback を **1 回だけ** `"Error: …"` で呼びます。赤字のエラー表示は従来どおり出ますが、結果の自動セル化は行いません。メッセージが `"Error"` で始まらない場合は前置されるため、呼び出し側は `"Error"` 始まりで失敗を判定できます。
- `"CallbackOnFailure" -> False`: 従来どおり、赤字のエラー表示だけです。
- 隠しノートでは、失敗は従来どおり呼び出し元へ通知されます。この通知はジョブを閉じる前に行われます(ジョブの失敗が `NBAbortJob` 経由ではなく、callback へも知らせる内部処理に切り替わりました)。
- 応答(または Fallback 経路の失敗)がすでに届いている場合は、二重通知を避けるため失敗通知は行われません。

```mathematica
(* 失敗時も callback を呼んで呼び出し元の状態を戻す *)
ClaudeQueryAsync["要約してください",
  Function[r, If[StringStartsQ[r, "Error"], 状態リセット[], 結果表示[r]]],
  EvaluationNotebook[],
  "CallbackOnFailure" -> True]
```

### 応答本文の数式・太字・コード表示(2026-10-20)

LLM の応答テキストをノートブックに表示するとき、**太字**・`コード`・TeX 数式が次のように組まれます。表示方法を `Parse` から `Typeset` に切り替えたときに劣っていた点を揃える改訂です。

- **太字と等幅**: `**太字**` は太字に、`` `コード` `` は等幅フォントにして組まれます。対にならない `**` や `__` はそのまま残ります(文字の途中にある `__` や 1 文字の変数は斜体化されないように注意されています)。数式セルをまたぐ太字は、文字列部分だけが太字になります(数式セルはそのままです)。
- **TeX 数式**: `$…$` や `\[…\]`、`\begin{…}…\end{…}` 環境が、トークン分割から構文木、ボックス式への変換を経て数式セルに変換されます。
  - ギリシャ文字(`\alpha`, `\beta`, …)や記号(`\approx`, `\sim`, `\equiv`, `\propto`, `\oplus`, `\otimes`, `\aleph`, `\hbar` など)は対応する Unicode 文字になります。
  - `\sin`, `\arcsin`, `\lim` などの演算子名、上付き・下付き、分数 `\frac`、根号は対応するボックスに変換されます。
  - 行列・場合分け環境(`pmatrix`, `bmatrix`, `Bmatrix`, `cases`, `dcases`, `array` など)は `&` で列、`\\` で行を分けた `GridBox` になります(`array` の列指定 `{cc}` は読み飛ばされ、入れ子の環境は各セルの中でまた環境として組まれます)。`aligned`, `align`, `split`, `gathered` などの整列環境も扱われます。
  - 大きさ指定(`\Bigr`, `\middle`, `\displaystyle` など)の命令は読み飛ばされます。
- **変換の経路**: 内部の `$iTeXMathMethod`(`"Typeset"` またはパーサー)に応じて、`iTeXEquationToBoxes` または `iTeXTypesetBoxes` が使われます。変換に失敗したときの表示は、従来のようにそのまま斜体の `$tex$` として出すのではなく、元の本文セルに戻される経路に変更されました。

```mathematica
(* markdown → セル式の変換自体は公開関数 MarkdownToCells でも使える *)
MarkdownToCells["# 見出し\n\n**太字** と `code` と $x^2 + y^2 = r^2$"]
```

`MarkdownToCells[md]` は、markdown 文字列を、見出し・箇条書き/番号付きリスト・コードフェンス・GFM のパイプ表・画像・mermaid 図などのセル式のリストに変換します。

この改善は表示の品質向上であり、利用者が設定する変数や新しい公開 API はありません。

### アクセス可能ディレクトリ制御

`$ClaudeAccessibleDirs` により、Claude Code がアクセスできるディレクトリを制御できます。NotebookDirectory が安全なデフォルトディレクトリ(`$packageDirectory` や `$ClaudeWorkingDirectory` 配下)でない場合、初回使用時にダイアログで許可を求めます。許可設定はノートブックの TaggingRules に永続化されます。

### パッケージ更新の排他ロック

同一パッケージに対する `ClaudeUpdatePackage` の並列実行を防ぐ排他ロック機構が組み込まれています。更新開始時にロックが取得され、完了時に自動解放されます。異なるパッケージへの同時更新は並列実行可能です。

ドキュメント更新チェーン(`ClaudeUpdateDocumentation` / `ClaudeCreateDocumentation`)にも専用の多重起動防止ガードが実装されています。非同期コールバック連鎖で進行するドキュメント更新は複数の連鎖が同じ docs/ と履歴を同時更新するとデータ破損が生じるため、タイムスタンプ方式のガードで保護されています。チェーンが異常終了してガードが解放されなかった場合も、`$ClaudeDocUpdateStaleSeconds`(デフォルト 1800 秒)を超えると自動的に解放され自己復旧します。

```mathematica
(* stale 上限を変更する例(デフォルト: 1800 秒) *)
$ClaudeDocUpdateStaleSeconds = 3600  (* 1 時間に延長 *)
```

さらに 2026-07-09 の改訂では、品質ゲート失敗時のリトライ・スキップ経路で更新チェーンが分岐(fork)してしまう不具合への対策として、ステップ単位の一意なシリアルトークンによるガードが追加されました。共有ポーリングタスクの再発火や派生クエリの二重起動により同一ステップのコールバックが複数回実行されようとした場合でも、最初のコールバックのみが有効化され、以降の重複実行は無視されます。これによりチェーンが枝分かれして同じファイルの更新が競合するリスクが防止されます。英語版 `docs/en/` の追従チェーン(後述)にも、パッケージごとの有効 step トークンによる同様のガードが適用されており、古いチェーンのコールバックが後から到着しても無視されます。

### ドキュメント更新対象ファイルの指定(TargetFiles)

`ClaudeUpdateDocumentation` の `TargetFiles` オプション(デフォルト `Automatic`)により、更新対象のドキュメントファイルを明示的に絞り込むことができます。`Automatic` の場合は差分検出により自動判定されますが、`TargetFiles -> {...}` で明示指定すると、指定したファイルのみが更新対象になります。

```mathematica
(* api.md のみを更新 *)
ClaudeUpdateDocumentation["MyPackage", TargetFiles -> {"api.md"}]

(* 拡張子なしでも自動的に .md が付与される *)
ClaudeUpdateDocumentation["MyPackage", TargetFiles -> {"user_manual"}]

(* examples/ 配下の特定ファイルのみを更新 *)
ClaudeUpdateDocumentation["MyPackage", TargetFiles -> {"examples/my_demo.md"}]

(* examples/ 配下の全ファイルをまとめて更新 *)
ClaudeUpdateDocumentation["MyPackage", TargetFiles -> {"examples/*"}]
```

#### 許可されるファイル名と正規化

`TargetFiles` に指定できるのは以下のいずれかです。不正なファイル名を含む場合は `ClaudeUpdateDocumentation::badtarget` メッセージとともに `$Failed` が返ります。

| 指定形式 | 正規化後 | 説明 |
|---|---|---|
| `"api"` / `"README"` / `"setup"` / `"user_manual"` / `"example"` | 各 `.md` が自動付与される | 拡張子省略形。ベース名指定のみで対応するトップレベル doc を指す |
| `"api.md"` / `"README.md"` / `"setup.md"` / `"user_manual.md"` | そのまま | トップレベルドキュメントファイル名 |
| `"api_<aux>.md"` / `"api_<aux>"` | 補助 API ドキュメント名として許可 | パッケージの補助 API ドキュメント |
| `"example"` / `"example.md"` | `"examples/example.md"` | canonical な examples フォルダ内のファイルに正規化 |
| `"examples/<name>.md"` | そのまま | examples フォルダ内の特定ファイルを個別指定 |
| `"examples"` / `"examples/"` / `"examples/*"` / `"examples/*.md"` | `"examples/*"` | examples フォルダ内の全 `.md` を対象とする一括マーカー |

#### マーカー展開の詳細

- **`"api.md"` マーカー**: `TargetFiles` に `"api.md"` が含まれる場合、パッケージの補助 API ドキュメント(`api_<aux>.md`)のうち、対応するソースコードが `api.md` 本体より新しい(コンテンツハッシュが未記録、または記録済みハッシュと不一致な)ものが自動的に追加対象へ加えられます。ソースに変更が無い補助 API ドキュメントは対象に含まれません。差分検出の結果、対象になる補助 API と対象から外れる(ハッシュ一致でスキップされる)補助 API の両方が進捗表示に明示されるため、「api.md を指定したのに特定の補助 API ドキュメントだけ更新されない」状態が意図的なスキップなのか見落としなのかを判別できます。
- **`"examples/*"` マーカー**: `TargetFiles` に `"examples/*"` が含まれる場合、`docsDir/examples` フォルダ内に実在する `*.md` 全件が個別のターゲットファイルへ展開されます。フォルダが存在しない場合は展開結果は空になります。

#### examples/*.md の自動更新対象からの除外(2026-07-09〜)

`TargetFiles -> Automatic`(差分検出による自動判定)を使用する通常のドキュメント更新では、`docs/examples/` 配下の `*.md`(使用例ドキュメント)は**自動更新の対象から除外**されるようになりました。examples ドキュメントは手作業で作成した内容が中心であり、ソース差分のたびに毎回再生成してしまうと、使用例を多数作成しているパッケージほど更新が終わらなくなる問題があったためです。

除外された場合、ノートブックには件数を示す情報メッセージ(`ℹ examples/*.md (N 件) は自動更新から除外。更新するには TargetFiles で明示指定(個別 "examples/<name>.md" または一括 "examples/*")。`)が表示されます。examples ドキュメントを更新したい場合は、上記のとおり `TargetFiles` で個別または一括のマーカーを明示的に指定してください。

なお、`docsDir/docs/` のようにネストして作成されてしまった重複ドキュメント(Dropbox 同期事故等で発生)についても、従来どおり自動検出されて更新対象から除外され、削除を推奨する警告が表示されます。

### API リファレンスの書き込みゲート(api.md / api_*.md、2026-10-31)

`api.md` および補助 API ドキュメント `api_<aux>.md` は、公開シンボルを 1 項目ずつ並べた参照ドキュメントです。この種のドキュメントは更新時に LLM が「変更点だけ」を返したり、出力上限で途中切れした応答を返したりしても、構造が保たれたまま書き込まれてしまうと、既存の項目が丸ごと失われる危険があります。実際に 2026-10-31、出力上限で途中切れし、末尾に LLM の地の文(`... action is needed ...`)が付いた 78 KB の応答が成功扱いで書き込まれ、43 項目が消える事故が起きました。この対策として、ドキュメント更新の共通書き込み口(`iSafeWriteDoc`)で、**API doc に限り**次の検査が追加されました。

全経路(逐次・並列・外部ワーカー docext・`ClaudeCreateDocumentation`・`ClaudeUpdatePackage` 後の api.md 自動更新)が同じ書き込み口を通るため、どの経路で更新しても同じゲートが働きます。既存の 40% サイズゲートなどをすべて通過した応答に対して、さらに次の 3 項目が検査されます。

| 検査 | 内容 |
|---|---|
| (1) 項目の消失 | 旧版の見出し(コードフェンス外の `##`〜`####`)の先頭シンボルのうち、**対応するソースに `::usage` があるもの**が、新しい本文にすべて残っていること。対応するソースは `api.md` なら `<pkg>.wl`、`api_<aux>.md` なら `<pkg>_<aux>.wl` です。 |
| (2) 本文の縮小 | 本文が旧版より `$iDocApiShrinkLimit` を超えて縮んでいないこと。ソースから `::usage` が消え、見出しからも消えた(= 正当に削除された)シンボルの節は、旧版の長さから差し引いて比べます。 |
| (3) 末尾の地の文 | 本文末尾(コードフェンス外の最後の `$iDocApiTailLines` 行)に LLM の地の文がないこと。API doc の末尾は項目の説明行なので、「以上です」「更新が完了しました」「変更は不要です」「ご確認ください」「ドキュメントは既に最新です」といった文言が出たら、会話の続きや途中切れの印とみなします。 |

- 旧版が存在しない場合(新規作成)は、(3) だけが検査されます。
- ソースから `::usage` を読めない場合、(1) の削除の正当性を確かめられません。
- 不合格の場合、ファイルは書き込まれず旧版がそのまま残ります。理由は `" / "` 区切りで表示されます(例: `✗ api.md の自動更新に失敗 (無効な応答/タイトル不整合/サイズ退行): …`)。
- 不合格になった場合は、`api_<aux>.md` に分割するか、変更点を手で追記してください(メッセージにもその旨が案内されます)。

#### 大きすぎる API doc は LLM に投げない

1 回の応答で出し切れない大きさの既存 API doc は、LLM に更新を依頼しても、出力上限で途中切れした本文と継続ターンの地の文が返るだけで、長時間待った末に上のゲートで拒否されます。そこで、該当する API doc は **LLM に投げずにスキップし、旧ファイルをそのまま残します**。

- スキップは、逐次・並列・外部ワーカー・`ClaudeCreateDocumentation`・api.md の自動更新のすべての経路で共通です。
- スキップ時は `⛔ [idx/n] … 大きすぎ…` のメッセージが出て、分割または手動追記が案内されます。
- 判断の根拠となった実測(2026-10-31): 114 KB の claudecode の `api.md` は 1 応答で再生成できましたが、141 KB の同ファイルは出力上限で途中切れしました。

```mathematica
(* 大きな api.md は自動更新されないことがあります。その場合は補助ドキュメントに分割してから更新します *)
ClaudeUpdateDocumentation["MyPackage", TargetFiles -> {"api.md"}]
```

### 分離検査の実行記録と実行管理(2026-11-01)

`ClaudeCheckSeparation` / `ClaudeFixSeparation` は、パッケージのソースが NBAccess 分離原則(セル・フロントエンドへの直接アクセス、API キー、プライバシーレベル、アクセスレベルなど)に違反していないかを検査・修正します。検査・修正は LLM や外部ワーカーを使って長時間かかることがあり、途中で中止・ワーカー死亡・放置されても記録が残らないため、状況が分からなくなる問題がありました。2026-11-01 の改訂で、すべての実行に**実行記録**が付き、一覧で状況を確認・管理できるようになりました。

```mathematica
(* 従来どおりの呼び方 *)
ClaudeCheckSeparation["MyPackage"]
ClaudeFixSeparation["MyPackage"]
```

#### 実行記録

- 公開関数は薄い包み(`iSepRunLogged`)になり、本体は検査が `iClaudeCheckSeparationCore`、修正が `iClaudeFixSeparationCore` に分かれました。包みは**開始を記録して本体を評価し、完了・失敗・Abort・Throw のいずれの場合も終了を記録**してからそれを呼び出し元へ伝えます。
- 対象をダイアログで選ばせる形のときの失敗は、ダイアログで知らせます。それ以外の失敗は戻り値で返されます(従来の `Print` によるエラー表示は廃止されました)。
- 実行記録の一覧は、列が「開始」「種類」「対象」「実行」「状態」「結果」「所要」と操作ボタンです。列幅は固定です(自動だと日時や対象名が折り返し、右端のボタンが欠けたため。2026-11-01 に FrontEnd で確認)。末尾に空の列があるのは、ボタンが 1 つだけの行でそのボタンがセル幅いっぱいに伸びないようにするためです。
- 一覧から対象を(必要なら)選んで検査・修正を開始できます。実行席が無いときは、「このカーネルで実行しますか(終わるまでカーネルが塞がります)」と尋ねます。席が無くても、自動選択の検査だけはこのカーネルで続けられます。
- **外部実行は終わっても自動では描き直されません**。[更新] を押して最新の状態を表示してください。
- 別のカーネルのノートブックで実行中のものは止められません(そのノートブックで評価を中断してください)。

#### 状態の種類

| 状態 | 表示 | 意味 |
|---|---|---|
| `Aborted` | 中断 | 評価が Abort された |
| `Cancelled` | 中止 | 利用者が中止した |
| `Delegated` | 委譲 | 外部ワーカーへ委譲した |
| `NotStarted` | 未開始 | 開始前に止まった |
| `Abandoned` | 途切れ | 終了記録が無いまま実行プロセスが消えていた(実行プロセスが消えていました) |

終了記録の無い実行は、中止・ワーカー死亡・放置のいずれでも閉じられます(途中経過のバックアップは引き継がれます)。**外部実行は上限 + 5 分、前面実行は 6 時間を過ぎたら、照会せずに `Abandoned`** とされます。

#### 古い記録の掃除

古い実行記録は 1 時間に 1 回掃除されます。**終了記録のあるものだけ**が消され、実行中のものは消えません。

#### 修正の元に戻す

`ClaudeFixSeparation` の修正は、実行記録からバックアップに戻せます(「実行記録の [元に戻す] でバックアップに戻せます」)。

- 元に戻す前に、修正のあとでファイルが変更されていないか確認されます。変更されていると「修正のあとでファイルが変更されています: …。それでも戻すには `"Force" -> True`」と表示され、`"Force" -> True` を指定したときだけ戻します。
- 読み込み済みのパッケージには、読み込み直すまで修正が反映されません。
- 修正前後のソースは `NBAccess`NBAuditPackageSourceText` で検査され、修正で違反が減ったかを確認します。
- 検出一覧は、ソースファイルを読み直した今の検出として開かれます。

#### 修正を書く前の検査

修正結果は、書き込み前に次の検査を通ります。通らなければ書き込まれません。

- 元と同じ内容(変更なし)ではないこと。
- 応答が途中で切れていないこと(`EndPackage` の有無など)。
- 構文が壊れていないこと(括弧などの数が元より増えていれば、構文の壊れた応答とみなして書かない)。
- 書き込みは一時ファイルに書いてから置き換えるため、書き込み途中で止められてもファイルが半端な状態になりません。

#### SystemDoctor 向けの健全性判定

実行記録は健全性の判定にも使われます。

- 24 時間以内に失敗した分離検査・修正の実行があれば `"Degraded"` / `"SeparationRunFailed"`(`N 件あります` のメッセージ付き)。
- 24 時間以内に、終了記録が無いまま実行プロセスが消えたもの(`Abandoned`)があれば `"Degraded"` / `"SeparationRunAbandoned"`。
- どちらも無ければ `"OK"`。

#### フロントエンドとやり取りする処理の包み

ダイアログやウインドウを開くなど、フロントエンドとやり取りする処理は、「FE 保持」のカウンタで包まれます。Abort でもカウンタは解除されます。SourceVault の SystemDoctor パレットなど、**他パッケージのパレットのボタン処理も同じ数で包まれる**ため、これらのボタンの処理中は FE 応答性 probe が見送られます(詳細は「高度な非同期処理システム」の「FrontEnd を他処理が占有している間の probe 見送り」を参照)。

### 英語版ドキュメントの生成と追従(EnglishDocs、2026-10-08)

`ClaudeCreateDocumentation` / `ClaudeUpdateDocumentation` は、通常の日本語(`$Language`)ドキュメントに加えて、**英語版ドキュメントを `docs/en/` に生成し、日本語版の更新に追従させる**ことができます。英語版はソースコードから別途生成するのではなく、**完成した日本語ドキュメントを英訳**して作られます。そのため日本語版と英語版の内容は常に対応します。

```mathematica
(* 英語版 docs/en/ も作る (日本語 doc に加えて) *)
ClaudeCreateDocumentation["MyPackage", "EnglishDocs" -> True]

(* 更新時にも英語版を追従させる *)
ClaudeUpdateDocumentation["MyPackage", "EnglishDocs" -> True]

(* 英語版をやめる (既存の docs/en/ は history へ退避して削除される) *)
ClaudeUpdateDocumentation["MyPackage", "EnglishDocs" -> False]

(* 著作権者を指定して英語版つきで作成 *)
ClaudeCreateDocumentation["pkg", "EnglishDocs" -> True, "LicenseHolder" -> "Taro Yamada"]
```

#### "EnglishDocs" オプション

| 値 | 動作 |
|---|---|
| `Automatic`(既定) | `doc_options.json` の `"EnglishDocs"` の記録を踏襲します。記述が無ければ `$Language` の日本語版のみを生成します。 |
| `True` | 日本語 doc を書き換えるたびに、対応する `docs/en/` の英語版を英訳で追従させます。指定した値は `doc_options.json` に記録され、以後の更新でも引き継がれます。 |
| `False` | 英語版を作りません。既存の `docs/en/` がある場合は history へ退避してから削除します。 |

指定は `ClaudeCreateDocumentation` / `ClaudeUpdateDocumentation` のエントリで 1 度だけ行えば、`doc_options.json` に永続化されて次回以降も有効になります。

#### 英訳の仕組み

- **1 件ずつ逐次翻訳**: 英語版は、日本語 doc を 1 ファイルずつ順番に LLM へ渡して英訳します(並列には投げません)。翻訳に使うモデルは `$ClaudeDocModel` で、進捗表示にはモデル名と文字数が出ます。
- **日本語側を書き換えたものだけ追従**: 日本語版の現在の内容ハッシュが、英語版の記録(基準)と食い違うファイルだけが翻訳対象です。基準が一度も記録されていないものは追従不要とみなされます。日本語 doc を更新しなかった場合、`docs/en/` は再生成の対象外のままであり、古い英語版が放置されることはありません。
- **構造ゲート**: 英訳の結果は、書き込み前に構造を検査されます。見出し構成(柵 ```` ``` ```` / `~~~` の外にある ATX 見出しのレベル列)と、開き柵の数が日本語版と一致しなければ書き込まれません。あわせてサイズの退行・切り詰め・タイトルの欠落も検査されます。
- **品質失敗は 1 回だけ再試行**: ゲートを通らなかったときは 1 回だけ再翻訳します。それでも通らなければそのファイルをスキップし、基準は更新しないため次回の更新で再試行されます。
- **API エラー・制限・認証切れ・ワーカー死亡のとき**: 残りの翻訳を打ち切ります。未更新分は次回のドキュメント更新で再試行されると案内されます。
- **品質ゲート失敗だけのとき**: 日本語 doc の品質ゲートに失敗しても(API エラーや制限ではない場合)、すでに書き換え済みの日本語 doc の英語版は追従します。

#### 日英切替行

日本語版・英語版のいずれにも、先頭付近に相互リンクの**切替行**が自動的に付きます。

- 日本語版: `**日本語** | [English](../en/…)` 形式のリンク(英語版の相対パスへ)
- 英語版: `[日本語](../…) | **English**` 形式のリンク(日本語版の相対パスへ)

切替行は `docs/` の階層(例: `examples/`)に応じて相対パスの `../` の数が自動調整されます。自分で書く必要はなく、書かれていても自動付与と重複しません。

- 英語版ができたときに、日本語側にも切替行を付けます(無ければ)。
- 内容ハッシュは**切替行(と直後の空行)を除き、連続空行を 1 行に詰めた形**で計ります。切替行の有無や空行の差で「日本語 doc が更新された」と誤判定されることはありません。
- LLM の応答クリーニング(前置きの除去)で、`api.md` 冒頭の切替行が前置きと誤認されて削られないよう、削る前に退避して書き戻しの際に復元されます。
- 英語版を削除する(`"EnglishDocs" -> False`)ときは、日本語側の切替行も自動的に外されます。

#### ライセンス文・著作権者の固定

英語版の翻訳では、**ライセンス文の本文を LLM に訳させず、固定の正準文を使います**。翻訳の指示でも「謝辞(`## 謝辞` → `## Acknowledgments`)は英訳、ライセンス(`## ライセンス` → `## License`)の節は正準文」と区別されます。

| オプション | 説明 |
|---|---|
| `"LicenseHolder"` | 著作権者の名義(例: CellularAutomata の `"Takahiro Hatsuda and Katsunobu Imai"`)。未指定なら `doc_options.json` の記録、それも無ければ `$GitHubLicenseHolder` を使います。 |
| `License` | 既存のオプション。未指定で `doc_options.json` にも `License` が無ければ、**既存 README のライセンス文を保全**します。それも無ければ `$GitHubLicenseHolder` の MIT License の正準文が使われます。 |

従来は LLM が README のライセンス節をその都度書き換えてしまうことがありましたが、現在は上記の規則で正準文に固定されるため、著作権者名や条文が更新のたびに揺れることはありません。

#### doc_options.json の保全

`ClaudeCreateDocumentation` / `ClaudeUpdateDocumentation` に渡したドキュメントオプション(`Demos` / `References` / `Disclaimer` / `Acknowledgments` / `License` の各キーなど)は `doc_options.json` に永続化されます。従来は上の 6 キーだけを書き出していたため、**それ以外のキー**(`EnglishDocs` / `LicenseHolder`、github.wl が書く `Originals` など)が書き出しのたびに消えていました。現在は、ここで扱わない既存のキーはそのまま保持されます。

#### 使い方の目安

- 日本語版だけで十分な場合は何も指定する必要はありません(既定は日本語版のみ)。
- 英語版を作りたいパッケージで一度 `"EnglishDocs" -> True` を指定すれば、以後は通常の `ClaudeUpdateDocumentation["pkg"]` だけで英語版が追従します。
- 英語版の翻訳が途中で止まった場合も、再実行すれば未翻訳・未更新のファイルだけが続行されます。

### ドキュメント更新の外部プロセス実行(\$ClaudeDocUpdateExternal)

`ClaudeUpdateDocumentation` / `ClaudeCreateDocumentation` は 2026-07-10 の改訂により、条件を満たす場合はパイプライン全体(プロンプト構築 → claude CLI 呼び出し → 品質ゲート → ファイル書き込み → 進捗マーカー更新 → バックアップ)を子プロセスの `wolframscript` ワーカーへ退避して実行するようになりました。従来はこれらすべてがメインカーネル内の非同期タスクとして実行されていたため、複数の `ClaudeUpdateDocumentation` を並走させるとメインカーネルが飽和し FrontEnd がフリーズすることがありましたが、外部プロセス化によりメインカーネル側には「ジョブの投入」と「`status.json` を読むだけの軽量な poll tick」しか残らなくなり、この種のフリーズが根本的に解消されます。

```mathematica
(* 外部プロセス実行の有効/無効(デフォルト True) *)
ClaudeCode`$ClaudeDocUpdateExternal = True

(* False にすると従来のカーネル内非同期経路に戻る *)
ClaudeCode`$ClaudeDocUpdateExternal = False
```

#### 動作の概要

- ワーカープロセスは同期的なポンプループ(`Pause` によるポーリング)で claude CLI 呼び出しを最大並列数まで投入します。子プロセス内では `ScheduledTask` 等の非同期スケジューリング機構は一切使用しません(非同期は絶対に子プロセスへ持ち込まない、という原則に基づきます)。
- 進捗マーカー(`.docupdate_progress.json`)とサイクルキーはメインカーネル経路と共有されるため、ワーカーが中断した場合の再実行でも、通常の「サイクル再開(resumption)」機能がそのまま働き、同一サイクル内の更新済みファイルはスキップされます。
- ハートビート付きの claim ファイル(`.docupdate_worker.json`)により、FrontEnd 再起動後に外部ワーカーが生存しているかどうかを検知し、二重ワーカー起動を防止します(claim が一定時間更新されない場合は stale とみなして自動失効)。加えて、メインカーネル自身が把握している進行中ジョブによる二重起動防止も併用され、二重の安全策になっています。
- パイプライン全体には超過時に残りのファイルを失敗として扱い抜ける全体デッドラインが設定されており、ワーカーが応答を返さないまま無期限に居座ることを防ぎます。ワーカーが完了マーカーを残さず終了した場合(Claude Code CLI のライセンス席枯渇などが疑われるケース)も、メインカーネル側は自動的に失敗として扱い次に進みます。
- 2026-09-06(freeze fix 4c)の改訂により、外部ワーカー起動前の席(seat)確認で空きがない場合、従来は即座にカーネル内フォールバックしていましたが、現在は FrontEnd をブロックしない待機ループで席が空くのを待ってから外部プロセスを起動するようになりました(詳細は「高度な非同期処理システム」の「共有ポーリングタスクの生存判定改善と seat 待機」を参照)。子プロセスの spawn 自体に失敗した場合(OS リソース不足など)は、従来どおりカーネル内フォールバックします。
- 外部ワーカーのヘッドレスロードでは、`github.wl`(GitHubREST)が `$packageDirectory` の外部フォルダにある環境でも、そのフォルダを指定して読み込めるようになりました(2026-09-30)。ワーカー内で GitHub 連携(`GitHubFolderCommit` 等)が必要な場合に参照されます。
- 外部ワーカーには、FrontEnd の出力言語(`$Language`)も引き渡されます(2026-10-08)。ワーカー側の `Block[{$Language = lang, ...}]` で日本語/英語の文言が決まるため、日本語環境のドキュメント更新が英語の文言で実行されることはありません。
- 英語版 `docs/en/` の追従(前述「英語版ドキュメントの生成と追従」)も、日本語 doc の更新と同じ外部ワーカーの経路の後段として実行され、逐次翻訳のため子プロセス内でも非同期は使われません。
- API doc(`api.md` / `api_*.md`)の書き込みゲートと「大きすぎる API doc のスキップ」も、外部ワーカー経路を含むすべての経路で共通に働きます(前述「API リファレンスの書き込みゲート」を参照)。

#### 自動フォールバック

外部プロセス実行が不適格な場合は自動的に従来のカーネル内非同期経路にフォールバックします。以下のいずれかに該当すると外部実行はスキップされます。

| 条件 | 説明 |
|---|---|
| `$ClaudeDocUpdateExternal -> False` | 明示的に無効化されている |
| 画像添付あり | マルチモーダル入力は外部ワーカーでは扱えないため従来経路を使用 |
| ドキュメント生成モデルが Claude Code CLI 以外 | `$ClaudeDocModel` / `Model` オプションの解決結果が `{"claudecode", ...}` 以外の provider の場合 |
| `$packageDirectory` に `claudecode.wl` / `NBAccess.wl` が見つからない | ヘッドレスロードに必要な基盤パッケージが揃っていない環境 |
| 子プロセス spawn 失敗 | OS リソース不足等で子プロセス自体の起動に失敗した場合 |

実行席(seat)の枯渇そのものは、2026-09-06(freeze fix 4c)以降はこの表の対象外です。前述のとおり即座のカーネル内フォールバックではなく、席が空くまで非ブロッキングで待機してから外部プロセスを起動する挙動に変更されています。

いずれの場合も、ユーザーが意識することなく品質ゲート・進捗表示・サイクル再開などの挙動は従来どおり保たれます。

### 認証切れ検出とドキュメント更新の投入前ゲート(ClaudeAuthStatus / ClaudeAuthClear、2026-08-28)

Claude Code CLI の OAuth セッションが期限切れになると、`claude` CLI は 401 `authentication_failed` を返すようになります。従来はこれが単に「内部エラー」としてしか表示されず、特にドキュメント一括更新のような多数ファイルの並列投入中にセッションが切れた場合、原因が認証切れであると判別できないまま更新が失敗し続けるという問題がありました(2026-08-28、SourceVault のドキュメント更新中断時に実際に発生)。

この問題に対応するため、認証切れを `ClaudeRateLimitStatus` / `ClaudeRateLimitClear` によるレート制限検出と同格の一級市民として扱う仕組みが追加されました。

#### `ClaudeAuthStatus[]` / `ClaudeAuthClear[]`

- **`ClaudeAuthStatus[]`**: claude CLI の認証(OAuth)状態を返します。認証が切れている場合は Association、問題なければ `None` を返します(`ClaudeRateLimitStatus` と同じ規約)。判定は API を一切呼び出さず、次の 2 系統の情報のみで行われます。
  1. 直近の応答から検出した 401 `authentication_failed` の記録
  2. `~/.claude/.credentials.json` のアクセストークンの有無(資格情報を追跡できない環境向けの保険であり、検出から 30 分で自動失効します)
  記録は、資格情報ファイルが記録時刻より後に更新されていれば「再ログイン済み」とみなして自動的にクリアされます。
- **`ClaudeAuthClear[]`**: 内部に保持された認証エラー記録を手動でクリアします。再ログイン後は自動でクリアされますが、誤検出でガードがかかってしまった場合の手動リセット手段として使用できます。

```mathematica
(* 認証状態を確認する *)
ClaudeAuthStatus[]
(* 認証切れなら Association、問題なければ None *)

(* 誤検出時などに手動でクリア *)
ClaudeAuthClear[]
```

#### ドキュメント更新への統合(投入前ゲート)

`ClaudeUpdateDocumentation` / `ClaudeCreateDocumentation` の並列投入パイプラインは、認証切れをレート制限と同格の「システム的失敗」として扱います。

- CLI 経由(claudecode provider)のドキュメント更新実行時、応答から 401 認証切れを検出すると記録され、(間引き付きで)警告が表示されます。この記録は外部プロセス実行(docext)・カーネル内非同期実行のどちらの経路でも共有されます。
- **投入前ゲート**: 新しいドキュメントを投入する前に認証切れが記録されているかどうかを確認し、切れていれば 1 件も投入せずに中断して再ログインを促します。Claude Code CLI の OAuth 認証切れは全ドキュメントが確実に失敗する状況であるため(レート制限の投入前ガードと同じ設計を踏襲)、無駄な投入を避けます。
- 中断・失敗メッセージには再ログイン案内(ターミナルで `claude` を起動して再ログインするよう促す文言)が自動的に埋め込まれるため、どの機能から呼ばれても認証切れであることが必ず一度は明示されます。

なお、この機能は claudecode provider(Claude Code CLI 経由)のドキュメント更新にのみ適用され、lmstudio / codex 等の他プロバイダは対象外です。英語版の翻訳中に認証切れ・API エラーを検出した場合も、残りの翻訳は打ち切られます。

### パッケージ更新の検証テスト

`ClaudeUpdatePackage` はコードのマージ完了後、LLM が自動生成した検証テストを実行して変更が正しく反映されているかを確認します。

#### 検証テストの仕組み

LLM はコード変更と並行して `===BEGIN_TESTS===` ～ `===END_TESTS===` マーカー間に検証テストコードを生成します。各テストは `(* テスト説明 *)` コメントの直後に Boolean 式が続く形式です。テストコードはコメント区切りでブロック分割されて順次評価されます。

```mathematica
(* 例: LLM が生成する検証テストの形式 *)
===BEGIN_TESTS===
(* showMailsのデフォルト表示数が30になっているか *)
TrueQ[Options[showMails, "MaxCount"] === {"MaxCount" -> 30}]

(* 関数 newFeature が定義されているか *)
MatchQ[Definition[newFeature], _]
===END_TESTS===
```

テスト実行後、結果がノートブックに表示されます。

| 表示 | 意味 |
|---|---|
| `✅ All verification tests passed (N)` | 全 N テストが合格 |
| `⚠️ Verification tests failed (N)` | N テストが失敗(意図した変更が欠落している可能性) |

テストが失敗した場合は `ContinueUpdate[]` で追加修正を依頼することを推奨します。

#### 未変更関数の保全検証

マージ後、LLM が変更を主張していない関数が意図せず変更されていないかを自動チェックします。変更が検出された場合は警告が表示されます(ブロック境界シフトによる可能性を含む)。実際に破損している場合は事前バックアップから復元してください。

### CUDA 拡張サポート

`ClaudeUpdatePackage` の指示内容に CUDA 関連のキーワードが含まれている場合(`CUDA`, `cuda`, `cuda.wl` 等)、自動的に `cuda.wl` 拡張を読み込もうとします。`cuda.wl` が `$packageDirectory` に存在しない場合は警告が表示され、CUDA拡張なしで処理が継続されます。

### 依存関数の自動検出(スマートターゲティング)

`ClaudeUpdatePackage` の `TargetFunctions -> Automatic`(デフォルト)では、更新指示文の内容から更新対象関数を自動推定します。

推定アルゴリズムは以下の 2 フェーズで動作します。

1. **フェーズ 1(本体マッチ)**: 指示文から 4 文字以上の漢字・カタカナ連続列と 5 文字以上の英語キーワードを複合語として抽出し、関数本体にそれらが含まれる関数を検出します。短い関数名(2 文字以下)や汎用すぎる複合語(3 文字以下)による誤マッチは除外されます。
2. **フェーズ 2(bi-gram フォールバック)**: フェーズ 1 で本体マッチが 0 件の場合、usage 文字列への bi-gram マッチにフォールバックします。

検出結果が 40 関数を超える場合(指示文の複合語が汎用すぎる場合)は、全体送信にフォールバックします。

また、検出した対象関数が呼び出す依存ヘルパー関数(3 文字以上の関数名のみ)も自動的に展開してプロンプトに含めます。依存パッケージの `api.md` も自動収集され、パッケージ境界を越えた原因追跡が可能になります。

2026-06-10 の改善により、`Pkg\`X` や `Pkg\`Private\`iX` のような完全修飾名での関数定義も正しく認識・索引化されます。これにより、名前空間付きで定義された関数も対象関数推定の対象に含まれるようになりました。

### セグメント単位の関数マージ(2026-06-10)

`ClaudeUpdatePackage` の応答マージが「セグメント単位」に改善されました。

#### セグメントとは

LLM レスポンス内の「連続した行のかたまり」をセグメントと呼びます。列 0 の構造行(関数定義の開始・終了に相当する行)でセグメント境界が決まります。インデントされた文字列連結行などは構造行とみなされず、セグメントには含まれません。また、どのセグメントにも属さない構造行自体はマージ対象外として保全されます。

#### 旧実装からの改善点

従来の実装では、部分的なレスポンス(LLM のストリーミング途中で受信した断片)に対するマージ・対象関数推定が機能していませんでした。新実装ではセグメント単位で元コードと照合し、変更された関数のみを差し替えます。

#### マージ不一致警告

マージ後、LLM が変更したと主張しているにもかかわらず元コードとセグメントが一致しなかった場合、以下の警告が表示されます。

```
⚠ マージ不一致: 以下の関数はセグメントが元コードと一致せず、置換できませんでした:
  functionName1, functionName2, ...
```

この警告が出た場合、その関数は更新されていません。`ContinueUpdate[]` で追加修正を依頼するか、手動で差分を確認してください。

#### LLM コンテキスト供給の改善(2026-06-10)

`ClaudeUpdatePackage` が LLM に送信するプロンプトに、パッケージ内の全トップレベル定義名の索引が追加されました。これにより:

- **捏造防止**: LLM が存在しない関数名を生成することを防ぎます。索引を見ることで LLM は実際に定義されている関数名を参照できます。
- **完全修飾定義の認識**: `Pkg\`X` や `Pkg\`Private\`iX` のような完全修飾形式の定義も索引に含まれます。

これらの改善は巨大ファイルでのコンテキスト溢れ・コスト増・応答品質低下を防ぐ観点でも最適化されており、索引は簡潔な形式で提供されます。

### 非同期タスクスケジューリング規約の自動注入

`ClaudeUpdatePackage` が LLM に送信するプロンプトには、非同期タスクのスケジューリング規約が自動的に注入されます。これにより、LLM が生成するパッケージコードが正しいパターンに従うよう誘導します。

注入される規約の要点は以下の通りです。

1. **必須**: 非同期タスクのスケジューリングには claudecode / NBAccess の公開 API を使用すること
2. **例外(個別 `ScheduledTask` が許容される場合)**:
   - ノートブックと無関係な純粋計算タスク(数値計算・組み合わせ計算等)
   - `PresentationListener` のように独立した FrontEnd ループを必要とするインタラクティブプログラム
3. **根拠**: 複数の `ScheduledTask` が `WindowStatusArea` を同時更新すると競合が発生し、他タスクが巻き添えで停止するリスクがある

この自動注入により、ユーザーが明示的に規約を指示しなくても、生成コードが共有ポーリングタスクの仕組みと適切に協調するようになります。

### 差分ベースバックアップシステム

バックアップは以下の差分形式で保存され、ストレージ消費を大幅に削減します。

| 拡張子 | 形式 | 説明 |
|---|---|---|
| `.cz` | Compress[全文] | ベースライン(完全な内容) |
| `.cdiff` | Compress[{参照先, SequenceAlignment結果}] | 前回との差分 |
| `.unchanged` | 参照先ディレクトリ名 | 内容変更なし(1ホップ解決保証) |

ベースラインは一定間隔(デフォルト10回ごと)で自動作成され、差分チェーンが長くなりすぎることを防ぎます。

```mathematica
(* 既存の生バックアップを差分形式に変換(容量削減) *)
ClaudeMigrateBackupHistory["MyPackage"]

(* DryRun で削減見積もりだけ確認 *)
ClaudeMigrateBackupHistory["MyPackage", DryRun -> True]

(* 全パッケージに対して一括実行 *)
ClaudeMigrateBackupHistory[]
```

### バックアップ履歴の管理

`ClaudeBackupDataset` は Review / Pull / Delete ボタン付きの Grid でバックアップ履歴を表示します。

```mathematica
(* 指定パッケージのバックアップ履歴を表示 *)
ClaudeBackupDataset["MyPackage"]

(* 全パッケージのバックアップ履歴を表示 *)
ClaudeBackupDataset[]
```

起動時にローカル最新版のスナップショットが SHA-256 ハッシュ付きで自動保存されます。Grid の #0 行(ローカル最新版)の Pull ボタンを押すと、Pull で巻き戻した後でもスナップショットから復元できます。Pull 後にファイルが変更されていた場合は警告が表示されます。

バックアップの安全な削除機能も備えています。差分チェーンの中間ノードを削除する際、後続の `.cdiff` / `.unchanged` が参照先を失わないよう、依存ファイルを自動的にベースライン(`.cz`)に変換します。

### 履歴サイズ診断

```mathematica
(* 現在のセッション履歴のサイズを診断 *)
ClaudeHistorySize[]
(* → <|"Entries" -> 45, "ByteCount" -> 182400, "KiloBytes" -> 178.1, "Status" -> ...| *)
```

200KB 超でコンパクション推奨、500KB 超で危険と判定されます。履歴コンパクションはエントリ数ベースとサイズベースの二重チェックで自動実行されます。サイズベースチェックにより、エントリ数が少なくても巨大な response を持つセッションでのノートブック肥大化を防ぎます。

### 高度な非同期処理システム

ClaudeCode は書き込みキュー方式を採用し、各セル書き込みを個別のサンク(引数なし関数)としてキューに積み、ティック間でカウンタが更新される仕組みで、数十秒ブロックする可能性がある処理を軽量な直接書き込みに変換します。これにより、大量の出力生成時でもユーザーインターフェースの応答性を保ちます。

複数のジョブが同時実行中の場合、すべてのジョブが **共有ポーリングタスク** を利用します。旧実装ではジョブごとに個別の `ScheduledTask` を作成していましたが、現在は `iEnsureSharedPollingTask` によって管理される単一の共有タスクがすべてのジョブのキューを一括処理します。これにより、多数の並列ジョブ実行時のスケジューラーへの負荷を大幅に削減しています。パッケージリロード時には旧タスクが自動的に停止されます。

#### フリーズ対策(2026-07-08〜09、2026-07-29 強化、2026-08-04 追加対策、2026-09-02〜09-06 追加対策、2026-10-03〜10 追加対策)

数十秒単位でメインカーネルをブロックしてしまうフリーズループの再発防止として、以下の二段構えの防御が組み込まれています。

1. **FE 応答性プローブ**: 重い `runInline` 処理を実行する前に、軽量な FrontEnd 往復チェックを行い、FrontEnd が応答可能な状態かどうかを確認します。応答が無い場合(例: ノートブックが `-file` オプションなどヘッドレスに近い状態で起動していて FrontEnd と正しく連携できていない場合)は、重い処理に入る前に異常を検出できます。2026-07-29 の改善では、共有ポーリングタスクの tick handler 自体にも FE 応答性ゲートが追加されました。FE がビジーな状態(例: `CurrentValue` の書き込みが塞がっている)で tick handler が走り続けると相互待ちで永久ハングしてしまうことが判明したためです。このゲートにより、FE 非応答時は tick 処理への進入を抑止します。
2. **handler 個別 TimeConstrained**: 各コールバック handler の処理に個別の `TimeConstrained` を適用し、1 つの handler が hang してもメインカーネル全体を巻き込まないようにします。

これらはいずれも内部的な信頼性強化であり、ユーザーが意識して呼び出す新しい公開 API はありません。通常の `ClaudeEval` / `ClaudeQuery` / `ClaudeUpdateDocumentation` の利用フローの中で自動的に適用されます。フリーズが発生していた間もジョブの実体(子プロセスや出力ファイル)はディスク側で処理が進行しているため、フリーズはあくまで UI 応答性の一時停止であり、実行中のタスクの結果が失われるものではありません。ドキュメント更新については、この対策に加えて 2026-07-10 の外部プロセス化(`$ClaudeDocUpdateExternal`、詳細は「ドキュメント更新の外部プロセス実行」を参照)により、複数の並列更新でメインカーネルが飽和すること自体を防ぐ、より根本的な対策が導入されています。

**Wolfram プロセス一覧取得の既定無効化(2026-08-04)**: seat-exhaustion(Claude Code CLI のライセンス席枯渇)を診断するための残留 `WolframKernel.exe` プロセス一覧取得(`tasklist` コマンドまたは `SystemProcesses` 経由)は、共有ポーリング tick の書き戻し経路から呼ばれ得る内部処理でしたが、実測により共有カーネル環境では `tasklist` 呼び出しと `SystemProcesses` 呼び出しの双方が tick 内で戻ってこないことが確認されました。`RunProcess` / `SystemProcesses` はこの状況で `TimeConstrained` によっても強制的に打ち切ることができず、FrontEnd がブロックされ続けてしまいます。この対策として、プロセス一覧取得は内部フラグ(既定 `False`)により既定で無効化され、共有ポーリング tick からの自動実行は行われなくなりました。残留する `WolframKernel.exe` プロセスを確認したい場合(seat-exhaustion のレポートでどのプロセスを終了すべきか確認したい場合など)は、端末で以下を直接実行してください。

```
tasklist /FI "IMAGENAME eq WolframKernel.exe"
```

一覧取得を明示的に再度有効化したい場合は内部フラグを `True` に設定できますが、上記のブロッキングリスクがあるため、通常は端末での確認を推奨します。この変更は内部的な信頼性強化であり、新しい公開 API の追加はありません。

**共有ポーリングタスクの生存判定改善と seat 待機(2026-09-02〜2026-09-06)**

複数の `ClaudeUpdateDocumentation` 等を同時に実行する運用が増えるにつれ、以下の追加フリーズ要因が実測で確認され、順次対策されました。

- **生存判定から `ScheduledTasks[]` 照会を撤去(2026-09-06、freeze fix 4)**: 共有ポーリングタスクや外部ドキュメント更新ジョブの「生存しているか」の判定に `ScheduledTasks[]` を都度照会する実装が残っていましたが、共有カーネル環境ではこの照会がクラウド照会(実測 ~0.9 秒)としてブロックすることがあり、複数ノートブックで同時に `ClaudeUpdateDocumentation` を実行した際(2026-09-06 の実例では 3 ノートブックで発生)、席待ちキューが積み上がりメインカーネルが長時間ブロックされる不具合につながっていました。この対策として、生存判定はもっぱら claudecode 自身が保持する**追跡リスト**(実行中ジョブの内部台帳。追跡中 = 生存扱い)を正本とする方式に統一され、`ScheduledTasks[]` への問い合わせを伴わなくなりました。追跡リストに載っていない孤児タスクも、次回発火時に新しい(リロード後の)定義を呼び出すため自動的に消滅します。
- **席(seat)枯渇時の待機化(2026-09-06、freeze fix 4c)**: ドキュメント更新の外部プロセス実行(前述「ドキュメント更新の外部プロセス実行」)で Claude Code CLI の実行席が確保できない場合、従来は即座に(品質の劣る)カーネル内フォールバック経路に切り替えていましたが、これを廃止し、席が空くのを FrontEnd をブロックしない待機ループで待ってから外部プロセスを起動するように変更されました。子プロセスの spawn 自体が失敗した場合(OS リソース不足など)は、引き続きカーネル内フォールバックします。

**FrontEnd を他処理が占有している間の probe 見送りとステータス表示の抑止(2026-10-03〜2026-11-01)**

- **外部占有時の probe 見送り(2026-10-10)**: ほかのパッケージ(例: 大きなスライドデッキを開いた状態の「☁」ボタン)が FrontEnd を長時間占有している間は、claudecode が FE 応答性 probe を投げると、その probe 自体が占有処理の完了を待ち合って止まってしまう事象が確認されました(2 回とも freeze log の tick 記録が、登録処理のファイル書き込みの直前で途切れていました)。claudecode は、他パッケージが持つ「FE 保持中」カウンタと自前のカウンタ(`iClaudeHoldFE`)をあわせて確認し、FE が外部に占有されているあいだは probe を投げずに見送ります。自前のパレットボタンの処理中も同様に probe を見送ります。ボタンの処理が終わった次の周回で、ジョブの結果は回収されます(ジョブの実体はディスク側で進むため、結果が失われることはありません)。FrontEnd を持たない headless(`$FrontEnd === Null`)では probe は従来どおり常に真(挙動不変)です。
- **他パッケージのパレットボタンも同じ数で包む(2026-11-01)**: SourceVault の SystemDoctor パレットなど、他パッケージのパレットのボタン処理も同じカウンタで包まれます。これらのボタンの処理中も probe が見送られます。分離検査・修正のダイアログなど、フロントエンドとやり取りする処理もこのカウンタで包まれ、Abort でも解除されます(詳細は「分離検査の実行記録と実行管理」を参照)。
- **ステータス表示の書き込み抑止(2026-10-03)**: ノートブックの状態行(`WindowStatusArea`)はノートブックのオプションであるため、書き込むだけで開いている全ノートが「未保存」扱いになることが実測で確認されました。この対策として、空文字列を書き込む処理は行わず、状態が変わらないときは書かないようにしました。
- **IME 入力位置の保護**: 上記の書き込み抑止などにより、パレット側へ IME の入力位置が移ってしまう問題も防がれます。

これらは内部的な信頼性強化であり、新しい公開 API の追加はありません。

なお、フォールバックモデルへの切替(多段フォールバック)についても、429(レート制限)やサーバー過負荷エラーが短時間に連続した際にモデル切替そのものが負荷を増大させないよう、次候補の起動を指数バックオフ(1秒→2秒→4秒を上限とする遅延)で行うよう改善されています。

#### ClaudeQueryBg のマルチモーダル対応

`ClaudeQueryBg` は FrontEnd 操作・ScheduledTask 生成なしで Claude Code CLI を `RunProcess`(同期呼び出し)経由で実行する関数です。テキスト文字列だけでなく、`Image` オブジェクトや `File[path]` を含むリスト形式の入力を受け付けます。これにより、SocketListen ハンドラや ScheduledTask コールバックなどの非同期コンテキストから、画像付きの問い合わせを安全に実行できます。デフォルト(`Fallback -> False`)では課金 API を使用せず、Claude Code のサブスクリプション範囲内で動作します。

```mathematica
(* テキストのみ(従来どおり) *)
ClaudeQueryBg["こんにちは"]

(* テキスト + 画像のリスト形式 *)
img = Import["C:\\...\\screenshot.png"]
result = ClaudeQueryBg[{"この画像を説明してください", img}]

(* テキスト + PDF ファイル *)
result = ClaudeQueryBg[{"この PDF の要点を教えて", File["C:\\...\\doc.pdf"]},
  Fallback -> True]
```

入力がリストの場合、内部で以下のように振り分けられます。

| 条件 | 使用パス | 説明 |
|---|---|---|
| メディアなし(文字列のみ) | CLI または API(テキスト) | 従来どおりテキストを結合して送信 |
| メディアあり + provider = `claudecode`、`Fallback -> False`(デフォルト) | CLI パス | `iNormalizePrompt` で `Image` を PNG ファイルに保存し、`--image` フラグ経由で CLI に渡す |
| メディアあり + provider = `lmstudio` / `freetoken` / `llamacpp`(OpenAI 互換 chat/completions 系) | OpenAI 互換 chat/completions パス | OpenAI 互換のマルチモーダル形式(`content` 配列、`image_url` ブロック)で直接送信。2026-07-29 に LM Studio で先行対応し、2026-09-05 の改訂で freetoken・llamacpp にも同じ経路が一般化された。2026-07-29 以前は `/api/v1/chat` がテキスト専用のため画像が破棄されていた。 |
| メディアあり + `Fallback -> True`、provider = `anthropic` 等 | Anthropic API マルチモーダルパス | `content` 配列にテキストブロックと画像ブロックを組み立てて API に直接送信 |

CLI パスでは画像ファイルが一時ディレクトリに保存され(最大 1024 px にリサイズ)、Claude Code CLI が `--image` フラグでそれを参照します。API パスでは PNG バイト列を Base64 エンコードした `image` コンテンツブロックを `content` 配列に追加して送信します。LM Studio・freetoken・llamacpp パスでは OpenAI 互換の chat/completions エンドポイントにマルチモーダルリクエストを送信します。llamacpp・freetoken 経由で画像を送信する際は、送信前に画像入力可否(vision)が確認され、非対応と判明している場合は送信せず `"Error: NoVision: ..."` を返します(詳細は「操作パレット」の「llamacpp/freetoken の画像入力可否検出(NoVision 検出)」を参照)。非同期版の `ClaudeQueryAsync` も同じ形式の画像つき入力を受け付けます(詳細は「ClaudeQueryAsync の画像付き問い合わせと失敗通知」を参照)。

#### Anthropic API 通信の Windows エンコーディング対応

Anthropic API 経由のフォールバック通信(`ClaudeQueryBg`)では、Windows 固有の暗黙的エンコーディング変換による日本語文字化けを防ぐため、以下の方針で実装されています。

- **リクエストボディ**: `ExportByteArray["JSON"]` を使用して UTF-8 ByteArray として送信します。`ExportString["JSON"]` を String で `Body` に渡すと Windows 環境で ShiftJIS への暗黙変換が発生するため、これを回避しています。また、非 ASCII 文字はすべて `\uXXXX` 形式の JSON エスケープに変換してから送信します。
- **レスポンス受信**: `URLRead` で `"BodyByteArray"` として受信し、`ImportByteArray["RawJSON"]` で ByteArray のまま直接 JSON パースします。`ByteArrayToString` を経由しないため、Windows の暗黙的エンコーディング変換が入りません。
- **フォールバック**: `ImportByteArray` が失敗した場合は、明示的に UTF-8 指定した `ByteArrayToString[rb, "UTF-8"]` でデコードしてから文字列版のパーサーを試みます。

この実装により、Windows 11 の `$CharacterEncoding` が ShiftJIS 等に設定されている環境でも、Anthropic API との通信で日本語テキストが正しく送受信されます。

#### OpenAI 互換 API 通信の Windows エンコーディング対応(2026-08-04)

`openai` / `zai` / `kimi` プロバイダが使用する OpenAI 互換 chat/completions リクエストの本文構築についても、Anthropic API 経路と同様の Windows エンコーディング対策が適用されました。

従来はリクエスト本文を `"{\"model\":\"" <> model <> "\",\"messages\":[{\"role\":\"user\",\"content\":" <> ExportString[prompt, "RawJSON"] <> "}]}"` のような文字列連結で手組みし、String として `Body` に渡していました。この方式には次の 2 つの問題がありました。

- `model` 変数がそのまま JSON 文字列に埋め込まれるため、モデル名に JSON エスケープが必要な文字が含まれていた場合に不正な JSON が生成され得る。
- 手組みした JSON 文字列を String として `Body` に渡すため、送信層で再度エンコード処理が行われ、Windows 環境で ShiftJIS 等への暗黙変換(送信層での再符号化 = 二重エンコード)が発生し得る。

現在は内部関数 `iOpenAIChatBodyBytes[model, prompt, temperature]` が、文字列連結ではなく Association(`<|"model" -> model, "messages" -> {<|"role" -> "user", "content" -> prompt|>}|>`、`temperature` が数値のときのみ `"temperature"` キーを追加)から直接 `ExportByteArray["RawJSON", "Compact" -> True]` で UTF-8 ByteArray を生成し、それを `Body` に渡すよう変更されました。これにより、`model` 側の JSON エスケープも正しく行われ、送信層での再符号化(二重エンコード)も発生しなくなりました。JSON の直列化自体が失敗した場合は `"Error: OpenAI API リクエスト JSON の直列化に失敗しました"` が返されます。2026-08-16 の改訂で LM Studio 経路にモデル別推奨 temperature が導入された際も、`Automatic` / `None` 指定時は温度パラメータを送信しないという従来の挙動がそのまま維持されています。`prompt` は文字列(従来形式)、または OpenAI 互換の content ブロック配列(vision 入力用、2026-09-05 の改訂で一般化)のいずれの形式でも受け付けます。さらに 2026-09-08 の改訂では、この OpenAI 互換リクエスト構築に任意の `sysPrompt`(`role: "system"` として送信)と `toolsIn`(送信するツール定義)も渡せるようになり、`openai` / `zai` / `kimi` プロバイダがクラウド版ツールループ(前述「ディレクティブ強度制御(DirectiveLevel)」の `$ClaudeCloudToolLoop` を参照)を駆動できる基盤になっています。`toolsIn` を省略(`Automatic`)した場合は provider ごとの既定(ローカル provider は SourceVault の全ツール、クラウド provider はディレクティブ専用ツールのサブセット)が使われます。

この変更は内部的な信頼性強化であり、新しい公開 API の追加はありません。

#### CLI 警告行の自動除去(プレーンテキスト応答、2026-07-16〜)

Claude Code CLI は、未 trust のワークスペースで実行された場合や `.claude/settings.json` の一部 `permissions.allow` エントリが無視された場合などに、stderr へ以下のような警告・通知行を出力することがあります。

- `"...has not been trusted. Run Claude Code interactively here once ..."`(trust dialog 未承認の警告)
- `"Ignoring N permissions.allow entries from .claude/settings.json: this workspace ..."`(許可エントリ無視の警告)

CLI をプレーンテキスト経路(`iMakeBat`)で呼び出す実行方式では、`2>&1` によって stderr がプレーン応答の先頭に混入することがあります。ストリーミング JSON 経路(`iStreamJsonLikeQ` を用いる経路)はこの種の混入に以前から対策済みでしたが、プレーン経路は未対策のままでした。実際に 2026-07-16 に、未 trust のワークスペースで実行した際の警告文がそのまま「正常な応答」として採用されてしまう事故が発生しています。

この対策として、内部関数 `iStripLeadingCLIWarnings` が導入されました。応答テキストの先頭から連続する CLI 警告行(および空行)のみを、厳格な signature 一致(`"has not been trusted"` + `"permissions."` + `"settings.json"` の組み合わせ、または `"Ignoring"` で始まる行など)で判定して除去します。本文中に警告文言に似た引用が含まれる場合でも、先頭以外は判定対象外のため誤って削除されることはありません。応答全体が警告行のみで構成されていた場合は空文字列 `""` を返すため、下流の空応答判定(fail-fast 分類等)が正しく機能します。この処理はプレーンテキスト応答を返すすべての経路に自動的に適用される内部的な信頼性強化であり、ユーザーが意識して呼び出す新しい公開 API はありません。

なお、2026-10-23 の改訂以降、同期の CLI 呼び出しは出力形式を JSON にして `result` オブジェクトから本文を取り出すため、この除去処理は主にプレーンテキストの経路(非同期・その他)で働きます(詳細は「CLI の API エラー本文の表示」の「同期 CLI 呼び出しの出力形式」を参照)。

### SourceVault 連携

SourceVault パッケージをロードすると、以下の追加 API が利用可能になります。

#### ultra モデルクラスの制御

`CreateImplementationWorkflow` の実装者ロールは、`$ClaudeUltraEnabled` を `True` に設定した場合に限り ultra モデルクラス(`ClaudeUltraModelSpec` で解決)を優先的に使用します。このクラスは SourceVault モデルレジストリの `"code-ultra"` / `"ultra"` インテントで管理され、`claude-fable-5` などが該当します。

**`$ClaudeUltraEnabled`**

```mathematica
(* False (デフォルト): 常に $ClaudeModel をそのまま使用し ultra へのアップグレードを行わない *)
$ClaudeUltraEnabled = False

(* True: 仕様生成・実装ワークフローで ultra モデルへ自動アップグレード *)
$ClaudeUltraEnabled = True
```

デフォルトが `False` になっているのは、以前の既定 `True` では実装者ロールが暗黙のうちに ultra モデルへアップグレードされ、共有 fable セッションの使用枠を意図せず消費してしまう事故が 2026-08-03 に発生したためです(オーナー指示による方針変更)。ultra モデルを積極的に使いたい場合は明示的に `True` を設定してください。アドバイザリーロール(`$ClaudeAdvisaryModel`)はこの設定の影響を受けません。

**`ClaudeUltraModelSpec[]` / `ClaudeUltraModelSpec[nb]`**

ultra クラスモデルを `{provider, modelId}` 形式で解決します。以下のいずれかに該当する場合は `$Failed` を返し、呼び出し元は `$ClaudeModel` にフォールバックします。

- SourceVault のモデルレジストリにエントリが存在しない
- CLI が利用不可
- アクティブなレート制限がある
- `$ClaudeUltraEnabled = False`(デフォルト)

プロバイダ優先順位は CLI 優先です。`{"claudecode", <id>}` 経由の Claude Code CLI が最優先され(サブスクリプション内; ノートブックの paid-API 禁止設定下でも許可)、`{"anthropic", <id>}` のメーター制 API は当該ノートブックが paid-API 許可(`NBGetNotebookPaidAPIAllowed`)の場合のみ候補になります。

```mathematica
(* ultra モデルを解決する例(事前に $ClaudeUltraEnabled = True が必要) *)
$ClaudeUltraEnabled = True;
spec = ClaudeUltraModelSpec[]
(* → {"claudecode", "claude-fable-5"} または $Failed *)

(* 特定のノートブックのコンテキストで解決する *)
spec = ClaudeUltraModelSpec[EvaluationNotebook[]]
```

#### CreateImplementationWorkflow の proven-code ゲート

`CreateImplementationWorkflow` は 2026-07 の改訂により、承認条件として**実装コードのテストが新規カーネルで合格すること**が追加されました(proven-code ゲート)。

```mathematica
(* 仕様を実装ワークフローとして構築(既定では $ClaudeModel で実装される) *)
CreateImplementationWorkflow["my-feature", "sv://snapshot/Spec/abc123"]

(* ultra モデルを明示的に有効化して実装する場合 *)
$ClaudeUltraEnabled = True
CreateImplementationWorkflow["my-feature", specText,
  "Notes" -> "performance is critical",
  "MaxRounds" -> 5]
```

実装フローの概要:

1. **計画フェーズ**: 実装者(`$ClaudeUltraEnabled = True` の場合は ultra クラス)が仕様を読み込み、複雑な場合は実装を段階(stages)に分割するための補助仕様を作成します。ultra クラス実装者は実装スタイル(native / dag / petri)も計画フェーズで選択します。
2. **実装フェーズ**: 実装者がパッケージ本体とテストファイルを生成します。
3. **proven-code ゲート**: 生成されたテストが新規カーネルで実行され、合格するかどうかを確認します(サマリーキー: `TestGate` / `Proven`)。
4. **検証フェーズ**: アドバイザリーロール(`$ClaudeAdvisaryModel`)が仕様との照合を行い、フィードバックを返します。
5. **ラウンド繰り返し**: 最大 `MaxRounds`(デフォルト 3)回まで実装→検証を繰り返します。全体デッドライン(約 90 分)を超えた場合は残りのラウンドを打ち切ります。

完了すると、生成されたワークフローの起動関数がスラッグ・表示名をキーワードとして PromptRouter に自動登録されます。

#### SourceVault 連携の主要 API

| 関数 / 変数 | 説明 |
|---|---|
| `$ClaudeEvalPromptRouterDispatch` | PromptRouter ブリッジの有効/無効。`Automatic`(デフォルト)で PromptRouter を試行し `NotDispatched` なら自然言語ルーターへ。`False` で常に自然言語ルーター。 |
| `$ClaudeEvalPromptRouterPreemptsNatural` | `True`(デフォルト): PromptRouter が先に走る。`False`: 自然言語ルーターを先に試す。 |
| `$ClaudeAdvisaryModel` | アドバイザリーロールのモデル指定。`{"chatgptcodex", Automatic}` がデフォルト。 |
| `$ClaudeUltraEnabled` | ultra モデルへの自動アップグレード制御(デフォルト `False`)。 |
| `ClaudeUltraModelSpec[]` | ultra クラスモデルの `{provider, modelId}` 解決。解決不可時は `$Failed`。 |
| `$ClaudeCloudToolLoop` | クラウド API プロバイダ(openai/zai/kimi)にディレクティブ専用ツールループを与えるか(詳細は「ディレクティブ強度制御(DirectiveLevel)」を参照)。 |
| `$ClaudeCloudToolLoopTools` | クラウド API プロバイダが呼び出せる SourceVault MCP ツール名のアローリスト。 |
| `ClaudeSpecStatus[]` | spec/consensus 状態の確認。 |
| `ClaudeSpecVersions[]` | spec/review バージョン一覧(Dataset)。 |
| `ClaudeSpecText[uri]` | sv:// URI から spec/review 本文を取得。 |
| `ClaudeOpenSourceVaultURI[uri]` | sv:// URI を新規ノートブックで開く。 |
| `CreateImplementationWorkflow[name, spec]` | 承認済み仕様からワークフローを実装(proven-code ゲート; `$ClaudeUltraEnabled = True` の場合は ultra モデル)。 |
| `LaunchImplementationWorkflow[name, args]` | 生成ワークフローの起動。 |
| `ClaudeImplStatus[]` | spec-impl ワークフロー実行状況の確認。 |
| `ClaudeImplMonitor[]` | 実行状況の自動更新パネル。 |

SourceVault の Web egress guard(`SourceVault_webguard.wl`)がロードされている場合、claudecode は LLM へプロンプトを送る直前に、渡しているデータの PrivacyLevel を関所へ自動的に申告します。詳細は「操作パレット」の「Web egress guard への文脈 PrivacyLevel の申告」を参照してください。

### セッション管理の改善

セッション履歴の管理において、`iSessionAppend` と `iSessionUpdateLast` による効率的な差分更新機能が実装されています。プロンプトに含まれるキーワードが 600 文字を超える場合は各 300 文字に切り詰める制御により、過度に長い履歴エントリによるパフォーマンス低下を防ぎます。

### 反復エージェントの継続プロンプトの文字数制御($ClaudeAgentResultMaxChars、2026-09-15)

`ClaudeEval` / `ClaudeRuntime` によるマルチターンの反復実行(ツール呼び出しを繰り返しながらタスクを進めるエージェント的実行)では、各ターンの評価結果を次のターンへの継続プロンプトに引き継ぎます。この引き継ぎ方法が 2026-09-15 に改善されました。

#### 従来の問題

従来は、直近ターンの評価結果であっても他の古いターンと同様に Summary(200 文字)へ切り詰められ、ツール呼び出し結果も一律 3000 文字で切り詰められていました。このため、`SlideGraphSectionText` / `SlideNotebookText` のような長文セクションを読み取るツール呼び出しの結果が毎ターン途中で切れてしまい、エージェントが本文を最後まで読めないまま次のターンへ進んでしまう不具合がありました。実際に、WikiSkill による KG(ナレッジグラフ)推敲タスクで、モデルが 1 ページ目の内容を読み直すたびに切り詰められた断片しか見えず、2 ページ目を読んだ時点で 1 ページ目の理解が迷走する、という事例が確認されています。エージェントはターン履歴以外に記憶を持たないため、差分を書く直前のターンについては全文の内容が必要になる場面が多いことが背景にあります。

#### 改善内容

- **直近 1 ターンは全文表示**: 直近ターンの評価結果については、Summary ではなく `RedactedResult`(最大 `$ClaudeAgentResultMaxChars` 文字、既定 6000)をそのまま次の継続プロンプトに載せるようになりました。`RedactedResult` が空の場合は従来どおり `Summary` にフォールバックします。差分を書く直前のターンの内容は全文が必要になる場面が多いため、この直近ターンだけは詳しく見せる、という方針です。
- **古いターンは従来どおり**: 直近ターン以外の古いターンは、従来どおり `Summary`(200 文字)による圧縮表示が維持されます。全ターンを全文表示すると、逆に反復回数が多いタスクでコンテキストが膨張してしまうためです。
- **ツール結果の切り詰め上限も連動**: 直近ターンにおけるツール結果 1 件の最大文字数も、従来の固定 3000 文字から `Max[3000, $ClaudeAgentResultMaxChars]` に変更されました。`$ClaudeAgentResultMaxChars` を大きくすると、直近のツール呼び出し結果もそれに応じて長く保持されます。

```mathematica
(* 既定値(6000)より詳細に直近ターンの結果を保持したい場合 *)
$ClaudeAgentResultMaxChars = 12000

(* 既定に戻す、または未設定・0 以下の値を指定した場合は 6000 が使用される *)
$ClaudeAgentResultMaxChars = 6000
```

`$ClaudeAgentResultMaxChars` は NBAccess の `$NBRedactedResultMaxLength`(RedactedResult 自体を生成する際の上限)と揃えて設定することを推奨します。継続プロンプト側の上限が RedactedResult 生成側の上限より大きくても意味がないためです。

### スケジューリング

```mathematica
(* 3時間後に実行 *)
ClaudeEval["レポート生成", StartTime -> Now + Quantity[3, "Hours"]]

(* 2時間ごとに繰り返し(TaskObject を返す) *)
ClaudeEval["監視タスク", RepeatInterval -> Quantity[2, "Hours"]]

(* 最大5回まで1時間ごとに実行 *)
ClaudeEval["チェック", RepeatInterval -> {Quantity[1, "Hours"], 5}]
```