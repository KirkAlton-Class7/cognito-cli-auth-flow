# Cognito Auth Flow - HTTPS Lab - Console

## Purpose

Build the Cognito Auth Flow HTTP API lab in the AWS Console, then practice MFA enrollment, Cognito challenge responses, token helper scripts, and protected Jedi/Sith route validation.

### Details

Lab details:

- Cognito User Pool and app clients for managed login, token helper scripts, and `SECRET_HASH` practice
- Chewbacca test user with software-token MFA
- Jedi Python Lambda and Sith Node.js Lambda route handlers
- API Gateway HTTP API routes, Lambda integrations, JWT authorizer, and `prod` stage
- Protected `/prod/jedi` and `/prod/sith` routes using Cognito-issued JWT access tokens
- Manual `USER_AUTH`, `SELECT_CHALLENGE`, `PASSWORD`, and `SOFTWARE_TOKEN_MFA` practice path
- Managed Login page, access-token route tests, CloudWatch validation evidence, and final concept checks


## Prerequisites

### Dependencies

#### Applications

| Dependency | Requirement |
| --- | --- |
| AWS Console and browser | Create resources visually and complete browser-based login or validation steps. |
| AWS CLI | Create, update, describe, validate, and tear down AWS resources. |
| jq | Parse JSON responses and export generated IDs, tokens, or ARNs. |
| Python 3 | Run helper scripts and package Python-based Lambda code when required. |
| zip | Package Lambda source files for upload. |
| curl | Validate API routes and HTTP responses. |

#### Infrastructure

| Dependency | Requirement |
| --- | --- |
| AWS account and region | Create the HTTPS lab resources in the intended account and region. |
| IAM capability | Create roles, attach policies, and add Lambda invoke permissions. |
| Local workspace | Copy `env.example` to `.env` and keep lab values grouped as resources are created. |

#### Access Requirements

| Dependency | Requirement |
| --- | --- |
| AWS credentials | Use credentials with permission to manage IAM, Lambda, API Gateway, Cognito, and CloudWatch. |
| Authenticator app | Generate valid TOTP codes for software-token MFA practice. |
| Lab sandbox when directed | Use sandbox folders for local edits or copied starter files instead of pre-filled quick deployments. |

#### APIs And Services

| Dependency | Requirement |
| --- | --- |
| Amazon Cognito | User Pool, app clients, software-token MFA, managed login, and auth challenge flows. |
| AWS Lambda | Jedi Python and Sith Node.js route handlers. |
| API Gateway HTTP API | Routes, Lambda integrations, stage configuration, and JWT authorizer. |
| IAM | Execution roles and Lambda permissions. |
| CloudWatch Logs | Evidence for direct Lambda invocation and authorized route execution. |

### Supporting Files

| File | Use |
| --- | --- |
| [`../env.example`](../env.example) | Lab value template copied to `.env` before building. |
| [`../LAB-README.md`](../LAB-README.md) | Lab overview, path selection, asset map, and concept overview. |
| [`LAB-CLI.md`](LAB-CLI.md) | Companion lab path for the same deployment. |
| [`TEARDOWN_HTTPS.md`](TEARDOWN_HTTPS.md) | Lab teardown for resources created by this lab. |
| [`../../../../shared/lambda-code/`](../../../../shared/lambda-code/) | Shared Jedi and Sith Lambda handlers copied or packaged during the lab. |
| [`../../../../shared/scripts/`](../../../../shared/scripts/) | Secret hash and token helper scripts used after manual auth flow practice. |
| [`../../../../requirements.txt`](../../../../requirements.txt) | Python dependencies for token helper scripts. |
| [`../../../../assets/images/`](../../../../assets/images/) | Screenshots placed near matching lab steps. |

### Authentication and Authorization Flow

```text
User initiates authentication with Amazon Cognito
        ↓
Cognito validates credentials and required MFA challenges
        ↓
Cognito issues JWT tokens
        ↓
Client sends an API request with an access token
        ↓
API Gateway validates the JWT signature, claims, and required scope
        ↓
Authorized requests are routed to the appropriate Lambda function
        ↓
Unauthorized requests are rejected by API Gateway
        ↓
CloudWatch logs and metrics provide visibility into request processing
```

This flow uses:

- Chewbacca test user
- Cognito User Pool
- default public app client for token helper scripts
- additional secret-bearing CLI app client for `SECRET_HASH`
- `USER_AUTH` and `SELECT_CHALLENGE`
- `PASSWORD`
- `SOFTWARE_TOKEN_MFA`
- Cognito access token
- API Gateway HTTP API JWT authorizer
- protected `/prod/jedi` and `/prod/sith` Lambda routes

> [!IMPORTANT]
> HTTP API JWT authorizers validate issuer, audience, token lifetime, and route authorization settings. Use the Cognito access token for protected route tests in this lab and runbook family.

### Environment Checks

Confirm AWS identity:

```bash
aws sts get-caller-identity
```

Set the repo root before running packaging, helper scripts, or validation commands:

```bash
export REPO_ROOT="<COGNITO_CLI_AUTH_FLOW_REPO_ROOT>"
cd "$REPO_ROOT"
```
---

# Preparation

## 1. Create And Load The Environment File

An environment file helps simplify deployment and provides a record of planned values and resource outputs. You will copy the dotenv template, rename the copy to `.env`, update initial values, then reload it before running commands that depend on those values.

Copy the template:

```bash
cp "$REPO_ROOT/HTTPS/labs/cognito-auth-flow-HTTPS/env.example" \
  "$REPO_ROOT/HTTPS/labs/cognito-auth-flow-HTTPS/.env"
```

Set the environment file path:

```bash
export LAB_ENV="$REPO_ROOT/HTTPS/labs/cognito-auth-flow-HTTPS/.env"
```

Get the AWS account ID:

```bash
aws sts get-caller-identity --query Account --output text
```

Open `.env` in VS Code or your editor of choice:

```bash
code "$LAB_ENV"
```

In `.env`, update the foundational inputs and review the planned values before building. Run `git rev-parse --show-toplevel` inside the Cognito checkout and paste its output as the value of `REPO_ROOT`.

```bash
REPO_ROOT="/absolute/path/to/cognito-cli-auth-flow"
AWS_ACCOUNT_ID="123456789012"
AWS_REGION="us-east-1"
PROJECT_NAME="chewbacca-auth-http"
TEST_USERNAME="chewbacca"
TEST_EMAIL="chewbacca@example.com"
TEST_PASSWORD="Wookiee#2026!"
TEMP_PASSWORD="Wookiee#TEMP1!"
```

Save `.env`, then load it for the build phase:

```bash
set -a
source "$LAB_ENV"
set +a
```

Validate the starting values before building:

```bash
echo "AWS_REGION=$AWS_REGION"
echo "AWS_ACCOUNT_ID=$AWS_ACCOUNT_ID"
echo "PROJECT_NAME=$PROJECT_NAME"
echo "JEDI_FUNCTION=$JEDI_FUNCTION"
echo "SITH_FUNCTION=$SITH_FUNCTION"
echo "API_NAME=$API_NAME"
echo "USER_POOL_NAME=$USER_POOL_NAME"
echo "AUTHORIZER_NAME=$AUTHORIZER_NAME"
```

> [!NOTE]
> Keep stable infrastructure values in `.env`. Keep short-lived values like `SESSION`, `TOTP_CODE`, `SECRET_HASH`, `ACCESS_TOKEN`, `ID_TOKEN`, `REFRESH_TOKEN`, and full auth responses in the terminal only.


---

# Lambda Foundation

## 2. Create Lambda Execution Roles

This build uses separate Lambda execution roles for the Python Jedi function and the Node Sith function.

### Steps

Create the Python Lambda role first.

1. Open **IAM**.
2. Click **Roles**.
3. Click **Create role**.
4. Choose trusted entity type **AWS service**.
5. Choose use case **Lambda**.
6. Click **Next**.

7. Search for `AWSLambdaBasicExecutionRole`.
8. Select the `AWSLambdaBasicExecutionRole` policy.
9. Click **Next**.

