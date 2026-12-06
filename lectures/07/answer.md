# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行： 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`："EZL8L7HDN7HKU"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T13:25:36.424000+00:00 2026/12/06/[$LATEST]feac370949d645d78dd37f2d83dda330 Using model: us.amazon.nova-lite-v1:0
2026-12-06T13:25:42.377000+00:00 2026/12/06/[$LATEST]feac370949d645d78dd37f2d83dda330 Bedrock response: {"output": {"message": {"content": [{"text": "「クラウド」とは、主にインターネットを通じて、リモートにあるサーバーやサービスを利用することを指します。以下にクラウドの主な側面を説明します：\n\n1. **クラウドコンピューティング**:\n   - **サービスモデル**:\n     - **IaaS (Infrastructure as a Service)**: 仮想化されたコンピューティングリソース（サーバー、ストレージ、ネットワークなど）を提供。\n     - **PaaS (Platform as a Service)**: アプリケーション開発のためのプラットフォームと環境を提供。\n     - **SaaS (Software as a Service)**: アプリケーションソフトウェアをインターネットを通じて提供。\n\n2. **クラウドの利点**:\n   - **柔軟性**: リソースを必要に応じてスケールアップまたはスケールダウンできる。\n   - **コスト削減**: ハードウェアやメンテナンスコストが削減できる。\n   - **可用性と信頼性**: データバックアップや災害復旧が容易。\n   - **アクセシビリティ**: インターネットに接続すれば、どこからでもアクセス可能。\n\n3. **クラウドの種類**:\n   - **パブリッククラウド**: 一般に開放されたクラウドサービス（例：Amazon Web Services, Google Cloud Platform）。\n   - **プライベートクラウド**: 特定の組織のために構築されたクラウド（例：企業内のデータセンター）。\n   - **ハイブリッドクラウド**: パブリッククラウドとプライベートクラウドを組み合わせたモデル。\n\nクラウドは、個人や企業が効率的で柔軟にITリソースを利用する手段として広く採用されています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 8, "outputTokens": 372, "totalTokens": 380, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T13:25:42.385000+00:00 2026/12/06/[$LATEST]feac370949d645d78dd37f2d83dda330 REPORT RequestId: 6d47c2fb-23f7-4466-bbb2-c82537f88560    Duration: 7777.61 ms   Billed Duration: 8168 ms Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 390.37 ms
```

- 気づき・疑問：このアプリケーションを他人も使えるようにしたら起こる弊害について気になった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：基礎の記録（動作・公開範囲・構成・月額試算。）
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
| 動作 | ログで確かめたこと（時刻、使ったモデル、トークン数、実行時間） |
2026-12-06T13:25:36.424000+00:00, us.amazon.nova-lite-v1:0, "totalTokens":380, Duration: 7777.61 ms   Billed Duration: 8168 ms
| 公開範囲 | 画面の URL・API・サインアップを、誰が使えるか。ログインしないと何ができないか |
画面の URLは知っていれば誰でも開ける
作成者のメールアドレスでないとAIPを使えない。
サインアップはあらかじめ作ったユーザーがログインできる。
ログインしないとチャットの質問ができない
| 構成 | 「演習で作るアプリ」の表の役割が、どのリソースにあたるか（`terraform state list` で一覧を表示できます） |
役割	対応するリソース
画面配信	CloudFront(aws_cloudfront_distribution.website)
画面ファイル保存	S3(aws_s3_bucket.website、画面のファイルは aws_s3_object.*)
利用者認証	Cognito(aws_cognito_user_pool.chatbot)。APIの認証設定は aws_api_gateway_authorizer.cognito
APIの入口	API Gateway(aws_api_gateway_rest_api.chatbot)
アプリ処理	Lambda(aws_lambda_function.chat)
回答生成	Lambdaの MODEL_ID(us.amazon.nova-lite-v1:0)と、Bedrockを呼び出す権限(aws_iam_role_policy.chat_lambda_bedrock)
ログ	CloudWatch Logs(aws_cloudwatch_log_group.chat_lambda)
| 月額試算 | 下の手順で計算した、推論の月額と、その前提 |
モデル: us.amazon.nova-lite-v1:0
1回のトークン数: 入力8、出力372
単価: Nova Liteは入力が100万トークンあたり0.06ドル、出力が0.24ドル。
ひと月あたりの質問数を20000回と仮定すると。

入力: 16万トークン × 0.06ドル/100万 = 約0.01ドル
出力: 744万トークン × 0.24ドル/100万 = 約1.79ドル
合計: 約1.80ドル/月(無料枠を引く前)

無料枠を考慮するとLambdaは100万リクエストの枠に対して2万回なので、枠内に収まります。

- AI ツールを使った箇所と、自分で確かめた範囲：時刻、使ったモデル、トークン数、実行時間の値がコードのどこにかいてあるかAIに質問した。構成の記入方法を質問した。
- 気づき・疑問：チャットAIを使っていて時刻、使ったモデル、トークン数、実行時間を意識することはなかなかないうえに、自作のアプリでそれをするのは新鮮だと気が付いた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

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

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケットが見つかりません。削除するものはありません。(コピーするのを忘れてしまいターミナルも遡れなかったため、代わりに二回目に実行した結果を記入しました。)
