# Changelog

## v2.36.0-r1

Google Antigravity（デスクトップ版）の画面UIおよびAI応答を包括的に日本語化するパッチツールです。

> **【注意】** 本ツールは Google 公式のツールではなく、非公式の有志製パッチ（Unofficial Patch）です。

- **対応バージョン**: **Google Antigravity v2.36.0 まで動作確認・対応済み**
- **配布形態**: ZIPアーカイブ配布（ソース非公開・スタンドアロン実行形式）

---

**■ 今回の更新内容 (v2.36.0-r1)**
- **v2.36.0「設定」画面における表記変更（Sentence case 化）への全面対応**:
  - **「外観」タブ**: 「Conversation steps」→「会話の実行ステップ」、「Conversation width」→「会話パネルの幅」、「Markdown artifact width」→「Markdown アーティファクトの幅」、「Context and quota indicator」→「コンテキスト・利用枠インジケーター」、「Terminal placement」→「ターミナルの配置」、「Custom context menus」→「カスタムコンテキストメニュー」、「Screen reader mode」→「スクリーンリーダーモード」、「Reset to preset」→「プリセットに戻す」、コントラスト比警告等を日本語化
  - **「アプリケーション」タブ**: サブタイトル「Antigravity アプリの設定を管理します。」、「Prevent sleep」→「スリープ防止」、「Keep in menu bar」→「メニューバーに常駐」、「Automatic check for updates」→「更新プログラムを自動的に確認」、「Notification settings」→「通知設定」、およびリモートコントロール（「Device name」→「デバイス名」、QRコード案内・リンクコピー等）を日本語化
  - **「ブラウザ」タブ**: 「Browsing data」→「閲覧データ」、「Enable browser agent」→「ブラウザエージェントを有効化」、「Browser JavaScript execution policy」→「ブラウザ JavaScript 実行ポリシー」、「Browser actuation rules」→「ブラウザ操作ルール」、サイト別 Cookie ダイアログ説明文・件数表示等を日本語化
  - **「アカウント」タブ**: 「Enable telemetry」→「テレメトリを有効化」、「Marketing emails」→「マーケティングメール」、「Your plan: …」→「ご利用のプラン: …」、「Google One referral」→「Google One 紹介プログラム」、「Invite a Friend」→「友だちを招待」、「Delete all Remote Agents data」→「リモートエージェントのデータをすべて削除」（確認ダイアログ含む）、ライセンス選択・認証案内等を日本語化
- **v2.36.0 新設設定機能・各タブ細部の網羅的日本語化**:
  - **設定検索バー（Settings Search）**: 左サイドバー新設の「Search settings」→「設定を検索」、検索結果パンくず（「一般 › 入力ボックス」等の動的変換）、一致なしメッセージ、下部バージョン詳細コピーを日本語化
  - **「一般」タブ（音声入力言語・プラグイン権限・詳細設定）**:
    - 音声モード内の新項目「Dictation languages」→「音声入力の言語」、自動検出・優先言語ピッカー（言語名・検索欄・並び替え案内）、音声ピッカー・録音データ削除モーダルを日本語化
    - ツール権限内の新項目「Plugin permissions」→「プラグインの権限」（許可済み一覧・一括取り消しモーダル・標準搭載権限表示）およびターミナル自動実行・サンドボックス・Best of N の各詳細説明文を日本語化
  - **「モデル」タブ**: 「Plan」セクション見出しを「プラン」に改善、「Your plan: …」→「ご利用のプラン: …」、「Enable AI credit overages」→「AIクレジットの超過利用を有効化」、「Available AI credits: …」→「利用可能なAIクレジット: …」、および Orchestrator Settings 新設の「Model selection」→「モデル選択」（デフォルト／カスタム切り替え説明・「デフォルト (Gemini Pro)」）を日本語化
  - **「環境」（Environment / Credentials）新設タブ**: リモート環境向けの「Environment variables」（環境変数）および「Network secrets」（ネットワークシークレット）の一覧・追加／置換／削除ダイアログ・`.env` 貼り付け解析・バリデーション文言を日本語化
  - **「ショートカット」・「カスタマイズ」・「実行中」・「フィードバック」**: 新規ショートカット項目（サイド質問、プロンプト移動、サイドバー項目1〜9、SSH接続／停止、ピン留め／解除、ショートカット記録・競合表示）、カスタマイズ（フック管理 `Hooks`、MCPサーバー管理、トークン使用量内訳）、実行中プロセス管理、フィードバック送信フォームの詳細項目を日本語化