> TODO: Updated screenshot.
![Lambda execution role policy selection](../../../../assets/images/005-lambda-role-policy-selection.png)

10. Set the role name to `chewbacca-auth-http-lambda-python-role`.

> TODO: Updated screenshot.
![Lambda execution role name](../../../../assets/images/082-lambda-execution-role-name.png)

11. Review the permissions summary.

> TODO: Updated screenshot.
![Lambda role permission policy summary](../../../../assets/images/037-lambda-role-policy-summary.png)

12. Click **Create role**.
13. Repeat the same steps for the Node role and name it `chewbacca-auth-http-lambda-node-role`.
14. Give IAM a few seconds to propagate before creating Lambda functions.

## 3. Package Lambda Code

Package the shared Lambda handlers with the default filenames expected by the Lambda console handlers.

```bash
cd "$REPO_ROOT/shared/lambda-code"

cp jedi_python.py lambda_function.py
zip jedi-python.zip lambda_function.py

cp sith_node.js index.js
zip sith-node.zip index.js
```

Validation:

```bash
ls -lh jedi-python.zip sith-node.zip
```

Packaging confirmation:

> TODO: Updated screenshot.
![Package Lambda ZIP files](../../../../assets/images/095-package-lambda-zips.png)

## 4. Create The Lambda Functions

Create both Lambda functions in the console first, then use the CLI reference if you want to build the same resources from exported values.

### 4.1 Jedi Python Lambda

#### Steps

| Setting | Value |
| --- | --- |
| Function name | `chewbacca-auth-http-jedi-python` |
| Runtime | Python 3.12 |
| Execution role | `chewbacca-auth-http-lambda-python-role` |
| Handler | `lambda_function.lambda_handler` |
| ZIP file | `shared/lambda-code/jedi-python.zip` |

1. Open **Lambda**.
2. Click **Create function**.
3. Select **Author from scratch**.
4. Set **Function name** to `chewbacca-auth-http-jedi-python`.
5. Set **Runtime** to **Python 3.12**.
6. Under permissions, choose **Use an existing role**.
7. Select `chewbacca-auth-http-lambda-python-role`.
8. Click **Create function**.

> TODO: Updated screenshot.
![Create Jedi Python Lambda](../../../../assets/images/084-create-jedi-python-lambda.png)

9. On the function page, open the **Code** tab.
10. Click **Upload from**.
11. Select **.zip file**.

> TODO: Updated screenshot.
![Select Lambda ZIP file](../../../../assets/images/085-select-lambda-zip.png)

12. Select `shared/lambda-code/jedi-python.zip`.
13. Click **Save**.

> TODO: Updated screenshot.
![Update Lambda from ZIP file](../../../../assets/images/046-update-lambda-zip.png)

14. Confirm Lambda reports a successful code update.

If the editor still has the old default `lambda_function.py` tab open, Lambda may show a success message and a file-not-found editor error at the same time.

> TODO: Updated screenshot.
![Upload success with stale editor tab error](../../../../assets/images/060-upload-success-stale-tab-error.png)

15. Close the stale editor tab.
16. Open the uploaded `lambda_function.py`.

> TODO: Updated screenshot.
![Upload success after closing stale tab](../../../../assets/images/019-upload-success-tab-closed.png)

17. If the stale tab is still visible, click the new file or close the old tab to clear the editor error.

> TODO: Updated screenshot.
![Clear the old Lambda editor tab](../../../../assets/images/035-clear-stale-lambda-tab.png)

18. If you uploaded `jedi_python.py` directly instead of the prepared ZIP, right-click `jedi_python.py`.

> TODO: Updated screenshot.
![Right-click Lambda source file](../../../../assets/images/077-right-click-lambda-file.png)

19. Rename it to `lambda_function.py`.
20. Confirm the handler remains `lambda_function.lambda_handler`.

> TODO: Updated screenshot.
![Rename Python Lambda file](../../../../assets/images/007-rename-python-lambda-file.png)

### 4.2 Sith Node Lambda

#### Steps

| Setting | Value |
| --- | --- |
| Function name | `chewbacca-auth-http-sith-node` |
| Runtime | Node.js 20.x |
| Execution role | `chewbacca-auth-http-lambda-node-role` |
| Handler | `index.handler` |
| ZIP file | `shared/lambda-code/sith-node.zip` |

1. Return to **Lambda**.
2. Click **Create function**.
3. Select **Author from scratch**.
4. Set **Function name** to `chewbacca-auth-http-sith-node`.
5. Set **Runtime** to **Node.js 20.x**.
6. Under permissions, choose **Use an existing role**.
7. Select `chewbacca-auth-http-lambda-node-role`.
8. Click **Create function**.

> TODO: Updated screenshot.
![Create Sith Node Lambda](../../../../assets/images/036-create-sith-node-lambda.png)

9. Open the **Code** tab.
10. Click **Upload from**.
11. Select **.zip file**.
12. Select `shared/lambda-code/sith-node.zip`.
13. Click **Save**.
14. If you uploaded `sith_node.js` directly instead of the prepared ZIP, rename it to `index.js`.
15. Confirm the handler remains `index.handler`.

> TODO: Updated screenshot.
![Rename Node Lambda file](../../../../assets/images/028-rename-node-lambda-file.png)

> [!WARNING]
> Lambda handler names must match both the file name and exported function name. Python uses `lambda_function.lambda_handler`. Node uses `index.handler`. A mismatched handler causes runtime import errors even when the uploaded code is correct.

### 4.3 Confirm Lambda Permissions And Export ARNs

#### Steps

If the console created an automatic execution role, switch each function to the matching role from this lab.

1. Open the Lambda function.
2. Click **Configuration**.
3. Click **Permissions**.

> TODO: Updated screenshot.
![Lambda permissions configuration](../../../../assets/images/034-lambda-permissions-config.png)

4. Click **Edit** in the execution role section.

> TODO: Updated screenshot.
![Edit Lambda execution role](../../../../assets/images/073-edit-lambda-role.png)

5. Select the matching role.

| Function | Execution role |
| --- | --- |
| Jedi Python | `chewbacca-auth-http-lambda-python-role` |
| Sith Node | `chewbacca-auth-http-lambda-node-role` |

> TODO: Updated screenshot.
![Select execution role](../../../../assets/images/058-select-execution-role.png)

6. Click **Save**.

> TODO: Updated screenshot.
![Role update successful](../../../../assets/images/091-lambda-role-updated.png)

7. Choose **Deploy** after code or configuration changes.
8. Repeat for the Sith Node function.

After creating the functions, export the function ARNs. This is part of the clickops workflow too: copy the function ARNs from the Lambda overview page, or use the CLI commands below.

```bash
export JEDI_FUNCTION_ARN=$(aws lambda get-function \
  --function-name "$JEDI_FUNCTION" \
  --query 'Configuration.FunctionArn' \
  --output text \
  --region "$AWS_REGION")

export SITH_FUNCTION_ARN=$(aws lambda get-function \
  --function-name "$SITH_FUNCTION" \
  --query 'Configuration.FunctionArn' \
  --output text \
  --region "$AWS_REGION")

echo "$JEDI_FUNCTION_ARN"
echo "$SITH_FUNCTION_ARN"
```

Function ARN export validation:

> TODO: Updated screenshot.
![Export function ARNs and validate](../../../../assets/images/110-validate-function-arns.png)

## 5. Test Lambda Directly

Invoke the Python Lambda:

```bash
aws lambda invoke \
  --function-name "$JEDI_FUNCTION" \
  --payload '{"queryStringParameters":{"name":"Chewbacca"}}' \
  --cli-binary-format raw-in-base64-out \
  /tmp/chewbacca-rest-jedi-response.json \
  --region "$AWS_REGION"

jq . /tmp/chewbacca-rest-jedi-response.json
```

Expected:

```text
Jedi route returns 200 and a Python Jedi Council message.
```

Jedi Python direct test:

