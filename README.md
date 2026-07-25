# fruit-sandwich.com

フルーツサンドイッチのイラストを主役にした、静的な1ページサイトです。
ビルド処理や外部ライブラリは不要で、そのまま GitHub Pages から公開できます。

## ファイル構成

- `index.html` — トップページ
- `styles.css` — レイアウトとアニメーション
- `404.html` — 存在しないURLにアクセスした場合のページ
- `assets/fruit-sandwich.webp` — Web向けに軽量化したイラスト
- `assets/favicon.png` — ブラウザタブ用アイコン
- `CNAME` — 独自ドメイン設定
- `.nojekyll` — GitHub Pagesで静的ファイルをそのまま配信する設定

## ローカルで確認

このフォルダで次を実行し、ブラウザで `http://localhost:8000` を開きます。

```powershell
python -m http.server 8000
```

## GitHub Pagesで公開

1. GitHubで新しいリポジトリを作成し、このフォルダの内容を `main` ブランチへプッシュします。
2. リポジトリの **Settings → Pages** を開きます。
3. **Build and deployment** の Source を **Deploy from a branch** にします。
4. Branch を **main**、フォルダを **/(root)** にして保存します。
5. **Custom domain** に `fruit-sandwich.com` を設定します。`CNAME` はこのリポジトリに同梱済みです。

## DNS設定

ドメイン管理サービスで、ルートドメイン `fruit-sandwich.com` の `A` レコードを次の4件に設定します。

```text
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

`www.fruit-sandwich.com` も使用する場合は、`www` の `CNAME` を
`あなたのGitHubユーザー名.github.io` に向けます。DNS反映には最大24時間ほどかかる場合があります。
反映後、GitHub Pagesの設定で **Enforce HTTPS** を有効にしてください。

安全のため、GitHubのアカウント設定から独自ドメインの所有権確認も行うことを推奨します。

- [GitHub Pagesの公開元を設定する](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [GitHub Pagesで独自ドメインを管理する](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)
- [独自ドメインを検証する](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages)

