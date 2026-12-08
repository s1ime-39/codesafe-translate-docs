# CodeSafe Translate

コードを壊さずにページを翻訳する Chrome 拡張機能です。DeepL / Google の自分の API キーで使います。

（English follows below.）

## できること
- コードブロック（pre）は翻訳しません
- 文中のインラインコード（`fetch()` など）は位置を保ったまま、前後の文章だけを翻訳します
- リンク・太字などの書式やボタンの動作はそのままです
- ワンクリックで原文に戻せます
- 翻訳エンジンは DeepL API と Google Cloud Translation API から選べます

## できないこと
- ページに埋め込まれた別のページ（iframe）や、shadow DOM の中の文字は翻訳しません

## 使い方
1. DeepL API または Google Cloud Translation の API キーを取得します。DeepL は新規登録時に合計100万文字までの無料枠（1回限り）、Google は毎月50万文字までの無料枠があります。条件は各サービスの案内をご確認ください。
2. 拡張機能の設定画面でキーを入力し、「接続テスト」を押します。
3. 翻訳したいページでアイコンをクリックし、「このページを翻訳」を押します。

## プライバシー
運営者のサーバーはなく、データは収集しません。API キーはお使いのブラウザ内にだけ保存されます。ページの本文は、翻訳を実行したときに、選んだ翻訳 API にだけ送られます。詳しくは [プライバシーポリシー](PRIVACY.md) をご覧ください。

## お問い合わせ
メール（support@s1ime.com）、またはこのリポジトリの Issues からご連絡ください。

---

# CodeSafe Translate

A Chrome extension that translates pages without breaking code. Bring your own DeepL or Google API key.

## Features
- Code blocks (pre) are never translated
- Inline code such as `fetch()` stays in place; only the surrounding sentence is translated
- Links, formatting and interactive elements keep working
- One-click restore to the original page
- Choose DeepL API or Google Cloud Translation API

## Not supported
- Text inside iframes or shadow DOM

## How to use
1. Get an API key for DeepL API or Google Cloud Translation. DeepL offers a one-time free allowance of 1,000,000 characters for new sign-ups; Google offers 500,000 free characters per month. Check each service for current terms.
2. Enter the key on the extension's options page and click "接続テスト" (Test connection). The extension's screens are currently in Japanese only.
3. On the page you want to translate, click the extension icon and then "このページを翻訳" (Translate this page).

## Privacy
There is no server and no data collection. Your API key stays in your browser. Page text is sent only to the translation API you chose, only when you translate. See the [Privacy Policy](PRIVACY.md).

## Contact
Email support@s1ime.com, or open an issue in this repository.
