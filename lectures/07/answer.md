# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

$ terraform show -no-color day7.tfplan | sed -E 's/[0-9]{12}/<ACCOUNT_ID>/g; s/[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+/<EMAIL>/g'

Terraform used the selected providers to generate the following execution
plan. Resource actions are indicated with the following symbols:
  + create
 <= read (data resources)

Terraform will perform the following actions:

  # data.aws_iam_policy_document.website_bucket will be read during apply
  # (config refers to values not yet known)
 <= data "aws_iam_policy_document" "website_bucket" {
      + id            = (known after apply)
      + json          = (known after apply)
      + minified_json = (known after apply)

      + statement {
          + actions   = [
              + "s3:GetObject",
            ]
          + resources = [
              + (known after apply),
            ]
          + sid       = "AllowCloudFrontServicePrincipalReadOnly"

          + condition {
              + test     = "StringEquals"
              + values   = [
                  + (known after apply),
                ]
              + variable = "AWS:SourceArn"
            }

          + principals {
              + identifiers = [
                  + "cloudfront.amazonaws.com",
                ]
              + type        = "Service"
            }
        }
    }

  # aws_api_gateway_authorizer.cognito will be created
  + resource "aws_api_gateway_authorizer" "cognito" {
      + arn                              = (known after apply)
      + authorizer_result_ttl_in_seconds = 300
      + id                               = (known after apply)
      + identity_source                  = "method.request.header.Authorization"
      + name                             = "simplechat-cognito-authorizer"
      + provider_arns                    = (known after apply)
      + region                           = "us-east-1"
      + rest_api_id                      = (known after apply)
      + type                             = "COGNITO_USER_POOLS"
    }

  # aws_api_gateway_deployment.chatbot will be created
  + resource "aws_api_gateway_deployment" "chatbot" {
      + created_date = (known after apply)
      + id           = (known after apply)
      + region       = "us-east-1"
      + rest_api_id  = (known after apply)
      + triggers     = (known after apply)
    }

  # aws_api_gateway_gateway_response.cors["DEFAULT_4XX"] will be created
  + resource "aws_api_gateway_gateway_response" "cors" {
      + id                  = (known after apply)
      + region              = "us-east-1"
      + response_parameters = {
          + "gatewayresponse.header.Access-Control-Allow-Headers" = "'Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token'"
          + "gatewayresponse.header.Access-Control-Allow-Origin"  = "'*'"
        }
      + response_templates  = {
          + "application/json" = "{\"message\":$context.error.messageString}"
        }
      + response_type       = "DEFAULT_4XX"
      + rest_api_id         = (known after apply)
    }

  # aws_api_gateway_gateway_response.cors["DEFAULT_5XX"] will be created
  + resource "aws_api_gateway_gateway_response" "cors" {
      + id                  = (known after apply)
      + region              = "us-east-1"
      + response_parameters = {
          + "gatewayresponse.header.Access-Control-Allow-Headers" = "'Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token'"
          + "gatewayresponse.header.Access-Control-Allow-Origin"  = "'*'"
        }
      + response_templates  = {
          + "application/json" = "{\"message\":$context.error.messageString}"
        }
      + response_type       = "DEFAULT_5XX"
      + rest_api_id         = (known after apply)
    }

  # aws_api_gateway_integration.chat_post will be created
  + resource "aws_api_gateway_integration" "chat_post" {
      + cache_namespace         = (known after apply)
      + connection_type         = "INTERNET"
      + http_method             = "POST"
      + id                      = (known after apply)
      + integration_http_method = "POST"
      + passthrough_behavior    = (known after apply)
      + region                  = "us-east-1"
      + resource_id             = (known after apply)
      + response_transfer_mode  = (known after apply)
      + rest_api_id             = (known after apply)
      + timeout_milliseconds    = 29000
      + type                    = "AWS_PROXY"
      + uri                     = (known after apply)
    }

  # aws_api_gateway_integration.options["chat"] will be created
  + resource "aws_api_gateway_integration" "options" {
      + cache_namespace        = (known after apply)
      + connection_type        = "INTERNET"
      + http_method            = "OPTIONS"
      + id                     = (known after apply)
      + passthrough_behavior   = (known after apply)
      + region                 = "us-east-1"
      + request_templates      = {
          + "application/json" = "{ statusCode: 200 }"
        }
      + resource_id            = (known after apply)
      + response_transfer_mode = (known after apply)
      + rest_api_id            = (known after apply)
      + timeout_milliseconds   = 29000
      + type                   = "MOCK"
    }

  # aws_api_gateway_integration.options["root"] will be created
  + resource "aws_api_gateway_integration" "options" {
      + cache_namespace        = (known after apply)
      + connection_type        = "INTERNET"
      + http_method            = "OPTIONS"
      + id                     = (known after apply)
      + passthrough_behavior   = (known after apply)
      + region                 = "us-east-1"
      + request_templates      = {
          + "application/json" = "{ statusCode: 200 }"
        }
      + resource_id            = (known after apply)
      + response_transfer_mode = (known after apply)
      + rest_api_id            = (known after apply)
      + timeout_milliseconds   = 29000
      + type                   = "MOCK"
    }

  # aws_api_gateway_integration_response.options["chat"] will be created
  + resource "aws_api_gateway_integration_response" "options" {
      + http_method         = "OPTIONS"
      + id                  = (known after apply)
      + region              = "us-east-1"
      + resource_id         = (known after apply)
      + response_parameters = {
          + "method.response.header.Access-Control-Allow-Credentials" = "'true'"
          + "method.response.header.Access-Control-Allow-Headers"     = "'Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token'"
          + "method.response.header.Access-Control-Allow-Methods"     = "'OPTIONS,GET,PUT,POST,DELETE,PATCH,HEAD'"
          + "method.response.header.Access-Control-Allow-Origin"      = "'*'"
        }
      + rest_api_id         = (known after apply)
      + status_code         = "204"
    }

  # aws_api_gateway_integration_response.options["root"] will be created
  + resource "aws_api_gateway_integration_response" "options" {
      + http_method         = "OPTIONS"
      + id                  = (known after apply)
      + region              = "us-east-1"
      + resource_id         = (known after apply)
      + response_parameters = {
          + "method.response.header.Access-Control-Allow-Credentials" = "'true'"
          + "method.response.header.Access-Control-Allow-Headers"     = "'Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token'"
          + "method.response.header.Access-Control-Allow-Methods"     = "'OPTIONS,GET,PUT,POST,DELETE,PATCH,HEAD'"
          + "method.response.header.Access-Control-Allow-Origin"      = "'*'"
        }
      + rest_api_id         = (known after apply)
      + status_code         = "204"
    }

  # aws_api_gateway_method.chat_post will be created
  + resource "aws_api_gateway_method" "chat_post" {
      + api_key_required = false
      + authorization    = "COGNITO_USER_POOLS"
      + authorizer_id    = (known after apply)
      + http_method      = "POST"
      + id               = (known after apply)
      + region           = "us-east-1"
      + resource_id      = (known after apply)
      + rest_api_id      = (known after apply)
    }

  # aws_api_gateway_method.options["chat"] will be created
  + resource "aws_api_gateway_method" "options" {
      + api_key_required = false
      + authorization    = "NONE"
      + http_method      = "OPTIONS"
      + id               = (known after apply)
      + region           = "us-east-1"
      + resource_id      = (known after apply)
      + rest_api_id      = (known after apply)
    }

  # aws_api_gateway_method.options["root"] will be created
  + resource "aws_api_gateway_method" "options" {
      + api_key_required = false
      + authorization    = "NONE"
      + http_method      = "OPTIONS"
      + id               = (known after apply)
      + region           = "us-east-1"
      + resource_id      = (known after apply)
      + rest_api_id      = (known after apply)
    }

  # aws_api_gateway_method_response.options["chat"] will be created
  + resource "aws_api_gateway_method_response" "options" {
      + http_method         = "OPTIONS"
      + id                  = (known after apply)
      + region              = "us-east-1"
      + resource_id         = (known after apply)
      + response_parameters = {
          + "method.response.header.Access-Control-Allow-Credentials" = true
          + "method.response.header.Access-Control-Allow-Headers"     = true
          + "method.response.header.Access-Control-Allow-Methods"     = true
          + "method.response.header.Access-Control-Allow-Origin"      = true
        }
      + rest_api_id         = (known after apply)
      + status_code         = "204"
    }

  # aws_api_gateway_method_response.options["root"] will be created
  + resource "aws_api_gateway_method_response" "options" {
      + http_method         = "OPTIONS"
      + id                  = (known after apply)
      + region              = "us-east-1"
      + resource_id         = (known after apply)
      + response_parameters = {
          + "method.response.header.Access-Control-Allow-Credentials" = true
          + "method.response.header.Access-Control-Allow-Headers"     = true
          + "method.response.header.Access-Control-Allow-Methods"     = true
          + "method.response.header.Access-Control-Allow-Origin"      = true
        }
      + rest_api_id         = (known after apply)
      + status_code         = "204"
    }

  # aws_api_gateway_resource.chat will be created
  + resource "aws_api_gateway_resource" "chat" {
      + id          = (known after apply)
      + parent_id   = (known after apply)
      + path        = (known after apply)
      + path_part   = "chat"
      + region      = "us-east-1"
      + rest_api_id = (known after apply)
    }

  # aws_api_gateway_rest_api.chatbot will be created
  + resource "aws_api_gateway_rest_api" "chatbot" {
      + api_key_source               = (known after apply)
      + arn                          = (known after apply)
      + binary_media_types           = (known after apply)
      + created_date                 = (known after apply)
      + description                  = "API for Bedrock Converse chatbot"
      + disable_execute_api_endpoint = (known after apply)
      + execution_arn                = (known after apply)
      + id                           = (known after apply)
      + minimum_compression_size     = (known after apply)
      + name                         = "simplechat-api"
      + policy                       = (known after apply)
      + region                       = "us-east-1"
      + root_resource_id             = (known after apply)
      + security_policy              = (known after apply)
      + tags_all                     = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }

      + endpoint_configuration (known after apply)
    }

  # aws_api_gateway_stage.prod will be created
  + resource "aws_api_gateway_stage" "prod" {
      + arn           = (known after apply)
      + deployment_id = (known after apply)
      + execution_arn = (known after apply)
      + id            = (known after apply)
      + invoke_url    = (known after apply)
      + region        = "us-east-1"
      + rest_api_id   = (known after apply)
      + stage_name    = "prod"
      + tags_all      = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + web_acl_arn   = (known after apply)
    }

  # aws_cloudfront_distribution.website will be created
  + resource "aws_cloudfront_distribution" "website" {
      + arn                             = (known after apply)
      + caller_reference                = (known after apply)
      + comment                         = "simplechat frontend"
      + continuous_deployment_policy_id = (known after apply)
      + default_root_object             = "index.html"
      + domain_name                     = (known after apply)
      + enabled                         = true
      + etag                            = (known after apply)
      + hosted_zone_id                  = (known after apply)
      + http_version                    = "http2"
      + id                              = (known after apply)
      + in_progress_validation_batches  = (known after apply)
      + is_ipv6_enabled                 = true
      + last_modified_time              = (known after apply)
      + logging_v1_enabled              = (known after apply)
      + price_class                     = "PriceClass_All"
      + retain_on_delete                = false
      + staging                         = false
      + status                          = (known after apply)
      + tags_all                        = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + trusted_key_groups              = (known after apply)
      + trusted_signers                 = (known after apply)
      + wait_for_deployment             = true

      + custom_error_response {
          + error_code         = 403
          + response_code      = 200
          + response_page_path = "/index.html"
        }
      + custom_error_response {
          + error_code         = 404
          + response_code      = 200
          + response_page_path = "/index.html"
        }

      + default_cache_behavior {
          + allowed_methods            = [
              + "GET",
              + "HEAD",
              + "OPTIONS",
            ]
          + cache_policy_id            = "658327ea-f89d-4fab-a63d-7e88639e58f6"
          + cached_methods             = [
              + "GET",
              + "HEAD",
              + "OPTIONS",
            ]
          + compress                   = true
          + default_ttl                = (known after apply)
          + max_ttl                    = (known after apply)
          + min_ttl                    = 0
          + response_headers_policy_id = "67f7725c-6f97-4210-82d7-5512b31e9d03"
          + target_origin_id           = "s3-website"
          + trusted_key_groups         = (known after apply)
          + trusted_signers            = (known after apply)
          + viewer_protocol_policy     = "redirect-to-https"

          + grpc_config (known after apply)
        }

      + origin {
          + connection_attempts         = 3
          + connection_timeout          = 10
          + domain_name                 = (known after apply)
          + origin_access_control_id    = (known after apply)
          + origin_id                   = "s3-website"
          + response_completion_timeout = (known after apply)
            # (1 unchanged attribute hidden)
        }

      + restrictions {
          + geo_restriction {
              + locations        = (known after apply)
              + restriction_type = "none"
            }
        }

      + viewer_certificate {
          + cloudfront_default_certificate = true
          + minimum_protocol_version       = "TLSv1"
        }
    }

  # aws_cloudfront_origin_access_control.website will be created
  + resource "aws_cloudfront_origin_access_control" "website" {
      + arn                               = (known after apply)
      + description                       = "OAC for simplechat website bucket"
      + etag                              = (known after apply)
      + id                                = (known after apply)
      + name                              = "simplechat-oac-<ACCOUNT_ID>"
      + origin_access_control_origin_type = "s3"
      + signing_behavior                  = "always"
      + signing_protocol                  = "sigv4"
    }

  # aws_cloudwatch_log_group.chat_lambda will be created
  + resource "aws_cloudwatch_log_group" "chat_lambda" {
      + arn                         = (known after apply)
      + deletion_protection_enabled = (known after apply)
      + id                          = (known after apply)
      + log_group_class             = (known after apply)
      + name                        = "/aws/lambda/simplechat-chat"
      + name_prefix                 = (known after apply)
      + region                      = "us-east-1"
      + retention_in_days           = 7
      + skip_destroy                = false
      + tags_all                    = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
    }

  # aws_cognito_user.allowed[0] will be created
  + resource "aws_cognito_user" "allowed" {
      + attributes               = {
          + "email"          = "<EMAIL>"
          + "email_verified" = "true"
        }
      + creation_date            = (known after apply)
      + desired_delivery_mediums = [
          + "EMAIL",
        ]
      + enabled                  = true
      + id                       = (known after apply)
      + last_modified_date       = (known after apply)
      + mfa_setting_list         = (known after apply)
      + preferred_mfa_setting    = (known after apply)
      + region                   = "us-east-1"
      + status                   = (known after apply)
      + sub                      = (known after apply)
      + user_pool_id             = (known after apply)
      + username                 = "<EMAIL>"
    }

  # aws_cognito_user_pool.chatbot will be created
  + resource "aws_cognito_user_pool" "chatbot" {
      + arn                        = (known after apply)
      + auto_verified_attributes   = [
          + "email",
        ]
      + creation_date              = (known after apply)
      + custom_domain              = (known after apply)
      + deletion_protection        = "INACTIVE"
      + domain                     = (known after apply)
      + email_verification_message = (known after apply)
      + email_verification_subject = (known after apply)
      + endpoint                   = (known after apply)
      + estimated_number_of_users  = (known after apply)
      + id                         = (known after apply)
      + last_modified_date         = (known after apply)
      + mfa_configuration          = "OFF"
      + name                       = "simplechat-user-pool"
      + region                     = "us-east-1"
      + sms_verification_message   = (known after apply)
      + tags_all                   = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + user_pool_tier             = (known after apply)
      + username_attributes        = [
          + "email",
        ]

      + account_recovery_setting {
          + recovery_mechanism {
              + name     = "verified_email"
              + priority = 1
            }
        }

      + admin_create_user_config {
          + allow_admin_create_user_only = true

          + invite_message_template {
              + email_message = "Your username is {username} and temporary password is {####}"
              + email_subject = "simplechat: temporary password"
              + sms_message   = "Your username is {username} and temporary password is {####}"
            }
        }

      + password_policy {
          + minimum_length                   = 8
          + require_lowercase                = true
          + require_numbers                  = true
          + require_symbols                  = false
          + require_uppercase                = true
          + temporary_password_validity_days = (known after apply)
        }

      + schema {
          + attribute_data_type = "String"
          + mutable             = true
          + name                = "email"
          + required            = true

          + string_attribute_constraints {
              + max_length = "2048"
              + min_length = "0"
            }
        }

      + sign_in_policy (known after apply)

      + sms_configuration (known after apply)

      + user_attribute_update_settings {
          + attributes_require_verification_before_update = [
              + "email",
            ]
        }

      + username_configuration (known after apply)

      + verification_message_template {
          + default_email_option  = "CONFIRM_WITH_CODE"
          + email_message         = "The verification code to your new account is {####}"
          + email_message_by_link = (known after apply)
          + email_subject         = "Verify your new account"
          + email_subject_by_link = (known after apply)
          + sms_message           = (known after apply)
        }
    }

  # aws_cognito_user_pool_client.chatbot will be created
  + resource "aws_cognito_user_pool_client" "chatbot" {
      + access_token_validity                         = (known after apply)
      + allowed_oauth_flows                           = (known after apply)
      + allowed_oauth_flows_user_pool_client          = (known after apply)
      + allowed_oauth_scopes                          = (known after apply)
      + auth_session_validity                         = (known after apply)
      + callback_urls                                 = (known after apply)
      + client_secret                                 = (sensitive value)
      + default_redirect_uri                          = (known after apply)
      + enable_propagate_additional_user_context_data = (known after apply)
      + enable_token_revocation                       = (known after apply)
      + explicit_auth_flows                           = [
          + "ALLOW_REFRESH_TOKEN_AUTH",
          + "ALLOW_USER_SRP_AUTH",
        ]
      + generate_secret                               = false
      + id                                            = (known after apply)
      + id_token_validity                             = (known after apply)
      + logout_urls                                   = (known after apply)
      + name                                          = "simplechat-client"
      + prevent_user_existence_errors                 = "ENABLED"
      + read_attributes                               = [
          + "email",
          + "email_verified",
          + "name",
          + "phone_number",
        ]
      + refresh_token_validity                        = (known after apply)
      + region                                        = "us-east-1"
      + supported_identity_providers                  = [
          + "COGNITO",
        ]
      + user_pool_id                                  = (known after apply)
      + write_attributes                              = [
          + "email",
          + "name",
          + "phone_number",
        ]
    }

  # aws_iam_role.chat_lambda will be created
  + resource "aws_iam_role" "chat_lambda" {
      + arn                   = (known after apply)
      + assume_role_policy    = jsonencode(
            {
              + Statement = [
                  + {
                      + Action    = "sts:AssumeRole"
                      + Effect    = "Allow"
                      + Principal = {
                          + Service = "lambda.amazonaws.com"
                        }
                    },
                ]
              + Version   = "2012-10-17"
            }
        )
      + create_date           = (known after apply)
      + force_detach_policies = false
      + id                    = (known after apply)
      + managed_policy_arns   = (known after apply)
      + max_session_duration  = 3600
      + name                  = "simplechat-chat-lambda-role"
      + name_prefix           = (known after apply)
      + path                  = "/"
      + tags_all              = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + unique_id             = (known after apply)

      + inline_policy (known after apply)
    }

  # aws_iam_role_policy.chat_lambda_bedrock will be created
  + resource "aws_iam_role_policy" "chat_lambda_bedrock" {
      + id          = (known after apply)
      + name        = "bedrock-invoke"
      + name_prefix = (known after apply)
      + policy      = jsonencode(
            {
              + Statement = [
                  + {
                      + Action   = [
                          + "bedrock:InvokeModelWithResponseStream",
                          + "bedrock:InvokeModel",
                        ]
                      + Effect   = "Allow"
                      + Resource = "*"
                    },
                  + {
                      + Action   = "sts:AssumeRole"
                      + Effect   = "Allow"
                      + Resource = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
                    },
                ]
              + Version   = "2012-10-17"
            }
        )
      + role        = (known after apply)
    }

  # aws_iam_role_policy_attachment.chat_lambda_basic will be created
  + resource "aws_iam_role_policy_attachment" "chat_lambda_basic" {
      + id         = (known after apply)
      + policy_arn = "arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole"
      + role       = "simplechat-chat-lambda-role"
    }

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

  # aws_lambda_permission.api_gateway will be created
  + resource "aws_lambda_permission" "api_gateway" {
      + action              = "lambda:InvokeFunction"
      + function_name       = "simplechat-chat"
      + id                  = (known after apply)
      + principal           = "apigateway.amazonaws.com"
      + region              = "us-east-1"
      + source_arn          = (known after apply)
      + statement_id        = "AllowAPIGatewayInvoke"
      + statement_id_prefix = (known after apply)
    }

  # aws_s3_bucket.website will be created
  + resource "aws_s3_bucket" "website" {
      + acceleration_status         = (known after apply)
      + acl                         = (known after apply)
      + arn                         = (known after apply)
      + bucket                      = (known after apply)
      + bucket_domain_name          = (known after apply)
      + bucket_namespace            = (known after apply)
      + bucket_prefix               = "simplechat-web-"
      + bucket_region               = (known after apply)
      + bucket_regional_domain_name = (known after apply)
      + force_destroy               = true
      + hosted_zone_id              = (known after apply)
      + id                          = (known after apply)
      + object_lock_enabled         = (known after apply)
      + policy                      = (known after apply)
      + region                      = "us-east-1"
      + request_payer               = (known after apply)
      + tags_all                    = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + website_domain              = (known after apply)
      + website_endpoint            = (known after apply)

      + cors_rule (known after apply)

      + grant (known after apply)

      + lifecycle_rule (known after apply)

      + logging (known after apply)

      + object_lock_configuration (known after apply)

      + replication_configuration (known after apply)

      + server_side_encryption_configuration (known after apply)

      + versioning (known after apply)

      + website (known after apply)
    }

  # aws_s3_bucket_cors_configuration.website will be created
  + resource "aws_s3_bucket_cors_configuration" "website" {
      + bucket = (known after apply)
      + id     = (known after apply)
      + region = "us-east-1"

      + cors_rule {
          + allowed_headers = [
              + "*",
            ]
          + allowed_methods = [
              + "GET",
              + "HEAD",
            ]
          + allowed_origins = [
              + "*",
            ]
          + expose_headers  = []
            id              = null
          + max_age_seconds = 3000
        }
    }

  # aws_s3_bucket_policy.website will be created
  + resource "aws_s3_bucket_policy" "website" {
      + bucket = (known after apply)
      + id     = (known after apply)
      + policy = (known after apply)
      + region = "us-east-1"
    }

  # aws_s3_bucket_public_access_block.website will be created
  + resource "aws_s3_bucket_public_access_block" "website" {
      + block_public_acls       = true
      + block_public_policy     = true
      + bucket                  = (known after apply)
      + id                      = (known after apply)
      + ignore_public_acls      = true
      + region                  = "us-east-1"
      + restrict_public_buckets = true
    }

  # aws_s3_object.config_js will be created
  + resource "aws_s3_object" "config_js" {
      + acl                    = (known after apply)
      + arn                    = (known after apply)
      + bucket                 = (known after apply)
      + bucket_key_enabled     = (known after apply)
      + cache_control          = "no-cache"
      + checksum_crc32         = (known after apply)
      + checksum_crc32c        = (known after apply)
      + checksum_crc64nvme     = (known after apply)
      + checksum_sha1          = (known after apply)
      + checksum_sha256        = (known after apply)
      + content                = (known after apply)
      + content_type           = "application/javascript"
      + etag                   = (known after apply)
      + force_destroy          = false
      + id                     = (known after apply)
      + key                    = "config.js"
      + kms_key_id             = (known after apply)
      + region                 = "us-east-1"
      + server_side_encryption = (known after apply)
      + storage_class          = (known after apply)
      + tags_all               = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + version_id             = (known after apply)
    }

  # aws_s3_object.frontend["assets/index-CcxwEGk7.css"] will be created
  + resource "aws_s3_object" "frontend" {
      + acl                    = (known after apply)
      + arn                    = (known after apply)
      + bucket                 = (known after apply)
      + bucket_key_enabled     = (known after apply)
      + checksum_crc32         = (known after apply)
      + checksum_crc32c        = (known after apply)
      + checksum_crc64nvme     = (known after apply)
      + checksum_sha1          = (known after apply)
      + checksum_sha256        = (known after apply)
      + content_type           = "text/css"
      + etag                   = "af67ed714e0704e97e2ef2475b40ab1b"
      + force_destroy          = false
      + id                     = (known after apply)
      + key                    = "assets/index-CcxwEGk7.css"
      + kms_key_id             = (known after apply)
      + region                 = "us-east-1"
      + server_side_encryption = (known after apply)
      + source                 = "./../frontend/build/assets/index-CcxwEGk7.css"
      + storage_class          = (known after apply)
      + tags_all               = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + version_id             = (known after apply)
    }

  # aws_s3_object.frontend["assets/index-Y9S7VBKr.js"] will be created
  + resource "aws_s3_object" "frontend" {
      + acl                    = (known after apply)
      + arn                    = (known after apply)
      + bucket                 = (known after apply)
      + bucket_key_enabled     = (known after apply)
      + checksum_crc32         = (known after apply)
      + checksum_crc32c        = (known after apply)
      + checksum_crc64nvme     = (known after apply)
      + checksum_sha1          = (known after apply)
      + checksum_sha256        = (known after apply)
      + content_type           = "application/javascript"
      + etag                   = "799bd69ef2ea4fdfcf849ec9ffedbb96"
      + force_destroy          = false
      + id                     = (known after apply)
      + key                    = "assets/index-Y9S7VBKr.js"
      + kms_key_id             = (known after apply)
      + region                 = "us-east-1"
      + server_side_encryption = (known after apply)
      + source                 = "./../frontend/build/assets/index-Y9S7VBKr.js"
      + storage_class          = (known after apply)
      + tags_all               = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + version_id             = (known after apply)
    }

  # aws_s3_object.index_html will be created
  + resource "aws_s3_object" "index_html" {
      + acl                    = (known after apply)
      + arn                    = (known after apply)
      + bucket                 = (known after apply)
      + bucket_key_enabled     = (known after apply)
      + cache_control          = "no-cache"
      + checksum_crc32         = (known after apply)
      + checksum_crc32c        = (known after apply)
      + checksum_crc64nvme     = (known after apply)
      + checksum_sha1          = (known after apply)
      + checksum_sha256        = (known after apply)
      + content                = <<-EOT
            <!DOCTYPE html>
            <html lang="ja">
              <head>
                <meta charset="utf-8" />
                <meta name="viewport" content="width=device-width, initial-scale=1" />
                <meta name="theme-color" content="#000000" />
                <meta
                  name="description"
                  content="Amazon Bedrock を使用したチャットボットアプリケーション"
                />
                <title>Bedrock チャットボット</title>
                <!-- デプロイ時に、Terraform がここに config.js（API の URL など）を読み込むタグを差し込む -->
                <script type="module" crossorigin src="/assets/index-Y9S7VBKr.js"></script>
                <link rel="stylesheet" crossorigin href="/assets/index-CcxwEGk7.css">
              <script src="/config.js"></script></head>
              <body>
                <noscript>このアプリを実行するには、JavaScriptを有効にする必要があります。</noscript>
                <div id="root"></div>
              </body>
            </html>
        EOT
      + content_type           = "text/html"
      + etag                   = (known after apply)
      + force_destroy          = false
      + id                     = (known after apply)
      + key                    = "index.html"
      + kms_key_id             = (known after apply)
      + region                 = "us-east-1"
      + server_side_encryption = (known after apply)
      + storage_class          = (known after apply)
      + tags_all               = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + version_id             = (known after apply)
    }

