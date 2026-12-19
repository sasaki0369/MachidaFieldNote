まちだフィールドノート Ver.1.3 - Google限定ログイン・Realtime Database版

【変更点】
今回提供された接続先：
https://machidafieldnote-default-rtdb.asia-southeast1.firebasedatabase.app/
Firebase AuthenticationとRealtime Databaseのみ使用します。FirestoreとCloud Storageは不要です。
Ver.1.1の全主要機能、513箇所・シェアサイクル187箇所、端末内保存とJSONバックアップを維持しています。

【Firebase Consoleの設定】
1. Authentication → ログイン方法 → Google → 有効。プロジェクトのサポートメールを選んで保存。
   メール／パスワードは無効にしてください（他のアプリがこのFirebaseプロジェクトを共有する場合は影響を確認）。
   Googleアカウントの登録は初回ログイン時にFirebaseが処理します。Usersで事前作成しません。
   Authentication → Settings → 承認済みドメインでアプリの公開先を確認してください。
2. Realtime Database：上記URLのデータベースを選択。ルールタブに同梱の database.rules.json の全内容を貼り付けて公開。
   Googleログイン・メール確認済み・sasaki0369@gmail.com・本人のUID の全条件を満たす場合のみ許可。
   他アカウントはアプリからログアウトさせ、データベース側でも全アクセスを拒否します。
   Firebase Authenticationの標準Googleプロバイダは他アカウントの認証ユーザー作成自体を防止しません。データへのアクセスはルールで拒否します。
   別アプリのデータも同一DBに保存されている場合は、既存ルールと統合してから公開してください。
3. Hosting：同梱のpublicフォルダを公開。
   Firebase CLIを使う場合、ZIPを展開したプロジェクトディレクトリで、公式手順によりFirebase CLIを入れてログイン後：
     firebase deploy --only database,hosting --project machidafieldnote
   コマンドはルールとHostingを本番反映するため、対象と既存公開先を事前に確認してください。
   ルールはConsoleに貼り付けて公開する方法でも構いません。
4. https://machidafieldnote.web.app または https://machidafieldnote.firebaseapp.com （公開された場合の想定URL）でアプリを開く。
   Firebase Hosting以外のHTTPSホスティングも利用できます。
   Android Chromeのホーム画面に追加を利用可能です。
   Storage向けのCORS設定は不要です。Storage・Firestoreの初期化やルール設定も不要です。

【初回ログイン・同期】
1. 以前のバージョンで記録がある場合、先にJSONバックアップを出力してください。
2. 同じ端末・同じブラウザ・同じオリジン（プロトコル・ドメイン・ポート）にVer.1.3を配置すると端末内記録を引き継ぎます。
   異なる端末・URLの場合はJSONバックアップを復元してください。
   Ver.1.1で実際にFirestore/Storageに保存済みの記録は自動移行しません。先にVer.1.1の端末で取得・バックアップし、Ver.1.3で復元してください。
3. 画面上部のクラウド状態、または設定を開いて、「Googleでログイン」を押し、指定アカウントを選択。
   ポップアップが開かない場合はChromeなどの通常ブラウザで開き、Firebase Hostingの https://machidafieldnote.firebaseapp.com では画面遷移ログインも選べます。
   別の公開ドメインを利用する場合は承認済みドメインの追加が必要です。
4. 「同期状態を確認」を選択。「今すぐ同期」で初回保存の確認を行います。
5. 別端末で同じユーザーとしてログインし、「同期状態を確認」→「クラウドから復元」。
6. 初回同期完了後、希望に応じて「活動終了後・編集完了後に自動同期」をオン。
   活動中、編集中、未保存下書きがある場合は同期を保留します。両端末で変更が重なった場合は自動上書きせず、各端末のJSONを保存してから最新にする記録を選びます。
   「前回クラウド版をJSONで取得」も利用可能。復元前の端末データはIndexedDBに退避します。
7. ログアウトしても端末内記録は残ります。端末内記録はクラウド認証なしでも利用できる従来動作です。
8. 旧メール認証で保存済みのデータは、Google認証でUIDが変わる場合は自動移行しません。旧アカウントからJSONバックアップを先に取得し、必要に応じて復元してください。

【保存方式と使用量】
fieldnoteUsers/{uid}/head : 現在・前回の同期指標（トランザクション更新）
fieldnoteUsers/{uid}/snapshots/{revision}/meta, /chunks/c0, c1... : 調査情報・訪問・ノート・研究・活動計画等のスナップショット（gzip可能、Base64分割）
fieldnoteUsers/{uid}/media/{sha256}/meta, /chunks/c0, c1... : 写真・音声のデータURLを最大512Ki文字に分割保存
同じ添付ファイルは再アップロードしません。現在版と1世代前のスナップショットを保持し、古い版の削除はベストエフォートです。添付データは過去版復元を考慮して自動削除しないため、長期運用では使用量をご確認ください。
写真・音声を含めすべてRealtime Databaseに格納するため、Base64による容量増があります。大きな音声ファイルや多数の写真は通信量・DB容量を消費します。定期的なバックアップと使用量管理を推奨します。
公式料金：無料Sparkプランには保存1GB、ダウンロード10GB/月の無料枠があります。Blazeでは超過料金があり得ます。最新料金を確認してください。
https://firebase.google.com/docs/database/usage/billing
https://firebase.google.com/pricing
個別アップロードは分割してRealtime Database SDKの単一書込み上限を回避します。

【検証と注意】
公式Realtime Database URLを設定済み。模擬バックエンドで、初回同期、分割データの再結合、同じ添付の重複回避、別端末復元、ハッシュ検証、旧世代削除、同時更新時の競合検出をテストしました。
セキュリティルールはJSONと短い条件式に分割した構造を検証済みですが、Firebaseの本番ルール公開・実際のログイン・読み書き・Hosting公開・Android実機動作は未確認です。
ルール公開後、実際に少量の調査記録を登録し、別ブラウザで復元できることを確認してから本格利用してください。
通信圏外でも端末保存を利用します。クラウド同期中にネットワークが切断された際は復帰まで待機することがあります。
データに写真の写り込み・GPSなどの個人情報が含まれ得ます。Googleアカウントの認証と本人UIDルールを維持してください。
