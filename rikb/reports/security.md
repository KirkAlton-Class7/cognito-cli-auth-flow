# Security

## Security Model

Cognito User Pools issue identity tokens/access tokens, API Gateway authorizers protect Jedi/Sith routes, Lambda handlers remain intentionally simple, and helper scripts support token acquisition and inspection.

## Observed Security-Relevant Services

- Amazon Cognito
- Amazon API Gateway
- AWS Lambda
- Amazon CloudWatch
- Amazon DynamoDB
- Amazon EventBridge
- AWS WAF
- Amazon S3
- AWS IAM
- Amazon Bedrock
- Amazon SNS

## Risks

- Repository scan found local/generated artifacts that can become source-control or security concerns if tracked.

## Notes

Prior knowledge should assist security review, but live cloud configuration and deployment state still require direct validation before operational conclusions.