- **v2.36.0 内部ドライバ／ウィンドウ制御ファイルの保護強化**:
  - `dist/appChannel.js`、`dist/customWindowControls.js`、`dist/computer/` 配下（`idleProbe.js`, `permissionGuide.js` 等）を静的文字列置換から保護し、安全性を維持

---

**■ 適用方法（インストール）**
1. Google Antigravity を完全に終了します。
2. 配布用 ZIP アーカイブを展開（解凍）します。
3. フォルダ内にある **`install.bat`** をダブルクリックして実行します。
4. 適用完了メッセージが表示されたら、Google Antigravity を起動してください。

---

**■ 解除方法（アンインストール・復元）**
1. Google Antigravity を完全に終了します。
2. フォルダ内にある **`uninstall.bat`** をダブルクリックして実行します。
3. 初回適用時に作成された原本バックアップから、公式の純正状態（英語）へ安全に完全復元されます。

---

**■ 注意事項**
- **本体アップデート時の再適用**:
  Google Antigravity 本体がアップデートされた場合、パッチが上書きされて英語表示に戻ります。その際は、Antigravity を終了して再度手動で **`install.bat`** を実行して適用し直してください。

## v2.34.0-r1

Google Antigravity（デスクトップ版）の画面UIおよびAI応答を包括的に日本語化するパッチツールです。

> **【注意】** 本ツールは Google 公式のツールではなく、非公式の有志製パッチ（Unofficial Patch）です。

- **対応バージョン**: **Google Antigravity v2.34.0 まで動作確認・対応済み**
- **配布形態**: ZIPアーカイブ配布（ソース非公開・スタンドアロン実行形式）

---

**■ 今回の更新内容 (v2.34.0-r1)**
- **「設定」>「モデル」>「Orchestrator Settings」およびモデル選択メニューの日本語化**:
  - **オーケストレーター設定（Orchestrator Settings）**: セクション見出し・サブタイトル、「Orchestrator Model」→「オーケストレーターモデル」、「Executor Model」→「エグゼキューターモデル」、およびそれぞれの詳細説明文を日本語化
  - **モデル選択メニューの Orchestrator 行＆思考レベル**: 「Orchestrator」→「オーケストレーター」、「The Orchestrator's own planner」→「オーケストレーター独自のプランナー」、「New」タグ説明、思考レベル（「Thinking effort」→「思考レベル」、「Extra」→「特高」、「Max」→「最高」、「Minimal」→「最小」）を日本語化
  - **利用状況・クレジット表記の追加対応**: 複合リセット表示（「5時間利用枠・2時間30分後にリセット」「1分未満でリセット」等）、Enterprise 向け案内、「アクティビティを見る」「AIクレジットを追加購入」等に対応
- **「設定」>「一般」内の未日本語化項目を網羅対応**:
  - **入力ボックス（Input Box）セクション**: 「Input Box」→「入力ボックス」、「Queued messages」→「待機メッセージ」、「Send message」の選択肢説明（Enter / Ctrl+Enter / Cmd+Enter）・「Enter to send」→「Enter キーで送信」・ショートカットツールチップ（「Enter で直ちに送信」「Alt+Enter でターン終了後に送信」等）を日本語化
  - **権限設定の表記変更（Sentence case 化）および新規項目対応**: 「This computer」→「このコンピュータ」、「Permission Details」→「権限の詳細」、「Security preset」→「セキュリティプリセット」、「Tool permissions」→「ツール権限」、「File access rules」→「ファイルアクセスルール」、「Network access rules」→「ネットワークアクセスルール」、「Terminal commands」→「ターミナルコマンド」、「Commands outside sandbox」→「サンドボックス外のコマンド」、「MCP tools」→「MCPツール」、各種ファイル・ネットワーク・コマンド・サンドボックス設定項目＆詳細説明を日本語化
  - **詳細設定・音声モード**: 「Command setup script」→「コマンドセットアップスクリプト」（検証ステータス含む）、「New conversation button」→「「新しい会話」ボタン」、音声ピッカー内の Gemini Live 注記・声質説明、Labs / ワークスペース詳細設定を日本語化