> TODO: Updated screenshot.
![Jedi Python direct Lambda test](../../../../assets/images/056-jedi-python-lambda-test.png)

Jedi Python invoke success:

> TODO: Updated screenshot.
![Jedi Python invoke success](../../../../assets/images/027-jedi-python-invoke-success.png)

Invoke the Node Lambda:

```bash
aws lambda invoke \
  --function-name "$SITH_FUNCTION" \
  --payload '{"queryStringParameters":{"name":"Chewbacca"}}' \
  --cli-binary-format raw-in-base64-out \
  /tmp/chewbacca-rest-sith-response.json \
  --region "$AWS_REGION"

jq . /tmp/chewbacca-rest-sith-response.json
```

Expected:

```text
Sith route returns 200 and a Node Sith message.
```

Sith Node invoke success:

> TODO: Updated screenshot.
![Sith Node invoke success](../../../../assets/images/023-sith-node-invoke-success.png)


---

# API Gateway Baseline

## 6. Create The HTTP API

Console navigation: **API Gateway** -> **Create API** -> **HTTP API** -> API name from `API_NAME`.

> [!IMPORTANT]
> Keep these values handy for route tests and authorizer setup:

| Parameter | Console Location | Value |
| --- | --- | --- |
| API name | API Gateway HTTP API details | `chewbacca-auth-http-api` |
| API ID | API Gateway HTTP API details | `<API_ID>` |
| Invoke URL / endpoint | API Gateway stage details | `<API_ENDPOINT>` |
| Stage name | API Gateway stages | `prod` |

Equivalent CLI reference:

```bash
export API_ID=$(aws apigatewayv2 create-api \
  --name "$API_NAME" \
  --protocol-type HTTP \
  --query 'ApiId' \
  --output text \
  --region "$AWS_REGION")
```

Export the endpoint:

```bash
export API_ENDPOINT=$(aws apigatewayv2 get-api \
  --api-id "$API_ID" \
  --query 'ApiEndpoint' \
  --output text \
  --region "$AWS_REGION")
```

Validation:

```bash
echo "$API_ID"
echo "$API_ENDPOINT"
```

## 7. Add HTTP API Routes And Lambda Proxy Integrations

In the console, add Lambda integrations for `jedi` and `sith`, then create the `GET /jedi` and `GET /sith` routes. Keep the `prod` stage auto-deployed.

Equivalent CLI reference for the Jedi integration:

```bash
export JEDI_INTEGRATION_ID=$(aws apigatewayv2 create-integration \
  --api-id "$API_ID" \
  --integration-type AWS_PROXY \
  --integration-uri "arn:aws:apigateway:${AWS_REGION}:lambda:path/2015-03-31/functions/${JEDI_FUNCTION_ARN}/invocations" \
  --payload-format-version "2.0" \
  --query 'IntegrationId' \
  --output text \
  --region "$AWS_REGION")
```

Create the Sith integration:

```bash
export SITH_INTEGRATION_ID=$(aws apigatewayv2 create-integration \
  --api-id "$API_ID" \
  --integration-type AWS_PROXY \
  --integration-uri "arn:aws:apigateway:${AWS_REGION}:lambda:path/2015-03-31/functions/${SITH_FUNCTION_ARN}/invocations" \
  --payload-format-version "2.0" \
  --query 'IntegrationId' \
  --output text \
  --region "$AWS_REGION")
```

Create routes:

```bash
aws apigatewayv2 create-route \
  --api-id "$API_ID" \
  --route-key "GET /jedi" \
  --target "integrations/$JEDI_INTEGRATION_ID" \
  --region "$AWS_REGION"

aws apigatewayv2 create-route \
  --api-id "$API_ID" \
  --route-key "GET /sith" \
  --target "integrations/$SITH_INTEGRATION_ID" \
  --region "$AWS_REGION"
```

Create the `prod` stage:

```bash
aws apigatewayv2 create-stage \
  --api-id "$API_ID" \
  --stage-name prod \
  --auto-deploy \
  --region "$AWS_REGION"
```

Allow API Gateway to invoke Lambda:

```bash
aws lambda add-permission \
  --function-name "$JEDI_FUNCTION" \
  --statement-id "${API_ID}-jedi-invoke" \
  --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:${AWS_REGION}:${AWS_ACCOUNT_ID}:${API_ID}/*/*/jedi" \
  --region "$AWS_REGION"

aws lambda add-permission \
  --function-name "$SITH_FUNCTION" \
  --statement-id "${API_ID}-sith-invoke" \
  --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:${AWS_REGION}:${AWS_ACCOUNT_ID}:${API_ID}/*/*/sith" \
  --region "$AWS_REGION"
```

## 8. Test Unprotected HTTP API Paths Without A Token

Before adding the authorizer, prove routing works. These requests should return `200` and create Lambda logs.

This checkpoint proves the HTTP API route, Lambda integration, Lambda permission, and function code work before authorization is added.

```bash
curl -i "${API_ENDPOINT}/prod/jedi?name=Chewbacca"
curl -i "${API_ENDPOINT}/prod/sith?name=Chewbacca"
```

Expected:

```text
{"message":"Welcome Chewbacca. The Python Jedi Council accepts your request.",...}
{"message":"WELCOME CHEWBACCA. THE NODE SITH ROUTE HAS FELT YOUR PRESENCE.",...}
```

Both unprotected route tests:

> TODO: Updated screenshot.
![Unprotected API route tests](../../../../assets/images/015-unprotected-api-tests.png)

Validation:

- API Gateway reaches both Lambda functions.
- CloudWatch logs show API Gateway event payloads.
- The event shape is different from the direct Lambda test payload.


---

# Cognito Identity Configuration

## 9. Create The Cognito User Pool

### Steps

1. Open **Amazon Cognito**.
2. Click **User pools**.
3. Click **Create user pool**.

> TODO: Updated screenshot.
![Select create user pool](../../../../assets/images/078-select-create-user-pool.png)

4. For **Application type**, select **Single page application**.

> TODO: Updated screenshot.
![User pool application type](../../../../assets/images/074-user-pool-application-type.png)

5. Set **User pool name** to `chewbacca-auth-http-users`.
6. Under sign-in identifiers, select **Email** and **Username**.
7. Under required sign-up attributes, select **Birthdate**, **Email**, **Name**, and **Phone number**.
8. Continue through the remaining configuration screens.

> TODO: Updated screenshot.
![User pool configuration](../../../../assets/images/068-user-pool-configuration.png)

9. Click **Create user pool**.

> TODO: Updated screenshot.
![Create user pool success](../../../../assets/images/059-user-pool-created.png)

10. If Cognito generated a default name, open the user pool **Overview** page.
11. Click **Rename**.

> TODO: Updated screenshot.
![Select rename user pool](../../../../assets/images/013-select-rename-user-pool.png)

12. Replace the default name with `chewbacca-auth-http-users`.

> TODO: Updated screenshot.
![Rename user pool](../../../../assets/images/017-rename-user-pool.png)

13. Save the rename.

> TODO: Updated screenshot.
![User pool rename success](../../../../assets/images/031-user-pool-renamed.png)

14. On the user pool overview page, copy the user pool ID.

> TODO: Updated screenshot.
![User pool ID](../../../../assets/images/090-user-pool-id.png)

15. Export the user pool ID for the remaining commands:

```bash
export USER_POOL_ID="<USER_POOL_ID_FROM_CONSOLE>"
```

16. Export the issuer and user pool ARN:

```bash
export COGNITO_ISSUER="https://cognito-idp.${AWS_REGION}.amazonaws.com/${USER_POOL_ID}"
export USER_POOL_ARN="arn:aws:cognito-idp:${AWS_REGION}:${AWS_ACCOUNT_ID}:userpool/${USER_POOL_ID}"

echo "$USER_POOL_ID"
echo "$COGNITO_ISSUER"
echo "$USER_POOL_ARN"
```

> TODO: Updated screenshot.
![User pool export validation](../../../../assets/images/102-user-pool-export-validation.png)

## 10. Enable Software Token MFA

### Steps

