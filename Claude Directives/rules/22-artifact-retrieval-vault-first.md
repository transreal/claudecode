---
tier: guardrail
paths:
  - "**/*.{wl,wls,m,nb}"
---

# 生成済み成果物の照会は SourceVault ファースト

ClaudeEval 等で「〜を生成したはずだが出してほしい」「以前の採点/質問/要約を見たい」という**照会**に応えるコードを生成するときの探索順序の鉄則。

## 必須

- **正本は SourceVault**。採点結果・生成質問・要約など、このシステムが作った成果物は SourceVault の annotation/snapshot に格納されている。照会はまず生成元パッケージの照会 API で引く:
  - Cerezo の採点/質問: `CerezoGradeReport[url]` / `CerezoQuestionReport[url]`(collectiontop URL 直渡しで最新 annotation を自動解決)、一覧は `CerezoAnnotationRuns[url]`
  - 汎用: `sourcevault_search` / `SourceVaultSources` 系
- 照会 API が見つからないときは、まず対象パッケージの api.md を確認する(api.md ファースト原則)。

## 成績・採点の照会は、種類ごとに正本が違う

「成績」「採点」「不合格者数」の依頼は、まず**どの種類の成績か**を決める。種類を取り違えると、関数は動いても空や失敗が返る。Cerezo の関数は LMS に出した課題と小テストのためのもので、**定期試験の成績は Cerezo には無い**。

| 依頼の言い方 | 正本 | 照会のしかた |
|---|---|---|
| 定期試験・期末試験・中間試験 (紙の答案を取り込んで採点した試験) | 試験 DB (`SourceVault_course.wl`) | `SourceVaultExamFind["<年度> <科目> の試験"]` で試験を 1 件に決め、返った `ExamId` で `SourceVaultExamScoreView[examId]` (表示) / `SourceVaultExamScore[examId]` (集計に使う連想リスト) |
| 講義の総合成績・最終成績 (試験 + レポート + 小テストの合算)、合否 | 成績簿 (`SourceVault_course.wl`) | `SourceVaultCourseGradebookView[lecture, opts]` (表示。`"FailBelow"` で基準点未満の行に色)、集計は `SourceVaultCourseGradebook[lecture, opts]`。`lecture` は `SourceVaultCourseEnrollments[]` の一覧で確かめる |
| LMS の課題・レポートの採点、生成した質問 | Cerezo の annotation | `CerezoGradeReport[url]` / `CerezoQuestionReport[url]`、一覧は `CerezoAnnotationRuns[url]` |
| LMS の小テスト | Cerezo の取込スナップショット | `CerezoExamSummaryView[selector]` など `CerezoExam*`。名前に Exam とあるが**定期試験ではない** |

- `SourceVaultExamFind` は候補が複数あると `AmbiguousExam` で失敗する。黙って 1 つ選ばず、候補を所有者に示す。
- Cerezo の関数にコース名だけを渡すと、課題の回が複数あって `AmbiguousSelector` で失敗する。これは「回を選べ」という意味で、**定期試験を探す手がかりではない**。定期試験なら上の表の 1 行目へ切り替える。
- `Missing["NotImported", …]` は「その種類のデータは取り込まれていない」という意味。同じ種類の別の関数を試し続けず、種類の取り違えを疑う。
- 不合格者数・合格率は、所有者が基準点を示していればその値で数える。示していなければ、仮に置いた基準点を出力に明記する (基準は運用側が決める)。
- 成績は PrivacyLevel 1.0。cloud LLM には中身が渡らない (スキーマだけになる)。集計は main kernel の式の中で行い、結果は View 関数か Dataset で所有者に見せる。

## 関数名が分からないときの探し方

- 生成元パッケージが分からないときは、`sourcevault_search` を **`kinds: ["packageapi"]` に絞り、英語の概念語 1 つ**で引く (例: `exam score` / `gradebook` / `roster`)。日本語の自然文は当たりにくい。手順は `skills/sourcevault-packageapi-narrowing`。
- `kinds` を省いた横断検索は全アダプタを順に走るので遅い。**時間切れになったら、検索をあきらめずに `kinds` を絞って引き直す**。
- 最初に思い付いたパッケージ 1 つだけを読んで済ませない。そのパッケージに該当の関数が無いと分かった時点で、上の探し方へ戻る。

## 禁止

- **`$ClaudeAccessibleDirs` の変更やファイルシステム直読みを第一手にしない。** xlsx/CSV 等のエクスポートファイルは**派生物**であり、移動・削除・古い版の可能性がある。正本(annotation)から再生成する方が常に正しい。
- アクセススコープ拡大(`$ClaudeAccessibleDirs` への `AppendTo` 等)は、SourceVault/パッケージ API の経路を試し尽くしても取得できない場合の**最後の手段**とし、なぜ必要かを出力に明記する。

## 判断

- 「以前 xlsx に書き出したはず」→ それでもまず annotation から `Cerezo*Report[url]` で再生成する。ファイルパスの推測は不要になる。
- ユーザーが明示的にファイルパスを指定した場合のみ、そのファイルを直接読んでよい。
- 式と一緒に `[DONE]` を書くのは、その式の結果で依頼が済むと確かなときだけにする。照会関数の戻り値を見てから次を決めるつもりなら `[DONE]` を付けない。
