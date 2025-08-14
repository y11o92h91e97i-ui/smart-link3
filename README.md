# GANmenNY Smartlink を即公開する方法

このスターターには以下が含まれます：

- `index.html` … ここにあなたの HTML を貼り付け（または `GANmenNY-smartlink-profile.html` を `index.html` にリネームして置換）
- `.nojekyll` … GitHub Pages でそのまま配信されるためのフラグ
- （任意）`_redirects` … Netlify 用のルーティング設定サンプル

---

## 使い方（最短）

1. このフォルダの **`index.html` をあなたの実ファイルで置き換え**ます。
2. 下記いずれかで公開します。

### A. GitHub Pages（無料）
1. GitHub で新規リポジトリを作成（例：`ganmenny-smartlink`）。
2. このフォルダ内のファイルをアップロード（`index.html` が必須）。
3. リポジトリの **Settings → Pages** を開き、
   - **Source: `Deploy from a branch`**
   - **Branch: `main` / `/ (root)`**
   を選択して保存。
4. 数十秒後に `https://あなたのユーザー名.github.io/ganmenny-smartlink/` で公開されます。

### B. Netlify（ドラッグ＆ドロップで超簡単）
1. Netlify にサインイン（無料）。
2. **Sites → Add new site → Deploy manually** を選び、
   このフォルダをそのままドラッグ＆ドロップ。
3. 自動でビルドされ、 `https://xxxx--your-site.netlify.app` が発行されます。

### C. Cloudflare Pages
1. Cloudflare ダッシュボード → **Pages** → **Create a project**。
2. **Direct Upload** を選んでこのフォルダをアップロード。
3. 発行された URL にアクセスすれば公開完了。

### D. Vercel（静的サイトとして）
1. Vercel にログイン → **Add New… → Project**。
2. GitHub リポジトリを接続（上の GitHub 手順で push 済み前提）。
3. フレームワークは **Other**（静的）で OK。デプロイすると URL が発行されます。

---

## よくあるハマりどころ
- ファイル名は **`index.html`** が必須（トップページとして配信されます）。
- 画像やフォントなどの相対パスは、**同じ階層**か**相対パス**で参照してください。
- 外部フォント/スクリプト（Google Fonts 等）を使う場合、ネットワーク制限のある環境だと表示が崩れることがあります。

---

## さらに良くする（任意）
- **OG/Twitterカード** … `index.html` の `<head>` にある `og:` と `twitter:` のメタを実データに差し替え。
- **独自ドメイン** … GitHub Pages なら `Settings → Pages → Custom domain`。Netlify/Cloudflare/Vercel でも同様に設定可能。
- **HTTPS** … 上記いずれのサービスも自動で HTTPS 化されます。

---

不明点があれば、このチャットに **あなたの HTML を貼り付け** or **ファイルをアップロード** してください。こちらで公開用に整えて再パッケージします。
