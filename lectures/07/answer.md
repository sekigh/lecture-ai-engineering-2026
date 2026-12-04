# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行："Plan: 36 to add, 0 to change, 0 to destroy."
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
- STEP 4 の `cloudfront_distribution_id`："EXSJI8TE6XGMS"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-11-30T17:23:41.805000+00:00 2026/11/30/[$LATEST]6db676aa16074dc9b8a83b7b7c02e028 Using model: us.amazon.nova-lite-v1:0
2026-11-30T17:23:43.433000+00:00 2026/11/30/[$LATEST]6db676aa16074dc9b8a83b7b7c02e028 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、リアルタイムの情報を提供できないため、今日の日付を正確に伝えることはできません。しかし、あなたがお住まいの地域のカレンダーやインターネット、スマートフォンなどで簡単に確認できます。\n\nたとえば、日本時間で今日の日付を確認する場合、以下のようにできます：\n\n1. **カレンダー**：カレンダーをチェックする。\n2. **インターネット**：Googleなどの検索エンジンで「今日の日付」と検索する。\n3. **スマートフォン**：スマートフォンのホーム画面やロック画面に日付が表示されていることが多い。\n\nこれらの方法で簡単に今日の日付を確認できます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 131, "totalTokens": 137, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-11-30T17:23:43.446000+00:00 2026/11/30/[$LATEST]6db676aa16074dc9b8a83b7b7c02e028 REPORT RequestId: f7f93e10-8d04-45a9-ad41-215ba7af949e    Duration: 3444.41 ms    Billed Duration: 3721 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 275.68 ms
```

- 気づき・疑問：STEP5の手順7で入力した質問は「今日は何日だが教えて」であった。LLMであるBedrockがカレンダーのツールを持っていないので、日付の調べ方を回答するに止まったようだ。terraformは、容易に仮想サーバでchatをdeploy可能であることが分かった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1
- やったこと：基礎 / 実装 / 発展１を実行
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
・動作：ログから以下を確認した。①時刻は2026-11-30T17:23:43.433000　②使ったモデルはus.amazon.nova-lite-v1.0  ③トークン数は、"inputTokens": 6, "outputTokens": 131, "totalTokens": 137　④実行時間は3444.41 ms
・公開範囲：
①CloudFrontの画面URLへのインターネットアクセス：誰にでも可能
②CloudFrontの画面URLへのログインとチャット利用：llowed_emailsに登録した利用者のみ（サインアップの機能は無い）
③CloudFrontの画面URLへのログインせずにチャットのAPIを呼ぶと、401のエラーコードが利用者に返される

・構成： terraform state listで得られたリソースの記述で、表の役割と担当リソースの対応は以下。
　①画面の配信（CDN）：aws_cloudfront_distribution.website
　②画面ファイルの保存: aws_s3_bucket.websitとaws_s3_object.frontend
　③利用者の認証：aws_cognito_user_pool.chatbotとaws_cognito_user_pool_client.chatbot
　④APIの入り口：aws_api_gateway_rest_api.chatbot　
　⑤アプリの処理：aws_lambda_function.chat
　⑥答の生成：LambdaがAmazon Bedrockを呼び出し回答を作成。Bedrock利用権限は aws_iam_role_policy.chat_lambda_bedrockで指定
　⑦ログ：aws_cloudwatch_log_group.chat_lambda　
・月額試算
　 使用LLM：Amazon nova2-lite
   Price per 1M input tokens: US$ 0.3
   Price per 1M output tokens: US$ 2.5

   一般に与えらえる質問は、演習で与えた質問よりも高度で文章が長くなる。文脈が一つのトピックに即した会話が、平均4回で完結すると仮定して、実際の４会話/トッピクの例（後述する）から、１会話当たりの入力token数と出力token数を観測した。１トピックを構成する4会話は、最初の会話の入力token数は少ないが、4回目の会話の入力は、それまでに履歴も含むので、倍々の規模になる。以下の実際の例では、1っ回目の入力tokenから4回目の入力tokenは、345,526,1044,1548と増加する。平均を取ると、825tokenとなる。一方、4回の回答出力token数は、ほぼ同数で500tokenだった。

   1か月の質問数を、100人/日x10回/人x20日=20,000 token/月とすると。

   月額使用料：US$ 29.5

   計算式(内訳) ：
   ・入力token使用料：US$0.3/1M tokens x 825tokens x 20,000 tokens　= US$ 4.95
   ・出力token使用料：US$2.5/1M tokens x 500tokens x 20,000 tokens = US$ 25

     会話例/1トピック：
     ・米国の現政権のキャッチフレーズはなんでしょうか？
     ・何故、米国の現政権は、アメリカファーストを唱えているのでしょうか？
     ・それにしては、イランへの武力攻撃など、米国外には関わらないアメリカファーストとは矛盾する実績がありますが、なぜでしょうか？
     ・では、グリーンランドを米国領にするとの物議は、アメリカファーストとどういう関係にあるのか？

- AI ツールを使った箇所と、自分で確かめた範囲：宿題・基礎の回答は、全て、自分の目で確かめたもの。
- 気づき・疑問：前回のCodespaceで既にplanをデプロイ済みで、今回、planの設定に変更がなければ、今回のplanは通常 No changesとなり、再作成は不要で、しかもapplyしなくて構わない。すなわち、
cd /workspaces/lecture-ai-engineering-2026/simplechat/terraform
terraform init -backend-config=backend.hcl
を実行しておけば、
terraform fmt -check
terraform validate
terraform plan -out=day7.tfplan
を実行しなくとも、
 $ terraform output -raw cloudfront_url terraform output -raw cloudfront_url
 の出力で示されたurlにアクセス、ログインすれば、chatbotが使えることが分かった。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：生成の設定を変える temperatures 0.7→0.01 topP 0.9→1.0とし、LLMがgreedy出力に変更した。
- plan の差分（最後の行と、変わるリソース）：
・最後の行は、"Plan: 0 to add, 1 to change, 0 to destroy."
・変わるソースは、aws_lambda_function.chat
　source_code_hashが変化："97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM=" -> "JnL+xPgp1ezPJ6Nj/ItgSSO4ZYNUbA/blxSobokGJoM="
- 変更の前後の結果（同じ質問での違い）：
・「今日は何日ですか？」という問いに対して、変更前後の違いを下記に示す。変更後は、重要な結果だけを答え、変更前には存在していた、日付の入手に関するユーザへの助言が削除されている。
・変更前："申し訳ありませんが、リアルタイムの情報を提供できないため、今日の日付を正確に伝えることはできません。しかし、あなたがお住まいの地域のカレンダーやインターネット、スマートフォンなどで簡単に確認できます。\n\nたとえば、日本時間で今日の日付を確認する場合、以下のようにできます：\n\n1. **カレンダー**：カレンダーをチェックする。\n2. **インターネット**：Googleなどの検索エンジンで「今日の日付」と検索する。\n3. **スマートフォン**：スマートフォンのホーム画面やロック画面に日付が表示されていることが多い。\n\nこれらの方法で簡単に今日の日付を確認できます。"
・変更後：
"申し訳ありませんが、リアルタイムの情報にアクセスする機能は持っていません。具体的な日付を知りたい場合は、カレンダーや日付を表示するデバイスをご確認いただくことをお勧めします。"
- 戻し方と、戻した結果：
・git diffで、aws_lambda_function.chatの差異を確認したのち、
　$ git restore simplechat/lambda/index.py
　で回復し、
  $ git diff
  で、simplechat/lambda/index.pyが変更前に戻ったことを確認した。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
・接続先はGoogleapis、使ったモデルはgemini-3.5-flash-lite
- API の仕様（認証・リクエストとレスポンスの形）：
・認証の仕様：Gemini APIの認証は、Googleアカウントで毎回ログインする方式ではなく、APIキーをPOST `https://generativelanguage.googleapis.com/v1beta/models/<モデル>:generateContent`のヘッダーに付ける方式である。
・リクエストとレスポンスの仕様：リクエストは会話と生成設定をJSON形式で記述し、レスポンスは同じくJSON形式である。リクエストの形式は、に、ヘッダーにAPIキーとJSON形式であることを指定し、コンテンツにroleと質問文、過去のモデルの発言を埋め込みをjson化してLLMに送る。レスポンスは、roleと回答文と回答のメタデータをjson形式で受け取る。
- API キーの渡し方：
・google_apiはAWS_Secret_Managerに保存し、Lambdaが実行ロールの secretsmanager:GetSecretValue 権限を使い、APIキーを読み取る、そして、index.py がAPIリクエストにx-goog-api-key: <APIキー>のヘッダーを付けてGeminiを呼び出す。
- 観測した失敗と、その原因・修正の根拠：
・LLMをgemini-3.5-flash-liteへ切り替えるコード修正は、AI copilotに訊いてコード修正を確認し、一回のterraformのplan,deployで、geminiのchatbotが立ち上がり、質問に対してgeminiが回答することを確認した。一方、この一回目は、LLMが処理した入出力token数と使用料金の出力を、aws logs tailで出力するために必要なコードの追加を失念したが、二回目に修正して最終提出した。
- 動作の結果（Lambda のログなど）：
・chatbotのurlをアクセスする際に、ログインしないと、エラーコード401が出て、拒否されることを下記のコマンドで確認した。
　curl -i -X POST "$(terraform output -raw chat_api_endpoint)" \
  -H 'Content-Type: application/json' \
  -d '{"message":"hello","conversationHistory":[]}'
