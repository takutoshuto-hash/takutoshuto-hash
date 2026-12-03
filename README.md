# 首藤卓登 (Takuto Shuto)

[![Zenn](https://img.shields.io/badge/Zenn-@takutoshuto-3EA8FF?logo=zenn&logoColor=white)](https://zenn.dev/takutoshuto)
[![Live Demo](https://img.shields.io/badge/Live_Demo-GiftDesk-2EA44F?logo=googlechrome&logoColor=white)](https://takutoshuto-hash.github.io/gift-order-demo/)
[![CI unified-order-model](https://github.com/takutoshuto-hash/unified-order-model/actions/workflows/ci.yml/badge.svg)](https://github.com/takutoshuto-hash/unified-order-model/actions)

小売の店舗や塗装・造園の現場で約12年働いたあと、職業訓練で Web を学び、2025年7月に食品ギフトの会社へ Amazon の販売担当として入りました。任された受注・出荷の仕事では、FAX と電話で受けた注文を作業ごとに別々の Excel で処理していて、同じ内容を何度も書き写していました。それを置き換える受注・出荷管理システムを自分で作り、いまは出荷担当の3名が毎日使っています。

社内に開発部署はなく、何を作るか決めるところから本番の運用までを1人で担当しています。実装は Claude Code に任せ、テスト環境で動かして自分が確かめてから本番に出します。

---

## 仕事で作ったもの

### 受注・出荷管理システム

- Excel VBA の試作から始め、Google Apps Script の受注管理、カタログギフトと直送ギフトの Web 申込と作り足してきました。2026年9月に、入口ごとに分かれていた4つのシステムを PHP の Web アプリ1つにまとめました。切り替えは毎日の出荷を止めずに、入口ごとに進めました。
- 自社EC・Amazon・Web 申込・FAX・電話の注文を「注文・お届け先・商品明細」の同じ形で受けます。重複や住所・電話番号の食い違いがあると、確かめるまで出荷に進めません。
- FAX とはがきの注文は Gemini API で読み取り、画面で直してから登録します。
- 登録した注文から、出荷日、ヤマトの送り状データ、指示書、熨斗、発送メール、入金の照合、請求書までを自動で作ります。
- 繁忙期に出荷担当者それぞれが1日がかりだった作業は約2時間になり、FAX 1枚に約15分かかっていた処理は入力の2〜3分だけになりました。カタログギフトの申込は、約7割が Web から届いています。
- 記事: [全体の流れ](https://zenn.dev/takutoshuto/articles/12562ee33ede1e)・[設計の記録](https://zenn.dev/takutoshuto/articles/e12ef58cfe8f18)・[GiftDesk](https://zenn.dev/takutoshuto/articles/bc2ff859475742)・[手書き帳票の LLM×OCR](https://zenn.dev/takutoshuto/articles/a9e73fa4ed60ca)

### Googleマップの口コミ返信（グループ19施設）

返信していない口コミが約6,000件たまっていました。Google Business Profile API で一括で取り込み、Claude が下書きした返信を私が確かめてから一括で投稿する仕組みを作って、約3か月で返し終えました。食の安全や法律が絡む口コミは AI に書かせず、個別に返しています。いまの毎日の作業は約5分です。

記事: [19施設の Googleマップ運用を内製した話](https://zenn.dev/takutoshuto/articles/b589f1516c5052)

### Amazon・自社EC・ブログ

- **Amazon**：出品者アカウントの開設から、2025年10月の販売開始までを担当しました。企画したカタログギフトは、Amazon の売上の約95%を占めています。広告は Amazon Ads API で数字の取得と予算の切り替えを自動にし、売上に対する広告費の割合を約61%から約26〜34%に下げました。
- **自社EC**：2026年9月のリニューアルを担当し、プラグインを作って購入手続きを見直しました。カートに入れた人のうち買った人は、約26%から約37%になりました。
- **ブログ**：グループ店舗のブログで、自然検索からのクリックが2か月で132回から1,093回になりました（[記事](https://zenn.dev/takutoshuto/articles/850997ad982ff4)）。

---

## 公開しているコード

上の2つは仕事で作ったものを、会社の情報をダミーに置き換えて公開しています。下の2つは個人で作った AI エージェントです。

| リポジトリ | 何か | 技術 |
|---|---|---|
| **[unified-order-model](https://github.com/takutoshuto-hash/unified-order-model)** | 入口ごとに形の違う注文を「注文・お届け先・商品明細」の1つの形にそろえる変換。本番の PHP の設計を TypeScript の型で書き直したもの。[解説記事](https://zenn.dev/takutoshuto/articles/1485430c919762) | TypeScript / Vitest / GitHub Actions |
| **[gift-order-demo](https://github.com/takutoshuto-hash/gift-order-demo)** | ギフトの受注管理アプリ「GiftDesk」の公開デモ。1回の入力から送り状 CSV・指示書・熨斗・月次集計を作る。[ライブデモ](https://takutoshuto-hash.github.io/gift-order-demo/) | HTML / CSS / JavaScript |
| **[social-post-agent](https://github.com/takutoshuto-hash/social-post-agent)** | Slack の一言から、Notion にある事実をもとに Instagram の投稿案を作る。投稿は人が承認してから。API の利用料には上限を入れた | Python / AWS SAM / Claude API |
| **[mail-triage-agent](https://github.com/takutoshuto-hash/mail-triage-agent)** | 受信メールを重要度で仕分けて Slack に知らせる | Python / AWS SAM / Claude API |

---

## 個人開発

- **Agentic AI Hackathon with Google Cloud（第5回）一次審査通過**：FAX の注文書を Gemini で読み、読み取りの根拠がある項目だけを自動で確定する AI エージェントを作りました。14日分のシミュレーションでは、人が確かめる項目の割合が51%から14%になりました。[概要記事](https://zenn.dev/takutoshuto/articles/0ba433ee0dbe33)
- **AtCoder Heuristic Contest 074（With AI 部門）**：初参加で532人中237位でした。
- **WordPress のプラグイン**：ふりがな、住所の補完、のしとお届け日の指定を足す、日本の EC サイト向けのプラグインです。WordPress.org の審査を通って公開しています。

---

## 使っている技術

- **言語**：PHP / Python / TypeScript / JavaScript / SQL
- **フロントエンド**：React
- **生成AI**：Claude API / Gemini API / Claude Code / Google ADK
- **クラウド・データベース**：AWS（Lambda・DynamoDB・EventBridge・SAM）/ Google Cloud（Cloud Run・BigQuery）/ MySQL
- **業務の自動化**：Google Apps Script / Excel VBA
- **つないだサービス**：Amazon Ads API / Google Business Profile API / ヤマトB2クラウド / WordPress・Welcart / Slack・Notion API
- **開発**：Git・GitHub / pytest・Vitest / GitHub Actions

---

## これから

これまで設計もテストも1人で進めてきました。次はコードレビューのあるチームで、業務システムを作りたいと考えています。関心があるのは、顧客先でも社内でも、現場に入って業務を聞き取り、生成AIも使って仕組みを作り、使われ続けるまで受け持つ仕事です。大分県在住で、フルリモートで働ける会社を探しています。

---

## Links

- Zenn：https://zenn.dev/takutoshuto
- ライブデモ（GiftDesk）：https://takutoshuto-hash.github.io/gift-order-demo/

<!--
差し替えメモ:
- ハッカソンのリポジトリを公開したら、個人開発の行にコードのリンクを足す（奨励賞の発表は 12/1）。
- ピン留め（Customize your pins）は unified-order-model / gift-order-demo / social-post-agent / mail-triage-agent の順。
- 2026-12-03 職務経歴書 v8 に合わせて書き直し（数字の見える化・SNS担当・家庭用ボット・AI の安全装置を外し、テストの件数と専門用語の並びを消した）。
-->