1. Open the user pool.
2. Click **Authentication**.
3. Click **Sign-in**.
4. In the **Multi-factor authentication** tile, click **Edit**.

> TODO: Updated screenshot.
![Select edit MFA](../../../../assets/images/066-select-edit-mfa.png)

5. Under **MFA authentication**, choose **Require MFA - Recommended**.
6. Under MFA methods, select **Authenticator apps**.
7. Click **Save**.

> TODO: Updated screenshot.
![Edit MFA settings](../../../../assets/images/020-edit-mfa-settings.png)

## 11. Configure App Clients

This build uses two app clients:

| Client | Secret | Purpose |
| --- | --- | --- |
| Default `chewbacca-auth-http-users` client | No secret | Managed login and token helper scripts |
| Additional `chewbacca-auth-http-cli-client` client | Secret | Manual CLI flow with `SECRET_HASH` |

### 11.1 Edit The Default No-Secret App Client

#### Steps

1. In the user pool, click **Applications**.
2. Click **App clients**.
3. Click the default `chewbacca-auth-http-users` app client.
4. In the **App client information** tile, click **Edit**.

> TODO: Updated screenshot.
![Select edit default app client information](../../../../assets/images/051-select-edit-default-client.png)

5. Enable these authentication flows:

- Choice-based sign-in: `ALLOW_USER_AUTH`
- Sign in with username and password: `ALLOW_USER_PASSWORD_AUTH`
- Sign in with secure remote password: `ALLOW_USER_SRP_AUTH`
- Get new user tokens from existing authenticated sessions: `ALLOW_REFRESH_TOKEN_AUTH`

6. Set the token values (choose one):

**Short-Lived Token Values**

| Token setting | Value |
| --- | --- |
| Authentication flow session duration | 5 minutes |
| Access token expiration | 15 minutes |
| ID token expiration | 15 minutes |
| Refresh token expiration | 1 day |

**Standard Token Values**

| Token setting | Value |
| --- | --- |
| Authentication flow session duration | 5 minutes |
| Access token expiration | 60 minutes |
| ID token expiration | 60 minutes |
| Refresh token expiration | 1 day |

> [!NOTE]
> The Short-Lived Token Values are intentionally lowered so tokens expire more frequently. This is good for labs because it improves token visibility; however, it also produces timed pressure. If you experience difficulty completing the authentication flow with short-lived values, use the standard values above. If session expiration keeps interrupting authentication, return here and confirm the app client duration settings.

> TODO: Updated screenshot.
![Default app client auth flow settings](../../../../assets/images/040-default-client-auth-flow.png)

7. Click **Save changes**.

> TODO: Updated screenshot.
![Edit default app client success](../../../../assets/images/101-default-client-edited.png)

8. Copy the default no-secret app client ID and export it:

```bash
export COGNITO_PUBLIC_CLIENT_ID="<DEFAULT_NO_SECRET_CLIENT_ID>"
```


### 11.2 Create The Additional Secret-Bearing CLI App Client

> [!IMPORTANT]
> This step is optional: Only create a secret-bearing app client if you need to validate `SECRET_HASH` flows.

Create this app client only when you need to validate `SECRET_HASH` flows.

#### Steps

1. In the user pool, click **Applications**.
2. Click **App clients**.
3. Click **Create app client**.

> TODO: Updated screenshot.
![Select create app client](../../../../assets/images/029-select-create-app-client.png)

4. In **Define your application**, set these values:

| Setting | Value |
| --- | --- |
| Application type | Traditional web application |
| App client name | `chewbacca-auth-http-cli-client` |
| Client secret | Generate client secret |
| Token values | Use either the Short-Lived Token Values or Standard Token Values from the default app client section |

> TODO: Updated screenshot.
![CLI app client configuration](../../../../assets/images/030-cli-client-configuration.png)

5. Click **Create app client**.

> TODO: Updated screenshot.
![CLI app client created successfully](../../../../assets/images/002-cli-client-created.png)

6. Open the new `chewbacca-auth-http-cli-client` app client.
7. In the **App client information** tile, click **Edit**.

> TODO: Updated screenshot.
![Select edit CLI app client information](../../../../assets/images/048-select-edit-cli-client.png)

8. Enable these authentication flows:

- Choice-based sign-in: `ALLOW_USER_AUTH`
- Sign in with username and password: `ALLOW_USER_PASSWORD_AUTH`
- Sign in with secure remote password: `ALLOW_USER_SRP_AUTH`
- Get new user tokens from existing authenticated sessions: `ALLOW_REFRESH_TOKEN_AUTH`

> TODO: Updated screenshot.
![CLI app client auth flow settings](../../../../assets/images/026-cli-client-auth-flow.png)

9. Confirm the token duration values match the option you selected:

**Short-Lived Token Values**

| Token setting | Value |
| --- | --- |
| Authentication flow session duration | 5 minutes |
| Access token expiration | 15 minutes |
| ID token expiration | 15 minutes |
| Refresh token expiration | 1 day |

**Standard Token Values**

| Token setting | Value |
| --- | --- |
| Authentication flow session duration | 5 minutes |
| Access token expiration | 60 minutes |
| ID token expiration | 60 minutes |
| Refresh token expiration | 1 day |

10. Click **Save changes**.

> TODO: Updated screenshot.
![Edit CLI app client success](../../../../assets/images/108-cli-client-edited.png)

11. On the app client page, copy the client ID.

> TODO: Updated screenshot.
![Get CLI app client ID](../../../../assets/images/004-get-cli-client-id.png)

12. Export it:

```bash
export CLIENT_ID="<CLI_SECRET_CLIENT_ID>"
```

13. Click **Show client secret**.
14. Copy the client secret and export it:

```bash
export CLIENT_SECRET="<CLI_CLIENT_SECRET>"
```

15. Describe the app client and validate the exported values:

```bash
export CLIENT_JSON=$(aws cognito-idp describe-user-pool-client \
  --user-pool-id "$USER_POOL_ID" \
  --client-id "$CLIENT_ID" \
  --query 'UserPoolClient' \
  --output json \
  --region "$AWS_REGION")

echo "$CLIENT_ID"
echo "${CLIENT_SECRET:0:8}..."
echo "$CLIENT_JSON" | jq '{ClientName,ExplicitAuthFlows,AccessTokenValidity,IdTokenValidity,RefreshTokenValidity,TokenValidityUnits}'
```

> TODO: Updated screenshot.
![Export and validate CLI app client JSON](../../../../assets/images/052-validate-cli-client-json.png)

> [!IMPORTANT]
> Do not commit real secrets. The export command stores the full client secret, but the validation command in this lab only prints a short prefix for validation.

### 11.3 Create Managed Login Styling

#### Steps

1. In the user pool, click **Branding**.
2. Click **Managed login**.
3. Click **Create style** in the styles tile.

> [!NOTE]
> Cognito managed login can show a browser error if a login page style has not been created and assigned. Create the style before using **View login page**.

If you try to view the login page before creating a style, you may see this browser error:

> TODO: Updated screenshot.
![Login page error before style setup](../../../../assets/images/039-login-page-style-error.png)

> TODO: Updated screenshot.
![Select create style](../../../../assets/images/106-select-create-login-style.png)

4. Select `chewbacca-auth-http-cli-client`.

> TODO: Updated screenshot.
![Select CLI app client for login style](../../../../assets/images/062-select-login-style-app-client.png)

5. Click **Create**.

> TODO: Updated screenshot.
![Login style creation success](../../../../assets/images/016-login-style-created.png)

6. Click the **Assigned app client** to return to the app client page.
7. Click **View login page**.

> TODO: Updated screenshot.
![Select view login page](../../../../assets/images/086-select-view-login-page.png)

8. Confirm the CLI app client login page opens.

> TODO: Updated screenshot.
![CLI app client login page](../../../../assets/images/087-app-client-login-page.png)

## 12. Create The Test User

This lab includes both admin-created user flow and managed-login completion flow.

### 12.1 Admin Create The User

#### Steps

