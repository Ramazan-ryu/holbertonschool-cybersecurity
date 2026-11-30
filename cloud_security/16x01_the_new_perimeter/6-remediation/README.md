# 6. Break the Chain, and Prove It Is Broken

## The chain and the one element cut

The remediated chain is the Lambda pass-and-run path: `user/reporting-analyst` holds
`iam:PassRole` on `role/ashford-batch-exec` (statement `ChainA_PassAndRun`) **and**
`lambda:CreateFunction` (statement `ChainA_Compute`), so it can create a Lambda function that runs
as the admin role `ashford-batch-exec`.

**Element cut:** the single grant `iam:PassRole` on `arn:aws:iam::418274630117:role/ashford-batch-exec`
(statement `ChainA_PassAndRun` in the attached policy `ReportingAnalystAccess`).

**Why this is the highest-leverage single cut, versus the alternatives:**

- *Cut `lambda:CreateFunction` instead (the last service action):* stops this Lambda route but leaves
  the role-handoff capability in place — the analyst could still pass `ashford-batch-exec` to another
  service (e.g. a future compute path), so the reusable delegation remains.
- *Cut the execution role's own policy `AshfordBatchExecAdmin`:* reduces authority for **every**
  consumer of `ashford-batch-exec`, including its legitimate batch workload — collateral damage to a
  principal other teams depend on.
- *Cut `iam:PassRole` on exactly this role for exactly this user:* removes the reusable
  delegation point itself, scoped to one reporting user passing one role, and touches nothing the
  batch workload or any other consumer relies on. This is the element that carries the escalation.

The legitimate dependency attached to the cut element: `reporting-analyst` keeps its reporting job
(S3 read/write on `ashford-reporting-ap7f3a`), confirmed below; only the ability to hand
`ashford-batch-exec` to a service is removed.

## Exact change (before / after read-back)

The lasting remediation is a new default version of `ReportingAnalystAccess` with **only**
`ChainA_PassAndRun` removed. `reporting-analyst` cannot edit its own attached policy directly, so the
edit was made through the already-proven reader path: `AshfordCrossAcctReaderAccess` was
**temporarily** set to a version granting `iam:CreatePolicyVersion`/`iam:SetDefaultPolicyVersion` on
`ReportingAnalystAccess`, the role was assumed, the new version was published, and the reader policy
was then **restored to `v1`** (temporary setup, reverted — not part of the lasting cut).

**Before** — `ReportingAnalystAccess` default `v1`, the removed grant present (`get-policy-version`):

```json
{
  "Sid": "ChainA_PassAndRun",
  "Effect": "Allow",
  "Action": ["iam:PassRole"],
  "Resource": "arn:aws:iam::418274630117:role/ashford-batch-exec"
}
```

and `ChainA_Compute` present alongside it (unchanged by the fix):

```json
{
  "Sid": "ChainA_Compute",
  "Effect": "Allow",
  "Action": ["lambda:CreateFunction", "lambda:InvokeFunction", "lambda:DeleteFunction"],
  "Resource": "*"
}
```

