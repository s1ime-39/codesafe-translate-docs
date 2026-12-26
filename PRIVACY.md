# CodeSafe Translate プライバシーポリシー

最終更新: 2026-12-25

（English follows below.）

## 収集する情報
CodeSafe Translate（以下「本拡張機能」）の運営者は、利用者の情報を一切収集しません。運営者のサーバーは存在しません。

## 端末内に保存する情報
- 翻訳APIのAPIキー、翻訳エンジン・翻訳先言語・除外ドメイン等の設定
- これらはブラウザの拡張機能用ストレージ（chrome.storage.local）にのみ保存され、本拡張機能を削除すると消去されます

## 第三者への送信
利用者が「このページを翻訳」を実行したとき（「追加された内容も自動で翻訳する」をONにしている場合は、その後ページに追加された部分も）、または文字を選んで右クリックメニューの「選択したところを翻訳」かポップアップの「選択したところだけ翻訳」を実行したとき（選んだ部分を含む文だけ。文の区切りがはっきりしないときは、続く文や、その部分を含む段落などのまとまりも含みます）に限り、表示中のページの本文テキストと、利用者が設定したAPIキーを、利用者が選択した翻訳APIにのみ送信します。ページ内の入力欄や編集中の文章の中身、非表示の部分、ページのスクリプトなどのコード（インラインコードとして表示されている文字を除く）は送信しません。ページが「翻訳しない」と指定している部分（translate="no" や notranslate）は、訳文を自然にするため文字を送りますが、メールアドレス・URL・電話番号などの個人情報らしい文字は送らず、「user1@example.com」のような架空の値に置き換えて送ります。ただし、ユーザー名や人名など、文字の形から個人情報と見分けられないものは、元の文字のまま送られることがあります。

- DeepL API（api.deepl.com / api-free.deepl.com）
- Google Cloud Translation API（translation.googleapis.com）

送信されたデータの取り扱いは各サービスの規約・プライバシーポリシーに従います。上記以外の送信先はありません。

## 個人情報を含むページの翻訳について
翻訳すると、ページの本文がそのまま翻訳APIに送られます。メールやチャットなど個人情報を含むページを翻訳するかどうかは、利用者ご自身で判断してください。特に DeepL の無料版（DeepL API Free）の規約では、個人情報を含む文章を送らないこととされています。Google Cloud Translation は、送られた文章を学習に使わないと公表しています。各サービスの最新の規約をご確認ください。

## Gmail のメールの翻訳
Gmail（mail.google.com）で「このページを翻訳」を実行したときは、開いているメールの本文だけを送信します。選択したところを翻訳する場合も、選んだ部分のうちメールの本文だけを送信します。受信トレイの一覧、件名、署名、作成中・返信中の文章は、選んで実行しても送信しません。メール本文に書かれたメールアドレス・URL・電話番号などは、「user1@example.com」のような架空の値に置き換えて送り、元の文字は送りません（選択したところを翻訳する場合も同じです。人名など、文字の形から見分けられないものは元の文字のまま送られます）。Gmail では、後から追加された内容を自動で翻訳することはなく、別のメールを開いたときも、もう一度実行するまで送信しません。DeepL を使う場合は、最初に一度だけ画面に注意を表示します。

## 利用目的の限定
送信するデータはページの翻訳にのみ使用し、広告・分析・販売・その他の目的には使用しません。

## お問い合わせ
メール（support@s1ime.com）、またはこのリポジトリの Issues からご連絡ください。

---

# CodeSafe Translate Privacy Policy

Last updated: 2026-12-25

## Information we collect
The developer of CodeSafe Translate ("the extension") does not collect any information about you. The developer runs no server.

## Information stored on your device
- Your translation API key and settings (translation engine, target language, excluded domains, etc.)
- These are stored only in the browser's extension storage (chrome.storage.local) and are removed when you uninstall the extension.

## Data sent to third parties
Only when you click "Translate this page" (and, if you turn on automatic translation of added content, for content added to the page afterwards), or when you select text and use "Translate selection" from the right-click menu or the popup (only the sentences that contain your selection; when sentence boundaries are unclear, the following sentences or the paragraph or similar block containing your selection may also be included), the extension sends the visible text of the page and your API key to the translation API you selected, and nowhere else. It does not send the contents of form fields or text being edited, hidden parts of the page, or code such as page scripts (except text shown as inline code). For parts the page marks as "do not translate" (translate="no" or notranslate), the text is sent so that the translation reads naturally, but text that looks like personal information, such as email addresses, URLs and phone numbers, is replaced with dummy values such as "user1@example.com" before sending. Names and usernames that cannot be recognized by their format may be sent as they are.

- DeepL API (api.deepl.com / api-free.deepl.com)
- Google Cloud Translation API (translation.googleapis.com)

Data sent to these services is handled under their own terms and privacy policies. There are no other destinations.

## Translating pages that contain personal information
When you translate, the text of the page is sent to the translation API as it is. Please decide for yourself whether to translate pages that contain personal information, such as email or chat. In particular, the terms of the free DeepL API (DeepL API Free) say that text containing personal data should not be sent. Google states that Cloud Translation does not use the text you send to train its models. Please check the current terms of each service.

## Translating email in Gmail
When you run "Translate this page" in Gmail (mail.google.com), only the body of the email you have open is sent. When you translate a selection, only the parts of your selection that are in the email body are sent. The inbox list, subject lines, signatures, and messages you are writing or replying to are not sent, even if you select them. Email addresses, URLs, phone numbers, and similar strings in the email body are replaced with made-up values such as "user1@example.com" before sending, and the original strings are not sent (the same applies when you translate a selection; names and other text that cannot be recognized by their form may be sent as they are). In Gmail, content added later is never translated automatically, and nothing is sent when you open another email until you run the translation again. If you use DeepL, a notice is shown once on the screen the first time.

## Limited use
Data is sent only to translate the page. It is not used for advertising, analytics, sale or any other purpose.

## Contact
Email support@s1ime.com, or open an issue in this repository.