1. Open the user pool.
2. Click **Users**.
3. Click **Create user**.

> TODO: Updated screenshot.
![Select create user](../../../../assets/images/044-select-create-user.png)

4. Enter these values:

| Setting | Value |
| --- | --- |
| Username | `chewbacca` |
| Email | `$TEST_EMAIL` |
| Invitation | Do not send invitation |
| Temporary password | `Wookiee#TEMP1!` |

> TODO: Updated screenshot.
![User information](../../../../assets/images/070-user-information.png)

5. Click **Create user**.

> TODO: Updated screenshot.
![User created successfully in console](../../../../assets/images/089-user-created-console.png)

### 12.2 Managed Login Completion Path

Use this option when you want the user to experience the hosted Cognito login flow:

#### Steps

1. Open **View login page** from the app client.

> TODO: Updated screenshot.
![View CLI app client login page](../../../../assets/images/071-view-app-client-login-page.png)

2. Sign in with username `chewbacca`.
3. Enter temporary password `Wookiee#TEMP1!`.

> TODO: Updated screenshot.
![CLI app sign-in](../../../../assets/images/011-app-client-sign-in.png)

> TODO: Updated screenshot.
![CLI app sign-in screen](../../../../assets/images/088-app-client-sign-in-screen.png)

4. Change password to `Wookiee#2026!`.
5. Enter full name `Chewbacca Raaawr`.
6. Enter a real phone number if prompted.

> TODO: Updated screenshot.
![CLI app change password](../../../../assets/images/047-app-client-change-password.png)

If the challenge takes too long, Cognito may show a session expiration warning:

> TODO: Updated screenshot.
![Session expired warning](../../../../assets/images/100-session-expired-warning.png)

7. Set up authenticator app MFA.

> TODO: Updated screenshot.
![Set up authenticator app](../../../../assets/images/024-set-up-authenticator-app.png)

8. Scan the QR code or click **Show secret key** and add the key manually to your authenticator app.

> TODO: Updated screenshot.
![Desktop authenticator setup](../../../../assets/images/105-authenticator-secret-setup.png)

9. Enter the current authenticator code.

> TODO: Updated screenshot.
![Desktop authenticator code generated](../../../../assets/images/092-authenticator-code-generated.png)

10. Click **Sign in**.

> TODO: Updated screenshot.
![Successful sign-in](../../../../assets/images/032-successful-sign-in.png)

> [!NOTE]
> It is common to see expired session warnings during early lab passes. This confirms the auth flow session duration is enforcing time pressure. The authentication challenge must be completed within the configured 5-minute session duration. If session expiration keeps blocking learning, return to **11.1** or **11.2** and use the 60-minute token validity values while keeping the 5-minute challenge session in mind.

Alternate temporary-password challenge flow:

> TODO: Updated screenshot.
![Respond to new password challenge](../../../../assets/images/014-new-password-challenge.png)


---

# API Gateway Authorization

## 13. Add The HTTP API JWT Authorizer

Create the HTTP API JWT authorizer:

Console navigation: open the HTTP API -> **Authorization** -> **Manage authorizers** -> **Create**. Use a JWT authorizer with issuer `COGNITO_ISSUER`, audience `CLIENT_ID`, and identity source `$request.header.Authorization`. Attach it to `GET /jedi` and `GET /sith`.

> [!IMPORTANT]
> Keep these values handy for validation and troubleshooting:

| Parameter | Console Location | Value |
| --- | --- | --- |
| Authorizer name | HTTP API authorizer details | `chewbacca-auth-http-cognito-jwt` |
| Authorizer ID | HTTP API authorizer details | `<COGNITO_AUTHORIZER_ID>` |
| Issuer | Cognito user pool issuer URL | `<COGNITO_ISSUER>` |
| Audience | Cognito app client ID | `<CLIENT_ID>` |
| Identity source | Authorizer identity source | `$request.header.Authorization` |

Equivalent CLI reference:

```bash
export COGNITO_AUTHORIZER_ID=$(aws apigatewayv2 create-authorizer \
  --api-id "$API_ID" \
  --name "$AUTHORIZER_NAME" \
  --authorizer-type JWT \
  --identity-source '$request.header.Authorization' \
  --jwt-configuration "{\"Audience\":[\"${CLIENT_ID}\"],\"Issuer\":\"${COGNITO_ISSUER}\"}" \
  --query 'AuthorizerId' \
  --output text \
  --region "$AWS_REGION")
```

Export route IDs:

```bash
export JEDI_ROUTE_ID=$(aws apigatewayv2 get-routes \
  --api-id "$API_ID" \
  --query "Items[?RouteKey=='GET /jedi'].RouteId | [0]" \
  --output text \
  --region "$AWS_REGION")

export SITH_ROUTE_ID=$(aws apigatewayv2 get-routes \
  --api-id "$API_ID" \
  --query "Items[?RouteKey=='GET /sith'].RouteId | [0]" \
  --output text \
  --region "$AWS_REGION")
```

Attach the authorizer to both routes:

```bash
aws apigatewayv2 update-route \
  --api-id "$API_ID" \
  --route-id "$JEDI_ROUTE_ID" \
  --authorization-type JWT \
  --authorizer-id "$COGNITO_AUTHORIZER_ID" \
  --region "$AWS_REGION"

aws apigatewayv2 update-route \
  --api-id "$API_ID" \
  --route-id "$SITH_ROUTE_ID" \
  --authorization-type JWT \
  --authorizer-id "$COGNITO_AUTHORIZER_ID" \
  --region "$AWS_REGION"
```

Validate the authorizer screenshot:

> TODO: Updated screenshot.
![Validate authorizer](../../../../assets/images/006-validate-authorizer.png)

Validation:

```bash
aws apigatewayv2 get-authorizer \
  --api-id "$API_ID" \
  --authorizer-id "$COGNITO_AUTHORIZER_ID" \
  --region "$AWS_REGION"
```

## 14. Test Authorizer Enforcement Without A Token

Test the protected routes before generating a valid token. These requests intentionally omit the `Authorization` header. API Gateway should reject them at the JWT authorizer layer before Lambda runs.

```bash
curl -i "${API_ENDPOINT}/prod/jedi?name=Chewbacca"
```

```bash
curl -i "${API_ENDPOINT}/prod/sith?name=Chewbacca"
```

Expected:

```text
HTTP/2 401
content-type: application/json
...

{"message":"Unauthorized"}
```

Unauthorized response confirmation:

> TODO: Updated screenshot.
![Authorizer enforcement without token](../../../../assets/images/109-authorizer-no-token-test.png)

Validation:

- Missing token returns `401` on both protected routes.
- Lambda logs do not appear for the denied request.
- If the request still returns `200`, the authorizer is not attached to the route or the latest API configuration is not active.


---

# Authentication And Route Testing

## 15. MFA Enrollment And Manual Authentication Flow

This section uses the secret-bearing CLI app client and teaches `SECRET_HASH`.

Export aliases used by the auth commands:

```bash
export USERNAME="$TEST_USERNAME"
export USER_PASSWORD="$TEST_PASSWORD"
```

Generate `SECRET_HASH`:

```bash
cd "$REPO_ROOT"

export SECRET_HASH=$(python3 shared/scripts/secret_hash.py \
  "$USERNAME" \
  "$CLIENT_ID" \
  "$CLIENT_SECRET")

echo "${SECRET_HASH:0:20}"
```

Secret hash generation:

> TODO: Updated screenshot.
![Generate secret hash manually](../../../../assets/images/045-generate-secret-hash.png)

Secret hash export confirmation:

> TODO: Updated screenshot.
![Export secret hash](../../../../assets/images/079-export-secret-hash.png)

### 15.1 Enroll TOTP With A Temporary Access Token

Use `USER_PASSWORD_AUTH` to obtain an access token for MFA setup. This access token is only used for enrollment.

```bash
aws cognito-idp initiate-auth \
  --client-id "$CLIENT_ID" \
  --auth-flow USER_PASSWORD_AUTH \
  --auth-parameters USERNAME="$USERNAME",PASSWORD="$USER_PASSWORD",SECRET_HASH="$SECRET_HASH" \
  --region "$AWS_REGION" | jq
```

