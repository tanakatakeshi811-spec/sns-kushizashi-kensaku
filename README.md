# SNS串刺し検索

キーワードを1回入力するだけで、X(旧Twitter)・Instagram・TikTok・YouTubeなど
複数SNSの「本物の検索結果ページ」へのリンクをまとめて用意するツールです。

## できること

- キーワードを1回入力 → 各SNSの検索結果ページへのボタンが並んで表示される
- ボタンを押した分だけ新しいタブでそのSNSの検索結果ページが開く(自動で一斉に開くとポップアップ
  ブロックされやすいため、押した分だけ開く方式)
- 検索対象のSNSは自分で追加・編集・削除できる(URLテンプレートに `{query}` または `{tag}` を
  含めるだけで新しいSNSを登録可能)

## これはAPI連携でもスクレイピングでもありません

各SNSのデータをこちらのサーバーやJSで取得・保存・表示する仕組みは一切ありません。
やっているのは「そのSNSの検索窓にキーワードを打ち込んだ時と同じURL」を組み立てて、
本物の検索結果ページへ案内するだけです。

- X: `https://x.com/search?q=<キーワード>&src=typed_query`
- Instagram: `https://www.instagram.com/explore/tags/<キーワード(ハッシュタグ形式)>/`
  (Instagramにはキーワード全体検索の安定したURL形式が公式に存在しないため、
  最も安定しているハッシュタグ検索ページを使用しています)
- TikTok: `https://www.tiktok.com/search?q=<キーワード>`
- YouTube: `https://www.youtube.com/results?search_query=<キーワード>`

## データについて

キーワードや検索対象SNSの一覧はブラウザの `localStorage` にのみ保存されます。
サーバーへの送信は一切ありません。

## 使い方

`index.html` をブラウザで開くだけ(サーバー不要)。
