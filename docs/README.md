# AD-EDIT5 v5.2 Technical Documentation

**English** · [日本語](#日本語) · [AD-EDIT5 overview](../README.md) · [Feature guide and screenshots](./features.md) · [FAQ](./faq.md) · [Read Ademi’s manga in English](https://adedit.net/ademiweb/?lang=en)

## Which specifications should I use?

- **For an existing installation**, use the Markdown files in the `docs/` folder of the matching installation package. For [v5.2.0](https://github.com/NorenzPRO/AD-EDIT5/releases/tag/v5.2.0), download and extract `adedit5.2.0.pack.zip` under **Assets**.
- **For the latest specifications**, see the [official documentation index](https://adedit.net/docs/). The files keep their names as their contents change. The links below point to the online versions.
- **For a new installation**, get the `*.pack.zip` file from the [latest release](https://github.com/NorenzPRO/AD-EDIT5/releases/latest). GitHub’s automatic **Source code** archives contain the repository snapshot. The installer and full specifications are in the release package.

> The official documentation is primarily in Japanese. Use your browser’s translation feature to read it in another language. Some pages may be unavailable outside Japan. You can also read the bundled Markdown files offline.

## Working with v5.2

- **Admin language** — Choose English, Japanese, Simplified Chinese, Traditional Chinese, or Korean under **Language** at sign-in. To change languages, sign out and sign in again. This setting affects interface labels and messages. It leaves your content and public pages unchanged.
- **Dark mode** — After signing in, use the switch next to **SiteCheck** in the left menu to change themes. See the [admin interface guide](https://adedit.net/docs/public-browser-admin.md).
- **Custom editor** — Select an article number range for each view. For example, publish the full catalog as HTML and send a subset as JSON to a shop display. See the [view specifications](https://adedit.net/docs/dev-view-logic-spec.md) and [API reference](https://adedit.net/docs/public-api-reference.md).

## Choose an editor

| Task | Editor and specification |
| --- | --- |
| Arrange content blocks or publish a news list with article pages | [Page editor (`pgedit`)](https://adedit.net/docs/dev-pgedit-spec.md) |
| Edit standalone pages visually or in HTML | [HTML editor (`htedit`)](https://adedit.net/docs/dev-htedit-spec.md) |
| Define fields and templates for products, portfolios, or FAQs | [Custom editor (`tmpedit`)](https://adedit.net/docs/dev-tmpedit-spec.md) |
| Build inquiry and registration forms | [Form editor (`mail`)](https://adedit.net/docs/dev-mail-spec.md) |
| Manage newsletters and mailing lists | [Newsletter editor (`mag`)](https://adedit.net/docs/dev-mag-spec.md) |

[Setup](https://adedit.net/docs/public-setup-guide.md) · [HTML skins](https://adedit.net/docs/public-skin-guide.md) · [Backup and recovery](https://adedit.net/docs/public-security-backup-recovery.md)

## Using the specifications with an AI assistant

AD-EDIT5 works with external coding assistants such as ChatGPT/Codex and Claude Code. Generative AI is not built into the CMS.

1. Keep the package’s `docs/` folder alongside your local site folder, outside the public web root.
2. Tell the assistant which version you use and which files to read. Start with [ProjectMainGuide.md](https://adedit.net/docs/ProjectMainGuide.md) and the specifications for your task.
3. Review the proposed changes and test them on a copy of the site before publishing.

For example, if your local site is in `site/`, try this prompt:

> Read `docs/ProjectMainGuide.md` and the page editor and skin specifications for AD-EDIT5 v5.2.0. Inspect `site/` and propose how to make only the homepage news section editable. Keep the current HTML classes and CSS. List the files you would change and how to test the result. Wait for approval before editing.

[AI workflow guide](./ai-guide.md) · [v5.2 specification index](../reference-translations/v5.2/README.md)

---

## 日本語

[English](#ad-edit5-v52-technical-documentation) · [AD-EDIT5の概要](../README-ja.md) · [画面で見る機能と運用例](./features-ja.md) · [よくあるご質問（FAQ）](https://adedit.net/faq/) · [マンガ『アデミのウェブ制作奮闘記』を読む](https://adedit.net/ademiweb/?lang=ja)

### どの仕様書を参照する？

- **運用中のサイトを調べる場合**は、同じバージョンの設置用パッケージにある `docs/` フォルダ内のMarkdown仕様書を参照してください。[v5.2.0のリリースページ](https://github.com/NorenzPRO/AD-EDIT5/releases/tag/v5.2.0)では、**Assets** から `adedit5.2.0.pack.zip` をダウンロードして展開します。
- **最新の仕様を調べる場合**は、[公式技術仕様書一覧](https://adedit.net/docs/)をご覧ください。公式サイトではファイル名を維持したまま内容を随時更新しています。以下の仕様書へのリンクはオンライン版を指しています。
- **新規設置の場合**は、[最新リリース](https://github.com/NorenzPRO/AD-EDIT5/releases/latest)の **Assets** から `*.pack.zip` を入手してください。GitHubが自動生成する **Source code** はリポジトリのスナップショットです。設置用ファイルと仕様書一式は配布パッケージに含まれています。

> 公式サイトは、日本国外からのアクセスを一部制限しています。表示できない場合は、配布パッケージに同梱のMarkdown仕様書もご利用ください。

### v5.2の操作と設定

- **管理画面の表示言語** — ログイン時に［Language］で日本語・英語・中国語（簡体字・繁体字）・韓国語から選びます。変更するときはログアウトして選び直してください。メニューやメッセージの表示言語が切り替わり、登録済みの記事や公開ページの言語は変わりません。
- **ダークモード** — ログイン後、左メニューの［SiteCheck］右端のスイッチで配色を切り替えます。詳しくは[ブラウザ操作・管理画面編集ガイド](https://adedit.net/docs/public-browser-admin.md)をご覧ください。
- **カスタムエディタ** — 表示する記事No.の範囲をビューごとに指定できます。たとえば、Webサイトでは全商品をHTMLで公開し、店頭モニターには一部の商品だけをJSONで配信できます。[ビューロジック仕様](https://adedit.net/docs/dev-view-logic-spec.md)と[APIリファレンス](https://adedit.net/docs/public-api-reference.md)をご参照ください。

### 5種類のエディタの使い分け

| やりたいこと | エディタと仕様書 |
| --- | --- |
| 記事ブロックでページを構成する。お知らせの一覧と詳細を作る | [ページエディタ（`pgedit`）](https://adedit.net/docs/dev-pgedit-spec.md) |
| 独立したページを見たまま編集やHTML編集で作る | [HTMLエディタ（`htedit`）](https://adedit.net/docs/dev-htedit-spec.md) |
| 商品紹介・制作実績・FAQなどの入力項目と表示テンプレートを設計する | [カスタムエディタ（`tmpedit`）](https://adedit.net/docs/dev-tmpedit-spec.md) |
| お問い合わせフォームや申込フォームを作る | [フォームエディタ（`mail`）](https://adedit.net/docs/dev-mail-spec.md) |
| メルマガの原稿や配信リストを管理する | [メール配信エディタ（`mag`）](https://adedit.net/docs/dev-mag-spec.md) |

[導入・初期設定](https://adedit.net/docs/public-setup-guide.md) · [スキン構築](https://adedit.net/docs/public-skin-guide.md) · [バックアップ・復旧](https://adedit.net/docs/public-security-backup-recovery.md)

### AIと一緒に仕様書を活用する

AD-EDIT5では、ChatGPT/CodexやClaudeCodeなどの外部ツールに仕様書を渡して開発を進められます。CMS本体に生成AIは組み込まれていません。

1. 配布パッケージの `docs/` を、公開用のサイトフォルダの外に並べて配置します。
2. 使用するバージョンと参照するファイルをAIに伝えます。[ProjectMainGuide.md](https://adedit.net/docs/ProjectMainGuide.md)と、作業に関係する仕様書を指定してください。
3. 人が変更案を確認し、サイトのコピーで動作を検証してから公開します。

たとえば、サイトのローカルルートが `site/` の場合は、次のように依頼できます。

> `docs/ProjectMainGuide.md` と、AD-EDIT5 v5.2.0のページエディタ・スキン構築の仕様書を読んでください。`site/` を確認し、トップページのお知らせ欄だけをCMS化する方法を提案してください。既存のHTMLのクラス名とCSSは維持します。変更対象のファイルと確認手順を挙げ、承認を得るまで編集は待ってください。

[AI運用の手引き](https://adedit.net/ai-guide/)
