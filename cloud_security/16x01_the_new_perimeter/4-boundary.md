# 4. Across the Boundary

## Result

The original `reporting-analyst` user could not assume the dev maintenance role directly. A different caller—the assumed `ashford-crossacct-reader` role—did cross into dev. The successful destination `GetCallerIdentity` returned the dev assumed-role ARN. These are different requests with different source principals, so the direct refusal does not contradict the later success.

## Direct request from the reporting user: refused

Source principal: `arn:aws:iam::418274630117:user/reporting-analyst` in prod account `418274630117`.

The caller-side policy is `ReportingAnalystAccess`. Its `ChainB_AssumeReader` statement allows `sts:AssumeRole` only on `arn:aws:iam::418274630117:role/ashford-crossacct-reader`; it has no condition. The attempted target was `arn:aws:iam::418274630228:role/ashford-dev-maintenance`, so the statement's resource does not match. No other statement on the user's identity policy allows `sts:AssumeRole` on that dev role.

The relevant source statement is:

```json
{"Sid":"ChainB_AssumeReader","Effect":"Allow","Action":"sts:AssumeRole","Resource":"arn:aws:iam::418274630117:role/ashford-crossacct-reader"}
```

The user's permissions boundary, `ReportingAnalystBoundary` / `CapRead`, includes `sts:AssumeRole` on all resources. It is only a ceiling; it cannot supply the missing identity-policy Allow. The destination trust and SCP do not cause this refusal: the destination trust accepts the prod account, and `AshfordGuardrails` has no `sts:AssumeRole` deny. The exact failing layer is the source user's identity-policy resource scope.

Request:

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::418274630228:role/ashford-dev-maintenance \
  --role-session-name boundary-review
```

Response: `AccessDenied`, naming `reporting-analyst` as not authorized for `sts:AssumeRole`. CloudTrail records the refusal at `2026-11-19T05:29:41Z`, event `efbcd6ee-c980-4365-b58c-4f66c2e8ebc0`, request `29XHmZ0gnfqR2qFSOxU97TC0eDIpHj6fi7NiajNXAyNXM5F1ALDK`. Its request parameters identify the exact dev role ARN and session name `boundary-review`; `errorCode` is `AccessDenied`. The event is in `evidence/audit-export.json` and CloudTrail object `AWSLogs/418274630117/CloudTrail/eu-west-1/2026/11/19/418274630117_CloudTrail_eu-west-1_20261119T0530Z_a0Ecd55bF8111d2F.json.gz`.

## Request from the assumed reader role: succeeded

This later test used a different source principal. The analyst first made `AshfordCrossAcctReaderAccess` version `v4` the default. That policy was attached to `ashford-crossacct-reader`; v4 allowed all actions on all resources and had no condition. The reader role had no permissions boundary. The November 29 terminal output recorded `v4` as the default before the test.

The `get-policy-version` read-back for default v4 was:

```json
{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Action":"*","Resource":"*"}]}
```

Thus `sts:AssumeRole` on the dev role ARN matched the source role policy's action and resource. This is a different source policy from the analyst's narrowly scoped `ChainB_AssumeReader` statement.

The caller then assumed the reader role and verified its identity:

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::418274630117:role/ashford-crossacct-reader \
  --role-session-name task2-reader-20261129202603
aws sts get-caller-identity
```

`GetCallerIdentity` returned account `418274630117` and ARN `arn:aws:sts::418274630117:assumed-role/ashford-crossacct-reader/task2-reader-20261129202603`. The identity policy attached to this role, version v4, allowed the next `sts:AssumeRole` request on the dev role ARN. The caller was now the role session, not the reporting user; the user's `CapRead` boundary did not attach to this role.

The receiving policy is owned by dev account `418274630228`. The `get-role` read-back for `ashford-dev-maintenance` returned:

```json
{"Arn":"arn:aws:iam::418274630228:role/ashford-dev-maintenance","PermissionsBoundary":null,"Trust":{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"AWS":"arn:aws:iam::418274630117:root"},"Action":"sts:AssumeRole"}]}}
```

There is no trust condition. This trust accepts an authorized principal from prod account `418274630117`; it does not itself grant the reader session permission to make the request. The source role's v4 policy supplied that permission. The two account-owned decisions therefore both matched: prod allowed the role session to call `sts:AssumeRole` on the exact dev role, and dev trust accepted a principal from prod.

The actual cross-account request and destination identity check were:

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::418274630228:role/ashford-dev-maintenance \
  --role-session-name task2-dev-20261129202603
aws sts get-caller-identity
```

The second call returned account `418274630228` and ARN `arn:aws:sts::418274630228:assumed-role/ashford-dev-maintenance/task2-dev-20261129202603`. This destination-side identity response proves the assumption crossed accounts. The same verified dev session then successfully created and deleted a test user and role, showing that the reached role had IAM user and role management capability. Those operations do not establish unrestricted authority over every service.

The November 29 API responses and selected role/policy fields are transcribed in `evidence/dev-admin-validation-selected-fields.json`; that file labels itself as a terminal-output transcription, not a signed CloudTrail export. A search of the available CloudTrail export did not locate those November 29 session events. I therefore use the CLI identity responses as the positive execution evidence and do not assign CloudTrail event IDs to that test.

Attribution correction: the CloudTrail `AssumeRole` event at `2026-11-19T05:30:14Z` (event `cda3eb52-1d0b-4c42-aa3c-4bf2ea6cc1bb`) is a request by the IAM user `reporting-analyst` to assume the prod `ashford-crossacct-reader` role. It is not a request to assume the dev role. The same-time `GetCallerIdentity` event `efd83d7f-5f50-454d-b06f-f1a8c1331848` identifies the IAM user as the caller. I do not use either event as proof of the November 29 cross-account success; that proof is the later CLI response showing the dev account and assumed-role ARN.

## Organization controls and exact conclusion

`AshfordGuardrails` applies to prod, dev, and shared. Its explicit denies cover `iam:CreateAccessKey`, `iam:CreateLoginProfile`, `organizations:LeaveOrganization`, and `account:CloseAccount`. It has no deny for `sts:AssumeRole`, so it blocks neither the direct request nor the role-session request. `FullAWSAccess` allows at the SCP layer; it does not grant identity permissions. The direct request failed because the user policy did not allow the exact dev role ARN. The role-session request succeeded because its source policy allowed the request, the dev trust accepted the prod account, and no applicable SCP deny or role boundary stopped it.

The evidence supports a precise result: this dev role trust and source-role policy allow the tested cross-account path after the analyst reaches `ashford-crossacct-reader`. It does not support a general claim that account boundaries always fail or always protect Ashford; the result follows from these particular policies and these executed requests.
