# 手順書に入れる値

[keyandnotes-runbooks](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/README.md) の手順書の `{{...}}` に入れる、pokelingual の値。keyandnotes-runbooks は非公開のリポジトリで、読むには閲覧の権限が要る。

`{{環境}}` は `dev` か `prod` に置き換える。別の Google Cloud プロジェクトに構築するときは、`{{プロジェクト ID}}` を自分で決めた ID にする。

## Google Cloud と Terraform

| 手順書の値 | pokelingual の値 |
|---|---|
| プロジェクト ID | `pokelingual-{{環境}}` |
| プロジェクト名 | `Pokelingual Dev` か `Pokelingual Prod` |
| 状態ファイル用のバケット名 (バケット名) | `{{プロジェクト ID}}-tfstate` |
| Terraform のバージョン | 1.5 以上 |
| Terraform のフォルダ | `terraform` |
| 環境変数で渡す値 | なし (`terraform.tfvars` で指定する) |
| 請求先アカウントの権限 | `billing_account_id` を設定する環境では、請求先アカウントに `billing.budgets.create` の権限が要る |
| 初回の適用の順番 | 「適用を 2 回に分ける」。Terraform が Cloud Run の起動に必要な環境変数を設定しないため、「サンプルのイメージの登録」を行う |
| `-target` に指定する Artifact Registry のリソース | `google_artifact_registry_repository.backend` |
| `-target` に指定するシークレットを読む権限のリソース | `google_secret_manager_secret_iam_member.backend_quest_session_redis_url_accessor` |

## コンテナのイメージ

| 手順書の値 | pokelingual の値 |
|---|---|
| ビルドの起点のフォルダ | リポジトリのルート (`shared/api-types` を含むため) |
| Dockerfile | `backend/Dockerfile` |
| リポジトリ名 (Artifact Registry) | `pokelingual-backend` |
| イメージ名 | `api` |
| タグ | 「サンプルのイメージの登録」では `placeholder`、「最初のイメージのプッシュ」では `initial` |

## シークレットと Redis

| 手順書の値 | pokelingual の値 |
|---|---|
| データベース名 (Upstash) | 環境ごとに自分で決める |
| リージョン (Upstash) | Cloud Run の `asia-northeast1` (東京) に近いリージョン |
| シークレット名 | `pokelingual-upstash-redis-url` |
| シークレットの値 | Upstash の接続文字列 |

## テストユーザー

| 手順書の値 | pokelingual の値 |
|---|---|
| メールアドレス | `test@pokelingual.dev` (デプロイのワークフローが使う) |
| パスワード | 自分で決める。GitHub のシークレット `TEST_USER_PASSWORD` と同じ値にする |
| メールアドレスの確認 | 必要 (アプリのログインが `emailVerified` を求める) |

## GitHub の変数とシークレット

Environments の `dev` と `prod` に登録する。名前が `terraform output` の値は、[GitHub の変数とシークレットの登録](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/github/actions-settings.md) の「Terraform の出力があるとき」で得る。

| 名前 | 登録する先 | 値 |
|---|---|---|
| `WIF_PROVIDER` | 変数 | `terraform output` の `wif_provider` |
| `WIF_SERVICE_ACCOUNT` | 変数 | `terraform output` の `wif_service_account` |
| `TERRAFORM_PLAN_SERVICE_ACCOUNT` | 変数 (`dev` だけ。PR の plan は dev に対してだけ実行される) | `terraform output` の `terraform_plan_service_account` |
| `GOOGLE_CLOUD_PROJECT_ID` | 変数 | `{{プロジェクト ID}}` |
| `FIREBASE_API_KEY` | 変数 | `terraform output` の `firebase_api_key` |
| `FIREBASE_AUTH_DOMAIN` | 変数 | `{{プロジェクト ID}}.firebaseapp.com` |
| `FIREBASE_PROJECT_ID` | 変数 | `{{プロジェクト ID}}` |
| `FIREBASE_STORAGE_BUCKET` | 変数 | `{{プロジェクト ID}}.firebasestorage.app` |
| `FIREBASE_MESSAGING_SENDER_ID` | 変数 | `terraform output` の `firebase_messaging_sender_id` |
| `FIREBASE_APP_ID` | 変数 | `terraform output` の `firebase_app_id` |
| `API_BASE_URL` | 変数 | backend の Cloud Run の URL (最初のデプロイの後に登録する) |
| `FRONTEND_URL` | 変数 | `https://{{プロジェクト ID}}.web.app` |
| `POKEMON_SNAPSHOT_URI` | 変数 | `gs://{{プロジェクト ID}}-pokemon-snapshot/pokemon-snapshot.json` |
| `TEST_USER_PASSWORD` | シークレット | テストユーザーのパスワード |

## デプロイと運用

| 手順書の値 | pokelingual の値 |
|---|---|
| オーナー | `kenyamaneko` |
| リポジトリ名 (GitHub) | `pokelingual` |
| dev へのデプロイのワークフロー名とファイル名 | 「Deploy to Dev」、`deploy-dev.yml` |
| 本番デプロイのワークフロー名とファイル名 | 「Deploy to Prod」、`deploy-prod.yml` |
| 最初のバージョンタグ | `v1.0.0` |
| サービス名 (Cloud Run) | `pokelingual-api-{{環境}}` |
| サイト ID (Firebase Hosting) | `{{プロジェクト ID}}` |
| ヘルスチェックのパス | `/health` |
| ダッシュボード名 | `Pokelingual Backend ({{環境}})` (定義は `terraform/dashboard.json`) |
| バケット名 (Firestore の export 先) | `pokelingual-prod-firestore-export` |
| Firestore のロケーション | `asia-northeast1` |
