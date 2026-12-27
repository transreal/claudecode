---
name: slide-notebook-from-papers
description: SourceVault に取り込み済みの論文 (1 編または関連する複数編) から、SlideWorkflow に準拠した解説スライドノートブックを作るときの手順。一覧 (SourceVaultSourcesView など) の「＋ スライドNB」が作る「…_作成指示.md」と、そこから起動するときの一文の雛形もこのフォルダに置く。独自に拡張した結果を論文紹介と合わせてスライドにするとき、同じ論文から枚数や聴き手の違う版を作るときにも参照する。
---

# 論文からスライドノートブックを作る

`SourceVault_slideproject.wl` の「＋ スライドNB」は、LLM を呼ばずに次のものだけを作る。

- プロジェクトのフォルダ (既定は `$onWork` の `yyyymmdd-短い題名`) と、その中の `refs/`
- ヘッダ・指示・発表概要・ストーリー・文献のセルが入ったスライドノートブック (スライドはまだ無い)
- 作成の指示書 `<ノート名>_作成指示.md`

スライドの中身は、指示書を読んだエージェント (Claude Code) か、SlideWorkflow のパレット (KG構築 → 生成) が作る。

## このフォルダのファイル

| ファイル | 役割 |
|---|---|
| `instructions-template.md` | 指示書の雛形。`{{名前}}` は値に置き換わり、`{{#名前}} … {{/名前}}` は値が空なら丸ごと消える |
| `launch-prompt.md` | Claude Code を開くときに入力欄へ入れる一文の雛形 |

文面を変えたいときは `.wl` ではなくこの 2 つを直す (rules/02、rules/03)。次に作るプロジェクトから効く。

## 作るときに守ること

- スライドの作り方は `slide-deck` スキル (MyPackages の `.claude/skills/slide-deck`) に従う。
- ノートブック先頭の状態ヘッダ (`NotebookStatus` セル) を消さない。`Keywords` の `SlideWorkflow`、`NotebookId`、`SlideProject`、`Sources` が無くなると、プロジェクトの一覧 (`SourceVaultSlideProjectsView[]`) と論文の一覧の「▶ スライドNB」から見えなくなる。`SlideDeckBuild` で同じファイルに作り直すと、ヘッダは引き継がれる。
- フォルダごと `$onWork` から `$offWork` へ移しても、ノートの名前を変えてもよい。ヘッダの `NotebookId` で次の走査がつなぎ直す。ID の無いノートがリンク切れになったら `SourceVaultSlideProjectRelink[]` で移動先を選ぶ。ノートを写して別の版にしたときは、写しの `NotebookId` を消してから `SourceVaultSlideProjectRegister` で登録し直す。
- 同じ論文から枚数や聴き手の違う版を作るときは、同じフォルダに別のファイルとして作り、ヘッダの `SlideProject` を同じ値にする。
- 論文に翻訳NB (`SourceVaultPaperNotebook["src-…"]`) があれば、最初に全体を読み、用語・節の構成・式・計算の再構成に使う。論文と同じ内容なので、別の文献として番号を付けたり数えたりしない。文献のセルでは、論文の行の下に `#` で始まる行として添える (`#` の行は素材として読まれない。素材は論文の行から翻訳NB が自動で選ばれるので、別の行にすると同じ論文が 2 回素材になる)。主張・数値・式は原論文で確かめ、出典は原論文だけにする。
- 論文の主張、確立した事実、独自の拡張 (自分たちの結果) を、スライドの上で区別できるようにする。