・geminiとnovaに同じ質問を複数種類行い、回答の違いを観測した。
　質問１：「今日は何日だが教えて。」、質問２：「何故、米国の現政権は、アメリカファーストを唱えているのでしょうか？」、質問３：「それにしては、イランへの武力攻撃など、米国外には関わらないアメリカファーストとは矛盾する実績がありますが、なぜでしょうか？」、質問４：「では、グリーンランドを米国領にするとの物議は、アメリカファーストとどういう関係にあるのか？」である。回答の差異は、質問１については、ほとんどなく、いずれも、「私にはリアルタイムの日時を正確に把握するためのシステム時計へのアクセスがありません。」である。一方、質問２，３，４の回答では、アメリカファーストのスローガンにも関わらずイラン攻撃など矛盾する行動の理由を聞くと、geminiの方が、アメリカの政策における政策間の微妙なトレドオフを的確に説明しており、novaを上回っている。
・実行のlogを以下のaws logs tailで確認した。使用モデル、入出力のtoken数、使用金額が得られた。
　 aws logs tail "/aws/lambda/$(terraform output -raw chat_lambda_function_name)" --since 10m \
  --filter-pattern '{ $.event = "llm_usage" }'
2026-12-04T14:22:11.611000+00:00 2026/12/04/[$LATEST]4849ee3b03c741a795c9c34e8c8d3a05 {"event": "llm_usage", "model": "gemini-3.5-flash-lite", "input_tokens": 19, "output_tokens": 590, "total_tokens": 609, "estimated_cost_usd": 0.0014807}
2026-12-04T14:22:56.392000+00:00 2026/12/04/[$LATEST]4849ee3b03c741a795c9c34e8c8d3a05 {"event": "llm_usage", "model": "gemini-3.5-flash-lite", "input_tokens": 641, "output_tokens": 612, "total_tokens": 1253, "estimated_cost_usd": 0.0017223}
2026-12-04T14:23:44.723000+00:00 2026/12/04/[$LATEST]4849ee3b03c741a795c9c34e8c8d3a05 {"event": "llm_usage", "model": "gemini-3.5-flash-lite", "input_tokens": 1262, "output_tokens": 335, "total_tokens": 1597, "estimated_cost_usd": 0.0012161}
2026-12-04T14:25:09.958000+00:00 2026/12/04/[$LATEST]4849ee3b03c741a795c9c34e8c8d3a05 {"event": "llm_usage", "model": "gemini-3.5-flash-lite", "input_tokens": 1646, "output_tokens": 508, "total_tokens": 2154, "estimated_cost_usd": 0.0017638}
2026-12-04T14:25:28.361000+00:00 2026/12/04/[$LATEST]4849ee3b03c741a795c9c34e8c8d3a05 {"event": "llm_usage", "model": "gemini-3.5-flash-lite", "input_tokens": 2163, "output_tokens": 219, "total_tokens": 2382, "estimated_cost_usd": 0.0011964}

- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：
・plan の最後の行：Plan: 0 to add, 1 to change, 1 to destroy.
・ログの `Using model："us.amazon.nova-lite-v1:0"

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
