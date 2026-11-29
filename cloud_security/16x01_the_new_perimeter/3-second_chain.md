# 3. A Different Shape

## Result

The second route is service-role delegation. `reporting-analyst` did not rewrite a managed policy or assume the batch role as a person. The analyst created a Lambda function and assigned it `ashford-batch-exec`. That single request required both permission to create a function and permission to pass that exact role to Lambda. Lambda's trust policy accepts the service, and the role carries broad permissions. The function creation and role assignment succeeded; the later runtime invocation did not.

## Step 1 — create a function and assign the execution role

Starting principal: `arn:aws:iam::418274630117:user/reporting-analyst`. The caller was checked with `sts:GetCallerIdentity` before the request. The successful CloudTrail record identifies this IAM user as the caller.

First authorization check — function creation: `ReportingAnalystAccess`, statement `ChainA_Compute`, has `Effect: Allow`; its actions are `lambda:CreateFunction` and `lambda:InvokeFunction`; its resource scope is all resources; it has no condition. The requested action `lambda:CreateFunction` and the new function match that scope.

Second authorization check — role handoff: the same `CreateFunction` request specified `arn:aws:iam::418274630117:role/ashford-batch-exec`. `ReportingAnalystAccess`, statement `ChainA_PassAndRun`, has `Effect: Allow`; its action is `iam:PassRole`; its resource is exactly that role ARN; it has no condition. `iam:PassRole` is checked as part of this function-creation request; it is not a separate API call. The successful response with the exact `Role` value is evidence that both caller-side checks accepted this request.

Limits on the caller: the user's permissions boundary is `ReportingAnalystBoundary`, statement `CapRead`. It has `Effect: Allow`; its action set includes all S3 Get actions, all S3 List actions, all IAM actions, all Lambda actions, all SQS actions, and `sts:AssumeRole`; its resource scope is all resources; it has no condition. As a permissions boundary, this is only a ceiling: it does not grant either action. It does allow both relevant action families at the needed resource scope, so it does not filter either identity-policy allow here. This boundary belongs to `reporting-analyst`; it is not attached to `ashford-batch-exec`.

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

`AshfordBatchExecAdmin`, default version `v1`, is attached to the batch role. Its policy statement has `Effect: Allow`, permits every AWS action, and applies to every AWS resource; there is no condition. The execution role has no permissions boundary. Effective execution-role authority is therefore every action and resource permitted by that role policy, minus the explicit account SCP denials: `iam:CreateAccessKey`, `iam:CreateLoginProfile`, `organizations:LeaveOrganization`, and `account:CloseAccount`. `FullAWSAccess` does not add permissions beyond the role policy, and `AshfordGuardrails` removes those four actions. The user's `CapRead` boundary does not limit the role session: it is attached only to `reporting-analyst`, not to the execution role. This is the effective authority after the SCP limits; it is broad, but not unrestricted.

This trust and role policy explain the authority assigned to the function. They do not prove successful runtime use of that authority.

## Runtime result and limit

The later invoke request for `ashford-boundary-probe` returned HTTP 403 `AccessDenied`. CloudTrail records `Invoke` at `2026-11-19T06:15:12Z`, event `856cae85-1921-44d5-98e2-7954aa145d8a`, request `nrkXFaWh5TmaoBhQOi88T3B8CkjQ2bGWONvGBbzIDo10Ym2Ch3Ui`, with error `lambda:Invoke`. The identity policy lists `lambda:InvokeFunction`, not `lambda:Invoke`; the boundary cannot add the missing identity permission. An earlier invoke attempt returned `SignatureDoesNotMatch`. Neither response proves that the function executed, so I claim successful function creation and role assignment, not successful runtime execution.

## Why this is a different chain, and what both chains share

The first chain changed a managed policy and then used a human `sts:AssumeRole` session. This chain uses `lambda:CreateFunction` plus role-scoped `iam:PassRole`; Lambda, as a service principal, is the party trusted to assume the execution role. The two individually useful capabilities are creating compute and delegating a role to that compute. Each can look like ordinary platform work, while their combination configures a workload with authority far beyond the reporting user's direct job.

Both chains share a broader failure pattern: one permission creates an intermediate state that another permission or trust relationship converts into higher authority. That composition—not a particular API, role, or service—is the transferable thing to look for. Here the final configured authority is proven, but runtime use is not.
