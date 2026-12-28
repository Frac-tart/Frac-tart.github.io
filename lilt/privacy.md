---
title: "Lilt Privacy Policy"
---

# Lilt プライバシーポリシー / Privacy Policy

[日本語](#日本語) | [English](#english)

---

## 日本語

施行日: 2026年12月21日（改定日: 2026年12月28日）

iPhone アプリ「Lilt」（以下「本アプリ」）の開発者である Frac-tart（以下「開発者」）は、本アプリでの利用者の情報の扱いを、次のとおり定めます。

### 1. 端末の中だけで扱う情報

本アプリにはアカウント登録がなく、開発者はサーバーを持ちません。

- 練習の履歴、保存した A–B の範囲、お気に入り、設定（SwiftData・UserDefaults に保存）は、すべて利用者の iPhone の中だけに保存されます。
- 「ファイル」アプリや「写真」アプリから取り込んだ音声と動画（動画は音声と映像の両方を保存します）、および一覧表示用のアートワークのキャッシュは、すべて利用者の iPhone の中だけに保存されます。
- Apple Music のライブラリから選んだ曲の音声データは、端末内にコピーしません。
- 開発者は、利用者の個人情報や練習データを受け取らず、収集しません。

### 2. 使う許可（アクセス権）

| 許可 | 使う目的 | 許可しない場合 |
|---|---|---|
| メディアと Apple Music | Apple Music のライブラリから曲を選んで再生し、題名やアートワークを表示する | Apple Music のライブラリからは選曲できませんが、YouTube・ファイル・写真からの練習は使えます |
| サイト越えトラッキングを許可（iPhone の設定） | アプリ内でログインした YouTube アカウント（YouTube Premium を含む）のログイン状態を、埋め込みプレイヤーに渡す | 埋め込みプレイヤーにログイン状態が伝わらず、YouTube Premium でも広告が表示される場合があります |
| 追跡（App Tracking Transparency） | 無料版であなたに合った広告を表示する（下の 5） | 本アプリはすべて使えます |

「ファイル」アプリから音声や動画を選ぶとき、および「写真」アプリから動画を選ぶときは、iOS の選択画面を使います。写真ライブラリ全体を読む許可は求めず、利用者が選んだファイルや動画だけが本アプリに渡ります。

### 3. 外部サービスとの連携（Apple Music・YouTube）

- **Apple Music**: ライブラリから選んだ曲は、端末の Apple Music の再生機能（MPMusicPlayerController / MusicKit）を使って再生します。曲の音声データはアプリ内にコピーせず、DRM を解除しません。アートワークの取得などで Apple のサービスと通信する場合があり、これには Apple のプライバシーポリシー（https://www.apple.com/legal/privacy/ ）が適用されます。
- **YouTube・YouTube Music**: 利用者が入力した URL の動画は、YouTube 公式の埋め込みプレイヤー（IFrame Player API）をアプリ内の WebView（WKWebView）で表示して再生します。動画や音声のダウンロードや抜き出しはしません。YouTube へのログインは Google のログイン画面で進め、本アプリはパスワードや認証情報を受け取りません（ログイン状態は iOS の WebView の保存領域にのみ保持されます）。また、題名・チャンネル名・サムネイルの表示のため、YouTube 公式の oEmbed とサムネイル画像へ接続します。バージョン 1.2.1 以降では、「YouTube Music」を押すと、YouTube Music の公式ページ（music.youtube.com）がアプリ内の WebView に表示されます。そのページで入力した検索語や操作は Google に送られます。本アプリが受け取るのは、選んだ曲の URL だけです。これらには Google のプライバシーポリシー（https://policies.google.com/privacy ）および YouTube の利用規約が適用されます。

### 4. 広告（Google AdMob）

無料版では、アプリを起動したあと、履歴・お気に入り・保存した範囲のどこにもない新しい曲を初めて開く直前に、Google LLC の広告サービス「Google AdMob」のインタースティシャル広告を最大 1 回表示します（YouTube の埋め込みプレイヤーが表示されている画面の上には広告を表示しません）。広告の表示と効果の測定のため、Google Mobile Ads SDK と User Messaging Platform（UMP）SDK が、端末から Google に次の情報を送ることがあります（Google の説明: https://developers.google.com/admob/ios/privacy/data-disclosure ）。

- 端末の広告識別子（IDFA。追跡を許可した場合）、アプリや開発者ごとの端末の識別子
- IP アドレスから推定するおおよその位置
- 表示された広告、広告のタップや視聴などの操作
- クラッシュの記録、起動時間などの性能のデータ、その他の診断のデータ

また、Google を含む第三者の広告配信事業者が、広告の表示や効果の測定のために端末識別子やローカルストレージなどの技術を使用・参照することがあります。

これらは Google のプライバシーポリシーに従って扱われます。

- Google のプライバシーポリシー: https://policies.google.com/privacy
- Google がパートナーのサイトやアプリから得た情報を使う方法: https://policies.google.com/technologies/partner-sites
- 広告のカスタマイズの設定: https://myadcenter.google.com/

「広告を外す」の買い切りを購入した場合、本アプリは広告の SDK を起動しないため、上の情報は送信されません。

### 5. 同意（UMP）と追跡の許可（ATT）

- 欧州経済領域（EEA）・英国・スイスなど法律で同意が必要な地域では、無料版の広告を表示する前に Google の User Messaging Platform（UMP）による同意画面を表示します。同意の内容に応じて、Google が使う情報や広告の表示が変わります。対象地域では、本アプリの「設定」→「広告」→「広告のプライバシー設定」からいつでも同意を変更・撤回できます。
- 続いて、広告の表示が許可されている場合に、iOS の「App Tracking Transparency（ATT）」で広告識別子の利用の許可をおたずねします。許可しなくても、本アプリのすべての機能が使えます（広告はあなたに合わせないものになります）。許可はあとから iPhone の「設定」→「プライバシーとセキュリティ」→「トラッキング」で変えられます。

### 6. アプリ内課金

広告を外す買い切り（非消耗型）の購入と復元は、Apple の App Store で処理されます。支払いの情報は Apple が処理し、開発者は受け取りません。本アプリは購入済みかどうかを端末の中で確認するだけです。

- Apple のプライバシーポリシー: https://www.apple.com/legal/privacy/

### 7. データの削除

本アプリのデータは利用者の iPhone の中だけに保存されています（iCloud 同期や開発者サーバーへのバックアップはありません）。

- 履歴の各曲は、一覧で左にスワイプして削除できます。
- 「設定」→「履歴を消去」から履歴と前回の位置をまとめて消去できます。お気に入りや保存した範囲が残る曲は保持され、それ以外の取り込んだファイルのコピーは端末から削除されます。
- YouTube のログイン状態は、「設定」→「YouTube アカウント」→「ログアウト」から削除できます。
- 本アプリを削除すると、端末内に保存されていた履歴・保存した範囲・お気に入り・取り込んだ音声や動画・設定はすべて消去されます。
- 広告について Google が保持する情報は、上の Google のページから管理できます。

### 8. お子さまについて

本アプリは 13 歳未満（またはお住まいの地域で定められた最低年齢未満）のお子さまを対象にしていません。開発者は、お子さまを含め、利用者の個人情報を収集しません。

### 9. 外部への送信について

本アプリから外部に送られる情報は、次の 4 つに限られます。開発者のサーバーへの送信はありません。

- 無料版での Google LLC への送信（上の 4。目的: 広告の表示・効果の測定・不正の防止・不具合の調査）
- 利用者が YouTube・YouTube Music の動画を開く、YouTube Music のページで曲を探す、またはログインするときの Google / YouTube への通信（上の 3）
- 利用者が Apple Music のライブラリから曲を選ぶときの Apple のサービスへの通信（上の 3）
- 新しいバージョンの有無を確かめるための GitHub, Inc.（GitHub Pages）への通信（バージョン 1.0.1 以降）。公開されている設定ファイルを読み込むだけで、本アプリから利用者の情報は送りません。通信に伴い、IP アドレスなどが GitHub に記録される場合があります

### 10. このポリシーの変更

内容を変えるときは、このページを更新し、施行日・改定日を書き換えます。大きな変更は本アプリの更新内容でもお知らせします。

### 11. お問い合わせ

開発者: Frac-tart
メール: <fractal.tart@gmail.com>

---

## English

Effective date: December 21, 2026 (revised December 28, 2026)

This policy explains how Frac-tart ("the developer") of the iPhone app "Lilt" ("the app") handles information in the app.

### 1. Information kept on your device

The app has no user accounts and the developer operates no servers.

- Your practice history, saved A–B loops, favorites, and settings (stored with SwiftData and UserDefaults) are kept only on your iPhone.
- Audio and video files you import from the Files app or the Photos app (both audio and video are stored for imported videos), as well as cached track artwork, are stored only on your iPhone.
- Audio files from your Apple Music library are not copied into the app.
- The developer does not receive or collect your personal information or practice data.

### 2. Permissions

| Permission | Why | If you decline |
|---|---|---|
| Media & Apple Music | To choose and play tracks from your Apple Music library and show their titles and artwork | You cannot pick tracks from Apple Music, but YouTube, Files, and Photos remain usable |
| Allow Cross-Website Tracking (iPhone Settings) | To pass your signed-in YouTube session (including YouTube Premium) to the embedded YouTube player | Your sign-in does not reach the embedded player, so ads may play even with YouTube Premium |
| Tracking (App Tracking Transparency) | To show ads that are more relevant to you in the free version (see section 5) | All app features remain fully usable |

When you import audio or video from the Files app, or a video from the Photos app, the app uses the iOS picker. It does not ask for access to your entire photo library; only the items you choose are passed to the app.

### 3. Third-party services (Apple Music and YouTube)

- **Apple Music**: Tracks selected from your library play through Apple's system playback frameworks (MPMusicPlayerController / MusicKit). The app does not copy Apple Music audio files or bypass DRM. Fetching artwork or catalog information may connect to Apple's services, which are governed by Apple's Privacy Policy (https://www.apple.com/legal/privacy/).
- **YouTube and YouTube Music**: Links you enter play inside YouTube's official embedded player (IFrame Player API) in a WKWebView. The app does not download videos or extract audio from YouTube. Sign-in takes place on Google's own sign-in page; Lilt never receives your password or credentials, and your session is kept only in iOS's WebView data store. To display titles, channel names, and thumbnails, the app requests YouTube's official oEmbed endpoint and thumbnail images. In version 1.2.1 and later, tapping "YouTube Music" shows the official YouTube Music page (music.youtube.com) in a WebView inside the app. What you search for and do on that page is sent to Google; Lilt receives only the URL of the song you choose. These connections are governed by Google's Privacy Policy (https://policies.google.com/privacy) and the YouTube Terms of Service.

### 4. Ads (Google AdMob)

In the free version, the app shows at most one interstitial ad per launch from Google AdMob (a service of Google LLC), right before you open a new track that is not already in your history, favorites, or saved loops. Ads are never displayed over the YouTube embedded player. To display and measure ads, the Google Mobile Ads SDK and the User Messaging Platform (UMP) SDK may send the following information from your device to Google (Google's disclosure: https://developers.google.com/admob/ios/privacy/data-disclosure):

- The device's advertising identifier (IDFA, if you allow tracking) and app- or developer-scoped device identifiers
- Approximate location inferred from your IP address
- Ads shown to you and your interactions with them
- Crash logs, performance data such as launch time, and other diagnostic data

Third-party ad providers, including Google, may also use or read device identifiers, local storage, or similar technologies to serve and measure ads.

Google handles this information under its own policies:

- Google Privacy Policy: https://policies.google.com/privacy
- How Google uses information from sites or apps that use its services: https://policies.google.com/technologies/partner-sites
- Ad personalization settings: https://myadcenter.google.com/

If you purchase the one-time "Remove Ads" upgrade, the app does not initialize the ad SDKs and none of the above is sent.

### 5. Consent (UMP) and tracking permission (ATT)

- In regions where consent is required by law—such as the European Economic Area (EEA), the UK, and Switzerland—the app shows a consent form from Google's User Messaging Platform (UMP) before serving ads in the free version. What Google may use and how ads are served depend on your choices. In those regions, you can change or withdraw your consent anytime under Settings > Ads > Ad Privacy Settings.
- Next, if ad requests are permitted, iOS asks through App Tracking Transparency (ATT) whether the app may use your advertising identifier. All features work if you decline; ads will simply not be personalized. You can change this later in iPhone Settings > Privacy & Security > Tracking.

### 6. In-app purchase

Purchasing and restoring the one-time "Remove Ads" upgrade (non-consumable) are handled by Apple through the App Store. Apple processes payments; the developer does not receive your payment details. The app only checks your purchase status on the device.

- Apple Privacy Policy: https://www.apple.com/legal/privacy/

### 7. Deleting your data

Your data is stored only on your iPhone (there is no iCloud sync or developer server backup).

- You can remove individual tracks from History by swiping left.
- You can clear History and resume positions under Settings > Clear History. Tracks that are starred as favorites or have saved loops are kept; imported file copies for other tracks are deleted from your device.
- You can clear your YouTube sign-in session under Settings > YouTube Account > Sign Out.
- Deleting the app permanently removes all stored history, saved loops, favorites, imported audio and video copies, and settings from your device.
- Ad-related information held by Google can be managed via Google's pages above.

### 8. Children

The app is not directed at children under 13 (or the minimum age required in your region). The developer does not collect personal information from anyone, including children.

### 9. Information sent outside the app

The only information sent outside the app is:

- Ad data sent to Google LLC in the free version (section 4, for serving and measuring ads, preventing fraud, and diagnostics)
- Connections to Google / YouTube when you sign in to YouTube, search on the YouTube Music page, or open a YouTube / YouTube Music link (section 3)
- Connections to GitHub, Inc. (GitHub Pages) to check whether a new version is available (version 1.0.1 and later). The app only reads a public settings file and does not send your information; GitHub may log connection data such as your IP address
- Connections to Apple services when you use tracks from your Apple Music library (section 3)

Nothing is sent to developer servers.

### 10. Changes to this policy

If this policy changes, this page will be updated along with the effective date. Significant changes will also be noted in the app's release notes.

### 11. Contact

Developer: Frac-tart
Email: <fractal.tart@gmail.com>
