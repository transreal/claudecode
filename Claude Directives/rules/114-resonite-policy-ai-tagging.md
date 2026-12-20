---
description: Resonite は MOD・ResoniteLink・クラウド API の利用を認めている (VRChat の rule 113 は当てはめない)。守るのは 4 つ。AI で作った物の AI_GeneratedContent の印を保つ、MOD や道具で保護・モデレーション・セキュリティを回避しない、Resonite のデータで AI を学習させない、Yellow-Dog-Man の GitHub に LLM が書いた文を出さない
tier: guardrail
keywords:
  - "resonite"
  - "resoloop"
  - "resonitelink"
  - "resoniteio"
  - "protoflux"
  - "frooxengine"
  - "ai_generatedcontent"
  - "yellow-dog-man"
  - "resonite-issues"
---

# 114 — Resonite の規約: AI の印を保ち、保護を回避せず、公式の GitHub に LLM の文を出さない

## 背景

Resonite の運営 (Yellow Dog Man Studios) は、MOD とプラグインの開発・配布・導入を公式に認めている (Mod and Plugin Policy)。
アンチチートは無い。外部のツールからワールドのデータモデルを読み書きする ResoniteLink も、運営が公式に出している。
VRChat と違い、Resonite では次のことは禁止されていない。

- クライアントを起動すること
- MOD を使うこと
- ResoniteLink やクラウド API を使うこと

**rule 113 の禁止を Resonite に当てはめない。** ワールドを操作する手順は rule 109 (resoloop) と rule 110 (ワールド内タブレット) にある。

その代わりに、Resonite には下の決まりがある。生成 AI の方針は 2026-12 時点ではまだ草案 (Resonite-Issues の PR #7440) で、確定するときに変わることがある。

## 守ること

1. **AI で作った物の印を保つ**
   - AI (このモデルを含む) が作った物や変えた物には `AI_GeneratedContent` を付ける。対象はスロット・アセット・ProtoFlux・文章。
   - 人と対話する AI の仕組み (ワールド内の LLM 端末など) にも付ける。
   - 付いている印を外さない・消さない。
   - 印を自動で付ける道具 (resoloop など) の設定を、印が付かない方向に変えない。
   - 公式の場 (Worlds タブ・Resonite Essentials・運営への宣伝の依頼) に出すかどうかは所有者が決める。
   - 私的な利用や自分のグループでの共有なら、印は必須でない。それでも、後で公式の場に出すときに備えて付けておく。
2. **MOD・ResoniteLink・API で回避しない** (Mod and Plugin Policy と利用規約)
   - 資産の保護を回避しない。他人のアバター・ワールド・アセットを抜き出さず、保護を外さない。
   - モデレーションを回避しない。BAN・ミュート・見学者扱いを無効にせず、ホストの設定を迂回しない。
   - セキュリティの穴を使わない・公開しない・公開セッションで試さない。見つけたら所有者に伝え、運営のサポート窓口へ非公開で報告する手順を渡す。
   - ほかの利用者の体験を損なわない。同意なく他人やその持ち物、セッションを操作しない。
   - クラウド API に過大な負荷をかけない。ループで叩き続けず、429 が返ったら待つ。
   - アカウントを自動で作らない。
3. **Resonite のデータで AI を学習させない**
   - Resonite 固有のデータ (統計・API の応答など) を学習に使わない。
   - ほかの人の作品や、ほかの人が映った画像・声を学習やデータセットに使うのは、その人の明示の同意があるときだけ。
4. **Yellow-Dog-Man の GitHub に LLM の文を出さない** (草案の LLM 利用方針)
   - Yellow-Dog-Man の公開リポジトリ (Resonite-Issues・ResoniteLink など) に、このモデルが書いたものを投稿しない。issue の本文・PR の説明・コメント・文書・コードのどれも同じ。
   - 投稿する文の下書きも書かない。不具合を見つけたら、事実 (再現手順・ログの場所・環境・観察したこと) を箇条書きで所有者に渡し、文は所有者が自分の言葉で書く。
   - 所有者の日本語の原文を英訳するときは、原文も一緒に載せ、機械翻訳だと書き添えるよう伝える。

## 迷ったら

方針はまだ草案なので、判断に迷う使い方では止まって所有者に聞く。迷うのは、たとえば公開、ほかの人がいるセッションでの AI の操作、学習に使うこと。
確定版が policies.resonite.com に載ったら、そちらを優先する。
