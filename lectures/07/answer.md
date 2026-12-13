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
- STEP 4 の `cloudfront_distribution_id`：E1PEHIT1JCZ35Y
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-13T09:56:44.461000+00:00 2026/12/13/[$LATEST]1985025ecb8a443f9075deae4ae6c09d Using model: us.amazon.nova-lite-v1:0
2026-12-13T09:56:45.519000+00:00 2026/12/13/[$LATEST]1985025ecb8a443f9075deae4ae6c09d Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、私はリアルタイムの情報にアクセスできないため、明日の天気予報を知ることはできません。天気予報は、お住まいの地域の気象庁や気象サービスウェブサイト、あるいはスマートフォンの天気アプリなどで確認することができます。これらのツールは、最新の気象データを提供し、明日の天気を詳しく知ることができますよ。良い一日を！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 8, "outputTokens": 87, "totalTokens": 95, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T09:56:45.521000+00:00 2026/12/13/[$LATEST]1985025ecb8a443f9075deae4ae6c09d REPORT RequestId: 123dd19f-4cd3-4580-9bd7-a0cf0fb7c39a    Duration: 2858.82 ms    Billed Duration: 3265 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 405.35 ms
2026-12-13T09:58:09.560000+00:00 2026/12/13/[$LATEST]1985025ecb8a443f9075deae4ae6c09d Using model: us.amazon.nova-lite-v1:0
2026-12-13T09:58:11.599000+00:00 2026/12/13/[$LATEST]1985025ecb8a443f9075deae4ae6c09d Bedrock response: {"output": {"message": {"content": [{"text": "はい、Terraformはインフラストラクチャ・アズ・コード（IaC）ツールです。IaCは、インフラストラクチャの構成をコードとして記述し、ソフトウェア開発のプロセスと同様にバージョン管理や変更管理を行うアプローチです。Terraformは、このアプローチに基づいて開発され、インフラストラクチャの自動化、変更管理、リソースのプロビジョニングを効率的に行うことができます。\n\nTerraformは、インフラストラクチャ構成を記述するためのドメイン固有の言語（HCL: HashiCorp Configuration Language）を使用します。ユーザーはこの言語を使用して、必要なインフラストラクチャリソース（例：仮想マシン、ネットワーク、ストレージなど）を明示的に定義します。この定義は、Terraformがそれを実行可能なインフラストラクチャに変換し、クラウドプロバイダーやオンプレミスのシステムに適用します。\n\nTerraformの主な特徴としては以下のようなものがあります：\n\n1. **自動化**: インフラストラクチャの自動化により、手動での操作を減らし、エラーを最小限に抑えます。\n2. **一貫性**: コードとして管理することで、環境間の一貫性が保たれ、再現可能なインフラストラクチャが構築できます。\n3. **バージョン管理**: インフラストラクチャの定義をバージョン管理システム（例：Git）で管理できるため、変更の追跡やロールバックが容易です。\n4. **再利用性**: モジュールを使用して、共通のインフラストラクチャ構成を再利用できます。\n5. **プラットフォームの多様性**: 多数のクラウドプロバイダーやオンプレミスソリューションをサポートしています。\n\nTerraformはDevOpsやクラウドネイティブな開発環境で広く採用されており、IaCを実践する上で重要なツールの一つとなっています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 107, "outputTokens": 423, "totalTokens": 530, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T09:58:11.621000+00:00 2026/12/13/[$LATEST]1985025ecb8a443f9075deae4ae6c09d REPORT RequestId: 9ffa087b-a5dd-48cb-a948-697374c1571a    Duration: 2078.14 ms    Billed Duration: 2079 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか： 実装
- やったこと：ログインして2件質問、ログインなしのAPI呼出し後にLambdaログを確認。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
動作
画面から送った質問は次のとおり。モデルはどちらも us.amazon.nova-lite-v1:0。
- 2026-12-13T09:56:44Z：入力8、出力87、合計95トークン。Duration 2858.82ms、Billed Duration 3265ms、Init Duration 405.35ms。最大メモリ90MB。
- 2026-12-13T09:58:09Z。入力107、出力423、合計530トークン。Duration 2078.14ms、Billed Duration 2079ms。Init Durationはなし。最大メモリ90MB。
ログインせずにPOSTしたcurlは"HTTP/2 401"。
公開範囲
画面の URL を知っていればページは開ける。サインインできるのは terraform.tfvars の allowed_emails に書いたアドレスだけで、画面に Create Account はない。ログインしない API 呼び出しは API Gateway が 401 を返し、Lambda は動かない。画面の URL は公開しない。

構成
planと動作確認で、次の対応を確かめた。
- 画面の配信：aws_cloudfront_distribution.website
- ログイン：aws_cognito_user_pool.chatbot と aws_cognito_user.allowed[0]
- API の処理：aws_lambda_function.chat（simplechat-chat、python3.14、timeout 30 秒、メモリ 128 MB）
- 回答の生成：環境変数 MODEL_ID の us.amazon.nova-lite-v1:0。権限は bedrock:InvokeModel と bedrock:InvokeModelWithResponseStream
- ログ：CloudWatch Logs の /aws/lambda/simplechat-chat

月額試算
前提は、利用者 100人 × 1日10回 × 20日 = 20,000回。1回あたりのトークン数は、会話が続いた2件目（入力107、出力423）を使う。
- 入力：20,000 × 107 = 2,140,000トークン。2,140 × 0.00006 = 0.1284ドル
- 出力：20,000 × 423 = 8,460,000トークン。8,460 × 0.00024 = 2.0304ドル
- 推論の月額：2.1588ドル（約2.16ドル）
この金額は無料利用枠を引く前の推論費用のみ。1件目（入力8、出力87）で同じ回数を計算すると約 0.43ドルになり、会話が続くと入力トークンが増えて費用も増える。Lambda、API Gateway、CloudFront、S3、CloudWatch Logs の料金は含めていない。

- AI ツールを使った箇所と、自分で確かめた範囲：宿題文面の一部、月額の計算にAIツールを使った。AWSへのログイン、terraform planとapply、画面へのサインイン、質問、curlのHTTP/2 401、Lambda のログは自分で実行して表示を確認した。
- 気づき・疑問：1件目だけInit Durationがあり、Billed DurationがDurationより長かった。2件目は実行環境が残っていて、Init Durationがなかった。ログインなしの401はLambdaまで進まないため、ログの有無で認証の前に拒否されたことが分かる。


### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：terraform.tfvarsのmodel_idをus.amazon.nova-lite-v1:0からus.amazon.nova-micro-v1:0に変えた。Lambdaの環境変数だけが変わった。
- plan の差分（最後の行と、変わるリソース）：MODEL_IDがus.amazon.nova-lite-v1:0からus.amazon.nova-micro-v1:0に変わった。Plan: 0 to add, 1 to change, 0 to destroy. Apply complete! Resources: 0 added, 1 changed, 0 destroyed.と表示された。
- 変更の前後の結果（同じ質問での違い）：Using model は us.amazon.nova-micro-v1:0 になった。天気予報の末尾は「良い一日を！」から「良い一日をお過ごしください！」。Terraform の説明は「インフラストラクチャ構成を記述するための」から「この目的のために開発された」。
- 戻し方と、戻した結果：terraform.tfvarsのmodel_idをus.amazon.nova-lite-v1:0に戻し、Using modelがus.amazon.nova-lite-v1:0となった。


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
バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。