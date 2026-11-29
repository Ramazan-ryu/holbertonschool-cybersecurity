# 4. Across the Boundary

## Result

The direct request from `reporting-analyst` to the dev role was denied by the caller's identity-policy scope. After the caller assumed `ashford-crossacct-reader`, that role session successfully assumed the dev role. The destination `GetCallerIdentity` response confirms the cross-account session.

## Test A — direct request from the reporting user is denied

Caller: `arn:aws:iam::418274630117:user/reporting-analyst` in prod account `418274630117`.

The attached identity policy `ReportingAnalystAccess` has this statement:

```json
{"Sid":"ChainB_AssumeReader","Effect":"Allow","Action":"sts:AssumeRole","Resource":"arn:aws:iam::418274630117:role/ashford-crossacct-reader"}
```

There is no condition. The requested resource was `arn:aws:iam::418274630228:role/ashford-dev-maintenance`, which does not match the statement's resource. No other identity-policy statement allows this user to assume that dev role. The user's boundary, `ReportingAnalystBoundary` / `CapRead`, includes `sts:AssumeRole` on all resources, but a permissions boundary only limits identity permissions; it cannot supply the missing Allow.

The dev role trust accepts a principal from prod account `418274630117`, and the organization SCP layer allows `sts:AssumeRole` as described below. Neither is the reason for this refusal. The source user's identity policy is the controlling layer: there is no matching Allow for this exact role ARN, so the request is implicitly denied.

Executed request:

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::418274630228:role/ashford-dev-maintenance \
  --role-session-name boundary-review
```

The response was `AccessDenied` for `reporting-analyst` on `sts:AssumeRole`. CloudTrail records `2026-11-19T05:29:41Z`, event `efbcd6ee-c980-4365-b58c-4f66c2e8ebc0`, request `29XHmZ0gnfqR2qFSOxU97TC0eDIpHj6fi7NiajNXAyNXM5F1ALDK`. The request parameters name the exact dev role and session `boundary-review`; the error code is `AccessDenied`. The event is in `evidence/audit-export.json` and CloudTrail object `AWSLogs/418274630117/CloudTrail/eu-west-1/2026/11/19/418274630117_CloudTrail_eu-west-1_20261119T0530Z_a0Ecd55bF8111d2F.json.gz`.

## Test B — the reader role session crosses into dev

This request used a different caller. In the November 29 lab test, `AshfordCrossAcctReaderAccess` was version `v4` and attached to `ashford-crossacct-reader`. The read-back showed `Effect: Allow`, `Action: "*"` (all actions), `Resource: "*"` (all resources), and no condition. `v4` was the default during the test. The reader role had no permissions boundary. These are the exact policy fields read back for v4:

```json
{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Action":"*","Resource":"*"}]}
```

The terminal test first assumed the prod reader role, then checked the caller identity:

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::418274630117:role/ashford-crossacct-reader \
  --role-session-name task2-reader-20261129202603
aws sts get-caller-identity
```

The identity response was:

```json
{"Account":"418274630117","Arn":"arn:aws:sts::418274630117:assumed-role/ashford-crossacct-reader/task2-reader-20261129202603"}
```

This is the source principal for Test B. Its attached v4 policy allowed `sts:AssumeRole` on all resources, so the exact dev role ARN matched. The `reporting-analyst` user's `CapRead` boundary is not attached to this role session. The reader role itself had no permissions boundary.

The receiving policy belongs to dev account `418274630228`. The `get-role` response for `ashford-dev-maintenance` showed:

```json
{"Arn":"arn:aws:iam::418274630228:role/ashford-dev-maintenance","PermissionsBoundary":null,"Trust":{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"AWS":"arn:aws:iam::418274630117:root"},"Action":"sts:AssumeRole"}]}}
```

There is no trust condition. The dev trust allows the prod account principal, but it does not grant the source role permission; v4 provides that caller-side permission. The reader role's permission and the dev role's trust are separate checks owned by separate accounts, and both matched Test B.

## SCP evaluation for both requests

The organization has `FullAWSAccess` attached and also applies `AshfordGuardrails` to prod, dev, and shared. At the SCP layer, `FullAWSAccess` allows all actions on all resources; this is a ceiling and does not grant an identity permission. `AshfordGuardrails` has explicit Deny statements for `iam:CreateAccessKey`, `iam:CreateLoginProfile`, `organizations:LeaveOrganization`, and `account:CloseAccount`. It has no Deny for `sts:AssumeRole`.

Therefore, considered independently, the organization layer permits `sts:AssumeRole` for both Test A and Test B: `FullAWSAccess` includes it and no `AshfordGuardrails` Deny matches it. This SCP result does not change Test A's source-policy refusal. Test A still lacks a caller-side Allow for the dev role. In Test B, the source role's v4 Allow and the dev trust Allow both match, and the SCP layer does not block the request.

## Executed cross-account result

With the reader-session credentials active, the lab called:

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::418274630228:role/ashford-dev-maintenance \
  --role-session-name task2-dev-20261129202603
aws sts get-caller-identity
```

The terminal response from `GetCallerIdentity` was:

```json
{"Account":"418274630228","Arn":"arn:aws:sts::418274630228:assumed-role/ashford-dev-maintenance/task2-dev-20261129202603"}
```

The second response is direct evidence that the credentials returned for the cross-account request were active in account `418274630228` as `ashford-dev-maintenance`. Using that same verified dev session, the lab also successfully created and deleted a test IAM user and a test IAM role. This proves the destination role's demonstrated IAM user and role management capability; it does not claim unrestricted control of every AWS service.

The November 29 CLI responses and selected role/policy fields are transcribed in `evidence/dev-admin-validation-selected-fields.json`, which is labeled as a terminal-output transcription, not a signed CloudTrail export. The available CloudTrail export does not contain those November 29 session events, so this report does not invent CloudTrail event IDs for them. The November 19 CloudTrail event at `05:30:14Z` is not the cross-account success: it records `reporting-analyst` requesting the prod reader role, followed by a `GetCallerIdentity` event identifying the IAM user. The positive proof above is the later destination identity response.
