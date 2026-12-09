---
title: "enDever Privacy Policy"
permalink: /endever/privacy/
---

# enDever プライバシーポリシー / Privacy Policy

[日本語](#日本語) | [English](#english)

---

## 日本語

制定日: 2026年12月9日

iPhone アプリ「enDever」（以下「本アプリ」）の開発者（以下「開発者」）は、本アプリでの利用者の情報の扱いを、次のとおり定めます。

### 1. 開発者は情報を集めません

開発者はサーバーを持たず、本アプリのアカウントもありません。利用者の情報を開発者が受け取ることはありません。本アプリが通信する相手は、下の 2〜5 に書いたものだけです。

### 2. GitHub との通信

本アプリは、利用者が選んだ GitHub のリポジトリを取得するために、GitHub, Inc. の API（github.com、api.github.com）と通信します。

- ログインは GitHub の画面（Safari の画面）で行います。GitHub のパスワードを本アプリに入力することはありません。
- 本アプリが求める権限は、利用者が選んだリポジトリの読み取りだけです。
- GitHub から受け取った認証情報（トークン）は、iPhone のキーチェーンにだけ保存します。開発者には送りません。
- GitHub での情報の扱いは、GitHub のプライバシーに関する声明に従います: https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement

### 3. 端末の中に保存するもの

- 取得したリポジトリのファイル、Web アプリごとの保存データ（localStorage、IndexedDB など）は、端末の中のアプリの領域に保存します。
- 無制限版で保存する API キーは、キーチェーンに「この端末だけ・ロック解除中だけ」の設定で保存し、iCloud やバックアップには含めません。
- これらは開発者に送りません。

### 4. 実行する Web アプリの通信

本アプリは、利用者が自分のリポジトリから取得した Web アプリを実行します。実行中の Web アプリは、そのコードに書かれたとおりにインターネットの外部サービスと通信し、入力した文字や、渡した写真・動画・音声、許可した API キーを送ることがあります。その送信先と扱いは、それぞれの Web アプリと外部サービスによって決まり、開発者は関与しません。信頼できる Web アプリだけを実行してください。

- 本アプリは、それぞれの Web アプリを初めて実行する前に、このことを説明して同意をたずねます。
- API キーは、利用者が Web アプリごと・キーごとに許可したものだけを渡します。キーを渡した Web アプリは、許可した宛先にしか通信できないよう本アプリが制限します。ただし、渡したキーはその Web アプリのコードから見えます。使用額の上限を付けた専用のキーをお使いください。

### 5. 使う許可（アクセス権）

| 許可 | 使う目的 | 許可しない場合 |
|---|---|---|
| カメラ | 実行中の Web アプリで写真や動画を撮る。撮ったものは、その Web アプリに渡します | その機能だけが使えません |
| マイク | 実行中の Web アプリで動画を撮るときに音声を録音する | 音声なしになるか、その機能が使えません |
| 写真 | 実行中の Web アプリに渡す写真を選ぶ | その機能だけが使えません |
| 追跡（App Tracking Transparency） | あなたに合った広告を表示する（下の 7） | 本アプリはすべて使えます |

### 6. 広告（Google AdMob）

無料版では、Google LLC の広告サービス「Google AdMob」の広告を画面の下に表示します。広告の表示と効果の測定のため、Google Mobile Ads SDK と User Messaging Platform SDK が、端末から Google に次の情報を送ることがあります（Google の説明: https://developers.google.com/admob/ios/privacy/data-disclosure ）。

- 端末の広告識別子（IDFA。追跡を許可した場合）、アプリや開発者ごとの端末の識別子
- IP アドレスから推定するおおよその位置
- 表示された広告、広告のタップなどの操作
- クラッシュの記録、性能のデータ、その他の診断のデータ

また、Google を含む第三者の広告配信事業者が、広告の表示や効果の測定のために端末識別子などの技術を使用・参照することがあります。これらは Google のプライバシーポリシーに従って扱われます。

- Google のプライバシーポリシー: https://policies.google.com/privacy
- Google がパートナーのサイトやアプリから得た情報を使う方法: https://policies.google.com/technologies/partner-sites
- 広告のカスタマイズの設定: https://myadcenter.google.com/

無制限版を購入した場合、本アプリは広告を表示せず、広告のための通信も行いません。

### 7. 同意（UMP）と追跡の許可（ATT）

- 欧州経済領域（EEA）・英国・スイスなど法律で同意が必要な地域では、Google の User Messaging Platform（UMP）による同意の画面を表示します。対象地域では、本アプリの「設定」→「広告のプライバシー設定」からいつでも同意を変更・撤回できます。
- 広告の表示が許可されている場合に、iOS の「App Tracking Transparency（ATT）」で広告識別子の利用の許可をおたずねします。許可しなくても、すべての機能が使えます（広告はあなたに合わせないものになります）。許可はあとから iPhone の「設定」→「プライバシーとセキュリティ」→「トラッキング」で変えられます。

### 8. アプリ内課金

無制限版の購入と復元は、Apple の App Store で行われます。支払いの情報は Apple が扱い、開発者は受け取りません。本アプリは購入済みかどうかを端末の中で確かめるだけです。Apple のプライバシーポリシー: https://www.apple.com/legal/privacy/

### 9. データの削除

- Web アプリは、ホームの長押しの「削除」か、アプリ情報の「アプリを削除」で消せます。そのアプリのファイルと保存データ、専用の API キーも消えます。
- 「設定」→「ログアウト」で、端末の GitHub の認証情報を消します。GitHub 側の許可は、GitHub の設定（Applications）で取り消せます。
- 本アプリを削除すると、アプリの領域のデータは消えます。キーチェーンの項目（GitHub の認証情報、API キー）は iOS の仕様で残ることがあるため、削除の前にログアウトし、「設定」→「API キー」でキーを削除してください。

### 10. お子さまについて

本アプリは 13 歳未満（またはお住まいの地域で定められた最低年齢未満）のお子さまを対象にしていません。開発者は、お子さまを含め、利用者の個人情報を集めません。

### 11. このポリシーの変更

内容を変えるときは、このページを更新し、改定日を書き加えます。大きな変更は本アプリの更新内容でもお知らせします。

### 12. お問い合わせ

メール: <fractal.tart@gmail.com>

GitHub は GitHub, Inc. の商標です。本アプリは GitHub, Inc. が提供・承認するものではありません。

---

## English

Effective date: December 9, 2026

This policy explains how the developer ("the developer") of the iPhone app "enDever" ("the app") handles information in the app.

### 1. The developer collects nothing

The developer runs no server, and the app has no account of its own. The developer never receives information about you. The app communicates only with the parties described in sections 2 to 5.

### 2. GitHub

To download the GitHub repositories you choose, the app communicates with the API of GitHub, Inc. (github.com and api.github.com).

- You sign in on GitHub's own page, shown in Safari. You never enter your GitHub password in the app.
- The app asks only for permission to read the repositories you choose.
- The credentials (tokens) GitHub issues are stored only in the iPhone Keychain and are never sent to the developer.
- GitHub handles information under the GitHub General Privacy Statement: https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement

### 3. What stays on your device

- Downloaded repository files and each web app's saved data (localStorage, IndexedDB, and so on) are stored in the app's area on your device.
- API keys you save with Unlimited are stored in the Keychain as "this device only, while unlocked", and are not included in iCloud or backups.
- None of this is sent to the developer.

### 4. Web apps you run

The app runs web apps that you download from your own repositories. A running web app communicates with services on the internet as its code says, and may send text you type, photos, video or audio you give it, and API keys you allow. Where that data goes and how it is handled is decided by each web app and service, not by the developer. Run only web apps you trust.

- Before each web app runs for the first time, the app explains this and asks for your consent.
- The app gives a web app only the API keys you allow for that app, one key at a time. A web app that receives keys can connect only to the destinations you allow. However, the web app's code can see the keys you give it, so use dedicated keys with a spending limit.

### 5. Permissions

| Permission | Why | If you decline |
|---|---|---|
| Camera | To take photos or videos in a running web app. What you take is passed to that web app | Only that feature is unavailable |
| Microphone | To record sound when a running web app takes a video | No sound, or that feature is unavailable |
| Photos | To choose photos to give to a running web app | Only that feature is unavailable |
| Tracking (App Tracking Transparency) | To show ads that are more relevant to you (see section 7) | The app works fully |

### 6. Ads (Google AdMob)

The free version shows ads from Google AdMob, a service of Google LLC, at the bottom of the screen. To show ads and measure them, the Google Mobile Ads SDK and the User Messaging Platform SDK may send the following from your device to Google (Google's description: https://developers.google.com/admob/ios/privacy/data-disclosure):

- The device's advertising identifier (IDFA, if you allow tracking) and other app- or developer-scoped device identifiers
- Approximate location derived from your IP address
- The ads you were shown and your interactions with them
- Crash logs, performance data, and other diagnostic data

Third-party ad providers, including Google, may also use or read device identifiers or similar technologies to serve and measure ads. Google handles this information under its own policies:

- Google Privacy Policy: https://policies.google.com/privacy
- How Google uses information from sites or apps that use its services: https://policies.google.com/technologies/partner-sites
- Ad personalization settings: https://myadcenter.google.com/

If you buy Unlimited, the app shows no ads and makes no ad requests.

### 7. Consent (UMP) and tracking permission (ATT)

- In regions where the law requires consent, such as the European Economic Area (EEA), the UK, and Switzerland, a consent form from Google's User Messaging Platform (UMP) is shown. In those regions, you can change or withdraw your consent at any time under Settings > Ad Privacy Settings in the app.
- If ad requests are permitted, iOS asks through App Tracking Transparency (ATT) whether the app may use your advertising identifier. Every feature works if you decline; the ads are then not personalized. You can change this later in iPhone Settings > Privacy & Security > Tracking.

### 8. In-app purchase

Purchasing and restoring Unlimited are handled by Apple through the App Store. Apple processes the payment; the developer does not receive your payment details. The app only checks on the device whether a purchase exists. Apple Privacy Policy: https://www.apple.com/legal/privacy/

### 9. Deleting your data

- Delete a web app with a long press on Home and Delete, or with Delete Web App in its info screen. Its files, saved data, and its own API keys are removed.
- Settings > Sign Out removes the GitHub credentials from the device. You can revoke the app's access in your GitHub settings (Applications).
- Deleting the app removes the data in its area. Keychain items (GitHub credentials and API keys) may remain because of how iOS works, so sign out and delete your keys in Settings > API Keys before deleting the app.

### 10. Children

The app is not directed at children under 13 (or the minimum age required in your region). The developer does not collect personal information from anyone, including children.

### 11. Changes to this policy

If this policy changes, this page will be updated with the date of the change. Significant changes will also be mentioned in the app's release notes.

### 12. Contact

Email: <fractal.tart@gmail.com>

GitHub is a trademark of GitHub, Inc. This app is not provided or endorsed by GitHub, Inc.
