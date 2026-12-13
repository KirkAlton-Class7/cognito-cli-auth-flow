# Architecture

## Architecture Summary

The repository is organized around parallel HTTP API and REST API implementations, shared Lambda handlers and helper scripts, token-detector extensions, and screenshot-backed lab walkthroughs.

## Components

- **HTTP API Implementation**: Cognito JWT authorizer implementation using API Gateway HTTP API.
- **REST API Implementation**: Cognito User Pool authorizer implementation using API Gateway REST API and Terraform resources.
- **Token Detector Extension**: Token-use tracking extension with supporting Lambda code, scripts, runbooks, and labs.
- **Shared Lambda Handlers**: Jedi Python and Sith Node.js route handlers reused by implementations.
- **Token Helper Scripts**: Python helper scripts for SECRET_HASH generation, token retrieval, and token claim inspection.
- **Screenshot Assets**: Screenshot sequence supporting lab walkthroughs.

## Execution Model

Users follow CLI or console runbooks, package Lambda handlers, deploy HTTP API or REST API implementations, authenticate through Cognito, retrieve tokens with helper scripts, and validate protected API routes.

## Deployment Model

Manual and Terraform-supported AWS deployment across Cognito, API Gateway, Lambda, IAM, CloudWatch, DynamoDB, EventBridge, and WAF resources depending on implementation path.

## Trust Boundaries

- Developer workstation to AWS APIs: Helper scripts and Terraform run locally and call AWS APIs using configured credentials.
- Cognito token boundary: Cognito issues tokens that API Gateway validates before invoking protected route handlers.
- API Gateway to Lambda integration: API Gateway authorizers gate access before routing requests to Lambda functions.
