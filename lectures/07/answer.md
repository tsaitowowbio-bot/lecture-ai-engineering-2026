# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text

```

- STEP 4 の apply の最後の行：
- STEP 4 の `cloudfront_distribution_id`：
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text

```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
- TerraformでAWSにチャットアプリをデプロイした。AWSのStudentロールを確認し、Reactのビルド、`terraform validate`、`terraform plan`、`terraform apply`を実行した。
- Cognitoでログインして公開チャット画面から短い質問を送り、CloudWatch Logsで使用モデルとトークン数、実行時間を確認した。Lambdaの直接呼び出しも行った。ログインしていない状態のAPIにもアクセスした。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：`Plan: 36 to add, 0 to change, 0 to destroy.`、`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`。CloudFrontのサインイン画面が表示された。Cognitoでログイン後、画面から「AIエンジニアリングとは何ですか？短く説明して。」と質問し、回答が返った。2026年12月14日15:18:59（JST）のログでは `us.amazon.nova-lite-v1:0`、入力14・出力100・合計114トークン、Duration 839.60 ms、Billed Duration 840 ms だった。別途Lambdaを直接呼び出した場合もステータスコード200を確認した（入力14、出力139、Duration 3328.49 ms、初回起動のInit Duration 338.29 ms）。
  - 公開範囲：CloudFrontの画面は公開されているが、質問用のPOST APIはCognito認証が必要。認証なしのAPI呼び出しは実際にHTTP 401だった。自分でサインアップできず、管理者が許可したユーザーだけが利用できる設定だった。
  - 構成：`terraform state list`でCloudFront（`aws_cloudfront_distribution.website`）、S3（`aws_s3_bucket.website`）、Cognito（`aws_cognito_user_pool.chatbot`）、API Gateway（`aws_api_gateway_rest_api.chatbot`）、Lambda（`aws_lambda_function.chat`）、CloudWatch Logs（`aws_cloudwatch_log_group.chat_lambda`）を確認した。LambdaからBedrockを呼び出し、IAMロールで呼び出し権限を管理する。Terraformのstateは別のS3バケットへ保存した。
  - 月額試算：100人が1日10回、月20日利用すると仮定して20,000回/月。Nova Liteの単価は入力100万トークン当たり0.06 USD、出力100万トークン当たり0.24 USD。画面からの1回分の観測値（入力14、出力100）で計算すると、20,000×(14×0.06/1,000,000 + 100×0.24/1,000,000) = 0.4968 USD/月（約0.50 USD）（推論のみ、無料枠適用前）。会話履歴や長い回答で増える点、Lambda・API Gateway・CloudFront・S3・CloudWatch Logs等の費用は別にかかる点に注意する。単価の参照：AWS公式 https://aws.amazon.com/bedrock/pricing/ および https://aws.amazon.com/blogs/machine-learning/prompting-for-the-best-price-performance/ 。
- AI ツールを使った箇所と、自分で確かめた範囲：ChatGPTでCodespaces上のコマンドを実行、ログを整理し、費用を計算した。本人はAWSのSSO認証、CLIアクセス許可、チャット画面へのログインを行った。ChatGPTが画面からの質問と回答を確認した。
- 気づき・疑問：
- 画面が公開されることと、APIが公開利用可能になることは別で、実際に401で認証の役割を確認できた。
- Lambdaは実行時間、モデルはトークン数が料金に関係するため、どこがコストに影響しているか個別に測る必要があると思った。
- Codespacesを停止しても作成したAWSリソースは残るため、動作確認が終わったら片付けが必要。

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