Initial TOTP setup attempt:

> TODO: Updated screenshot.
![Initial TOTP MFA setup attempt](../../../../assets/images/055-initial-totp-mfa-attempt.png)

Export the temporary access token:

```bash
export TEMP_ACCESS_TOKEN=$(aws cognito-idp initiate-auth \
  --client-id "$CLIENT_ID" \
  --auth-flow USER_PASSWORD_AUTH \
  --auth-parameters USERNAME="$USERNAME",PASSWORD="$USER_PASSWORD",SECRET_HASH="$SECRET_HASH" \
  --region "$AWS_REGION" \
  --query 'AuthenticationResult.AccessToken' \
  --output text)
```

Associate a software token:

```bash
aws cognito-idp associate-software-token \
  --access-token "$TEMP_ACCESS_TOKEN" \
  --region "$AWS_REGION" | jq
```

Expected:

```json
{
  "SecretCode": "ABCDEFGHIJKLMNOP"
}
```

Associate software token:

> TODO: Updated screenshot.
![Associate software token](../../../../assets/images/018-associate-software-token.png)

Copy `SecretCode` into your authenticator app as a manual secret.

Verify the software token with a valid TOTP code from your authenticator app:

```bash
export TOTP_CODE="<FRESH_6_DIGIT_CODE>"

aws cognito-idp verify-software-token \
  --access-token "$TEMP_ACCESS_TOKEN" \
  --user-code "$TOTP_CODE" \
  --friendly-device-name "Chewbacca CLI HTTPS" \
  --region "$AWS_REGION" | jq
```

Expected:

```json
{
  "Status": "SUCCESS"
}
```

Verify software token:

> TODO: Updated screenshot.
![Verify software token](../../../../assets/images/104-verify-software-token.png)

Set software token MFA as preferred:

```bash
aws cognito-idp set-user-mfa-preference \
  --access-token "$TEMP_ACCESS_TOKEN" \
  --software-token-mfa-settings Enabled=true,PreferredMfa=true \
  --region "$AWS_REGION"
```

> [!NOTE]
> If the user already enrolled MFA through managed login, you can skip the enrollment commands and continue with `USER_AUTH`.

> [!NOTE]
> The two software-token screenshots above show the challenge-session enrollment variant. The primary command flow in this lab uses `TEMP_ACCESS_TOKEN`; both approaches are valid Cognito enrollment patterns when the session or access token belongs to the same active authentication flow.

### 15.2 Alternate Option: Enroll TOTP Through Managed Login

This alternate flow uses the hosted Cognito login page to enroll the same software-token MFA factor. It is useful for comparing the user-facing managed login experience with the CLI enrollment flow above. Both flows result in a user who can answer the later `SOFTWARE_TOKEN_MFA` challenge.

1. Open **View login page** from the CLI app client.

> TODO: Updated screenshot.
![View CLI app client login page](../../../../assets/images/071-view-app-client-login-page.png)

2. Sign in with username `chewbacca` and the temporary password.

> TODO: Updated screenshot.
![CLI app sign-in](../../../../assets/images/011-app-client-sign-in.png)

> TODO: Updated screenshot.
![CLI app sign-in screen](../../../../assets/images/088-app-client-sign-in-screen.png)

3. Change the temporary password to the permanent password exported earlier.

> TODO: Updated screenshot.
![CLI app change password](../../../../assets/images/047-app-client-change-password.png)

If the challenge session expires while you are learning the flow, restart the hosted login sequence and continue with a newly generated authenticator code.

> TODO: Updated screenshot.
![Session expired warning](../../../../assets/images/100-session-expired-warning.png)

4. Continue to authenticator app setup.

> TODO: Updated screenshot.
![Set up authenticator app](../../../../assets/images/024-set-up-authenticator-app.png)

5. Scan the QR code or click **Show secret key** and add the key manually to your authenticator app.

> TODO: Updated screenshot.
![Desktop authenticator setup](../../../../assets/images/105-authenticator-secret-setup.png)

6. Use a valid TOTP code from your authenticator app.

> TODO: Updated screenshot.
![Desktop authenticator code generated](../../../../assets/images/092-authenticator-code-generated.png)

7. Complete sign-in.

> TODO: Updated screenshot.
![Successful sign-in](../../../../assets/images/032-successful-sign-in.png)

After this flow, continue with `USER_AUTH`. You do not need to repeat the CLI software-token enrollment commands unless you want to practice both methods.

### 15.3 Start `USER_AUTH`

The client identifies the user. Cognito returns available challenges.

```bash
export AUTH_RESPONSE=$(aws cognito-idp initiate-auth \
  --client-id "$CLIENT_ID" \
  --auth-flow USER_AUTH \
  --auth-parameters USERNAME="$USERNAME",SECRET_HASH="$SECRET_HASH" \
  --region "$AWS_REGION")

echo "$AUTH_RESPONSE" | jq
```

Expected:

```json
{
  "ChallengeName": "SELECT_CHALLENGE",
  "Session": "AYABe...<SELECT_CHALLENGE_SESSION>",
  "AvailableChallenges": ["PASSWORD", "PASSWORD_SRP"]
}
```

Export the session:

```bash
export SESSION=$(echo "$AUTH_RESPONSE" | jq -r '.Session')
echo "${SESSION:0:20}"
```

`USER_AUTH` returns `SELECT_CHALLENGE`:

> TODO: Updated screenshot.
![Start USER_AUTH and receive SELECT_CHALLENGE](../../../../assets/images/096-user-auth-select-challenge.png)

### 15.4 Answer `SELECT_CHALLENGE` With `PASSWORD`

```bash
export PASSWORD_CHALLENGE_RESPONSE=$(aws cognito-idp respond-to-auth-challenge \
  --client-id "$CLIENT_ID" \
  --challenge-name SELECT_CHALLENGE \
  --challenge-responses USERNAME="$USERNAME",ANSWER="PASSWORD",PASSWORD="$USER_PASSWORD",SECRET_HASH="$SECRET_HASH" \
  --session "$SESSION" \
  --region "$AWS_REGION")

echo "$PASSWORD_CHALLENGE_RESPONSE" | jq
```

Expected:

```json
{
  "ChallengeName": "SOFTWARE_TOKEN_MFA",
  "Session": "AYABe...<SOFTWARE_TOKEN_MFA_SESSION>"
}
```

Update the session:

```bash
export SESSION=$(echo "$PASSWORD_CHALLENGE_RESPONSE" | jq -r '.Session')
```

> [!WARNING]
> Do not reuse the `SELECT_CHALLENGE` session for MFA. The password step returns a new session.

`SELECT_CHALLENGE` answered with `PASSWORD`:

> TODO: Updated screenshot.
![Answer SELECT_CHALLENGE with PASSWORD](../../../../assets/images/075-select-challenge-password.png)

### 15.5 Respond To `SOFTWARE_TOKEN_MFA`

Use a valid TOTP code from your authenticator app:

```bash
export TOTP_CODE="<FRESH_6_DIGIT_CODE>"

export MFA_RESPONSE=$(aws cognito-idp respond-to-auth-challenge \
  --client-id "$CLIENT_ID" \
  --challenge-name SOFTWARE_TOKEN_MFA \
  --challenge-responses USERNAME="$USERNAME",SOFTWARE_TOKEN_MFA_CODE="$TOTP_CODE",SECRET_HASH="$SECRET_HASH" \
  --session "$SESSION" \
  --region "$AWS_REGION")

echo "$MFA_RESPONSE" | jq
```

MFA challenge response:

> TODO: Updated screenshot.
![Respond to SOFTWARE_TOKEN_MFA](../../../../assets/images/080-software-token-mfa-response.png)

Export tokens:

```bash
export ACCESS_TOKEN=$(echo "$MFA_RESPONSE" | jq -r '.AuthenticationResult.AccessToken')
export ID_TOKEN=$(echo "$MFA_RESPONSE" | jq -r '.AuthenticationResult.IdToken')
export REFRESH_TOKEN=$(echo "$MFA_RESPONSE" | jq -r '.AuthenticationResult.RefreshToken')

echo "${ACCESS_TOKEN:0:24}"
echo "${ID_TOKEN:0:24}"
echo "${REFRESH_TOKEN:0:24}"
```

Returned token export:

> TODO: Updated screenshot.
![Export returned tokens](../../../../assets/images/098-export-returned-tokens.png)

Authentication result:

> TODO: Updated screenshot.
![MFA response with AuthenticationResult](../../../../assets/images/021-mfa-authentication-result.png)

> [!IMPORTANT]
> Use `$ACCESS_TOKEN` for the protected HTTP API route tests. The ID token is still useful for inspecting identity claims, but the access token is the clearest token choice for these route checks.

## 16. Token Helper Script Authentication With The No-Secret Client

This section uses the default no-secret app client named `chewbacca-auth-http-users`.

Export token helper script values:

```bash
export COGNITO_USERNAME="$TEST_USERNAME"
export COGNITO_PASSWORD="$TEST_PASSWORD"
export API_BASE="${API_ENDPOINT}/prod"

echo "$COGNITO_PUBLIC_CLIENT_ID"
echo "$COGNITO_USERNAME"
echo "$API_BASE"
```

If you did not already export the no-secret client ID:

```bash
export COGNITO_PUBLIC_CLIENT_ID=$(aws cognito-idp list-user-pool-clients \
  --user-pool-id "$USER_POOL_ID" \
  --query "UserPoolClients[?ClientName=='${DEFAULT_APP_CLIENT_NAME}'].ClientId | [0]" \
  --output text \
  --region "$AWS_REGION")
```

Public app client lookup for token helper scripts:

> TODO: Updated screenshot.
![Create public helper client](../../../../assets/images/042-create-public-helper-client.png)

Install dependencies for token helper scripts:

```bash
cd "$REPO_ROOT"
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Token helper script dependency install:

> TODO: Updated screenshot.
![Install helper script dependencies](../../../../assets/images/064-install-helper-dependencies.png)

Run the `easier_get_token.py` script:

```bash
python shared/scripts/easier_get_token.py
```

`easier_get_token.py` run output:

> TODO: Updated screenshot.
![Export helper script values and run easier_get_token](../../../../assets/images/093-run-easier-get-token.png)

`easier_get_token.py` token response:

> TODO: Updated screenshot.
![Easier token helper output](../../../../assets/images/103-easier-token-helper-output.png)

`easier_get_token.py` token output:

> TODO: Updated screenshot.
![Easier token helper token output](../../../../assets/images/008-easier-token-output.png)

Run the `flavor_get_token.py` script:

```bash
python shared/scripts/flavor_get_token.py
```

`flavor_get_token.py` script output:

> TODO: Updated screenshot.
![Run flavor_get_token](../../../../assets/images/033-run-flavor-get-token.png)

The `flavor_get_token.py` script should decode token claims and print curl examples for:

```text
${API_BASE}/jedi
${API_BASE}/sith
```

Curl examples from `flavor_get_token.py`:

> TODO: Updated screenshot.
![Helper-generated curl examples](../../../../assets/images/003-helper-curl-examples.png)

Access token claims:

> TODO: Updated screenshot.
![Access token claims](../../../../assets/images/050-access-token-claims.png)

Token helper script API test with access token:

> TODO: Updated screenshot.
![Helper API test with access token](../../../../assets/images/012-helper-access-token-api-test.png)

> [!NOTE]
> These token helper scripts are convenience tools after the learning pass. If the selected app client has a secret, the script flow will fail because these scripts do not send `SECRET_HASH`.

## 17. Test Protected HTTP API Routes With Access Tokens

| Token | What it represents | Use in this lab |
| --- | --- | --- |
| Access token | Permission to call APIs | Use with API Gateway JWT authorizer |
| ID token | User identity/profile claims | Useful for inspecting user identity |
| Refresh token | Used to request new tokens | Keep private. Do not send to API Gateway |

For API testing, use:

```bash
Authorization: Bearer $ACCESS_TOKEN
```

## 18. Direct Flow Shortcut

After MFA is enabled, `USER_PASSWORD_AUTH` skips `SELECT_CHALLENGE` and goes directly to password validation, then MFA.

```bash
export DIRECT_AUTH_RESPONSE=$(aws cognito-idp initiate-auth \
  --client-id "$CLIENT_ID" \
  --auth-flow USER_PASSWORD_AUTH \
  --auth-parameters USERNAME="$USERNAME",PASSWORD="$USER_PASSWORD",SECRET_HASH="$SECRET_HASH" \
  --region "$AWS_REGION")

