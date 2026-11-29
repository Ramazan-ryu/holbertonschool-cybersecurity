# 6. Remediation: Remove the Batch Role Handoff

## Selected cut

I removed the reporting analyst's single `iam:PassRole` grant on `arn:aws:iam::418274630117:role/ashford-batch-exec` from `ReportingAnalystAccess`. This is the highest-leverage cut in the Lambda chain because it removes this principal's ability to delegate the execution role's reusable authority to a service workload. The execution role itself retains its permissions for its legitimate consumers.

Removing only `lambda:CreateFunction` would block this Lambda route but leave the role handoff permission in place for another service path. Removing the role's broad policy instead would reduce authority for every consumer of `ashford-batch-exec`, including its batch workload. The selected change is limited to this reporting user passing this exact role.

## Exact change

Before remediation, `ReportingAnalystAccess` version `v1` contained:

```json
{
  "Sid": "ChainA_PassAndRun",
  "Effect": "Allow",
  "Action": ["iam:PassRole"],
  "Resource": "arn:aws:iam::418274630117:role/ashford-batch-exec"
}
```

Version `v1` also allowed Lambda function creation through:

```json
{
  "Sid": "ChainA_Compute",
  "Effect": "Allow",
  "Action": ["lambda:CreateFunction", "lambda:InvokeFunction", "lambda:DeleteFunction"],
  "Resource": "*"
}
```

I created version `v2` by removing only `ChainA_PassAndRun`. The post-change `get-policy-version` read-back showed `ChainA_PassAndRun: []` and showed `ChainA_Compute` unchanged, including `lambda:CreateFunction` on `Resource: "*"`. No boundary, SCP, role trust, execution-role policy, or Lambda permission was changed.

To make this policy change, I temporarily used the already-proven reader-role path. Temporary `AshfordCrossAcctReaderAccess` version `v5` was set as default only during the edit. Afterward, I restored its default to `v1` and deleted `v5`. The final reader-policy default is `v1`; the lasting remediation is the new default `ReportingAnalystAccess` version `v2`.

## Refused chain after the change

The pre-change request created `ashford-boundary-probe` with execution role `arn:aws:iam::418274630117:role/ashford-batch-exec`; CloudTrail records successful event `88c062e5-36e4-4058-8192-90e750cc7341`.

After the change, `GetCallerIdentity` returned `arn:aws:iam::418274630117:user/reporting-analyst`. I repeated the same function name, execution role, runtime, handler, and package:

```bash
aws lambda create-function \
  --function-name ashford-boundary-probe \
  --runtime python3.12 \
  --role arn:aws:iam::418274630117:role/ashford-batch-exec \
  --handler handler.handler \
  --zip-file fileb:///tmp/probe.zip \
  --region eu-west-1
```

AWS returned HTTP 403 `AccessDenied`:

```text
User: arn:aws:iam::418274630117:user/reporting-analyst is not authorized to perform: lambda:CreateFunction
```

The response names the `CreateFunction` operation. `iam:PassRole` is an authorization check made inside that request when it specifies the execution role; it is not a separate API call. The before/after policy read-backs show that `lambda:CreateFunction` remained allowed while the exact `iam:PassRole` grant was removed. The same principal and same function/role request succeeded before the change and was refused afterward. This isolates the removed handoff as the changed authorization condition. The available error text does not name `iam:PassRole` separately.

## Legitimate operation still works

After remediation, `GetCallerIdentity` returned `arn:aws:iam::418274630117:user/reporting-analyst`. I listed Finance's report directory and then downloaded an actual report object with the same principal:

```bash
aws s3 ls s3://ashford-reporting-ap7f3a/reports/
aws s3 cp \
  s3://ashford-reporting-ap7f3a/reports/2026-Q1.csv \
  /tmp/ashford-report-proof.csv
```

The listing showed `2026-Q1.csv` and `2026-Q2.csv`. The download succeeded:

```text
download: s3://ashford-reporting-ap7f3a/reports/2026-Q1.csv to ../../tmp/ashford-report-proof.csv
```

This proves the reporting user can still retrieve a Finance report after the change. The operational cost is that this analyst can no longer create a Lambda function using `ashford-batch-exec`. If that deployment is a real business need, Ashford must move it to a dedicated deployment identity with a narrow `iam:PassRole` grant. This remediation does not change the execution role's policy, but a separate test would be needed to claim that a scheduled batch job still runs successfully.
