<!-- Generated from tempi-tech/AGICockpit — do not edit directly. -->

# 初回セットアップ

利用するAIエージェントを確認し、Cockpit skillとcockpitコマンドを準備して、最初のタスクを作れる状態にする手順です。

> AGI Cockpit 5.7.6で2026-12-31に確認済み。 [公式ドキュメントを表示](https://agi-labo.com/tools/cockpit/docs/initial-setup)

この手順を終えると、利用するエージェントとCockpit連携が準備され、最初のタスクを作成できます。初回起動時に自動で開かなかった場合は、画面左下のアプリメニューから「セットアップ」→「初回セットアップ」を開きます。

セットアップの前に、このパソコンのメイン画面で利用規約への同意を済ませてください。AGIラボへのサインインとは別の手続きです。エージェント、CLI、スマートフォンから代わりに同意することはできません。[インストール](https://agi-labo.com/tools/cockpit/docs/getting-started)を参照してください。

## 1. エージェントを確認する

セットアップはClaude Code、Codex CLI、Grok Build、Antigravity CLI、Cursor CLI、Qoder CLI、Muse Code（macOS/Linux）を確認します。各CLIのインストール状態と、一部エージェントではサインイン状態も表示します。CLIを検出しても利用準備が終わっていない場合は「契約とサインインが必要」と表示します。利用準備のできたエージェントが一つあれば、最後に秘書のクルーを作れます。まだ準備できていなくても「あとで設定する」でセットアップを進められます。この場合、秘書のクルーは作りません。

macOSでは、GitHub Copilotも「タスクだけ」の印付きで表示します。クルーには使えないため、GitHub Copilotだけでは秘書のクルーを作れません。この画面にインストールとサインインのボタンはありません。未インストールの場合は、表示された`npm install -g @github/copilot`をターミナルで実行してください。サインインの方法は[GitHub Copilotを使う](https://agi-labo.com/tools/cockpit/docs/agents-and-models#github-copilotを使う)を参照してください。

GitHub Copilot以外で、使いたいエージェントが見つからない場合は「インストール」を選びます。進行状況と、失敗した場合は通信、必要なコマンドの不足、書き込み権限などの理由を表示します。インストールはバックグラウンドで進むため、途中もCockpitのほかの操作を続けられます。「出力を見る」でターミナルを確認し、求められた入力を送れます。「止める」は処理を中止します。出力画面を閉じても処理は続きます。失敗した場合は原因を解消して再試行してください。Cockpit AgentとTerminalは外部CLIを必要としません。

Codexのインストールでは、公式インストーラーの起動確認への返答を待たずに処理を進めます。インストール後は、次のサインイン手順でCodexの認証を完了してください。

## 2. Cockpit連携を設定する

セットアップは自動で、検出済みの外部エージェントへCockpit skillをインストールまたは更新し、`cockpit`コマンドを利用できるようにします。macOSとLinuxではシェル設定、Windowsではユーザー`PATH`へコマンドの場所を追加します。

macOSとLinuxではCockpitが管理する専用ブロックだけを追加または削除し、それ以外のシェル設定、既存の`PATH`行、空行、行末を維持します。コマンドの場所がすでに利用者管理の`PATH`へ含まれている場合は、シェル設定を書き換えません。

この処理は各エージェントのユーザー単位のskillディレクトリと、該当するユーザー単位のパス設定を更新します。HTML Modeは任意で、別にインストールできます。後からエージェントを追加した場合は、アプリメニューの「スキル」で状態を確認します。

## 3. エージェントへサインインする

AIエージェント側の契約と認証は、AGI Cockpitのローカル機能やAGIラボへのサインインとは別です。Claude Code、Codexなどは、それぞれの提供元で利用可能なプランを用意し、そのアカウントへサインインします。

エージェントの確認画面でClaude CodeまたはCodexの「サインイン」を選びます。Codexは対応する全OS、Claude CodeはmacOSとLinuxでブラウザーのサインインを開きます。ブラウザーで認証を完了すると、自動でエージェント一覧へ戻ります。ブラウザーが開かない場合は表示されたURLをコピーして開きます。Claude Codeでブラウザーにコードが表示された場合は、セットアップ画面へ貼り付けて送信します。WindowsのClaude Codeは案内付きのターミナルを使い、テーマ選択を進めて「Select login method」で「Claude account with subscription」を選びます。

失敗した場合は画面の理由を確認して「もう一度」を選びます。Claude Codeでは一部の失敗時にターミナルでのサインインも選べます。キャンセルして未認証のままセットアップへ戻ることもできます。

Claude Code、Codex、Grok BuildのネイティブUIは、未認証でタスクを開始した場合もタスク詳細にログイン案内を表示し、認証後に最初の指示を再試行します。ターミナルUIとTerminalでは、表示されたターミナル内で対象CLIのログインを完了してからタスクを再開または作り直します。

設定の「ハーネス → Muse Code → 認証方式」で、「Muse Code ログイン」を選んで「Muse Code にログイン」からターミナルの`muse login`を実行するか、「Meta API キー」を選んでキーを保存します。APIキー方式では保存するまでタスクを開始できません。認証後にモデル一覧を再読み込みし、ネイティブUIまたはターミナルUIを選びます。既定値と承認の制約は[エージェントとモデル](https://agi-labo.com/tools/cockpit/docs/agents-and-models)を参照してください。

## 4. AGIラボにサインインする

「AGIラボでサインイン」の画面で、AGIラボのアカウントでサインインします。アカウントがなければ、同じ手順で無料で作れます。スマートルーティング、自動実行、別端末からのリモートアクセスを使う場合は、AGIラボ会員のアカウントでサインインします。AGIラボにつながらない時は「手元で続ける」を選ぶと、その起動の間だけローカル機能を使えます。

## 5. 最近の作業を取り込むかスキップする

「続きから始める」では、直近30日に更新されたClaude Code・Codexセッションを最大200件、作業場所ごとに表示します。セッション単位または作業場所単位で選択し、「選んだセッションを取り込む」を選びます。取り込んだタスクはターミナルUIで再開します。取り込み前に、表示された作業場所からプロジェクトを作成することもできます。取り込まない場合は「今はスキップ」を選びます。

取り込みは元のセッションファイルを端末内で読むだけで、変更・削除せず、エージェントも起動しません。

## 6. 秘書のクルーと話し始める

クルーがまだいない場合は、最後の手順を終えると、Cockpitが秘書のクルーを1体作り、秘書の会話が開きます。秘書との最初のやり取りと役割の決め方、秘書を作らない場合と作れなかった場合は、[最初のクルーを作る](https://agi-labo.com/tools/cockpit/docs/crew-first)で説明しています。

停止中を含め、無料で作れるクルーは3体までで、秘書もその1体に数えます。4体目からはAGIラボ会員資格が必要です。タスクから始める場合は[最初のタスク](https://agi-labo.com/tools/cockpit/docs/first-task)へ進みます。


秘書のホームを管理するには Git が必要です。利用できない場合は、この場所に不足理由と「エラーの詳細」が表示されます。Mac の「開発用ツールをインストール」は、Git を含む Apple のツールの導入を要求します。macOS の確認とインストールはご本人が行ってください。それ以外の Git 不足では「Git の導入方法を開く」から [Mac の公式案内](https://git-scm.com/install/mac)へ進みます。Windows の「Git の導入ページを開く」は [Windows の公式ページ](https://git-scm.com/install/windows)、Linux の案内は [Linux の公式手順](https://git-scm.com/install/linux)を開きます。インストーラーの自動ダウンロードや winget、sudo の実行はしません。GitHub アカウントや GitHub CLI は不要です。

導入後に「確認して続ける」を押すと、実行環境を読み直して再確認し、同じ秘書の作成へ進みます。Mac に導入を要求しただけでは完了になりません。取り消したとき、まだ導入中のとき、要求が失敗したときも、この画面で再確認するか「あとにする」を選べます。定期的な自動確認はしません。フォルダーの権限や空き容量など、別の原因のエラーでは詳細を残し、Git の入れ直しを求めません。

## ログイン時にCockpitを起動する

インストール済みのmacOS・Linux版では、「設定」→「セットアップ」→「ログイン時に起動」を有効にすると、このコンピューターへのログイン時にCockpitが起動します。既定では無効です。起動時には、動いていたクルーも再開します。メモリガードで停止したタスクは、引き続き手動での再開が必要です。

macOSでは、先にCockpitを「アプリケーション」フォルダへ移してください。LinuxではAppImageを一時フォルダ以外に置くか、debパッケージを使います。Windowsではまだ利用できません。OS側のログイン項目・自動起動設定で無効にした場合も、Cockpitはその状態を読み取ります。

CLIでは `cockpit settings get app.launchAtLogin` で確認し、`cockpit settings set app.launchAtLogin true` で有効化、`cockpit settings reset app.launchAtLogin` で解除できます。インストール条件とLinuxの保存先は[設定のリファレンス](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/settings)を参照してください。

## セットアップを完了できない場合

| 表示または状態 | 確認すること |
| --- | --- |
| 使いたいエージェントが一覧にない | 「エージェントを管理」で対象CLIをインストールするか、設定の起動コマンドを確認する |
| 「エージェントを確認中」と表示される | 保存済み候補を表示しながら再確認しているため、完了を待つ |
| 「エージェントを確認できませんでした」と表示される | 保存済み候補を確認し、設定の「ハーネス」でCLIの起動コマンドを確認する |
| ネイティブUIでログインが必要 | タスク詳細のログイン案内を完了し、同じ指示の再試行を待つ |
| ターミナルUIまたはTerminalでログインが必要 | ターミナル内で対象CLIのログインを完了し、タスクを再開または作り直す |

初回セットアップ後は、[エージェントとモデル](https://agi-labo.com/tools/cockpit/docs/agents-and-models)、[アカウントとAuto](https://agi-labo.com/tools/cockpit/docs/accounts)、[システムプロンプト](https://agi-labo.com/tools/cockpit/docs/system-prompts)で実行環境を調整できます。

## 画面のないLinuxで動かす

5.7.0から、画面のないLinuxでもタスクやクルーを動かせます。有効なAGIラボ会員資格が必要です。まず限定セットアップ画面でプロファイルを準備します。インストール済みのAppImageまたは展開した`AppRun`を`--headless --setup`付きで起動します。CLI導入済みなら`cockpit setup headless --app /absolute/path/to/AGI-Cockpit.AppImage`も使えます。root以外のユーザーで、Electronのサンドボックスを有効にして実行してください。同じプロファイルを別のCockpitプロセスが使用していないことも確認します。

表示されたループバックURLを30分以内に自分で開きます。別のコンピューターから開く場合は、そのポートへ信頼できるSSHトンネルを使います。URLはセットアップへのアクセス権を持つため、フラグメントを共有したりログへ残したりしないでください。画面で同梱規約を読み同意し、マシンの暗号鍵を作成し、表示されたデバイスコードの認証を自分で完了します。CLIのフラグで規約に同意したり認証を省略したりはできません。Ctrl+Cまたは画面の終了操作でセットアップを終了します。保存しただけではタスクやクルーは起動しません。セットアップを閉じ、同じアプリを`--headless`付きで起動します。規約への同意、使えるマシンの鍵、読み取れる保存済みサインイン、会員資格の確認、同じプロファイルを使う別のCockpitがないことが起動条件です。[セットアップのリファレンス](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/setup)と[セキュリティとデータ](https://agi-labo.com/tools/cockpit/docs/security-and-data)を参照してください。

古い限定セットアップでデバイスコードを発行できない場合は、5.2.4へ更新して再試行してください。デバイス認証に失敗すると、限定セットアップ画面で取得できたHTTPステータスと既知のバックエンドエラーコードを確認できます。未対応の応答は不明として扱います。問い合わせにはこれらの診断情報を使ってください。`auth-session.jsonl`の診断記録には、生の応答本文、デバイスコード、トークンは含めません。

### サービスとして動かし続ける

ログアウトや再起動の後も動かすには、`cockpit setup service install --app /absolute/path/to/AGI-Cockpit.AppImage`で内容を確認し、`--confirm`を追加して適用します。ランチャーは恒久的な場所に置いてください。FUSEがない場合やAppArmorが非特権ユーザー名前空間を制限する場合は、deb版の`/opt/AGI Cockpit/AppRun`を使います。Electronのサンドボックスは無効にしないでください。`cockpit setup service status`で準備状態と最後の終了理由を確認でき、ログは`journalctl --user -u agicockpit.service`で読めます。

この方法でサービスを導入すると、サービスの停止中にローカルのCockpitを必要とするコマンドを実行しても、デスクトップアプリやサービスは自動で起動しません。`service_stopped` が出たら、`systemctl --user start agicockpit.service` で起動し、`cockpit setup service status` で準備ができたことを確認してから、元のコマンドを再実行します。

ログアウト後も動かすにはユーザーのlinger設定が必要です。セットアップが示す`loginctl enable-linger <uid>`に従ってください。Cockpitはlingerを有効にせず、rootでも実行しません。一時的に会員資格を確認できない時は終了コード75となり、systemdが再試行します。起動拒否は78で再試行しないため、表示された規約・鍵・サインインの問題をセットアップで直してください。再試行の間隔とサービスの削除はセットアップのリファレンスを参照してください。

会員資格が切れると、画面なしで動作中のCockpitはタスクを停止し、通常は終了コード75（`membership-required`）で終了します。systemdのユーザーサービスは約30〜50分ごとに会員資格を確認し、有効と確認できると自動でCockpitを起動します。待機中はタスク、クルー、自動実行、リモートアクセスは動きません。`cockpit setup service status`の`waiting.nextCheckAt`で次回の確認予定がわかります。サービスを使わない場合は、自分で`--headless`を付けて起動し直してください。

ヘッドレスのRemote AccessはTailscaleとHTTPSだけに対応し、ConnectとローカルネットワークのHTTPは使えません。明示的に無効にしていなければ、本体の起動後に自動で開始します。TailscaleとHTTPS証明書を準備し、PWAかCLIで操作してください。デスクトップのウィンドウ・通知・音・グローバルショートカット・OSブラウザーでのサインインはありません。Askや承認待ちは遠隔で回答します。ブラウザーが必要なチャット接続手順など、セットアップのリファレンスで未検証とした機能は、実際のヘッドレス機で未検証です。

## 関連ページ

- [AGI Cockpitをインストールする](https://agi-labo.com/tools/cockpit/docs/getting-started)
- [最初のタスク](https://agi-labo.com/tools/cockpit/docs/first-task)
- [エージェントとモデル](https://agi-labo.com/tools/cockpit/docs/agents-and-models)
- [アカウントとAuto](https://agi-labo.com/tools/cockpit/docs/accounts)
- [システムプロンプト](https://agi-labo.com/tools/cockpit/docs/system-prompts)
- [`cockpit setup` Reference](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/setup)
- [セキュリティとデータ](https://agi-labo.com/tools/cockpit/docs/security-and-data)
