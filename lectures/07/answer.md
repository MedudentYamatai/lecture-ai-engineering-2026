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

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：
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
- 気づき・疑問：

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

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