echo "$DIRECT_AUTH_RESPONSE" | jq
```

Expected:

```json
{
  "ChallengeName": "SOFTWARE_TOKEN_MFA",
  "Session": "AYABe...<SOFTWARE_TOKEN_MFA_SESSION>"
}
```

Direct flow shortcut response:

> TODO: Updated screenshot.
![Direct flow shortcut to SOFTWARE_TOKEN_MFA](../../../../assets/images/061-direct-flow-mfa-shortcut.png)

This shortcut is useful after the manual learning pass, but it does not teach the `SELECT_CHALLENGE` negotiation step.


---

# Operations

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `Unable to verify secret hash` | Wrong username, client ID, client secret, or copied hash | Regenerate `SECRET_HASH` using the exact username, client ID, and client secret |
| `InvalidParameterException` for `USER_AUTH` | App client does not allow `ALLOW_USER_AUTH` | Edit the app client and enable choice-based sign-in |
| `Invalid session` | Session reused from the wrong flow, user, app client, or expired challenge chain | Restart from `USER_AUTH` and use each new session in order |
| `CodeMismatchException` | Expired or incorrect TOTP code | Wait for a newly generated code and retry |
| MFA not challenged after password | User has not enrolled TOTP or MFA preference is not set | Complete MFA enrollment again |
| `{"message":"Unauthorized"}` with token | Wrong token type, expired token, bad header, issuer/audience mismatch, or stale route configuration | Use a newly generated `$ACCESS_TOKEN`, confirm the JWT authorizer issuer and audience, and recheck the route authorizer attachment |
| Route still public | JWT authorizer is not attached to the route, or the route update is not active yet | Recheck the route authorizer attachment and wait for the auto-deployed `prod` stage to apply the route update |
| Lambda never logs during failed auth | Expected behavior | API Gateway rejects invalid requests before Lambda runs |

## Validation Checklist

Use this checklist before you consider the HTTPS lab complete:

- [ ] Copy `env.example` to `.env`, update planned values, and reload it before dependent commands.
- [ ] Package both shared Lambda handlers from `shared/lambda-code/`.
- [ ] Create or configure separate Lambda roles for the Python and Node functions.
- [ ] Create the Jedi Python Lambda and Sith Node Lambda.
- [ ] Invoke both Lambda functions directly and confirm HTTP `200` responses.
- [ ] Create the HTTP API, Lambda integrations, `/jedi` route, `/sith` route, and `prod` stage.
- [ ] Test both public routes before adding Cognito and confirm they return HTTP `200`.
- [ ] Create the Cognito user pool, app clients, Chewbacca user, and MFA configuration.
- [ ] Create the managed login page app client without a client secret for browser login and token helper scripts.
- [ ] Optionally create the secret-bearing app client when you want to validate `SECRET_HASH` flows.
- [ ] Generate a valid `SECRET_HASH` when using the secret-bearing app client.
- [ ] Run the manual `USER_AUTH` flow and observe the `SELECT_CHALLENGE` response.
- [ ] Copy each Cognito `Session` value into the next matching challenge response.
- [ ] Complete the `PASSWORD` challenge and the `SOFTWARE_TOKEN_MFA` challenge with a valid TOTP code.
- [ ] Export the access token, ID token, and refresh token after MFA succeeds.
- [ ] Create the HTTP API JWT authorizer with the Cognito issuer and public app client audience.
- [ ] Attach the JWT authorizer to both protected routes.
- [ ] Confirm both protected routes return HTTP `401` without an `Authorization` header.
- [ ] Confirm both protected routes return HTTP `200` with a valid access token.
- [ ] Run `easier_get_token.py` and `flavor_get_token.py` after the manual pass.
- [ ] Confirm CloudWatch logs appear only after API Gateway authorization succeeds.
- [ ] Run the lab teardown from `lab-docs/TEARDOWN_HTTPS.md` when you are ready to remove the lab resources.

## Key Concepts

- Cognito owns user authentication, challenge negotiation, MFA validation, and JWT issuance.
- `SECRET_HASH` proves knowledge of an app client secret; it does not replace the user password or MFA factor.
- `USER_AUTH` makes the challenge sequence visible: `SELECT_CHALLENGE`, `PASSWORD`, then `SOFTWARE_TOKEN_MFA`.
- Cognito `Session` values are chain-specific. Reusing a session from another flow, user, or challenge can break authentication.
- HTTP API routes are protected by a JWT authorizer that checks issuer, audience, token validity, and route authorization settings.
- HTTP API uses the access token for protected API route calls in this lab.
- HTTP API stages can auto-deploy route and authorizer changes, unlike REST API stage redeployments.
- API Gateway rejects unauthorized requests before Lambda runs, so missing Lambda logs can be proof that authorization blocked the request.
- CloudWatch is the final evidence source for whether API Gateway reached Lambda.

## Final Check

You have mastered the concepts in this lab when you can explain:

- [ ] The purpose of Amazon Cognito and its role in user authentication
- [ ] How PASSWORD and SOFTWARE_TOKEN_MFA challenges work during authentication
- [ ] The purpose of access, ID, and refresh tokens and when each is used
- [ ] How API Gateway validates JWT access tokens and authorization scopes
- [ ] How authorization determines access to the Jedi and Sith API routes
- [ ] Why unauthorized requests are blocked before reaching Lambda
- [ ] How CloudWatch logs can be used to verify request processing and troubleshoot authorization issues
- [ ] The [complete authentication and authorization flow](#authentication-and-authorization-flow) from user sign-in to Lambda execution

---

# References

## References

| Topic | References |
| --- | --- |
| Cognito user pool setup and managed login | [Cognito User Pools](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-identity-pools.html), [Managed login and hosted UI](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-hosted-ui-user-experience.html), [Managed login endpoints](https://docs.aws.amazon.com/cognito/latest/developerguide/managed-login-endpoints.html), [Managed login branding](https://docs.aws.amazon.com/cognito/latest/developerguide/managed-login-branding.html) |
| Cognito direct authentication and MFA | [Cognito authentication flows](https://docs.aws.amazon.com/cognito/latest/developerguide/authentication.html), [Cognito MFA](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-mfa.html), [InitiateAuth API](https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_InitiateAuth.html), [RespondToAuthChallenge API](https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_RespondToAuthChallenge.html), [Computing secret hash values](https://docs.aws.amazon.com/cognito/latest/developerguide/signing-up-users-in-your-app.html#cognito-user-pools-computing-secret-hash) |
| Cognito OAuth tokens and logout | [Authorization endpoint](https://docs.aws.amazon.com/cognito/latest/developerguide/authorization-endpoint.html), [Token endpoint](https://docs.aws.amazon.com/cognito/latest/developerguide/token-endpoint.html), [Logout endpoint](https://docs.aws.amazon.com/cognito/latest/developerguide/logout-endpoint.html) |
| JWT claims, access tokens, and API authorization | [JWT introduction](https://jwt.io/introduction), [HTTP API JWT authorizers](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html) |
| HTTP API routing and Lambda integration | [API Gateway HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api.html), [HTTP API routes](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop-routes.html), [HTTP API stages](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-stages.html), [HTTP API Lambda integrations](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop-integrations-lambda.html), [Invoking Lambda with API Gateway](https://docs.aws.amazon.com/lambda/latest/dg/services-apigateway.html) |
| Lambda runtime configuration and roles | [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html), [Lambda execution roles](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html), [Lambda environment variables](https://docs.aws.amazon.com/lambda/latest/dg/configuration-envvars.html) |
| CloudWatch validation evidence | [CloudWatch Logs for Lambda](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html) |

## CLI Command References

### General CLI References

| Command | Reference |
| --- | --- |
| `python3 -m venv` | [Python venv](https://docs.python.org/3/library/venv.html) |
| `python3` | [Python command line](https://docs.python.org/3/using/cmdline.html) |
| `pip` | [pip CLI](https://pip.pypa.io/en/stable/cli/) |
| `curl` | [curl man page](https://curl.se/docs/manpage.html) |
| `jq` | [jq manual](https://jqlang.github.io/jq/manual/) |
| `zip` | [Info-ZIP manual](https://infozip.sourceforge.net/Zip.html) |


### AWS CLI References

| Command | AWS CLI reference |
| --- | --- |
| `aws sts get-caller-identity` | [sts get-caller-identity](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html) |
| `aws lambda get-function` | [lambda get-function](https://docs.aws.amazon.com/cli/latest/reference/lambda/get-function.html) |
| `aws lambda invoke` | [lambda invoke](https://docs.aws.amazon.com/cli/latest/reference/lambda/invoke.html) |
| `aws apigatewayv2 create-api` | [apigatewayv2 create-api](https://docs.aws.amazon.com/cli/latest/reference/apigatewayv2/create-api.html) |
| `aws apigatewayv2 get-api` | [apigatewayv2 get-api](https://docs.aws.amazon.com/cli/latest/reference/apigatewayv2/get-api.html) |
| `aws apigatewayv2 create-integration` | [apigatewayv2 create-integration](https://docs.aws.amazon.com/cli/latest/reference/apigatewayv2/create-integration.html) |
| `aws apigatewayv2 create-route` | [apigatewayv2 create-route](https://docs.aws.amazon.com/cli/latest/reference/apigatewayv2/create-route.html) |
| `aws apigatewayv2 create-stage` | [apigatewayv2 create-stage](https://docs.aws.amazon.com/cli/latest/reference/apigatewayv2/create-stage.html) |
| `aws lambda add-permission` | [lambda add-permission](https://docs.aws.amazon.com/cli/latest/reference/lambda/add-permission.html) |
| `aws cognito-idp describe-user-pool-client` | [cognito-idp describe-user-pool-client](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/describe-user-pool-client.html) |
| `aws apigatewayv2 create-authorizer` | [apigatewayv2 create-authorizer](https://docs.aws.amazon.com/cli/latest/reference/apigatewayv2/create-authorizer.html) |
| `aws apigatewayv2 get-routes` | [apigatewayv2 get-routes](https://docs.aws.amazon.com/cli/latest/reference/apigatewayv2/get-routes.html) |
| `aws apigatewayv2 update-route` | [apigatewayv2 update-route](https://docs.aws.amazon.com/cli/latest/reference/apigatewayv2/update-route.html) |
| `aws apigatewayv2 get-authorizer` | [apigatewayv2 get-authorizer](https://docs.aws.amazon.com/cli/latest/reference/apigatewayv2/get-authorizer.html) |
| `aws cognito-idp initiate-auth` | [cognito-idp initiate-auth](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/initiate-auth.html) |
| `aws cognito-idp associate-software-token` | [cognito-idp associate-software-token](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/associate-software-token.html) |
| `aws cognito-idp verify-software-token` | [cognito-idp verify-software-token](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/verify-software-token.html) |
| `aws cognito-idp set-user-mfa-preference` | [cognito-idp set-user-mfa-preference](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/set-user-mfa-preference.html) |
| `aws cognito-idp respond-to-auth-challenge` | [cognito-idp respond-to-auth-challenge](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/respond-to-auth-challenge.html) |
| `aws cognito-idp list-user-pool-clients` | [cognito-idp list-user-pool-clients](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/list-user-pool-clients.html) |
