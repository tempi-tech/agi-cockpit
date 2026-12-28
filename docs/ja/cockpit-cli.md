<!-- Generated from tempi-tech/AGICockpit — do not edit directly. -->

# cockpit CLI

AIエージェントと利用者がcockpit CLIからタスク、Ask、ブラウザー、App Surface、自動実行、Fleet、Hooks、設定を安全に操作する方法を説明します。

> AGI Cockpit 5.7.3で2026-12-28に確認済み。 [公式ドキュメントを表示](https://agi-labo.com/tools/cockpit/docs/cockpit-cli)

`cockpit`は、AIエージェントと利用者が実行中のAGI Cockpitを操作するための正式なCLIです。タスク、確認、成果表示、ブラウザー、App Surface、自動実行、Fleet、Hooks、設定を、同じ状態と権限境界で扱います。

## セットアップと接続

初回セットアップまたは画面左下のアプリメニューにある「セットアップ」からCLIをインストールします。macOSとLinuxではシェルのPATH、WindowsではユーザーPATHへランチャーが追加されます。状態は次で確認できます。

macOSとLinuxのインストールとアンインストールは、Cockpitが管理するブロックだけを変更します。それ以外のシェル設定、既存の`PATH`行、空行、行末は維持されます。`~/.agi-tools/bin`がすでに利用者管理の`PATH`へ含まれる場合は、シェル設定を書き換えません。

```bash
cockpit setup status
cockpit doctor
cockpit help
```

Cockpitから起動したタスクには、正しいローカルインスタンスと呼び出し元タスクの接続情報が渡されます。別インスタンスへ誤送信しそうな場合は`instance_mismatch`で停止し、接続不能時に別のローカルインスタンスへ自動で切り替えません。

接続先を環境変数で明示する場合は、そのコマンドが必要とする接続情報を揃えてください。たとえば`task`、`accounts`、`doctor`には`AGI_COCKPIT_TASK_PORT`と`AGI_COCKPIT_TASK_TOKEN`が必要です。明示した接続先がCLIのruntimeファイルとは別のインスタンスで、必要な値が不足している場合、不足分をそのruntimeファイルから補わず、送信前に`instance_mismatch`で停止します。file IPCも明示された`AGI_COCKPIT_IPC_DIR`だけを使います。データディレクトリを変更したCockpitへ接続する場合は、そのディレクトリの`master/bin/cockpit`を使うと、portやtokenを手動指定せずに接続できます。詳しくは[接続先の選択](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/transport#choosing-the-local-instance)を参照してください。

ローカルCLIは認証付きloopbackへ先に接続し、sandboxがloopbackまたはプロセス確認を制限している場合は、同じCockpitが渡したディレクトリのfile IPCへ自動で切り替えます。file IPCは一つのrequest IDを一度だけ書き、同じ応答を待つため、`task create`や`task send`を再送して重複実行しません。権限拡張は不要です。

`cockpit doctor`は`pidVisibility`、`transports.loopback`、`transports.fileIpc`、`effectiveTransport`を返します。終了コード7は、利用可能な両方の経路で認証できなかったことを示します。権限エラーと推測して再実行せず、失敗理由と対象instanceを確認してください。

タスクlistenerが初回起動中または復旧中の場合、task、talk、HTML、side-panelなどのコマンドは、共有する20秒の認証期限内でlistenerの準備を待ちます。portが変わっても、PID、token、IPC directoryが同じinstanceであると確認できる場合だけ新しいportへ追従し、古いportへ資格情報を送信しません。期限内に復旧しなければ終了コード7で失敗するため、`cockpit doctor`で`listenerState`と経路ごとの理由を確認してから同じコマンドを再実行してください。

## JSON結果を確認する

すべてのコマンドはJSONを返します。成功は`ok: true`、失敗は`ok: false`と`error`を持ち、安定したエラーでは`code`も返ります。終了コードだけでなく、`ok`、`code`、対象ID、状態、検証フィールドを確認します。

Cockpitから起動したタスクでは、CLIのエラーメッセージがアプリの表示言語に従います。表示言語を変更した場合は、その後に起動するタスクから新しい言語が使われます。自動処理では翻訳された`error`本文ではなく、利用できる場合は安定した`code`で分岐してください。

`--json`はすべてのコマンドで一貫して受け付けます。長い指示、Markdown、引用、バッククォート、`$`を含む内容はシェル引数へ埋め込まず、`--stdin`または`--instruction-file`、`--text-file`を使います。

値が必要なオプションで値を省略した場合や、次の引数が`--`で始まる場合は、要求を送信する前にエラーになります。未対応のオプション、大文字・小文字が異なるオプション名、余分な位置引数も、接続先の解決やリクエストの送信前に拒否します。タスク名には`--name`を使い、Ask用の`--title`は使えません。引用符で指定した空文字列は値として扱いますが、操作ごとの検証で拒否される場合があります。

BashとPowerShellの読み取り結果とエラーは、同じJSON形式で扱えます。成功した空の一覧は結果がないことを示します。シェル固有の表示ではなく、JSONと終了コードで判断してください。接続と失敗時の詳細は[接続リファレンス](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/transport)を参照してください。

BashとPowerShellはどちらもHTTPエラー時にCockpitのJSON本文を返して非ゼロで終了します。失敗やwaitのタイムアウトを含むローカル応答には接続先の`instance`が付き、`--host`のリモート応答にはこのローカルの項目は付きません。作業場所の登録・作成・整理では、末尾の空白を含めてフォルダパスをそのまま渡してください。

先頭が`--`の値は引用符で囲んでも別のオプションとして扱われる場合があります。対応するファイルまたは標準入力のオプションを使ってください。PowerShellの`system-prompt add --prompt`は、そのような値も直接受け付けます。文字コードと応答の詳細は[transport Reference](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/transport)を参照してください。

## Windowsで実行する

PowerShellの`cockpit`ランチャーは、応答をUTF-8として読み取り、成功・失敗ともJSONを一行だけ出力します。HTTPエラーではサーバーのJSON本文と`code`を維持し、JSONではないHTTPエラーには`http_error`、予期しない失敗には`unexpected_error`を付けます。PowerShellのエラー表示を解析せず、ほかのOSと同じくJSONの`ok`、`code`、`error`を確認できます。

`--stdin`はPowerShellのパイプ入力を受け取ります。PowerShellがファイルを文字列へ変換してからCLIへ渡すため、`Get-Content`では文字コードを明示してください。複数の文字列は改行で結合されます。ファイル本文をそのまま渡す必要がある場合は、対応する`--*-file`オプションを使います。空のパイプ入力は`stdin_no_input`で失敗します。

```powershell
Get-Content report.html -Raw -Encoding UTF8 | cockpit html show --stdin --title "週次レポート"
```

日本語などの非ASCII文字を含む引数とパイプ入力は、Windows PowerShell 5.1でもUTF-8で渡します。PowerShellでファイルを読む場合は、引き続き`-Encoding UTF8`を指定してください。

Windows版CLIの内部処理にNode.jsを別途インストールする必要はありません。ランチャーはAGI Cockpitの実行ファイルをランタイムとして使い、アプリを閉じている場合もインストール済みのMicrosoft Store版を検出できます。`cockpit doctor`の`nodeRuntime`で、実際に使った`path`と`source`を確認できます。利用可能なランタイムがない場合は`node_runtime_unavailable`、ランタイムがJSONを返さない場合は`node_runtime_failed`になります。

## タスクを起動して監督する

単発作成には`task create`、別タスクを起動して最初の報告まで待つ場合は`task run`を使います。`turn_complete`は一つの応答ターンが終わったことを示し、タスク全体の完了ではありません。親子タスク、レポート、追加指示、完了の流れは[タスク管理（CLI）](https://agi-labo.com/tools/cockpit/docs/task-management)を参照してください。

`cockpit task list --parent <id>`で親と子の状態を軽量に確認できます。`--recursive`で全子孫、`--all`で完了済みも対象にします。現在はすべての一覧が既定で軽量summaryとなり、会話やモデル設定を省略して、応答全体にsnapshot時刻の`generatedAt`を返します。詳細は`--full`で取得します。一覧は1ページずつで、既定はsummaryが100件、詳細が20件です。`--limit`は1〜200を指定できます。`page.hasMore`が`true`の間は、同じ条件に`--cursor <page.nextCursor>`を付けて続きを取得してください。`--all`も全状態を対象にするだけでページ制限はなくなりません。1回で全件が返る前提の自動処理は更新してください。[タスク管理](https://agi-labo.com/tools/cockpit/docs/task-management#状態と待機理由を読む)に移行の詳細があります。

AGIラボ会員としてサインインしているローカルCockpitでは、`task create|run --smart-routing`が登録済み方針からエージェント、モデル、推論レベルと、未指定の場合は作業場所を選びます。`cockpit settings`では`smartRouting.enabled`と`smartRouting.policy`を読み書きでき、新規タスク画面と同じアカウント別設定を扱います。方針の複数行入力には`--stdin`または`--file`を使います。`--smart-routing`は`--host`と、選択対象を手動で固定するオプションには対応しません。手順と失敗条件は[タスク管理（CLI）](https://agi-labo.com/tools/cockpit/docs/task-management#スマートルーティングで作成する)を参照してください。

```bash
cockpit task run --instruction "Review the change" --directory /path/to/repo
cockpit task wait <task-id> --since <report-seq>
cockpit task send <task-id> --text "Continue" --media ./evidence.png --wait
cockpit task retry-start <task-id>
cockpit task goal start <task-id> --objective-file goal.md
```

作成時の表示モードは対応エージェントで`--ui-mode visual|terminal`、作成時と追加指示のローカル添付は繰り返し指定できる`--media`で設定します。`retry-start`は起動失敗、`resume`は停止済みプロセス、`reconnect`は既存ビジュアルセッションへの再接続に使い分けます。Goal対応中のビジュアルタスクだけが`goal start`を受け付けます。

`readyForNextPrompt`がfalseの確認待ちタスクへ新しい指示を重ねず、`waitingReason`を確認します。`permission`や`question`は進行中の確認、`usage_limit`はアカウント復旧、`needsResume`はプロセス再開が必要な状態です。

`task get`の`turnRequests`で保留中のツール承認や質問を確認し、`task approve`、`deny`、`answer`で対象へ応答できます。`task cancel`はタスクを残して現在のターンだけを中断し、`compact`は会話を圧縮します。`task clear --confirm`は会話を破棄するため、対象タスクと必要な履歴を確認してから実行します。`task approval-mode`は、そのタスクの承認モードを読み取りまたは変更します。対応範囲と手順は[タスク管理（CLI）](https://agi-labo.com/tools/cockpit/docs/task-management)を参照してください。

タスクの完了と削除は異なります。CLIの`task complete`は既定でGit Worktreeを削除し、維持する場合は`--keep-worktree`が必要です。削除や一括操作の前に対象IDと保存すべき成果を確認してください。

## Ask、display、HTMLを使い分ける

`cockpit ask`は人の回答を待ち、回答後に同じタスクを再開します。`cockpit display`は情報を前面表示するだけで回答を待ちません。`cockpit html`は生成したHTML Surfaceをタスクへ保存します。表示には、`--title`かHTMLの`<title>`による題名が必要です（ないと`html_title_required`）。

Askを作成した後は、そのターンを終了して回答を待ちます。回答をpollしたり、回答に依存する処理を続けたりしません。Askへの回答はOSや外部サービスの実行権限そのものではありません。

## ブラウザーとApp Surfaceを操作する

Webページは`cockpit browser`、起動済みAndroidまたはiOS Simulatorは`cockpit app`を使います。ブラウザーではIdentityを確認し、クリックや送信にはURL、テキスト、要素状態、通信などの事後条件を付けます。App Surfaceではアクセシビリティラベルを優先し、操作後に新しいsnapshotまたは期待条件を確認します。

外部リンク、ファイルアップロード、物理端末、秘密入力には追加の安全境界があります。配送済みの入力を確認せず再送すると二重操作になる可能性があります。

`cockpit secret request`は、DesktopまたはHTTPS接続のPWAへ、指定したブラウザーのパスワード欄、タスクの管理対象ターミナル、またはCrewの接続トークン入力先へ一度だけ入力する依頼を作ります。CLIは目的と入力先を指定し、`status`と`cancel`で状態を扱いますが、値を受け取る引数、標準入力、取得コマンドはありません。値は利用者がCockpitの画面へ入力します。成功と失敗の応答には接続先の`instance`が含まれ、失敗時は固定の`code`と説明用の`error`を返します。自動処理は翻訳される説明文ではなく`code`で分岐し、再送前に`instance`と失敗理由を確認してください。利用条件と境界は[セキュリティとデータ](https://agi-labo.com/tools/cockpit/docs/security-and-data#パスワードを一度だけ入力する)、正確なコードと復旧方法は[`cockpit secret`リファレンス](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/secret)を参照してください。

クルーの接続情報を依頼する時は、`cockpit crew list`でIDを確認し、`cockpit secret request --to crew --crew <crewId> --platform discord`のように指定します。クルー名は使えません。

実践手順は[cockpit browser](https://agi-labo.com/tools/cockpit/docs/browser)、[Browser Identity](https://agi-labo.com/tools/cockpit/docs/browser-identities)、[App Surface](https://agi-labo.com/tools/cockpit/docs/app-surface)を参照してください。

## 自動実行とFleetを使う

`cockpit autorun`は一度、間隔、cronで新規タスクを起動するか、既存タスクへ指示を送ります。会員確認は作成時だけでなく実行時にも行われます。保存済みのランタイム設定を利用できなくなった場合、別設定へ無言で切り替えず自動実行を無効にします。

`cockpit fleet`は依存関係付きの複数タスクをRunとして実行します。YAMLの検証、gate、再試行、再開、Runタイトル、各ノードの進捗を扱います。完了・失敗・停止・一時停止したRunでは、`complete-tasks --dry-run`で対象を確認してから残るタスクをまとめて完了できます。単純な定期起動には自動実行、依存する複数処理にはFleetを使います。実践手順は[Fleet](https://agi-labo.com/tools/cockpit/docs/fleet)、全構文は[`cockpit fleet` Reference](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/fleet)を参照してください。

## CLIからAGIラボへサインインする

`cockpit account`は会員機能を使うためのローカルのAGIラボ認証、`cockpit accounts`はエージェントのプロファイルを管理します。

```bash
cockpit account status
cockpit account login
```

`login`はブラウザーで認証を開き、完了を待たずに戻ります。ブラウザーで承認してから`status`を確認してください。`login --print-url`はブラウザーを開かずURLを返します。同じコンピューターで30分以内に完了し、再度開始すると前の要求を置き換えます。`--host`には対応せず、tokenは返しません。クルーのlogin・logoutはオーナーのメッセージで始まったターンだけ利用でき、クルーの子タスクでは拒否します。状態、権限、エラーは[account Reference](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/account)を参照してください。

## 認証情報とCockpitプロバイダーを設定する

名前付きエージェントアカウントの表示名は、現在の名前またはプロファイルIDを指定して変更できます。

```bash
cockpit accounts rename work "Work (EU)" --agent-type codex
```

変更されるのは表示名だけで、ID、認証情報、タスクと自動実行の割り当ては維持されます。defaultアカウントは変更できません。Fleet YAMLは実行時に`account: <name>`を名前で解決するため、変更前の名前を参照するFleetも更新してください。名前の制約と画面からの操作は[アカウントとAuto](https://agi-labo.com/tools/cockpit/docs/accounts#プロファイル名を変更する)を参照してください。

`cockpit settings`はOpenRouter、OpenCode Go、OpenCode Zen、AnthropicのAPIキーを暗号化ストレージへ保存・削除できます。キーはコマンド引数へ書かず、`--stdin`または`--key-file`だけで渡します。取得結果は設定の有無だけを返し、値は返しません。

```bash
cockpit settings set agents.credential.openrouter --stdin
cockpit settings reset agents.credential.openrouter
cockpit settings set agents.provider.cockpit openrouter
```

Cockpit Agentのプロバイダーは`openrouter`、`opencode-go`、`opencode`、`lmstudio`から選べます。キーを必要とするプロバイダーは、対応する認証情報が保存済みの場合だけ選択または既定値へリセットできます。これらの設定はローカルCockpitだけを対象にします。

`cockpit settings refresh-models lmstudio`は、保存済みのLM Studio URLを使ってキャッシュを迂回し、新しいモデル一覧を読み取ります。モデルを起動、停止、再読み込みせず、設定値も変更しません。接続できない場合は`validation_unavailable`を返します。

## Hooksでイベントに反応する

`cockpit hooks`は、タスク完了、Ask、自動実行、Fleet、アプリの起動・終了、ホットキーをきっかけにローカルの処理を実行します。登録・テスト・対象の絞り込みと、設定画面での管理は[Hooks](https://agi-labo.com/tools/cockpit/docs/hooks)を参照してください。全イベント、オプション、実行結果は[`cockpit hooks` Reference](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/hooks)にあります。

## 使用量を確認し、Codexの利用枠をリセットする

`cockpit usage`は対応プロバイダーとアカウントの使用量を読み取ります。Codexのリセットクレジットと有効期限も表示しますが、読み取りだけでは消費しません。`cockpit usage reset --agent-type codex [--account <name>] --confirm`は、有限のクレジットを一つ消費して、そのアカウントの現在のレート制限枠を解除します。取り消しも返金もできないため、`--confirm`を付ける前に対象アカウントと残数を確認してください。結果と終了コードは[`cockpit usage` Reference](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/usage)を参照してください。

## ローカルとリモートを区別する

`cockpit devices`は、この端末と、同じtailnet上でCockpitのhealth checkに応答した端末をOS付きで一覧にします。Tailscale上でonlineでもCockpitが応答しない端末は一覧に含まれず、`diagnostics.unreachable`に理由が表示されます。Tailscaleがofflineまたはaddress未取得の端末は`diagnostics.notProbed`へ集計されるため、空の`devices`だけでほかのCockpitがないと判断しないでください。`cockpit devices self`は探索せず、この端末とaliasだけを返します。

対応する`task`、`autorun`、`accounts`、`fleet`、`hooks`コマンドは、`--host`でdeviceのhostまたは保存済みaliasを指定できます。`ask list`、`ask answer`、`ask close`もリモートに対応しますが、Askの作成とrelay設定はローカル専用です。browser、App Surface、display、settings、usage、updateなど、host指定に対応しない操作はローカルのCockpitだけを対象にします。

リモート制御は、同じtailnetで、Tailscaleの所有者が同じコンピューターからならtokenなしで使えます。それ以外の接続はペアリング済みBearer tokenを使います。接続先がTailscale限定の場合、Tailscale peerでもloopbackでもない接続は拒否されます。ファイルパスとディレクトリは接続先コンピューターで解決されます。リモート応答にはdevice identityが含まれ、ローカルfile IPCへfallbackしません。 ただし、リモートの`cockpit ask answer`はloopbackや同じ所有者のTailscale端末でもペアリング済みtokenが必須です。[Askの認証手順](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/ask)を参照してください。

Remote Accessの停止、Identityデータの消去、アカウント削除、CLIアンインストールなどは明示的な確認フラグを要求します。フラグがあることを実行許可の代わりにせず、利用者の指示と正確な対象を確認してください。

### デバイス名で接続先を選ぶ

リモート操作に対応するコマンドの`--host`には、エイリアス・ホスト名・アドレスに加えて、`cockpit devices`に表示されるデバイス名を指定できます。エイリアス、デバイス名の順で解決します。同じ名前の端末がある場合は、一意なエイリアスまたは完全なホスト名を使ってください。端末一覧を取得できない場合や一致しない場合は、指定値をホスト名として使います。リモート接続に失敗しても、この端末への操作には切り替えません。アドレス形式と認証は[タスクの接続リファレンス](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/task)を参照してください。

## ほかのコンピューターのクルーを確認して依頼する

`crew list|get|status|invite-url|channels|groups|send`と`project list|get`は、`--host <host|alias>`でほかのコンピューターを指定できます。リモートの`crew status`にはクルーIDまたは名前が必要で、`invite-url`の`--open`は使えません。それ以外のクルー・プロジェクト操作はローカル専用です。

```bash
cockpit crew list --host studio
cockpit crew status <crew> --host studio
cockpit project list --host studio
cockpit crew send <crew> --host studio --text "最新のビルドを確認してください"
```

要求はローカルのCockpitを経由します。両方がタグ付きでない端末で、Tailscaleの所有者が判別でき、同じ所有者である必要があります。接続先ではCockpitを起動し、Remote Accessをオンにしてください。ペアリング済みtokenだけではこの中継を認証できず、`--host`に自分自身は指定できません。応答には`instance`の代わりに接続先の`device`を含み、パスは接続先のものです。

クルーの読み取り制限は認証済みの呼び出し元にも適用します。クルーの子タスクは、ほかのクルーを概要一覧で確認できますが、詳細は読めません。リモート送信は本文と送信元情報を届け、添付は送りません。受信したクルーは、送信元のクルーIDと端末を指定した`crew send --host`で返信でき、返信先でもRemote Accessをオンにする必要があります。権限とエラーの詳細は[クルーのリファレンス](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/crew#crews-on-another-computer)を参照してください。

## コマンド別Reference

以下のReferenceは`electron/cockpit-docs/help`からビルド時に自動生成され、アプリ内の`cockpit help [topic]`と同じ正本を使います。Creative workflowsは公式ガイドの対象外ですが、CLI正本の正確性を保つため、既存の関連コマンドも生成Referenceには含まれます。

## ヘルプと設定を開く

トピックを付けない`cockpit help`はコマンド一覧を表示します。行き先を付けない`cockpit open`は設定を開きます。v5.4.0ではWindowsのPowerShell CLIでも、この引数なしの形で実行できます。macOSではアプリメニューの「AGI Cockpit」→「設定…」からも設定を開けます。
