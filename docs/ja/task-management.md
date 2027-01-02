<!-- Generated from tempi-tech/AGICockpit — do not edit directly. -->

# タスク管理（CLI）

cockpit taskでタスクを作成・委任し、状態とレポートを確認して、追加指示、再開、完了まで安全に管理する方法を説明します。

> AGI Cockpit 5.7.8で2027-01-02に確認済み。 [公式ドキュメントを表示](https://agi-labo.com/tools/cockpit/docs/task-management)

`cockpit task`は、AIエージェントや利用者がCockpitのタスクを作成し、状態を読み、次の指示を送り、結果を回収するためのCLIです。一件の仕事を別タスクへ委任する場合は、このページの流れを使います。依存関係付きの処理をYAMLで再利用する場合は[Fleet](https://agi-labo.com/tools/cockpit/docs/fleet)を選びます。

## createとrunを使い分ける

| 目的 | コマンド | 戻り方 |
| --- | --- | --- |
| タスクを作成してIDを受け取る | `cockpit task create` | 作成結果をすぐ返す |
| タスクを作成し、最初のレポートまで待つ | `cockpit task run` | 最初の停止点、エラー、完了で返す |
| シェルコマンドだけを実行する | `cockpit task create --agent-type terminal --command "..."` | Terminalタスクを作成する |

別タスクの結果が次の判断に必要なら`run`を使います。作成後すぐ別の作業へ進み、あとで一覧から確認するなら`create`を使います。

```bash
cockpit task run \
  --instruction "変更を調査し、原因と確認結果を報告してください" \
  --directory /path/to/repo \
  --agent-type codex
```

長い指示、Markdown、引用、バッククォート、`$`を含む指示はシェル引数へ埋め込まず、`--stdin`または`--instruction-file`で渡します。

```bash
cockpit task run --instruction-file instruction.md \
  --directory /path/to/repo \
  --agent-type codex
```

`create`が成功すると、作成した`taskId`と実際に選ばれたアカウントが返ります。`run`も、タスク作成後に最初のレポート取得がタイムアウトまたは待機エラーになった場合は、`ok: true`と`data.taskId`を保持して返します。この場合、タスクはすでに存在するため同じ指示を再実行せず、返されたIDで`task get`または`task wait`を使ってください。`ok: false`はタスク作成自体の失敗を示します。

## スマートルーティングで作成する

AGIラボ会員としてCockpitへサインインしている場合は、`create`または`run`へ`--smart-routing`を追加すると、登録済みのルーティング方針と指示からエージェント、モデル、推論レベルを自動選択できます。`--directory`と`--project`をどちらも省略すると、新規タスク画面の「自動」と同じ候補から作業場所も選びます。どちらかを指定すると作業場所だけを固定し、その中で実行条件を選びます。作成された外部エージェントのタスクはネイティブUIとAutoアカウントを使います。

```bash
cockpit task run \
  --instruction-file instruction.md \
  --smart-routing

cockpit task create \
  --instruction "このリポジトリのテスト失敗を調査してください" \
  --directory /path/to/repo \
  --smart-routing
```

候補は、この端末でインストール済みかつオンになっているエージェントと、取得できたモデルに限られます。TerminalとCreative Studioは選びません。`--smart-routing`はエージェント、モデル、推論レベルを選ぶため、これらを固定するオプションやアカウント、UIモード、system prompt、分岐元などとは併用できません。`--worktree`を使う場合は`--directory`または`--project`で作業場所を固定してください。方針とサインインはこの端末に属するため、`--host`には対応しません。

選択前にモデル取得を最大20秒、ルーティングを最大25秒待つ場合があります。選択に失敗した場合は固定のエラー`code`を返し、タスクを作成しません。成功時は`data.smartRouting`とタスク本体のフィールドで、選ばれたエージェント、モデル、推論レベル、必要な場合は作業場所を確認できます。正確な競合オプションとエラーコードは[`cockpit task`リファレンス](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/task#smart-routing)を参照してください。

## 作成応答が失われた場合

`task create`と`task run`は作成ごとに一意の作成キーを送り、送信後に接続が切れた場合は、同じキーですでに作成されたタスクを先に照合します。見つかったタスクは`data.replayed: true`と同じ`taskId`で返るため、応答だけが失われても重複作成しません。未作成とCockpitが確認できた場合だけ同じキーで作成を再試行します。

`task_create_interrupted`はタスクが作成されていないことを確認済みで、同じコマンドを再実行できます。`task_create_outcome_unknown`は結果を確認できず、タスクが存在する可能性を示します。この場合は新しく作成する前に`cockpit task list`を確認してください。作成キーの記録は実行中のCockpitが10分間保持するため、アプリの再起動後は同じキーでも既存タスクを照合できません。

通常はCLIがUUIDを生成します。外部処理と対応づける場合だけ、英数字と`.`、`_`、`:`、`-`からなる1〜128文字を`--create-key`へ指定できます。同じ呼び出し元から同じキーを再送すると同じタスクを返します。

```bash
cockpit task create \
  --instruction "公開状態を確認してください" \
  --directory /path/to/repo \
  --create-key deploy-2026-09-05-1
```

## プロジェクト、作業フォルダ、実行設定を決める

`--project <id|name>`でタスクをプロジェクトへ割り当てます。`--directory`を省略すると、そのプロジェクトのプライマリフォルダから開始します。`--directory`も指定する場合は、そのプロジェクトに登録済みのフォルダでなければなりません。`--project`を省略した場合は、作業フォルダに基づくプロジェクト規則で自動的に割り当てます。通常のタスクやクルーからCLIで子タスクを作り、作業場所を指定しない場合は、親と同じ作業フォルダと、まだ存在する親のプロジェクトを引き継ぎます。別のコピーは作りません。明示的なフォルダ、プロジェクト、Worktree、一時ワークスペースの指定があれば、その作業場所を使います。Master AgentとCreative Studioの親からは、この継承を行いません。継承する親がなければ、どのプロジェクトにも属さないOSの一時フォルダで始まります。

呼び出し元を確認できない、親フォルダがない、リンクされたWorktreeであるかその確認ができない、クルーのホームに役割の`AGENTS.md`が残っている、ホームを読めない場合は、`parent_workplace_unavailable`で継承を拒否します。別の場所へ自動で切り替えず、明示的なフォルダか`--worktree`を指定するよう案内します。

エージェント、UIモード、モデル、推論レベル、アカウント、承認モード、Browser Identityはタスクごとの実行条件です。Claude Code、Codex、Antigravity、Cursor、Qoder、Grok Buildでは、`--ui-mode visual`または`--ui-mode terminal`で作成時の表示モードを指定できます。Cockpit AgentとTerminalはUIモードを切り替えられません。対応しない組み合わせはエラーになり、無言で別設定へ切り替わりません。特に外部サイトを扱うタスクでは、必要なログイン状態を持つBrowser Identityを明示します。

CodexのネイティブUIでは`--service-tier standard|fast|ultrafast`を指定できます。`fast`と`ultrafast`は、選択したモデルがそのtierを提示する場合だけ有効です。

`--approval-mode`には`supervised`、`accept-edits`、`auto`、`full-access`を指定できます。Cockpit AgentとネイティブUIのエージェントで、そのタスクだけの既定値を上書きします。ターミナルUIとTerminalタスクは対応しません。

`auto`（自動審査）はClaude、Codex、Grok Build、AntigravityのネイティブUIで利用でき、エージェント自身がコマンドや編集を審査します。通常の操作を許可し、危険な操作を止めるか、人の承認へ回します。質問やAskには回答しません。ほかのエージェントは`auto`を受け付けません。Claudeでは変更が即時に、Codexでは次のターンから適用されます。Grok Buildは待機中のセッションを再起動して会話を保持しますが、処理中や承認・質問待ちの変更は拒否します。ClaudeやCodexでモデル・アカウント・組織の制約により自動審査が使えない場合は、実際のモードを表示してチャットで通知します。Grok Buildの実行モードは読み戻せないため、この確認の対象外です。フルアクセスへ自動的に切り替わることはありません。

Antigravityの自動審査は `agy acp --sandbox` とACPの `auto` を使います。非対応・切替拒否・確認不能の場合は警告して監視ありへ戻し、フルアクセスへ広げません。承認要求は人へ渡します。実測範囲と未確認点は[エージェントとモデル](https://agi-labo.com/tools/cockpit/docs/agents-and-models)を参照してください。

```bash
cockpit task create \
  --instruction "管理画面の公開状態を確認してください" \
  --directory /path/to/repo \
  --agent-type codex \
  --ui-mode visual \
  --media ./expected-screen.png \
  --browser-identity work
```

`--media`はローカルファイルをCockpitの管理領域へコピーして最初の指示へ添付します。最大8件、1件512MB、JSONは25MB、合計1GBまでです。リモートURLと、選んだエージェントが直接受け取れないファイル種別は拒否されます。元ファイルは移動も削除もされません。

## プロジェクトを作成し、タスクを移動する

```bash
cockpit project create --name "Shop" --folder ~/repos/shop-web --folder ~/repos/shop-api
cockpit project update Shop --primary-folder ~/repos/shop-api
cockpit task project <task-id> Shop
cockpit task project <task-id>
```

`cockpit project`はDesktopとPWAに表示される同じプロジェクトを管理します。先頭のフォルダがプライマリです。`--folder`なしでプロジェクトを作ると、Cockpitが空の管理フォルダを用意します。更新ではフォルダの追加・削除・置換・並べ替えができ、プロジェクトを削除してもフォルダは残り、タスクは「プロジェクトなし」へ移ります。

`cockpit task project <task-id> <id|name>`は、タスクとすべての子タスクを移動します。新しいプロジェクトのフォルダは、エージェントセッションが次に開始するときに反映されます。Master AgentとCreative Studioのタスクは移動できません。同じ名前のプロジェクトが複数ある場合は、`cockpit project list`で確認したIDを使います。

## 親子タスクを作る

タスク内から作成したタスクは、既定で呼び出し元の子タスクになります。別の親を明示する場合は`--parent-task-id`、親なしの独立したタスクを作る場合は`--top-level`を使います。`task create`と`task run`の両方で指定でき、省略した場合は従来どおり呼び出し元が親になります。

```bash
cockpit task create --top-level --instruction "プロジェクトのバックログを管理してください"
cockpit task run --top-level --instruction "プロジェクトを独立してレビューしてください"
```

`--top-level`と`--parent-task-id`は同時に指定できません。空文字や空白のみの親IDは拒否されます。親なしで作る場合は`--top-level`を使ってください。作成元の監査情報（`createdByTaskId`）は親子関係（`parentMasterId`）とは独立して保持されます。Hooksでもトップレベルとして扱われ、`--no-child`に一致し、`--child`には一致しません。ピン留めする場合は作成後に既存の`task pin <task-id>`を使います。作成時の自動ピン留めは行いません。

親子関係はタスク一覧と子タスクパネルの階層を作りますが、結果配送の契約ではありません。

子タスクが停止点へ達しても、親が自動的に全成果を受け取るとは限りません。親側は`task run`の返り値、`task wait`、または`task get`から必要なレポートを読み、差分、テスト、URLなど依頼した証拠を確認します。

## タスクメニューから子タスクを削除する

DesktopとPWAでは、子タスクを持つタスクのメニューから子タスクを一括削除できます。確認すると、さらに下の階層にある子タスクも含めて削除し、親タスクは残します。キャンセルすると削除しません。実行前に子タスクの階層全体を確認してください。

## 状態と待機理由を読む

```bash
cockpit task list
cockpit task list --status waiting_confirmation
cockpit task list --parent <task-id>
cockpit task list --parent <task-id> --recursive --all
cockpit task list --summary
cockpit task get <task-id> --turns 3 --max-lines 500
```

`--parent`は指定した親自身と直接の子を、`--recursive`を加えるとすべての子孫を返します。完了済みは既定で除外されるため、含める場合は`--all`、完了済みだけなら`--status completed`を指定します。`--directory`と`--name`でさらに絞り込めます。絞り込みで親が非表示でも、再帰探索はその階層を通過します。存在しない親は`task_not_found`、`--parent`のない`--recursive`は入力エラーです。

`task list`は親指定も含め、既定で軽量summaryを返します。`--summary`は同じ形式を明示し、`--full`は詳細な一覧を要求します。両方の併用は`option_conflict`で拒否されます。summaryは`id`、`name`、`status`、`stopReason`、`hasPendingAsk`、`parentMasterId`、`directory`、`projectId`、`agentType`、作成・更新時刻だけを返します。どのプロジェクトにも属さない場合、`projectId`は`null`です。応答全体の`generatedAt`でsnapshot時刻を確認できます。指示、会話、report、model設定、device情報は含まれないため、詳細が必要なタスクだけ`task get`で読みます。

v4.140.0から、一覧はすべて作成日時の新しい順にページ単位で返します。既定の件数はsummaryが100件、`--full`が20件です。`--limit`は1〜200を指定でき、JSONの容量制限でそれより少なくなる場合もあります。従来の`data`配列を読み、`page.hasMore`が`true`なら同じコマンドに`--cursor <page.nextCursor>`を付け、`false`まで繰り返してください。CLIは次ページを自動取得しません。`--all`も全状態を対象にするだけで、1ページを返します。一度の一覧で全件を得る前提の自動処理は、カーソルをたどるよう変更してください。

```bash
cockpit task list --all --limit 100
cockpit task list --all --limit 100 --cursor <nextCursor>
cockpit task list --full
```

次ページでも絞り込み、形式、件数を変えないでください。変更するとカーソルは無効になります。最初のページの後に作成されたタスクは、新たに一覧を取得すると含まれます。ページ取得に未対応の古い接続先では`task_list_pages_unsupported`になります。全件取得に戻さず、接続先を更新してください。1件の詳細が容量制限を超える場合は`task get`で読みます。応答形式と制限は[task Reference](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/task#pages)を参照してください。

| フィールド | 判断 |
| --- | --- |
| `running` | 実行中。待つか、必要な場合だけ追加指示を検討する |
| `waiting_confirmation` | 入力待ち。`waitingReason`と`readyForNextPrompt`を確認する |
| `completed` | プロセスが終了した状態。成果確認が終わった意味ではない |
| `error` | 起動または実行に失敗。`errorMessage`と直近の会話を読む |
| `startFailed: true` | エージェントの起動に失敗。同じタスクで再試行できる |
| `needsResume: true` | プロセスが止まっているため、同じタスクを再開できる |

`waitingReason`が`permission`または`question`なら、エージェント内の確認が続いています。`readyForNextPrompt`がfalseの間に別の指示を重ねません。`usage_limit`なら利用できるアカウントとリセット時刻を確認します。

通常・summaryの`task list`、`task get`、`task wait`のタスクsnapshotは、共通の`stopReason`を返します。値は`approval`、`turn_ended`、`usage_limit`、`question`、`terminal_prompt`、`runtime_error`、`unknown`です。実行中・完了後は`null`です。`turn_ended`はタスク全体の完了ではなく、1ターンの終了を示します。確かな記録がなければ`unknown`になり、セッションIDだけでは終了と判断しません。`hasPendingAsk`は承認要求とは独立しています。

承認待ち・質問待ち（未回答のAskを含む）には、`task get`の`attentionWait`が`reason`（`approval`または`question`）と開始時刻`since`を返します。記録開始前からの待機は`since: null`です。同じ待機中は時刻を保ち、待機が終わると項目がなくなります。

## 起動に失敗したタスクを再試行する

`startFailed: true`のタスクは、新しいタスクを作らず`retry-start`で起動をやり直せます。既定では保存された最初の指示またはTerminalコマンドを再利用します。入力を置き換える場合だけ、新しい本文を渡します。

```bash
cockpit task retry-start <task-id>
cockpit task retry-start <task-id> --instruction-file retry.md
cockpit task retry-start <task-id> --directory /path/to/folder
```

`--directory`は、まだセッションを開始していない単独タスクだけで、再試行前に既存の作業フォルダへ変更します。子タスク、Master Agent、分岐タスク、Worktree、Creative Studio、既存セッションでは利用できません。存在しないフォルダは自動作成せず、変更したタスクは新しいフォルダを含むプロジェクトへ割り当て直します。保存済みの指示と添付は維持します。

`retry-start`は起動失敗専用です。停止済みのタスクには`resume`、既存のビジュアルセッションへ再接続する場合は`reconnect`を使います。完了済み、実行中、または起動失敗以外のタスクは再試行できません。

## 保留中の承認と質問に応答する

Cockpit Agentで承認一覧の取得に失敗すると、`task get`に`permissionsWarning`が付きます。その場合、`permissions`と`turnRequests`内の承認情報は受け取り済みのものに限られ、空でも承認待ちがないとは判断できません。`readyForNextPrompt`は`false`のままです。表示された承認へ回答するか、`task cancel`でターンを停止します。一部しか確認できない場合、`approve`・`deny`・`answer`の成功結果は`remaining`の代わりに`warning`を返します。

`task get`の`turnRequests`には、実行環境が現在保持しているツール承認と構造化質問だけが表示されます。判断前に`requestId`、`kind`、`requestType`、操作内容を示す`detail`を確認します。質問にはID、選択肢、複数選択と自由入力の可否も含まれます。

```bash
cockpit task get <task-id>
cockpit task approve <task-id>
cockpit task approve <task-id> --scope always
cockpit task deny <task-id>
cockpit task answer <task-id> --text "選択肢A"
```

`approve`の既定は今回だけの許可です。`--scope always`は同種の判断を記憶するため、範囲を理解した場合だけ使います。複数のリクエストがある場合は`--request <request-id>`で対象を固定できます。`deny`は範囲や理由を受け取らないため、拒否理由も伝える場合は拒否後に`task send`で説明します。

複数質問には質問順に`--text`を一つずつ渡します。質問IDを固定する場合や複数選択には、質問ごとに`--question <question-id>`と一つ以上の`--choice`を使います。回答数、質問ID、単一・複数選択、選択肢は送信前に検証されます。

```bash
cockpit task answer <task-id> --text "はい" --text "ステージング"
cockpit task answer <task-id> \
  --question checks --choice lint --choice tests \
  --question deploy --choice staging
```

`task answer`は実行中エージェント自身の質問へ回答します。人へ判断を委ねる[Cockpit Ask](https://agi-labo.com/tools/cockpit/docs/ask)へ代理回答する`cockpit ask answer`とは別の操作です。

## レポートを順番に受け取る

`task run`と`task wait`が返す`report.seq`はタスクごとに増加します。処理済みの番号を`--since`へ渡すと、同じレポートを重複処理せず次のレポートを待てます。

```bash
cockpit task wait <task-id> --since <last-seq> --timeout 110
```

`timeout: true`はタスク失敗ではありません。現在状態を必要に応じて確認し、同じ`--since`から待機を続けます。短い間隔で`task get`を繰り返す代わりに、継続監視には`task wait`を使います。

子タスクの承認待ち開始と解除も、`approvalEvent: approval_waiting`または`approval_resolved`のレポートを追加し、親タスクの永続キューへ通知します。親が実行中なら次の入力が可能になったときに届けます。まだキューで待っている通知は、同じ子の新しい承認通知に置き換わるため、実行中だった親には、その子の最新の承認の状態だけが届きます。レポートにはすべての移り変わりが残ります。完了済み・存在しない親は再開しません。同じ状態の再保存では重複通知しません。通常の成果レポートは引き続き親が取得します。

`approval_resolved`は待機の解除を示し、承認された、成功した、という意味ではありません。中断、エラー、利用上限、完了による解除も含みます。複数の承認要求があれば最後の1件が解消するまで承認待ちが続きます。通知は要求を自動承認せず、権限やモデル、親のエージェント切替予約も変更しません。

`approvalEvent`を受け取ったら成果として扱わず、その`seq`を指定した`task wait <task-id> --since <seq>`で待機を続けます。エラー・完了へ移る際の解除通知は直前の非終端状態を保持し、実際のエラー・完了内容は通常レポートが返します。現在の状態は`task get`で確認します。Fleetは承認通知を自動で読み飛ばして成果を待ち続けます。

Terminalタスクを`--command`で開始すると、コマンド終了時に終了コード`exitCode`と出力の末尾を一度だけ報告します。出力が途切れただけでは終了と判断しません。サーバーなどの長時間コマンドでは`task run`や`task wait`が通常のタイムアウトになるため、稼働中の出力は`task get`で確認してください。実行中は`terminalCommandRunId`、レポートでは`commandRunId`で実行を識別します。アプリの再起動後は終了コード不明として報告する場合があります。シェルやコマンドによって終了を捕捉できず、ターミナル終了まで報告しない場合の条件は[Delegate And Wait](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/task#delegate-and-wait-preferred)を参照してください。

## 追加指示を送る

タスクが次の指示を受け取れる状態なら`task send`を使います。そのターンのレポートまで必要な場合は`--wait`を付けます。

```bash
cockpit task send <task-id> --text "失敗したテストだけ修正し、再実行してください" \
  --media ./failure.png \
  --wait
```

複数行の指示は`--stdin`または`--text-file`で渡します。`task send`の`--media`にも作成時と同じ件数、サイズ、ローカルファイル、エージェント対応範囲が適用されます。確認画面に対してEnterを送るだけなら、本文を付けず`cockpit task send <task-id>`を実行します。送信前に`waitingReason`を読み、質問への回答なのか、ツール許可なのか、通常の追加指示なのかを区別してください。

ターミナル形式でエージェントが動いていないタスクへの送信は、`task_not_running`（終了コード1、`details.use`は`task resume`）で失敗し、何も送りません。`cockpit task resume <task-id>`の後に送り直します。`--host`でも同じです。完了済みタスクは再開できず、同じエラーコードでも`details`は付きません。`task_not_found`はタスク自体が存在しない場合です。ネイティブUIとCockpit Agentのタスクは、送信時に自動で再接続します。

## キューをオーナーとして操作する

オーナーはタスクの外のシェルから、キューの一覧と、対象メッセージの編集・削除・即時送信を操作できます。

```bash
cockpit task queue <task-id>
cockpit task queue <task-id> edit <item-id> --text-file revised-message.txt
cockpit task queue <task-id> remove <item-id>
cockpit task queue <task-id> send-now <item-id>
```

編集できるのはエージェントやCockpitから届いたメッセージです。本文を変えるとオーナーのメッセージとして届け、添付と送信元の表示を残し、「オーナーが編集」と表示します。同じ本文の保存では権限を変えません。自分の通常メッセージはアプリで編集してください。送信開始前のAsk回答は`remove`で取り下げ、Askを空欄で開き直せます。CLIの`edit`は`ask_answer_not_editable`を返すため、元の回答を下書きへ戻す場合はアプリの「編集」を使います。送信中・送信済み・送信結果が未確認の回答と端末接続の承認は取り下げられません。Discord・Slack・Chatworkのメッセージは編集・即時送信できません。削除しても送信元には通知しません。

通常のオーナータスクを含むすべてのタスク認証、Crew、その子タスクからの操作は`owner_only`（403）で拒否します。エージェントからキューは操作できません。`--host`も未対応です。承認や質問への回答待ちではCLIの`send-now`は`queue_action_refused`を返すため、先に回答するか、アプリの確認画面で待機を取り消してください。適用条件とエラーは[task Reference](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/task#queue)を参照してください。

## 会話の大きさを確認する

タスク内で `cockpit task context` を実行すると、現在の会話についてエージェントが最後に報告したトークン数（`usedTokens`）、上限（`maxTokens`）、使用率（`usageRatio`、0.5なら50%）、記録時刻（`recordedAt`）を確認できます。別のタスクを調べる時、タスク外から実行する時、または `--host` を使う時は `cockpit task context <id>` と指定します。

クルーの会話はセッションごとに集計し、サブエージェントの使用量は含めません。圧縮後の最初の報告を待っている場合など、値が不明な項目は `null` です。画面上の推定値は使いません。

## ターンと会話をCLIから管理する

```bash
cockpit task cancel <task-id>
cockpit task compact <task-id>
cockpit task clear <task-id> --confirm
cockpit task approval-mode <task-id>
cockpit task approval-mode <task-id> accept-edits
```

`cancel`は実行中のターンだけを停止し、タスクと会話を残します。`compact`は会話を圧縮します。`clear`は会話と最初の指示を破棄して新しい会話を始めるため、`--confirm`が必須です。リセットは、そのタスクを開いているすべてのDesktopとPWAへ反映されます。実行元以外の画面では、入力途中の本文、添付、キューを保持します。

`compact`と`clear`は、実行中、ツール承認待ち、質問への回答待ちのターンでは`task_turn_in_flight`として拒否されます。ターンを完了するか、保留中の確認へ応答するか、先に`cancel`を実行してください。`approval-mode`はモードを省略すると現在値を読み、指定するとそのタスクだけを変更します。Cockpit Agentの実行中セッションを作成時より厳しいモードへ変えた場合は、完全な適用に新しい会話または新しいタスクが必要で、CLIの結果に`warning`が返ります。

対応範囲はエージェントとUIモードで異なります。

- Claude Code、Codex、Grok BuildのネイティブUI: すべてのターン管理コマンド
- Cursor、QoderのネイティブUI: `answer`以外
- AntigravityのネイティブUI: `cancel`、`compact`、`clear`、`approval-mode`
- Cockpit Agent: `approve`、`deny`、`answer`、`cancel`、`approval-mode`
- すべてのターミナルUIとTerminalタスク: 対応なし

対応しない組み合わせは終了コード1、現在の状態に合わない操作は終了コード3、Cockpitへ到達できない場合は終了コード7です。自動処理では、終了コードに加えてJSONの`code`と現在状態を確認してください。

## エージェントのGoalを開始する

ビジュアル実行環境が`goalCommandAvailable: true`を返すタスクでは、CLIから新しいGoalを開始できます。これは実行エージェントへ実際のターンとして送信されます。Cockpit Agent、Terminal UI、Terminalタスク、およびGoal未対応の実行環境では使えません。

```bash
cockpit task goal start <task-id> --objective "リリース確認を完了する"
cockpit task goal start <task-id> --objective-file goal.md
```

CLIはGoalの停止や消去には対応しません。開始後は`task get`、`task wait`、通常のターン操作で状態を監督します。

## ブロックされたCodexのGoalを再開する

チャット表示のCodexタスクでGoalがブロックされると、Desktopとモバイルの入力欄の上に「ゴールを再開」が表示されます。同じ会話・エージェントのスレッドで、目標、トークン予算、使用量を保持して同じGoalを続けます。新しいGoalを作成したり、完了済みタスクを復帰させたりする操作ではありません。

CLIでは`cockpit task goal resume <task-id>`を使います。再開できるのは利用者本人か、その依頼に沿って動くタスクです。クルーの自動ターン、所有者の依頼を継承していないクルーの子タスク、Hookからは再開できません。Goalがブロックされ、予算が残り、実行中のターンやエージェントの承認・質問待ちがないことが条件です。メモリ保護で停止した仕事をタスクから再開する場合は、利用者の同意後に`--confirm-memory-guard`を付けます。

Cockpitは同じGoalがactiveになったことを確認して成功を返します。次のターンが短い場合、応答時点ですでにblockedやcompleteへ変わっていることもあります。CLIの`turnStarted`が`false`なら、メッセージを送って続行してください。`task resume`は停止したセッションへの再接続、`task goal start`は新しい目標の開始であり、この操作とは異なります。

## アカウントとBrowser Identityを切り替える

利用上限などで続行できない場合、対応するエージェントではタスクのアカウントを切り替えられます。切り替え後、停止理由に応じて続行指示を送ります。

```bash
cockpit task account <task-id> work
```

Browser Identityの変更は、そのタスクの次のブラウザーセッションへ使う永続領域を切り替えます。CookieやlocalStorageをIdentity間でコピーしません。

```bash
cockpit task browser-identity <task-id> work
```

## 完了、再開、削除を区別する

| 操作 | 結果 |
| --- | --- |
| `task retry-start` | 起動に失敗したタスクを、保存された指示またはコマンドで再試行する |
| `task resume` | 停止したタスクを同じ履歴で再開する |
| `task complete` | プロセスを止めて完了へ移す。CLIではWorktreeを既定で削除する |
| `task complete <task-id> --keep-worktree` | Worktreeを残して完了へ移す |
| `task remove` | タスクとCockpit内の履歴を削除し、安全確認のもとでWorktreeも削除する |

完了や削除は、利用者が明示的に求めた場合だけ行います。差分、生成物、レポート、公開URLなど必要な成果を保存し、対象IDを再確認してから実行してください。

## 完了を判定する

タスク管理の完了は、表示上の状態だけでなく次を確認します。

- 依頼した成果と証拠をレポートまたは実ファイルから回収した
- 確認待ち、利用上限、エラー、タイムアウトを未解決のまま残していない
- 親タスクが子タスクの結果を必要な順序で統合した
- 外部公開や削除は承認された対象だけに行われた
- 作業場所を消す前に必要な変更を保存した

全構文は[`cockpit task` Reference](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/task)、画面上の確認は[タスク一覧](https://agi-labo.com/tools/cockpit/docs/tasks)と[タスク詳細](https://agi-labo.com/tools/cockpit/docs/task-details)を参照してください。
