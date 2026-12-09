# CodeSafe Translate プライバシーポリシー

最終更新: 2026-12-09

（English follows below.）

## 収集する情報
CodeSafe Translate（以下「本拡張機能」）の運営者は、利用者の情報を一切収集しません。運営者のサーバーは存在しません。

## 端末内に保存する情報
- 翻訳APIのAPIキー、翻訳エンジン・翻訳先言語・除外ドメイン等の設定
- これらはブラウザの拡張機能用ストレージ（chrome.storage.local）にのみ保存され、本拡張機能を削除すると消去されます

## 第三者への送信
利用者が「このページを翻訳」を実行したとき（「追加された内容も自動で翻訳する」をONにしている場合は、その後ページに追加された部分も）、または文字を選んで右クリックメニューの「選択したところを翻訳」かポップアップの「選択したところだけ翻訳」を実行したとき（選んだ部分を含む段落などのまとまりだけ）に限り、表示中のページの本文テキストと、利用者が設定したAPIキーを、利用者が選択した翻訳APIにのみ送信します。ページ内の入力欄や編集中の文章の中身、非表示の部分、ページのスクリプトなどのコード（インラインコードとして表示されている文字を除く）は送信しません。ページが「翻訳しない」と指定している部分（translate="no" や notranslate）は、訳文を自然にするため文字を送りますが、メールアドレス・URL・電話番号などの個人情報らしい文字は送らず、「user1@example.com」のような架空の値に置き換えて送ります。ただし、ユーザー名や人名など、文字の形から個人情報と見分けられないものは、元の文字のまま送られることがあります。

- DeepL API（api.deepl.com / api-free.deepl.com）
- Google Cloud Translation API（translation.googleapis.com）

送信されたデータの取り扱いは各サービスの規約・プライバシーポリシーに従います。上記以外の送信先はありません。

## 個人情報を含むページの翻訳について
翻訳すると、ページの本文がそのまま翻訳APIに送られます。メールやチャットなど個人情報を含むページを翻訳するかどうかは、利用者ご自身で判断してください。特に DeepL の無料版（DeepL API Free）の規約では、個人情報を含む文章を送らないこととされています。Google Cloud Translation は、送られた文章を学習に使わないと公表しています。各サービスの最新の規約をご確認ください。

## 利用目的の限定
送信するデータはページの翻訳にのみ使用し、広告・分析・販売・その他の目的には使用しません。

## お問い合わせ
メール（support@s1ime.com）、またはこのリポジトリの Issues からご連絡ください。

---

# CodeSafe Translate Privacy Policy

Last updated: 2026-12-09

## Information we collect
The developer of CodeSafe Translate ("the extension") does not collect any information about you. The developer runs no server.

## Information stored on your device
- Your translation API key and settings (translation engine, target language, excluded domains, etc.)
- These are stored only in the browser's extension storage (chrome.storage.local) and are removed when you uninstall the extension.

## Data sent to third parties
Only when you click "Translate this page" (and, if you turn on automatic translation of added content, for content added to the page afterwards), or when you select text and use "Translate selection" from the right-click menu or the popup (only the paragraphs and similar blocks that contain your selection), the extension sends the visible text of the page and your API key to the translation API you selected, and nowhere else. It does not send the contents of form fields or text being edited, hidden parts of the page, or code such as page scripts (except text shown as inline code). For parts the page marks as "do not translate" (translate="no" or notranslate), the text is sent so that the translation reads naturally, but text that looks like personal information, such as email addresses, URLs and phone numbers, is replaced with dummy values such as "user1@example.com" before sending. Names and usernames that cannot be recognized by their format may be sent as they are.

- DeepL API (api.deepl.com / api-free.deepl.com)
- Google Cloud Translation API (translation.googleapis.com)

Data sent to these services is handled under their own terms and privacy policies. There are no other destinations.

## Translating pages that contain personal information
When you translate, the text of the page is sent to the translation API as it is. Please decide for yourself whether to translate pages that contain personal information, such as email or chat. In particular, the terms of the free DeepL API (DeepL API Free) say that text containing personal data should not be sent. Google states that Cloud Translation does not use the text you send to train its models. Please check the current terms of each service.

## Limited use
Data is sent only to translate the page. It is not used for advertising, analytics, sale or any other purpose.

## Contact
Email support@s1ime.com, or open an issue in this repository.
