# セットアップ

## 別環境での構築

このリポジトリをクローンして別の Google Cloud プロジェクトで動かすための手順。

共通の操作は [keyandnotes-runbooks](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/README.md) の手順書に従う。keyandnotes-runbooks は非公開のリポジトリで、読むには閲覧の権限が要る。手順書の `{{...}}` に入れる値は、[手順書に入れる値](ops/app-values.md)にある。

### 前提条件

- Node.js 22+
- Docker / Docker Compose
- Terraform 1.5+
- gcloud CLI（認証済み）
- Upstash アカウント（クエストセッションの Redis ストア用）
- GitHub リポジトリ

### 注意書き

- 想定結果にならないときは、表示されたエラーの原因を直して、同じ手順を実行し直す
- dev と prod の環境は、別の Google Cloud プロジェクトにする。`{{環境}}` は `dev` か `prod` に置き換える

### Google Cloud プロジェクトの準備

環境ごとに行う。

1. [Google Cloud のプロジェクトの準備](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/google-cloud/project.md)の「gcloud のログインと ADC」を行う。
   - 想定結果: `Credentials saved to file:` で始まる行が表示される
2. [Google Cloud のプロジェクトの準備](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/google-cloud/project.md)の「プロジェクトの作成」を行う。
   - 想定結果: `ACTIVE` と表示される
3. [Google Cloud のプロジェクトの準備](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/google-cloud/project.md)の「課金の紐付け」を行う。
   - 想定結果: `billingEnabled: true` が表示される
4. [Google Cloud のプロジェクトの準備](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/google-cloud/project.md)の「API の有効化」を行う。
   - 想定結果: エラーが表示されずに終わる

### Terraform の変数の設定

環境ごとに行う。すべての変数に default 値がなく、未設定だと apply が失敗する。

| 変数 | 説明 | 値の目安 |
|---|---|---|
| `project_id` | Google Cloud プロジェクト ID | `my-pokelingual-dev` |
| `environment` | 環境名 | `dev` / `prod` |
| `region` | リージョン | `asia-northeast1` |
| `pitr_enabled` | Firestore の Point-in-Time Recovery を有効にするか | dev: `false` / prod: `true` |
| `alerts_enabled` | Cloud Monitoring アラートポリシーを作成するか | dev: `false` / prod: `true` |
| `disable_new_user_signup` | 新規ユーザー登録を拒否するか（既存ユーザーのログインは可） | 公開しない環境は `true` |
| `signup_smoke_enabled` | サインアップスモーク用に deploy SA へ Firebase Auth Admin 権限を付与するか | `disable_new_user_signup = false` の環境でのみ `true` |
| `firebase_web_app_display_name` | Firebase Web アプリの表示名 | `Pokelingual` |
| `github_repo` | GitHub リポジトリ（`owner/repo`） | `your-username/your-repo` |
| `alert_email` | Cloud Monitoring 通知先メールアドレス | 自分のメールアドレス |
| `slack_notification_channel_id` | 手動作成した Slack 通知チャネルのリソース名 | 使わないなら `""` |
| `billing_account_id` | 請求アカウント ID | 使わないなら `""` |
| `monthly_budget_jpy` | 月次予算の上限（円）。5/50/100% でアラート | `5000` |
| `max_instance_count` | backend の Cloud Run の最大インスタンス数 | dev: `1` / prod: `3` |

`billing_account_id` が `""` なら Billing Budget アラートは作成されない（その場合、コスト超過の検知はアプリ層のレートリミットだけに頼ることになる）。

1. `terraform/environments/{{環境}}/terraform.tfvars` を、上の表の値に書き換えて保存する。
   - 想定結果: 表のすべての変数に、自分の環境の値が入っている
2. `terraform/environments/{{環境}}/backend.gcs.tfbackend` の `bucket` を `{{プロジェクト ID}}-tfstate` に書き換えて保存する。
   - 想定結果: `bucket` が `{{プロジェクト ID}}-tfstate` になっている
3. Slack に通知する場合は、[Cloud Monitoring の Slack の通知チャネル](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/google-cloud/slack-alert.md)の「通知チャネルの作成」を行う。
   - 想定結果: 「Slack」の一覧に、作った通知チャネルが表示される
