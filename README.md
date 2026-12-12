# Hacker-site

セキュリティ好きの自己紹介サイトです。静的ファイルだけで動きます（HTML / CSS / JavaScript）。

## 中身

- `index.html` … 自己紹介ページ本体
- `style.css` … スタイル（ターミナル風のダークテーマ）

## 学習メモ: DOM-based XSS と修正

このサイトには、最初は学習用に **DOM-based XSS** を意図的に入れていました。現在は修正済みです。

- **場所**: `index.html` の `greet()` 関数
- **原因**: URLの `?name=` の値を検証せずに `innerHTML` へ代入していた
- **以前の試し方**: `index.html?name=<img src=x onerror=alert(document.domain)>` を開くとアラートが出た
- **修正**: `innerHTML` の代わりに `textContent` を使う

```js
// 修正前（脆弱）
document.getElementById("greeting").innerHTML = "ようこそ、" + name + " さん！";

// 修正後（安全）
document.getElementById("greeting").textContent = "ようこそ、" + name + " さん！";
```

## 使い方

ブラウザで `index.html` を開くだけで見られます。GitHub Pages などで公開する場合は、`index.html` の名前・連絡先を自分の情報に書き換えてください。
