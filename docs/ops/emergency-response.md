# アラート対応と緊急停止の手順

Cloud Monitoring / Billing Budget のアラートが発報したときの初動と、サービスを一時的に絞る・止めるための手順。

共通の操作は [keyandnotes-runbooks](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/README.md) の手順書に従う。keyandnotes-runbooks は非公開のリポジトリで、読むには閲覧の権限が要る。手順書の `{{...}}` に入れる値は、[手順書に入れる値](app-values.md)にある。`{{環境}}` は `prod` にする。

想定結果にならないときは、表示されたエラーの原因を直して、同じ手順を実行し直す。

## アラート一覧

アラートの定義は `terraform/main.tf` と `terraform/budget.tf` にある。dev は動作確認でエラーパスを意図的に踏むため、Cloud Monitoring のアラートは prod のみに作られる。

| アラート | 条件 | 通知先 |
|---|---|---|
| Cloud Run 5xx Error Rate (prod) | 5xx 応答が 5 req/s を5分間超過 | email + Slack |
| Cloud Run High Latency (prod) | p95 レイテンシが 5 秒を5分間超過 | email + Slack |
| Application Error Logs (prod) | severity=ERROR のログが5分間に1件以上 | email + Slack |
| 月次予算 (dev / prod) | 月予算の 5% / 50% / 100% 到達 | email |

Slack 通知は、手動作成した通知チャネルを terraform 変数 `slack_notification_channel_id` で渡した場合のみ付く。予算アラートの通知は数時間から半日遅れる。

## 共通の初動

1. [ワークフローの手動の実行と結果の確認](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/github/workflow.md)の「実行の結果の確認」で、`deploy-prod.yml` の実行を表示し、直近に prod リリースがなかったかを確認する。リリース直後の発報ならリリース起因を疑い、[ロールバック手順](rollback-prod.md) に進む。
   - 想定結果: 直近の prod リリースの日時が分かる
2. [Google Cloud の調査と Cloud Run の環境変数の一時的な変更](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/google-cloud/monitoring.md)の「ダッシュボードの確認」で、リクエスト数・エラー・レイテンシの推移を見る。
   - 想定結果: ダッシュボードのグラフが表示される
3. [Google Cloud の調査と Cloud Run の環境変数の一時的な変更](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/google-cloud/monitoring.md)の「エラーログの確認」を行う。
   - 想定結果: 該当するログが表示される。該当がないときは、ログは表示されない

## アラート別の見どころ

- **Application Error Logs**：しきい値が「1件以上」のため単発のエラーでも発報する。まず該当ログを読み、外部 API (PokeAPI / Vertex AI) の一過性の失敗なら経過観察、続いていれば 5xx と同じ扱いにする。
- **5xx / High Latency**：リリース起因でなければ外部 API の障害か負荷を疑う。ログのエラーメッセージで呼び出し先を特定し、負荷起因なら次節で利用量を絞る。
- **月次予算**：[Google Cloud の調査と Cloud Run の環境変数の一時的な変更](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/google-cloud/monitoring.md)の「費用の確認」で、サービス別の内訳を確認する (想定上の主要因は Vertex AI)。アプリ層のレートリミット (1ユーザー 30回/日・全体 1,500回/日、ADR-021) が上限装置なので、上限に達していないのに予算を超過するペースなら単価が想定とずれている。次節で上限を下げる。

## 利用量を一時的に絞る

レートリミットの上限は Cloud Run の環境変数で下げられる。この変更は次の「Deploy to Prod」の実行で `backend/.env.prod` に書かれた値に戻る。恒久的に変えるときは `backend/.env.prod` の値を修正して新しいバージョンでリリースする。

1. [Google Cloud の調査と Cloud Run の環境変数の一時的な変更](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/google-cloud/monitoring.md)の「環境変数の一時的な変更」を行う。環境変数の名前は、全体の 1 日の上限なら `GLOBAL_DAILY_LIMIT`、1 ユーザーの 1 日の上限なら `PER_USER_DAILY_LIMIT` にする。
   - 想定結果: 環境変数が、変えた後の値になっている

## サービスを緊急停止する

権利者からの申し立てなど、サービス全体を即時に公開停止する場合の手順 (README の「ライセンス & 法的事項」を根拠とする)。

停止中は「Deploy to Prod」と prod の `terraform apply` を実行しない。「Deploy to Prod」は hosting を再デプロイし、`terraform apply` は backend の公開アクセスを戻すため、停止が解除される。

1. [本番の切り戻しと緊急停止](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/google-cloud/rollback.md)の「公開の緊急停止と解除」の「停止する」を行う。
   - 想定結果: 公開している画面に「Site Not Found」が表示され、backend の公開アクセスが外れている

## 停止の解除

1. [本番の切り戻しと緊急停止](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/google-cloud/rollback.md)の「公開の緊急停止と解除」の「解除する」を行う。
   - 想定結果: 公開している画面に、停止前の内容が表示される