- **「設定」>「ブラウザ」・その他新項目の日本語化とエンジン安全性強化**:
  - 閲覧データ管理（「Browsing Data」→「閲覧データ」、「Cookies by Site」→「サイト別の Cookie」、「Clear Browsing Data?」確認ダイアログ）やブラウザエージェント有効化設定等を日本語化（計 1,084 エントリ）
  - 部分一致翻訳時の単語境界保護を導入し、未登録文言への途中誤爆（「メッセージを送信s」等）を防止
  - Antigravity v2.34.0 で追加された内部通信／ドライバ系ファイル（`dist/catcherPreload.js`, `dist/browserStream/`, `dist/actuator/`, `dist/computerActuator/`, `dist/desktopHost/`, `dist/vendor/` 等）を静的置換から保護

---

**■ 適用方法（インストール）**
1. Google Antigravity を完全に終了します。
2. 配布用 ZIP アーカイブを展開（解凍）します。
3. フォルダ内にある **`install.bat`** をダブルクリックして実行します。
4. 適用完了メッセージが表示されたら、Google Antigravity を起動してください。

---

**■ 解除方法（アンインストール・復元）**
1. Google Antigravity を完全に終了します。
2. フォルダ内にある **`uninstall.bat`** をダブルクリックして実行します。
3. 初回適用時に作成された原本バックアップから、公式の純正状態（英語）へ安全に完全復元されます。

---

**■ 注意事項**
- **本体アップデート時の再適用**:
  Google Antigravity 本体がアップデートされた場合、パッチが上書きされて英語表示に戻ります。その際は、Antigravity を終了して再度手動で **`install.bat`** を実行して適用し直してください。

## v2.31.2-r1

Google Antigravity（デスクトップ版）の画面UIおよびAI応答を包括的に日本語化するパッチツールです。

> **【注意】** 本ツールは Google 公式のツールではなく、非公式の有志製パッチ（Unofficial Patch）です。

- **対応バージョン**: **Google Antigravity v2.31.2 まで動作確認・対応済み**
- **配布形態**: ZIPアーカイブ配布（ソース非公開・スタンドアロン実行形式）

---

**■ 今回の更新内容 (v2.31.2-r1)**
- **全スラッシュコマンド（`/`）・組み込みスキル・`@` メンション・コマンドパレット説明文の完全日本語化**:
  - チャット入力欄の `/` メニュー（「+」→「アクション」）に表示される全システムコマンド（`/btw`, `/goal`, `/compact`, `/schedule`, `/browser`, `/browser-vision`, `/plan`, `/grill-me`, `/teamwork`, `/learn`, `/boost`, `/deepagent`, `/review-agent`）および全組み込みスキル（`/agy-customizations`, `/antigravity-guide`, `/automation`, `/generative_ui`, `/migrate-agent-settings`, `/migrate-workflows`, `/plugin`, `/swarm` 等）の説明文をすべて日本語化
  - `/g` や `/p` など文字を入力して絞り込み検索した際（ハイライト分割・先頭省略発生時）にも日本語の説明文が崩れず維持されるよう動的翻訳エンジンを強化
  - `@` メンションメニュー（「+」→「メンション」）の各カテゴリ・プラグイン説明文およびコマンドパレット／ショートカット定義内の全コマンドラベルを網羅的に日本語化
