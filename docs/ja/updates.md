<!-- Generated from tempi-tech/AGICockpit — do not edit directly. -->

# AGI Cockpitを更新する

Windows、macOS、LinuxでAGI Cockpitの更新を確認・適用し、失敗した場合に更新状態と診断ログを確認する手順です。

> AGI Cockpit 5.7.7で2027-01-01に確認済み。 [公式ドキュメントを表示](https://agi-labo.com/tools/cockpit/docs/updates)

AGI Cockpitの更新方法は配布形式によって異なります。この手順では、現在の環境に合う更新方法を確認し、更新後の状態を確かめます。

AGI Cockpit本体と外部エージェントCLIは別々に更新します。「設定」→「更新」の「エージェント CLI」を開くと、Claude、Codex、Antigravity、Cursor、Qoder、Grok Build、Muse Codeのインストール済み版と最新版を比較できます。「確認」は対象エージェントの状態を再取得します。更新コマンドが分かる場合、「CLI を更新」はホスト上でそのコマンドをバックグラウンド実行しますが、AGI Cockpit本体は更新しません。「出力を見る」で進行状況を確認し、入力も送れます。出力画面を閉じても処理は続き、「止める」で中止できます。CLIの処理コマンドと順番待ちについては[エージェントとモデル](https://agi-labo.com/tools/cockpit/docs/agents-and-models#エージェントcliのバージョンと更新状況を確認する)を参照してください。読み取り専用のCLI操作は`cockpit setup agent status <agent>`です。

## 1. 更新方法を確認する

画面左下のアップデート通知、またはアプリメニューの「更新」を開きます。CLIでは次のコマンドで現在の更新能力と状態を確認できます。

```bash
cockpit update status
```

| 環境 | 更新方法 |
| --- | --- |
| macOSパッケージ版 | Cockpitが更新を確認、ダウンロード、インストールする |
| Linuxパッケージ版 | Cockpitで更新を確認し、AppImageまたは`.deb`を手動で入れ替える |
| Windows Store版 | Microsoft Storeで更新する |
| 開発版または未対応ビルド | 配布ページから対応するパッケージを確認する |

## 2. 更新を適用する

macOSでは、更新のダウンロード完了後に画面の案内から再起動してインストールします。CLIから実行する場合は、更新のダウンロードを待ってから、実行中タスクが終了することを確認してインストールします。

```bash
cockpit update check --wait-download
cockpit update install --confirm
```

`cockpit update install --confirm`が成功するとAGI Cockpitが再起動し、実行中のすべてのタスクが終了します。実行中・順番待ちのエージェントCLIのインストール・更新も止まります。

更新でクルーの作業が途切れた場合、既定では次回起動後にCockpitが一度だけ続きを依頼します。承認待ちや回答待ちの作業は対象外です。詳しい条件と設定は[クルーの働き方](https://agi-labo.com/tools/cockpit/docs/crew-work)を確認してください。

macOSパッケージ版では、ダウンロード済みの更新に「停止後に更新」を選ぶと、実行中のタスクとFleet Runがなくなり、エージェントCLIのインストール・更新も実行中・順番待ちでなくなった時点でインストールを開始できます。CLIでは次を使います。

```bash
cockpit update install-when-idle
cockpit update cancel-install-when-idle
```

予約は現在のアプリセッションだけに保持され、AGI Cockpitを再起動すると解除されます。タスクとFleet Runが実行中でなく、CLI処理も実行中・順番待ちでなければ、予約後すぐにインストールへ進む場合があります。確認待ち、Ask待ち、または一時停止中のFleet Runは開始を妨げません。インストールが始まると、待機中を含むすべてのタスクが終了します。実行中件数と予約状態は`cockpit update status`の`scheduledInstall`で確認し、開始前なら画面または`cancel-install-when-idle`で取り消せます。この予約は自動インストールに対応するmacOSパッケージ版だけで利用できます。

Linuxでは「手動で更新」または更新通知から表示言語に合うダウンロードページを開き、現在のCPUアーキテクチャに合うAppImageまたは`.deb`へ更新します。Windows Store版では更新確認の案内からMicrosoft Storeアプリを開けます。StoreのライブラリからAGI Cockpitを更新してください。

Windows Store版は、更新後に起動し直せるようWindowsへ再起動を登録します。再起動はWindowsが制御します。開き直されない場合はスタートメニューから起動し、バージョンを確認してください。実行中の全タスクのプロセスが復元されるわけではありません。

### スマートフォンから更新する

有効なAGIラボ会員資格でリモートアクセスを利用し、認証済みPWAの上部にある接続先から「ホストのアップデート」を開きます。ホストのバージョン、箇条書きの変更内容、ダウンロード状況を確認できます。macOSパッケージ版のホストはダウンロード完了後に自動インストールできます。「今すぐアップデート」はホストの再起動と実行中の全タスクの終了を伴い、実行中・順番待ちのCLI処理も止めるため、別途確認が必要です。

ダウンロード完了後に「停止後に更新」を選ぶと、実行中のタスクとFleet Runがなくなり、エージェントCLIのインストール・更新も実行中・順番待ちでなくなった時点でインストールするよう予約できます。PWAには開始を妨げている現在の件数が表示され、インストール開始前なら予約を取り消せます。予約は現在のセッションだけに保持され、ホストの再起動で解除されます。入力待ちまたはAsk待ちのタスクと、一時停止中のFleet Runは開始を妨げず、インストールが始まるとすべてのタスクが終了します。

再起動後はPWAが自動再接続を試みます。Linuxのホストはホスト上で手動インストールし、Windows Store版のホストはMicrosoft Storeから更新します。詳しい手順と接続条件は[リモートアクセス](https://agi-labo.com/tools/cockpit/docs/remote-access)を参照してください。

### 再起動後に利用規約が表示された場合

v5.0.0から、2026年11月26日改定の利用規約への同意を求めます。別の規約の版を必要とする更新でも、再び同意を求めます。同意を保存するまで通常動作は始まりません。初めてインストールした場合は、パソコンのAGI Cockpitのメイン画面で同意してください。

以前の版に同意済みで、新しい版への同意待ち（`new_version`）となり、リモートアクセスを有効にしていたパソコンでは、オーナー本人としてサインイン済みのペアリング済み端末から、PWAで日本語・英語の規約を読み、明示的に同意できます。同意専用の画面は保存済みの接続範囲・ポート・HTTPSを使います。Connectは対象外で、新しいペアリング、サインイン、通常のAPIやWebSocketは利用できません。パソコンまたはペアリング済み端末で同意すると専用の接続口を閉じ、通常起動へ進み、PWAが再接続します。オーナーの確認や保存済みの接続設定を利用できない場合は、パソコンの画面で同意してください。CLIからは同意できません。更新前のCLIはexit 7を返したり、`terms status`がなかったりします。接続エラーだけで同意が必要とは判断できません。

記録の読み込みや保存に失敗した場合は、ファイルへのアクセスを確認し、「もう一度読み込む」を選びます。同意を保存したのに起動に失敗した場合は、終了してAGI Cockpitを開き直してください。[規約の状態のリファレンス](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/terms)も参照してください。

## 3. 更新結果を確認する

再起動後に「更新」を開くか、`cockpit update status`を実行し、現在の状態と最後のインストール結果を確認します。公開済みの変更は[バージョン履歴](https://agi-labo.com/tools/cockpit/docs/releases)で確認できます。

## 更新できない場合

一時的なネットワークまたはサーバー障害では、Cockpitが更新確認を一度再試行します。それでも失敗する場合は「再試行」または「手動で更新」を選びます。更新データを検証できない場合、Cockpitは自動適用を続けません。

macOSでインストール要求後も5分以内にアプリが終了しない場合は、応答停止を記録してインストール要求を一度だけ再試行します。更新確認、ダウンロード、検証、インストール、再起動の診断ログは`~/.agi-tools/data/cockpit/logs/updater.jsonl`に保存されます。

`cockpit update status`で最後のエラーとインストール結果を確認し、解決しない場合は[Referenceとサポート](https://agi-labo.com/tools/cockpit/docs/reference-and-support)の報告手順に従います。

## 関連ページ

- [`cockpit update` Reference](https://agi-labo.com/tools/cockpit/docs/cockpit-cli/reference/update)
- [Referenceとサポート](https://agi-labo.com/tools/cockpit/docs/reference-and-support)
- [バージョン履歴](https://agi-labo.com/tools/cockpit/docs/releases)
- [AGI Cockpitをインストールする](https://agi-labo.com/tools/cockpit/docs/getting-started)