4. Slack に通知する場合は、[Cloud Monitoring の Slack の通知チャネル](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/google-cloud/slack-alert.md)の「Terraform への反映」の手順 1 と 2 を行う。通知しない場合は、`slack_notification_channel_id` を `""` にする。
   - 想定結果: `slack_notification_channel_id` が、通知チャネルのリソース名か `""` になっている

### Terraform でインフラ構築

環境ごとに行う。state は環境ごとに別プロジェクトの GCS バケットへ保存する（dev/prod が別プロジェクトのため）。

1. [Upstash の Redis のデータベースの作成](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/services/upstash-redis.md)の手順を行う。
   - 想定結果: `rediss://` で始まる接続文字列ができる
2. [Terraform の初回適用と反映](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/google-cloud/terraform.md)の「状態ファイル用バケットの作成」の「リポジトリに `bootstrap` のフォルダがないとき」を行う。
   - 想定結果: `Updating gs://{{プロジェクト ID}}-tfstate/...` と表示される
3. [Terraform の初回適用と反映](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/google-cloud/terraform.md)の「Firestore を作るアプリの、初回の適用の前の確認」を行う。
   - 想定結果: `(default)` のデータベースが表示されない
4. [Terraform の初回適用と反映](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/google-cloud/terraform.md)の「適用を 2 回に分ける」を行う。
   - 想定結果: `Apply complete!` と、出力の値が表示される

Terraform が作成するリソース:
- Firebase プロジェクト + Web アプリ
- Firestore データベース + セキュリティルール
- Identity Platform（メール/パスワード認証。Google Sign-In は後述の手動設定が必要）
- Artifact Registry（Docker イメージ保管）
- Workload Identity Federation（GitHub Actions のデプロイ用と、PR の Terraform Plan 用の 2 系統）
- Cloud Monitoring ダッシュボード、および `alerts_enabled = true` の環境ではアラートポリシー
- `billing_account_id` を設定した環境では Billing Budget アラート
- サービスアカウント + IAM（Vertex AI 呼び出し用の `roles/aiplatform.user` を含む）
- Secret Manager のシークレットの箱（Upstash Redis 接続情報用。値は空で作成され、「適用を 2 回に分ける」の中で手動で登録する）
- ポケモン種別データのスナップショット置き場（非公開 Cloud Storage バケット）

Gemini はサービスアカウントの ADC（Application Default Credentials）経由で Vertex AI を呼び出すため、API キーの発行・保存は不要。

インフラ変更を既存環境に反映するときは、[Terraform の初回適用と反映](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/google-cloud/terraform.md)の「2 回目以降の反映」を行う。

### Firebase Authentication の設定

Terraform はメール/パスワード認証を有効化するところまでを担う。google.com IdP の有効化は Terraform の管理外にしている（ADR-022）。

`disable_new_user_signup = false` の環境（公開する prod など）では、フロントエンドのサインアップ画面（メール/パスワード）または Google Sign-In からセルフサービスで登録できる。メール/パスワードでの登録は確認メールのリンクをクリックするまでログインできない。`disable_new_user_signup = true` の環境（dev など）はセルフサービス登録の client SDK 経路自体を拒否するため、開発者アカウントは管理者が手動作成する（ADR-036）。

環境ごとに行う。

1. [Google でのログインの有効化とテストユーザーの作成](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/google-cloud/firebase-auth.md)の「Google でのログインの有効化」を行う。
   - 想定結果: 一覧の「Google」が有効と表示される
2. [Google でのログインの有効化とテストユーザーの作成](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/google-cloud/firebase-auth.md)の「テストユーザーの作成」で、デプロイのワークフローが使うテストユーザーを作る。
   - 想定結果: 一覧にユーザーが追加され、「User UID」が表示される
3. [Google でのログインの有効化とテストユーザーの作成](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/google-cloud/firebase-auth.md)の「メールアドレスの確認が要るアプリ」を行う。
   - 想定結果: エラーを含まない応答が表示される