- **v2.31.1 新設・変更設定項目および初期ウェルカムメッセージの日本語化追加**:
  - **「設定」>「一般」タブ**:
    - **インターフェースレイアウト（Interface Layout）**: 「Knowledge Work」→「ナレッジワーク」、「Simplified interface for research, writing, and everyday tasks.」→「調査、執筆、日常業務向けのシンプルなインターフェース。」、「Software Engineering」→「ソフトウェアエンジニアリング」、「Full interface for coding, developer tools, and managing agents.」→「コーディング、開発ツール、エージェント管理向けのフル機能インターフェース。」
    - **権限・音声モード・詳細設定**: ローカル／リモート権限（「このコンピュータ」「リモート」）、Gemini Live 音声設定（「音声」「未設定」「変更」「Antigravity の音声を選択」等）、「新しい会話」ボタンの開始ワークスペース設定
  - **「設定」>「アプリケーション」>「詳細設定」**:
    - 「Automatic Check for Updates」→「更新プログラムを自動的に確認」およびその説明文、リモートコントロール詳細・WSL 連携項目を日本語化
  - **「設定」>「外観」>「詳細設定」**:
    - 「Chat Layout」→「チャットレイアウト」、幅オプション「Fill」→「最大幅」、「Markdown Artifact Width」→「Markdown アーティファクトの幅」、「Context and Quota Indicator」→「コンテキスト・利用枠インジケーター」、「Terminal Placement」→「ターミナルの配置」、「Accessibility」→「アクセシビリティ」、「Custom Context Menus」→「カスタムコンテキストメニュー」、「Screen Reader Mode」→「スクリーンリーダーモード」、フォントサイズ・カラーピッカー・コードプレビューを日本語化
  - **「設定」>「ブラウザ」タブ（および「ブラウザ操作ルール」編集サブ画面）**:
    - ヘッダー説明文、「Side Panel Preview」→「サイドパネルプレビュー」、「Enable Browser Tools」→「ブラウザツールを有効化」、「Browser Javascript Execution Policy」→「ブラウザ JavaScript 実行ポリシー」、「Browser Actuation Permissions」→「ブラウザ操作の権限」、「Execute URLs」→「URL の操作」、「Download files」→「ファイルのダウンロード」、権限選択肢「Ask」→「確認」等を日本語化
  - **「新しい会話」時の初期ウェルカムメッセージ（全6パターン）**:
    - ユーザー名あり／なしのローテーション挨拶メッセージ全パターン（「こんにちは、$1さん。今日は何を作りましょうか？」「おかえりなさい、$1さん。どこから再開しましょうか？」「こんにちは、$1さん。次は何をしましょうか？」等）およびホーム画面のヒントカードを日本語化
  - **「設定」>「アカウント」・「ショートカット」の追加項目**:
    - 「Remote Agents Data」→「リモートエージェントのデータ」、「Mute Voice Mic」→「音声マイクをミュート」、「Mute Voice Speaker」→「音声スピーカーをミュート」等を日本語化

---

**■ 適用方法（インストール）**
1. Google Antigravity を完全に終了します。
2. 配布用 ZIP アーカイブを展開（解凍）します。
3. フォルダ内にある **`install.bat`** をダブルクリックして実行します。
4. 適用完了メッセージが表示されたら、Google Antigravity を起動してください。

---

**■ 解除方法（アンインストール・復元）**
1. Google Antigravity を完全に終了します。
2. フォルダ内にある **`uninstall.bat`** をダブルクリックして実行します。
3. 初回適用時に作成された原本バックアップから、公式の純正状態（英語）へ安全に完全復元されます。

---

**■ 注意事項**
- **本体アップデート時の再適用**:
  Google Antigravity 本体がアップデートされた場合、パッチが上書きされて英語表示に戻ります。その際は、Antigravity を終了して再度手動で **`install.bat`** を実行して適用し直してください。

## v2.31.1-r1

Google Antigravity（デスクトップ版）の画面UIおよびAI応答を包括的に日本語化するパッチツールです。

> **【注意】** 本ツールは Google 公式のツールではなく、非公式の有志製パッチ（Unofficial Patch）です。

- **対応バージョン**: **Google Antigravity v2.31.1 まで動作確認・対応済み**
- **配布形態**: ZIPアーカイブ配布（ソース非公開・スタンドアロン実行形式）

---

