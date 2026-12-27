# setup.md

### 必須環境
- **Wolfram Language 12.0** 以上（Mathematica または Wolfram Engine）
- **Windows 10/11** （現在 Windows 専用実装）
- **Node.js 16.0** 以上
- **Claude Code CLI** （Anthropic 提供）。Claude 5 世代のモデル（Opus 5.5 など）を使う場合は新しいバージョンの CLI が必要です（古い CLI だと API が `400 claude_code_version_too_old` を返します。トラブルシューティング「22」を参照）。

### オプション環境
- **ChatGPT Codex CLI** （OpenAI 提供）― provider に `chatgptcodex` を指定して Codex 経由でコード生成・クエリを実行する場合に必要です。Claude Code CLI のみを使う場合は不要です。Windows では、Codex の実行前に PC ごとのサンドボックス検証（後述の「1b」）が必要です。

### ハードウェア要件
- **メモリ**: 最低 8GB RAM（推奨 16GB 以上）
- **ストレージ**: 空き容量 1GB 以上
- **ネットワーク**: インターネット接続（Claude API アクセス用）

## 事前準備

### 1. Claude Code CLI のインストール

Claude Code CLI を公式サイトからダウンロードしてインストールしてください：

```bash
# Claude Code CLI の確認
claude --version
```

### 1b. ChatGPT Codex CLI のインストール（オプション）

provider に `chatgptcodex` を指定して Codex 経由でコード生成・クエリを実行する場合は、ChatGPT Codex CLI をインストールしてください。Claude Code CLI のみを使う場合はこの手順は不要です。

Codex CLI は npm パッケージとして提供されています：

```bash
# ChatGPT Codex CLI のインストール
npm install -g @openai/codex

# ChatGPT Codex CLI の確認
codex --version
```

インストール後、Codex CLI に OpenAI アカウントでログインしてください：

```bash
codex login
```

`codex login` で作成される認証情報（`auth.json`）は既定の `CODEX_HOME`（`~/.codex`）に保存されます。claudecode は Codex 実行ごとに一時的な `CODEX_HOME` を作成しますが、この認証情報を自動的に引き継ぐため、`codex login` を一度実行しておけば claudecode 経由の Codex 実行でも認証が通ります。なお、一時的な `CODEX_HOME` にはログイン情報の写しを残さないよう後始末が行われます。

利用可能なモデル一覧は次のコマンドで確認できます：

```bash
# Codex が認識しているモデルカタログ（JSON）
codex debug models
```

このモデルカタログは SourceVault が一元管理します（後述の「ChatGPT Codex のモデル管理」を参照）。

#### Codex の Windows サンドボックス検証（PC ごと、2026-10-02 追加）

Codex CLI 0.153 以降、Windows のサンドボックス方式は非昇格方式と AppContainer ベースの **mxc** に分かれており、許可リスト型の読取制限を守れるのは mxc だけです。claudecode は Codex を起動する前に、この PC で mxc サンドボックスが設定どおりに動くことを確認し、確認できない場合は Codex を起動しません。

- 検証結果は PC ごと（`$MachineName` 単位）に保存されます。結果には Codex CLI のバージョンとサンドボックスの方式が含まれます。CLI やバックエンドが変わると「未検証」に戻り、再検証が済むまで Codex は実行されません。
- 検証では、サンドボックスの外からは届くファイルやネットワークに、サンドボックスの内側からは届かないことを確認します。外側から読めるはずのユーザープロファイル内の実ファイルが、内側から読めないことも調べます。
- 状態は ASCII のみの JSON で保存されます（理由は英語で保存し、表示時に日本語へ変換します）。
- 検証に成功すると「Codex sandbox を検証しました」と表示され、以後は Codex を使えます。失敗した場合は「Codex sandbox を検証できなかったため Codex は実行されません」と理由つきで表示されます。
- Codex CLI 自体を起動できない場合は、インストールと `codex login` の確認を促す警告が表示されます。

現在の状態は次で確認できます：

```mathematica
(* この PC の Codex サンドボックス検証状態を確認 *)
ClaudeCodexSandboxStatus[]
```

状態の分類は `NotVerified`（未検証・CLI のバージョン変更後を含む）、`AuthFailed`（認証失敗）などです。この PC で Codex のサンドボックスが使えない場合は、`ClaudeCodexSandboxStatus[]` で確認してください。

Codex の実行結果は、SIEM spool（`LLMCall`、Provider `chatgptcodex`）と、作業ベースの小さな台帳（直近 200 件）の両方に記録されます。台帳は健全性 probe が 7 日窓で読みます。失敗は分類コードのみが記録されます。

### 2. Node.js のインストール

