---
title: "enDever Support"
permalink: /endever/support/
---

# enDever サポート / Support

[日本語](#日本語) | [English](#english)

---

## 日本語

enDever は、GitHub のリポジトリに置いた自作の Web アプリ（HTML・CSS・JavaScript）を iPhone に取り込み、公開せずに動かすアプリです。

### よくある質問

**何から始めればいいですか？**
ホームの「準備」のカードが、次にすることを1つずつ示します。GitHub のアカウントを作る → リポジトリに Web アプリを置く → enDever に GitHub でログイン → 使うリポジトリを許可 → 取り込む、の順です。詳しい手順は「設定」→「使い方」の説明書にあります。「AI に相談」で、手順と今の状態をコピーしてお使いの AI に聞くこともできます。

**どんな Web アプリが動きますか？**
`index.html` のある静的な Web アプリです（`dist/`・`build/`・`docs/`・`public/`・`out/` の中の `index.html` でも動きます）。React や Vue などはパソコンでビルドし、できたファイルもリポジトリに入れてください。Node.js や Python のサーバーが必要なものは動きません。

**GitHub のパスワードを入れても大丈夫ですか？**
パスワードは GitHub の画面（Safari）で入力し、enDever には渡りません。enDever が求める権限は、選んだリポジトリの読み取りだけです。

**パソコンで直した内容を反映するには？**
パソコンから GitHub に push したあと、ホームでアプリを長押しして「更新」を押してください。更新に失敗しても、前の版はそのまま使えます。

**オフラインで使えますか？**
はい。一度取り込んだ Web アプリはオフラインでも開けます。ただし、Web アプリが外部のサービスと通信する部分は、通信できるときだけ動きます。

**外部の API が呼べません**
相手のサービスが CORS（ブラウザからの呼び出し）を許可していないと失敗します。また、API キーを渡した Web アプリは、「設定」→「API キー」で許可した宛先にしか通信できません。

**無料版の制限は？**
無料版では、Web アプリを同時に2個まで入れられ、画面の下に広告が表示されます。「無制限版」（一度きりの購入）にすると、広告と個数の上限がなくなり、API キーを保存して Web アプリから使えるようになります。価格は App Store の購入画面に表示されます。

**購入を復元するには？**
「設定」→「プラン」の「購入を復元」を押してください。購入したときと同じ Apple アカウントでサインインしている必要があります。

**API キーは安全ですか？**
キーは iPhone のキーチェーンにだけ保存し、Web アプリごと・キーごとに許可したものだけを渡します。ただし、渡したキーはその Web アプリのコードから見えます。使用額の上限を付けた専用のキーをお使いください。

**データを消すには？**
ホームで Web アプリを長押しして「削除」を選ぶと、そのアプリのファイルと保存データが消えます。「設定」→「ログアウト」で、端末の GitHub の認証情報が消えます。

### 動作環境

iOS 18.0 以降の iPhone。

### お問い合わせ

不具合やご意見は、次のアドレスまでお送りください。iPhone の機種、iOS のバージョン、起きたことを書いていただけると助かります。リポジトリの中身やトークン、API キーは送らないでください。

メール: <fractal.tart@gmail.com>

プライバシーポリシー: https://frac-tart.github.io/endever/privacy/

---

## English

enDever brings the web apps you build (HTML, CSS, and JavaScript) from your GitHub repositories to your iPhone and runs them without publishing them.

### FAQ

**Where do I start?**
The setup card on Home shows the next step, one at a time: create a GitHub account, put your web app in a repository, sign in to enDever with GitHub, allow the repositories you want, and add them. The full guide is in Settings > How to Use. With Ask AI, you can copy the steps and your current status and ask your favorite AI for help.

**What kind of web apps run?**
Static web apps with an `index.html` (it can also be inside `dist/`, `build/`, `docs/`, `public/`, or `out/`). For React, Vue, and similar tools, build on your computer and include the built files in the repository. Apps that need a Node.js or Python server won't run.

**Is it safe to enter my GitHub password?**
You enter your password on GitHub's own page in Safari; enDever never receives it. enDever asks only for permission to read the repositories you choose.

**How do I get the changes I made on my computer?**
Push them to GitHub, then long-press the app on Home and tap Update. If an update fails, the version you have keeps working.

**Does it work offline?**
Yes. Once added, a web app opens offline. Any part of the app that talks to an online service works only when you're online.

**My web app can't call an external API**
The call fails if the service doesn't allow requests from browsers (CORS). Also, a web app that receives API keys can connect only to the destinations you allow in Settings > API Keys.

**What are the limits of the free version?**
The free version holds up to 2 web apps at a time and shows an ad at the bottom of the screen. Unlimited, a one-time purchase, removes the ads and the limit, and lets you store API keys for your web apps. The price is shown on the purchase screen in the App Store.

**How do I restore my purchase?**
Tap Restore Purchases under Plan in Settings. Sign in with the same Apple Account you used to buy it.

**Are my API keys safe?**
Keys are stored only in the iPhone Keychain, and a web app gets only the keys you allow for it. However, the web app's code can see the keys you give it, so use dedicated keys with a spending limit.

**How do I delete my data?**
Long-press a web app on Home and tap Delete to remove its files and saved data. Settings > Sign Out removes the GitHub credentials from the device.

### Requirements

iPhone with iOS 18.0 or later.

### Contact

Send bug reports and feedback to the address below. It helps to include your iPhone model, iOS version, and what happened. Please don't send repository contents, tokens, or API keys.

Email: <fractal.tart@gmail.com>

Privacy Policy: https://frac-tart.github.io/endever/privacy/
