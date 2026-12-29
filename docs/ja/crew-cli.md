<!-- Generated from tempi-tech/AGICockpit — do not edit directly. -->

# CLIの入口

クルーに頼んだ時に裏で使われるcockpit crewコマンドを、作る・設定・つなぐ・話せる人と場所・チャットの操作・ミッション・ほかのコンピューターの用途ごとにまとめた地図です。

> AGI Cockpit 5.7.4で2026-12-29に確認済み。 [公式ドキュメントを表示](https://agi-labo.com/tools/cockpit/docs/crew-cli)

クルーを使うのに、コマンドを打つ必要はありません。画面で操作するか、クルーやマスターエージェントに頼めば、エージェントが裏で`cockpit crew`のコマンドを使います。

このページは、その裏で使われるコマンドの地図です。クルーの報告や作業の記録に出てきたコマンドが何をするのかを知りたい時に使います。オプションや結果の形は、最後の[詳しく知る](#詳しく知る)から読めます。

`<crew>`にはクルーのIDか名前を入れます。`crew update`、`crew remove`、接続情報の入力を依頼する`crew connect --secure-input`と`secret request --to crew`では、`cockpit crew list`で調べたIDを`<crewId>`に入れてください。

## 作る・見る

| コマンド | すること | 頼み方の例 |
| --- | --- | --- |
| `cockpit crew list [--archived]` | クルーの一覧。`--archived`でアーカイブ済みだけ | 「クルーの一覧を見せて」 |
| `cockpit crew get <crew>` | 設定と動いている様子。資格情報は返しません | 「経理のクルーの設定を教えて」 |
| `cockpit crew status [<crew>]` | 待っていること、子タスク、Ask、キューを1画面にまとめる | 「いま何を待っているか教えて」 |
| `cockpit crew create --name <name>` | 新しいクルーを作る | 「経理のクルーを作って」 |
| `cockpit crew create --from-task <task-id>` | 今のタスクを、会話を保ったままクルーにする | タスクのメニューの「クルーにする」と同じ |
| `cockpit crew archive <crew>` | 会話とホームを残したまま、クルーを止めて一覧から片付ける | オーナーだけ |
| `cockpit crew restore <crew>` | アーカイブしたクルーを一覧に戻し、前の状態で動かす | オーナーだけ |
| `cockpit crew remove <crewId>` | クルーを削除する。会話ログは消え、ホームはゴミ箱へ移る | オーナーだけ |

## 設定と動かし方

| コマンド | すること |
| --- | --- |
| `cockpit crew update <crewId> ...` | 名前、ハーネス、モデル、承認モード、アカウント、定期確認、稼働時間、動く場所、アイコン、プロフィールの説明、チャットの書き方、作業中の割り込みなどを変える |
| `cockpit crew instructions <crew> --get` | 役割の文（`CREW.md`）を読む。役割を移す前のホームでは`AGENTS.md` |
| `cockpit crew instructions <crew> --set-stdin` | 役割の文（`CREW.md`）を書き換えて、commitする（12,000字まで）。役割を移す前のホームでは`AGENTS.md` |
| `cockpit crew start <crew>`・`stop <crew>` | 起動・停止 |
| `cockpit crew stop <crew> --turn` | 今のターンだけを止める |
| `cockpit crew restart [<crew>]` | メインのセッションだけ新しく始め直す（場所ごとの会話は残る）。認証情報を読めずに止まった接続は読み直し、つながっている接続は切らない |
| `cockpit crew check [<crew>]` | 定期確認で見るものを、まとめて読む |
| `cockpit crew open-home <crew>` | ホームのフォルダを開く |
| `cockpit crew send <crew> --text "..."` | Cockpitの中で、クルーに文を送る |

決まった時刻にクルーへ仕事を頼む時は、`cockpit autorun`を使います。[自動実行](https://agi-labo.com/tools/cockpit/docs/autorun)を見てください。

## チャットにつなぐ

| コマンド | すること |
| --- | --- |
| `cockpit crew setup begin <crew> --platform discord` | つなぐ手順を始める。Slackは`--platform slack`、Chatworkは`--platform chatwork` |
| `cockpit crew connect <crewId> --platform discord --secure-input` | オーナーのCockpitにトークンの入力欄を出す。トークンはエージェントに届かない。ChatworkのAPIトークンは`--platform chatwork` |
| `cockpit crew setup slack <crew>` | Slackのアプリを作る手順を進める |
| `cockpit crew invite-url <crew>` | Discordのサーバーへの招待リンクを出す |
| `cockpit crew setup chatwork <crew> --start` | Chatworkの受け取りをAGIラボに用意する（AGIラボ会員） |
| `cockpit crew setup chatwork <crew> --webhook-url` | ChatworkのWebhookに貼る受け取り用のURLを出す |
| `cockpit crew setup chatwork <crew> --webhook-key-stdin` | Webhookのトークンを渡す |
| `cockpit crew setup chatwork <crew>` | Chatworkの設定がどこまで進んだかを見る |
| `cockpit crew setup owner <crew> --yes <user-id>` | DM（Chatworkではコンタクトの申請）を送った人をオーナーにする |
| `cockpit crew disconnect <crew>` | 接続を外し、資格情報を消す |

`setup chatwork`を使えるのはオーナーの側だけです。クルー自身と、その子タスクからは使えません。

## 話せる人と場所

| コマンド | すること |
| --- | --- |
| `cockpit crew people add`・`remove` | 話せる人を加える・外す |
| `cockpit crew people owner` | オーナーにする・オーナーから外す |
| `cockpit crew pending list`・`approve`・`deny` | 承認待ちの人を見る・許可する・断る |
| `cockpit crew place set`・`remove` | チャンネルでの反応を決める・一覧から外す |
| `cockpit crew place dm`・`other`・`threads` | DM、一覧にないチャンネル、スレッドでの反応を決める |
| `cockpit crew place people add`・`remove` | そのチャンネルだけで話せる人を決める |
| `cockpit crew channels`・`groups` | クルーが見られるチャンネル、ロールやユーザーグループの一覧 |

## チャットの操作

クルー自身が、チャットで返事をする時に使います。

| コマンド | すること |
| --- | --- |
| `cockpit crew reply` | 発言に返事をする |
| `cockpit crew post` | 場所を選んで投稿する。表・グラフ・カード・ボタンも付けられる |
| `cockpit crew edit`・`delete` | クルーの投稿を直す・消す |
| `cockpit crew react` | リアクションを付ける・外す。Chatworkでは使えない |
| `cockpit crew thread` | スレッドを作る・名前を変える。Discordのフォーラムではタグの読み取り・変更と投稿を閉じる・開き直す操作もできる。Chatworkでは使えない |
| `cockpit crew history` | 場所の最近の発言や、リンク先の発言を読む |
| `cockpit crew files [<crew>] --message <message_id>` | Chatwork・Slack・Discordで、`history`で読める発言の添付をこのPCに7日間保存する。1ファイル100MBまで。`--file <name>`で同じ名前のファイルだけを保存する |
| `cockpit crew search` | Discordの過去の発言を、言葉・発言者・期間・場所で探す（[下](#discordの過去の発言を探す)） |
| `cockpit crew threads` | 読めるスレッドの一覧。Chatworkでは使えない |

Discordのバナーは`cockpit crew update <crewId> --banner <画像のパス>`、取り外す時は`--banner none`です。画像の制限と一部だけ反映する場合は[Discordのプロフィールのバナーを変える](https://agi-labo.com/tools/cockpit/docs/crew-chat#discordのプロフィールのバナーを変える)を見てください。

Discordのフォーラムでは、新しい投稿にはフォーラムの場所ID、既存の投稿にはその投稿の場所IDを使います。

```bash
cockpit crew post <crew> --place <forum-place-id> --tag <tag-name> --text "..."
cockpit crew thread tags <crew> --place <post-place-id>
cockpit crew thread tag <crew> --place <post-place-id> --add <tag-name> --remove <other-tag-name>
cockpit crew thread archive <crew> --place <post-place-id>
cockpit crew thread archive <crew> --place <post-place-id> --unarchive
```

複数のタグは`--tag`・`--add`・`--remove`を繰り返して指定できます。正確なタグ名かタグIDを使えます。場所・権限・投稿の再開に関する制限は[Discordのフォーラムのタグと投稿を閉じる操作](https://agi-labo.com/tools/cockpit/docs/crew-chat#discordのフォーラムのタグと投稿を閉じる操作)を見てください。

### Discordの過去の発言を探す

クルーは、Discordの過去の発言を、言葉・発言者・期間・場所を組み合わせて探せます。「先週、共有フォルダの話をしていた発言を探して」のように頼めます。

```bash
cockpit crew search <crew> --query "共有フォルダ" --since 2026-12-01 --until 2026-12-06
cockpit crew search <crew> --author discord:123 --place <place-id> --limit 50
```

- 使えるのはDiscordだけです。ほかのチャットでは`search_not_supported`になります
- 発言者は、`history`の結果にある`author.id`で指定します。`--since`の日時は含み、`--until`の日時は含みません。日付だけの時はUTCの日付です。件数は1〜100で、初めは25です
- サーバーの発言を探すには、クルーのアプリのMessage Content Intentと、「メッセージ履歴を読む」の権限が要ります
- DMは`--place`で指定した時だけ探します。DMでは、新しいほうから500件までを読みます
- 読める範囲は`history`と同じです。オーナーの依頼でないターンでは、読める場所と、依頼した人とのDMだけを探します。検索で読める範囲は広がりません
- オーナーの依頼でないターンで場所を指定しない時は、約50秒以内に結果を返します。時間切れになった時や、途中でDiscordの利用制限や障害に当たった時は、それまでに見つけた発言を`partial: true`で返します。クルーが参加していないアーカイブ済みのスレッドは探しません
- 結果に`partial: true`が付いた時は、探し終えていません。0件でも、その発言がなかったとは限りません。DMでは期間を前にずらし、サーバーでは`--place`や期間で絞ると探し直せます
- 返るのは一致した発言だけです。前後の流れは`history --link`で読みます

## ミッション

| コマンド | すること |
| --- | --- |
| `cockpit crew mission list`・`get` | ミッションの一覧と中身を読む |
| `cockpit crew mission create` | ミッションを作る |
| `cockpit crew mission update` | 今の状況、次の一手、待っていることを書く。止める・再開する |
| `cockpit crew mission log` | 記録を足す |
| `cockpit crew mission end` | 達成または中止で終える |

## ほかのコンピューター

`--host <host>`を付けると、同じTailscaleの持ち主の別のコンピューターのクルーを扱えます。使えるのは`list`、`get`、`status`、`invite-url`、`channels`、`groups`、`send`、`archive`、`restore`、`session list`、`session send`、`session rename`だけです。相手のCockpitのリモートアクセスがオンである必要があります。

| コマンド | すること |
| --- | --- |
| `cockpit crew list --host <host>` | 相手のコンピューターのクルーの一覧 |
| `cockpit crew status <crew> --host <host>` | 相手のクルーの様子 |
| `cockpit crew send <crew> --host <host> --text "..."` | 相手のクルーに文を送る。添付は送れない |

## 誰が使えるか

同じコマンドでも、誰が使うかで、できることが変わります。

- **オーナーの側**（オーナーのタスク、マスターエージェント、Cockpitの外のシェル）は、すべて使えます
- **クルー自身**ができることは、今のターンを誰が始めたかで変わります。断られると`owner_request_required`や`not_allowed_for_crew`が返ります
- **クルーの子タスク**は、自分のクルーを読むことと、文を送ることが中心です。設定は変えられません

詳しくは[安全と、人ごとの扱い](https://agi-labo.com/tools/cockpit/docs/crew-safety)と[複数のクルー](https://agi-labo.com/tools/cockpit/docs/crew-multiple)を見てください。エラーの意味は[困った時](https://agi-labo.com/tools/cockpit/docs/crew-trouble)にあります。

## 詳しく知る

- `cockpit help crew`: クルーのコマンドの正本です。作業の進め方は`cockpit help crew-work`、設定の変え方は`cockpit help crew-settings`、ミッションは`cockpit help crew-missions`にあります
- [クルーのCLIリファレンス](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/crew): `cockpit help crew`と同じ中身をWebで読めます
- [cockpit CLI](https://agi-labo.com/tools/cockpit/docs/cockpit-cli): CLI全体の考え方と、[ほかのコンピューターのクルー](https://agi-labo.com/tools/cockpit/docs/cockpit-cli#ほかのコンピューターのクルーを確認して依頼する)の説明があります

## セッションと記憶を扱う

```bash
cockpit crew update <crewId> --sessions places
cockpit crew session list --crew <crew>
cockpit crew session new --crew <crew> --name 調査 --text "調査を始めて"
cockpit crew session send <session> --crew <crew> --text "続きを進めて"
cockpit crew session rename <session> --crew <crew> --name 調査
cockpit crew session archive <session> --crew <crew>
cockpit crew session restore <session> --crew <crew>
cockpit crew session delete <session> --crew <crew>
cockpit crew session reset <session> --crew <crew>
cockpit crew memory list <crew>
cockpit crew memory get <crew> MEMORY.md
```

`--sessions single`でひとつの会話に戻せます。`session new`には`--sessions places`が必要です。シングルセッションでは最初の発言の有無にかかわらず、`sessions_single`で拒否し、何も作りません。既存のCockpit内だけのセッションは会話を保持し、ほかのセッションコマンドで操作できます。`<session>`はセッションID、`main`、場所ID、一意な場所名です。Cockpit内だけの会話はIDで指定します。セッションの操作はオーナー側かメインセッションから行います。

`session close`は`session archive`の別名として残ります。新しい指示では`archive`を使ってください。一覧にはアーカイブ済みも含み、`closedAt`に代わり`archivedAt`を返します。旧形式の閉じたセッションもアーカイブとして読み込みます。`restore`は一覧に戻すだけで起動しません。`session delete`は元に戻せず、CLIで追加の確認は出ません。実行前にIDと必要な成果を確認してください。メインへのarchive・restoreは`main_session_not_archivable`、deleteは`main_session_not_deletable`で拒否します。始め直す場合は`session reset main`を使います。

削除にはオーナー側の操作、または認証済みのオーナー依頼で動くメインセッションやその印を持つ子タスクが必要です。場所ごと・Cockpit内だけのセッションは`main_session_required`、ほかのクルーのターンは`owner_request_required`になります。子タスクや子孫が実行中・回答待ちなら`session_has_running_children`（409）になり、`data.tasks`にIDと名前を返します。停止確認に失敗すると`crew_failed`（500）で何も削除しません。以前の未確認Codex threadはセッションの始め直し・再開後も追跡し、削除時の停止確認に失敗すれば今のCockpitの稼働中は拒否を保持します。再起動だけで削除可能にはならず、停止とthreadの解放の確認が必要です。[削除範囲と残るデータ](https://agi-labo.com/tools/cockpit/docs/crew-work#セッションをアーカイブ一覧に戻す削除する)を確認してください。

別のコンピューターでは`session list`、`session send`、`session rename`に`--crew <crew> --host <host>`を指定できます。名前の変更には認証済みのオーナー操作、またはオーナーが許可したメインセッションのターンが必要です。アーカイブ・一覧への復元・削除・始め直す操作と共有メモはローカル専用で、`--host`は`host_not_supported`になります。存在しないセッションへの送信は失敗し、メインに代送しません。

一人へのDMは`cockpit crew post <crew> --dm <platform:user-id> --text "..."`で開いて送れます。オーナー側か、認証済みのオーナー依頼のターンで使います。Chatworkでは既存コンタクト、Google Chatでは先にクルーへ話しかけた人に限ります。送れない時は`dm_closed`とサービスの理由が返ります。

## 共有メモを読み書きする

```bash
cockpit crew notes list --crew <crew>
cockpit crew notes add --crew <crew> --text "ほかのセッションに伝える決定"
cockpit crew notes get <note-id> --crew <crew>
cockpit crew notes edit <note-id> --crew <crew> --text "訂正した決定"
cockpit crew notes remove <note-id> --crew <crew>
```

`notes list`のIDで指定し、存在しなければ`note_not_found`になります。1件は300文字までの1行です。編集はID・作成時刻・一覧の位置を保ち、削除しても既に届いた会話の文章は取り消しません。削除の印を含め直近200件を保持します。オーナーとメインはすべてのメモを、ほかのセッションとその印を持つ子タスクはそのセッションのメモだけを変更できます（`note_not_owned`）。クルーのセッションや子タスクは、オーナーの依頼でも自分のクルーのメモだけを扱えます（`forbidden_from_crew`）。すべてローカル専用です。[保存と移行](https://agi-labo.com/tools/cockpit/docs/security-and-data#クルーのセッション削除と共有メモ)も確認してください。

## 別クルーのセッションへ直接送る

ローカルの`session send`は、認証済みのクルーのメイン・ほかのセッション・子タスクから、`crew send`と同じ権限と送信先の検査で送れます。対象セッションは指定したクルーに属する必要があります。存在しなければ`session_not_found`になり、メインには代送しません。受信する`crew_id`と返信先の`session`は、子タスクの親セッションも含め、認証済みの送信元タスクからCockpitが決めます。返信にはそのセッションへの`session send`を使います。返信先IDや本文だけではオーナー権限を得られず、オーナー由来の印は既存の`crew send`の規則に従います。

## 相手のキューにある発言を取り消す

送ったクルーのセッションかその子タスクから、次の順で操作します。別のPCに送った場合は、どちらにも`--host <host>`を付けます。

1. `cockpit crew session withdraw <session> --crew <crew> --list`で、宛先のセッションに残っている自分のクルーの発言を確認します。`crew send`や`crew session send`の結果の`taskId`が`<session>`です。
2. `withdrawable`が`true`の発言を選び、`--list`を`--item <itemId>`に替えて取り消します。`--all`に替えると、操作が相手に届いた時点で取り消せる発言をすべて取り消します。

取り消せるのは、送信待ちか、送信に失敗して届いていないと分かる発言だけです。送信中、配信済み、届いたか不明な発言や、オーナーが編集中または編集済みの発言は残ります。オーナーが自分で削除する場合は、相手のキューを開きます。

## 作業中の別クルーへ割り込む

オーナーの依頼から始まった認証済みクルーのターン、またはその検証済みの印を持つ子タスクは、`cockpit crew send`と`cockpit crew session send`に`--steer`を添えられます。ローカルと`--host`で使えます。それ以外の呼び出しは`owner_request_required`になり、本文にオーナーらしい文を書いても権限は得られません。受信側の「作業中の割り込み」の設定にも従います。

発言は1回だけキューに登録されます。`delivery: "steered"`なら割り込みを確認済みです。相手が停止・再起動・会話の圧縮・送信中、または承認・質問・Askの回答待ちなら、理由を付けてキューに残します。待機中の依頼は取り消さず、同じ発言で割り込みを繰り返しません。`delivery: "uncertain"`や通信エラーでは、再送前に相手の会話とキューを確認します。古いリモート側が明示的に操作を拒否した場合だけ、通常のキュー送信へ1回切り替えます（`unsupported_peer`）。タイムアウトでは代送しません。`task send`では使えません。

送信元のCockpitがオーナー由来のターンを検証します。リモート受信は同一オーナーのTailscaleホストへの既存の信頼と由来の形式確認を使い、元のターンの証明や再送攻撃の防止を独立して行うものではありません。[クルーのリファレンス](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/crew#selective-interruption)も参照してください。

## セッションの実行環境を選ぶ

`cockpit crew session model <session> --agent-type codex --model default --crew <crew>`で、一つのセッションに固有のハーネスとモデルを指定できます。`--effort`で推論レベルを指定します。`cockpit crew session model <session> --inherit --crew <crew>`でクルーの設定に戻せます。`session new`でも`--agent-type`、`--model`、`--effort`を使えます。オーナーの依頼のターン（DMでのオーナーの依頼など）では、場所ごとのセッションとその印を持つ子タスクも、`cockpit crew session model --model <model>`で自分のセッションのハーネス・モデル・推論レベルを変えられます。`<session>`は省くか、そのセッションを指します。ほかのセッション、アカウント、Cockpit内だけのセッション、オーナーの依頼でないターンからは拒否します（`main_session_required`または`owner_request_required`）。人はCockpitやPWAでその会話のモデルを選んで変えられます。これらの操作はローカルのみです。ハーネスを変えると今のターン終了後に新しい会話を始めます。[セッションの動作と権限](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/crew)も確認してください。

## 関連ページ

- [クルーとは](https://agi-labo.com/tools/cockpit/docs/crew-about)
- [安全と、人ごとの扱い](https://agi-labo.com/tools/cockpit/docs/crew-safety)
- [困った時](https://agi-labo.com/tools/cockpit/docs/crew-trouble)
- [cockpit CLI](https://agi-labo.com/tools/cockpit/docs/cockpit-cli)