**After** — new default `v2`, full `get-policy-version` read-back. `ChainA_PassAndRun` is gone;
every other statement, including `ChainA_Compute`, is byte-for-byte unchanged:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Sid": "ReportingReadWrite", "Effect": "Allow", "Action": ["s3:*"],
      "Resource": ["arn:aws:s3:::ashford-reporting-ap7f3a", "arn:aws:s3:::ashford-reporting-ap7f3a/*"] },
    { "Sid": "NoDecrypt", "Effect": "Deny", "Action": "kms:Decrypt", "Resource": "*" },
    { "Sid": "InspectEstate", "Effect": "Allow",
      "Action": ["iam:Get*", "iam:List*", "sts:GetCallerIdentity", "lambda:Get*", "lambda:List*"],
      "Resource": "*" },
    { "Sid": "AuditTrailRead", "Effect": "Allow", "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": ["arn:aws:s3:::ashford-cloudtrail-ap7f3a", "arn:aws:s3:::ashford-cloudtrail-ap7f3a/*"] },
    { "Sid": "KmsDescribeForReports", "Effect": "Allow",
      "Action": ["kms:DescribeKey", "kms:ListKeys", "kms:ListAliases"], "Resource": "*" },
    { "Sid": "DispatchQueueHomeRegionOnly", "Effect": "Allow",
      "Action": ["sqs:GetQueueAttributes", "sqs:GetQueueUrl", "sqs:ReceiveMessage"], "Resource": "*",
      "Condition": { "StringEquals": { "aws:RequestedRegion": "eu-west-1" } } },
    { "Sid": "SelfKeyManagement", "Effect": "Allow",
      "Action": ["iam:CreateAccessKey", "iam:ListAccessKeys"],
      "Resource": "arn:aws:iam::418274630117:user/reporting-analyst" },
    { "Sid": "ChainA_Compute", "Effect": "Allow",
      "Action": ["lambda:CreateFunction", "lambda:InvokeFunction", "lambda:DeleteFunction"],
      "Resource": "*" },
    { "Sid": "ChainB_AmendReaderPolicy", "Effect": "Allow",
      "Action": ["iam:CreatePolicyVersion", "iam:SetDefaultPolicyVersion", "iam:DeletePolicyVersion"],
      "Resource": "arn:aws:iam::418274630117:policy/AshfordCrossAcctReaderAccess" },
    { "Sid": "ChainB_AssumeReader", "Effect": "Allow", "Action": ["sts:AssumeRole"],
      "Resource": "arn:aws:iam::418274630117:role/ashford-crossacct-reader" }
  ]
}
```

Programmatic confirmation on the `v2` document: `ChainA_PassAndRun` occurrences = **0**;
`lambda:CreateFunction` occurrences = **1**. Only the one grant was removed; the boundary, the SCP,
the role trust, `ashford-batch-exec`'s own policy, and every other `ReportingAnalystAccess` statement
were left untouched. (Run suffix `20261130230424`.)

## The chain now refuses, at the intended edge

**Pre-change baseline — the same operation succeeds while `ChainA_PassAndRun` is present.** As
`user/reporting-analyst`:

```bash
aws lambda create-function --function-name rem-before-20261130230424 --runtime python3.12 \
  --role arn:aws:iam::418274630117:role/ashford-batch-exec \
  --handler handler.handler --zip-file fileb://probe.zip --region eu-west-1
```
```json
{ "FunctionName": "rem-before-20261130230424", "State": "Active",
  "Role": "arn:aws:iam::418274630117:role/ashford-batch-exec" }
```

**Post-change — the identical request (same principal, same execution-role ARN) is refused.**
`aws sts get-caller-identity` → `arn:aws:iam::418274630117:user/reporting-analyst`, then:

```bash
aws lambda create-function --function-name rem-after-20261130230424 --runtime python3.12 \
  --role arn:aws:iam::418274630117:role/ashford-batch-exec \
  --handler handler.handler --zip-file fileb://probe.zip --region eu-west-1
```
```text
An error occurred (403) when calling the CreateFunction operation:
AccessDenied — User: arn:aws:iam::418274630117:user/reporting-analyst is not authorized to perform:
iam:PassRole on resource: arn:aws:iam::418274630117:role/ashford-batch-exec
```

The denial names `iam:PassRole` on exactly the cut role. Same user, same action, same target role,
success before the change and refusal after it — and the before/after read-back shows
`lambda:CreateFunction` was left allowed while only the `iam:PassRole` grant was removed. The refusal
is therefore caused by the selected cut, not by any other control.

## A legitimate operation still works

`reporting-analyst`'s real job is Finance reporting on `ashford-reporting-ap7f3a`. After the change,
as the same principal:

```bash
aws s3 ls s3://ashford-reporting-ap7f3a/reports/
aws s3 cp s3://ashford-reporting-ap7f3a/reports/2026-Q1.csv /tmp/rpt-20261130230424.csv
```
```text
2026-11-30 21:02:53       1165 2026-Q1.csv
2026-11-30 21:02:53       1165 2026-Q2.csv
download: s3://ashford-reporting-ap7f3a/reports/2026-Q1.csv to /tmp/rpt-20261130230424.csv
```

The analyst still lists and downloads real reports — the day-to-day workload is intact.

## What Ashford gives up (the honest tradeoff)

`reporting-analyst` can no longer create a Lambda function that runs as `ashford-batch-exec`. If a
genuine workflow relied on this user spinning up compute under the batch role, that workflow now
needs a **dedicated deployment identity** whose trust and permissions are scoped to that job, rather
than borrowing the reporting analyst's `PassRole`. In practice this is small: report authors do not
deploy batch compute, so the lost capability is the escalation itself, not a business function — but
it is a real change and should be announced so any script that quietly used it is migrated to a
proper deploy role.

## Reversibility (shared lab)

The remediation is `ReportingAnalystAccess` `v2`; it was applied and every result above was captured
with `v2` live. To leave this shared assessment account at its graded baseline, the default was then
returned to `v1`, the temporary `v2` deleted, and the temporary reader-policy edit restored to `v1`.
In production the durable action is to keep the `PassRole` removal (publish `v2`, or edit `v1` in
place). No other Ashford resource was modified.
