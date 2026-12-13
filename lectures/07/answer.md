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
codespaceで作業を行なっていると、何がstopしていて何がまだ残っているのかの確認が難しく、ssoの再ログインが何度も必要になる問題に加えて、ターミナルの履歴が毎回消えてしまうという問題も起きて、クラウド環境の難しさを感じました。

ですが、terraformを使ってみて、複数の機能を繋いだ環境を用意しても同じ構成でクラウド上に再現することが出来るとわかって、非常に便利だと気付けました。
インターネット接続の状態とクラウド環境の便利さが全く別の場所にあることに気付けたので、それぞれの機能が影響する範囲を考えていくことを癖づけていきたいです。

また、terraformのplanについてログの出力量の多さを見て、人の目で確認することの難しさを感じました。
確認するポイントを覚えていく必要があると感じたのと、情報の入れ方を管理しながらAIにも頼っていくことが重要だと気付けました。


## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
