# 婚活がいど

婚活を始める前の方に向けた、静的サイトの土台です。ビルドは不要で、HTMLとCSSだけで表示できます。

## ローカルプレビュー

このディレクトリをそのまま配信してください。公開予定URLに合わせて、サブディレクトリ `/konkatsu-guide/` から確認することもできます。

```sh
python3 -m http.server 8000 --directory /workspace/konkatsu-blog
```

## 構成

- `index.html`：トップページ
- `articles/index.html`：記事一覧
- `about/index.html`：運営者情報
- `privacy/index.html`：プライバシーポリシー・広告について
- `templates/article/index.html`：記事テンプレート（sitemapには含めず、noindex）
- `assets/css/style.css`：共通スタイル
- `sitemap.xml`、`robots.txt`：検索エンジン向けファイル

## 記事の追加

1. `templates/article/index.html` を `articles/<slug>/index.html` にコピーします。どちらも同じ階層のため、相対リンクはそのまま使えます。
2. タイトル、説明文、canonical、OGP、本文、日付の TODO を置き換えます。
3. robots を `noindex,nofollow` から `index,follow` に変更します。
4. 広告を含む記事では、冒頭と広告ブロックの両方に「広告（PR）」を表示します。広告を含まない記事では、広告の表示と広告ブロックを削除します。
5. `index.html` と `articles/index.html` の記事一覧、および `sitemap.xml` を更新します。

広告には、このブログ用としてA8.netで発行されたリンクを使います。各広告の掲載条件を確認してください。当サイトは外部トラッキングを読み込みません。広告主が計測用画像などを必須としている場合は、掲載前に取り扱いを確認します。

## 公開前の確認

- [ ] TODO：運営者情報の運営責任者、所在地、お問い合わせ先を確認する。
- [ ] TODO：公開URLを確定する。現在は `https://ats-business-hub.github.io/konkatsu-guide/` を仮のURLとして、canonical、OGP、sitemap、robots.txt に使用しています。
- [ ] TODO：公開先のホスティングを確認し、プライバシーポリシーを見直す。
- [ ] TODO：記事を追加し、記事一覧とsitemapを更新する。
- [ ] TODO：このブログをA8.netにメディアとして登録し、広告掲載の条件を確認する。

GitHub Pagesのプロジェクトサイトでは、検索エンジンが参照する robots.txt はドメイン直下のものです。サブディレクトリに置く robots.txt を使いたい場合も、必要に応じてSearch Consoleからsitemapを送信します。
