# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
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
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`："E27UFVHI7IOHNT"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-13T16:20:11.468000+00:00 2026/12/13/[$LATEST]3c3abd90621a4cbc972825fa5cdebc74 Using model: us.amazon.nova-lite-v1:0
2026-12-13T16:20:14.942000+00:00 2026/12/13/[$LATEST]3c3abd90621a4cbc972825fa5cdebc74 Bedrock response: {"output": {"message": {"content": [{"text": "「Lora（ローラ）」という言葉は、日本語では複数の意味を持つ可能性がありますが、一般的には以下のような意味があります：\n\n1. **Lora（ローラ）** - イタリア語で「彼女」を意味する単語です。英語の「she」に相当します。\n\n2. **LoRa（ローラ）** - 長距離無線通信技術の1つで、低消費電力と広範囲な通信距離が特徴です。LoRaWAN（ローラワン）というプロトコルと併用され、IoT（モノのインターネット）デバイスでよく使用されています。\n\n3. **Lola** - スペイン語やポルトガル語圏でよく見られる名前で、「悲しみ」を意味します。\n\n4. **Lola** - 英語圏で見られる名前で、ドイツ語やスラブ語派の「Louiza（ルイーゼ）」に由来すると考えられ、意味は「有名な戦士」や「光」などとされています。\n\nこれらの意味は文脈によって大きく異なります。具体的な文脈があれば、より詳細な説明ができるかもしれません。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 4, "outputTokens": 248, "totalTokens": 252, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T16:20:14.948000+00:00 2026/12/13/[$LATEST]3c3abd90621a4cbc972825fa5cdebc74 REPORT RequestId: f7af8bbc-cef2-4738-af88-eb2c0c926859       Duration: 5203.45 ms    Billed Duration: 5547 ms        Memory Size: 128 MB     Max Memory Used: 90 MB     Init Duration: 343.31 ms
```

- 気づき・疑問：

作業環境の問題で一時的にインターネット接続が不安定だったのですが、github codespaceで作業を行なっていたので、codespaceが止まる度に環境について確認しなおさないと動かない、という根本的な問題が起きました。
codespaceで作業を行なっていると、何がstopしていて何がまだ残っているのかの確認が難しく、ssoの再ログインについて何度も確認が必要になる問題に加えて、ターミナルの表示履歴が毎回消えてしまうという問題も起きて、クラウド環境の難しさを感じました。

最終的には、codespaceがうまく動かず、無料枠の時間を使い切ってしまったため、手元のdockerとVScodeの環境に移して作業をしたのですが、
そこで、docker経由で環境を再現することの便利さを体感しました。
クラウドの便利さも同時に感じました。

さらに、terraformを使ってみて、複数の機能を繋いだ環境を用意しても同じ構成でクラウド上に再現することが出来るとわかって、非常に便利だと気付けました。

インターネット接続の状態とクラウド環境の便利さが全く別の場所にあることに気付けたので、それぞれの機能が影響する範囲を考えていくことを癖づけていきたいです。

演習で確認したログについては、特にterraformのplanの出力量の多さを見て、人の目で確認することの難しさを感じました。
確認するポイントを覚えていく必要があると感じたのと、情報の入れ方を管理しながらAIにも頼っていくことが重要だと気付けました。


## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
初回デプロイを完了し、動作を確かめる

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

動作について、
時刻は、2026-12-13T16:20:14.942000+00:00
使ったモデルは、us.amazon.nova-lite-v1:0
トークン数は、"inputTokens": 4, "outputTokens": 248, "totalTokens": 252
実行時間は、Duration: 5203.45 ms    Billed Duration: 5547 ms

公開範囲について、  
APIとサインアップは登録したユーザーしか使えない（今回は一人のみ）  
URLはログインしていなくてもアクセスできる  
ログインしないと、HTTP/2 401が出てAPIが使えない

構成は、terraform state list の出力に基づき、以下のように分類できる。
### 画面の配信（Amazon CloudFront）

