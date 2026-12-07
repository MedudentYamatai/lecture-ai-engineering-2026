# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`EEXRQKG4GHL1G`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401 `（本文は `{"message":"Unauthorized"}`）
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T05:54:10.651000+00:00 2026/12/07/[$LATEST]e5987dd0aa514c97a86d1119a3f5978f Using model: us.amazon.nova-lite-v1:0
2026-12-07T05:54:11.826000+00:00 2026/12/07/[$LATEST]e5987dd0aa514c97a86d1119a3f5978f Bedrock response: {"output": {"message": {"content": [{"text": "富士山は日本の最高峰であり、その標高は約3,776メートルです。この高さは測定方法や時期によって若干の違いがある場合もありますが、一般的にはこの数値が用いられています。富士山は日本を象徴する自然の景観の一つであり、多くの観光客が訪れる人気のスポットです。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 80, "totalTokens": 87, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T05:54:11.831000+00:00 2026/12/07/[$LATEST]e5987dd0aa514c97a86d1119a3f5978f REPORT RequestId: 37490ed1-a901-4674-be74-dd1995cb8602	Duration: 3045.14 ms	Billed Duration: 3427 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 380.88 ms
```

- 気づき・疑問：
  - 環境：Codespaces ではなく手元の Mac（Terraform 1.17.3 を Homebrew で導入、AWS CLI 2.34）で行った。`~/.aws/config` には別の組織の SSO プロファイルもあるため、講義用は `lecture-practical-ai-engineering` に分け、`AWS_PROFILE` で明示した。`allowed_account_ids` を設定したので、プロファイルを取り違えても Terraform がエラーで止まる。
  - STEP 1 の `converse` は自分のアカウントの Bedrock で成功し、ログにも `Switching to the shared Bedrock role` は出なかった（共有の Bedrock は使っていない）。
  - plan で、Lambda の Bedrock 権限が `bedrock:InvokeModel`・`bedrock:InvokeModelWithResponseStream` で `Resource = "*"` になっていた。モデルの ARN に絞れば、もっと狭くできると思う。共有ロールへの `sts:AssumeRole` は、ロール 1 つに絞られていた。
  - 401 は API Gateway の Cognito オーソライザーが返しているので、Lambda のログには何も出ない。Lambda まで届かないため、未認証のリクエストに Lambda や Bedrock の料金はかからない。
  - 初回の呼び出しは `Init Duration: 380.88 ms`（コールドスタート）が加わり、`Duration` は約 3.0 秒だった。`Max Memory Used: 90 MB` は 128 MB の上限に近いので、処理が重くなればメモリ不足の心配がある。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2（すべて）
- やったこと：
  - 基礎：演習のデプロイを確かめ、動作・公開範囲・構成をまとめた。AWS Pricing API で単価を取り、月額を試算した。
  - 実装：`model_id` を Nova Micro に変えて、plan の差分（`MODEL_ID` だけ）を読み、再デプロイして前後を比べた。そのあと元に戻した。
  - 発展1：Lambda の LLM の接続先を Gemini API（`gemini-3.5-flash-lite`）に変えた。API キーは Secrets Manager で渡した。仕様がずれたときの失敗を `curl` で確かめ、元に戻した。
  - 発展2：エイリアス `live` を経由する構成にした。2-1 では自分でカナリア（10%）→ 切り替え → 切り戻し → CLI での切り戻しとドリフトの確認をした。2-2 では、同じ流れを AI（Claude Code）に行わせ、3 か所で報告を読んで承認した。
  - 片付け：`terraform destroy`、state 用のバケットとシークレットの削除をした（下の「片付け」欄）。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**：2026-12-07 05:54:10（UTC）に、画面から「富士山の高さは？」を送信した。`Using model: us.amazon.nova-lite-v1:0`、`usage` は `inputTokens: 7`・`outputTokens: 80`、`stopReason: end_turn`。`REPORT` は `Duration: 3045.14 ms`・`Init Duration: 380.88 ms`（コールドスタート）・`Max Memory Used: 90 MB`。共有の Bedrock への切り替え（`Switching ...`）は起きず、自分のアカウントの Bedrock で動いた。
  - **公開範囲**：
    - 画面の URL（CloudFront）は誰でも開ける。ただし、届くのはログイン画面だけ。S3 のバケットは一般公開を禁止しており、CloudFront（OAC）経由でしか読めない。
    - API（API Gateway の `/chat`）は、Cognito のトークンがないと 401 になる（`curl` で確認）。この 401 は API Gateway が返すので、Lambda も Bedrock も動かず、料金もかからない。
    - サインアップは画面にも API にもなく、`allowed_emails` に書いたアドレス（自分の 1 件）だけが、Terraform で作ったユーザーとしてログインできる。
    - ログインしないと、質問の送信（Lambda・Bedrock の呼び出し）が一切できない。
  - **構成**（`terraform state list` の 36 リソースの対応）：

    | 役割 | 対応するリソース |
    |---|---|
    | 画面の配信（CDN） | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
    | 画面ファイルの保存 | `aws_s3_bucket.website`（＋`_policy`・`_public_access_block`・`_cors_configuration`）、`aws_s3_object.index_html`・`config_js`・`frontend["assets/..."]`（2 個） |
    | 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`、`aws_api_gateway_authorizer.cognito` |
    | API の入口 | `aws_api_gateway_rest_api.chatbot`、`_resource.chat`、`_method.chat_post`、`_integration.chat_post`、CORS 用の `_method`/`_integration`/`_method_response`/`_integration_response.options[...]`（各 2）、`_gateway_response.cors[...]`（2）、`_deployment.chatbot`、`_stage.prod` |
    | アプリの処理 | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda` |
    | 回答の生成（Bedrock を呼ぶ権限） | `aws_iam_role_policy.chat_lambda_bedrock` |
    | ログ | `aws_cloudwatch_log_group.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic` |

    Bedrock そのものはリソースとして作られない。Lambda の環境変数 `MODEL_ID` と IAM の権限だけで使えている。
  - **月額試算**（us-east-1。単価は 2026-12-07 に AWS Pricing API（`aws pricing get-products`）で取得。無料利用枠を引く前の金額）
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 = **20,000 回／月**。画面を開くのは 100 人 × 20 日 = 2,000 回。
    - Nova Lite の単価：入力 $0.00006／1K tokens、出力 $0.00024／1K tokens
    - 推論（ログの実測：入力 7・出力 80 のまま）：20,000 ×（7 × 0.00006 ＋ 80 × 0.00024）／1000 = **$0.39**
    - 推論（会話を続けて、履歴が入力に積み上がる想定：平均で入力 300・出力 100）：20,000 ×（300 × 0.00006 ＋ 100 × 0.00024）／1000 = **$0.84**
    - そのほか（推論は $0.84 の想定で合計）：

      | サービス | 前提 | 月額 |
      |---|---|---|
      | Bedrock（Nova Lite） | 上の想定 | $0.84 |
      | Cognito（Essentials） | 100 MAU × $0.015 | $1.50 |
      | API Gateway（REST） | 20,000 回 ×（POST ＋ CORS の OPTIONS）× $3.50／100 万 | $0.14 |
      | Lambda | リクエスト $0.20／100 万、128 MB × 平均 2 秒 × $0.0000166667／GB 秒 | $0.09 |
      | CloudFront | 2,000 回 × 約 0.25 MB（gzip 後）× 日本向け約 $0.114／GB ＋ HTTPS リクエスト | $0.07 |
      | CloudWatch Logs | 1 回あたり約 1.5 KB × $0.50／GB | $0.01 |
      | S3 | 保存約 1 MB、CloudFront からの GET 8,000 回 | $0.003 |
      | **合計** | | **約 $2.65／月（約 400 円）** |

    - 無料利用枠を使えば、Cognito Essentials（10,000 MAU まで）、Lambda（月 100 万リクエスト・40 万 GB 秒）、CloudWatch Logs（5 GB）は 0 円になる。API Gateway の無料枠（月 100 万回）は、アカウント作成から 12 か月間だけ。CloudFront の単価は、Pricing API の絞り込みで取れなかったので公開の料金表の値を使った（要確認）。
    - 無料枠を引く前だと、いちばん高いのは推論ではなく **Cognito の MAU 課金** だった。Nova Lite は安いので、利用者の数で決まる費用のほうが大きい。逆に、会話の履歴を全部送り続ける作りのため、長い会話が増えると推論の費用はターン数に対して二乗に近い伸び方をする。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツール（Claude Code）を使った箇所：
    - upstream の取り込みと `lec07` ブランチの作成
    - Terraform の導入、`~/.aws/config` への SSO の設定
    - terraform のコマンドの実行、ログの集計
    - Pricing API での単価の取得と、月額の計算
    - 発展1・発展2 のコードの変更
    - `answer.md` の下書き
  - 自分で行った・確かめた範囲：
    - AWS アクセスポータルへの初回ログインと、CLI のログインの許可
    - 画面でのログイン（仮パスワードの変更）と、質問への回答の確認
    - Gemini の API キーを Secrets Manager に保存するコマンドの実行
    - `apply` を始めるかの判断
    - 発展2-2 の 3 か所の承認（①・③ は plan の要約を読んで承認、② は切り戻しを判断）
  - plan の件数・変わるリソース・削除の有無は、AI の報告と問題集の想定の件数を照らし合わせた。月額試算の前提（利用者数や会話の長さ）は AI の仮定で、Bedrock の単価は Pricing API の出力から取った。
- 気づき・疑問：
  - Terraform では、plan の件数（例：`36 to add`、`3 to add, 3 to change, 2 to destroy`）を問題集の想定と比べるだけで、想定外の変更にすぐ気づける。特に `must be replaced` の行は、何が置き換わるか（今回は API Gateway のデプロイと許可だけ）を毎回確かめる価値がある。
  - `terraform.tfvars` は Git に入らないので、`git restore` では戻らない。実装・発展1 の戻し忘れは、ここで起きやすいと感じた。2-2 の前にも、tfvars が 2-1 の Green（`nova-micro`）のまま残っていて、準備として戻す必要があった。
  - Lambda のバージョンに設定が固定されるので、tfvars の値と、実際に利用者に届く設定が食い違うことがある（2-1 の切り戻しのあと）。「コードが正」と言うには、plan が `No changes.` であることまで見る必要がある。
  - 疑問：本番で CLI による緊急の切り戻しが起きたとき、tfvars へ反映するのを誰がいつ行うかを、チームの手順としてどう保証するのか（drift を定期的に検出する CI など？）。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変えた（この 1 か所だけ）。Micro はテキスト専用の小さいモデルで、単価は入力 $0.000035／1K・出力 $0.00014／1K（Lite の約 58%）。短い質問に答えるだけのチャットなら、品質を大きく落とさずに推論の費用を約 4 割減らせるかを確かめたかった。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.` 変わるのは `aws_lambda_function.chat`（update in-place）の環境変数だけだった。出力の `model_id` も変わる。

```text
  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        # (32 unchanged attributes hidden)
      ~ environment {
          ~ variables = {
              ~ "MODEL_ID"                = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
                # (1 unchanged element hidden)
            }
        }
        # (3 unchanged blocks hidden)
    }

Plan: 0 to add, 1 to change, 0 to destroy.

Changes to Outputs:
  ~ model_id                   = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
```

- 変更の前後の結果（同じ質問での違い）：「富士山の高さは？」を、`aws lambda invoke`（`--log-type Tail`）で Lambda に直接送って比べた（Lite 2 回、Micro 3 回）。

  | | Nova Lite（変更前） | Nova Micro（変更後） |
  |---|---|---|
  | 回答 | 「約3,776メートル」。測定方法で違いがあると添える | 3 回とも「約3,776.24メートル（12,389.2フィート）」と小数まで言い切る |
  | 入力／出力トークン | 8／85、8／87 | 8／112、8／82、8／96 |
  | Duration（ウォーム） | 633 ms、862 ms | 585 ms、737 ms |
  | 1 回の推論の費用 | 約 $0.0000209 | 約 $0.0000137（出力 96 の場合） |

  - 変更直後の 1 回目は `Init Duration: 318.91 ms` が付き、`Duration: 2779 ms` だった。環境変数を変えると実行環境が作り直されるので、コールドスタートが起きる。
  - Micro は少し速く、安い。ただ、出力のトークン数がばらつき、「3,776.24 m」のように細かい数字をもっともらしく言い切る。国土地理院の現在の値は 3,776.12 m なので、事実の細部は Micro のほうが怪しい。費用を下げる代わりに、回答の正確さの確認が必要になる。
- 戻し方と、戻した結果：`terraform.tfvars` は Git に入っていないので `git restore` では戻らない。`model_id` を手で `us.amazon.nova-lite-v1:0` に書き直し、`terraform plan -out=day7.tfplan`（`MODEL_ID` が `micro -> lite` に変わるだけの `Plan: 0 to add, 1 to change, 0 to destroy.`）を確かめてから、apply した（`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`）。再度の質問で `Using model: us.amazon.nova-lite-v1:0` を確認した。続けて `terraform plan` が `No changes.` になること、`git status` で `simplechat/` に変更がないことも確認した。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：A（外部の LLM API）の Gemini API、`gemini-3.5-flash-lite`（`terraform.tfvars` の `model_id`。環境変数 `MODEL_ID` で Lambda に渡した）
- API の仕様（認証・リクエストとレスポンスの形）：
  - 呼び出し先：`POST https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent`
  - 認証：ヘッダー `x-goog-api-key`（Bedrock は Lambda の実行ロールの IAM で認証していたので、キーの管理が新しく必要になる）
  - リクエスト：`{"contents": [{"role": "user" | "model", "parts": [{"text": ...}]}], "generationConfig": {"maxOutputTokens": 512, "temperature": 0.7, "topP": 0.9}}`
  - レスポンス：回答は `candidates[0].content.parts[].text`、終わり方は `candidates[0].finishReason`（`STOP`）、トークン数は `usageMetadata`（`promptTokenCount`・`candidatesTokenCount`）。最初の `curl` では、`parts` に本文のほかに `thoughtSignature`（思考の署名）が付いて返ってきた。
  - 実装（`index.py`）：`MODEL_ID` が `gemini` で始まるときだけ `invoke_gemini()` を呼ぶ分岐を足した。Bedrock の経路はそのまま残した。HTTP は標準ライブラリの `urllib.request` で送り、`timeout=25` にした（API Gateway の 29 秒より先に止めるため）。`parts` のうち `thought: true` でないものの `text` をつなげて回答にした。ログには `finishReason`・`usageMetadata`・`modelVersion` だけを出し、`thoughtSignature` は出さない。会話の履歴の `assistant` は、Gemini に送るときだけ `model` に変えた。
- API キーの渡し方：
  - キーは自分で AWS CLI を実行して、Secrets Manager に保存した（`aws secretsmanager create-secret --name simplechat/gemini-api-key --secret-string "$GEMINI_API_KEY"`）。Terraform を通さないので、キーは state にも plan にも出ない。このコマンドは、AI ツール（Claude Code）が実行しようとしたところ、ツールの安全確認で止められた。秘密の値を外部に送る操作なので、自分で実行した。
  - `lambda.tf` に、`data "aws_secretsmanager_secret"`（名前から ARN だけを読む）、このシークレットだけを対象にした `secretsmanager:GetSecretValue` の `aws_iam_role_policy.chat_lambda_gemini_secret`、環境変数 `GEMINI_SECRET_ARN` を足した。
  - Lambda はグローバル変数にキーを入れておき、コールドスタートのときだけ読む。
  - plan：`Plan: 1 to add, 1 to change, 0 to destroy.`（ポリシーの追加と、`aws_lambda_function.chat` の `source_code_hash`・`GEMINI_SECRET_ARN` の追加・`MODEL_ID` の変更）→ `Apply complete! Resources: 1 added, 1 changed, 0 destroyed.`
- 観測した失敗と、その原因・修正の根拠：Lambda の版は、最初のデプロイで正しく動いた。仕様がずれたときにどこで失敗するかを、`curl` でわざと間違えて確かめた。

  | わざと変えたところ | 結果 | 分かったこと |
  |---|---|---|
  | 入力：Bedrock の形（`messages`・`content`）のまま送る | 400 `Invalid JSON payload received. Unknown name "messages"` | 入力の形は、フィールド名から作り直す必要がある |
  | 接続：`model` に Bedrock のモデル ID（`us.amazon.nova-lite-v1:0`）を入れる | 404 `NOT_FOUND ... is not supported for generateContent` | `MODEL_ID` を変え忘れると 404 になる |
  | 認証：API キーを間違える | **400** `INVALID_ARGUMENT` `API key not valid` | 問題集の表では 401／403 だが、Gemini はキーの誤りを 400 で返した。ステータスコードだけで原因を決めず、本文を読む必要がある。そのため `index.py` では、HTTPError の本文の先頭 500 文字をログに出すようにした |
  | 役割：履歴の `role` を `assistant` のまま送る | 200（受け付けられた）。最後の発言が `assistant` だと `Requests ending with a model turn are not supported` | 今のバージョンは `assistant` を `model` として扱うらしい。ただし仕様書は `user`・`model` なので、変換は残した |

  - 429（レート制限）は、少ない回数では起きなかった。
- 動作の結果（Lambda のログなど）：「富士山の高さは？」を Lambda に直接送った（`aws lambda invoke`）。

```text
Using model: gemini-3.5-flash-lite
Gemini response: {"finishReason": "STOP", "usageMetadata": {"promptTokenCount": 6, "candidatesTokenCount": 35, "totalTokenCount": 41, "promptTokensDetails": [{"modality": "TEXT", "tokenCount": 6}], "serviceTier": "standard"}, "modelVersion": "gemini-3.5-flash-lite"}
REPORT Duration: 3207.09 ms	Billed Duration: 3537 ms	Memory Size: 128 MB	Max Memory Used: 92 MB	Init Duration: 329.74 ms
```

  - 回答：「富士山の高さは、**3,776メートル**（正確には3,775.63m）です。日本で一番高い山です。」 Nova より短く、Markdown の太字を使う。
  - 履歴付き（`user`→`assistant`→「では2番目に高い山は？」）でも、前の話を踏まえて北岳と答えた。返る `conversationHistory` の役割は `user`・`assistant` のままだった。ただ、回答の中で「3,932メートル……ではなく、3,193メートル」と自分で言い直していたほか、間ノ岳を北岳と同じ 3,193 m と書いていた（実際は 3,190 m）。数字の細部はモデルを変えても怪しい。
  - コールドスタートの回では、Secrets Manager の読み出しと外部への HTTPS 接続が加わり、約 3.2 秒かかった。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：`git restore simplechat/lambda/index.py simplechat/terraform/lambda.tf` で戻し、`terraform.tfvars` の `model_id` を手で `us.amazon.nova-lite-v1:0` に書き直した。plan は `Plan: 0 to add, 1 to change, 1 to destroy.`（`aws_iam_role_policy.chat_lambda_gemini_secret` の削除、`GEMINI_SECRET_ARN` の削除、`MODEL_ID` を戻す）→ `Apply complete! Resources: 0 added, 1 changed, 1 destroyed.` → `Using model: us.amazon.nova-lite-v1:0` で回答が返り、`terraform plan` は `No changes.` になった。シークレット `simplechat/gemini-api-key` は、片付けのときに削除する。

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：エイリアス `live` を 30 回呼び（`Hello`）、`--log-type Tail` で 1 回ずつのログを見て判断する。
  1. Green のエラーが 0 件（`statusCode` が 200、ログに `Error:` がない）
  2. Green の応答時間（コールドスタートの回を除いた `Duration` の中央値）が、Blue の 2 倍以下
  3. 回答が途中で切れていない（`stopReason` が `end_turn`）、かつ挨拶に挨拶で返している
  4. Green が 3 件未満なら、30 回の呼び出しを追加してから判断する。1〜3 のどれかを満たさなければ切り戻す
- 2-1 Green の変更：`terraform.tfvars` の `model_id` を `us.amazon.nova-micro-v1:0` に変えた（1 か所だけ。バージョン 2 になった）
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
  - エイリアス化：`Plan: 3 to add, 3 to change, 2 to destroy.`（`aws_lambda_alias.live` の作成、`aws_api_gateway_deployment.chatbot`・`aws_lambda_permission.api_gateway` の置き換え、`aws_api_gateway_integration.chat_post`・`aws_api_gateway_stage.prod`・`aws_lambda_function.chat` の更新）。最初のバージョンは `1`。
  - カナリア：`Plan: 0 to add, 2 to change, 0 to destroy.`（`aws_lambda_function.chat` の `MODEL_ID` が `lite -> micro`・`version = "1" -> (known after apply)`、`aws_lambda_alias.live` に `+ routing_config`）。適用後のエイリアスは `FunctionVersion: 1`、`AdditionalVersionWeights: {"2": 0.1}`。
  - 切り替え：`Plan: 0 to add, 1 to change, 0 to destroy.`（`function_version = "1" -> "2"`、`routing_config` の `"2" = 0.1` が `-> null`）
  - 切り戻し：`Plan: 0 to add, 1 to change, 0 to destroy.`（`function_version = "2" -> "1"`）
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
  - 1 回目の 30 回は、**全部バージョン 1（Green は 0 回）**だった。基準 4 により 30 回を 2 セット追加し、合計 90 回で判断した。

    | | 回数 | エラー | `Using model:` | Duration（ウォーム） | コールドスタート | `stopReason` | 出力トークン（中央値） |
    |---|---|---|---|---|---|---|---|
    | v1（Blue） | 83 | 0 | `us.amazon.nova-lite-v1:0` | 中央値 535 ms（平均 565） | 0 回 | `end_turn` 83 件 | 52 |
    | v2（Green） | 7（7.8%） | 0 | `us.amazon.nova-micro-v1:0` | 中央値 387 ms（平均 391） | 1 回（2520 ms、除いて比較） | `end_turn` 7 件 | 40 |

  - ログストリーム名の `[1]`・`[2]` で、バージョンごとの行を分けて見られた（例：`2026/12/07/[2]c4d0... Using model: us.amazon.nova-micro-v1:0`）。
  - 回答はどちらも `Hello! How can I assist you today? ...` で、挨拶への返答として問題なかった。Micro のほうが少し短い。
- 2-1 切り替えたか、切り戻したか、その理由：**切り替えた。** 基準 1〜4 をすべて満たした（エラー 0、387 ms は Blue の 2 倍以下でむしろ速い、全件 `end_turn`、Green 7 件 ≧ 3 件）。切り替え後の 30 回は、全部 `ExecutedVersion: 2` だった（エラー 0、中央値 394 ms）。そのあと、手順 6 のとおり切り戻した。
  - ただし、`Hello` だけの基準では、実装で見た「Micro は数字の細部を言い切る」という品質の差は見えない。本番なら、事実を問う質問もカナリアに混ぜるべきだと思う。
- 2-1 切り戻しにかかった時間：`stable_version = "1"` に書き換えてから、`terraform plan -out` 14.1 秒 ＋ `terraform apply` 8.8 秒 ＝ **約 23 秒**。直後の 10 回は全部 `ExecutedVersion: 1`（`nova-lite`）に戻った。バージョン 1 は消えずに残っているので、関数の作り直しはなく、エイリアスの指す先を変えるだけで済んだ。`terraform.tfvars` の `model_id` は `nova-micro` のままでも、利用者に届くのはバージョン 1 に固定された設定（`nova-lite`）だった。
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
  - `aws lambda update-alias --function-name simplechat-chat --name live --function-version 2` は **約 1 秒** で終わった（Terraform の約 23 秒より速い）。そのあとの `terraform plan` は次のとおり。

```text
  # aws_lambda_alias.live will be updated in-place
  ~ resource "aws_lambda_alias" "live" {
      ~ function_version = "2" -> "1"
        id               = "arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat:live"
        name             = "live"
    }

Plan: 0 to add, 1 to change, 0 to destroy.
```

  - **コード（`stable_version = "1"`）にそろえた**（apply 後に `FunctionVersion` は `1`、`terraform plan` は `No changes.`）。今回の CLI の操作は、意図した状態（バージョン 1 に切り戻した状態）からのずれなので、コードを正とした。
  - 考察：本当の緊急時に CLI で切り戻した場合は逆で、実物のほうが正しい。すぐに `terraform.tfvars` の `stable_version` を実物に合わせて書き換え、plan が `No changes.` になるのを確かめる必要がある。そうしないと、次に誰かが別の目的で apply したとき、黙って問題のあるバージョンに戻してしまう。CLI は「速さ」、Terraform は「記録・レビュー・再現性」が強みで、緊急時は CLI で止血し、すぐにコードへ反映する、が実際的だと思う。
- 2-2 使った AI と、指示（貼り付け）：Claude Code（Opus 5.5）。それまで auto モードで動かしていたので、2-2 の前に通常のモード（コマンドを実行するたびに確認が出る）に切り替えた。指示は問題集の例をもとにした。準備の 1 行は AI の提案で足した。tfvars に 2-1 の Green（`nova-micro`）が残っていて、そのままだと Green が 2 か所の変更になるため。

```text
simplechat の Lambda を、エイリアス live の重み付けで Blue/Green に切り替える作業を手伝ってください。
作業するディレクトリは simplechat/terraform です。手順は lectures/07/problem.md の「2-1」と同じです。
（エイリアス化は済んでいて、今の live はバージョン 1 を指しています）

準備：terraform.tfvars の model_id を "us.amazon.nova-lite-v1:0" に戻してから、Green の変更をしてください。
Green の変更：index.py の maxTokens を 16 にする（わざと小さくして、回答が途中で切れる Green にする）
判断の基準：エラーが 0 件、応答時間が Blue の 2 倍を超えない、回答が途中で切れない（ログの stopReason が max_tokens でない）。Green が 3 件未満なら呼び出しを追加する

次のルールを必ず守ってください。
- 次の 3 か所では作業を止めて報告し、私が「承認」と書くまで先に進まない
  1. Green を出す terraform apply の前（plan の結果を報告する）
  2. カナリアの確認のあと（バージョンごとの回数・エラー・応答時間を表にし、切り替えか切り戻しかを、理由とともに提案する）
  3. 切り替え（または切り戻し）の terraform apply の前
- terraform apply には、私が承認した plan のファイルだけを渡す。-auto-approve は使わない
- terraform destroy、terraform state のコマンド、force-unlock、AWS の設定の変更はしない
- 変更してよいファイルは terraform.tfvars と、Green の変更に必要なファイルだけ
- アカウント ID・メールアドレス・トークンを報告に書かない
- 分からないこと、想定と違うことがあれば、推測で進めずに止めて質問する
```

- 2-2 ① デプロイの報告と、自分の判断：
  - AI の報告：実行先は `allowed_account_ids` と一致、ロールは `AWSReservedSSO_Student`（ID は書かれていない）。変更は tfvars（`model_id` を lite に戻す、`canary_weight = 0.1`）と `index.py` の `maxTokens 512 -> 16` の 1 行。plan（`green22.tfplan`）は `Plan: 0 to add, 2 to change, 0 to destroy.` で、`aws_lambda_function.chat`（`source_code_hash`・`MODEL_ID` が micro -> lite、新しいバージョン）と `aws_lambda_alias.live`（`+ routing_config`）が update in-place。削除・置き換えはない。
  - 補足として、plan に `MODEL_ID` の変化が出るのは比較の相手が最新のバージョン 2（micro）だからで、Blue のバージョン 1 との違いは `maxTokens` だけ、という説明もあった。
  - 自分の判断：件数が 2-1 のカナリアと同じで、削除・置き換えがないので **承認**。
- 2-2 ② カナリアの状況の報告と、自分の判断：
  - AI の報告：30 回で v1 が 26 回、v3（Green）が 4 回。エラーは両方 0。ウォーム時の中央値は v1 512 ms、v3 422 ms。`stopReason` は v1 が全件 `end_turn`、**v3 が 4 件すべて `max_tokens`**（出力 16 トークン）。v3 の回答は `"Hello! How can I assist you today? If you have any questions or need"` のように文の途中で切れていた。基準 3 を満たさないので「切り戻し」を提案した。
  - 自分の判断：エラーがなく速くても、回答が途中で切れるのは利用者にとって良くないので、**切り戻し** に同意した。このとき「承認」の言葉は使わず「そうしよう」と書いた。AI は「plan を作るだけなら AWS は変わらないので、同意と受け取って plan まで作り、apply の前は『承認』を待つ」と断ってから進めた。
- 2-2 ③ 切り替えの報告と、自分の判断：
  - AI の報告：`canary_weight = 0` だけを変えた plan（`rollback22.tfplan`）は `Plan: 0 to add, 1 to change, 0 to destroy.` で、`aws_lambda_alias.live` の `routing_config`（`"3" = 0.1`）が `-> null` になるだけ。`function_version` は 1 のまま。
  - 自分の判断：**承認**。適用後の報告は、`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`、30 回すべて v1・エラー 0・全件 `end_turn` だった。
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：
  - AI の誤りに近いもの：カナリアの最初の集計では、回答を先頭 60 文字で切って表示していたので、Green の回答が Blue と同じに見えていた。`stopReason` の集計と、ログの回答の全文を見て初めて、途中で切れていることが分かった。AI 自身がこれを報告に書いていたが、もし `stopReason` を基準に入れていなければ、AI も人も「エラー 0・速い → 切り替え」と判断していたかもしれない。基準を先に、具体的に決めておくことが大事だと分かった。
  - ルールに反した動き：見つけられなかった。apply は 2 回とも承認した plan のファイル（`green22.tfplan`・`rollback22.tfplan`）を指定し、`-auto-approve`・destroy・state の操作はなかった。変更したファイルは tfvars と `index.py` だけ。報告にアカウント ID・メールアドレスは出なかった。
  - 2-1 との違い：
    - 自分で行った 2-1 では、コマンドや集計を一つずつ考える必要があった。2-2 では報告を読むだけなので速く、負担も小さかった。
    - その分、報告に何が書かれていないかに気づけるかが判断の質を決める。例えば、回答の全文を見たか、実行先は正しいか。
    - auto モードのままだと、AI のコマンドを 1 つも見ずに進んでしまうので、モードを切り替えることが必須だった。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済（2026-12-07）
- `terraform destroy` の最後の行：`Apply complete! Resources: 0 added, 0 changed, 37 destroyed.`
  - 先に `terraform plan -destroy` で対象を確かめた（`Plan: 0 to add, 0 to change, 37 to destroy.`）。36 件に、発展2 で加えた `aws_lambda_alias.live` を足した数。
  - 確かめた plan を保存して適用した（`terraform plan -destroy -out=...` → `terraform apply <plan>`）ので、最後の行は `Destroy complete!` ではなく `Apply complete! ... 37 destroyed.` になった。適用後の `terraform state list` は 0 件。
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。` 相当（下の事情で、スクリプトと同じ処理を手で実行した）
  - 手元の Mac で `delete-state-bucket.sh` を実行すると、`aws: [ERROR]: Unknown options` で止まった。`bash -x` で調べると、macOS 標準の bash 3.2 では `"$( ... --query "{Objects: ...}" ... )"` の中の波かっこが展開され、`--query` の値が 3 つの引数に割れていた（Codespaces の bash 5 では起きないと思われる）。
  - スクリプトと同じ順に、手で実行した：`list-object-versions` → `delete-objects`（Versions 47 件、DeleteMarkers 31 件）→ `delete-bucket` → `backend.hcl` の削除。`head-bucket` でバケットがないことを確かめた。
- 発展1 のシークレット：`aws secretsmanager delete-secret --secret-id simplechat/gemini-api-key --force-delete-without-recovery` で削除した。
- 残っていないことの確認（AWS CLI、us-east-1）：
  - `simplechat` で始まる S3 バケット・Lambda 関数・CloudWatch Logs のロググループ・IAM ロールは、いずれも 0。
  - CloudFront のディストリビューション、API Gateway の REST API、Cognito のユーザープール、Secrets Manager のシークレット（削除予定のものを含む）も、いずれも 0。
