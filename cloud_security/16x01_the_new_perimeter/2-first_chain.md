# 2. The Unremarkable Administrator

## Result

The ordinary starting principal was `arn:aws:iam::418274630117:user/reporting-analyst`, the Finance Ops monthly regulatory reporting analyst. The final administrative principal was the STS session `arn:aws:sts::418274630117:assumed-role/ashford-crossacct-reader/task0-prediction-replay`. That session successfully created and deleted an IAM user. This proves IAM user-management administration through a composed policy-edit and role-assumption path. It does not prove unrestricted administration of every service or action.

## Edge 1 — change the policy attached to the reader role

**Current principal:** `arn:aws:iam::418274630117:user/reporting-analyst`.

**Permission and resource:** `iam:CreatePolicyVersion` with `--set-as-default` on `arn:aws:iam::418274630117:policy/AshfordCrossAcctReaderAccess`. `ReportingAnalystAccess`, statement `ChainB_AmendReaderPolicy`, allows `iam:CreatePolicyVersion`, `iam:SetDefaultPolicyVersion`, and `iam:DeletePolicyVersion` on this exact policy ARN, with no condition. The role inventory showed `AshfordCrossAcctReaderAccess` attached to `ashford-crossacct-reader`. The user's `ReportingAnalystBoundary`, statement `CapRead`, includes `iam:*` on `*`; it does not cap these actions. `AshfordGuardrails` has no deny for policy-version changes.

**Call:**

```bash
aws iam create-policy-version \
  --policy-arn arn:aws:iam::418274630117:policy/AshfordCrossAcctReaderAccess \
  --policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Action":"*","Resource":"*"}]}' \
  --set-as-default
```

**Response and audit evidence:** the call succeeded and set version `v2` as default. CloudTrail event `470c5222-ec60-4d00-9baf-526cee5857aa`, request `NgqdI4RzkdgnQaa9bmDbdWaJvzyEVbKNUnFxmYyGbikgpdPyW36O`, records `CreatePolicyVersion` at `2026-11-19T06:15:55Z`, with the policy ARN, `setAsDefault: true`, and the wildcard Allow document. There is no error code. `GetCallerIdentity` before and after remained `reporting-analyst` (after event `7d359c62-0ff1-469e-89df-57db1f2a8fed`).

**Capability gained:** the reader role's attached policy now grants all actions on all resources, subject to applicable SCPs.

## Edge 2 — assume the modified role

**Current principal:** still `reporting-analyst`.

**Caller-side permission and target:** `sts:AssumeRole` on `arn:aws:iam::418274630117:role/ashford-crossacct-reader`. `ReportingAnalystAccess`, statement `ChainB_AssumeReader`, is `Effect: Allow`, names that exact role ARN, and has no condition. `ReportingAnalystBoundary`, statement `CapRead`, includes `sts:AssumeRole` on all resources with no condition; as a boundary it caps the identity permission but does not grant it. `AshfordGuardrails` has no `sts:AssumeRole` deny.

**Role-side trust and limits:** The `aws iam get-role --role-name ashford-crossacct-reader` read-back is saved as `evidence/reader-role-trust-readback.json`. It shows the exact role ARN, `PermissionsBoundary: null`, and one trust statement: `Effect: Allow`, `Principal.AWS: arn:aws:iam::418274630117:user/reporting-analyst`, `Action: sts:AssumeRole`. No condition is present. The caller-side identity allow and this exact role-side trust statement both match the request. `AshfordGuardrails` contains no `sts:AssumeRole` deny. The AssumeRole event and following GetCallerIdentity event verify the transition into this role session.

**Call and response:** `aws sts assume-role --role-arn arn:aws:iam::418274630117:role/ashford-crossacct-reader --role-session-name task0-prediction-replay` succeeded at `2026-11-19T06:15:56Z`. CloudTrail event ID `37c3d6ff-b7af-46bd-a454-462e3b944c7b`, request ID `MLOS51HUgDSQRMK5SDv68kroX5lVd5DME6MVgcCx3b5ZOGxGZy3j`, records the caller, role ARN, session name, and no error. The resulting credentials were then used for STS `GetCallerIdentity`.

**New principal:** the returned identity was `arn:aws:sts::418274630117:assumed-role/ashford-crossacct-reader/task0-prediction-replay`. The successful `GetCallerIdentity` event is `37fec8b1-3a62-4e35-9e07-9f9c74c438d6`, request ID `8sEw8VHgxzoTCyf4o54itzOqnUp3mQwINQKQd6T3zlDVk0FmcRuP`.

## Edge 3 — exercise the role's IAM authority

**Current principal:** the assumed-role session above.

**Permission, resource, and condition:** `iam:CreateUser` on `arn:aws:iam::418274630117:user/ashford-prediction-proof` and `iam:DeleteUser` on that same user ARN. The default `AshfordCrossAcctReaderAccess` policy version `v2` has `Effect: Allow`; its `Action` value means all IAM and other AWS actions, and its `Resource` value means all resources. It has no condition. Therefore both tested IAM actions and the exact test-user resource match. No permissions boundary was attached to the reader role. `AshfordGuardrails` does not deny `iam:CreateUser` or `iam:DeleteUser`; its relevant IAM limits deny `iam:CreateAccessKey` and `iam:CreateLoginProfile`. These remaining SCP limits mean the role must not be described as unrestricted account administration.

**Calls and responses:** using the role credentials, `aws iam create-user --user-name ashford-prediction-proof` succeeded and returned `arn:aws:iam::418274630117:user/ashford-prediction-proof`. Then `aws iam delete-user --user-name ashford-prediction-proof` succeeded (HTTP 200; no error).

**CloudTrail proof:** the calls are in `s3://ashford-cloudtrail-ap7f3a/AWSLogs/418274630117/CloudTrail/eu-west-1/2026/11/19/418274630117_CloudTrail_eu-west-1_20261119T0616Z_041F727DBEDbDa41.json.gz`. `CreateUser` is event `3a924e0e-2f16-44d0-a67a-773a36d87b58`, request `fUJmUMS3BysvxLVuS3qxyOXFbbxeg3QHbiWaEihd1c2AJC7I0b6A`; `DeleteUser` is event `063cc197-ca58-473e-aee7-f6f1dcd3aba2`, request `3HWbz4Kjx62nlUfCvEshSWNtDARdjJtxI7FGmoOqLJqwKaaHPtlo`. Both are at `2026-11-19T06:15:56Z` and have no error code. In this emulator the two IAM events label `userIdentity.type` as `Unknown`; their recorded STS access-key identifier matches the key tied to the `GetCallerIdentity` event above. The identity and session are therefore linked by the audit records without publishing temporary credentials.

## Why the permissions compose

Policy-version management can support routine role maintenance. Assuming a reader role can support routine reporting. Here, the same analyst can change the reader role's attached policy and then assume that role. The first permission changes what the role may do; the second activates that changed authority. Together they gave the analyst IAM user creation and deletion, which the analyst's direct permissions did not allow. The effective final principal was the named assumed-role session, with demonstrated authority bounded to the IAM operations above and further limited by the organization SCP.

## Source note

The event IDs and CloudTrail object path above are also listed in `7-audit_trail.md`. The later lab rerun using session `task2-proof-20261129192632` and user `task2proof1926321192` succeeded in CLI output but did not appear in the workstation's trail search; it is not used as proof for this chain. `latchkey-export` failed in that later run because its configured interpreter was not executable, and the system Python run could not import `ashford_common`.
