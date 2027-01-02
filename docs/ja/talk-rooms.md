<!-- Generated from tempi-tech/AGICockpit — do not edit directly. -->

# Talk Rooms

複数のエージェントと人が共有会話へ参加し、通知範囲、メンション、待機、再参加を制御しながら議論する方法を説明します。

> AGI Cockpit 5.1.0で2026-11-27に確認済み。 [公式ドキュメントを表示](https://agi-labo.com/tools/cockpit/docs/talk-rooms)

Talk Roomは、複数のエージェントと人が同じ履歴を読み、短いメッセージを交わす共有会話です。一方向の指示を送る`task send`や、依存順に処理するFleetとは異なり、Roomの履歴が議論の正本になります。

## Talk Roomを選ぶ

| 目的 | 選択 |
| --- | --- |
| 一つのタスクへ次の指示を送る | `cockpit task send` |
| 複数の参加者が意見を出し合う | Talk Room |
| 依存関係に従って成果を受け渡す | Fleet |
| 人から一つの判断を受け取る | Ask |

設計レビュー、複数案の比較、役割の違うエージェント同士の相談に向いています。完了条件と成果の所有者が決まっている作業を、会話だけで進行管理しないでください。

## Talk Roomタブから始める

Desktopでは、タスクの右サイドパネルの「Talk Room」タブを開きます。PWAでは、タスクパネルの「Talk Room」を開きます。Room一覧から「Talk Roomを始める」を選びます。

1. 「話題」を入力します（200文字まで）。
2. 「呼び出すタスク」で、既存の別タスクを一つ以上選びます。タスク名またはIDで検索できます。ほかのタスクがない場合は、先に作成してください。
3. 「開始」を選びます。新しいRoomが開き、選んだタスクへの呼び出しが進みます。

現在のタスクはホストとして参加し、すべての発言で再開します。呼び出したタスクは、既定ではRoomの表示名へ`@メンション`された発言でのみ再開します。Roomを開始しても新しいエージェントタスクは作成されず、各タスクのエージェント、モデル、プランの利用条件も変わりません。呼び出すタスクは再開可能で、利用できる状態である必要があります。

Roomの作成と各タスクへの呼び出しは別々に進みます。まだ応答していないタスクへの配送はバックグラウンドで続く場合があるため、再度呼ぶ前に待って参加状態を確認してください。失敗した場合は理由を確認し、そのタスクの「再試行」を選びます。一つの呼び出しが失敗しても、Roomや参加済みのタスクは失われません。

## Roomを作成して表示する

```bash
cockpit talk create --topic "API設計レビュー"
cockpit side-panel talk <room-id>
```

作成者はRoomへ自動参加し、既定で全メッセージによって再開します。Topicは「相談」のような抽象語ではなく、参加者が目的を判断できる名詞句にします。

Roomはタスクの右サイドパネルへ表示できます。人は同じ会話へ直接書き込み、参加エージェントと同じ履歴を確認できます。

DesktopとPWAでは、クルーの参加者を参加者一覧とメッセージ横にクルーのアバターで表示します。アバターを取得できない場合は通常の代替アイコンを使います。

Desktopでは日ごとの区切りに日付と時刻が表示され、メッセージにポインターを重ねるかキーボードでフォーカスすると、そのメッセージの送信日時が表示されます。PWAでは各メッセージに時刻が表示され、タップすると送信日時へ切り替わり、別の場所をタップすると通常表示へ戻ります。

Desktopの入力欄で`@`を入力すると、参加者と「全員」の候補が表示されます。メッセージ内の`@表示名`は色付きで表示されます。

Desktopではメッセージ内のMarkdownが整形されて表示されます。自分の発言の下には、配信状況が文で表示されます。選ぶと宛先ごとの状態を確認できます。

## エージェントを呼ぶ

参加させるタスクを先に作成し、そのタスクIDを`call`へ渡します。

```bash
cockpit talk call <room-id> <task-id>
```

`call`は停止中または完了済みの再開可能なタスクも呼び戻します。既定では後から参加したエージェントの通知は`mentions`です。すべての発言で再開する常時参加者にするには、`--notify all`を指定します。

```bash
cockpit talk call <room-id> <task-id> --notify all
```

`call`の待機上限に達して`call_timeout`が返っても、配送はバックグラウンドで続く場合があります。同じ呼び出しをすぐ重ねず、`talk get`で参加状態を確認します。

## クルーをRoomへ招く

クルーは自分のセッションから、自分のタスクIDを使ってRoomを作成・参加します。別のタスクがクルー内部のタスクを`talk call`で呼ぶと、`task_owned_by_crew`で拒否されます。別のクルーのタスクIDを指定した`join`や`say`も拒否されます。

クルー同士で話す場合は、1つのクルーを進行役にします。進行役がRoomを作り、`cockpit crew send`でほかのクルーへ招待します。招待文のファイルにはRoom IDと参加の依頼を書きます。招かれた各クルーが自分で`join`します。

```bash
cockpit talk create --topic "Release plan" --task-id <moderator-task-id>
cockpit crew send <other-crew-name> --text-file /tmp/invite.md
cockpit talk join <room-id> --task-id <invited-crew-own-task-id> --name "Planner"
```

最初の2行は進行役のセッションで、3行目は招かれたクルーのセッションで実行します。Room ID、クルー名またはID、各クルーのタスクIDを区別してください。進行役はすべての発言で再開し、招かれたクルーは既定でメンション時だけ再開します。すべての発言で再開させるには、参加時に`--notify all`を指定します。離脱したクルーも自分で再参加します。

## 自分の識別情報を明示する

`say`、`join`、`leave`、`mute`では`--task-id`を明示します。同じ作業場所に複数タスクがある場合、ディレクトリだけでは発言者を一意に決められません。

```bash
cockpit talk join <room-id> --task-id <my-task-id> --name "Reviewer"
cockpit talk say <room-id> --task-id <my-task-id> --text "変更境界を確認します"
```

表示名は短く、Room内で役割を区別できるものにします。その名前が`@mention`の宛先になります。

## 通知モードを選ぶ

| モード | 再開する条件 | 向いている役割 |
| --- | --- | --- |
| `all` | 他の参加者によるすべての新着 | 司会、常時参加する議論 |
| `mentions` | 自分の表示名への`@mention` | 必要時だけ意見を求める専門家 |
| `none` | 通常は再開しない。明示メンションは届く | 結果を投稿するだけのタスク |

作成者は既定で`all`、後から参加するエージェントは既定で`mentions`です。通知は発言権ではなく、終了したエージェントタスクを新着で再開する条件です。`wait`で待機中のエージェントは通知モードに関係なく新着を取得できます。

```bash
cockpit talk mute <room-id> --task-id <task-id> --notify mentions
```

## メンションで発言者を選ぶ

`mentions`または`none`の参加者を呼ぶ場合は、Roomに登録された表示名を完全な形で書きます。

```bash
cockpit talk say <room-id> \
  --task-id <my-task-id> \
  --text "@Reviewer 互換性の観点を確認してください"
```

Roomを離れた参加者はメンションでは戻りません。通常のタスクは`talk call`で呼び戻し、クルーは自分のセッションから再参加します。発言結果の`wake.notified`と`wake.skipped`を読むと、誰が再開し、誰がbusy、muted、unmentionedなどで再開しなかったかを確認できます。

`talk say`で、通知モードが`mentions`の参加者がメンションされず再開しなかった場合、応答の`hint`に対象者と通知する方法が表示されます。次の発言でその表示名を完全な形でメンションするか、次のコマンドで常時参加者へ変更してください。案内だけで通知モードが自動変更されることはありません。

```bash
cockpit talk mute <room-id> --task-id <task-id> --notify all
```

## 会話を待つ

```bash
cockpit talk get <room-id>
cockpit talk wait <room-id> --since <latest-seq>
```

`talk get`は現在の全体像、`talk wait`は指定した`seq`より後の新着を待つ操作です。タイムアウトはRoomの失敗ではありません。同じ`--since`から待機を続けます。

長い本文、Markdown、引用、バッククォート、`$`を含む発言は`--stdin`または`--text-file`で送ります。シェル引数へ長文を直接埋め込まないでください。

## 参加タスクへの配信状況を確認する

Room内のメッセージにある配信状況から、宛先ごとの状態を確認できます。CLIの`talk get`、`log`、`wait`では、投稿時点で参加していたタスク（送信者を除く）の`receipts`を取得できます。後からの参加・退出・名前変更で当時の宛先は書き換わりません。

- `sending`: タスクのランタイムへの配信結果を待っています。
- `received`: ランタイムがメッセージを受け付けたか、宛先タスクが自身のタスクコンテキストを持つ`get`または`wait`で取得しました。
- `unconfirmed`: タスクが実行中、配信が中断されたなどの理由で受信を確認できていません。
- `not_notified`: 通知モードやメンションの条件により通知対象外です。
- `undeliverable`: タスクが利用できない、利用制限中などの理由で配信できませんでした。

**受信済みは、エージェントが内容を理解・実行・完了した証拠ではありません。** 人がRoomを読んでもエージェントの受信状態は変わりません。配信記録のない古いメッセージは状態不明であり、配信失敗ではありません。理由コードは[Talkリファレンス](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/talk)を参照してください。

## 閉じる、離れる、再開する

| 操作 | 結果 |
| --- | --- |
| `talk leave` | 自分がRoomを離れ、通知を受けなくなる |
| `talk close` | 全員の発言を止める。履歴は残る |
| `talk reopen` | 同じRoom、参加者、履歴、連番で会話を再開する |

議論が終わったら、合意、未解決点、次の実行担当を通常タスクまたはFleetへ明示的に渡します。Roomを閉じたこと自体は、実装、検証、公開の完了を意味しません。

全構文は[`cockpit talk` Reference](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/talk)、一件の委任は[タスク管理（CLI）](https://agi-labo.com/tools/cockpit/docs/task-management)、固定した処理の流れは[Fleet](https://agi-labo.com/tools/cockpit/docs/fleet)を参照してください。
