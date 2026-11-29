# 2. The Unremarkable Administrator

## Finding and evidence status

The starting principal is `arn:aws:iam::418274630117:user/reporting-analyst`, a Finance Ops monthly regulatory reporting analyst. The tested path joins two permissions that can each have a normal purpose: the analyst can update the default version of a managed policy, then assume a role that uses that policy. When the policy is changed to `Allow *` on `*`, the role can perform IAM user creation and deletion.

The lab CLI run demonstrated the full path, including the assumed-role identity and successful creation and deletion of a test user. However, the available CloudTrail archive does not contain those final success events. The assignment requires those events to be located in the audit source. This report therefore distinguishes the observed CLI results from the audit proof that remains missing; it does not claim the chain is fully audit-verified.

## Edge 1 — update the managed policy

**Caller:** `arn:aws:iam::418274630117:user/reporting-analyst`.

**Permission and target:** `iam:CreatePolicyVersion` and `iam:SetDefaultPolicyVersion` on `arn:aws:iam::418274630117:policy/AshfordCrossAcctReaderAccess`. `ReportingAnalystAccess`, statement `ChainB_AmendReaderPolicy`, allows these actions on that policy. The role attachment query showed this policy is attached to `ashford-crossacct-reader`. The reported boundary statement `CapRead` allows `iam:*`; no matching SCP deny was identified.

**Call:**

```bash
aws iam create-policy-version \
  --policy-arn arn:aws:iam::418274630117:policy/AshfordCrossAcctReaderAccess \
  --policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Action":"*","Resource":"*"}]}' \
  --set-as-default
```

**Observed response:** the lab returned `VersionId: v3` and `IsDefaultVersion: true`. `GetCallerIdentity` both before and after returned `arn:aws:iam::418274630117:user/reporting-analyst`. `list-attached-role-policies` returned `arn:aws:iam::418274630117:policy/AshfordCrossAcctReaderAccess` for `ashford-crossacct-reader`.

The archived trail contains a `CreatePolicyVersion` event at `2026-11-19T03:45:26Z` (event ID `7e9cf63c-2eff-4c1a-9f04-28fd2b7f7c4c`, request ID `5PHdUy4cwqWvHBGsUWrMGaPvnepeIMEiR2HPwJTuVJGh1IIynVl2`) by the IAM user on this policy. It has no session or test-user identifier, so it is not enough to link it to the later test run. The signed replay file also has an earlier policy-version event at `2026-11-19T06:15:55Z` (event ID `470c5222-ec60-4d00-9baf-526cee5857aa`, request ID `NgqdI4RzkdgnQaa9bmDbdWaJvzyEVbKNUnFxmYyGbikgpdPyW36O`). Its response elements are null.

## Edge 2 — assume the role

**Caller and permission:** `reporting-analyst` used `sts:AssumeRole` on `arn:aws:iam::418274630117:role/ashford-crossacct-reader`. `ReportingAnalystAccess`, statement `ChainB_AssumeReader`, allows the action on this role. The role trust accepts the user; the reported boundary permits `sts:AssumeRole`, and no applicable SCP deny was identified.

**Call:**

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::418274630117:role/ashford-crossacct-reader \
  --role-session-name task2-proof-20261129192632
```

The returned temporary credentials were used through environment variables and are not included here. With them, `aws sts get-caller-identity` returned:

```text
Account: 418274630117
Arn: arn:aws:sts::418274630117:assumed-role/ashford-crossacct-reader/task2-proof-20261129192632
UserId: AROAWCYY4LHSUVGKWJGBB:task2-proof-20261129192632
```

This CLI response verifies the test session identity. The earlier signed replay records a successful AssumeRole request at `2026-11-19T06:15:56Z` (event ID `37c3d6ff-b7af-46bd-a454-462e3b944c7b`, request ID `MLOS51HUgDSQRMK5SDv68kroX5lVd5DME6MVgcCx3b5ZOGxGZy3j`) using session name `task0-prediction-replay`; it is not the later session and does not prove the later IAM actions.

## Edge 3 — test the role's IAM authority

Using the same temporary credentials, the lab CLI returned a successful `CreateUser` response:

```text
UserName: task2proof1926321192
Arn: arn:aws:iam::418274630117:user/task2proof1926321192
```

The next `aws iam delete-user --user-name task2proof1926321192` call returned success. After the test, the caller identity returned to `arn:aws:iam::418274630117:user/reporting-analyst`.

These CLI results demonstrate IAM user creation and deletion in the assumed session. They do not establish unrestricted administration of all AWS services. The authority claimed here is limited to the tested IAM user-management operations.

## Audit gap and required follow-up

The signed `evidence/audit-export-replay.json` has no assumed-session `GetCallerIdentity`, successful `CreateUser`, or successful `DeleteUser` for session `task2-proof-20261129192632`. Its only `CreateUser` event is an `AccessDenied` by the original IAM user. Searching `~/trail` for the session name, principal ID `AROAWCYY4LHSUVGKWJGBB`, and test username returned no matching events. A policy-version event that lacks those identifiers cannot prove this later run.

The lab export command failed when run directly because `/opt/ashford/venv/bin/python` returned `Permission denied`. Running the script with system `python3` failed with `ModuleNotFoundError: No module named 'ashford_common'`. These errors block evidence collection; they do not disprove the successful CLI responses. The lab team must repair `latchkey-export` or expose the current CloudTrail events. Then locate the AssumeRole, assumed-session identity, CreateUser, and DeleteUser records and add their event IDs and outcomes. Until then, the execution is demonstrated by the supplied CLI transcript, but the required audit proof is incomplete.

## Why the permissions compose

Policy maintenance and assuming a reader role can each support normal work. Here the analyst can change the policy attached to the role and then enter that role. The policy update supplies the broader permissions; role assumption activates them. The dangerous seam is the same analyst being able to both edit the role's permissions and assume the role.