**■ 今回の更新内容 (v2.31.1-r1)**
- **Antigravity v2.31.1 でのパッチ適用／復元エラー（「起動中」安全ガード停止）の修正**:
  - v2.31.1 よりウィンドウを閉じた後もバックグラウンドに残留する場合があるサイドカープロセス（`Antigravity.exe`）および Antigravity 配下の `language_server.exe` を安全に検出・終了・解放待機できるようプロセスガードを強化
  - インストーラー／アンインストーラー（`install.bat` / `uninstall.bat`）の確認プロンプトを `[Y/n]`（Enter のみでも自動終了）に改善し、手動終了選択後もバックグラウンドプロセスが残っている場合は安全にクリーンアップして続行するよう修正
- **v2.31.1 内部ロジック誤置換の防止とシステムトレイ日本語化**:
  - `beyondcorpPac.js`・`cablev2.js`・`guestWebMcpController.js`・`wcvZOrderController.js`・`utils.js` 等の内部通信／プロトコル／キー制御ファイルを静的文字列置換から保護し、動作不具合を防止
  - 新設されたシステムトレイ（`tray.js` / `main.js`）における動的エージェント数表示（「実行中のエージェントはありません」「○ 個のエージェントが実行中」）および「終了」（Quit）メニューを日本語化

---

**■ 適用方法（インストール）**
1. Google Antigravity を完全に終了します。
2. 配布用 ZIP アーカイブを展開（解凍）します。
3. フォルダ内にある **`install.bat`** をダブルクリックして実行します。
4. 適用完了メッセージが表示されたら、Google Antigravity を起動してください。

---

**■ 解除方法（アンインストール・復元）**
1. Google Antigravity を完全に終了します。
2. フォルダ内にある **`uninstall.bat`** をダブルクリックして実行します。
3. 初回適用時に作成された原本バックアップから、公式の純正状態（英語）へ安全に完全復元されます。

---

**■ 注意事項**
- **本体アップデート時の再適用**:
  Google Antigravity 本体がアップデートされた場合、パッチが上書きされて英語表示に戻ります。その際は、Antigravity を終了して再度手動で **`install.bat`** を実行して適用し直してください。

## v2.29.0

Google Antigravity（デスクトップ版）の画面UIおよびAI応答を包括的に日本語化するパッチツールです。

> **【注意】** 本ツールは Google 公式のツールではなく、非公式の有志製パッチ（Unofficial Patch）です。

- **対応バージョン**: **Google Antigravity v2.29.0 まで動作確認・対応済み**
- **配布形態**: ZIPアーカイブ配布（ソース非公開・スタンドアロン実行形式）

---

**■ 今回の更新内容 (v2.29.0)**
- **Antigravity v2.29.0 対応**:
  - **「設定」>「一般」タブの日本語化追加**:
    - **内蔵ブラウザ（Built-in Browser）セクション**: 「Built-in Browser」→「内蔵ブラウザ」、「Configure link opening and built-in browser preferences.」→「リンクの開き方および内蔵ブラウザの設定を管理します。」、「Open Links In」→「リンクを開く場所」、「External Browser」→「外部ブラウザ」、「Download Location」→「ダウンロード先」、「Folder where files downloaded in the built-in browser are saved.」→「内蔵ブラウザでダウンロードしたファイルが保存されるフォルダ。」、「Change…」→「変更…」、「Browsing History」→「閲覧履歴」、「Browser Subagent」→「ブラウザサブエージェント」等
    - **音声モード（Voice mode）セクション**: 「Voice mode」→「音声モード」、「Microphone」→「マイク」、「Input device for voice mode and dictation.」→「音声モードおよびディクテーション用の入力デバイス。」、「System default」→「システム既定」
    - **効果音・通知**: 音量操作の aria-label（「Chime volume」→「チャイム音量」）
  - **「設定」>「外観」タブの日本語化追加**:
    - **チャット表示詳細度**: 「Chat」→「チャット」、「Conversation Steps」→「会話の実行ステップ」、「Choose how much detail is shown during a conversation.」→「会話中に表示する詳細レベルを選択します。」、「Verbose」→「詳細表示」
    - **フォント**: 「Font」→「フォント」
  - **「設定」>「ショートカット」タブの日本語化追加**:
    - **検索**: 検索入力欄（「Search shortcuts...」→「ショートカットを検索...」）
    - **キーバインド項目名**: 「Reopen Closed Tab」→「閉じたタブを再度開く」、「Move Conversation Up」→「会話を上に移動」、「Move Conversation Down」→「会話を下に移動」、「Previous Side Panel Tab」→「前のサイドパネルタブ」、「Next Side Panel Tab」→「次のサイドパネルタブ」、「Toggle Side Panel」→「サイドパネルの切り替え」、「Toggle Maximize Side Panel」→「サイドパネルの最大化を切り替え」
    - **ショートカットボタン aria-label の動的日本語化**: 「$2 のショートカット: $1」「$2 のショートカット $1 を削除」「$1 のショートカットを追加」に対応
