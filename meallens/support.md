---
title: "MealLens Support"
permalink: /meallens/support/
---

# MealLens サポート / Support

[日本語](#日本語) | [English](#english)

---

## 日本語

MealLens は、ご自身の AI API キーを使って食事の写真や栄養成分表示からカロリー・栄養素を推定し、日々の食事を記録できる iPhone アプリです。

### よくある質問

**AI の API キーは必ず必要ですか？**
写真からの AI 推定と AI チャットを使うときに必要です（BYOK：ご自身で用意する方式）。手入力やお気に入りからの食事記録、標準的な栄養値の入力、履歴グラフ、Apple ヘルスケア連携は API キーなしでも使えます。

**対応している AI サービスと設定方法は？**
Anthropic、OpenAI、Google Gemini、および OpenAI 互換 API（OpenRouter やローカル LLM など）に対応しています。
「設定」→「AI の接続」で会社を選び、API キーを入力して「接続テスト」を押すと、使えるモデルの一覧が表示されます。「料理の写真」「成分表示の写真」「チャット」それぞれにモデルを選べます（OpenAI 互換で一覧を返さないサーバーはモデル名を直接入力できます）。API キーはこの iPhone の Keychain にのみ保存され、開発者には送られません。AI の利用料は各 AI 会社との契約に従って別途かかります。

**栄養成分表示の写真も読み取れますか？**
はい。写真を送る前に iPhone の中で文字認識（Vision）を行い、栄養成分表示が写っているかを自動で見分けます。成分表示と料理で別のモデルを設定することもでき、確認画面から 1 タップで「料理として推定し直す」「成分表示として読み直す」の切り替えもできます。

**推定された量や栄養素が実際と違うときは？**
確認画面で次のような修正ができます。
- 1 品の重さ（g）を直すと、「ほかの料理も同じ比率で調整」がオンのとき、ほかの料理も自動で同じ比率に変わります。数（枚・個・杯・人前など）の修正はその料理だけに効きます。
- 「AI に補足する」に「ご飯は 250g」「半分残した」などと書いて推定し直せます（写真 1 枚につき広告は増えません）。
- 「栄養素を編集」から個別の数値を自由に修正できます。よく食べる料理は☆マークでお気に入り登録しておくと、次回から端末内で自動照合して登録した値を使えます。

**カロリーや栄養素は正確ですか？医療目的で使えますか？**
いいえ。AI による推定値、食品データに基づく標準値、AI チャットの回答はいずれも一般的な目安であり、正確さを保証するものではありません。本アプリは医療機器ではなく、医学的な助言・診断・治療を行うものではありません。病気・けが・服薬中・妊娠中・アレルギー等がある方は、医師や管理栄養士にご相談ください。
※ 0 kcal 時の補正や「標準的な値を入れる」には、文部科学省「日本食品標準成分表（八訂）増補2023年」を加工したデータを使用しています（出典は「設定」→「このアプリについて」に記載）。

**無料版と買い切りプランの違いは？**
無料版では、写真から AI で推定しているあいだに全画面広告が表示されます（手入力・お気に入り追加・編集・再推定では表示されません）。買い切りプラン（1 回だけの購入）を購入すると、広告が表示されなくなり、これまでの食事記録や目標をもとに食生活を相談できる「AI チャット」タブが使えます。AI サービスの利用料は別途かかります。

**購入を復元するには？**
「設定」→「プラン」（または「チャット」タブの案内画面）で「購入を復元」を押してください。購入時と同じ Apple アカウントでサインインしている必要があります。機種変更や再インストールのあとに使います。

**Apple ヘルスケアと連携するには？「今日」画面の体重が「••••」になっています**
「設定」→「ヘルスケアと同期」をオンにして権限を許可すると、保存した食事の栄養素をヘルスケアへ書き込み、歩数・活動／安静時の消費エネルギー・体重を読み込みます。「今日」画面の体重は周囲から見えないよう通常は「••••」で隠されており、指で押しているあいだだけ表示されます（VoiceOver では操作メニューから表示／非表示を切り替えられます）。なお、ヘルスケアのデータは広告に一切使用しません。

**写真や記録はどこかに送られますか？**
開発者のサーバーは無く、食事記録や写真は端末の中に保存されます。写真推定や AI チャットを使うときだけ、事前の同意画面で確認したうえで、端末から利用者が選んだ AI サービスへ直接送信されます。お気に入り一覧は送信しません。無料版の広告については、[プライバシーポリシー](https://frac-tart.github.io/meallens/privacy/)をご覧ください。

**接続テストや推定でエラー（HTTP 401 / 403 / 429 など）が出ます**
- HTTP 401 / 403: API キーの入力ミスや権限不足の可能性があります。各 AI 会社の管理画面でキーと有効状態を確認してください。
- HTTP 429: 利用枠（クレジット残高・レート制限）を超えている可能性があります。少し待つか、契約先の利用枠・課金設定を確認してください。
- 応答に時間がかかるモデルでは最大 180 秒待ちます。タイムアウトする場合は別の軽量なモデルをお試しください。

**データを消すには？**
食事は「今日」画面から開いて「食事を削除」、お気に入りは「設定」→「お気に入り」、チャットは「チャット」一覧をスワイプして削除できます。送信の同意は「設定」→「AI に送るデータ」→「送信の同意を取り消す」で取り消せます。アプリを削除すると端末内の記録と写真はすべて消えます（ヘルスケアに書き込み済みのデータは「ヘルスケア」アプリから削除してください）。

**カメラが使えません**
iPhone の「設定」→「MealLens」でカメラへのアクセスを許可してください。

### 動作環境

iOS 26.0 以降の iPhone。

### お問い合わせ

不具合やご意見は、次のアドレスまでお送りください。iPhone の機種、iOS のバージョン、起きたことを書いていただけると助かります。

メール: <fractal.tart@gmail.com>

---

## English

MealLens is an iPhone app that uses your own AI API key to estimate calories and nutrients from meal photos and nutrition labels, helping you log your daily meals.

### FAQ

**Do I need an AI API key?**
You need an API key for AI photo estimation and AI Chat (BYOK: Bring Your Own Key). Manual meal entry, Favorites, standard nutrition value fill, history charts, and Apple Health sync all work without an API key.

**Which AI providers are supported, and how do I set one up?**
Anthropic, OpenAI, Google Gemini, and OpenAI-compatible endpoints (such as OpenRouter or local LLMs) are supported.
Go to Settings > AI Connection, choose a provider, enter your API key, and tap Test Connection to fetch available models. You can choose separate models for Dish Photos, Nutrition Labels, and Chat (for compatible servers that do not return a model list, you can enter the model name manually). API keys are stored only in your iPhone's Keychain and are never sent to the developer. AI API usage fees are billed separately by your chosen provider.

**Can MealLens read printed nutrition facts labels?**
Yes. Before sending a photo, on-device Vision text recognition automatically checks whether a nutrition facts label is present. You can configure a separate model for labels, and switch between dish estimation and label reading with one tap on the review screen.

**What if the estimated amount or nutrients are off?**
On the review screen you can:
- Edit the weight (g) of one dish to proportionally adjust the other dishes when proportional adjustment is enabled (changing counts such as slices or bowls adjusts only that dish).
- Add a note under "Add a hint for AI" (such as "250 g of rice" or "ate half") and re-estimate (re-estimation does not show an extra ad).
- Edit individual nutrients manually, or star frequent items as Favorites so they match automatically on your device next time.

**Are the calorie and nutrient values medically accurate?**
No. AI estimations, food-table reference values, and AI Chat responses are general estimates only. MealLens is not a medical device and does not provide medical advice, diagnosis, or treatment. Consult a physician or registered dietitian regarding medical conditions, injuries, medications, pregnancy, or allergies.
Standard value fills use data adapted from Japan's Standard Tables of Food Composition (8th Revised Edition, 2023 Supplement, MEXT), credited in Settings > About.

**What is the difference between the free version and the one-time purchase?**
The free version displays a full-screen ad while AI is estimating a photo (no ads for manual entry, Favorites, editing, or re-estimation). The one-time purchase removes ads permanently and unlocks the AI Chat tab to discuss your meal logs and goals. AI API usage fees are billed separately by your chosen provider.

**How do I restore my purchase?**
Go to Settings > Plan (or the Chat paywall screen) and tap Restore Purchases. Make sure you are signed in with the same Apple Account used for the purchase.

**How do I sync with Apple Health? Why is weight shown as "••••"?**
Enable Sync with Health in Settings and grant permissions to write saved meal nutrients to Apple Health and read steps, active/resting energy, and weight. For privacy, weight on the Today screen is hidden as "••••" and shown only while you press and hold it (or toggled via VoiceOver actions). Health data is never used for advertising.

**Are my photos or meal logs sent anywhere?**
There is no developer server; meal logs and photos are stored on your iPhone. Only when you use AI photo estimation or AI Chat—after confirming on the consent screen—is data sent directly from your device to your chosen AI provider. Your Favorites list is never sent. For ads in the free version, see the [Privacy Policy](https://frac-tart.github.io/meallens/privacy/).

**I get an HTTP 401, 403, or 429 error during connection test or estimation.**
- HTTP 401 / 403: Check that your API key is entered correctly and active in your AI provider's dashboard.
- HTTP 429: You may have hit a rate limit or credit limit. Wait a moment or check your billing/quota settings with your provider.
- Photo requests wait up to 180 seconds; if a model times out, try a faster model.

**How do I delete my data?**
Open a meal from Today and tap Delete Meal, remove Favorites in Settings > Favorites, or swipe to delete threads in Chat. You can revoke AI consent in Settings > AI Data Sharing. Deleting the app removes all meal logs and photos on your device (data already written to Apple Health can be deleted in the Apple Health app).

**The camera does not work.**
Allow camera access in iPhone Settings > MealLens.

### Requirements

iPhone with iOS 26.0 or later.

### Contact

For bug reports and feedback, please email us. Including your iPhone model, iOS version, and what happened is very helpful.

Email: <fractal.tart@gmail.com>
