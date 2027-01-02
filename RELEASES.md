<!-- Generated from tempi-tech/AGICockpit — do not edit directly. -->

# AGI Cockpit release notes

English is the primary language for these generated release notes. Download the latest version from the [official AGI Cockpit page](https://agi-labo.com/en/tools/cockpit).

## v5.7.8 — 2027-01-02

**Type:** patch · **Platforms:** macOS, Linux

<!-- changeTypes: feature, feature, feature, feature, feature, improvement, improvement, fix, fix, fix, fix -->

- Added Later for Asks. Choose 1 to 24 hours, or a date and time, and the Ask comes back then.
- Added an Ask that offers to resume a task or Crew when it stops because of an error or the time limit. You can also resume from your phone.
- Added links in Ask notifications on Discord, Slack, Google Chat, and Chatwork that open the exact Ask.
- Added a Discord DM that tells you when a Crew stops partway through a request you sent by DM.
- Added `cockpit task context`, a CLI command that shows the current size of a task's conversation.
- Improved Grok Build support so you can choose Grok 5 Beta when it appears in your model list, with Max, High, Medium, or Low reasoning.
- Reduced the disk space used by conversation copies when you switch Claude accounts on a Mac.
- Fixed tool activity and results not carrying over when switching from Antigravity to another agent.
- Fixed a missing-history warning sometimes appearing after switching from Antigravity even when the history was complete.
- Fixed Antigravity conversation records growing larger than necessary.
- Fixed the ready notice covering the message box and Send button in the mobile and browser app.

<details>
<summary>日本語のリリースノート</summary>

- Ask を「あとで」にできるようにしました。1〜24 時間後か、選んだ日時にまた表示します。
- タスクやクルーがエラーや時間の上限で止まった時に、再開するかを Ask で聞くようにしました。スマホからも再開できます。
- Discord・Slack・Google Chat・Chatwork に届く Ask の知らせのリンクから、その Ask を直接開けるようにしました。
- Discord の DM で頼んだクルーが途中で止まった時に、その DM で知らせるようにしました。
- タスクの今の会話の大きさを CLI の `cockpit task context` で見られるようにしました。
- Grok Build のモデルの一覧に Grok 5 Beta が出る時に、選んで使えるようにしました。推論は最大・高・中・低から選べます。
- Mac で Claude のアカウントを切り替えた時に、会話の記録の写しで使うディスクの容量を減らしました。
- Antigravity から別のエージェントに切り替えると、ツールの実行内容と結果が引き継がれない不具合を修正しました。
- Antigravity から切り替えた時に、記録が残っていても「欠けています」と表示されることがある不具合を修正しました。
- Antigravity の会話の記録が必要以上に大きくなる不具合を修正しました。
- スマホ・ブラウザー版で、準備ができた知らせが入力欄と送信ボタンに重なる不具合を修正しました。

</details>

## v5.7.7 — 2027-01-01

**Type:** patch · **Platforms:** macOS, Linux

<!-- changeTypes: feature, feature, feature, feature, improvement, improvement, fix, fix, fix, fix, fix, fix, fix, fix, fix, fix, fix -->

- Added an overview that fits your Crew organization chart on one page, and a way to save it as a PNG image.
- Added automatic continuation, once after startup, for Crew work interrupted when Cockpit quits or updates.
- Added date and time dividers in conversations where the day changes or 30 minutes or more pass.
- Added the date and time each queued message was added.
- Improved additional-folder trust prompts for Claude terminal tasks. You can now answer them with an Ask when creating a task, and folders you already trusted are answered automatically.
- Improved Connect so it reconnects automatically after it stops with an error.
- Fixed a case where typing could freeze when you have many Codex conversations.
- Fixed Cockpit sometimes running out of memory and crashing when opening long Claude conversations with many images.
- Fixed Antigravity tasks sometimes failing to start because handoff content kept growing each time they were reopened.
- Fixed Crews retrying endlessly and not receiving messages when handoff content was too long. Cockpit now shows the reason and lets you start a new conversation.
- Fixed Crews sometimes being unable to continue a request after switching accounts at a usage limit.
- Fixed some characters being garbled when long Japanese text or HTML was passed to `cockpit ask`.
- Fixed the file list in the right panel sometimes staying out of date after a refresh on Windows.
- Fixed asterisks showing around bold text next to Japanese brackets in replies.
- Fixed tool card titles appearing in English when Cockpit is set to Japanese.
- Fixed Claude models with dated IDs appearing under hard-to-read names.
- Fixed notices covering the Save button in Settings.

<details>
<summary>日本語のリリースノート</summary>

- クルーの組織図に、全体を 1 枚で見られる「一覧で見る」と、PNG で保存する「画像で保存」を追加しました。
- Cockpit の終了や更新で途中で切れたクルーの作業を、起動した後に 1 回だけ自動で続けるようにしました。
- 会話の途中で、日付が変わった所と 30 分以上あいた所に、日時の区切りを表示するようにしました。
- 送信待ちのメッセージに、送信待ちにした日時を表示するようにしました。
- ターミナル表示の Claude のタスクを新しく作る時も、追加フォルダの信頼の確認に Ask で答えられるようにしました。前に信頼したフォルダには自動で答えます。
- Connect がエラーで止まった時に、自動でつなぎ直すようにしました。
- Codex の会話がたくさんある時に、文字の入力が固まることがある不具合を修正しました。
- 画像の多い長い Claude の会話を開くと、メモリ不足で Cockpit が落ちることがある不具合を修正しました。
- Antigravity のタスクを開き直すうちに、引き継ぎの内容が大きくなり続け、始められなくなることがある不具合を修正しました。
- 引き継ぎの内容が長すぎる時に、クルーが始め直しをくり返し、メッセージが届かない不具合を修正しました。理由を表示し、会話を始め直せるようにしました。
- 利用上限で別のアカウントに切り替わった後、クルーが依頼の続きを進められないことがある不具合を修正しました。
- `cockpit ask` に長い日本語の文や HTML を付けると、一部の文字が化ける不具合を修正しました。
- Windows で、右側のファイル一覧を更新しても古い内容のままになることがある不具合を修正しました。
- 会話の返事で、かぎかっこなどの太字に「**」がそのまま見える不具合を修正しました。
- 日本語の画面で、ツールのカードの題が英語のまま出る不具合を修正しました。
- 日付の付いた Claude のモデルが、読みにくい名前で表示される不具合を修正しました。
- 設定の画面で、「保存」のボタンに知らせが重なる不具合を修正しました。

</details>

## v5.7.6 — 2026-12-31

**Type:** patch · **Platforms:** macOS, Linux

<!-- changeTypes: improvement, feature, improvement, improvement, fix, fix, fix, fix, fix, fix, fix -->

- Improved how terminal tasks resume. When the agent ends, the task shows as stopped. Your next message, an Ask answer, or Resume continues the same conversation.
- Added an Ask for the additional-folder trust prompt that appears when a Claude terminal task resumes, so you can also answer it from your phone.
- Reduced typing delays in the mobile and browser app when you have many tasks.
- Improved recovery after a failed membership check on Linux. Cockpit running without a screen now restarts automatically when your membership is active again.
- Fixed the browser sign-in page opening each time usage was checked while Claude was signed out.
- Fixed Send now missing from your queued messages in child tasks and some other tasks in the mobile and browser app.
- Reduced cases where Cockpit stopped responding for a long time when a task's contents were loaded after very large output.
- Fixed parts of a conversation sometimes not being saved during very large bursts of output. Cockpit now shows a warning in the conversation if it cannot save them.
- Fixed very large Claude conversations sometimes resuming from older content after switching accounts.
- Fixed the verification link in Antigravity authentication errors not being clickable.
- Fixed the conversation ID not being passed correctly when resuming Codex in the terminal view on Windows.

<details>
<summary>日本語のリリースノート</summary>

- ターミナル表示のタスクで、エージェントが終わると「停止中」になり、次の依頼や Ask の回答、「再開」で同じ会話の続きを始めるようにしました。
- ターミナル表示の Claude のタスクを再開した時に出る、追加フォルダの信頼の確認に、Ask で答えられるようにしました。スマホからも答えられます。
- スマホ・ブラウザー版で、タスクが多い時の文字入力の遅れを減らしました。
- 画面なしの Cockpit（Linux）が、会員の確認で止まった後、会員に戻ると自動で動き出すようにしました。
- Claude のサインインが切れていると、使用量の確認のたびにブラウザーのサインイン画面が開くことがある不具合を修正しました。
- スマホ・ブラウザー版で、子タスクなどのキューにある自分の文に「今すぐ送信」が出ない不具合を修正しました。
- 大量の出力の後にタスクの内容を読み込むと、画面が長く「応答なし」になることがある不具合を軽減しました。
- 短い間に大量の出力があると、会話の記録の一部が保存されないことがある不具合を修正しました。保存できなかった時は、会話に警告を出します。
- Claude のアカウントを切り替えた時、会話の記録がとても大きいと、古い内容から再開することがある不具合を修正しました。
- Antigravity の認証エラーで、確認用のリンクを押せない不具合を修正しました。
- Windows のターミナル表示で、Codex を再開した時に前の会話の番号が正しく渡らない不具合を修正しました。

</details>

## v5.7.5 — 2026-12-30

**Type:** patch · **Platforms:** macOS, Linux

<!-- changeTypes: improvement, fix, fix, fix, fix, fix, fix, fix, fix -->

- Changed the Grok Build model list to include Grok 4.7, which is now the default if you have not chosen a model.
- Reduced cases where Cockpit stopped responding for seconds or longer on Windows, such as after startup.
- Fixed Ask answers and other queued messages sometimes not reaching a task that had stopped with an error.
- Fixed messages and attachments sometimes being lost on mobile when the connection dropped during Send now.
- Fixed tasks created on mobile sometimes going into a different project from the one you chose.
- Fixed Complete all and Delete all also including child tasks shown under other headings.
- Fixed the in-app browser from the previous view sometimes staying in the side panel after you switched tasks or Crews.
- Fixed being unable to choose an account after changing the agent for a single Crew conversation.
- Fixed the CLI sometimes opening the desktop app on Linux while the headless service was stopped.

<details>
<summary>日本語のリリースノート</summary>

- Grok Build のモデルの一覧を新しくし、Grok 4.7 を選べるようにしました。まだモデルを選んでいない時の既定も Grok 4.7 になります。
- Windows で、起動した後などに画面が数秒から数十秒「応答なし」になることがある不具合を軽減しました。
- エラーで止まったタスクに、Ask の回答などのキューの内容が届かないことがある不具合を修正しました。
- スマホで「今すぐ送る」の途中に接続が切れると、文と添付が失われることがある不具合を修正しました。
- スマホで作ったタスクが、選んだものとは別のプロジェクトに入ることがある不具合を修正しました。
- 「すべて完了」「すべて削除」で、別の見出しにある子タスクまで対象になる不具合を修正しました。
- タスクや Crew を切り替えた時に、前の画面の内蔵ブラウザーがサイドパネルに残ることがある不具合を修正しました。
- Crew の会話ごとにエージェントを変えた後、そのエージェントのアカウントを選べない不具合を修正しました。
- Linux で画面なしのサービスを止めている間に CLI を使うと、画面ありの Cockpit が起動することがある不具合を修正しました。

</details>

## v5.7.4 — 2026-12-29

**Type:** patch · **Platforms:** macOS, Linux

<!-- changeTypes: improvement, improvement, improvement, fix, fix, fix -->

- Added a way for a Crew to get attachments from past Chatwork and Slack messages.
- Changed the size limit for attachments a Crew can receive from 25 MB to 100 MB per file.
- Improved the safety of confirmations when you approve messages to a Crew.
- Fixed background processing not starting in released versions, which could stop Goal updates and leave agent integration settings unwritten.
- Fixed held messages and their attachments being lost when you approved or restored them while the Crew was stopped, not receiving, or outside its active hours.
- Fixed finished one-time schedules being removed by the bulk delete after you moved them to a future time and kept them paused.

<details>
<summary>日本語のリリースノート</summary>

- Crew が、Chatwork と Slack の過去の投稿から添付ファイルを取り出せるようになりました。
- Crew が受け取れる添付ファイルの上限を、1 つ 25 MB から 100 MB に上げました。
- Crew の発言を承認する時の確認の安全性を高めました。
- 配布版で裏の処理が起動せず、Goal の表示が更新されなかったり、エージェントの連携の設定が書き込まれなかったりする不具合を修正しました。
- Crew が停止中・受信オフ・活動時間外の時に、保留中の発言を承認したり元に戻したりすると、発言と添付が消える不具合を修正しました。
- 実行し終えた一度きりの予定を未来の日時に変えて止めておくと、「まとめて消す」で消える不具合を修正しました。

</details>

## v5.7.3 — 2026-12-28

**Type:** patch · **Platforms:** macOS, Linux

<!-- changeTypes: improvement, improvement, improvement, improvement, improvement, improvement, improvement, improvement, improvement, fix, fix, fix, fix, fix, fix, fix, fix, fix, fix, fix, fix, fix, fix, fix, fix, fix, fix, fix, fix, fix, improvement -->

- Added a way for a Crew to review and withdraw messages it sent to another Crew before they are delivered.
- Added an option to exclude bots when you let a Discord role or @everyone talk to a Crew.
- Improved Crews so that an owner's request made in a DM can be handed to the main conversation and answered where it was asked.
- Improved the Save buttons in Settings so that they are available only when something has changed.
- Improved Claude's permission request for reading a web page so that it shows which page.
- Improved task and Crew lists so that a working item with an open Ask shows both the spinner and the waiting mark.
- Improved the light theme by tinting the left list so that it stands apart from the conversation.
- Changed Crew updates, Crew deletion, and secret requests to a Crew in the CLI to require the Crew's ID instead of its name.
- Improved delivery of follow-up messages and Ask answers to Claude tasks running in the terminal.
- Fixed Default Claude tasks switching to another model from the second message when a model was set in Claude Code.
- Fixed computer use from Codex tasks failing every time on Mac.
- Fixed an agent's command to stop a process sometimes quitting unrelated apps on Mac.
- Fixed messages to tasks or Crews on another computer being reported as unable to connect even when they had arrived.
- Fixed an invalid session message sometimes appearing after you signed in.
- Fixed the Sign in button in the Claude sign-in notice not starting the sign-in.
- Fixed a Crew's Ask card closing while you were reading it, or being cut off so that Send was hard to reach.
- Fixed drafts and attachments sometimes disappearing when an Ask answer overlapped with another device or an attachment failed to send.
- Fixed Cockpit Agent tasks sometimes timing out at startup on a busy computer.
- Fixed text typed in the child task panel being lost when an earlier message failed to send.
- Fixed file references in Codex replies appearing as raw text. They are now links.
- Fixed deleting completed autoruns also removing ones that completed while the confirmation was open.
- Fixed the autorun count and a Crew's schedule staying out of date after a change.
- Fixed the mobile web app repeatedly downloading diffs, and showing an old diff or image after a change.
- Fixed text disappearing in the mobile web app when sending to a terminal task failed.
- Fixed "step started" and "stop" appearing around replies in the mobile web app.
- Fixed the Cursor sign-in screen not finishing after you signed in, and Cursor tasks not starting on Windows even when you were signed in.
- Fixed Japanese text becoming garbled when the CLI sent a file that was not UTF-8 on Windows.
- Fixed attaching files to tasks from Git Bash on Windows.
- Fixed the button that shows a file in its folder using the Mac name on Windows and Linux, and added a notice when the file is missing.
- Fixed AGI Cockpit not starting in some Linux environments, and sign-in and connections not recovering after the keyring was unlocked.
- Improved the security of sign-in, permission checks, and the in-app browser.

<details>
<summary>日本語のリリースノート</summary>

- Crew がほかの Crew に送った文を、届く前なら、送った側が確かめて取り消せるようになりました。
- Discord のロールや @everyone を Crew の「話せる人」にする時に、ボットを除けるようになりました。
- DM などで Crew のオーナーが頼んだことを、Crew がメインの会話に渡し、結果を元の会話で返すようになりました。
- 設定の「保存」ボタンは、変更がある時だけ押せるようになりました。
- Claude が Web ページを読む許可を求める時に、どのページかが見えるようになりました。
- 作業中のタスクや Crew に返事待ちの Ask がある時、回転と「返事待ち」の印を両方表示するようになりました。
- ライト表示の左の一覧に薄い色を付け、会話と見分けやすくしました。
- Crew の変更・削除と、秘密を渡す相手の指定では、Crew の名前ではなく ID を使うようになりました。
- ターミナルの Claude のタスクで、続けて送った文や Ask の回答が届きにくい問題を改善しました。
- Claude Code の設定でモデルを決めていても、「Default」のタスクが 2 回目の送信から別のモデルに変わる不具合を修正しました。
- Mac で、Codex のタスクからのコンピューター操作が毎回失敗する不具合を修正しました。
- Mac で、エージェントのプロセス終了の操作が、関係のないアプリまで終了させることがある不具合を修正しました。
- 別の PC のタスクや Crew への送信が途切れた時に、届いていても「接続できません」と出る不具合を修正しました。
- サインインの後に、「ログインセッションが無効です」と出ることがある不具合を修正しました。
- 「Claude にサインインしていません」の知らせの「サインイン」を押しても、サインインが始まらない不具合を修正しました。
- Crew の Ask のカードが、読んでいる間に閉じたり、下が切れて「送信」を押せなかったりする不具合を修正しました。
- Ask の回答がほかの端末の操作と重なった時や、添付の送信に失敗した時に、下書きや添付が消えることがある不具合を修正しました。
- 重い時に、Cockpit Agent のタスクの起動が時間切れで失敗することがある不具合を修正しました。
- 子タスクのパネルで送信に失敗すると、その間に打った文が消える不具合を修正しました。
- Codex の返事に、ファイルの参照が内部の文字のまま出る不具合を修正し、リンクで開けるようにしました。
- 完了した自動実行をまとめて削除する時に、確認の間に完了した予定まで消える不具合を修正しました。
- 自動実行の件数や Crew の「予定」が、変更の後も古いまま残る不具合を修正しました。
- スマホの画面で、差分を開いていない時も通信を続ける不具合と、ブランチを変えた後に前の差分や古い画像が出る不具合を修正しました。
- スマホの画面で、ターミナルのタスクへの送信に失敗すると、書いた文が消える不具合を修正しました。
- スマホの画面で、返事の前後に「step started」「stop」と出る不具合を修正しました。
- Cursor のサインインが終わっても完了にならない不具合と、Windows でサインイン済みの Cursor のタスクを作れない不具合を修正しました。
- Windows で、UTF-8 でないファイルの文を CLI で送ると、日本語が文字化けする不具合を修正しました。
- Windows の Git Bash から、タスクにファイルを添付できない不具合を修正しました。
- Windows と Linux で、ファイルの場所を開くボタンの名前を OS に合わせ、ファイルが無い時に知らせるようにしました。
- Linux で、環境によって起動できない不具合と、鍵束のロックを外した後もサインインや接続が戻らない不具合を修正しました。
- サインイン・許可の確認・内蔵ブラウザーの安全性を高めました。

</details>

## v5.7.2 — 2026-12-25

**Type:** patch · **Platforms:** macOS, Linux

<!-- changeTypes: improvement, improvement, improvement, improvement, improvement, improvement, improvement, improvement, fix, fix, fix, fix, fix, fix, fix, fix, fix, fix -->

- Improved ⌘K search to include projects. Choosing one takes you to it in the left list.
- Improved LINE WORKS setup so that you can ask a Crew to connect it for you.
- Improved the first-time guide so that you can choose an example request for your secretary with a button.
- Added GitHub Copilot to the first-time guide and harness settings.
- Improved Crew conversations by folding messages between Crews into one line, so messages sent outside stand out.
- Improved child task conversations in the right panel to show the model and effort.
- Improved the task list so that a Crew's child tasks can also be shown when you filter by Crew.
- Improved the notice shown when Discord refuses a message so that you can open the channel from it.
- Fixed the Ask window sometimes staying blank and not closing after you answered.
- Fixed Claude Code's Default option showing a different model from the one actually used.
- Fixed Linux sometimes treating you as signed out, which stopped Remote Access and Crew connections.
- Fixed headless Linux sometimes failing to save a new sign-in.
- Fixed attachments and text being sent sometimes ending up in another conversation when you switched conversations.
- Fixed conversations showing as completed while still working, and showing working times longer than they were.
- Fixed autoruns losing their history or running at an old time when a change or deletion could not be saved.
- Fixed the reason not appearing when a Codex subagent failed.
- Fixed Antigravity usage sometimes staying unavailable on Windows until a restart.
- Fixed the Fleet diagram not appearing in the side panel for tasks on a connected device.

<details>
<summary>日本語のリリースノート</summary>

- ⌘K の検索に、プロジェクトも表示するようになりました。選ぶと、左の一覧のそのプロジェクトへ移ります。
- LINE WORKS への接続を、Crew に頼めるようになりました。
- 初回の案内で、秘書に頼めることの例をボタンから選べるようになりました。
- 初回の案内とハーネスの設定に、GitHub Copilot を追加しました。
- Crew の会話で、Crew 同士のやり取りを 1 行にまとめ、外への送信と見分けやすくしました。
- 右のパネルの子タスクの会話で、モデルとエフォートが見えるようになりました。
- 左の一覧を「クルー」で絞った時も、Crew の子タスクを表示できるようになりました。
- Discord で送信を断られた時の知らせから、そのチャンネルを開けるようになりました。
- Ask の窓が白いまま残り、答えても閉じないことがある不具合を修正しました。
- Claude Code の「Default」に、実際と違うモデルの名前が出る不具合を修正しました。
- Linux で、サインインしているのにサインインなしと扱われ、リモートアクセスや Crew の接続が止まることがある不具合を修正しました。
- 画面なしの Linux で、サインインし直しても保存できないことがある不具合を修正しました。
- 会話を切り替えると、送っている途中の添付や文が別の会話に入ることがある不具合を修正しました。
- 作業中なのに会話に「完了」と出たり、作業の時間が実際より長く出たりする不具合を修正しました。
- 自動実行の変更や削除を保存できなかった時に、履歴が消えたり、古い時刻に動いたりする不具合を修正しました。
- Codex の子エージェントが失敗しても、理由が画面に出ない不具合を修正しました。
- Windows で、Antigravity の利用状況が再起動するまで取れなくなることがある不具合を修正しました。
- リモート接続先のタスクのサイドパネルで、Fleet の図が出ない不具合を修正しました。

</details>

## v5.7.1 — 2026-12-24

**Type:** patch · **Platforms:** macOS, Linux

<!-- changeTypes: improvement, improvement, improvement, improvement, improvement, fix, fix, fix, fix, fix, fix, fix -->

- Improved the left panel by stacking New, Search, Ask, and Autorun tasks at the top. Search now opens the same screen as ⌘K, including your recent searches.
- Improved the task list filter so that you can show a Crew's child tasks.
- Improved the changed-file list, the skill and attachment side panels, and side-by-side terminals so that you can drag to resize them.
- Improved Crew settings by removing the parent Crew setting.
- Improved full access for Antigravity so that every permission request is allowed automatically.
- Fixed the app freezing for 10 to 30 seconds when creating a task with many tasks in the list.
- Fixed long-used conversations taking a long time to load each time you open them.
- Fixed Codex tasks staying in the working state after their subagents finished.
- Fixed terminal Claude tasks not starting because of Claude Code's new folder trust prompt.
- Fixed Crews failing to search past Discord messages without choosing a place.
- Fixed the Ask window slowly growing wider on Windows.
- Fixed deleted conversations sometimes leaving old records that appeared again.

<details>
<summary>日本語のリリースノート</summary>

- 左のパネルの上に、新規作成・検索・Ask・自動実行タスクを縦に並べ、検索を ⌘K と同じ画面にまとめました。最近の検索も、その画面に表示します。
- 左の一覧の絞り込みから、Crew の子タスクを表示できるようになりました。
- 変更ファイルの一覧・skill や添付の右パネル・並べたターミナルの幅を、ドラッグで変えられるようになりました。
- Crew の「親クルー」の設定をなくしました。
- Antigravity のフルアクセスで、すべての操作の許可を自動で通すようになりました。
- タスクが多い時に、新しいタスクを作ると画面が 10〜30 秒固まる不具合を修正しました。
- 長く使った会話を開くたびに、「読み込み中」が長く続く不具合を修正しました。
- Codex の子エージェントが終わっても、タスクが「作業中」のまま残る不具合を修正しました。
- Claude Code の新しいフォルダの確認で、ターミナルの Claude のタスクが始まらない不具合を修正しました。
- Crew が Discord の過去の発言を、場所を絞らずに検索すると失敗する不具合を修正しました。
- Windows で、Ask の窓が少しずつ横に広がり続ける不具合を修正しました。
- 会話を消しても、過去の記録が残ってまた表示されることがある不具合を修正しました。

</details>

## v5.7.0 — 2026-12-23

**Type:** minor · **Platforms:** macOS, Linux

<!-- changeTypes: feature, feature, improvement, improvement, improvement, improvement, fix, fix, fix, fix, fix, fix, fix, fix, fix, fix -->

- Added headless mode for Linux so Crews can keep running on an always-on machine (cockpit setup headless).
- Added moving a Crew to another computer signed in to the same AGI Lab account, with its memory, settings, and Discord, Slack, or Chatwork connections. If a device has stayed signed in since before this version, sign out and in again once before its first move.
- Improved updated terms acceptance so that you can also accept them from a paired phone browser.
- Improved the Crew Queue to show why it is stopped and how to resume it, and whether an autorun arrives as the owner's request.
- Improved the account menu to show whether you have an AGI Lab membership or a free account.
- Improved Crew settings with an explanation of single and multiple sessions and how to choose.
- Fixed the app freezing for a while each time you send or stop in a long conversation.
- Fixed Remote Access staying unreachable over Tailscale when it had started with Connect only and Tailscale came up later.
- Fixed image generation failing with an added Codex account.
- Fixed terminal Codex tasks sometimes resuming a different conversation.
- Fixed messages sent with Send now during a Crew's compaction not being delivered when the compaction ended.
- Fixed the conversation history notice returning after a restart once it was closed.
- Fixed text between two single tildes being struck through in Asks and conversations.
- Fixed background command rows appearing outside the working section.
- Fixed the first line of a terminal task being hidden behind the header.
- Fixed missing type labels on changes shown in the update notice.

<details>
<summary>日本語のリリースノート</summary>

- Cockpit を画面のない Linux で動かせるようになりました。パソコンを閉じても、Crew を動かし続けられます（cockpit setup headless）。
- Crew を、同じ AGIラボのアカウントでサインインした別のコンピューターへ引っ越せるようになりました。記憶・設定・Discord / Slack / Chatwork のつなぎも移ります。前からサインインしたままの端末は、最初の引っ越しの前に一度サインインし直してください。
- 利用規約が新しくなった時の同意を、接続済みのスマートフォンのブラウザーからもできるようになりました。
- Crew の Queue が止まっている理由と直し方を、会話に表示するようになりました。自動実行がオーナーの依頼として届くかも確かめられます。
- アカウントのメニューに、AGIラボ会員か無料のアカウントかを表示するようになりました。
- Crew のシングルセッションとマルチセッションの違いと選び方を、設定に表示するようになりました。
- 長い会話を開いている時に、文を送ったり止めたりするたびに画面がしばらく止まる不具合を修正しました。
- Tailscale が動いていない時に Connect だけで始まった Remote Access が、後から Tailscale がつながっても Tailscale から開けない不具合を修正しました。
- 追加した Codex のアカウントで、画像の生成が失敗する不具合を修正しました。
- ターミナルの Codex のタスクが、再開した時に別の会話へつながることがある不具合を修正しました。
- Crew の会話の圧縮中に「今すぐ送信」を押した発言が、圧縮が終わっても送られない不具合を修正しました。
- 「会話履歴のお知らせ」を閉じても、再起動すると戻る不具合を修正しました。
- Ask や会話の文に「~」が 2 つあると、間の文字が取り消し線になる不具合を修正しました。
- 裏で動くコマンドの行が、「作業中」の外に表示される不具合を修正しました。
- ターミナルのタスクで、いちばん上の行が見出しに隠れる不具合を修正しました。
- 更新の案内の変更内容に、種別のラベルが付かないことがある不具合を修正しました。

</details>

## v5.6.0 — 2026-12-22

**Type:** minor · **Platforms:** macOS, Linux

<!-- changeTypes: feature, feature, feature, feature, feature, feature, feature, feature, feature, feature, feature, feature, improvement, feature, improvement, feature, improvement, improvement, improvement, improvement, improvement, change, fix, fix, fix, fix, fix, fix, fix, fix -->

- Added Cockpit Connect to Remote Access: connect from a browser or phone using a fixed HTTPS URL without Tailscale.
- Added an option to revoke all paired Remote Access devices at once.
- Added LINE WORKS as a Crew chat connection.
- Added Read the room for Crews on Discord and Slack: check whether a message needs a reply before responding (for AGI Lab members).
- Added place notes to guide when Read the room should respond.
- Added GitHub Copilot CLI for new tasks created in the macOS desktop app.
- Added one-way switching of Claude Code and Codex terminal tasks to the native UI while keeping the same conversation.
- Added Crew archive and restore while keeping conversations and files.
- Added Crew search for past Discord messages by words, author, date range, and place.
- Added buttons to Crew messages on LINE.
- Added carousel cards to Crew messages on LINE.
- Added tables and charts as images in Crew messages on LINE.
- Improved Ask relays to Discord, Slack, and Chatwork to include figures attached to choices.
- Added agent, model, and effort switching through answers to Crew Asks and answers from the CLI.
- Improved messages sent to another Crew with cards showing their destination and result.
- Added effort selection before starting a new Crew session.
- Improved the Ask list with priority indicators.
- Improved the Ask list with arrival dates and elapsed time.
- Added confirmation before deleting an Ask.
- Improved Crews on Discord and Slack to retrieve follow-up messages sent while a person waited for approval and deliver them after approval.
- Improved Crew instructions to use Ask for questions and confirmations to the owner, including in chat.
- Changed HTML surfaces to require a title, supplied through the HTML title element or when showing the surface.
- Fixed consecutive Ask answers being sent to a different Ask.
- Fixed Ask windows returning to their original display after being dragged to another display.
- Fixed Ask and Crew session cards opened from the sidebar closing before their buttons could be clicked.
- Fixed queued instructions restoring an earlier approval mode when sent or edited.
- Fixed Antigravity turns stopped by an error being shown as completed.
- Fixed long Codex sleeps being treated as stalls and interrupted.
- Fixed Codex Crews failing to resume with a conversation-in-use error and leaving messages stuck in the queue.
- Fixed actions from a Crew HTML surface not reaching the conversation that showed it.

<details>
<summary>日本語のリリースノート</summary>

- リモートアクセスに Cockpit Connect を追加。Tailscale なしで、固定の HTTPS URL から外出先のブラウザーやスマートフォンで接続できます。
- リモートアクセスで接続した端末をまとめて解除できるようになりました。
- Crew のつなぎ先に LINE WORKS を追加しました。
- Discord・Slack の Crew に「空気読み」を追加。返事が必要な発言か確かめてから応じます（AGIラボ会員向け）。
- Crew の「空気読み」で、どのような時に応じるかを場所ごとのメモで指定できるようになりました。
- macOS デスクトップの新しいタスクから GitHub Copilot CLI を使えるようになりました。
- Claude Code・Codex のターミナルのタスクを、同じ会話のままネイティブ UI へ切り替えられるようになりました（片道）。
- Crew を会話やファイルを残してアーカイブし、あとで復元できるようになりました。
- Crew が Discord の過去の発言を、言葉・発言者・期間・場所で検索できるようになりました。
- Crew が LINE でボタンを送れるようになりました。
- Crew が LINE で横送りのカードを送れるようになりました。
- Crew が LINE で表やグラフを画像として送れるようになりました。
- Ask を Discord・Slack・Chatwork に送る時、選択肢に付けた図も届くようになりました。
- Crew の Ask や CLI からの回答でも、タスクのハーネス・モデル・エフォートを切り替えられるようになりました。
- Crew がほかの Crew へ送った文を、宛先と結果が分かるカードで表示するようになりました。
- Crew の新しいセッションを始める前に、エフォートを選べるようになりました。
- Ask の一覧に優先度を表示するようになりました。
- Ask の一覧に受付日時と経過時間を表示するようになりました。
- Ask を削除する前に確認するようになりました。
- Discord・Slack で Crew への参加承認を待つ間に届いた続きの発言も、承認後に読み取って届けるようになりました。
- Crew がオーナーに質問・確認する時は、チャットでも Ask を使うよう案内をそろえました。
- HTML 画面の表示に題名が必要になりました。HTML の title または表示時の題名を指定してください。
- Ask の連続回答が別の Ask に入る不具合を修正しました。
- Ask の窓を別のディスプレイへ動かすと元に戻る不具合を修正しました。
- 左のリストから開いた Ask や Crew セッションのカードが閉じて、ボタンを押せない不具合を修正しました。
- キューに入れた指示の送信や編集で、承認モードが以前の値に戻る不具合を修正しました。
- Antigravity がエラーで止まった時に「完了」と表示される不具合を修正しました。
- Codex の長い待機が、応答停止と判断されて打ち切られる不具合を修正しました。
- Codex の Crew が、同じ会話の使用中エラーで再開できず、発言がキューに溜まる不具合を修正しました。
- Crew の HTML 画面からの操作が、表示元の会話へ届かない不具合を修正しました。

</details>

## v5.5.0 — 2026-12-18

**Type:** minor · **Platforms:** macOS, Linux

<!-- changeTypes: feature, feature, feature, feature, improvement, improvement, improvement, improvement, improvement, change, fix, fix, fix, fix, fix, security -->

- Added LINE Official Accounts as a Crew connection
- Added image sending from Crews to LINE chats
- Added harness, model, and effort selection before answering an Ask
- Added harness, model, and effort instructions for child tasks to Ask answers
- Changed Ask delete buttons to use a trash icon consistently
- Changed LINE connection setup pages to open in your external browser
- Added the five-hour limit alongside the weekly limit in Antigravity usage
- Reduced the width of the Ask list
- Improved Recap AI delegation rates with historical creation records and classified and total counts
- Changed Connect guidance to reflect the limit of ten computers
- Fixed an unresponsive Recap close button
- Fixed closing an enlarged Ask image also closing the Ask list
- Fixed buttons near the top of sidebar panels being blocked by the window drag region
- Fixed Windows terminal resource cleanup and delayed termination targeting an old process ID after cancellation
- Fixed Crew list synchronization building up pending sends and exhausting memory
- Improved security by updating Electron to 43.9.2 with Node.js security fixes

<details>
<summary>日本語のリリースノート</summary>

- Crew のつなぎ先に LINE 公式アカウントを追加しました
- LINE のトークに Crew から画像を送れるようになりました
- Ask に答える前に、タスクのハーネス・モデル・エフォートを選べるようになりました
- Ask の答えに、子タスクで使うハーネス・モデル・エフォートの指定を追加できるようになりました
- Ask を削除するボタンをゴミ箱のアイコンに統一しました
- LINE の接続設定ページを外部ブラウザーで開くようにしました
- Antigravity の使用量に、週の制限と並べて 5 時間の制限を表示するようにしました
- Ask の一覧の横幅をコンパクトにしました
- Recap の AI 委任率を過去の作成記録で補い、判定できた件数と総数を表示するようにしました
- Connect で接続できるコンピューターの上限を 10 台として案内するようにしました
- Recap の閉じるボタンを押せない不具合を修正しました
- Ask の画像を拡大してから閉じたときに、Ask の一覧まで閉じる不具合を修正しました
- サイドパネルの上端付近のボタンが、ウインドウのドラッグ領域と重なって押せない不具合を修正しました
- Windows でターミナル終了後に資源が残る問題と、キャンセル後に古いプロセス ID へ遅れて終了処理を送る問題を修正しました
- クルー一覧の同期で送信待ちが積み上がり、メモリ不足で終了する不具合を修正しました
- Electron を 43.9.2 に更新し、Node.js のセキュリティ修正を取り込みました

</details>

## v5.4.8 — 2026-12-17

**Type:** patch · **Platforms:** macOS, Linux

<!-- changeTypes: fix, fix, fix, fix, improvement, fix, improvement -->

- Fixed Codex account switching failing to find history stored in linked folders.
- Fixed archived history being overwritten when switching Codex accounts.
- Fixed Discord thread conversations to show the original request, Crew posts, and reply quotes.
- Fixed answered questions so attached HTML, images, and videos can be reviewed.
- Added before-and-after setting values and grouped consecutive changes in Crew conversations.
- Fixed the latest instruction display at the top of the PWA.
- Added a Korean landing page.

<details>
<summary>日本語のリリースノート</summary>

- Codexのアカウント切り替えで、リンク先にある履歴を見つけられない問題を修正しました。
- Codexのアカウント切り替えで、保管済みの履歴が上書きされる問題を修正しました。
- Discordのスレッドの会話で、起点の依頼、クルーの投稿、返信元の引用が表示されるよう修正しました。
- 回答済みの質問で、添付したHTML・画像・動画を見返せるよう修正しました。
- クルーの設定変更で、変更前後の値を会話に表示し、連続した変更をまとめるようにしました。
- PWAの上部の「最新の指示」の表示を修正しました。
- 韓国語の紹介ページを公開しました。

</details>

## v5.4.7 — 2026-12-16

**Type:** patch · **Platforms:** macOS, Linux

<!-- changeTypes: fix, improvement, improvement, improvement, improvement, fix, fix, fix -->

- Fixed final answers being replaced by progress messages and the reading position jumping when scrolling through long answers.
- Added text size controls to Markdown previews for Crew home files, skills, attachments, and other preview surfaces.
- Added a Display setting to turn off question cards shown when hovering over the agent list.
- Added connection status indicators to each chat tab in Crew connection settings.
- Removed relative timestamps from running Crew sessions.
- Fixed Crew icons in questions from Crew sub-sessions and in Crew confirmation questions.
- Added specific workspace creation errors in the mobile browser app and fixed duplicate folders or tasks when retrying.
- Fixed CLI connection checks timing out at normal response speeds and switching to file-based communication.

<details>
<summary>日本語のリリースノート</summary>

- 長い回答をさかのぼると最終回答が途中経過に入れ替わったり、表示位置が行き来したりする問題を修正しました。
- クルーのホーム、スキル、添付などのMarkdownプレビューでも文字サイズを調整できるようになりました。
- エージェント一覧にマウスを重ねたときの質問カードを、設定の「表示」でオフにできるようになりました。
- クルーの接続設定で、各チャットのタブに接続状態の印を表示するようにしました。
- 実行中のクルーのセッションでは「何秒前」などの経過時間を表示しないようにしました。
- クルーのサブセッションや確認の質問で、クルーのアイコンが正しく表示されるよう修正しました。
- スマホのブラウザ版で作業フォルダの作成に失敗した理由を表示し、再試行時にフォルダやタスクが重複する問題を修正しました。
- CLIの接続確認が通常の応答速度でも時間切れとなり、ファイル経由の通信に切り替わる問題を修正しました。

</details>

## v5.4.6 — 2026-12-15

**Type:** patch · **Platforms:** macOS, Linux

<!-- changeTypes: feature, improvement, improvement, improvement, fix, fix, fix -->

- Added text size controls to standalone Markdown file previews in the right side panel.
- Changed completed Fleet Runs and all their tasks to move to Completed in the task list while preserving history.
- Changed the regular task list to hide Crew child tasks while keeping them visible when pinned or searching.
- Improved collapsed reasoning previews to fit the actual line width.
- Fixed CLI ready notification buttons being hidden while the in-app browser is open.
- Fixed Crew Ask cards closing or switching to another Ask when moving the pointer diagonally toward them.
- Fixed single-session Crews creating Cockpit-only sessions that were hidden from the list.

<details>
<summary>日本語のリリースノート</summary>

- 右サイドパネルのMarkdownファイルの単独プレビューで、文字サイズを調整できるようになりました。
- FleetのRunと配下の全タスクが完了すると、履歴を保持したままタスク一覧の「完了」へ移すようにしました。
- クルーの子タスクを通常のタスク一覧で非表示にし、ピン留め時と検索時には表示するようにしました。
- 折りたたんだ推論のプレビューを、実際の1行の幅に合わせて表示するよう改善しました。
- 内蔵ブラウザを開いているときに、CLI準備完了通知のボタンが隠れる問題を修正しました。
- クルーのAskカードへ斜めにポインターを動かしたとき、カードが閉じたり別のAskに切り替わったりする問題を修正しました。
- シングルセッション設定のクルーで、一覧に見えないCockpit専用セッションが作成される問題を修正しました。

</details>

## v5.4.5 — 2026-12-14

**Type:** patch · **Platforms:** macOS, Linux

<!-- changeTypes: feature, improvement -->

- Added Auto approval mode for Antigravity tasks and Crews.
- Improved version history readability by aligning change badges and text.

<details>
<summary>日本語のリリースノート</summary>

- Antigravityのタスクとクルーで、承認モード「自動審査」を利用できるようになりました。
- バージョン履歴で変更の種類を示すバッジと本文の位置を揃え、読みやすくしました。

</details>

## v5.4.4 — 2026-12-14

**Type:** patch · **Platforms:** macOS, Linux

<!-- changeTypes: fix, fix, improvement, feature, feature, improvement, fix, security, fix, fix -->

- Fixed Crew Auto switching and recovery when another account regains available usage.
- Fixed Autorun delivery to idle existing tasks while an Ask remains open.
- Improved Autorun history to show why delivery is waiting.
- Added targeting of a specific Crew sub-session for scheduled Autoruns.
- Added --steer for Crew messages to interrupt a working recipient from an owner-requested turn.
- Improved Discord permission errors with the affected location, permissions to check, and recovery steps.
- Improved child-process cleanup and process protection on Windows.
- Changed Windows process handling to block new processes requiring protection when protection cannot start, while keeping history and settings available.
- Fixed the displayed agent and model immediately after creating a Crew sub-session.
- Fixed remote PCs and the PWA reflecting a sub-session returning to the main agent settings.

<details>
<summary>日本語のリリースノート</summary>

- CrewのAutoで別アカウントの利用枠が回復した際に、自動で切り替えて作業を再開するよう修正しました。
- 待機中の既存タスクへの自動実行が、Askを開いたままでも届くよう修正しました。
- 自動実行の履歴に、配信を待っている理由を表示するよう改善しました。
- クルー宛ての定期実行で、特定のサブセッションを宛先に指定できるようになりました。
- クルー間送信に、オーナーの依頼から始まったターンから作業中の相手へ割り込める --steer オプションを追加しました。
- Discord連携で権限不足が起きた際に、対象場所・確認する権限・対処手順を表示するよう改善しました。
- Windowsで終了時の子プロセス回収とプロセス保護を強化しました。
- Windowsでプロセス保護を開始できない場合、履歴や設定を利用できる状態を保ちながら、保護が必要な新規プロセスの起動を停止するようにしました。
- クルーのサブセッション作成直後に、そのセッションで選んだエージェントとモデルを正しく表示するよう修正しました。
- 別のPCやPWAで、サブセッションをメインのエージェント設定へ戻した結果が正しく反映されるよう修正しました。

</details>

## v5.4.3 — 2026-12-13

**Type:** patch · **Platforms:** macOS, Linux

<!-- changeTypes: fix -->

- Fixed cockpit CLI failing in environments with an overridden home directory, including additional Antigravity accounts.

<details>
<summary>日本語のリリースノート</summary>

- Antigravity の追加アカウントなど、ホームディレクトリが切り替わる環境で cockpit CLI が実行できない問題を修正しました。

</details>

## v5.4.2 — 2026-12-12

**Type:** patch · **Platforms:** macOS, Linux

<!-- changeTypes: feature, feature, feature, feature, feature, fix, fix, fix, fix, improvement -->

- Added support for Codex Persistent mode and GPT-6.3 Astra.
- Added change-type labels such as feature, improvement, and fix to the in-app and public version history.
- Added a Display setting and CLI option to expand turn progress by default.
- Added CLI commands to fetch and refresh model lists per account.
- Added --priority support to cockpit ask update for changing the priority of an existing Ask.
- Fixed Antigravity turns staying running during background waits and blocking Ask answers or queued messages.
- Fixed cockpit task send sometimes hanging when sending a message to a running Antigravity task.
- Fixed in-use account profile removal so Crew tasks can be switched directly from the dialog.
- Fixed Linux (GNOME Wayland) repeatedly showing global shortcut confirmation dialogs on startup.
- Improved new-task submission status feedback and preserved pre-creation failure reasons.

<details>
<summary>日本語のリリースノート</summary>

- Codex の Persistent モードと GPT-6.3 Astra に対応しました。
- アプリ内と公開ページのバージョン履歴に、機能追加・改善・不具合修正などの変更種別ラベルを表示するようにしました。
- 設定の「表示」と CLI から、ターンの途中経過を最初から展開して表示できるようになりました。
- アカウントごとのモデル一覧を CLI から取得・更新できるようになりました。
- CLI から送信済みの Ask の重要度（--priority）を変更できるようになりました。
- Antigravity でバックグラウンド処理の待機中にターンが終了せず、Ask 回答や後続の送信が止まる問題を修正しました。
- 実行中の Antigravity タスクへ CLI からメッセージを送った時に、コマンドが完了しないことがある問題を修正しました。
- 使用中のアカウントプロファイルを削除する時、クルーのタスクもその場で別アカウントへ切り替えられるように修正しました。
- Linux（GNOME Wayland）で起動のたびにグローバルショートカットの確認ダイアログが表示され続ける問題を修正しました。
- 新規タスクの送信中の状態表示と、作成前の失敗時に理由を保持・表示する動作を改善しました。

</details>

## v5.4.1 — 2026-12-11

**Type:** patch · **Platforms:** macOS, Linux

<!-- changeTypes: feature, feature, feature, change, fix, feature, feature, feature, feature, feature, remove, feature, improvement, feature, improvement, fix, fix, feature, feature, change, fix, change, security -->

- Added an Ask row in the task list to open all pending Asks.
- Added hover previews to view and answer pending Asks beside tasks and Crew sessions.
- Added controls to expand or collapse all Asks while keeping individual controls.
- Changed the Dock badge to count pending Asks and secret requests.
- Fixed manual Ask window opening when automatic display is disabled.
- Added Crew session renaming from the session list and CLI.
- Added Crew session archiving and restoration without starting an agent.
- Added permanent Crew session deletion after confirmation.
- Added file attachments to the first message in a new Crew session.
- Added CLI commands to read, edit, and delete Crew shared notes.
- Removed automatic shared-note accumulation when child tasks finish.
- Added direct messaging to sessions of other Crews on the same computer.
- Improved profile removal confirmation and explanations when removal is blocked.
- Added task switching, completion, and deletion in Settings before removing an account profile.
- Reduced typing and Japanese composition delays in the chat composer when many tasks exist.
- Fixed Crews remaining stuck when Codex cannot resume a saved conversation.
- Fixed Crew interruptions and Send now when older deliveries have uncertain results.
- Added PWA host-update detection and reload prompts.
- Added restoration of unsent Crew and new-session drafts after reloading the PWA.
- Changed the PWA send queue to start collapsed, leaving more room for the conversation.
- Fixed new Crew sessions appearing late in connected PWA lists.
- Changed Crew screen and main-session menus to use Crew actions consistently.
- Removed attachment file names from PWA upload URLs.

<details>
<summary>日本語のリリースノート</summary>

- タスク一覧の「Ask」から、全タスクの回答待ちをまとめて開けるようになりました。
- タスクやクルーのセッションにマウスを重ね、その場で Ask を確認・回答できるようになりました。
- Ask の一覧をまとめて展開・折りたたみでき、個別にも開閉できるようになりました。
- Dock のバッジを、未回答の Ask と秘密の入力の件数にそろえました。
- Ask ウィンドウの自動表示がオフでも、手動で別ウィンドウを開けるようにしました。
- クルーのセッションの名前を、一覧や CLI から変更できるようになりました。
- クルーのセッションをアーカイブし、エージェントを起動せず一覧に戻せるようになりました。
- 不要なクルーのセッションを、確認してから完全削除できるようになりました。
- クルーの新しいセッションで、最初のメッセージにファイルを添付できるようになりました。
- クルーの共有メモを CLI から読み取り・編集・削除できるようになりました。
- 子タスクの終了時に共有メモが自動で増え続ける動作を見直しました。
- 同じコンピューターの別クルーのセッションへ、直接メッセージを送れるようになりました。
- アカウントのプロファイルを削除する時の確認と、削除できない理由の表示を改善しました。
- 使用中のプロファイルを削除する時、設定画面で対象タスクの切り替え・完了・削除を選べるようになりました。
- タスクが多い時の、会話の入力欄での文字入力と日本語変換の遅れを軽減しました。
- Codex の保存済み会話を再開できない時に、クルーが止まり続ける問題を修正しました。
- 送信結果を確認できない項目が残っていても、クルーへの割り込みと「今すぐ送信」が働くようにしました。
- PWA が本体の更新を検出し、必要な時に再読み込みを案内するようになりました。
- PWA のクルーと新規セッションの未送信文を、再読み込み後も復元できるようになりました。
- PWA の送信キューを初めは折りたたみ、会話を見やすくしました。
- 新しく作ったクルーのセッションが、接続中の PWA の一覧へすぐ反映されるようにしました。
- クルー画面とメインセッションの操作メニューを「クルー操作」にそろえました。
- PWA から添付するファイル名が、送信先 URL に含まれないようにしました。

</details>

## v5.4.0 — 2026-12-10

**Type:** minor · **Platforms:** macOS, Linux

<!-- changeTypes: improvement, feature, feature, feature, feature, feature, fix, feature, feature -->

- Free AGI Lab accounts can now have up to three Crews (previously one). AGI Lab members still have no limit.
- Added a harness and model choice for each Crew session, in the input area’s model menu and when creating a new session.
- Added Cockpit Recap 2026 in Settings → Stats, with Special Thanks at the end. It is also available from the sidebar from December 15 through January 15.
- Added automatic continuation once for paused turns when usage capacity returns. You can turn this off in Settings.
- Added the ability to open answered Ask cards to review the questions and answers.
- Added Settings… to the Mac application menu and named the menu AGI Cockpit.
- Fixed help and open failing without arguments in the Windows cockpit CLI (PowerShell).
- Added a session list beside Crew rows when you hover over them.
- Added actual profile pictures of DM contacts to Crew session lists.

<details>
<summary>日本語のリリースノート</summary>

- 無料の AGIラボのアカウントで持てるクルーを、1 体から 3 体に増やしました。AGIラボ会員は今までどおり上限がありません。
- クルーの会話（セッション）ごとに、入力欄のモデルメニューや新しいセッションを作る時に、ハーネスとモデルを選べるようになりました。
- Cockpit Recap 2026 を設定の「統計」から開けるようになりました。12 月 15 日〜1 月 15 日はサイドバーからも開けます。最後には Special Thanks を掲載しています。
- 利用の上限が戻ったら、止まったターンを 1 回だけ自動で続けるようになりました。設定でオフにできます。
- 答えた Ask のカードから、問いの内容と答えを開けるようになりました。
- Mac のアプリメニューに「設定…」を追加し、メニューの名前を AGI Cockpit に揃えました。
- Windows の cockpit CLI（PowerShell）で、引数なしの help・open が失敗する不具合を修正しました。
- クルーの行にポインターを乗せると、そのクルーのセッションの一覧が横に出るようになりました。
- クルーのセッションの一覧で、DM の相手のプロフィール画像を表示するようになりました。

</details>

## v5.3.0 — 2026-12-09

**Type:** minor · **Platforms:** macOS, Linux

<!-- changeTypes: feature, feature, change, feature, feature, feature, feature, change, feature, feature, feature, feature, change, feature, security, feature, fix, change, fix, improvement, improvement, feature, fix, feature, feature, fix, change, fix, fix, remove, fix, change, feature, fix, fix, fix, improvement, improvement, improvement, improvement, fix -->

- Added Stats in Settings to view usage for this year, a month, or all time.
- Added a choice of conversations per place or a single shared conversation for each Crew.
- Changed Crew sessions to appear inside the Crew screen and remember the last conversation opened.
- Added resizing of the Crew session list and dragging its edge to collapse or expand it.
- Added pinning of Crew sessions in the session list.
- Added new Crew conversations that stay within Cockpit and do not send to external chats.
- Added closing and restarting of individual Crew sessions.
- Changed Crew restarts to reset only the main conversation and preserve place sessions.
- Added copying of a Crew session ID from its menu.
- Added CLI messaging to a specific Crew session on another computer.
- Added a Memory tab to Crew settings.
- Added nightly or weekly memory tidying for Claude Crews, with an option to undo it.
- Changed Crews and their child tasks to keep memory in the Crew home instead of using Claude or Codex automatic memory.
- Added opening and sending a direct message to one person from a Crew.
- Added destination confirmation before a Crew sends outside the place where a request arrived.
- Added a hook to check Crew messages before sending and block messages that fail the check.
- Fixed Crew periodic checks to read long checklists through to the end.
- Changed threads within a Slack DM to stay in the same Crew conversation.
- Fixed Slack messages sent by people through apps being mistaken for bot messages.
- Improved Discord DM refusal errors to retain the error code and distinguish them from connection permission errors.
- Improved Discord button handling to process interactions even after the response deadline.
- Added selection of an existing Chatwork contact as the owner during Crew setup.
- Fixed old unconfirmed deliveries blocking later owner requests.
- Added the sending Crew ID to messages between Crews on the same computer.
- Added current activity beneath the latest output in active conversations.
- Fixed stopping an active turn while an additional instruction is awaiting a response.
- Changed stalled Claude and Codex turns to end after 18 minutes without output and reconnect to the same conversation on the next message.
- Fixed Autorun tasks being marked complete when interrupted by an account switch.
- Fixed inconsistent Claude sign-in status between Settings and chat and signed-out notices remaining after sign-in.
- Removed default accounts confirmed to be signed out from the account list for new tasks.
- Fixed Crew settings for Antigravity models without thinking levels.
- Changed agent settings to Harnesses and made enabled harnesses easier to choose.
- Added larger Ask images and navigation between images while enlarged.
- Fixed Ask videos losing their playback position when enlarged or restored and playing twice.
- Fixed tall HTML attached to Ask choices being cut off before the end.
- Fixed restoring unanswered Ask windows after restarting Cockpit.
- Improved Markdown preview tables to keep short columns readable and scroll horizontally on narrow screens.
- Reduced Markdown rendering work while responses are streaming.
- Improved the background process panel to preserve conversation space.
- Improved Mac memory pressure notices to avoid showing them for small increases in Cockpit memory use.
- Fixed a macOS crash caused by terminal notifications during app shutdown.

<details>
<summary>日本語のリリースノート</summary>

- 設定に「統計」を追加し、今年・月・全期間の利用状況を確認できるようになりました。
- クルーごとに、会話を場所別に分けるマルチセッションと、ひとつにまとめるシングルセッションを選べるようになりました。
- クルーのセッションをクルー画面内の一覧にまとめ、前回開いていた会話へ戻れるようになりました。
- クルーのセッション一覧の幅を調整し、端をドラッグして折りたたみ・展開できるようになりました。
- クルーのセッションを一覧にピン留めできるようになりました。
- 外部チャットに送らない、Cockpit内だけのクルーの会話を新しく作れるようになりました。
- クルーのセッションを個別に閉じたり、始め直したりできるようになりました。
- クルー全体の「始め直す」で、場所別の会話を残してメインの会話だけを始め直すようになりました。
- クルーのセッションIDをメニューからコピーできるようになりました。
- 別のコンピューターにあるクルーの特定のセッションへ、CLIからメッセージを送れるようになりました。
- クルー設定に「記憶」タブを追加しました。
- Claudeを使うクルーの記憶を毎晩・週1回に整理し、必要に応じて元に戻せるようになりました。
- クルーとその子タスクでは、Claude・Codexの自動記憶を使わず、クルーのホームに記憶をまとめるようになりました。
- クルーから一人へのDMを新しく開いて送れるようになりました。
- クルーが依頼元と違う場所へ送る場合、宛先を確認してから送るようになりました。
- クルーが送る前にフックで点検し、通らなければ送信を止められるようになりました。
- クルーの定期確認で、長いチェックリストの末尾まで読み取るようになりました。
- SlackのDM内のスレッドを、同じクルーの会話で扱うようになりました。
- Slackで人がアプリ経由で送ったメッセージを、ボットの発言と誤認する問題を修正しました。
- DiscordのDM送信が拒否された際、接続の権限不足と区別して理由番号を返すようになりました。
- Discordのボタン操作が応答期限を過ぎても、届いた操作を処理できるようになりました。
- Chatworkのクルー初期設定で、既存のコンタクトからオーナーを選べるようになりました。
- 古い送信結果未確認の項目が、その後のオーナー依頼を妨げる問題を修正しました。
- 同じコンピューターのクルー間メッセージで、送り主のクルーIDを確認できるようになりました。
- 作業中の会話の末尾に、現在の処理が分かる進行状況を表示するようになりました。
- 追加の指示への応答待ちでも、実行中のターンを停止できるようになりました。
- Claude・Codexが18分間無出力になった場合に終了し、次の発言で同じ会話へつなぎ直せるようになりました。
- アカウント切替で中断された自動実行を、途中で完了扱いにする問題を修正しました。
- Claudeのサインイン状態を設定とチャットで揃え、サインイン後も未サインイン通知が残る問題を修正しました。
- 新しいタスクのアカウント一覧で、サインインのないデフォルト候補を表示しないようになりました。
- Antigravityのクルーで、思考レベルに対応しないモデルの設定を修正しました。
- 設定のエージェント関連の項目を「ハーネス」に揃え、使用するハーネスを選びやすくしました。
- Askの画像を大きく表示し、拡大したまま前後の画像へ移れるようになりました。
- Askの動画を拡大・縮小した際に再生位置を引き継ぎ、二重再生を防ぐようになりました。
- Askの選択肢に付けた縦長のHTMLを、最後まで読めるようになりました。
- 再起動時に、未回答のAskのウィンドウを復元する処理を修正しました。
- Markdownプレビューの表で短い列が潰れないようにし、狭い画面では横にスクロールできるようにしました。
- 回答を表示している最中のMarkdown描画を軽くしました。
- バックグラウンド処理の一覧が会話の表示領域を圧迫しないようにしました。
- Macのメモリ不足通知を見直し、Cockpitの増加が小さい場合には表示しないようにしました。
- macOSで終了処理中にターミナルの通知が届くとアプリが異常終了する問題を修正しました。

</details>

## v5.2.6 — 2026-12-05

**Type:** patch · **Platforms:** macOS, Linux

<!-- changeTypes: change, feature, improvement, fix -->

- Changed progress to a single Working row from the moment a message is sent, replacing the Thinking indicator.
- Added small preview cards for Markdown (.md) and PDF attachments. PDFs on Linux continue to show the filename.
- Improved settings search in ⌘K to find settings by screen names such as Shortcuts and Crews.
- Fixed a conversation loading failure after requests between Crews on Windows.

<details>
<summary>日本語のリリースノート</summary>

- メッセージを送った直後から進行状況を「作業中」の1行にまとめ、「思考中」の表示をなくしました。
- Markdown（.md）とPDFの添付を、中身の一部が見える小さなカードで表示します（LinuxのPDFは従来のファイル名表示）。
- ⌘Kの設定検索で「ショートカット」「クルー」などの画面名からも設定を探せるようになりました。
- Windowsでクルー間の依頼後に会話の読み込みが失敗する不具合を修正しました。

</details>

## v5.2.5 — 2026-12-04

**Type:** patch · **Platforms:** macOS, Linux

<!-- changeTypes: feature, feature, change, change, remove, feature, feature, remove, improvement, change, change, fix, fix, feature, fix, fix, feature, improvement, fix, fix, fix, feature -->

- Added settings search to ⌘K / Ctrl+K, with direct navigation to each setting.
- Added shared Crew defaults with individual overrides for each Crew.
- Changed Crew role storage to CREW.md so child tasks do not inherit the parent Crew’s role. Existing roles migrate automatically.
- Changed child tasks to start in their parent task’s or Crew’s folder when no folder is specified.
- Removed Crew creation from Settings; use New Crew to create one.
- Added priority, newest-first, and oldest-first sorting for Asks, saved per device.
- Added support for opening multiple Asks in the list and collapsing each by selecting its heading.
- Removed Show in conversation from the Ask list.
- Improved Ask startup to continue past saved items that cannot be restored and retry server startup failures automatically.
- Changed running turns to start collapsed to one row, with details available on demand.
- Changed non-image attachments to appear as files instead of inserting internal metadata into the message field.
- Fixed task attachment images failing to display in the PWA.
- Fixed scroll jumps and duplicated text when long Crew conversations refresh.
- Added owner notifications when Crew chat connections need attention, such as signing in again.
- Fixed Send now being refused after Crew auto-compaction ends, and added explanations when sending is unavailable.
- Fixed Autorun tasks completing during Send now and losing the queued message.
- Added support for authentication, usage, and model lists in Grok Build CLI 2.x.
- Added an explanation when no displayable replies can be loaded from Grok’s external history.
- Fixed Antigravity startup to use its current default model when a saved model is no longer available.
- Fixed additional Antigravity accounts remaining signed out in Cockpit after a successful sign-in.
- Fixed Cockpit CLI connections to the local app when a proxy is configured.
- Added Windows restart registration so the Store app can restart after an update.

<details>
<summary>日本語のリリースノート</summary>

- ⌘K / Ctrl+K から設定項目を検索し、該当する設定へ移動できるようにしました。
- クルー共通の既定設定をまとめて変更し、クルーごとに個別の値も設定できるようにしました。
- クルーの役割を CREW.md に移し、子タスクに親クルーの役割が混ざらないようにしました。既存の役割は自動で移行します。
- 子タスクの作業フォルダを指定しない場合、親のタスクやクルーと同じフォルダで始まるようにしました。
- クルーの作成入口を「新しいクルー」にまとめ、設定画面からの作成をなくしました。
- Ask を重要度順・新しい順・古い順で並べ替え、端末ごとに選択を保存できるようにしました。
- Ask の一覧で複数の Ask を同時に開き、見出しを押して折りたためるようにしました。
- Ask の一覧から「会話で見る」をなくしました。
- 保存された Ask の一部を復元できなくても起動を続け、Ask サーバーの起動失敗を自動で再試行するようにしました。
- 作業中のターンも最初から1行に折りたたみ、必要な時に詳細を開けるようにしました。
- 画像以外の添付ファイルも、入力欄に内部情報を入れずファイルとして表示するようにしました。
- スマホやブラウザーの PWA で、タスクに添付した画像が表示されない不具合を直しました。
- 長いクルーの会話で、履歴の更新時に表示位置が飛んだり本文が重複したりする不具合を直しました。
- クルーのチャット接続で再認証などの対応が必要になった時、オーナーへ知らせるようにしました。
- クルーの自動圧縮が終わった後も「今すぐ送信」が拒否される不具合を直し、送れない理由を表示するようにしました。
- 自動実行の「今すぐ送る」の途中でタスクが完了し、送信内容が失われる不具合を直しました。
- Grok Build CLI 2.x の認証・使用量・モデル一覧に対応しました。
- Grok の外部履歴から表示できる回答を読み込めない時に、その状態を案内するようにしました。
- Antigravity に保存されたモデルが使えなくなっていても、現在の既定モデルで起動できるようにしました。
- 追加の Antigravity アカウントで、ログイン成功後もログアウト中と表示される不具合を直しました。
- プロキシを設定した環境でも、Cockpit CLI がこの端末の Cockpit に接続できるようにしました。
- Windows Store 版で、更新後にアプリを起動し直せるよう Windows へ再起動を登録するようにしました。

</details>

## v5.2.4 — 2026-12-02

**Type:** patch · **Platforms:** macOS, Linux

<!-- changeTypes: feature, feature, feature, feature, feature, fix, fix, improvement, fix, improvement, improvement, feature, security, security, fix, improvement, change -->

- Added a searchable, filterable Ask list in the desktop right side panel, with links to each Ask in its original conversation.
- Added updates to unanswered Asks while preserving draft answers.
- Added optional Ask deadlines. Expired Asks close and notify the task or Crew.
- Added Crews to the ⌘K search, with filters for unread items, Crews, and tasks.
- Added an option to update all outdated agent CLIs together.
- Fixed Explorer to reflect the current project folders after they change.
- Fixed Remote Access HTTPS settings being overwritten by older settings.
- Improved Remote Access HTTPS certificate acquisition to allow more time and clarify failure reasons.
- Fixed old certificate acquisition errors remaining after a successful retry.
- Reduced PWA disconnections when responses are briefly delayed during synchronization.
- Reduced the data synchronized to the PWA when settings or recent folders change.
- Added counts and reasons for unreadable Google Chat messages in connection settings and Crew status.
- Fixed Crews sending with outdated authorization when connections or permissions changed while a send was waiting.
- Fixed cases where parts of credentials were not masked in diagnostic output.
- Fixed device code requests failing during the limited Linux setup.
- Added safe HTTP error details for device authorization in the limited Linux setup.
- Changed the PWA status bar on iPhone. Remove and add its Home Screen icon again to apply the change.

<details>
<summary>日本語のリリースノート</summary>

- デスクトップの右サイドパネルで、Ask を一覧・検索・絞り込みで探し、元の会話の位置へ移動できるようにしました。
- 未回答の Ask の内容を、途中の入力を保ったまま更新できるようにしました。
- Ask に期限を設定できるようにしました。期限を過ぎると閉じ、タスクやクルーへ期限切れを通知します。
- ⌘K の検索でクルーを探し、未読・クルー・タスクで絞り込めるようにしました。
- 更新のあるエージェントの CLI を、まとめて更新できるようにしました。
- プロジェクトのフォルダを変更した時に、エクスプローラーにも現在のフォルダが反映されるようにしました。
- リモートアクセスの HTTPS 設定が、古い設定の保存で戻ってしまう不具合を直しました。
- リモートアクセスの HTTPS 証明書の取得に時間がかかる場合に対応し、失敗の理由を分かりやすくしました。
- HTTPS 証明書の取得に成功した後も、前の取得エラーが残る不具合を直しました。
- スマホ（PWA）の同期中に応答が一時的に遅れても、接続が切れにくくしました。
- 設定や最近のフォルダの変更時に、スマホ（PWA）へ送る同期データを減らしました。
- Google Chat で読み取れなかったメッセージの件数と理由を、接続設定やクルーの状態から確認できるようにしました。
- クルーが送信を待つ間に接続や権限が変わった場合、古い許可のまま送信しないようにしました。
- 診断ログなどで、認証情報の一部が伏せられずに残るケースを修正しました。
- Linux の限定セットアップで、デバイスコードの発行が失敗する不具合を直しました。
- Linux の限定セットアップで、デバイス認証の通信エラーの詳細を秘密情報を含めずに確認できるようにしました。
- iPhone のホーム画面から開く PWA のステータスバーの変更は、ホーム画面のアイコンを追加し直すと効きます。

</details>

## v5.2.3 — 2026-12-01

**Type:** patch · **Platforms:** macOS, Linux

<!-- changeTypes: fix, improvement -->

- Fixed an issue in Ask on mobile (PWA) where images, videos, and audio appeared together at the top instead of their specified positions in the text or choices.
- Changed agent CLI installations and updates to run in the background, so you can keep using the app while they finish.

<details>
<summary>日本語のリリースノート</summary>

- スマホ（PWA）の Ask で、画像・動画・音声が本文や選択肢の指定の場所に出ず、上にまとめて出る不具合を直しました
- エージェントの CLI のインストールと更新を、画面を止めずに裏で進めるようにしました（更新の途中もほかの操作ができます）

</details>

## v5.2.2 — 2026-12-01

**Type:** patch · **Platforms:** macOS, Linux

<!-- changeTypes: feature, change, improvement, remove -->

- Added images, video, audio and HTML within Ask text, individual questions and choices. Image choices can be clicked to select them, and choices adapt to the window width.
- Changed the agent display name from Grok to Grok Build.
- Added guidance for moving sign-ins for additional Codex accounts to the OS credential store when they have not yet been migrated.
- Removed the terms notice when selecting Antigravity for a Crew following an update to Google’s terms.

<details>
<summary>日本語のリリースノート</summary>

- Ask の本文の途中・各問い・選択肢に、画像・動画・音声・HTML を入れられるようにしました。画像の選択肢は押して選べ、選択肢は窓の幅に合わせて並びます。
- エージェントの表示名「Grok」を「Grok Build」に変えました。
- Codex の追加アカウントで、OS の保管庫へ移っていないサインインに、移し方の案内を出すようにしました。
- Google の規約更新に合わせて、Antigravity のクルーを選ぶ時の規約の注意を外しました。

</details>

## v5.2.1 — 2026-12-01

**Type:** patch · **Platforms:** macOS, Linux

<!-- changeTypes: fix, change, feature, feature, change, feature -->

- Fixed a regression in 5.2.0 that marked additional Codex accounts signed in with ChatGPT as signed out, stopping their Crews and tasks.
- Changed conversations to fold work into one row after each turn finishes. Click the row to expand it.
- Added the list menu to task and Crew detail screens, including rename and delete.
- Added recent searches to desktop task search.
- Changed new Codex Crews and Crews switched to Codex on Windows to start with Full access.
- Added cockpit open folder so agents can open a folder in Explorer or Finder.

<details>
<summary>日本語のリリースノート</summary>

- Codex の追加アカウントで ChatGPT にサインインしている時、5.2.0 で「未サインイン」になりクルーやタスクが止まる不具合を直しました。
- 会話の途中の作業を、終わったターンごとに 1 行に畳んで表示するようにしました。押すと開きます。
- タスクとクルーの詳細の画面からも、一覧と同じメニュー（名前の変更・削除など）を開けるようにしました。
- デスクトップのタスク検索に、直近の検索履歴を表示するようにしました。
- Windows で Codex のクルーを新しく作る・切り替える時は、フルアクセスで始まるようにしました。
- エージェントがフォルダをエクスプローラー・Finder で開けるコマンド（cockpit open folder）を追加しました。

</details>

## v5.2.0 — 2026-11-30

**Type:** minor · **Platforms:** macOS, Linux

<!-- changeTypes: feature, feature, change, change, feature, security, security, change, change -->

- Added Antigravity as a Crew agent, with a notice about Google’s terms when you select it.
- Added support for Crew icons and banners in supported formats including GIF and WebP, preserving animation on Discord.
- Changed Crews to use Ask for owner questions and confirmations, including their first introduction.
- Changed new Crews using agents without automatic approval review to start with full access.
- Added the actual model reported by the session to Crew settings.
- Improved credential storage by moving Google sign-in information and selected additional-account credentials into supported OS secure stores.
- Removed the dedicated Slack CLI sign-in after setup or profile changes. Changes now require signing in again.
- Changed Crews to record lasting rules from their owner in AGENTS.md.
- Changed the Crew AGENTS.md instruction limit from 4,000 to 12,000 characters.

<details>
<summary>日本語のリリースノート</summary>

- クルーのエージェントに Antigravity を選べるようになりました。選ぶ際に Google の利用規約についての注意を表示します。
- クルーの Discord のアイコンとバナーに、対応する GIF・WebP などの画像を使い、アニメーションを保ったまま送れるようになりました。
- クルーがオーナーへの質問や確認を、初回の案内も含めて Ask で出すようになりました。
- 自動審査のないエージェントで作る新しいクルーは、フルアクセスで始まるようになりました。
- クルーの設定で、セッションが報告する実際のモデルを確認できるようになりました。
- Google のサインイン情報や追加アカウントの資格情報などを、対応する OS の保管庫へ保存するようにしました。
- Slack の設定やプロフィール変更が終わると、Cockpit 専用 Slack CLI のサインイン情報を削除するようにしました。変更時は再サインインします。
- クルーが、オーナーから伝えられた今後も使うルールを AGENTS.md に書き留めるようになりました。
- クルーの AGENTS.md に書ける指示を、4,000 字から 12,000 字に増やしました。

</details>

## v5.1.2 — 2026-11-29

**Type:** patch · **Platforms:** macOS, Linux

<!-- changeTypes: feature, feature, feature, fix, improvement -->

- Added support for Crews to reread their own messages in every context.
- Added controls in Settings and the CLI to add or remove a Crew’s Discord profile banner.
- Added Crew commands to read, add, and remove Discord forum post tags and close or reopen posts.
- Fixed sign-in screen flicker when the PWA reconnects on Android and other devices.
- Improved Crew check-ins to read the next check time and evidence in matter notes and report missing information.

<details>
<summary>日本語のリリースノート</summary>

- クルーが、どの場面でも自分の送った発言を読み返せるようになりました。
- クルーの Discord のプロフィールのバナーを、設定と CLI から付け外しできるようになりました。
- クルーが Discord のフォーラムの投稿のタグを読む・付ける・外し、投稿を閉じる・開き直せるようになりました。
- Android などの PWA で、つなぎ直しのたびにサインインの画面がちらつかないようにしました。
- クルーの用件のメモの「次に確かめる時刻」「根拠」を見回りで読み、欠けを知らせるようになりました。

</details>

## v5.1.1 — 2026-11-28

**Type:** patch · **Platforms:** macOS, Linux

<!-- changeTypes: feature, fix, feature, improvement, improvement, feature, improvement -->

- Added Send now for queued Ask answers in Crew conversations.
- Fixed missing sign-in dialogs for sites requiring HTTP authentication in the in-app browser.
- Added owner notifications when people are waiting for a reply while Crew DM intake is off.
- Improved errors for messages sent to stopped tasks, with guidance on resuming them.
- Improved text wrapping in table images sent by Crews.
- Added Crew notifications when descendant tasks wait for approval or an answer.
- Improved PWA inbox cards to leave more room for their content.

<details>
<summary>日本語のリリースノート</summary>

- クルーの会話で、待機中の Ask の答えを「今すぐ送信」できるようになりました。
- 内蔵ブラウザで、ID・パスワードを求めるサイトの入力窓が表示されるようになりました。
- クルーの DM の受け取りがオフのとき、返信を待っている人がいることを持ち主に知らせるようになりました。
- 止まっているタスクに送信したとき、停止中だと分かるエラーと再開の案内を返すようになりました。
- クルーが送る表の画像で、文の折り返しを読みやすくしました。
- 孫以下のタスクが承認待ち・質問待ちになったとき、上のクルーにも知らせるようになりました。
- PWA の受信箱のカードを見やすくし、本文を表示できる範囲を広げました。

</details>

## v5.1.0 — 2026-11-27

**Type:** minor · **Platforms:** macOS, Linux

<!-- changeTypes: feature, feature, improvement, fix, improvement, feature, improvement, fix, fix, improvement, fix, change, security, security, security, improvement, improvement -->

- Added support for up to 10 open Asks per task.
- Added a choice of subscription sign-in or API key authentication for each Claude account profile.
- Improved Claude API key profiles to show key status instead of a signed-out message.
- Fixed links in the terms consent screen so they open in your browser.
- Improved terms updates so a contact-only correction does not require renewed consent.
- Added a right-click menu to browser tabs for duplication, closing tabs to the right, and closing other tabs.
- Improved model names in Settings to wrap instead of being cut off.
- Fixed duplicated text when confirming Japanese input while renaming projects and tasks.
- Fixed repeated delivery of old child-task approval notices after the child task finishes.
- Improved Crews to read text in Discord card-style messages.
- Fixed communication with Crews and projects on other PCs for affected Tailscale accounts.
- Changed the Agent label in Crew settings to Harness.
- Changed new Crews to accept DMs from owners by default and require confirmation before extending access to everyone allowed to talk.
- Improved Crew instructions to require owner approval before importing or running outside files requested by others.
- Improved Crew instructions to limit skill creation and changes to owner requests.
- Improved child-task instructions to request parent decisions through Ask.
- Improved help for Crews joining Talk Rooms together.

<details>
<summary>日本語のリリースノート</summary>

- 1つのタスクで同時に確認できるAskを10件まで増やしました。
- Claudeの認証方式を、アカウントのプロファイルごとにサブスクリプションまたはAPIキーから選べるようにしました。
- APIキー方式のClaudeプロファイルでは、「未ログイン」の代わりにキーの保存状態を表示するようにしました。
- 利用規約の同意画面で、本文中のリンクを開けるようにしました。
- 連絡先のみを修正した利用規約への更新では、同意済みの方に再同意を求めないようにしました。
- 内蔵ブラウザのタブに、複製や右側・他のタブを閉じる操作ができる右クリックメニューを追加しました。
- 設定で長いモデル名が途中で切れず、折り返して表示されるようにしました。
- プロジェクト名などを日本語で変更するとき、変換確定で文字が重複する不具合を修正しました。
- 子タスクの終了後に、古い承認待ちの通知が何度も親へ届く不具合を修正しました。
- Discordのカード形式のメッセージに含まれる文字を、クルーが受け取れるようにしました。
- 一部のTailscaleアカウントで、ほかのPCのクルーやプロジェクトとやり取りできない不具合を修正しました。
- クルー設定の「エージェント」を「ハーネス」に統一しました。
- 新規クルーがDMを受け取る相手の既定をオーナーのみにし、話せる人の全員へ広げる前に確認するようにしました。
- オーナー以外の依頼で外部ファイルを取り込んだり実行したりする前に、クルーがオーナーへ確認するルールを明記しました。
- クルーがスキルを作成・変更するのは、オーナーから依頼された場合に限るルールを明記しました。
- 子タスクが親へ判断を求めるときは、Askで確認するルールを明記しました。
- クルー同士がTalk Roomへ参加する手順をヘルプで分かりやすくしました。

</details>

## v5.0.1 — 2026-11-26

**Type:** patch · **Platforms:** macOS, Linux

<!-- changeTypes: fix, fix -->

- Fixed some tasks and Crews staying missing from the task list right after launch.
- Fixed parts of tool output sometimes appearing twice when earlier conversation history is loaded.

<details>
<summary>日本語のリリースノート</summary>

- 起動の直後に、タスクの一覧から一部のタスクやクルーが抜けたままになる不具合を直しました。
- 会話の記録をさかのぼって読み込んだ時に、ツールの出力の一部が二重に表示されることがある不具合を直しました。

</details>

## v5.0.0 — 2026-11-26

**Type:** major · **Platforms:** macOS, Linux

<!-- changeTypes: feature, feature, feature, feature, improvement, change, fix, fix -->

- Added Crews (beta): give work to Crews with their own roles and memory from AGI Cockpit, Discord, or Slack. You can use your first Crew with a free AGI Lab account.
- Added Missions: hand long-term goals to Crews and check progress and pending decisions in one place.
- Added connecting to AGI Cockpit on your PC from a phone or browser by signing in with the same AGI Lab account (for members; your PC must be running).
- Added opening tasks running on another PC in the desktop app on this one to read the conversation, give more instructions, and answer Asks (for members).
- Improved Fleet: split work across multiple AI agents, track progress, and resume from where it stopped.
- Added a prompt to agree to the Terms of Use (revised November 26, 2026) at launch.
- Fixed the back and forward buttons being unclickable in a narrow window with the right panel open while the collapsed task list is previewed.
- Fixed Google Chat setup getting stuck on "Could not verify the Crew's Google Cloud project".

<details>
<summary>日本語のリリースノート</summary>

- 役割と記憶を持つクルー（β）に、AGI Cockpit や Discord・Slack から仕事を頼めます。1 体目は無料の AGIラボのアカウントで使えます。
- 長い目標をミッションとしてクルーに任せ、進み具合と判断待ちをまとめて確かめられます。
- スマートフォンやブラウザーから、PC と同じ AGIラボのアカウントでサインインして、PC の AGI Cockpit につなげます（会員向け。PC が動いている間）。
- 別の PC で動いているタスクも、手元の PC のアプリで開いて、会話の確認・追加の指示・Ask への回答ができます（会員向け）。
- 複数の AI に仕事を手分けさせる Fleet で、進み具合を見ながら、止まった所から再開できます。
- 利用規約（2026年11月26日改定）への同意を、起動の時にお願いするようにしました。
- タスクの一覧を畳んで一時表示した時、右のパネルを開いた狭い窓でも、戻る・進むのボタンを押せるようにしました。
- Google Chat の設定が「クルーの Google Cloud プロジェクトを確かめられませんでした」で止まり続ける不具合を直しました。

</details>

## v4.142.1 — 2026-11-25

**Type:** patch · **Platforms:** macOS, Linux

- Fixed the expand button at the top left not opening the task list when the list is collapsed.

<details>
<summary>日本語のリリースノート</summary>

- タスクの一覧を畳んだ時、左上の展開のボタンを押しても一覧が開かない不具合を直しました。

</details>

## v4.142.0 — 2026-11-25

**Type:** minor · **Platforms:** macOS, Linux

- Added an option to omit successful completion notifications to the parent Crew for Crew-created Terminal autoruns.
- Added a new Google Chat connection method that avoids periodic Google sign-ins. Registration and approval are required, and migrated connections do not automatically fall back to the previous method.
- Fixed missing conversation history caused by background updates in long-running tasks.
- Reduced unnecessary disk writes when reloading conversation history.
- Fixed delivery of unsent messages during Codex reconnection, preserving their order after recovery.
- Improved Codex send errors to report a closed connection without waiting for a timeout.
- Fixed sender avatars for messages from Crews on other devices when the task list is limited to this device.
- Fixed the task list toggle position in the header and content showing through when the list is collapsed.
- Changed the collapsed task list preview to open only when hovering over its toggle and close when the pointer leaves the list.
- Reduced repeated agent authentication checks and credential reads when opening Settings or initial setup.
- Added status guidance and recipient and owner notifications when a Windows Codex Crew cannot reply because a command was denied at launch.
- Added guidance when changing a Crew’s agent or approval mode could prevent it from sending replies.

<details>
<summary>日本語のリリースノート</summary>

- Crewが作成したTerminalの自動実行で、正常終了時の親Crewへの通知を省けるようになりました。
- Google Chatの接続を、Googleへの定期的な再サインインが不要な新方式へ切り替えられるようになりました。切り替えには接続の登録・承認が必要で、切り替え後は旧方式へ自動では戻りません。
- 長時間続くタスクで、背景処理の更新によって会話の一部が表示・保存から抜け落ちる問題を修正しました。
- 会話履歴の読み直しに伴う不要なディスク書き込みを減らしました。
- Codexの再接続中に届いた未送信のメッセージを保持し、接続回復後に順番どおり届けるようにしました。
- Codexへの送信経路が切れた際に、タイムアウトまで待たずエラーを知らせるようにしました。
- 手元のタスクだけを表示している場合も、別端末のCrewから届いたメッセージに送り手のアイコンを表示するようにしました。
- タスク一覧の開閉ボタンをヘッダー内の同じ位置に揃え、一覧を畳んだ際に本文が透ける表示を修正しました。
- 畳んだタスク一覧のプレビューは開閉ボタンにマウスを重ねた時だけ開き、一覧外へ移動すると閉じるようにしました。
- 設定や最初の案内を開く際の、エージェントの認証確認と資格情報の重複読み取りを減らしました。
- WindowsのCodex Crewがコマンドの起動拒否で返信できない際に、状態と対処を表示し、未返信の相手とオーナーへ知らせるようにしました。
- Crewのエージェントや承認モードを変更する際に、環境によって返信を送れなくなる可能性を案内するようにしました。

</details>

## v4.141.1 — 2026-11-24

**Type:** patch · **Platforms:** macOS, Linux

- Fixed autorun tasks being marked complete after an interrupted turn.
- Fixed autorun tasks being marked complete while undelivered messages remain.
- Changed Codex installation and updates to skip the official installer’s launch confirmation prompt.

<details>
<summary>日本語のリリースノート</summary>

- 自動実行の「終わったら完了」で、中断されたタスクを完了にしないようにしました。
- 自動実行の「終わったら完了」で、未配送のメッセージが残るタスクを完了にしないようにしました。
- Codexのインストールと更新で、公式インストーラーの起動確認の返答待ちを省くようにしました。

</details>

## v4.141.0 — 2026-11-23

**Type:** minor · **Platforms:** macOS, Linux

- Added a setting to launch Cockpit at OS sign-in in the Windows Store version.
- Changed Crew home navigation to use the Folder tab of the Crew panel.
- Removed extra blank space below the Crew panel tabs.
- Removed the internal ID row from the Crew folder view to make files easier to find.
- Changed Crew panel buttons to show the Crew’s own icon.
- Changed file drops in Ask margins to attach to the nearest answer field and reveal the target field.
- Fixed pending attachments from a previous Ask appearing in the next answer in the browser app.
- Removed question frames in browser-app Asks and aligned choice rows with the desktop layout.
- Changed browser-app Ask text fields to start as one line and expand as you type.
- Changed browser-app Asks to keep the send button at the bottom.
- Changed browser-app Asks to show the close button on the right side of the header.
- Changed Remote Access certificate request and renewal results to appear directly below the action button.
- Fixed image pastes being reported as unsuccessful on some pages despite succeeding in the in-app browser.

<details>
<summary>日本語のリリースノート</summary>

- Windows Store版で、OSへのログイン時にCockpitを起動する設定を追加しました。
- クルーのホーム内のファイルを、クルーパネルの「フォルダ」タブから開けるようにしました。
- クルーパネルのタブ下にあった余分な空白をなくしました。
- クルーのフォルダ表示で、内部IDの行を省いてファイルを見つけやすくしました。
- クルーパネルを開くボタンに、そのクルーのアイコンを表示するようにしました。
- Askの余白にファイルをドロップしたとき、最も近い回答欄に添付し、添付先を表示するようにしました。
- ブラウザー版でAskを切り替えたとき、前のAskの添付処理が次の回答に入り込む問題を修正しました。
- ブラウザー版のAskで質問の枠をなくし、選択肢の表示をデスクトップ版に揃えました。
- ブラウザー版のAskの自由入力欄を、入力に合わせて伸びる1行表示にしました。
- ブラウザー版のAskで送信ボタンを下部に固定しました。
- ブラウザー版のAskを閉じるボタンを、見出しの右側に移しました。
- リモートアクセスの証明書の取得・更新結果を、操作ボタンのすぐ下に表示するようにしました。
- 内蔵ブラウザーで画像の貼り付けに成功しても、一部のページで失敗と判定される問題を修正しました。

</details>

## v4.140.0 — 2026-11-22

**Type:** minor · **Platforms:** macOS, Linux

- Changed CLI task lists to a lightweight view of 100 tasks by default, with pagination. Scripts that rely on full details need --full and pagination.
- Reduced the load when deleting completed tasks in bulk.
- Changed bulk deletion in the browser app to keep Git worktrees when the desktop app is not open.
- Added per-thread message delivery settings and current delivery status for Crew conversations in Discord and Slack.
- Added a way to resume blocked Codex goals in the same task while keeping the objective and budget.
- Fixed stale session-resume warnings remaining after starting a new conversation.
- Fixed Crew heartbeats being cancelled just before delivery.
- Reduced disk writes when saving the in-app browser state.
- Changed unreadable saved sign-in information to show the reason and retry actions instead of treating it as signed out.
- Added a warning on the globe icon when Tailscale-only Remote Access is unavailable.
- Reduced background polling while Tailscale is disconnected and the settings panel is closed.
- Fixed the entire settings panel closing when searching for an Autorun target.

<details>
<summary>日本語のリリースノート</summary>

- CLIのタスク一覧を、既定100件の軽い表示とページ送りに変更しました。詳しい内容を使うスクリプトは、--fullとページ送りへの対応が必要です。
- 完了したタスクをまとめて削除するときの負荷を軽くしました。
- デスクトップが開いていない時にブラウザー版から完了タスクをまとめて削除しても、Gitの作業フォルダーを残すようにしました。
- クルーのDiscord・Slackのスレッドごとに、メッセージの受け取り方を設定し、現在の受信状態を確認できるようになりました。
- 行き詰まったCodexのゴールを、目的や予算を保ったまま同じタスクで再開できるようになりました。
- 新しい会話を始めると、以前の「セッションを再開できません」の警告を解除するように修正しました。
- クルーの定期確認が、配達の直前に取り消される問題を修正しました。
- 内蔵ブラウザーの状態を保存するときの書き込み量を減らしました。
- 保存したサインイン情報を読み取れないとき、未サインインと誤って扱わず、確認できない理由と再試行の操作を表示するようにしました。
- Tailscale限定のリモートアクセスが利用できないとき、地球儀アイコンに警告を表示するようになりました。
- Tailscaleが接続されていない間、設定パネルを閉じているときの確認間隔を延ばし、負荷を軽くしました。
- 自動実行の送信先を検索するとき、設定パネル全体が閉じる問題を修正しました。

</details>

## v4.139.0 — 2026-11-21

**Type:** minor · **Platforms:** macOS, Linux

- Added browser connections by signing in with the same AGI Lab account as the target PC.
- Added a list of connected browsers and CLIs with individual revocation in Remote Access.
- Added AGI Cockpit and AGI Lab logos to the browser connection screen.
- Added separate Crews, Tasks, and Fleet filters to the task list.
- Fixed pinned items to hide child tasks when filtering by Crews or Fleet.
- Added Open and Copy URL actions for this PC in the network device list.
- Changed Ask headings to show larger task icons.
- Changed new tasks to start with No project by default.
- Removed the new temporary folder option from the task creation screen.
- Removed the master folder option from the task creation screen.
- Changed side panel links in conversations to a compact list named after their contents.
- Changed the task list to show larger Crew icons with adjusted spacing.
- Added an Explorer tab for the Crew home in Crew tasks.
- Fixed Antigravity CLI updates to use its own update command, including on Windows.
- Improved performance when grouping side panel links in long conversations.
- Added failure details when Slack setup cannot obtain the required line.
- Added diagnostics for delayed acknowledgements of Discord buttons and Asks.
- Fixed organization credential read timeouts being treated as invalid authentication.
- Fixed unnecessary sign-in requests when reading feedback credentials times out.
- Fixed sign-in state read failures to report a storage error instead of a session mismatch.
- Added redacted failure details and exit codes to CLI image generation errors.

<details>
<summary>日本語のリリースノート</summary>

- ブラウザー版を、接続先PCと同じAGIラボアカウントへのサインインで接続できるようになりました。
- リモートアクセス画面で、接続済みのブラウザーやCLIを確認し、個別に接続を取り消せるようになりました。
- ブラウザー版の接続画面に、AGI CockpitとAGI Labのロゴを表示するようになりました。
- タスク一覧を「クルー・タスク・Fleet」で絞り込めるようになりました。
- クルーやFleetで絞り込んだとき、ピン留めした項目の子タスクを表示しないように修正しました。
- ネットワークの端末一覧で、このPCのページを開いたり、URLをコピーしたりできるようになりました。
- Askの見出しのタスクアイコンを大きくしました。
- 新しいタスクを、既定で「プロジェクトなし」から開始するようになりました。
- タスク作成画面の保存先から、新しい一時フォルダーの選択肢を取り除きました。
- タスク作成画面の保存先から、マスターフォルダーの選択肢を取り除きました。
- 会話内のサイドパネルへのリンクを、開く内容の名前が付いたコンパクトな一覧にしました。
- タスク一覧のクルーのアイコンを大きくし、周囲の余白を調整しました。
- クルーのタスクで、クルーのホームを開くエクスプローラーのタブを追加しました。
- Antigravity CLIの更新に専用の更新コマンドを使い、Windowsでも更新できるように修正しました。
- 長い会話でサイドパネルへのリンクをまとめる処理を軽くしました。
- Slackの接続設定で必要な行を取得できないとき、失敗の種類を表示するようになりました。
- DiscordのボタンやAskへの応答が遅れたとき、原因調査に使える診断記録を追加しました。
- 組織の認証情報の読み取りがタイムアウトしたとき、認証が無効と誤って扱わないように修正しました。
- フィードバックの認証情報の読み取りがタイムアウトしたとき、不要なサインインを求めないように修正しました。
- サインイン中の状態を読み取れないとき、セッション不一致ではなく保存先のエラーとして案内するように修正しました。
- 画像生成に失敗したとき、秘密情報を伏せた失敗の詳細と終了コードをCLIで返すようになりました。

</details>

## v4.138.0 — 2026-11-20

**Type:** minor · **Platforms:** macOS, Linux

- Added drag resizing for the child task list in the right side panel.
- Improved task list updates and task switching performance.
- Changed completed task groups to start collapsed for each project.
- Changed the Crew filter to hide child tasks in the task list.
- Added the sender’s Crew icon to messages from Crews on other devices.
- Fixed overlapping model and reasoning controls in narrow message composers.
- Fixed the right side panel and mobile Ask tab to show the Ask icon.
- Added a typing indicator in Discord DMs after an Ask answer, until the Crew replies.
- Added visual-mode tasks using the default Antigravity account.
- Added command approvals before execution in Antigravity visual mode.
- Fixed file names containing Japanese and other special characters, staged status, and changed-line counts in the changed files list.
- Changed Crews to reply in the channel without automatically creating a thread, using thread replies only when explicitly requested.
- Changed ordinary Google Chat replies to replace the Thinking message with the reply instead of deleting it.
- Fixed answering Asks using buttons in Google Chat.
- Fixed additional instructions sent to busy Antigravity, Cursor, and Qoder visual-mode tasks to queue and arrive in order.
- Added immediate instructions to running Antigravity turns through Send now without stopping the turn.

<details>
<summary>日本語のリリースノート</summary>

- 右サイドパネルの子タスク一覧の幅を、ドラッグで調整できるようになりました。
- タスク一覧の更新やタスクの切り替えを軽くしました。
- 完了したタスクのプロジェクト別グループを、最初は折り畳んで表示するようになりました。
- 一覧をCrewで絞り込むと、子タスクを表示せずCrewだけを表示するようになりました。
- 別の端末のCrewから届いたメッセージに、送り手のCrewのアイコンを表示するようになりました。
- 狭い入力欄でモデルと推論の選択項目が重ならないように修正しました。
- 右サイドパネルとスマートフォンのAskタブに、Askのアイコンを表示するように修正しました。
- DiscordのDMでAskに答えると、Crewが返事をするまでそのDMに入力中の表示が出るようになりました。
- Antigravityの既定のアカウントで、画面モードのタスク実行に対応しました。
- Antigravityの画面モードで、コマンド実行前の承認に対応しました。
- 変更ファイル一覧で、日本語などを含むファイル名、ステージ済みの状態、変更行数を正しく表示するように修正しました。
- クルーがチャンネルで呼ばれたときに自動でスレッドを作らず、スレッドへの返信を指定した場合だけ使うようにしました。
- Google Chatの通常の返事では、「考えています…」を削除せず、そのメッセージを返事に書き換えるようにしました。
- Google Chatに届いたAskのボタンから回答できない問題を修正しました。
- 作業中のAntigravity・Cursor・Qoderの画面モードへ送った追加の指示を、順番に届けるように修正しました。
- Antigravityで「割り込んで今すぐ送信」を使うと、実行中のターンを止めずに追加の指示を届けるようになりました。

</details>

## v4.137.0 — 2026-11-19

**Type:** minor · **Platforms:** macOS, Linux

- Added the option to pin tasks and Crews at the top of their project.
- Changed completed task lists to group tasks by project or working folder.
- Added deprecation notices for Master and guidance for moving to Crews.
- Fixed the New Task model list overlapping the controls at the top of the screen.
- Fixed task lists to show a yellow question mark while waiting for an Ask answer.
- Fixed Antigravity usage display to show five-hour and weekly remaining usage by model group.
- Fixed the CLI on Linux to return an error instead of crashing when input encoding fails.
- Improved Crew organization charts by stacking Crews with no reports vertically to reduce width.
- Fixed nonexistent origin entries in branch lists and incorrect handling of branch names on Windows.
- Fixed text pasting and clearing input fields in Android App Surface.
- Fixed Google sign-in failing to start during Google Chat connection setup.
- Added the option to answer owner identity confirmations through Ask when connecting a Crew to chat.
- Added Git installation guidance and a check-and-continue action when Git is missing during setup.
- Improved session handling so temporary failures to save refreshed sign-in details do not trigger repeated refresh requests.
- Added a typing indicator in Discord DMs after an Ask answer, until the Crew replies.
- Fixed terminal-mode tasks failing to start with instructions beginning with a hyphen.
- Improved Ask priority indicators in Discord, Slack, Google Chat, and Chatwork with colored circles and emphasized labels.
- Added visual-mode tasks and command approvals before execution for Antigravity.
- Changed sign-in for additional Antigravity accounts to use the official CLI. Windows and Linux support only the default account.
- Removed automatic account switching for Antigravity, including switching at usage limits; tasks use the selected account.
- Fixed choices with descriptions disappearing from Asks created through the CLI, and added errors for invalid choices.

<details>
<summary>日本語のリリースノート</summary>

- タスクとクルーを、自分のプロジェクトの先頭にもピン留めできるようになりました。
- 完了したタスクを、プロジェクトや作業フォルダごとにまとめて表示するようになりました。
- マスターを非推奨として表示し、クルーへの移行案内を追加しました。
- 新しいタスクのモデル一覧が画面上部の切り替えに重ならないように修正しました。
- タスク一覧のAsk待ちの印を、黄色い「?」で表示するように修正しました。
- Antigravityの使用量を、モデルグループ別の5時間・週の残量とともに表示するように修正しました。
- LinuxでCLIの入力処理に失敗した際、異常終了せずエラーを返すように修正しました。
- クルーの組織図で、配下を持たないクルーを縦に並べ、横幅を抑えるようにしました。
- ブランチ一覧に実在しない「origin」が表示される問題と、Windowsでブランチ名を正しく扱えない問題を修正しました。
- AndroidのApp Surfaceで、文字の貼り付けや入力欄の消去が正しく働かない問題を修正しました。
- Google Chatの接続設定で、Googleのサインインを開始できない問題を修正しました。
- クルーのチャット接続で、オーナー本人かどうかの確認にAskから答えられるようになりました。
- 初期設定でGitが見つからないときに、導入の案内と、導入後に確認して続ける操作を表示するようになりました。
- サインイン情報の更新後に保存が失敗しても、更新を繰り返さずに利用を続けられるようにしました。
- DiscordのDMでAskに答えると、Crewが返事をするまでそのDMに入力中の表示が出るようになりました。
- ターミナルモードで「-」から始まる指示文を送ると、タスクを開始できない問題を修正しました。
- Discord・Slack・Google Chat・Chatworkに届くAskで、優先度を色の丸と強調表示で見分けやすくしました。
- Antigravityの画面モードで、タスクの実行とコマンド実行前の承認に対応しました。
- Antigravityの追加アカウントのサインインを公式CLIで行う形に変更しました。WindowsとLinuxでは既定のアカウントのみ利用できます。
- Antigravityではアカウントを明示して使う形に変更し、使用上限に達したときの自動切り替えを終了しました。
- CLIからAskを作るとき、説明付きの選択肢が消える問題を修正しました。不正な選択肢はエラーで知らせるようになりました。

</details>

## v4.136.0 — 2026-11-18

**Type:** minor · **Platforms:** macOS

- Added diagnostics export from Settings and the CLI with sensitive information redacted.
- Added sender names and avatars to messages from Crews.
- Added Crew avatars to Asks owned directly by a Crew.
- Added automatic retries for temporary Remote Access startup failures and an Ask when recovery fails.
- Changed task lists to show only direct child tasks, with deeper descendants available from their parent details.
- Fixed side-panel presentation cards to follow the loaded conversation history.
- Added a clear error when resuming a task whose working folder is missing.
- Fixed Crew DM notification cleanup after secret input completes to respect the configured setting.
- Fixed gcloud launch failures during Google Chat setup on macOS.
- Fixed process inspection on Linux.
- Fixed the startup recovery dialog failing to display correctly.

<details>
<summary>日本語のリリースノート</summary>

- 設定とCLIから、機密情報を伏せた診断情報を保存できるようになりました。
- クルーから届くメッセージに、送信者名とアイコンを表示するようになりました。
- クルーからのAskに、そのクルーのアイコンを表示するようになりました。
- リモートアクセスの一時的な開始失敗を自動で再試行し、復旧できない場合はAskで知らせるようになりました。
- タスク一覧には子タスクまでを表示し、孫以下のタスクは親の詳細から確認する形にそろえました。
- 会話の読み込み範囲に合わせて、サイドパネルを開くカードを表示するように修正しました。
- 作業フォルダがなくなったタスクを再開すると、原因が分かるエラーを表示するようにしました。
- 秘密の入力が終了した後、クルーのDM通知を設定に従って削除するように修正しました。
- macOSでGoogle Chatの接続に使うgcloudが起動しない問題を修正しました。
- Linuxでプロセスの状態を正しく取得できない問題を修正しました。
- 起動時の復旧ダイアログが正しく表示されない問題を修正しました。

</details>

## v4.135.0 — 2026-11-16

**Type:** minor · **Platforms:** macOS

- Added Google Chat connections for Crews for AGI Lab members.
- Changed AGI Cockpit to require sign-in with a free AGI Lab account.
- Added support for Crews to change other Crews’ settings and connections at the owner’s request.
- Added support for continuing owner requests through child tasks, Autoruns, and Fleets.
- Fixed the Chatwork working indicator disappearing after a reply while other requests were still waiting.

<details>
<summary>日本語のリリースノート</summary>

- AGIラボ会員向けに、クルーをGoogle Chatにつなげるようになりました。
- AGI Cockpitの利用に無料のAGI Labアカウントでのサインインが必要になりました。
- オーナーの依頼で、クルーがほかのクルーの設定や接続を変更できるようになりました。
- オーナーの依頼を子タスク・自動実行・Fleetへ引き継いで進められるようになりました。
- Chatworkで複数の依頼を待っている間、先の返信で作業中の表示が消える問題を修正しました。

</details>

## v4.134.0 — 2026-11-15

**Type:** minor · **Platforms:** macOS, Linux

- Added owner Asks to choose where a Crew responds and who may talk to it when mentioned in an unregistered Discord or Slack channel.

<details>
<summary>日本語のリリースノート</summary>

- Discord・Slackの未登録チャンネルでクルーがメンションされたとき、オーナーがAskで反応する場所と話せる人の範囲を選べるようになりました。

</details>

## v4.133.0 — 2026-11-14

**Type:** minor · **Platforms:** macOS, Linux

- Added automatic Remote Access pause when AGI Lab sign-in ends and resume with saved settings after signing in again.
- Fixed API keys in queued messages appearing in task data and CLI responses.
- Fixed Antigravity model and reasoning effort selection to match the selected account and executable.
- Removed unnecessary replies after pressing buttons in Crew Ask notification DMs.
- Improved compatibility for search and other PWA interactions in older browsers.

<details>
<summary>日本語のリリースノート</summary>

- AGIラボのサインインが終了したとき、設定を保持してリモートアクセスを一時停止し、再サインイン後に自動再開するようになりました。
- 送信待ちのメッセージのAPIキーが、タスク情報やCLI応答に含まれないようにしました。
- Antigravityで、選択したアカウントと実行環境に対応するモデル・思考レベルを使用するようにしました。
- CrewのAsk案内DMでボタンを押した後、不要な返信が残らないようにしました。
- PWAで、古いブラウザーでも検索や画面操作を利用できるよう互換性を改善しました。

</details>

## v4.132.0 — 2026-11-13

**Type:** minor · **Platforms:** macOS, Linux

- Added Chatwork connections for Crews as an AGI Lab member feature.
- Added editing and deletion of queued Ask answers.
- Added a choice of everyone or owners only for interrupting a working Crew.
- Added continuation choices through Discord and Slack DMs when a Crew reaches a usage limit.
- Changed requests from unlisted Crews, bots, and webhooks to require approval.
- Changed Crews to stop a post and review new messages when unseen messages are found before sending.
- Changed suppressed Discord mass mentions to appear as plain text.
- Fixed tasks without a session being lost after restarting.
- Added fresh conversation startup when opening terminal-mode agent tasks without a session.
- Added attribution when someone else completes a task.
- Fixed enlarged Ask images and controls fitting within the window.
- Added a link from Claude usage to its usage settings.
- Changed expired organization authentication to refresh before requesting another sign-in.
- Fixed default agent accounts using authentication directories specified by environment variables.
- Fixed the environment used to start the Grok sign-in terminal.

<details>
<summary>日本語のリリースノート</summary>

- CrewをChatworkへ接続できるようになりました。AGIラボの会員向け機能です。
- 送信待ちのAsk回答を編集・削除できるようになりました。
- Crewの作業に割り込める人を、全員またはオーナーだけから選べるようになりました。
- Crewが利用上限に達したとき、DiscordやSlackのDMから続行方法を選べるようになりました。
- 未登録のCrew・Bot・Webhookからの依頼を承認待ちにするようにしました。
- Crewが送信前に未読の発言を検出した場合、投稿を止めて新しい発言を確認するようにしました。
- Discordで一斉通知を抑制したメンションを通常の文字として表示するようにしました。
- セッションがまだ作られていないタスクが再起動後も残るようにしました。
- セッションがないターミナル表示のエージェントタスクを開くと、新しい会話で開始できるようにしました。
- 自分以外が完了したタスクに、完了した人を表示するようにしました。
- Askの拡大画像と操作ボタンが画面内に収まるようにしました。
- Claudeの利用状況から、Claudeの利用上限設定を開けるようになりました。
- 組織情報の認証期限切れで、再ログインを求める前に認証を更新するようにしました。
- エージェントの既定アカウントで、環境変数で指定された認証フォルダを使うようにしました。
- Grokのサインイン用ターミナルの起動環境を修正しました。

</details>

## v4.131.0 — 2026-11-12

**Type:** minor · **Platforms:** macOS, Linux

- Added an option to open Cockpit at login on macOS and Linux.
- Added a memory guard on macOS to notify about and stop runaway processes during memory shortages.
- Added manual resumption with conversation history preserved for tasks stopped by the memory guard.
- Added memory usage inspection for Cockpit and its tasks through the CLI.
- Added a CLI command to send Cockpit bug reports and feature requests to AGI Lab.
- Added readable and concise chat styles for each Crew.
- Improved identification of DM recipients in Crew conversation filters.
- Changed Crews to reply to their own posts when correcting or adding information.
- Changed Crews to consider handling work themselves before asking someone else.
- Added grouping and bulk deletion of finished one-off Crew schedules.
- Added source context and attachments for Discord forwarded messages received by Crews.
- Changed Discord and Slack Asks to show long choices in full.
- Added a form to answer an entire Ask from Discord or Slack.
- Improved clarity of the selected answer and the meaning of closing an Ask on Discord and Slack.
- Removed the private acknowledgment after answering an Ask on Discord or Slack.
- Added navigation to the requesting task or Crew from the secure input window.
- Changed remote tasks to always be grouped by project.
- Fixed screenshots hanging for background browser tabs.

<details>
<summary>日本語のリリースノート</summary>

- macOSとLinuxで、ログイン時にCockpitを自動起動できるようになりました。
- Macのメモリ不足時に、増え続けるプロセスを通知・停止するメモリガードを追加しました。
- メモリガードが停止したタスクは会話を保持し、手動で再開できるようになりました。
- CLIからCockpitとタスクのメモリ使用量を確認できるようになりました。
- AGIラボへCockpitの不具合や要望をCLIから送れるようになりました。
- Crewごとにチャットの書き方を「読みやすく」「簡潔に」から選べるようになりました。
- Crewの会話フィルターでDMの相手を見分けやすくしました。
- Crewが自分の投稿を訂正・補足するときに、元の投稿へ返信するようにしました。
- Crewが人に作業を頼む前に、自分で対応できるか確認するようにしました。
- Crewの終了済みの単発スケジュールをまとめて表示・削除できるようになりました。
- Discordの転送メッセージで、Crewが転送元と添付を確認できるようになりました。
- DiscordとSlackのAskで、長い選択肢を全文表示するようになりました。
- DiscordとSlackのAskに、質問全体へフォームから回答する操作を追加しました。
- DiscordとSlackのAskで、選んだ回答と「閉じる」の意味をわかりやすくしました。
- DiscordとSlackでAskに回答した後の、本人だけに見える返信を省きました。
- 安全な入力画面から、依頼元のタスクやCrewを開けるようになりました。
- 別端末のタスクを常にプロジェクトごとにまとめて表示するようにしました。
- 背景のブラウザータブでスクリーンショットが待ち続ける問題を修正しました。

</details>

## v4.130.0 — 2026-11-11

**Type:** minor · **Platforms:** macOS, Linux

- Added Crew mentions from the @ picker in task chats.
- Added right-click menus for copy, paste, and link actions.
- Added project and folder grouping for tasks on other devices.
- Added update guidance when an older device cannot share its Crews.
- Improved consistency of project action menus in Settings.
- Changed lists to show pinned projects and Crews first.
- Added chat tabs to Crew connection settings.
- Added links from received Crew messages to their original chats.
- Improved table splitting and row labels in Crew posts.
- Fixed clipped axis labels in Crew charts.
- Improved protection of pending Crew messages and approval DMs.
- Added handling of mentions of a Crew bot’s own Discord role.
- Added each owner’s destination chat to Crew Ask notifications.
- Changed Crews at a usage limit to try owner messages immediately.
- Changed Cockpit Slack apps to appear online.
- Added reply-target context for Crews receiving Discord replies.
- Added editing, removal, and immediate sending of queued messages through agents and the CLI.
- Changed Japanese Autorun labels to use consistent terminology.
- Improved changed-media previews and explanations for unavailable file previews on mobile.
- Fixed relative file-panel paths to resolve from the command’s working folder.
- Improved agent installation guidance for each operating system.
- Improved the distinction between the primary sign-in button and guest access.
- Fixed unresponsive notices at the top of the window.
- Changed Terminal child tasks to report their result once, with the exit code.
- Added bounded waits for remote CLI connections and responses.
- Fixed light-theme styling in mobile host-update notices.

<details>
<summary>日本語のリリースノート</summary>

- タスクのチャットで@からCrewを選び、メンションできるようになりました。
- コピー・貼り付けやリンク操作を右クリックメニューから使えるようになりました。
- 別端末のタスクをプロジェクトやフォルダごとにまとめて表示できるようになりました。
- 古い端末でCrewを表示できない場合、更新案内を表示するようになりました。
- 設定画面のプロジェクト操作メニューを統一しました。
- ピン留めしたプロジェクトとCrewを先頭に表示するようになりました。
- Crewの接続設定をチャットごとのタブで切り替えられるようになりました。
- Crewが受信したメッセージから元のチャットを開けるようになりました。
- Crewが投稿する表の分割と見出し表示を改善しました。
- Crewが投稿するグラフの軸ラベルが欠ける問題を修正しました。
- Crewの承認待ちメッセージと承認DMの保護を強化しました。
- DiscordでCrew自身のロールへのメンションにも応答するようになりました。
- CrewのAsk通知で各オーナーの送信先チャットを表示するようになりました。
- Crewが利用上限に達したときも、オーナーのメッセージをすぐに試すようになりました。
- Slack上のCockpitアプリをオンライン表示にしました。
- Discordの返信で、Crewが返信先のメッセージを把握できるようになりました。
- 待機中のメッセージをエージェントやCLIから編集・削除・即時送信できるようになりました。
- 日本語の表記を「自動実行」に統一しました。
- スマートフォンのファイルパネルで変更された画像などを表示し、開けない理由を案内するようになりました。
- ファイルパネルの相対パスをコマンドの実行フォルダから解決するようにしました。
- エージェントのインストール案内をOSに合わせました。
- サインイン画面の主ボタンとゲスト操作を見分けやすくしました。
- 画面上部の通知をクリックできない問題を修正しました。
- Terminal子タスクの終了結果を終了コード付きで一度だけ報告するようにしました。
- 別端末へのCLI接続が応答を待ち続ける問題を修正しました。
- スマートフォンの本体更新案内をライトテーマに合わせました。

</details>

## v4.129.0 — 2026-11-10

**Type:** minor · **Platforms:** macOS, Linux

- Added Slack connections for Crew conversations in DMs, channels, and threads.
- Added shortcuts to prefilled Slack app creation and token setup pages.
- Added Crew description and owner-name synchronization to Slack profiles.
- Added links from Crew post cards to the original Slack messages.
- Added user-group, @here, and @channel notifications to Crew Slack posts, with mass notifications suppressed in turns involving members.
- Added tables to Crew posts on Discord and Slack.
- Added charts to Crew posts on Discord and Slack.
- Added cards to Crew posts on Discord and Slack.
- Added organization charts showing people, agents, roles, and relationships on desktop and mobile.
- Added configurable days and hours for Crew responses to other people.
- Changed Crew periodic checks to wait for the configured interval after the last conversation.
- Changed pending Crew conversation requests to use reactions and deliver held requests after approval.
- Added handling of Slack mentions made before a Crew joins the channel.
- Changed replies to Crew Discord messages to be handled like mentions.
- Changed the Crew channel picker to show only channels the Crew can view.
- Changed onboarding to start the first Crew as a single secretary.
- Fixed navigation in Crew creation and menus.
- Fixed cleanup of Ask messages after answers on Discord and Slack.
- Added a mitigation for unresponsive sign-in notice buttons.
- Fixed preservation of spaces and other characters in working-folder and attachment paths.
- Added the verified owner of default Claude credentials to account displays.
- Changed mobile host-update notices to show changes as a bulleted list.
- Added opening the Microsoft Store app from the Store update check.

<details>
<summary>日本語のリリースノート</summary>

- CrewをSlackへ接続し、DMやチャンネル、スレッドで会話できるようになりました。
- CrewのSlack接続で、設定済みのアプリ作成画面やトークン取得ページを開けるようになりました。
- CrewのSlackプロフィールへ説明とオーナー名を反映できるようになりました。
- Crewの投稿カードから元のSlackメッセージを開けるようになりました。
- CrewのSlack投稿でユーザーグループ・@here・@channelへ通知できるようになりました。メンバーが関わるターンでは一斉通知を抑制します。
- CrewがDiscordとSlackへ表を投稿できるようになりました。
- CrewがDiscordとSlackへグラフを投稿できるようになりました。
- CrewがDiscordとSlackへカードを投稿できるようになりました。
- Crewの組織図で、人やエージェントの役割・関係をデスクトップとスマートフォンから確認できるようになりました。
- Crewがほかの人へ応答する曜日と時間帯を設定できるようになりました。
- Crewの定期確認を、最後の会話から設定した間隔が過ぎるまで延期するようになりました。
- Crewの会話許可待ちをリアクションで示し、承認後に保留中の依頼を届けるようになりました。
- CrewがSlackのチャンネルへ参加する前のメンションも受け取れるようになりました。
- DiscordでCrewのメッセージに返信すると、メンションと同様に依頼を届けるようになりました。
- Crewのチャンネル追加には、Crewが閲覧できるチャンネルだけを表示するようになりました。
- 初回設定で、最初のCrewを1人の秘書として開始するようになりました。
- Crew作成画面とメニューの移動を修正しました。
- DiscordとSlackのAsk回答後のメッセージ整理を修正しました。
- サインイン案内のボタンが押せない問題への対策を追加しました。
- 作業フォルダや添付ファイルのパスに含まれる空白などをそのまま保持するようにしました。
- Claudeの既定アカウントで、確認できた認証情報の所有者を各画面へ表示するようになりました。
- スマートフォンの本体更新案内で、変更内容を箇条書きで表示するようになりました。
- Windows Store版の更新確認からMicrosoft Storeアプリを開けるようになりました。

</details>

## v4.128.0 — 2026-11-09

**Type:** minor · **Platforms:** macOS, Linux

- Added synchronization of Crew profile descriptions and owner names to Discord.
- Added checks before the first profile update to preserve descriptions edited on Discord.
- Added links from Crew post cards to the original Discord messages.
- Added role, @everyone, and @here notifications to Crew Discord posts, with mass notifications suppressed in turns involving members.
- Changed Crews to read other Crews during automatic turns, while restricting member-involved turns in strict mode.
- Added interim Crew replies that keep the working indicator active.
- Changed Crews to remove Discord acknowledgement reactions after replying or ending the turn.
- Changed the sidebar to keep pinned projects visible when they have no tasks.
- Fixed retrying tasks when Codex rejects a model during session startup.
- Fixed Codex usage lookups to use the configured executable.
- Changed expired sign-in guidance to remain available after restarting.
- Improved protection against external navigation replacing the main app screen.
- Added a dedicated viewer for PDFs created by external pages.
- Improved safety checks to prevent cleanup of worktrees containing another worktree or replaced at the same path.
- Improved consistency of CLI HTTP and Fleet wait error handling between Bash and PowerShell.

<details>
<summary>日本語のリリースノート</summary>

- Crewのプロフィール説明とオーナー名をDiscordへ反映できるようになりました。
- Discordで編集済みのBot説明を、Cockpitの初回更新前に読み直して保護するようにしました。
- Crewの投稿カードから元のDiscordメッセージを開けるようになりました。
- CrewのDiscord投稿でロール・@everyone・@hereへ通知できるようになりました。メンバーが関わるターンでは一斉通知を抑制します。
- Crewが自動実行中も他のCrewの情報を参照できるようになりました。厳格モードでメンバーが関わるターンは制限します。
- Crewが途中経過を返信した後も、作業中の表示を続けられるようになりました。
- Crewが返信するかターンを終えると、Discordの受信確認リアクションを外すようにしました。
- タスクがないピン留め済みプロジェクトもサイドバーに表示するようにしました。
- Codexが起動時にモデルを拒否した場合も、同じタスクでモデルを変更して再試行できるようにしました。
- Codexの使用量確認で、設定したCodexコマンドを使用するようにしました。
- サインイン期限切れの案内が再起動後も維持されるようにしました。
- メイン画面が外部ページへ移動することを防ぐようにしました。
- 外部ページが作成したPDFを専用ビューアーで開くようにしました。
- 内側に別のWorktreeがある場合や同じパスに作り直された場合に、Worktreeの削除を見送るようにしました。
- CLIのHTTPエラーとFleet待機時のエラー出力をBashとPowerShellで揃えました。

</details>

## v4.127.0 — 2026-11-08

**Type:** minor · **Platforms:** macOS, Linux

- Added Claude Code and Codex sign-in directly from onboarding.
- Added installation progress and failure explanations to agent setup during onboarding.
- Added an option to continue onboarding and set up agents later.
- Added notices when an AGI Lab sign-in is nearing expiry or has expired.
- Added notices for expired or missing agent sign-ins with guidance to sign in again from Settings.
- Added agent error details to the conversation.
- Added a switch to the default model in supported tasks when a model is unavailable.
- Changed unspecified Codex models to use the default selected by Codex.
- Changed Codex to use standard speed until Fast is selected in Cockpit, even when config.toml sets service_tier to "priority" or "fast".
- Improved the explanation that Autorun requires membership when used by a guest.
- Fixed the approval-mode menu heading being hidden on the new-task screen.
- Fixed folder names with trailing spaces in Autoruns, folder creation, and skill lookup.
- Added support for removing worktrees with Japanese characters in their paths.
- Improved worktree removal checks to protect the main repository and unregistered folders.
- Added AGI Lab sign-in from the CLI.
- Added file and standard-input support for Autorun instructions in the CLI.
- Improved consistency of CLI date, error, and instance output between Bash and PowerShell.
- Added support for system-prompt text starting with -- in PowerShell.
- Fixed folder names with trailing spaces when registering, creating, or organizing workspaces through the CLI.
- Improved safety checks to keep temporary workspace removal inside its managed base folder.

<details>
<summary>日本語のリリースノート</summary>

- 初期設定の画面からClaude CodeとCodexにサインインできるようになりました。
- エージェントのインストール状況と失敗理由を初期設定に表示するようになりました。
- エージェントを後で設定する場合も、初期設定を進められるようになりました。
- AGIラボへのサインイン期限が近づいたときや期限切れになったときに案内するようになりました。
- エージェントのサインイン切れや未設定を通知し、設定画面から再サインインしやすくしました。
- エージェントのエラー理由を会話内に表示するようになりました。
- モデルが利用できない場合、対応するタスクで既定モデルに切り替えられるようになりました。
- Codexのモデルを未指定の場合、Codex自身の既定モデルを使うようにしました。
- Codexのconfig.tomlに service_tier = "priority" または "fast" がある場合も、CockpitでFastを選ぶまでは標準速度で動くようにしました。
- ゲストが自動実行を利用しようとした場合、会員向け機能であることを案内するようにしました。
- 新規タスク画面で承認モードのメニュー見出しが隠れる問題を修正しました。
- 自動実行、フォルダ作成、スキル参照で、末尾の空白を含むフォルダ名を正しく扱うようにしました。
- 日本語のパスを含むWorktreeを削除できるようにしました。
- Worktree削除時に元のリポジトリや未登録のフォルダを誤って削除しないよう、安全確認を強化しました。
- CLIからAGIラボへのサインインを開始できるようになりました。
- CLIで自動実行の指示をファイルや標準入力から渡せるようになりました。
- CLIの日付やエラー、接続先の出力をBashとPowerShellで揃えました。
- PowerShellのシステムプロンプト追加で、先頭が「--」の指示を渡せるようにしました。
- CLIで作業場所を登録・作成・整理するとき、末尾に空白を含むフォルダ名を正しく扱うようにしました。
- 一時作業フォルダの削除が管理用フォルダの外へ及ばないよう、安全確認を強化しました。

</details>

## v4.126.0 — 2026-11-07

**Type:** minor · **Platforms:** macOS, Linux

- Added Missions for assigning ongoing work to a Crew and reviewing its progress.
- Added first-Crew creation to onboarding.
- Added task-kind and agent filters to the PWA task list.
- Added support for a Crew to configure its child Crews during owner-started turns.
- Added Send now to Crew conversations.
- Changed the free plan to allow creating one Crew; existing Crews remain available.
- Fixed duplicate Crews when retrying their first message during creation.
- Fixed the Crew limit notice remaining after a Crew is deleted.
- Changed Crew names to use a consistent 32-character limit.
- Fixed Crew typing indicators remaining where no reply is awaited.
- Added removal of answered or closed Ask DMs by the Crew that sent them.
- Fixed pending Asks remaining open after their Mission ends.
- Fixed retargeted Autoruns updating the previous Mission’s last activity time.
- Fixed repeated reloads of Crew conversations filtered by workplace.
- Fixed Crew homes being selected automatically as ordinary task workplaces.
- Improved Discord connection health reporting and reconnection after waking from sleep.
- Added a rendering fallback to keep the app running after repeated GPU crashes.
- Improved responsiveness when counting changes in workspaces with large diffs.
- Fixed unchanged files appearing in a task’s diff.
- Fixed hidden Ask windows reopening for ordinary new questions.
- Changed Ask window text sizing to follow the chat text size setting.
- Improved Codex and Antigravity approval-mode descriptions to match their behavior.
- Improved guidance on where to find approval mode in a new Crew’s composer.
- Improved the New Task layout in narrow windows and the PWA.
- Added a fallback for update notes when the website has not caught up.
- Fixed selected folder paths with trailing spaces resolving to the wrong folder.
- Added device-name resolution for CLI remote hosts.
- Fixed CLI commands accepting invalid options or extra arguments before starting operations.
- Improved consistency of CLI read results and error output between Bash and PowerShell.
- Fixed cases where sign-in could not return to the app.

<details>
<summary>日本語のリリースノート</summary>

- Crewに継続的な仕事をMissionとして任せ、進捗を確認できるようになりました。
- 初期設定で最初のCrewを作成できるようになりました。
- PWAのタスク一覧を種類とエージェントで絞り込めるようになりました。
- オーナーからの依頼で、Crewが配下のCrewの設定を変更できるようになりました。
- Crewの会話に「今すぐ送信」を追加しました。
- 無料プランで作成できるCrewは1体になりました。既存のCrewはそのまま利用できます。
- Crew作成時の最初のメッセージを再試行しても、Crewが重複しないようにしました。
- Crewを削除した後、作成上限の案内が正しく解除されるようにしました。
- Crew名の入力を32文字までに統一しました。
- Crewの返信待ちが終わった場所では、入力中の表示を終了するようにしました。
- 回答済み・終了済みのAskをCrewがDiscordのDMから削除できるようになりました。
- 終了したMissionに残る確認待ちのAskを閉じるようにしました。
- 自動実行の送信先を変更したとき、以前のMissionの最終活動日時が更新される問題を修正しました。
- 作業場所で絞り込んだCrewの会話が繰り返し読み込まれる問題を修正しました。
- 通常のタスクの作業場所にCrewのホームが自動で選ばれる問題を修正しました。
- Discord接続の状態表示と、スリープ復帰後の再接続を改善しました。
- GPUの異常終了が繰り返されても、描画方法を切り替えてアプリを継続できるようにしました。
- 大きな変更を含む作業フォルダで、差分の集計が重くなる問題を改善しました。
- 変更していないファイルがタスクの差分に含まれる問題を修正しました。
- 「今は非表示」にしたAskウィンドウは、通常の質問が追加されても非表示を維持するようにしました。
- Askウィンドウの文字サイズは、設定のチャット文字サイズから変更する形に統一しました。
- CodexとAntigravityの承認モードの説明を、実際の動作に合わせて見直しました。
- 新しいCrewの案内から、入力欄の承認モードを確認しやすくしました。
- 狭いウィンドウとPWAで、新規タスク画面の表示を改善しました。
- サイトの更新が遅れている場合も、更新案内に変更内容を表示できるようにしました。
- 末尾に空白を含むフォルダを選んだとき、正しいフォルダを使用するようにしました。
- CLIの接続先にデバイス名を指定できるようにしました。
- CLIの不正なオプションや余分な引数を、処理を始める前に拒否するようにしました。
- CLIの読み取り結果とエラー出力を、BashとPowerShellで揃えました。
- サインイン後にアプリへ戻れなくなる場合がある問題を修正しました。

</details>

## v4.125.0 — 2026-11-06

**Type:** minor · **Platforms:** macOS, Linux

- Added other computers’ Crews and their child tasks to the task list.
- Added CLI access to Crews and projects on other computers.
- Added CLI requests to Crews on other computers.
- Added an owners-only option for Crew DMs.
- Added Crew child tasks to the right side panel.
- Added Crew avatars for Talk Room participants.
- Fixed incoming messages interrupting Crew posts and replies while sending.
- Added owner-request attribution to requests sent by a Crew during an owner-started turn.
- Added pairing from the host computer’s browser using the pairing code.
- Fixed Codex automatic review not being preserved when resuming a conversation.
- Changed Codex sandbox writable roots on Windows to exclude network project folders.
- Added recovery guidance when Codex sandbox setup fails on Windows.
- Added usage display for Claude accounts without a five-hour window.
- Fixed the app becoming unresponsive while recording Git state at task startup.
- Changed onboarding, sign-in, subscription, and update screens to use the dark theme.
- Fixed onboarding action buttons being hidden in short windows.
- Fixed onboarding disappearing or its progress dots shifting during sign-in checks.
- Added errors for missing CLI option values and unsupported task command options.

<details>
<summary>日本語のリリースノート</summary>

- 別のコンピューターのCrewと子タスクをタスク一覧に表示できるようになりました。
- CLIから別のコンピューターのCrewとプロジェクトを確認できるようになりました。
- CLIから別のコンピューターのCrewへ依頼を送れるようになりました。
- Crewが受け付けるDMをオーナーだけに限定できるようになりました。
- Crewの子タスクを右サイドパネルで確認できるようになりました。
- Talk RoomのCrew参加者にアバターを表示するようになりました。
- Crewの投稿・返信中に新しいメッセージが届いても、送信処理が中断されないようにしました。
- オーナーの依頼を受けたCrewからの依頼に、その出所を表示するようになりました。
- 接続先のコンピューター自身のブラウザーでも、コードを入力してペアリングできるようになりました。
- Codexの会話を再開したときに、自動レビュー設定を維持するようにしました。
- WindowsのCodexでネットワーク上のプロジェクトフォルダをサンドボックスの書き込み対象から除外しました。
- WindowsのCodexでサンドボックスの準備に失敗した際、対処方法を表示するようになりました。
- 5時間枠がないClaudeアカウントでも使用量を表示できるようになりました。
- タスク開始時のGit状態の記録中に、アプリの操作が固まる問題を修正しました。
- 初期設定・サインイン・契約案内・更新案内の画面をダークテーマに統一しました。
- 高さの低いウィンドウでも、初期設定画面の操作ボタンを表示できるようにしました。
- 初期設定中のサインイン確認で画面が閉じたり、進行表示がずれたりする問題を修正しました。
- CLIで値のないオプションやタスク操作の未対応オプションを指定すると、エラーを返すようにしました。

</details>

## v4.124.0 — 2026-11-05

**Type:** minor · **Platforms:** macOS, Linux

- Added a choice of owners who receive a Crew’s Ask DMs.
- Added active Discord thread listing for Crews.
- Improved Crew recovery by catching up on Discord messages received while disconnected.
- Added side-panel previews for file links in HTML surfaces.
- Fixed refreshable Claude accounts being marked expired and unavailable.
- Fixed Autorun next-run times not being recalculated after timing changes.
- Fixed conversation log updates being delayed by log writes from other tasks.
- Added CLI Ask media uploads over file IPC connections.
- Improved memory use by stopping idle agent sessions and avoiding startup just to display a task.
- Fixed child processes remaining after exiting the Windows Store version of Cockpit.
- Fixed dollar-sign math in Asks blanking the inbox or main window.

<details>
<summary>日本語のリリースノート</summary>

- CrewのAsk DMを受け取るオーナーを選べるようになりました。
- CrewからDiscordチャンネルのアクティブなスレッド一覧を取得できるようになりました。
- Crewが接続を失っている間に届いたDiscordメッセージを、復旧後に取り込むようになりました。
- HTML画面内のファイルリンクをサイドパネルで開けるようになりました。
- 更新可能なClaudeアカウントが期限切れと表示され、選べなくなる問題を修正しました。
- 自動実行の時刻設定を変更すると、次回実行時刻を再計算するようになりました。
- 別のタスクのログ更新によって、会話ログの反映が遅れる問題を修正しました。
- CLIのAsk添付がファイルIPC接続でもアップロードできるようになりました。
- 待機中のエージェントを停止し、タスクを表示するだけで起動しないようにしてメモリ使用量を抑えました。
- Windows Store版でCockpitを終了した際、起動した子プロセスが残る問題を修正しました。
- ドル記号を含む数式がAskにあると、受信箱やメイン画面が空白になる問題を修正しました。

</details>

## v4.123.0 — 2026-11-04

**Type:** minor · **Platforms:** macOS, Linux

- Added pairing a remote CLI with Cockpit using a pairing code from another device.
- Added persistent PWA and remote CLI pairing across app restarts.
- Improved Ask answer authentication to distinguish task answers from owner answers.
- Fixed background subagents stopping when interrupting Claude work.

<details>
<summary>日本語のリリースノート</summary>

- 別の端末のCLIから、ペアリングコードを使ってCockpitに接続できるようになりました。
- PWAとリモートCLIのペアリングを、アプリ再起動後も保持するようになりました。
- Ask回答者の認証を強化し、タスクの回答と所有者の回答を区別するようになりました。
- Claudeの処理に割り込んだ際、バックグラウンドの子エージェントが停止する問題を修正しました。

</details>

## v4.122.0 — 2026-11-03

**Type:** minor · **Platforms:** macOS, Linux

- Added receiving and answering Asks from Crews and their child tasks in owners’ Discord DMs.
- Added owner approval through Ask for people waiting for permission to talk to a Crew.
- Added automatic Discord bot name updates when a Crew is renamed.
- Added attachment URLs to Crew conversation history.
- Added renaming threads created by others when Discord permissions allow it.
- Fixed the CLI to stop when an explicitly configured connection is incomplete instead of sending to another Cockpit instance.
- Fixed results from interrupted Antigravity work affecting the next turn.

<details>
<summary>日本語のリリースノート</summary>

- Crewとその子タスクのAskを、オーナーのDiscord DMで受け取り回答できるようになりました。
- Crewと話す許可を待つ人を、オーナーがAskから承認できるようになりました。
- Crewの名前を変更すると、DiscordのBot名にも反映されるようになりました。
- Crewの会話履歴から、添付ファイルのURLを取得できるようになりました。
- Discordの権限がある場合、Crewがほかの人の作成したスレッド名も変更できるようになりました。
- CLIで明示した接続先が不完全な場合、別のCockpitへ誤送信せず停止するよう修正しました。
- Antigravityの処理を中断した際、古い処理の結果が次のターンに影響する問題を修正しました。

</details>

## v4.121.0 — 2026-11-01

**Type:** minor · **Platforms:** macOS, Linux

- Added restrictions on who can press buttons on Crew Discord posts, including owners or specific users.
- Added the ability to add, replace, or remove buttons after a Crew Discord post is sent.
- Added stopping only a Crew’s active turn while keeping its connections and conversation.
- Fixed recovery when a Claude turn stays running after an interruption, allowing queued messages and pending restarts to proceed.

<details>
<summary>日本語のリリースノート</summary>

- CrewのDiscord投稿で、ボタンを押せる人をオーナーや指定したユーザーに制限できるようになりました。
- CrewのDiscord投稿後に、ボタンを追加・置き換え・削除できるようになりました。
- Crewの接続と会話を保ったまま、実行中の処理だけを停止できるようになりました。
- Claudeの処理が中断後も実行中のままになる場合に復旧し、待機中のメッセージや再起動を進めるようになりました。

</details>

## v4.120.0 — 2026-10-31

**Type:** minor · **Platforms:** macOS, Linux

- Added display and copying of the application ID on Crew Discord connections.
- Added Crew conversations in Discord forum and media channels.
- Added buttons to Crew Discord posts with delivery of who pressed each button.
- Fixed new Crews to start with the account selected during creation.
- Added answers to task-specific Asks from the PWA task panel.
- Changed the PWA task list to the left side, with an opening and closing drawer on phones.

<details>
<summary>日本語のリリースノート</summary>

- CrewのDiscord接続にアプリケーションIDを表示し、コピーできるようになりました。
- CrewがDiscordのフォーラム・メディアチャンネルで会話できるようになりました。
- Crewの投稿にボタンを付け、誰がどのボタンを押したか受け取れるようになりました。
- Crew作成時に選んだアカウントで起動するようになりました。
- PWAのタスクパネルから、そのタスクのAskに回答できるようになりました。
- PWAのタスク一覧を左側へ移し、スマートフォンでは一覧を開閉できるようになりました。

</details>

## v4.119.0 — 2026-10-31

**Type:** minor · **Platforms:** macOS, Linux

- Added account and Auto selection from Crew conversations and the CLI.
- Fixed Crews remaining paused after Auto switches to another account at a usage limit.
- Fixed usage-limit recovery to choose a model available to the selected account.
- Changed Crew conversations to offer only supported agents as switch targets.
- Fixed agent changes from Crew conversations to update the Crew settings.
- Added a 20-second timeout when checking agent switches after a usage limit.

<details>
<summary>日本語のリリースノート</summary>

- Crewの会話画面とCLIから、実行アカウントやAutoを選べるようになりました。
- CrewがAutoで別アカウントへ切り替えた後、利用上限で止まった処理を続けられるようになりました。
- 利用上限から別のエージェントへ切り替える際、選んだアカウントで使えるモデルを選ぶよう修正しました。
- Crewの会話で選べる切り替え先を、Crewが対応するエージェントだけに限定しました。
- Crewの会話からエージェントを切り替えた際、Crewの設定にも正しく反映されるよう修正しました。
- 利用上限時の切り替え先の確認が長引く場合、20秒で打ち切るようになりました。

</details>

## v4.118.0 — 2026-10-31

**Type:** minor · **Platforms:** macOS, Linux

- Added support for up to five unanswered Asks per task.
- Added support for Crews to edit their own Discord messages.
- Added support for Crews to delete their own Discord messages.
- Added support for Crews to add and remove Discord reactions in places they participate in.
- Changed Crew history access to follow the requester and the authority of the turn.
- Improved in-app browser performance by making state saving more efficient.

<details>
<summary>日本語のリリースノート</summary>

- 1つのタスクで、回答待ちのAskを最大5件まで保持できるようになりました。
- Crewが自分で投稿したDiscordメッセージの本文を編集できるようになりました。
- Crewが自分で投稿したDiscordメッセージを削除できるようになりました。
- Crewが参加する場所で、Discordメッセージにリアクションを付けたり外したりできるようになりました。
- Crewの会話履歴の閲覧範囲を、依頼者とターンの権限に応じて制限するようになりました。
- アプリ内ブラウザの状態保存を効率化し、利用中の負荷を軽減しました。

</details>

## v4.117.0 — 2026-10-30

**Type:** minor · **Platforms:** macOS, Linux

- Added an optional limit on consecutive replies between Crews.
- Changed Crew threads to require a mention by default.
- Added separate response settings for threads a Crew creates and joins.
- Added support for Crews to rename Discord threads they created.
- Fixed Crew instruction and memory links opening files from the wrong folder.
- Added mobile previews for chat links to Crew home files and additional folders.
- Added mobile folder browsing from chat links.

<details>
<summary>日本語のリリースノート</summary>

- Crew同士の返信が続く回数に上限を設定できるようになりました。
- Crewが作成・参加したスレッドでは、既定でメンションが必要になりました。
- 作成したスレッドと参加したスレッドの応答設定を、それぞれ変更できるようになりました。
- Crewが自分で作成したDiscordスレッドの名前を変更できるようになりました。
- Crewの会話内にある指示・メモリーなどのリンクが、正しいホーム内のファイルを開くよう修正しました。
- スマートフォンでも、会話内のリンクからCrewのホームや追加フォルダのファイルを確認できるようになりました。
- スマートフォンで会話内のフォルダリンクを開くと、そのフォルダを表示できるようになりました。

</details>

## v4.116.0 — 2026-10-30

**Type:** minor · **Platforms:** macOS, Linux

- Added task-to-Crew conversion while preserving the conversation and agent session.
- Added secure input for Crew Discord tokens without sharing them with the agent.
- Added automatic Message Content Intent activation when possible during Discord connection.
- Improved Crew chat delivery by steering incoming Discord messages into ongoing work.
- Added CLI options for Crew icons and working folders.
- Added support for owner tasks to respond to Crew approvals and confirmation Asks.
- Added chat posting as a Crew from the owner’s CLI.
- Added Discord message-link lookup with surrounding conversation through a Crew.
- Added menus in the Crews list for renaming and settings.
- Added connected Discord application names to the Crews list.
- Improved Crew settings by remembering the last opened tab.
- Improved Crew people lists by retrieving Discord display names.
- Fixed unapproved people mentioning a Crew in allowed channels bypassing the pending-approval list.
- Added inline Ask forms for answering directly in mobile chat.
- Fixed garbled Japanese text passed to the CLI from Windows PowerShell.
- Fixed Crew notifications referring to removed child tasks.
- Fixed terminal control sequences remaining in retrieved task text.
- Fixed Browser Identity reads through the CLI unintentionally changing task assignments.

<details>
<summary>日本語のリリースノート</summary>

- 会話とセッションを引き継いで、タスクをCrewへ変換できるようになりました。
- CrewのDiscord接続トークンを、エージェントへ渡さずCockpitの専用画面から入力できるようになりました。
- Discord接続時に、可能な場合はMessage Content Intentを自動で有効にするようになりました。
- 実行中のCrewへ届いたDiscordメッセージを、その場で反映できるようになりました。
- CrewのCLIから、アイコンや作業フォルダを変更できるようになりました。
- 所有者のタスクからCrewの承認待ちや確認Askに対応できるようになりました。
- 所有者側のCLIからCrewとしてチャットへ投稿できるようになりました。
- Discordのメッセージリンクを指定して、Crewからそのメッセージと前後の会話を読めるようになりました。
- Crew一覧からメニューを開いて名前や設定を変更できるようになりました。
- Crew一覧に接続先のDiscordアプリ名を表示するようになりました。
- Crewの設定で最後に開いたタブを保持するようになりました。
- Crewに追加した人のDiscord表示名を取得して表示するようになりました。
- 許可済みチャンネルでCrewにメンションした未承認の人を、承認待ちとして扱うよう修正しました。
- スマートフォンのチャット内でAskの内容を確認して直接回答できるようになりました。
- WindowsのPowerShellからCLIへ渡す日本語が文字化けする問題を修正しました。
- 削除済みの子タスクに関する通知がCrewへ届く問題を修正しました。
- ターミナルタスクの取得結果に制御文字が残る問題を修正しました。
- CLIでタスクのBrowser Identityを読み取る際に、割り当てを変更してしまう問題を修正しました。

</details>

## v4.115.0 — 2026-10-29

**Type:** minor · **Platforms:** macOS, Linux

- Improved Ask navigation by combining questions into one window while preserving answers in progress.
- Changed Ask ordering to newest first in the Ask window, side panel, and PWA Inbox.

<details>
<summary>日本語のリリースノート</summary>

- 複数のAskを一つのウィンドウにまとめ、入力中の回答を保ったまま前後の質問へ切り替えられるようになりました。
- Askウィンドウ・サイドパネル・PWAの受信箱で、質問を新しい順に表示するようになりました。

</details>

## v4.114.0 — 2026-10-28

**Type:** minor · **Platforms:** macOS, Linux

- Added Crews in alpha: persistent agents with their own roles and memory.
- Added Discord connections for Crews to receive requests from approved people and reply.
- Added periodic work checks for Crews.
- Added scheduled requests to Crews through Autorun.
- Added Crew conversations and settings to the mobile PWA.
- Added task-list filtering by tasks or Crews.
- Added task-list filtering by multiple agents at once.
- Added CLI lookup of answered and closed Asks.
- Changed Discord profile and channel links to open in the installed Discord app when available.
- Improved Ask layouts with more compact, readable questions and choices.

<details>
<summary>日本語のリリースノート</summary>

- 役割や記憶を持って継続的に働く「クルー」をアルファ版として追加しました。
- クルーにDiscordを接続し、許可した人からの依頼を受けて返信できるようになりました。
- クルーが定期的に作業状況を確認する機能を追加しました。
- 自動実行からクルーへ定期的に依頼を送れるようになりました。
- スマートフォンのPWAからクルーの会話や設定を操作できるようになりました。
- タスク一覧をタスク・クルーの種類で絞り込めるようになりました。
- タスク一覧で複数のエージェントをまとめて絞り込めるようになりました。
- 終了したAskの回答・終了状態をCLIから確認できるようになりました。
- Discordのプロフィールやチャンネルへのリンクを、インストール済みのDiscordアプリで開くようになりました。
- Askの質問と選択肢を、よりコンパクトで読みやすい表示に改善しました。

</details>

## v4.113.0 — 2026-10-28

**Type:** minor · **Platforms:** macOS, Linux

- Added the option to start a conversation from the Talk Room tab by selecting participating tasks.
- Added Markdown formatting to Ask text for easier reading.
- Added one-time secure password input for supported terminal prompts.

<details>
<summary>日本語のリリースノート</summary>

- Talk Roomタブから参加するタスクを選んで会話を始められるようになりました。
- Askの本文をMarkdownで読みやすく表示するようになりました。
- 対応するターミナルのパスワード入力に、専用画面から一度だけ安全に送信できるようになりました。

</details>

## v4.112.0 — 2026-10-27

**Type:** minor · **Platforms:** macOS, Linux

- Added Shift+Enter as a chat send-key option.
- Fixed Japanese punctuation being included in automatically linked URLs.

<details>
<summary>日本語のリリースノート</summary>

- チャットの送信キーに Shift+Enter を選べるようになりました。
- 日本語の句読点が URL のリンクに含まれる問題を修正しました。

</details>

## v4.111.0 — 2026-10-26

**Type:** minor · **Platforms:** macOS, Linux

- Added support for interrupting a running task with a queued Ask answer.
- Fixed Fleet Git checks timing out under heavy load.

<details>
<summary>日本語のリリースノート</summary>

- 送信待ちの Ask の回答を、実行中のタスクに割り込んで送信できるようになりました。
- 負荷が高いときに、Fleet が Git の確認でタイムアウトする問題を修正しました。

</details>

## v4.110.0 — 2026-10-25

**Type:** minor · **Platforms:** macOS

- Added Autorun history for existing tasks that distinguishes message acceptance from response progress and completion.
- Added wait reasons, elapsed time, and error details to Autorun history.

<details>
<summary>日本語のリリースノート</summary>

- 既存タスクへの自動実行で、送信受付と応答・完了状況を分けて確認できる実行履歴を追加しました。
- 自動実行の履歴で、待機理由や経過時間、エラーの詳細を確認できるようになりました。

</details>

## v4.109.1 — 2026-10-24

**Type:** patch · **Platforms:** macOS

- Fixed messages from Autorun to existing tasks remaining queued after the task was ready.

<details>
<summary>日本語のリリースノート</summary>

- 自動実行から既存タスクへのメッセージ送信が、タスクの準備完了後も待機したままになる問題を修正しました。

</details>

## v4.109.0 — 2026-10-23

**Type:** minor · **Platforms:** macOS

- Added a preview of version changes to the update notification.
- Added an update notification menu for installing immediately or after all running tasks have stopped.
- Fixed update notification button labels wrapping in the middle of words.

<details>
<summary>日本語のリリースノート</summary>

- 更新通知から、新しいバージョンの変更内容を確認できるようになりました。
- 更新通知のメニューで、今すぐインストールするか、実行中のタスクがすべて停止してからインストールするかを選べるようになりました。
- 更新通知のボタン文字が途中で折り返される問題を修正しました。

</details>

## v4.108.3 — 2026-10-22

**Type:** patch · **Platforms:** macOS

- Fixed Markdown preview table-of-contents links failing to jump to their headings.
- Fixed local images not appearing in Markdown previews.
- Fixed file previews briefly disappearing when reloaded after saving.
- Fixed Antigravity continuing to wait for background tasks that had already finished.
- Improved idle CPU usage when many tasks are present.

<details>
<summary>日本語のリリースノート</summary>

- Markdown プレビューで目次リンクから該当する見出しへ移動できない問題を修正しました。
- Markdown プレビューでローカル画像が表示されない問題を修正しました。
- ファイル保存時の再読み込みでプレビューが一時的に消える問題を修正しました。
- Antigravity で完了済みのバックグラウンドタスクを待ち続ける問題を修正しました。
- タスクが多数ある場合の待機中の CPU 負荷を軽減しました。

</details>

## v4.108.2 — 2026-10-21

**Type:** patch · **Platforms:** macOS, Linux

- Fixed remote tasks to use the send-key preference from your viewing device.
- Fixed holding the send key inserting unwanted newlines after a message is sent.
- Fixed the usage panel opening too far from its indicator in remote tasks.
- Fixed unsupported agents being included as Smart Routing candidates.
- Fixed Smart Routing failures when many workspaces are available.
- Improved the error message shown when a Smart Routing request is rejected.

<details>
<summary>日本語のリリースノート</summary>

- 他端末のタスクでも、自分の端末の送信キー設定でメッセージを送れるよう修正しました。
- 送信キーを長押しした際、送信後の入力欄に不要な改行が入る問題を修正しました。
- 他端末のタスクで使用量パネルが表示位置から離れて開く問題を修正しました。
- Smart Routing で、対応していないエージェントが選択候補に含まれる問題を修正しました。
- ワークスペースが多い場合に Smart Routing が失敗する問題を修正しました。
- Smart Routing のリクエストが受け付けられない場合、原因に応じたエラーメッセージを表示するよう修正しました。

</details>

## v4.108.1 — 2026-10-18

**Type:** patch · **Platforms:** macOS, Linux

- Fixed incomplete Antigravity continuations being shown as successful after a tracking timeout.
- Fixed Fleet automatically retrying Antigravity continuations after a tracking timeout.
- Fixed recovery of final Antigravity responses that arrive after a tracking timeout, before the next message is sent.

<details>
<summary>日本語のリリースノート</summary>

- Antigravity の継続処理がタイムアウトした際、未完了の処理を成功と表示する問題を修正しました。
- Antigravity の継続処理がタイムアウトした際、Fleet が自動再送する問題を修正しました。
- Antigravity のタイムアウト後に届いた最終応答を、次のメッセージを送る前に反映できるよう修正しました。

</details>

## v4.108.0 — 2026-10-17

**Type:** minor · **Platforms:** macOS, Linux

- Added a Muse Code setting to show Contributor models in model menus.
- Fixed Contributor mode switching to match the selected Muse Code model.
- Added support for sending another message after Muse Code responds while background checks continue.
- Fixed a processing indicator that could remain after Muse Code compacted a conversation.

<details>
<summary>日本語のリリースノート</summary>

- Muse Code の設定で、Contributor モデルを一覧に表示するか選べるようになりました。
- Muse Code で選択したモデルに合わせて Contributor モードが切り替わるよう修正しました。
- Muse Code の応答後、バックグラウンドの確認中でも次のメッセージを送れるようになりました。
- Muse Code の会話圧縮後に、処理中の表示が残る問題を修正しました。

</details>

## v4.107.0 — 2026-10-16

**Type:** minor · **Platforms:** macOS, Linux

- Added Muse Code as an agent for running tasks in Native UI and Terminal UI.
- Added Muse Code sign-in and Meta API key authentication.
- Added model selection for Muse Code.
- Added usage information for Muse Code.
- Changed desktop and mobile task lists to a more compact layout.
- Fixed clipped sidebar tooltips.

<details>
<summary>日本語のリリースノート</summary>

- Muse Code をエージェントとして選び、ネイティブUIとターミナルUIでタスクを実行できるようになりました。
- Muse Code のログインと Meta API キー認証に対応しました。
- Muse Code のモデルを選べるようになりました。
- Muse Code の使用量を確認できるようになりました。
- デスクトップとモバイルのタスク一覧をコンパクトにしました。
- サイドバーのツールチップが見切れる問題を修正しました。

</details>

## v4.106.0 — 2026-10-16

**Type:** minor · **Platforms:** macOS, Linux

- Added Auto approval mode for Claude, Codex, and Grok in Native UI, letting each agent review its own actions.
- Added child task stop reasons to task lists on desktop and mobile.
- Added parent task notifications when child tasks enter or leave approval waiting.

<details>
<summary>日本語のリリースノート</summary>

- Claude・Codex・GrokのネイティブUIに、エージェント自身が操作を審査する「自動審査」承認モードを追加しました。
- 子タスクが停止した理由をデスクトップとモバイルのタスク一覧で確認できるようになりました。
- 子タスクの承認待ちと解除を親タスクへ通知するようになりました。

</details>

## v4.105.2 — 2026-10-15

**Type:** patch · **Platforms:** macOS, Linux

- Fixed usage-limit errors appearing after Antigravity had completed its response.
- Fixed fetching Antigravity usage from its API.
- Fixed chat input becoming unresponsive after closing confirmation dialogs on Windows.
- Improved Talk guidance to identify participants who were not notified without a mention and explain how to notify them.

<details>
<summary>日本語のリリースノート</summary>

- Antigravityで応答が完了しているのに利用上限エラーが表示される問題を修正しました
- Antigravityの使用量をAPIから取得できるように修正しました
- Windowsで確認ダイアログを閉じた後にチャットへ入力できなくなる問題を修正しました
- Talkでメンションがないため通知されなかった参加者と、通知する方法が案内されるようになりました

</details>

## v4.105.1 — 2026-10-13

**Type:** patch · **Platforms:** macOS

- Fixed an issue that prevented Cursor usage from being retrieved.
- Fixed imported conversations to preserve their original session names.
- Fixed PWA chat and Ask text to respect the global text size setting.

<details>
<summary>日本語のリリースノート</summary>

- Cursorの使用量を取得できない問題を修正しました
- 会話を取り込む際に元のセッション名が保持されるように修正しました
- PWAのチャットとAskの文字に全体の文字サイズ設定が反映されるように修正しました

</details>

## v4.105.0 — 2026-10-12

**Type:** minor · **Platforms:** macOS, Linux

- Added the ability to read and change Smart Routing settings from the CLI.
- Added the ability to start tasks from the CLI with Smart Routing automatically choosing the agent and model.
- Changed PWA Ask text to follow the chat font size setting.
- Improved wrapping of long choices in PWA Asks.

<details>
<summary>日本語のリリースノート</summary>

- CLIからSmart Routingの設定を確認・変更できるようになりました
- CLIからSmart Routingでエージェントやモデルを自動選択してタスクを開始できるようになりました
- PWAのAskの文字サイズがチャットの文字サイズ設定に従うようになりました
- PWAのAskで長い選択肢が折り返されるように改善しました

</details>

## v4.104.0 — 2026-10-11

**Type:** minor · **Platforms:** macOS, Linux

- Added the ability to open and operate tasks on other devices from the desktop task list.
- Changed PWA message drafts to survive task switches and page reloads.
- Fixed Select All in file viewers also selecting the chat or file list.
- Added distinct failure reasons and connection instance information to the password input request CLI.
- Fixed app crashes while copying accounts, sessions, and other data.

<details>
<summary>日本語のリリースノート</summary>

- デスクトップのタスク一覧から、別のデバイスのタスクを開いて操作できるようになりました
- PWAでタスクを切り替えたり再読み込みしたりしても、入力中のメッセージを保持するようになりました
- ファイル表示内の「すべて選択」で、チャットやファイル一覧まで選択される問題を修正しました
- パスワード入力依頼のCLIで、失敗の理由と接続先のインスタンスを確認できるようになりました
- アカウントやセッションなどのコピー中にアプリが異常終了する問題を修正しました

</details>

## v4.103.0 — 2026-10-10

**Type:** minor · **Platforms:** macOS, Linux

- Added settings to turn individual agents on or off.
- Added one-time password input requests to dedicated windows, the Ask tab, and the PWA Inbox.
- Changed password input requests to disappear immediately when they finish.
- Fixed questions and answer buttons moving out of view when attaching images to an Ask in the PWA.
- Fixed garbled Japanese and other non-ASCII responses in the Windows CLI.
- Fixed error response handling in the Windows CLI.
- Fixed PowerShell pipeline input handling in the Windows CLI.
- Removed the need for a separate Node.js installation to run Windows CLI helpers.

<details>
<summary>日本語のリリースノート</summary>

- 設定でエージェントを個別に有効・無効にできるようになりました
- パスワードの一度限りの入力依頼を、専用ウィンドウ・Askタブ・PWAの受信箱で確認できるようになりました
- パスワード入力依頼が完了した際、入力画面がすぐに閉じるようになりました
- PWAのAskで画像を添付すると質問や回答ボタンが画面外へ移動する問題を修正しました
- WindowsのCLIで日本語などの応答が文字化けする問題を修正しました
- WindowsのCLIでエラー応答を正しく取得できるようになりました
- WindowsのCLIでPowerShellのパイプ入力を正しく受け取れるようになりました
- WindowsのCLIで、Node.jsを別途インストールせずに内部処理を実行できるようになりました

</details>

## v4.102.0 — 2026-10-09

**Type:** minor · **Platforms:** macOS, Linux

- Added a device filter to view tasks from other PCs in the desktop task list.
- Added one-time input into a specified browser password field from Desktop and the PWA.
- Added HTML explanations such as comparison tables and previews to Asks.
- Improved visibility of running task progress and waiting states in Fleets.
- Improved recovery when an agent stops responding and leaves a task running.
- Removed the wait for model discovery when starting new conversations.
- Fixed task CLI commands failing on Windows with piped input.
- Improved credential protection by excluding secrets from arguments passed to processes launched internally by the CLI.

<details>
<summary>日本語のリリースノート</summary>

- Desktopのタスク一覧で、デバイスを切り替えて他のPCのタスクを確認できるようになりました
- DesktopとPWAから、指定したブラウザーのパスワード欄へ一度だけ入力できるようになりました
- Askに比較表やプレビューなどのHTML説明を表示できるようになりました
- Fleetで実行中のタスクの進捗や待機状態を確認しやすくなりました
- 一部のエージェントで応答が止まった際、タスクが実行中のまま残る問題を改善しました
- モデル一覧の取得を待たずに新しい会話を開始できるようになりました
- Windowsで、パイプ経由の入力によりタスク用CLIコマンドが失敗する問題を修正しました
- CLIが内部で起動するプロセスの引数に認証情報が含まれないようにしました

</details>

## v4.101.0 — 2026-10-08

**Type:** minor · **Platforms:** macOS, Linux

- Added local calculations and display changes using isolated JavaScript in HTML Surfaces.
- Added conversation cards to reopen files, diffs, HTML Surfaces, and browser tabs presented by an agent.
- Fixed interrupting a task inside a Fleet loop canceling other tasks running in parallel.
- Fixed Claude interruptions being treated as failures.
- Fixed being unable to continue a conversation after interrupting Claude.

<details>
<summary>日本語のリリースノート</summary>

- HTML Surfaceで、分離された環境のJavaScriptによる計算や表示の切り替えができるようになりました
- エージェントが提示したファイルや差分、HTML、ブラウザーを会話内のカードから開き直せるようになりました
- Fleetのループ内でタスクに割り込んだ際、並行実行中の他のタスクが中止される問題を修正しました
- Claudeの実行への割り込みが失敗として扱われる問題を修正しました
- Claudeの実行に割り込んだ後、会話を続けられなくなる問題を修正しました

</details>

## v4.100.1 — 2026-10-07

**Type:** patch · **Platforms:** macOS, Linux

- Fixed sent items remaining in the queue.
- Improved the readability of Ask answers in the queue and conversation history.
- Fixed Cockpit CLI command failures on first use and during connection recovery.
- Fixed incorrect dollar-sign rendering in messages containing emoji.
- Fixed memory usage growing continuously while an Android screen was connected.
- Improved video handling when reconnecting an Android screen.

<details>
<summary>日本語のリリースノート</summary>

- 送信済みの項目がキューに残り続ける問題を修正しました
- Askの回答内容をキューや会話履歴で確認しやすくしました
- Cockpit CLIの初回実行や接続復旧時にコマンドが失敗する問題を修正しました
- 絵文字を含むメッセージでドル記号の表示が崩れる問題を修正しました
- Android画面の接続中にメモリ使用量が増え続ける問題を修正しました
- Android画面を再接続した際の映像処理を安定させました

</details>

## v4.100.0 — 2026-10-06

**Type:** minor · **Platforms:** macOS

- Added a dedicated chime for new Asks.
- Added separate settings and a preview for the Ask notification sound.
- Changed Ask answers and ordinary messages to send in registration order from a shared queue on Desktop and the PWA.
- Improved queue persistence so pending answers and messages survive closing a view or restarting the app.
- Added queue delivery status, retries for failed sends, and an option to mark an item as handled without resending.

<details>
<summary>日本語のリリースノート</summary>

- 新しいAskが届いた際に専用のチャイムで知らせるようにしました
- Askの通知音を通常の通知音とは別に設定・試聴できるようにしました
- Askへの回答と通常のメッセージを、デスクトップとPWAで共通のキューから登録順に送信するようにしました
- 送信待ちの回答やメッセージを、画面を閉じたりアプリを再起動したりしても保持するようにしました
- キューで送信状態を確認し、送信失敗の再試行や再送せずに対応済みにする操作ができるようにしました

</details>

## v4.99.1 — 2026-10-05

**Type:** patch · **Platforms:** macOS, Linux

- Fixed Antigravity and Grok failing to launch on Windows when configured paths contain spaces.
- Fixed local file links in chat opening incorrectly on Windows.
- Improved conversation history loading speed in the PWA.
- Added visible history loading errors and recovery through reconnection or retry in the PWA.
- Fixed loaded history and new messages being lost when refreshing conversation history in the PWA.

<details>
<summary>日本語のリリースノート</summary>

- Windowsで、空白を含むパスを指定した際にAntigravityやGrokが起動できない問題を修正しました
- Windowsで、チャット内のローカルファイルリンクを正しく開けるようにしました
- PWAで会話履歴を開く際の読み込みを高速化しました
- PWAで会話履歴の読み込み失敗を表示し、再接続や再試行で復旧できるようにしました
- PWAで会話履歴を再読み込みした際に、取得済みの履歴や新着メッセージが失われる問題を修正しました

</details>

## v4.99.0 — 2026-10-04

**Type:** minor · **Platforms:** macOS, Linux

- Added Ask priority badges and ordering to help you answer urgent questions first.
- Improved Ask window stacking to keep the question or notice you are using in front.
- Fixed received Ask answers from Discord not being applied when acknowledgement fails.
- Improved reconnection after a Discord connection is interrupted.
- Fixed existing task model selections becoming unavailable when loading the model list fails.
- Fixed CLI setup altering existing shell configuration and line breaks.

<details>
<summary>日本語のリリースノート</summary>

- Askに優先度を表示し、優先度の高い質問から確認できるようにしました
- 新しいAskが届いても、操作中の質問や通知ウィンドウを手前に保つようにしました
- Discordで回答の受信確認に失敗しても、届いたAskの回答を反映するようにしました
- Discordの接続が途切れた際の再接続を改善しました
- モデル一覧の取得に失敗しても、既存タスクのモデル選択を維持できるようにしました
- CLIの設定時に、既存のシェル設定や改行が書き換わる問題を修正しました

</details>

## v4.98.0 — 2026-10-03

**Type:** minor · **Platforms:** macOS, Linux

- Added status-badge sorting in Overview to bring matching tasks to the top.
- Added controls to temporarily hide Ask windows and reopen them from the side panel.
- Added shared answer drafts between Ask windows and the side panel.

<details>
<summary>日本語のリリースノート</summary>

- Overviewの状態バッジをクリックして、その状態のタスクを先頭に表示できるようにしました
- Askウィンドウを一時的に隠して、サイドパネルから再表示できるようにしました
- Askウィンドウとサイドパネルで回答の下書きを共有できるようにしました

</details>

## v4.97.0 — 2026-10-02

**Type:** minor · **Platforms:** macOS, Linux

- Added zoom controls for images in the side panel.
- Added side-panel playback for MOV videos encoded with H.264 or HEVC.
- Improved video preview loading.
- Added explanations when a video cannot be played.
- Fixed Ask text fields sometimes not accepting input after a click.
- Fixed links in Ask opening in popup windows.
- Fixed stale in-app browser views remaining after hiding or reloading.
- Fixed inconsistent browser identification across in-app browser frames.
- Fixed dismissed mobile notices reappearing after a disconnection.
- Fixed remote Ask, Fleet, and Hooks control from Tailscale devices with the same owner.
- Fixed diff line counts becoming misaligned with long file names.
- Fixed project icon alignment when the project name is collapsed.
- Fixed the task-list button overlapping the header.

<details>
<summary>日本語のリリースノート</summary>

- サイドパネルの画像をその場で拡大・縮小できるようにしました
- サイドパネルでH.264・HEVC形式のMOV動画を再生できるようにしました
- 動画プレビューの読み込みを改善しました
- 動画を再生できない場合に原因を表示するようにしました
- Askの入力欄をクリックしても入力できない問題を修正しました
- Ask内のリンクがポップアップウィンドウで開く問題を修正しました
- アプリ内ブラウザを非表示にした後や再読み込みした後に古い表示が残る問題を修正しました
- アプリ内ブラウザのフレーム間でブラウザ情報が一致しない問題を修正しました
- モバイル版で接続が切れている間に閉じた通知が再表示される問題を修正しました
- 同じ所有者のTailscale端末からAsk・Fleet・Hooksをリモート操作できない問題を修正しました
- 長いファイル名で差分の行数表示が崩れる問題を修正しました
- プロジェクト名を省略した際のアイコン位置を修正しました
- タスク一覧を開くボタンがヘッダーと重なる問題を修正しました

</details>

## v4.96.0 — 2026-10-01

**Type:** minor · **Platforms:** macOS, Linux

- Added attachment support for files including archives and unknown extensions.
- Added a choice to reuse an existing temporary folder or create a new one for a task.
- Added working-folder checks before task creation, with an option to choose another folder when unavailable.
- Added changing the working folder before retrying an unstarted standalone task that failed to launch.
- Added toggling child tasks by selecting the current parent task again in the sidebar.
- Fixed Codex model discovery and display of account-specific model lists.
- Fixed preview layout shifting when selecting text.
- Improved memory efficiency when working with long conversations and many tasks.
- Fixed unnecessary servers starting and remaining active when reading Cockpit Agent history.

<details>
<summary>日本語のリリースノート</summary>

- アーカイブや未知の拡張子を含むファイルを添付できるようにしました
- 新しいタスクで既存の一時フォルダを再利用するか、新しい一時フォルダを作るか選べるようにしました
- タスク作成前に作業フォルダを確認し、利用できない場合に別のフォルダを選べるようにしました
- 起動に失敗した未開始の単独タスクで、作業フォルダを変更して再試行できるようにしました
- サイドバーで選択中の親タスクを再選択すると、子タスクを折りたためるようにしました
- Codexでアカウントごとのモデル一覧が正しく表示されない問題を修正しました
- プレビュー内の文字を選択するとレイアウトがずれる問題を修正しました
- 長い会話や多数のタスクを扱う際のメモリ使用量を抑えました
- Cockpit Agentの履歴を読む際に不要なサーバーが起動し、残り続ける問題を修正しました

</details>

## v4.95.0 — 2026-09-30

**Type:** minor · **Platforms:** macOS, Linux

- Added project management across desktop, PWA, and CLI, with multiple folders per project.
- Added task grouping by project and moving tasks between projects.
- Added support for agents to work across the folders in a project.
- Added importing recent Claude Code and Codex sessions during onboarding and from an empty task board.
- Added resizing for the folder pane in the project explorer.
- Added agent tabs to model selection, opening on the current agent.
- Added Ultrafast selection for Codex models that support it.
- Added a panel for checking installed and latest agent CLI versions.
- Fixed the task list remaining frozen after opening a dialog from it.
- Changed the Master group’s new-task button to start a Master task.
- Fixed task notifications and state information being sent to unpaired sync connections.
- Improved PWA pairing to preserve the entered code and retry authentication after a disconnect.

<details>
<summary>日本語のリリースノート</summary>

- 複数のフォルダをひとつのプロジェクトにまとめ、デスクトップ・PWA・CLIで管理できるようにしました
- タスクをプロジェクトごとに整理し、別のプロジェクトへ移動できるようにしました
- 対応するエージェントがプロジェクト内の複数フォルダを利用できるようにしました
- 初期設定時や空のタスクボードから、最近のClaude Code・Codexセッションをまとめて取り込めるようにしました
- プロジェクトエクスプローラーのフォルダ欄の幅を変更できるようにしました
- モデル選択にエージェント別のタブを追加し、使用中のエージェントから開くようにしました
- 対応するCodexモデルでUltrafastを選べるようにしました
- エージェントCLIのインストール済みバージョンと最新バージョンを専用パネルで確認できるようにしました
- タスク一覧からダイアログを開いた際に、一覧の更新が止まる問題を修正しました
- Masterグループの新規タスクボタンからMasterタスクを開始できるようにしました
- 未ペアリングの同期接続にタスク通知や状態情報が送信される問題を修正しました
- PWAのペアリング中に接続が切れても、入力したコードを保持して認証を再試行するようにしました

</details>

## v4.94.0 — 2026-09-29

**Type:** minor · **Platforms:** macOS, Linux

- Added project folder browsing and file search in the PWA task panel.
- Added previews of text, images, PDFs, audio, and video in the PWA task panel.
- Added file contents and previews alongside changes in the PWA diff view.
- Added background process status and logs in the PWA task panel.
- Fixed HTML Surface buttons and forms failing to send responses to tasks in the iPhone and iPad PWA.
- Changed multi-question Asks relayed to Discord to show the send button below the last question.

<details>
<summary>日本語のリリースノート</summary>

- PWAのタスクパネルでプロジェクトのフォルダを参照し、ファイルを検索できるようにしました
- PWAのタスクパネルでテキストや画像、PDF、音声、動画をプレビューできるようにしました
- PWAの差分画面で変更ファイルの本文とプレビューを確認できるようにしました
- PWAのタスクパネルでバックグラウンドプロセスの状態とログを確認できるようにしました
- iPhone・iPadのPWAでHTML Surfaceのボタンやフォームからタスクへ回答できない問題を修正しました
- Discordに転送した複数質問のAskで、送信ボタンを最後の質問の下に表示するようにしました

</details>

## v4.93.0 — 2026-09-28

**Type:** minor · **Platforms:** macOS, Linux

- Added support for using multiple Browser Identities in one task.
- Added a view of App Surface in the PWA task panel.
- Added reading skill contents and definitions in the PWA task panel.
- Added visibility into remaining Claude limit resets and their expiration.
- Added visibility into monthly Claude extra-usage spending and its limit.
- Fixed font-size shortcuts causing zoom to continue indefinitely.

<details>
<summary>日本語のリリースノート</summary>

- 一つのタスクで複数のBrowser Identityを使い分けられるようにしました
- PWAのタスクパネルでApp Surfaceの画面を確認できるようにしました
- PWAのタスクパネルでスキルの本文と定義を読めるようにしました
- Claudeの利用枠リセットの残り回数と有効期限を確認できるようにしました
- Claudeの今月の追加利用額と上限を確認できるようにしました
- 文字サイズのショートカットで拡大・縮小が止まらなくなる問題を修正しました

</details>

## v4.92.0 — 2026-09-27

**Type:** minor · **Platforms:** macOS

- Added branching into a child task with another agent while carrying over conversation history.
- Added continuing with another available agent after reaching a usage limit.
- Added Ultracode to the reasoning levels for supported Claude models.
- Added support for the ultracode keyword in messages to Claude.
- Added support for obtaining Remote Access HTTPS certificates without Full Disk Access.

<details>
<summary>日本語のリリースノート</summary>

- 会話履歴を引き継いで、別のエージェントの子タスクへ分岐できるようにしました
- 利用制限に達したとき、利用可能な別のエージェントへ切り替えて続行できるようにしました
- Claudeの推論レベルでUltracodeを選べるようにしました
- Claudeへの入力でultracodeキーワードを使えるようにしました
- リモートアクセスのHTTPS証明書をフルディスクアクセスなしで取得できるようにしました

</details>

## v4.91.0 — 2026-09-26

**Type:** minor · **Platforms:** macOS

- Added agent switching within a task while carrying over conversation history.
- Added an option to pin tasks when creating them.
- Improved conversation search to include saved earlier messages.
- Added copying the folder path from the project menu.
- Added a long-press menu for Fleet run actions in the PWA.
- Added deleting all completed PWA tasks after confirmation.
- Changed project bulk completion to include running tasks and Fleet tasks awaiting confirmation, with their counts shown before proceeding.
- Added persistent collapse states for pinned and completed groups in the PWA.
- Changed the PWA to open the created task after its first message is sent.
- Improved PWA tab swipes to follow finger movements smoothly.
- Added Ask waiting indicators to desktop task rows.
- Added quoting directly beside selected chat text.
- Improved message timestamps with relative dates and times.
- Improved Autorun schedule descriptions with plain language.
- Changed side-panel tabs to hide those with no content.
- Removed the Default/Plan interaction-mode picker; planning can be requested in messages.
- Fixed sending being available while voice input is recording or transcribing.
- Fixed task creation to use the account displayed for Auto selection.
- Fixed notification clicks failing to open the originating task.
- Fixed incorrect remote-access status after startup.
- Fixed agent browser input moving the user’s keyboard focus.

<details>
<summary>日本語のリリースノート</summary>

- 会話履歴を引き継いで、タスクのエージェントを切り替えられるようにしました
- タスクを作成するときにピン留めできるようにしました
- 会話検索で保存済みの過去のメッセージも探せるようにしました
- プロジェクトのメニューからフォルダーのパスをコピーできるようにしました
- PWAのFleetグループを長押しして実行操作を選べるようにしました
- PWAの完了済みタスクを確認ダイアログから一括削除できるようにしました
- プロジェクトの一括完了で実行中と確認待ちのFleetタスクも対象に含め、確認時に件数を表示するようにしました
- PWAのピン留め・完了済みグループを折りたたみ、状態を保持できるようにしました
- PWAで最初のメッセージを送信すると、作成したタスクを開くようにしました
- PWAのタブを指の動きに合わせて滑らかに切り替えられるようにしました
- Desktopのタスク一覧でAskへの回答待ちを確認できるようにしました
- チャットで選択した文章の横から引用できるようにしました
- メッセージの送信日時を「たった今」「昨日」など分かりやすく表示するようにしました
- 自動実行の実行予定を分かりやすい言葉で表示するようにしました
- 内容がないサイドパネルのタブを非表示にしました
- Default/Planの操作モード選択を廃止しました。計画はメッセージで依頼できます
- 音声入力の録音・文字起こし中に送信されないようにしました
- タスク作成時にAutoで表示されているアカウントが使われるように修正しました
- 通知をクリックしたときに対象のタスクが開かない問題を修正しました
- 起動後のリモートアクセス状態が正しく表示されない問題を修正しました
- エージェントのブラウザー操作で利用者のキーボードフォーカスが移動する問題を修正しました

</details>

## v4.90.0 — 2026-09-25

**Type:** minor · **Platforms:** macOS, Linux

- Added agent CLI versions, update status, and update actions to Settings.
- Added an Ask tab in the side panel to view and answer pending questions.
- Added a per-device setting to choose whether Ask windows open automatically.
- Added enlarged previews of image attachments before sending.
- Added message dates and times when focusing messages in task conversations and Talk Room.
- Added support for closing enlarged image previews by clicking the background beside the image.
- Fixed completed Codex goals reverting to active when an older response arrived.
- Fixed database conflicts with OpenCode preventing Cockpit Agent from starting while preserving existing conversations.

<details>
<summary>日本語のリリースノート</summary>

- 設定画面で各エージェントのCLIバージョンと更新状況を確認し、更新できるようにしました
- サイドパネルのAskタブで、保留中の質問を確認して回答できるようにしました
- Askのウィンドウを自動で開くかどうかを端末ごとに設定できるようにしました
- 送信前の添付画像をクリックして拡大表示できるようにしました
- タスクの会話とTalk Roomで、メッセージにフォーカスすると送信日時を確認できるようにしました
- 拡大画像の横の背景をクリックしてプレビューを閉じられるようにしました
- Codexで完了したゴールが古い応答によって実行中に戻る問題を修正しました
- OpenCodeとのデータベースの競合でCockpit Agentを開始できない問題を、既存の会話を引き継いで修正しました

</details>

## v4.89.0 — 2026-09-24

**Type:** minor · **Platforms:** macOS, Linux

- Added pinned answers to chats with every agent.
- Added purchased Codex credit balances to usage views and the CLI.
- Fixed Antigravity tasks completing before background work finished and failing to display the final answer.
- Fixed Cursor task launches being blocked when usage could not be retrieved despite a valid CLI login.

<details>
<summary>日本語のリリースノート</summary>

- すべてのエージェントのチャットで回答をピン留めできるようにしました
- 利用状況画面とCLIでCodexの購入クレジット残高を確認できるようにしました
- Antigravityのバックグラウンド処理が続いている間にタスクが完了扱いになり、最終回答が表示されない問題を修正しました
- Cursorの利用状況を取得できない場合でも、有効なCLIログインでタスクを開始できるようにしました

</details>

## v4.88.0 — 2026-09-23

**Type:** minor · **Platforms:** macOS, Linux

- Added side-by-side chat and panel views on wide PWA screens.
- Added a shortcut from Display notices to their originating task.
- Added a shared inbox for Asks and Display notices in the PWA.
- Fixed duplicate windows and inbox entries caused by repeated Display notices.
- Added CLI commands to list and close Display notices.
- Removed the overlapping usage-limit banner in terminal mode.
- Added a timeout message when the macOS keychain does not respond during sign-in.
- Fixed the Cockpit agent model menu to stay within its content pane in narrow windows.

<details>
<summary>日本語のリリースノート</summary>

- PWAの広い画面で、チャットとサイドパネルを並べて表示できるようにしました
- Display通知から送信元のタスクを開けるようにしました
- PWAでAskとDisplay通知をまとめて確認できるようにしました
- 同じDisplay通知が重複して表示されないようにしました
- CLIからDisplay通知の一覧を確認し、通知を閉じられるようにしました
- ターミナルモードで利用上限のバナーが会話に重ならないようにしました
- macOSのサインインでキーチェーンの応答待ちが続く場合に、タイムアウトを案内するようにしました
- 狭いウィンドウでもCockpitエージェントのモデル選択メニューが画面内に収まるようにしました

</details>

## v4.87.0 — 2026-09-22

**Type:** minor · **Platforms:** macOS, Linux

- Added the ability to answer an Ask with both a selection and additional text.
- Added the ability to send individual Ask answers together with a reply to the whole Ask.
- Added simple daily, weekly, and monthly scheduling for Autorun.
- Added indicators for unseen HTML Surfaces and a shortcut to open the latest result.
- Added a Fleet view in the PWA with run progress, dependencies, and step details.
- Added collapsible project groups to the PWA task list.
- Added controls in the PWA to schedule or cancel an app update when tasks stop.
- Added a modifier-key menu to PWA terminals for Ctrl+X, Ctrl+S, Shift+Tab, and other shortcuts.
- Fixed automatic task routing to exclude missing folders and workspaces used only by child tasks.

<details>
<summary>日本語のリリースノート</summary>

- Askで選択肢と補足の自由文を一緒に回答できるようにしました
- Askで各質問への回答と全体への返信を一緒に送れるようにしました
- 自動実行で毎日・毎週・毎月の実行予定を簡単に設定できるようにしました
- 未確認のHTML Surfaceを表示し、最新の成果をすぐに開けるようにしました
- PWAでFleetの進捗・依存関係・各ステップの詳細を確認できるようにしました
- PWAのタスク一覧をプロジェクトごとに折りたためるようにしました
- PWAからタスク停止後のアプリ更新を予約・取り消しできるようにしました
- PWAのターミナルにCtrl+X・Ctrl+S・Shift+Tabなどを送れる修飾キーメニューを追加しました
- タスクの自動振り分け先に、存在しないフォルダーや子タスク専用の作業場所が含まれないよう修正しました

</details>

## v4.86.0 — 2026-09-21

**Type:** minor · **Platforms:** macOS, Linux

- Added task sorting by name in ascending or descending order.
- Added the same task sort options to desktop and the PWA.
- Added a per-account usage overview to the PWA.
- Added previews of local images viewed by agents in PWA conversations.
- Added folder creation to the remote work-folder picker.
- Added release notes for pending updates before installation.
- Added arrow-key navigation between enlarged Ask images and videos.
- Changed the action label for dismissing unanswered Asks to Close.
- Changed in-app browser permissions to allow notifications, geolocation, and clipboard access by default. Camera, microphone, screen capture, fullscreen, and other restricted permissions remain denied.
- Fixed Cockpit agent conversations remaining unusable after an attachment was rejected.

<details>
<summary>日本語のリリースノート</summary>

- タスクを名前の昇順・降順で並べ替えられるようにしました
- PWAでもデスクトップと同じ並べ替え方法を選べるようにしました
- PWAでアカウントごとの使用量を確認できるようにしました
- PWAでエージェントが確認したローカル画像のプレビューを表示できるようにしました
- リモートの作業フォルダー選択画面から新しいフォルダーを作成できるようにしました
- 更新を適用する前に、新しいバージョンの変更内容を確認できるようにしました
- Askで拡大した画像・動画を矢印キーで切り替えられるようにしました
- 未回答のAskを閉じる操作の表記を「閉じる」に統一しました
- アプリ内ブラウザーで通知・位置情報・クリップボードなどの権限を自動許可するようにしました。カメラ・マイク・画面収録・全画面化などは引き続き拒否します
- Cockpitエージェントで添付ファイルが拒否された後も、会話を続けられるようにしました

</details>

## v4.85.0 — 2026-09-20

**Type:** minor · **Platforms:** macOS, Linux

- Fixed model loading for the Cockpit agent.
- Fixed unnecessary sign-in pages opening when loading Grok models.
- Fixed Grok accounts being marked as requiring sign-in when their credentials can be refreshed automatically.
- Improved device discovery to list devices reachable by Cockpit and report their operating systems.
- Added feature details and plan selection and sign-in options when signed-out users select smart routing.

<details>
<summary>日本語のリリースノート</summary>

- Cockpitエージェントでモデル一覧を読み込めない問題を修正しました
- Grokのモデル一覧を取得するときに、不要なログイン画面が開かないようにしました
- Grokの認証を自動更新できる場合に、再ログインが必要と判定される問題を修正しました
- 端末一覧にCockpitで接続できる端末とOSを表示するようにしました
- 未ログインでスマートルーティングを選ぶと、機能説明とプラン選択・ログインの案内を表示するようにしました

</details>

## v4.84.0 — 2026-09-19

**Type:** minor · **Platforms:** macOS, Linux

- Added smart routing to automatically choose an AI agent, model, and workspace based on your task.
- Added routing policies to specify preferred agents, models, and other selection preferences.
- Added a panel to browse, search, and preview task attachments.
- Added navigation from the attachment list to the message where each file was attached.
- Added support for free Zen models by updating OpenCode used by the Cockpit agent.

<details>
<summary>日本語のリリースノート</summary>

- タスクの内容に応じて、AIエージェント・モデル・ワークスペースを自動で選ぶスマートルーティングを追加しました
- スマートルーティングで優先するエージェントやモデルなどの方針を設定できるようになりました
- タスクの添付ファイルを一覧で検索・プレビューできるパネルを追加しました
- 添付ファイルの一覧から、ファイルを添付したメッセージへ移動できるようになりました
- Cockpitエージェントで利用するOpenCodeを更新し、Zenの無料モデルに対応しました

</details>

## v4.83.0 — 2026-09-18

**Type:** minor · **Platforms:** macOS, Linux

- Added a child task list in the mobile task panel to check progress and open individual tasks.
- Added links to the setup guide from remote access settings guidance.
- Fixed Ask links incorrectly including trailing full-width brackets and punctuation.
- Fixed rounded corners when hovering over update notification buttons.

<details>
<summary>日本語のリリースノート</summary>

- モバイルのタスクパネルから子タスクの一覧と進行状況を確認し、各タスクを開けるようになりました
- リモートアクセスの設定案内から、セットアップガイドを開けるようになりました
- Ask内のURLに続く全角の括弧や句読点がリンクに含まれる問題を修正しました
- 更新通知のボタンにカーソルを合わせたときの角丸表示を修正しました

</details>

## v4.82.0 — 2026-09-17

**Type:** minor · **Platforms:** macOS, Linux

- Added a tabbed mobile task panel for HTML, diffs, terminals, and other views.
- Added mobile previews and scrolling for host in-app browser tabs.
- Added loading of older chat history on mobile.
- Added indicators for tasks waiting for Ask responses in the mobile task list.
- Added account profile renaming in Settings and the CLI.
- Added the default account email address to the account switcher and agent settings.
- Added remaining usage percentages below usage rings.
- Added controls to reload the LM Studio model list in Settings.
- Added opening HTML file previews in the in-app browser.
- Fixed mobile usage popovers being hidden behind the composer.
- Improved in-app browser guidance on passkey failures and supported authentication methods.
- Fixed OpenCode servers started by Cockpit remaining active after the app exits.

<details>
<summary>日本語のリリースノート</summary>

- モバイルのタスクパネルで、HTML・差分・ターミナルなどをタブで切り替えられるようになりました
- モバイルからホストのアプリ内ブラウザーの画面を確認し、スクロールできるようになりました
- モバイルのチャットで、過去の履歴を追加で読み込めるようになりました
- モバイルのタスク一覧で、Askへの回答待ちを確認できるようになりました
- 設定とCLIからアカウントプロファイルの名前を変更できるようになりました
- アカウント切り替えとエージェント設定に、デフォルトアカウントのメールアドレスを表示するようになりました
- 使用量のリングの下に、残りの使用量をパーセントで表示するようになりました
- 設定からLM Studioのモデル一覧を再読み込みできるようになりました
- HTMLファイルのプレビューからアプリ内ブラウザーで開けるようになりました
- モバイルの使用量ポップアップが入力欄に隠れる問題を修正しました
- アプリ内ブラウザーでパスキー認証に失敗した理由と利用できる認証方法を、より正確に案内するようになりました
- アプリ終了時に、Cockpitが起動したOpenCodeサーバーも終了するようになりました

</details>

## v4.81.0 — 2026-09-16

**Type:** minor · **Platforms:** macOS, Linux

- Added usage information for the selected agent and account on new-task screens.
- Added scheduling for downloaded updates to install after running tasks finish.
- Added task renaming from the mobile task list.
- Added automatic renewal of Remote Access HTTPS certificates as expiration approaches.
- Added Google search from the in-app browser address bar.
- Added combined status queries for parent and child tasks through the CLI.

<details>
<summary>日本語のリリースノート</summary>

- 新規タスク画面で、選択したエージェントとアカウントの使用量を確認できるようになりました
- タスクの実行が終わってから、ダウンロード済みの更新をインストールする予約ができるようになりました
- モバイルのタスク一覧からタスク名を変更できるようになりました
- Remote AccessのHTTPS証明書を期限が近づくと自動更新するようになりました
- アプリ内ブラウザのアドレスバーからGoogle検索できるようになりました
- CLIで親タスクと子タスクの状態をまとめて確認できるようになりました

</details>

## v4.80.0 — 2026-09-15

**Type:** minor · **Platforms:** macOS, Linux

- Added readable Ask answer cards showing questions and selected answers.
- Added copying the prompt after a task fails to start.
- Changed the Usage screen and CLI to list agents set up on this machine.
- Changed OpenRouter credit information to show only the remaining balance.
- Fixed chats remaining in the running state after a visual task turn ends.
- Fixed task notices covering the conversation.
- Fixed skill chip backgrounds in mobile light mode.
- Fixed the new task heading to reflect the selected workspace location.

<details>
<summary>日本語のリリースノート</summary>

- Askへの回答を、質問や選択内容がわかるカードで表示するようになりました
- タスクの起動に失敗したとき、入力したプロンプトをコピーできるようになりました
- 使用量画面とCLIで、この端末にセットアップ済みのエージェントを表示するようになりました
- OpenRouterのクレジット表示を残高に統一しました
- ビジュアルタスクの終了後もチャットが実行中の表示になる問題を修正しました
- タスクの通知が会話に重なる問題を修正しました
- モバイルのライトモードでスキル表示の背景が正しく表示されない問題を修正しました
- 新規タスク画面の見出しに、選択した作業場所が正しく反映されるように修正しました

</details>

## v4.79.0 — 2026-09-14

**Type:** minor · **Platforms:** macOS, Linux

- Added completing a Fleet Run’s remaining tasks together from its menu and the CLI.
- Added selecting a task’s UI mode through the CLI.
- Added file attachments when creating tasks or sending follow-up messages through the CLI.
- Added retrying tasks that failed to start through the CLI.
- Added starting agent goals through the CLI.
- Added securely saving and removing API keys through the CLI.
- Added switching the Cockpit agent’s provider through the CLI.
- Added MCP tool confirmations and input forms in visual tasks.
- Changed the mobile interface to follow the desktop’s light or dark appearance setting.
- Added task counts and filter status to the Pinned heading.
- Fixed header navigation buttons while the Overview is open.
- Fixed selecting the model used by Claude’s default from the model list.
- Improved responsiveness while completing or deleting tasks.
- Fixed preserving failed visual turns in Fleet task reports.
- Fixed interrupted tasks failing to become ready for the next instruction.
- Improved the browser sign-in import explanation to state that it copies the source browser’s session.

<details>
<summary>日本語のリリースノート</summary>

- Fleet Runに残るタスクをメニューとCLIからまとめて完了できるようになりました
- CLIからタスクの表示モードを指定できるようになりました
- CLIからタスクの作成時や追加メッセージにファイルを添付できるようになりました
- CLIから起動に失敗したタスクを再試行できるようになりました
- CLIからエージェントのゴールを開始できるようになりました
- CLIからAPIキーを安全に保存・削除できるようになりました
- CLIからCockpitエージェントのプロバイダーを切り替えられるようになりました
- ビジュアルタスクでMCPのツール確認と入力フォームに対応しました
- モバイル画面がデスクトップのライト・ダーク設定に追従するようになりました
- ピン留め欄にタスク数とフィルター適用状況を表示するようになりました
- 概要画面を開いているときもヘッダーの移動ボタンを操作できるように修正しました
- Claudeの既定モデルとして使われるモデルも一覧から選べるように修正しました
- タスクの完了・削除時に画面が応答しにくくなる問題を改善しました
- Fleetのタスク報告にビジュアル実行の失敗内容が残るように修正しました
- 処理を中断したタスクが次の指示を受け付けられる状態に戻らない問題を修正しました
- ブラウザーのサインイン取り込みが取込元のセッションのコピーであることを明示しました

</details>

## v4.78.0 — 2026-09-13

**Type:** minor · **Platforms:** macOS, Linux

- Added viewing and approving or denying pending tool requests through the CLI.
- Added answering task questions through the CLI.
- Added cancelling a running turn through the CLI while keeping the task.
- Added compacting task conversations through the CLI.
- Added resetting task conversations through the CLI with an explicit confirmation flag.
- Added setting, reading, and changing per-task approval modes through the CLI.
- Changed conversation resets to update all open desktop and mobile views while preserving drafts in other views.

<details>
<summary>日本語のリリースノート</summary>

- CLIからタスクが待っているツール承認の内容を確認し、許可・拒否できるようになりました
- CLIからタスクの質問に回答できるようになりました
- CLIからタスクを残したまま実行中の処理を中断できるようになりました
- CLIからタスクの会話を圧縮できるようになりました
- CLIから確認フラグを付けてタスクの会話をリセットできるようになりました
- CLIからタスクごとの承認モードを指定・確認・変更できるようになりました
- 会話のリセットが開いているデスクトップとモバイル画面に反映され、ほかの画面の下書きは保持されるようになりました

</details>

## v4.77.0 — 2026-09-13

**Type:** minor · **Platforms:** macOS, Linux

- Added continuity of the current conversation when switching Codex, Grok, Cursor, or Qoder accounts.
- Added importing browser sign-ins from Brave, Edge, Arc, Vivaldi, Opera, and Firefox on macOS.
- Changed Browser settings to manage tabs and Identities together.
- Added closing all browser tabs within a selected scope.
- Added audio muting directly from in-app browser tabs.
- Added remote Fleet control through the CLI.
- Added remote Hook registration and control through the CLI.
- Added viewing and answering remote Asks through the CLI.
- Added explicit creation of independent top-level tasks through the CLI.
- Added deleting all child tasks from the task menu.
- Added shared project display names across Desktop and the remote PWA.
- Added in-place editing of Hook settings.
- Added a timeline of Fleet node events.
- Changed Fleet flow edges to make execution direction easier to follow.
- Fixed Fleet list status indicators to match the flow view.
- Added a CLI command to reset Codex usage.
- Fixed task start failures discarding the entered prompt.
- Fixed recent Codex conversation turns disappearing during history loading.
- Fixed Markdown file links opening incorrect destinations.
- Fixed selecting PWA search history after scrolling.
- Fixed App Surface screenshots to capture the active Android display.
- Fixed running indicators to stop spinning when reduced motion is enabled.
- Fixed empty-chat colors in light mode.

<details>
<summary>日本語のリリースノート</summary>

- Codex・Grok・Cursor・Qoderのアカウントを切り替えても、進行中の会話を引き継げるようになりました
- macOSでBrave・Edge・Arc・Vivaldi・Opera・Firefoxからアプリ内ブラウザーへログイン状態を取り込めるようになりました
- Browser設定でタブとIdentityをまとめて管理できるようになりました
- ブラウザーのタブを、指定した範囲でまとめて閉じられるようになりました
- アプリ内ブラウザーのタブから音声をミュートできるようになりました
- CLIから別のコンピューターのFleetを操作できるようになりました
- CLIから別のコンピューターのHooksを登録・操作できるようになりました
- CLIから別のコンピューターのAskを確認・回答できるようになりました
- CLIから親を持たない独立したタスクを明示的に作成できるようになりました
- タスクのメニューから子タスクをまとめて削除できるようになりました
- プロジェクトの表示名をデスクトップとリモート（PWA）で共有できるようになりました
- Hooksの設定をその場で編集できるようになりました
- Fleetノードのイベントをタイムラインで確認できるようになりました
- Fleetのフロー図で処理の進む方向を確認しやすくしました
- Fleetの一覧でもフロー図と同じ実行状態を表示するようにしました
- Codexの使用量リセットをCLIから実行できるようになりました
- タスクを開始できなかった場合に、入力した指示が失われる問題を修正しました
- Codexの会話履歴の読み込み時に、最新のやり取りが消えることがある問題を修正しました
- チャット内のMarkdownファイルリンクが正しいファイルを開くよう修正しました
- リモート（PWA）でスクロール後に検索履歴を選択できない問題を修正しました
- AndroidのApp Surfaceで、現在表示中のディスプレイを撮影するよう修正しました
- 動きを減らす設定が有効なとき、実行中表示の回転を止めるようにしました
- ライトモードでチャットの空状態が見やすくなるよう色を修正しました

</details>

## v4.76.0 — 2026-09-11

**Type:** minor · **Platforms:** macOS, Linux

- Added creating child tasks from the child-tasks panel, either starting fresh or branching from the parent.
- Added a CLI command to change the model of a running task.
- Added quoting a preview or HTML surface location into the task instruction.
- Added editing of a Fleet node's agent, model, and reasoning effort from the node detail panel.
- Added answering a multi-question Ask with one free-form reply.
- Added a remote PWA text size setting.
- Changed project pinning so it is available from the project menus.
- Fixed the workspace picker overflowing the viewport on short windows.
- Fixed Fleet row controls so they sit on the right edge of the task list row.

<details>
<summary>日本語のリリースノート</summary>

- 子タスクパネルから、新規作成または親タスクからの分岐で子タスクを作成できるようになりました
- CLIから実行中タスクのモデルを変更できるようになりました
- プレビューやHTML画面の箇所をタスクの入力欄に引用できるようになりました
- Fleetノードのエージェント、モデル、推論レベルを詳細パネルから変更できるようになりました
- 複数の質問があるAskに、まとめて自由記述で返信できるようになりました
- リモート（PWA）の文字サイズを設定できるようになりました
- プロジェクトのピン留め操作をプロジェクトメニューにまとめました
- ウィンドウが低いときにワークスペース選択が画面外にはみ出す問題を修正しました
- Fleet行の操作ボタンをタスク行の右端に揃えるようにしました

</details>

## v4.75.0 — 2026-09-10

**Type:** minor · **Platforms:** macOS, Linux

- Added pinned answers for Cockpit agent tasks, with quick navigation on Desktop and the PWA.
- Added text search in Desktop chat and side panels.
- Added an overview of open browser tabs in Settings.
- Added per-tab browser audio muting.
- Added project-specific icons to project lists on Desktop and the PWA.
- Added CLI controls for changing project icons.
- Added per-recipient delivery status for Talk Room messages.
- Added sign-in actions for accounts requiring authentication on the Usage screen.
- Improved usage cards to make account usage easier to review.
- Improved shared agent settings organization and default-agent selection.
- Added a CLI setting for sending follow-ups as queued messages or steering the current turn.
- Fixed scrolling in the Skills settings screen.
- Improved app responsiveness during startup and shutdown on macOS.
- Improved responsiveness in long conversations.
- Fixed detection of Codex credit exhaustion as an account restriction.
- Fixed wrapping and overflow in the Autorun execution target selector.

<details>
<summary>日本語のリリースノート</summary>

- Cockpitエージェントの回答をピン留めし、デスクトップやPWAからすぐに戻れるようになりました
- デスクトップのチャットやサイドパネル内のテキストを検索できるようになりました
- 設定で開いているブラウザータブを一覧表示できるようになりました
- ブラウザータブごとに音声をミュートできるようになりました
- デスクトップとPWAのプロジェクト一覧にプロジェクト固有のアイコンを表示するようになりました
- CLIからプロジェクトのアイコンを変更できるようになりました
- Talk Roomのメッセージが各参加タスクに届いたか確認できるようになりました
- 使用量画面からログインが必要なアカウントにサインインできるようになりました
- 使用量カードの表示を見直し、利用状況を確認しやすくしました
- エージェント共通設定を整理し、既定のエージェントを選びやすくしました
- CLIから実行中の追加メッセージの送信方法を設定できるようになりました
- スキル設定画面でスクロールできない問題を修正しました
- macOSで起動時や終了時にアプリが応答しにくくなる問題を改善しました
- 長いチャットを開いているときの操作の遅延を改善しました
- Codexのクレジット残高不足をアカウントの利用制限として正しく認識するように修正しました
- 自動実行の実行先選択でラベルが折り返されてはみ出す問題を修正しました

</details>

## v4.74.0 — 2026-09-09

**Type:** minor · **Platforms:** macOS, Linux

- Added search by name or task ID when choosing an Autorun target task.
- Added rings showing the remaining allowance for each quota in the usage overview.
- Added countdowns to quota resets in the usage overview.
- Improved visual-mode queued messages to start separate turns after the previous response completes.
- Fixed cached model information display when switching agents.
- Improved model information placement on the PWA task creation screen.

<details>
<summary>日本語のリリースノート</summary>

- 自動実行の実行先タスクを名前やタスクIDで検索できるようになりました
- 使用量一覧で各利用枠の残量をリング表示で確認できるようになりました
- 使用量一覧に利用枠のリセットまでの残り時間を表示するようになりました
- ビジュアルモードのキューメッセージを、直前の応答完了後に独立したターンとして送信するように改善しました
- エージェントを切り替えたとき、取得済みのモデル情報を正しく表示するように修正しました
- PWAのタスク作成画面でモデル情報の表示位置を整理しました

</details>

## v4.73.0 — 2026-09-08

**Type:** minor · **Platforms:** macOS, Linux

- Added persistent task search queries in the PWA so searches can continue after reopening the screen.
- Added recent task searches in the PWA.
- Improved the PWA to show each question from the top when switching between questions.
- Added all reasoning effort choices for Codex models missing from a custom model catalog.
- Added visibility into custom model catalog usage in the Codex model list.
- Improved screen loading by reusing previously retrieved model lists.
- Improved mode selection and the layout of options on the new task screen.
- Fixed ordinary conversations and errors from other agents being incorrectly treated as account usage limits.
- Fixed exhausted usage allowances disappearing from the usage display.
- Fixed usage details extending beyond the screen on smartphones.

<details>
<summary>日本語のリリースノート</summary>

- PWAでタスクの検索条件を保存し、画面を開き直しても検索を続けられるようになりました
- PWAで最近の検索履歴からタスクを検索できるようになりました
- PWAで質問を切り替えたとき、質問の先頭から表示するように改善しました
- カスタムモデル一覧にないCodexモデルでも、推論レベルの全候補を選べるようになりました
- Codexのモデル一覧で、カスタムモデル一覧の使用状況を確認できるようになりました
- 取得済みのモデル一覧を再利用し、画面を開くたびの読み込み待ちを減らしました
- タスク作成画面のモード選択と設定項目の配置を整理しました
- 通常の会話や別のエージェントのエラーを、アカウントの利用上限として誤判定する問題を修正しました
- 利用枠を使い切った状態が使用量表示から消える問題を修正しました
- スマートフォンで使用量の詳細表示が画面からはみ出す問題を修正しました

</details>

## v4.72.0 — 2026-09-07

**Type:** minor · **Platforms:** macOS, Linux

- Added mobile PWA controls to check, download, and install host updates, with confirmation before restarting the host.
- Added /compact conversation context compaction for Antigravity, Cursor, and Qoder.
- Added model list sources, retrieval status, and a reload action.
- Added guidance for agent CLI updates needed for new models, with CLI updates available from Desktop.
- Improved Autorun validation to check that the selected model and reasoning effort are available before saving.
- Fixed viewport height and composer positioning after pairing or reconnecting in the PWA.
- Improved selected-text capture on macOS by waiting for held hotkey modifiers to be released before copying.

<details>
<summary>日本語のリリースノート</summary>

- スマートフォンのPWAから、接続先のCockpitの更新確認・ダウンロード・再起動を伴うインストールができるようになりました
- Antigravity、Cursor、Qoderで、/compactによる会話コンテキストの圧縮に対応しました
- モデル一覧の取得元や取得状況を確認し、一覧を再読み込みできるようになりました
- 新しいモデルの利用に必要なエージェントCLIの更新を案内し、デスクトップから更新できるようになりました
- 自動実行の保存時に、選択したモデルと推論レベルが利用可能かを確認するようになりました
- PWAのペアリングや再接続後に、画面の高さや入力欄の位置が崩れる問題を修正しました
- macOSのホットキーで選択テキストを取得する際、修飾キーを離してからコピーするように改善しました

</details>

## v4.71.0 — 2026-09-05

**Type:** minor · **Platforms:** macOS, Linux

- Improved Cockpit Agent so new tasks and autoruns use the models and reasoning levels supported by the connected provider.
- Improved Codex so the latest models available to the selected account can be chosen in New Task, task settings, and autoruns.
- Improved cockpit task create and task run so they reconcile an already-created task after a lost response and avoid creating duplicates.

<details>
<summary>日本語のリリースノート</summary>

- Cockpit Agentで、接続中のプロバイダーが対応するモデルと推論レベルを新規タスクや自動実行へ正しく反映するように改善
- Codexで、選択中のアカウントが利用できる最新のモデルを新規タスク、タスク設定、自動実行から選べるように改善
- cockpit task createとtask runで応答が失われても作成済みタスクを照合し、重複作成を防ぐように改善

</details>

## v4.70.0 — 2026-09-05

**Type:** minor · **Platforms:** macOS, Linux

- Improved project deletion so you can delete all tasks in a project, including running tasks, after confirming the impact.
- Added links to each agent's provider status page when a service outage is detected.
- Improved the in-app Browser so covering overlays show a page snapshot instead of a blank white surface.
- Fixed Antigravity Visual so High reasoning effort is kept after a turn completes instead of snapping back to Low.
- Improved Cockpit Ask so JSON summaries with choices are converted into structured Asks instead of showing raw JSON.
- Fixed Codex usage and rate-limit retrieval for Codex CLI 0.153.

<details>
<summary>日本語のリリースノート</summary>

- プロジェクトの「タスクをすべて削除」で、完了済みだけでなく実行中のタスクも含めて削除できるように改善
- プロバイダーのサービス障害時に、各エージェントの稼働状況ページへ直接確認できるリンクを追加
- ダイアログなどのオーバーレイ表示中もアプリ内ブラウザを空白にせず、ページのスナップショットを表示するように改善
- Antigravity Visualの推論レベルがターン完了後にHighからLowへ戻らないように修正
- cockpit askにJSONの質問文を渡したとき、選択肢つきのAskとして表示するように改善
- Codex CLI 0.153でも利用状況とレート制限を取得できるように修正

</details>

## v4.69.0 — 2026-09-04

**Type:** minor · **Platforms:** macOS, Linux

- Improved Antigravity by isolating authentication and quota state per Cockpit profile and adding accounts logout with a safe target preview.
- Improved Antigravity turns to stay active while background commands are pending and track them through the final result.
- Improved Fleets so running nodes remain active during Auto account switches.
- Improved new-task composition by preserving drafts when navigating between screens.
- Added per-attempt Fleet command-gate logs with failed files and complete output available through the CLI and panel.
- Improved full-page browser screenshots for tall pages and pages with inner scrolling containers.
- Added the OpenCode Zen provider and its dedicated API key setting to Cockpit Agent.
- Added clear expired-account states and validation of every Fleet node account before a Run starts.
- Added browser uploads through file choosers created after a click and support for pasting image-only clipboards.
- Fixed false usage-limit detection during Claude Auto account switches and added task re-evaluation after quota recovery.
- Improved task creation acknowledgments when starting tasks through the CLI.
- Improved onboarding and landing-page guidance to clarify that each agent requires its own plan and sign-in.

<details>
<summary>日本語のリリースノート</summary>

- Antigravityの認証とクォータ状態をCockpitプロファイルごとに分離し、対象を確認して安全にログアウトできるaccounts logoutを追加
- Antigravityがバックグラウンドコマンドの完了を待っている間はターンを継続し、最終結果まで追跡できるように改善
- Autoアカウント切り替え中もFleetノードの実行を維持するように改善
- 画面を移動しても新規タスク作成中の下書きを保持するように改善
- Fleetのコマンドゲート出力を試行ごとに保存し、失敗ファイルと完全なログをCLIおよびパネルから確認できるように改善
- 長いページや内部スクロール領域を含むページのフルページブラウザスクリーンショットを正しく撮影できるように改善
- Cockpit AgentにOpenCode Zenプロバイダーと専用APIキー設定を追加
- 期限切れのエージェントアカウントを明示し、Fleet開始前に各ノードのアカウント状態を検証するように改善
- ブラウザアップロードでクリック後に表示されるファイル選択に対応し、画像のみのクリップボード貼り付けを追加
- ClaudeのAutoアカウント切り替え時に誤った利用上限判定を防ぎ、利用枠の回復後にタスクを再評価するように改善
- CLIからタスクを開始した際の作成確認をより確実に受け取れるように改善
- オンボーディングとランディングページで、各エージェントの利用に別途プランとサインインが必要なことを明確化

</details>

## v4.68.0 — 2026-09-03

**Type:** minor · **Platforms:** macOS, Linux

- Improved Antigravity image attachments by staging them safely inside the workspace so they work in Supervised mode.
- Improved Auto account selection to prioritize the longest usage window and make better use of long-term quota that expires sooner.
- Added Claude Fable 5.1 to the built-in Claude Visual model options.

<details>
<summary>日本語のリリースノート</summary>

- Antigravityで画像添付をワークスペース内に安全に準備し、Supervisedモードでも画像を読み込めるように改善
- Autoアカウント選択で最長の利用枠を基準にし、期限の近い長期クォータをより有効に使えるように改善
- Claude Visualの組み込みモデル候補にClaude Fable 5.1を追加

</details>

## v4.67.0 — 2026-09-02

**Type:** minor · **Platforms:** macOS, Linux

- Improved Ask windows with resizable layouts and adjustable text sizing.
- Improved startup performance by loading persisted browser tabs only when they are needed.
- Added a Reload Window menu action that preserves the selected task, draft text, and side panel.
- Changed Codex model choices to sort by capability for easier selection.
- Fixed browser actions failing to click controls on wide pages and large card links.
- Added navigation from the Command-K palette to app screens such as Settings and History.
- Changed Remote Access and PWA tab titles to show the connected machine name first.
- Added originating-task data and filtering to Fleet run hooks.
- Added cockpit browser evaluate for running JavaScript in a browser tab's main frame.
- Changed the special AGI Labo skill name to wings and now treats legacy names as regular skills.
- Fixed the app icon appearing as a black square with the macOS dark icon style.

<details>
<summary>日本語のリリースノート</summary>

- Askウィンドウをリサイズ可能にし、文字サイズを調整できるように改善
- 保存済みのブラウザタブを必要になるまで読み込まないようにし、起動時の負荷を軽減
- 表示中のタスクや入力途中の文章、サイドパネルを保ったままウィンドウを再読み込みできるメニューを追加
- Codexのモデル選択肢を性能順に並べ、目的に合うモデルを選びやすく改善
- 横に広いページや大きなカード型リンクをブラウザ操作で正しくクリックできない問題を修正
- ⌘Kの検索パレットから設定や履歴などのアプリ画面へ移動できるように改善
- Remote AccessとPWAのタブ名に接続先のマシン名を先頭表示し、複数接続を識別しやすく改善
- Fleet実行フックで起点のタスクを参照し、そのタスクから開始した実行だけを絞り込めるように改善
- cockpit browser evaluateでブラウザのメインフレーム上のJavaScriptを実行できるように対応
- AGI Laboの特別なスキル名をwingsに統一し、旧名称を通常のスキルとして扱うように修正
- macOSのダークアイコン設定でアプリアイコンが黒い四角として表示される問題を修正

</details>

## v4.66.0 — 2026-09-01

**Type:** minor · **Platforms:** macOS, Linux

- Added an option to prevent idle sleep while Remote Access is running.
- Fixed hidden browser tabs on macOS covering other apps or appearing as black windows.
- Fixed the app becoming unresponsive when Git diff requests surge on Windows.
- Fixed extra windows opening when AGI Cockpit is launched while already running.
- Improved Cursor Visual context usage and limit display when the runtime does not report token usage.

<details>
<summary>日本語のリリースノート</summary>

- リモートアクセス中のアイドルスリープを防ぐオプションを追加
- macOSで非表示のブラウザタブが他のアプリを覆ったり黒いウィンドウとして表示されたりする問題を修正
- WindowsでGit差分取得が集中したときにアプリが応答しなくなる問題を修正
- 既存のAGI Cockpitを再度起動したときに不要なウィンドウが増える問題を修正
- Cursor Visualがトークン使用量を返さない場合もコンテキスト使用量と上限を適切に表示するように改善

</details>

## v4.65.0 — 2026-08-31

**Type:** minor · **Platforms:** macOS, Linux

- Added Discord Ask relay so users can receive and answer Asks from Discord.
- Added Slack Ask relay so users can receive and answer Asks from Slack.
- Added a dedicated Ask notifications settings screen for managing Discord and Slack connections and channels.
- Improved cockpit ask so AskUserQuestion JSON renders as a structured Ask with questions and choices.
- Added local file attachments to answers sent with cockpit ask answer.
- Fixed PWA task deep links so they open correctly at startup and after reconnecting.
- Added detection for Visual Runtime sessions that repeat the same error and an option to resume in a fresh session.
- Fixed /goal in Codex Visual so it starts an actual turn instead of only saving the objective.
- Fixed Antigravity Visual scheduled continuations so they sync back to the original turn after a restart.
- Fixed task status notifications so clicking one brings the target task to the foreground.
- Improved task cleanup so descendant processes detached from their parent are reclaimed after the task stops.
- Improved Visual Runtime history restoration to report omitted conversation turns accurately and explain omitted output in the PWA.

<details>
<summary>日本語のリリースノート</summary>

- AskをDiscordへ転送し、Discordから回答できるように対応
- AskをSlackへ転送し、Slackから回答できるように対応
- 設定にAsk通知専用画面を追加し、DiscordとSlackの接続先やチャンネルを管理できるように対応
- cockpit askへAskUserQuestionのJSONを渡したとき、質問と選択肢を構造化されたAskとして表示するように改善
- cockpit ask answerから回答へローカルファイルを添付できるように対応
- PWAのタスクへのディープリンクを起動時や再接続後も正しく開けるように修正
- Visual Runtimeの同じエラーが繰り返されるセッションを検出し、新しいセッションで再開できるように対応
- Codex Visualで/goalを送信したとき、目標を保存するだけでなく実際のターンを開始するように修正
- Antigravity Visualのスケジュールされた継続処理を再起動後も元のターンへ同期するように修正
- タスク完了などの通知をクリックしたとき、対象タスクを前面で開くように修正
- タスク停止後に親プロセスから切り離された子孫プロセスも回収するように改善
- Visual Runtimeの履歴復元表示を会話ターン単位で正確に表示し、PWAでも省略された出力を案内するように改善

</details>

## v4.64.0 — 2026-08-30

**Type:** minor · **Platforms:** macOS, Linux

- Added Cockpit Hooks for automatically running commands from task, Ask, Autorun, Fleet, app, and hotkey events.
- Added controls in Settings to enable or disable Cockpit Hooks, inspect recent runs, and delete hooks.
- Improved Fleet runs with a progress bar and gate details that show exit codes and approval results.
- Improved Fleet definition load errors with the cause, target path, Open file action, and Reload action.
- Fixed delayed Visual Runtime errors and composer content so they remain attached to the originating task after switching tasks.
- Fixed empty sessions so they show models for the correct agent and late model-list responses do not revert the current selection.
- Improved PWA Autorun creation and editing so failures keep the dialog open and show the reason and relevant guidance.
- Fixed PWA Ask image panning so it does not switch Remote tabs unintentionally.
- Improved Cockpit CLI errors so they follow the app's selected language.
- Fixed Cockpit CLI internal communication in projects that use type: module.

<details>
<summary>日本語のリリースノート</summary>

- Cockpit Hooksでタスク、Ask、自動実行、Fleet、アプリ、ホットキーのイベントからコマンドを実行できるように対応
- 設定画面からCockpit Hooksの有効化、無効化、実行履歴の確認、削除を行えるように対応
- Fleetの実行状況を進捗バーで確認し、ゲートの終了コードや承認結果を詳細画面で確認できるように改善
- Fleet定義の読み込みエラーに原因、対象パス、ファイルを開く操作、再読み込み操作を表示するように改善
- 別のタスクへ切り替えた後に届いたVisual Runtimeのエラーや入力内容が、元のタスクへ正しく保持されるように修正
- 空のセッションでも各エージェントに対応するモデル一覧を表示し、遅れて届いた一覧で選択中のモデルが戻らないように修正
- PWAで自動実行の作成・更新が失敗したとき、ダイアログを閉じずに理由と必要な案内を表示するように改善
- PWAのAsk画像を横に動かしたときにRemoteタブが意図せず切り替わる問題を修正
- アプリの表示言語に合わせてCockpit CLIのエラーメッセージを表示するように改善
- type: moduleを使用するプロジェクトでもCockpit CLIの内部通信を正しく起動できるように修正

</details>

## v4.63.0 — 2026-08-29

**Type:** minor · **Platforms:** macOS, Linux

- Fixed account selection so the account chosen when creating a task is used consistently in the display, saved state, and runtime.
- Improved Auto account selection so it detects exhausted Claude usage credits and switches to another account.
- Fixed task shutdown so descendant processes are cleaned up reliably instead of leaving background work running.
- Fixed Fleet groups so they continue to show the correct running state while gate nodes are being evaluated.
- Improved Fleet gate timeout reports so running, failed, and slow tests can be identified.

<details>
<summary>日本語のリリースノート</summary>

- タスク作成時に選んだアカウントが表示・保存・実行で一貫して使用されるように修正
- AutoアカウントがClaudeの利用クレジット枯渇を検出し、別のアカウントへ切り替えるように改善
- タスク停止時に子孫プロセスを確実に回収し、バックグラウンド処理が残る問題を修正
- Fleetゲートの評価中もグループの実行状態を正しく表示するように修正
- Fleetゲートのタイムアウト時に実行中・失敗・低速なテストを確認できるように改善

</details>

## v4.62.0 — 2026-08-28

**Type:** minor · **Platforms:** macOS, Linux

- Fixed Antigravity Visual so conversations recover and turns continue after tool errors.
- Improved Antigravity Visual so turns finish after starting background commands and show the process state.
- Added a Command/Ctrl+K task palette for searching and navigating across projects by task name or instruction text.
- Fixed the in-app browser covering settings and dialogs when they are open.
- Fixed unintended reloads caused by reload shortcuts in the production app.
- Fixed app crashes caused by task-status monitoring scanning large temporary directories.
- Fixed the file-preview toolbar so it no longer covers document content and remains usable in narrow side panels.
- Improved Cockpit CLI so it automatically switches to file IPC in restricted environments and diagnoses the active connection path.
- Improved Codex Visual so /goal commands are retained as user messages in conversation history.
- Improved PWA task creation so it recovers when the desktop screen is unresponsive and avoids duplicate tasks on retry.
- Improved desktop and PWA task lists so they can collapse to the initial count after using Show more once.
- Fixed unnecessary authentication, device, and version checks being repeated when switching languages.
- Fixed AGI Cockpit itself being terminated when stopping tasks or ending Fleet gates.
- Improved Cockpit Ask so users can navigate to the task that raised a question.
- Improved Cockpit Ask so files can be attached to answers by drag and drop.
- Improved the in-app browser to explain when no passkey matches Touch ID and show alternative sign-in methods.
- Added a setting to choose whether Follow-ups wait in the queue or steer the current response.
- Improved queued messages so they can be edited before sending.
- Added an option for new-task Autoruns to complete the task they created after the run finishes.

<details>
<summary>日本語のリリースノート</summary>

- Antigravity Visualでツールエラー後も会話を復旧してターンを継続できるように修正
- Antigravity Visualでバックグラウンドコマンド開始後にターンを完了し、プロセスの状態を表示するように改善
- Command/Ctrl+Kでプロジェクトを横断してタスク名や指示文から検索・移動できるタスクパレットを追加
- 設定やダイアログを開いたときにアプリ内ブラウザーが画面を覆う問題を修正
- 本番アプリで再読み込みショートカットによる意図しないリロードを防止
- タスク状態の監視が大きな一時ディレクトリを走査してアプリがクラッシュする問題を修正
- ファイルプレビューのツールバーが文書本文を覆わず、狭いサイドパネルでも操作できるように修正
- 制限された実行環境でもCockpit CLIがファイルIPCへ自動切り替えし、接続経路を診断できるように改善
- Codex Visualで設定した /goal を会話履歴にユーザーメッセージとして残すように改善
- デスクトップ画面が応答しない場合でもPWAからのタスク作成を復旧し、再試行時の重複作成を防止
- デスクトップとPWAのタスク一覧を「もっと見る」の途中から初期件数へ折りたためるように改善
- 言語切り替え時に不要な認証・端末・バージョン確認が再実行される問題を修正
- タスク停止やFleetゲート終了時にAGI Cockpit自身のプロセスが終了する問題を修正
- Cockpit Askから質問元のタスクへ移動できるように改善
- Cockpit Askへファイルをドラッグ＆ドロップして回答に添付できるように改善
- アプリ内ブラウザーでTouch IDに一致するパスキーがない場合に理由と代替手段を表示するように改善
- 回答中のFollow-upをキュー待機または現在の回答への割り込みから選べる設定を追加
- 送信待ちのキューメッセージを編集できるように改善
- 新規タスクを作る自動実行で、実行終了後に作成したタスクを自動的に完了できるオプションを追加

</details>

## v4.61.0 — 2026-08-27

**Type:** minor · **Platforms:** macOS, Linux

- Added passkey authentication with Touch ID on macOS and Windows Hello in the in-app browser, with clear reasons and alternatives when unavailable.
- Added support in cockpit browser for elements inside Shadow DOM and locators based on accessible names and roles.
- Added project-menu actions to complete all incomplete tasks and delete all completed tasks in a project.
- Improved new-task project selection with current task-list priority and search.
- Improved the new-task screen so it can be used without waiting for agent CLI verification to finish.
- Improved the PWA so the next message can be queued while a task is running.
- Fixed /compact in the PWA so it compacts the conversation context.
- Added the ability to rename Fleet Run titles from the UI and CLI.
- Improved Fleet groups by showing progress for each node.
- Improved Fleet Run recovery after a pull request is merged manually.
- Improved Fleet notifications by suppressing per-node alerts and notifying once when the Run ends.
- Improved Fleet command gates by automatically retrying temporary failures.
- Improved parallel tool-call groups by showing the number of failed calls when only some calls fail.
- Improved updater diagnostics by saving logs and detecting and retrying an unresponsive installation.
- Fixed Autorun management failures caused by a session-refresh race even while signed in.
- Improved Auto account recovery by detecting exhausted Codex workspace credits.
- Fixed Antigravity usage and account details so they come from matching credentials and current observations.
- Fixed context usage reporting for Cursor Visual.
- Fixed unbounded memory growth during high-volume streaming output from Qoder, Cursor, and other ACP agents.

<details>
<summary>日本語のリリースノート</summary>

- アプリ内ブラウザーのパスキー認証でmacOSのTouch IDとWindows Helloに対応し、利用できない場合は理由と代替手段を表示
- cockpit browserでShadow DOM内の要素とアクセシブルな名前・roleによる要素指定に対応
- プロジェクトメニューから未完了タスクの一括完了と完了済みタスクの一括削除に対応
- 新規タスクのプロジェクト選択を現在のタスクリスト優先・検索対応に改善
- 新規タスク作成画面をエージェントCLIの確認完了を待たずに操作できるように改善
- PWAで実行中のタスクへ次のメッセージをキュー送信できるように改善
- PWAから /compact で会話コンテキストを圧縮できるように修正
- Fleet RunのタイトルをUIとCLIから変更できるように改善
- Fleetグループに各ノードの進捗を表示するように改善
- 手動でPRをマージした後にFleet Runを復旧できるように改善
- Fleetのノードごとの通知を抑え、Run終了時に一度だけ通知するように改善
- Fleetのコマンドゲートが一時的な失敗を自動再試行するように改善
- 並列ツール実行の一部が失敗した場合に失敗件数を表示するように改善
- アップデーターの診断ログを保存し、インストールが応答しない場合を検知して再試行するように改善
- ログイン済みでもセッション更新の競合で自動実行の管理が失敗する問題を修正
- Codexのワークスペースクレジット枯渇を検出し、Autoアカウントで復旧できるように改善
- Antigravityの利用枠とアカウント情報を正しい認証情報と最新の観測結果から表示するように修正
- Cursor Visualのコンテキスト使用量を正しく表示するように修正
- QoderやCursorなどの大量ストリーミング出力でメモリ使用量が増え続ける問題を修正

</details>

## v4.60.0 — 2026-08-26

**Type:** minor · **Platforms:** macOS, Linux

- Changed supported agents to use a unified /goal entry point and goal-status display across desktop and PWA.
- Added paste support and input support for contenteditable editors in the in-app browser.
- Improved recovery for unresponsive in-app browser tabs by recreating them with the same session and URL.
- Improved the cockpit CLI so every command consistently accepts the --json flag.
- Improved long-running visual tasks by rotating older conversation history and making it accessible from desktop, PWA, and CLI.
- Improved message handling during Claude context compaction so queued messages are neither duplicated nor lost.
- Improved save and load efficiency for large task collections while preserving changes made during loading.
- Improved app stability by bounding memory use for growing history and usage logs during long-running sessions.
- Improved diagnostics by saving a report when the app terminates because of an out-of-memory or similar fatal error.
- Fixed a crash in the PWA new-task screen on HTTP connections and older WebKit versions.
- Fixed hidden in-app browser input so it no longer shows a black window or switches macOS Spaces.
- Improved task and Talk Room CLI connection recovery and made unreachable-instance failures explicit.

<details>
<summary>日本語のリリースノート</summary>

- 対応エージェントの /goal 導線とゴール状態表示をデスクトップ・PWAで統合
- アプリ内ブラウザーで貼り付けとcontenteditable形式のエディターへの入力に対応
- 応答不能になったアプリ内ブラウザーのタブを同じセッション・URLのまま再作成できるように改善
- cockpit CLIのすべてのコマンドで --json フラグを一貫して受け付けるように改善
- 長時間のビジュアルタスクで過去の会話をローテーション保存し、デスクトップ・PWA・CLIから遡れるように改善
- Claudeのコンテキスト圧縮中に送ったメッセージを重複や欠落なく処理するように改善
- 大量のタスクを扱う際の保存と読み込みを軽量化し、操作中の変更を維持するように改善
- 長時間利用で増大する履歴や利用量ログのメモリ使用量を制限し、アプリの安定性を改善
- メモリ不足などによる強制終了時に原因調査用の診断レポートを保存するように改善
- HTTP接続や古いWebKitでもPWAの新規タスク画面がクラッシュしないように修正
- 非表示のアプリ内ブラウザーを操作しても黒いウィンドウやmacOSのSpace切り替えが発生しないように修正
- タスク・Talk Room用CLIの接続失敗を明確に検出し、接続復旧を安定化

</details>

## v4.59.0 — 2026-08-25

**Type:** minor · **Platforms:** macOS, Linux

- Fixed native terminal failures so they stay within the affected task and show the error reason without terminating the whole app.
- Improved History stability by reducing memory usage when loading large histories.
- Improved new-task creation so the new task is selected immediately and its terminal connects reliably.
- Improved validation and user confirmation when opening external links from the in-app browser.
- Improved chat attachment opening by limiting it to safe formats and managed locations.
- Improved isolated agent profiles so they can safely use developer credentials from the macOS Keychain.
- Fixed transient Antigravity tool errors so they stay within the affected action, and improved tool-result presentation.

<details>
<summary>日本語のリリースノート</summary>

- ターミナルのネイティブ障害を該当タスク内に隔離し、アプリ全体を終了させずエラー理由を表示するように改善
- 大量の履歴を読み込む際のメモリ使用量を抑え、履歴画面の安定性を改善
- 新しいタスクを作成するとすぐに選択し、ターミナルへ確実に接続するように改善
- アプリ内ブラウザーから外部リンクを開く際の検証と利用者確認を強化
- チャットの添付ファイルを安全な形式と保存場所に限定して開くように改善
- 分離したエージェントプロファイルからmacOSキーチェーンの開発者向け認証情報を安全に利用できるように改善
- Antigravityの一時的なツールエラーを該当操作に隔離し、ツール実行結果を分かりやすく表示するように改善

</details>

## v4.58.1 — 2026-08-24

**Type:** patch · **Platforms:** macOS, Linux

- Fixed task account selection so it switches correctly between Auto and a fixed account.
- Fixed automatic account switching and task resumption after a usage limit in Auto mode, with a clear reason when recovery is unavailable.
- Fixed ACP tasks remaining in the running state after answering a permission request that arrived after the turn ended.
- Fixed unlimited Qoder organization credits so they appear correctly and count toward available usage.
- Fixed Cursor Grok 4.6 models so they run with the selected reasoning effort.
- Improved Qoder BAD_REQUEST errors with diagnostic details and a terminal resume command.
- Added error details to text copied from chat messages.

<details>
<summary>日本語のリリースノート</summary>

- タスクのアカウント選択をAutoと固定アカウントの間で正しく切り替えられるように修正
- Auto選択中に利用上限に達した際のアカウント自動切り替えとタスク再開を安定化し、復旧できない場合は理由を表示するように修正
- ACPエージェントがターン終了後に権限確認を求めた際、応答後もタスクが実行中のままになる問題を修正
- Qoderの上限なし組織クレジットを利用枠に正しく表示・反映するように修正
- CursorのGrok 4.6モデルが選択した推論レベルで正しく実行されるように修正
- QoderのBAD_REQUEST発生時に診断情報とターミナルからの再開コマンドを表示するように改善
- チャットのコピーボタンでエラー詳細もコピーできるように改善

</details>

## v4.58.0 — 2026-08-23

**Type:** minor · **Platforms:** macOS, Linux

- Added multiple Antigravity accounts with automatic account selection and switching for tasks and Autoruns.
- Changed agents added later to a Talk Room to receive mention-only notifications and added per-participant notification indicators.
- Fixed Escape to stop only the task in the focused pane when multiple panes are open.
- Added retries for failed Fleet loop nodes while preserving completed work from the current iteration.
- Added completion indicators for tasks while the task list is frozen in place.
- Changed Cursor Models and Other Models to use separate usage windows for display and account selection.
- Added standard-input and file-input support to cockpit CLI task create, task send, ask, and talk say.

<details>
<summary>日本語のリリースノート</summary>

- Antigravityで複数アカウントを登録し、タスクや自動実行で自動選択・切り替えできるように
- Talk Roomに後から参加したエージェントの通知をメンションのみにし、参加者ごとの通知設定を表示するように
- 複数ペインを開いているとき、Escキーがフォーカス中のペインのタスクだけを停止するように修正
- Fleetのループ内で失敗したノードを、完了済みの成果を保持したまま再試行できるように
- 固定表示中のタスク一覧で、完了したタスクに完了状態を表示するように
- Cursor ModelsとOther Modelsの利用枠を分けて表示・判定するように
- cockpit CLIのtask create、task send、ask、talk sayで標準入力とファイル入力を利用できるように

</details>

## v4.57.1 — 2026-08-22

**Type:** patch · **Platforms:** macOS, Linux

- Changed Talk Room task calls to stop waiting and return a timeout reason when the task does not respond.
- Added the affected model and estimated reset time to Grok Visual usage-limit errors.
- Fixed Fleet failing to recover tasks interrupted by usage limits.
- Added preflight validation for Fleet prompts that reference output fields not guaranteed by the contract.
- Added detailed causes and recovery guidance for Grok Visual and Antigravity Visual startup and runtime failures.

<details>
<summary>日本語のリリースノート</summary>

- Talk Roomでタスクを呼び出す際、応答がない場合に待ち続けずタイムアウト理由を返すように
- Grok Visualの利用上限エラーで、対象モデルとリセット見込み時刻を表示するように
- Fleetが利用上限で中断したタスクを正しく復旧できない問題を修正
- Fleetのプロンプトで未保証の出力フィールドを参照した場合、実行前に検出するように
- Grok VisualとAntigravity Visualの起動・実行失敗時に、原因と対処方法を詳しく表示するように

</details>

## v4.57.0 — 2026-08-21

**Type:** minor · **Platforms:** macOS, Linux

- Added per-participant Talk Room wake modes for all messages, @mentions only, or no notifications.
- Added @mention wake-ups for Talk Room participants who have reduced notifications.
- Changed Fleet command gates to run serially across Runs in the same repository, preventing collisions over resources such as ports.
- Added the captured output tail to failed Fleet command-gate Run logs so the cause is visible.
- Added validated structured output to Fleet command gates and until.run as JSON environment variables and execution directories.
- Changed isolated Fleet nodes to create their worktrees in the repository specified by the node.
- Changed Fleet worktree failures to stop before starting a task in the source checkout.
- Fixed Grok Visual failing the initial prompt when a configured MCP server returns an authentication error.
- Fixed interrupted turns with no new answer redisplaying the previous answer or user input as a fresh completion report.
- Improved PWA task-list loading by prioritizing unfinished and attention-needed tasks and streaming older tasks in chunks.

<details>
<summary>日本語のリリースノート</summary>

- Talk Roomで、参加者ごとに全メッセージ・@メンションのみ・通知なしからタスクを起こす条件を選べるように
- Talk Roomで、通知を抑えた参加者も@メンションで起こせるように
- Fleetのコマンドゲートを同じリポジトリ間で直列化し、並列Runのポートなどの競合を防ぐように
- Fleetの失敗したコマンドゲートで、原因を確認できるよう出力末尾をRunログに記録するように
- Fleetのコマンドゲートとuntil.runで、検証済みの構造化出力をJSON環境変数や実行ディレクトリとして利用できるように
- Fleetのisolatedノードが、ノード自身で指定したリポジトリにworktreeを作成するように
- Fleetでworktreeを作成できない場合、元のcheckoutでタスクを開始せずエラーにするように
- Grok Visualで、設定済みMCPサーバーの認証エラーによって初回プロンプトが失敗する問題を修正
- 回答を生成する前に中断したターンで、直前の回答やユーザー入力が新しい完了報告として再表示される問題を修正
- PWAの初期同期で未完了・要確認タスクを優先し、過去のタスクを分割配信して一覧表示を高速化

</details>

## v4.56.0 — 2026-08-20

**Type:** minor · **Platforms:** macOS, Linux

- Added Talk Room support for resuming completed tasks and recalling participants who have left.
- Changed Talk Room messages to wake participants whose turns have ended and deliver the message content.
- Added Fleet --unset support for clearing saved runtime settings during retry and resume.
- Changed Auto accounts to detect plan-restriction responses and switch to another eligible account.
- Fixed Autorun skipping the next scheduled run while the previously created task was still unfinished.
- Fixed Antigravity Visual failing to send messages with agy 1.1.15 and later.
- Fixed an individual MCP tool failure ending the entire Grok Visual task.
- Fixed long-running Grok Visual tool updates causing conversation history to be lost.
- Fixed Grok Visual tool-only updates increasing the unread state.
- Fixed long visual conversations moving away from the position you were reading.

<details>
<summary>日本語のリリースノート</summary>

- Talk Roomで、完了したタスクを再開して退出済みの参加者を再び呼び出せるように
- Talk Roomの新しいメッセージが、ターンを終えた参加者を起こして内容を届けるように
- Fleetのretryとresumeで、保存済みの実行設定を--unsetで解除できるように
- Autoアカウントがプラン制限の応答を検知し、利用可能な別アカウントへ切り替えるように
- 自動実行で、前回作成したタスクが未完了でも次回のスケジュールを実行するように
- Antigravity Visualで、agy 1.1.15以降にメッセージを送信できない問題を修正
- Grok Visualで、MCPツール単体の失敗によってタスク全体が終了する問題を修正
- Grok Visualで、長時間のツール更新によって会話履歴が失われる問題を修正
- Grok Visualで、ツール更新だけで未読状態が増える問題を修正
- 長いビジュアル会話で、読んでいる位置が勝手に上下へ移動する問題を修正

</details>

## v4.55.0 — 2026-08-19

**Type:** minor · **Platforms:** macOS, Linux

- Added Fleet {{needs.<id>.task_id}} so later nodes can continue the Cockpit task that ran an earlier node.

<details>
<summary>日本語のリリースノート</summary>

- Fleetで、前のノードが動かしたCockpitタスクのidを {{needs.<id>.task_id}} で参照できるように

</details>

## v4.54.0 — 2026-08-19

**Type:** minor · **Platforms:** macOS, Linux

- Added Antigravity Visual Mode back.
- Changed Antigravity Visual model and reasoning effort into separate selections.
- Added reasoning effort selection for Cursor visual tasks and Fleet nodes.
- Added reasoning effort selection for Qoder visual tasks and Fleet nodes.
- Changed new Claude and Antigravity tasks to default to Native UI without overwriting a saved Terminal preference.
- Fixed Codex spark models sending unsupported reasoning values so those tasks can start.
- Fixed usage fetching for named Cursor profiles.
- Added Cursor and Antigravity account emails to the usage panel.
- Added Qoder account emails to the usage panel.
- Changed task list and child-task entries to reveal 20 at a time with show more.
- Fixed unanswered task Asks disappearing by showing them again.
- Fixed Autorun skipping a scheduled occurrence when its timer fired early.
- Changed Fleet retry --grant-iterations so the Run iteration limit cannot be exceeded.

<details>
<summary>日本語のリリースノート</summary>

- AntigravityのVisual Modeを再び使えるように
- AntigravityのVisualタスクでモデルとreasoning effortを分けて選べるように
- CursorのVisualタスクとFleetノードでreasoning effortを選べるように
- QoderのVisualタスクとFleetノードでreasoning effortを選べるように
- ClaudeとAntigravityの新規タスクの既定UIをNativeにし、保存済みのTerminal設定は維持するように
- Codexのspark系モデルで、非対応のreasoning設定を送らずに起動できるように
- Cursorの名前付きプロファイルで使用量を取得できるように修正
- 使用量パネルにCursorとAntigravityのアカウントメールを表示するように
- 使用量パネルにQoderのアカウントメールを表示するように
- タスク一覧の「さらに表示」と子タスクを20件ずつ展開するように
- タスクのAskが途中で見えなくならないよう、未回答のAskを再表示するように
- 自動実行が予定より早くタイマー発火しても、その回の実行を飛ばさないように修正
- Fleetのretryで付与する反復回数がRunの上限を超えないように制限

</details>

## v4.53.0 — 2026-08-18

**Type:** minor · **Platforms:** macOS, Linux

- Added Run history to Fleet definition views so each Run can be opened immediately.
- Added back and forward navigation across Fleet definitions, Runs, and nodes viewed in the Fleet panel.
- Improved the Fleet layout so parallel groups and node cards are easier to compare.
- Added cockpit fleet wait for reconnectable waiting without missing Fleet attention events.
- Changed Fleet structured output to use cockpit fleet output for immediate validation, persistence, and separation from report text.
- Changed Fleet node output so it no longer counts as unread user messages.
- Improved in-app browser reliability for dialog actions and input sent to background tabs.
- Improved agent availability stability while the PWA task creation screen is loading.
- Fixed empty task lists flashing before the PWA finishes its initial sync.
- Changed context usage to update immediately after a successful /compact.
- Fixed Japanese punctuation and brackets after chat URLs being included in the link.
- Added a combined all-agent account view to cockpit accounts.

<details>
<summary>日本語のリリースノート</summary>

- Fleet定義画面に実行履歴を表示し、各Runの詳細をすぐ確認できるように
- Fleetパネルで閲覧した定義・Run・ノードを戻る／進む操作で移動できるように
- Fleetの並列グループとノードカードを見比べやすい配置に改善
- cockpit fleet waitで、切断後もイベントを取りこぼさずにFleetの要対応状態を待機できるように
- Fleetの構造化出力をcockpit fleet outputで即時検証・保存し、レポート本文と分離するように
- Fleetノードの出力をユーザーからの未読メッセージとして数えないように
- アプリ内ブラウザーでダイアログ操作やバックグラウンドタブへの入力をより確実に処理するように修正
- PWAのタスク作成画面で利用可能なエージェント情報を保持し、読み込み中の表示を安定させるように
- PWAの初回同期前に空のタスク一覧が一瞬表示される問題を修正
- /compact成功後にコンテキスト使用量をすぐ更新するように
- チャット内のURLに続く日本語の句読点や括弧がリンクに含まれる問題を修正
- cockpit accountsで全エージェントのアカウントをまとめて確認できるように

</details>

## v4.52.0 — 2026-08-17

**Type:** minor · **Platforms:** macOS, Linux

- Added node IDs, settings, and gate or loop conditions to Fleet definition flows.
- Improved active Fleet flows with a compact view focused on run progress.
- Added automatic recovery from transient Fleet node runtime errors, including across app restarts.
- Changed Fleet loop retries to preserve cumulative iteration counts and require an explicit grant after the limit is reached.
- Fixed clicks and other input not being reliably dispatched to background in-app browser tabs.
- Fixed Codex approval cards appearing before newer output or locally sent messages.
- Fixed completed reports appearing twice in Codex visual conversations.

<details>
<summary>日本語のリリースノート</summary>

- Fleet定義のフローに、ノードID・設定値・Gateやループの条件を表示するように
- Fleet実行中のフローを、進行状況に集中できるコンパクトな表示に改善
- Fleetノードの一時的な実行エラーを自動再試行し、アプリ再起動後も復旧を継続するように
- Fleetのループ再試行で累積回数を保持し、上限到達後は追加回数を明示して再開できるように
- バックグラウンドのアプリ内ブラウザータブへクリックや入力を確実に送れるように修正
- Codexの承認カードが最新の出力や送信済みメッセージより前に表示される問題を修正
- Codexのビジュアル会話で完了レポートが重複表示される問題を修正

</details>

## v4.51.0 — 2026-08-15

**Type:** minor · **Platforms:** macOS, Linux

- Improved the task view to show the account selected by Auto.
- Fixed Claude terminal input and scrolling becoming unresponsive on Windows.
- Fixed Claude terminal image attachments being delivered as metadata only on Windows.
- Fixed agents being unable to access attachments with Japanese names on Windows.
- Fixed Cockpit hooks for Antigravity tasks failing during PowerShell expansion on Windows.
- Fixed usage not appearing for authenticated Antigravity accounts on Windows.
- Fixed cockpit task send from Git Bash so Japanese and multiline instructions are delivered correctly on Windows.
- Fixed Fleet command gates to use the login-shell PATH regardless of how the app was launched.
- Fixed the in-app browser remaining visible on another screen after Mission Control or Spaces changes on macOS.
- Added one catch-up execution for an Autorun missed while the app was stopped, when it is within 24 hours.
- Added Autorun outcome, last-task, and skip or failure details across Desktop, PWA, and CLI.
- Added Desktop notifications for missed or failed Autoruns that need attention.
- Changed Autorun to remain active after all macOS windows close and re-arm upcoming runs after wake from sleep.
- Fixed task-list, Overview, and right-side-panel horizontal alignment when their widths change.
- Fixed restored messages in resumed native-UI conversations completing out of order.
- Improved Fleet rows so run state, unread results, and actions are available in one line.
- Added a confirmed action to delete a finished Fleet Run together with all of its related tasks.
- Added titles for Fleet Runs so their purpose is easier to identify in task lists, details, and search.
- Improved Fleet flow presentation by distinguishing agents, gates, and loops by shape and state.
- Improved state saving to reduce load when many tasks update and recover safely from write failures.
- Added registration and selection of custom system prompts for Claude, Codex, Qoder, and Cockpit Agent.
- Added Autorun delivery to an existing task as an alternative to creating a new task.
- Added JSON Schema validation for Fleet node results and structured output references in downstream nodes, gates, and loops.
- Added final-adjudication routing when a bounded Fleet loop reaches its iteration limit.
- Added continued agent sessions and per-iteration follow-up prompts for Fleet loops.
- Added Fleet message nodes that send a prompt to an existing Cockpit task and use its next result downstream.

<details>
<summary>日本語のリリースノート</summary>

- Autoで選ばれたアカウント名をタスク画面に表示するように
- WindowsのClaudeターミナルで、入力やスクロールが操作不能になる問題を修正
- WindowsのClaudeターミナルで、画像添付がメタデータだけとして渡される問題を修正
- Windowsで、日本語名を含む添付ファイルをエージェントが参照できない問題を修正
- WindowsのAntigravityタスクで、CockpitフックがPowerShell展開エラーになる問題を修正
- Windowsで、認証済みAntigravityの使用量が表示されない問題を修正
- WindowsのGit Bashからcockpit task sendで日本語や複数行の指示を正しく送れるように
- FleetのコマンドGateで、アプリ起動環境にかかわらずログインシェルのPATHを利用するように修正
- macOSのMission ControlやSpaces切替後も、アプリ内ブラウザーが他の画面へ残らないように修正
- 自動実行で、アプリ停止中に逃した実行を24時間以内なら1回だけ補完するように
- 自動実行の前回結果・前回タスク・未実行や失敗の理由をDesktop、PWA、CLIで確認できるように
- 自動実行で対応が必要な未実行や失敗をDesktop通知で知らせるように
- 自動実行を、macOSで全ウィンドウを閉じた後も動作させ、スリープ復帰時に次回実行を再設定するように
- タスク一覧・オーバービュー・右サイドパネルの横レイアウトが、幅変更時にもずれないように修正
- ネイティブUIの再開済み会話で、復元メッセージの完了順序が前後しないように修正
- Fleetの一覧を簡潔化し、実行状態・未読結果・操作メニューを1行で確認できるように
- 完了したFleetのRunと関連タスクを、確認画面からまとめて削除できるように
- FleetのRunにタイトルを付け、タスク一覧・詳細・検索で目的を識別しやすく
- Fleetフローをコンパクトにし、エージェント・Gate・ループを形と状態で区別しやすく
- 多数のタスクが更新される環境で状態保存の負荷を抑え、書き込み失敗から安全に回復するように
- Claude、Codex、Qoder、Cockpit Agent向けのカスタムシステムプロンプトを登録・選択できるように
- 自動実行から、新規タスク作成に加えて既存タスクへ指示を送信できるように
- Fleetノードの結果をJSON Schemaで検証し、後続ノード・Gate・ループで構造化データとして利用できるように
- Fleetの回数制限付きループで、上限到達時に最終判定ノードへ処理を引き継げるように
- Fleetのループで同じエージェントセッションを継続し、反復ごとのフォローアップ指示を送れるように
- Fleetから既存のCockpitタスクへメッセージを送り、その次の結果を後続処理で利用できるように

</details>

## v4.50.0 — 2026-08-14

**Type:** minor · **Platforms:** macOS, Linux

- Added Cockpit CLI commands to inspect and change allowlisted AGI Cockpit settings.
- Added Cockpit CLI commands to create, sign in to, and remove agent account profiles.
- Added Cockpit CLI commands to configure and control Remote Access.
- Added Cockpit CLI commands to check, download, and install updates.
- Added Cockpit CLI commands to inspect and manage CLI and built-in skill setup.
- Added Cockpit CLI commands to open Settings, Usage, Remote Access, and Autorun screens directly.
- Added Fleet enabled and excluded states so runtime arguments can safely omit nodes.
- Improved usage-limit recovery so stopped tasks can switch to another account and resume instead of failing.
- Added Auto account selection for tasks, Fleets, and Autoruns based on the usage remaining across signed-in accounts.
- Added automatic failover so work continues on another account when the account selected by Auto reaches its usage limit.
- Added reasoning-effort selection for supported Grok visual models.
- Changed new Grok visual tasks to default to Grok 4.6 with xhigh reasoning effort.
- Added Cockpit CLI browser tab summaries with each tab's selection state and page preview.
- Added Cockpit CLI commands to close a selected browser tab or every other tab.
- Added select-box option selection to Cockpit CLI browser controls.
- Added scrolling a specified element into view to Cockpit CLI browser controls.
- Added JavaScript and HTML dialog handling to Cockpit CLI browser controls.
- Added double-click support to Cockpit CLI browser controls.
- Added detection and waiting for newly opened tabs to Cockpit CLI browser controls.
- Fixed Cockpit CLI browser clicks so selecting a child element correctly activates its clickable parent.
- Improved task search to match visible task names, project names, and task IDs of at least four characters.
- Improved the sidebar so task ordering stays stable while a task is hovered.
- Improved rich-text paste handling so text is inserted instead of creating unnecessary file attachments.
- Fixed unread notifications for visual-agent tasks in the PWA.
- Fixed file-type tooltips and Chrome session-import errors appearing in Japanese when the app is set to English.

<details>
<summary>日本語のリリースノート</summary>

- Cockpit CLIから、許可されたAGI Cockpitの設定を確認・変更できるように
- Cockpit CLIから、エージェントのアカウントプロファイルを作成・ログイン・削除できるように
- Cockpit CLIから、リモートアクセスを設定・操作できるように
- Cockpit CLIから、アップデートの確認・ダウンロード・インストールができるように
- Cockpit CLIから、CLIと組み込みスキルのセットアップを確認・管理できるように
- Cockpit CLIから、設定・使用状況・リモートアクセス・自動実行の各画面を直接開けるように
- Fleetで、実行時の引数に応じてノードを安全に除外できる enabled / excluded 機構を追加
- 利用上限で停止したタスクを失敗扱いにせず、別アカウントへ切り替えて再開できるように
- タスク・Fleet・自動実行で、利用状況に応じてログイン済みアカウントを自動選択するAutoを追加
- Autoで選択したアカウントが利用上限に達した際、別アカウントへ自動切り替えして処理を続行するように
- Grokビジュアルで、対応モデルの推論レベルを選べるように
- 新しいGrokビジュアルタスクの既定モデルをGrok 4.6、既定の推論レベルをxhighに更新
- Cockpit CLIから、ブラウザで開いている各タブの選択状態と内容の要約を確認できるように
- Cockpit CLIから、ブラウザの指定タブまたは指定タブ以外を閉じられるように
- Cockpit CLIのブラウザ操作で、セレクトボックスの項目を選択できるように
- Cockpit CLIのブラウザ操作で、指定した要素を画面内へスクロールできるように
- Cockpit CLIのブラウザ操作で、JavaScriptとHTMLのダイアログを処理できるように
- Cockpit CLIのブラウザ操作で、ダブルクリックできるように
- Cockpit CLIのブラウザ操作で、新しく開いたタブを検出して待機できるように
- Cockpit CLIのブラウザ操作で、子要素を指定した場合も操作可能な親要素を正しくクリックするように修正
- タスク検索を、表示中のタスク名・プロジェクト名・4文字以上のタスクIDへ正確に絞り込むように改善
- タスクにマウスを重ねている間、サイドバーの並び順が変わらないように改善
- 書式付きテキストを貼り付けた際、不要なファイル添付ではなくテキストとして入力するように改善
- PWAでビジュアルエージェントの未読通知が正しく更新されない問題を修正
- 英語表示で、ファイル種別のツールチップとChromeセッション取り込みエラーが日本語になる問題を修正

</details>

## v4.49.0 — 2026-08-11

**Type:** minor · **Platforms:** macOS, Linux

- Added a setting to choose Enter or Cmd/Ctrl+Enter as the chat send key.
- Added in-place rename for sidebar tasks from the row overflow menu.
- Improved the sidebar and child-task action menus so both surfaces share the same actions.
- Improved Fleet graphs to show unset models as the agent default instead of an unspecified warning.
- Improved Fleet loop containers to show a back edge that makes the whole loop body repeat.
- Improved Fleet loop bodies to show parallel ranks as parallel clusters, matching the top-level graph.
- Removed automatic child-to-parent report-back; use wait commands to collect child results.
- Fixed per-message attachment limits for long-running tasks and made the remaining count clearer.
- Fixed task action menus closing when unrelated panes scroll.
- Fixed sidebar task order so it stays stable while a row menu, rename, or delete confirmation is open.
- Fixed navigation from a Fleet Run back to its definition.
- Fixed terminal tasks sometimes recovering with a stale runtime state.
- Fixed header and window controls so they stay usable while the task list preview is open.
- Fixed Claude visual model options listing the same model more than once.
- Fixed Codex visual tasks so plugin-install confirmation prompts are handled correctly.
- Fixed Grok visual progress not updating when a tool turn arrived late.
- Improved child-task header navigation so header actions no longer collide with the body.

<details>
<summary>日本語のリリースノート</summary>

- チャット入力の送信キーを、Enter または Cmd/Ctrl+Enter から設定できるように
- サイドバーのタスク行を「…」メニューからその場で名前変更できるように
- サイドバーと子タスク一覧の操作メニューを統一し、どちらからも同じ操作ができるように
- Fleetのグラフで、モデル未指定のノードをエージェント既定モデルとして表示するように
- Fleetのループで、本体全体が繰り返されることが分かる戻りの矢印を表示するように
- Fleetのループ本体内で並列実行される行を、トップレベルと同様に並列クラスターとして表示するように
- 子タスクが親へ自動で報告する report-back を廃止し、待機コマンドで結果を取る方式に統一
- 長時間動いているタスクでも、1メッセージあたりの添付上限が正しく適用され、件数も分かりやすく表示されるように修正
- タスク操作メニューが、無関係なスクロールで閉じないように修正
- メニュー操作や名前変更中に、サイドバーのタスク並びが変わらないように修正
- Fleet Runから定義へ戻るときの遷移を修正
- ターミナルタスクのランタイム復旧が古いまま残ることがある問題を修正
- タスク一覧プレビュー中も、ヘッダー操作やウィンドウ操作ができるように修正
- Claudeビジュアルのモデル一覧で、同一モデルが重複表示されないように修正
- Codexビジュアルで、プラグイン導入の確認ダイアログを正しく扱えるように
- Grokビジュアルで、ツール実行が遅れて届いたときに進行状態が表示されない問題を修正
- 子タスクのヘッダー操作と本文の操作領域を分離し、誤操作を防ぐように改善

</details>

## v4.48.1 — 2026-08-09

**Type:** patch · **Platforms:** macOS, Linux

- Added model selection for Grok Build visual tasks created through the CLI or Fleet.
- Fixed Grok Build, Cursor, and Qoder task views showing usage for the default account instead of the selected account profile.
- Improved bounded Fleet loops to display as loop containers with their internal nodes, dependencies, and progress.
- Fixed Fleet completion conditions and command gates failing to evaluate real multi-line reports correctly.
- Fixed memory usage spiking when reopening Codex visual tasks with long histories.
- Fixed parts of a Codex visual task conversation sometimes being missing after reconnecting or restoring history.
- Fixed saved conversation history not being restored for Qoder visual tasks.
- Fixed new visual-task messages sometimes disappearing when they arrived while the PWA was loading history.
- Improved the Codex credit reset control to clearly appear disabled when reset is unavailable.
- Fixed Cursor and Qoder Native UI tool calls sometimes losing results or target files, or displaying internal data instead.
- Fixed Claude Native UI sometimes failing to identify the model behind Claude Code's Default option.
- Fixed saved tasks potentially being lost when task data could not be read at startup or an unexpected empty task list was received.

<details>
<summary>日本語のリリースノート</summary>

- Grok Buildのビジュアルタスクで、CLIやFleetから使用するモデルを指定できるように
- Grok Build、Cursor、Qoderのタスク画面で、選択したアカウントプロファイルの使用量が正しく表示されるように修正
- Fleetの回数制限付きループを、内部ノード・依存関係・進行状況が分かるループコンテナとして表示するように改善
- Fleetの終了条件とコマンドゲートが、実際の複数行レポートを正しく評価できない問題を修正
- 長い履歴を持つCodexビジュアルタスクの再表示時に、メモリ使用量が急増する問題を修正
- Codexビジュアルタスクの再接続や履歴復元で、会話の一部が欠けることがある問題を修正
- Qoderのビジュアルタスクで、保存済みの会話履歴が復元されない問題を修正
- PWAでビジュアルタスクの履歴を読み込んでいる間に届いた新しいメッセージが消えることがある問題を修正
- Codexのクレジットリセットが利用できないとき、ボタンが無効であることを分かりやすく表示するように改善
- CursorとQoderのネイティブUIで、ツール呼び出しの結果や対象ファイルが欠けたり、内部データとして表示されたりする問題を修正
- ClaudeのネイティブUIで、Claude Codeの既定モデルを正しく特定できないことがある問題を修正
- 起動時にタスクデータを読み込めない場合や、空のタスク一覧が誤って送られた場合に、保存済みタスクが失われることがある問題を修正

</details>

## v4.47.0 — 2026-08-08

**Type:** minor · **Platforms:** macOS, Linux

- Added multiple account profiles for Grok Build, Cursor, and Qoder, with per-task, Autorun, and Fleet selection and switching.
- Added bounded Fleet loops that repeat work until a completion condition is met.
- Fixed Fleet nodes being marked complete before the user answered a request from the agent.
- Improved Fleet validation to catch invalid model, reasoning-effort, and service-tier selections before a run starts.
- Fixed Fleet tasks sometimes running more than once when stop, resume, and retry operations overlapped.
- Fixed native-UI tasks with long histories continually increasing memory usage and sometimes stopping the app.
- Fixed Qoder usage retrieval failing depending on how the app was launched.
- Fixed Claude sign-in and authentication checks ignoring the account selected for the task.
- Fixed retrying after Claude authentication recovery restarting from the beginning without the existing conversation.
- Fixed connection settings being shared between Codex account profiles.
- Fixed authentication screens sometimes appearing behind other screens and becoming unusable.

<details>
<summary>日本語のリリースノート</summary>

- Grok Build、Cursor、Qoderでも複数のアカウントプロファイルを作成し、タスク・自動実行・Fleetごとに選択または切り替えられるように
- Fleetに、終了条件を満たすまで処理を繰り返せる回数制限付きループを追加
- Fleet内のエージェントが確認を求めた際、回答前にノードが完了扱いになる問題を修正
- Fleetで無効なモデル・推論レベル・サービスティアを実行前に正しく検出できるように改善
- Fleetの停止・再開・再試行が重なった際、タスクが重複実行されることがある問題を修正
- 長い履歴を持つネイティブUIタスクでメモリ使用量が増え続け、アプリが停止することがある問題を修正
- Qoderの使用量取得が、アプリの起動方法によって失敗する問題を修正
- Claudeへのサインインと認証確認で、タスクに設定したアカウントが使われない問題を修正
- Claudeの認証回復後に再試行すると、会話履歴を失って最初から実行される問題を修正
- Codexのアカウントプロファイル間で接続設定が共有される問題を修正
- 認証画面が他の画面の背後に隠れ、操作できないことがある問題を修正

</details>

## v4.46.0 — 2026-08-07

**Type:** minor · **Platforms:** macOS, Linux

- Added the new Fleet feature and the Fleet skill for designing and running Fleets.
- Added safe diagnostic data export from the Help menu without prompts or credentials.
- Added Qoder usage reporting alongside the other agents.
- Improved the Autorun list by moving enabled schedules to the top so active schedules are easier to find.
- Fixed Codex model discovery sometimes not completing before task creation, preventing selection of the latest models.
- Fixed long-running Claude context compaction timing out and failing the task.
- Fixed API-key authentication being selected even when Grok native authentication was available.
- Fixed browser actions sometimes failing to verify the response or page change after a click.
- Fixed fallback file-change diffs sometimes being attributed to the wrong task.

<details>
<summary>日本語のリリースノート</summary>

- 新機能Fleetと、Fleetの設計・実行を支援するFleetスキルを追加
- ヘルプメニューから、プロンプトや認証情報を含まない安全な診断データをエクスポートできるように
- Qoderの使用量を、他のエージェントと同じ画面で確認できるように
- 有効な自動実行を一覧の先頭に表示し、実行中の設定を見つけやすく改善
- Codexのモデル一覧がタスク作成前に読み込まれず、最新モデルを選べないことがある問題を修正
- Claudeのコンテキスト圧縮時に、長い処理がタイムアウトしてタスクが失敗する問題を修正
- Grokのネイティブ認証が利用可能でも、誤ってAPIキー認証が選ばれる問題を修正
- ブラウザ操作で、クリック後の応答や画面変化を正しく検証できない場合がある問題を修正
- ファイル変更の差分表示で、変更元を誤ってタスクに帰属することがある問題を修正

</details>

## v4.45.0 — 2026-08-04

**Type:** minor · **Platforms:** macOS, Linux

- Added a reconnect action for detached or stale App Surface targets.
- Fixed the chat account switcher menu being clipped at the edge of the window and becoming unusable.
- Fixed a crash on Linux.
- Improved the task header and panel-switching controls while the right side panel is open.

<details>
<summary>日本語のリリースノート</summary>

- App Surfaceが切断または一時停止したとき、同じパネルから対象へ再接続できるように
- チャットのアカウント切替メニューが画面端で隠れ、操作できない問題を修正
- Linuxでアプリがクラッシュする問題を修正
- 右サイドパネル表示中のタスクヘッダーと切替操作を整理し、操作領域を見やすく改善

</details>

## v4.44.0 — 2026-08-03

**Type:** minor · **Platforms:** macOS, Linux

- Added Qoder as an agent for tasks and Autoruns.
- Changed the app to a three-column layout for the task list, workspace, and settings, making key information and actions easier to access.
- Added direct editing and automatic saving of text files from the file preview, including files outside the project.
- Changed task creation to show only agents that are available.
- Fixed Grok Build device-code sign-in not completing.
- Fixed unstable text selection and external-link handling in Markdown previews.
- Fixed account, usage, and Git information below the composer breaking on narrow layouts.
- Fixed renewed HTTPS certificates not being applied to the running remote-access server.
- Improved execution safety by preventing video-generation providers from recursively invoking cockpit gen-video.

<details>
<summary>日本語のリリースノート</summary>

- Qoderをタスクと自動実行で利用できるエージェントとして追加
- タスク一覧・作業エリア・設定操作を3列に整理し、主要な情報と操作へアクセスしやすい画面構成に刷新
- ファイルプレビューから、プロジェクト外を含むテキストファイルを直接編集・自動保存できるように
- タスク作成画面で利用可能なエージェントだけを表示するように改善
- Grok Buildのデバイスコードログインが完了しない問題を修正
- Markdownプレビューでテキスト選択と外部リンク操作が不安定になる問題を修正
- 狭い画面で入力欄下のアカウント・使用量・Git情報が崩れる問題を修正
- リモートアクセスのHTTPS証明書更新後、稼働中のサーバーへ新しい証明書が反映されない問題を修正
- 動画生成プロバイダーによるcockpit gen-videoの再帰実行を防ぎ、実行の安全性を改善

</details>

## v4.43.1 — 2026-08-03

**Type:** patch · **Platforms:** macOS, Linux

- Improved site compatibility by having the in-app browser present its native Chromium identity to websites.
- Changed the app platform to Electron 43 with a newer Chromium engine.

<details>
<summary>日本語のリリースノート</summary>

- アプリ内ブラウザーがChromium本来のブラウザー情報でサイトにアクセスするようになり、サイトの互換性を改善
- アプリの基盤をElectron 43（新しいChromiumエンジン）に更新

</details>

## v4.43.0 — 2026-08-01

**Type:** minor · **Platforms:** macOS, Linux

- Added App Surface so agents can inspect and operate a connected Android emulator, Android device, or booted iOS Simulator.
- Added isolated Browser Identities for tasks and Autoruns so sign-in state and site data can be kept separate.
- Added Browser Identity creation, editing, data clearing, and removal in Settings and the CLI.
- Added post-click checks to the in-app browser for URLs, visible text, element state, and network responses.
- Fixed controls not being clickable in fullscreen HTML Surfaces.
- Fixed chat auto-follow stopping while new output was still arriving.
- Fixed approval-mode changes not being saved in Settings.
- Fixed Linux update notifications downloading an AppImage for the wrong architecture.
- Fixed app-server settings interfering across multiple Codex Native UI tasks.
- Fixed Grok Build rate limits not being reflected correctly in task failure state and usage.
- Fixed ARM64 AppImages failing to start on Ubuntu 24.
- Fixed the Project Explorer not refreshing automatically after file changes.
- Improved authentication errors with clearer Japanese and English messages.
- Fixed controls not being clickable in the image lightbox.

<details>
<summary>日本語のリリースノート</summary>

- 起動済みのAndroidエミュレーター・Android実機・iOS Simulatorをタスクに接続し、画面の確認と操作をエージェントに任せられるApp Surfaceを追加
- タスクや自動実行ごとに独立したBrowser Identityを割り当て、ログイン状態とサイトデータを分離できるように対応
- Browser Identityを設定画面とCLIから作成・編集・消去・削除できるように対応
- アプリ内ブラウザーのクリック後にURL、表示テキスト、要素状態、通信結果を待って検証できるように対応
- HTML Surfaceの全画面表示で操作ボタンをクリックできない問題を修正
- チャットの自動追従が新しい出力の途中で止まる問題を修正
- 設定画面で承認モードの変更が保存されない問題を修正
- Linuxのアップデート通知から正しいアーキテクチャのAppImageをダウンロードできない問題を修正
- 複数のCodexネイティブUIタスクでapp-server設定が干渉する問題を修正
- Grok Buildのレート制限時に失敗状態と使用量を正しく表示できない問題を修正
- Ubuntu 24のARM64環境でAppImageが起動しない問題を修正
- プロジェクトエクスプローラーがファイル変更を自動反映しない問題を修正
- 認証エラーを日本語と英語で分かりやすく表示するように改善
- 画像ライトボックスの操作ボタンをクリックできない問題を修正

</details>

## v4.42.0 — 2026-07-31

**Type:** minor · **Platforms:** macOS, Linux

- Changed Settings with a refreshed design and moved it to the lower-left corner.
- Changed child-task reports to a dedicated view.
- Added per-device names and color icons to identify connected PWA devices.
- Improved in-app browser clicks, typing, scrolling, and key actions by verifying their results.
- Improved the in-app browser side panel by making its resize area easier to grab.
- Improved update checks to retry temporary network errors and show failure reasons with manual update guidance.
- Fixed remote access not recovering after sign-in or membership status changes.
- Fixed Autorun stopping incorrectly after expired authentication or temporary membership verification failures.
- Fixed Cursor Visual task history not restoring correctly after resuming a task.
- Fixed Grok Build Visual task history and active workflows not restoring correctly after resuming a task.

<details>
<summary>日本語のリリースノート</summary>

- 設定画面を刷新し、左下に移動
- 子タスクからの報告を専用表示に変更
- PWAを接続端末ごとの名前とカラーアイコンで識別できるように対応
- アプリ内ブラウザーのクリック・入力・スクロール・キー操作を実行結果まで検証するように改善
- アプリ内ブラウザーのサイドパネルをリサイズする領域をつかみやすく改善
- アップデート確認で一時的な通信エラーを再試行し、失敗理由と手動更新の案内を表示するように改善
- サインインや会員資格の更新後にリモートアクセスが復旧しない問題を修正
- 認証切れや一時的な会員資格確認エラーで自動実行が不適切に停止する問題を修正
- CursorのVisualタスクを再開した際に履歴が正しく復元されない問題を修正
- Grok BuildのVisualタスクを再開した際に履歴や進行中のワークフローが正しく復元されない問題を修正

</details>

## v4.41.0 — 2026-07-29

**Type:** minor · **Platforms:** macOS, Linux

- Added native UI support for running Cursor.
- Added first-run onboarding for sign-in, agent setup, and integration configuration.
- Changed the cockpit skill and cockpit command to be configured automatically for available agents.
- Improved the in-app browser to preserve its state when switching tasks.
- Added cookie and localStorage support when importing sign-in sessions from Chrome.
- Added support for opening links displayed in Ask.
- Added support for opening folder links in Project Explorer.
- Added a button in PWA chat to jump to the latest message.
- Fixed an unnecessary scrollbar appearing while selecting chat text.

<details>
<summary>日本語のリリースノート</summary>

- CursorをネイティブUIで実行できるように対応
- 初回起動時にサインイン・エージェント準備・連携設定を案内するオンボーディングを追加
- cockpitスキルとcockpitコマンドを利用可能なエージェントへ自動設定するように変更
- アプリ内ブラウザーの状態をタスク切り替え後も維持するように改善
- Chromeからログインを取り込む際にCookieとlocalStorageへ対応
- Askに表示されたリンクをクリックして開けるように対応
- フォルダへのリンクをプロジェクトエクスプローラーで開けるように対応
- PWAのチャットに最新メッセージへ移動するボタンを追加
- チャット本文の選択時に不要なスクロールバーが表示される問題を修正

</details>

## v4.40.0 — 2026-07-29

**Type:** minor · **Platforms:** macOS, Linux

- Improved the reliability of copying text from chat details.
- Added per-Autorun model, reasoning effort, service tier, system prompt, approval mode, and account settings that can be reviewed and edited from Desktop, PWA, and CLI.
- Added secure task attachments for text, source code, JSON, CSV, PDFs, audio, video, and office documents.
- Added secure Ask answer attachments for text, source code, JSON, CSV, PDFs, audio, video, and office documents.
- Added quoting of selected chat text into the composer.
- Improved Terminal by integrating it as an independent workspace in the right side panel.
- Added source-task labels and navigation to inter-task messages.
- Changed the history dashboard to be available in guest mode.
- Improved agent-specific settings by unifying them across Desktop, PWA, CLI, and Autorun and identifying unsupported combinations before creation.
- Fixed Codex CLI detection and installation sometimes failing on Windows.
- Improved the update screen with localized release notes and download destinations.
- Added explicit confirmation and a persistent warning for unencrypted local Wi-Fi connections.
- Changed HTTPS startup to fail instead of silently downgrading to HTTP when a certificate is unavailable.
- Added AGI Labo membership verification for Autorun across Desktop, PWA, CLI, API, and scheduled execution.
- Fixed chat text selection being lost during task updates.
- Fixed the HTML Surface switcher leaving the side-panel header.

<details>
<summary>日本語のリリースノート</summary>

- チャット詳細のテキストコピーを安定化
- 自動実行ごとにモデル・推論レベル・service tier・system prompt・承認モード・アカウントを固定し、Desktop・PWA・CLIから確認・編集できるように対応
- タスクへテキスト・ソースコード・JSON・CSV・PDF・音声・動画・Office文書を安全に添付できるように対応
- Askの回答へテキスト・ソースコード・JSON・CSV・PDF・音声・動画・Office文書を安全に添付できるように対応
- 選択したチャット本文を引用として入力欄へ追加できるように対応
- ターミナルを右サイドパネルの独立したワークスペースへ統合
- タスク間メッセージに送信元タスクを表示し、送信元へ移動できるように対応
- 履歴ダッシュボードをゲスト利用でも開けるように変更
- エージェントごとの対応設定をDesktop・PWA・CLI・自動実行で統一し、非対応の組み合わせを作成前に案内するよう改善
- WindowsでCodex CLIの検出とインストールが失敗する場合がある問題を修正
- アップデート画面で言語に合ったリリースノートとダウンロード先を表示するように改善
- ローカルWi-Fiの非暗号化接続に明示確認と常時警告を追加
- HTTPS証明書を利用できない場合にHTTPへ自動降格しないように変更
- 自動実行の会員資格をDesktop・PWA・CLI・API・スケジュール実行時に確認するように変更
- タスク更新中もチャット本文の選択範囲を維持するように修正
- HTML Surfaceの切り替えをサイドパネルのヘッダーに維持するように修正

</details>

## v4.39.0 — 2026-07-27

**Type:** minor · **Platforms:** macOS, Linux

- Improved child-task listing, creation, and review with a dedicated workspace in the right side panel.
- Added keyboard controls to the in-app browser.
- Added file uploads to the in-app browser.
- Added Cockpit CLI commands to list, answer, and close Asks.
- Fixed file previews interfering with other controls.
- Improved file previews by centering the requested line when opened.
- Improved thinking-level controls by disabling unavailable levels and showing guidance when thinking is off.
- Fixed Claude Visual tasks sometimes failing to start on Windows.
- Fixed Codex Native UI sometimes failing to start on Windows.
- Fixed the production OAuth endpoint being configured incorrectly on Windows.
- Fixed Grok Visual tasks sometimes failing to start when the side panel was closed.
- Fixed running workflows ending when switching to a Grok task.
- Fixed Grok background work appearing to remain active after task completion.

<details>
<summary>日本語のリリースノート</summary>

- 子タスクを右サイドパネルの専用ワークスペースで一覧・作成・確認できるように改善
- アプリ内ブラウザにキーボード操作を追加
- アプリ内ブラウザでファイルをアップロードできるように対応
- Cockpit CLIからAskの一覧確認・回答・終了を行えるように対応
- ファイルプレビューが操作を妨げる問題を修正
- ファイルプレビューで指定行を中央に表示するよう改善
- 思考機能がオフのときに利用できない思考レベルを選択不可にし、案内を表示するよう改善
- WindowsでClaudeのビジュアルタスクが起動しない場合がある問題を修正
- WindowsでCodex Native UIが起動しない場合がある問題を修正
- Windowsで本番環境のOAuth接続先が正しく設定されない問題を修正
- サイドパネルを開いていない状態でGrokのビジュアルタスクが起動しない場合がある問題を修正
- Grokタスクへ切り替えた際に実行中のワークフローが終了する問題を修正
- Grokタスクの完了後もバックグラウンド処理が実行中と表示される問題を修正

</details>

## v4.38.3 — 2026-07-26

**Type:** patch · **Platforms:** macOS, Linux

- Improved Codex usage resets to show each reset window's expiration alongside the number of available resets.
- Fixed subagent output appearing in the parent task conversation during a Grok workflow.
- Improved selection by placing Grok Build near Claude and Codex on the new-task and Settings screens.

<details>
<summary>日本語のリリースノート</summary>

- Codexの使用量リセットについて、利用可能な回数に加えて各リセットの有効期限を確認できるように改善
- Grokワークフロー実行中にサブエージェントの出力が親タスクの会話へ混ざる問題を修正
- 新規タスク作成と設定画面でGrok BuildをClaude・Codexの近くに配置し、選択しやすく改善

</details>

## v4.38.2 — 2026-07-26

**Type:** patch · **Platforms:** macOS, Linux

- Fixed Codex tasks failing to start when the Windows user-folder path contained spaces.
- Added a per-file button for reverting changes from the diff side panel.

<details>
<summary>日本語のリリースノート</summary>

- Windowsでユーザーフォルダのパスに空白が含まれる場合もCodexタスクを正しく起動できるように修正
- 差分サイドパネルからファイル単位で変更を取り消せるボタンを追加

</details>

## v4.38.1 — 2026-07-25

**Type:** patch · **Platforms:** macOS, Linux

- Fixed Grok Visual tasks appearing to remain active after background work completed, and added workflow progress and status details.
- Fixed selection of Codex models that support Fast mode on mobile.
- Fixed the confirmation view losing focus during Japanese text input.
- Fixed text input in the in-app browser and file previews using paths relative to the home directory.
- Improved the task list's child-task layout and the composer's usage and context display.
- Fixed Codex tasks sometimes failing to start on Windows.

<details>
<summary>日本語のリリースノート</summary>

- Grokビジュアルタスクのバックグラウンド処理が完了後も実行中と表示される問題を修正し、ワークフローの進捗と状態を確認できる表示を追加
- モバイル版でCodexのFast対応モデルを正しく選択できるように修正
- 確認画面で日本語入力中にフォーカスが外れる問題を修正
- アプリ内ブラウザの文字入力と、ホームディレクトリ相対パスのファイルプレビューを修正
- タスク一覧の子タスク表示と、入力欄の利用状況・コンテキスト表示のレイアウトを改善
- WindowsでCodexタスクが正しく起動しない場合がある問題を修正

</details>

## v4.38.0 — 2026-07-25

**Type:** minor · **Platforms:** macOS, Linux

- Improved the in-app browser by preserving sessions, tabs, and sign-in state after task completion and app restarts, and by refining page control, waits, full-page screenshots, and Chrome-profile cookie imports.
- Added OAuth sign-in popups to the in-app browser.
- Added automatic Claude Visual model discovery from Claude Code and reflected new models, including Claude Opus 5, in desktop and mobile selectors.
- Fixed the Visual agent model picker failing to open on the new-task screen and fixed usage and mobile composer layouts on narrow screens.
- Changed Claude Code authentication guidance for the current subscription allowances.

<details>
<summary>日本語のリリースノート</summary>

- アプリ内ブラウザのセッション・タブ・ログイン状態をタスク完了後やアプリ再起動後も保持し、表示中ページの操作や待機、全ページ撮影、Chromeプロファイル指定のCookie取り込みを改善
- アプリ内ブラウザでOAuthログインのポップアップを開けるように対応
- Claudeビジュアルタスクで利用可能なモデルをClaude Codeから自動取得し、新しいモデルやClaude Opus 5をデスクトップ・モバイルのモデル選択に反映
- 新規タスク画面でビジュアルエージェントのモデル選択が開かない問題と、狭い画面で利用状況やモバイル入力欄が崩れる問題を修正
- Claude Code認証の案内を現在のサブスクリプション利用枠に合わせて更新

</details>

## v4.37.0 — 2026-07-24

**Type:** minor · **Platforms:** macOS, Linux

- Added Fast mode to Codex tasks and a default speed setting.
- Added imports of site cookies from Chrome on macOS so the in-app browser can reuse sign-in state.
- Added an in-app branch switcher and improved mobile Git-status visibility, including changed-file counts.
- Added task search by task ID.
- Fixed notification task navigation after browser loading and missing in-app browser tabs.

<details>
<summary>日本語のリリースノート</summary>

- CodexタスクでFastモード（速度優先モード）を選択できるようになり、設定でデフォルト速度も指定可能に
- アプリ内ブラウザでmacOSのChromeからサイトのCookieを取り込めるようになり、ログイン状態を引き継いで閲覧できるように対応
- タスクのブランチをアプリ内で切り替えられるブランチスイッチャーを追加し、モバイルでも変更ファイル数などのGit状態を確認しやすく改善
- タスク検索でタスクIDによる検索に対応
- 通知からのタスク移動がブラウザ読み込み後に効かない問題や、アプリ内ブラウザでタブが表示されない問題を修正

</details>

## v4.36.0 — 2026-07-24

**Type:** minor · **Platforms:** macOS, Linux

- Improved the chat composer with AI usage, time-to-reset, manual refresh, and account switching.
- Improved model, thinking level, and skill selection operations on desktop and mobile, making it easier to use even on narrow screens.
- Improved Cockpit Agent history recovery so visible conversations remain intact after a temporary retrieval failure.
- Added OpenCode Go provider support to Cockpit Agent.
- Added Grok tasks to Native UI by default and displayed Grok Build authentication status in Settings.
- Fixed issues with terminal display stopping and Japanese input flickering, moving tasks from notifications, and Git status display on mobile.

<details>
<summary>日本語のリリースノート</summary>

- チャット入力欄にAIの利用状況とリセットまでの時間を表示し、手動更新やアカウント切り替えをすばやく行えるように改善
- デスクトップとモバイルでモデル・思考レベル・スキルの選択操作を統一し、狭い画面でも使いやすく改善
- Cockpit Agentで履歴の取得が一時的に失敗した場合も、表示済みの会話が欠けずに復元されるように改善
- Cockpit AgentでOpenCode Goプロバイダーを利用できるように対応
- Grokタスクを標準でネイティブUIから利用できるようにし、設定画面にGrok Buildの認証状態を表示
- ターミナルの表示停止と日本語入力のちらつき、通知からのタスク移動、モバイルのGit状態表示に関する問題を修正

</details>

## v4.35.2 — 2026-07-23

**Type:** patch · **Platforms:** macOS, Linux

- Improved update checks and downloads so the latest release remains available after an earlier update was downloaded.
- Improved synchronization between update notifications and Settings, and prevented accidental dismissal actions.
- Fixed past conversations failing to reappear after switching Claude accounts.
- Fixed an issue where Codex tasks could keep returning to running after waiting.

<details>
<summary>日本語のリリースノート</summary>

- 新しいアップデートが公開された際、以前の更新をダウンロード済みでも最新バージョンを正しく確認・取得できるように改善
- アップデート通知と設定画面の表示を同期し、通知を誤操作なく閉じられるように改善
- Claudeのアカウント切り替え後も、過去の会話を正しく再表示できるように修正
- Codexタスクが待機後に実行中へ戻り続けることがある問題を修正

</details>

## v4.35.1 — 2026-07-23

**Type:** patch · **Platforms:** macOS, Linux

- Improved the usage screen with Grok Build account, plan, sign-in, and retrieval-error details.
- Improved usage loading so a slow service does not delay results from other services.
- Improved the stability of Claude account display and Grok Build usage and credit retrieval.
- Improved work-status visibility by grouping branch, pull-request, and diff information near the composer.

<details>
<summary>日本語のリリースノート</summary>

- 利用状況画面でGrok Buildのアカウントとプランを確認でき、ログイン状態や取得エラーも分かりやすく表示
- 各サービスの使用量を個別に読み込むことで、一部の取得が遅い場合でも他の使用量をすばやく確認できるように
- Claudeのアカウント表示とGrok Buildの使用量・クレジット取得の安定性を改善
- タスクのブランチ・PR・差分情報を入力欄の近くにまとめ、作業状態を確認しやすく改善

</details>

## v4.35.0 — 2026-07-22

**Type:** minor · **Platforms:** macOS, Linux

- Added multiple Codex accounts with selection during task creation, execution, and Autorun.
- Added per-account Codex usage and Cursor usage to the usage screen, and improved scannability.
- Improved Grok Build tool readability by showing context usage and background work.
- Added PWA messaging to Grok Build and improved copy reliability.
- Improved retention of sign-in state and remote-access settings across updates.
- Improved in-app browser authentication compatibility for more reliable access to sign-in-required sites.
- Improved task and report notification destinations to prevent incorrect navigation and notification loops.
- Improved Antigravity completion detection, Claude background logs, Codex session detection, and notification handling.
- Fixed the working-folder picker disappearing from the new-task screen in the light theme.

<details>
<summary>日本語のリリースノート</summary>

- Codexで複数アカウントを登録し、タスク作成時・実行中・自動実行で使い分けられるように
- 利用状況画面でCodexのアカウント別使用量とCursorの使用量を確認でき、一覧性も向上
- Grok Buildのコンテキスト使用量とバックグラウンド処理を表示し、ツール実行の内容を読み取りやすく改善
- PWAからGrok Buildへメッセージを送信できるようにし、コピー操作の安定性も改善
- アップデート後もサインイン状態とリモートアクセス設定を保持するように
- アプリ内ブラウザの認証互換性を改善し、ログインが必要なサイトをより安定して利用できるように
- タスク通知のクリック先とレポート通知を改善し、誤った画面遷移や通知の連鎖を防止
- Antigravityの完了判定、Claudeのバックグラウンドログ表示、Codexのセッション検出と通知処理を改善
- ライトテーマで新規タスク画面の作業フォルダ選択が見えなくなる問題を修正

</details>

## v4.34.0 — 2026-07-21

**Type:** minor · **Platforms:** macOS, Linux

- Added image attachments to confirmation answers and improved large-media transfers in Desktop and the PWA.
- Added PWA control of right-side-panel terminals and automatic resumption of stopped tasks.
- Added OS notifications and Dock or taskbar badges for tasks that need attention.
- Added task-list filtering by agent type.
- Added Codex goal progress to desktop and PWA task headings.
- Added error reasons for process startup failures and fixed terminals failing to start after prolonged macOS use.
- Improved terminal copying with a context menu and failure guidance.
- Improved Claude permission checks and terminal waiting detection to prevent duplicate notifications and status flickering.
- Added working-folder selection from the project name on the new-task screen.
- Changed Linux update notifications to open the download page for reliable installation.
- Fixed bugs related to formula display, external links in display HTML, history loading, Windows file selection, and parent-child task structure.

<details>
<summary>日本語のリリースノート</summary>

- 確認依頼への回答に画像を添付でき、デスクトップとPWAで大容量メディアも安定して送受信できるように
- PWAから右サイドパネルのターミナルを切り替えて操作でき、停止したタスクの自動再開にも対応
- 対応が必要なタスクをOS通知とDock・タスクバーバッジで確認できるように
- タスク一覧をエージェントの種類で絞り込めるように
- Codexのゴール進行状態をデスクトップとPWAのタスク見出しに表示
- プロセスの起動失敗を理由付きのエラーとして表示し、macOSで長時間利用した際にターミナルが起動できなくなる問題を修正
- ターミナルのコピー操作を改善し、右クリックメニューと失敗時の案内を追加
- Claudeの権限確認とターミナルの待機判定を改善し、重複通知や状態のちらつきを防止
- 新規タスク画面のプロジェクト名から作業フォルダを選択できるように
- Linuxでは更新通知からダウンロードページを開く方式に変更し、更新を確実に適用できるように
- 数式表示、表示用HTMLの外部リンク、履歴の読み込み、Windowsのファイル選択、親子タスク構造に関する不具合を修正

</details>

## v4.33.0 — 2026-07-18

**Type:** minor · **Platforms:** macOS, Linux

- Added readable inline and block LaTeX rendering to AI chat.

<details>
<summary>日本語のリリースノート</summary>

- AIチャットでLaTeX形式のインライン数式とブロック数式も読みやすく表示できるように

</details>

## v4.32.1 — 2026-07-18

**Type:** patch · **Platforms:** macOS, Linux

- Added automatic setup of Creative Studio picture-book tools on Windows and Linux.
- Fixed the Cockpit Ask window changing size as its content changed.

<details>
<summary>日本語のリリースノート</summary>

- WindowsとLinuxでもCreative Studioの絵本制作に必要なツールを自動セットアップできるように
- Cockpit Askウィンドウの内容が変わる際にサイズが揺れる問題を修正

</details>

## v4.32.0 — 2026-07-17

**Type:** minor · **Platforms:** macOS, Linux

- Added OpenRouter credit balance and usage for Cockpit models to the usage menu.
- Improved formula rendering in AI chat.
- Added project renaming, folder opening, and name reset actions to the task list.
- Added simultaneous review and answering of multiple Cockpit Asks in separate windows.
- Fixed accidental Ask submission with Enter during Japanese input and delivery of Ask answers to Grok Visual.

<details>
<summary>日本語のリリースノート</summary>

- OpenRouter経由のCockpitモデルのクレジット残高と使用量を使用量メニューで確認できるように
- AIチャットで数式を読みやすく表示できるように
- タスク一覧からプロジェクト名の変更、フォルダを開く操作、名前のリセットができるように
- 複数のCockpit Askをそれぞれ独立したウィンドウで同時に確認・回答できるように
- 日本語入力中のEnterによるAskの誤送信と、Grok VisualへのAsk回答の配信不具合を修正

</details>

## v4.31.0 — 2026-07-17

**Type:** minor · **Platforms:** macOS, Linux

- Added Talk Room for real-time conversations among multiple agents and users.
- Added Talk Room access from the PWA for reviewing and joining conversations away from Desktop.
- Added Ultra reasoning to Codex Visual Sol and Terra models for automatic delegation of complex work to subagents.
- Fixed Grok Visual Cockpit actions targeting the wrong task when several tasks used the same folder.

<details>
<summary>日本語のリリースノート</summary>

- 複数のエージェントとユーザーがリアルタイムに会話できるTalk Roomを追加
- PWAからTalk Roomを開き、外出先でも会話への参加や確認ができるように
- Codex VisualのSol・Terraモデルで、複雑なタスクをサブエージェントへ自動委譲するUltra推論を選べるように
- 同じフォルダで複数タスクを実行しても、Grok VisualからのCockpit操作が正しいタスクに届くように

</details>

## v4.30.0 — 2026-07-16

**Type:** minor · **Platforms:** macOS, Linux

- Added Native UI launch and in-app progress and result review for Grok Build.
- Added Grok Build usage to the usage popover.
- Changed the in-app browser to follow Cockpit appearance settings.
- Improved long-running stability and immediate display of Visual history.
- Added shared agent skills to every agent.

<details>
<summary>日本語のリリースノート</summary>

- Grok BuildをネイティブUIから起動し、生成状況や結果をCockpit内で確認できるように
- Grok Buildの利用状況を使用量ポップオーバーで確認できるように
- アプリ内ブラウザがCockpitの外観モードに追従するように
- Visualの履歴をすぐに表示し、長時間利用時の安定性を改善
- 共有エージェントスキルをすべてのエージェントで利用できるように

</details>

## v4.29.0 — 2026-07-14

**Type:** minor · **Platforms:** macOS, Linux

- Added persistent agent confirmation requests that can be answered after an app restart to resume the task.
- Improved hierarchy and progress visibility by arranging child tasks vertically.
- Added screenshots of off-screen tabs in the in-app browser.
- Fixed Max reasoning-effort selection for supported Codex Visual models.
- Changed the official website messaging and release history to make information easier to find.

<details>
<summary>日本語のリリースノート</summary>

- エージェントからの確認依頼を永続化し、アプリ再起動後も回答してタスクを再開できるように
- 子タスクを縦に並べて、階層と進行状況を確認しやすく
- アプリ内ブラウザで画面外のタブもスクリーンショットを取得できるように
- Codex Visual で対応モデルの Max 推論エフォートを正しく選択できるように
- 公式サイトのメッセージとリリース履歴ページを刷新し、情報を見つけやすく

</details>

## v4.28.0 — 2026-07-13

**Type:** minor · **Platforms:** macOS, Linux

- Added model and reasoning-effort selection to cockpit CLI task creation and exposed both values in task information.
- Added header back and forward buttons for navigating task history.
- Added import of external Claude Code and Codex sessions as Cockpit tasks.
- Added remote Autorun control from the PWA and cockpit CLI.
- Added Claude account profile selection to Autorun.
- Improved PWA task creation and messaging with desktop options including model, effort, approval mode, branch, profile, and skills.
- Added a recent-instructions bar to the PWA with navigation to remote task views.
- Added Fast fallback for GPT-5.6 models in Codex Visual.
- Added Cmd+Backspace line deletion to macOS terminal input.
- Removed unread badges from running tasks.
- Changed Terminal UI and PWA conversations to follow the chat font-size setting.
- Improved Codex usage display and reset handling.
- Changed preview and report links to open in the operating system default browser.
- Improved status display while running /compact or /clear and fixed missing status after switching tasks.
- Added npm installation instructions when installing Codex CLI.
- Fixed Tailscale appearing uninstalled while it was running.
- Fixed global shortcuts failing to persist across restarts and Meta or Windows key recording on Windows and Linux.
- Fixed an issue that could cause a crash when opening a terminal.
- Fixed text overflow in terminal.
- Fixed automatic conversation scrolling interrupting manual scrolling.
- Changed the directory picker to stay in front of the main window.
- Removed background browser windows from Mission Control.

<details>
<summary>日本語のリリースノート</summary>

- cockpit CLI からタスク作成時にモデルと推論エフォートを指定し、タスク情報から確認できるように
- ヘッダーに戻る・進むボタンを追加し、タスク間の移動履歴をたどれるように
- Claude Code / Codex の外部セッションを Cockpit のタスクとして取り込めるように
- 自動実行を PWA や cockpit CLI からリモート操作できるように
- 自動実行に Claude アカウントプロファイルを指定できるように
- PWA のタスク作成とメッセージ送信をデスクトップ版と同等機能に拡張（モデル・エフォート・承認モード・ブランチ・プロファイル・スキル等）
- PWA に最新指示バーを追加し、リモートタスク表示へジャンプできるように
- Codex Visual: GPT-5.6 モデルで Fast フォールバックに対応
- macOS のターミナル入力で Cmd+Backspace の行削除に対応
- 実行中タスクでは未読バッジを表示しないように
- チャットのフォントサイズ設定をターミナル UI と PWA の会話表示にも適用
- Codex の使用量表示とリセット処理を改善
- プレビューやレポートのリンクを OS の既定ブラウザで開くように
- /compact・/clear 実行中のステータス表示を改善し、タスク切り替え時の表示漏れを修正
- Codex CLI インストール時に npm での導入案内を追加
- Tailscale が動作しているのに未インストールと誤表示される問題を修正
- グローバルショートカットが再起動後に保持されない問題と Windows/Linux の Meta/Win キー記録を修正
- ターミナルを開いた際にクラッシュすることがある問題を修正
- ターミナルのテキストはみ出しを修正
- 会話表示で手動スクロール中に自動スクロールが割り込む問題を修正
- ディレクトリ選択ダイアログがメインウィンドウの手前に表示されるように
- バックグラウンドのブラウザウィンドウが Mission Control に表示されないように

</details>

## v4.27.0 — 2026-07-10

**Type:** minor · **Platforms:** macOS, Linux

- Added available usage-reset actions to the Codex usage popover.
- Added GPT-5.6 Sol, Terra, and Luna model selection to Codex Visual and improved required CLI-update guidance.

<details>
<summary>日本語のリリースノート</summary>

- Codex の使用量ポップオーバーから、利用可能な使用量リセットを実行できるように
- Codex Visual で GPT-5.6 Sol / Terra / Luna モデルを選択できるようにし、必要な Codex CLI 更新案内を改善

</details>

## v4.26.1 — 2026-07-10

**Type:** patch · **Platforms:** macOS, Linux

- Fixed the agent Settings tab overflowing its container.

<details>
<summary>日本語のリリースノート</summary>

- エージェント設定タブの表示がはみ出す問題を修正

</details>

## v4.26.0 — 2026-07-10

**Type:** minor · **Platforms:** macOS, Linux

- Added Grok Build task creation, startup, trust confirmation, and terminal control.
- Added multiple Claude account profiles with per-task selection and switching.
- Improved per-account Claude status and usage visibility in the header and usage popover.
- Added Claude account listing and per-task account switching to Cockpit CLI.
- Improved in-app browser address selection and Grok Build terminal scrolling.

<details>
<summary>日本語のリリースノート</summary>

- Grok Build エージェントを追加し、タスク作成から起動・信頼確認・ターミナル操作まで扱えるように
- Claude の複数アカウントプロファイルに対応し、タスクごとに使用するアカウントを選択・切り替えられるように
- ヘッダーと使用量ポップオーバーで Claude アカウントごとの状態と使用量を確認しやすく
- cockpit CLI にアカウント一覧とタスクの Claude アカウント切り替えコマンドを追加
- アプリ内ブラウザのアドレス選択と Grok Build ターミナルのスクロール操作を改善

</details>

## v4.25.0 — 2026-07-08

**Type:** minor · **Platforms:** macOS, Linux

- Added skill completion in the chat composer and resolution to the correct skill reference on send.
- Improved in-app browser tab handling with compact display for many tabs and less rendering of hidden tabs.
- Changed environment guidance for agents to stabilize decisions on in-app browser usage and branch creation.

<details>
<summary>日本語のリリースノート</summary>

- チャット入力でスキル候補を補完し、送信時に正しいスキル参照へ解決できるように
- アプリ内ブラウザのタブ操作を改善し、タブが多いときの表示崩れと非表示タブの不要な描画を抑制
- エージェント向けの環境ガイダンスを更新し、アプリ内ブラウザ利用やブランチ作成の判断を安定化

</details>

## v4.24.0 — 2026-07-07

**Type:** minor · **Platforms:** macOS, Linux

- Added system-prompt presets to Native UI tasks with per-agent defaults in Settings.
- Fixed an issue where the cockpit CLI could not be used from agents running in a sandbox.
- Improved Cockpit CLI guidance for agents and organized cockpit help by command.

<details>
<summary>日本語のリリースノート</summary>

- ネイティブUIタスクでシステムプロンプトのプリセットを選択できるように（エージェントごとの既定値は設定から変更可能）
- サンドボックス内で動くエージェントから cockpit CLI が使えないことがある問題を修正
- エージェント向けの cockpit CLI ガイダンスを拡充し、cockpit help をコマンド単位に整理

</details>

## v4.23.0 — 2026-07-05

**Type:** minor · **Platforms:** macOS, Linux

- Added in-app release history.
- Added /compact to the Claude Visual slash menu.
- Added a chat minimap and terminal prompt-history rails for navigating long conversations and output.
- Improved Claude and Codex usage display to match OAuth sign-in information.
- Fixed an issue where completion reports were sometimes not sent for self-resumed tasks.

<details>
<summary>日本語のリリースノート</summary>

- アプリ内からバージョン履歴を確認できるように
- Claude Visual のスラッシュメニューから /compact を実行できるように
- チャットのミニマップとターミナルのプロンプト履歴レールを追加し、長い会話や出力をたどりやすく
- Claude / Codex の使用量表示をOAuthログイン情報に合わせて安定化
- 自己再開したタスクで完了レポートが送られないことがある問題を修正

</details>

## v4.22.3 — 2026-07-03

**Type:** patch · **Platforms:** Linux

- Fixed occasional app freezes when opening external links, including support links.

<details>
<summary>日本語のリリースノート</summary>

- サポートリンクなどの外部リンクを開いた際にアプリが停止することがある問題を修正

</details>

## v4.22.2 — 2026-07-03

**Type:** patch · **Platforms:** Linux

- Fixed the app stopping after interaction when launched in the background from a terminal.
- Improved display in light mode.

<details>
<summary>日本語のリリースノート</summary>

- ターミナルからバックグラウンドで起動した際に、操作するとアプリが停止する問題を修正
- ライトモードの表示を改善

</details>

## v4.22.1 — 2026-07-03

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Fixed an issue where browser login could not be started on Linux.
- Added login URL copy for environments where the browser cannot be opened automatically.
- Fixed per-task model selection overwriting the default model in Settings.

<details>
<summary>日本語のリリースノート</summary>

- Linuxでブラウザログインが開始できない問題を修正
- ブラウザを自動で開けない環境向けにログインURLコピーを追加
- タスクごとのモデル選択が、設定のデフォルトモデルを上書きしてしまう問題を修正

</details>

## v4.22.0 — 2026-07-03

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Added Linux support with x64 and arm64 AppImage and .deb packages.

<details>
<summary>日本語のリリースノート</summary>

- Linuxに対応（AppImage / .deb、x64・arm64）

</details>

## v4.21.0 — 2026-07-02

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Added cockpit task run and wait for command-driven task creation and completion waiting.
- Improved parent-task delivery of child-task results by persisting task reports.
- Added Native UI and Terminal selection to Creative Studio task creation.
- Improved diagnostics by saving main-process exception logs.
- Improved chat readability in the light theme.

<details>
<summary>日本語のリリースノート</summary>

- cockpit task run / wait を追加し、タスク作成から完了待機までをコマンドで実行できるように
- タスクレポートを永続化し、親タスクから子タスクの結果を安定して受け取れるように
- Creative Studioでも新規タスク作成時にNative UI / Terminalを選べるように
- メインプロセスの例外ログを保存し、問題発生時の原因を追いやすく
- ライトテーマのチャット表示をより見やすく調整

</details>

## v4.20.5 — 2026-07-02

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Added Native UI and Terminal selection to new-task creation.
- Fixed Sonnet 5 missing from the Claude Visual model picker.

<details>
<summary>日本語のリリースノート</summary>

- 新規タスク作成時にNative UI / Terminalを選べるように
- Claude Visualのモデル選択でSonnet 5が表示されない問題を修正

</details>

## v4.20.4 — 2026-07-02

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Added Fable 5 weekly usage, remaining runs, and reset time.
- Improved Antigravity usage retrieval.

<details>
<summary>日本語のリリースノート</summary>

- Fable 5の週間使用量・残り回数・リセット時刻を確認できるように
- Antigravityの使用量取得を安定化

</details>

## v4.20.3 — 2026-07-01

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Added shortcuts for new-task creation and terminal opening and closing.
- Fixed a blank view after reopening the cockpit browser in the right side panel.
- Improved review of long output by retaining more PWA terminal history.

<details>
<summary>日本語のリリースノート</summary>

- 新規タスク作成とターミナル開閉のショートカット設定に対応
- cockpit browser の右サイドパネルを開き直したときの空白表示を修正
- PWAのターミナル履歴表示を増やし、長い出力を確認しやすく

</details>

## v4.20.2 — 2026-06-30

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Added character-sheet and confirmation-frequency settings to Creative Studio picture-book generation.
- Improved closing image previews in cockpit ask.

<details>
<summary>日本語のリリースノート</summary>

- Creative Studioの絵本生成でキャラクターシートと確認頻度の設定に対応
- cockpit ask の画像プレビューを閉じる操作を改善

</details>

## v4.20.1 — 2026-06-27

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Added bulk expand and collapse actions to the child-task panel.
- Added bulk resumption of child tasks that require resumption.
- Fixed completed Visual Runtime tasks reverting to an earlier state.

<details>
<summary>日本語のリリースノート</summary>

- 子タスクパネルで一括展開・折りたたみ操作を追加
- 子タスクパネルから再開が必要な子タスクをまとめて再開できるように
- Visual Runtimeタスクの完了状態が意図せず復帰する問題を修正

</details>

## v4.20.0 — 2026-06-26

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Added adjustable task-list sidebar width.
- Added resizing and collapsing to the child-task panel.
- Added decision-source information to cockpit task waiting reasons for clearer status checks.

<details>
<summary>日本語のリリースノート</summary>

- タスクリストのサイドバー幅を調整できるように
- 子タスクパネルの幅調整と折りたたみに対応
- cockpit task の待機理由表示に判定元情報を追加し、状態確認を改善

</details>

## v4.19.2 — 2026-06-26

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Improved cockpit task conversation output, duplicate Visual Runtime entries, and Visual Runtime history display.

<details>
<summary>日本語のリリースノート</summary>

- cockpit task の会話出力を安定化し、Visual Runtimeタスクの重複表示と履歴表示を改善

</details>

## v4.19.1 — 2026-06-25

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Improved cockpit task waiting-reason detection.
- Fixed image attachments missing from the first task created in the PWA.
- Improved Antigravity usage and quota display.
- Improved cockpit skill guidance for image and video generation workflows.
- Fixed display and controls in Creative Studio, the model picker, and Cockpit popovers.
- Improved Codex Visual by carrying priority-execution settings to Fast-compatible models.

<details>
<summary>日本語のリリースノート</summary>

- cockpit task によるタスクの待機理由表示をより正確に判定するよう改善
- PWAで初回タスク作成時の画像添付が正しく反映されるよう修正
- Antigravityの使用量とquota表示を改善
- 画像・動画生成ワークフロー向けのcockpit スキル案内を改善
- Creative Studio、モデル選択画面、Cockpitポップアップ周りの表示と操作を修正
- Codex Visualの優先実行設定をfast対応モデルへ引き継ぐよう改善

</details>

## v4.19.0 — 2026-06-24

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Added the cockpit gen-image command for Codex, Antigravity, and Grok Build.
- Added the cockpit gen-video command for Grok Build.
- Added KDP Paperback publishing settings to Picture Book Studio.
- Improved KDP PDF package generation and review-file reliability.

<details>
<summary>日本語のリリースノート</summary>

- cockpit gen-image コマンドを追加（Codex / Antigravity / Grok Build）
- cockpit gen-video コマンドを追加（Grok Build）
- 絵本制作スタジオでKDP Paperback向けの出版設定を指定できるように
- KDP向けPDFパッケージ生成とレビュー用ファイルの安定性を改善

</details>

## v4.18.1 — 2026-06-19

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Improved Picture Book Studio packaging and task display.

<details>
<summary>日本語のリリースノート</summary>

- 絵本制作スタジオのパッケージ化とタスク表示を改善

</details>

## v4.18.0 — 2026-06-18

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Added a picture-book production mode to Content Studio.
- Improved task creation, review, and PWA display for picture-book production.
- Added the OpenRouter Fusion model preset.
- Improved the readability of image-preview prompts.
- Improved the organization of task action buttons and Content Studio UI.
- Fixed Claude usage display and terminal paste behavior on Windows.
- Fixed Markdown numbered list display.

<details>
<summary>日本語のリリースノート</summary>

- Content Studioに絵本制作モードを追加
- 絵本制作ワークフローのタスク作成、レビュー、PWA表示を改善
- OpenRouter Fusionのプリセットモデルを追加
- 画像プレビューのプロンプト表示を見やすく改善
- タスク操作ボタンとContent Studio周りのUIを整理
- WindowsでのClaude使用量表示とターミナル貼り付け動作を修正
- Markdownの番号付きリスト表示を修正

</details>

## v4.17.1 — 2026-06-12

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Added agent CLI installation-status checks and an in-app installation guide.
- Improved guidance for uninstalled agent CLIs during task creation.
- Added Terminal task creation to Master workspaces.
- Improved right-side-panel controls so they do not shift focus to the task.
- Improved resizing of the right side panel and terminal tabs while displaying iframes and webviews.
- Improved terminal support for copy shortcuts.

<details>
<summary>日本語のリリースノート</summary>

- エージェントCLIのインストール状態確認とアプリ内インストール導線を追加
- タスク作成時に未インストールのエージェントCLIを分かりやすく案内
- マスターWorkspaceでもTerminalタスクを作成できるように
- 右サイドパネルの操作でタスクにフォーカスが移らないよう改善
- iframeやwebview表示中の右サイドパネルとターミナルタブのリサイズ操作を安定化
- ターミナルでコピー系ショートカットを使えるよう改善

</details>

## v4.17.0 — 2026-06-11

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Added Creative Studio for creating and reviewing 3D-model production tasks.
- Added preview, animation playback, and model-download options to the 3D-model review screen.
- Added managed CadQuery and Blender toolchains.
- Added output exports by version and exports that preserve the file structure.
- Added Creative Studio output review to the PWA.
- Added Creative Studio actions to Cockpit CLI.
- Improved detection of Claude Code trust confirmation dialogs.
- Fixed date and time editing for one-time Autoruns.
- Improved help for the cockpit display command.

<details>
<summary>日本語のリリースノート</summary>

- Creative Studioを追加し、3Dモデル制作タスクを作成・確認できるように
- 3Dモデルのレビュー画面でプレビュー、アニメーション再生、自動回転、拡大表示に対応
- CadQueryとBlenderのマネージドツールチェーンに対応
- 生成物のバージョン別エクスポートとファイル構造を保った書き出しに対応
- PWAからCreative Studioの生成物をレビューできるように
- Creative Studio関連のcockpit CLI操作を追加
- Claude Codeの信頼確認ダイアログ検出を改善
- 自動実行の一回実行日時編集を修正
- cockpit displayコマンドのヘルプ表示を改善

</details>

## v4.16.2 — 2026-06-10

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Added Claude Fable 5 selection to Claude Visual.
- Added legacy-format support to Codex priority-execution settings.

<details>
<summary>日本語のリリースノート</summary>

- Claude Visual で Claude Fable 5 を選択できるように
- Codex の優先実行設定で従来形式の設定にも対応

</details>

## v4.16.1 — 2026-06-09

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Added the cockpit display command.
- Added update checks and installation to Settings.
- Added a collapsible task list.
- Added shortcut settings for the right side panel and task list.
- Improved right-side-panel open and close controls and tooltips.
- Improved Cockpit CLI authentication and side-panel controls on Windows.
- Improved accuracy of restoring Codex sessions.

<details>
<summary>日本語のリリースノート</summary>

- cockpit display コマンドを追加
- 設定画面からアップデート確認とインストールを実行できるように
- タスク一覧を折りたたみできるように
- 右サイドパネルとタスク一覧のショートカット設定を追加
- 右サイドパネルの開閉操作とツールチップを改善
- Windows版 cockpit CLI の認証とサイドパネル操作を改善
- Codexセッションの復元精度を改善

</details>

## v4.15.1 — 2026-06-05

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Fixed the task diff view showing outdated changes.
- Removed the application menu from the Windows version.

<details>
<summary>日本語のリリースノート</summary>

- タスクの差分表示で現在の変更内容が正しく表示されるよう修正
- Windows版でアプリケーションメニューを非表示に

</details>

## v4.15.0 — 2026-06-05

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Added Project Explorer.
- Added file editing and previews to Project Explorer.
- Improved terminal tabs and send actions in the right side panel.
- Added the cockpit side-panel command.
- Added cockpit task goto and current commands.

<details>
<summary>日本語のリリースノート</summary>

- プロジェクトエクスプローラーを追加
- プロジェクトエクスプローラーでファイル編集とプレビューに対応
- 右サイドパネルのターミナルタブと送信操作を改善
- cockpit side-panel コマンドを追加
- cockpit task goto/current コマンドを追加

</details>

## v4.14.0 — 2026-06-04

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Added the in-app browser through cockpit browser.
- Improved the chat message UI.
- Fixed theme rendering in the Ask window.
- Improved waiting-state detection in the Claude terminal.

<details>
<summary>日本語のリリースノート</summary>

- アプリ内ブラウザを追加（cockpit browser）
- チャットメッセージUIを改善
- Askウィンドウのテーマ表示を修正
- Claudeターミナルの待機状態判定を改善

</details>

## v4.13.2 — 2026-06-04

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Improved light-theme rendering across the app.

<details>
<summary>日本語のリリースノート</summary>

- ライトモードでの各画面の表示をさらに改善

</details>

## v4.13.1 — 2026-06-03

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Changed status sorting to place running tasks first.
- Improved navigation to parent tasks.
- Fixed the appearance of screen display and task name editing in light mode.
- Improved running-task display in the PWA.
- Fixed the AI message copy-button position.

<details>
<summary>日本語のリリースノート</summary>

- ステータス並び替えで実行中のタスクを上部に表示
- 親タスクへのナビゲーション表示を分かりやすく改善
- ライトモードでの画面表示とタスク名編集の見た目を修正
- PWAでの実行中タスクの表示を調整
- AIメッセージのコピーボタンの位置を修正

</details>

## v4.13.0 — 2026-06-03

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Improved light-theme rendering and terminal theme settings.
- Added creation-date and update-date sorting to the task list.
- Improved task activity display and attention scoring.
- Improved restoration when opening completed Terminal tasks.
- Improved the selected task-group display in the PWA.
- Fixed PowerShell CLI submission and Claude resume status on Windows.

<details>
<summary>日本語のリリースノート</summary>

- ライトテーマの表示とターミナルテーマ設定を改善
- タスクリストに作成日・更新日の並び替えを追加
- タスクの活動表示と注目度スコアを改善
- 完了済みターミナルタスクを開いたときの復元動作を改善
- PWAで選択中のタスクグループを分かりやすく表示
- Windows環境のPowerShell CLI送信とClaude再開ステータスを修正

</details>

## v4.12.0 — 2026-06-02

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Improved Windows behavior and packaging.
- Added task and workspace pinning to the Cockpit CLI.
- Added a child-task action menu.
- Improved state retention and diff display in the right side panel.
- Improved handling of completed Terminal tasks.

<details>
<summary>日本語のリリースノート</summary>

- Windows版の動作とパッケージングを改善
- Cockpit CLI からタスク・ワークスペースをピン留めできるように
- 子タスクの操作メニューを追加
- 右サイドパネルの状態保持と差分表示を改善
- 完了済みターミナルタスクの扱いを改善

</details>

## v4.11.6 — 2026-05-30

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Improved default model selection in Claude Visual.
- Added Claude Opus 4.8 support.

<details>
<summary>日本語のリリースノート</summary>

- Claude Visual のデフォルトモデル選択を改善
- Claude Opus 4.8 に対応

</details>

## v4.11.5 — 2026-05-30

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Improved file-change diff display.

<details>
<summary>日本語のリリースノート</summary>

- ファイル変更差分の表示を改善

</details>

## v4.11.4 — 2026-05-30

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Improved performance.

<details>
<summary>日本語のリリースノート</summary>

- パフォーマンス改善

</details>

## v4.11.3 — 2026-05-30

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Improved Codex Visual task startup speed.

<details>
<summary>日本語のリリースノート</summary>

- Codex Visual タスクの起動を高速化

</details>

## v4.11.2 — 2026-05-30

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Added collapsing to project headers.
- Improved file-change updates in the right side panel.
- Changed the new-task menu to close when clicking outside it.
- Fixed bugs.

<details>
<summary>日本語のリリースノート</summary>

- プロジェクトヘッダーを折りたたみ可能に
- 右サイドパネルのファイル変更の更新を改善
- 新規タスク作成のドロップダウンを外側クリックで閉じるように
- バグ修正

</details>

## v4.11.1 — 2026-05-29

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Changed HTML Mode to a free-form design.
- Fixed the HTML Mode toolbar in maximized and inline views.
- Fixed sent text remaining in the terminal input field.

<details>
<summary>日本語のリリースノート</summary>

- HTML Mode をフリーフォームデザインに刷新
- HTML Mode のツールバーを固定表示（最大化時・インライン表示の両方）
- ターミナル入力欄にプログラム送信後の入力が残る問題を修正

</details>

## v4.11.0 — 2026-05-29

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Added status sorting to the task list and PWA search.
- Improved workspace selection for master tasks.
- Added folder creation to the directory picker.
- Improved performance by sharing the Codex Visual app server across tasks.
- Added per-agent defaults for approval mode.
- Improved task status detection in Cursor.

<details>
<summary>日本語のリリースノート</summary>

- タスクリストにステータスソートを追加（PWA では検索にも対応）
- マスタータスクのワークスペース選択を統合
- ディレクトリピッカーでフォルダを新規作成できるように
- Codex Visual の app-server を複数タスクで共有しパフォーマンスを改善
- 承認モードの初期値をエージェントごとに設定できるように
- Cursor のタスクステータス検出を改善

</details>

## v4.10.0 — 2026-05-24

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Added Cursor CLI as an agent.
- Improved the agent selector on the task-creation screen and restored default-agent selection.
- Improved agent icon presentation.
- Fixed chat scroll tracking, Cockpit model-selector stacking, AVIF image attachments, Cursor CLI status restoration, and Master task directory behavior.

<details>
<summary>日本語のリリースノート</summary>

- Cursor CLI エージェントに対応
- タスク作成画面のエージェント選択 UI を改善（デフォルトエージェント選択を復活）
- エージェントアイコンの UI を整理
- 複数のバグ修正（チャットスクロールの追従、Cockpit モデルセレクタの重ね順、AVIF 画像添付、Cursor CLI のタスクステータス復元、マスタータスクのディレクトリ挙動）

</details>

## v4.9.2 — 2026-05-21

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Fixed Visual task completion detection, Claude usage retrieval, the file-change diff panel, and HTML Mode code-block display.

<details>
<summary>日本語のリリースノート</summary>

- 複数のバグ修正（Visual タスクの完了判定、Claude 使用量取得、ファイル変更差分パネル、HTML Mode コードブロックの表示など）

</details>

## v4.9.1 — 2026-05-21

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Changed Gemini agents to Antigravity throughout the app.
- Added descriptions to Cockpit Ask choices.
- Added free-form input alongside multi-select Cockpit Ask questions.
- Improved Cockpit Ask UI and selection controls.
- Fixed Antigravity history and usage dashboards.

<details>
<summary>日本語のリリースノート</summary>

- Gemini エージェントを Antigravity に完全移行
- Cockpit ask の選択肢に説明を表示できるように
- Cockpit ask の複数選択質問で自由記入も併用可能に
- Cockpit ask の UI と選択操作を改善
- Antigravity の履歴・使用量ダッシュボードを修正

</details>

## v4.9.0 — 2026-05-20

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Added Antigravity CLI by integrating the Gemini agent as Antigravity.
- Added multi-select Cockpit Ask questions and Shift+Enter for free-form input.
- Added a task-specific terminal to the right side panel.
- Added Cmd+J and Ctrl+J shortcuts for the terminal and right side panel.
- Added QR-code configuration for PWA connections.
- Improved per-task retention and restoration of right-side-panel state.

<details>
<summary>日本語のリリースノート</summary>

- Antigravity CLI に対応（Gemini エージェントを Antigravity として統合）
- Cockpit ask が複数選択質問に対応、自由記入で Shift+Enter が使えるように
- 右サイドパネルにタスク専用ターミナルを追加
- 右サイドパネルにショートカットキー（Cmd-J: ターミナル開閉、Ctrl-J: 右パネル開閉）を追加
- PWA との接続を QR コードで設定可能に
- 右サイドパネルの状態をタスクごとに保持・復元

</details>

## v4.8.1 — 2026-05-19

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Improved long-press behavior for PWA tasks.
- Improved PWA task display width.
- Improved Autorun badge display by simplifying it.
- Fixed child-task rail scrolling, duplicate Git summaries, and long inline-code wrapping in the PWA.

<details>
<summary>日本語のリリースノート</summary>

- PWAでタスクを長押しした時の動作を改善
- PWAでのタスク表示幅を最適化
- 自動実行バッジ表示を簡素化
- PWA の不具合を複数修正（子タスクレールのスクロール、git サマリーの重複表示、長いインラインコードの折り返し）

</details>

## v4.8.0 — 2026-05-18

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Added HTML Mode for rendering assistant responses as HTML and returning button actions to tasks, including in the PWA.
- Added Attention Overview for an overlay summary of tasks that need attention.
- Added Master Agent to guest mode.
- Removed Kanban and Pixel modes.
- Added multiple-question support to Master Agent and Cockpit Ask.
- Added skill picker to PWA terminal mode.
- Added agi-worker to AGI Labo skills.
- Changed Visual Runtime history to paginated loading for large histories.
- Added zoom controls to Settings.
- Improved task display and attention-ranking actions in Overview and Focus modes.
- Improved PWA task layout.
- Improved chat drawing performance.
- Fixed Visual Runtime stalls, completion status, tool approval, history persistence, overlapping headers, and long-URL wrapping.

<details>
<summary>日本語のリリースノート</summary>

- HTML Mode に対応：アシスタントの返答を HTML として描画し、ボタンクリックでタスクにアクションを返せるように（PWA でも利用可能）
- Attention Overview を追加：注目タスクを俯瞰できるオーバーレイ表示
- ゲストユーザーでも Master Agent を利用可能に
- Kanban / Pixel モードを廃止
- Master Agent / Cockpit ask が複数質問に対応
- PWA ターミナルモードにスキルピッカーを追加
- AGI Lab スキルに agi-worker を追加
- Visual Runtime の履歴をページング読み込みに変更し、大量履歴でも快適に
- 設定にズーム調整を追加
- オーバービュー / フォーカスモードのタスク表示と注目ランクのアクションを磨き込み
- PWA のタスクレイアウト改善
- チャット描画パフォーマンスを向上
- その他、複数のバグ修正（Visual ランタイムの固まり・完了状態・ツール承認・履歴永続化・ヘッダーの重なり・長URL折り返しなど）

</details>

## v4.6.0 — 2026-05-11

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Changed the mobile PWA task-creation screen to match Desktop features, including Master Agent switching, file attachments, and skill selection.
- Changed the default display to Focus mode.
- Changed display-mode selection for Terminal and Visual to Settings.
- Removed completed child tasks from the right side panel.
- Improved Claude background-task visualization by excluding regular Bash results, retaining pre-start notifications, and fixing occasional missing completion states.

<details>
<summary>日本語のリリースノート</summary>

- PWA（モバイル）のタスク作成画面を刷新し、デスクトップ版と同等の機能（Master Agent 切替・ファイル添付・スキル選択）に対応
- 表示モードのデフォルトをフォーカスモードに変更
- 表示モード選択（ターミナル / ビジュアル）を設定画面に移動
- 完了した子タスクを右サイドパネルから非表示に
- Claude のバックグラウンドタスクの可視化を強化（通常 Bash 結果の誤検出を除外、起動前に届いた通知の取りこぼしを防止、完了状態が稀に反映されない問題を修正）

</details>

## v4.5.1 — 2026-05-11

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Added Claude Visual background Bash task status and output to composer chips and the log panel.

<details>
<summary>日本語のリリースノート</summary>

- Claude Visual モードで Bash のバックグラウンドタスクを可視化（状態・出力を入力欄のチップとログパネルから確認できるように）

</details>

## v4.5.0 — 2026-05-11

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Added completed tasks to Focus mode attention ranking with bulk deletion.
- Added follow-up messages to completed tasks.
- Improved Focus mode by preserving group expansion and preferring the next task in the same directory after closing a task.
- Added line-number support to file-preview links.
- Fixed the task-name editor position on the task-creation screen.

<details>
<summary>日本語のリリースノート</summary>

- フォーカスモードの注目ランクに完了タスクを表示し、まとめて削除できるように
- 完了したタスクにも続けてメッセージを送れるように
- フォーカスモードのグループ展開状態を保持し、タスクを閉じた後は同じディレクトリ内の次タスクを優先表示
- ファイルプレビューのリンクが行番号に対応
- タスク作成画面のタスク名エディタの表示位置を修正

</details>

## v4.4.3 — 2026-05-08

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Fixed image pasting from the clipboard in Visual mode.
- Added initial Visual-task attachments to chat.
- Improved Visual-mode performance with large diffs or image data.
- Improved the recency score in attention ranking.

<details>
<summary>日本語のリリースノート</summary>

- Visual モードで画像のクリップボード貼り付けが効かない問題を修正
- Visual タスクの初期添付ファイルがチャットに表示されるように
- 巨大な diff や画像データで Visual モードの動作が重くなる問題を改善
- 注目ランクの最近度スコアを調整

</details>

## v4.4.2 — 2026-05-06

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Fixed AskUserQuestion answers failing to send in Claude Visual mode.
- Improved stability of equal-rank task ordering in attention ranking.

<details>
<summary>日本語のリリースノート</summary>

- Claude Visual モードで AskUserQuestion の回答が正しく送信されない問題を修正
- 注目ランクの同順位タスクの並び順を安定化

</details>

## v4.4.1 — 2026-05-03

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Added task pinning to Focus mode.
- Fixed missing result reports while Codex was idle.
- Fixed duplicate reports during status playback.
- Changed Autorun to run only while AGI Cockpit is open and removed operating-system scheduler registration.

<details>
<summary>日本語のリリースノート</summary>

- フォーカスモードでタスクをピン留めできるように
- Codex がアイドル状態のときに結果が報告されない問題を修正
- ステータス再生時に同じ報告が重複する問題を修正
- 自動実行を AGI Cockpit 起動中のみ動作するように変更（OS スケジューラ登録を廃止）

</details>

## v4.4.0 — 2026-04-30

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Changed the task-creation screen design.
- Added Visual and Terminal mode selection to Autorun.
- Fixed Visual-mode Autoruns failing to start or detect completion correctly.
- Fixed Autorun starting through the operating-system scheduler after AGI Cockpit exited.
- Fixed AGI Cockpit moving to the foreground during Autorun execution.
- Added Autorun badges to Focus mode attention ranking.
- Added links to plugin-provided skill chips in chat.

<details>
<summary>日本語のリリースノート</summary>

- タスク作成画面を刷新
- 自動実行で Visual / Terminal モード選択に対応
- Visual mode の自動実行が正しく起動・完了判定されない問題を修正
- 自動実行が AGI Cockpit 終了後も OS スケジューラから起動してしまう問題を修正
- 自動実行の実行時に AGI Cockpit が前面へ移動してしまう問題を修正
- フォーカスモードの注目ランクに自動実行バッジを表示
- チャット内のプラグイン由来スキルチップをクリック可能に

</details>

## v4.3.1 — 2026-04-30

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Improved visual-chat display and resumption performance with large command output.

<details>
<summary>日本語のリリースノート</summary>

- 大きなコマンド出力を含むビジュアルチャットの表示・再開が重くなる問題を軽減

</details>

## v4.3.0 — 2026-04-30

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Added local voice input to the chat composer when mlx-whisper and ffmpeg are installed.
- Added Anthropic API-key authentication to Claude Visual.
- Improved large-image handling in Codex and Claude image generation and previews.
- Fixed the usage popover remaining black.
- Improved directory display during task creation by abbreviating the home directory as ~.

<details>
<summary>日本語のリリースノート</summary>

- チャット入力欄にローカル音声入力を追加（mlx-whisper と ffmpeg を導入すると利用可能）
- Claude Visual で Anthropic API key 認証を選べるように
- Codex / Claude の画像生成・画像プレビューで大きな画像を扱う際の安定性を改善
- 使用量ポップオーバーが黒いまま表示される問題を修正
- 新規タスク作成時のディレクトリ表示を見やすく（ホームディレクトリを ~ 表示）

</details>

## v4.2.1 — 2026-04-28

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Added first-launch onboarding for Cockpit skill and CLI setup.
- Added task unread-state synchronization between the PWA and Desktop.
- Added clickable file paths in inline code and improved command-line detection.
- Improved the PWA task-details layout.
- Removed horizontal task swiping from the PWA and standardized navigation through the task list.
- Fixed PWA task synchronization status failing to update.

<details>
<summary>日本語のリリースノート</summary>

- 初回起動時に Cockpit スキル / CLI のセットアップを案内するオンボーディング画面を追加
- PWA とデスクトップ間でタスクの未読状態を同期
- インラインコード内のファイルパスをクリック可能に（コマンドライン誤認識も改善）
- PWA タスク詳細画面のレイアウトを改善
- PWA でタスク間の横スワイプ移動を廃止（タスク一覧から戻る動線に統一）
- PWA のタスク同期状態が正しく反映されない問題を修正

</details>

## v4.2.0 — 2026-04-27

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Added image, video, and PDF file previews.
- Added a Finder action to file previews.
- Added collapsible tree previews for JSON files.
- Added a scroll-to-bottom button to chat.
- Improved file-name and path recognition for Unicode characters, spaces, and folder paths.
- Changed the Visual context display.
- Improved attention-ranking display in Focus mode.
- Improved skill-reference display and grouping.
- Fixed Visual agents failing to start with certain command settings.
- Fixed conversation retrieval in Gemini tasks.
- Fixed Codex Visual turn ordering after compaction.
- Fixed slash-command message display.

<details>
<summary>日本語のリリースノート</summary>

- ファイルプレビューで画像・動画・PDF を開けるように
- ファイルプレビューを Finder で表示できるように
- JSON ファイルを折りたたみ可能なツリー形式でプレビュー
- チャット下部にスクロールボタンを追加
- ファイル名・パスの認識を強化（Unicode 文字・スペース・フォルダパスに対応）
- ビジュアル表示のコンテキスト情報を刷新
- フォーカスモードの注目ランク表示を改善
- スキル参照の表示とグルーピングを改善
- ビジュアルエージェントが特定のコマンド設定で起動しない問題を修正
- Gemini タスクで会話が正しく取得できない問題を修正
- Codex のビジュアルでコンパクション後にターン順序がずれる問題を修正
- スラッシュコマンドのメッセージ表示を修正

</details>

## v4.1.3 — 2026-04-27

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Fixed a false “Claude Code Not Found” message during Claude sign-in.

<details>
<summary>日本語のリリースノート</summary>

- Claude にログイン時に「Claude Code が見つかりません」と表示される問題を修正

</details>

## v4.1.2 — 2026-04-26

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Changed Claude Code sign-in to a terminal flow for more reliable authentication.
- Fixed Claude Visual showing incomplete task-wide diffs.
- Fixed Claude Code appearing missing when its configured command included arguments.

<details>
<summary>日本語のリリースノート</summary>

- Claude Code のサインインをターミナル形式に変更し、認証操作を安定化
- Claude のビジュアル表示でタスク全体の差分が正しく表示されない問題を修正
- 引数付きのClaude Codeコマンド設定で、Claude Codeが見つからないと表示される問題を修正

</details>

## v4.1.0 — 2026-04-25

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Added Claude Code and Codex sign-in management to Settings.
- Added immediate sending of the next message while an agent is responding.

<details>
<summary>日本語のリリースノート</summary>

- Claude Code / Codex のサインインを設定画面で管理できるように
- エージェントの応答中でも次のメッセージを「今すぐ送信」できるように

</details>

## v4.0.0 — 2026-04-25

**Type:** major · **Platforms:** Windows, macOS, Linux

- Added Native UI for Codex, Claude, and Gemini with readable tool execution, file diffs, and approvals.
- Changed Native UI to the default while retaining Terminal in Settings.
- Changed the Settings screen design.
- Added cockpit skill installation to Settings.
- Added parallel work on multiple tasks in separate windows.
- Added file diffs and previews to the right side panel.
- Added chat file-name and path links that open previews.
- Added inline Codex image-generation results with one-click download and Finder actions.
- Added a chat font-size setting.
- Added queued messages while an agent responds, persisted per task across restarts.
- Added parent-child result reporting beyond Master Agent tasks.
- Added Native UI for Codex, Claude, and Gemini to the mobile PWA.
- Added authentication to Tailscale access.

<details>
<summary>日本語のリリースノート</summary>

- Codex / Claude / Gemini にネイティブ UI を追加 — ツール実行・ファイル差分・承認などを見やすく表示
- ネイティブ UI をデフォルトに設定（設定でターミナルも引き続き利用可能）
- 設定画面を刷新
- 設定画面から cockpit スキルをインストールできるように
- マルチウィンドウで複数タスクを並行作業できるように
- 右サイドパネルでファイル差分とファイルプレビューを表示
- チャット内のファイル名・パスをクリックするとプレビューが開くように
- Codex の画像生成結果をチャット内にインライン表示、ワンクリックでダウンロード・Finder で表示
- チャットのフォントサイズを設定で変更できるように
- エージェントの応答中でも次のメッセージを予約送信できるように（タスクごとに保存、再起動後も保持）
- マスターエージェント以外にも親子タスクとして結果を報告できるように
- PWA（モバイル）で Codex / Claude / Gemini のネイティブ UI に対応
- Tailscale 経由のアクセスに認証を追加してセキュリティを強化

</details>

## v3.3.0 — 2026-04-18

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Added Japanese and English localization.
- Fixed Claude Agent resume failures.
- Added left and right arrow navigation back to task cards.

<details>
<summary>日本語のリリースノート</summary>

- 多言語対応（日本語・英語）
- Claude エージェントの resume が失敗するバグを修正
- タスクカードの左右矢印ナビゲーションを復活

</details>

## v3.2.1 — 2026-04-15

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Improved attention ranking by grouping child tasks under the Master task.

<details>
<summary>日本語のリリースノート</summary>

- 注目ランクで子タスクをマスタータスクの下にまとめて表示するよう改善

</details>

## v3.2.0 — 2026-04-15

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Added AGI Labo account sign-in through OAuth SSO.
- Changed the first launch after the update to require a one-time sign-in.

<details>
<summary>日本語のリリースノート</summary>

- AGIラボ (agi-labo.com) アカウントでログインできるように（OAuth SSO対応）
- 初回起動時に1度だけ再ログインが必要

</details>

## v3.1.1 — 2026-04-12

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Fixed unread badges reappearing on tasks awaiting confirmation.

<details>
<summary>日本語のリリースノート</summary>

- 確認待ちタスクで未読バッジが再表示されるバグを修正

</details>

## v3.1.0 — 2026-04-11

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Added attention ranking with unread tracking and Focus mode.
- Added a Focus tab and attention panel to the PWA.
- Added origin validation to the PWA API and WebSocket.
- Fixed OpenCode binary support on Windows.

<details>
<summary>日本語のリリースノート</summary>

- 注目ランク機能を追加（未読追跡・フォーカスモード）
- PWAにフォーカスタブと注目パネルを追加
- PWA APIとWebSocketのオリジン検証を追加
- Windowsでのopencodeバイナリ対応を修正

</details>

## v3.0.2 — 2026-04-07

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Added inline Cockpit Agent conversations to the terminal view.
- Fixed Master task detection and the isYou flag in the task list.

<details>
<summary>日本語のリリースノート</summary>

- Cockpit Agentの会話をターミナルビューにインライン表示
- タスクリストのマスタータスク判定とisYouフラグの修正

</details>

## v3.0.1 — 2026-04-07

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Added cockpit as an official task, Autorun, and default-agent option for Master Agent.
- Changed Master Agent help and operations guidance to use consistent cockpit agent options.

<details>
<summary>日本語のリリースノート</summary>

- マスターエージェントの task / autorun / defaultAgent から cockpit を正式に選択可能に
- master 向け help と運用ガイドで cockpit エージェントの選択肢表示を統一

</details>

## v3.0.0 — 2026-04-07

**Type:** major · **Platforms:** Windows, macOS, Linux

- Added Cockpit Agent to the same board as Claude Code, Codex, and Gemini.
- Added Cockpit task creation, conversations, and permission responses to the PWA.
- Improved Cockpit session resumption, task-specific settings, master linkage, and completion processing.

<details>
<summary>日本語のリリースノート</summary>

- Cockpitエージェントを正式追加し、Claude Code・Codex・Geminiと同じボード上で一元管理可能に
- PWAからCockpitタスクの作成・会話・権限応答に対応し、モバイル運用を強化
- Cockpitのセッション再開・タスク別設定・マスター連携・完了処理まわりを安定化

</details>

## v2.15.0 — 2026-03-30

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Changed the Settings panel to a two-column grid.
- Added a shortcut settings dialog for task exit, navigation, and completion keys.
- Changed the AI agent selector to a dropdown.
- Improved terminal color-theme settings with a three-row inline layout.
- Added full-screen media previews to the Ask window.
- Added a confirmation dialog for closing with Cmd+W.
- Fixed the server lifecycle on macOS.

<details>
<summary>日本語のリリースノート</summary>

- 設定パネルを2カラムグリッドレイアウトに刷新
- ショートカット設定ダイアログを追加（タスク終了・ナビゲーション・完了のキーカスタマイズ）
- AIエージェントセレクターをドロップダウンに変更
- ターミナルカラーテーマ設定のUI改善（3行インラインレイアウト）
- askウィンドウにフルスクリーンメディアプレビューを追加
- ⌘Wでの閉じる確認ダイアログを追加
- macOSでのサーバーライフサイクル修正

</details>

## v2.14.0 — 2026-03-26

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Added hover previews to task cards.
- Added links to Ask URLs in the PWA.
- Fixed the header drag area.
- Fixed Master Agent display in Autorun.

<details>
<summary>日本語のリリースノート</summary>

- タスクカードのホバープレビューを追加
- PWA askのURLをクリッカブルに
- ヘッダードラッグ領域の修正
- 自動実行のマスターエージェント表示を修正

</details>

## v2.13.0 — 2026-03-25

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Added image, audio, and video attachments to cockpit ask.
- Added server-side caching to Tailscale device discovery.

<details>
<summary>日本語のリリースノート</summary>

- cockpit askでメディア添付（画像・音声・動画）をサポート
- Tailscaleデバイス検出のサーバーサイドキャッシュを追加

</details>

## v2.12.1 — 2026-03-24

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Changed the in-app API endpoint to api.agi-labo.com.
- Changed release distribution to releases.agi-labo.com.

<details>
<summary>日本語のリリースノート</summary>

- アプリ内のAPI参照先を api.agi-labo.com に切り替え
- リリース配信先を releases.agi-labo.com に更新

</details>

## v2.12.0 — 2026-03-21

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Added file and folder attachments to Terminal.
- Improved the Terminal details header layout.

<details>
<summary>日本語のリリースノート</summary>

- ターミナルにファイル・フォルダ添付機能を追加
- ターミナル詳細ヘッダーレイアウトの改善

</details>

## v2.11.4 — 2026-03-21

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Changed Pixel Office rooms to group by repository.

<details>
<summary>日本語のリリースノート</summary>

- PixelOfficeの部屋をリポジトリごとにグループ化

</details>

## v2.11.3 — 2026-03-20

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Changed Cockpit tasks to group by repository.

<details>
<summary>日本語のリリースノート</summary>

- Cockpitタスクをリポジトリごとにグループ化

</details>

## v2.11.2 — 2026-03-20

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Added Cockpit server switching to the PWA.
- Added a device-discovery cache to the remote-access panel.

<details>
<summary>日本語のリリースノート</summary>

- PWAにCockpitサーバー切替機能を追加
- リモートアクセスパネルにデバイス検出キャッシュを追加

</details>

## v2.11.1 — 2026-03-19

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Added automatic Tailscale network-device discovery to the remote-access panel.

<details>
<summary>日本語のリリースノート</summary>

- リモートアクセスパネルにTailscaleネットワークデバイス自動検出を追加

</details>

## v2.11.0 — 2026-03-19

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Fixed terminal scroll jumps.
- Changed the update notification position to the left of the toolbar icon.
- Fixed status handling for resumed tasks.
- Improved PWA task details with larger buttons and automatic text-area resizing.
- Added an exit confirmation dialog to prevent accidental app closure.
- Fixed PWA WebSocket reconnection recovery.

<details>
<summary>日本語のリリースノート</summary>

- ターミナルのスクロールジャンプを修正
- アップデート通知をツールバーアイコンの左側に移動
- 再開タスクのステータスハンドリングを修正
- PWAタスク詳細の操作性を改善（ボタン拡大・テキストエリア自動リサイズ）
- アプリ誤終了防止の終了確認ダイアログを追加
- PWA WebSocket再接続復旧の修正

</details>

## v2.10.0 — 2026-03-18

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Added an Ask tab to the PWA and improved mobile responses to pending confirmations.
- Improved Ask context by showing the task title and starting-directory name.
- Improved Cockpit CLI runtime discovery so Ask and Autorun commands work outside Master Agent shells.
- Changed PWA Autorun tasks to use the regular task list and match the Desktop Kanban layout.

<details>
<summary>日本語のリリースノート</summary>

- PWAにask確認タブを追加し、保留中の確認リクエストへモバイルから応答可能に改善
- askダイアログにタスクタイトルと起動ディレクトリ名を表示し、確認内容の文脈を強化
- cockpit CLIがruntime情報を自動解決するようになり、master agent外のshellからask/autorun系コマンドを実行可能に改善
- PWAでも自動実行タスクを通常タスク一覧へ統合し、desktop Kanbanと表示構成を統一

</details>

## v2.9.1 — 2026-03-18

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Fixed the macOS menu bar becoming unresponsive while the Ask dialog was open.

<details>
<summary>日本語のリリースノート</summary>

- askダイアログ表示時にmacOSメニューバーが操作不能になるバグを修正

</details>

## v2.9.0 — 2026-03-18

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Changed Autorun tasks from a dedicated right-side list to the main Kanban board.
- Added Autorun badges to running and completed tasks.
- Fixed Claude usage retrieval failing in installed builds because of PATH or the initial trust prompt.

<details>
<summary>日本語のリリースノート</summary>

- 自動実行タスクを右側の専用リストからメインKanbanボードへ統合
- 自動実行タスクに自動実行バッジを追加し、進行中・完了タスク上で識別しやすく改善
- インストール版でClaude usage取得がPATHや初回trust promptの影響で失敗する問題を修正

</details>

## v2.8.0 — 2026-03-18

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Added an on-demand usage popover for Claude, Codex, and Gemini.
- Improved shell-based agent startup by passing prompts safely as arguments.
- Improved Claude usage retrieval and fixed packaged apps failing immediately after startup.

<details>
<summary>日本語のリリースノート</summary>

- オンデマンド使用量ポップオーバーを追加し、Claude/Codex/Gemini の使用量確認に対応
- AIエージェント起動時にプロンプトを引数として安全に渡すようにし、シェル経由の起動を安定化
- Claude usage 取得フローを安定化し、packaged app で起動直後に失敗する問題を修正

</details>

## v2.7.1 — 2026-03-18

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Fixed Claude usage retrieval ending immediately in installed builds.

<details>
<summary>日本語のリリースノート</summary>

- インストール版でClaude usage取得が即終了する問題を修正

</details>

## v2.7.0 — 2026-03-18

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Changed the usage display to a toolbar popover.
- Changed usage retrieval to on-demand and removed periodic polling.
- Added detailed usage display for Claude, Codex, and Gemini.

<details>
<summary>日本語のリリースノート</summary>

- 使用量表示を右上ツールバーのポップアップUIに刷新
- 使用量取得をオンデマンド化し、定期ポーリングを廃止
- Claude / Codex / Gemini の詳細 usage 表示を追加

</details>

## v2.6.0 — 2026-03-17

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Added task and autorun subcommands to Cockpit CLI.
- Added task creation, listing, details, completion, deletion, renaming, and remote operations to cockpit task.
- Added creation, updating, deletion, toggling, and immediate execution to cockpit autorun.

<details>
<summary>日本語のリリースノート</summary>

- cockpit CLIにtask/autorunサブコマンドを統合
- cockpit task: タスクの作成・一覧・詳細・完了・削除・リネーム・リモート操作に対応
- cockpit autorun: 定期実行タスクの作成・更新・削除・トグル・即時実行に対応

</details>

## v2.5.0 — 2026-03-17

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Added real-time user confirmations from agents through cockpit ask.
- Added choices and free-form input to the always-on-top floating window.
- Added dynamic window sizing based on content.

<details>
<summary>日本語のリリースノート</summary>

- cockpit ask: エージェントからユーザーへのリアルタイム確認機能
- 常に最前面に表示されるフローティングウィンドウで選択肢・自由入力に対応
- コンテンツ量に応じたウィンドウの動的サイズ調整

</details>

## v2.4.2 — 2026-03-16

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Fixed names not carrying over to tasks created by Autorun.

<details>
<summary>日本語のリリースノート</summary>

- 自動実行で作成されたタスクに名前が引き継がれないバグを修正

</details>

## v2.4.1 — 2026-03-10

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Fixed orphan Pixel Office characters not being assigned to rooms.

<details>
<summary>日本語のリリースノート</summary>

- Pixel Officeで部屋に配属されない孤児キャラクターが発生するバグを修正

</details>

## v2.4.0 — 2026-03-10

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Added remote task control through Tailscale device discovery.
- Added persistent device aliases.
- Improved worktree cleanup.
- Fixed zombie PTY processes after task completion.
- Changed the SyncServer body-size limit.

<details>
<summary>日本語のリリースノート</summary>

- Tailscaleデバイス検出によるリモートタスク制御
- デバイスエイリアスの永続化
- worktree クリーンアップの改善
- タスク完了時のゾンビPTYプロセス防止
- SyncServerのボディサイズ制限調整

</details>

## v2.3.3 — 2026-03-08

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Fixed new-task click handling.
- Changed Pixel Office button placement.

<details>
<summary>日本語のリリースノート</summary>

- 新規タスクのクリックハンドリング修正
- Pixel Officeボタンの配置変更

</details>

## v2.3.2 — 2026-03-06

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Fixed minor bugs.

<details>
<summary>日本語のリリースノート</summary>

- 軽微なバグ修正

</details>

## v2.3.1 — 2026-03-06

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Fixed minor bugs.

<details>
<summary>日本語のリリースノート</summary>

- 軽微なバグ修正

</details>

## v2.3.0 — 2026-03-06

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Added Pixel Office, an interactive office view that represents tasks as characters.
- Added initial task status based on agent type.
- Fixed a 32-bit setTimeout overflow that duplicated monthly or longer cron runs.
- Changed idle timeouts by agent type.
- Improved Pixel Office usability, performance, and layout density.

<details>
<summary>日本語のリリースノート</summary>

- Pixel Office UI の統合 — タスクをキャラクターとして可視化するインタラクティブなオフィスビュー
- エージェントタイプに基づく初期タスクステータスの設定
- setTimeout 32bitオーバーフロー修正（月次以上のcronで重複実行が発生する問題）
- エージェントタイプ別のアイドルタイムアウト調整
- Pixel Office の操作性・パフォーマンス・レイアウト密度の改善

</details>

## v2.2.5 — 2026-03-04

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Fixed duplicate Autorun triggers after app restarts or operating-system resume.

<details>
<summary>日本語のリリースノート</summary>

- アプリ再起動・OS復帰時に自動実行が重複発火する問題を修正

</details>

## v2.2.4 — 2026-03-04

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Added an execution lock to prevent infinite Autorun spawning.
- Improved Autorun enabled checks, lock safety, and one-time cleanup.
- Fixed an execution-lock leak after a manual kill.
- Added a CLI installation button to the Settings panel.

<details>
<summary>日本語のリリースノート</summary>

- 自動実行の無限スポーン防止（実行ロックの導入）
- 自動実行のenabled チェック・ロック安全性・once タイプのクリーンアップを強化
- 手動キル時のロックリーク修正
- 設定パネルにCLIコマンドインストールボタンを追加

</details>

## v2.2.3 — 2026-02-28

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Improved and fixed minor issues.

<details>
<summary>日本語のリリースノート</summary>

- 軽微な改善・修正

</details>

## v2.2.2 — 2026-02-28

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Fixed startup freezes with many sessions by making getGitInfo asynchronous and removing countPathLines.
- Added per-agent terminal color-theme settings.

<details>
<summary>日本語のリリースノート</summary>

- 多数のセッションがある場合の起動フリーズ修正（getGitInfoの非同期化、countPathLinesの除去）
- エージェントごとのターミナルカラーテーマ設定を追加

</details>

## v2.2.1 — 2026-02-18

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Improved and fixed minor issues.

<details>
<summary>日本語のリリースノート</summary>

- 軽微な改善・修正

</details>

## v2.2.0 — 2026-02-18

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Changed internal structure and version organization.

<details>
<summary>日本語のリリースノート</summary>

- 内部リファクタリングとバージョン整理

</details>

## v2.1.0 — 2026-02-18

**Type:** minor · **Platforms:** Windows, macOS, Linux

- Added CRUD prompt templates for Master Agent.
- Added template-variable chips and required indicators.
- Added a task-server watchdog and automatic restart flow.
- Fixed weekday plist generation for macOS launchd cron schedules.
- Removed task-server token authentication and standardized port 19280.
- Changed the settings version check to be non-blocking.
- Improved terminal snapshots by optimizing the dirty flag.
- Added an independent task-server port for development mode.

<details>
<summary>日本語のリリースノート</summary>

- マスターエージェント向けプロンプトテンプレート機能（CRUD対応）
- テンプレート変数チップの表示と必須インジケーター
- タスクサーバーのwatchdogと自動再起動フロー
- macOSのlaunchd cron曜日指定のplist生成修正
- タスクサーバーからトークン認証を廃止、固定ポート19280に統一
- 設定のバージョンチェックをノンブロッキング化
- ターミナルスナップショットのdirtyフラグ最適化
- 開発モード用の独立タスクサーバーポート

</details>

## v2.0.14 — 2026-02-16

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Fixed the terminal loading spinner continuing with empty history or a disconnected WebSocket.
- Added a loading spinner while the PWA retrieves terminal data.

<details>
<summary>日本語のリリースノート</summary>

- 空の履歴やWebSocket切断時にターミナルのローディングスピナーが止まらなくなるバグを修正
- PWAでターミナルデータ取得中にローディングスピナーを表示

</details>

## v2.0.13 — 2026-02-14

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Added --directory and --name filters to cockpit task list.
- Added task-delegation guidance to Master Agent AGENTS.md.

<details>
<summary>日本語のリリースノート</summary>

- task list コマンドに --directory / --name フィルターオプションを追加
- マスターエージェントのAGENTS.mdにタスク委任ガイドラインを追記

</details>

## v2.0.12 — 2026-02-14

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Fixed Ctrl+V paste support and nested Claude Code detection.
- Added Windows cloud-signing hooks and signature preflight and verification scripts.
- Fixed Windows terminal PATH resolution and the app icon.

<details>
<summary>日本語のリリースノート</summary>

- Ctrl+V ペーストサポートとネストされたClaude Code検出の修正
- Windowsクラウド署名フックと署名プリフライト/検証スクリプト
- WindowsターミナルのPATH解決とアプリアイコンの修復

</details>

## v2.0.11 — 2026-02-12

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Improved Windows support comprehensively.
- Fixed Windows PATH handling by using EncodedCommand to avoid cmd.exe quoting issues.
- Improved tool detection by reading the Windows PATH from the registry.
- Added a guard against duplicate Autorun execution.

<details>
<summary>日本語のリリースノート</summary>

- 包括的なWindows対応の改善
- Windows PATH修正（EncodedCommandによるcmd.exeのクォート問題回避）
- レジストリからWindowsのPATHを取得して確実にツールを検出
- 自動実行の重複実行防止のガードを追加

</details>

## v2.0.7 — 2026-02-11

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Added Master Agent support to Autorun.
- Added an isYou marker to the task list.
- Changed Windows Terminal to PowerShell.

<details>
<summary>日本語のリリースノート</summary>

- 自動実行でのマスターエージェントサポート
- task list に isYou マーカーを追加
- WindowsターミナルをPowerShellに切り替え

</details>

## v2.0.6 — 2026-02-11

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Added npm, pnpm, and cargo to the Windows Terminal PATH.
- Added safeStorage for ARM64 Windows.

<details>
<summary>日本語のリリースノート</summary>

- WindowsターミナルのPATHにnpm/pnpm/cargoを追加
- ARM64 WindowsのsafeStorageリリース

</details>

## v2.0.4 — 2026-02-11

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Added a skills panel and folder skill badges.
- Added a skill-details dialog with SKILL.md display and deletion.
- Fixed Windows agent-version detection.
- Removed the Python 3 dependency from the Master Agent script and added a Windows .cmd wrapper.
- Added Windows SystemSounds support for notification sounds.
- Improved Windows support for __dirname paths, status watchers, and hook integration.

<details>
<summary>日本語のリリースノート</summary>

- スキルパネルとフォルダスキルバッジの追加
- スキル詳細モーダル（SKILL.md表示・削除機能）
- Windowsエージェントバージョン検出の修正
- masterAgentスクリプトからpython3依存を除去、Windows用.cmdラッパー追加
- 通知サウンドのWindows対応（SystemSounds）
- 包括的なWindows対応（__dirnameパス・ステータスウォッチャー・フック統合）

</details>

## v2.0.3 — 2026-02-08

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Changed Master Agent commands to use relative paths.

<details>
<summary>日本語のリリースノート</summary>

- マスターエージェントのコマンドを相対パスに統一

</details>

## v2.0.2 — 2026-02-08

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Added a sound when status changes to waiting_confirmation.
- Added an on/off notification-volume setting.
- Added a child-task panel to the Master Agent terminal dialog.
- Removed temporary directories from the workspace list.
- Fixed blank terminals for completed tasks.

<details>
<summary>日本語のリリースノート</summary>

- waiting_confirmationステータス変更時のサウンド通知
- 通知音量設定（ON/OFFトグル）
- マスターエージェントのターミナルモーダルに子タスクパネルを追加
- ワークスペース一覧から一時ディレクトリを除外
- 完了タスクのターミナルが空白になる問題を修正

</details>

## v2.0.1 — 2026-02-07

**Type:** patch · **Platforms:** Windows, macOS, Linux

- Fixed duplicate report-back notifications to the parent Master Agent.
- Changed image delivery to child tasks to reset lastNotifiedStatus.

<details>
<summary>日本語のリリースノート</summary>

- 親マスターへのreport-back通知の重複を修正
- 子タスクへの画像送信時にlastNotifiedStatusをリセット

</details>

## v2.0.0 — 2026-02-07

**Type:** major · **Platforms:** Windows, macOS, Linux

- Added simultaneous management of multiple Master Agents on the Kanban board.
- Added Gemini CLI as an agent type.
- Added guest mode.
- Added report-back notifications for Master Agent.
- Added abbreviated task IDs.
- Added Master configuration management to Cockpit CLI.
- Added persistent cross-session notes through memory.md.
- Added per-agent Kanban card label colors.
- Improved task creation with directory selection and description input.
- Changed Master, task, and Autorun navigation to separate sections.
- Added automatic default-agent selection during task creation.

<details>
<summary>日本語のリリースノート</summary>

- マルチマスターエージェント対応 — 複数のマスターをKanbanボード上で同時管理
- Gemini CLIをエージェントタイプとして追加
- ゲストモード対応
- マスターエージェントのreport-back通知機能
- 短縮タスクID表示
- Cockpit CLI（./cockpit）によるマスター設定管理
- memory.mdによるセッション横断の永続メモ
- エージェント別のKanbanカードラベルカラー
- タスク作成UXの改善（ディレクトリ選択・説明入力）
- マスター/タスク/自動実行のナビゲーション分離
- タスク作成時のデフォルトエージェント自動適用

</details>