- **辞書エントリの拡充**: 計727エントリへ拡張

---

**■ 適用方法（インストール）**
1. Google Antigravity を完全に終了します。
2. 配布用 ZIP アーカイブを展開（解凍）します。
3. フォルダ内にある **`install.bat`** をダブルクリックして実行します。
4. 適用完了メッセージが表示されたら、Google Antigravity を起動してください。

---

**■ 解除方法（アンインストール・復元）**
1. Google Antigravity を完全に終了します。
2. フォルダ内にある **`uninstall.bat`** をダブルクリックして実行します。
3. 初回適用時に作成された原本バックアップから、公式の純正状態（英語）へ安全に完全復元されます。

---

**■ 注意事項**
- **本体アップデート時の再適用**:
  Google Antigravity 本体がアップデートされた場合、パッチが上書きされて英語表示に戻ります。その際は、Antigravity を終了して再度手動で **`install.bat`** を実行して適用し直してください。

## v2.28.2-r2

Google Antigravity（デスクトップ版）の画面UIおよびAI応答を包括的に日本語化するパッチツールです。

> **【注意】** 本ツールは Google 公式のツールではなく、非公式の有志製パッチ（Unofficial Patch）です。

- **対応バージョン**: **Google Antigravity v2.28.2 まで動作確認・対応済み**
- **配布形態**: ZIPアーカイブ配布（ソース非公開・スタンドアロン実行形式）

---

**■ 今回の更新内容 (v2.28.2-r2)**
- **モデル選択「View Usage」の日本語化**: モデル選択メニュー一番下の「View Usage」を「利用状況」に日本語化
- **モデル利用状況フライアウトの日本語化**:
  - 各種利用枠（「Weekly limit」→「週間利用枠」、「5h limit」→「5時間利用枠」等）を日本語化
  - 残量パーセント表示（「68% left」→「残り 68%」、「100% left」→「残り 100%」等）の動的変換に対応
  - リセット日時表示（「Resets in 2d 10h」→「2日10時間後にリセット」等）の動的変換に対応
- **上部メニューの多言語化対応**: 新設された「Workspace」トップメニューを「ワークスペース」にローカライズ
- **権限プリセット対応**: 設定画面およびチャットバーの「Permission Preset」を「権限プリセット」にローカライズ

---

**■ 適用方法（インストール）**
1. Google Antigravity を完全に終了します。
2. 配布用 ZIP アーカイブを展開（解凍）します。
3. フォルダ内にある **`install.bat`** をダブルクリックして実行します。
4. 適用完了メッセージが表示されたら、Google Antigravity を起動してください。

---

**■ 解除方法（アンインストール・復元）**
1. Google Antigravity を完全に終了します。
2. フォルダ内にある **`uninstall.bat`** をダブルクリックして実行します。
3. 初回適用時に作成された原本バックアップから、公式の純正状態（英語）へ安全に完全復元されます。

---

**■ 注意事項**
- **本体アップデート時の再適用**:
  Google Antigravity 本体がアップデートされた場合、パッチが上書きされて英語表示に戻ります。その際は、Antigravity を終了して再度手動で **`install.bat`** を実行して適用し直してください。

## v2.28.2-r1
- 初回リリース
