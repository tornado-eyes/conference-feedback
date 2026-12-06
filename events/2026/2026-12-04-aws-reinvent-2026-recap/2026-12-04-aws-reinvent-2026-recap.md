# AWS Black Belt Online Seminar - re:Invent 2026 アップデート速報

12月4日にAWS Black Belt Online Seminar - re:Invent 2026 アップデート速報[10]があり、AI関連の主なアップデートは次の通り。

## Kiro

- **Kiro reviewer（プレビュー）**：PR作成前にコードレビューを実行。IDEで指摘を確認し、チャットで対応可。[1]
- **Shared Kiro Crew／企業向け管理**：チームでエージェントのスキル、メモリ、スケジュールを共有。モデル、ツール、MCPサーバーを組織・グループ・ユーザー単位のポリシーで制御可。[2]

## Amazon Bedrock

- **Amazon Ergo**：ソフトウェア開発やエージェント処理向けのオープンウェイトモデル。Bedrockでは東京・大阪からクロスリージョン推論で利用可。[3] Kiroではプレビュー提供、推論は米国内。[4]
- **Amazon Bedrock Gateway／smart routing（限定プレビュー）**：Bedrock Gatewayでモデルへのアクセスと推論費用を管理し、ユーザー・グループ単位で予算上限を設定可。smart routingはタスクに応じてモデルを自動選択。[5]
- **AI支出管理**：Kiro・Bedrockの支出を一元可視化し、設定した予算しきい値で通知。提供開始時の新規支出停止はBedrockのAWSアカウント単位で利用可。[6]

## AgentCore Gateway関連

- **AgentCore Policyのサードパーティ製ガードレール対応（一般提供）**：東京リージョンで利用可。[7] ストリーミング応答の中断・マスキングにも対応。[8]
- **AgentCore harness connections（プレビュー）**：管理者が許可したGitHubなどの外部サービスや公開MCPエンドポイントを、開発者が認証情報を扱わずにAgentCore harnessから利用可。東京リージョンも対象。[9]

## Ref.

[1] Introducing Kiro reviewer (Preview)  
<https://kiro.dev/changelog/ide/introducing-kiro-reviewer-preview/>  
[2] Kiro launches a shared, self-learning AI workspace to help teams ship software faster  
<https://www.aboutamazon.com/news/aws/kiro-crew-shared-ai-agent-enterprise>  
[3] Amazon ErgoのBedrock提供  
<https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/>  
[4] Amazon Ergo Preview Begins Rolling Out in Kiro  
<https://kiro.dev/changelog/models/amazon-ergo-preview/>
[5] Amazon Bedrock Gateway and smart routing are now available in gated preview  
<https://aws.amazon.com/jp/about-aws/whats-new/2026/12/amazon-bedrock-gateway-smart-routing-gated-preview/>  
[6] AWS announces AI cost governance in AWS Billing and Cost Management  
<https://aws.amazon.com/jp/about-aws/whats-new/2026/12/ai-cost-governance/>  
[7] Amazon Bedrock AgentCore now brings third-party guardrails to AgentCore policy  
<https://aws.amazon.com/jp/about-aws/whats-new/2026/12/agentcore-policy-3-p-guardrails/>  
[8] Release notes for Amazon Bedrock AgentCore  
<https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.html>  
[9] Simplified external tool integration for AgentCore harness is now available in preview  
<https://aws.amazon.com/jp/about-aws/whats-new/2026/11/agentcore-connections-preview/>  
[10] AWS Black Belt Online Seminar - re:Invent 2026 アップデート速報  
<https://pages.awscloud.com/rs/112-TZM-766/images/AWS-Black-Belt_2026_AWS-reInvent-Recap_publish.pdf/>

