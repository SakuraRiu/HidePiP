# HidePiP

[English](#english) | [日本語](#日本語)

---

## English

**HidePiP** is a Windows app that hides a video's Picture-in-Picture (PiP) window while the mouse pointer is over it[cite: 3].

### Download
Get the latest installer from the [Releases](https://github.com/SakuraRiu/HidePiP/releases) page.

### Installation
The installer sets up both the HidePiP app and Chrome integration.
> **Note:** Chrome integration is only used to avoid a leftover PiP window issue (described below). If you don't mind this behavior, you can skip installing the extension.
> - **Without Chrome integration:** When you click the PiP window's close button or navigate away from the source page, an inactive PiP window may remain on screen. To close it, right-click the PiP window and select Close.

**If you choose to install the Chrome extension (recommended):**
1. When Setup finishes, open the [HidePiP Bridge page in the Chrome Web Store](https://chromewebstore.google.com/detail/fnfkndedoghppgapbfapfjbaafifleda) and select **Add to Chrome**[cite: 3].
2. Review and accept Chrome's site access permission prompt[cite: 3].
3. Restart Chrome, then launch HidePiP[cite: 3].

> **About Chrome site access:**
> The extension checks video elements on web pages to detect PiP state, so Chrome requests access to all sites[cite: 3]. It does not collect page text or video data and does not contact external services[cite: 3]. PiP end notifications are sent only to HidePiP on the same PC[cite: 3].

### Usage
1. Launch HidePiP.
2. Start PiP from the YouTube video player[cite: 3].
3. Left-click the HidePiP icon in the taskbar (or start capture from the right-click menu).
4. Once captured successfully, the HidePiP icon turns white and the hide-on-hover feature becomes active.

**Keep the HidePiP tray icon visible:**
Open the hidden icons menu (`^`) on the taskbar and drag the HidePiP icon onto the taskbar[cite: 3].

### Settings
Right-click the HidePiP tray icon to open the Settings window. You can pause the feature or register a hotkey to force-hide the PiP window.

### Troubleshooting
**Failed to capture the PiP window:**
HidePiP identifies the PiP window by its window title. While titles for many languages are pre-registered, some may be missing. Try the following steps:
1. Right-click the HidePiP tray icon and open **Settings**.
2. Click the **PiP title folder** button to open the folder.
3. Open the text file matching your display language and add the exact PiP window title currently shown.

If this does not resolve the issue, please report it via [Issues](https://github.com/SakuraRiu/HidePiP/issues) along with your PiP window title and Chrome display language.

### Support
If you find HidePiP useful, you can support the project on [Ko-fi](https://ko-fi.com/ee989591).

---

## 日本語

**HidePiP** は、動画のピクチャー イン ピクチャー（PiP）ウィンドウにマウスカーソルが重なった間、そのウィンドウを隠すWindowsアプリです。

### ダウンロード
最新のインストーラーは [Releases](https://github.com/SakuraRiu/HidePiP/releases) ページから取得できます。

### インストール
インストーラーで、アプリ本体とChrome拡張機能を一挙に導入できます。
> **※Chrome拡張機能について**
> Chrome拡張機能は、下記の不具合を回避するための連携に使われるだけなので、それを許容できる場合は導入しなくても大丈夫です。
> - **連携しない場合の不具合:** PiPウィンドウの閉じるボタンを押した時や、PiP元のページを移動した時に、機能停止状態のPiPウィンドウが残留します。閉じるには、PiPウィンドウの右クリックメニューから「閉じる」を選択する必要があります。

**Chrome拡張機能の導入も選択した場合：**
1. セットアップ完了後、[Chrome Web StoreのHidePiP Bridgeページ](https://chromewebstore.google.com/detail/fnfkndedoghppgapbfapfjbaafifleda)が開くので、「Chromeに追加」を選びます[cite: 3]。
2. Chromeが表示するサイトアクセス許可を確認して追加します。
3. Chromeを再起動し、HidePiPを起動します。

> **※Chromeのサイトアクセス許可について**
> PiP状態を検出するため、拡張機能はWebページ内の動画要素を確認します。ページ本文や動画データは取得せず、外部サービスへの通信もしません。PiP終了通知は同じPC上のHidePiPにのみ送信されます[cite: 3]。

### 使用方法
1. HidePiPを起動します。
2. YouTubeの動画プレーヤーからPiPを開始します。
3. タスクバーのHidePiPアイコンを左クリック（または右クリックメニューから捕捉開始）します。
4. 捕捉が成功するとHidePiPのアイコンが白く変わり、PiPウィンドウを隠す動作が機能します。

**タスクバー通知領域にHidePiPを常時表示する方法：**
タスクバーの「隠れているインジケーターを表示します」（`^` のアイコン）を開き、HidePiPをタスクバーへドラッグします。

### 設定
HidePiPアイコンの右クリックメニューから設定ウィンドウが開きます。機能の一時停止や、PiP非表示を強制させるキーの登録などができます。

### トラブルシューティング
**PiPウィンドウの捕捉に失敗する：**
捕捉にはPiPウィンドウ名が必要で、多くの言語での動作を想定して登録してありますが、網羅できていない可能性があります。下記の手順をお試しください。
1. HidePiPアイコンの右クリックメニューから設定を開きます。
2. 「PiP タイトルフォルダ」ボタンで、フォルダを開きます。
3. お使いの表示言語に該当するテキストファイルを開き、「実際に表示されているPiPウィンドウ名」を追加します。

※この方法で解決しない場合は、PiPウィンドウとChromeの表示言語を添えて [Issues](https://github.com/SakuraRiu/HidePiP/issues) よりご報告いただけると幸いです。

### 寄付（サポート）
開発の継続を支援していただける場合は、[Ko-fi](https://ko-fi.com/ee989591) よりご支援いただけます。
