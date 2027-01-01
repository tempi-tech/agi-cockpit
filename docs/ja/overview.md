<!-- Generated from tempi-tech/AGICockpit — do not edit directly. -->

# AGI Cockpitとは

AGI CockpitがどこでAIエージェントを動かし、タスク一覧とタスク詳細を通じて人の判断と成果確認をつなぐのかを説明します。

> AGI Cockpit 5.7.7で2027-01-01に確認済み。 [公式ドキュメントを表示](https://agi-labo.com/tools/cockpit/docs)

AGI Cockpitは、複数のAIエージェントへ仕事を渡し、進捗、判断要求、成果を一つの場所で監督するデスクトップアプリです。タスクを作るところから、結果を確認し、追加指示を送り、完了にするところまでを同じ作業単位で扱います。

プロジェクトは、一つ以上のフォルダを一つの名前でまとめる単位です。タスクはプロジェクトごとに整理され、各タスクは選択した一つの作業フォルダから開始します。対応するエージェントは、同じプロジェクトのほかのフォルダも利用できます。

## Cockpitが扱う仕事の流れ

1. プロジェクトを選択または作成し、作業フォルダと目的を設定する
2. 選択したAIエージェントを動かす
3. タスク一覧で、実行中、確認待ち、完了、エラーを見分ける
4. タスク詳細で会話、確認要求、差分、ファイル、Webページ、接続したアプリ画面などを確認する
5. 追加指示、Askへの回答、再開、完了のいずれかへ進む

Cockpitが仕事そのものをクラウドへ移すのではありません。エージェントのプロセスと作業ファイルはCockpitを実行しているコンピューター側にあり、利用するエージェントや外部サービスの通信条件はそれぞれの設定に従います。AGIラボのサインインと会員の確認、スマートルーティングの依頼、送ったフィードバック、組織図など、AGIラボへ送られる情報もあります。範囲は[セキュリティとデータ](https://agi-labo.com/tools/cockpit/docs/security-and-data)を参照してください。

アプリ内ブラウザーのログイン状態とサイトデータは、タスクまたは自動実行へ割り当てたBrowser Identityのローカル永続領域に保存されます。Identityごとに領域が分かれ、指定しないタスクと自動実行は従来のログイン状態を引き継ぐDefault Identityを使います。

## 4つの利用面

| 利用面 | 役割 | 主な利用者 |
| --- | --- | --- |
| Desktop | タスクの作成、一覧、詳細、設定、成果確認の中心 | 利用者 |
| エージェントプロセス | 指示を実行し、会話や変更をタスクへ返す | AIエージェント |
| PWA | 別端末からタスク、Ask、自動実行を確認・操作する | 利用者 |
| `cockpit` CLI | タスク、Ask、自動実行、ブラウザー、App SurfaceなどをCockpit経由で操作する | AIエージェントと利用者 |

タスクの並列管理・各エージェント・非推奨のMaster Agentなどのローカル機能は無料で、タスク数の上限もありません。無料の AGIラボのアカウントで使えます。クルーは無料で 3 体まで、4 体目からは AGIラボ会員です。Claude CodeやCodexなどを使う場合は、各エージェントの契約が別途必要です。AGIラボ会員（$20/月または$200/年、7日間無料トライアル付き）になると、自動実行、PWAによるリモートアクセス、スマートルーティング、クルーのChatwork・Google Chat・LINE・LINE WORKS接続、組織図が加わり、クルーの数の上限もなくなります。

## クルー（ベータ版）

クルーは、継続的な役割・記憶・専用フォルダを持つエージェントです。依頼を自分で進めたり、子タスクへ委任したりします。ベータ版のため、挙動や設定は変わる場合があります。

クルーの使い方は、[クルー](https://agi-labo.com/tools/cockpit/docs/crew-about)の章で画面の操作から順に説明しています。初めての人は[承認モードと権限](https://agi-labo.com/tools/cockpit/docs/crew-approval)を先に読んでください。

1. 作成画面で「タスク」ではなく「クルー」を選びます。プロジェクトまたは専用フォルダと、対応エージェントを選びます。Terminalではクルーを動かせません。
2. 役割を伝えるか、クルーからの質問に答えます。名前と役割の文（`CREW.md`）の案を確認し、合意してから保存させます。
3. Cockpit内から話しかけます。Discord・Slack・Chatwork・Google Chat・LINE・LINE WORKSへの接続は任意で、同じクルーを六つへ接続できます。Chatwork・Google Chat・LINE・LINE WORKSは会員向けです。Discordの場合はクルーの設定を開き、アプリを作成し、Cockpitの専用入力画面へbotトークンを入力して、サーバーへ招待します。Cockpitは**Message Content Intent**の自動有効化を試みます。できない場合はDeveloper Portalで有効にして保存し、再検証してください。エージェントは`cockpit crew connect <crewId> --platform discord --secure-input`で画面を開けますが、受け取るのは結果だけです。最後にDMを送り、ユーザーIDを確認してオーナーとして承認します。
4. 依頼を受ける前に、許可する人と場所を確認します。未許可の人のDMやメンションは承認待ちになり、最初の依頼に⏳を付けます。承認すると、その依頼を権限・場所・添付の取得可否などを再確認して届けます。待っている間のほかの発言は配送しません。停止中などで届けられない場合は、承認後にもう一度送ってもらってください。チャンネルごとに、メンション時・全発言・オフを選んで受け付ける場所を決めます。

許可したほかの人からの依頼も、オーナーのAIアカウントで動きます。サービスの利用条件を確認し、発言の扱いを参加者へ知らせてください。慎重な承認モードではオーナーがCockpitで回答するまで返信が止まることがあります。「フルアクセス」では確認なしにコマンド実行・編集ができます。専用フォルダやクルー用CLIの制限はsandboxではありません。ほかの人を接続する前に[セキュリティとデータ](https://agi-labo.com/tools/cockpit/docs/security-and-data#クルーの権限と保存データ)を確認してください。

「定期確認」は既定でオンです。ホストの現地時刻08:00〜23:00に、最後の会話の活動から30分経過後に動きます。受信・配送・応答完了・チャット送信で待ち時間を数え直します。たとえば10:22に応答が終われば、次回は10:52以降です。内部通知や進捗では延期しません。確認内容はホームの`HEARTBEAT.md`に記述し、設定では30〜240分を30分刻みで指定して時間帯も選べます。作業中・停止中・承認待ち・キュー待ち・再試行待ち・利用上限中や時間帯の外は飛ばします。クルーの「確かめることなし」の宣言が有効な間も省略できます。決まった指示を予定時刻に送る[自動実行](https://agi-labo.com/tools/cockpit/docs/autorun)とは別の機能です。

Discordから届いたメッセージは、エージェントが現在のターンへの割り込みに対応していれば、実行中のクルーにもその場で反映できます。承認や質問への回答待ちでは配送を待ちます。割り込まれたターンと新しい依頼のうち、より慎重な権限を維持します。人を追加するとDiscord表示名を取得しますが、許可済みチャンネルで初めてメンションした人も含め、アクセスの判断ではユーザーIDを確認してください。

クルー一覧の「…」メニューから名前や設定を変更でき、接続先のDiscordアプリ名も一覧に表示します。設定は最後に開いたタブを保持します。CLIでは`cockpit crew update <crewId> --icon <image>`でアイコン、`--project`、`--directory`、`--home`で作業場所を変更できます。場所を変えると会話を引き継いだ新しいセッションを開始します。オーナーの認証済みタスクからクルーの承認待ちや確認Askに対応でき、`cockpit crew post`でクルーとして投稿できます。投稿はそのアカウントから直ちに送信されるため、送信先と内容を確認してください。`cockpit crew history <crew> --link <Discord-message-URL>`では、アクセスできるメッセージと前後の会話を取得できます。正確なオプションと制限は[クルーのCLIリファレンス](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/crew)を参照してください。

クルー自身のセッションは、自動実行中もほかのクルーの設定・指示・話せる人・保留中の依頼・ミッションを参照できます。厳格モードでメンバーが関わるターンでは拒否します。ほかのクルーのチャット履歴や資格情報は取得できません。

Crewの接続設定は「Discord」「Slack」「Chatwork」「Google Chat」「LINE」「LINE WORKS」のタブで切り替えます。接続や許可する人・場所を変更する前に対象のチャットを選んでください。最後に選んだチャットは保持されます。AskのDM通知先の選択肢には各オーナーの送信先チャットを表示し、Discord・Slack・Chatwork・Google Chatの宛先を区別できます。LINEには、AskのDMを送りません。1通ごとに、LINE公式アカウントの月の通数に数えるプッシュメッセージになるためです。

### Slackへ接続する

Desktopでクルーの接続設定からSlackを選び、「Slack につなぐ」を押します。Cockpitは専用フォルダへ公式Slack CLIを用意します。表示された行をSlackのチャンネルまたは自分のDMへ送り、Slackの画面で許可して、表示されたコードをCockpitへ貼り付けます。行の有効期限は約1分です。期限切れなら新しい行を取得してください。ワークスペースによっては管理者のアプリ承認が必要です。PWAでは設定の進行状況を確認できますが、接続作業はPCで行います。

手動接続も選べます。設定済みのアプリ作成画面を開くボタンでSlackアプリを作成し、「Install App」のBot OAuthトークン（`xoxb-`）と「Basic Information」のApp-Levelトークン（`xapp-`、`connections:write`）を同じアプリから取得します。各ページを開くボタンも接続画面にあります。Socket Modeを有効にし、2つのトークンを専用欄へ入力してください。トークンを会話へ貼り付けないでください。

最後にSlackでクルーへDMを送り、ユーザーIDを確認してオーナーとして承認します。チャンネルで使うときは`/invite @名前`で招待します。参加前のメンションも受信できますが、人と場所の許可は引き続き必要です。Discordではクルー自身の投稿への返信と、Bot自身のロールへのメンションも、同じ人・場所の許可の範囲でメンションとして扱います。Discordの返信では取得できた返信先メッセージをCrewへ渡し、取得できなくても受信を妨げません。チャンネル追加の一覧にはクルーが閲覧できるものだけを表示し、Discordの権限を確認できないときは名前を表示しません。

### Chatworkへ接続する

Chatwork接続はAGIラボ会員向けです。Crew専用のChatworkアカウントを用意し、CockpitでAGIラボにサインインして、Crewの接続設定から「Chatwork」を選びます。専用アカウントを作成し、Chatworkの「サービス連携」→「API トークン」からコピーしたトークンをCockpitの専用入力画面へ貼り付けます。会話には送らないでください。

設定画面の案内に従って受信アドレスを準備します。ChatworkでCrewのアカウントにログインしたまま、イベントを「アカウントイベント」にしたWebhookを作成し、URLに受信アドレスを設定します。発行されたWebhookトークンをCockpitへ貼り付けます。Remote Accessから受信アドレスとWebhookトークンを扱うにはHTTPSが必要です。最後に自分のChatworkアカウントからCrewへコンタクト申請を送り、Cockpitで本人確認を行います。

DM、CrewへのTO指定、Crewの発言への返信が、許可した人・ルームの設定に従って届きます。TO-ALLだけではメンションになりません。Chatworkにはスレッド・リアクション・入力中表示がなく、Cockpitからアカウントのプロフィールは変更しません。配達後の編集・削除はCrewへ届かないため、訂正や取り消しは新しい発言で伝えてください。切断するとAGI Backendの受信設定も削除されます。Chatwork側のWebhookは別途削除してください。[セキュリティとデータ](https://agi-labo.com/tools/cockpit/docs/security-and-data#chatworkの接続とデータ経路)と[Crewリファレンス](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/crew#on-chatwork)も参照してください。

ChatworkのAsk DMは選択肢を番号で表示します。Askのメッセージへの返信で番号、複数選択ならカンマ区切りの番号、許可されていれば自由文を送ります。複数の質問は順に届き、最初のメッセージへの返信でAsk全体に回答することもできます。Askへの返信ではない通常のDMは、Crewへの依頼として届きます。

### 割り込みと新しい発言の確認

「作業中の割り込み」では「全員」（既定）または「オーナーだけ」を選べます。許可済みの人から届くチャットの発言やボタン操作のうち、対応する実行中ターンへ割り込める対象を指定します。「オーナーだけ」では、ほかの人やCrewの発言はキューで待ちます。新しい送信者へアクセスを許可する設定ではありません。CLIは`cockpit crew update <crewId> --chat-interrupt everyone|owner`で、Crew自身が変更できるのはオーナーが開始したターンだけです。

Crew自身のセッションがチャンネルやスレッドへ投稿・返信する前に未読の発言を確認します。見つかった場合は`unseen_messages`で投稿を止め、新しい発言を読んで修正・再送・中止を判断します。DMとオーナー側からの投稿は対象外です。履歴の読み取りに失敗した場合や読み取り権限がない場合は警告付きで送信するため、すべての新着を必ず読む保証ではありません。

Discordで一斉通知を抑制したメンションは通常の文字として表示します。未登録のCrew・Bot・Webhookからの依頼も承認待ちになります。Crewがその承認を依頼した場合、Cockpitでオーナーの確認が必要です。

### クルーのチャットの書き方を選ぶ

クルーの設定の「チャットの書き方」で、既定の「読みやすく」または「簡潔に」を選べます。「読みやすく」は結論を先に、箇条書き・太字・空行で整え、「簡潔に」は結論だけを短く書くよう指示します。変更は次のセッションから使われます。CLIでは `cockpit crew update <crewId> --chat-style readable` または `--chat-style concise` を使います。この設定を変更できるのはオーナーだけです。

Discordの転送メッセージでは、本文、取得できる転送元リンク、添付をクルーに渡します。転送しても、話せる人・場所の権限は変わりません。

クルーへの指示には、自分の投稿を訂正・補足するときは元の投稿へ返信すること、人に作業を頼む前に自分で対応できないか検討することも含まれます。これはエージェントへの指示であり、実際の応答はエージェントに依存します。

### ほかの人へ応答する時間を選ぶ

設定の「稼働時間」で曜日と時間帯を指定できます。ホストの時計とタイムゾーンを使い、日をまたぐ時間帯は開始日の曜日に属します。時間外の発言は🌙を付けて読み飛ばし、後からまとめて配送しません。オーナーの発言と通知は時間外も届きます。定期確認の時間帯とは別の設定です。

### Discordのプロフィールと投稿

設定の「プロフィールの説明」で説明文を保存し、「オーナーの名前を載せる」で先頭行への表示を選べます。Discordでクルーのアイコンを開いた画面に反映され、オーナーの行を含め400文字までです。新しいクルーでは名前の表示がオン、既存のクルーではオフで、説明か表示設定を変更するまで既存Botの説明に書き込みません。

Cockpitで初めて書き込む前はDiscordの説明を読み直します。欄が空なら既存の説明を取り込み、オーナーの行は除きます。違う説明が見つかった場合は書き込みを止めるため、表示された説明を確認し、残す文を決めて保存してください。読み取りに失敗した場合も書き込みません。初回の書き込み成功後はCockpitの内容が正となり、Developer Portalで編集しても次の書き込みで置き換わります。接続先のエラーと再試行案内は設定で確認できます。

DesktopとPWAの送受信メッセージのカードから「アプリで開く」または「Web で開く」で元のDiscordメッセージへ移動できます。Discord投稿はロール・`@everyone`・`@here`への通知に対応します。BotのロールにDiscordのメンション権限を追加するか、接続設定の招待リンクで招き直してください。メンバーが関わるターンでは一斉通知を抑制します。詳細な権限の境界は[セキュリティとデータ](https://agi-labo.com/tools/cockpit/docs/security-and-data)を参照してください。

`cockpit crew reply`と`post`の`--interim`は途中経過を送り、作業中の表示を続けます。通常の返信では表示を止めます。Discordの受信確認リアクションは、返信時またはターン終了時に外れます。

### Slackのプロフィールとリッチな投稿

Slackの「プロフィールの説明」とオーナー名は、Cockpitで作成したアプリへ反映できます。アプリの説明は139 UTF-8バイト、エージェントの説明は300バイトまでで、超過分は切り詰めます。日本語1文字は通常約3バイトです。手動接続のアプリでは自動反映できないため、SlackのBasic InformationにあるShort descriptionとAgents & AI Appsの説明へコピーしてください。

DesktopとPWAの送受信メッセージのカードから元のSlackメッセージを開けます。Slackではユーザーグループ・`@here`・`@channel`へ通知できますが、メンバーが関わるターンでは一斉通知を抑制します。

クルーは、つないだチャットへ表・グラフ・カードを投稿できます。`cockpit crew post`または`reply`へ`--ui-file`か`--ui-stdin`で構造化した内容を渡します。プラットフォームによって画像やメッセージへの変換が異なります。対応形式と制限は[Crewリファレンス](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/crew)を参照してください。

### 組織図を確認する

AGIラボ会員は、DesktopとPWAでクルーの「組織」タブを開くと、まず「一覧で見る」で全体を確認できます。上長ごとに配下のメンバーと稼働状況がまとまります。「組織で見る」「端末で見る」に切り替えたり、メンバーを選んで詳細を開いたりできます。

Desktopでは一覧の右上で「画像で保存」を選び、保存先を指定します。組織名、人数、稼働状況、全メンバーが1枚のPNGに収まります。表示後に組織が変わった場合は、最新の一覧を確認してから保存し直してください。PWAでは画像を保存できません。

画面は閲覧専用です。登録・変更・削除はクルーへ依頼するか、[orgリファレンス](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/org)のCLIを使います。組織への登録で会話や操作の権限は増えません。保存先と個人情報の制約は[セキュリティとデータ](https://agi-labo.com/tools/cockpit/docs/security-and-data)を確認してください。

### Mission（ミッション）

クルーへ長期の目標（`goal`、達成型）や継続的な仕事（`ongoing`、継続型）を任せられます。クルーの「ミッション」タブで「新しいミッション」を選び、仕事を入力して「クルーに伝える」を選びます。会話へ依頼が送られるので、目標・期限・任せる範囲・チェックインについての短い質問に答えてから作成させます。

タブでは「今」「次の一手」「待っていること」、期限、最近の動き、記録、「要対応」のAskを確認できます。クルーは`missions/<id>/README.md`に方針を記録し、定期確認で進行中のミッションを進めます。定期確認がオフの場合、自分では進めません。会員はミッションに紐づく自動実行で時刻を決めたチェックインを置けます。非会員は定期確認を使うため、時刻はおおよそです。

オーナーは一時停止・再開・達成・中止を決められます。クルーが停止・再開・終了を依頼した場合はオーナーの承認を待ちます。一時停止で紐づく自動実行も止まり、再開で戻ります。終了すると紐づく自動実行を止め、残る未回答のAskを閉じます。終了後は再開できないため、続ける場合は別のミッションを作ります。[Missionリファレンス](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/crew-missions)も参照してください。

### 名前・キュー・無料の上限

クルー名は32文字までです。キューの「今すぐ送信」は、対応するエージェントで現在の仕事に割り込みます。承認や質問を待っている場合は、その依頼を取り消して送る前に確認します。停止中のクルーは開始するまでキューを保持します。

利用上限で停止したCrewにも、オーナーのメッセージはリセットだけを待たず、一度すぐに送信を試みます。まだ利用できなければキューに保持してリセットを待ち、プロバイダーの利用上限を回避するものではありません。キューの編集・即時送信は[タスク詳細](https://agi-labo.com/tools/cockpit/docs/task-details)を参照してください。

無料の上限は停止中のクルーも数えます。すでに上限を超えていても既存のクルーは利用でき、制限するのは追加作成です。削除すれば枠が空きますが、設定やホームも以下のとおり削除されます。

停止してもキューは残り、開始すると配送します。削除すると設定を削除し、専用フォルダのゴミ箱への移動を試みます。接続・記憶・再起動・削除の詳細は[クルーのCLIリファレンス](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/crew)を参照してください。

## 最初に読むページ

- アプリを準備する: [AGI Cockpitをインストールする](https://agi-labo.com/tools/cockpit/docs/getting-started)
- エージェントとCockpit連携を準備する: [初回セットアップ](https://agi-labo.com/tools/cockpit/docs/initial-setup)
- 最初の依頼を完了まで進める: [最初のタスク](https://agi-labo.com/tools/cockpit/docs/first-task)
- 複数の仕事を見分ける: [タスク一覧](https://agi-labo.com/tools/cockpit/docs/tasks)
- 選んだ仕事へ追加指示を送る: [タスク詳細](https://agi-labo.com/tools/cockpit/docs/task-details)
- 差分、ファイル、レポートを確認する: [成果とツール](https://agi-labo.com/tools/cockpit/docs/results-and-tools)
- 起動済みのモバイル画面を扱う: [App Surface](https://agi-labo.com/tools/cockpit/docs/app-surface)
- エージェントから人へ判断を渡す: [Ask](https://agi-labo.com/tools/cockpit/docs/ask)
- 一件のタスクをCLIから委任・監督する: [タスク管理（CLI）](https://agi-labo.com/tools/cockpit/docs/task-management)
- 継続的な役割と子タスクの監督を任せる: [最初のクルーを作る](https://agi-labo.com/tools/cockpit/docs/crew-first)
- 既存マスターの運用と非推奨の案内を確認する: [Master Agent](https://agi-labo.com/tools/cockpit/docs/master-agent)
- 依存関係付きの複数エージェント処理を再利用する: [Fleet](https://agi-labo.com/tools/cockpit/docs/fleet)
- 複数のエージェントと人が同じ会話で議論する: [Talk Rooms](https://agi-labo.com/tools/cockpit/docs/talk-rooms)
- 時刻や間隔に基づいて新しいタスクを起動する、または既存タスクへ指示を送る: [自動実行](https://agi-labo.com/tools/cockpit/docs/autorun)
- タスク完了やホットキーをきっかけに処理を実行する: [Hooks](https://agi-labo.com/tools/cockpit/docs/hooks)
- エージェントごとの対応差を調べる: [エージェントとモデル](https://agi-labo.com/tools/cockpit/docs/agents-and-models)
- 複数のエージェントアカウントを使い分ける: [アカウントとAuto](https://agi-labo.com/tools/cockpit/docs/accounts)
- 再利用する役割や品質基準を設定する: [システムプロンプト](https://agi-labo.com/tools/cockpit/docs/system-prompts)
- スマートフォンや別のコンピューターから監督する: [リモートアクセス](https://agi-labo.com/tools/cockpit/docs/remote-access)
- 3Dモデルまたは絵本を制作する: [Creative Studio](https://agi-labo.com/tools/cockpit/docs/creative-studio)
- 実際のWebページを人とエージェントで操作する: [cockpit browser](https://agi-labo.com/tools/cockpit/docs/browser)
- Webサイトのログイン状態を分離する: [Browser Identity](https://agi-labo.com/tools/cockpit/docs/browser-identities)
- AIエージェントやスクリプトからCockpitを操作する: [cockpit CLI](https://agi-labo.com/tools/cockpit/docs/cockpit-cli)

## 無料利用とAGIラボ会員

| 利用方法 | この初期ドキュメントで扱う範囲 |
| --- | --- |
| 無料利用 | Desktopでタスクを作成し、エージェントを実行して結果と履歴ダッシュボードを確認する。ローカル機能は無料で、タスク数の上限なし。クルーは 3 体まで |
| AGIラボ会員 | 無料利用の範囲に加え、自動実行、PWAによるリモートアクセス、スマートルーティング、クルーのChatwork・Google Chat・LINE・LINE WORKS接続、組織図を利用する。クルーの数に上限はない |

機能の入口に鍵が表示される場合、その機能には有効なAGIラボ会員資格が必要です。タスクの実行に使うClaude Code、Codexなどの認証は、AGIラボへのサインインとは別に管理されます。

## 次に進む

[AGI Cockpitをインストールする](https://agi-labo.com/tools/cockpit/docs/getting-started)、[初回セットアップ](https://agi-labo.com/tools/cockpit/docs/initial-setup)、[最初のタスク](https://agi-labo.com/tools/cockpit/docs/first-task)の順に進めます。

## 常時稼働のLinuxで動かす

5.7.0から、画面のないLinuxでもヘッドレスモードでタスクやクルーを動かせます。有効なAGIラボ会員資格が必要です。`cockpit setup headless`で準備し、`--headless`付きで起動するか、systemdのユーザーサービスを導入します。手順・遠隔操作・制約は[Linuxのセットアップ](https://agi-labo.com/tools/cockpit/docs/initial-setup)を参照してください。既存のクルーを移す場合は[クルーの引っ越し](https://agi-labo.com/tools/cockpit/docs/crew-multiple)へ進みます。