[Node.js 公式サイト](https://nodejs.org/) から最新の LTS バージョンをダウンロードしてインストールしてください。

```bash
# Node.js の確認
node --version
npm --version
```

### 3. Anthropic API キーの設定

Claude Code CLI に API キーを設定してください：

```bash
claude auth login
```

ChatGPT Codex CLI を provider として使う場合は、別途 `codex login`（前述）でログインしておきます。Claude Code CLI も Codex CLI も、いずれもサブスクリプション契約に基づく CLI であり、メーター制 API（`anthropic` / `openai` / `zai` / `kimi` provider）とは課金体系が異なります。claudecode の課金 API ガード（`課金API: 禁止` 設定）は `claudecode` provider と `chatgptcodex` provider を無課金扱いとするため、課金 API を許可しなくても Codex 経由のコード生成が利用できます。

## パッケージのインストール

### 1. 依存パッケージの配置

claudecode パッケージは以下の依存関係があります：

- **[NBAccess](https://github.com/transreal/NBAccess)** パッケージ（ノートブック操作用）
- **[github](https://github.com/transreal/github)** パッケージ（GitHub 連携用）

また、以下はオプションの依存パッケージです：

- **[cuda](https://github.com/transreal/cuda)** パッケージ（CUDA 関連タスク用）― CUDA を必要とするプロンプトを送信すると自動的に検出・ロードが試みられます。`cuda.wl` が `$packageDirectory` に存在しない場合は警告が表示されます。
- **[ClaudeRuntime](https://github.com/transreal/ClaudeRuntime)** パッケージ（永続ランタイム機能用）― `$UseClaudeRuntime = True` に設定した場合にのみ使用されます。未インストールでも従来の ClaudeEval/ClaudeQuery ワークフローは影響を受けません。
- **[ClaudeOrchestrator](https://github.com/transreal/ClaudeOrchestrator)** パッケージ（複数 Claude セッションのオーケストレーション用）― レート制限の自動検出・復帰やリトライタイミングの制御など、claudecode の上位レイヤーとして複数エージェントの並列管理・調整を行います。claudecode 本体の動作には影響しませんが、大規模な自動化タスクで活用できます。
- **[ClaudeTestKit](https://github.com/transreal/ClaudeTestKit)** パッケージ（自動テスト・回帰テスト用）― ClaudeRuntime を使ったコード生成の品質検証に利用します。通常の使用には不要です。
- **[SourceVault](https://github.com/transreal/SourceVault)** / **[SourceVault_webguard](https://github.com/transreal/SourceVault_webguard)** パッケージ（Web egress guard 用）― ローカル LLM のツールループ（`web_search` / `get_document`）が送るクエリ・URL の判定に、プロンプトの PrivacyLevel を申告します（後述の「Web egress guard への PrivacyLevel 申告」を参照）。未ロードの環境では申告は何もせず、動作に影響しません。

これらのパッケージを `$packageDirectory` に配置してください。

### 2. claudecode パッケージの配置

`claudecode.wl` ファイルを `$packageDirectory` に配置します：

```mathematica
(* パッケージディレクトリの確認 *)
$packageDirectory

(* 配置後の確認 *)
FileExistsQ[FileNameJoin[{$packageDirectory, "claudecode.wl"}]]
```

### 3. パッケージの読み込み

```mathematica
(* パッケージの読み込み *)
Get["claudecode.wl"]
```

初回読み込み時に node-pty が自動的にインストールされます。パッケージリロード時には旧バージョンの内部タスク（孤児タスクを含む全共有ポーリングタスク）が自動的に停止・除去されるため、安全に再読み込みできます。

ClaudeRuntime を使用する場合は、別途ロードしてください：

```mathematica
(* ClaudeRuntime の読み込み（オプション） *)
<< ClaudeRuntime`
```

## 初期設定

### 1. 基本設定の確認

```mathematica
(* 設定確認 *)
ClaudeShowAccessConfig[]

(* モデル設定（必要に応じて変更） *)
$ClaudeModel = {"claudecode", "claude-opus-5"}

(* タイムアウト設定 *)
$ClaudeTimeout = 1200
```

### 2. 作業ディレクトリの設定

```mathematica
(* 作業ディレクトリの設定（デフォルト: ~/Claude Working） *)
$ClaudeWorkingDirectory = FileNameJoin[{$HomeDirectory, "Claude Working"}]

(* アクセス可能ディレクトリの設定 *)
$ClaudeAccessibleDirs = {$packageDirectory, "C:\\Users\\...\作業フォルダ"}
```

### 3. パッケージキーワードマップの設定

パッケージごとのキーワード自動登録システムにより、プロンプトにキーワードが含まれると対応パッケージの api.md がコンテキストに自動注入されます：

```mathematica
(* パッケージキーワードマップの設定例 *)
$ClaudePackageKeywordMap["maildb"] = {"メール", "mail", "切"}
$ClaudePackageKeywordMap["github"] = {"GitHub", "git", "リポジトリ"}

(* 設定確認 *)
$ClaudePackageKeywordMap
```

各パッケージは自身のロード時にキーワードを自動登録します。claudecode.wl 側はパッケージ非依存です。

依存パッケージの補助ドキュメント（`api_<aux>.md`）をどの条件下で注入するかは `$ClaudePackageAuxKeywordMap` で個別に絞り込めます。詳細は後述の「高度な設定 > 補助 api_*.md のキーワード制御」を参照してください。

複数パッケージのキーワードが同一タスクに同時に一致した場合、各パッケージの api.md はタスク文中でそのパッケージ名・キーワードが最初に言及された位置（mention 順）でコンテキストに注入されます（2026-07-13 変更）。この際、キーワードが一致した補助 api_*.md と該当パッケージの api.md がまず優先的に注入され、続けて未登録の補助 api（`$ClaudePackageAuxKeywordMap` に未登録のため常時注入されるもの）が注入されます。この順序制御は設定不要で自動的に動作します。

### 4. ClaudeRuntime の設定（オプション）

ClaudeRuntime は永続的なランタイムコンテキストを保持し、複数ターンにわたる会話状態を管理する機能拡張パッケージです。**既存の `ClaudeEval`/`ClaudeQuery` ワークフローとの後方互換性は完全に確保されています**。ClaudeRuntime を使用しない場合、従来どおりの動作になります。

```mathematica
(* ClaudeRuntime を有効化する場合 *)
$UseClaudeRuntime = True

(* 有効化後、ClaudeEval は自動的に Runtime 経由でルーティングされる *)
ClaudeEval["タスクの説明"]

(* 最後に使用したランタイムの ID を確認 *)
$ClaudeLastRuntimeId

(* ランタイムの状態一覧を表示 *)
Dataset[KeyValueMap[
  Function[{id, rt}, <|
    "RuntimeId" -> id,
    "Status"    -> rt["Status"],
    "TurnCount" -> rt["TurnCount"],
    "Profile"   -> rt["Profile"],
    "LastFailure" -> Lookup[rt, "LastFailure", None]
  |>],
  ClaudeRuntime`Private`$iClaudeRuntimes
]]
```

`$UseClaudeRuntime = False`(デフォルト)の場合、ClaudeRuntime パッケージが存在しない環境でも claudecode の全機能を利用できます。

ClaudeRuntime は、LLM 応答から再抽出したコードブロックが runtime 側で既に実行済みの式と一致する場合、Input セルへの書き込みは行いますが自動評価は抑制します（二重実行防止ガード、2026-09-18 修正）。この挙動については後述の「トラブルシューティング > 20. ClaudeRuntime で『二重実行防止』により Input セルが自動評価されない」を参照してください。

ノートブック外の UI（ResoniteRealtime のタブレット等）から ClaudeRuntime の承認フローを制御・観測したい場合は、後述の「高度な設定 > ノートブック外からの承認制御（ClaudeRuntimeDecide / $ClaudeRuntimeDisplayHook）」を参照してください。

### 5. フォールバックモデルの設定（オプション）

Claude Code が利用できない場合のバックアップとして、他の LLM を設定できます：

```mathematica
(* フォールバックモデルの設定例 *)
$ClaudeFallbackModels = {
  {"chatgptcodex", "gpt-6.3-astra"},
  {"anthropic", "claude-opus-5"},
  {"openai", "gpt-6.3-astra"},
  {"zai", "glm-5.2"},
  {"kimi", "kimi-k3"}
}
```

`chatgptcodex` はサブスクリプション CLI のため課金 API 禁止設定でも使用できます。`anthropic` / `openai` / `zai` / `kimi` はメーター制 API のため、課金 API を明示的に許可したノートブックでのみ動作します。

**利用可能な provider 一覧：**

| provider | 説明 | 課金 |
|---------|------|------|
| `claudecode` | Claude Code CLI（Anthropic サブスクリプション） | なし |
| `chatgptcodex` | ChatGPT Codex CLI（OpenAI サブスクリプション） | なし |
| `anthropic` | Anthropic API 直接接続 | あり |
| `openai` | OpenAI API | あり |
| `zai` | z.ai（GLM シリーズ）API | あり |
| `kimi` | Kimi（Moonshot AI）API | あり |
| `lmstudio` | ローカル LLM（LM Studio 経由） | なし |
| `freetoken` | ローカル LLM（既定 `http://localhost:1919`、`gpt-oss-120b` 等） | なし |
| `llamacpp` | LAN 内の別機で動作する `llama-server`（llama.cpp のサーバモード）経由のローカル LLM（API キーによる認証が必須） | なし |

`zai` は z.ai が提供する GLM シリーズ（`glm-5.2`, `glm-5.1`, `glm-5`, `glm-5-turbo`, `glm-4.7`, `glm-4.6`, `glm-4.5-air`, `glm-4.5` など）への API アクセスです。OpenAI 互換 API 形式で動作します。

`kimi` は Moonshot AI が提供する Kimi シリーズ（`kimi-k3`, `kimi-k2.7-code`, `kimi-k2.7-code-highspeed`, `kimi-k2.6` など）への API アクセスです。`zai` と同様に OpenAI 互換 API 形式で動作します。

`lmstudio` は LM Studio 経由のローカル LLM です。画像などのメディアファイルが添付される場合は OpenAI 互換 `/v1/chat/completions` エンドポイントに自動的にルーティングされ、マルチモーダルクエリをサポートします。`lmstudio` の判定はローカル OpenAI 互換バックエンド全般（`ollama` / `llamacpp` / `localai` / `koboldcpp` / `textgenwebui` / `local` を含む）に一般化されており、これらの provider 名も `$ClaudeFallbackModels` / `$ClaudePrivateModel` で同様に指定できます。

`freetoken` はローカルで動作する無料枠 LLM エンドポイント（既定 `http://localhost:1919`、モデル例 `gpt-oss-120b`）です。`lmstudio` と同様に OpenAI 互換 API 形式で動作し、`kimi`/`zai` と同じくモデル別の推奨設定表を共有します。モデルごとに推奨される reasoning effort が定義されている場合は `reasoning_effort` として自動的に付与されます（文字列の Effort 指定時のみ送信）。

`llamacpp` は LAN 内の別マシンで動作する `llama-server`（llama.cpp のサーバモード）を指す provider です。上記の `lmstudio` 一般化対象（ローカル OpenAI 互換バックエンド）としても扱われますが、`$iPaletteProviderOrder` 上では `freetoken` の次（末尾）に独立した provider として並びます。LAN 内の別機である都合上、ローカルで動く `lmstudio` と異なり接続に API キーによる認証が必須です。キーが未設定のまま送信するとダミーキーで 401 エラーになるため、`$ClaudeFallbackModels` や `$ClaudePrivateModel` で `llamacpp` を指定する場合は API キーを別途登録してください。モデル tuple に URL を含めた場合はその URL が優先される点は `lmstudio` と同じ規則です。

`llamacpp` / `freetoken` サーバへ画像を送信する場合、claudecode は送信前に自動的に `GET /props` の `modalities.vision` を確認します（2026-09-11 追加）。`--mmproj`（multimodal projector, `mmproj-*.gguf`）無しで起動された等の理由で `false` と判明している場合は、画像を送らずに `Error: NoVision: ...` を返します。実際に送信して「画像入力は非対応」系のエラーが返ってきた場合も同様に NoVision へ正規化され、以後は同じサーバ（server root 単位）への画像送信がキャッシュ期間内（既定 300 秒）止まります。古い build で `modalities` フィールドが無い場合や `/props` に到達できない場合は不明（送信は止めない）として扱われ、サーバを `--mmproj` 付きで再起動すればキャッシュは自然に更新されます。すぐに見直したい場合は次でキャッシュを即座に破棄できます：

```mathematica
ClaudeLlamaCppForgetModalities[]
```

なお、接続失敗のエラーメッセージには接続先ホストが常に併記されるようになりました。接続先が `localhost` の場合、LAN 上の別機のサーバを使うつもりであれば、`localInit.wl` 側の URL 上書き設定やパレットの URL 設定を見直してください（上書きが効いていないカーネルは既定の `127.0.0.1` を指してしまいます）。

パレットの `P:` ボタンをクリックすると provider が順に切り替わります。ただし切り替え候補になるのは、後述の**登録簿に登録した provider だけ**です。並び順は `$iPaletteProviderOrder`（既知 provider とその並び順）で定義されており、`claudecode → chatgptcodex → anthropic → openai → zai → kimi → lmstudio → freetoken → llamacpp` の順から、登録済みのものだけを抜き出した順序で循環します。登録簿の記述順は循環順に影響しません。

#### パレットの provider 登録簿（`$ClaudePaletteProviders`）

パレットの `P:` ボタンで選択できる provider は、**登録簿に登録したものだけ**です。登録していない provider はトグル候補に現れず、選択できません。

これは、API キーを設定していないメーター制 provider（`zai` を契約していない環境など）や、選んだ瞬間にローカル推論サーバへ接続にいく provider（`freetoken` / `llamacpp` など。常駐サーバを起こしたくない場合がある）を、環境ごとに候補から締め出すための仕組みです。

| 変数 | 対象 | 既定値 |
|------|------|--------|
| `$ClaudePaletteProviders` | 標準モデル枠の `P:` ボタン | `{"claudecode", "chatgptcodex", "anthropic", "openai"}` |
| `$ClaudePalettePrivateProviders` | 秘密モデル枠（赤枠）の `P:` ボタン | `{"lmstudio"}` |

`zai` / `kimi` / `lmstudio` / `freetoken` / `llamacpp` は **opt-in** です。使用する環境で明示的に登録してください。設定はカーネルセッション限りなので、恒久的に変えたい場合は初期化ファイル（`localInit.wl` 等）に記述します。

```mathematica
(* 使う provider だけを登録する。ここに無いものはパレットに出ない *)
ClaudeCode`$ClaudePaletteProviders =
  {"claudecode", "chatgptcodex", "anthropic", "openai", "zai", "lmstudio"};

(* 秘密モデル枠（プライバシーレベル 1.0 のローカル provider のみが対象） *)
ClaudeCode`$ClaudePalettePrivateProviders = {"lmstudio", "llamacpp"};

(* 既知 provider をすべて解禁する場合 *)
ClaudeCode`$ClaudePaletteProviders = All;
```

補足事項：

- 未登録の provider はノートブックに保存された設定（TaggingRules）からも復元されません。登録簿を迂回して未登録 provider が選択状態になり、意図せずローカルサーバへ接続することを防ぐためです。
- 登録簿が空・不正値・既知 provider と 1 つも一致しない場合は、パレットが操作不能にならないよう標準枠は `{"claudecode"}`、秘密枠は `{"lmstudio"}` にフォールバックします。
- この制御は**パレット UI の選択候補のみ**に効きます。`Model -> {"zai", "glm-5.2"}` のような明示指定や、`$ClaudeFallbackModels` / `$ClaudePrivateModel` への直接代入、ワークフローからの呼び出しは登録簿の影響を受けず従来どおり動作します。
- 現在有効な候補は `GetPaletteProviderOrder[]`（秘密枠は `GetPalettePrivateProviderOrder[]`）で確認できます。既知 provider の全一覧は `GetPaletteKnownProviders[]` です（いずれも `ClaudeCode` コンテキスト）。

#### ローカル LLM エンジンのマシン別排他（`$ClaudeLocalLLMProvider`）

登録簿（`$ClaudePaletteProviders` 等）は「環境に存在する provider」を列挙するだけで、「このマシン自身でどのローカル LLM エンジンを動かすか」までは決めません。そのため、例えば LM Studio を動かているマシンでパレットの `P:` を回すと `llamacpp` も選べてしまい、自機の localhost を指す想定外のサーバへ接続してしまう事故が起こり得ます。

`$ClaudeLocalLLMProvider` / `$ClaudeMachineLocalLLMProvider`（2026-09-08 追加）は、この事故を「自機の localhost を指す接続」に限定して塞ぐ仕組みです。排他の判定は接続先が自機かどうかで行われ、provider 名では行われません。LAN 上の別機（例えば別マシン `pc-b` で動く `llama-server`）を指す指定外 provider は、URL で明示すれば従来どおり使用できます。クラウド provider（`claudecode` / `anthropic` / `openai` / `zai` / `kimi`）は対象外です。

```mathematica
(* localInit.wl（Needs["ClaudeCode`"] の前）にマシン別対応表を書く例。
   "pc-a" / "pc-b" は各マシンの $MachineName に置き換える *)
ClaudeCode`$ClaudeMachineLocalLLMProvider = <|
  "pc-a" -> "lmstudio", "pc-b" -> "llamacpp"|>;

(* 特定のマシンに限らず、このカーネルで明示的に 1 つへ絞る場合 *)
$ClaudeLocalLLMProvider = "lmstudio"   (* "lmstudio" | "llamacpp" | "freetoken" *)

(* 排他を解除して従来どおり全ローカル provider を使う場合 *)
$ClaudeLocalLLMProvider = All

(* 実効値の確認 *)
ClaudeLocalLLMProvider[]

(* カーネル内で指定を切り替える（パレットの P: / 秘密 P: も指定 provider に寄せられる） *)
ClaudeSetLocalLLMProvider["llamacpp"]
```

解決の優先順位は `$ClaudeLocalLLMProvider`（String または `All`）> `$ClaudeMachineLocalLLMProvider[$MachineName]` > 既定 `"lmstudio"` です。マシン名は `$MachineName`（大文字小文字は無視）で対応表を引くため、表に無いマシンは既定 `"lmstudio"` として扱われます。自機を指す指定外のローカル provider は、パレットの循環候補・保存済み設定の復元・`ClaudeBackendAvailableQ` の preflight（`"Reason" -> "ProviderNotDesignated"`）・同期/非同期の送信経路のすべてで止められます。`$ClaudePaletteProviders` / `$ClaudePalettePrivateProviders` に `lmstudio` と `llamacpp` を両方登録したままでも、自機を指す方だけがこの対応表で指定した 1 つに絞られます（登録簿 = 環境に存在するもの、対応表 = 自機で動かすもの、という役割分担です）。

### 6. ドキュメント生成設定

claudecode はパッケージのドキュメント一式（README.md / api.md / setup.md / user_manual.md）を LLM で生成・更新する機能を備えています。生成・更新に使うモデルやリトライ動作は以下のグローバル変数で制御できます：

```mathematica
(* ドキュメント生成用モデル（Sonnet 系の最新。2026-10-01 以降は claude-sonnet-5-5 に対応） *)
$ClaudeDocModel = "claude-sonnet-5-5"

(* リトライ設定 *)
$ClaudeDocMaxRetries = 3
$ClaudeDocRetryDelay = 60

(* チャンク分割の最大文字数 *)
$ClaudeDocMaxChunkChars = 60000

(* ドキュメント更新チェーンのスタイル上限（秒）
   この秒数を超えたチェーンは異常終了とみなして自動解放される *)
$ClaudeDocUpdateStaleSeconds = 1800
```

Sonnet 5.5（`claude-sonnet-5-5`、Claude 5 世代）は、モデル能力表に `claudecode` / `anthropic` の両 provider で登録されています（値は Sonnet 5 のものを流用）。

`$ClaudeDocUpdateStaleSeconds`（既定 1800 秒）は、`ClaudeUpdateDocumentation` の非同期更新チェーンが異常終了した場合に多重起動ガードを自動解放するまでの待機時間です。通常は変更不要ですが、長時間かかるドキュメント更新が多い場合は大きな値に設定してください。

`ClaudeUpdateDocumentation` は同一サイクル内での**再開（resumption）**に対応しています。API エラーや利用制限などで更新が途中で中断した場合、再実行すると成功済みのファイルは自動的にスキップされ、未完了分のみ処理が再開されます。サイクルが完全に完了すると進捗ファイルは自動的にクリアされます（次回の実行ではソース変更に基づく新しいサイクルとして開始されます）。

20 ファイル以上のパッケージでは、README 以外のドキュメントファイルが `$LLMGraphMaxConcurrency["cli"]` で制御される並列度で同時更新されます（既定 2）。並列更新中はウィンドウステータスバーに「完了 N/M • K 並列実行中 • 経過 Ts」がライブ表示されます。API エラー・利用制限・プロバイダ内部エラー・空応答などのシステム的失敗が複数のファイルで発生した場合は、チェーン全体が中断され `⚠ Doc update aborted (N failed)` と表示されます（N は失敗ファイル数）。一方、切り詰め・サイズ退行・タイトル不整合などの品質失敗は当該ファイルのみをスキップして次のファイルへ進むため、チェーン全体は中断されません（2026-07-09 改訂。詳細は後述の「切り詰め検出（品質ゲート3）」を参照）。claude CLI の OAuth 認証切れ（401 authentication_failed）が検出された場合は、レート制限と同格のシステム的失敗として扱われ、更新の投入前にチェーン全体が中断されます（詳細は後述の「トラブルシューティング > 17. Claude CLI の認証切れでドキュメント更新が中断される」を参照）。

api.md / `api_<aux>.md`（API リファレンス）だけは、書き込み前に専用の追加ゲート（ゲート5）で検査され、不合格なら旧ファイルがそのまま残ります（2026-10-31 追加。後述の「高度な設定 > API リファレンス（api.md）の書き込みゲート」を参照）。

ドキュメントの新規作成は `ClaudeCreateDocumentation`、既存ドキュメントの更新は `ClaudeUpdateDocumentation` で行います（後述の「高度な設定 > ドキュメントの自動生成・更新」を参照）。

英語版ドキュメント（`docs/en/`）を日本語版と並べて作る場合は、`"EnglishDocs"` オプションを使います（2026-10-08 追加）。設定の詳細は後述の「高度な設定 > 英語版ドキュメント（EnglishDocs オプション）」を参照してください。ライセンス文を固定したい場合の `"LicenseHolder"` オプションもあわせて説明しています。

### 7. LLMGraph DAG 並列度の設定

LLMGraph DAG 実行における各カテゴリの最大並列度をグローバルに設定できます：

```mathematica
(* カテゴリ別の最大並列度（グローバルデフォルト） *)
$LLMGraphMaxConcurrency["cli"]        = 2  (* CLI テキスト呼び出し *)
$LLMGraphMaxConcurrency["cli-vision"] = 1  (* CLI 画像付き呼び出し *)
```

並列度の解決優先順位は以下のとおりです：

1. `taskDescriptor["maxConcurrency"][abstractCat]`（ジョブ固有のオーバーライド）
2. `$LLMGraphMaxConcurrency[abstractCat]`（グローバルデフォルト）
3. `1`（フォールバック）

LLMGraph DAG やチャンクジョブなどの非同期 LLM 呼び出しの最終結果は、ジョブのアンカー直後（結果セルと同じ場所）に通知として書き込まれます（2026-10-02 変更。以前はノートブックの現在の選択位置に書いていたため、別の場所に出ることがありました）。結果は SIEM と台帳にも記録され、失敗は分類コードのみが残ります。

### 8. UI フォントの設定（オプション）

`$ClaudeStandardFont` は `ClaudeEval` が生成する出力コード（Grid / Column / Style / Button 等）で統一的に使用される標準フォント名です。プロンプトに埋め込まれ、生成コードの FontFamily 指定を強制します。デフォルトは `"Yu Gothic UI"` です。

```mathematica
(* UI フォントの確認・変更 *)
$ClaudeStandardFont          (* 現在の設定を確認 *)

$ClaudeStandardFont = "Meiryo UI"   (* 変更例 *)
```

日本語環境で生成コードのフォントが崩れる場合にこの変数を設定してください。パッケージロード後いつでも変更でき、次回以降の `ClaudeEval` 生成コードに反映されます。

### 9. エージェント継続プロンプトの結果文字数（オプション）

`$ClaudeAgentResultMaxChars`（既定 6000）は、反復エージェント（`ClaudeEval` / `ClaudeRuntime`）の継続プロンプトに載せる**直近ターンの評価結果（RedactedResult）とツール結果 1 件の最大文字数**です（2026-09-15 追加）。

```mathematica
(* 現在の設定を確認 *)
$ClaudeAgentResultMaxChars

(* 長文の読み取りを多用するワークフローでは大きめに設定 *)
$ClaudeAgentResultMaxChars = 12000
```

動作の要点は次のとおりです：

- **詳細表示する直近ターン**には評価結果の全文（最大 `$ClaudeAgentResultMaxChars` 字の `RedactedResult`）がそのまま載ります。`RedactedResult` が空の場合は `Summary` が使われます。
- **古いターン**は従来どおり `Summary`（200 字）に要約されます。エージェントはターン履歴以外に記憶を持たないため、差分を書く直前の数ターン分だけ全文を必要とする、という設計です。
- **ツール結果 1 件**は `Max[3000, $ClaudeAgentResultMaxChars]` 字まで載ります（従来の 3000 字を下回ることはありません）。
- 値は `NBAccess`$NBRedactedResultMaxLength` と揃えることが推奨されます。

以前は Summary 200 字 / RedactedResult 500 字 / ツール結果 3000 字が上限で、`SlideGraphSectionText` / `SlideNotebookText` のような長文の読み取りが毎回途中で切れ、エージェントが本文を読めないまま推敲を続けて迷走する（1 ページ目を読み直す → 今度は 2 ページ目が落ちる、の往復になる）事故がありました。既定値の引き上げにより、この往復は解消されています。

### 10. ローカル LLM ツールループの表示レベル（オプション、2026-10-14 変更）

ローカル LLM（`lmstudio` など）のツールループは、モデルがツールを呼ぶたびに情報行を出すことができます。`$ClaudeLocalToolLoopVerbose` はその表示レベルを制御します。

```mathematica
(* 既定: Automatic = 告知すべき事象だけを出す *)
$ClaudeLocalToolLoopVerbose = Automatic

(* デバッグ用: 1 呼び出しごとの情報行（"[ToolLoop] name -> N chars"）も出す *)
$ClaudeLocalToolLoopVerbose = True

(* 何も出さない *)
$ClaudeLocalToolLoopVerbose = False
```

| 値 | 動作 |
|----|------|
| `Automatic`（既定） | 告知すべき事象（ツールが時間内に終わらない・Abort・例外で結果がエラー文字列に置き換わった）だけを `⚠ [ToolLoop] <ツール名>: ...` として警告表示します。 |
| `True` | 上記に加え、1 呼び出しごとの情報行（`[ToolLoop] <ツール名> -> N chars`）も表示します（デバッグ用）。 |
| `False` | 何も表示しません。 |

以前の既定（`True`）では 1 ターンに十数行の情報行がメッセージ窓に並び、本当の警告が埋もれていたため、既定を `Automatic` に変更しました。従来どおり全呼び出しを表示したい場合は `True` を設定してください。

## 動作確認

### 1. 基本動作の確認

```mathematica
(* シンプルなクエリテスト *)
ClaudeQuery["こんにちは。数学の問題を解いてもらえますか？"]

(* セッション状態の確認 *)
ClaudeSessionStatus[]
```

### 2. コード生成機能のテスト

```mathematica
(* 非同期コード生成のテスト *)
ClaudeEval["フィボナッチ数列の最初の10項を計算する関数を作成してください"]
```

### 3. パッケージ操作のテスト

```mathematica
(* テスト用パッケージの作成 *)
ClaudeCreatePackage["testpkg", "簡単な挨拶関数を含むパッケージを作成"]

(* パッケージ履歴の確認 *)
ClaudeUpdatePackageHistory[]
```

### 4. 新機能のテスト

```mathematica
(* パッケージ更新とapi.md自動更新のテスト *)
ClaudeUpdatePackage["testpkg", "新機能を追加", "UpdateApiMd" -> True]

(* 結果を踏まえてバグ修正を継続（履歴から自動取得） *)
ContinueUpdate["エラーを修正してください"]

(* キーワード連携のテスト（maildbキーワードを含むクエリ） *)
ClaudeQuery["メールを処理するプログラムを作りたい"]
```

`ContinueUpdate[]` は引数なしで呼び出すと、直前の `ClaudeUpdatePackage` の履歴を自動的に参照してバグ修正を継続します。直前の履歴が見つからない場合は、パッケージ名を明示的に指定してください：

```mathematica
(* パッケージ名を明示して継続 *)
ContinueUpdate["testpkg", "追加の修正指示"]
```

### 5. ドキュメント生成・更新のテスト

```mathematica
(* ドキュメント一式の新規作成 *)
ClaudeCreateDocumentation["testpkg"]

(* 英語版 docs/en/ も同時に作成し、ライセンス著作権者を指定 *)
ClaudeCreateDocumentation["testpkg", "EnglishDocs" -> True, "LicenseHolder" -> "Taro Yamada"]

(* 直近の _documentupdate バックアップを基準にドキュメントを更新（既定） *)
ClaudeUpdateDocumentation["testpkg"]

(* GithubRepositories のコミット版を基準に更新 *)
ClaudeUpdateDocumentation["testpkg", Baseline -> "Github"]

(* 特定のファイルのみを更新対象に指定 *)
ClaudeUpdateDocumentation["testpkg", TargetFiles -> {"api.md"}]

(* examples/ 配下の全 *.md を一括更新 *)
ClaudeUpdateDocumentation["testpkg", TargetFiles -> {"examples/*"}]
```

`ClaudeUpdateDocumentation` の `Baseline` オプション、`TargetFiles` オプションについては後述の「高度な設定 > ドキュメントの自動生成・更新」を、`EnglishDocs` / `LicenseHolder` オプションについては「高度な設定 > 英語版ドキュメント（EnglishDocs オプション）」を参照してください。

### 6. ClaudeRuntime の動作確認（オプション）

ClaudeRuntime をインストールした場合は、以下で動作を確認できます：

```mathematica
(* ClaudeRuntime を読み込んで有効化 *)
<< ClaudeRuntime`
$UseClaudeRuntime = True

(* 通常の ClaudeEval がランタイム経由で動作することを確認 *)
ClaudeEval["斜方投射のグラフを描いてください"]

(* ランタイム一覧を確認 *)
Keys[ClaudeRuntime`Private`$iClaudeRuntimes]

(* $UseClaudeRuntime を False に戻すと従来モードに復帰 *)
$UseClaudeRuntime = False
```

### 7. ChatGPT Codex provider の動作確認（オプション）

ChatGPT Codex CLI をインストールした場合は、provider を `chatgptcodex` に切り替えて動作を確認できます：

```mathematica
(* Windows では先にこの PC の Codex サンドボックス検証状態を確認 *)
ClaudeCodexSandboxStatus[]

(* provider を Codex に切り替え（モデルは CLI 既定を使用） *)
$ClaudeModel = {"chatgptcodex", Automatic}

(* Codex 経由でコード生成 *)
ClaudeEval["1 から 100 までの和を求めてください"]

(* provider を Claude Code に戻す *)
$ClaudeModel = {"claudecode", "claude-opus-5"}
```

`$ClaudeModel` を `{"chatgptcodex", Automatic}` に設定すると、`ClaudeEval` / `ClaudeQuery` が Codex CLI 経由で実行されます。`Automatic` は Codex CLI の既定モデルを使用します。具体的なモデルを指定する場合は `$ChatgptCodexModel` を設定するか、パレットの `M:` ボタンで選択します（「ChatGPT Codex のモデル管理」を参照）。

Codex provider は専用の非同期 bridge（バックグラウンドでの CLI 起動と結果ポーリング）で動作するため、実行中にカーネルがブロックされることはありません。ただし Windows では、この PC のサンドボックスが未検証・検証失敗の間、Codex は起動されず警告が表示されます（「1b. ChatGPT Codex CLI のインストール」の「Codex の Windows サンドボックス検証」を参照）。

Codex の健全性は SystemDoctor 向けの probe `ClaudeCodexHealthProbe[]` で確認できます（後述の「デバッグ情報の取得」を参照）。

### 8. 仕様実装ワークフローの動作確認（オプション）

`CreateImplementationWorkflow` を使うと、承認済み設計仕様を SourceVault 管理下の codified ワークフローパッケージとして自動実装できます：

```mathematica
(* 承認済み仕様テキストまたは sv:// URI から実装ワークフローを生成 *)
jobId = CreateImplementationWorkflow["myWorkflow",
  "ユーザー入力を受け取り、Wolfram Alpha で検索して結果を返す関数を実装する"]

(* 実行状態を確認（フェーズ・モデル・ラウンド数を Dataset で表示） *)
ClaudeImplStatus[]

(* ライブ監視パネルをノートブックセルに表示 *)
ClaudeImplMonitor[]

(* 生成されたワークフローを起動 *)
LaunchImplementationWorkflow["myWorkflow", {}]
```

`CreateImplementationWorkflow` の実装担当は、利用可能な場合にウルトラモデルクラス（`ClaudeUltraModelSpec` で解決、CLI 優先・有料 API ゲート付き）を使用し、`$ClaudeModel` はそのフォールバックとなります。`$ClaudeAdvisaryModel`（検証担当）との間で合意に達するまでラウンドを繰り返すほか、生成したテストを新規カーネルで実行して通過することを求める proven-code ゲートも課せられます。進捗はウィンドウステータスバーにリアルタイム表示されます（実行モデル・フェーズ・ラウンド数）。

`$ClaudeUltraEnabled = False` に設定すると、ウルトラモデルへのアップグレードを抑制し、常に `$ClaudeModel` がそのまま使用されます。

実装担当は、プロジェクト内 API や外部 API を実物のドキュメント／コードで検証できない場合、推測でコードを生成せずに実行を中断する fail-closed 方針で動作します。中断時は `ClaudeImplStatus[]` の結果が `FinalStatus -> "Blocked"` となり、ノートブックには次のような警告セルが書き込まれます：

```
⚠ Implementation STOPPED (fail-closed): a required API could not be verified against ground truth, so nothing was generated on a guessed API.
```

この場合は `BlockReason` に示された未検証の API を確認し、依存パッケージの api.md を用意する、または `Notes` オプションで API の詳細を補足したうえで再実行してください。

```mathematica
(* 仕様バージョン管理の確認 *)
ClaudeSpecStatus[]                        (* 現在のノートブックプロジェクトの仕様状況 *)
ClaudeSpecVersions[]                      (* 記録された仕様・レビューバージョン一覧 *)
ClaudeSpecText["sv://snapshot/..."]       (* 特定バージョンの仕様テキストを取得 *)
ClaudeOpenSourceVaultURI["sv://..."]      (* sv:// URI の内容を新しいノートブックで開く *)
```

### 9. 分離検査の動作確認（オプション）

NBAccess 分離原則の検査・修正（`ClaudeCheckSeparation` / `ClaudeFixSeparation`）は、実行のたびに実行記録が残ります（2026-11-01 追加）。実行状況は実行管理の表で確認でき、止まった実行の閉じ込みや、修正のバックアップからの復元もそこから行えます（後述の「高度な設定 > 分離検査の実行記録と実行管理」を参照）。

```mathematica
(* 分離原則の検査 *)
ClaudeCheckSeparation["testpkg"]
```

## 後方互換性について

claudecode は ClaudeRuntime および ClaudeTestKit の導入にあたり、**既存のワークフローへの影響がゼロになるよう設計**されています。

| 機能 | 従来の動作 | ClaudeRuntime 有効時 |
|------|-----------|----------------------|
| `ClaudeEval["..."]` | CLI 経由で実行 | Runtime 経由で実行 |
| `ClaudeQuery["..."]` | CLI 経由で実行 | 変更なし（ClaudeQuery は常に CLI 経由） |
| `ClaudeUpdatePackage` | 従来どおり | `ClaudeUpdatePackageViaRuntime` にルーティング可 |
| セッション履歴 | ノートブック TaggingRules に保存 | 変更なし |

- `$UseClaudeRuntime` のデフォルト値は `False` であり、ClaudeRuntime パッケージが存在しない環境でも claudecode は正常に動作します。
- ClaudeTestKit は開発・テスト用の独立したパッケージであり、claudecode 本体の動作には一切影響しません。
- ClaudeOrchestrator は claudecode の上位レイヤーとして動作する独立したパッケージです。claudecode 本体の動作には影響しません。
- `$ClaudeAgentResultMaxChars` は既定値（6000）のままでも従来の呼び出し方法を一切変更しません。継続プロンプトに載る直近ターンの情報量が増えるだけで、古いターンの Summary（200 字）要約は従来どおりです。
- `$ClaudeLocalToolLoopVerbose` の既定値は `True` から `Automatic` に変わりました（2026-10-14）。従来の「毎回の情報行表示」が必要な場合は `True` を明示してください。
- Web egress guard への PrivacyLevel 申告は、SourceVault / SourceVault_webguard が未ロードの環境では何もしません。
- `ClaudeQueryAsync` の `"CallbackOnFailure"` オプション（2026-10-20 追加）は既定 `True` です。見えるノートブックで失敗したとき、従来の赤字表示に加えて callback が `"Error: …"` で 1 回呼ばれるようになります。従来どおり赤字だけにしたい場合は `"CallbackOnFailure" -> False` を指定してください。
- `ClaudeCheckSeparation` / `ClaudeFixSeparation` の公開インタフェースと戻り値は従来どおりです（2026-11-01）。実行記録は公開関数の外側で包む形で追加されたため、呼び出し方法は変わりません。
- api.md の自動更新は、書き込み前の追加検査（2026-10-31）に合格した場合のみファイルを書き換えます。不合格の場合は旧ファイルがそのまま残り、従来のように不完全な応答で上書きされることはありません。

また、`ClaudeUpdateDocumentation` の `Baseline` オプションの既定値は `"LastDocUpdate"` であり、従来どおり直近の `_documentupdate` バックアップを差分基準とします。`Baseline -> "Github"` を明示しない限り、既存のドキュメント更新ワークフローの挙動は変わりません。`"EnglishDocs"` オプションも既定は `Automatic` で、`doc_options.json` に記述が無ければ従来どおり日本語版（`$Language`）のみを生成・更新します。

## 設定のカスタマイズ

### プライバシー設定

機密データを扱う場合の設定：

```mathematica
(* プライベートモデルの設定 *)
$ClaudePrivateModel = {"lmstudio", "local-model", "http://127.0.0.1:1234"}

(* 自動プライベートモード *)
ClaudeEval["機密データの処理", AutoPrivate -> True]
```

ローカル LLM へプロンプトを送る際の PrivacyLevel の扱い（Web egress guard への申告）については、後述の「高度な設定 > Web egress guard への PrivacyLevel 申告」を参照してください。

### パフォーマンス設定

```mathematica
(* 履歴コンパクションの設定 *)
ClaudeHistorySize[]
ClaudeCompactHistory[]

(* 再帰実行の深度制限 *)
$ClaudeEvalMaxDepth = 5

(* 継続プロンプトに載せる直近ターン結果の最大文字数（既定 6000） *)
$ClaudeAgentResultMaxChars = 6000
```

`$ClaudeAgentResultMaxChars` を大きくすると長文の読み取り結果がエージェントに届きやすくなりますが、そのぶん継続プロンプトのトークン消費が増えます。逆に小さくするとトークンは節約できますが、長文の途中切れによる読み直しが増えます（詳細は「初期設定 > 9. エージェント継続プロンプトの結果文字数」を参照）。

### Web 検索設定

```mathematica
(* Web検索設定（Claude Code CLI組み込み、無料） *)
ClaudeEval["最新の技術情報を調べてください", WebSearch -> True]

(* WebFetch設定（API経由、課金あり、Fallback->True必須） *)
ClaudeEval["このURLの内容を要約して", WebFetch -> True, Fallback -> True]
```

### ChatGPT Codex のモデル管理

ChatGPT Codex のモデル名は SourceVault が一元管理します。具体的な LLM モデル ID を `claudecode.wl` 等のソースに直書きせず、SourceVault のモデルレジストリから解決する設計です。

SourceVault をインストールしている場合、まず一度モデルレジストリを更新します：

```mathematica
(* SourceVault の読み込み *)
Needs["SourceVault`"]

(* Codex のモデルカタログを取得してレジストリを更新 *)
SourceVaultRefreshModelRegistry["Providers" -> {"chatgptcodex"}]
```

`SourceVaultRefreshModelRegistry` は `codex debug models` を実行してモデルカタログを取得し、コンパイル済みレジストリに登録します。登録後は次のように確認できます：

```mathematica
(* Codex の選択可能なモデル一覧 *)
SourceVaultListModels["chatgptcodex"]

(* 用途（intent）に応じたモデル解決 *)
ClaudeResolveModel["chatgptcodex", "code-heavy"]
```

claudecode のパレットで provider を `ChatGPTCodex` に切り替えると、`M:` ボタンのモデル候補はこの SourceVault レジストリから取得されます。SourceVault をロードしていない場合や、レジストリ更新前は、最小限のフォールバック候補（`Automatic`、`gpt-6.3-astra`）のみが表示されます。

`Automatic` を選ぶと Codex CLI の既定モデルが使われます（`config.toml` の `model` キーを省略）。具体的なモデルを選ぶと、そのモデル名が Codex 実行時の設定に反映されます。

パレットの `M:` ボタンで表示される Claude 系モデル（claudecode / anthropic provider）の候補バージョンは、SourceVault のモデルレジストリ（`ClaudeResolveModel`）から動的に解決されます。SourceVault がロードされている場合、パレットを開くたびに最新の登録モデルが候補として反映されます。

#### アドバイザリーモデルの設定（仕様レビュー・実装ワークフロー用）

`$ClaudeAdvisaryModel` は、仕様レビュー＆改訂オーケストレーターワークフローや `CreateImplementationWorkflow` における Codex（アドバイザリー）役のモデルを指定します。`$ClaudeModel` と同じ `{provider, model}` タプル形式で指定します。

```mathematica
(* 既定値: {"chatgptcodex", "Automatic"} （Automatic = Codex CLI 既定モデル） *)
$ClaudeAdvisaryModel = {"chatgptcodex", "Automatic"}

(* 具体的なモデルを指定する場合 *)
$ClaudeAdvisaryModel = {"chatgptcodex", "gpt-6.3-astra"}
```

`$ClaudeAdvisaryModel` を明示的に設定しない場合、ワークフロー実行時に `{"chatgptcodex", "Automatic"}` が自動的に使用されます。なお、ベア文字列 `"chatgptcodex"` も後方互換のため引き続き受け付けます。

注意：`$ClaudeAdvisaryModel` への単純な代入はカーネルセッション限りで、次回のカーネル起動時にはデフォルトへ戻り、仕様ワークフローは静かに Codex を再び使用します。恒久的に設定を固定したい場合は、ディスクに永続化されロード毎に再適用される SourceVault のインテントマップを使用してください：`SourceVaultSetModelIntent["$ClaudeAdvisaryModel", {"claudecode", "code-heavy"}]`（インテント指定）または `{"claudecode", "claude-opus-5"}`（固定モデル ID 指定）。セッション内の手動代入はこのレイヤーによって上書きされません。

#### ウルトラモデルクラスの設定（仕様実装ワークフロー用）

`$ClaudeUltraEnabled` は、仕様生成・仕様実装ワークフローにおいて実装担当役を SourceVault モデルレジストリのウルトラモデルクラス（intent `"code-ultra"` / `"ultra"`、例: `claude-fable-5`）にアップグレードするかどうかを制御します（既定 `False`。2026-08-03 のオーナー方針変更により、暗黙のアップグレードで共有 fable セッション利用枠を消費してしまう事故を防ぐため、既定は明示的な `$ClaudeModel` / `$ClaudeAdvisaryModel` 尊重に切り替わりました）。アドバイザリー役（`$ClaudeAdvisaryModel`）は影響を受けません。

```mathematica
(* ウルトラモデルへのアップグレードを有効にする場合は明示的に True を設定 *)
$ClaudeUltraEnabled = True

(* 既定 (False): 常に $ClaudeModel がそのまま使用される *)
$ClaudeUltraEnabled = False
```

`ClaudeUltraModelSpec[]` は現在のウルトラクラスモデルを `{provider, modelId}` スペックとして解決します。provider 優先順位は CLI 優先（`{"claudecode", <id>}`）で、有料 API（`{"anthropic", <id>}`）はノートブックの有料 API 許可がある場合のみ考慮されます。ウルトラモデルが利用できない場合（レジストリエントリなし・CLI 利用不可・レート制限中・`$ClaudeUltraEnabled = False`）は `$Failed` を返し、呼び出し元は `$ClaudeModel` にフォールバックします。

```mathematica
(* ウルトラクラスモデルの解決確認 *)
ClaudeUltraModelSpec[]
(* 例: {"claudecode", "claude-fable-5"} または $Failed *)

(* 特定のノートブックに対して解決 *)
ClaudeUltraModelSpec[EvaluationNotebook[]]
```

## トラブルシューティング

### よくある問題と解決方法

#### 1. node-pty のインストールエラー

```mathematica
(* 手動でのnode-ptyインストール *)
RunProcess[{"cmd", "/c", "npm install node-pty"}, 
  ProcessDirectory -> FileNameJoin[{$packageDirectory, "claudecode_runtime"}]]
```

#### 2. Claude Code CLI の接続エラー

- API キーの確認：`claude auth status`
- ネットワーク接続の確認
- ファイアウォール設定の確認

#### 3. パッケージ読み込みエラー

```mathematica
(* 依存パッケージの確認 *)
FileExistsQ[FileNameJoin[{$packageDirectory, "NBAccess.wl"}]]
FileExistsQ[FileNameJoin[{$packageDirectory, "github.wl"}]]

(* キャッシュのクリア *)
ClearAll["ClaudeCode`*"]
Get["claudecode.wl"]
```

定義の無い関数が呼ばれたとき、同名で定義を持つ記号が別のコンテキストにあれば、その旨のメッセージ（`A defined symbol with the same name exists: ...`）が添えられます。読み込み順や修飾漏れの手掛かりになります。

#### 4. メモリ不足エラー

```mathematica
(* 履歴のコンパクション *)
ClaudeCompactHistory[]

(* 履歴サイズの確認 *)
ClaudeHistorySize[]
```

#### 5. パッケージキーワードマップの問題

```mathematica
(* キーワードマップの確認 *)
$ClaudePackageKeywordMap

(* キーワードマップのリセット *)
$ClaudePackageKeywordMap = <||>

(* パッケージの再読み込みでキーワード再登録 *)
Get["maildb.wl"]
Get["github.wl"]
```

#### 6. CUDA 拡張が読み込めない

CUDA 関連のタスクを実行する際に以下の警告が表示される場合：

```
⚠ CUDA extension (cuda.wl) is required but could not be loaded.
```

`cuda.wl` を `$packageDirectory` に配置してください。CUDA が不要なタスクであれば、この警告は無視して構いません。

```mathematica
(* CUDA パッケージの存在確認 *)
FileExistsQ[FileNameJoin[{$packageDirectory, "cuda.wl"}]]
```

#### 7. タスクが停止しない・フリーズする

内部タスクは共有ポーリングタスク機構により一元管理されています。パッケージリロード時には旧タスク（孤児タスクを含む全共有ポーリングタスク）が自動的に停止・除去されます。

タスクが応答しない場合は `ClaudeAbort[]` で強制停止できます。`ClaudeAbort[]` を実行すると確認ダイアログが表示され、停止対象（Claude CLI 非同期タスク・共有ポーリング・フォールバック API・Orchestrator の wolframscript ドライバ）が一覧表示されます。なお、並列カーネルは `ClaudeAbort[]` では停止されません。

```mathematica
(* 全タスクの強制停止（確認ダイアログが表示される） *)
ClaudeAbort[]

(* パッケージ再読み込みによるクリーンアップ（孤児タスクも含めて全停止） *)
Get["claudecode.wl"]
```

**API 過負荷（HTTP 529）とレート制限の区別について**

Claude API サーバが一時的な過負荷状態（HTTP 529）になった場合、以前は「利用制限」と誤表示されることがありましたが、現在は正しく「一時的なサーバ過負荷」として区別して表示されます。HTTP 529 は利用制限ではなく一時的な現象であり、しばらく待つと自動的に回復します。

**フロントエンドが外部要因で占有されているときの probe 見送り（2026-10-10）**

フロントエンドが他の処理（たとえば開いている大きなデッキを操作する「☁」ボタンの処理中）で占有されているとき、claudecode は応答性確認の probe を投げずに見送ります。claudecode 自身のパレットボタンの処理中も同様に見送られます。以前は probe がフロントエンドの待ち合わせに入って止まる事例が実測されていました（ボタン処理中を示す内部カウンタ `iClaudeHoldFE` で判定します。ヘッドレス実行では probe は常に True で挙動は変わりません）。設定は不要です。

他パッケージのパレット（SourceVault の SystemDoctor パレット等）のボタン処理も、同じカウンタで包まれるようになりました（2026-11-01）。ダイアログやウインドウを開くなどフロントエンドとやり取りする処理を包み、Abort でも解除されます。

**残留 WolframKernel プロセス一覧が自動表示されない場合（共有カーネルの席枯渇時）**

2026-08-04 の実測で、共有カーネル環境では `tasklist` と `SystemProcesses` のどちらも `TimeConstrained` で打ち切れずフロントエンドを固めてしまう事例が確認されました（プロセス列挙は FE を固めるリスクがあるため自動では行いません）。このため、席枯渇（seat-exhaustion）レポートに含まれる残留 Wolfram プロセスの一覧表示は既定 OFF です。

一覧が必要な場合は、端末で以下を実行して確認してください：

```
tasklist /FI "IMAGENAME eq WolframKernel.exe"
```

フリーズのリスクを理解したうえで自動列挙を有効化したい場合は、以下を設定してください（既定 OFF）：

```mathematica
$iOrchListProcessesOnBlock = True
```

#### 8. ClaudeRuntime が見つからない・ロードできない

`$UseClaudeRuntime = True` に設定した状態で ClaudeRuntime が見つからない場合、警告が表示されますが claudecode 本体は引き続き動作します：

```mathematica
(* ClaudeRuntime パッケージの存在確認 *)
FileExistsQ[FileNameJoin[{$packageDirectory, "ClaudeRuntime", "Kernel", "init.wl"}]]

(* ClaudeRuntime を使用しない場合は False に設定 *)
$UseClaudeRuntime = False
```

ClaudeRuntime の複数の sub-file は、いずれも `BeginPackage["ClaudeRuntime`"]` で始まります（2026-10-02 の整理）。

#### 9. ChatGPT Codex provider のエラー

provider を `chatgptcodex` に設定して `ClaudeEval` がカスケード失敗する場合、いくつかの原因が考えられます。

**Codex CLI が見つからない**：Codex CLI がインストールされ、PATH が通っているか確認してください。

```bash
codex --version
```

PATH に追加されていない場合は `$ChatgptCodexExe` に Codex CLI のフルパスを指定できます：

```mathematica
$ChatgptCodexExe = "C:\\Users\\<user>\\.local\\bin\\codex.exe"
```

**認証エラー（401 Unauthorized）**：Codex CLI にログインしていない場合、Codex 実行が認証失敗で終了します。一度ターミナルで `codex login` を実行してください。

```bash
codex login
```

**無効なモデル名での失敗**：存在しないモデル名を指定すると Codex CLI が起動時に失敗します。SourceVault のモデルレジストリを更新し、`SourceVaultListModels["chatgptcodex"]` で有効なモデル名を確認してください。モデル名が不確かな場合は `$ChatgptCodexModel = Automatic`（CLI 既定モデル）にすると確実に動作します。

```mathematica
(* 確実に動作する既定モデルに戻す *)
$ChatgptCodexModel = Automatic
```

**サンドボックス未検証で Codex が起動しない（Windows、2026-10-02 追加）**：次のような警告が表示された場合は、この PC の Codex サンドボックス（Windows mxc）が検証されていないか、検証に失敗しています。

```
⚠ Codex was not started: its sandbox (Windows mxc) has not been verified on this PC yet.
⚠ Codex was not started: the last check found that the Codex sandbox (mxc) does not work on this PC (<reason>).
⚠ The Codex CLI or the sandbox backend changed since the last check, so Codex will not run until the sandbox is verified again.
⚠ Codex was not started because the Codex CLI could not be run. Check the installation and codex login, then ...
```

`ClaudeCodexSandboxStatus[]` で状態（`NotVerified` / `AuthFailed` など）と理由を確認してください。Codex CLI のバージョンを上げた後は再検証が必要です。CLI のインストールや `codex login` に問題がある場合は、先にそれらを直してから再検証してください。検証結果はマシン名ごとに保存されるため、別の PC で検証済みでも、この PC では改めて検証が必要です。

**問題切り分け**：Codex 実行ごとの一時ディレクトリ（既定では `$TemporaryDirectory` 配下の `claudecode-chatgpt-codex`）に、`codex_stderr_*.log` というセッションログが残ります。Codex CLI が出力したエラー内容はこのログで確認できます。

#### 10. ドキュメント更新で「前回バックアップが見つからない」

`ClaudeUpdateDocumentation`（既定の `Baseline -> "LastDocUpdate"`）は、直近の `_documentupdate` バックアップとの差分を基準にドキュメントを更新します。過去の `_documentupdate` バックアップが存在しない場合は基準が取れず、エラーが表示されます。

```mathematica
(* まずドキュメント一式を新規作成してから更新する *)
ClaudeCreateDocumentation["pkg"]
```

GithubRepositories のコミット版を基準にしたい場合は、バックアップの有無に関係なく `Baseline -> "Github"` を指定できます（`GithubRepositories/<パッケージ名>` にコミット版ソースが配置されている必要があります）。

```mathematica
ClaudeUpdateDocumentation["pkg", Baseline -> "Github"]
```

`GithubRepositories` ディレクトリが存在しない場合は、`Baseline -> "LastDocUpdate"` を使用してください。

#### 11. ドキュメント更新チェーンが「進行中」と表示される

`ClaudeUpdateDocumentation` は同じパッケージへの多重起動を防ぐガードを備えています。既に更新チェーンが実行中の場合は以下のような警告が表示され、二重起動は行われません：

```
⚠ <パッケージ名> のドキュメント更新が既に進行中です。完了を待ってから再実行してください。
```

チェーンが異常終了してガードが解放されない場合は、`$ClaudeDocUpdateStaleSeconds`（既定 1800 秒）経過後に自動解放されます。すぐに解放したい場合は以下を実行してください：

```mathematica
(* ドキュメント更新チェーンのガードを手動解放 *)
$iDocUpdateActive = KeyDrop[$iDocUpdateActive, "pkg"]
```

待機時間を短縮する場合は `$ClaudeDocUpdateStaleSeconds` を小さな値に設定してください：

```mathematica
(* スタイル上限を短縮（例: 5分） *)
$ClaudeDocUpdateStaleSeconds = 300
```

**再開（resumption）について**：更新が API エラー等で途中中断した場合、再実行すると同一サイクル内であれば成功済みのファイルは自動的にスキップされます。「✅ All documents already updated in this cycle.」または「✅ Target documents already updated in this cycle.」と表示された場合は、当該サイクルの対象ファイルが既に全て処理済みであることを意味します。ソースコードを変更してから再実行すると新しいサイクルとして扱われます。

ドキュメント更新が外部ワーカープロセス経由で実行されている場合（後述の「高度な設定 > ドキュメント更新の外部プロセス実行」を参照）、進行中判定はカーネル内メモリだけでなく claim ファイルでも行われます。そのため、ノートブックやカーネルを再起動しても実行中のワーカーは正しく検知され、二重起動が防止されます。

**複数ファイルの更新失敗によるチェーン中断**：並列更新中に API エラー・利用制限・プロバイダ内部エラー・空応答などのシステム的失敗が複数のファイルで発生した場合、チェーン全体が中断され以下のメッセージが表示されます：

```
⚠ Doc update aborted (N failed)
```

N は失敗したファイルの数を示します。この場合、`$ClaudeDocRetryDelay` 秒待ってから再実行すると、成功済みファイルはスキップされ、失敗分のみ再試行されます。切り詰め・サイズ退行・タイトル不整合などの品質失敗は個々のファイル単位でスキップされるのみでチェーン全体は中断されません（2026-07-09 改訂。詳細は「切り詰め検出（品質ゲート3）」を参照）。

#### 12. 仕様実装ワークフローが「fail-closed」で中断される

`CreateImplementationWorkflow` の実装ラウンドで、実装担当が必要な API（プロジェクト内 API・外部 API を問わず）を実物のドキュメント／コードで検証できなかった場合、推測でコードを生成せずに実行を中断します。この場合 `ClaudeImplStatus[]` の `FinalStatus` は `"Blocked"` となり、ノートブックには以下の警告セルが書き込まれます：

```
⚠ Implementation STOPPED (fail-closed): a required API could not be verified against ground truth, so nothing was generated on a guessed API.
```

`BlockReason` に未検証の API が示されます。依存パッケージの api.md を `$packageDirectory` に用意する、または `CreateImplementationWorkflow` の `Notes` オプションで API のシグネチャや使用例を補足したうえで再実行してください。

#### 13. LLM バックエンドが応答しない・利用不可と表示される

`ClaudeBackendAvailableQ` を使うと、LLM バックエンドの事前可用性チェック（preflight）を手動で実行できます。結果は 60 秒間キャッシュされます。

```mathematica
(* claudecode バックエンドの可用性確認 *)
ClaudeBackendAvailableQ[{"claudecode", Automatic}]

(* lmstudio バックエンドの可用性確認 *)
ClaudeBackendAvailableQ[{"lmstudio", "my-model", "http://localhost:1234"}]

(* キャッシュを無視して再取得 *)
ClaudeBackendAvailableQ[{"lmstudio", Automatic}, "Refresh" -> True]
```

返り値は `<|"Available" -> True|False, "Reason" -> "OK"|"NotRunning"|"ModelNotLoaded"|"RateLimited"|"ProviderNotDesignated"|...|>` 形式の Association です。`"Reason"` が `"NotRunning"` の場合はサーバ未起動、`"ModelNotLoaded"` の場合はモデル未ロード、`"RateLimited"` の場合はレート制限中、`"ProviderNotDesignated"` の場合は前述の「フォールバックモデルの設定 > ローカル LLM エンジンのマシン別排他」により自機を指す指定外のローカル provider として止められたことを示します。

`/api/v1` 系にしか対応していないサーバは state 情報が取得できないため、可用性チェックでブロックされません（既知の挙動）。

#### 14. docs/docs/ にネストした重複ドキュメントが検出される

`ClaudeUpdateDocumentation` / `ClaudeCreateDocumentation` は、`docsDir` 配下に `docs/docs/` のようにネストしたサブディレクトリ内の重複ドキュメントを自動検出し、更新対象から除外します。これは Dropbox 同期や git 操作の事故によって生じる root ドキュメントファイルの重複コピーであり、放置すると次回以降のドキュメント更新でも繰り返し検出され続けます。検出時は次のような警告が表示されます：

```
⚠️ docs/docs/ にネストした重複ドキュメントを検出した (N 件)。更新対象から除外します。削除を推奨: <path>
```

表示されたパスの重複ファイルを削除することを推奨します。この機能は設定不要で自動的に動作します（2026-07-08 修正：除外判定の比較対象はフィルタ前の全ファイル一覧から取得されるため、`docsDir` 自体が `docs` という名前であっても正しく判定されます）。

#### 15. TargetFiles に指定したファイル名がエラーになる

`TargetFiles` に許可されていないファイル名を指定すると、以下のようなエラーが表示されます：

```
TargetFiles に不正なファイル名 "xxx.md" が含まれています。許可されるファイル: README.md, api.md, setup.md, user_manual.md (補助 api_*.md も可)
```

許可されるのは root ドキュメント（README.md / api.md / setup.md / user_manual.md）、補助 api ドキュメント（`api_<aux>.md`）、および `docsDir/examples` 配下の個別ファイル（`examples/<name>.md`）または一括指定マーカー（`examples/*`）です。ファイル名を確認し、対象を絞り込んでから再実行してください（詳細は後述の「TargetFiles オプション（更新対象ファイルを明示指定する）」を参照）。

#### 16. ドキュメント更新中に「ワーカーが完了マーカーを残さず終了しました」と表示される

`ClaudeUpdateDocumentation` が外部 wolframscript ワーカー経由で実行された際（後述の「高度な設定 > ドキュメント更新の外部プロセス実行」を参照）、ワーカーが完了マーカーを残さずに終了すると以下の警告が表示されることがあります：

```
⚠ ワーカーが完了マーカーを残さず終了しました (ライセンス席枯渇の可能性)。
```

これは主に Wolfram Engine のライセンス席が一時的に枯渇し、ワーカープロセスが正常に起動・完了できなかったことが原因です。他の Wolfram カーネル・ワーカーが同時に多数起動していないか確認し、しばらく待ってから `ClaudeUpdateDocumentation` を再実行してください。同一サイクル内であれば成功済みファイルはスキップされ、未処理分のみ再試行されます。

なお、この席枯渇レポートに残留 WolframKernel プロセスの一覧を含めるかどうかは、前述の「7. タスクが停止しない・フリーズする」内の説明のとおり既定 OFF です。手動で確認する場合は端末で `tasklist /FI "IMAGENAME eq WolframKernel.exe"` を実行してください。

#### 17. Claude CLI の認証切れ（OAuth セッション期限切れ）でドキュメント更新が中断される

`claude` CLI が 401 authentication_failed を返した場合、OAuth セッションが期限切れになったとみなされ、レート制限と同格のシステム的失敗として記録・警告表示されます。この記録が有効な間、`ClaudeUpdateDocumentation` は**投入前ゲート**により、1 件もドキュメントを投入せずに中断し、再ログインを促します（再試行では回復しないため、無駄な API 呼び出しを避けるための fail-fast 動作です）。

```
⛔ README.md 失敗: Claude CLI の認証が切れています (OAuth セッション期限切れ)。ターミナルで claude を起動し再ログインしてください。
```

判定は次の 2 系統で行われ、API は叩きません：

1. 直近のレスポンスで検出した 401 authentication_failed の記録
2. `~/.claude/.credentials.json` のトークン有無

外部 wolframscript ワーカー経由・カーネル内実行のどちらの経路でも同じ判定が働くため、実行方式によらず確実に検知されます。

**対処法**：ターミナルで `claude` を起動し、再ログインしてください。

```bash
claude
```

再ログイン後、`.credentials.json`（資格情報ファイル）が更新されたことを検知すると、記録は自動的にクリアされ、次回の `ClaudeUpdateDocumentation` 実行から通常どおり更新が再開されます。資格情報ファイルの更新を追跡できない環境向けの保険として、記録から 30 分経過すると自動的に無効化されます。

状態確認・手動クリアには以下を使用します：

```mathematica
(* claude CLI の認証状態を確認（認証切れなら Association、問題なければ None） *)
ClaudeAuthStatus[]

(* 誤検出などで記録をクリアしたい場合（通常は再ログインで自動クリアされる） *)
ClaudeAuthClear[]
```

#### 18. llamacpp / freetoken サーバへの画像送信が「NoVision」エラーになる

`llamacpp` / `freetoken` provider（llama.cpp のサーバモード）へ画像付きのクエリを送信すると、以下のようなエラーが返ることがあります：

```
Error: NoVision: llamacpp サーバ (http://<host>:<port>) は画像入力を受け付けません。
llama-server が multimodal projector 無しで起動されています
(起動時に --mmproj <mmproj-*.gguf> を指定するか、/etc/llm-server.env の MMPROJ= を設定して
systemctl restart llama-server)。それまで画像は送らず、テキストのみで問い合わせてください。
```

これは、送信前に `GET /props` の `modalities.vision` を確認する preflight チェック（2026-09-11 追加）、または実送信時に返った「画像入力は非対応」エラーの正規化のいずれかによるものです。原因は多くの場合、`llama-server` が `--mmproj`（multimodal projector, `mmproj-*.gguf`）無しで起動されていることです。本来 vision 対応のモデルでも、`--mmproj` 無しで起動していれば同じエラーになります。

一度 NoVision と判定されると、同じサーバ（server root 単位）への以後の画像送信は、キャッシュ期間内（既定 300 秒）は自動的に抑制されます。サーバを `--mmproj` 付きで再起動した後は、キャッシュの自然失効を待つか、次を実行して即座にキャッシュを破棄してください：

```mathematica
(* llamacpp/freetoken サーバの画像入力可否キャッシュを破棄 *)
ClaudeLlamaCppForgetModalities[]
```

古い build で `modalities` フィールドが返らない場合や `/props` に到達できない場合は、可否不明として扱われ、送信は止められません（この場合は実送信結果からエラーが返ることがあります）。

なお、接続失敗（サーバ未起動など）のエラーメッセージには接続先ホストが常に併記されます。接続先が `localhost` と表示されているのに LAN 上の別機のサーバを使うつもりだった場合は、`localInit.wl` 側の URL 上書き設定やパレットの URL 設定を確認してください（上書きが効いていないカーネルは既定の `127.0.0.1` を指してしまいます）。

#### 19. エージェントが長文の読み取り結果を読めず、同じ箇所を読み直す

`ClaudeEval` / `ClaudeRuntime` の反復エージェントが、`SlideGraphSectionText` / `SlideNotebookText` のような長文を読み取る評価を繰り返しているのに本文を把握できていない場合、継続プロンプトに載る結果が上限で切り詰められている可能性があります。

```mathematica
(* 継続プロンプトに載せる直近ターン結果の上限を確認・拡大 *)
$ClaudeAgentResultMaxChars          (* 既定 6000 *)
$ClaudeAgentResultMaxChars = 12000  (* 長文読み取りが多い場合 *)
```

エージェントはターン履歴以外に記憶を持たないため、直近ターンの評価結果（`RedactedResult`）が途中で切れると、1 ページ目を読み直す → 今度は 2 ページ目が落ちる、という往復に陥ります。既定値（6000 字）でも大半のケースは解消しますが、より長い本文を一度に扱う場合はこの値を引き上げてください（詳細は「初期設定 > 9. エージェント継続プロンプトの結果文字数」を参照）。なお、古いターンは設計上つねに Summary（200 字）へ要約されるため、本文の全文が必要な作業は直近ターン内で完結させる構成が有効です。

#### 20. ClaudeRuntime で「二重実行防止」により Input セルが自動評価されない

ClaudeRuntime を使ったコード実行で、LLM 応答からエージェントが再抽出したコードブロックが、runtime 側で既に実行済みの式と一致する（または実行済みコードの一部である）場合、Input セルへの書き込みは行われますが自動評価は抑制されます（二重実行防止ガード、2026-09-18 修正）。この場合、以下のようなメッセージが表示されます：

```
ℹ️ runtime が実行済みの式です。Input セルは書かれましたが自動評価はされません (二重実行防止)。必要なら手動で Shift+Enter してください。
```

このガードは、`GitHubCreateRepository` のような非冪等な操作を runtime が既に実行済みであるにもかかわらず、LLM 応答から再抽出したコードが誤って自動評価され、2 回目の実行が「422 name already exists」のようなエラーで失敗する事故を防ぐために追加されました。判定材料は「runtime state（`LastProposal["RawCode"]` や `LastExecutionResult` 付きの `ExecutionResult` メッセージ）から集めた実行済みコード集合」であり、誤判定は「自動評価しない」側に倒れる設計です（安全側）。

必要な場合は、Input セルを選択して手動で Shift+Enter を押せば実行できます。

提案の呼び出しが「定義の無い関数」のまま返ってきた場合（`ClaudeUpdatePackage` / `ClaudeCreatePackage` / `ClaudeRestorePackage` 等が未ロードの場合など）は、成功扱いにはならず失敗として扱われます（2026-10-01 修正）。

#### 21. ClaudeRuntime で大きな図を含む結果が壊れて表示される（2026-09-22 修正）

ClaudeRuntime の実行結果が内部の表示サイズ上限を超えた場合、以前は縮退表現として `Shallow` を適用していましたが、`Graphics` を含む式では `Shallow` が `GraphicsBox` の中身を `Skeleton` に置き換えてしまい、フロントエンドが「GraphicsBox の書式が不正」「GraphicsComplexBox は 1 個の引数で呼ばれました」というエラーを出してピンクの空セルになる事故がありました（Resonite タブレット経由で送った 60×60 の `ContourPlot` で実測）。

現在は、図（`Graphics` / `Graphics3D` / `Image` / `Legended` / `Graph` / `GeoGraphics` / `Image3D` / `Dataset` を含む式）が表示サイズ上限を超えた場合、まずラスタライズして画像に変換することで見た目を保ったまま軽量化します（96 dpi 固定・幅 1000 px 上限・Byte 型画像）。ラスタライズも失敗する場合のみ従来どおり `Shallow` に縮退しますが、その結果 `GraphicsBox` の中に `Skeleton` が残ってしまうケースでは縮退表現を表示せず、サイズ超過を示す注記のみを表示します。

この修正は設定不要で自動的に動作します。

#### 22. CLI が API エラーを返す（古い CLI で新しいモデルを指定した場合など、2026-09-24 追加）

claude CLI が API エラー（4xx 等）を result 行で返した場合（例：Opus 5.5 を古い CLI 2.1.278 で呼ぶと `400 claude_code_version_too_old`）、以前は `ReasonClass` 由来の「TransportTransient」などの分類名しか表示されず、原因が分かりませんでした。現在は、result 行の API エラー文言（本文は result 行の `"result"` 文字列）がそのまま失敗理由として返されます。同期 CLI 呼び出しでは CLI の出力形式を JSON にして result オブジェクトを受け取ることで、この文言と usage 情報を取り出しています（2026-10-23）。`2>&1` で混ざる stderr の行（CLI の警告など）は JSON ではないため読み飛ばされます。

新しいモデルを指定して `claude_code_version_too_old` が出た場合は、Claude Code CLI を更新してください。

```bash
claude --version
```

失敗した場合の失敗理由には、原因に応じた対処が 1 行で添えられます。

#### 23. ノートブックの承認ボタンが「既に処理済み」と表示される（2026-09-23 追加）

ClaudeRuntime の承認 UI（❓ 通知 / NeedsApproval セル / 承認・中止ボタン）は、ResoniteRealtime のワールド内タブレットなどノートブック外から承認済みの場合、ボタンを押すと次のような案内を表示します：

```
ℹ️ This approval was already handled (runtime status: <status>). ワールド内タブレット等で承認済みか、実行が進行中です。結果はこのノートブックに表示されます。
```

これは異常ではありません。処理済み（承認済み・実行中・完了）の承認には再度の承認を行わず、案内のみを表示します。結果は従来どおりノートブックの結果セルに出ます。通知セルは、ジョブのアンカー直後（結果セルと同じ場所）に書き込まれます。

#### 24. 英語版ドキュメントが更新されない・「未更新分は次回のドキュメント更新で再試行します」と表示される（2026-10-08 追加）

英語版（`docs/en/`）は、日本語版の更新が終わったあとに 1 件ずつ順に英訳して追従させます（詳細は後述の「高度な設定 > 英語版ドキュメント（EnglishDocs オプション）」を参照）。英訳中に API エラー・利用制限・認証切れ・ワーカー死亡が起きると、残りの英訳は打ち切られ、次のように表示されます：

```
⚠ ... 未更新分は次回のドキュメント更新で再試行します。
```

これは異常ではありません。日本語版は更新済みで、英語版の基準（日本語版の内容ハッシュ）は更新されないため、`ClaudeUpdateDocumentation` を再実行すれば未更新分だけが再び英訳されます。品質ゲート（サイズ退行・切り詰め・タイトル・見出し構成の不整合）に落ちた場合は、1 回だけ再試行してもなお通らなければ、そのファイルの英語版は書き換えず次のファイルへ進みます。

#### 25. ローカル LLM のツールループで警告が表示される・情報行が出なくなった（2026-10-14 追加）

ローカル LLM のツールループ中に次のような警告が表示されることがあります：

```
⚠ [ToolLoop] <ツール名>: <理由>
```

これは、ツールが時間内に終わらなかった、Abort された、または例外で結果がエラー文字列に置き換わったことを示します。表示は `$ClaudeLocalToolLoopVerbose` が `False` 以外のとき常に行われます。一方、以前の既定で出ていた 1 呼び出しごとの情報行（`[ToolLoop] <ツール名> -> N chars`）は、既定の `Automatic` では出なくなりました。必要なら次のように `True` を設定してください（詳細は「初期設定 > 10. ローカル LLM ツールループの表示レベル」を参照）：

```mathematica
$ClaudeLocalToolLoopVerbose = True
```

#### 26. Web egress guard の判定が想定より厳しい・緩い（2026-10-14 追加）

ローカル LLM のツールループが `web_search` / `get_document` で送るクエリや URL の判定は、claudecode が SourceVault_webguard へ申告した PrivacyLevel（文脈 PL）に基づきます。申告値は「評価セルの PL」「`ClaudeQuery` の `PrivacyLevel` オプション」「評価スコープの透かし」の最大値です（後述の「高度な設定 > Web egress guard への PrivacyLevel 申告」を参照）。想定と異なる判定になる場合は、評価セル側の PL と、`ClaudeQuery` に渡した `PrivacyLevel` を確認してください。SourceVault / SourceVault_webguard が未ロードの場合は申告自体が行われません。

#### 27. ClaudeQueryAsync が失敗したのに callback が呼ばれる・呼ばれない（2026-10-20 追加）

`ClaudeQueryAsync` は、CLI のタイムアウト・空応答・利用上限・Fallback 全滅などで失敗した場合、見えるノートブックでは従来どおり赤字のエラーを表示したうえで、`"CallbackOnFailure"`（既定 `True`）に従い callback を `"Error: …"` で 1 回呼びます。callback へ渡す文面が `Error` で始まらない場合は `Error: ` が前置されます。赤字のエラー表示はそのまま残り、自動セル化は行われません。

callback で状態を戻す呼び出し元（たとえば PresentationListener の `llmBusy`）が、失敗時に callback が呼ばれないために「処理中」のまま固まる事故を防ぐための動作です。応答（または Fallback 経路の失敗）が先に届いた場合は、失敗通知は重複して送られません。

```mathematica
(* 従来どおり赤字だけにして callback を呼ばない場合 *)
ClaudeQueryAsync["...", callback, nb, "CallbackOnFailure" -> False]
```

隠しノートブックでは既定でこの通知は行われません。詳細は後述の「高度な設定 > 非同期クエリ（ClaudeQueryAsync）の失敗通知と画像つき問い合わせ」を参照してください。

#### 28. api.md の自動更新が「失敗」または「スキップ」になる（2026-10-31 追加）

api.md / `api_<aux>.md` の更新では、通常の品質ゲートに加えて、書き込み前に次の追加検査（ゲート5）が行われます。不合格の場合はファイルを書き換えず、旧ファイルがそのまま残ります。

```
✗ api.md の自動更新に失敗 (無効な応答/タイトル不整合/サイズ退行): ...
⛔ [i/N] ... 1 応答で出し切れない大きさのため API doc の更新をスキップしました。
```

主な原因と対処は次のとおりです。

- **既存の API doc が 1 応答で出し切れない大きさ**：このとき更新は LLM に投げずにスキップされます。出力上限で途中切れした応答が成功扱いで書き込まれる事故（旧 78 KB の応答に地の文が付き、43 項目が消えた）を防ぐための措置です。対処は、補助モジュールを `api_<aux>.md` に分割するか、変更点を手で追記することです。
- **項目が消えた・本文が大きく縮んだ**：旧版の見出しにあった公開シンボルが、対応ソースに `::usage` が残っているのに新版から消えた場合は不合格です。縮小量の判定には `$iDocApiShrinkLimit` を使い、正当に削除されたシンボル（`::usage` が消え、見出しからも消えたもの）の節は旧版の長さから差し引いて比べます。
- **末尾に LLM の地の文がある**：末尾の数行（`$iDocApiTailLines`）に、「更新が完了しました」「変更は不要です」「ご確認ください」のような LLM の地の文や、会話の続き（出力上限後の継続ターン等）が出ている場合は書き込まれません。
- **ソースから `::usage` を読めない**：削除の正当性を確かめられないため、項目消失の検査は厳しい側に倒されます。

旧版が無い（新規作成の）場合は、末尾の地の文の検査だけが行われます。詳細は後述の「高度な設定 > API リファレンス（api.md）の書き込みゲート」を参照してください。

#### 29. 分離検査・修正の実行が「途切れ」「中止」と表示される（2026-11-01 追加）

`ClaudeCheckSeparation` / `ClaudeFixSeparation` は、実行のたびに開始と終了を記録します。終了記録の無いまま実行プロセスが消えた場合、次の基準で「途切れ」（`Abandoned`）として閉じられます。

- 外部実行：デッドライン（上限）に 5 分を加えた時間を過ぎたもの
- 前面実行：6 時間を過ぎたもの

「途切れ」は、中止・ワーカー死亡・放置などで終了記録が残らなかったことを示します。途中経過のバックアップは引き継がれます。別のカーネルのノートブックで実行中のものは、ここからは止められません。そのノートブックで評価を中断してください。

SystemDoctor の健全性 probe は、24 時間以内に失敗した実行があれば `"Degraded"`（`"SeparationRunFailed"`）、終了記録のない途切れた実行があれば `"Degraded"`（`"SeparationRunAbandoned"`）と判定し、それ以外は `"OK"` とします。詳細は後述の「高度な設定 > 分離検査の実行記録と実行管理」を参照してください。

### デバッグ情報の取得

```mathematica
(* 詳細な状態情報 *)
ClaudeStatus[]
ClaudeSessionStatus[]

(* アクセス設定の確認 *)
ClaudeShowAccessConfig[]

(* パッケージ更新履歴の確認 *)
ClaudeUpdatePackageHistory[]

(* バックアップ履歴の確認 *)
ClaudeBackupDataset[]

(* SIEM 診断イベントの確認（直近 40 件） *)
ClaudeDiagEvents[]

(* 件数を指定して確認 *)
ClaudeDiagEvents[20]

(* この PC の Codex サンドボックス検証状態 *)
ClaudeCodexSandboxStatus[]

(* この PC の Codex 健全性 probe（SystemDoctor 用。ローカルファイルのみ読む） *)
ClaudeCodexHealthProbe[]
```

`ClaudeDiagEvents[n]` は SIEM spool（diag-spool、マシンローカル）の直近 n 件を新しい順の Dataset で返します。SourceVault service による ingest 前でも、自マシンの運用イベント（SpawnFailed / ScheduleSubmitFailed 等）をリアルタイムで確認できます。Codex の実行結果（`LLMCall`、Provider `chatgptcodex`）や、LLMGraph DAG・チャンクジョブの非同期 LLM 呼び出しの最終結果も同じ spool に記録されます（失敗は分類コードのみ）。

`ClaudeCodexHealthProbe[]` は、この PC の Codex の健全性を返す SystemDoctor 用 probe です（`SourceVault_diagnostics` が `"Codex"` として登録します）。Codex 作業ディレクトリの実行結果台帳、直近の `codex_stderr_*.log`、サンドボックスの状態という**ローカルファイルだけ**を読み、プロセスは起動しません。結果は `"Health"`（`OK` / `Degraded` / `Failing`）と `"ReasonCode"` を持つ Association です。判定は次のとおりで、結果は 10 分間キャッシュされます。

| Health / ReasonCode | 条件 |
|------|------|
| `Failing` / `CodexAllFailing` | 直近 7 日間に Codex が 2 回以上失敗し、成功が 1 回もない |
| `Failing` / `CodexSandboxUnavailable` | Codex を使っているが、サンドボックスの自己テストに失敗している |
| `Degraded` / `CodexSandboxNotVerified` | Codex を使っているが、この PC のサンドボックスが未検証 |
| `OK` / `CodexHealthy` | 上記のいずれにも当てはまらない |
| `OK` / `NotApplicable` | Codex を使っていない |

オプションは `"WindowDays"`（既定 7）と `"UseCache"`（既定 `True`）です。台帳が空でも stderr ログから失敗を数えます。

サンドボックス起因の失敗は、その後に自己テストが通っていれば解決済みとして数えられません（`ClaudeCodexSandboxSetup[]` 実行直後に再び「Setup を実行して」と警告し続けないための措置です）。認証切れなどほかの原因による失敗は、検証では直らないため残ります。

## 高度な設定

### ドキュメントの自動生成・更新

claudecode は、パッケージのドキュメント一式（README.md / api.md / setup.md / user_manual.md）を LLM で生成・更新する関数を備えています。

- **`ClaudeCreateDocumentation["pkg"]`** ― ドキュメント一式を新規作成します（既存内容を無視して新規生成）。
- **`ClaudeUpdateDocumentation["pkg"]`** ― 既存ドキュメントを、ソース差分に基づいて更新します。

```mathematica
(* ドキュメントの新規作成 *)
ClaudeCreateDocumentation["pkg"]

(* 既存ドキュメントの更新（差分ベース） *)
ClaudeUpdateDocumentation["pkg"]
```

`ClaudeUpdateDocumentation` は同じパッケージへの多重起動が禁止されています。既に更新チェーンが実行中の場合は警告が表示され、完了まで再実行は行われません。チェーンが異常終了して解放されなかった場合は `$ClaudeDocUpdateStaleSeconds`（既定 1800 秒）経過後に自動解放されます。claude CLI の OAuth 認証切れが検出されている間は、投入前ゲートによりチェーンそのものが開始されません（前述の「トラブルシューティング > 17. Claude CLI の認証切れでドキュメント更新が中断される」を参照）。

`ClaudeCreateDocumentation` のオプションには、`Fallback` / `References` / `Demos` / `Disclaimer` / `Acknowledgments` / `License` / `IncludeAuxiliaryAPIs`（既定 `Automatic`）に加え、`"EnglishDocs"` と `"LicenseHolder"` があります（後述）。`ClaudeUpdateDocumentation` も `Baseline` / `TargetFiles` と `"EnglishDocs"` を受け付けます。

`doc_options.json` に保存される README 用オプション（Demos / References / Disclaimer / Acknowledgments / License）の永続化では、ここで扱わないキー（`EnglishDocs` / `LicenseHolder`、および github.wl が書く `Originals` など）が保持されるようになりました（2026-10-08）。従来は上の 6 キーだけを書き出し、他のキーを消していました。

#### 英語版ドキュメント（EnglishDocs オプション）

`"EnglishDocs"` オプション（2026-10-08 追加）は、日本語版（`$Language`）のドキュメントに加えて、英語版を `docs/en/` に作るかどうかを制御します。

```mathematica
(* 英語版 docs/en/ も作る *)
ClaudeCreateDocumentation["pkg", "EnglishDocs" -> True]

(* 英語版を作らない。既存の en/ は history へ退避して削除 *)
ClaudeUpdateDocumentation["pkg", "EnglishDocs" -> False]

(* 既定: doc_options.json の "EnglishDocs" を踏襲（記述なし = $Language のみ） *)
ClaudeUpdateDocumentation["pkg", "EnglishDocs" -> Automatic]
```

| `"EnglishDocs"` の値 | 動作 |
|------|------|
| `True` | 日本語版に加えて英語版 `docs/en/` も作り、以後の更新でも追従します。`doc_options.json` に記録されます。 |
| `False` | 英語版を作りません。既存の `en/` は history へ退避したうえで削除し、日本語版から日英切替行も外します。 |
| `Automatic`（既定） | `doc_options.json` の `"EnglishDocs"` を踏襲します。記述が無ければ `$Language` のみ（従来どおり）です。 |

動作の要点は次のとおりです：

- 英語版は、日本語版の各ドキュメントを 1 件ずつ**逐次**に LLM へ英訳して作ります。英訳結果は、サイズ退行・切り詰め・タイトル・見出し構成（柵 ``` / ~~~ の外にある ATX 見出しのレベル列と開き柵の数）の構造ゲートを通ったものだけが書き込まれます。品質失敗は 1 回再試行し、それでも通らなければそのファイルをスキップして次へ進みます。API エラー・利用制限・認証切れ・ワーカー死亡のときは残りの英訳を打ち切り、未更新分は次回の更新で再試行されます。
- 有効なとき、日本語 doc を書き換えるたびに、対応する `en/` を英訳で追従させます。英語版は通常の再生成対象には含まれません（同名除外）ので、日本語版が先に更新されることが前提です。基準は日本語版の現内容ハッシュで、これと食い違う英語版だけが再英訳されます。基準が未記録の英語版は追従不要とみなされます。
- 日本語版と英語版の先頭には、相互リンクの**日英切替行**が付きます。日本語版には `**日本語** | [English](...)`、英語版には `[日本語](...) | **English**` の形式で、英語版ができたときに日本語側にも自動で付与されます。切替行はハッシュ計算から除かれ、連続空行も 1 行に詰めてから計るため、切替行の有無で再英訳が起きることはありません。LLM の整形処理が先頭の切替行を前置きとして削ってしまう場合も、更新後に復元されます。
- 英語版では、謝辞（`## 謝辞` → `## Acknowledgments`）を英訳に含めます。ライセンスの節（`## ライセンス` → `## License`）は LLM に任せず、固定のライセンス文に置き換えます（次項）。
- 英訳用の LLM 呼び出しは、フロントエンドの出力言語をワーカーへ明示的に渡して行われます（headless wolframscript の `$Language` に左右されません）。

#### ライセンス文の固定（LicenseHolder オプション）

ライセンス文は LLM に生成させず、MIT License の正規の文面で固定されます（2026-10-08）。著作権者は次の優先順位で決まります。

1. `"LicenseHolder"` オプションの明示指定
2. （未指定のとき）`doc_options.json` に `License` があればそれ、無ければ既存 README のライセンス文を保全
3. それも無ければ `$GitHubLicenseHolder`

```mathematica
(* 著作権者を明示して固定する。共著の場合は "A and B" のように指定 *)
ClaudeCreateDocumentation["pkg", "LicenseHolder" -> "Taro Yamada"]
```

共著の場合（例: `"Takahiro Hatsuda and Katsunobu Imai"`）のように、著作権者が `$GitHubLicenseHolder` と異なるパッケージでも、既存の著作権者表記が保たれます。英語版の README でも同じ正規のライセンス文が適用されます。

#### Baseline オプション（差分基準の切り替え）

`ClaudeUpdateDocumentation` の `Baseline` オプションで、ソース差分の基準を切り替えられます。

```mathematica
(* 既定: 直近の _documentupdate バックアップを基準にする *)
ClaudeUpdateDocumentation["pkg", Baseline -> "LastDocUpdate"]

(* GithubRepositories のコミット版を基準にする *)
ClaudeUpdateDocumentation["pkg", Baseline -> "Github"]
```

| `Baseline` の値 | 差分基準 | 用途 |
|------|---------|------|
| `"LastDocUpdate"`（既定） | 直近の `_documentupdate` バックアップ | 前回のドキュメント更新以降の変更を反映（従来動作） |
| `"Github"` | `GithubRepositories/<パッケージ名>` のコミット版ソース | リポジトリのコミット版を基準に、未コミットのソース変更をまとめて反映 |

`Baseline` には `"Github"` と `"LastDocUpdate"` 以外の値を渡しても、自動的に `"LastDocUpdate"` にフォールバックします。

#### `Baseline -> "Github"` での design 新規内容の加味

`Baseline -> "Github"` を指定すると、ドキュメント更新プロンプトには次の 2 つが渡されます：

1. **ソース差分** ― `GithubRepositories/<パッケージ名>` のコミット版ソースと現行ソースとの差分。
2. **design 新規内容** ― `_info` / design ファイルのうち、コミット版以降に追加された設計内容。

design 新規内容は **api.md 以外**（README.md / setup.md / user_manual.md を含む）に添付されます。これにより、ソース差分だけでは読み取れない設計意図や新機能の背景を補い、新しくなった部分の記述を充実させられます。ソース差分も design 新規内容も両方とも空の場合は、ドキュメントの更新は行われません。

`GithubRepositories` ディレクトリの場所は次のとおりです：

```mathematica
FileNameJoin[{$packageDirectory, "GithubRepositories", "pkg"}]
```

このディレクトリにコミット版のソースを配置しておくことで、`Baseline -> "Github"` による差分基準が利用可能になります。

#### ドキュメント更新の再開（resumption）機構

`ClaudeUpdateDocumentation` は同一サイクル内での**再開**をサポートしています。サイクルキーはソースコード内容・更新指示・対象ファイルセットから生成されます（ノートブックコンテキストは毎回変わるため除外されます）。

- 各ファイルの更新に成功すると進捗ファイルに記録されます。
- API エラーや利用制限などで中断した後に再実行すると、同一サイクル内なら成功済みファイルは自動的にスキップされ、失敗・未処理分のみ再試行されます。
- サイクルが全て完了すると進捗ファイルが自動的にクリアされます（次回はソース変更に基づく新しいサイクルとして開始されます）。

すでに全ファイルが更新済みの場合は以下のメッセージが表示されます：

```
✅ All documents already updated in this cycle.
```

特定のファイルのみが更新済みの場合は：

```
✅ Target documents already updated in this cycle.
```

#### 並列ドキュメント更新（20 ファイル以上）

20 ファイル以上のパッケージでは、README 以外のドキュメントを LLM へ並列投入します。並列度の上限は `$LLMGraphMaxConcurrency["cli"]` で制御されます（既定 2）。

並列更新の実行中はウィンドウステータスバーに「完了 N/M • K 並列実行中 • 経過 Ts」がライブ表示されます。更新が完了またはジョブが中断されると、ステータスバーの表示は自動的にクリアされます。

```mathematica
(* ドキュメント更新の並列度を変更する場合 *)
$LLMGraphMaxConcurrency["cli"] = 4
```

より高い並列度を設定するほど更新全体の所要時間が短縮されますが、API レート制限に達しやすくなります。環境に応じて適切な値を設定してください。

API エラー・利用制限・プロバイダ内部エラー・空応答などのシステム的失敗が複数のファイルで発生した場合、チェーン全体が以下のメッセージとともに中断されます：

```
⚠ Doc update aborted (N failed)
```

この場合は再実行すると成功済みファイルをスキップして失敗分のみ再試行されます。なお、切り詰め・サイズ退行・タイトル不整合などの品質失敗は個々のファイル単位でスキップされ、チェーン全体は中断されません（詳細は次項「切り詰め検出（品質ゲート3）」を参照）。

#### ドキュメント更新の外部プロセス実行

`ClaudeUpdateDocumentation` は、画像添付を伴わない等の条件を満たす場合、更新処理をメインカーネルから独立した外部 wolframscript ワーカープロセスに委譲して実行します（2026-07-10 導入、通称 docext）。以前は品質ゲートの再検証処理などが数十秒メインカーネルをブロックしてしまう事故（フリーズループ）があったため、その根絶を目的として導入されました。

- 外部実行の適格性は呼び出しごとに自動判定されます。不適格と判定された場合（画像添付がある、等）は、従来どおりメインカーネル内で処理されます。
- ワーカー起動前に、フロントエンドの応答性を確認する軽量プローブが短いタイムアウトで実行されます。フロントエンドが応答しない場合も従来のカーネル内経路にフォールバックします。この初回プローブ以降、連続呼び出し時のオーバーヘッドは発生しません。フロントエンドが外部要因（パレットボタンの処理中など）で占有されている間は、プローブ自体を投げずに見送ります。
- ジョブの実体（子プロセスと出力ファイル）はディスク側で進行するため、ノートブックを閉じたりカーネルを再起動しても、次回 `ClaudeUpdateDocumentation` 実行時に生存中のワーカーを検知できます。進行中ジョブの追跡に加え、フロントエンド再起動をまたいで生存を検知する claim ファイルによる二重の多重起動防止が行われます（前述の「トラブルシューティング > 11. ドキュメント更新チェーンが「進行中」と表示される」も参照）。
- 外部ワーカーには全体デッドラインが設定されています（実運用での長時間ドキュメント更新の実測を踏まえ、既定で 90 分程度に引き上げ済み）。デッドラインを超過した場合、残りの未処理ファイルは失敗扱いとして処理を終了します。この場合も、同一サイクルの再実行で成功済みファイルはスキップされます。
- ワーカーが完了マーカーを残さず終了した場合は「トラブルシューティング > 16. ドキュメント更新中に『ワーカーが完了マーカーを残さず終了しました』と表示される」の警告が表示されることがあります（ライセンス席枯渇の可能性）。なお、この種の席枯渇レポートで残留 WolframKernel プロセスの一覧が自動表示されない理由は、前述の「トラブルシューティング > 7. タスクが停止しない・フリーズする」内の説明を参照してください（既定 OFF、`tasklist` 等の列挙処理がフロントエンドを固める事例が実測されたため）。
- claude CLI の OAuth 認証切れは、経由するプロセス（外部ワーカー / メインカーネル内）にかかわらず同一のロジックで検出・記録されます。詳細は「トラブルシューティング > 17. Claude CLI の認証切れでドキュメント更新が中断される」を参照してください。
- 英語版（`EnglishDocs`）の追従もこの外部ワーカー経路で実行されます。ジョブの実体はディスク側で進むので、ボタン操作などが終わった次の周回で結果が回収されます。
- 全経路（逐次・並列・外部ワーカー docext・create・api.md 自動更新）が共通の書き込み口 `iSafeWriteDoc` を通ります。書き込みは一時ファイルに書いてから置き換える方式で、書き込み途中で止められてもファイルが半端な状態になりません（2026-10-31）。

この機能は設定不要で自動的に動作し、既存の `ClaudeUpdateDocumentation` の呼び出し方法や `TargetFiles` / `Baseline` オプションには影響しません。

#### 切り詰め検出（品質ゲート3）

LLM レスポンスが切り詰められた（truncated）と判定された場合（例：未閉コードフェンス `` ``` `` が奇数個残っている、文章が途中の開き括弧で終わっているなど）、タイトル不整合やサイズ退行が検出された場合と同様に、そのファイルの更新は品質失敗として扱われます。

**失敗の分類（2026-07-09 改訂）**：

- **システム的失敗**（API エラー・利用制限・認証切れ・プロバイダ内部エラー・空応答）― 従来どおりチェーン全体を即中断します（fail-fast）。
- **品質失敗**（切り詰め・サイズ退行・タイトル不整合）― 当該ファイルのみをスキップして次のファイルの更新に進みます。チェーン全体は中断されません。

README.md の更新では追加のチェックとして、生成された本文が「使用例」セクションまで到達しているかどうかも検証されます。到達していない、または内容が途中で切れていると判定された場合は書き込み自体が拒否され、以下のような警告が表示されます：

```
⚠ iSafeWriteDoc: README body did not reach the usage-examples section (likely truncation). Write rejected.
⚠ iSafeWriteDoc: README body looks truncated. Write rejected.
```

この場合もファイルへの書き込みは行われず、同一サイクルの再実行で README.md の再生成が試行されます。

以前は品質失敗もチェーン全体を即中断していたため、持続的に品質失敗を起こす1ファイル（例：巨大化した setup.md）が残り全部の更新を永遠にブロックしてしまう事故がありました。この改訂により、そうした事故を根絶しています。

品質失敗で前回の再生成が未完了だった場合はまず同一ファイルの再生成が試行されます（このとき単一応答・ツール不使用・コードフェンスを正しく閉じることを強く指示するリトライ通知が付加されます）。再試行しても品質ゲートを通過しない場合は当該ファイルをスキップし、次のファイルへ進みます：

```
⚠ [i/N] <file> の生成が未完了です。再生成します。
⛔ [i/N] <file> をスキップします。ファイルは変更せず次のファイルへ進みます。
```

API エラーや利用制限によるチェーン中断：

```
⚠ <file> の更新を中断しました (API エラー/利用制限/内部エラー)。
```

いずれの場合も、同一サイクルの再実行で未処理・失敗分のファイルのみ再試行されます。

#### API リファレンス（api.md）の書き込みゲート（ゲート5、2026-10-31 追加）

api.md / `api_<aux>.md` は、公開シンボルの項目が並ぶ参照文書で、途中切れや項目の脱落が実害に直結します。このため、全経路の共通書き込み口 `iSafeWriteDoc` で、API doc に限り通常のゲートに加えて次の検査を行います。不合格の理由は `" / "` 区切りで表示され、ファイルは書き換えられません。

| 検査 | 内容 |
|------|------|
| (1) 項目の消失 | 旧版の見出し（柵の外の `##`〜`####`）にあった公開シンボルのうち、対応ソース（`api.md` → `<pkg>.wl`、`api_<aux>.md` → `<pkg>_<aux>.wl`）に `::usage` が残っているものが、新版の見出しから消えていないこと。旧見出しの先頭シンボルが全部残っていることを求めます。 |
| (2) 本文の縮小 | 本文が旧版より `$iDocApiShrinkLimit` を超えて縮んでいないこと。正当に削除されたシンボル（`::usage` が消え、見出しからも消えたもの）の節は、旧版の長さから除いて比べます。 |
| (3) 末尾の地の文 | 末尾（柵外の最後の `$iDocApiTailLines` 行）に、LLM の地の文（完了報告・「変更は不要です」「ご確認ください」など）や、本文ではなく会話の続きになった応答（出力上限に達した後の継続ターン等）が無いこと。 |

ソースから `::usage` を読めない場合は、削除の正当性を確かめられないため (1) を厳しい側に倒します。旧版が無い（新規作成）ときは (3) だけを検査します。さらに、`EndPackage` の有無や応答の構文が壊れていないかも書く前に検査され、元と同じ内容・途中で切れた応答・構文の壊れた応答は書き込まれません。

また、既存の API doc が 1 回の応答で出し切れない大きさ（`$iDocApiShrinkLimit` とは別の、更新用の上限）の場合は、LLM に投げずにスキップし、旧ファイルをそのまま残します。114 KB の claudecode の api.md は 1 応答で再生成できた一方、141 KB の API doc では出力上限で途中切れが発生し、地の文が付いた応答が成功扱いで書き込まれて項目が大量に消えた事例が、このゲートの導入理由です。スキップされた場合は、補助 api を `api_<aux>.md` へ分割するか、変更点を手で追記してください。

この検査は設定不要で自動的に働きます（トラブルシューティング「28」も参照）。

#### 更新提案の自動バージョン保存

`ClaudeUpdateDocumentation` による各ドキュメント更新提案を実行すると、新しい保存バージョンが自動的に作成され、続く更新ターン（auto-save turn）が開始されます。マルチステップのドキュメント更新ワークフローを実行した場合でも、各ステップの追記がまとめて 1 つのバージョンとして完全に保存されます。

#### 補助 api_*.md の鮮度判定（内容ハッシュ基準）

依存パッケージの補助ドキュメント（`api_<aux>.md` のような、モジュール単位の補助 api ファイル）を今回の更新対象に含めるかどうかの判定は、内容ハッシュを基準に行われます。

- 補助ソース（`<pkg>_<aux>.wl`）の内容ハッシュを、`docsDir` 内のサイドカーファイル（`.aux_source_hashes.json`）に記録・保持します。改行コード（CRLF/LF）だけの差異はハッシュ計算前に除去され、無視されます。
- 記録済みハッシュと現在のソース内容ハッシュが一致する場合、ファイルの更新日時（mtime）が変化していても再生成は行われません（内容が実際には変わっていないと判断されるため）。
- 記録済みハッシュが存在しない場合（初回など）は、従来どおり補助ソースと補助ドキュメントの mtime 比較にフォールバックします。この際、変更なしと判定されたタイミングで現在のハッシュを基準として記録し、以後の判定は内容ハッシュ基準に移行します。
- 補助ドキュメントファイルがまだ存在しない場合は新規作成が必要と判定され、対応する補助ソース（`<pkg>_<aux>.wl`）が見つからない場合は判定対象外として扱われます。補助ソースが検出できない `api_<aux>.md` は、更新対象からスキップされます。

以前は補助ソースと補助ドキュメントの mtime を単純比較していましたが、mtime は Dropbox 同期・複数 PC 間での作業・git 操作などソースの内容変更とは無関係な理由でも変化するため、実際には変更されていない補助モジュールまで不要に再生成してしまうことがありました。この判定方式により、そうした無駄な再生成が抑制されます。設定は不要で、`ClaudeUpdateDocumentation` 実行時に自動的に動作します。

#### 補助 api_*.md のキーワード制御（$ClaudePackageAuxKeywordMap）

補助ドキュメント（`api_<aux>.md`）を、パッケージ全体の api.md 注入とは別に、モジュール単位でキーワード条件を絞って注入するかどうかを制御できます。

```mathematica
(* SourceVault パッケージの eagle 補助ドキュメント（api_eagle.md）を、
   "Eagle" または "Exif" というキーワードを含むタスクのときのみ注入 *)
$ClaudePackageAuxKeywordMap["SourceVault"] = <|"eagle" -> {"Eagle", "Exif"}|>;

(* 設定確認 *)
$ClaudePackageAuxKeywordMap
```

`$ClaudePackageAuxKeywordMap` の形式は `<|パッケージ名 -> <|補助名 -> {キーワード...}|>|>` です。パッケージ全体の docs 注入は従来どおり `$ClaudePackageKeywordMap` のキーワードでトリガーされますが、いったんパッケージの docs 注入が発火した後、登録済みの各補助 api_*.md を実際に注入するかどうかは、対応する補助名またはキーワードが task に一致するかどうかで個別に判定されます。未登録の補助 api（`$ClaudePackageAuxKeywordMap` に aux 名が登録されていないもの）は、従来どおり常に注入されます（後方互換）。関連の深いモジュールが多い大規模パッケージで、コンテキストへの無関係な補助ドキュメントの混入を抑えたい場合に設定してください。

複数パッケージのキーワードが同一タスクに一致した場合の注入順序については、前述の「初期設定 > 3. パッケージキーワードマップの設定」を参照してください。

#### docs/docs/ 重複ドキュメントの自動除外

`docsDir` 配下に `docs/docs/` のようにネストしたサブディレクトリがあり、その中に root ドキュメント（README.md / api.md / setup.md / user_manual.md 等）と同名の重複ファイルが存在する場合、これらは Dropbox 同期や git 操作の事故で生じた重複コピーとみなされ、更新対象から自動的に除外されます。除外時には警告が表示され、削除が推奨されます（詳細は前述の「トラブルシューティング > 14. docs/docs/ にネストした重複ドキュメントが検出される」を参照）。この判定は設定不要で自動的に行われ、`docsDir` 自体が `docs` という名前のディレクトリである場合など、紛らわしいディレクトリ名のケースでも正しく重複と非重複を区別します（2026-07-08 修正）。英語版の `docs/en/` は同名除外の対象ですが、重複コピーとしては扱われず、英訳による追従の対象として明示的に除かれます。

#### TargetFiles オプション（更新対象ファイルを明示指定する）

`ClaudeUpdateDocumentation` / `ClaudeCreateDocumentation` は `TargetFiles` オプションで、生成・更新の対象ファイルを明示的に絞り込めます。

```mathematica
(* README.md と api.md のみを更新 *)
ClaudeUpdateDocumentation["pkg", TargetFiles -> {"README.md", "api.md"}]

(* 特定の補助 api ドキュメントのみを更新 *)
ClaudeUpdateDocumentation["pkg", TargetFiles -> {"api_eagle.md"}]

(* examples/ 配下の特定ファイルのみを更新 *)
ClaudeUpdateDocumentation["pkg", TargetFiles -> {"examples/basic.md"}]

(* examples/ 配下に実在する全 *.md を一括更新 *)
ClaudeUpdateDocumentation["pkg", TargetFiles -> {"examples/*"}]
```

許可されるファイル名は次のとおりです：

- root ドキュメント: `README.md` / `api.md` / `setup.md` / `user_manual.md`
- 補助 api ドキュメント: `api_<aux>.md`
- `docsDir/examples` 配下の個別ファイル: `examples/<name>.md`
- `docsDir/examples` 配下の一括指定マーカー: `examples/*`

許可されないファイル名を指定すると「トラブルシューティング > 15. TargetFiles に指定したファイル名がエラーになる」で示したエラーが表示されます。

`TargetFiles` に `"api.md"` を含めると、ソースが新鮮な（未反映の変更がある）補助 api_*.md が自動的に更新対象へ追加されます（前述の「補助 api_*.md の鮮度判定」を参照）。`"examples/*"` を含めると、`docsDir/examples` 内に実在する `*.md` 全件が更新対象に展開されます（2026-07-09 追加）。

**注意**：`examples/*.md` は、通常の自動更新（`Baseline` オプションによる差分検出）の対象からは除外されています。`examples/` 配下のドキュメントを更新するには、`TargetFiles` で個別ファイル（`"examples/<name>.md"`）または一括マーカー（`"examples/*"`）を明示的に指定する必要があります（2026-07-09 変更）。

### 分離検査の実行記録と実行管理（2026-11-01 追加）

`ClaudeCheckSeparation` と `ClaudeFixSeparation`（NBAccess 分離原則の検査・修正）は、実行のたびに開始を記録し、正常終了・中断（Abort）・例外（Throw）のいずれでも終了を記録してから結果を呼び出し元へ返します。公開関数は実行記録で包んだだけで、検査・修正の本体は内部の `iClaudeCheckSeparationCore` / `iClaudeFixSeparationCore` が担当します。呼び出し方と戻り値は従来と変わりません。

```mathematica
ClaudeCheckSeparation["pkg"]
ClaudeFixSeparation["pkg"]
```

NBAccess の `NBAuditPackageSourceText` による検査で、修正前後のソースの検出件数を比較する処理や、修正後にファイルが変更されていないかの確認も、この実行記録の対象です。修正のあとでファイルが変更されていた場合は、`"Force" -> True` を付けない限り元に戻されません（「修正のあとでファイルが変更されています: …。それでも戻すには "Force" -> True。」と表示されます）。

#### 実行管理の表

実行の履歴は、次の列を持つ表で確認できます：`開始` / `種類` / `対象` / `実行` / `状態` / `結果` / `所要`、および操作ボタンの列。列幅は固定です（自動幅だと日時・対象名が折り返し、右端のボタンが欠けたため）。

| 状態 | 表示 | 意味 |
|------|------|------|
| `Aborted` | 中断 | 評価が中断された |
| `Cancelled` | 中止 | 実行管理から中止された |
| `Delegated` | 委譲 | 外部ワーカーなどへ委譲された |
| `NotStarted` | 未開始 | 開始前に止まった |
| `Abandoned` | 途切れ | 終了記録が無いまま実行プロセスが消えた |

- **開始**：対象を（必要なら）ダイアログで選ばせて実行を開始します。席が無いとき（共有カーネルの席枯渇時）は、このカーネルで実行するかを確認します（終わるまでカーネルが塞がります）。自動選択の検査だけは、席が無くてもこのカーネルで続けられます。失敗は戻り値で返され、ダイアログで知らされます。
- **中止**：実行中のものを止めます。別のカーネルのノートブックで実行中のものは、ここからは止められません（そのノートブックで評価を中断してください）。
- **更新**：外部実行は終わっても表が自動では描き直されないため、[更新] を押して最新の状態にします。
- **元に戻す**：修正の実行記録から [元に戻す] を押すと、バックアップに戻せます。読み込み済みのパッケージには、読み込み直すまで反映されません。
- **検出一覧を開く**：ファイルを読み直した今の検出を開きます。開けなかった場合は「検出一覧を開けませんでした。」と表示されます。
- 終了記録の無い実行は、中止・ワーカー死亡・放置のいずれでも閉じられます（外部実行は上限 + 5 分、前面実行は 6 時間を過ぎたら照会せずに `Abandoned` とします）。途中経過のバックアップは引き継がれます。

古い記録は 1 時間に 1 回掃除されます。このとき消えるのは終了記録のあるものだけです。

#### SystemDoctor との連携

SystemDoctor の健全性 probe は、実行記録から次のように判定します（結果は `"Health"` と `"ReasonCode"` を持ちます）。

| Health / ReasonCode | 条件 |
|------|------|
| `Degraded` / `SeparationRunFailed` | 24 時間以内に失敗した分離検査・修正の実行がある |
| `Degraded` / `SeparationRunAbandoned` | 終了記録が無いまま実行プロセスが消えた実行がある |
| `OK` | 上記のいずれにも当てはまらない |

### 非同期クエリ（ClaudeQueryAsync）の失敗通知と画像つき問い合わせ（2026-10-20 追加）

#### 失敗通知（`"CallbackOnFailure"` オプション）

`ClaudeQueryAsync` は、応答が届かないまま失敗した場合に、呼び出し元の callback へ失敗を知らせることができます。

```mathematica
(* 既定 True: 失敗しても callback["Error: …"] を 1 回呼ぶ *)
ClaudeQueryAsync[prompt, callback, nb, "CallbackOnFailure" -> True]

(* 従来どおり赤字のエラー表示だけにする *)
ClaudeQueryAsync[prompt, callback, nb, "CallbackOnFailure" -> False]
```

| 値 | 動作 |
|----|------|
| `True`（見えるノートブックでの既定） | CLI のタイムアウト・空応答・利用上限・Fallback 全滅などで失敗しても、赤字のエラー表示はそのままに、callback を `"Error: …"` で 1 回呼びます。自動セル化は行いません。文面が `Error` で始まらない場合は `Error: ` が前置されます。 |
| `False` | 従来どおり赤字のエラー表示だけです。callback は呼ばれません。 |

隠しノートブックでは、既定で失敗通知は行われません。失敗通知は、ジョブを閉じる前に呼び出し元へ届きます。応答（または Fallback 経路の失敗）がすでに届いている場合は、重複して通知されません。

callback で状態を戻す呼び出し元（PresentationListener の `llmBusy` など）が、失敗時に callback が呼ばれないために状態が戻らず固まる事故を防ぐための仕組みです。

#### 画像つき問い合わせ

`ClaudeQueryAsync` は、`ClaudeQuery` と同じく `{文字列, Image[…], File[path], …}` 形式のリストをプロンプトとして受け付けます。リストの問い合わせは、正規化した本文と画像が渡されます。課金 API が許可されている場合は画像つきで API へ送られ、そうでない場合は CLI 経路で画像ディレクトリが読み取り対象に追加されます。

```mathematica
ClaudeQueryAsync[{"この図を説明してください", img}, callback, nb]
```

#### 応答本文の表示（Markdown / TeX）

応答本文のセルは、`**太字**` を太字に、`` `コード` `` を等幅に変換し、TeX の数式（`\begin{pmatrix}`、`cases`、`aligned` などの環境、ギリシャ文字、`\sum` などの演算子を含む）を組版して表示します。数式の組版方式は、`Typeset` ベースの方式と claudecode 自前のパーサー方式があり、自前方式で解釈できない数式は `Typeset` 方式へ切り替わります。文字列をまたぐ太字の記法は、文字列部分だけを太字にし、数式セルはそのまま保持されます。対にならない `**` や `__` は消されます。設定は不要です。

### Web egress guard への PrivacyLevel 申告（2026-10-14 追加）

ローカル LLM（`lmstudio` / `llamacpp` / `freetoken` など）のツールループでは、モデルが `web_search` / `get_document` のクエリや URL を外部へ送ろうとします。claudecode は、プロンプトをローカル LLM へ送る直前に「渡しているデータの PrivacyLevel の最大値」を SourceVault の関所（SourceVault_webguard）へ申告します。関所はこの値（TTL 内の最大）を**文脈 PL**として、モデルが出す web_search / get_document の URL・クエリの判定に使います。claudecode 本体はパッケージ非依存の設計のため、SourceVault 側が未ロードの場合は申告は何もしません（弱結合）。

申告される PL は次の最大値です：

```
PL = Max[評価セルの PL, ClaudeQuery の PrivacyLevel オプション (1 回で消費), 評価スコープ透かし]
```

| 要素 | 内容 |
|------|------|
| 評価セルの PL | 評価中のセルの PrivacyLevel（取得できない場合は 0.0） |
| `PrivacyLevel` オプション | `ClaudeQuery` に渡した PrivacyLevel。内部変数 `$iClaudeRequestPrivacyLevel` に保持され、**1 回の申告で消費**されて 0.0 に戻ります（次の呼び出しへ持ち越されません）。 |
| 評価スコープ透かし | `SourceVault`SourceVaultEvaluationPrivacy[]` が返す、評価スコープの透かし（SourceVault 未ロード時は 0.0） |

```mathematica
(* 機密を含むプロンプトを PrivacyLevel 付きでローカル LLM へ送る *)
ClaudeQuery["...", PrivacyLevel -> 1.0,
  Model -> {"lmstudio", "local-model", "http://127.0.0.1:1234"}]
```

申告内容には PrivacyLevel のほか、Provider・Model・URL、およびセッション ID が含まれます。ツールループの設定は不要で、SourceVault_webguard がロードされていれば自動的に有効になります。判定が想定と異なる場合の確認方法は「トラブルシューティング > 26」を参照してください。

### CLI MCP サーバの登録（ClaudeRegisterCLIMCPServer）

`ClaudeRegisterCLIMCPServer` は、ヘッドレス claude CLI 実行（`ClaudeQueryBg` / `ClaudeQuery` の内部経路）に MCP サーバを接続登録する関数です。外部パッケージ（例: SourceVault MCP）が自身の MCP サーバを登録するために使用します。claudecode 本体はパッケージ非依存の設計を維持します。

```mathematica
(* MCP サーバを登録する *)
ClaudeRegisterCLIMCPServer["my-server", <|
  "ConfigFn"       -> Function[], (* サーバ稼働中: <|"Url"->..., "Headers"->...|>、停止中: None を返す *)
  "AllowedTools"   -> {"toolName1", "toolName2"},
  "PromptDirective" -> "MCP サーバ経由でデータを取得すること"
|>]

(* 登録済みサーバの一覧を確認 *)
$ClaudeCLIMCPServers
```

**`spec` キーの説明：**

| キー | 型 | 説明 |
|------|---|------|
| `"ConfigFn"` | `Function[]` | サーバ稼働時に `<|"Url"->url, ("Headers"-><|...|>)|>` を返し、停止時に `None` を返す関数。`/health` プローブ等を含み得る。 |
| `"AllowedTools"` | `{文字列...}` または `Function[]` | `--allowedTools` フラグに `mcp__<id>__<tool>` 形式で追加するツール名リスト。`Function[]` を渡した場合は呼び出し時に評価され、その戻り値（リスト）が使用されます（2026-09-22 追加。登録側が外部ツール一覧を動的に返す場合向け。評価に失敗した場合、または戻り値がリストでない場合は空リスト扱いになります）。`--print` モードでは対話的承認ができないため、事前に許可が必要。 |
| `"PromptDirective"` | `String` または `Function[]` | サーバ稼働中にクエリプロンプトへ注入する MCP 優先ポリシーテキスト。`Function[]` の場合は注入時に評価される。 |

同じ `id` で再登録すると既存のエントリが置き換えられます。登録済みの稼働中サーバの read-only ツールは claude CLI 実行時に自動的に許可されます。

```mathematica
(* サーバの登録解除は $ClaudeCLIMCPServers から直接削除 *)
$ClaudeCLIMCPServers = KeyDrop[$ClaudeCLIMCPServers, "my-server"]
```

`$ClaudeCLIMCPServers` は `<|id -> spec|>` 形式の Association で、登録済み MCP サーバのスナップショットを保持します。`ConfigFn` はサーバ稼働時のみ接続情報を返すため、停止中のサーバは自動的に CLI 実行から除外されます。

### ノートブック外からの承認制御（ClaudeRuntimeDecide / $ClaudeRuntimeDisplayHook）

ClaudeRuntime は既定ではノートブックの承認セルのボタン経由で `AwaitingApproval` 状態に応答しますが、ResoniteRealtime のタブレットのような、ノートブック外の UI からプログラムで応答したい場合は `ClaudeRuntimeDecide`（2026-09-22 追加）を使用します。

```mathematica
(* AwaitingApproval の runtime を承認 *)
ClaudeRuntimeDecide[runtimeId, "Approve"]

(* 拒否 *)
ClaudeRuntimeDecide[runtimeId, "Deny"]

(* タイムアウトを延長したうえで承認（秒数指定。Infinity も可） *)
ClaudeRuntimeDecide[runtimeId, {"ApproveTimeout", 300}]

(* 実行中の runtime を中止 *)
ClaudeRuntimeDecide[runtimeId, "Cancel"]
```

`ClaudeRuntimeDecide[runtimeId, decision]` は、ノートブックの承認セルのボタンと同じ処理（承認/拒否/タイムアウト延長 + 結果セル表示 + Job 終了）をダイアログ無しで行います。対象となる Notebook / Tag / JobId は runtime の Metadata から自動的に取得されます。`decision` には `"Approve"` | `"Deny"` | `{"ApproveTimeout", seconds | Infinity}` | `"Cancel"` を指定できます。

戻り値は次のいずれかです：

| 戻り値 | 意味 |
|--------|------|
| `"Approved"` | 承認を実行した |
| `"Denied"` | 拒否を実行した |
| `"Cancelled"` | 実行中の runtime を中止した |
| `"NotAwaiting"` | 対象 runtime が `AwaitingApproval` 状態ではなかった |
| `"NotFound"` | 指定した `runtimeId` の runtime が見つからなかった |

タブレットで承認した場合、ノートブックには「Approved from the in-world tablet. The runtime executes it.」（タイムアウトを延長した場合は「(timeout Ns)」付き）の通知が書かれます。この通知は、現在の選択位置ではなく、ジョブのアンカー直後（結果セルと同じ場所）に書き込まれます（2026-10-02 変更）。すでに処理済みの承認に対してノートブックの承認ボタンを押した場合の案内は、「トラブルシューティング > 23」を参照してください。

`$ClaudeRuntimeDisplayHook`（既定 `None`）は、結果セルへの書き込み前に外部 UI が生の実行結果を横取りするための seam です。`None` を設定した場合は従来どおりノートブック内でのみ表示されます。`Function[<|"RuntimeId" -> ..., "Turn" -> ..., "Raw" -> 生の結果, "Privacy" -> 0-1, "Code" -> 実行コード|>]` を設定すると、結果表示のたびに呼び出されます。

```mathematica
(* 外部 UI (Resonite タブレット等) に生の結果を渡す例 *)
$ClaudeRuntimeDisplayHook = Function[payload,
  MyExternalUI`SendResult[payload["RuntimeId"], payload["Raw"]]];

(* 無効化（既定） *)
$ClaudeRuntimeDisplayHook = None;
```

これらは ResoniteRealtime のタブレットのような、ノートブック外のワールド内 UI から Claude Code の承認フローを制御・観測する用途を想定しています。通常のノートブック単体でのワークフローでは設定不要です。

### パレットサービストグルの登録（ClaudeRegisterPaletteServiceControl）

`ShowClaudePalette` の「プライバシー」セクションのすぐ下には、外部パッケージが自身のバックグラウンドサービスを起動・停止できるトグル欄が表示できます。この欄は `$ClaudePaletteServiceControls`（Association のリスト）で管理され、外部パッケージ（例: SourceVault MCP）が `ClaudeRegisterPaletteServiceControl` で自分自身を登録することで表示されます。claudecode 本体はここでもパッケージ非依存の設計を維持し、具体的なサービス内容は関知しません。

```mathematica
(* 外部パッケージ側での登録例（サービスの起動/停止トグルをパレットに追加） *)
ClaudeRegisterPaletteServiceControl[<|
  "Id"           -> "sourcevault-mcp",
  "RunningQ"     -> Function[SourceVaultMCPRunningQ[]],
  "Start"        -> Function[SourceVaultMCPStart[]],
  "Stop"         -> Function[SourceVaultMCPStop[]],
  "RunningLabel" -> "MCP: 稼働中",
  "StoppedLabel" -> "MCP: 停止中",
  "UnknownLabel" -> "MCP: 不明"
|>]

(* 登録済みトグルの一覧を確認 *)
$ClaudePaletteServiceControls

(* パレットに反映するには再表示 *)
ShowClaudePalette[]

(* 登録解除 *)
ClaudeUnregisterPaletteServiceControl["sourcevault-mcp"]
```

各エントリのキーは `"Id"`（一意な識別子）、`"RunningQ"`（稼働中なら `True`、停止中なら `False`、不明なら `Missing` を返す 0 引数の Function）、`"Start"` / `"Stop"`（実行される 0 引数の Function）、`"RunningLabel"` / `"StoppedLabel"` / `"UnknownLabel"`（トグルの表示ラベル）です。トグルの表示ラベルは `RunningQ` の状態に追従して切り替わります。各ラベルは文字列のほか、表示時に評価される 0 引数の Function（`$Language` に応じたラベル切り替え等に利用）も指定できます。オプションで `"RunningColor"` / `"StoppedColor"` により表示色も指定できます。同じ `Id` で再登録すると既存のエントリが置き換えられます。新規登録・削除後にパレットへ反映するには `ShowClaudePalette[]` を再実行してください。

### LLM ティアルーティングとバックエンド管理

claudecode はタスクのクラスに応じて実行バックエンドを自動選択する LLM ティアルーティング機能を備えています。以下の関数でルーティング状態の確認や手動チェックが行えます。

#### ClaudeResolveLLMTier

`ClaudeResolveLLMTier[class]` はタスククラスに対応するバックエンドを `$ClaudeLLMTierTable` と `ClaudeBackendAvailableQ` による preflight の結果から決定します。

```mathematica
(* タスククラスに対応するバックエンドを解決 *)
ClaudeResolveLLMTier["code"]
(* 例: <|"Candidates" -> {{"claudecode", "opus"}, {"anthropic", "claude-opus-5"}}, "Rejected" -> {}|> *)

ClaudeResolveLLMTier["classify"]
(* ティア表の候補から preflight を通過したものが返る *)

ClaudeResolveLLMTier["general"]
(* "general" は Automatic（従来の provider fallback 連鎖）をそのまま使う *)
```

`"general"` クラスは従来の provider fallback 連鎖を使用します。未知のクラスは `"general"` に降格され、warn が emit されます。タスククラスの候補列（`$ClaudeLLMTierTable`）にローカル provider が含まれる場合も、前述の「フォールバックモデルの設定 > ローカル LLM エンジンのマシン別排他」が適用され、自機を指す指定外のローカル provider は指定 provider（`ClaudeLocalLLMProvider[]`）へ自動的に写し替えられます。

#### ClaudeTaskClassAttributes

`ClaudeTaskClassAttributes[class]` はタスククラスの属性（エスカレーション許可・バリデーター要否など）を返します。

```mathematica
(* コード生成クラスの属性を確認 *)
ClaudeTaskClassAttributes["code"]
(* <|"AllowEscalation" -> False, "RequiresValidator" -> False, ...|> *)

(* 分類クラスの属性を確認 *)
ClaudeTaskClassAttributes["classify"]
(* <|"AllowEscalation" -> True, "RequiresValidator" -> True, ...|> *)

(* 未知クラスは "general" に降格 *)
ClaudeTaskClassAttributes["unknown-class"]
```

現在定義されているタスククラスは `"code"`、`"classify"`、`"general"` などです。`"code"` クラスはエスカレーション禁止・バリデーター不要、`"classify"` クラスはエスカレーション許可・バリデーター必須の設定になっています。

#### ClaudeBackendAvailableQ

`ClaudeBackendAvailableQ[{provider, model, url...}]` は LLM バックエンドの事前可用性チェック（preflight）を実行します。結果は 60 秒間キャッシュされます。

```mathematica
(* claudecode バックエンドの可用性確認 *)
ClaudeBackendAvailableQ[{"claudecode", Automatic}]

(* lmstudio バックエンドの可用性確認（URL 付き） *)
ClaudeBackendAvailableQ[{"lmstudio", "my-model", "http://localhost:1234"}]

(* キャッシュを無視して再取得 *)
ClaudeBackendAvailableQ[{"lmstudio", Automatic}, "Refresh" -> True]
```

返り値の形式：

| キー | 値の例 | 説明 |
|------|--------|------|
| `"Available"` | `True` / `False` | バックエンドが利用可能かどうか |
| `"Reason"` | `"OK"` / `"NotRunning"` / `"ModelNotLoaded"` / `"RateLimited"` / `"StateUnknown"` / `"ProviderNotDesignated"` | 利用可否の理由 |
| `"BaseURL"` | `"http://localhost:1234"` | 接続先 URL（lmstudio 等） |

`"Reason"` が `"RateLimited"` の場合はレート制限中を示します。`"StateUnknown"` は `/api/v1` 系のみ対応するサーバ（state 情報が取得できないため）で返され、この場合はブロックされません。`"ProviderNotDesignated"` は、指定した provider が自機の localhost を指すローカル provider であり、かつ前述の「フォールバックモデルの設定 > ローカル LLM エンジンのマシン別排他」により自機で動かす provider として指定されていない場合に返されます。

#### クラウド provider のディレクティブオンデマンドツールループ（$ClaudeCloudToolLoop）

SourceVault がロードされている場合、`zai` / `kimi` の API モデルも、LM Studio（mcp/sourcevault 経由）や Codex（AGENTS.md index 経由）と同様に、ルール・スキルをオンデマンドで取得できるクライアント側ツールループ経由で動作します（2026-09-08 追加）。`openai` は 2026-12-23 から既定では対象外です。OpenAI の Chat Completions が推論モデルへのツール付きの依頼を拒否する（HTTP 400）ためで、ツールなしで送り、ルールは本文をプロンプトに入れます。`$ClaudeCloudToolLoop = True` にすると対象に戻ります。

```mathematica
(* 既定 Automatic: SourceVault がロードされていれば zai / kimi で有効 (openai は True のときだけ) *)
$ClaudeCloudToolLoop = Automatic   (* Automatic | True | False *)

(* ツールループで公開する SourceVault MCP ツール（既定） *)
$ClaudeCloudToolLoopTools
(* {"sourcevault_directives", "sourcevault_directive_body"} *)
```

ツールループで実行可能なのは `$ClaudeCloudToolLoopTools` に列挙されたツールだけで、いずれも PrivacyLevel 0.0 です。SourceVault のデータツールがクラウドモデルに渡ることはありません。画像などのメディア添付があるクエリはこのツールループの対象外です。

```mathematica
(* 今のターンの DirectiveLevel・決定元・実効モデル・オンデマンドツールアクセスの有無を確認 *)
ClaudeEffectiveDirectiveLevel[]
```

`ClaudeEffectiveDirectiveLevel[]` は `Minimal` | `Standard` | `Full` の DirectiveLevel（モデルの生成世代に応じたディレクティブの詳細度）を、その決定元・実効モデルスペックとあわせて返します。

#### ローカル LLM ツールループの表示レベル（$ClaudeLocalToolLoopVerbose）

ローカル LLM のツールループが出す表示は `$ClaudeLocalToolLoopVerbose`（既定 `Automatic`、2026-10-14 変更）で制御します。`Automatic` ではタイムアウト・Abort・例外など告知すべき事象だけを警告し、`True` で 1 呼び出しごとの情報行（`[ToolLoop] name -> N chars`）も出し、`False` で何も出しません。詳細は「初期設定 > 10. ローカル LLM ツールループの表示レベル」を参照してください。

### 仕様実装ワークフロー（CreateImplementationWorkflow）

`CreateImplementationWorkflow` は、承認済み設計仕様から SourceVault 管理下の codified ワークフローパッケージ（`SVWorkflow_<Name>`）を自動的に実装する機能です。実装担当は利用可能な場合にウルトラモデルクラス（`ClaudeUltraModelSpec` で解決、CLI 優先・有料 API ゲート付き）を使用し、`$ClaudeModel` はそのフォールバックとなります。検証担当（`$ClaudeAdvisaryModel`）との間で合意に達するまでラウンドを繰り返すほか、生成したテストを新規カーネルで実行して通過することを求める proven-code ゲートが課せられます。ウルトラクラスの実装担当は計画フェーズで実装スタイル（native / dag / petri）も選択します。

```mathematica
(* 承認済み仕様から実装ワークフローを生成 *)
jobId = CreateImplementationWorkflow["workflowName", approvedSpec]

(* approvedSpec は sv:// URI、スナップショット ref、または仕様テキスト *)
jobId = CreateImplementationWorkflow["myProcessor",
  "sv://snapshot/Spec/abc123def456"]

(* Notes オプションで補足指示を渡す *)
jobId = CreateImplementationWorkflow["myProcessor",
  specText, "Notes" -> "既存の SourceVault API を活用すること"]

(* モデルをジョブ単位でオーバーライドする場合 *)
jobId = CreateImplementationWorkflow["myProcessor", specText,
  "ClaudeModel"    -> {"claudecode", "claude-opus-5"},
  "AdvisaryModel"  -> {"chatgptcodex", "gpt-6.3-astra"},
  "MaxRounds"      -> 5]
```

実装が完了すると、生成されたワークフローの起動関数がセッションと promptrouter に自動登録されます。進捗はウィンドウステータスバーにリアルタイム表示されます（実行モデル・フェーズ・ラウンド数）。`$ClaudeUltraEnabled = False`（既定）では常に `$ClaudeModel` がそのまま使用されます。ウルトラモデルへのアップグレードを利用したい場合は明示的に `$ClaudeUltraEnabled = True` を設定してください。

実装担当は fail-closed 方針で動作します。実装に必要な API を実物のドキュメント／コードで検証できなかった場合、推測でコードを生成せず実行を中断します。この場合、生成される結果の `FinalStatus` は `"Blocked"` となり、ノートブックには以下のような警告セルが（強調表示で）書き込まれます：

```
⚠ Implementation STOPPED (fail-closed): a required API could not be verified against ground truth, so nothing was generated on a guessed API.
```

`BlockReason` には未検証の API が具体的に示されます。対処法は「トラブルシューティング > 12. 仕様実装ワークフローが「fail-closed」で中断される」を参照してください。

```mathematica
(* 生成されたワークフローを起動 *)
LaunchImplementationWorkflow["workflowName", args]
```

`LaunchImplementationWorkflow` は `SourceVault`SourceVaultLoadWorkflow[name]` でワークフローをロードし、`WorkflowInfo["Launch"]` エントリを `args` で呼び出します。起動コンテキスト・エントリ・結果を含む Association を返します。

#### 仕様実装ワークフローの状態確認

```mathematica
(* 現在のノートブックに関する実行状態を Dataset で表示 *)
ClaudeImplStatus[]

(* 特定ワークフローの状態を確認 *)
ClaudeImplStatus["workflowName"]

(* ライブ監視パネルをセルに表示（約 2 秒ごとに自動更新） *)
ClaudeImplMonitor[]
```

`ClaudeImplStatus[]` は現在のフェーズ・実行中モデル・ステージ・ラウンド・メッセージ、および SourceVault のアーティファクト/検証チェーン数と最新の合意結果（`FinalStatus`。fail-closed で中断した場合は `"Blocked"`）を表示します。ワークフローの実行中は同じ状態がウィンドウステータスバーにも自動表示されます。

#### 仕様バージョン管理

仕様・レビューの各バージョンは SourceVault に記録されます。次の関数でバージョンを参照・管理できます：

```mathematica
(* 現在のノートブックプロジェクトの仕様状況を確認 *)
ClaudeSpecStatus[]

(* 特定プロジェクトの仕様状況 *)
ClaudeSpecStatus["projectName"]

(* 記録された全バージョンの一覧（Dataset: Role/Round/Verdict/URI 等） *)
ClaudeSpecVersions[]
ClaudeSpecVersions["projectName"]

(* 仕様ロールでフィルタ *)
ClaudeSpecVersions["projectName", "spec"]     (* 仕様バージョンのみ *)
ClaudeSpecVersions["projectName", "review"]   (* レビューバージョンのみ *)

(* sv:// URI から仕様テキストを取得 *)
ClaudeSpecText["sv://snapshot/abc123"]

(* sv:// URI の内容を新しいノートブックで開く *)
ClaudeOpenSourceVaultURI["sv://snapshot/abc123"]
```

## 次のステップ

セットアップが完了したら、以下のドキュメントを参照してください：

- **api.md** - 全関数の詳細なリファレンス
- **user_manual.md** - 実用的な使用方法とワークフロー（ClaudeRuntime・ClaudeTestKit の活用方法を含む）
- **README.md** - パッケージの概要と基本情報（ClaudeRuntime・ClaudeTestKit・ClaudeOrchestrator の位置付けを含む）

より詳細な使用方法については：

```mathematica
(* パレットの表示 *)
ShowClaudePalette[]

(* ヘルプ情報 *)
?ClaudeEval
?ClaudeQueryAsync
?ClaudeUpdatePackage
?ContinueUpdate
?ClaudeCreateDocumentation
?ClaudeUpdateDocumentation
?ClaudeCheckSeparation
?ClaudeFixSeparation
?$ClaudePackageKeywordMap
?$ClaudePackageAuxKeywordMap
?$LLMGraphMaxConcurrency
?$UseClaudeRuntime
?$ClaudeLastRuntimeId
?$ClaudeAgentResultMaxChars
?$ClaudeDocUpdateStaleSeconds
?$ClaudeAdvisaryModel
?$ClaudeUltraEnabled
?ClaudeUltraModelSpec
?$ClaudeStandardFont
?$ClaudeLocalLLMProvider
?$ClaudeMachineLocalLLMProvider
?ClaudeLocalLLMProvider
?ClaudeSetLocalLLMProvider
?ClaudeLlamaCppForgetModalities
?ClaudeCodexSandboxStatus
?ClaudeCodexHealthProbe
?$ClaudeCloudToolLoop
?$ClaudeCloudToolLoopTools
?$ClaudeLocalToolLoopVerbose
?ClaudeEffectiveDirectiveLevel
?CreateImplementationWorkflow
?LaunchImplementationWorkflow
?ClaudeImplStatus
?ClaudeImplMonitor
?ClaudeSpecStatus
?ClaudeSpecVersions
?ClaudeSpecText
?ClaudeOpenSourceVaultURI
?$ClaudeCLIMCPServers
?ClaudeRegisterCLIMCPServer
?ClaudeRuntimeDecide
?$ClaudeRuntimeDisplayHook
?$ClaudePaletteServiceControls
?ClaudeRegisterPaletteServiceControl
?ClaudeUnregisterPaletteServiceControl
?ClaudeBackendAvailableQ
?ClaudeResolveLLMTier
?ClaudeTaskClassAttributes
?ClaudeDiagEvents
?ClaudeAuthStatus
?ClaudeAuthClear
```