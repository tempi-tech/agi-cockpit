<!-- Generated from tempi-tech/AGICockpit — do not edit directly. -->

# AGI Cockpitをインストールする

Windows、macOS、Linuxに合う配布形式を選び、AGI Cockpitをインストールして初回セットアップを開くまでの手順です。

> AGI Cockpit 5.7.0で2026-12-23に確認済み。 [公式ドキュメントを表示](https://agi-labo.com/tools/cockpit/docs/getting-started)

この手順では、利用するOSに合うAGI Cockpitをインストールし、初回セットアップが表示されるところまで進めます。

## 1. OSに合う配布形式を選ぶ

[AGI Cockpitのダウンロードページ](https://agi-labo.com/tools/cockpit)を開き、利用するOSに合う配布形式を選びます。

| OS | 配布形式 | 対応 |
| --- | --- | --- |
| Windows | Microsoft Store | x64 / arm64 |
| macOS | `.dmg` | Apple Silicon |
| Linux | AppImage / `.deb` | x64 / arm64 |

## 2. AGI Cockpitをインストールする

### Windows

Microsoft StoreでAGI Cockpitを開き、「インストール」を選びます。完了後、スタートメニューまたはStoreから起動します。

### macOS

`.dmg`を開き、AGI CockpitをApplicationsへ移動します。ApplicationsからAGI Cockpitを起動します。

### Linux

AppImageは実行可能にして起動します。`.deb`は利用しているパッケージインストーラーでインストールし、アプリ一覧から起動します。

画面のないLinuxでは、以下のDesktopの初回起動手順の代わりに[ヘッドレスセットアップ](https://agi-labo.com/tools/cockpit/docs/initial-setup)へ進みます。このモードには有効なAGIラボ会員資格が必要です。

## 3. 初回起動を確認する

最初に、このパソコンのAGI Cockpitのメイン画面で利用規約（2026年11月26日改定）を読み、「同意して利用を始める」を選びます。全文は日本語・英語を切り替えられ、同意せず終了することもできます。同意が保存されるまで、タスク、クルー、自動実行、Fleet、Hooks、ターミナル、リモートアクセスは始まりません。

同意後、既存タスクがない状態で起動すると、初回セットアップが開きます。アプリの紹介が表示されたら、インストールは完了です。

続けて[初回セットアップ](https://agi-labo.com/tools/cockpit/docs/initial-setup)で、利用するエージェントとCockpit連携を準備します。

## 関連ページ

- [初回セットアップ](https://agi-labo.com/tools/cockpit/docs/initial-setup)
- [AGI Cockpitを更新する](https://agi-labo.com/tools/cockpit/docs/updates)
- [セキュリティとデータ](https://agi-labo.com/tools/cockpit/docs/security-and-data)
