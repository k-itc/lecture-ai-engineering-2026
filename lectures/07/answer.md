# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
Plan: 36 to add, 0 to change, 0 to destroy.

- STEP 3 の plan のうち、aws_lambda_function.chat のブロック（# aws_lambda_function.chat will be created の行から、対応する ` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + arn                            = (known after apply)
      + function_name                  = "simplechat-chat"
      + handler                        = "index.handler"
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + role                           = (known after apply)
      + runtime                        = "python3.12"
      + timeout                        = 30

      + environment {
          + variables = {
              + "MODEL_ID"                 = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN"  = "arn:aws:iam::<ACCOUNT_ID>:role/..."
            }
        }
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の cloudfront_distribution_id：E1MCM31VKZY1BS
- STEP 5 のログイン前の API の結果（curl の 1 行目）： HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T01:11:11.776000+00:00 2026/12/07/[$LATEST]e1d0065b06a94b38ad765048aa60bb81 Using model: us.amazon.nova-lite-v1:0
2026-12-07T01:11:12.534000+00:00 2026/12/07/[$LATEST]e1d0065b06a94b38ad765048aa60bb81 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！再びのご挨拶ありがとうございます。今日は何か特別なことを計画していますか？何かお手伝いできることがあれば、ぜひ教えてください！😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 37, "outputTokens": 41, "totalTokens": 78, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T01:11:12.537000+00:00 2026/12/07/[$LATEST]e1d0065b06a94b38ad765048aa60bb81 REPORT RequestId: a988e1cc-6673-4b0e-93f4-84ec611fd65b Duration: 2569.51 ms Billed Duration: 2941 ms Memory Size: 128 MB Max Memory Used: 90 MB Init Duration: 370.70 ms
```

- 気づき・疑問：
  - API Gateway と Cognito が連携しているため、未ログインのアクセスは 401 で即座に判定・遮断され、Lambda の無駄な起動を抑える安全な構成であることを確認できました。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- やったこと：
  - 演習で構築したチャットアプリのデプロイ、Cognito によるアクセス制限、インフラ構成要素の整理、コスト試算を実施。
  - terraform.tfvars の model_id を変更し、terraform plan の差分確認から再デプロイ、動作検証、切り戻しまでの一連の流れを実施。
- 基礎の記録：
  - 動作: ログイン後にメッセージ送信し、us.amazon.nova-lite-v1:0 から正常に応答が得られたことを確認。
  - 公開範囲: CDN/API はパブリック公開だが、Cognito 認証が必須。未許可アドレスはサインアップ・ログイン不可。
  - 構成: 画面配信(CloudFront/S3)、認証(Cognito User Pool)、API(API Gateway)、バックエンド(Lambda)、LLM(Bedrock)、ログ(CloudWatch Logs)。
  - 月額試算: 100ユーザー×1日10回×月20日（月20,000回）の仮定で、Amazon Nova Lite の推論コストは月額約 $1.80。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - 月額コスト計算および報告文書の整形に AI ツールを活用し、実際のログデータおよび Terraform 差分出力の検証は手動で実施しました。
- 気づき・疑問：
  - terraform plan の差分表示を確認してから apply を適用するプロセスにより、意図しないリソースの破棄（destroy）や変更を防ぐ安全な運用フローを理解できました。


### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
  - terraform.tfvars の model_id を us.amazon.nova-lite-v1:0 から us.amazon.nova-micro-v1:0 に変更。
  - 理由: 推論モデル変更時における plan 差分の確認およびレスポンス動作の比較検証のため。
- plan の差分（最後の行と、変わるリソース）：
  - 最後の行: Plan: 0 to add, 1 to change, 0 to destroy.
  - 変わるリソース: aws_lambda_function.chat（環境変数 MODEL_ID の update in-place）
- 変更の前後の結果（同じ質問での違い）：
  - 変更前: Using model: us.amazon.nova-lite-v1:0 で正常動作
  - 変更後: Using model: us.amazon.nova-micro-v1:0 に切り替わり、正常に応答を取得（Duration: 3219.44 ms, トークン数: input 84 / output 41）。
- 戻し方と、戻した結果：
  - 戻し方: terraform.tfvars の model_id を us.amazon.nova-lite-v1:0 に書き戻し、terraform plan -out=day7.tfplan および terraform apply day7.tfplan を実行。
  - 戻した結果: Apply complete! Resources: 0 added, 1 changed, 0 destroyed. となり、ログで Using model: us.amazon.nova-lite-v1:0 への復帰を確認。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：Deleted bucket simplechat-tfstate-<ACCOUNT_ID>-us-east-1
