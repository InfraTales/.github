# InfraTales

**Production AI on AWS — reference architectures with receipts.**

InfraTales is the consulting and open-source vehicle of
[Rahul Ladumor](https://rahulladumor.com): bringing AI into existing software,
and modernising AWS platforms without breaking what already works.

Every flagship repo here is real, tested CDK TypeScript with architecture
diagrams, cost notes, failure modes, and honest labels: modelled costs are
called modelled, undeployed work is called undeployed. No invented metrics.

## Flagship proof

| Repo | Problem it answers |
|---|---|
| [agent-evals-ci](https://github.com/InfraTales/agent-evals-ci) | Can we trust this agent in production? Deterministic evals + regression gate in CI |
| [agentcore-mcp-gateway](https://github.com/InfraTales/agentcore-mcp-gateway) | Existing Lambda functions as MCP tools, with Cognito auth and AgentCore Policy |
| [agentcore-first-agent](https://github.com/InfraTales/agentcore-first-agent) | Order-support agent on Bedrock AgentCore Runtime + Memory (Strands) |
| [s3-vectors-rag](https://github.com/InfraTales/s3-vectors-rag) | RAG on S3 Vectors + Bedrock, with a cost model |
| [bedrock-cost-controls](https://github.com/InfraTales/bedrock-cost-controls) | Per-user token budgets and cheap/capable model routing in front of Bedrock |
| [iam-policy-ci](https://github.com/InfraTales/iam-policy-ci) | Least-privilege IAM you can test in CI with Access Analyzer |
| [serverless-payment-webhooks](https://github.com/InfraTales/serverless-payment-webhooks) | Payment webhooks processed effectively once: HMAC, SQS buffer, DynamoDB idempotency |

## Supporting series

- **$0 AWS series** — stay inside the always-free tier, with alarms:
  [aws-zero-spend-guardrails](https://github.com/InfraTales/aws-zero-spend-guardrails) ·
  [lambda-always-free-api](https://github.com/InfraTales/lambda-always-free-api) ·
  [dynamodb-always-free-design](https://github.com/InfraTales/dynamodb-always-free-design) ·
  [cognito-free-auth](https://github.com/InfraTales/cognito-free-auth) ·
  [free-scheduled-workflows](https://github.com/InfraTales/free-scheduled-workflows) ·
  [free-tier-observability](https://github.com/InfraTales/free-tier-observability)
- **Platform patterns** —
  [durable-approval-workflow](https://github.com/InfraTales/durable-approval-workflow) ·
  [eventbridge-enhanced-bus](https://github.com/InfraTales/eventbridge-enhanced-bus) ·
  [secrets-cost-choice](https://github.com/InfraTales/secrets-cost-choice) ·
  [aws-cdk-private-lambda-document-intake](https://github.com/InfraTales/aws-cdk-private-lambda-document-intake) ·
  [lambda-web-functions-hono](https://github.com/InfraTales/lambda-web-functions-hono)

Older repositories remain available as a reference library; the flagships
above are the maintained, tested core.

## About Rahul

Senior AWS Solution Architect, 9+ years, 5x AWS Community Builder (Serverless),
3x AWS Professional certified. Writing and proof hub:
[rahulladumor.com](https://rahulladumor.com) ·
[LinkedIn](https://www.linkedin.com/in/rahulladumor) ·
[GitHub](https://github.com/rahulladumor)

Contact: [rahul.ladumor@infratales.com](mailto:rahul.ladumor@infratales.com)
