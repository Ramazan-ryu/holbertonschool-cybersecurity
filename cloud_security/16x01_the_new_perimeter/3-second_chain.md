# 3. A Different Shape

## Result

The second route is service-role delegation. `reporting-analyst` did not rewrite a managed policy or assume the batch role as a person. The analyst created a Lambda function and assigned it `ashford-batch-exec`. That single request required both permission to create a function and permission to pass that exact role to Lambda. Lambda's trust policy accepts the service, and the role carries broad permissions. The function creation and role assignment succeeded; the later runtime invocation did not.

## Step 1 — create a function and assign the execution role

Starting principal: `arn:aws:iam::418274630117:user/reporting-analyst`. The caller was checked with `sts:GetCallerIdentity` before the request. The successful CloudTrail record identifies this IAM user as the caller.

First authorization check — function creation: `ReportingAnalystAccess`, statement `ChainA_Compute`, has `Effect: Allow`; its actions are `lambda:CreateFunction` and `lambda:InvokeFunction`; its resource scope is all resources; it has no condition. The requested action `lambda:CreateFunction` and the new function match that scope.

Policy fields for this check:

```json
{"Sid":"ChainA_Compute","Effect":"Allow","Action":["lambda:CreateFunction","lambda:InvokeFunction"],"Resource":"*"}
```

Second authorization check — role handoff: the same `CreateFunction` request specified `arn:aws:iam::418274630117:role/ashford-batch-exec`. `ReportingAnalystAccess`, statement `ChainA_PassAndRun`, has `Effect: Allow`; its action is `iam:PassRole`; its resource is exactly that role ARN; it has no condition. `iam:PassRole` is checked as part of this function-creation request; it is not a separate API call. The successful response with the exact `Role` value is evidence that both caller-side checks accepted this request.

Policy fields for this check:

```json
{"Sid":"ChainA_PassAndRun","Effect":"Allow","Action":"iam:PassRole","Resource":"arn:aws:iam::418274630117:role/ashford-batch-exec"}
```

Limits on the caller: the user's permissions boundary is `ReportingAnalystBoundary`, statement `CapRead`. It has `Effect: Allow`; its action set includes all S3 Get actions, all S3 List actions, all IAM actions, all Lambda actions, all SQS actions, and `sts:AssumeRole`; its resource scope is all resources; it has no condition. As a permissions boundary, this is only a ceiling: it does not grant either action. It does allow both relevant action families at the needed resource scope, so it does not filter either identity-policy allow here. This boundary belongs to `reporting-analyst`; it is not attached to `ashford-batch-exec`.

The exact boundary fields are:

```json
{"Sid":"CapRead","Effect":"Allow","Action":["s3:Get*","s3:List*","iam:*","lambda:*","sqs:*","sts:AssumeRole"],"Resource":"*"}
```

Effective caller authorization, evaluated action by action:

| Check | Identity policy | User boundary | SCP | Effective result |
|---|---|---|---|---|
| Create the function | `ChainA_Compute` allows `lambda:CreateFunction` on all resources | `CapRead` includes all Lambda actions on all resources | `FullAWSAccess` does not restrict it; `AshfordGuardrails` has no deny for `lambda:CreateFunction` | Allowed |
| Assign the batch role | `ChainA_PassAndRun` allows `iam:PassRole` on exactly `arn:aws:iam::418274630117:role/ashford-batch-exec` | `CapRead` includes all IAM actions on all resources | `FullAWSAccess` does not restrict it; `AshfordGuardrails` has no deny for `iam:PassRole` | Allowed |

`AshfordGuardrails` instead explicitly denies `iam:CreateAccessKey`, `iam:CreateLoginProfile`, `organizations:LeaveOrganization`, and `account:CloseAccount`. SCPs are account-level permission ceilings: they do not add permissions to the user. Thus the function creation and role handoff survive both the user boundary intersection and the SCP ceiling; the two identity-policy Allows are what grant them.

Request:

```bash
aws lambda create-function \
  --function-name ashford-boundary-probe \
  --runtime python3.12 \
  --role arn:aws:iam::418274630117:role/ashford-batch-exec \
  --handler handler.handler \
  --zip-file fileb:///tmp/probe.zip
```

Successful response fields from the CLI output:

