まちだフィールドノート Ver.1.1 - Firebase連携版

【変更点】
・Ver.1.0の513地点と187シェアサイクルステーション、全フィールドワーク機能、端末内IndexedDBを維持。
・Firebase Authentication（メール／パスワード）、Cloud Firestore（同期の管理情報）、Cloud Storage（調査記録・写真・音声）を連携。
・機種変更・PCとの共有、手動同期、自動同期（初回同期後に任意で有効化）、復元、競合確認。
・添付画像/音声はSHA-256で識別し同一アカウント内で重複保存を防止。地点/記録/訪問/調査/活動/計画等のメタデータは圧縮可能なスナップショットで保存。
・新しい版をアップロード後、Firestoreトランザクションで前の版との整合性を検査。競合時は上書きしない。最新と前回のクラウド版は保持。旧版の削除はベストエフォート。
・削除した添付もCloud Storage内に残ることがあります（過去版の復元のため、自動削除を行いません）。失敗時の一時オブジェクトも残り得るので、長期運用では容量を確認してください。
・端末復元前にはIndexedDBへ直前データを退避し、初回や競合時の手動上書きにはバックアップ出力を伴います。

【Firebaseの準備（Firebase Consoleで実施）】
プロジェクト：machidafieldnote
1. Authentication → Sign-in method（ログイン方法）で「メール/パスワード」を有効にします。
2. Authentication → Usersで、自分のメールアドレスとパスワードのアカウントを作成します。
   アプリには一般向けの新規登録機能を付けていません。パスワードを他者に送らないでください。
3. Firestore Databaseでデフォルトのデータベースを作成します（Native モード、保護された設定）。
4. Storageでデフォルトバケット machidafieldnote.firebasestorage.app を有効化します。
   Cloud Storage for FirebaseはBlaze従量課金プランが必要です。無料枠がある場合でも超過料金が発生し得ます。
   使用量アラートや予算を設定し、写真・音声の容量や通信量を確認してください。
5. アプリ専用のセキュリティルールを適用してください。
   同梱の firestore.rules と storage.rules は、自分のUIDに対応するデータだけ読み書き可能な設計です。
   既存の別アプリが同じプロジェクトを利用している場合はルールを丸ごと置換せず、既存ルールとの統合を確認してください。
   個人専用としてさらに制限する場合、両ルールの owner(uid) の戻り値に
   「&& request.auth.uid == 'AuthenticationのUsersで確認した自分のUID'」を追加してください。
   ログインできる全員に他人の記録へのアクセスを許可するルールは禁止してください。

【Firebase Hostingへの配置】
このZIPの構成：
  .firebaserc           ← 対象プロジェクト
  firebase.json         ← Hosting・Rules設定
  firestore.rules       ← Firestoreアクセス制御
  storage.rules         ← Storageアクセス制御
  cors.json             ← ブラウザからの認証付きStorage取得設定
  public/               ← Hostingの公開用5ファイル
    index.html
    manifest.webmanifest
    sw.js
    icon-192.png
    icon-512.png

Firebase CLIを使用する場合（初めての場合は公式手順でインストール、ログイン）：
  firebase login
  firebase deploy --only firestore:rules,storage,hosting --project machidafieldnote
上記は設定・ルールを本番反映します。対象プロジェクトとルールの内容を確認してから実行してください。
既存のHostingにすでにアプリがある場合は公開先を先に確認し、既存ページを上書きしたくない場合は別ディレクトリを利用してください。
公開後は原則 https://machidafieldnote.web.app か https://machidafieldnote.firebaseapp.com で開けます（公開作業は未実施です）。

■ StorageダウンロードのCORS設定
ブラウザから認証付きSDKで写真・音声等を取得するため、StorageバケットのCORS設定が必要な場合があります。
同梱cors.jsonは上記2つのHostingドメインと http://localhost:5000 からのGET/HEADを許可します。
実際の公開URLが別ドメインの場合は、そのオリジン（https://ホスト名）を追加してください。
Google Cloud CLIを利用可能にして、権限を持つアカウントでログイン後に次を実行します：
  gcloud storage buckets update gs://machidafieldnote.firebasestorage.app --cors-file=cors.json
この操作でバケットの既存CORSが置換されます。既存設定があれば統合してください。
CORSはアクセス制御そのものではありません。必ずFirebase Security Rulesを有効にしてください。
参考：https://firebase.google.com/docs/storage/web/download-files
Storage料金：https://firebase.google.com/docs/storage/faqs-storage-changes-announced-sept-2024
SDK導入：https://firebase.google.com/docs/web/alt-setup

【初回ログイン・同期】
1. 現在Ver.1.0を利用している場合、先に「設定→全データをバックアップ」を出力してください。
2. Ver.1.1を同じブラウザ・同じオリジン（URLのドメイン／ポート／プロトコル）に配置すると、既存IndexedDBを引き継ぎます。
   端末・オリジンが異なる場合はVer.1.0のバックアップJSONをVer.1.1の「バックアップから復元」で読み込みます。
3. ヘッダーのクラウド状態または設定を開き、登録済みのメールアドレス・パスワードでログイン。
4. 「同期状態を確認」「今すぐ同期」を押します。クラウドが空なら、保存確認を経て初回保存します。
5. 別端末は同じアカウントでログインします。初回「クラウドから復元」を選ぶと、その端末の従来データを先にJSONへバックアップしてから復元します。
6. 初回同期が済んだら、必要に応じて「活動終了後・編集完了後に自動同期」をオンにします。
7. 競合時は、先に各端末のJSONバックアップを保存し、同期状態と必要データを確認してからどちらを最新にするか選択してください。自動マージはしません。
8. 「前回クラウド版をJSONで取得」では1世代前のクラウド版を現在データに影響なく取得できます。
   「前回復元前の端末バックアップを出力」で直前のローカル控えを出すこともできます。
9. ログアウトしても端末記録は残ります。共有端末では端末記録とブラウザの使用者・保存状況に注意してください。

【制限】
・外出中の通信切断時も端末内記録は利用できます。同期は活動開始前または終了後に行います。未保存の下書き・活動中・編集中は同期を停止します。
・個々の添付はデータURL化後36MB以下、スナップショットの展開後は100MB以下（添付は別オブジェクトのため合計には含めない）。
・自動同期は初回の明示的な同期完了後、設定ONで動作し、編集が止まって約45秒後、またはオンライン復帰時に確認します。バックグラウンド中の同期実行は保証できません。
・実Firebaseへのログイン・読み書き、ルールの本番反映、Hosting公開、Android実機確認は未実施。模擬バックエンドで初回保存、重複添付の保存抑制、別端末復元、競合検出、ハッシュ確認を検証しました。
・Firebase設定のWeb APIキーはクライアント構成の一部です。データ保護は認証とSecurity Rulesで行います。個人記録の公開は行っていません。
・既存アプリのルールや公開URLを上書きする場合は、事前にバックアップを取得してください。
