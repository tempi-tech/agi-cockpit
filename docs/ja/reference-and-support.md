<!-- Generated from tempi-tech/AGICockpit — do not edit directly. -->

# Referenceとサポート

タスク状態、設定、保存場所、エージェント認証、Fleet、Remote Access、Browser Identity、App Surfaceの代表的なトラブル解決手順です。

> AGI Cockpit 5.5.0で2026-12-18に確認済み。 [公式ドキュメントを表示](https://agi-labo.com/tools/cockpit/docs/reference-and-support)

現在の状態を正確に読み、問題を小さな境界へ切り分けるためのReferenceです。最初にタスク、エージェント、接続先、OS、アプリバージョンを確認し、その後に該当する復旧手順へ進みます。

## タスク状態

| 状態 | 意味 | 次の確認 |
| --- | --- | --- |
| `running` | エージェントが実行中 | 現在のターン、ログ、キューを確認する |
| `waiting_confirmation` | 入力、承認、利用上限、再開を待つ | `waitingReason`と画面の案内を確認する |
| `completed` | タスクを完了済みに移した | 成果とWorktreeの保存状態を確認する |
| `error` | 起動またはランタイムが失敗した | `errorMessage`と診断情報を確認する |

`turn_complete`は一つの応答が終わったことを示し、タスク全体の完了ではありません。`needsResume`はタスクが未完了のまま実行プロセスを失い、再開操作が必要な補助情報です。

代表的な`waitingReason`は`turn_complete`、`permission`、`question`、`terminal_prompt`、`usage_limit`、`runtime_error`、`idle_timeout`、`unknown`です。CLIでは`cockpit task get <id>`で状態とsourceを確認します。

## 設定とショートカット

画面左下のアプリメニューから、外観、通知、ショートカット、ハーネス、セットアップ、スキル、Browser Identity、履歴、Remote Access、自動実行を開けます。CLIでは`cockpit settings list`と`cockpit settings describe`で公開設定と値の制約を確認できます。

Desktopのアプリケーションメニューで「View」→「ウィンドウを再読み込み」を選ぶと、エージェントやメインプロセスを止めずに表示だけを読み直せます。選択中のタスク、タスクごとの未送信入力、選択中タスクで開いていた右サイドパネルは復元されます。誤操作を避けるためCmd/Ctrl+Rには割り当てられていないので、メニューから実行します。

主要なショートカットにはQuick Task、タスク検索、送信キーがあります。送信キーはEnterまたはCmd/Ctrl+Enterを選択でき、Shift+Enterは改行です。ショートカットの競合やOS登録失敗は保存前に拒否されます。

設定を変更した後は、返された保存値を確認してください。数値設定は許容範囲へ丸められる場合があり、既存の自動実行は保存時のランタイム設定を保持するため、グローバル設定変更では自動更新されません。

## ログイン時にCockpitを起動する

「設定」→「セットアップ」の「ログイン時に起動」をオンにすると、このコンピューターへのログイン時にCockpitを起動します。既定ではオフです。動いていたクルーもCockpitの起動時に再開します。macOSでは「アプリケーション」フォルダ、Linuxでは一時フォルダ以外に置いたAppImageまたはdebパッケージを使ってください。

Windowsへの対応は、2026年11月23日時点で認定待ちのv4.141.0 Microsoft Store提出版に含まれ、まだ一般公開されていません。この版のインストール後はStoreのスタートアップタスクを使います。Store版以外のWindows配布版では利用できません。Windows側で無効にした場合は「Windowsの設定」→「アプリ」→「スタートアップ」でAGI Cockpitをオンにします。組織のポリシーでオン・オフが固定されている場合、Cockpitからは変更できません。

CLIでは`cockpit settings get app.launchAtLogin`で確認し、`cockpit settings set app.launchAtLogin true`で有効にします。状態を読めない場合は、オフではなく「不明」と表示します。変更の完了を確認できなかった場合は、現在の状態を確認してから再試行してください。Windows側で後から反映される場合があり、Cockpitは自動で再試行しません。OS管理の状態やエラーの詳細は[settingsリファレンス](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/settings)を参照してください。

## データ保存場所

| 種類 | 主な場所 |
| --- | --- |
| Cockpitのタスク、自動実行、Fleet、テンプレート、CLI、ログ | `~/.agi-tools/data/cockpit` |
| ユーザー共通のCLIランチャー | `~/.agi-tools/bin` |
| 永続ワークスペース | `~/.agi-tools/workspaces` |
| 作業プロジェクトとGit Worktree | タスク作成時に選んだ場所 |
| Electronの認証、添付、ブラウザープロファイル | OSのAGI Cockpitアプリデータ領域 |
| 認証tokenとAPIキー | OSのKeychainまたはkeyring |

`cockpit doctor`は現在接続するインスタンス、CLIランタイム、`pidVisibility`、loopbackとfile IPCの認証結果、実際に選ばれた`effectiveTransport`を表示します。診断ログにはローカルパス、エージェント名、セッション状態が含まれる場合があるため、外部共有前に確認してください。

## アプリを更新できない

まず[AGI Cockpitを更新する](https://agi-labo.com/tools/cockpit/docs/updates)で、現在のOSと配布形式に合う更新方法、最後のインストール結果、診断ログを確認します。解決しない場合は、`cockpit update status`の`capability`、`lastError`、最後のインストール結果と、`~/.agi-tools/data/cockpit/logs/updater.jsonl`の該当時刻を報告情報へ含めます。

正確なCLI契約は[`cockpit update` Reference](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/update)、公開済み変更は[バージョン履歴](https://agi-labo.com/tools/cockpit/docs/releases)を参照してください。

## macOSのサインインでキーチェーンが応答しない

「システムのキーチェーンが応答しませんでした。もう一度やり直してください。」と表示された場合は、背面に残っているmacOSのキーチェーン確認を開き、必要に応じてlogin Keychainのロックを解除してから許可します。その後、Cockpitのサインインをもう一度実行してください。

Cockpitは応答のないキーチェーンを待ち続けず、約2秒でこの案内を表示します。このタイムアウトでは保留中のOAuth状態を消去せず、暗号化ストレージも無効にしないため、キーチェーンの確認を完了した後に再試行できます。キーチェーンを回避して平文保存へ切り替えることはありません。

## サインイン情報を読み取れない

v4.140.0から、AGIラボの認証情報の保存先を読み取れない場合や内容が壊れている場合は、サインアウトや期限切れと断定せず「今は確認できない」状態として扱います。読み取り失敗だけで保存済み認証情報を削除したり、既存のペアリング認証を失効させたり、アカウント設定を初期化したりしません。明示的なサインアウトや、確認済みの期限切れ・失効は従来どおり処理します。

OSのKeychainまたはkeyringへのアクセスを復旧してから「再試行」を選びます。サインイン画面では「ローカルで続ける」でローカル作業を続けたり、「サインイン」から自分でブラウザー認証を開始したりできます。ローカル続行はアカウント確認や会員機能の解放にはならず、初期設定を完了扱いにしたり、サインアウト時のアカウント既定値を初期化したりしません。任意のサインインをキャンセルしても保存済み認証情報は削除せず、ローカル続行へ戻ります。

認証情報を読めない間、確認済みの認証や会員資格が必要な処理は進めません。たとえば`cockpit account status`、Smart Routingによるタスク作成、`smartRouting.*`設定を明示した読み書きは`verification-unavailable`とHTTP 503を返します。絞り込みなしの設定一覧では確認できないSmart Routing値を省略し、無関係の設定は読めます。リモートサインインも一時的に利用できない状態となり、新たなペアリング認証を発行しません。サインアウトが確定したと扱ったり代わりのタスクを繰り返し作ったりせず、保存先を復旧して再試行してください。

## AGIラボのサインイン期限が切れる

AGIラボとエージェント提供元のサインインは別です。AGIラボから期限が通知され、残り3日以内になると、アプリ内の案内とデスクトップ通知を表示します。期限切れや失効の場合は認証の更新を案内します。「サインイン」からブラウザー認証を完了して会員機能を復旧してください。同じ状態の通知は繰り返さず、再サインインすると消えます。案内を閉じるだけでは認証は更新されません。

`cockpit account status`で`refreshRequired`、`notice`、`expiresAt`、最後の会員確認の理由を確認し、`cockpit account login`でブラウザー認証を始められます。自動実行は認証更新待ちの予定を1分後に再試行し、1回実行の予定も失いません。`~/.agi-tools/data/cockpit/logs/auth-session.jsonl`には、会員確認の拒否や認証更新失敗の日時、HTTP状態、失敗の分類と、サインインの情報を鍵束から読む時の時間切れ、その回復、鍵束と暗号化ファイルの間の保存先の移動を記録し、tokenやメールアドレスは記録しません。`cockpit account status`の`credentialStorage`で、保存先と、鍵束の読み取りが時間切れになっているかを確認できます。[account Reference](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/account)を参照してください。

期限切れ・失効による再サインインの案内は、アプリを再起動しても維持します。再起動だけでは会員機能は復旧しないため、サインインを完了してください。

## エージェントが表示されない、起動しない

1. 「設定」→「更新」の「エージェント CLI」で、対象CLIのインストール済み版、最新版、更新状態を確認します。「確認」で再取得し、更新がある場合は「CLI を更新」を実行します。
2. `cockpit setup agent status <agent>`でコマンド、インストール済み版、利用可能な最新版、`updateAvailable`を確認します。このコマンドは状態を読むだけで、更新は実行しません。
3. 設定の「ハーネス」で起動コマンド、UIモード、アカウントの認証状態を確認します。
4. ネイティブUIの候補取得が失敗している場合、モデルや推論設定を固定せず、接続と認証を復旧して再取得します。
5. Terminal UIではネイティブUIのログイン案内を利用できないため、ターミナル内で対象CLIの認証を完了します。

LM Studioのモデルだけが古い、または表示されない場合は、SettingsのCockpit AgentにあるデフォルトモデルまたはLM Studio URLの横で「モデルを再読み込み」を選びます。URLを編集中なら保存前の値で確認できます。CLIでは保存済みURLを使う`cockpit settings refresh-models lmstudio`を実行します。取得に成功して選択中モデルが消えた場合は設定の保存を止めるため、利用可能なモデルを選び直します。接続失敗時は選択を保持するため、URLとLM Studioの稼働を確認して再試行します。この操作はモデル自体を起動、停止、再読み込みしません。

Cockpit AgentでOpenCode GoまたはOpenCode Zenのモデル一覧が読み込めない場合は、選択したプロバイダーと保存したAPIキーが一致しているか確認してから、モデルを再読み込みします。GoとZenのAPIキーは別々で、一方のキーを他方には使いません。

Codexでモデル一覧が空または別アカウントと異なる場合は、対象アカウントを確認して「モデルを再読み込み」を実行します。Codexはアカウント間で候補を流用せず、同じアカウントで以前に取得した一覧だけを失敗時に保持します。カスタムカタログのパスが表示される場合は、`config.toml`の`model_catalog_json`と対象ファイルを確認してください。名前付きアカウントの設定分離と移行は[エージェントとモデル](https://agi-labo.com/tools/cockpit/docs/agents-and-models#codexのカスタムモデル一覧と一覧外のモデル)を参照してください。

Grok Buildのモデル一覧を確認するだけでは、CockpitはGrok CLIやログイン画面を開きません。未ログインでは組み込み候補とSettingsからサインインする案内を表示します。期限切れのaccess tokenにrefresh tokenがあれば、`authReason: expired_refreshable`、`authState: ok`のまま既知または組み込みの候補を表示し、次のタスク開始時に更新します。`network_failure`は再ログイン不要です。`refresh_refused`、`expired_without_refresh`、`provider_rejected`の場合だけ再ログインしてください。

Claude、Codex、Antigravity、Cursor、Grok Buildで404、5xx、gateway timeoutなどの一時的なサービス障害が疑われる場合は、エラー表示の「稼働状況を確認」から各プロバイダーのstatus pageを確認します。このリンクは認証、利用上限、クォータ、レート制限、請求のエラーには表示されません。

期限切れの認証情報は「セッション期限切れ」または`authState: expired`と表示され、`loggedIn`は`false`になります。`cockpit accounts login <account> --agent-type <type>`で再ログインし、`cockpit accounts list`で`authState: ok`を確認します。`cockpit doctor`の`accounts.expired`でも対象を確認できます。

モデルを利用できない場合は会話内のエラー理由を確認し、「Codexの既定に切り替える」または「別のモデルを選ぶ」を使います。既定への切り替えは、そのタスクのクルーや自動実行の固定モデルも解除します。添付付きや再起動後に特定できないメッセージを再送する場合は、先に会話を確認してください。[タスク詳細](https://agi-labo.com/tools/cockpit/docs/task-details#エラーとツール実行を確認する)を参照してください。エージェントのサインイン切れ・未設定の案内では「サインイン」から対象エージェントの設定を開けます。[アカウントとAuto](https://agi-labo.com/tools/cockpit/docs/accounts#サインインの通知に対応する)を参照してください。

利用上限ではタスクは`waiting_confirmation`と`usage_limit`になります。Autoで復旧できない場合は、利用可能な別プロファイルを追加または選択してから、新しい指示を送ります。リセット時刻を過ぎるとCockpitは利用状況を再評価し、回復済みならタスクを再開します。再開しない場合は、画面の案内が「まだ利用上限」「利用状況を確認できない」「再ログインが必要」のどれを示しているか確認し、待機、再試行、再ログインを使い分けます。

Antigravityのクォータが想定したprofileと一致しない場合は、Usageまたは`cockpit accounts list --agent-type antigravity`でcredentialとquotaのsource、home、scopeを確認します。`quotaScope: host_login`は共有認証のクォータです。`cockpit accounts logout <account> --agent-type antigravity`で対象をpreviewし、共有先への影響を確認してから`--confirm`を付けます。

AntigravityのネイティブUIで画像を送れない場合は、選択した画像を読み取れるかと対応形式を確認します。画像はACPの画像データとして送るため、作業場所内の一時配置ディレクトリは不要です。

## Fleetを開始できない、gateの原因が分からない

`Fleet run accounts are unusable`では、issuesに表示されたノードとアカウントを再ログインし、`cockpit accounts list`で`authState: ok`を確認してからRunを作り直します。`--skip-account-check`は、先行ノードの間にログインする設計など、無効なアカウントを含むRunを意図的に作る場合だけ使います。

command gateが失敗した場合は、Fleetパネルの失敗fileと**全量ログを開く**、または`cockpit fleet output <runId> --node <gateId> --attempt <n>`を使います。各試行は`fleet-runs/<runId>/gates/`へ別fileで保存され、20 MBを超えると中央を省略して先頭と末尾を残します。`logs --node`の要約だけでは見えない最初のエラーを全量logから確認してください。

## メモリ使用量とメモリガードの停止を調べる

`cockpit doctor --memory` でCockpitとタスクの現在のメモリ使用量、ガードのモード・状態、最近の記録を確認できます。macOSではRSSより `footprintBytes` を基準にしてください。RSSは共有ページを重複して数え、圧縮・スワップされたメモリを含まない場合があります。VM・シミュレーター・Dockerのシステムプロセス内のメモリはCockpitへ計上しません。コマンドラインは返しません。

ガードが動作するのはmacOSだけです。代替プローブでは推定値となる場合があり、通知だけで停止しません。停止したタスクは原因を確認してから「再開」を選んでください。Cockpitを再起動しても停止保留は解除されません。復旧は[タスク一覧](https://agi-labo.com/tools/cockpit/docs/tasks#メモリガードで停止したタスクを再開する)、出力項目と診断の制約は[doctorリファレンス](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/doctor)を参照してください。

## タスクが再開しない

`needsResume`と`waitingReason`を確認し、`cockpit task resume <id>`で保存済みセッションを再開します。Terminalタスクでは新しいシェルが同じディレクトリで起動するため、以前のforeground processは戻りません。Antigravityが待っているbackground commandは、完了通知と最終回答まで同じturnで追跡されるため、中間回答だけをturn完了と判断しないでください。

別インスタンスへのCLI接続は自動転送されません。`cockpit doctor`の`instance`、runtime path、`transports.loopback`、`transports.fileIpc`、`effectiveTransport`を確認し、正しいCockpitから同じコマンドを実行します。file IPCへ切り替わる場合も、同じinstanceが提供した接続先だけを使います。`instance_mismatch`では接続先を推測して再送しないでください。

## Remote Accessへ接続できない

1. DesktopでRemote Accessが実行中か確認します。
2. Tailscale限定では両端末が同じtailnetで認証済みか確認します。
3. HTTPSではMagicDNSとHTTPS Certificatesを有効にし、`cockpit remote-access certificate status`で`expired`、`daysRemaining`、`renewal.failed`、`renewal.lastAttempt.error`を確認します。自動更新に失敗している場合は画面の理由に従い、「更新」を実行します。
4. QRコードまたは接続URLがHTTPSであることを確認します。
5. 接続先PCと同じAGIラボアカウントへサインインします。切り替えるにはサインインボタンを再度押し、3回開始した後は30秒待ちます。保存先エラーの場合は、コードの再取得ではなく保存先へのアクセスを復旧してください。
6. `cockpit remote-access status --verbose`でmode、scope、証明書、会員確認を切り分けます。自動更新の失敗は6時間後にも再試行されますが、認証、会員資格、Tailscale、TLSへの反映エラーは先に解消します。

ローカルWi-Fiモードへ安易に切り替えず、証明書またはTailscale設定を復旧します。詳しくは[リモートアクセス](https://agi-labo.com/tools/cockpit/docs/remote-access)を参照してください。

## Browser Identityでサインインできない

タスクに割り当てられたIdentity名と色を確認します。別Identityでログインしても現在のタスクへ状態は移りません。macOSではChromeの対象タブを開き、`cockpit browser import-session`で選択したIdentityへCookieとlocalStorageを取り込めます。

パスキーが使えない場合は`cockpit browser diagnostics`でプラットフォーム認証器の状態と直近のWebAuthn試行を確認します。macOSの`no-matching-credential`では、アプリ内ブラウザーで新しいパスキーを登録するか、パスワードまたは`cockpit browser import-session`を使います。`discoverable-credential-unavailable`は保存済みパスキーでのログインが未対応、`user-verification-unavailable`はセキュリティキーのPINなど必要な利用者確認を収集できない状態です。`not-allowed`はキャンセル、timeout、または応答できる認証器がない場合を含みます。macOSの未署名・開発buildではentitlementまたは実Keychainを利用できずTouch IDを開始できない場合があります。Linuxではセキュリティキーまたはパスワードを使いますが、セキュリティキーで完了できるのはPINを求めない要求だけで、保存済みパスキーでのログインには対応していません。

詳しくは[Browser Identity](https://agi-labo.com/tools/cockpit/docs/browser-identities)と[cockpit browser](https://agi-labo.com/tools/cockpit/docs/browser)を参照してください。

## App Surfaceへ接続できない

1. `cockpit app doctor`でADB、Xcode、制御runtime、現在の接続を確認します。
2. `cockpit app targets`で対象がonlineか、別タスクが使用中でないか確認します。
3. iOS SimulatorはXcodeで先にbootします。
4. Android実機はデバッグを有効にし、端末上の承認を受けます。
5. 接続後に`cockpit app status`でmirror、accessibility、input、keyboardのhealthを確認します。

`offline`または`stale`では最後の画面だけが残り、操作できません。対象やアプリをCockpitから起動・終了せず、プラットフォームのツールで準備してから再接続します。

詳しくは[App Surface](https://agi-labo.com/tools/cockpit/docs/app-surface)を参照してください。

## グラフィックの処理が繰り返し止まる

GPUの異常終了が繰り返された場合、Cockpitはソフトウェアによる描画へ切り替えて継続できます。画面の描画を切り替えたことを短い通知で表示します。表示の問題が続く場合は、発生時刻と診断ログのGPU関連の記録を添えて報告してください。

## 問題を報告する

Cockpitが止まったり応答しなくなったりした時は、その状態のまま`cockpit doctor`を実行して出力を保存します。Cockpitが起動していなくても実行できます。再び応答するか再起動した後、内容を確認したうえで必要な出力を不具合報告に含めます。PWAの切断が繰り返される時は、接続先の[再接続の診断](https://agi-labo.com/tools/cockpit/docs/remote-access#再接続の診断)も確かめます。

再現手順、期待した結果、実際の結果、AGI Cockpitのバージョン、OSとアーキテクチャ、対象エージェントとUIモード、エラーコードを揃えます。必要に応じて`cockpit doctor`、アップデーターログ、診断レポートの該当部分を添付します。

token、Cookie、サインイン用のリンクや秘密情報、ローカルの個人名、秘密のファイル内容は除去してください。既知の修正が公開済みか[バージョン履歴](https://agi-labo.com/tools/cockpit/docs/releases)を確認してから、AGI CockpitのGitHub Issueへ報告します。

AGIラボにサインインしている場合は、`cockpit feedback send --kind bug --title "短い件名" --stdin` でCockpitの不具合をスタッフへ直接送れます。要望は `--kind request` を使い、本文は標準入力から渡します。ローカル専用で、確認画面なしにすぐ送信し、添付は使えません。送信前に[フィードバックのデータ範囲](https://agi-labo.com/tools/cockpit/docs/security-and-data#agiラボへ不具合要望を送る)を確認してください。`inbox` と `get` はスタッフ専用で、自分の送信履歴ではありません。

## 統計を見る

「設定」→「統計」で今年・月・全期間の利用状況を確認できます。タスク数、AIが作った割合、使ったハーネスとモデル、クルー、回答したAsk、時間帯などを集計します。Cockpit内の作業と、このコンピューターに記録されたCockpit外のClaude Code・Codexの会話を分けて数えます。残っている記録が少ない過去の期間は、実際より少なくなることがあります。利用枠や請求額の表示とは別です。

CLIでは`cockpit stats`、`cockpit stats --month 2026-12`、`cockpit stats --all`で読めます。ローカル専用で、`--host`は使えません。初回は記録の読み取りに約20秒かかる場合があります。`cockpit open settings stats`で画面を開けます。`stats.hideNames`をオンにすると、統計のクルー名とモデル名を隠します。返す情報と集計範囲は[Statsリファレンス](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/stats)を参照してください。

AI委任率は、作成元を判定できたタスクのうちAIが作った割合です。分母は人・AI・自動実行が作ったタスクで、統計とRecapには丸めた割合と、判定できた件数・総数を表示します。作成元不明のタスクは総数に残し、割合には含めません。判定できたタスクがなければ割合は不明です。自動実行のタスクは分母だけに含めます。

作成イベントの台帳を、過去の自動実行・Fleetの新規タスク作成記録で補います。タスクに保存された作成元、親子関係、会話だけでは判定しません。古い保存値には誤りがあるためです。記録が矛盾する場合は不明のままにします。古い端末の集計元は不完全だったり、新しい集計形式を拒否したりするため、端末を比較する前に集計元の状態を確認してください。正確な集計条件は[統計リファレンス](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/stats)を参照してください。

## Cockpit Recapを開く

12月15日〜1月15日は、設定の「統計」→「Recap を開く」から開けます。この期間は、タスク一覧に対象年に作ったタスクがあり、その年の案内を閉じていなければ、サイドバーにも案内が出ます。案内を閉じても統計から開けます。期間外も`cockpit open recap`で開けます。Cockpit Recap 2026の最後には「Special Thanks」を掲載しています。

ビューアーから画像を保存・コピーできます。「名前を伏せる」は統計、ビューアー、書き出す画像のクルー名・アイコン・モデル名を隠します。Special Thanksは変わりません。CLIでは`cockpit recap export --out /absolute/existing/folder --year 2026`で1080×1350のPNGカードを保存します。保存先フォルダーは事前に作成してください。既存ファイルは上書きしません。ページ指定と権限は[Recapリファレンス](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/recap)を確認してください。

統計とRecapは「自分の全部の端末」も対象にできます。会員であること、動作中のRemote Access、同じオーナーのTailscale端末が必要です。条件を満たさない場合はローカルの記録を使います。オフライン端末のキャッシュや不完全な集計元は区別して表示します。`cockpit stats --year 2026 --devices all`でも同じ範囲を読めます。これらのコマンドは`--host`を受け付けず、このコンピューターで集計します。[統計リファレンス](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/stats)も確認してください。
