### $ClaudeModel
型: {String, String} | String, 初期値: ""
LLM 呼び出しに使うモデル指定。{provider, modelName} タプル形式が正準 (provider: "claudecode" | "chatgptcodex" | "anthropic" | "openai" | "zai" | "kimi" | "lmstudio" | "freetoken" | "llamacpp"、lmstudio/llamacpp は {provider, model, url} の3要素も可)。文字列単体はモデル名のみの指定で Claude CLI の --model に渡される。初期値 "" は Claude Code CLI 自身の既定モデルを使う。ShowClaudePalette の Provider/Model ボタン操作でタプルが代入される。
例: $ClaudeModel = {"claudecode", "claude-opus-5"};

### $ClaudeAdvisaryModel
型: {String, String} | String, 初期値: {"chatgptcodex", "Automatic"}
アドバイザリー役のモデル指定 ($ClaudeModel と同形式)。役割は文脈で反転する: 仕様生成ワークフローでは本変数がドラフター役、$ClaudeModel がレビュアー役。仕様実装ワークフロー (CreateImplementationWorkflow) では本変数が検証役、$ClaudeModel が実装役。Automatic ("chatgptcodex" のデフォルト第二要素) は Codex CLI 自身の既定モデルを使う。bare provider string "chatgptcodex" も受け付ける。単純な代入はカーネルセッション限りで、カーネル再起動で既定値にリセットされ、仕様ワークフローは無言で codex に戻ってしまう。永続化するには SourceVault のインテントマップを使う: SourceVaultSetModelIntent["$ClaudeAdvisaryModel", {"claudecode", "code-heavy"}] (インテント指定) または {"claudecode", "claude-opus-5"} (固定モデルID指定)、いずれもディスクに永続化されロード時ごとに再適用される。手動セッション代入はこの永続化レイヤーによって上書きされない。
例: {"chatgptcodex", "gpt-6.3-astra"}

### $ClaudeUltraEnabled
型: Boolean, 初期値: False
仕様生成/仕様実装ワークフローが $ClaudeModel ロールを ultra モデルクラス (SourceVault モデルレジストリの "code-ultra"/"ultra" インテント、例: claude-fable-5) にアップグレードするかどうか。既定 False では常に $ClaudeModel / $ClaudeAdvisaryModel をそのまま使う (オーナー指示 2026-08-03: 暗黙の fable 昇格が対話セッションと共有の fable session limit を消費してしまう問題を受けて既定を False に変更)。True に明示設定した場合のみ利用可能なら ultra へ昇格する。アドバイザリーロール ($ClaudeAdvisaryModel) には影響しない。

### $ClaudeTimeout
型: Integer, 初期値: 1200
ClaudeQuery / ClaudeEval 等のタイムアウト秒数。

### $ClaudeVerbose
型: Boolean, 初期値: False
True で履歴コンパクション等の詳細ログを Messages に出力する。

### $ClaudeTestModel
型: {String, String} | String, 初期値: $ClaudeModel
ClaudeFixSeparation などの分離検証の LLM 段で使用するモデル (ClaudeCheckSeparation は LLM を使わない)。未設定なら $ClaudeModel と同じ値に初期化される。

### $ClaudeStandardFont
型: String, 初期値: "Yu Gothic UI"
ClaudeEval が生成する出力コード (Grid/Column/Style/Button 等) で統一的に使用するフォント名。プロンプトに埋め込まれ FontFamily 指定を強制する。

### $ClaudePrivateModel
型: {String, String} | {String, String, String} | String | List, 初期値: {}
秘密データ処理用ローカルモデル指定。AutoPrivate -> True 時に機密変数を含むタスクに使用される。
例: $ClaudePrivateModel = {"lmstudio", "openai/gpt-oss-20b", "http://127.0.0.1:1234"}

### $ClaudeWorkingDirectory
型: String, 初期値: FileNameJoin[{$HomeDirectory, "Claude Working"}]
Claude Code を起動する作業ディレクトリ。配下の .claude/CLAUDE.md, .claude/rules/, .claude/skills/ を Claude Code に読ませる。

### $OpenaiWorkingDirectory
型: String, 初期値: FileNameJoin[{$HomeDirectory, "OpenAI Working"}]
OpenAI / ChatGPT Codex CLI の作業ディレクトリ。$ChatgptWorkingDirectory が Automatic の場合、実行ごとの Codex プロジェクト・CODEX_HOME はこの配下に作られる。