- `aws_cloudfront_distribution.website`
- `aws_cloudfront_origin_access_control.website`
- `data.aws_cloudfront_cache_policy.caching_optimized`
- `data.aws_cloudfront_response_headers_policy.security_headers`

### 画面ファイルの保存（Amazon S3）

- `aws_s3_bucket.website`
- `aws_s3_object.index_html`
- `aws_s3_object.config_js`
- `aws_s3_object.frontend["assets/index-CcxwEGk7.css"]`
- `aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]`
- `aws_s3_bucket_policy.website`
- `aws_s3_bucket_public_access_block.website`
- `aws_s3_bucket_cors_configuration.website`
- `data.aws_iam_policy_document.website_bucket`

### 利用者の認証（Amazon Cognito）

- `aws_cognito_user_pool.chatbot`
- `aws_cognito_user_pool_client.chatbot`
- `aws_cognito_user.allowed[0]`
- `aws_api_gateway_authorizer.cognito`

### APIの入口（Amazon API Gateway / REST API）

- `aws_api_gateway_rest_api.chatbot`
- `aws_api_gateway_resource.chat`
- `aws_api_gateway_method.chat_post`
- `aws_api_gateway_integration.chat_post`
- `aws_api_gateway_deployment.chatbot`
- `aws_api_gateway_stage.prod`

OPTIONSリクエスト関連：

- `aws_api_gateway_method.options["chat"]`
- `aws_api_gateway_method.options["root"]`
- `aws_api_gateway_integration.options["chat"]`
- `aws_api_gateway_integration.options["root"]`
- `aws_api_gateway_integration_response.options["chat"]`
- `aws_api_gateway_integration_response.options["root"]`
- `aws_api_gateway_method_response.options["chat"]`
- `aws_api_gateway_method_response.options["root"]`

CORS関連：

- `aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]`
- `aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]`

### アプリの処理（AWS Lambda）

- `aws_lambda_function.chat`
- `aws_lambda_permission.api_gateway`
- `data.archive_file.chat_lambda`

### 権限管理（AWS IAM）

- `aws_iam_role.chat_lambda`
- `aws_iam_role_policy_attachment.chat_lambda_basic`
- `aws_iam_role_policy.chat_lambda_bedrock`
- `data.aws_iam_policy_document.lambda_assume_role`
- `data.aws_iam_policy_document.chat_lambda_bedrock`

### 回答の生成（Amazon Bedrock）


- `aws_iam_role_policy.chat_lambda_bedrock`
- `data.aws_iam_policy_document.chat_lambda_bedrock`

### ログの管理（Amazon CloudWatch Logs）

- `aws_cloudwatch_log_group.chat_lambda`

### AWS環境情報の参照（Terraformデータソース）

- `data.aws_caller_identity.current`
- `data.aws_region.current`

### リソース数の内訳

| 分類 | 管理対象リソース数 | データソース数 |
|---|---:|---:|
| Amazon CloudFront | 2 | 2 |
| Amazon S3 | 8 | 1 |
| Amazon Cognito | 3 | 0 |
| Amazon API Gateway | 17 | 0 |
| AWS Lambda | 2 | 1 |
| AWS IAM | 3 | 2 |
| Amazon Bedrock | 0 | 0 |
| Amazon CloudWatch Logs | 1 | 0 |
| AWS環境情報の参照 | 0 | 2 |
| 合計 | 36 | 8 |



### 月額試算について、

出力ログから確認できた内容は、
| 項目 | 値 |
|---|---:|
| 月間質問数（指定条件） | 20,000回 |
| 使用モデル | Amazon Nova Lite v1 |
| モデルID | `us.amazon.nova-lite-v1:0` |
| 入力トークン数 | 4 |
| 出力トークン数 | 248 |
| 合計トークン数 | 252 |
| キャッシュ読み込みトークン | 0 |
| キャッシュ書き込みトークン | 0 |
| Lambda実行時間 | 5,203.45 ms |
| Lambda課金対象時間 | 5,547 ms |
| Lambda割当メモリ | 128 MB |
| Lambda最大使用メモリ | 90 MB |
| Lambda初期化時間 | 343.31 ms |

