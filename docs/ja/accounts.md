<!-- Generated from tempi-tech/AGICockpit — do not edit directly. -->

# アカウントとAuto

複数のエージェントアカウントを分離して登録し、Auto、固定アカウント、実行中の切り替え、利用上限からの復旧を使う方法です。

> AGI Cockpit 5.7.3で2026-12-28に確認済み。 [公式ドキュメントを表示](https://agi-labo.com/tools/cockpit/docs/accounts)

AGI Cockpitのアカウントプロファイルは、同じエージェントプロバイダーへ複数のログインを分離して登録し、タスク、自動実行、Fleetごとに使い分ける機能です。Claude、Codex、Antigravity、Cursor、Qoder、Grok Buildに対応します。


Muse CodeはPC共通の一つのログイン（macOSではKeychain）、または設定の「ハーネス → Muse Code」に保存したMeta APIキーを使います。名前付きプロファイル、Auto、アカウント切り替えには対応せず、設定フォルダを変えてもログインを分離できません。認証方法と使用量の鮮度の制約は[エージェントとモデル](https://agi-labo.com/tools/cockpit/docs/agents-and-models)を参照してください。

新しいタスクのアカウント一覧には、サインインのないデフォルト候補を表示しません。Claudeのサインイン状態は設定と会話の案内で共通です。サインイン後は状態を再確認してから続けます。

## デフォルトと名前付きプロファイルを区別する

各プロバイダーには既存環境を使うデフォルトアカウントがあり、`work`や`personal`などの名前付きプロファイルを追加できます。プロファイル名はCockpit内の選択名であり、AIサービス側のプラン名やメールアドレスではありません。

デフォルトアカウントは、Cockpitの起動時に継承した`CLAUDE_CONFIG_DIR`、`CODEX_HOME`、`GROK_HOME`、`CURSOR_CONFIG_DIR`（または`CURSOR_DATA_DIR`）、`QODER_CONFIG_DIR`を対応するエージェントの保存場所として使います。認証確認、使用量の取得、実行で同じ場所を参照します。名前付きプロファイルは専用の保存場所を維持します。

アカウントプロファイルはBrowser Identityと別です。アカウントプロファイルはタスクを実行するClaudeやCodexなどの認証を分離し、Browser Identityはアプリ内ブラウザーで開いたWebサイトのCookieやlocalStorageを分離します。

## プロファイルを作成してログインする

SettingsのAgentsから対象エージェントのアカウントプロファイルを追加し、そのプロファイルへログインします。CLIではプロバイダーを`--agent-type`で指定します。

```bash
cockpit accounts
cockpit accounts create work --agent-type codex
cockpit accounts login work --agent-type codex
cockpit accounts list --agent-type codex
```

### Claudeプロファイルの認証方式を選ぶ

設定の「ハーネス → Claude Code」で、名前付きプロファイルごとに「認証方式」を選べます。「Claude Code ログイン」はそのプロファイルのサブスクリプション認証を、「Anthropic API key」はそのプロファイル専用のキーを使います。変更はタスクを次に開始・再開するときから適用され、動作中のセッションは現在の認証を維持します。

方式を明示していないプロファイルは、Claude共通の認証設定を継承します。共通設定がAPIキー方式なら、継承したネイティブUIタスクは共通キーでデフォルトアカウントとして動きます。画面から専用キーを設定するには、一度「Claude Code ログイン」を選んでから「Anthropic API key」を選びます。デフォルトアカウントは引き続き共通設定を使います。

APIキー方式を明示したプロファイルには、次の制約があります。

- ネイティブUIのタスク、クルー、自動実行、Fleetでは明示的に選びます。ネイティブUIのAutoや利用上限からの自動復旧では選ばれず、キーが失敗してもサブスクリプション、共通キー、別アカウントへ切り替わりません。
- 開始前にキーを保存します。設定には未ログイン表示やサインインボタンの代わりに、保存済みなら「Anthropic API key」、未保存なら「API key 未設定」と表示します。保存時にキーが使えるかは検証しません。
- このプロファイルのサブスクリプション使用量は取得せず、API使用量や料金も表示しません。料金はそのAPIキーに対して発生します。
- ターミナルUIは、Autoと自動復旧を含め、そのプロファイルのClaude Codeログインを使い続けます。方式を変えてもClaude Codeからサインアウトしません。

既存のAutoタスクで現在のプロファイルをAPIキー方式へ変えると、次の開始・再接続・再試行でエラーになります。そのプロファイルを明示的に選ぶか、別アカウントを選んでください。保存された方式を認識できない場合も、ネイティブUIは開始しません。

```bash
cockpit accounts auth work --agent-type claude --mode api-key --key-file /secure/anthropic-key.txt
cockpit accounts auth work --agent-type claude --mode claude-code
cockpit accounts auth work --agent-type claude --mode inherit
cockpit accounts auth work --agent-type claude --reset-key
```

キーは`--stdin`か`--key-file`で渡し、引数やタスクの本文へ直接書かないでください。`auth`はローカルの名前付きClaudeプロファイルだけに対応します。キーはプロファイルごとに別の暗号化ストレージ項目へ保存します。名前を変えてもキーは維持され、プロファイルを削除すると専用キーも削除されます。キーだけを削除した場合はAPIキー方式が残るため、新しいキーを保存するまでネイティブUIは開始しません。

`accounts list`の`authMode`と`apiKeySet`で方式と保存状態を確認できます。`loggedIn`、`authState`、`authReason`は引き続きClaude Codeのログイン状態を表し、APIキーで実行できるかの判定ではありません。全オプションは[accounts Reference](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/accounts)を参照してください。

### プロファイル名を変更する

SettingsのAgentsでは、名前付きプロファイルの鉛筆ボタンから表示名を変更できます。CLIでは現在の名前またはプロファイルIDと新しい名前を指定します。

```bash
cockpit accounts rename work "Work (EU)" --agent-type codex
```

変更されるのは表示名だけです。プロファイルID、分離されたhome、保存済み認証情報、タスクと自動実行の割り当ては維持され、再ログインも不要です。実行中のタスクや自動実行が使っているプロファイルも変更できます。新しい名前は40文字以内で、空白だけ、制御文字、同じエージェント内の重複名、`default`、`auto`、`profile-`で始まる名前、既存のプロファイルIDは使用できません。デフォルトアカウントにはCockpitが所有するプロファイル名がないため変更できません。

Fleet YAMLの`account: <name>`だけは実行時に名前で解決します。Fleetが変更前の名前を使っている場合はYAMLも更新してください。更新しないと次のRunは開始前のアカウント確認で失敗します。

一覧にはプロバイダー、プロファイルID、名前、取得できる場合はメールアドレス、`authState`、利用状況、その取得時刻が表示されます。Grok Buildでは認証判断の理由を`authReason`でも確認できます。`authState`は、利用できる`ok`、認証情報が無効になった`expired`、認証情報がない`signed_out`を区別します。互換性のための`loggedIn`は`ok`のときだけ`true`です。`auth_required`は通常、再ログインが必要な状態です。ただしCursorの利用状況はCursor CLI自身のログインで取得しますが、利用状況の取得が拒否されただけではCLIのログインを無効と判定しません。CLIの認証情報が有効なら、タスク開始、Auto、Fleetで引き続き利用でき、利用状況画面から再ログインできます。認証情報がない場合やCLIの認証確認で期限切れと判定された場合は再ログインが必要です。利用状況の`unknown`または`error`は残量を取得できなかったことを示し、認証結果ではありません。認証情報が`authState: "ok"`なら、残量が判明しているアカウントより優先度を下げたうえで選択対象に残ります。期限切れまたはサインアウト済みのアカウントは、AutoとFleet開始前の確認で利用できません。

Grok Buildのaccess tokenは約6時間で期限切れになりますが、refresh tokenが保存されている場合は`authReason: expired_refreshable`、`authState: ok`となり、AutoとFleetの選択対象に残ります。モデル一覧や使用量の確認だけでは対話ログインやtoken更新を開始せず、使用量は更新まで`unknown`または古い値になります。次のタスク開始時にGrok CLIが更新を試みます。ネットワーク障害は`network_failure`として再ログイン扱いにせず、refresh tokenが拒否された`refresh_refused`、refresh tokenがない`expired_without_refresh`、またはプロバイダーが認証を拒否した`provider_rejected`では再ログインが必要です。

デフォルトアカウントのメールアドレスを取得できるエージェントでは、アカウント切り替えメニューのdefault行とSettingsのエージェント認証欄に表示されます。名前付きプロファイルのアドレスをdefaultへ流用しません。アドレス未提供、未ログイン、取得失敗も別の状態として表示されるため、認証状態の確認に使えます。

Codexの利用状況とレート制限は、承認を要求しないread-only sandboxでCodex CLIのapp serverから取得します。この取得経路はCodex CLI 0.153に対応しています。

Antigravityのログインは公式の `agy acp --login` に任せ、認証と資格情報の保存はagy自身が管理します。Cockpitは資格情報の内容を読まず、更新、コピー、再投入もしません。追加プロファイルはmacOSだけで利用でき、起動前に専用Keychainが検索順の先頭にあることを確認します。WindowsとLinuxはOSのkeyringが共有されるため、既定アカウントのみ対応します。既存プロファイルは残り、明示的な名前変更と削除ができます。追加プロファイルの実ログインとWindows/Linuxの実ACP動作は未検証です。

Claudeのデフォルトアカウントでは、現在の認証情報の所有者を確認できた場合、そのメールアドレスを設定・使用量・タスク作成・会話のアカウント表示へ反映します。確認できない場合は既存のアカウント記録を使うことがあり、表示だけで現在の所有者を確認できたとは限りません。利用前に対象アカウントを確認してください。

### 追加アカウントの資格情報の保存

5.2.1以降、追加のCodexアカウントごとに保存先を選びます。`auth.json`が残っているアカウントはファイル保存を使うため、ChatGPTでの既存のサインインを継続できます。OSの保管庫に対応する環境では、ファイルがなくなった後はkeyringを使います。Secret ServiceやKWalletがないLinuxではファイル保存を維持し、デフォルトアカウントは自身の設定に従います。ChatGPTのサインインが自動で保管庫へ移ったことを意味しません。5.2.2では、OSの保管庫に対応する環境で、ファイル保存のままサインインしている追加アカウントの行に、保管庫へ移すための再サインインを案内します。サインインし直すと保管庫へ移ります。追加アカウントのファイルにあるAPIキーはCodexのログインコマンドを通じて移します。追加アカウントの削除前にはサインアウトを確認し、確認できなければアカウントとフォルダを残します。

macOSの追加Antigravityアカウントは個別のKeychainにGoogleトークンを保持し、そのKeychainのパスワードをCockpitがOSの安全な保存先に保管します。以前のパスワードファイルは、同じパスワードが保管庫にあると確認してから削除します。保管庫が読めない時は既存データを保持します。古いCockpitへ戻すとそのKeychainを開けなくなる場合があり、その場合は古い版でアカウントを削除して追加し直してください。Codexも古い版では再サインインが必要になり、ファイルに保存される場合があります。この版へ戻した後は再サインインしてください。移行の詳細は[アカウントのリファレンス](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/accounts)を参照してください。

## サインインの通知に対応する

Claude Code、Codex、Antigravity、Cursor、Qoder、Grok Buildのプロファイルでサインイン切れを検出すると、デスクトップ通知とアプリ内の案内を表示します。すべてのプロファイルが未認証でタスクを作成できない場合も、サインインが必要なことを案内します。対象エージェントと、該当する場合はプロファイル名を確認し、「サインイン」から設定の「ハーネス」を開いて、そのアカウントへサインインしてください。再試行前に`cockpit accounts list --agent-type <type>`で`authState: ok`を確認できます。

同じ状態の通知は繰り返しません。再サインインに成功すると案内が消え、次の期限切れには再び通知します。利用枠の取得エラーだけを認証切れとは扱いません。AGIラボ会員としてのサインインは別です。[account Reference](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/account)を参照してください。

## 利用枠の残量を確認する

Antigravityの使用量はDesktopまたはPWAの使用量パネルを開いた時だけ、`agy -p "/usage" --output-format json` で確認します。アカウント一覧、CLI、自動更新、アカウント選択ではキャッシュまたは不明を表示します。出力形式が未対応の場合や取得失敗時は不明のままです。非公開API、言語サーバー、履歴への問い合わせで補いません。Agyが返す「Gemini Models」「Claude and GPT models」などのモデルグループごとに、取得できた5時間・週の残量とリセット時刻を表示します。同じグループ内のモデルは利用枠を共有します。コマンドの出力はAgy 1.5.11で確認されており、未対応のバージョンでは不明になる場合があります。開いているパネルの更新はキャッシュを使うため、再問い合わせには閉じて開き直してください。agyの `/usage` でも確認できます。

Antigravityが未使用の枠を残量100%・リセット時刻なしで返した場合も表示するため、未使用の5時間の制限も週の制限と並びます。その枠にはリセットまでのカウントダウンを表示せず、未使用枠だけでサインイン済みとは判定しません。一部使用済みでリセット時刻がない枠や、リセット時刻が過ぎた枠は省略します。制限に達した時の案内には、対象のモデルグループと時間枠を表示します。

Desktopで「使用量」を開くと、取得できたプロバイダー・アカウントごとの利用枠を比較できます。各利用枠はリングの下に残量をパーセントで表示します。利用枠にポインターを合わせるか選択すると、アカウント、利用枠、リセット時刻を確認できます。時刻が取得できた場合は、リセットまでの残り時間も表示されます。詳細には取得元と最終更新も表示されます。「使用量を更新」で再取得してください。取得値が不明な枠、認証エラー、残量ではなく観測状態を示す行、Cockpit Agentの残高表示では、実在しない割合を作らずパーセントを表示しません。

5時間枠がないプランのClaudeアカウントでも、週次やモデル別など、プロバイダーが提供する使用量枠を表示します。その場合、CLIの`usage.fiveHour`は省略されます。Autoは存在する枠で残量を評価し、5時間枠がないことを使用量の枯渇として扱いません。

Claudeが利用枠リセットを返した場合、Desktopの各Claudeアカウントに未使用の合計回数を表示し、詳細を開くとリセットごとの残り回数、名称、失効日を確認できます。CLIでは`cockpit usage`または`cockpit accounts list --agent-type claude`の`limitResetsAvailable`と`limitResets`で同じ情報を読み取れます。停止中または期限切れの付与は数えません。項目がない場合は対象外、未提供、または読み取れない状態であり、残り0回ではありません。0はClaudeが対象アカウントに未使用リセットがないと明示した場合だけ表示されます。Cockpitからこのリセットを使用する操作はありません。

Claudeの追加利用が有効で、今月の利用額を取得できた場合、DesktopとPWAの使用量には**今月の追加利用**として利用額と月間上限を同じ通貨で表示します。上限がない場合は**上限なし**と表示します。CLIでは`extraUsage.usedCredits`、`extraUsage.monthlyLimit`、`extraUsage.currency`を確認できます。項目がないことを利用額0と判断しないでください。この金額は通常の5時間・週・モデル別利用枠、購入済み残高、利用枠リセットとは別です。

CodexがChatGPTアカウントの購入クレジット残高を返した場合、使用量画面は**クレジット残高**として金額または**クレジット無制限**を表示します。CLIでは`cockpit usage`と`cockpit accounts list --agent-type codex`の`usage.credits`で同じ値を確認できます。購入クレジットがない場合とCodexが残高を返さなかった場合はどちらもこの項目を省略するため、項目がないことを残高0とは判断しないでください。購入クレジットは、現在のレート制限を解除するリセットクレジットとは別で、`cockpit usage reset`では消費されません。

DesktopとPWAの新しいタスク画面では、選択中のエージェントとアカウントに対応する同じ利用枠を作成前に確認できます。固定アカウントではそのプロファイルを表示します。Autoではdefaultを代用表示せず、実行時と同じ選択方法で候補になったアカウントを「Auto · アカウント名」として表示します。

使い切った利用枠も残量0%として表示されます。不明な値は取得できない状態として表示され、リセット時刻が不明な場合は残り時間を表示しません。認証や取得の状態を確認してから、アカウントの利用枠を使い切ったか判断してください。プロバイダーの利用枠は会話コンテキストの使用量とは別です。

未使用のClaude利用枠リセットがある場合、詳細から[Claudeの利用上限設定](https://claude.ai/settings/usage)を開けます。ブラウザーでログイン中のClaudeアカウントが対象になるため、リセットを使う前に確認してください。Cockpit自体がClaudeのリセットを消費する操作ではありません。

### 使用量画面からログインする

認証が必要なアカウントには、使用量カードにそのアカウントの**ログイン**または**再ログイン**操作が表示されます。プロバイダーのログイン手順に従ってください。処理中は「ログイン中...」と表示され、重複して開始できません。認証に成功すると、認証状態と使用量情報が更新されます。使用量の取得エラーだけでは、ログインが必要とも残量がゼロとも判断できません。

カードではアカウントと利用枠をまとめて確認できます。測定できない値を利用枠の枯渇と解釈せず、利用枠の詳細を開いて取得元やリセット時刻を確認してください。

### Codexのリセットクレジットを使う

`cockpit usage`は読み取り専用で、Codexのリセットクレジットと有効期限を表示します。一つのCodexアカウントで現在のレート制限枠を解除する場合は、クレジットを明示的に使います。

```bash
cockpit usage reset --agent-type codex --account work --confirm
```

リセットクレジットは獲得数が有限で、有効期限があります。使用は取り消しも返金もできないため、`--confirm`が必須です。`--account`を省略するとdefaultアカウントを対象にします。結果は`reset`、`nothingToReset`、`alreadyRedeemed`、`noCredit`を区別し、クレジットを消費するのは`reset`だけです。自動復旧へ組み込む前に[`cockpit usage` Reference](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/usage)を確認してください。

## Autoを使う

Claude、Codex、Grok Build、Cursor、Qoderでは、新しいタスク、自動実行、Fleetの既定は**Auto**です。Antigravityは固定アカウントを使い、省略または従来の `auto` 指定は既定アカウントに固定します。自動ローテーションや利用上限からの自動復旧は行いません。別のAntigravityアカウントを使う場合は手動で選びます。

Autoは、短い利用枠を含むすべての枠に残量があることを確認したうえで、最も遅くリセットされる利用枠をアカウント間の比較基準にします。その長期枠について、リセットまでの1分あたりに残っている割合が大きいアカウントを優先するため、期限が近く未使用分の多い週単位などの枠を先に活用できます。短い枠はアカウントを今すぐ利用できるかの判定に使い、長期枠の優先順位を上書きしません。

Autoで開始したタスクが利用上限や対応するプラン制限へ到達すると、利用可能な別アカウントを選び、保存済みセッションを移して処理を続けます。Claudeの利用クレジット枯渇とCodexのワークスペースクレジット枯渇も復旧対象です。別アカウントがない、利用状況を確認できない場合は、理由を表示して待機します。Autoは待機中も、各アカウントの次の既知のリセット時刻、利用状況の再取得時、Cockpit起動後に再確認し、同じエージェントの別のサインイン済みアカウントで利用枠が回復すると切り替えられます。利用状況が不明なだけでは利用可能と判断しません。切り替えや再開に失敗した場合も理由を表示します。固定アカウントはそのアカウントのリセットを待ちます。続行は後述の設定と1回だけの試行上限に従います。認証切れは容量回復では直らないため、再ログインが必要です。

自動実行は実行のたびにAutoを解決し直します。Fleetは並列ノードで利用可能なアカウントを分散し、同じ一件へ集中しすぎないようにします。ただし、実際に同時実行できる量は各サービスの契約、利用上限、マシンの資源に従います。

### 利用上限の対象を確認する

通常の会話で利用上限に言及しただけでは、実行アカウントの上限として扱いません。別のエージェントを起動したツールの出力も、実行中のタスクのアカウント上限とは区別します。たとえばCodexタスクが起動したClaude Codeの上限はClaudeの通知として表示し、Codexのアカウントを切り替える理由にはしません。

Codexの上限表示では、対象アカウントと利用枠、判明しているリセット時刻を確認できます。プロバイダーが利用枠を指定しなかった場合は、その旨を表示します。`cockpit task get <id>`の`usageLimitAttribution`でも対象を確認でき、明示的なプロバイダーエラーの情報をキャッシュ済み使用量より優先します。

Terminal UIとTerminalでは、Cockpitの利用上限バナーを会話の上へ重ねません。対象CLIが出力した上限メッセージと、`cockpit task get <id>`の`waitingReason`、リセット時刻、`usageLimitAttribution`を確認してください。利用上限の検出、待機状態、Autoによるアカウント復旧は引き続き動作しますが、Cockpit固有のアカウント切替説明と切替ボタンはターミナル面には表示されません。

## 固定アカウントを選ぶ

監査、顧客、請求、データ分離などの理由で実行先を固定する場合は、タスク作成時にプロファイル名を選びます。CLIでは`--account`を指定します。

```bash
cockpit task create --instruction "変更をレビューして" --directory /path/to/repo --agent-type codex --account work
cockpit autorun create --name "Daily review" --instruction "変更をレビューして" --directory /path/to/repo --agent-type codex --account work --type cron --expression "0 9 * * *"
```

固定アカウントは利用上限に達しても別アカウントへ自動切り替えしません。自動実行が保存した固定プロファイルを利用できなくなった場合、Cockpitは別のアカウントへ無言で置き換えず、自動実行を無効にして「要確認」を表示します。

## 実行中のタスクを切り替える

```bash
cockpit task account <task-id>
cockpit task account <task-id> work
cockpit task account <task-id> default
```

Claude、Codex、Grok Build、Antigravity、Cursor、Qoderでは、実行中タスクのアカウントを切り替えられます。Cockpitは現在のセッションを停止し、保存済み会話を対象プロファイルへ移して同じタスクを再開します。回答の生成中やタスク開始直後は切り替えられない場合があるため、タスクが入力を受け取れる状態になってから実行します。

移行元の会話がない、処理中、読み取れない、または曖昧な場合は安全側で失敗します。切り替え先プロファイルに異なる履歴がある場合は、その履歴をアーカイブとして残してから進行中の会話を引き継ぎます。切り替え先に同じ会話またはより新しい会話がある場合も、無言で上書きせず通知します。

利用上限で停止したタスクは、切り替え後に追加指示を送って続行します。Autoが切り替えを処理している途中は、Fleetノードも実行中のまま待ち、復旧できなかった場合だけ`interrupted`になります。切り替えは過去のプロバイダー側会話や請求を統合する操作ではありません。

Codexでは、`sessions`内の年・月・日のフォルダーがリンクになっていても、リンク先の進行中の履歴を探します。`archived_sessions`と、移行元・切り替え先の保管済み履歴へ向かうリンクは、切り替えに使う進行中の履歴から除外します。保管済み履歴に触れないことを確認できない場合は、切り替えを拒否します。この操作で保管済み履歴を復元したり上書きしたりはしません。

## Crewのアカウントを選ぶ

Crewの会話の入力欄から、実行アカウントやAutoを選べます。CLIでは`cockpit crew update <crewId> --account <名前|default|auto>`を使います。回答中の切り替えはターン終了後に反映され、会話・キュー・チャット接続を保ちます。Autoが利用上限から復旧すると、Crewのキューを通じて続きを実行します。エージェントを変更した場合、Autoは維持し、固定アカウントは新しいエージェントのdefaultへ戻ります。アカウントを適用できない間はメッセージの配達を止め、`cockpit crew get <crew>`の`account.error`に理由を表示します。同じアカウント設定をもう一度指定して再試行できます。

利用上限の「別のエージェントで続ける」では、選んだアカウントで使えるモデルを確認します。Crewには対応するエージェントだけを提示します。Crewのエージェント切り替えは新しいセッションで始まり、以前の会話全体は引き継ぎません。状態を確認して続行する通知をキューの先頭へ入れます。確認が20秒を超えた場合は、その切り替えを受け付けません。

Crewが利用上限で停止すると、AskのDM送信先に選ばれたDiscord・Slack・Chatworkのオーナーは、利用可能な別アカウント（Autoを使っていない場合）、利用可能なアカウントがある対応エージェント、リセット待ちから続行方法を選べます。操作できるのは現在のオーナーだけです。選択肢が利用できない、または停止状態が変わった場合はCockpitで選び直してください。プロバイダーの上限を回避する操作ではなく、エージェントの変更は前述のとおり新しいセッションで始まります。

## Antigravityからサインアウトする

`cockpit accounts logout`はAntigravityだけに対応します。`--confirm`を付けない実行は、Keychainまたはkeyringの項目とtoken fileを含む対象、共有状態、影響範囲を表示するpreviewで、何も変更しません。内容を確認してから同じコマンドへ`--confirm`を付けます。

```bash
cockpit accounts logout work --agent-type antigravity
cockpit accounts logout work --agent-type antigravity --confirm
```

名前付きプロファイルのlogoutは、そのプロファイルの保存場所だけを対象にし、ホストログインを変更しません。defaultアカウントのlogoutはホストのAntigravity認証を消すため、その共有ログインを利用しているほかのプロファイルや、通常のterminalから起動したAgyもサインアウトします。Windows、Linux、またはmacOSでプロファイルKeychainを利用できない状態では、profileのpreviewが実際の共有認証を`sharedCredential`として示し、defaultアカウント側のlogout手順を案内します。Cockpitが自動でlogoutすることはありません。

既存のAntigravityプロファイルから自動でログアウトすることはありません。旧Cockpitのログインで作成したプロファイルには再ログインを案内します。macOSで `cockpit accounts logout <profile> --agent-type antigravity` の対象を確認し、`--confirm` で実行した後に `cockpit accounts login <profile> --agent-type antigravity` を使ってください。既定アカウントの移行は不要です。

Cockpitのplaceholder識別用fingerprintがない既存プロファイルのKeychain項目は、ログインを確認できない状態として扱います。metadataだけでは未ログインのplaceholderと区別できないため、項目を残したまま、ログインの根拠には使いません。Cockpitからそのプロファイルにログインすると、Agyを起動する直前に項目の今のmetadataを基準として記録するため、ログインに成功すれば認識されます。キャンセルや失敗で終わったログインでは、ログアウト中のままです。上記の明示的なプロファイルlogoutと再ログインの手順も使えます。資格情報の内容は読み取りません。

ログアウトのプレビューには、未確認・未ログインの既存プロファイル項目も表示します。明示的に確認するとplaceholderの識別情報を作り直します。キャンセルすれば書き込みは行いません。プロファイルのログアウト対象にホストの項目が追加されることはありません。

## アカウントのモデル一覧を取得・更新する

`cockpit accounts models <name|id|default> --agent-type <agent>`で指定アカウントのモデル一覧を取得し、`--refresh`を付けると再取得して保存します。Claude、Codex、Grok Build、Antigravity、Cursor、Qoderに対応し、省略時はClaudeです。`auto`は指定できません。

```bash
cockpit accounts models default --agent-type codex
cockpit accounts models work --agent-type antigravity --refresh
```

タスクや選択中のモデルは変更しません。`--refresh`なしでは有効なキャッシュを使い、必要な場合は再試行間隔に従ってモデル取得を待ちます。サインイン済み（またはClaudeのAPIキー設定済み）のアカウントが必要で、ログイン画面は開きません。取得失敗時は以前の一覧を保持してエラーを返し、組み込みの代替候補を取得済みモデルとしては返しません。認証確認・取得・保存を含め最大180秒かかります。エラーと権限の詳細は[アカウントのリファレンス](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/accounts)を参照してください。

## プロファイルを削除する

```bash
cockpit accounts remove work --agent-type codex --confirm
```

デフォルトアカウントは削除できません。名前付きプロファイルの削除には確認が必要で、タスクまたは自動実行が使用中の場合は拒否されます。先に対象タスクや自動実行をAuto、default、別のプロファイルへ変更してください。削除するとそのプロファイル固有の認証と保存データを再利用できなくなるため、対象のプロバイダーと名前を確認します。

Desktopでは使用中のタスクを一覧にし、各タスクを開く・アカウント変更・完了・削除してからプロファイル削除を再試行できます。タスク削除では履歴や作業場所を失う場合があるため、必要な成果を先に保存してください。クルーのタスクもこの一覧からアカウントを変更できます。メイン会話はクルーのアカウント、別セッションはそのセッションのアカウントを変更します。ターン実行中は終了後に切り替わり、適用までは使用中のままです。完了・削除はクルー側で操作します。タスク削除に失敗した場合は一覧に残します。自動実行が使っている場合は別途変更が必要です。

CLIは`account_in_use`と`details.tasks`（ID・名前）を返します。未完了で、保存されたアカウントがそのプロファイルなら使用中です。Autoが選んだ場合も含みます。アカウント変更・完了・削除を[タスクの操作範囲](https://agi-labo.com/tools/cockpit/docs/security-and-data#完了と削除を確認する)に従って行い、プロファイル削除を再試行してください。

エージェントごとの対応差は[エージェントとモデル](https://agi-labo.com/tools/cockpit/docs/agents-and-models)、タスク停止後の操作は[タスク詳細](https://agi-labo.com/tools/cockpit/docs/task-details)、正確なCLI契約は[`cockpit accounts` Reference](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/accounts)、認証データの境界は[セキュリティとデータ](https://agi-labo.com/tools/cockpit/docs/security-and-data)を参照してください。

## 利用の上限が戻った後に続ける

設定の「ハーネス」→「共通設定」の「利用の上限が戻ったら自動で続ける」は初期状態でオンです。利用できる量が戻ると、止まったターンを同じエージェントとアカウントで1回だけ続けます。順番待ちのメッセージを先に送ります。再び上限に達した場合は、Cockpitを再起動しても、新しいメッセージを送るまで自動で続けません。オフにすると手動で続けられます。通常のキュー配信は続きます。

承認待ち、未回答のAsk、一時停止したキュー、停止したクルー、契約プランの制限は、この設定では再開しません。CLIでは`cockpit settings get agents.usageLimitAutoResumeEnabled`で読み、`cockpit settings set agents.usageLimitAutoResumeEnabled false`でオフにできます。

## AGIラボのアカウントを確認する

アカウントのメニューに「AGIラボ会員」「無料のアカウント」、または会員資格を確認できなかった状態を表示します。確認できないことは、無料アカウントという意味ではありません。これはCockpitの会員資格であり、ClaudeやCodexなどのAIアカウントのプランや残り使用量とは別です。
