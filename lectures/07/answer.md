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
- STEP 4 の `cloudfront_distribution_id`："E267AD6C9M9TZH"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-13T17:57:39.953000+00:00 2026/12/13/[$LATEST]ab16b30ccb2e4654a516b7410d47bb9d Using model: us.amazon.nova-lite-v1:0
2026-12-13T17:57:41.323000+00:00 2026/12/13/[$LATEST]ab16b30ccb2e4654a516b7410d47bb9d Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできますか？何か質問や話したいことがありますか？日本語でお話しできるのを楽しく感じます。どうぞどうぞ、何でもお気軽に聞いてくださいね！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 51, "totalTokens": 53, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T17:57:41.335000+00:00 2026/12/13/[$LATEST]ab16b30ccb2e4654a516b7410d47bb9d REPORT RequestId: a9ee965f-ee46-4845-89af-4e0081270bba        Duration: 3255.39 ms    Billed Duration: 3607 ms        Memory Size: 128 MB Max Memory Used: 90 MB  Init Duration: 351.37 ms
```

- 気づき・疑問：人生で初めてAWSにアプリをデプロイしたが、初見だとかなり認知負荷が高いものが多かった。自分専用のAIエージェントをclaude platformで作成し、活用したことはあったが、公開はまた違った大変さがあることを実感した。この一連の流れを自動化することはできるのか。また、自動化できるとして、どのように実装するのか。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展1
- やったこと：演習でデプロイしたチャットアプリについて、基礎として、画面から同じ会話で2回質問して Lambda のログで動作を確かめ、curl と AWS CLI で画面・API・サインアップの公開範囲を外から試し、terraform state list で構成を整理し、ログの usage と単価から推論の月額を試算した。実装として、Lambda の maxTokens を 512 から 1024 に変え、plan の差分を読んでから再デプロイし、同じ質問で前後を比べたあと、git restore と plan・apply で元に戻した。発展1として、Lambda の LLM の接続先を Bedrock から Gemini API に変え、API キーを Secrets Manager で渡して再デプロイし、同じ質問で動作を確かめた。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-13 19:09（UTC）に、us.amazon.nova-lite-v1:0 を用いてチャットボットの動作確認を行なった。awsのterraformについて教えて(1回目)と回答に対して、それを3行でまとめて(2回目)というプロンプトを用いた。
    - 1回目：入力 8・出力 512 トークン。stopReason が max_tokens で、index.py の maxTokens（512）で回答が途中で切れた。Duration は 6,000 ms で、Init Duration 363 ms が別に加わった（課金対象の Billed Duration は 6,364 ms）。
    - 2回目：入力 532・出力 42 トークン、702 ms（Init なし）。入力には1回目の質問と回答（520 トークン）が含まれ、会話を続けると、それまでのやりとりが入力に積み上がることを確かめた。
  - 公開範囲：
    - 画面：URL を知っていれば、ログインしていなくても誰でも画面と config.js を読める。config.js には API の URL と Cognito の ID が書かれている。S3 に直接アクセスすると HTTP/1.1 403 Forbidden で、S3 の公開ブロックは4項目とも true。画面のファイルは CloudFront 経由でしか配られない。
    - API：POST /chat は Cognito のトークンが必要（authorization = COGNITO_USER_POOLS）。トークンなしでも、偽のトークン（Authorization: dummy）でも HTTP/2 401 が返る。
    - サインアップ：誰もできない。画面に Create Account がないだけでなく、Cognito に直接 sign-up しても NotAuthorizedException（SignUp is not permitted for this user pool）になる。AllowAdminCreateUserOnly は true で、登録ユーザーは allowed_emails の1人だけ。
    - ログインしないとできないこと：質問を送ること（Bedrock を呼ぶこと）。API の URL は config.js から誰でも分かるので、 URL を隠すのではなく、API のトークン確認とサインアップの禁止によってアプリを保護している。
  - 構成：terraform state list で、data を除くと 36 件（apply の 36 added と一致）。
    - 画面の配信（CDN）2件：aws_cloudfront_distribution.website、aws_cloudfront_origin_access_control.website
    - 画面ファイルの保存 8件：aws_s3_bucket.website とその設定3件、aws_s3_object 4件（index.html・config.js・JS・CSS）
    - 利用者の認証 3件：aws_cognito_user_pool.chatbot、aws_cognito_user_pool_client.chatbot、aws_cognito_user.allowed[0]
    - API の入口 17件：aws_api_gateway_rest_api.chatbot、aws_api_gateway_authorizer.cognito など
    - アプリの処理 3件：aws_lambda_function.chat、aws_iam_role.chat_lambda、aws_lambda_permission.api_gateway
    - 回答の生成 1件：aws_iam_role_policy.chat_lambda_bedrock（Bedrock のモデルは作るリソースではないので、state にあるのは呼び出す権限と、Lambda の環境変数 MODEL_ID だけ）
    - ログ 2件：aws_cloudwatch_log_group.chat_lambda、aws_iam_role_policy_attachment.chat_lambda_basic（ログを書き込む権限）
  - 月額試算：
    - 前提：100人 × 1日10回 × 20日 = 月 20,000 回。単価は Nova Lite の入力 $0.06・出力 $0.24（100万トークンあたり、US East (N. Virginia)、無料利用枠を引く前）。推論の費用だけで、Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の費用は含まない。
    - 2回の平均（入力 270・出力 277 トークン）で、20,000 ×（270 × 0.06 ＋ 277 × 0.24）÷ 100万 ≈ 月 $1.65。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツールを使った箇所：Claude で、Terraform のファイルからの公開範囲と構成の下調べ、公開範囲を試すコマンドの作成、月額試算、maxTokens を変えたときの実行時間と費用の見積もり、前後比較の計算を行った。発展1では、index.py と lambda.tf の変更（パッチ）を Claude が書き、Gemini API と Secrets Manager を偽物に置き換えたテストで確かめた。
  - 自分で確かめた範囲：すべてのコマンドを Codespaces で自分で実行し、401・403・NotAuthorizedException・true・1 の結果、state list の36件とリソース名、plan の差分（最後の行と source_code_hash）、変更前後のログ、戻したあとの No changes. を確かめた。単価は Amazon Bedrock の料金ページで確かめた。発展1では、curl での最小のリクエスト、シークレットの作成、plan の内容（追加と更新が1件ずつで、キーの値が出ないこと）、apply 後の Lambda のログを確かめた。
- 気づき・疑問：Bedrock LLM チャットボットの入力欄がEnter1回で送信されるようになっており、非常に使い勝手が悪かったが、この仕様の変更はどのように行うのか。発展1でmax_tokensをBedrockの時と同じように1024にした場合、同様に回答が途切れないようになるか。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：simplechat/lambda/index.py の inferenceConfig の maxTokens を 512 から 1024 に変えた。基礎で送った質問への回答が 512 トークンで途中で切れていた（stopReason: max_tokens）ため、変更を行った。
- plan の差分（最後の行と、変わるリソース）：Plan: 0 to add, 1 to change, 0 to destroy. 変わるのは aws_lambda_function.chat だけで、update in-place。値が変わるのは source_code_hash（97za2F2J… → 4SHGGW3b…）で、last_modified は apply のときに決まる。環境変数やタイムアウトなど、ほかの 30 項目は変わらず、コードだけを変えたことが plan からも読み取れた。
- 変更の前後の結果（同じ質問での違い）：
  - 変更前（maxTokens 512）：入力 8・出力 512 トークン、stopReason: max_tokens（途中で切れた）、Duration 6,000 ms（別に Init Duration 363 ms）。
  - 変更後（maxTokens 1024）：入力 8・出力 879 トークン、stopReason: end_turn（最後まで届いた）、Duration 7,541 ms（別に Init Duration 383 ms）。
  - 出力は 1.72 倍、Duration は 1.54 秒増えた（Billed Duration では 6,364 → 7,924 ms で 1.56 秒）。1 回あたりの推論の費用は $0.000123 → $0.000211 で、この型の質問だけで月 20,000 回なら $2.47 → $4.23。
- 戻し方と、戻した結果：git restore で simplechat/lambda/index.py を元に戻し、git diff で差分がないことを確かめた。terraform plan は Plan: 0 to add, 1 to change, 0 to destroy. で、aws_lambda_function.chat の source_code_hash が 4SHGGW3b… から 97za2F2J…（演習の STEP 3 の plan と同じ値）に戻ることを確かめてから適用した。適用後の terraform plan は No changes. で、AWS 上の Lambda もコードどおり元に戻った。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Gemini API（generativelanguage.googleapis.com の v1beta の generateContent）、gemini-3.5-flash-lite。レスポンスの modelVersion も gemini-3.5-flash-lite で、転送は起きていなかった。
- API の仕様（認証・リクエストとレスポンスの形）：認証は、ヘッダー x-goog-api-key に API キーを入れる形。リクエストは contents に会話を並べ、役割は user と model、本文は parts: [{"text": ...}]、生成の設定は generationConfig（maxOutputTokens・temperature・topP）で渡す。レスポンスでは、回答は candidates[0].content.parts[0].text、終わり方は finishReason（STOP・MAX_TOKENS）、トークン数は usageMetadata（promptTokenCount・candidatesTokenCount）、版は modelVersion に入る。parts には thoughtSignature（推論の署名）も付いていた。画面とやりとりする履歴の役割は assistant のままにし、Gemini に送るときだけ model に変えた。HTTP の呼び出しは、標準ライブラリの urllib.request で書いた。
- API キーの渡し方：AWS CLI で Secrets Manager にシークレット simplechat/gemini-api-key を作った。Terraform では data "aws_secretsmanager_secret" で ARN だけを読み、Lambda の実行ロールに、このシークレットだけを対象にした secretsmanager:GetSecretValue の権限を、別のポリシー（gemini-secret-read）として付けた。Lambda には環境変数 GEMINI_SECRET_ARN で ARN を渡し、index.py は最初の1回だけ get_secret_value でキーを読む形にした。plan に出たのはシークレットの ARN だけで、キーの値は plan にも state にも入らない（Plan: 1 to add, 1 to change, 0 to destroy.）。
- 観測した失敗と、その原因・修正の根拠：API の呼び出しの失敗（404・401・400・429・タイムアウト）は起きなかった。1回目の回答は finishReason が MAX_TOKENS で、途中で切れた（candidatesTokenCount 508）。原因は、generationConfig の maxOutputTokens を Bedrock のときと同じ 512 にしたことであると考えられる。実装で Bedrock の maxTokens を 1024 に上げたら最後まで届いたので、上限を上げれば直ると考えられる。ただ、今回は Bedrock と条件をそろえるため 512 のままにした。
- 動作の結果（Lambda のログなど）：2026-12-14 07:09（UTC）に、新しい会話で2回質問した。どちらも Using model: gemini-3.5-flash-lite で、Error の行はなかった。1回目（awsのterraformについて教えて）は入力 6・出力 508 トークン、finishReason は MAX_TOKENS、Duration 4,540 ms（別に Init Duration 337 ms）であった。2回目（それを3行でまとめて）は入力 521・出力 108 トークン、STOP、788 ms で、入力には1回目の質問と回答が含まれていた。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：git restore で simplechat/lambda/index.py と simplechat/terraform/lambda.tf を戻し、terraform.tfvars の model_id を us.amazon.nova-lite-v1:0 に書き戻した。plan は Plan: 0 to add, 1 to change, 1 to destroy. で、削除されるのは発展1で加えた gemini-secret-read の権限だけ、更新されるのは aws_lambda_function.chat（source_code_hash が演習の STEP 3 と同じ 97za2F2J… に戻り、環境変数から GEMINI_SECRET_ARN が消え、MODEL_ID が戻る）だけだった。適用後の 2026-12-14 07:36（UTC）の質問では、ログが Using model: us.amazon.nova-lite-v1:0 になり、terraform plan は No changes. になった。Secrets Manager のシークレットは残してあり、片付けのときに削除する。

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

- 片付けの状況：後で行う（予定の時期：12月下旬、発展2に取り組む予定）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
