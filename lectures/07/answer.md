# Lecture 07 answers

## Exercise

- STEP 3 final plan line
- STEP 3 block from `# aws_lambda_function.chat will be created` through the closing brace

```text
Plan: 36 to add, 0 to change, 0 to destroy.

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
      + source_code_hash               = "wLaoooYIl62rRhr3LpcUN2ME5TSAPDCbkJJ6kz9TmP8="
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

- STEP 4 final apply line
- STEP 4 `cloudfront_distribution_id`
- STEP 5 unauthenticated API result (first curl line)
- STEP 5 Lambda logs (filtered using the command in the exercise)

```text
Apply complete! Resources: 36 added, 0 changed, 0 destroyed.

cloudfront_distribution_id = E274WD9L4CHHH1

HTTP/1.1 401 Unauthorized

Lambda logs (answer text shortened with "..."; account ID redacted):
2026-12-09T08:15:09.766000+00:00 2026/12/09/[$LATEST]3e2cc99afb8446af9da8164f5427a62e Using model: us.amazon.nova-lite-v1:0
2026-12-09T08:15:12.165000+00:00 2026/12/09/[$LATEST]3e2cc99afb8446af9da8164f5427a62e Switching to the shared Bedrock role (temporary, for lecture 7): arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock
2026-12-09T08:15:14.507000+00:00 2026/12/09/[$LATEST]3e2cc99afb8446af9da8164f5427a62e Bedrock response: {"output": {"message": {"content": [{"text": "..."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 8, "outputTokens": 298, "totalTokens": 306, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-09T08:15:14.526000+00:00 2026/12/09/[$LATEST]3e2cc99afb8446af9da8164f5427a62e REPORT RequestId: 9d4212c5-3275-4170-b3b5-9c65780e6888 Duration: 6554.78 ms Billed Duration: 6900 ms Memory Size: 128 MB Max Memory Used: 92 MB Init Duration: 344.46 ms
2026-12-09T08:18:01.004000+00:00 2026/12/09/[$LATEST]3e2cc99afb8446af9da8164f5427a62e Using model: us.amazon.nova-lite-v1:0
2026-12-09T08:18:02.731000+00:00 2026/12/09/[$LATEST]3e2cc99afb8446af9da8164f5427a62e Bedrock response: {"output": {"message": {"content": [{"text": "..."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 315, "totalTokens": 321, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-09T08:18:02.733000+00:00 2026/12/09/[$LATEST]3e2cc99afb8446af9da8164f5427a62e REPORT RequestId: ec55f3e6-8fa4-4d29-8a86-041cff813140 Duration: 1732.26 ms Billed Duration: 1733 ms Memory Size: 128 MB Max Memory Used: 92 MB
```

- Observations and questions
  - My own account's Bedrock returned `ThrottlingException` ("Too many tokens per day") in the STEP 1 test, so the Lambda switched to the shared Bedrock role (log line "Switching to the shared Bedrock role"). Both answers came from the shared role.
  - The first call took 6.5 s and the second 1.7 s. The first call includes the cold start (Init Duration 344 ms) and about 2.4 s between "Using model" and "Switching" (the failed attempt on my own account). The second call has no "Switching" line because the warm instance keeps using the shared client.
  - The unauthenticated `curl` returned 401 and no new Lambda invocation appeared in the logs after it, so API Gateway's Cognito authorizer rejected it before Lambda.
  - The invitation email arrived once, but the temporary password did not work and the RESEND email did not arrive. I set a test password with `aws cognito-idp admin-set-user-password --permanent` and signed in.



## Homework

- Progress: Basic completed; the later levels were not attempted.
- Work performed: deployed simplechat with Terraform to my assigned account (36 resources), signed in and asked two short questions, tested the unauthenticated API, read the Lambda logs, mapped the architecture roles to `terraform state list` and estimated the monthly cost.
- Basic results

  **Operation (Lambda logs, 2026-12-09 UTC)**

  | | Call 1 (cold start) | Call 2 (warm) |
  |---|---|---|
  | Time | 08:15:09 | 08:18:01 |
  | Model | us.amazon.nova-lite-v1:0 | us.amazon.nova-lite-v1:0 |
  | inputTokens / outputTokens | 8 / 298 | 6 / 315 |
  | Duration / Billed Duration | 6554.78 ms / 6900 ms | 1732.26 ms / 1733 ms |
  | Memory (size / max used) | 128 MB / 92 MB | 128 MB / 92 MB |

  **Access**
  - See the page: anyone who knows the CloudFront URL (no authentication at the CDN). The S3 bucket is private and readable only through CloudFront. The page only shows the sign-in form.
  - Call the API: `POST /chat` needs a valid Cognito token. Without it API Gateway returns 401 and Lambda does not run (tested with `curl`). `OPTIONS` (CORS preflight) needs no login but only returns headers.
  - Sign up: disabled (`allow_admin_create_user_only = true`). Only the email in `allowed_emails`, created by Terraform, can sign in.
  - Requires login: chatting (`POST /chat`).

  **Architecture (roles to `terraform state list`)**

  | Role | Resources |
  |---|---|
  | CDN | `aws_cloudfront_distribution.website`, `aws_cloudfront_origin_access_control.website` |
  | Static files (S3) | `aws_s3_bucket.website` (+ `_public_access_block`, `_cors_configuration`, `_policy`), `aws_s3_object.index_html`, `config_js` and `frontend[...]` (2 files) |
  | Sign-in (Cognito) | `aws_cognito_user_pool.chatbot`, `aws_cognito_user_pool_client.chatbot`, `aws_cognito_user.allowed[0]` |
  | API entry (API Gateway) | `aws_api_gateway_rest_api.chatbot`, `_resource.chat`, `_authorizer.cognito`, `_method.chat_post`, `_integration.chat_post`, `_deployment.chatbot`, `_stage.prod`, plus the CORS resources (`options[...]` and `gateway_response.cors[...]`) |
  | Request handling (Lambda) | `aws_lambda_function.chat`, `aws_lambda_permission.api_gateway`, `aws_iam_role.chat_lambda`, `aws_iam_role_policy_attachment.chat_lambda_basic` |
  | Answers (Bedrock) | Not a Terraform resource. The model is set by `MODEL_ID` in `aws_lambda_function.chat`, and the call is allowed by `aws_iam_role_policy.chat_lambda_bedrock` |
  | Logs | `aws_cloudwatch_log_group.chat_lambda` |

  **Monthly estimate (before free tier)**

  Assumption: 100 users x 10 questions x 20 days = 20,000 calls per month. Rates from the AWS pricing pages: Nova Lite $0.06 / $0.24 per 1M input / output tokens; Lambda $0.20 per 1M requests + $0.0000166667 per GB-second (128 MB, 1.733 s); API Gateway $3.50 per 1M requests; CloudWatch Logs $0.50 per GB (assumed 3 KB per call in A and 8 KB in B).

  | Item | A: one question per call (measured average: 7 input / 306.5 output tokens) | B: 10-question conversation with history (about 1,418 input / 306.5 output tokens) |
  |---|---|---|
  | Bedrock (Nova Lite) | $1.48 | $3.17 |
  | Lambda | $0.08 | $0.08 |
  | API Gateway | $0.07 | $0.07 |
  | CloudWatch Logs | $0.03 | $0.08 |
  | **Total** | **about $1.66 / month** | **about $3.40 / month** |

  In B each question carries the earlier questions and answers as history. CloudFront, S3, Cognito and the state bucket are not included.
- Where you used AI and what you verified yourself: I used Claude to explain the steps and to help write this answer (the access explanation, the role mapping and the cost calculation). I ran every command myself and checked the plan, the apply, the 401, the Lambda logs and `terraform state list` from my own terminal output.




## Cleanup

- Cleanup status: done on 2026-12-10
- Final terraform destroy line: Destroy complete! Resources: 36 destroyed.
- Final state bucket deletion line: Deleted bucket simplechat-tfstate-<ACCOUNT_ID>-us-east-1.
