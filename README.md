[日本語](README.md) | [English](README.en.md)

# Pollyanna（ポリアンナ） — Simple Like-button System

Webページに設置できる、軽量な自己ホスト型のいいねボタンシステムです。<br>
ボタンの表示設定、いいねの記録・集計、管理画面、Webインストーラーを備えています。

## 目次

- [ダウンロード](#ダウンロード)
- [画面例](#画面例)
- [主な特徴](#主な特徴)
- [必要環境・導入方法](#必要環境導入方法)
- [公式サイト・デモ・取扱説明書](#公式サイトデモ取扱説明書)
- [制作背景](#制作背景)
- [ライセンス](#ライセンス)
- [開発元](#開発元)

## 【ダウンロード】

**Pollyanna Ver.1.0.0**

[Pollyanna.zipをダウンロード](https://github.com/Nikukiu-Systems/Pollyanna/releases/latest/download/Pollyanna.zip)

過去のバージョンやリリース情報は[GitHub Releases](https://github.com/Nikukiu-Systems/Pollyanna/releases)をご覧ください。

ZIPを展開し、[日本語の導入ガイド](Simple_Like_Button/README.md)または[英語の導入ガイド](Simple_Like_Button/README.en.md)に沿って設置します。

> 配布ZIPは新規導入専用です。既存環境への上書きや、インストーラーの再実行には使用しないでください。

## 画面例

画面例の数値はテストデータです。

### 管理画面内の表示プレビュー

背景色や未押下・押下後の見え方を確認できます。<br>
管理画面内のプレビューであり、実サイト上の設置画面ではありません。

<a href="docs/images/button-preview.png"><img src="docs/images/button-preview.png" alt="管理画面内のボタン表示プレビュー" width="500"></a>

### 【ダッシュボード】

いいねの総数、集計済み・未集計の件数、日別・月別・時間帯別の集計を確認できます。

<a href="docs/images/dashboard.png"><img src="docs/images/dashboard.png" alt="ダッシュボード：いいね総数と期間別の集計" width="500"></a>

<details>
<summary>公開表示設定の画面例を見る</summary>

ボタンの記号や色、クリック後の文言、24時間の押下上限、件数表示・更新間隔などを設定できます。<br>
日本語・英語の表示に対応しています。

<a href="docs/images/display-settings.png"><img src="docs/images/display-settings.png" alt="公開表示設定：文言・押下回数・ボタンの表示設定" width="500"></a>

</details>

## 【主な特徴】

- HTMLに埋め込んで使えるいいねボタン。<br>
日本語・英語の表示、記号・色・成功メッセージを設定できます。
- 匿名ブラウザ・識別子ごとに直近24時間の押下上限を設定できます（1～5回、初期値3回）。
- 日別・月別・年別・時間帯別に反応を集計し、管理画面で確認できます。
- パスワード保護された管理画面で、表示設定や集中アクセス検知・一時ブロックを管理できます。
- Webインストーラーを備えています。タイムゾーン変更時には集計値をCSVへ保存してリセットします。

## 【必要環境・導入方法】

**正式動作要件**
　・PHP 8.3以上（PDO MySQL・JSON・セッション）
　・MySQLまたはMariaDBのInnoDB。
　・本番管理画面にはHTTPSが必要
　・設定・アーカイブの書込権限、管理セッションの保存条件、config/・log/へのWebアクセス拒否も確認してください。

**PHP 8.2以下は公式サポート対象外**です。
インストーラーの導入許容範囲と検証実績は、公式サポートとは別です。
**必要なセキュリティ修正が適用されたPHPを使用してください。**

配布ZIPの導入手順、埋め込み例、詳しい動作条件・制約は、アプリ側READMEにまとめています。

- [日本語：機能・必要環境・設置手順](Simple_Like_Button/README.md)
- [English: features, requirements, and installation](Simple_Like_Button/README.en.md)

技術資料は[現行仕様](Simple_Like_Button/docs/Specification.md)と[設置・運用・復旧](Simple_Like_Button/docs/Installation.md)を参照してください。

## 公式サイト・デモ・取扱説明書

| ページ | 内容 |
| --- | --- |
| [アプリの紹介・いいねボタンのデモ](https://nsys.studiol.co.uk/software/pollyanna/pollyanna.html) | アプリの紹介ページです。いいねボタンのデモがあります。 |
| [管理画面のデモ](https://nsys.studiol.co.uk/software/pollyanna/pollyanna_demo.html) | 管理画面の動作を体験できます。 |
| [取扱説明書](https://nsys.studiol.co.uk/software/pollyanna/pollyanna_help.html) | インストール方法・設定・ボタンの設置方法など。 |

## 【制作背景】

自サイトで運用していたWeb拍手の代わりとなる仕組みとして制作しました。<br>

- 閲覧者が気軽に反応できるよう、使い慣れた「いいねボタン」の形式を採用しました。
- Web拍手にあったコメント投稿機能は廃止し、反応を送る機能のみに絞っています。<br>
入力内容の検証や迷惑投稿への対処が~~めんどくさ~~…(ｹﾞﾌﾝｹﾞﾌﾝ)必要になるので。
- 「いいね」された日時を集計し、管理画面で閲覧できます。<br>サイトの更新時期やSNSへの投稿などコンテンツ運営の検討材料になるかもしれません。

## 【ライセンス】

GPL-3.0-only（GNU General Public License version 3のみ）。<br>
全文は[LICENSE](Simple_Like_Button/LICENSE)を参照してください。

Copyright (C) 2026 にくきぅSYSTEMs

## 開発元

[にくきぅSYSTEMs / Nikukiu-SYSTEMs](https://nsys.studiol.co.uk/)
