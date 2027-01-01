# Agent Skills 無料公開パッケージ（better-writing / better-accessibility / better-colors）

AIコーディングエージェント向けのスキル3件と、各スキルの成果物サンプルをまとめた無料配布パッケージです。

最初に正直に書いておきます。**この3スキルは私たちのオリジナルではありません。** Jakub Krehel 氏が MIT ライセンスで公開しているオープンソースのスキル集 [jakubkrehel/skills](https://github.com/jakubkrehel/skills) から、3件を選んで再配布するものです。原典は GitHub で無料で入手できます。本パッケージの付加分は、日本語の案内、各スキルへの成果物サンプルの添付、ライセンス表示の同梱だけです。「自分たちが作ったスキル」として読まないでください。

## 収録スキル

| スキル | 内容 | サンプル |
|---|---|---|
| [better-writing](skills/better-writing/) | インターフェースの文言（ラベル、エラー、空状態、確認ダイアログ）を、製品の既存の言い回しに合わせて書き・直す | エラー文／破壊的操作の確認／空状態／ボタンラベルの before/after |
| [better-accessibility](skills/better-accessibility/) | キーボード・フォーカス、ARIA、フォーム、スクリーンリーダー通知、モーションとズームを WCAG 2.2 の条項番号に紐づけて点検・修正する | HTML スニペットの before/after＋条項番号つき指摘表 |
| [better-colors](skills/better-colors/) | カラーパレットの生成、セマンティックなトークン命名、表記変換、コントラストの実測 | 生成したランプ全段＋OKLCH値とコントラスト比の計算値 |

各フォルダの構成は `SKILL.md`（本体）＋参照ファイル群＋ `agents/openai.yaml` で、原典のフォルダ構成のままです。各フォルダの `examples/sample-output.md` が成果物サンプルです。

## 使い方

Agent Skills 形式（`SKILL.md` に YAML フロントマターを持つフォルダ形式）に対応したエージェントで使えます。

- skills CLI を使う場合（公開後）：`npx skills add <owner>/<repo>` でリポジトリを指定し、対象スキルを選んで導入します。個別指定は `--skill better-writing` の形です。
- 手動の場合：使いたいスキルのフォルダを、利用するエージェントのスキル配置場所（例：`~/.claude/skills/`）へコピーしてください。フォルダ内の相対リンク（`patterns.md` 等への参照）がそのまま効くよう、フォルダごとコピーするのが前提です。
- 3件は相互に参照し合います（例：better-writing は表示面の話を better-typography に譲る、等）。本パッケージに含まれない兄弟スキル（better-typography、better-layout、better-ui、better-motion、better-interface）への言及は原典のまま残してあります。必要な場合は原典リポジトリから入手してください。

## サンプルについて

サンプルは架空の題材（架空のプロジェクト管理アプリ、架空の設定フォーム、サンプル用に生成したカラーランプ）で作った実作例です。better-colors のサンプルに載せた OKLCH 値とコントラスト比は、hex 値からスクリプトで計算した値（2026-12-24 算出）で、推定値ではありません。実在の製品・実在の利用実績を示すものではありません。

## もっと使いたい方へ（有料版 Complete Pack）

無料版は better-* のうち3件分です。残り5件（better-typography／better-layout／better-motion／better-interface／better-ui）の実作サンプルは本パック用に新規制作したものを含め、全14スキル＋運用テンプレート＋12か月更新保証をまとめた買い切りパック「better-skills Complete Pack」を販売しています。

購入先：

- **BOOTH**（裏方ラボ）: https://kiroku-labo.booth.pm/items/9543975
  創業価格 ¥4,980（通常価格 ¥7,800、買い切り・サブスクではありません）
- **Whop**（Urakata Labo）: https://whop.com/urakata-labo/better-skillscompletepack/
  発売価格 $49（通常価格 $79、買い切り）
- **Hotmart**（R$97）: https://go.hotmart.com/N109336740M

中身：better-* 全8件（全件に実作サンプル）／自前オリジナル6件（画像プロンプト、多パネル画像セット、three.js 生物ディテール、セキュリティのベストプラクティス、脅威モデリング、ゲームスタジオ。公開リポジトリには無いスキル）／エージェント別セットアップ手順・導入チェックリスト・カスタマイズ用ワークシート／日本語ガイド完全版／購入日から12か月の更新保証（13か月目以降も購入済みファイルはそのまま使えます）

原典スキル自体は無料で入手できます。有料版の対価は、実作サンプル・未公開の自前スキル・運用テンプレート・12か月の更新に対してです。

### Complete Pack (paid version, in English)

This free package contains 3 of the 8 better-* skills. The paid **better-skills Complete Pack** (one-time purchase, not a subscription; 12 months of updates included) contains:

- All 8 better-* skills, each with worked before/after samples written for this pack
- 6 original skills not published on GitHub: first-shot image prompting, multi-panel image sets, three.js creature detailing, security best practices, security threat modeling, and a game studio workflow
- Operations templates: per-agent setup guides, an installation checklist, and a customization worksheet
- Full guides in Japanese and English

Where to buy:

- **BOOTH** (¥4,980 launch price; regular ¥7,800): https://kiroku-labo.booth.pm/items/9543975
- **Whop** ($49 launch price; regular $79): https://whop.com/urakata-labo/better-skillscompletepack/
- **Hotmart** (R$97): https://go.hotmart.com/N109336740M

Honest note: the original better-* skill files themselves are free under the MIT license. The paid pack charges for the worked samples, the unpublished original skills, the operations templates, and 12 months of updates.

## ライセンスと出典

- 3スキルはいずれも **jakubkrehel/skills**（作者：Jakub Krehel）由来で、**MIT License** のもとで再配布しています。ライセンス全文は本パッケージ直下の `LICENSE` および各スキルフォルダ内の `LICENSE` に同梱しています（Copyright (c) 2026 Jakub Krehel）。
- 本パッケージの収録分は、2026-11-29 に当方が導入した時点の版（原典の 2026-11-19 ごろの状態）です。スキル本文には当方の編集を加えていません。当方が追加したのは本 README、各スキルフォルダの `README.md` と `LICENSE`、`examples/` のサンプルです。
- 原典リポジトリはその後も更新が続いているため、現在の原典と本パッケージの収録分には差異があります。その差異は原典側の更新によるものです。最新版が欲しい場合は原典リポジトリを使ってください。
- 本 README とサンプルの文章部分は、スキル本体のライセンス表示と混同しないよう、各ファイル内に帰属を明記しています。
