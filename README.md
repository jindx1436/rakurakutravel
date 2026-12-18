# 施策2 グローバルB2B 提案デモ

ケーススタディ　施策2「グローバルB2B」の提案用デモサイトです。
画面・社名・ホテル名・数値はすべて架空で、楽天グループや実在の企業のサービス画面ではありません。

## ページ

| ファイル | 中身 |
|---|---|
| index.html | トップ（提案の要点と、3つのデモへの入口） |
| partner.html | デモ① パートナー画面の裏側 |
| demand-map.html | デモ② 見えない需要マップ |
| ai-agent.html | デモ③ AIエージェント予約 |

## 手元で開く

フォルダごと保存し、index.html をダブルクリックします。インターネットにつながっていなくても動きます。

## GitHub Pagesで公開する

1. GitHubで新しいリポジトリをつくる
2. 「Add file」→「Upload files」で、このフォルダの中身（index.html、assets フォルダなど）をそのままドラッグし、「Commit changes」を押す
3. 「Settings」→「Pages」→「Build and deployment」で、Source を「Deploy from a branch」、Branch を「main」と「/(root)」にして「Save」を押す
4. 数分後、`https://ユーザー名.github.io/リポジトリ名/` で開けます

注意

- GitHub Pagesのサイトは、リポジトリを非公開にしても、URLを知っていれば誰でも開けます（GitHub Enterprise Cloudの組織で、サイトを非公開で公開した場合を除く）。URLの共有範囲にご注意ください。
- 検索エンジンに載りにくいよう、各ページに noindex を入れてあります。
- 無料プランでは、公開リポジトリでのみ GitHub Pages を使えます。

## 発表のときの操作

- 画面下の黄色いボタン、またはキーボードの → で次へ、← で前へ進みます
- URLの最後に `#s3` のように付けると、その場面から開けます（例：`partner.html#s2` は「直接契約にすると」の場面）
- デモ全体が画面の大きさに合わせて拡大・縮小します。ブラウザの全画面表示（Windows：F11、Mac：control＋command＋F）がおすすめです
- デモ③の「最初から」で、AIとのやりとりをやり直せます

## 文字を直すとき

文言は各HTMLと assets/js の中に直接書いてあります。フォントはサイトで使う文字だけに絞ってあるため、新しい漢字を足すと、その文字だけ別のフォントで表示されます（表示は崩れません）。

## 使っている素材

- Noto Sans CJK JP（© 2014-2021 Adobe、SIL Open Font License 1.1）：サイトで使う文字だけに絞ったもの
- Barlow Semi Condensed（© 2017 The Barlow Project Authors、SIL Open Font License 1.1）
- Lucide アイコン（ISC License）

ライセンスの全文は assets/licenses にあります。
