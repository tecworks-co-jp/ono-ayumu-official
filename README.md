# 小野 歩 オフィシャルサイト

小野 歩（株式会社テックワークス 代表取締役）のオフィシャルサイトです。

- 公開先: https://ono-ayumu.com/
- 公開のしくみ: GitHub Pages（`main` ブランチの直下をそのまま公開）
- 作り: 1ページだけのサイト。React + Vite + Tailwind CSS で書き、ビルドした結果をこのリポジトリに入れている

## 大事なこと（最初に読む）

**`main` に入った内容は、1〜2分でそのまま本番（ono-ayumu.com）に出ます。** 確認用の環境はありません。必ず手元の画面で確かめてから `main` に入れてください。

**直接さわってよいのは `site-src/` の中だけです。** リポジトリ直下の `index.html`・`assets/`・`images/`・ファビコン類は、ビルドのたびに作り直されます。直下のファイルを手で直しても、次のビルドで消えます。

## フォルダの中身

```
.
├── README.md            このファイル
├── CNAME                独自ドメイン（ono-ayumu.com）の設定。消さない
├── _config.yml          README と site-src を公開サイトに出さないための設定
├── index.html           ┐
├── assets/              │ ビルド結果（公開されるもの）。手で直さない
├── images/              │
├── favicon.ico ほか     ┘
└── site-src/            ソース。直すのはここ
    ├── src/App.tsx          ページの文章・リンク・レイアウトのすべて
    ├── src/index.css        書体と色の定義
    ├── index.html           head の中身（ファビコンの指定など）
    ├── public/              画像・ファビコン（ビルドでそのまま直下へコピーされる）
    ├── .figma/make/site.json  ページのタイトルと説明文
    └── package.json         コマンドの定義
```

## 準備（最初の1回だけ）

Node.js 22 以上と pnpm が必要です。

```bash
git clone https://github.com/tecworks-co-jp/ono-ayumu-official.git
```

```bash
cd ono-ayumu-official/site-src
```

```bash
pnpm install
```

## 更新の手順

以下のコマンドは、すべて `site-src/` の中で実行します。

### 1. 作業用のブランチを作る

```bash
git switch -c update/変更の内容がわかる名前
```

### 2. 手元で画面を開く

```bash
pnpm dev
```

ブラウザで http://localhost:8443/ を開きます。ファイルを保存すると画面にすぐ反映されます。止めるときは `Ctrl + C`。

### 3. `site-src/` の中を直す

どこを直せばよいかは、下の「どこを直すか」を見てください。パソコンの幅とスマホの幅の両方で表示を確かめます。

### 4. ビルドして、公開用のファイルを作り直す

```bash
pnpm build:pages
```

リポジトリ直下の `index.html`・`assets/`・`images/` などが新しい内容に置き換わります。`assets/` の中のファイル名（`index-xxxxxxxx.js` など）は内容に応じて毎回変わるので、古いファイルが消えて新しいファイルが増えるのは正常です。

### 5. ビルド結果を確かめる

リポジトリの直下に移動して、公開されるものと同じファイルを開きます。

```bash
cd .. && python3 -m http.server 8765
```

http://localhost:8765/ を開いて、直した箇所が出ていることを確かめます。

### 6. コミットして、プルリクエストを出す

**ソース（`site-src/`）とビルド結果（直下のファイル）は、必ず同じコミットに入れます。** 片方だけだと、ソースと本番の内容がずれます。

```bash
git add -A
```

```bash
git commit -m "何をどう変えたかを日本語で書く"
```

```bash
git push -u origin HEAD
```

GitHub でプルリクエストを作り、`main` にマージすると本番に出ます。

### 7. 本番を確かめる

マージから1〜2分後に https://ono-ayumu.com/ を開いて確かめます。古い表示のままなら、ブラウザの再読み込み（Mac は `Cmd + Shift + R`）を試してください。反映の状況は、GitHub のリポジトリの「Actions」タブにある「pages build and deployment」で見られます。

## どこを直すか

文章・リンク・並び順は、ほぼすべて `site-src/src/App.tsx` にあります。ファイルの上のほうに、セクションごとのデータがまとまっています。

| 画面の場所 | `App.tsx` の中の名前 |
| --- | --- |
| 上部のメニュー | `NAV_ITEMS` |
| 小野歩に依頼できること | `SERVICES` |
| 講演テーマ例 | `THEMES` |
| 事業内容 | `BUSINESS` |
| 登壇・掲載の実績 | `RECORDS` |
| 著書 | `BOOKS` |
| よくある質問 | `FAQS` |
| トップの写真と文章、小野歩について、ご依頼・ご相談、フッター | `App` 関数の中に直接書いてある |

よくある変更の例：

- **実績を1件足す**: `RECORDS` に1行足す。`href` を書くとリンクになり、書かなければ文字だけになる
- **著書の情報を直す**: `BOOKS` の該当の本を直す。表紙の画像は `img` で指定する
- **問い合わせ先を変える**: `https://tecworks.co.jp/contact.html` を検索して、出てきた箇所をすべて直す（メニュー、トップ、ご依頼・ご相談の3か所）
- **フッターのリンクを変える**: `App.tsx` の終わり近くにある、テックワークス／note／MENTA のリストを直す

そのほか：

| 直したいもの | 場所 |
| --- | --- |
| 写真・表紙・イラスト | `site-src/public/images/` に置き、`App.tsx` から `images/ファイル名` で指定する |
| ファビコン・ホーム画面のアイコン | `site-src/public/` の `favicon.ico`、`favicon-16.png`、`favicon-32.png`、`apple-touch-icon.png`、`icon-192.png`、`icon-512.png` を同じ名前で置き換える |
| ブラウザのタブに出るタイトル、検索結果に出る説明文 | `site-src/.figma/make/site.json` の `title` と `description` |
| 書体・色 | `site-src/src/index.css` |

画像を足すときは、表示する大きさに合わせて縮めてから入れてください（いま入っている写真は1枚 100〜370KB）。使わなくなった画像は `site-src/public/images/` から消します。

## 公開の設定

- GitHub Pages の設定は、リポジトリの Settings → Pages にあります。公開元は「Deploy from a branch」、`main` ブランチの `/ (root)` です。
- 独自ドメインは直下の `CNAME` ファイル（中身は `ono-ayumu.com`）で指定しています。このファイルを消すとドメインの設定が外れます。
- HTTPS の証明書は GitHub が自動で更新します。
- `_config.yml` で、`README.md` と `site-src/` を公開サイトに出さないようにしています。

## 注意

- **このリポジトリは公開（Public）です。** 公開前の情報、個人の連絡先、パスワードやキーの類は、コミットに入れないでください。一度入れると、消しても履歴に残ります。
- このサイトは検索エンジンに載せています（`noindex` は付けていません）。
- `site-src/AGENTS.md` と `site-src/.figma/` は、元のデザインを作った Figma Make が置いたファイルです。`AGENTS.md` には「開発サーバーはすでに動いている」とありますが、これは Figma Make の中での話で、手元では `pnpm dev` で起動します。`.figma/make/site.json` はビルドで使うので消さないでください。
- 公開前に比べた別案（案1〜8）は、2026年10月4日より前の履歴に残っています。
