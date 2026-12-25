# prod リリースのロールバック手順

prod へのリリース (「Deploy to Prod」の実行) 後に不具合が発覚したときの切り戻し手順。prod は自動ロールバックを持たない (ADR-025) ため、切り戻しは本手順の手動操作で行う。

共通の操作は [keyandnotes-runbooks](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/README.md) の手順書に従う。keyandnotes-runbooks は非公開のリポジトリで、読むには閲覧の権限が要る。手順書の `{{...}}` に入れる値は、[手順書に入れる値](app-values.md)にある。`{{環境}}` は `prod` にする。

## 注意書き

- 想定結果にならないときは、表示されたエラーの原因を直して、同じ手順を実行し直す
- 互換保証は「backend が frontend と同じか新しい」向きにしかない (ADR-026)。切り戻し先のリリース以降に API 契約の変更が入っている場合は、frontend も対になるバージョンへ戻す
- 「Deploy to Prod」のワークフローには、トラフィックのピン留めを解除する処理がない。backend を旧リビジョンへ切り戻した後は、「切り戻し状態の解消」を行う

## 原則は修正を新しいタグで出す

以降の節の切り戻しは、修正の目処が立たないままユーザーへの影響が続いている場合や、CI 自体が壊れている場合の一時対応とする。

1. [本番の切り戻しと緊急停止](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/google-cloud/rollback.md)の「修正を新しいバージョンで出す」を行う。
   - 想定結果: 本番デプロイのすべてのジョブが成功する

## backend を旧リビジョンへ切り戻す

1. [本番の切り戻しと緊急停止](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/google-cloud/rollback.md)の「Cloud Run の切り戻し」を行う。
   - 想定結果: 戻し先のリビジョンが 100% のトラフィックを受けている

## frontend を旧バージョンへ切り戻す

1. [本番の切り戻しと緊急停止](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/google-cloud/rollback.md)の「Firebase Hosting の切り戻し」を行う。
   - 想定結果: 公開している画面が、戻し先のバージョンの内容になる

## 旧バージョンの内容へ揃え直す

backend と frontend を同時に旧タグの内容へ揃え直す場合に行う。

1. [本番の切り戻しと緊急停止](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/google-cloud/rollback.md)の「旧バージョンの内容へ揃え直す」を行う。
   - 想定結果: 本番デプロイのすべてのジョブが成功する

## 切り戻し後の確認

手動の切り戻しでは、prod のスモーク (内容は[リリース手順](release.md)の「デプロイ後の検証」) は走らない。

1. [本番の切り戻しと緊急停止](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/google-cloud/rollback.md)の「切り戻し後の確認」を行う。frontend のバージョンは、設定画面の表示で確かめる。
   - 想定結果: `200` が返り、意図した向き先とバージョンになっている
2. 画面で、ログインしてクエストを開始する。
   - 想定結果: クエストが始まる

## 切り戻し状態の解消

1. 恒久修正を [本番の切り戻しと緊急停止](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/google-cloud/rollback.md)の「修正を新しいバージョンで出す」でリリースする。
   - 想定結果: 本番デプロイのすべてのジョブが成功する
2. [本番の切り戻しと緊急停止](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/google-cloud/rollback.md)の「切り戻し状態の解消」を行う。
   - 想定結果: 最新のリビジョンが 100% のトラフィックを受けている
