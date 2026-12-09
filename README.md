# Qiita_articles

Mas256 の Qiita の記事を管理するリポジトリです。記事の執筆・プレビュー・投稿には、Qiita 公式の [Qiita CLI](https://github.com/increments/qiita-cli) を使います。

## 構成

```text
.
├── public/                     # 記事（1記事1ファイルの Markdown。先頭に Front Matter）
│   └── spreadsheet-computer.md
├── .github/workflows/publish.yml   # main に push すると Qiita に投稿・更新する（QIITA_TOKEN が必要）
├── qiita.config.json           # Qiita CLI の設定
└── package.json                # Qiita CLI（@qiita/qiita-cli）
```

## 使い方

```bash
npm install
```

```bash
npx qiita login
```

```bash
npx qiita preview
```

```bash
npx qiita new 記事のファイルのベース名
```

- `npx qiita preview` で、http://localhost:8888 にプレビューが開きます。
- GitHub から自動で投稿するには、リポジトリの Settings → Secrets and variables → Actions に、`QIITA_TOKEN`（Qiita のトークン。権限は read_qiita と write_qiita）を登録します。登録すると、`main` への push のたびに `public/` の記事が投稿・更新されます。

## 投稿を止める決まり

- 書きかけの記事は、Front Matter を `ignorePublish: true` にしておきます。この記事は、`main` に push しても投稿されません。
- 投稿してよくなったら `ignorePublish: false` にして push します。
- `public/` からファイルを消しても、Qiita の記事は消えません（Qiita の画面で消します）。

## 記事の一覧

| ファイル | タイトル | 状態 |
|---|---|---|
| `public/spreadsheet-computer.md` | スプレッドシートでコンピュータを作る | 完成稿（公開前。画面の写真を入れる前）。`ignorePublish: true` |

### スプレッドシートでコンピュータを作る

- 記事で作ったスプレッドシート（リンクを知っている人は誰でも閲覧できる。コピーして使う）
  - x86 の計算機：https://docs.google.com/spreadsheets/d/1U5vdL5szxyq6X6h918DlGCOUa3DfdhW1eOUX639Xs6Y/edit
  - グローバル変数：https://docs.google.com/spreadsheets/d/1HzaSheOnK-112zw8rrfHi4Rda1wbqND12a3Ui9ESKjU/edit