Plan: 36 to add, 0 to change, 0 to destroy.

Changes to Outputs:
  + api_gateway_url            = (known after apply)
  + aws_account_id             = "<ACCOUNT_ID>"
  + aws_region                 = "us-east-1"
  + chat_api_endpoint          = (known after apply)
  + chat_lambda_function_name  = "simplechat-chat"
  + cloudfront_distribution_id = (known after apply)
  + cloudfront_url             = (known after apply)
  + model_id                   = "us.amazon.nova-lite-v1:0"
  + user_pool_client_id        = (known after apply)
  + user_pool_id               = (known after apply)
  + website_bucket_name        = (known after apply)
@gkawata ➜ /workspaces/lecture-ai-engineering-2026/simplechat/terraform (lec07) $ 


- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：# aws_lambda_function.chat will be created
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

```text

```

- STEP 4 の apply の最後の行：

api_gateway_url = "https://y8x1xwp31g.execute-api.us-east-1.amazonaws.com/prod/"
aws_account_id = "525499182031"
aws_region = "us-east-1"
chat_api_endpoint = "https://y8x1xwp31g.execute-api.us-east-1.amazonaws.com/prod/chat"
chat_lambda_function_name = "simplechat-chat"
cloudfront_distribution_id = "E2WCAH09D87N0J"
cloudfront_url = "https://d1nwb0c5run8mb.cloudfront.net"
model_id = "us.amazon.nova-lite-v1:0"
user_pool_client_id = "7b2h9ehnh3oif4bcifplmnshom"
user_pool_id = "us-east-1_IFX2KGQIa"
website_bucket_name = "simplechat-web-843bd83d340d10c356453887cd"
api_gateway_url = "https://y8x1xwp31g.execute-api.us-east-1.amazonaws.com/prod/"
aws_account_id = "525499182031"
aws_region = "us-east-1"
chat_api_endpoint = "https://y8x1xwp31g.execute-api.us-east-1.amazonaws.com/prod/chat"
chat_lambda_function_name = "simplechat-chat"
cloudfront_distribution_id = "E2WCAH09D87N0J"
cloudfront_url = "https://d1nwb0c5run8mb.cloudfront.net"
model_id = "us.amazon.nova-lite-v1:0"
user_pool_client_id = "7b2h9ehnh3oif4bcifplmnshom"
user_pool_id = "us-east-1_IFX2KGQIa"
website_bucket_name = "simplechat-web-843bd83d340d10c356453887cd"
- STEP 4 の `cloudfront_distribution_id`："E2WCAH09D87N0J"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
@gkawata ➜ /workspaces/lecture-ai-engineering-2026/simplechat/terraform (lec07) $ aws logs tail "/aws/lamb             aws logs tail "/aws/lambda/$(terraform output -raw chat_lambda_function_name)" --since 10m \
  --filter-pattern '?"Using model" ?"Bedrock response" ?REPORT'