| 項目 | 1質問あたり | 月間 |
|---|---:|---:|
| 質問数 | 1 | 20,000 |
| 使用モデル | - | Amazon Nova Lite v1 |
| モデルID | - | `us.amazon.nova-lite-v1:0` |
| 入力トークン | 4 | 80,000 |
| 出力トークン | 248 | 4,960,000 |
| 合計トークン | 252 | 5,040,000 |
| キャッシュ読み込み | 0 | 0 |
| キャッシュ書き込み | 0 | 0 |
| Lambda課金対象時間 | 5.547秒 | 110,940秒 |
| Lambda割当メモリ | 128 MB | ― |
| Lambdaコンピュート量 | 0.693375 GB秒 | 13,867.5 GB秒 |

| サービス | 課金項目 | 課金単位 | 単価（USD） |
|---|---|---|---:|
| Amazon Bedrock（Nova Lite v1） | 入力トークン | 100万トークン | $0.06 |
| Amazon Bedrock（Nova Lite v1） | 出力トークン | 100万トークン | $0.24 |
| AWS Lambda（x86） | リクエスト | 100万回 | $0.20 |
| AWS Lambda（x86） | コンピュート | 1 GB秒 | $0.00001667 |
| Amazon API Gateway（HTTP API） | リクエスト | 100万回 | $1.00 |
| Amazon API Gateway（REST API） | リクエスト | 100万回 | $3.50 |
| Amazon CloudFront | HTTPSリクエスト | 10,000回 | $0.012 |
| Amazon CloudFront | データ転送 | 1 GB | $0.114 |
| Amazon CloudFront Functions | 関数呼び出し | 100万回 | $0.10 |
| Amazon CloudFront KeyValueStore | 読み取り | 100万回 | $0.03 |
| Amazon S3 Standard | ストレージ | 1 GB・月 | $0.023 |
| Amazon S3 Standard | GETリクエスト | 1,000回 | $0.0004 |
| Amazon S3 Standard | PUTリクエスト | 1,000回 | $0.005 |
| Amazon CloudWatch Logs | ログ取り込み | 1 GB | $0.50 |
| Amazon CloudWatch Logs | ログ保存 | 1 GB・月 | $0.03 |
| Amazon CloudWatch Logs Insights | クエリスキャン | 1 GB | $0.005 |

月額試算の前提条件：

- 月間質問数は20,000回とする。
- 今回取得した1回分の実行ログを全質問に適用して一度計算してみる。
- 1質問につきBedrock推論、Lambda実行、
  REST API呼び出しが各1回発生すると仮定する。
- AWS Lambdaはx86を想定する。
- 基本料金は米国東部（us-east-1）を基準とする。
- CloudFrontは日本のエッジロケーションを想定する。
- CloudFrontのHTTPSリクエスト数は20,000回/月と仮定する。
- CloudFrontのデータ転送量は0.1 GB/月と仮定する。
- S3の保存容量は0.1 GB、GETリクエストは
  1,000回/月と仮定する。
- CloudWatch Logsの取り込み量と保存容量は
  それぞれ0.06 GBと仮定する。
- Cognitoの月間アクティブユーザー数は1名とし、
  Essentialsプランを仮定する。
- S3には無料枠を適用しない。
- Terraformのstate保存用バケットの料金、
  APIの追加リクエスト、APIのデータ転送料金、
  追加のログ、税金等は含めない。
- 期間限定のAWSクレジットは含めない。

### 以上の条件による概算月額料金の試算結果

| 条件 | 月額料金（USD） |
|---|---:|
| 利用可能な無料枠を適用 | $1.1979 |
| API Gatewayのみ無料枠なし | $1.2679 |
| 無料枠を一切適用しない | $1.5853 |  


- AI ツールを使った箇所と、自分で確かめた範囲：月額コストの試算について、AIに情報を整理してもらいました。

- 気づき・疑問：
計算してみて、モデルの選択によってかなり料金に幅があるとわかりました。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：  
state に管理中のリソースはありません。削除するには、バケット名を入力してください