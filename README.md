# 明細カテゴリー集計

明細書PDFを端末の中だけで読み取り、カテゴリーごとに合計するWebアプリです。

## プライバシー
- PDFの読み取りと集計は、すべてブラウザの中で行います。外部への通信はページの設定（CSP: connect-src 'none'）で禁止しています。
- PDF読み取り部品（pdf.js 3.11.174）と日本語用の文字対応表（CMap）は index.html に組み込んであり、外部から読み込みません。
- 端末に保存するのは、分類ルールと「店名→カテゴリー」の対応（localStorage）だけです。明細そのものは保存しません。
- sw.js はアプリ本体のファイルだけをオフライン用にキャッシュします。

## ファイル
| ファイル | 役割 |
|---|---|
| index.html | アプリ本体 |
| manifest.webmanifest | ホーム画面に追加したときのアプリ名・色・アイコンの設定 |
| sw.js | オフラインで使うためのキャッシュ |
| icon-192.png / icon-512.png / apple-touch-icon.png | アイコン |

## GitHub Pagesでの公開手順
1. GitHubで新しいリポジトリ（Public）を作ります。
2. Add file → Upload files で、上の6ファイルをリポジトリの一番上の階層にアップロードし、Commit します。
3. Settings → Pages で、Source を「Deploy from a branch」、Branch を「main」「/(root)」にして Save します。
4. 数分たつと `https://<ユーザー名>.github.io/<リポジトリ名>/` で開けるようになります。
5. iPhoneのSafariでそのURLを開き、共有 → ホーム画面に追加 を選びます。

## 更新するとき
index.html を差し替えたら、sw.js の `VERSION` を `'v2'` のように上げてください。アプリを2回起動し直すと、新しい版に切り替わります。
