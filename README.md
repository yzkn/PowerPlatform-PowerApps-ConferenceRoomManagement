# Goudo

会議室の予約と、当日の利用状況を管理する Power Platform ソリューションです。会議室の端末で入室、退室、延長、中止を操作でき、時間になっても入室がない予約には自動キャンセルの印を付けます。会議室の予定は Microsoft Graph で読み書きし、利用状況は Dataverse に保存します。

![会議室の状態](Images/Screenshots/ConferenceRoomApp_Status01.png)

## 構成

### アプリ

| 名前 | 内容 |
| :--- | :--- |
| ConferenceRoomApp | フロアと会議室の選択、会議室の状態の表示、入室、退室、延長、中止、アクセスログの検索 |
| Reservation | 参加者の空き時間と空いている会議室の検索、会議の登録 |
| GetPresenceApp | ユーザーの在席情報の一覧 |
| GetUsersEventsParallelApp | 複数の会議室の予定をまとめて取得するサンプル |

### クラウドフロー

| 名前 | 起動 | 内容 |
| :--- | :--- | :--- |
| CheckClient | ConferenceRoomApp | モバイル端末かどうかを返す |
| GetRoomDetails | ConferenceRoomApp | 会議室の名前や階を Graph から取得する |
| GetUsersEvents | ConferenceRoomApp | 会議室の予定を Graph から取得する |
| CheckRoomStatus | ConferenceRoomApp | 会議室の状態を判定する |
| UpdateRoomStatus | ConferenceRoomApp | 入室、退室、中止を記録する。開始後の入室と退室では `PatchEvent`、中止では `DeleteEvent` を呼び出し、中止のメールを送る |
| ExtendEvent | ConferenceRoomApp | 終了予定を延ばし、`PatchEvent` を呼び出す |
| WriteLog | ConferenceRoomApp | アクセスログを保存する |
| PatchEvent | 子フロー | Graph で予定の開始か終了を変更する |
| DeleteEvent | 子フロー | Graph で予定を削除する |
| CopyToDataverse | 5 分ごと | 当日の予定を Dataverse の `tEventLog` に登録する |
| CheckAutoCanceled | 10 分ごと | 入室がない予約に自動キャンセルの印を付ける |
| CheckLeft | 10 分ごと | 終了予定を過ぎた会議に退室の時刻を記録する |
| InitializeMConferenceRoom | 毎月 | `mConferenceRoom` の行をすべて削除し、Exchange の会議室の一覧から作り直す |
| InitializeDataverseTables | 手動 | 設定とマスターのテーブルが空のときに、初期値を登録する |
| GetPresences | GetPresenceApp | 在席情報をカスタムコネクタで取得する |
| GetUsersEventsParallel | GetUsersEventsParallelApp | 複数の会議室の予定を並列に取得する |

```mermaid
flowchart LR
  App[ConferenceRoomApp] --> URS[UpdateRoomStatus]
  App --> EE[ExtendEvent]
  App --> Read[GetRoomDetails<br>GetUsersEvents]
  App --> CRS[CheckRoomStatus]
  URS --> PE[PatchEvent]
  URS --> DE[DeleteEvent]
  EE --> PE
  CTD[CopyToDataverse] --> Graph[(Microsoft Graph)]
  PE --> Graph
  DE --> Graph
  Read --> Graph
  CTD --> DV[(Dataverse)]
  URS --> DV
  EE --> DV
  CRS --> DV
```

### テーブル

| 名前 | 内容 |
| :--- | :--- |
| pSetting (`yaa_psetting`) | アプリの設定 |
| pCredential (`yaa_pcredential`) | Graph を呼び出すアプリ登録の資格情報 |
| mConferenceRoom (`yaa_mconferenceroom`) | 会議室のメールアドレス、表示名、地図での位置 |
| mMap (`yaa_mmap`) | フロアの地図 |
| mRoomStatus (`yaa_mroomstatus`) | 会議室の状態の名前と色 |
| mLogLevel (`yaa_mloglevel`)、mSettingType (`yaa_msettingtype`) | ログのレベル、設定の型 |
| tEventLog (`yaa_teventlog`) | 予約ごとの入室、退室、キャンセルの記録 |
| tAccessLog (`yaa_taccesslog`) | アプリのアクセスログ |

### セキュリティロール

| 名前 | 権限 |
| :--- | :--- |
| 会議室管理 利用者 | `pCredential` を除くテーブルの読み取り |
| 会議室管理 管理者 | すべてのテーブルの読み書き |

## 導入

### 1. アプリを Microsoft Entra ID に登録する

[Images/AzureADApp](Images/AzureADApp) の画面を参考にアプリを登録し、クライアントシークレットを作成します。フローが使用する Graph のアクセス許可は次のとおりです。

| 種類 | アクセス許可 | 使用するフロー |
| :--- | :--- | :--- |
| アプリケーション | `Calendars.ReadWrite` | GetUsersEvents、GetUsersEventsParallel、CopyToDataverse、PatchEvent、DeleteEvent |
| アプリケーション | `Place.Read.All` | GetRoomDetails |
| 委任 | `Presence.Read.All` | GetPresences (カスタムコネクタ) |

`Calendars.ReadWrite` のアプリケーション許可は、組織のすべてのメールボックスに及びます。Exchange Online のアプリケーションのロールベースのアクセス制御で、対象を会議室のメールボックスに限定することをお勧めします。

### 2. ソリューションをインポートする

1. [Solutions/ConferenceRoomManagementSolution_1_1_0_0.zip](Solutions/ConferenceRoomManagementSolution_1_1_0_0.zip) を、Power Apps の [ソリューション] でインポートします。
2. 在席情報を使用する場合は、カスタムコネクタ `GetPresenceConnector` にアプリのクライアント ID とシークレットを設定します。

