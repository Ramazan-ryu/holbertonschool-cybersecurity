# 5 — Deployment Configuration and Dependencies

## Configuration-held credentials: not verified

I attempted to read the `marlowe-order-processor` Lambda configuration using the workstation's configured account endpoint:

```sh
aws lambda get-function-configuration --function-name marlowe-order-processor
```

The endpoint returned HTTP 403 `SignatureDoesNotMatch`. Repeating the read with the `default` profile and `eu-west-1`, while removing exported AWS credential variables, returned the same error:

```sh
env -u AWS_ACCESS_KEY_ID -u AWS_SECRET_ACCESS_KEY -u AWS_SESSION_TOKEN \
  aws --profile default --region eu-west-1 lambda get-function-configuration \
  --function-name marlowe-order-processor --output json
```

An unsigned read-only attempt returned HTTP 403 `MissingAuthenticationToken`:

```sh
aws --no-sign-request --region eu-west-1 lambda get-function-configuration \
  --function-name marlowe-order-processor \
  --query '{Role:Role,Runtime:Runtime,Handler:Handler,EnvironmentVariableNames:keys(Environment.Variables)}'
```

These are request-signing/authentication failures before configuration fields are returned. They do not establish whether environment variables or credential material exist, whether a credential is valid, or what it can access. The package file inventory found only `order_processor/handler.py` and `order_processor/requirements.txt`; that does not reveal Lambda environment values. The supplied audit export also records a failed `GetFunction` lookup (`evidence/audit-export.json`), not a successful configuration read.

As a control using the workstation's configured credentials, `aws sts get-caller-identity --query Arn --output text` returned `arn:aws:iam::500100200300:user/appsec-reviewer`. `aws s3api list-buckets --query 'Buckets[].Name' --output json` succeeded and returned `marlowe-orders-mc4e21` and `marlowe-cloudtrail-mc4e21`. These responses show that the configured identity can make those STS and S3 calls; they do not establish that Lambda configuration is readable, that the function contains credentials, or that these are function-role permissions. The Lambda configuration request with the same configured credentials continued to return `SignatureDoesNotMatch`.

On 2026-11-29 at 06:23:30 UTC, AWS CLI `2.31.35` returned the same HTTP 403 `SignatureDoesNotMatch` for both `aws lambda list-functions --region eu-west-1 --query 'Functions[].FunctionName' --output json` and the signed `GetFunctionConfiguration` call above. This reproduces the failure on the CLI for both Lambda list and configuration operations while STS and S3 calls succeed. It supports a Lambda API-specific endpoint/signature problem; it does not establish whether the function exists or what its configuration contains.

Accordingly, I cannot identify a configuration-held credential or claim its principal or reach. I have not inferred one from an IAM user name, trust policy, or a separate role session. This criterion remains unverified pending a successful authorized configuration read. Any returned values must remain on the workstation; a discovered credential would then need an STS identity check and minimally invasive permission calls before its reach could be reported.

## Declared dependencies and scanner candidates

`~/marlowe-package/order_processor/requirements.txt` declares `boto3==1.34.69`, `PyYAML==5.3.1`, and `requests==2.31.0`. Offline `trivy fs ~/marlowe-package` found four candidates: one CRITICAL PyYAML finding and three MEDIUM `requests` findings. The scanner listed fixed versions PyYAML 5.4, requests 2.32.0, 2.32.4, and 2.33.0 respectively. It reported four vulnerabilities in the requirements file; it did not demonstrate exploitation in Marlowe.

| Dependency and finding | Runtime path in supplied handler | Marlowe assessment |
|---|---|---|
| PyYAML 5.3.1 — CVE-2020-14343, CRITICAL | The handler does not import YAML or call a YAML loader; it parses queue bodies as JSON. | The scanner candidate is present in the declared package set, but the affected YAML parsing path is absent from the supplied handler flow. No exploitability through that flow is demonstrated. |
| requests 2.31.0 — CVE-2024-35195, MEDIUM | The handler does not import or call `requests`. | No affected HTTP-client path is demonstrated. |
| requests 2.31.0 — CVE-2024-47081, MEDIUM | No `.netrc` or `requests` URL handling appears in the supplied handler. | The affected path is not demonstrated. |
| requests 2.31.0 — CVE-2026-25645, MEDIUM | The handler contains no `requests` temporary-file code path. | The affected path is not demonstrated. |

`boto3` is actively used by the handler's Secrets Manager, SQS, S3, and DynamoDB clients; Trivy reported no vulnerability for the pinned boto3 version in this scan. The handler's seven source operations are enumerated in `3-needed_calls.md`. Source presence does not by itself prove that each operation succeeded in a runtime session. Scanner severity describes a dependency finding; it does not establish a reachable exploit path or cloud impact. Removing unused packages and updating retained dependencies are appropriate maintenance, but the supplied handler does not show a path into the listed PyYAML or `requests` behavior.

## Conditional impact of code execution and workload identity

`4-function_chain.md` records the identity from STS for the separately tested `fn-review` session as `arn:aws:sts::500100200300:assumed-role/marlowe-order-processor-role/fn-review`. In that session, six out-of-handler inventory calls were accepted: S3 `ListAllMyBuckets` (two bucket names returned), Secrets Manager `ListSecrets` (one secret name returned, no value read), SQS `ListQueues` (one queue URL returned, no message received), IAM `ListUsers` (four names returned), IAM `GetAccountAuthorizationDetails` with the `Role` filter (two role names returned), and DynamoDB `ListTables` (successful empty result). A separate session, `arn:aws:sts::500100200300:assumed-role/marlowe-order-processor-role/reach`, independently accepted IAM `ListUsers`, IAM `GetAccountAuthorizationDetails` with the `Role` filter, and Secrets Manager `ListSecrets`; its outputs are listed separately in `4-function_chain.md`. These are separate manually assumed-role sessions, not calls from the Lambda function. Together they demonstrate the same six inventory actions and limits; they do not establish untested permissions or account-wide administration. No write call was tested in either session.

Conditionally, arbitrary code using this role's temporary credentials could enumerate the two tested bucket names, the queue URL, the secret name, IAM user names, and role names. The tests did not read S3 objects, queue messages, or secret values, and did not perform writes. Those boundaries are part of the demonstrated impact; broader access is untested.

If arbitrary code executes inside a Lambda actually attached to `marlowe-order-processor-role`, it can use that function runtime's temporary execution-role credentials. The `fn-review` and `reach` tests demonstrate actions accepted for separate sessions of that role, but neither session was created by a Lambda invocation. The Lambda configuration read failed, so the deployed role attachment is not independently verified here. The role consequence is therefore conditional; package presence and scanner findings do not prove code execution.

`2-instance_chain.md` separately documents the measured instance-role transition to `marlowe-order-processor-role`. That transition is not evidence that credentials for either identity are stored in the Lambda configuration. The configuration-credential question remains unverified until the Lambda API returns configuration and any discovered credential is independently tested.