2026-12-06T13:53:12.359000+00:00 2026/12/06/[$LATEST]121be99e8cf94f868550aace0faea874 Using model: us.amazon.nova-lite-v1:0
2026-12-06T13:53:16.319000+00:00 2026/12/06/[$LATEST]121be99e8cf94f868550aace0faea874 Bedrock response: {"output": {"message": {"content": [{"text": "I can assist you with a wide range of tasks and provide information on various topics. Here are some of the things I can do:\n\n### Information and Knowledge\n1. **Answer Questions**: Provide information on a wide range of topics including science, history, technology, entertainment, health, and more.\n2. **Explain Concepts**: Clarify complex topics in fields like mathematics, physics, computer science, etc.\n3. **Fact-Checking**: Help verify facts and provide sources for information.\n4. **Language Translation**: Translate text between multiple languages.\n\n### Practical Assistance\n1. **Writing Help**: Assist with writing essays, reports, emails, and other documents.\n2. **Study Assistance**: Help with understanding and solving problems in subjects like math, science, and literature.\n3. **Coding Help**: Provide guidance on programming problems and code snippets in various languages.\n4. **Recipe Suggestions**: Offer recipe ideas and cooking tips.\n\n### Entertainment\n1. **Trivia and Fun Facts**: Share interesting facts and trivia on various topics.\n2. **Book and Movie Recommendations**: Suggest books, movies, TV shows, and music based on your interests.\n3. **Puzzles and Brain Teasers**: Provide and solve puzzles and brain teasers.\n\n### Productivity and Organization\n1. **To-Do Lists**: Help create and organize to-do lists.\n2. **Time Management Tips**: Offer advice on managing time and increasing productivity.\n3. **Event Planning**: Assist in planning events, trips, or schedules.\n\n### Technology and Computing\n1. **Tech Support**: Provide basic troubleshooting for common tech issues.\n2. **Software Recommendations**: Suggest software tools and applications for various tasks.\n3. **Basic Programming Help**: Assist with simple coding problems and concepts.\n\n### Personal Assistance\n1. **Goal Setting**: Help set and track personal goals.\n2. **Mental Well-being**: Offer tips and resources for maintaining mental health and well-being.\n\nIf you have a specific need or question, feel free to ask, and I'll do my best to assist you!"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 117, "outputTokens": 415, "totalTokens": 532, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T13:53:16.341000+00:00 2026/12/06/[$LATEST]121be99e8cf94f868550aace0faea874 REPORT RequestId: 1e236be3-b593-4fba-bb03-b5519d7eabea  Duration: 5756.99 ms    Billed Duration: 6069 ms       Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 312.01 ms
(aie2026-exercises) @gkawata ➜ /workspaces/lecture-ai-engineering-2026/simplechat/terraform (lec07) $ 

```

- 気づき・疑問：とても難しいです。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2 基礎
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

### 基礎

#### 動作
- **実行時刻:** `2026-12-06T13:53:12.359Z`（JST `2026-12-06 22:53:12`）
- **使用モデル:** `us.amazon.nova-lite-v1:0`（共有ロールへの切り替えログはなく、自分の AWS アカウントの Bedrock で直接実行された）
- **トークン数（usage）:** 入力 `117` tokens / 出力 `415` tokens（合計 `532` tokens）
- **実行時間（REPORT）:** Duration `5756.99 ms`（コールドスタートの Init Duration: `312.01 ms`、Billed Duration: `6069 ms`）、Max Memory Used `90 MB` / `128 MB`

#### 公開範囲
- **画面の URL（CloudFront）:** URL を知る人は誰でもログイン画面（HTTPS）にアクセスできるが、認証なしではチャット画面やバックエンドを利用できない。
- **サインアップ（Cognito）:** 自己サインアップは無効化（`allow_admin_create_user_only = true`）されており、Terraform の `allowed_emails` に事前登録されたメールアドレスのみログイン可能。
- **API（API Gateway `POST /prod/chat`）:** Cognito Authorizer により保護されており、有効な JWT トークンがない未認証リクエストは API Gateway の段階で `401 Unauthorized` となり、Lambda や Bedrock は呼び出されない。

#### 構成
`terraform state list` で確認したリソースと各役割の対応は以下の通り。
- **画面の配信（CDN）:** `aws_cloudfront_distribution.website`, `aws_cloudfront_origin_access_control.website`
- **画面ファイルの保存（S3）:** `aws_s3_bucket.website`, `aws_s3_bucket_policy.website`, `aws_s3_bucket_public_access_block.website`, `aws_s3_bucket_cors_configuration.website`, `aws_s3_object.index_html`, `aws_s3_object.config_js`, `aws_s3_object.frontend[...]`
- **利用者の認証（Cognito）:** `aws_cognito_user_pool.chatbot`, `aws_cognito_user_pool_client.chatbot`, `aws_cognito_user.allowed[0]`
- **API の入口（API Gateway）:** `aws_api_gateway_rest_api.chatbot`, `aws_api_gateway_resource.chat`, `aws_api_gateway_method.chat_post`, `aws_api_gateway_authorizer.cognito`, `aws_api_gateway_integration.chat_post`, `aws_api_gateway_deployment.chatbot`, `aws_api_gateway_stage.prod`（および CORS 用リソース）
- **アプリの処理（Lambda）:** `aws_lambda_function.chat`, `aws_iam_role.chat_lambda`, `aws_iam_role_policy_attachment.chat_lambda_basic`, `aws_lambda_permission.api_gateway`
- **回答の生成（Bedrock）:** `aws_iam_role_policy.chat_lambda_bedrock`（環境変数 `MODEL_ID = "us.amazon.nova-lite-v1:0"`）
- **ログ（CloudWatch Logs）:** `aws_cloudwatch_log_group.chat_lambda`

#### 月額試算
- **前提条件:**
  - 月間質問数：利用者 100 人 × 1 日 10 回 × 20 日 = **20,000 回/月**
  - 1 回あたりのトークン数（STEP 5 ログより）：入力 `117` tokens、出力 `415` tokens（※会話を継続する場合は過去の履歴分も入力トークンに加算される）
  - モデル単価（Amazon Bedrock `us.amazon.nova-lite-v1:0` / `us-east-1` オンデマンド）：
    - 入力：$0.00006 / 1,000 tokens（$0.06 / 1M tokens）
    - 出力：$0.00024 / 1,000 tokens（$0.24 / 1M tokens）
- **推論の月額計算:**
  - 入力分：`20,000 × (117 / 1,000) × $0.00006 = $0.1404`
  - 出力分：`20,000 × (415 / 1,000) × $0.00024 = $1.9920`
  - **推論の月額合計：$2.1324 / 月（約 $2.13）**
- **その他インフラ費用（無料利用枠控除前の概算）:**
  - **AWS Lambda:** 20,000 回・128MB・Billed Duration 6,069 ms/回（約 15,173 GB-秒）で約 $0.26/月（※常時無料枠：月 100 万リクエスト・400,000 GB-秒まで無料）
  - **Amazon API Gateway:** 20,000 リクエスト（$3.50 / 100万件）で約 $0.07/月（※新規アカウント 12 か月間は月 100 万リクエストまで無料）
  - **CloudFront / S3 / CloudWatch Logs:** 静的配信・ログ保存（数 MB 規模）で約 $0.10/月未満（※CloudFront は月 1 TB 転送・1,000 万リクエストまで常時無料枠あり）

- AI ツールを使った箇所と、自分で確かめた範囲：
- AI ツールを使った箇所と、自分で確かめた範囲：
  - **AI ツールを使った箇所：** 演習手順・Terraform 構成ファイルの役割の解説、基礎レベルの回答フォーマット作成、および CloudWatch Logs の出力値（入力 117 tokens・出力 415 tokens）に基づく月額推論費用の計算式と概算の整理に AI アシスタントを使用した。
  - **自分で確かめた範囲：** GitHub Codespaces 上での `aws sso login`・`terraform plan` / `apply` による 36 リソースのデプロイ実行、ブラウザからのログインとチャット応答の動作確認、`curl` による未認証アクセス（401 エラー）の検証、CloudWatch Logs の取得、および出力されたトークン数・料金計算結果と `terraform state list` の内容の照合はすべて自分の環境で実行・確認した。

- 気づき・疑問：

- 気づき・疑問：
  - **気づき（コスト構造）：** 月額 20,000 回の試算を行うと、Lambda や API Gateway のインフラ費用（数セント〜数十セント）よりも、LLM の出力トークン費用（415 tokens × 単価 × 回数 = 約 $1.99）が全体の大部分を占めることが分かった。本番運用ではモデル選定や `maxTokens`・プロンプト設計による出力長制御がコストに直結すると実感した。
  - **気づき（多層防御と運用の分離）：** S3 を完全非公開にして CloudFront（OAC）経由でのみ配信し、API Gateway の Cognito Authorizer で未認証リクエストを Lambda 起動前に `401` で弾く構成により、不正アクセスによる不要な Lambda 実行や Bedrock 課金を防げる仕組みが理解できた。また、Terraform の state を S3 に分離することで、Codespace のような一時的な開発環境を作り直しても安全に構成管理や `terraform destroy` ができる点も実践的だった。
  - **疑問：** 会話を長く続けると過去の `conversationHistory` が毎回 `inputTokens` に積み上がっていくが、実運用ではどの程度のターン数で履歴を要約（コンテキスト圧縮）したり、Prompt Caching を有効化したりするのが一般的か。また、Lambda のコールドスタート（初回 `Init Duration: 312 ms`）がユーザー体感に与える影響をさらに抑えるベストプラクティスも知りたい。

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