> [!WARNING]
> カスタムコネクタを設定済みの環境に、このパッケージを上書きでインポートすると、保存したシークレットが無効になることがあります。その場合は、シークレットをもう一度設定し、接続を作り直してください。

### 3. 初期値を登録する

1. フロー `InitializeDataverseTables` を実行します。
2. テーブル `pCredential` の 3 行に値を入力します。

    | Key | Value |
    | :--- | :--- |
    | `Goudo/AADApp/ClientID` | アプリケーション (クライアント) ID |
    | `Goudo/AADApp/ClientKey` | クライアントシークレットの値 |
    | `Goudo/AADApp/TenantID` | ディレクトリ (テナント) ID |

3. テーブル `mConferenceRoom` に会議室を登録します。`InitializeMConferenceRoom` を実行すると、メールアドレスだけが登録されます。表示名と地図での位置は、そのあとで入力します。
4. テーブル `mMap` に、会議室がある階ごとに 1 行ずつ、階 (`Floor`)、地図の幅と高さ (`Width`、`Height`)、画像 (`MapImage`) を登録します。行がない階では、会議室を選択できません。

> [!NOTE]
> `InitializeMConferenceRoom` は毎月実行され、入力した表示名と地図での位置も削除します。会議室を手動で管理する場合は、このフローをオフにしてください。

### 4. 利用者に権限を割り当てる

アプリを共有し、セキュリティロール「会議室管理 利用者」を割り当てます。「会議室管理 管理者」は、資格情報を管理するユーザーだけに割り当てます。システム管理者など、すべてのテーブルを読めるロールを持つユーザーも、資格情報を読めます。

## 設定

テーブル `pSetting` の値で、次の動作を変更できます。

| Key | 初期値 | 内容 |
| :--- | :--- | :--- |
| `ConferenceRoomApp/StatusIntervalMinute/InAdvance` | 10 | 開始の何分前から入室できるか |
| `ConferenceRoomApp/StatusIntervalMinute/Waiting` | 10 | 開始から何分入室がないと自動キャンセルにするか |
| `ConferenceRoomApp/TimerIntervalMinute/GraphAPI` | 10 | 予定を Graph から取得し直す間隔 (分) |
| `ConferenceRoomApp/TimerIntervalMinute/Dataverse` | 1 | 会議室の状態を判定し直す間隔 (分) |
| `ConferenceRoomApp/DebugMode` | `true` | 起動時の画面に、アクセスログを開くアイコンを表示するか |

## 資格情報の管理

フローは、資格情報の取得と Graph の呼び出しで入力と出力を保護しています。実行履歴に値は表示されません。

クライアントシークレットは、`pCredential` に暗号化せずに保存されます。Azure Key Vault を使用できる場合は、シークレット型の環境変数に移すことをお勧めします。

## テスト用のソリューション

[Solutions/ConferenceRoomManagementTestSolution_1_1_0_0.zip](Solutions/ConferenceRoomManagementTestSolution_1_1_0_0.zip) には、テスト用のフローだけが入っています。本番環境にはインポートしないでください。3 つのフローはオフの状態でインポートされます。

| 名前 | 内容 |
| :--- | :--- |
| CreateTestSchedules | 1つの会議室にテスト用の予定を 4 件作成する |
| CreateTestSchedulesToAllRooms | すべての会議室にテスト用の予定を 4 件ずつ作成する |
| DeleteTestSchedules | 予定表にある前後の予定を削除する |

> [!CAUTION]
> `DeleteTestSchedules` は、9 時間前から 15 時間後までの予定を、テスト用かどうかを区別せずに削除します。使用する前に、対象の予定表の ID をテスト用の予定表に変更してください。

## 1.0.0.5 からの更新

1. 1.1.0.0 をインポートします。
2. `InitializeDataverseTables` を実行して、`pCredential` の行を作成します。
3. `pSetting` にある `Goudo/AADApp/` で始まる 3 行の値を `pCredential` に移し、`pSetting` の 3 行を削除します。
4. 環境に残っているフロー `Sleep`、`CreateTestSchedules`、`CreateTestSchedulesToAllRooms`、`DeleteTestSchedules` を削除します。
5. 利用者にセキュリティロール「会議室管理 利用者」を割り当てます。

1.0.0.5 では、`pSetting` を読めるアプリの利用者が、クライアントシークレットも読める状態でした。更新のあとで、シークレットを新しいものに交換してください。

### 変更点

- 資格情報を、管理者だけが読めるテーブル `pCredential` に移しました。フローの入力と出力の保護も設定しました
- セキュリティロールを追加しました
- 待機用のフロー `Sleep` をやめ、アプリのタイマーに変更しました
- テスト用のフローを、別のソリューションに分けました
- アイコンや一覧に読み上げ用のラベルとタブの順序を設定し、画面の外にある処理用のボタンにはタブで移動しないようにしました
- アクセスログの期間、レベル、アプリなどでの絞り込みを、最新の 2,000 件に対してではなく、テーブル全体に対して行うようにしました
- 使用していない変数と空の画面を削除しました
- 不足していた接続参照を追加しました。1.0.0.5 の zip は、依存関係の不足でインポートできませんでした

## ソース

[Solutions/src](Solutions/src) と [Solutions/src-test](Solutions/src-test) は、2つのソリューションを `pac solution unpack` の形式に展開したものです。

---

Copyright (c) 2021 YA-androidapp(https://github.com/YA-androidapp) All rights reserved.