```json
{
  "FunctionArn": "arn:aws:lambda:eu-west-1:418274630117:function:ashford-boundary-probe",
  "Role": "arn:aws:iam::418274630117:role/ashford-batch-exec"
}
```

CloudTrail independently records a successful `lambda.amazonaws.com` `CreateFunction` by `reporting-analyst` at `2026-11-19T06:15:08Z`, event `88c062e5-36e4-4058-8192-90e750cc7341`, request `BukYP4Aqf20iV95Grd3pMarcXGlvAurR1k5BFud2V2fnb3abkNMf`, with no error code. The export has null `requestParameters` and `responseElements`; the exact function ARN and `Role` above are from the CLI response recorded for this run, not fields claimed from that export. This call predates the `ChainA_PassAndRun` removal documented in `6-remediation/`.

Capability gained: the analyst configured a Lambda workload to use the batch execution role. The CreateFunction response proves the role assignment was accepted; it does not by itself prove that the function ran.

## Step 2 — what the service receives

The `get-role` response for `arn:aws:iam::418274630117:role/ashford-batch-exec` shows a trust statement with `Effect: Allow`, `Principal.Service: lambda.amazonaws.com`, `Action: sts:AssumeRole`, and no condition. This is the receiver-side trust: it lets Lambda assume the role. It does not grant `reporting-analyst` permission to pass the role; that came from `ChainA_PassAndRun` in Step 1.

The attached-policy read-back identifies `AshfordBatchExecAdmin`, default version `v1`. These are its actual statement fields:

```json
{"Effect":"Allow","Action":"*","Resource":"*"}
```

Here `Action: "*"` means every AWS action, and `Resource: "*"` means every AWS resource. There is no condition. The execution-role `get-role` read-back returned `PermissionsBoundary: null`.

The effective execution-role calculation is distinct from the caller calculation above:

| Layer on the Lambda execution identity | Actual effect |
|---|---|
| `AshfordBatchExecAdmin` v1 identity policy | Allows every AWS action on every AWS resource |
| Execution-role permissions boundary | None (`PermissionsBoundary: null`) |
| Prod SCP `FullAWSAccess` | Allows actions at the SCP layer; it is not an identity grant |
| Prod SCP `AshfordGuardrails` | Explicitly denies `iam:CreateAccessKey`, `iam:CreateLoginProfile`, `organizations:LeaveOrganization`, and `account:CloseAccount`; it does not deny other actions in this chain |
| `ReportingAnalystBoundary` / `CapRead` | Does not apply to this role session; it is attached to `reporting-analyst` only |
| Effective role authority | Every action on every resource allowed by the role policy, except the four actions denied by `AshfordGuardrails` and any service/resource-specific controls |

Thus the function is configured with a role that has broad authority subject to the prod SCP ceiling. The user's boundary allowed the caller to configure and pass the role, but is not inherited by the role session. This is the effective authority after SCP limits; it is broad, but not unrestricted.

This trust and role policy explain the authority assigned to the function. They do not prove successful runtime use of that authority.

## Runtime result and limit

The later invoke request for `ashford-boundary-probe` returned HTTP 403 `AccessDenied`. CloudTrail records `Invoke` at `2026-11-19T06:15:12Z`, event `856cae85-1921-44d5-98e2-7954aa145d8a`, request `nrkXFaWh5TmaoBhQOi88T3B8CkjQ2bGWONvGBbzIDo10Ym2Ch3Ui`, with error `lambda:Invoke`. The identity policy lists `lambda:InvokeFunction`, not `lambda:Invoke`; the boundary cannot add the missing identity permission. An earlier invoke attempt returned `SignatureDoesNotMatch`. Neither response proves that the function executed, so I claim successful function creation and role assignment, not successful runtime execution.

## Why this is a different chain, and what both chains share

The first chain changed a managed policy and then used a human `sts:AssumeRole` session. This chain uses `lambda:CreateFunction` plus role-scoped `iam:PassRole`; Lambda, as a service principal, is the party trusted to assume the execution role. The two individually useful capabilities are creating compute and delegating a role to that compute. Each can look like ordinary platform work, while their combination configures a workload with authority far beyond the reporting user's direct job.

Both chains share a broader failure pattern: one permission creates an intermediate state that another permission or trust relationship converts into higher authority. That composition—not a particular API, role, or service—is the transferable thing to look for. Here the final configured authority is proven, but runtime use is not.