4. `disable_new_user_signup = true` の環境で開発者アカウントを使う場合は、開発者アカウントで手順 2 と 3 を行う。
   - 想定結果: 開発者アカウントでアプリにログインできる状態になる

### GitHub Actions の設定

「Terraform でインフラ構築」を dev と prod の両方で終えてから行う。「Deployment branches」と「Required reviewers」の設定は、[GitHub の変数とシークレットの登録](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/github/actions-settings.md)の「注意書き」に従う。

1. [GitHub の変数とシークレットの登録](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/github/actions-settings.md)の「Environments の作成」で、`dev` を作る。
   - 想定結果: `dev` の環境の設定画面が開く
2. [GitHub の変数とシークレットの登録](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/github/actions-settings.md)の「Environments の作成」で、`prod` を作る。
   - 想定結果: `prod` の環境の設定画面が開く
3. [GitHub の変数とシークレットの登録](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/github/actions-settings.md)の「変数の登録」で、[手順書に入れる値](ops/app-values.md)の「GitHub の変数とシークレット」の表の変数を `dev` に登録する。`API_BASE_URL` は「初回デプロイ」で登録する。
   - 想定結果: `dev` の変数の一覧に、登録した変数が表示される
4. [GitHub の変数とシークレットの登録](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/github/actions-settings.md)の「変数の登録」で、同じ表の変数を `prod` に登録する。`API_BASE_URL` は「初回デプロイ」で登録する。
   - 想定結果: `prod` の変数の一覧に、登録した変数が表示される
5. [GitHub の変数とシークレットの登録](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/github/actions-settings.md)の「シークレットの登録」で、`TEST_USER_PASSWORD` を `dev` に登録する。
   - 想定結果: `dev` のシークレットの一覧に `TEST_USER_PASSWORD` が表示される
6. [GitHub の変数とシークレットの登録](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/github/actions-settings.md)の「シークレットの登録」で、`TEST_USER_PASSWORD` を `prod` に登録する。
   - 想定結果: `prod` のシークレットの一覧に `TEST_USER_PASSWORD` が表示される

> `TEST_USER_EMAIL` は `deploy-dev.yml` と `deploy-prod.yml` にハードコードしている（`test@pokelingual.dev`）。
> Firebase Web API キー・プロジェクト ID 等はブラウザに出荷される公開値のため、Secret ではなく Variable として扱う。

### ポケモンスナップショットの生成と配置

real モードの backend は起動時に、非公開の Cloud Storage バケットからポケモンの種別データのスナップショットを読み込む。スナップショットが未配置だと起動に失敗するため、backend をデプロイする前に次を済ませておく。`main` への push は dev へ自動デプロイされる。バケット `{{プロジェクト ID}}-pokemon-snapshot` は、「Terraform でインフラ構築」で作成される。

1. スナップショットを生成する。生成物 (`backend/pokemon-snapshot.json`) はポケモン社の著作物を含むため、公開リポジトリにコミットしない。

   ```bash
   make snapshot-generate
   ```

   - 想定結果: `backend/pokemon-snapshot.json` ができる
2. dev のバケットへアップロードする。

   ```bash
   make snapshot-upload-dev
   ```

   - 想定結果: エラーが表示されずに終わる
3. prod のバケットへアップロードする。

   ```bash
   make snapshot-upload-prod
   ```

   - 想定結果: エラーが表示されずに終わる

各ターゲットの詳細（入力データ・取得範囲など）は `Makefile` を参照。生成スクリプトを再実行するのは、取得範囲（既定 898）を広げるときと、レコードに含める項目を増やすときに限る。

ローカルの real モードで動かす場合は、`POKEMON_SNAPSHOT_URI` にローカルの JSON パス（例: `./pokemon-snapshot.json`）を指定すると Cloud Storage の代わりにそのファイルを読む。

### 初回デプロイ

Terraform が作る Cloud Run のサービスはサンプルのイメージで動くため、初回は手動でデプロイする。シークレットの値の登録とスナップショットのアップロードを済ませていないと、起動に失敗する。環境ごとに行う。

1. [Terraform の初回適用と反映](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/google-cloud/terraform.md)の「最初のイメージのプッシュ」を行う。
   - 想定結果: `TAGS` が `initial` の行が表示される
