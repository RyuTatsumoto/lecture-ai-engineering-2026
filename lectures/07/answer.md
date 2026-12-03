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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E1J6RRXQNNY08Y
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-03T14:01:32.515000+00:00 2026/12/03/[$LATEST]95735bbe5c44409a8dd320cec4144c94 Using model: us.amazon.nova-lite-v1:0
2026-12-03T14:01:33.355000+00:00 2026/12/03/[$LATEST]95735bbe5c44409a8dd320cec4144c94 Bedrock response: {"output": {"message": {"content": [{"text": "Hello! How can I assist you today? If you have any questions or need help with something, feel free to ask. 😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 82, "outputTokens": 27, "totalTokens": 109, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-03T14:01:33.374000+00:00 2026/12/03/[$LATEST]95735bbe5c44409a8dd320cec4144c94 REPORT RequestId: 7d031f70-2a4f-4165-8743-12e5607004e5        Duration: 2542.86 ms    Billed Duration: 2886 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 343.12 ms
```

- 気づき・疑問：AWSを使うことで直感的なUIで簡単にデプロイができる！

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：初回デプロイの実行と、公開URLからチャットを送信し、ログを確認した
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
#### 〇動作
時刻：2026-12-03T14:01:33

モデル：us.amazon.nova-lite-v1:0

トークン数：totalTokens:109

実行時間：2542.86 ms

#### 〇公開範囲
terraform.tfvarsに登録したidとメールアドレスのユーザーのみが利用できる。ログインをしないとチャットができない。

#### 〇構成
| アプリの役割 | 対応するリソース |
|---|---|
| 画面の配信 | aws_cloudfront |
| 画面ファイルの保存 | aws_s3_bucket |
| 利用者の認証 | aws_cognito_user |
| APIの入り口 | aws_api_gateway |
| アプリの処理 | aws_lambda_function.chat |
| 回答の生成 | chat_lambda (?) |
| ログ | aws_cloudwatch_log_group |

#### 〇月額試算
##### 前提

- 利用者数：1,000人
- 1人あたりの質問数：1日10回
- 利用日数：20日/月
- 月間質問数：
  1,000 × 10 × 20 = 200,000回
- 使用モデル：Amazon Nova Lite
- 1回あたりの入力：82 tokens
- 1回あたりの出力：27 tokens
- 入力単価：$0.30 / 100万tokens
- 出力単価：$2.50 / 100万tokens

##### 推論費用

- 月間入力トークン数：
  200,000 × 82 = 16,400,000 tokens
- 月間出力トークン数：
  200,000 × 27 = 5,400,000 tokens
- 入力料金：
  16.4 × $0.30 = $4.92
- 出力料金：
  5.4 × $2.50 = $13.50

したがって、Bedrockの推論費用は次のとおり。


4.92 + 13.50 = 18.42/月


この試算は、毎回の質問が独立しており、入力82 tokens・出力27 tokensが
毎回発生すると仮定したものである。

同じ会話を続ける場合、過去の質問や回答が次の入力に含まれるため、
後続リクエストの入力トークン数が増加し、実際の推論費用も増える可能性がある。

Lambda、API Gateway、CloudFront、S3、CloudWatch Logsの料金は、
実行時間、リクエスト数、転送量、保存量、ログ量などにより変わる。
そのため、この試算には含めず、無料利用枠を差し引く前のBedrock推論費用のみを計算した。


- AI ツールを使った箇所と、自分で確かめた範囲：どの項目を見ればよいかをAIに訊いて、その個所を自分で確認した。また、月額試算の前提を自分で確認して提示し、AIに試算をしてまとめてもらった。

- 気づき・疑問：履歴がコンテキストに含まれるということは、2回目以降のinputTokensにはそれまでの回までのoutputTokensも含まれることに気づけた。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-******-us-east-1 を削除しました。
