---
title: "MealLens Privacy Policy"
permalink: /meallens/privacy/
---

# MealLens プライバシーポリシー / Privacy Policy

[日本語](#日本語) | [English](#english)

---

## 日本語

制定日: 2026年12月9日（最終改定: 2026年12月29日）

iPhone アプリ「MealLens」（以下「本アプリ」）の開発者である Frac-tart（以下「開発者」）は、本アプリでの利用者の情報の扱いを、次のとおり定めます。

### 1. 本アプリが端末の中だけで扱うもの

開発者はサーバーを持たず、アカウントの登録もありません。開発者は利用者の個人情報・食事記録・写真・健康データを収集しません。

- 食事の記録（日時、食事区分、料理名、量、栄養素、推定メモ）、アプリ内に保存した縮小済みの食事写真、プロフィール（性別、生年、身長、体重、活動レベル、目標、PFC 比率）、お気に入りの料理、AI チャットの履歴は、すべて利用者の iPhone の中だけに保存されます。
- 利用者が入力した AI サービスの API キーは、iPhone の Keychain（ロック解除中の同じ端末でのみ読み取り可能）にのみ保存され、開発者や広告事業者には送信されません。
- 写真に栄養成分表示が含まれるかの事前判定（Apple の Vision による文字認識）および、お気に入りの料理との照合は、すべて端末の中で行います。

### 2. 利用者が選んだ AI サービスへの直接送信（BYOK）

本アプリでは、利用者が自分で契約・設定した API キーを使い、利用者の iPhone から利用者が選んだ AI サービス（Anthropic、OpenAI、Google Gemini、または利用者が指定した OpenAI 互換 API）へ直接データを送信します。開発者のサーバーを経由することはありません。

送信する前には、送信先のサービス名・接続先 URL・モデル名と送信内容を明示した同意画面を表示します。同意は「設定」→「AI に送るデータ」→「送信の同意を取り消す」からいつでも取り消せます。

- **写真から栄養素を推定するとき**: 選んだ写真を長辺 1280 px 以内に縮小した JPEG 画像、栄養推定の指示、および利用者が任意に入力した補足テキストのみを送信します。過去の食事記録、プロフィール、お気に入りの一覧、Apple ヘルスケアのデータは送信しません。
- **AI チャットを使うとき（買い切りプラン）**: これまでの食事記録（日時、区分、料理名、量、栄養素。写真と推定メモは除く。古い記録は日や月の合計に要約）、プロフィール、目標、およびそのチャットのやり取りを質問のたびに送信します。また、利用者が「設定」→「AI に送るデータ」で明示的にオンにし、送信前に同意した場合に限り、Apple ヘルスケアから読み込んだ直近 180 日の 1 日ごとの体重・歩数・消費エネルギーを送信します（初期状態はオフです）。

送信先の AI サービスにおけるデータの保存・利用条件や API 利用料金は、利用者が選んだ各サービスの規約およびプライバシーポリシーに従います。

- Anthropic プライバシーポリシー: https://www.anthropic.com/privacy
- OpenAI プライバシーポリシー: https://openai.com/policies/privacy-policy/
- Google（Gemini API）プライバシーポリシー: https://policies.google.com/privacy

### 3. Apple ヘルスケア（HealthKit）データの扱い

本アプリは、利用者が「設定」→「ヘルスケアと同期」で許可した場合に限り、Apple のヘルスケア（HealthKit）と連携します。

- **ヘルスケアへの書き込み**: 保存した食事の摂取エネルギー、たんぱく質、脂質、炭水化物、食物繊維、ナトリウム（食塩相当量から換算）。記録の修正・削除も反映します。
- **ヘルスケアからの読み込み**: 体重、活動エネルギー、安静時消費エネルギー、歩数（今日の画面への表示、および利用者が明示的に許可した場合の AI チャットでの相談にのみ使用）。

**重要（ヘルスケアデータの制限）**:
- 本アプリは、ヘルスケア（HealthKit）から取得したデータおよび食事の健康記録を、**広告、マーケティング、データマイニングの目的で一切使用しません**。
- ヘルスケアのデータを広告配信事業者（Google AdMob を含む）やデータブローカーに共有・提供することは一切ありません。
- AI チャットでのヘルスケアデータ共有は初期状態でオフであり、利用者が明示的にオンにして同意した場合に限り、食生活の相談という目的のみで利用者が選んだ AI サービスへ直接送信されます。

### 4. 使う許可（アクセス権）

| 許可 | 使う目的 | 許可しない場合 |
|---|---|---|
| カメラ | 食事や栄養成分表示を撮影して栄養素を推定する | カメラ撮影が使えません（写真ライブラリ・手入力は使えます） |
| ヘルスケア（読み書き） | 食事の栄養素をヘルスケアへ記録し、歩数・消費エネルギー・体重を表示する | ヘルスケアとの同期だけが使えません |
| ローカルネットワーク | 利用者が OpenAI 互換の接続先としてローカル AI サーバーを指定した場合に接続する | ローカル AI サーバーへの接続だけが使えません |
| 追跡（App Tracking Transparency）※導入時 | 広告の表示・効果測定（下の 5） | 広告はパーソナライズされません。アプリの機能はすべて使えます |

写真ライブラリから写真を選ぶときは iOS の選択画面（PhotosPicker）を使うため、写真ライブラリ全体を読む許可は求めません。選んだ写真だけが本アプリに渡ります。

### 5. 広告（Google AdMob）と同意（UMP・ATT）

無料版では、写真から AI で栄養素を推定しているあいだに、Google LLC の広告サービス「Google AdMob」の全画面広告を表示します（手入力、お気に入りからの追加、編集、再推定では表示しません）。

広告の表示と効果の測定のため、Google Mobile Ads SDK および User Messaging Platform（UMP）SDK が、端末から Google に次の情報を送ることがあります（Google の説明: https://developers.google.com/admob/ios/privacy/data-disclosure ）。

- 端末の広告識別子（IDFA。追跡を許可した場合）、アプリや開発者ごとの端末識別子
- IP アドレスから推定するおおよその位置
- 表示された広告、広告のタップや視聴などの操作
- クラッシュの記録、起動時間などの性能データ、その他の診断データ

本アプリが食事写真、食事記録、プロフィール、ヘルスケアのデータを Google AdMob に渡すことはありません。

また、Google を含む第三者の広告配信事業者が、広告の表示や効果の測定のために端末識別子やローカルストレージなどの技術を使用・参照することがあります。これらは Google のポリシーに従って扱われます。

- Google のプライバシーポリシー: https://policies.google.com/privacy
- Google がパートナーのサイトやアプリから得た情報を使う方法: https://policies.google.com/technologies/partner-sites
- 広告のカスタマイズの設定: https://myadcenter.google.com/

欧州経済領域（EEA）・英国・スイスなど法令で同意が必要な地域では、Google の User Messaging Platform（UMP）による同意画面を表示し、対象地域ではアプリ内の設定からいつでも同意を変更・撤回できます。また、iOS の App Tracking Transparency（ATT）で追跡の許可をおたずねする場合は、許可しなくてもすべての機能が使え、iPhone の「設定」→「プライバシーとセキュリティ」→「トラッキング」からいつでも変更できます。

買い切りプランを購入した場合、本アプリは広告 SDK を起動しないため、上の送信は行われません。

### 6. アプリ内課金

買い切りプランの購入と復元は、Apple の App Store で行われます。支払いの情報は Apple が扱い、開発者は受け取りません。本アプリは購入済みかどうかを端末の中で確かめるだけです。Apple のプライバシーポリシー: https://www.apple.com/legal/privacy/

### 7. データの削除

本アプリのデータは端末の中にだけあります。

- 個別の食事記録は「今日」から開いて「食事を削除」で削除できます（保存された食事写真も削除されます）。
- お気に入りの料理は「設定」→「お気に入り」、チャット履歴は「チャット」一覧のスワイプから削除できます。
- 送信の同意は「設定」→「AI に送るデータ」→「送信の同意を取り消す」で取り消せます。
- API キーは「設定」→「AI の接続」で空にして接続・保存することで削除できます（iOS の仕様上、アプリ削除後も Keychain に残る場合があるため、必要に応じて削除前に消去してください）。
- 本アプリを削除すると、端末内に保存された食事記録・写真・プロフィール・お気に入り・チャット履歴はすべて消えます。
- Apple ヘルスケアに書き込み済みのデータは、本アプリの同期をオフにした後もヘルスケアに残ります。削除する場合は「ヘルスケア」アプリから削除してください。
- 広告に関する Google 側の情報は、上の Google のページから管理できます。

### 8. 医療行為ではないこと・推定値に関する注意

本アプリは医療機器ではなく、医学的な助言、診断、治療を提供するものではありません。AI による栄養推定やチャット回答、および食品データに基づく標準値はいずれも一般的な目安です。病気、けが、服薬、妊娠、アレルギー等に関する判断は、医師や管理栄養士などの専門家にご相談ください。

### 9. お子さまについて

本アプリは 13 歳未満（またはお住まいの地域で定められた最低年齢未満）のお子さまを対象にしていません。開発者は、お子さまを含め、利用者の個人情報を集めません。

### 10. 外部への送信についてのまとめ

本アプリから端末の外に送られる情報は、次の 4 つだけです。

1. 利用者が設定・同意した AI サービスへの直接送信（送信先: 利用者が選んだ AI 会社またはサーバー、目的: 食事写真の栄養推定・AI チャットによる食生活の相談）
2. 無料版における広告 SDK から Google LLC への送信（送信先: Google LLC、目的: 広告の表示・効果測定・不正防止・不具合調査。健康データは含まない）
3. 購入と復元のための Apple の App Store との通信（上の 6）
4. 新しいバージョンの有無を確かめるため、GitHub, Inc.（GitHub Pages）から公開の設定ファイルを読み込みます。本アプリから利用者の情報は送りませんが、通信に伴い、IP アドレスなどが GitHub に記録される場合があります

### 11. このポリシーの変更

内容を変えるときは、このページを更新し、制定日・改定日を書き換えます。大きな変更は本アプリの更新内容でもお知らせします。

### 12. お問い合わせと、情報の開示などの請求

- **お問い合わせで受け取る情報**: メールアドレスと内容は、回答と不具合の調査だけに使います。メールは Google LLC の Gmail で受け取ります。法令に基づく場合を除き、本人の同意なく第三者に提供しません。
- **開示などの請求**: 開発者が持つご自身の情報について、利用目的の通知、開示、訂正、利用の停止、削除を請求できます。下のメールにご連絡ください。ご本人であることを確かめ、法令に従って対応します。
- **安全管理**: 開発者は自分のサーバーを持たず、アプリの中の情報を預かりません。API キーは、iPhone のキーチェーンに保存します。
- **住所と氏名**: 開発者の住所と氏名は、請求があれば遅滞なくお知らせします。

開発者: Frac-tart（日本の個人事業）

メール: <fractal.tart@gmail.com>

---

## English

Effective date: December 9, 2026 (last revised December 29, 2026)

This policy explains how Frac-tart ("the developer"), the developer of the iPhone app "MealLens" ("the app") handles information in the app.

### 1. What stays on your device

The developer runs no server and there is no user account. The developer does not collect your personal information, meal logs, photos, or health data.

- Your meal records (date, time, meal type, dish names, portions, nutrients, estimation notes), resized meal photos saved in the app, profile (sex for calculation, birth year, height, weight, activity level, goal, PFC ratios), Favorites, and AI Chat history are stored only on your iPhone.
- Your AI API keys are stored only in the iOS Keychain (accessible only on the same unlocked device) and are never sent to the developer or ad providers.
- Detecting whether a photo contains a nutrition facts label (using Apple's on-device Vision text recognition) and matching dishes against your Favorites run entirely on your device.

### 2. Direct transmission to your chosen AI provider (BYOK)

MealLens uses your own API key (Bring Your Own Key) to send requests directly from your iPhone to the AI provider you choose (Anthropic, OpenAI, Google Gemini, or an OpenAI-compatible server you specify). Requests never pass through a developer server.

Before sending, the app displays a consent screen showing the provider, destination URL, model, and exact data to be sent. You can revoke consent at any time in Settings > AI Data Sharing > Revoke Consent.

- **Photo estimation**: Sends only the selected photo resized to a JPEG (max 1280 px on the long edge), estimation instructions, and any optional note you enter. Past meal logs, profile, Favorites list, and Apple Health data are never sent.
- **AI Chat (one-time purchase feature)**: Sends your meal log history (dates, meal types, dish names, amounts, and nutrients; photos and estimation notes are excluded, and older entries are summarized by day or month), your profile, goals, and the chat conversation on each question. Only if you explicitly turn on the option in Settings > AI Data Sharing and consent before sending, the app also sends daily Apple Health summaries (weight, steps, active and resting energy) for the past 180 days (OFF by default).

Data handling, retention, and API usage fees at the destination AI provider are governed by the terms and privacy policy of the provider you choose:

- Anthropic Privacy Policy: https://www.anthropic.com/privacy
- OpenAI Privacy Policy: https://openai.com/policies/privacy-policy/
- Google (Gemini API) Privacy Policy: https://policies.google.com/privacy

### 3. Apple Health (HealthKit) data

The app accesses Apple Health (HealthKit) only when you enable sync in Settings > Sync with Health.

- **Written to Apple Health**: Dietary energy, protein, total fat, carbohydrates, fiber, and sodium (converted from salt equivalent) for saved meals. Edits and deletions are synced.
- **Read from Apple Health**: Body mass (weight), active energy burned, basal energy burned, and step count, used to display daily summaries on your device and—only if you explicitly opt in—to provide context in AI Chat.

**Important HealthKit commitments**:
- Health data read from or written to HealthKit, as well as your meal records, is **never used for advertising, marketing, or data mining**.
- Health data is **never shared with Google AdMob, ad networks, or data brokers**.
- Sharing HealthKit summaries in AI Chat is OFF by default and, when explicitly enabled and consented to, is sent directly to your chosen AI provider solely to assist with your dietary questions.

### 4. Permissions

| Permission | Why | If you decline |
|---|---|---|
| Camera | To photograph meals and nutrition labels for estimation | Camera capture is unavailable (Photo Library and manual entry still work) |
| Apple Health (Read & Write) | To record meal nutrients in Apple Health and display steps, energy burned, and weight | Only Health sync is unavailable |
| Local Network | To connect to a local OpenAI-compatible AI server if you configure one | Only local AI server connections are unavailable |
| Tracking (App Tracking Transparency, when enabled) | To serve and measure ads (see section 5) | Ads are not personalized; all app features still work |

When choosing photos from your library, the app uses the iOS PhotosPicker, so it does not ask for access to your entire photo library. Only the photo you pick is passed to the app.

### 5. Ads (Google AdMob) and consent (UMP & ATT)

In the free version, the app shows a full-screen ad from Google AdMob (a service of Google LLC) while AI is estimating a photo (no ads are shown for manual entry, Favorites, editing, or re-estimation).

To display and measure ads, the Google Mobile Ads SDK and User Messaging Platform (UMP) SDK may send the following from your device to Google (Google's disclosure: https://developers.google.com/admob/ios/privacy/data-disclosure):

- Advertising identifier (IDFA, if tracking is allowed) and app- or developer-scoped device identifiers
- Approximate location derived from your IP address
- Ads shown and interactions with them
- Crash logs, performance data such as launch time, and other diagnostic data

The app never passes meal photos, meal logs, profile information, or Apple Health data to Google AdMob.

Third-party ad providers, including Google, may also use or read device identifiers, local storage, or similar technologies to serve and measure ads under their own policies:

- Google Privacy Policy: https://policies.google.com/privacy
- How Google uses information from sites or apps that use its services: https://policies.google.com/technologies/partner-sites
- Ad personalization settings: https://myadcenter.google.com/

In regions where consent is required by law—such as the European Economic Area (EEA), the UK, and Switzerland—Google's User Messaging Platform (UMP) consent form is shown, and you can update or withdraw consent at any time in the app settings. Where iOS App Tracking Transparency (ATT) is requested, all features work even if you decline, and you can change your choice anytime in iPhone Settings > Privacy & Security > Tracking.

If you purchase the one-time plan, the app does not initialize the ad SDKs, so none of the above data is sent.

### 6. In-app purchase

Purchasing and restoring the one-time plan are handled by Apple through the App Store. Apple processes payment details; the developer does not receive them. The app only checks purchase status on your device. Apple Privacy Policy: https://www.apple.com/legal/privacy/

### 7. Deleting your data

All app data resides on your device:

- Delete individual meals from the Today screen ("Delete Meal"); associated saved meal photos are also removed.
- Delete Favorites in Settings > Favorites, and swipe to delete chat threads in the Chat tab.
- Revoke AI transmission consent in Settings > AI Data Sharing > Revoke Consent.
- Clear saved API keys in Settings > AI Connection before uninstalling if you want them removed from the iOS Keychain.
- Deleting the app removes all meal logs, photos, profile data, Favorites, and chat history stored on your device.
- Nutrition data already written to Apple Health remains in Apple Health if you turn off sync; you can delete it in the Apple Health app.
- Ad-related data held by Google can be managed through Google's links above.

### 8. Not medical advice / estimates only

MealLens is not a medical device and does not provide medical advice, diagnosis, or treatment. All AI estimations, chat responses, and food-table calculations are general estimates only. Consult a physician or registered dietitian regarding medical conditions, injuries, medications, pregnancy, or allergies.

### 9. Children

The app is not directed at children under 13 (or the minimum age required in your region). The developer does not collect personal information from anyone, including children.

### 10. Summary of external transmissions

Information leaves your device in only four ways:

1. Direct transmission to the AI provider or server you configure and consent to (purpose: meal photo estimation and AI nutrition chat).
2. In the free version only, data sent by the Google Mobile Ads / UMP SDKs to Google LLC (purpose: serving and measuring ads, fraud prevention, and diagnostics; never includes health or meal data).
3. Communication with Apple's App Store to purchase and restore (section 6).
4. To check for a new version, the app downloads a public settings file from GitHub, Inc. (GitHub Pages). The app sends no information about you, but GitHub may log your IP address and similar connection data.

### 11. Changes to this policy

If this policy changes, this page and the date above will be updated. Significant changes will also be noted in the app's release notes.

### 12. Contact and your requests

- **Information you send us**: We use your email address and message only to reply and to investigate problems. Email is received through Gmail, a service of Google LLC. We do not give it to third parties without your consent, except where the law requires it.
- **Your requests**: You can ask us to tell you why we use the information we hold about you, or to disclose, correct, stop using, or delete it. Write to the address below. We will confirm your identity and respond as the law requires.
- **Security**: The developer has no server of its own and does not hold the information in the app. API keys are stored in the iPhone keychain.
- **Address and name**: The developer's address and name are provided without delay on request.

Developer: Frac-tart (sole proprietor, Japan)

Email: <fractal.tart@gmail.com>
