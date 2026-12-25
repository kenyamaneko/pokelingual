# Firestore の手動バックアップと復旧手順

Firestore のデータを手動で export し、export した内容から復旧する手順。データ移行や import など、データを壊しうる操作の前には必ず export を取る。prod の Firestore は、Point-in-Time Recovery (PITR) を有効にしている (ADR-032)。

対象は Firestore に保存されたデータ (ユーザーの捕獲データ・設定など)。進行中のクエストは Redis にあり (ADR-037)、バックアップの対象に含まれない。

共通の操作は [keyandnotes-runbooks](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/README.md) の手順書に従う。keyandnotes-runbooks は非公開のリポジトリで、読むには閲覧の権限が要る。手順書の `{{...}}` に入れる値は、[手順書に入れる値](app-values.md)にある。`{{環境}}` は `prod` にする。

## 注意書き

- 想定結果にならないときは、表示されたエラーの原因を直して、同じ手順を実行し直す
- import は上書きで、巻き戻せない

## バックアップ (export)

1. export 先のバケットが無い場合は、[Firestore のバックアップと復旧](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/google-cloud/firestore-backup.md)の「export 先のバケットの作成」を行う。
   - 想定結果: export 先のバケットがある
2. [Firestore のバックアップと復旧](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/google-cloud/firestore-backup.md)の「バックアップ (export)」を行う。
   - 想定結果: 実行した日時の名前のフォルダが表示される

## 復旧 (import)

1. [Firestore のバックアップと復旧](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/google-cloud/firestore-backup.md)の「復旧 (import)」を行う。
   - 想定結果: エラーが表示されずに終わる
2. アプリにログインし、図鑑と設定を確かめる。
   - 想定結果: 図鑑と設定が、復元した時点の内容になっている
