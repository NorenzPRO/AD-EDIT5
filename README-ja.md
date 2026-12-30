<p align="left">
  <img src="./docs/adedit5-logo.svg" alt="AD-EDIT5" width="450" height="150">
</p>

# AD-EDIT5

[English](./README.md) · **日本語**

AD-EDIT5は、沖縄で生まれたオープンソースの**国産軽量ハイブリッドCMS**です。Perl CGIで動作し、コンテンツはTSV（タブ区切り）を中心としたテキストファイルで管理します。データベースは不要です。

[配布パッケージをダウンロード](https://github.com/NorenzPRO/AD-EDIT5/releases/latest) · [画面で見る機能と運用例](./docs/features-ja.md) · [よくあるご質問（FAQ）](https://adedit.net/faq/) · [デモを試す](https://adedit.net/demo/) · [公式サイト](https://adedit.net/)

> 公式サイトは、日本国外からのアクセスを一部制限しています。表示できない場合がありますのでご了承ください。[機能ガイドの画面例](./docs/features-ja.md)はGitHub上でご覧いただけます。

## 開発の沿革

AD-EDITの原型は、2006年5月に沖縄で、制作を受託したサイトのために開発したCMSです。2008年6月に「AD-EDIT2」として[初めて一般公開しました](https://qiita.com/NorenzPRO/items/19c1893624a62d51bff5)。

- **2010年：** レンタルサーバー事業者CPIが、共用サーバーで[AD-EDIT2をインストーラー付きで提供](https://www.cpi.ad.jp/archives/pdf/press/press_101004.pdf)。同年10月、のれんずプロはJPCERT/CCとの調整を経て、AD-EDIT2 v3.0.8以前のクロスサイトスクリプティング脆弱性（[JVN#69191943 / CVE-2010-2367](https://jvn.jp/jp/JVN69191943/)）の[修正版を提供しました](https://www.jpcert.or.jp/wr/2010/wr103901.html)。
- **2017年：** 4月24日に旧シリーズの[v4.3.5](https://ver4.adedit.net/download/index.cgi?pg=0030)を公開し、その後は開発を休止しました。旧版の配布先の一つだった[SourceForge.JP](https://ftp.iij.ad.jp/pub/sourceforge.jp/ad-edit2/)は、のちにOSDNへ改称し、2025年にサービス終了を発表しました。
- **2026年：** のれんずプロが「AD-EDIT5」として再設計し、11月にこのリポジトリを開設しました。12月にはv5.2の管理画面5言語対応に合わせ、技術ガイド・公式マニュアル・解説マンガを英語で読める情報拠点として整備しました。

## 公式マニュアルと解説マンガ

| 運用マニュアル | 解説マンガ |
| :---: | :---: |
| [<img src="./docs/covers/manual-ja.jpg" width="110" alt="AD-EDIT5運用マニュアルの表紙">](https://adedit.net/docs/file/ae5manual.pdf) | [<img src="./docs/covers/manga-ja.jpg" width="110" alt="アデミのウェブ制作奮闘記の表紙">](https://adedit.net/ademiweb/?lang=ja) |
| [PDF](https://adedit.net/docs/file/ae5manual.pdf) · [PowerPoint](https://adedit.net/docs/file/ae5manual.pptx) | [マンガを読む](https://adedit.net/ademiweb/?lang=ja) · [PDF](https://adedit.net/docs/file/ademiweb.pdf) |

## こんなサイトに使えます

- **企業サイト** — 既存のHTML・CSSを活かし、SSIで「お知らせ」だけを更新できるようにします。サイト全体の構築にも使えます。
- **製品カタログ** — 1件の登録で、Webページと店頭モニター用のデータを配信できます。[2つのビュー](./docs/features-ja.md#ハイブリッド配信)ごとに項目を選び、HTML・JSON・CSV・XMLなどの形式で出力できます。
- **イベントサイト** — 申込案内のブロックだけに公開期間を設定できます。講座一覧で選んだ講座名を申込フォームに引き継ぐこともできます。

## v5.2の管理画面

ログイン時に日本語・英語・中国語（簡体字）・中国語（繁体字）・韓国語から表示言語を選べます。ログイン後はいつでもライトモードとダークモードを切り替えられます。言語の切り替えは管理画面だけに適用されます。

[![AD-EDIT5の管理画面全体](https://github.com/user-attachments/assets/40cb1654-6fde-4b8d-afc9-fb76bb98d5a9)](./docs/features-ja.md#管理画面)

[花日和の見学用デモを試す](./docs/features-ja.md#花日和のデモで確かめる) · [5つのエディタを画面で見る](./docs/features-ja.md#5つのエディタ)

## 記事の編集とサイトの管理

| 標準搭載のエディタ | おもな用途 |
| --- | --- |
| ページ（`pgedit`） | 記事ブロック単位の公開期間設定、お知らせの一覧と詳細 |
| HTML（`htedit`） | 見たまま編集とHTML編集を使い分ける固定ページ |
| カスタム（`tmpedit`） | 製品情報・制作実績・FAQなど、入力項目をそろえて管理する記事 |
| フォーム（`mail`） | お問い合わせ、講座の申込み |
| メール配信（`mag`） | メルマガの原稿作成、宛先管理、配信 |

サイト共通の操作は、コンテンツ設定・メニュー設定・スキン編集・システム設定・ユーザー設定の[5つの管理機能](./docs/features-ja.md#5つの管理機能)にまとめています。[担当者ごとの権限設定](./docs/features-ja.md#権限とアクセス制限)で、広報担当者にはお知らせの更新を任せ、設定変更は制作側で管理できます。

## 導入とアップデート

1. Perl 5.8以上、CGIの実行、パーミッションの変更、SSIに対応したサーバーを用意します。メール送信には `sendmail`、画像のリサイズにはImageMagickの `convert` を使います。
2. [最新リリース](https://github.com/NorenzPRO/AD-EDIT5/releases/latest)の［Assets］から、末尾が **`.pack.zip`** のファイルをダウンロードします。GitHubが自動生成する［Source code］にはインストーラーが含まれません。
3. 手元で解凍し、[セットアップガイド](https://adedit.net/setup/)に沿って `setup.cgi` と `adedit5.tar` をアップロードします。パーミッションを設定し、インストーラーを実行します。
4. 設置後はサーバーから上記2ファイルを削除します。初期パスワードを変更し、編集を始める前にシステム設定を一度保存します。

v5をお使いの場合は、[サイト全体をバックアップ](./docs/features-ja.md#バックアップとサーバー移転)してから[公式アップデータ](https://adedit.net/download/)をご利用ください。全体バックアップは復元や別サーバーへの移転にも使えます。

## 技術資料とAI活用

まずは[技術資料の案内](./docs/README.md#日本語)をご覧ください。配布パッケージの `docs/` には、そのバージョンに対応したMarkdown仕様書を同梱しています。ChatGPT/CodexやClaudeCodeなどの外部ツールと共有し、スキンの制作やブラウザでの表示確認に活用できます。変更内容は公開前に人が確認します。

[依頼文の例](./docs/features-ja.md#aiと進める制作と運用) · [最新の仕様書](https://adedit.net/docs/) · [AI運用ガイド](https://adedit.net/ai-guide/)

## お知らせと開発ブログ

[公式のお知らせ](https://adedit.net/info/) · [開発ブログ（Qiita）](https://qiita.com/NorenzPRO) · [公式X（@adedit）](https://x.com/adedit)

## ライセンスとサポート

AD-EDIT5本体は[MITライセンス](./LICENSE)の条件に従って、個人・商用を問わず無償で利用でき、OEM提供も可能です。同梱の外部ライブラリにはそれぞれのライセンスが適用されます。

開発元は**有限会社のれんずプロ（NorenzPRO）**です。GitHubはリリースと資料の公開に使用しています。GitHubでのサポート依頼や不具合報告は受け付けていません。

⭐ CMSが気に入った方も、マンガが気に入った方も、スターをいただけるとうれしいです。
