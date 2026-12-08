---
title: "VRMocap Support"
permalink: /vrmocap/support/
---

# VRMocap サポート / Support

[日本語](#日本語) | [English](#english)

---

## 日本語

VRMocap は、動画に映っている人の動きを、iPhone の中で VRM アバターに写すアプリです。

### よくある質問

**動画はどうやって読み込みますか？**
トップの「動画を追加」から「写真」か「ファイル」を選びます。「ファイル」では iCloud Drive や、ファイル アプリに追加した Google ドライブなども選べます。ほかのアプリの共有シートで「VRMocap にコピー」を選んでも読み込めます。読み込んだら動画を開いて「読み取る」を押してください。

**どんな動画がうまく読み取れますか？**
1 人の全身がはっきり映っていて、明るく、手が隠れていない動画がおすすめです。H.264 か HEVC の動画に対応しています。長い動画は読み取りに数分かかります。途中でやめても、次は続きから読みます。

**自分の VRM は使えますか？**
はい。VRM 0.x と VRM 1.0 の両方に対応しています。トップの「VRM を読み込む」から、ファイル アプリにある .vrm ファイルを選んでください。最初から入っているモデル（Fractal、Seed-san、VRoid プロジェクトのサンプル 4 体）も使えます。モデルの利用条件は、そのモデルの作者が決めたものに従ってください。

**無料版の制限は？**
無料版では、読み取った動画を再生する前に広告が表示されます。ライブラリに置ける動画は 3 本、読み込める VRM は 2 体までです（最初から入っているモデルは数えません）。非表示にした動画も本数に数えます。広告なし版（買い切り）にすると、広告と本数の制限がなくなります。

**購入を復元するには？**
「設定」→「広告を消す」の画面で「購入を復元」を押してください。購入したときと同じ Apple アカウントでサインインしている必要があります。機種変更や再インストールのあとに使います。

**書き出した動画はどこにありますか？**
写真ライブラリに保存されます（保存を許可した場合）。ファイル アプリの「この iPhone 内」→「VRMocap」→「exports」にもあります。再生画面の右上の共有ボタン →「書き出したファイル」からも共有できます。

**データを消すには？**
ライブラリで動画を長押しして「削除」を選ぶと、動画と読み取った動きが消えます。アプリを削除すると、アプリの中のデータはすべて消えます。写真ライブラリに保存したものは「写真」アプリで削除してください。データは端末の中だけにあり、開発者のサーバーには何もありません。

**AR が出てきません**
AR は ARKit の床の検出に対応した機種だけで使えます。対応していない機種ではボタンが表示されません。

**カメラやマイクが使えません**
iPhone の「設定」→「VRMocap」で、カメラ・マイクを許可してください。

**動画や映像はどこかに送られますか？**
いいえ。読み取りも書き出しもすべて iPhone の中で行います。無料版の広告については、[プライバシーポリシー](https://frac-tart.github.io/vrmocap/privacy/)をご覧ください。

### 動作環境

iOS 26.0 以降の iPhone。

### お問い合わせ

不具合やご意見は、次のアドレスまでお送りください。iPhone の機種、iOS のバージョン、起きたことを書いていただけると助かります。

メール: <fractal.tart@gmail.com>

---

## English

VRMocap turns the motion of a person in a video into motion for a VRM avatar, right on your iPhone.

### FAQ

**How do I import a video?**
On the home screen, tap "Add Video" and choose "Photos" or "Files". "Files" also shows iCloud Drive and other locations added to the Files app, such as Google Drive. You can also choose "Copy to VRMocap" from another app's share sheet. Then open the video and tap "Analyze".

**What kind of video works best?**
A bright video where one person's whole body is clearly visible and the hands are not hidden. H.264 and HEVC videos are supported. Long videos can take several minutes to analyze. If you stop halfway, the next run resumes where it left off.

**Can I use my own VRM?**
Yes. Both VRM 0.x and VRM 1.0 are supported. Tap "Import VRM" on the home screen and choose a .vrm file in the Files app. The included models (Fractal, Seed-san and four VRoid Project samples) are always available. Please follow the terms of use set by each model's creator.

**What are the limits of the free version?**
The free version shows an ad before an analyzed video plays. The library holds up to 3 videos, and you can import up to 2 VRMs (included models do not count). Hidden videos count toward the limit. The ad-free version, a one-time purchase, removes the ads and the limits.

**How do I restore my purchase?**
Go to Settings > Remove Ads and tap "Restore Purchases". Make sure you are signed in with the same Apple Account you used to buy it. Use this after switching devices or reinstalling.

**Where are my exported videos?**
They are saved to your photo library (if you allow it). They are also in the Files app under On My iPhone > VRMocap > exports. You can share them again from the share button at the top right of the player > "Exported Files".

**How do I delete my data?**
In the Library, long-press a video and choose "Delete" to remove the video and its motion data. Deleting the app removes all of its data. Items saved to your photo library can be deleted in the Photos app. Your data exists only on your device; nothing is stored on the developer's servers.

**I don't see the AR button.**
AR is available only on devices that support ARKit floor detection. On other devices the button is not shown.

**The camera or microphone doesn't work.**
Allow camera and microphone access in the iPhone Settings app > VRMocap.

**Are my videos sent anywhere?**
No. Analysis and export happen entirely on your iPhone. For the ads in the free version, see the [Privacy Policy](https://frac-tart.github.io/vrmocap/privacy/).

### Requirements

iPhone with iOS 26.0 or later.

### Contact

For bug reports and feedback, please email us. It helps to include your iPhone model, iOS version and what happened.

Email: <fractal.tart@gmail.com>