2. リポジトリのルートで、backend をデプロイする。

   ```bash
   # 環境非依存の共通設定は backend/.env.infra、環境ごとの運用値は backend/.env.dev（prod は backend/.env.prod）、
   # チューニングパラメーターは backend/.env.tuning を唯一の情報源とする
   INFRA_VARS=$(grep -vE '^(#|$)' backend/.env.infra | paste -sd, -)
   ENV_VARS=$(grep -vE '^(#|$)' backend/.env.{{環境}} | paste -sd, -)
   TUNING_VARS=$(grep -vE '^(#|$)' backend/.env.tuning | paste -sd, -)
   ENV_KV=(
     "APP_MODE=real"
     "FRONTEND_URL=https://{{プロジェクト ID}}.web.app"
     "GOOGLE_CLOUD_PROJECT={{プロジェクト ID}}"
     "POKEMON_SNAPSHOT_URI=gs://{{プロジェクト ID}}-pokemon-snapshot/pokemon-snapshot.json"
   )
   UPDATE_ENV_VARS=$(IFS=,; echo "${ENV_KV[*]},${INFRA_VARS},${ENV_VARS},${TUNING_VARS}")

   gcloud run deploy pokelingual-api-{{環境}} \
     --image asia-northeast1-docker.pkg.dev/{{プロジェクト ID}}/pokelingual-backend/api:initial \
     --region asia-northeast1 --project {{プロジェクト ID}} \
     --service-account pokelingual-api-{{環境}}@{{プロジェクト ID}}.iam.gserviceaccount.com \
     --update-secrets "UPSTASH_REDIS_URL=pokelingual-upstash-redis-url:latest" \
     --update-env-vars "${UPDATE_ENV_VARS}" \
     --allow-unauthenticated
   ```

   - 想定結果: `has been deployed` を含む行が表示される
3. [GitHub の変数とシークレットの登録](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/github/actions-settings.md)の「Firebase のウェブの設定と URL の値」の手順 5 を行う。
   - 想定結果: `https://` で始まる URL が表示される
4. [GitHub の変数とシークレットの登録](https://github.com/kenyamaneko/keyandnotes-runbooks/blob/main/github/actions-settings.md)の「変数の登録」で、手順 3 の URL を `API_BASE_URL` に登録する。
   - 想定結果: 変数の一覧に `API_BASE_URL` が表示される

以降は `main` への push で dev、GitHub Actions の「Deploy to Prod」の実行で prod に自動デプロイされる。タグ (`v*`) はワークフローが打つ。後続のデプロイは `.github/workflows/deploy-dev.yml` / `deploy-prod.yml` の定義に従うため、`--max-instances` 等ここにないフラグが追加で付くことがある。

### デプロイワークフローの環境固有値を更新

`.github/workflows/deploy-dev.yml`（dev）と `.github/workflows/deploy-prod.yml`（prod）内の以下の値を自分の環境に合わせて変更:

```yaml
# サービス名（各ファイルの env.SERVICE_NAME）
#   deploy-dev.yml:  pokelingual-api-dev
#   deploy-prod.yml: pokelingual-api-prod
```

## ローカル開発環境

ローカル開発は Google Cloud リソース不要。mock モード（`APP_MODE=mock`）では外部 API（Firebase Auth, PokeAPI, Gemini）の代わりにモック実装を使用し、永続化は Docker 内の Firestore Emulator を使う。CI のテストもこの mock モードで実行しており、AI 呼び出しを伴わないコードの変更やテストの実行はここで完結する。

```bash
git clone <repo-url>
cd pokelingual

# 起動
make dev

# 停止
make dev-down

# 再起動（リビルド込み）
make dev-restart

# ログ確認
make dev-logs
```

起動後のアクセス先：
- フロントエンド：http://localhost:15151
- バックエンド API：http://localhost:15100

mock モードでは認証なし・モックデータで動作する。ヘッダーに「LOCAL」バッジが表示される。

### テスト

```bash
# 全テスト実行
make test

# バックエンドのみ（型チェック）
cd backend && npx tsc --noEmit

# フロントエンドのみ
cd frontend && npx vitest run
```