### $ClaudeAccessibleDirs
型: List, 初期値: {$packageDirectory}
Claude Code に Read 許可する追加ディレクトリリスト。iPrepareClaudeProjectDirectory が一時 settings.json に Read 許可を注入する。ノートブックの TaggingRules に NBSetAccessibleDirs で永続化可能。$packageDirectory 配下以外の新規ディレクトリは初回使用時にダイアログで許可を確認する ("Allow"/"Deny" の2択、TaggingRules "claudeDirPermissions" に "read"/"denied" として永続化、$packageDirectory・$ClaudeWorkingDirectory 配下は自動許可)。モデルの提案コードがこの変数・$ClaudeWorkingDirectory・$packageDirectory に代入するときは、Module の中でも承認が要る (NBAccess`$NBApprovalSetSymbols)。所有者がセルに直接書く式には掛からない。

### $ClaudeFallbackModels
型: List, 初期値: {{"chatgptcodex","gpt-6.3-astra"},{"anthropic","claude-opus-5"},{"openai","gpt-6.3-astra"}}
フォールバックモデル優先順位。各要素は {"provider", "modelName"} または {"provider", "modelName", "url"}。NBAccess`NBSetFallbackModels に自動同期される。

### $ClaudeMDPath
型: String, 初期値: ""
読み込まれる CLAUDE.md のパス。自動検索されるか手動で上書きできる。

### $ClaudeMDContent
型: String, 初期値: ""
読み込まれた CLAUDE.md の内容。内容が空の場合、CLAUDE.md が見つからなかったか内容がない。

### $ClaudeSnapshots
型: String, 初期値: FileNameJoin[{$ClaudeWorkingDirectory, "snapshots"}]
LLMGraphDAG スナップショットの保存ディレクトリ。

### $ClaudeDocModel
型: {String, String} | String, 初期値: {"claudecode", "claude-sonnet-4-6"}
ドキュメント生成・更新時に使用するモデル。"" で $ClaudeModel と同じモデルを使用。StringMatchQ[$ClaudeDocModel, "claude-sonnet-*"] なら自動的にタプル形式の最新 Sonnet に更新される。

### $ClaudeDocRetryDelay
型: Number, 初期値: 60
ドキュメント生成のリトライ待機秒数。

### $ClaudeDocMaxRetries
型: Integer, 初期値: 3
ドキュメント生成の最大リトライ回数。

### $ClaudeDocMaxChunkChars
型: Integer, 初期値: 60000
プロンプト中ソースの最大文字数。

### $ClaudeDocApiMaxBytes
型: Integer | Infinity, 初期値: 128000
ClaudeUpdateDocumentation が API リファレンス (api.md / api_*.md、en/ を含む) を LLM の 1 回の応答で再生成してよい既存ファイルの上限バイト数。これを超える API doc は LLM に投げずにスキップし、旧ファイルをそのまま残す (出力上限で途中切れした応答が書き込まれるのを防ぐ)。補助モジュール <pkg>_<aux>.wl に分けて api_<aux>.md に分割するか、手で追記する。Infinity でこの検査を無効にする。doc を最後に記録したときのソースが見つかれば、全体を書き直す代わりに差分更新する ($ClaudeDocApiPatch)。あわせて、API doc の書き込み口では、旧版の見出しにあった公開シンボル (ソースに ::usage があるもの) が消えた応答・25% を超えて縮んだ応答・末尾に LLM の地の文が残った応答を書き込まない。

### $ClaudeDocApiPatch
型: True | False | Automatic, 初期値: Automatic
ClaudeUpdateDocumentation が API リファレンス (api.md / api_*.md) を差分更新するかどうか。差分更新では、doc を最後に記録したときのソース (内容ハッシュが docs/.aux_source_hashes.json の記録と一致する版) と今のソースの差分・::usage の増減・doc の見出しの一覧だけを LLM に渡し、変わった節の置換・挿入・削除の指示だけを返させて今の doc に当てる。当てた全文は通常の書き込み検査を通してから書く。Automatic = $ClaudeDocApiMaxBytes を超えて丸ごとは書き直せない API doc だけ差分更新する。True = すべての API doc を差分更新する。False = 使わない (大きい API doc は従来どおりスキップ)。記録時のソースが見つからないときは差分更新せず飛ばす。

### ClaudeDocApiPatchableQ[packageName] → True | False
packageName の api.md を差分更新できる (doc を最後に記録したときのソースが見つかる) とき True。ClaudeDocApiPatchableQ[packageName, "api_<aux>.md"] は補助モジュールの API doc について調べる。$ClaudeDocApiPatch が False のときは常に False。

### $ClaudeDocUpdateStaleSeconds
型: Number, 初期値: 1800
ClaudeUpdateDocumentation の非同期ドキュメント更新チェーンのストール検出秒数。タイムスタンプ方式 ($iDocUpdateActive に各ステップの時刻を記録) でチェーンが異常終了しても、このタイムアウトを超えたロックは自動解放される。

### $ClaudeDocUpdateExternal
型: Boolean, 初期値: True
True のとき ClaudeUpdateDocumentation の生成パイプライン全体を外部 wolframscript ワーカープロセスで実行し、FrontEnd の中心カーネルを塞がない (claim ファイル + heartbeat で FE 再起動後の二重ワーカー起動を防止、stale 120秒で自動失効)。ライセンス席が空いていない場合は即座にカーネル内経路へフォールバックせず $ClaudeDocExtSeatWaitSeconds の間、共有 polling tick で 15 秒おきに再試行しながら席が空くのを待つ (待機中も FE は塞がない)。False で従来のカーネル内非同期経路に戻る。待機上限超過・ライセンス席の枯渇・spawn 失敗・画像添付タスク・非 claude CLI モデル使用時は自動的に従来経路にフォールバックする。

### $ClaudeDocExtSeatWaitSeconds
型: Number, 初期値: 1800
$ClaudeDocUpdateExternal の外部プロセス起動時にライセンス席が空いていない場合、席が空くのを待つ最大秒数。共有 polling tick で 15 秒ごとに再試行し FE は塞がない。上限超過でカーネル内更新へフォールバックする。0 で待たずに即フォールバック。

### $ClaudeGitHubLinksCacheSeconds
型: Number, 初期値: 1800
ドキュメント生成プロンプトに添える GitHub リポジトリ URL 一覧 (GitHubPackageURLs) のセッション内キャッシュ保持秒数。0 で毎回再取得 (全パッケージの owner 解決で数十秒かかる)。

### $ClaudeDocAuxPublicMaxChars
型: Integer, 初期値: 30000
ClaudeUpdateDocumentation / ClaudeCreateDocumentation が user_manual.md / setup.md 等のプロンプトに添える補助モジュール (<pkg>_<aux>.wl) 公開インタフェース (usage 部) の合計上限文字数。0 で添付しない。

### $ClaudeEvalMaxDepth
型: Integer, 初期値: 5
ClaudeEval が再帰的に ClaudeEval を生成する際の最大深度。0 で再帰禁止。値を大きくすると多段階の自動タスク連鎖が可能。

### $ClaudeEvalMode
型: String | Automatic
ClaudeEval の動作モード。

### $ClaudeEvalHook
型: Function | None
ClaudeEval の実行前後フック関数。

### $ClaudeEvalAutoThreshold
型: Integer
自動評価の文字数閾値。

### $ClaudeEvalVerbose
型: Boolean
ClaudeEval の詳細ログ。

### $ClaudeEvalAutoLLMMinLength
型: Integer, 初期値: 500
"Auto" モードで LLM planner を起動する最小文字数。文字数未満かつ改行数未満なら LLM planner をスキップして即 Single 実行する。

### $ClaudeEvalAutoLLMMinNewlines
型: Integer, 初期値: 3
"Auto" モードで LLM planner を起動する最小改行数。改行数がこれ以上か、文字数が $ClaudeEvalAutoLLMMinLength 以上のとき LLM planner が起動する。

### $ClaudeEvalNaturalDispatch
型: Boolean, 初期値: True
自然言語ディスパッチの有効フラグ。True のとき、ClaudeEval["..."] のタスク文字列が定型パターンにマッチしたら LLM を経由せず SourceVault の高レベル API を直接呼ぶ。False で完全スキップし全タスクを従来の LLM 経路に流す。予定・新着メール・概要の更新の語は、SourceVault がロード済みなら SourceVaultPromptRequestQ が True のとき (その依頼そのもののとき) だけマッチとして扱う (2026-12-02)。

### $ClaudeEvalNaturalVerbose
型: Boolean, 初期値: False
True で自然言語ディスパッチのマッチ・実行サマリを表示する。

### $ClaudeEvalNotebookContext
型: Boolean | Automatic
ノートブックコンテキストをプロンプトに含めるか。

### $ClaudeEvalLastProposedExprString
型: String
最後に ClaudeEval が提案した式の文字列。実行されていない場合は Missing["NotCaptured"]。デバッグ用。

### $claudecodeVersion
型: String
パッケージバージョン文字列 (例: "2026-06-10-update-segment-merge-context-supply")。

### $ClaudePackageKeywordMap
型: Association, 初期値: <||>
外部パッケージがキーワードを登録する Association。プロンプトにキーワードが含まれると対応パッケージの api.md がコンテキストに自動注入される。各パッケージが自身のロード時に登録する。
例: $ClaudePackageKeywordMap["maildb"] = {"メール", "mail", "〆切"};

### $ClaudePackageAuxKeywordMap
型: Association, 初期値: <||>
補助 api_<aux>.md の注入条件を登録する Association。形式: <|pkg -> <|aux -> {キーワード...}|>|>。キーワードが task に含まれるとパッケージ docs 注入のトリガになり、登録済み aux の api_<aux>.md は aux 名またはキーワードが task に一致する場合のみ注入される。未登録の補助 api は常に注入される (後方互換)。
例: $ClaudePackageAuxKeywordMap["SourceVault"] = <|"eagle" -> {"Eagle", "Exif"}|>;

### $ClaudePaletteServiceControls
型: List, 初期値: {}
ShowClaudePalette の Privacy セクション下に表示するサービストグルのレジストリ。外部パッケージが登録する。各エントリは <|"Id"->id, "RunningQ"->(Function[]->True|False|Missing[]), "Start"->Function[], "Stop"->Function[], "RunningLabel"->label, "StoppedLabel"->label, "UnknownLabel"->label, (opt)"RunningColor"->color, "StoppedColor"->color|>。各 *Label は String または 0 引数 Function (レンダリング時に評価、$Language 対応ラベル用)。

### $ClaudePaletteProviders
型: List | All, 初期値: {"claudecode", "chatgptcodex", "anthropic", "openai"}
ShowClaudePalette の標準 (非秘密) Provider サイクルに出す provider の登録簿 (2026-08-30 追加)。背景: P: ボタンを回すと、API キー未設定の課金 provider や、選んだ瞬間にローカル推論サーバー (FreeToken 等) を叩いてしまう provider まで候補に出てしまう問題があった。既定は「どの環境でも概ね成立する」4provider のみ。zai / kimi / lmstudio / freetoken / llamacpp はここに未登録なら標準サイクルの候補に出ず、localInit 等での明示登録が必要。All を指定すると既知の全 provider (iPaletteEnabledProviders の縮退動作)。登録が空/不正なら claudecode のみに落ちる。既存値があればロード時に上書きしない (ユーザー設定を保持)。
例: $ClaudePaletteProviders = {"claudecode", "anthropic", "zai", "lmstudio"};

### $ClaudePalettePrivateProviders
型: List | All, 初期値: {"lmstudio"}
ShowClaudePalette の秘密モデル ($ClaudePrivateModel) 側 Provider サイクルに出す provider の登録簿 (2026-08-30 追加、$ClaudePaletteProviders と対になる)。秘密データ処理用なのでプライバシーレベル 1.0 のローカル provider のみが対象。freetoken / llamacpp は opt-in (常駐サーバーを起こしたくない環境があるため)。既存値があればロード時に上書きしない。
例: $ClaudePalettePrivateProviders = {"lmstudio", "llamacpp"};

### $ClaudeAllowTraining
型: Automatic | False, 初期値: Automatic
入力 (プロンプト・添付) を、モデルの学習に使われうる経路で送ってよいか (2026-12-20 追加)。Automatic はノートブックごとの設定 (パレットの「学習:」の行。TaggingRules "claudecode" -> "paletteAllowTraining"、既定は許可 = 従来どおり) に従う。False はこのカーネルでは常に許さず、パレットの行を固定表示にする (環境変数 CLAUDECODE_ALLOW_TRAINING=0 でも同じ。仕様生成などの子カーネルにも引き継ぐ)。
許さないとき、claudecode は契約ログインではなく ANTHROPIC_API_KEY、chatgptcodex は ChatGPT ログインではなく OPENAI_API_KEY で CLI を動かす (商用規約・従量課金)。キーは NBGetAPIKey で取得し、起動の瞬間だけ環境変数で渡す (ファイルには書かない)。契約ログイン情報の無い設定フォルダ ($ClaudeWorkingDirectory/claude_apikey_config、Codex は実行ごとの CODEX_HOME) を使うので、キーが無効でも契約ログインでは送られない。キーが無い・課金 API が禁止・ヘッドレス実行のときは送らずにエラーを返す。自動フォールバックの候補からも学習に使われうるモデルを外す。利用制限と認証切れは経路ごとに分けて扱う: API キー経路の claudecode の制限は ClaudeRateLimitStatus["anthropic"] 側に記録し、契約ログインの制限・認証切れでは止まらない。
対象外: iMakeBat を使わず CLI を直接起動する他パッケージ (SourceVault_issues の codex exec、ResoLoop_builder の claude --print)。ClaudeOrchestrator と PDFIndex の CLI 呼び出しは、許さない設定のとき送らずにエラーになる。

### $ClaudeTrainingPolicy
型: Association, 初期値: <||>
provider ごとの学習利用の扱いを上書きする。値は "NotUsed" か "Possible"。組み込みの値 (2026-12-20 に各社の規約で確認): anthropic / openai / zai は "NotUsed"、claudecode / chatgptcodex (契約ログイン) と kimi、表に無い provider は "Possible"。公式以外の URL を指定した anthropic / openai / zai (GLM Coding Plan の URL を含む) も "Possible"。ローカル provider は常に "NotUsed"。
例: $ClaudeTrainingPolicy = <|"claudecode" -> "NotUsed"|>; (* Team / Enterprise の契約で使う場合 *)

### ClaudeTrainingStatus[] / ClaudeTrainingStatus["provider"] / ClaudeTrainingStatus[{"provider", "model", "url"}]
現在の (または指定した) モデルについて、入力が学習に使われうるかと切り替えの可否を返す。
→ Association: "Status" は "NotUsed" / "Possible" / "Blocked" (許さない設定だが代わりの経路が無く、送信しない)、"Switchable" は切り替えられるとき True、ほかに "Provider", "Reason"

### $ClaudeCLIMCPServers
型: Association, 初期値: <||>
ヘッドレス claude CLI 実行 (ClaudeQueryBg 等) に組み込む MCP サーバーのレジストリ。形式: <|id -> spec|>。外部パッケージ (SourceVault MCP 等) が ClaudeRegisterCLIMCPServer 経由で登録する。claudecode 本体はパッケージ中立を保つ。

### $ClaudeCLIHarnessMode
型: String, 初期値: "Direct"
Claude CLI ハーネス (.claude/) の生成方式。"Direct" (既定) は従来どおり作業中の .claude/ をそのままコピーする。"Generated" は正規の Claude Directives リポジトリから .claude/ を生成するオプトインモード。

### $ClaudeMailFetchAsync
型: Boolean, 初期値: True
新着メール取得 (SourceVaultMailFetchNew) を別プロセス (wolframscript) で非同期実行し FrontEnd を塞がないかどうか。False で従来の同期 fetch に戻す。

### $ClaudeDiagProducer
型: String, 初期値: "claudecode"
SIEM spool (diag-spool) のファイル名 <producer>-<pid>-<yyyymmdd>.jsonl に使う producer 名。

### $ClaudePriorityModeUntil
型: AbsoluteTime
高優先度モードの終了絶対時刻。ClaudeBeginHighPriority が設定する。現在時刻がこれより前なら "Suppressible"->True 登録の polling tick はスキップされる。

### $ClaudeTickHandlerTimeLimit
型: Number, 初期値: 60
共有 polling tick の handler 1 件あたりの TimeConstrained 秒数。1 つの handler のハングが tick 全体を巻き込まないための制限で、3 連続超過した key は放棄され TickHandlerTimeout が emit される。runInline handler 実行前には FE 応答性 probe も行い、FE が応答しなければその周回は延期される。

### $ClaudePristineBackgroundKernel
型: Boolean, 初期値: True
背景カーネルを init.m を読まない「素のカーネル」で起動するか (2026-08-20)。

### $ClaudeEditModesVersion
型: String
編集モードシステムのバージョン。

### $ClaudeEditModeAppendTagOpen
型: String, 値: "<<<APPEND_AT_END>>>"
LLM 応答中の末尾追加開始タグ。

### $ClaudeEditModeAppendTagClose
型: String, 値: "<<<END_APPEND>>>"
末尾追加終了タグ。

### $ClaudeEditModeInsertTagClose
型: String, 値: "<<<END_INSERT>>>"
位置指定挿入終了タグ。

### $ChatgptCodexExe
型: String | Automatic, 初期値: Automatic
ChatGPT Codex CLI の実行ファイルパス。Automatic で PATH から解決。

### $ChatgptWorkingDirectory
型: String | Automatic, 初期値: Automatic
Codex 実行のベース作業ディレクトリ。Automatic は $OpenaiWorkingDirectory を使用。

### $ChatgptAccessibleDirs
型: List, 初期値: {}
Codex CLI に読み取り専用で公開する追加ディレクトリリスト。

### $ChatgptCodexHomeDirectory
型: String | Automatic, 初期値: Automatic
Codex 実行の CODEX_HOME ディレクトリ。Automatic は実行ごとの一時ディレクトリを作業ディレクトリ配下に作成する。

### $ChatgptCodexPermissionProfile
型: String, 初期値: "nbaccess-codex"
config.toml に書き込む Codex 権限プロファイル名。

### $ChatgptCodexApprovalPolicy
型: String, 初期値: "never"
Codex の承認ポリシー。既定 "never" は非対話的に実行する。

### $ChatgptCodexModel
型: String | Symbol, 初期値: Automatic
Codex のモデル。Automatic は config.toml にモデルキーを書かず CLI 既定モデルを使用する。

### $ChatgptCodexHarnessMode
型: String, 初期値: "Generated"
ディレクティブハーネスを Codex 用にどう構成するかの選択。

### $ChatgptCodexRetainTempProjects
型: Boolean, 初期値: False
Codex 実行ごとの一時プロジェクトディレクトリを実行後も保持するか。

### $ChatgptCodexSourceExposureMode
型: String, 初期値: "PackageReadOnly"
Codex へのパッケージソース公開方式。

### $ChatgptCodexWindowsSandbox
型: String, 初期値: "mxc"
Windows 上で Codex CLI を実行する際のサンドボックス指定。

### $ClaudeCloudSendPreflightLog
型: List, 初期値: {}
クラウド送信プリフライト監査ログのインメモリバッファ。ClaudeCloudSendPreflightLogClear でクリア。

### $ClaudeCloudSendPreflightLogMaxLength
型: Integer
$ClaudeCloudSendPreflightLog の最大エントリ数。超過時は古いエントリを削除。

### $ClaudeCloudSendPreflightContextResolver
型: Function | None, 初期値: None
プリフライト判定時のコンテキスト解決フック。外部パッケージ (SourceVault 等) がロード時に登録する。resolver が失敗しても送信可否には影響せず、フィールドが Missing["ResolverFailed"] になるだけ。

### $ClaudeCloudSendRoutePolicy
型: Association | String
ルートラベル ("CloudLLM", "LocalLLM", "ExternalAPI", "LocalOpenAICompatible", "ClaudeCodeCLI") をルートポリシー "External" | "Local" にマップする。プリフライト判定の分類・表示用の "RoutePolicy" として付与されるのみで、Permit/Deny 判定そのものは変えない。

### $ClaudeCloudSendPreflightLogFile
型: String | None, 初期値: None
プリフライト監査ログの永続化ファイルパス。設定するとタイムスタンプ・provider・decision・route・reason・正規化パス+SHA-256ハッシュ・privacy level・拒否パス等の固定フィールドのみを JSON Lines で追記する (payload 本文は記録しない)。

## LM Studio 統合設定
lmstudio プロバイダー (/api/v1/chat) 呼び出し時の詳細設定群。

### $ClaudeLMStudioIntegrations
型: List | None
/api/v1/chat 呼び出し時に integrations パラメータとして送る MCP サーバー / プラグインの指定。None/{} なら従来の /v1/chat/completions 経由 (MCP 無効)。解決優先順: 呼び出し側 Integrations オプション > この変数 > SourceVault model-registry。
例: $ClaudeLMStudioIntegrations = {"mcp/exa"};

### $ClaudeLMStudioAPIToken
型: String | None
LM Studio への Authorization Bearer トークン。None なら "lm-studio" を使用 (ローカル接続では通常不要)。

### $ClaudeLMStudioBaseURL
型: String, 初期値: "http://127.0.0.1:1234"
LM Studio の既定 base URL。model tuple に URL が無い場合の fallback。全経路 (同期 /api/v1/chat、PS1 非同期経路、API トークン解決) がこの一箇所に集約されたフォールバックを参照する (2026-08-17: 以前は各所で "http://localhost:1234" がハードコードされ、別ホストに向けても一部経路がローカルを見てしまう不整合があった)。

### $ClaudeLMStudioContextLength
型: Integer | None | Automatic
/api/v1/chat の context_length パラメータ。None/Automatic (既定) では送らず LM Studio 側モデル設定を使用。MCP 使用時は 16000+ 推奨。

### $ClaudeLMStudioTemperature
型: Number | Automatic
LM Studio 呼び出しの temperature (全モデル共通の強制値)。Automatic (既定) ならここでは決めず `$ClaudeLMStudioModelTemperatures` のモデル別推奨値を使う。数値を入れるとモデル別表より優先される。tool 利用時は 0〜0.1 推奨。

### $ClaudeLMStudioModelTemperatures
型: Association, 初期値: `<|"qwen3.8-27b" -> 1.0|>`
モデル別の推奨 temperature 表。キーはモデル ID (例 `"qwen3.8-27b"`) または `*` を含むワイルドカード (例 `"qwen3.8*"`)、値は temperature (数値) か None (そのモデルでは送らない)。照合は大文字小文字を無視し、完全一致 → 正規化 ID (`"qwen/"` などのベンダ接頭辞と `"@q4_k_m"` 量子化サフィックスを除去) の完全一致 → ワイルドカードの順。
優先順位: 呼び出しオプション明示 > `$ClaudeLMStudioTemperature` (数値時) > 本表 > 送らない。
`/api/v1/chat` 同期経路 (`iQueryLMStudioChat`)、PS1 非同期経路 (`iPrepareLMStudioMCPPS1`)、従来の `/v1/chat/completions` 経路のいずれでも適用される (マルチモーダル時の PS1 経路のみ未対応)。
```wl
$ClaudeLMStudioModelTemperatures["qwen3.6*"] = 0.6;   (* ワイルドカードで一括指定 *)
$ClaudeLMStudioModelTemperatures["gpt-oss-20b"] = None; (* このモデルは送らない *)
```

### $ClaudeModelCallProfiles / ClaudeModelCallProfile[model] (2026-12-27)
モデルごとの呼び出し方の違い (サンプリング値・思考の深さの伝え方・履歴の扱い) をまとめた表と、その解決結果を見る関数。送る本文を組む全経路 (同期 / 非同期のツールループ、調べる係、1 往復だけの `/v1/chat/completions`、画像付き、`/api/v1/chat`、PS1) が、送る直前に `iModelCallApply[body, effort]` でこの表を当てる。表に無いモデルの本文は変わらない。
- `$ClaudeModelCallProfiles` (Association, 初期値 `<||>`): 所有者の上書き。キーはモデル ID かワイルドカード (照合規則は `$ClaudeLMStudioModelTemperatures` と同じ)。値は組み込みのプロファイルに重ねる項目だけを書く。`None` なら組み込みのプロファイルを使わない。
- `ClaudeModelCallProfile[model]` / `ClaudeModelCallProfile[{provider, model}]` → `<|"Model", "Sampling", "Effort", "EffortChannel", "EffortText", "ThinkingOff", "HistoryReasoning", "MaxTokens"|>` (いま実際に送る値)

| 項目 | 値 | Muse Glimmer (`"*muse-glimmer*"`) | 表に無いモデル |
|---|---|---|---|
| `"Sampling"` | 足す値。本文に既にある値は上書きしない | temperature 1.0 / top_p 0.95 / top_k 64 / min_p 0 / repeat_penalty 1.0 | None (`$ClaudeLMStudioModelTemperatures`・`$ClaudeLMStudioSamplingParams`) |
| `"Effort"` | `"Channel"` -> `"Parameter"` (API の引数) / `"SystemText"` (先頭の system 文に `"Text"` を書く)。`"Levels"`・`"Default"`・`"CanDisable"` | `Reasoning strength: N.` (low 8 / medium 32 / high 256 / xhigh・max 512、off も 8)、既定 medium、思考は切れない | `"Parameter"` |
| `"HistoryReasoning"` | `"Keep"` / `"Drop"` (前の往復の `reasoning_content` を送る本文から外す。保持している会話は変えない) | `"Drop"` | `"Keep"` |

段の優先順位: 呼び出しの指定 > `$ClaudeLocalToolLoopReasoningEffort` (ツールループ) > `$ClaudeLMStudioReasoning` > パレットの Effort (`$ClaudeLMStudioModelReasoning`) > `"Default"`。思考だけで出力上限を使い切ったときの再試行は `"none"` (Glimmer では 8)。
```wl
ClaudeModelCallProfile["muse-glimmer-1.5-30b"]                                          (* いま送る値を見る *)
$ClaudeModelCallProfiles["*muse-glimmer*"] = <|"Effort" -> <|"Default" -> "high"|>|>;   (* パレットの指定が無いときの段 *)
```
Glimmer の値の根拠 (LM Studio 0.4.29 で確認): LM Studio は `reasoning_effort`・`reasoning`・`chat_template_kwargs` をこのモデルのテンプレートに渡さず、常に 512 で考える。指定が無いと repeat_penalty 1.1 と min_p 0.05 を使う。履歴の `reasoning_content` は制御用の記号ごと本文に混ざって壊れる。

### $ClaudeLMStudioIncludeToolTrace
型: Boolean, 初期値: False
True で iQueryLMStudioChat の戻り値先頭に tool_call のトレース (ツール名・引数・結果先頭) を付加する。デバッグ用。

### $ClaudeLMStudioSamplingParams
型: Association | None
/api/v1/chat に送るサンプリング設定 (`"Sampling"` を持つ呼び出しプロファイルのモデルには使わない)。既定は Qwen3 系推奨値 (temperature=0.6, top_p=0.95, top_k=20, min_p=0)。キー: "temperature", "top_p", "top_k", "min_p", "repeat_penalty"。None で送らない。

### $ClaudeLMStudioMaxOutputTokens
型: Integer | None | Automatic
/api/v1/chat の max_output_tokens。reasoning 暴走時の安全弁。None/Automatic なら送らない。

### $ClaudeLMStudioReasoning
型: String | None | Automatic
/api/v1/chat の reasoning 設定。Automatic (既定) は /api/v1/models の capabilities から MCP 前提の最強値 (high>medium>low>on) を自動選択。"off"|"on"|"low"|"medium"|"high" で明示指定 (allowed_options に含まれる場合のみ送信)。None で送らない。

### $ClaudeLMStudioModelReasoning
型: Association, 初期値: `<||>`
モデル別の reasoning effort 表。キーの照合規則は `$ClaudeLMStudioModelTemperatures` と同じ (完全一致 → 正規化 ID → ワイルドカード)。値は `"off"` (thinking 無効) / `"low"` / `"medium"` / `"high"` / `"max"` / Automatic。
実際に送る値はモデルの `allowed_options` に合わせて段階的に選ばれます。
| effort | 候補列 (先頭から allowed にあるものを採用) |
|---|---|
| `"max"` | xhigh → high → on → medium → low |
| `"high"` | high → on → xhigh → medium → low |
| `"medium"` | medium → on → high → low → xhigh |
| `"low"` | low → on → medium → high → xhigh |
| `"off"` | off → none → disabled (無ければ送らない) |
`capabilities` に `reasoning` を持たないモデル (例: `qwen3.8-27b`, `qwen3.6-35b-a3b`) へは **一切送りません**。送ると LM Studio が `400 invalid_value / "Model '...' does not expose reasoning configuration."` を返して呼び出しごと失敗するためです。`capabilities` そのものを取得できない場合 (サーバー不通・モデルが一覧に無い) も本表由来の値は送りません。
`$ClaudeLMStudioReasoning` に文字列を直接入れた場合だけ、capabilities 不明時にユーザー責任で正規化値を送ります (`"max"` は `xhigh` 対応を確認できないため `high` に落とす)。
優先順位: `$ClaudeLMStudioReasoning` (文字列時) > 本表 > Automatic (allowed_options から最強値を自動選択)。
パレットの Effort ボタン (標準モデル用・秘密モデル用の 2 つ) がこの表を書き換えます。

### $ClaudeLMStudioToolNudge
型: String | None
LM Studio MCP (integrations) 有効時にプロンプト先頭に前置するツール使用促進文。None/"" で前置しない。

### $ClaudeLMStudioPaletteLoadedOnly
型: Boolean, 初期値: True
パレットの LM Studio モデル選択の情報源。True: メモリにロード済み (state=="loaded") のモデルのみ提示。False: ダウンロード済みの chat 対応モデル全体を提示 (embedding は除く)。どちらも GET /api/v1/models で LM Studio に問い合わせる。LM Studio に到達不可の場合、SourceVault カタログは使わない (削除済みや embedding のモデルまで並ぶため)。このカーネルで最後に取れた一覧、無ければ $ClaudePrivateModel / $ClaudeModel に設定された lmstudio のモデル名、それも無ければ静的リストの先頭 1 つだけを提示する。失敗の理由 (InternetOff・HTTP401・HTTP エラー・BadResponse・応答なし) はモデル名ボタンのツールチップと ↻ ボタンのツールチップに出し、↻ ボタンは橙色になる。

## ローカル LLM プロバイダー排他指定
マシン自身 (localhost / 自機 IP) で動かすローカル LLM エンジンを 1 つに絞り、意図しないローカル推論サーバーへの誤送信を防ぐ仕組み (2026-09-08)。対象は「自機の localhost を指す接続」のみ。指定外のローカル provider でも、接続先が LAN 上の別機 (例: 192.168.x.x の llama-server) なら従来どおり使える (可否は URL と NBAccess の信頼判定に従う)。クラウド provider (claudecode/anthropic/openai/zai/kimi) は対象外。接続先の判定は URL のホスト部 (localhost / 127.* / ::1 / $MachineAddresses / $MachineName)。

### $ClaudeFreeTokenBaseURL
型: String, 初期値: "http://127.0.0.1:1919"
FreeToken (VRAM 超え MoE 用ローカル推論サーバー) の既定 base URL。OpenAI 互換 /v1/chat/completions を提供する。provider "freetoken" は lmstudio と同じローカル OpenAI 互換経路で扱われる。

### $ClaudeLlamaCppBaseURL
型: String, 初期値: "http://127.0.0.1:8080"
llama.cpp llama-server の既定 base URL。OpenAI 互換 /v1/chat/completions と /v1/models のみを提供する (LM Studio の /api/v0, /api/v1 系は無い)。provider "llamacpp" は lmstudio と同じローカル OpenAI 互換経路で扱われる。LAN 上の別機で動かす場合、この既定値をここで書き換えず (パッケージは GitHub に公開されるため localhost 固定が正)、マシン固有 IP は起動ファイル (localInit.wl) 側や model tuple 第3要素の URL で上書きする。llama-server は --api-key-file で認証必須。キーは NBAccess`NBStoreLocalLLMAPIKey["llamacpp", $ClaudeLlamaCppBaseURL, "LLAMACPP_API_KEY", "<key>"] で登録する (未登録なら credential 名は ToUpperCase[provider]<>"_API_KEY" にフォールバック)。

### $ClaudeLocalLLMProvider
型: "lmstudio" | "llamacpp" | "freetoken" | All | Automatic, 初期値: Automatic
このマシン自身で動かすローカル LLM エンジンの明示指定。Automatic (既定) はマシン別表 $ClaudeMachineLocalLLMProvider → 既定 "lmstudio" の順で解決する。All は排他を解除する (従来挙動)。自機を指す指定外 provider は: パレットの P: / 秘密 P: の循環候補から消える (保存済み設定からも復元しない)、preflight (ClaudeBackendAvailableQ) が Reason "ProviderNotDesignated" で Available -> False、同期 (ClaudeQuery 等) / 非同期 (ClaudeQueryAsync, RT-Async) の送信経路が送信前に止まる、$ClaudeLLMTierTable の候補にあれば指定 provider へ写される ({prov, Automatic})。実効値は ClaudeLocalLLMProvider[]、切替は ClaudeSetLocalLLMProvider[prov]。

### $ClaudeMachineLocalLLMProvider
型: Association, 初期値: <||>
マシン名 ($MachineName、大文字小文字は無視) → そのマシン自身で動かすローカル LLM エンジンの対応表。表に無いマシンは "lmstudio"。$ClaudeLocalLLMProvider が String / All のときはそちらが優先。LAN 上の別機のサーバはこの表の管轄外 (URL で指定すれば使える)。$ClaudePaletteProviders / $ClaudePalettePrivateProviders に lmstudio と llamacpp を両方登録したままでも、自機を指す方だけが表で指定した 1 つに絞られる (登録簿 = 環境に存在するもの、表 = 自機で動かすもの)。
例 (localInit.wl、Needs["ClaudeCode`"] の前に置く): ClaudeCode`$ClaudeMachineLocalLLMProvider = <|"pc-a" -> "lmstudio", "pc-b" -> "llamacpp"|>; ("pc-a" / "pc-b" は各マシンの $MachineName に置き換える)

### ClaudeLocalLLMProvider[] → String | All
このマシン自身で動かすローカル LLM エンジンの provider 名 ("lmstudio" 等) を返す。排他解除 ($ClaudeLocalLLMProvider = All) のときは All。解決順は $ClaudeLocalLLMProvider を参照。

### ClaudeSetLocalLLMProvider[prov] → String | All | $Failed
自機のローカル LLM エンジン指定をこのカーネルで切り替える ("lmstudio" | "llamacpp" | "freetoken" | All | Automatic)。preflight キャッシュを捨て、パレットの P: / 秘密 P: が自機を指す指定外 provider になっていれば指定 provider へ寄せる。戻り値は実効 provider (ClaudeLocalLLMProvider[])。不正な値は $Failed (設定は変えない)。恒久設定は $ClaudeMachineLocalLLMProvider (localInit.wl) に書く。

### ClaudeResolvedModelSpec[model] → List | Automatic | String
Model オプションの値を、実際に送信する先の model spec へ解決して返す。Automatic は $ClaudeModel に解決し、URL を持たないローカル provider の {provider, model} には接続先 URL を補う。NBAccess`NBModelCanHandleAccessLevel の距離判定 (rule 107) は URL が無いと働かないので、送信前のアクセス確認にはこの戻り値を渡す。送信はしない。

### ClaudeLocalLLMAccessCheck[model, pl] → True | Failure
PrivacyLevel pl のデータを model の送信先へ送ってよいかを、rule 107 の距離の上限だけで判定する。送信先が LAN 上のローカル LLM (lmstudio / llamacpp / freetoken) のときだけ NBAccess`NBLocalLLMEffectiveMaxAccessLevel と比べ、Subnet を信用していない同じ LAN の別機 (上限 0.25) や別サブネットのサーバ宛てで pl が上限を超えれば Failure["AccessLevelExceeded", ...] を返す ("Text" に表示用の文、"Limit" / "Proximity" / "URL" 付き)。localhost・クラウド・URL の無い spec は True。model は ClaudeResolvedModelSpec で解決し、pl が数値でなければ 1.0。ClaudeQuerySync は PrivacyLevel を受け取るとこれで確かめる。PL を受け取らない送信経路 (ClaudeQueryBg や URL を取り出して直接 HTTP で送る経路) は、呼び出し側が送信前にこれを呼ぶ。

## LLM ルーティング・使用量管理
TaskClass ベースのバックエンド自動選択、日次課金上限、使用量集計を扱うサブシステム (hardening 04)。

### $ClaudeLLMTierTable
型: Association
TaskClass (例: "extract", "classify", "summarize", "securityjudge", "mailtriage", "code", "design", "general") -> backend 候補列 (優先順のモデル tuple リスト) の宣言表。候補は model tuple ({"lmstudio", Automatic} はロード済みモデルから解決)。"general" は Automatic (従来の provider fallback 連鎖) を指す。ローカル排他 ($ClaudeLocalLLMProvider) が有効な場合、候補中の自機向けローカル provider は指定 provider へ自動的に写し替えられる。

### $ClaudeTaskClassTable
型: Association
TaskClass の属性表。各エントリのキー: "AllowEscalation" (Boolean), "RequiresValidator" (Boolean), "MaxCostClass" ("local-only"<"cheap"<"premium"), "DefaultTimeout"。新しい class はこの表に追記してから実装する。

### ClaudeTaskClassAttributes[class] → Association
TaskClass の属性を返す。未知の class は "general" に降格し warn を emit する。

### $ClaudeSpendLimit
型: Association | None, 初期値: None
課金 API の日次上限。<|"DailyUSD" -> 5.0|> の形式。当日の LLMCall CostUSD 合計が上限以上のとき、ティア解決から metered provider (anthropic/openai) を除外する。claudecode CLI (定額) と lmstudio (無料) は対象外。全候補除外時は Failure["SpendLimitExceeded"] を返す。

### $ClaudeAutoCompactThresholdTokens
型: Integer, 初期値: 60000
会話履歴の自動コンパクション発火トークン概算上限。履歴のトークン概算 (ByteCount/4) がこれを超えるとターン完了時に自動コンパクションする。既存のバイト閾値とのOR条件。0/None で token 条件のみ無効化。

### ClaudeUsageReport[opts]
LLMCall イベント (spool + 正準 diagnostics-log) を集計する。EventId で重複排除。CostUSD は CLI の total_cost_usd 由来 (API/local は Null=0 扱い)。
→ Dataset (Provider/Model 別の Calls, InTokens, OutTokens, CacheRead, CostUSD)
Options: "Days" -> 1

### ClaudeResolveLLMTier[class] → Association
ティア表と preflight からタスクの実行 backend を決める。戻り値: <|"TaskClass"->実効class, "Selected"->tuple|Automatic|None, "Candidates"->..., "Rejected"->{<|"Backend","Reason"|>..}|>。Selected===Automatic は従来経路へ委譲、None は全候補 preflight 不通。

### ClaudeBackendAvailableQ[{provider, model, url...}, opts___Rule] → Association
LLM backend の事前可用性チェック (preflight)。lmstudio は /api/v0/models のロード状態、freetoken は /v1/models の疎通、llamacpp は /health (ロード中 503) + /v1/models (401=未登録キー) を確認、claudecode はレート制限状態を確認する。60秒キャッシュ、"Refresh"->True で再取得。自機を指す指定外のローカル provider ($ClaudeLocalLLMProvider 排他) は Reason "ProviderNotDesignated" で Available->False になる。
→ <|"Available"->True|False, "Reason"->"OK"|"NotRunning"|"ModelNotLoaded"|"ModelLoading"|"Unauthorized"|"ModelNameMismatch"|"StateUnknown"|"ProviderNotDesignated"|..., ...|>

### $ClaudeRoutingModelPolicy
型: Automatic | "Local" | "Cloud" | "Off"
プロンプトルーターが軽量 LLM 作業に使うモデル層を制御する。Automatic (既定) は電源状態に従う (AC→ローカル軽量モデル、バッテリー→クラウド軽量モデル)。"Local"/"Cloud" で固定、"Off" は軽量層ディスパッチを止める (リクエストは $ClaudeModel にフォールスルーする。LLM 不要のコンテキストプランナーは "Off" でも動き続ける)。ShowClaudePalette から切替可能。

### ClaudeRoutingModelClass[] → "Local" | "Cloud" | "Off"
$ClaudeRoutingModelPolicy の Automatic を現在の電源状態 (Windows: BatteryStatus WMI、他 OS では常に "AC" とみなす) に対して解決した実効クラスを返す。

### ClaudeRoutingPolicyStatus[] → Association
現在のルーティングポリシー状態を返す。キー: "Policy" (生の $ClaudeRoutingModelPolicy), "Power" ("AC"|"Battery"|"Unknown"), "Effective" (解決済みクラス)。

### ClaudeSetRoutingPolicy[p]
$ClaudeRoutingModelPolicy を p (Automatic | "Local" | "Cloud" | "Off") に設定し、カーネル再起動後も残るようマシンにも永続化する。
→ p | $Failed (不正な値の場合)

## LLM 呼び出しブレークポイント

### $ClaudeLLMBreakpoint
型: Boolean, 初期値: False
LLM 呼び出しブレークポイントのスイッチ。True のとき、あらゆる LLM ディスパッチ (Claude CLI / 課金 API / LM Studio / Codex) が送信直前で一時停止し、フローティング break ウィンドウ (非モーダル + カーネル待機、Runtime アダプター経由の async タスクコンテキストからも動作) を表示する。Continue ボタンと、送信プロンプト全文・全マルチモーダルペイロード (画像・PDF・添付ファイル) を表示する Detail ウィンドウへのリンクを持つ。ShowClaudePalette の "BreakPtr" ボタンからトグルする (ノートブックごとに永続化)。ヘッドレスカーネル ($Notebooks =!= True) やプリエンプティブ評価 (Dynamic コンテキスト、モーダルダイアログがデッドロックする状況) では break はスキップされる。

### ClaudeLLMBreakpointDetail[]
直近の LLM ブレークポイントのペイロード (プロンプト + マルチモーダルデータ) の Detail ウィンドウを再度開く。直近数件分のペイロードがメモリに保持される。
→ Null

## LLMクエリ関数

### ClaudeQuery[task, opts]
LLM に問い合わせてテキスト応答をノートブックセルに出力する。task は String または {String, Image, ...} (マルチモーダル、画像/PDF/音声を API に直接送信)。$UseClaudeRuntime が True ならランタイムブリッジ経由になる。
→ String | $Failed
Options: Fallback -> False, WebFetch -> False, WebSearch -> True, Model -> Automatic, PrivacySpec -> Automatic, AutoPrivate -> False, AutoEvaluate -> False, Timeout -> Automatic, Integrations -> Automatic

### ClaudeQuerySync[task, opts]
ClaudeQuery の同期バージョン。セルへの出力なしに文字列を返す。TaskClass 経由のティア解決・Validator による応答検証と自動エスカレーションに対応。共有 polling tick (ClaudeRegisterPollingTick) の tickFn などプリエンプティブなタスクの中から呼ばれたときは、ステータスバーの経過時間表示 (WindowStatusArea) と、ノートブックに保存された BreakPtr 設定の読み取りを行わない (FE がカーネルを待っている瞬間に FE 往復が重なると FE とカーネルが待ち合って固まるため。2026-11-06)。
→ String | $Failed
Options: Fallback -> False, Model -> Automatic, PrivacySpec -> Automatic, PrivacyLevel -> Automatic, Timeout -> Automatic, "TaskClass" -> Automatic (バックエンド選択に $ClaudeLLMTierTable を使用), "Validator" -> None (validator[response_String] -> True | Failure[tag,...]; 失敗時 AllowEscalation な class は 1 回だけティアエスカレーションする)

### ClaudeQueryBg[task, opts]
バックグラウンドで LLM に問い合わせる。マルチモーダル ({task, Image[...]}) 対応。claudecode プロバイダーでも vision 利用可能 (iClaudeQueryRawNonBlocking 経由で CLI にリダイレクト)。
→ String | $Failed
Options: Fallback -> False, Model -> Automatic, Timeout -> Automatic, NonBlocking -> False (True でノンブロッキング), "TaskClass" -> Automatic

### ClaudeQueryAsync[task, callback, nb, opts]
非同期クエリ。Job システム経由で実行し完了時に callback[応答文字列] を呼ぶ。task は文字列のほか {文字列, Image[...], File[path], ...} も可 (画像つき。ClaudeQuery と同じ形。CLI 経路では画像を書き出して添付ファイルとして読ませ、課金API 許可なら画像つきで API へ送る。"ResponseFormat" は文字列の task のときだけ)。"ResponseFormat" 指定時は ClaudeResponseFormatInstruction[fmt] のプロンプト規則を自動付加し、応答を ClaudeResponseFormatValidate で検証。違反時は 1 回だけ再問合せし、それでも駄目なら Failure["ResponseFormat", ...] を callback に渡す。
→ Null
Options: Fallback -> False, Model -> Automatic, PrivacyLevel -> Automatic, Timeout -> Automatic, Integrations -> Automatic, AutoCellize -> True, "TaskClass" -> Automatic, "ResponseFormat" -> None ("PlainText" | "Markdown" | "Cells" | "Expression")

### ClaudeQueryAsyncSilent[prompt, callback, opts]
notebook 引数なしで非同期に問い合わせる (hidden な評価用ノートブックを内部で確保し ClaudeQueryAsync に委譲)。Workflow handler 内から呼ぶ「Z 案」パターンの主要 API。ScheduledTask 内で直接 CreateNotebook すると不安定なため、メインスレッドで一度 ClaudeEnsureSilentNotebook[] を呼んでおくことを推奨。
→ Null
Options: ClaudeQueryAsync と同じ
例: ClaudeQueryAsyncSilent[prompt, callback]; ClaudeQueryAsyncSilent[prompt, callback, Model -> {"anthropic", "claude-opus-5"}]

### ClaudeResponseFormatInstruction[fmt] → String
"ResponseFormat" 契約の出力規則文を返す (プロンプト末尾に付ける)。fmt: "PlainText" | "Markdown" | "Cells" | "Expression"。ClaudeQueryAsync[..., "ResponseFormat" -> fmt] が自動で付加する。

### ClaudeResponseFormatValidate[fmt, text] → Association
LLM 応答 text を契約 fmt で検証・正規化する。PlainText は <tool_call> 等のツール呼び出しテキストやコードフェンスを違反とし、見出し・太字記号は黙って剥がす。Expression/Cells はフェンスを剥がして SyntaxQ で検証。
→ <|"Valid"->True|False, "Text"->正規化済み文字列, "Reason"->違反理由 (違反時), "Format"->fmt|>

### ClaudeWriteResponse[nb, text, opts]
テキストをノートブック nb のセルに書き込む。
→ Null
Options: AutoEvaluate -> False (True で書き込んだコードセルを自動評価)

### ClaudeMath[task]
数学的問い合わせ。```mathematica``` フェンス付きコードブロック・説明文のみを要求し、Markdown の表/太字/見出しを禁止するプロンプトで Claude を呼び出す。
→ String | $Failed

### ClaudeExtractCode[response]
LLM 応答テキストから最初の ```mathematica コードブロックを抽出する (見つからない場合は応答全体)。
→ String | Missing["NotFound"]

### ClaudeExtractAllCode[response]
LLM 応答テキストからすべての ```mathematica コードブロックをリストで返す。
→ List[String]

### ClaudeEnsureSilentNotebook[]
ClaudeQueryAsyncSilent が使う hidden (非表示) ノートブックオブジェクトを確保して返す。メインスレッドで一回呼んでおくと scheduled task 内での CreateNotebook を避けられる。既に存在するならそのまま返す。
→ NotebookObject

### ClaudeDebug[codeOrFile, errorMsg]
指定したコード (または コードファイルパス) とエラーメッセージからデバッグ支援を Claude に非同期で求める。応答は現在のノートブックに書き込まれる。呼び出しは即座に返る。
→ Null

### ClaudeReview[codeOrFile]
コード (またはファイルパス) のレビューを非同期で行う。コードが 30000 文字を超える場合は自動的に 25000 文字単位でチャンク分割してレビューする。
→ Null

### ClaudeReviewChunked[codeOrFile]
サイズによらず強制的にチャンク分割レビューを行う。
→ Null

## ClaudeEval / コード生成

### ClaudeEval[task, opts]
LLM に WL コードを生成させてノートブックに評価セルとして出力する。ContinueEval / ContinueUpdate のチェーンを生成可能。$ClaudeEvalMaxDepth で再帰深度を制限する。PromptRouter / 自然言語ディスパッチによる LLM 非経由の短絡実行、課金モデルガード、レート制限ガード、プライバシーガード (Private ノートブックでのクラウドモデル拒否/代替) を経る。$UseClaudeRuntime が True ならランタイムブリッジに分岐する。
→ Null
Options: Fallback -> False, AutoEvaluate -> True, StartTime -> Now, WebFetch -> Automatic (Claude がタスクを分析し必要なら自動 Web 検索), WebSearch -> True, RepeatInterval -> None, Model -> Automatic, PrivacySpec -> Automatic, AutoPrivate -> False, Timeout -> Automatic, ReferenceText -> None, OutputMode -> Automatic

### ContinueEval[task, opts]
直前の ClaudeEval のコンテキストを引き継いで評価を継続する。ClaudeEval が生成したコード内で使用する。既定の instruction は「エラーを修正してください」。続きの依頼もそれを書いたセルの PL で送り先を決める。前の runtime は、今回の送り先に PL が収まるかに関係なく、runtime を始めたときのモデルがその PL を受けられる場合だけ続ける。受けられない場合 (控えが無いときも) は続けずに新しく始める。続ける直前にもう一度同じ確認をする。続けるときの記録・表示のモデルは、始めたときのモデルになる。
→ Null
Options: Fallback -> False, AutoEvaluate -> True, StartTime -> Now, WebFetch -> Automatic, WebSearch -> True, Model -> Automatic, PrivacySpec -> Automatic, AutoPrivate -> False, Timeout -> Automatic

### ContinueUpdate[task, opts]
直前の ClaudeUpdatePackage の実行を継続する (ClaudeEval が生成したコード内で使用)。packageName を省略すると $iLastUpdateInfo から自動復元する。最終的に ClaudeUpdatePackage を再度呼び出す。
→ Null
Options: Fallback -> False, StartTime -> Now, "UpdateApiMd" -> False
例: ContinueUpdate["上半円の境界線が欠けているので修正して"]

## 仕様・設計ワークフロー

### ClaudeSpec[task]
ノートブック内容からプログラムの仕様を生成する。パレットからセル選択で呼び出し可能。
→ Null (セルに出力)

### ClaudeSpec[{task, image, ...}]
画像付きで仕様を生成する。
→ Null (セルに出力)

### ClaudeUltraModelSpec[] → {String, String} | $Failed
### ClaudeUltraModelSpec[nb] → {String, String} | $Failed
ultra クラスモデル (SourceVault モデルレジストリの "code-ultra"/"ultra" インテント、例: claude-fable-5) を {provider, modelId} spec として解決する。利用不可 (レジストリエントリ未登録、CLI 不可、アクティブなレート制限、$ClaudeUltraEnabled = False) の場合は $Failed を返す。プロバイダー優先順: CLI 優先で {"claudecode", <id>} (Claude Code CLI 経由、サブスクリプション内、ノートブック課金 API 禁止下でも使用可); {"anthropic", <id>} (metered API) はノートブック nb が paid-API 許可 (NBGetNotebookPaidAPIAllowed) を持つ場合のみ考慮。呼び出し元は $Failed 時に $ClaudeModel にフォールバックする。

### ClaudeSpecStatus[]
現在のノートブックのプロジェクト (TaggingRule SourceVaultSpecProjectId) の仕様/合意形成ドラフティングステータスを表示する。ノートブックプロジェクトがない場合は実行中のバックグラウンド合意形成ジョブを一覧表示する。SourceVault のみで完結し、ワークフローエンジンは不要。
→ Dataset | Null

### ClaudeSpecStatus["project"]
指定プロジェクトのステータスを報告する (spec/review バージョン数、最新 verdict、最新 sv:// URI、最終更新時刻、バックグラウンドジョブ実行中かどうか)。
→ Dataset

### ClaudeSpecVersions[]
現在のノートブックのプロジェクトの全 spec/review バージョンを Dataset として一覧表示する。列: Role, Round, Verdict, Seq, CreatedAtUTC, URI。SourceVault のポインタチェーン orch/<project>/spec, orch/<project>/review から取得する (合意形成 Codex<->Claude フローと単一モデル spec フローの双方が書き込む)。表示は sv:// URI のみ (内部 ref は非表示)。
→ Dataset

### ClaudeSpecVersions["project"]
指定プロジェクトの全バージョンを Dataset として返す。
→ Dataset

### ClaudeSpecVersions["project", role]
role を "spec" | "review" | "requirements" に限定して一覧表示する。
→ Dataset

### ClaudeSpecText[uri]
sv:// URI (ClaudeSpecVersions の URI 列) から spec/review/requirements バージョンのテキストを返す。sv://snapshot/Class/hex・sv://snapshot/Class:hex・生の snapshot:Class:hex ref を受け付ける (手動 ref 変換不要)。
→ String

### ClaudeOpenSourceVaultURI[uri]
sv:// スナップショット URI (spec/review/requirements) を解決し内容を新規ノートブックウィンドウで開く (メタデータグリッド + Text 本体。review は Findings も含む)。sv:// リンクのクリックアクション。スナップショットが読み込めない場合は $Failed。
→ NotebookObject | $Failed

### CreateImplementationWorkflow[name, approvedSpec, opts]
承認済み設計仕様を SVWorkflow_<Name> パッケージとして SourceVault_workflows/<name>/ 配下に実装する (SourceVault の spec-impl ワークフローをバックグラウンドドライバーで実行)。approvedSpec は sv:// URI、スナップショット ref、または生テキスト。実装担当ロールは ultra モデルクラス (ClaudeUltraModelSpec: CLI 優先、paid-API ゲート付き、$ClaudeUltraEnabled が True の場合のみ利用) を優先し、$ClaudeModel にフォールバックする ($ClaudeUltraEnabled の既定は False なので、明示的に True にしない限り常に $ClaudeModel が使われる)。テストファイル込みでパッケージを書き、検証担当 ($ClaudeAdvisaryModel) が仕様との整合性を確認しフィードバックを合意まで繰り返す。承認には生成したテストがフレッシュカーネルで通過することも必要 (proven-code gate、サマリーキー TestGate/Proven)。複雑な作業は補助仕様をレビューしてからステージ分割して実装する。ultra クラス実装者はプランニング時に実装スタイル (native/dag/petri) も選択する。実行前には確認ダイアログに「どの役をどのモデルが走るか」を明示表示する (2026-08-20 追加、$ClaudeAdvisaryModel がカーネル再起動で既定の codex に戻っていても実行前に気づける)。$ClaudeSpecImplUseSession が Automatic (既定) かつセッション基盤モジュール (ClaudeOrchestrator_session/ClaudeRuntime_sessionrunner) がロード済みなら RuntimeSession episode 経路で実行し、失敗時は従来の wolframscript driver 経路に自動フォールバックする。進捗 (実行中モデル + フェーズ) は WindowStatusArea に表示。完了時に生成ワークフローの起動関数を登録 (session + promptrouter) してサマリーをノートブックに書き込む。
→ String (バックグラウンドジョブ id)
Options: "Notes" -> "" (追加指示), "ClaudeModel" -> Automatic ($ClaudeModel に解決), "AdvisaryModel" -> Automatic ($ClaudeAdvisaryModel に解決), "MaxRounds" -> Automatic, "Nb" -> Automatic (ターゲットノートブック), "Launch" -> True (完了後自動起動), "Project" -> "", "SpecURI" -> "", "SourceNotebookURI" -> ""

### $ClaudeSpecImplUseSession
型: Boolean | Automatic, 初期値: Automatic
spec-impl (パレット Impl / CreateImplementationWorkflow) を RuntimeSession episode 基盤で実行するかのトグル。Automatic (既定): ClaudeOrchestrator_session / ClaudeRuntime_sessionrunner がロード済みなら session 経路、そうでなければ従来の wolframscript driver 経路。False: 常に従来の driver 経路に固定。session 起動に失敗した場合は自動的に従来経路へフォールバックする。

### LaunchImplementationWorkflow[name, args]
CreateImplementationWorkflow で生成したコード化ワークフロー name をロードして起動する。SourceVault`SourceVaultLoadWorkflow[name] でロードし WorkflowInfo["Launch"] を args で呼び出す。
→ Association (<|"context"->..., "entry"->..., "result"->...|>)

### ClaudeImplStatus[]
現在のノートブックの spec-impl ワークフロー実行状況を表示する: 現在フェーズ、実行中モデル、ステージ、ラウンド、メッセージ、SourceVault 成果物/検証チェーン数、最新 verdict。実行中は WindowStatusArea にも自動表示される。
→ Dataset

### ClaudeImplStatus["workflow"]
指定ワークフロー (実行中または完了済み) のステータスを報告する。
→ Dataset

### ClaudeImplMonitor[]
ClaudeImplStatus[] を約 2 秒ごとに自動更新するライブ Dynamic パネルを返す。ノートブックセルに配置して監視する。
→ Dynamic

## セッション管理

### CreateClaudeSession[name]
指定名のセッションを現在のノートブックに作成する。
→ String (セッション id)

### CreateClaudeSession[parent]
parent セッション (Association) からフォークしたセッションを作成する (名前は自動生成 "fork_...")。
→ String (セッション id)

### CreateClaudeSession[opts]
オプション形式で新しいセッションを作成する。
→ String (セッション id)
Options: Inherit -> True (True で現在のノートブックセッションを継承、False で独立したセッション)

### ClaudeRestoreSession[]
現在のノートブックの最新セッションを復元する。
→ True | $Failed

### ClaudeRestoreSession[name]
指定名のセッションを復元する。
→ True | $Failed

### ClaudeListSessions[]
現在のノートブック内の全セッションを一覧表示する。
→ Dataset

### ClaudeDeleteSession[name]
指定名のセッションとその全履歴を削除する。
→ True | $Failed

### ClaudeShowHistory[]
現在のセッション履歴を表示する。
→ Dataset

### ClaudeShowHistory[sessionOrName]
指定セッション (Association または名前文字列) の履歴を表示する。
→ Dataset

### ClaudeSessionStatus[]
現在のセッションのステータス (モデル、履歴サイズ、レート制限等) を表示する。
→ Dataset

### ClaudeCompactHistory[]
現在のセッション履歴を圧縮する (古い会話を要約に置換)。
→ Null

### ClaudeCompactHistory[name]
指定名のセッション履歴を圧縮する。
→ Null

### ClaudeHistorySize[]
現在のセッション履歴のサイズ情報を返す。
→ Association (<|"Entries"->..., "ByteCount"->..., "KiloBytes"->..., "Status"->...|>)

### ClaudeHistorySize[nb]
指定ノートブックのセッション履歴サイズを返す。
→ Association

### ClaudeRateLimitStatus[]
現在プロバイダーのレート制限ステータスを表示する。
→ Dataset

### ClaudeRateLimitStatus[provider]
指定プロバイダーのレート制限ステータスを表示する。
→ Dataset

### ClaudeRateLimitStatus[All]
全プロバイダーのレート制限ステータスを表示する。
→ Dataset

### ClaudeRateLimitClear[]
現在プロバイダーのレート制限カウンターをクリアする。
→ Null

### ClaudeRateLimitClear[provider]
指定プロバイダーのレート制限カウンターをクリアする。
→ Null

### ClaudeAuthStatus[]
現在プロバイダーの認証状態を表示する。
→ Dataset

### ClaudeAuthStatus[provider]
指定プロバイダーの認証状態を表示する。
→ Dataset

### ClaudeAuthClear[]
現在プロバイダーの認証情報をクリアする。
→ Null

### ClaudeAuthClear[provider]
指定プロバイダーの認証情報をクリアする。
→ Null

### ClaudeStatus[opts]
Claude Code プロセスの全体ステータスを種別ごとにまとめて表示する。
→ Dataset
Options: TaskTypes -> All

### ClaudeAbort[]
実行中の全 Claude タスク (プロセス・ポーラー・オーケストレータージョブ) を停止する。$claudeProgress 等の進捗状態もクリアする。
→ Null

### ClaudeProcessList[]
実行中プロセス/タスクの一時停止・停止操作付きインタラクティブパネルを表示する。自動更新はせず、「更新」ボタンと停止・一時停止の操作で再描画する。再描画は非同期 (SynchronousUpdating -> False) で、カーネルが塞がっている間 (DAG tick の中の同期 LLM 呼び出し等) は枠が灰色のまま待ち、FE を止めない (2026-11-06)。
→ Dynamic

## 添付・Web

### ClaudeAttach[path, opts]
URL またはファイルパスを現在のセッションに添付する。URL の場合は SourceVault に ingest し (可能なら)、raw が PDF ならそのまま、HTML なら PDF 化してキャッシュ・添付する。"sv://..." は SourceVault URI を解決して raw snapshot を添付する。
→ String (添付 id) | $Failed
Options: Keywords -> {}, Title -> None, Refetch -> False

### ClaudeAttach[session, path, opts]
指定セッションに添付する。
→ String (添付 id) | $Failed
Options: ClaudeAttach と同じ

### ClaudeDetach[path]
現在のセッションから添付を解除する。
→ True | $Failed

### ClaudeDetach[session, path]
指定セッションから添付を解除する。
→ True | $Failed

### ClaudeAttachments[]
現在のセッションの添付一覧を表示する。
→ Dataset

### ClaudeAttachments[session]
指定セッションの添付一覧を表示する。
→ Dataset

### ClaudeAttachmentMetadata[]
アタッチメントメタデータ DB (_meta.json) 全体を返す。
→ Association (<|cachedPath -> <|source, svURI, title, keywords, cachedAt|>, ...|>)

### ClaudeAttachmentMetadata[cachedPath]
指定キャッシュファイルのメタデータエントリを返す。URL/sv:// 添付の正準 URI はここに svURI として記録される。
→ Association | Missing

### ClaudeAttachmentCachedFile[ref]
参照 (ファイルパス / URL / sv:// URI) に対応するローカルキャッシュファイルのパスを返す。未キャッシュなら $Failed。メタデータ source/svURI 一致 → ハッシュ名規則 の順に探す。
→ String | $Failed

### ClearAttachments[]
現在のセッションの全添付をクリアする。
→ Null

### ClearAttachments[session]
指定セッションの全添付をクリアする。
→ Null

### ClaudeWebSearch[query] → String | $Failed
Web 検索を実行し結果をテキストで返す。Anthropic API の web_search ツールを使用する (課金あり)。

### ClaudeWebFetch[url] → String | $Failed
指定 URL の内容を取得し要約・抽出して返す。

### ClaudeWebFetch[url, prompt] → String | $Failed
取得内容に対して prompt の指示を実行する。

### ClaudeQueryShowContext[]
現在のクエリコンテキスト (ファイルアクセス設定、履歴、添付等) を表示する。
→ Null

補足: `WebFetch` と `WebSearch` は関数ではなく ClaudeQuery / ClaudeEval のオプションキー・シンボルである (下記オプション一覧を参照)。ClaudeWebFetch / ClaudeWebSearch とは別物。

## ドキュメント生成

### ClaudeCreateDocumentation[packageName, opts]
パッケージの包括的ドキュメント一式 (api.md, overview.md, README.md 等) を生成する。リミット到達時に自動停止し再実行で未生成分のみ続行する。README.md は最後に生成される。各ファイルの書き込みは ClaudeUpdateDocumentation と同じ公開 doc の PrivacyLevel 0.0 関所を通る (2026-11-07)。
→ True | $Failed
Options: Fallback -> False, References -> {} (URL/書籍リスト。README.md 参照文献セクションに追加), Demos -> {} (デモ URL リスト。README.md に反映), Disclaimer -> {} (免責事項テキストリスト。README.md のみ), License -> "" (ライセンス文字列。空で GitHubREST`$GitHubLicenseHolder 非空なら MIT 自動挿入), Acknowledgments -> {} (謝辞テキストリスト。README.md のみ), IncludeAuxiliaryAPIs -> Automatic

### ClaudeUpdateDocumentation[packageName, instruction, opts]
既存ドキュメントを instruction に従って部分更新する。既定では生成パイプライン全体を外部 wolframscript ワーカーで実行し FrontEnd を塞がない ($ClaudeDocUpdateExternal を参照)。非同期連鎖で進行するため $ClaudeDocUpdateStaleSeconds 超のロックは自動解放される。英語版 docs/en/ も追従生成される (2026-10-08)。公開 doc の PrivacyLevel 0.0 関所 (2026-11-07): _info/docs 以下の doc は公開リポジトリへ載るため、各ファイルの書き込み直前 (stamp 付与後の最終本文) に Claude Directives の privacy lint (ClaudeDirectives の ClaudeDirectivesPrivacyLintText、規則 L1〜L7。未ロードならパッケージフォルダの claudecode_directives.wl を読み込む) を掛ける。CodePrivacyLevel > 0 の非公開 doc (stamp 付き) は対象外。既定の "Redact" モードでは、環境固有の語 (lint の分類 user-env の L1〜L3: home パス中のユーザー名、$UserName / $MachineName の値、Claude Directives の privacy_terms.json や ClaudeDirectives の $ClaudeDirectivesPrivacyTerms に登録した語) を置換して書く (home パスの名前部分は "username"、その他は語を含む英数字の並びごと "(redacted)"。lint が当たりとしない語は消さない)。置換後も残れば書き込まない。秘密値の形 (L6) は書き込みを拒否して $Failed を返す (再試行・スキップは他の検査で拒否したときと同じ)。それ以外の当たり (実在のイベント名・所有者を識別する語・SourceVault の id・メールアドレス・私的 IP アドレス等) は置換すると本文の意味が変わるので、警告を表示したうえで書き込み、人が一般化する。モードは内部変数 $iDocPrivacyLintMode (Private 文脈) で切り替える: "Warn" (置換せず警告、L6 は拒否) / "Block" (当たりがあれば拒否) / "Off" (検査しない)。lint を読み込めないときは警告を出して検査せずに書く。警告と拒否理由には一致した文字列を出さず、規則・分類・行番号・件数だけを示す (直近の判定は内部変数 $iDocLastPrivacyGate)。
→ True | $Failed
Options: Fallback -> False, References -> {}, Demos -> {}, Disclaimer -> {}, Acknowledgments -> {}, License -> "", TargetFiles -> Automatic, Mode -> "Update", Baseline -> "LastDocUpdate"

## クライアント側ツールループ (SourceVault MCP をローカル/クラウド API モデルへ)
LM Studio は `/api/v1/chat` の integrations でサーバ側がツールループを回すが、llama.cpp / FreeToken と OpenAI 互換のクラウド API にはその機能が無い。claudecode が `tools` を送り、`tool_calls` を受け、`SourceVaultMCPCallTool` をプロセス内で実行して `role:"tool"` で返すループを回す (同期 `iQueryOpenAIToolLoop`、非同期 URLSubmit `iToolLoopStart`)。

### $ClaudeLocalToolLoop
型: Automatic | True | False (既定 Automatic)。ローカル OpenAI 互換 provider で SourceVault MCP のツールをモデルに使わせるか (クライアント側ツールループ)。Automatic: /api/v1/chat を持たない provider (llamacpp / freetoken) で有効。True: lmstudio も含め常に有効。False: 無効 (従来どおり素の1往復)。有効な provider は **全 SourceVault ツール**を受ける。ツール可否と可視範囲は SourceVault の delivery profile に従う。`$ClaudeLocalToolLoopMaxIterations` (8), `$ClaudeLocalToolLoopMaxResultChars` (8000), `$ClaudeLocalToolLoopToolTimeoutSeconds` (60)。反復エージェント (ClaudeEval / ClaudeRuntime) の継続プロンプトに詳細表示する直近 3 ターンの評価結果 (RedactedResult) とツール結果 1 件は `$ClaudeAgentResultMaxChars` (6000、NBAccess`$NBRedactedResultMaxLength と揃える。それより古いターンは Summary 200 字。エージェントはターン履歴以外に記憶を持たないので、複数ページを読んでから差分を書く作業には直近数ターンの全文が要る), `$ClaudeLocalToolLoopMaxUselessResults` (3), `$ClaudeLocalToolLoopVerbose` (既定 True)。

### $ClaudeLocalToolLoopMaxIterations
型: Integer, 初期値: 8
クライアント側ツールループの最大ターン数。

### $ClaudeLocalToolLoopMaxResultChars
型: Integer, 初期値: 8000
ツールループで LLM に返すツール結果の最大文字数。

### $ClaudeLocalToolLoopToolTimeoutSeconds
型: Number, 初期値: 60
SourceVault MCP ツール 1 件の実行タイムアウト秒数。

### $ClaudeAgentResultMaxChars
型: Integer, 初期値: 6000
反復エージェント (ClaudeEval / ClaudeRuntime) の継続プロンプトに詳細表示する直近ターンの評価結果 (RedactedResult) とツール結果の最大文字数。NBAccess`$NBRedactedResultMaxLength と揃える。それより古いターンは Summary 200 字。

### $ClaudeLocalToolLoopMaxUselessResults
型: Integer, 初期値: 3
ツールループで「有用な結果なし」判定が連続した場合に早期終了するまでの回数。

### $ClaudeLocalToolLoopVerbose
型: Boolean, 初期値: True
True でツールループの各往復の結果サマリーをセルに表示する。

### $ClaudeLocalToolLoopMaxCompletionTokens / $ClaudeLocalToolLoopReasoningEffort (2026-09-09)
思考暴走ガード。実機 (qwen3.8-27b, LM Studio) で「光子の二重スリット実験のシミュレーションコード」が reasoning 22,430 tok (10.8 tok/s で約 35 分) を吐き続けて本文もツール呼び出しも無いまま 40K 文脈に達し、DAG は 30 分 (`$LLMGraphDAGMaxJobSeconds`) で kill された。
- `$ClaudeLocalToolLoopMaxCompletionTokens` (既定 8192): ループの全往復に出力上限として送る (思考トークンも数える)。項目名は送り先で変わり、api.openai.com へは `max_completion_tokens`、それ以外 (ローカルサーバー・z.ai・Kimi) へは `max_tokens` (2026-12-23: OpenAI は推論モデルで `max_tokens` を HTTP 400 で拒否する。`iToolLoopTokenLimitKey`)。None で無効。
- `$ClaudeLocalToolLoopReasoningEffort`: Automatic (provider ごとに解決: lmstudio はパレット秘密モデル effort が「off」なら `"none"`、それ以外は `iResolveLMStudioReasoning`; freetoken は `iResolveFreeTokenReasoning`) / None (送らない) / `"none"` 等の文字列 (全往復に強制)。値は `/v1/chat/completions` の語彙 (none / minimal / low / medium / high / xhigh) に正規化する — `/api/v1/chat` 用の `"on"` を送ると LM Studio が 400 (`Invalid 'reasoning_effort' value: 'on'`) を返すため、off→none、on→送らない。
- 往復が `finish_reason: "length"` かつ本文空かつツール呼び出し無し (= 出力予算を思考で使い切った) なら、`reasoning_effort: "none"` と「長考せず今すぐ回答せよ」の `[System]` メッセージで **1 回だけ再試行**し、それでも同じなら Error (同期は `Error: ...` 文字列、非同期ジョブは Failed) で即座に返る。freeze log `toolloop-thinking-exhausted-retry`。
- DAG の max-lifetime / stall kill は `toolLoopId` を持つノードの URLSubmit タスクも `TaskAbort`+`TaskRemove` する (`dag-kill-toolloop`)。これが無いと LM Studio は切断を検知せず、ジョブ死亡後も往復の最後まで生成を続けてスロットを塞ぐ。

### $ClaudeToolLoopBackgroundTools
型: Automatic | True | False, 初期値: Automatic
ローカル LLM のツールループで、ツールの時間のかかる部分を FE のカーネルの外 (作業用サブカーネルと URLSubmit の非同期通信) で行うか。Automatic はフロントエンドがあるときだけ行い、True は常に行い、False は従来どおり同じカーネルで続けて実行する。ジョブ開始時に判定して固定する。
行うときは、1 応答の複数のツール呼び出しを 1 件ずつ別の tick で進める。横断検索の各アダプタ、メール / OOPS / KB の本体、HTML の本文抽出は作業用カーネルで行い、web の検索・取得の通信待ちは URLSubmit で行う。リリースゲート・関所・来歴の記録は従来どおりこのカーネルで行う。作業用カーネルが使えないときは、同じ仕事をこのカーネルで 1 つずつ別の tick で行い (1 つ 20 秒まで)、理由を 1 時間に 1 回だけ画面に知らせる。freeze log には toolloop-tool-start / toolloop-tool-end を残す。

### $ClaudeToolWorkerIdleMinutes
型: Number, 初期値: 30
ツールループの作業用カーネル (約 1 GB) を使い終えてから閉じるまでの分数。閉じても、次に必要になったときに起こし直す。

### ClaudeToolWorkerStatus[] → Association
ツールループの作業用カーネルの状態 <|"Phase", "Alive", "Queue", "Job", "LastBoot", "Recent"|> を返す。Phase は "Off" / "Starting" / "Booting" / "Ready" / "Busy"。

### ClaudeToolWorkerStop[]
ツールループの作業用カーネルを閉じる。積まれていた仕事は「使えない」として返り、呼び出し側が自分のカーネルで行う。起動失敗でとめていた 10 分間の禁止も解く。

### $ClaudeEvalToolIntegrations
型: List, 初期値: {"mcp/sourcevault"}
ContextPlan の ToolDefinitions ゲート (Mode -> "None") が効いている間でも LM Studio へ渡してよい integrations の許可リスト。ゲートは「mcp/exa のツールスキーマ (約31Kトークン) を ClaudeEval の通常送信で毎回送らない」ためのもので、これが無いと sourcevault まで一律に締め出されパレットの対話セルから MCP がまったく使えなくなる。{} にすると従来どおり全抑止。個別呼び出しの Integrations -> {...} はこのゲートより優先される。

### $ClaudeCloudToolLoop (2026-09-08)
型: Automatic | True | False (既定 Automatic = SourceVault ロード時に zai / kimi で有効、openai では無効)。OpenAI 互換クラウド provider (zai / kimi、True のときは openai も) にも同じループを回すが、モデルに見せる・実行できるツールは **`$ClaudeCloudToolLoopTools` のみ** (既定 `{"sourcevault_directives", "sourcevault_directive_body"}` = CLAUDE.md/rules/skills、PrivacyLevel 0.0)。SourceVault のデータツール (メール・セッションログ・ノート) はスキーマにも載らず、実行時の許可リスト (`iExecSourceVaultToolCall`) でも拒否される。ディレクティブ一覧の絶対パスはクラウド向け結果から除去する。同期 (`iQueryViaAPI` の openai/zai/kimi 分岐)、非同期 fallback (`iStartFallbackAsync`)、RT-Async (`QueryProviderAsync`) の 3 経路で有効。ツールループの往復には `SystemPrompt` オプションを `role:"system"` として載せられる。

2026-12-23: Automatic では openai を外した。OpenAI の Chat Completions は、推論モデルにツール定義を付けると既定の `reasoning_effort` と衝突するとして HTTP 400 を返す (gpt-6.3-astra で確認。このモデルは `none` を受け付けない)。openai はツールなしの送信 (`iQueryOpenAIAPI` / PS1) になり、ツールを使えないのでディレクティブは本文がプロンプトに入る (`iDirectiveToolAccessQ` が False)。`True` にすると openai でも従来どおりループを回す。

### $ClaudeCloudToolLoopTools
型: List, 初期値: {"sourcevault_directives", "sourcevault_directive_body"}
クラウド API ツールループ ($ClaudeCloudToolLoop) でモデルに公開するツール名リスト。既定は CLAUDE.md/rules/skills 取得ツールのみ (PrivacyLevel 0.0)。SourceVault のデータツール (メール等) はここに列挙されない限りスキーマにも実行許可にも載らない。

### $ClaudeLocalToolLoopTools
型: List, 初期値: {22 件のツール名}
ローカル OpenAI 互換プロバイダー (llamacpp / freetoken / lmstudio) がクライアント側ツールループで見て呼べる SourceVault MCP ツール名の明示 allow-list。読み取り専用の 21 件に sourcevault_web_search を加えた 22 件で構成される。外向き通信・永続書込・実行・権限変更のツール (deposit、feedback_submit、submit_web_search、web_search、slidedeck、request_access など 8 件) は除外される。sourcevault_web_search の問い合わせは SourceVault の webguard を通り、結果は UNTRUSTED 境界でモデルに渡される。クラウドプロバイダーには $ClaudeCloudToolLoopTools が使われる。

### $ClaudeGroundingCheck
型: True | False, 初期値: True
ローカル LLM のツールループで裏付けの検査を行うか。依頼文 (利用者が入力した部分) が外部の事実を求めているのに、ウェブで確かめた根拠が 1 件も無いまま回答が返ったとき、1 回だけモデルに差し戻す ($ClaudeGroundingSendBack)。それでも根拠が無ければ回答の先頭に「外部で未確認」の印を付ける ($ClaudeGroundingNotice)。外部の事実を求めているかは決まった規則で判定する (ウェブ・インターネットで調べる依頼、時刻表・料金・営業時間・学年暦など時点で変わる公開の事実)。検索の障害・機密を読んだ会話で外部検索が使えないときは差し戻さず、印だけを付ける。結果は $ClaudeLastGrounding。依頼文がウェブのホストを名指ししてその中身を求めているとき (規則 NamedHost) は、そのホストを取得したかも見る。一度も開こうとせずに別のホストの資料で答えたら 1 回差し戻し、開けなかったホストは印に書く。

### $ClaudeGroundingSendBack
型: True | False, 初期値: True
裏付けの無い回答を 1 回だけモデルに差し戻すか。False なら差し戻さず、印を付けるだけ。

### $ClaudeGroundingClaimCheck
型: True | False, 初期値: True
回答の中身を、取得した資料と照合するか (G2・G3)。G2: 回答の数値・日付・時刻・地名 (都道府県と市) が、検索結果・取得したページ・内部の資料・依頼文・プロンプトに出てくるかを文字で照合する。照合できた 4 件以上のうち、資料にあるものが半分に満たなければ判定を Partial に下げる (差し戻しはしない)。G3: 回答が挙げた URL が、検索結果・取得したページ・依頼文に出たものかを見る。出ていない URL があれば判定を Partial に下げ、差し戻しの枠が残っていれば 1 回だけ差し戻す。結果は回答の先頭の印と $ClaudeLastGrounding の ClaimsChecked / ClaimsSupported / Cited / CitedVerified に出る。False なら V3 の判定 (G1) のまま。

### $ClaudeGroundingNotice
型: "All" | "Problems" | None, 初期値: "All"
裏付けの検査の結果を回答の先頭に書き添えるか。"All" = 未確認のときも、ウェブの資料を取得して作成したときも書く。"Problems" = 未確認のときだけ書く。None = 書かない (結果は $ClaudeLastGrounding に残る)。

### $ClaudeLastGrounding
型: Association | None
直近の裏付けの検査の記録。Status・Needs・Rule・Searches・SearchesWithResults・SearchesEmpty・SearchesRefused・BackendFailures・Fetched・FetchFailed・Hosts・Internal・SentBack・RequestHosts・RequestHostsOpened・RequestHostsFailed・RequestHostsNotOpened・FallbackSearches・PartialReason・ClaimsChecked・ClaimsSupported・Cited・CitedVerified・FetchRefused・AtUTC を持つ。Status は Grounded (ウェブの資料を取得した) / Partial (PartialReason: InternalOnly = 内部の資料だけ、CitationsNotSeen = 挙げた URL に見ていないものがある、ClaimsNotInSources = 数値・日付・地名の半分以上が資料に無い) / Ungrounded (根拠なし) / BackendUnavailable (検索の障害) / WebNotAvailable (この会話では外部検索が使えない)。RequestHosts は依頼文が名指ししたホスト。検索語や本文は含まない。FallbackSearches は通常の検索サービスが使えず予備の経路で結果を得た検索の回数。

### $ClaudePreflightCheck
型: True | False, 初期値: True
ツールループに依頼を投入する前に、依頼に要る能力が今の会話で使えるかを確かめるか。確かめるのは外部の検索と取得。依頼文がウェブの事実を求めているか (裏付けの検査と同じ規則)、ツールの一覧に検索があるか、会話が機密を読んでいるか、検索サービスが直近に障害だったかを調べる (通信しない)。結果は最初のメッセージの末尾に「この会話で使えるもの」として短く書き添える (依頼文のあるループだけ)。使えない能力があるときは、その部分は「確認できなかった」と答えるよう依頼に明記し、所有者には状態欄に 1 行で知らせる。False で検査も書き添えもしない。結果は $ClaudeLastPreflight。

### $ClaudeLastPreflight
型: Association | None
直近の投入前の検査の記録。Outcome・HasRequest・NeedsWeb・Rule・WebSearch・WebFetch・Stage・Backend・AtUTC を持つ。Outcome は NoRequest (依頼文の無いループ) / NotNeeded (ウェブの事実を求めていない) / Sufficient (使える) / Degraded (通常の検索が障害で予備の経路で調べる) / Insufficient (この会話では使えない)。WebSearch は Available / Fallback / Unavailable (障害で予備の経路も無い) / Restricted (機密を読んだ会話) / NoTool (ツールが渡されていない)。依頼文や検索語は含まない。

### $ClaudeResearcher
型: True | False, 初期値: True
機密を読んだ会話 (段 2) で検索が使えず、依頼がウェブの事実を求めているとき、調べる係を走らせるか。V11 (2026-11-14) から段 2 の検索は既定で大手の検索エンジンだけに送って通す (方針 PrivateStageSearch "EnginesOnly")。調べる係が走るのは、方針を "Deny" にして段 2 の検索を止めたときだけ (予備の経路)。調べる係は同じモデルの別のツールループで、入力は利用者が入力した依頼文だけ (会話の履歴・ノートブックの中身・ツールの結果は渡さない)。使えるツールはウェブ検索とページの取得だけで、機密を読むツールは持たない。走るのは 1 つの依頼に 1 回。依頼文そのものが機密のときは走らない。False で使わない。結果は $ClaudeLastResearch。

### $ClaudeResearcherMaxRounds
型: Integer, 初期値: 4
調べる係のツールの往復の上限。上限に達したら、ツールなしでもう 1 往復してメモを書かせる。

### $ClaudeLastResearch
型: Association | None
直近の調べる係の記録。Outcome・When・Searches・SearchesWithResults・Fetched・Hosts・BackendFailures・SearchesRefused・NotesChars・NotesFrom・Rounds・Seconds・Error・AtUTC を持つ。Outcome は Notes (メモを得た) / NothingFound (検索したが結果が無い) / Failed (モデルの応答を得られない)。When は Start (会話の開始時) / EnteredRestrict (途中で機密を読んだ直後)。NotesFrom は Model (モデルが書いたメモ) / RawResults (メモが空で検索結果の抜粋を渡した)。走らせなかったときは <|Outcome -> Skipped, Why|> (Why は RequestPrivate = 依頼文そのものが機密、など)。依頼文・検索語・メモの本文は含まない。

### ClaudeEffectiveDirectiveLevel[] → Association
現在のターンが受ける DirectiveLevel (Minimal/Standard/Full, ClaudeDirectives) とその根拠、実効モデル (`$iClaudeEvalCurrentModelSpec` → privacy 要求レベル ≥0.5 なら `$ClaudePrivateModel` → `$ClaudeModel`)、ツールによるディレクティブ取得可否 (`ToolAccess`)。`iClaudeSysPrompt[]` は 2026-09-08 からこの実効モデル (タプル) で投影する (旧版は `ToString[$ClaudeModel]` の `"{lmstudio, qwen3.8-27b}"` を能力表に渡していて常に不一致だった)。

## ディレクティブ管理 (CLAUDE.md)

### ClaudeAddDirective[target, description, opts]
CLAUDE.md または指定スキルファイルに、description の内容を LLM に生成させて追加する。元ファイルは自動バックアップされる。
→ True | $Failed
Options: DryRun -> False

### ClaudeRestoreDirective[target]
target ("CLAUDE.md" またはスキル名) をバックアップから復元する。
→ True | $Failed

### ClaudeListDirectives[]
現在のディレクティブ一覧を表示する。
→ Dataset

### ClaudeUpdateDirective[]
ノートブックのコンテキスト (直前の議論内容等) を参照してディレクティブを更新する。
→ True | $Failed

### ClaudeUpdateDirective[text]
text の指示に従ってディレクティブを更新する (「上で議論されている内容を反映して」等の参照指示も可)。
→ True | $Failed

### ClaudeDirectiveBackupDataset[]
ディレクティブのバックアップ履歴を Dataset として返す。ClaudeUpdateDirective / ClaudeAddDirective 実行時に自動保存される。
→ Dataset

### ClaudeSyncDirectives[dir]
Claude Directives ソースフォルダの内容を dir (CLAUDE.md / rules / skills を含む対象ディレクトリ) に同期する。
→ True | $Failed
例: ClaudeSyncDirectives["C:\\Users\\user\\Claude Directives"]

### ClaudeShowAccessConfig[]
現在のアクセス設定 ($ClaudeAccessibleDirs、権限、生成される settings.json 等) を表示する。
→ Null

## クラウド送信プリフライト
LLM へのクラウド送信前に何が送られるかを監査・制御するシステム。外部パッケージ (SourceVault 等) が $ClaudeCloudSendPreflightContextResolver にフックを登録して使用する。

### ClaudeCloudSendPreflightDecision[provider, payload, opts]
コンテキスト context に対するクラウド送信プリフライト判定を返す。ペイロード中のノートブックパスを NBAccess`NBFileSpec[..., "IncludeProjections"->True]["CloudSendAllowed"] と照合する。送信は行わない。
→ Association (decision, route, reason)
Options: "URL" -> Automatic

### ClaudeCloudSendPreflightError[decision]
プリフライト Deny 判定を、クラウド API 呼び出しガードと同じ形式のエラーテキストに整形する。
→ String

### ClaudeCloudSendPreflightFailure[decision]
プリフライト Deny 判定を Failure[...] オブジェクトに変換する (送信は行わない)。
→ Failure

### ClaudeCloudSendPreflightGuardDryRun[provider, payload, opts]
実際のクラウド API 呼び出しガードと同じ判定ロジックをドライラン実行する。ブロックされる場合は Failure[...]、許可される場合は <|"Decision"->"Permit", "WouldSend"->True|> を含む Association を返す。
→ Association | Failure
Options: "URL" -> Automatic

### ClaudeCloudSendPreflightAudit[payload, opts]
ペイロード中のノートブックパスについて、NBAccess プロジェクションフィールドごとの詳細と集計プリフライト判定を含む監査レポートを返す (送信は行わない)。
→ Association
Options: "Provider" -> "anthropic", "URL" -> Automatic

### ClaudeCloudSendPreflightLog[]
$ClaudeCloudSendPreflightLog の直近エントリを返す。プロンプト・ペイロード本文は記録されない。
→ List[Association]

### ClaudeCloudSendPreflightLogClear[]
$ClaudeCloudSendPreflightLog をクリアする。
→ Null

### ClaudeCloudSendPreflightLogSummary[opts]
$ClaudeCloudSendPreflightLog のサマリー(件数、ルート分布、失敗数) を返す。
→ Association
Options: "IncludeEntries" -> False

### ClaudeCloudSendPreflightFailureCell[failure]
プリフライト Deny の Failure (タグ NBCloudSendNotAllowed) を、provider・拒否/許可パス・privacy level・理由クラスを示す枠付きボックスとしてノートブックに表示する (payload 本文は表示しない)。
→ Null

### ClaudeCloudSendPreflightLogDataset[opts]
永続化ログファイル ($ClaudeCloudSendPreflightLogFile) または In-memory ログから全エントリを Dataset として返す。
→ Dataset
Options: "Columns" -> Automatic ("Columns"->All で全フィールド表示)

## パッケージ操作補助

### ClaudeCheckSeparation[target, opts]
パッケージソースを NBAccess`NBAuditPackageSource (構文木) で検査し、NBAccess 分離 (SEP-)・認証情報 (CRED-)・プライバシーレベル (PRIV-)・アクセスレベル (ACC-) の規則違反を表示して返す。LLM は使わない。waiver (`(* :PolicyWaiver: RULE-ID 理由 *)`) の付いた検出は含めない。target: パッケージ名 (主ソース + 補助モジュール <pkg>_*.wl) | Paclet 名 (Kernel/*.wl) | .wl ファイルパス | そのリスト | All ($packageDirectory 直下の全 .wl)。SEP- 規則は $NBSeparationIgnoreList 登録パッケージ (NBAccess, NotebookExtensions) には適用しない。解析できなかった範囲は「検査できていない」と表示する。結果は ClaudeFixSeparation 用にキャッシュされる。表で確認・修正するには ClaudeSeparationView[target] (ClaudePackageManager.wl)、規則の一覧は NBAccess`NBAuditPackageSourceRules[]。
→ {<|"file" -> path, "violations" -> {<|"line", "code", "violation" (規則 ID), "description", "severity" ("Error"|"Review")|>...}|>...} | $Failed (ファイルなし・検査失敗)
Options: Fallback -> False
実行のたびに実行記録を 1 件残す (ClaudeSeparationRuns 参照)。中断 (Abort) も記録してから中断を伝える。

### ClaudeFixSeparation[target, opts]
分離違反をファイル全文の LLM 書き直しで修正する旧来の関数。通常は ClaudeSeparationView の違反ごとの修正案を使う。ClaudeCheckSeparation の結果がキャッシュにあれば利用し、なければ先に検査する。target がファイルパスならバックアップを作って元ファイルを修正、パッケージ名なら ClaudeUpdatePackage を呼ぶ (非同期に進むので記録は「委譲」)。
ファイルを書き換える場合 (2026-11-01):
- バックアップは $packageDirectory 内のファイルなら `bak/<名前> - <時刻> sepfix.<拡張子>` に置く (以前は隣に `<名前>_orig<時刻>.wl` を置き、All の検査対象に紛れ込んでいた)。それ以外のファイルは従来どおり隣に置く。
- 書き込む前に、応答が元と同じ内容でないか、元にある EndPackage[] が消えていないか (途中で切れた応答)、構文解析できない範囲が元より増えていないかを確かめ、当てはまれば書き込まない。
- 書き込みは一時ファイル経由。修正前後の違反数とバックアップ (修正前後のハッシュ付き) を実行記録に残し、ClaudeSeparationRunRestore で戻せる。
→ Null | $Failed
Options: Fallback -> False

### ClaudeSeparationRunStart[kind, target, opts]
分離検査 (kind "Check") または修正 ("Fix") を実行記録つきで始め、RunId を返す。"Mode" -> Automatic のとき、パッケージ 1 つやファイルの検査はこのカーネルで、全体検査 (All) とファイルの修正は外部 wolframscript ワーカーで実行する (ライセンス席が 1 つ要る。docext と同じ席ゲート + supervisor + done.json の形)。外部実行中もカーネルは塞がず、終わると "Notebook" のノートブックに知らせる。席が無いとき、検査はこのカーネルで続け、修正は Failure["NoSeat", ...] を返す。パッケージ名での修正 (ClaudeUpdatePackage へ委譲) はこのカーネルでだけ実行できる。同じ対象・同じ種類の実行、または同じファイルの修正が進行中なら Failure["AlreadyRunning", ...]。ClaudeSeparationRunStart[kind] は対象をダイアログで選ばせ (検査はパッケージ・All・ファイル、修正はファイル + 確認)、席が無いときはこのカーネルで実行するか尋ね、失敗はダイアログで知らせる。
→ String (RunId) | Failure | $Canceled
Options: "Mode" -> Automatic ("Foreground" | "Background"), "Caller" -> "Direct" (記録に残す呼び出し元), "Notebook" -> Automatic (知らせを書くノートブック。None で書かず、このカーネルでの実行でも Print と見出しを出さない), Fallback -> False
例: ClaudeSeparationRunStart["Check", All], ClaudeSeparationRunStart["Fix", "C:\\path\\to\\file.wl"]

### ClaudeSeparationRuns[n, opts]
ClaudeCheckSeparation / ClaudeFixSeparation の実行記録を新しい順に最大 n 件 (既定 50) 返す。直接呼んだ実行も、外部ワーカーの実行も、修正の中で走った検査 (親の RunId 付き) も含む。記録はマシンごとに `$UserBaseDirectory/ClaudeRuntime/separationruns/<RunId>/` (run.json 開始情報、status.json 途中経過とバックアップ、done.json 結果、result.json 検査結果、restore.json 巻き戻し) に残り、各ファイルの書き手は実行したプロセスだけ。古い記録は 180 日・300 件を超えた分を終了済みのものから消す。終了時に SIEM spool へ "SeparationRun" を送る (SystemDoctor の診断ログに取り込まれる)。
各行: "RunId", "Kind" ("Check"|"Fix"), "Target", "Mode" ("Foreground"|"Background"), "Caller", "State", "Outcome", "StartedAt" (DateObject), "DurationSeconds", "Files", "Violations", "Errors", "Phase", "ParentRunId"
State: "Running" | "Done" | "Failed" | "Aborted" | "Cancelled" | "Delegated" | "NotStarted" | "Abandoned" (終了記録が無いまま実行プロセスが消えたもの。プロセス名と起動時刻で PID の再利用を見分ける)
Outcome (修正): "Written" | "NoViolations" | "Skipped" | "Rejected" | "Delegated" | "LLMFailed" | "CheckFailed" | "NotFound" | "BackupFailed" | "WriteFailed" | "WorkerDied" | "Cancelled" | "NoSeat" | "SpawnFailed" | "Abandoned"
→ {Association...}
Options: "Kind" -> All, "Cheap" -> False (True でプロセスを照会せず経過時間だけで状態を判定)
例: Dataset[ClaudeSeparationRuns[20]]

### ClaudeSeparationRunInfo[runId]
1 実行の記録をすべて返す。
→ <|"Run", "Status", "Done", "State", "Dir", "Launcher", "Result" (検査結果。ClaudeCheckSeparation の戻り値と同じ形), "Restore"|> | Failure["NotFound", ...]

### ClaudeSeparationRunCancel[runId]
外部で実行中の分離検査・修正を止め (wolframscript とその子プロセスを taskkill /T で終了。プロセス名と起動時刻が記録と合うものだけ)、記録を "Cancelled" で閉じてライセンス席を返す。実行プロセスが消えた "Abandoned" の記録は、これで閉じる (SystemDoctor の警告が消える)。別のカーネルのノートブックで実行中のものは止められない (そのノートブックで評価を中断する)。
→ <|"Status" -> "Cancelled" | "Closed", "RunId", ...|> | Failure

### ClaudeSeparationRunRestore[runId, opts]
ファイルを対象にした ClaudeFixSeparation の実行が書き換えたファイルを、実行前のバックアップに戻す。戻す前に今のファイルを bak/ (パッケージ外なら隣) へ保存する。修正後にファイルが変わっていれば戻さない。巻き戻しは restore.json に記録し、2 回目は断る。パッケージ名での修正は対象外 (ClaudeUpdatePackage の履歴を使う)。
→ <|"Status" -> "Restored" | "Partial", "RunId", "Items" -> {<|"File", "Backup", "Status", "PreRestore", "Result"|>...}|> | Failure["ModifiedSinceFix" | "NoBackup" | "BackupMissing" | "AlreadyRestored" | "StillRunning" | "NotAFix", ...]
Options: "Force" -> False (True で変更済みでも戻す・巻き戻し済みでもやり直す)

### ClaudeSeparationRunsView[opts]
実行記録の一覧を表で表示する。行ごとに [詳細] (記録の中身・ファイルごとの違反・規則ごとの件数・バックアップ・ワーカーのログ末尾・記録フォルダを開くボタン)、[表で開く] (検査結果を ClaudeSeparationView で。ファイルは読み直す)、[中止]、[閉じる] (Abandoned)、[元に戻す] を出し、上部の [検査…] [全体検査] [修正…] で新しい実行を始める。自動更新はしない ([更新] で描き直す。常駐 Dynamic で FE を塞がないため)。
→ DynamicModule | NotebookObject ("OpenWindow" -> True)
Options: "MaxRows" -> 40, "OpenWindow" -> False (True で別ウインドウに開く。前に開いたウインドウは閉じる)

### ClaudeSeparationHealthProbe[]
SystemDoctor の probe (SourceVault_diagnostics が "Separation" として登録する)。記録ファイルだけを読み、プロセスは照会しない。閉じられていない Abandoned の実行があれば Health "Degraded" / "SeparationRunAbandoned"、24 時間以内に失敗した実行があれば "Degraded" / "SeparationRunFailed"、それ以外は "OK" ("NoRuns" / "OK")。結果は 60 秒キャッシュする。
→ <|"Health", "ReasonCode", "Message", "Running", "Abandoned" (RunId のリスト), "FailedLast24h", "LastCheck" -> <|"RunId", "Target", "AtUTC", "Violations", "Errors"|> | None|>

### ClaudeCommand["/command"]
Claude Code CLI のスラッシュコマンド (/help, /permissions, /model, /config, /version, /doctor, /login, /logout, /status 等) を実行する。未知のコマンドは CLI にそのまま渡す。
→ String | $Failed
例: ClaudeCommand["/compact"], ClaudeCommand["/status"]

### ClaudePrepareCommit[opts]
Git コミット用のメッセージを自動生成して表示する。変更サマリーを収集してフォーマットする。
→ String (コミットメッセージ)
Options: Fallback -> False, Owner -> Automatic, Repository -> Automatic, Branch -> Automatic, BaseBranch -> Automatic, DryRun -> False

補足: ClaudeUpdatePackage / ClaudeCreatePackage / ClaudeConvertToPaclet / ClaudeBackupDataset / ClaudeRestorePackage / ClaudeUpdatePackageHistory / ClaudeMigrateBackupHistory / ClaudeBuildTransactionAdapter / ClaudeUpdatePackageViaRuntime 等のパッケージ編集系関数は ClaudePackageManager.wl へ移管済み (エイリアス経由で claudecode からも引き続き呼び出し可能)。それらの詳細は ClaudePackageManager 側の api.md を参照する。

## Markdown / Mermaid
markdown 文字列をノートブックセル・新規ノートブック・インライン表示に変換する共通コンバータ群。spec-impl / workflow-catalog / commit-safety の各レンダラーが内部で共通利用する正準実装。

### MarkdownToCells[md, opts]
markdown 文字列をノートブック Cell 式のリストに変換する (見出し、箇条書き/番号リスト、コードフェンス、GFM パイプテーブル、画像、mermaid フローチャート)。markdown → cells 変換の正準実装。
→ List[Cell]
Options: "HeadingStyles" -> {"Subsection","Subsubsection","Subsubsubsection","Subsubsubsection"} (#/##/###/#### 用スタイル), "DefaultMode" -> "Para" ("Para" | "Code"; "Code" はフェンスなしテキストを単一 Input セルにする), "TeXMath" -> Automatic (True で $...$ / $$...$$ / \(...\) / \[...\] を TeX の式として読んでインライン数式に。"Typeset" なら式として読まずに書かれたとおり組む (F(x) が F[x] に、E が ⅇ にならず、[0,1] や |x| も組める) ので文章向き。どちらでも式として読めないものは書かれたとおり組む), "CleanInline" -> Automatic (True で **太字**/__下線__/`code` マーカーを除去), "InlineMarkup" -> False (True で **太字** を太字、`code` を等幅にする。マーカーを消す代わりに装飾する), "MermaidGraphs" -> Automatic (True で ```mermaid``` ブロックを MermaidGraph 経由の Graph 出力セルに), "UntaggedCodeStyle" -> "Program" ("Program" | "Input"、タグなし ``` ブロック用), "Tables" -> Automatic (True で | a | b | 形式を Dataset 出力セルに), "TableStyle" -> "Dataset" ("Dataset" | "Grid" | "Text"), "Images" -> Automatic (True で ![alt](path) を埋め込み、末尾の pandoc 属性 {width=6.1in}/{height=7.0in} 等 (in/cm/mm/pt/px) に対応), "BaseDirectory" -> Automatic (相対画像パスの基準ディレクトリ。Automatic はソースファイルのディレクトリ、なければ NotebookDirectory[]), "MaxImageWidth" -> 600 (埋め込み画像の表示幅上限 (ポイント)。None で自然サイズ)

### MarkdownToNotebook[md, opts]
markdown ファイルまたは文字列を CreateDocument 経由で新規ノートブックに展開する。単一行文字列で既存の .md/.markdown/.txt ファイルを指す場合はファイルパスとして扱う (ノートブックディレクトリ基準でも解決)。相対画像パスはファイル自身のディレクトリを基準に解決する。
→ NotebookObject | Notebook[...] (フロントエンドなし時)
Options: MarkdownToCells と同じ + "WindowTitle" -> Automatic
例: MarkdownToNotebook[File["report.md"]]

### MarkdownDisplay[md, opts]
markdown 文字列 (または File[path]) をインライン表示可能な式としてレンダリングする (パイプテーブルは Dataset に、画像・mermaid フローチャートは描画、見出し・リストはスタイル保持)。新規ノートブックを開かず現在のノートブック内で markdown を確認したい場合に使う。
→ 表示可能な式
Options: MarkdownToCells と同じ

### MarkdownWriteCells[md, opts]
markdown 文字列 (または File[path]) を MarkdownToCells で変換し、評価セルの直下に結果セルを書き込む。CreateDocument で新規ノートブックを開かず (MarkdownToNotebook)、値として式を返すのでもなく (MarkdownDisplay)、現在のノートブックに直接セルを追記したい場合に使う。
→ Integer (書き込んだセル数)
Options: MarkdownToCells と同じ
例: MarkdownWriteCells[md]; MarkdownWriteCells[md, nb]

### MermaidGraph[src, opts]
mermaid フローチャート ("flowchart TD", "graph LR" 等) をパースし、枠付きノードラベル・エッジラベル・宣言方向に従ったレイヤーレイアウトを持つ Graph を返す。src は生 mermaid テキスト、```mermaid フェンスブロック、または File[path]。対応ノード形状: [..], (..), ((..)), {..}, ([..]), [[..]], {{..}}, >..]。対応エッジ: -->, ---, -.->, ==>, <-->, -->|label|, A -- label --> B、A --> B --> C のチェーン、& による fan-in/out。ラベル中の \n や <br> は改行になる。%% コメントおよび subgraph/class/style/click 行は無視される。追加オプションは Graph に渡され既定値を上書きする。パース不能な場合は MermaidGraph::noparse を発行し $Failed を返す (MarkdownToCells はその場合プレーンな "Program" セルにフォールバックする)。
→ Graph | $Failed

## NBFileTranslate / ClaudeProcessFile

### NBFileTranslate[inputPath, outputPath, opts]
ノートブックファイル inputPath を LLM で翻訳し outputPath に保存する。公開セルは $ClaudeModel (iClaudeQueryRaw)、機密セルは $ClaudePrivateModel で処理する confidential-aware な実装。
→ True | $Failed
Options: "TargetLang" -> "English", "SkipConfidential" -> False, "Verbose" -> True

### ClaudeProcessFile[prompt, inputPath, outputPath, opts]
ノートブックファイル inputPath の各セルを prompt の指示で LLM 処理し outputPath に保存する。内部で LLMGraphDAGCreate ベースの並列処理エンジンを使用する (公開セルは CLI 経由、機密セルは private モデル経由、最後に merge)。
→ String (バックグラウンドジョブ id)
Options: "Threshold" -> 0.5

## LLMGraph

### NotebookLLMGraph[nb]
ノートブック nb の LLMGraph (セル間依存グラフ) オブジェクトを取得または作成する。
→ Association

### NotebookLLMGraphBuild[nb, opts]
ノートブックの LLMGraph を構築または再構築する。
→ Association

### NotebookLLMGraphPlot[nb, opts]
LLMGraph を視覚化する。
→ Graphics
Options: "Detail" -> False, "SplitHistoryChain" -> True, "OrderByTime" -> False, "HiddenEdgeTypes" -> Automatic

### NotebookLLMGraphNodes[nb]
LLMGraph のノード一覧を返す。
→ List

### NotebookLLMGraphValidate[nb]
LLMGraph の整合性を検証する。
→ Association

### NotebookLLMGraphFetchResponse[nb, nodeId]
指定ノードの LLM 応答を取得する。
→ String | Missing

### NotebookLLMGraphSubSteps[nb, nodeId]
指定ノードのサブステップを返す。
→ List

### NotebookLLMGraphFetchL2[nb, nodeId]
L2 (詳細化レイヤー) の応答を取得する。
→ String | Missing

### NotebookLLMGraphErrors[nb]
LLMGraph のエラーノード一覧を返す。
→ List

### NotebookLLMGraphUpdateL2Status[nb, nodeId, status]
L2 ステータスを更新する。
→ True | $Failed

### NotebookLLMGraphPlotL2[nb, opts]
L2 グラフを視覚化する。
→ Graphics

### NotebookLLMGraphRerun[nb, nodeId, opts]
指定ノードを再実行する。
→ Null
Options: Model -> Automatic, "CascadeInvalidate" -> True, "DryRun" -> False, "Verbose" -> True

### NotebookLLMGraphInvalidateDownstream[nb, nodeId]
指定ノードの下流ノードを無効化する。
→ Null

### NotebookLLMGraphSummary[nb]
LLMGraph のサマリー情報を返す。
→ Association

### NotebookLLMGraphExtractThread[nb, nodeId]
ノードからスレッド (会話履歴チェーン) を抽出する。
→ Association

### NotebookLLMGraphApplyThread[thread, newTarget, nb, opts]
抽出したスレッドを newTarget ノードに適用する (dry-run/step-by-step 対応)。
→ Null
Options: "DryRun" -> False, "StepByStep" -> False, "SessionTag" -> Automatic, "Verbose" -> True

以下は Phase R-6 で外部パッケージ (ClaudeStateGraph 等) からの参照用に Public 化された LLMGraph 内部ヘルパー:

### iLLMGraphGetCached[nb]
LLMGraph キャッシュから nb のグラフを取得する。
→ Association | Missing

### iSaveNotebookLLMGraph[nb, graph]
LLMGraph を $iLLMGraphCache に保存する。
→ Null

### iNewLLMNode[opts]
新規 LLMGraph ノード Association を生成する。
→ Association

### iNewNotebookLLMGraph[nb]
新規 LLMGraph Association を生成して nb に関連付ける。
→ Association

### iLLMGraphMergeTwoGraphs[g1, g2]
2 つの LLMGraph をマージする。
→ Association

### iLLMGraphFlush[nb]
nb の LLMGraph キャッシュをフラッシュする。
→ Null

### iLLMGraphNode[opts]
LLMGraph ノードを解決・生成する内部ヘルパー。外部パッケージ参照用に Public 化されている。
→ Association

### $iLLMGraphCache
型: Association
LLMGraph のインメモリキャッシュ。ノートブックオブジェクトをキーとして LLMGraph Association を保持する。外部パッケージから直接参照する場合は iLLMGraphGetCached / iSaveNotebookLLMGraph 経由を推奨。

### $iLLMGraphCacheNB
型: Association
LLMGraph キャッシュのノートブック参照インデックス。

## LLMGraphDAG
タスクの有向非循環グラフを共有スケジューラ (共有 polling tick) 上で非同期実行する低レベルフレームワーク。ClaudeProcessFile / NBFileTranslate 等が内部でこの上に構築されている。

### $LLMGraphMaxConcurrency
型: Integer
LLMGraphDAG / LLMGraphExecute の同時実行ノード数上限。

### $LLMGraphAutoStopThreshold
型: Integer
LLMGraphDAG が連続失敗等を検知して自動停止するまでの閾値。

### $LLMGraphDAGStallSeconds
型: Number
LLMGraphDAG ノードが「停滞」と判定されるまでの無進捗秒数。

### $LLMGraphDAGMaxJobSeconds
型: Number
LLMGraphDAG ジョブ全体の最大実行秒数上限。超過したジョブは失敗扱いになる。ツールループノード (URLSubmit ベース) も lifetime/stall kill 時に対応する URLSubmit タスクごと TaskAbort+TaskRemove される。

### LLMGraphDAGCreate[spec] → String (jobId)
DAG ベースの非同期ジョブを作成し起動する。spec (Association) のキー: "nodes" (Association, nodeId -> ノード仕様 <|"status","dependsOn",...|>)、"taskDescriptor" (ノード種別ごとの実行ハンドラ定義)、"nb" (省略時は EvaluationNotebook[])、"onComplete" (完了時コールバック、省略可)、"context" (ノード共有コンテキスト、省略可)。より簡便な入口としては LLMGraphExecute を推奨。

### LLMGraphDAGStatus[jobId]
DAG の実行ステータスを表示する。
→ Dataset

### LLMGraphDAGCancel[jobId]
DAG の実行をキャンセルする (running ノードを kill しジョブを削除)。
→ jobId | $Failed

### LLMGraphDAGStop[jobId]
DAG の実行を停止する (running ノードを kill して failed マーク。done ノードの結果とジョブ自体は保持され、LLMGraphDAGRetry で failed ノードのみ再実行可能)。
→ Association | Missing["JobNotFound", jobId]

### LLMGraphDAGRetry[jobId]
失敗した DAG ノードを再試行する。
→ True | $Failed

### LLMGraphDAGRebuild[jobId, replacements]
DAG を replacements で置き換えて再構築し実行を再開する。
→ String (新 jobId)

### LLMGraphDAGFindByContext[key, value]
コンテキストの key/value から DAG を検索する。
→ String (DAG id) | Missing

### LLMGraphDAGFindByContext[key, value, "Cancel"]
該当する DAG を検索してキャンセルする。
→ String | Missing

### LLMGraphDAGInspect[jobId]
DAG の詳細情報を表示する。
→ Association

### LLMGraphDAGInspect[jobId, "Summary"]
DAG のサマリー情報のみを表示する。
→ Association

### LLMGraphDAGMarkFailed[jobId, nodeIds, reason]
DAG の指定ノード群を失敗マークする。reason の既定は "Manual"。
→ True | $Failed

### LLMGraphDAGSnapshot[jobId, opts]
DAG のスナップショットを $ClaudeSnapshots 配下に保存する。
→ String (スナップショットディレクトリ)
Options: "AuxiliaryState" -> <||>, "IncludeFullGraph" -> False, "IncludePrivate" -> False

### LLMGraphDAGRestore[snapDir, opts]
スナップショットから DAG を復元する。
→ String (DAG id)
Options: "MergeGraphTo" -> None

### LLMGraphDAGRestore[snapDir, "Resume"]
スナップショットから DAG を復元し実行を再開する。
→ String (DAG id)

### LLMGraphDAGListSnapshots[]
保存済みスナップショット一覧を返す。
→ Dataset

### LLMGraphDAGPlot[jobId]
DAG を視覚化する。jobId の代わりに raw job Association (キー "nodes" を持つ) を渡すことも可能 (一時ジョブとして登録して描画後クリーンアップ)。
→ Graphics

### LLMGraphDAGMergeHistory[snapDir, nb]
スナップショットの履歴を NotebookLLMGraph にマージする。
→ Null

### LLMGraphExecute[job, opts]
LLMGraph ジョブ (Association) を非同期実行する。ジョブIDを即座に返す (1秒間隔ポーリング)。
→ String (jobID)
Options: PromptTemplate -> "`content`", Model -> Automatic, "Timeout" -> Automatic, "Verbose" -> True, "WriteToNotebook" -> False, "OnChunkDone" -> (Nothing&), "OnJobDone" -> (Nothing&)

### LLMGraphExecute[input, typeName, opts]
input と typeName からジョブを構築して実行する (簡易入口)。
→ String (jobID)
Options: LLMGraphExecute[job, opts] と同じ

### LLMGraphExecuteStatus[jobID] → Association
LLMGraphExecute のステータスを返す。キー: JobID, WaveIdx, TotalWaves, TotalChunks, Pending, Running, Done, Failed, ElapsedSecs。

### LLMGraphExecuteCancel[jobID]
LLMGraphExecute のジョブをキャンセルする。
→ True | $Failed

## ランタイム
ClaudeRuntime` (別パッケージ) 上に構築された、承認ゲート付きマルチターン実行ブリッジ。

### $UseClaudeRuntime
型: Boolean
True で ClaudeQuery / ClaudeEval 等がランタイムブリッジ (ClaudeStartRuntime 等) 経由の実行に切り替わる。False (既定) では従来の直接クエリ経路を使う。

### $ClaudeLastRuntimeId
型: String
最後に開始/登録されたランタイムの id。ClaudeStartRuntime / ClaudeRegisterDAGRuntime 等が設定する。

### $ClaudeRoutingProviders
型: List
$UseClaudeRuntime 経由のランタイムルーティング対象となるプロバイダー名のリスト。

### $ClaudeRuntimeDisplayHook
型: Function | None
ランタイム結果の表示を差し替えるフック (public シンボル)。

### $ClaudeRuntimeAsyncExecution
型: Boolean
True でランタイムのコード実行 (NBExecuteHeldExpr 等) を ParallelSubmit 経由で非同期化する (Phase 32)。

### $ClaudeRuntimeAsyncForce
型: Boolean
$ClaudeRuntimeAsyncExecution の判定に関わらず非同期実行を強制するフラグ。

### $ClaudeRuntimeAsyncSuppressInputEval
型: Boolean
非同期コード実行時に入力セルの自動 InputEval を抑制するフラグ。2026-09-18 以降、二重実行の防止自体はこのフラグに依存しない: ランタイムが既に実行した提案コード (ConversationState の Messages / LastProposal) と一致するコードブロックは、非同期かどうかに関わらず Input セルとして書かれるだけで自動評価されない。代わりに、runtime がメインカーネルで同期実行した結果そのもの (LLM に返す redacted 文字列ではない) が、機密レベル (EvaluationPrivacy / SourceVault の評価スコープ透かし / SourceVaultPrivate ラベル / "PrivacyLevel" キー / 機密依存判定の最大値、取れなければ 1.0) をセルに焼き込んだ Output セルとして 1 回だけ表示される。生の結果はカーネル内の表示専用ストアにだけ置かれ、LLM への継続入力には入らない。(ClaudeRuntime.wl のロード時設定で $ClaudeRuntimeAsyncExecution が False 固定になって以降、旧ガードは常に素通りし、GitHubCreateRepository のような非冪等な式が 2 回実行されていた。)

### $ClaudeSyntaxRepair
型: Boolean, 初期値: True
ランタイムブリッジが、パースできない ```mathematica``` 提案コードをそのままテキストのみに縮退させてノートブックに壊れたコードを貼り付ける代わりに、行ごとの括弧欠陥一覧 (括弧の数が合っているときは、読めなくなる行と、`< |` のように割れた連想の括弧など) を添えて修復ターンとしてモデルに送り返すかどうか。また、ロード済みコンテキストに存在せず System シンボルから編集距離1のヘッド (StringEndQ のようなタイポ) も承認ダイアログではなく修復ターンに回す。修復回数はランタイムの MaxValidationRepairs 予算に制限され、使い切ったあとは従来どおりテキストとして終える (壊れたコードはノートブックに注記つきで残る)。False で 2026-08-29 以前の挙動 (即テキスト縮退/承認ダイアログ) に戻す。

### $ClaudeBuiltinCallCheck
型: Boolean, 初期値: True
ClaudeEval (ランタイムブリッジ) が書いた式の、組み込み関数の使い方と実行結果を点検するかどうか。(1) 実行前に、式を評価せずに SyntaxInformation / Options と突き合わせ、存在しないオプション名・合わない引数の数・PlotLegends -> Placed -> Right のような規則の連なりがあれば、近いオプション名と書式を添えて修復ターンに回す (ReasonClass "BuiltinCallMismatch"。1 回の依頼で 2 回まで。同じ指摘が続くときはそのまま実行する。安全判定の Deny は置き換えない)。カーネルにも式の中にも定義の無い関数 (YearFraction・FiniteQ・ImportCSV など、関数らしい名前と、よく作られる Year・Month・Day・Hour・Minute・Percentage・Second・Third に限る) も、承認の画面を出す前に同じように差し戻す (修復の予算の最後の 1 回はこれにだけ使う)。引数は合っていても書き方の誤りで必ず失敗する形も、直し方を添えて同じように差し戻す: & の付け忘れ (`Map[#["a"], v]`)、Module・Block・With・DynamicModule の変数の並びの誤り (名前か `名前 = 値` でない項目、同じ名前が 2 回、With の値なし)、Module・Block の本体の ; を , と書いたもの。引用 (Hold など)・パターン・Function や Slot を値として扱うプログラムは見ない。予算が尽きて実行したときは、結果の注記の先頭に原因として書く (2026-12-28)。(2) 実行後に、評価されずに残った描画の式・$Failed・データの無いグラフを見つけ、Quiet で隠されたものも含めたメッセージ名とともにモデルへ伝える (30 MB を超える結果は、長いデータの並びの中を見ずに浅い所だけを点検する)。グラフは線と点の数・座標の範囲の要約もモデルへ渡す。最後の結果に不備があれば 1 回だけ続きを許し、直らないまま終わったときはノートブックに知らせる。結果に不備が見えないときも、プログラムの関数が出したメッセージ (プログラム自身が Quiet で隠したものは除く) の名前を [Messages] としてモデルに伝える (不備とは数えない)。機密依存の結果では、結果から分かる内容を何も添えない。(3) 式を一度実行したあとに「まず…を確認します」のように次の手順を予告するだけでコードの無い回答が来たら、完了とせずにプログラムを書くよう頼む (MaxFormatRetries の回数まで。頼んでも書かなければ従来どおり完了)。最後のプログラムを差し戻したあとや、結果に「データが取れていない」と注記したあとは、動詞を選ばず「～します」で終わる文を予告とみなす。(4) モデルが記憶から書いた数値の点検: プログラムの表・リスト・連想・CSV の文字列に、依頼にもそれまでの結果にも出てこない数値 (有効数字 3 桁以上。年・日付・等差数列・2 の累乗は除く) が並んでいれば、実行も承認の問い合わせもせずに 1 回だけ差し戻す (ReasonClass "TypedNumbers")。条件は、この依頼でデータを取りに行く関数 (FinancialData・Import など) を使ったあとなら 6 個以上、使っていなければ 10 個以上で小数が 3 個以上。モデルが同じプログラムを出し直せば実行し、修復の予算が残っていなければ実行して結果の先頭に [Typed values] と注記する。どちらも、書き込まれた数値が残ったまま終われば、個数と例をノートブックに知らせる (機密依存の結果では例を書かない)。依頼がサンプル・ダミー・乱数などを求めているとき、画像などを渡したときは見ない。値は桁の並びで比べ、桁区切り・位取り・丸めの違いは同じ値とみなす。データの関数を使ったプログラムが「取得できない」「Missing」と書いているときは [Data check] として、関数がメッセージを出したかどうかをモデルに伝える。False で (1)～(4) のどれも行わない。

### ClaudeBuildRuntimeAdapter[nb, opts]
ノートブック nb 用のランタイムアダプター Association を構築する。ClaudeStartRuntime / ClaudeEvalViaRuntime で内部使用する。アダプターの "QueryProviderAsync" (と Provider 未指定時の "QueryProvider") に渡す context packet が "RawPrompt" -> String を持つときは、プロンプトを組み立てずにその文字列をそのまま送る (ClaudeOrchestrator の非同期起動が provider 別の起動処理だけを借りるための口。2026-11-06)。
→ Association
Options: "AccessLevel" -> 0.5, "Secrets" -> {}, "MaxContinuations" -> 3, "SyncProvider" -> True, "Provider" -> Automatic, "Fallback" -> False, "Model" -> Automatic, "Timeout" -> Automatic ($ClaudeTimeout に解決), "ExecutionTimeoutSeconds" -> 30 (NBExecuteHeldExpr の TimeConstraint 既定値。adapter の "DefaultTimeoutSeconds" キーに保持。LLM proposal に ExpectedSeconds があればそちらを優先。優先順: proposal["ExpectedSeconds"] > adapter["DefaultTimeoutSeconds"] > 30)
提案コードの中の `Print` は承認なしで動く。出力はセルに直接書かれず、プログラムの値の前に並べて 1 つの結果になる (`Column[{出力 1, 出力 2, 値}]`)。ノートブックの表示・機密の印・モデルへの受け渡しも結果と同じ扱い。元の値だけは実行結果の "ReturnedValue" にある (2026-12-28)。

### ClaudeStartRuntime[nb, input, opts]
ノートブック nb 上でランタイムを起動し input で最初のターンを実行する。
→ Association (<|"RuntimeId"->..., "JobId"->...|>)、失敗時は両方 $Failed
Options: "Profile" -> "Eval", "AccessLevel" -> 0.5, "Secrets" -> {}, "MaxContinuations" -> 3, "SyncProvider" -> True, "Provider" -> Automatic, "Fallback" -> False, "Model" -> Automatic, "Timeout" -> Automatic, "Metadata" -> <||>

### ClaudeEvalViaRuntime[task, opts]
ClaudeStartRuntime を呼び出し、Status が "Done"/"Failed"/"AwaitingApproval" になるまで (最大 300 秒) ポーリングする同期風ラッパー。LLM が提案した式を承認ゲート付きの安全な環境で実行する際に使用する。
→ Association (<|"RuntimeId"->..., "Status"->..., "TurnCount"->..., "LastResult"->..., "Trace"->...|>) | $Failed
Options: "Profile" -> "Eval", "Fallback" -> False, "Notebook" -> Automatic (Automatic は EvaluationNotebook[]), "AccessLevel" -> 0.5, "Secrets" -> {}, "MaxContinuations" -> 3, "SyncProvider" -> True, "Provider" -> Automatic, "Model" -> Automatic, "Timeout" -> Automatic

### ClaudeApproveProposal[runtimeId]
Status が "AwaitingApproval" のランタイムに対して承認/拒否ダイアログを表示し、承認後 ClaudeRuntime`ClaudeResumeAfterApproval でランタイムを再開する。proposal の ExpectedSeconds が設定されていればタイムアウトが自動延長される。AwaitingApproval でない場合は "NotAwaiting" を返す。
→ 実行結果 | "NotAwaiting"

### ClaudeRuntimeDecide[...]
承認ゲート付きランタイムの提案に対する承認/拒否判断を行う public シンボル (ClaudeApproveProposal の非ダイアログ版。引数詳細はソース側 usage を参照)。

### ClaudeRuntimeRunPending[runtimeId] → Null | Missing[reason, runtimeId] | $Aborted
ClaudeEval が「メインの評価で実行する」として待たせている式 (暗号化したデータ (SourceVault_atrest の段 1: 成績・名簿・提出物) を読みそうな式) を、今の評価で実行する。ClaudeEval が 1 行のセル `ClaudeCode`ClaudeRuntimeRunPending["rid"]` をノートブックに書いて自動で評価する (始まらないときは、そのセルを Shift+Enter)。セルの評価はメインの評価なので、暗号化したデータは読む時点で解錠 (窓 → PIN + タッチ) を尋ねる。
承認の代わりにはならない: 承認が要る式 (承認 UI の出ている runtime) は実行しない。待ちからの実行は UserApproved にならず、元の判定 Permit のまま実行され、別カーネルへも回されない。
戻り値: Null (実行した) | Missing["NotPending" | "NeedsApproval" | "NoRuntime", runtimeId] | $Aborted (評価の中止)。
関連設定 (ClaudeCode` 文脈): $ClaudeRuntimeAtRestOnMainLink (初期値 True。False で従来どおり tick で実行し案内のみ)、$ClaudeRuntimeAtRestMainLinkLevel (初期値 0.95。機密ヘッドのこのレベル以上を使う式が対象)、$ClaudeRuntimeApproveOnMainLink (初期値 True。承認ボタンの実行をメインの評価で行う。False で従来の ScheduledTask)、$ClaudeRuntimeAtRestAskAllowanceSeconds (初期値 120。尋ねられる評価で解錠操作の待ち時間を時間制限に足す。0 で足さない)。

### ClaudeRuntimeSnapshot[runtimeId]
ランタイム状態のスナップショットを保存する。
→ String (スナップショット id)

### ClaudeRuntimeRestore[snapDir]
スナップショットからランタイムを復元する。
→ String (ランタイム id)

### ClaudeRuntimeRestore[snapDir, "Resume"]
スナップショットからランタイムを復元し実行を再開する。
→ String (ランタイム id)

### ClaudeRuntimeListSnapshots[]
ランタイムスナップショット一覧を返す。
→ Dataset

### ClaudeRegisterDAGRuntime[jobId, spec]
独立した LLMGraphDAG ジョブを軽量な ClaudeRuntime エントリ (Profile "DAGJob") でラップして登録し、Snapshot/Restore/Retry/ListSnapshots の対象にする。$ClaudeLastRuntimeId を設定する。
→ String (runtimeId、形式 "rt-dag-<timestamp>-<random>")
spec (Association, 既定 <||>) は Metadata / AuxiliaryState として登録される。

### ClaudeBeginParallelKernels[n]
並列カーネル n 個を事前起動する。LLMGraphDAG の実行前に呼び出すと起動コストを節約できる。$ClaudeParallelKernelCount を設定する。
→ Null

### $ClaudeParallelKernelCount
型: Integer | Automatic
ClaudeRuntime ロード時に前置起動する並列 subkernel の本数。既定 Automatic はマシン適応 (論理コア >= 12 なら 2、それ以外は 1)。wolframscript を主力とする現方針では、Wolfram ライセンスの同時カーネル席を wolframscript ジョブや SourceVault サービスカーネルに温存するため控えめにする。同時カーネルが潤沢なマシンは大きく、そうでないマシンは小さく。整数を明示指定するとマシン毎に固定できる (0 = 前置起動を無効化し synchronous fallback)。

### ClaudeBeginHighPriority[seconds]
high priority モードを seconds 秒間有効にする。$ClaudePriorityModeUntil を現在時刻 + seconds に設定する。既定 30 秒。その間 "Suppressible"->True 登録の polling tick はスキップされる。
→ Null

### ClaudeEndHighPriority[]
高優先度モードを即時終了する。
→ Null

### $ClaudeCellInputProvider
型: None (既定) | Function
NB 初段 hook (function_contract_wiring spec v0.3 §7.3、rule 11 の弱結合)。SourceVault ロード時に `SourceVaultCellInput` (選択セル/直前セル → typed PortBindingRef 列。cell UUID + content hash + privacy 付き) が自動登録される。未登録なら従来経路。

### $ClaudeCellOutputProvider
型: None (既定) | Function
NB 最終段 hook。SourceVault ロード時に `SourceVaultCellOutput` (URI envelope / wiring 実行結果 → MediaKind 別セル書き出し) が自動登録される。

## ClaudeEval コンテキストプランニング
ClaudeEval の LLM 送信パスにおける、有界/遅延コンテキスト組み立てを制御するサブシステム。

### $ClaudeEvalContextPlanning
型: Automatic | "LegacyFull" | False, 初期値: Automatic
Automatic (既定): 登録済みプランナー $ClaudeEvalContextPlanner があればそれを使用、なければ $ClaudeEvalDefaultContextPlan (有界プラン) を使用する。"LegacyFull" または False: 旧来の全ノートブックを常に送る挙動 (無制限) に戻す。

### $ClaudeEvalContextPlanner
型: Function | None, 初期値: None
package-neutral なオプションフック。SourceVault がロード時に設定することを想定。claudecode.wl 自体は SourceVault に依存しない。

### $ClaudeEvalUnknownContextSoftLimit
型: Integer, 初期値: 4096
モデルの最大コンテキスト長が不明な場合に使うトークンソフトリミット。

### $ClaudeEvalContextNotebookCharBudget
型: Integer, 初期値: 8000
$ClaudeEvalContextPlanning が有効なとき、ClaudeEval 送信パスでノートブックコンテキスト文字列を制限する上限 (直近セルを末尾優先で保持)。

### $ClaudeEvalContextHistoryTurns
型: Integer, 初期値: 12
$ClaudeEvalContextPlanning が有効かつプランの History Mode が "Recent" のとき、送信するセッション履歴の直近ターン数上限。

### $ClaudeEvalDefaultContextPlan
型: Association
プランナー未登録時に iAssembleContextForPlan が使うパッケージ既定のコンテキストプラン。"Notebook" と "History" のサブプランを持つ Association。既定では "ToolDefinitions" サブプランに "Mode" -> "None" が設定されており ($ClaudeEvalToolIntegrations の許可リストを除き) ツールスキーマを毎回の送信に含めない。

### $ClaudeEvalPromptRouterDispatch
型: Automatic | True | False, 初期値: Automatic
ClaudeEval の文字列タスクを、旧来の自然言語ディスパッチより前に SourceVault PromptRouter に通すかどうかを制御する。Automatic (既定): SourceVaultPromptRouterActiveQ["ClaudeEval"] に従う。True: Automatic と同じ (活性ゲートは依然適用)。False: PromptRouter を完全にスキップし旧来の自然言語ディスパッチのみを使う。

### $ClaudeEvalPromptRouterPreemptsNatural
型: Boolean, 初期値: True
順序制御。True (既定): PromptRouter が旧来の自然言語ディスパッチより先に実行される。False: 旧来のディスパッチが先に実行される (移行期間の安全弁)。

## ポーリング・スケジューリング

### ClaudeRegisterPollingTick[key, tickFn, opts]
$iSharedPollingTask の各 tick で呼ばれる tickFn を key で登録する。共有ポーリングタスクが未起動なら自動起動する。tickFn の評価中はプリエンプティブなタスクとして扱われ、その中から呼んだ ClaudeQuerySync は進捗表示などの FE 往復を省く (2026-11-06)。"RunInline" -> True の処理は、FE が応答可能かを確認してから実行し、塞がっていれば延期する。確認は仕事のある処理がある回だけ行い、結果は同じ回の中で使い回す (2026-11-28)。"DueFn" は RunInline でない処理 (tick インスタンスで回る処理) にも効き、False の回はインスタンスを起こさない (2026-12-08)。"UsesFE" -> False の処理は、tick インスタンスが FE probe とボタン hold の確認を行わずに回る。
→ Association (<|"Status"->"Registered", "Key"->key|>)
Options: "Phase" -> "external" (デバッグラベル), "Caller" -> "External" (呼び出し元識別子), "Priority" -> 0, "Suppressible" -> False (True で ClaudeBeginHighPriority 中はスキップされる), "RunInline" -> False, "DueFn" -> None (この回に仕事があるかをカーネルだけで返す引数なしの関数。FE に触れてはならない。False を返した回は FE に問い合わせず tickFn も呼ばない。RunInline でない処理にも効く。None・失敗・時間切れ (既定 2 秒)・False 以外の戻り値では毎回どおり実行する), "UsesFE" -> True (False: tickFn は FE に触らない。tick インスタンスは FE probe を送らずに回す)

### ClaudeUnregisterPollingTick[key]
登録済みの polling tick entry を解除する。全 entry が消えると次の tick で task が自動停止する。
→ Association (<|"Status"->"Unregistered"|"NotFound", "Key"->key|>)

### ClaudePollingTickKeys[]
現在登録されている polling tick の key 一覧を返す。registry 未初期化なら {}。
→ List

### ClaudeEnqueueFinalAction[action, accessSpec, opts]
承認済み final action を NBAccess の PendingFinalActionQueue に積み、共有 polling tick に NBFinalActionTick を登録する。queue が空になると tick は自己解除する。承認 UI の Approve から呼ぶ。action は action association (<|"Action"->...|>) または held expression (HoldComplete[...]) の両対応。
→ Null
Options: NBAccess`NBEnqueueFinalAction のオプションを継承

## パレット・UI

### ShowClaudePalette[]
Claude Code コントロールパレットを表示する。Provider 選択 (循環)、Model 選択 (現プロバイダーの候補列を循環)、Effort、学習利用の表示と切り替え (「学習:」。切り替えられるのは claudecode / chatgptcodex で課金 API 許可と API キー登録があるときだけで、ほかは灰色の状態表示。$ClaudeAllowTraining を参照)、Fallback、有料 API 許可、$ClaudeLLMBreakpoint トグル ("BreakPtr")、$ClaudePaletteServiceControls 登録サービスコントロール等を含む。Provider サイクル (2026-08-30 改訂): 標準サイクルは $ClaudePaletteProviders 登録簿の順 (既定 {"claudecode","chatgptcodex","anthropic","openai"})、秘密モデル (Privacy) 側は $ClaudePalettePrivateProviders (既定 {"lmstudio"}) に従う。zai/kimi/freetoken/llamacpp などそれ以外の provider は登録簿に未登録だと候補に出ない — API キー未設定の課金 provider や、選択した瞬間にローカル推論サーバーを起動してしまう provider を誤って回さないための変更で、必要な環境では localInit 等で明示登録する ($ClaudePaletteProviders / $ClaudePalettePrivateProviders に All を指定すると既知の全 provider に戻せる)。マシン別排他 ($ClaudeLocalLLMProvider / $ClaudeMachineLocalLLMProvider、2026-09-08) が有効な場合、自機の localhost を指す指定外のローカル provider (lmstudio/llamacpp/freetoken) はさらに P: / 秘密 P: の循環候補から消える (LAN 上の別機を指す接続は対象外)。zai は z.ai GLM シリーズ (glm-5.2/glm-5.1/glm-5/glm-5-turbo/glm-4.7/glm-4.6/glm-4.5-air/glm-4.5)。kimi は Moonshot AI Kimi シリーズ (kimi-k3/kimi-k2.7-code/kimi-k2.7-code-highspeed/kimi-k2.6)。freetoken は VRAM 超え MoE 用のローカル推論サーバー枠 (既定 base URL は $ClaudeFreeTokenBaseURL、候補モデル一覧は未確認)。llamacpp はローカル llama.cpp (llama-server) 経由のプロバイダー枠 (既定 base URL は $ClaudeLlamaCppBaseURL、候補モデル一覧は未確認、--api-key-file 認証が必要)。claudecode/anthropic の既定モデルは SourceVault の ClaudeResolveModel 経由で動的解決され (SourceVault 未ロード時は静的候補 claude-opus-5/claude-fable-5/claude-sonnet-5/claude-haiku-4-5 にフォールバック)、マイナーバージョンの手動変更不要。openai 候補: gpt-6.3-astra/gpt-6.2-sol/gpt-6.1-terra/gpt-6-luna。lmstudio 候補: qwen3.8-27b/qwen3.6-27b/qwen3.5-27b/qwen3-coder-30b/gpt-oss-120b (LM Studio 到達可能ならロード済みモデル一覧が優先、SourceVault カタログ、静的リストの順にフォールバック)。chatgptcodex は Automatic を既定とし SourceVault の候補列を優先使用する (静的フォールバックは Automatic/gpt-6.3-astra)。パレットの選択操作は $ClaudeModel に {provider, modelName} タプルを反映する (パッケージロード直後、未操作時の $ClaudeModel は "" で Claude Code CLI 自身の既定モデルを使う)。有料 API 許可はノートブック単位で TaggingRules ("claudecode" -> "paidAPIAllowed") に永続化され、既定は禁止 (新規ノートブックでは Inherited 扱いから自動的に False に解決される)。
→ NotebookObject

### ShowClaudePalette[] の秘匿ボタン (機密セル管理)
パレットの「機密セル」欄の旧ボタン「機密マーク」「機密解除」は廃止し、PL を選ぶ 5 つのボタン (秘匿1 PL 0.95・ローカル PL 0.6・制限 PL 0.26・要確認 PL 0.1・公開 PL 0.0) に替えた (2026-12-20 改訂。ローカル = ローカルの LLM だけ、制限 = kimi・GLM には渡さず Claude・GPT には渡す、要確認 = どの LLM にも渡せるが確かめずに Web に出してはいけない。公開 = 確かめずに Web に出してよい。PL 0.9 と 0.5 のボタンは無い: 0.9 は送り先も保管も 0.6 と同じになる)。選択セルを SourceVault`SourceVaultNBEncDeclare で宣言する。SourceVault (セルの暗号化) が未読込のときはダイアログを出して何もしない。
秘匿1 はセキュリティキーの鍵、ローカルは OS の鍵 (見出しは「秘匿 2」) で、その場で暗号化する (先に確認の窓が出る)。制限・要確認・公開は平文のまま、出どころ Declared の印だけを付ける。段は PL とノートの保管先で決まる (平文で置ける上限は、LocalState のノートが 0.94、ほかの場所と保存していないノートが 0.5。2026-12-20 より前は、Dropbox などの外と保存していないノートでは 0 で、制限・要確認も暗号化していた)。暗号化したセルは、ローカルの LLM の文脈にも見出しの 1 行だけが入る。
ClaudeEval・ClaudeQuery・ContinueEval を書いたセルの PL がモデルの上限 (Claude・GPT・Codex 0.5、kimi・GLM 0.25) を超えると、Model の指定が無ければ $ClaudePrivateModel に切り替え、上限の足りないモデルを指定していれば断って $Failed を返す (2026-12-20: 前は PL 1.0 だけ。ContinueEval と、リスト・セッションを渡す ClaudeEval は PL を見ていなかった)。ContinueEval は、前のランタイムがその PL を扱えるモデルで始まっていれば続け、そうでなければ新しく始める。
PL 0.5 を超える宣言 (暗号化済み・暗号化できず印のみ・PL 0.5 超の印) は、旧「機密マーク」と同様に変数を機密変数へ登録し、解除の印 (declassified) を外す。PL 0.5 以下の印は、旧「機密解除」と同様に変数の登録を外し、解除の印を付ける。
Confidential[] で宣言したセルは制限・要確認・公開に下げられない (警告を出して対象から除く)。暗号化済みのセルは替えない (宣言が AlreadyEncrypted を返す)。宣言後に ScanConfidentialCells[nb] で依存の印を付け直す。

### ClaudeRegisterPaletteServiceControl[spec]
パレットサービスコントロールを $ClaudePaletteServiceControls に登録する (キーは spec["Id"])。同じ Id を再登録すると置換される。ShowClaudePalette[] を再実行すると反映される。
→ String (Id)

### ClaudeUnregisterPaletteServiceControl[id]
パレットサービスコントロールを id で削除する。
→ Null

### ClaudeHoldFrontEnd[expr]
expr を評価する間、claudecode の共有 polling tick がフロントエンドに触れないようにする (claudecode パレットのボタンと同じ保護)。他パッケージのパレットのボタン処理 (Method -> "Queued") で、ダイアログやウインドウを開くなどフロントエンドとやり取りする処理を包む。Abort でも解除される。属性 HoldAll。
→ expr の値

## CLI MCP サーバー

### ClaudeRegisterCLIMCPServer[id, spec]
ヘッドレス claude CLI 実行 (ClaudeQueryBg 等) に組み込む MCP サーバーを $ClaudeCLIMCPServers に登録する。同じ id を再登録すると置換される。
→ id (String)
spec キー: "ConfigFn" -> Function[] (サーバー到達可能時は <|"Url"->..., ("Headers"-><|...|>)|>、停止時は None を返す)、"AllowedTools" -> {ツール名...} (--allowedTools に mcp__\<id\>__\<tool\> 形式で追加。--print モードは対話承認できないため事前許可が必須)、"PromptDirective" -> String | Function[] (サーバー起動中にクエリプロンプトへ注入する MCP 優先ポリシーテキスト)。

## 機密管理

### MarkConfidential[expr]
式を機密としてマークする。Confidential[expr] でラップされる。
→ Confidential[expr]

### MarkConfidential[]
現在のセルを機密としてマークする (パレット/セル操作用)。
→ Null

### MarkConfidential[nb, cellIdx]
指定ノートブックの指定セルを機密としてマークする。
→ Null

### UnmarkConfidential[confidential]
機密マーク (Confidential ラッパー) を解除して内部値を返す。
→ expr

### UnmarkConfidential[]
現在のセルの機密マークを解除する。
→ Null

### UnmarkConfidential[nb, cellIdx]
指定セルの機密マークを解除する。
→ Null

### IsConfidential[expr]
式が機密かどうかを返す。
→ True | False

### IsConfidential[]
現在のセルが機密かを返す。
→ True | False

### Confidential[expr]
機密データのラッパーヘッド (HoldFirst)。AutoPrivate -> True 時に $ClaudePrivateModel へのルーティングをトリガーする。機密変数名の照合 (機密変数を参照する Input セルの Output を依存秘密にする判定と、LLM 応答・生成コードが機密変数を参照するときに書き込んだセルを自動で機密マークする判定) は NBAccess の NBTextMentionsQ で行い、$ で始まる名前や、本文側で `\[Alpha]` と綴られたギリシャ文字の名前 (α) も検出する (2026-11-07。NBTextMentionsQ の無い古い NBAccess では、名前を正規表現としてエスケープした識別子境界の照合で代える)。
例: Confidential[secretData = Import["secret.csv"]]

### NonConfidential[expr]
非機密として明示的にマークするラッパーヘッド (HoldFirst)。機密ノートブック内でも該当式の結果を公開扱いにする。
例: result = NonConfidential[Mean[secretData]]

### ScanConfidentialCells[]
ScanConfidentialCells[EvaluationNotebook[]] と同じ。
→ Integer

### ScanConfidentialCells[nb]
ノートブック nb の全セルを調べて機密変数の表を作り直し、機密の印を付け直す (機密の入力の出力すべて (Output・Print・Message・MSG・Echo) に入力と同じ PL、機密変数に依存する式の出力に依存の印)。明示的に UnmarkConfidential されたセルはスキップされる。付けるのは印だけで、暗号化はしない。暗号化したセル (置物) の印は書き換えない (前の版が緩めた置物の印は、置物の記録に合わせて戻す)。
→ 依存と判定した入力の数

### ShowClaudePalette[] のスキャンボタン (2026-12-20)
ScanConfidentialCells で印を付け直したあと、SourceVault`SourceVaultNBEncDeclare[nb, "Marked", "Confirm" -> True, "Notify" -> True] で、機密の印の付いた平文のセル (入力・本文・出力) をまとめて暗号化する。PL 0.95 以上は秘匿1 (セキュリティキーの鍵)、それ未満で保管先の AccessLevel を超えるセルは秘匿2 (OS の鍵)。暗号化の前に数を見せて尋ね、結果を窓で知らせる。SourceVault (セルの暗号化) が未読込なら印だけ付け直し、その旨を知らせる。

## 編集モード (Edit Modes)

### ClaudeAppendBlockToPackage[packageName, content, opts]
$packageDirectory/packageName.wl の末尾に content (文字列) を追加する。
→ Association (<|"Status"->"OK"|"Failed", "Path", "BackupPath", "AppendedChars"|>)
Options: "Backup" -> True, "BackupSuffix" -> "append-block", "EnsureLeadingNewline" -> True (ファイル末尾の改行を保証)

### ClaudeInsertBeforeAnchorInPackage[packageName, anchor, content, opts]
packageName.wl 中に唯一存在するアンカー文字列の直前に content を挿入する。アンカーが見つからない/複数ヒット時は失敗 ("AnchorNotFound"|"AnchorAmbiguous")。
→ Association (<|"Status"->"OK"|"Failed", "Reason" (失敗時), "Path", "BackupPath", "Position", "InsertedChars"|>)
Options: "Backup" -> True, "BackupSuffix" -> "insert-before"

### ClaudeParseEditModeResponse[response]
LLM の edit mode 応答 (append/insert タグ付き) をパースする。応答中のタグを優先判定し、タグが無い場合は ReplaceFunction にフォールバックする。
→ Association (<|"Mode"->"AppendBlock"|"InsertBefore"|"ReplaceFunction", "Content"->文字列, "Anchor"->文字列|None|>)

### ClaudeAutoDetectEditMode[response]
応答からモード名のみを返す軽量版。
→ String ("AppendBlock" | "InsertBefore" | "ReplaceFunction")

### ClaudeBuildEditModePromptInstructions[mode]
指定編集モード用のプロンプト指示文字列を生成する。mode: "AppendBlock" | "InsertBefore" | "ReplaceFunction" | Automatic (既定、3 形式すべてを LLM に提示しユーザー指示文から選ばせる)。
→ String

### ClaudeUpdatePackageWithMode[packageName, prompt, mode, opts]
明示的な編集モードで LLM に問い合わせ、応答を解析して該当経路 (Append/Insert/Replace) に振り分ける。mode の既定は Automatic。ClaudeUpdatePackage の内部実装。
→ True | $Failed
Options: "Backup" -> True, "DryRun" -> False, "QueryFunction" -> Automatic (既定 ClaudeCode`ClaudeQuerySync), "AdditionalInstructions" -> ""

## 診断

### ClaudeFreezeReport[n]
フリーズ診断ログ (claude_freeze_log.txt) の末尾 n 行 (既定 60) を返す。"-start" のみで対応する "-end" が無い行が直近のハング箇所を示す。$ClaudeFreezeLogEnabled = False で記録を停止できる。
→ String

### ClaudeDiagEvents[n]
SIEM spool (diag-spool, machine-local) の直近 n 件 (既定 40) を新しい順の Dataset で返す。SourceVault service の ingest 前でも自マシンの運用イベント (SpawnFailed / ScheduleSubmitFailed 等) を確認できる。spool は $UserBaseDirectory 配下の per-process ファイル <producer>-<pid>-<yyyymmdd>.jsonl ($ClaudeDiagProducer 既定 "claudecode")。同一 class×payload の洪水は collapse される。
→ Dataset

## メール連携補助

### ClaudeSubmitMailJob[HoldComplete[expr], opts]
expr を別プロセス (wolframscript。SourceVault を読み込む) で評価し、すぐに返る。FE は塞がない。終わるとノートブックに通知を書く。同時に動くのはメール要約のジョブと合わせて 1 本。子プロセスには式の記号を文脈付きで渡す。
→ Association: "Submitted" -> True|False、ほかに "JobID", "Note", "Error" ("NoSeat" / "StartProcessFailed" / "BadArguments"), "AlreadyRunning"
Options: "Notebook" -> Automatic (EvaluationNotebook[])、"Label" -> Automatic (通知の見出し)、"OnDone" -> None (HoldComplete[式]: 終わったときにこのカーネルで評価する)、"FollowUp" -> None (HoldComplete[式]: 通知に、その式を入力セルに書いて評価するボタンを付ける)、"DeadlineSeconds" -> 3600 (過ぎると監督が止める)

### ClaudeGenerateMailSummaries[mbox, n, period]
mbox の新着メール n 件 (既定 10、period 既定 "Latest"、n に Infinity で新着全件) に派生サマリー (概要/カテゴリ/優先度/〆切) を別プロセス (子 wolframscript) で生成する。FrontEnd は塞がず、完了時に notebook へ通知が出る。内部で SourceVaultMailAddSummaries を実行し done.json を poll する決定的トリガーであり、LLM/プロンプトルーターは経由しない。SourceVault (maildb) 前提の補助関数。
→ Null

## ユーティリティ

### cleanOutput[text]
LLM 出力テキストから不要なヘッダー・末尾空白等を除去する。
→ String

### stripANSI[text]
テキストから ANSI エスケープシーケンスを除去する。CLI 出力のクリーンアップに使用する。
→ String

### iMakeBat[...]
Claude CLI 呼び出し用のバッチ起動コマンド文字列を構築する内部ヘルパー。iMakeBatStreamJson (ストリーミング JSON 出力版) / iMakeBatVerbose (詳細ログ版) と対になる。外部パッケージ参照用に Public 化されている。
→ String

### $iMediaMaxImageSize
型: Integer | {Integer, Integer}
画像処理時の最大サイズ上限。外部パッケージからの参照用に Public 化されている。

## オプション一覧
以下のシンボルが ClaudeQuery / ClaudeEval / ClaudeQueryBg 等のオプションキーとして使用される:
- `Fallback` → False: True で Claude Code 利用不可時にフォールバックモデルに自動切替。アクセスレベルに応じて利用可能なモデルのみにフォールバックする
- `AutoPrivate` → False: True で機密変数を含むタスク時に Model -> $ClaudePrivateModel, PrivacySpec -> Automatic を付与する
- `AutoEvaluate` → ClaudeEval/ContinueEval では True、ClaudeQuery/ClaudeWriteResponse では False: コード生成後 (または書き込み後) に自動評価するか
- `AutoCellize` → True (ClaudeQueryAsync): 応答を自動でノートブックセルに変換する
- `Model` → Automatic ($ClaudeModel に解決): 使用モデルの {provider, modelName} tuple または String
- `Timeout` → Automatic ($ClaudeTimeout に解決): タイムアウト秒数
- `WebFetch` → ClaudeQuery は False、ClaudeEval は Automatic: True で必ず Web 検索 (URL フェッチ) を行う。Anthropic API 経由で課金が発生するため Fallback->True の場合のみ有効。Automatic は ClaudeEval のみで Claude がタスクを分析し必要なら自動実行
- `WebSearch` → True (既定で有効): Claude Code CLI 組み込みの Web 検索ツールを許可する (API 経由の課金は発生しない)。False で無効化。WebFetch (課金あり) とは別機能
- `PrivacySpec` → Automatic: プライバシー設定 (Automatic で AutoPrivate に従う)
- `PrivacyLevel` → Automatic: ClaudeQuerySync/ClaudeQueryAsync のプライバシーレベル指定
- `Integrations` → Automatic: lmstudio モデル時の MCP サーバー / plugin リスト。明示リストが最優先。Automatic は $ClaudeLMStudioIntegrations → SourceVault の順で解決する
- `OutputMode` → Automatic: 出力形式 ("text" | "cell" | Automatic)
- `NonBlocking` → False: ClaudeQueryBg で True にするとノンブロッキング
- `RepeatInterval` → None: 繰り返し実行の間隔 (秒)
- `StartTime` → Now: ClaudeQueryAsync / ContinueEval / ContinueUpdate の実行開始時刻
- `ReferenceText` → None: ClaudeEval に追加参照テキストを渡す
- `"TaskClass"` → Automatic: $ClaudeLLMTierTable / $ClaudeTaskClassTable に基づくバックエンド自動選択クラス (ClaudeQuerySync/ClaudeQueryBg/ClaudeQueryAsync)
- `"Validator"` → None: ClaudeQuerySync の応答検証関数 validator[response] -> True | Failure[tag,...]
- `"ResponseFormat"` → None: ClaudeQueryAsync の出力形式契約 ("PlainText" | "Markdown" | "Cells" | "Expression")。指定時は ClaudeResponseFormatInstruction をプロンプトに自動付加し、応答を ClaudeResponseFormatValidate で検証・正規化する (違反時は 1 回だけ再問合せ)
- `References` → {}: ClaudeCreateDocumentation/ClaudeUpdateDocumentation の参照 URL / 書籍リスト
- `Demos` → {}: デモ URL リスト
- `Disclaimer` → {}: 免責事項テキストリスト (README.md のみ)
- `License` → "": ライセンス文字列 (README.md のみ)
- `Acknowledgments` → {}: 謝辞テキストリスト (README.md のみ)
- `IncludeAuxiliaryAPIs` → Automatic: 補助 api_<aux>.md を生成に含めるか
- `TargetFiles` → Automatic: ClaudeUpdateDocumentation の対象ファイルリスト
- `TargetFunctions` → {}: レビュー / DAG 対象関数リスト
- `Mode` → "Update" (ClaudeUpdateDocumentation) | Automatic (編集モード系): 動作モード
- `Baseline` → "LastDocUpdate": ClaudeUpdateDocumentation の比較ベースライン
- `DryRun` → False: 変更をシミュレートするがファイルに書き込まない
- `"UpdateApiMd"` → False: ContinueUpdate 実行時に api.md も併せて更新するか
- `BaseBranch` → Automatic: ベースブランチ (ClaudePrepareCommit)
- `Branch` → Automatic: 対象ブランチ
- `Owner` → Automatic: GitHub リポジトリオーナー
- `Repository` → Automatic: GitHub リポジトリ名
- `Keywords` → {} | Automatic: キーワードリスト
- `Title` → None | Automatic: タイトル文字列
- `Refetch` → False: キャッシュを無視して再フェッチする
- `TaskTypes` → All (ClaudeStatus): 対象タスク種別
- `Inherit` → True (CreateClaudeSession): True で現在のセッションを継承、False で独立セッション