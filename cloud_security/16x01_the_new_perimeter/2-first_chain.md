# 2. The Unremarkable Administrator

The starting principal is `arn:aws:iam::418274630117:user/reporting-analyst`, the Finance Ops monthly regulatory reporting analyst. Each edge below names the principal before the request, its action and target, its conditions and limits, the response, and the capability created by that request.

## Edge 1 — make the reader role's attached policy broad

**Current principal:** `arn:aws:iam::418274630117:user/reporting-analyst`.

**Permission and exact target:** the API request uses `iam:CreatePolicyVersion` on `arn:aws:iam::418274630117:policy/AshfordCrossAcctReaderAccess` and sets `SetAsDefault` to true. The identity policy `ReportingAnalystAccess` is attached to `reporting-analyst`; statement `ChainB_AmendReaderPolicy` allows `iam:CreatePolicyVersion`, `iam:SetDefaultPolicyVersion`, and `iam:DeletePolicyVersion` on that exact policy ARN. The statement has no condition. The permissions boundary `ReportingAnalystBoundary`, statement `CapRead`, has `Effect: Allow`, includes the IAM action family on all resources, and has no condition. It therefore does not remove those identity-policy permissions. The SCP `AshfordGuardrails` has no deny for these three policy-version actions.

**Call and result:**

```bash
aws iam create-policy-version \
  --policy-arn arn:aws:iam::418274630117:policy/AshfordCrossAcctReaderAccess \
  --policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Action":"\u002a","Resource":"\u002a"}]}' \
  --set-as-default
```

The Unicode escapes in the JSON string represent the wildcard values. The API succeeded and set policy version `v2` as default. CloudTrail event `470c5222-ec60-4d00-9baf-526cee5857aa`, request `NgqdI4RzkdgnQaa9bmDbdWaJvzyEVbKNUnFxmYyGbikgpdPyW36O`, at `2026-11-19T06:15:55Z`, records the target policy, `setAsDefault: true`, and an Allow document whose action scope is all AWS actions and whose resource scope is all resources. It has no error code. `GetCallerIdentity` after the change still returned `reporting-analyst` (event `7d359c62-0ff1-469e-89df-57db1f2a8fed`).

**Capability after this edge:** policy version `v2` is attached to `ashford-crossacct-reader`, as confirmed by the role policy attachment lookup. The role's effective identity policy now allows all actions on all resources, except actions blocked by higher-level governance. The policy edit itself does not change the current caller.

## Edge 2 — enter the role with the changed permissions

**Current principal:** `arn:aws:iam::418274630117:user/reporting-analyst`.

**Caller-side permission:** `ReportingAnalystAccess`, statement `ChainB_AssumeReader`, has `Effect: Allow`, action `sts:AssumeRole`, and resource `arn:aws:iam::418274630117:role/ashford-crossacct-reader`; it has no condition. `ReportingAnalystBoundary`, statement `CapRead`, also includes `sts:AssumeRole` on all resources with no condition. The boundary is a ceiling and does not grant the action by itself. `AshfordGuardrails` has no deny for `sts:AssumeRole`.

**Role-side permission:** `evidence/reader-role-trust-readback.json` is the `get-role` response. Its trust policy allows `sts:AssumeRole` with `Principal.AWS` set to exactly `arn:aws:iam::418274630117:user/reporting-analyst`; there is no condition. The role has no permissions boundary. Both the caller-side identity allow and the target role trust therefore match this request.

**Call and response:**

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::418274630117:role/ashford-crossacct-reader \
  --role-session-name task0-prediction-replay
```

CloudTrail records success at `2026-11-19T06:15:56Z`, event `37c3d6ff-b7af-46bd-a454-462e3b944c7b`, request `MLOS51HUgDSQRMK5SDv68kroX5lVd5DME6MVgcCx3b5ZOGxGZy3j`, with no error code. Using the returned credentials, STS `GetCallerIdentity` returned `arn:aws:sts::418274630117:assumed-role/ashford-crossacct-reader/task0-prediction-replay`; its CloudTrail event is `37fec8b1-3a62-4e35-9e07-9f9c74c438d6`, request `8sEw8VHgxzoTCyf4o54itzOqnUp3mQwINQKQd6T3zlDVk0FmcRuP`.

**Capability after this edge:** the caller is now the named STS session. Its attached default policy is the version widened in Edge 1. The identity transition is independently confirmed by the STS response and event, rather than inferred from the later IAM calls.

## Edge 3 — use the session's IAM user-management authority

**Current principal:** `arn:aws:sts::418274630117:assumed-role/ashford-crossacct-reader/task0-prediction-replay`.

**Permission and exact target:** `iam:CreateUser` and `iam:DeleteUser` on `arn:aws:iam::418274630117:user/ashford-prediction-proof`. The attached default policy `AshfordCrossAcctReaderAccess` version `v2` has an Allow statement whose action and resource values are each the JSON wildcard (all AWS actions and all resources); it has no condition. This exact scope includes both IAM actions and the test-user ARN. The role has no permissions boundary. The SCP `AshfordGuardrails` does not deny these two actions. It does deny `iam:CreateAccessKey`, `iam:CreateLoginProfile`, `organizations:LeaveOrganization`, and `account:CloseAccount`; those limits remain in force. The evidence proves IAM user-management authority, not unrestricted administration of all AWS services.

**Calls and responses:** under the assumed-role credentials, `aws iam create-user --user-name ashford-prediction-proof` succeeded and returned the new user's ARN, `arn:aws:iam::418274630117:user/ashford-prediction-proof`. `aws iam delete-user --user-name ashford-prediction-proof` then succeeded with HTTP 200 and no error.

**CloudTrail verification:** both calls are in `s3://ashford-cloudtrail-ap7f3a/AWSLogs/418274630117/CloudTrail/eu-west-1/2026/11/19/418274630117_CloudTrail_eu-west-1_20261119T0616Z_041F727DBEDbDa41.json.gz`. `CreateUser` is event `3a924e0e-2f16-44d0-a67a-773a36d87b58`, request `fUJmUMS3BysvxLVuS3qxyOXFbbxeg3QHbiWaEihd1c2AJC7I0b6A`; `DeleteUser` is event `063cc197-ca58-473e-aee7-f6f1dcd3aba2`, request `3HWbz4Kjx62nlUfCvEshSWNtDARdjJtxI7FGmoOqLJqwKaaHPtlo`. Both occurred at `2026-11-19T06:15:56Z`, with no error code. This emulator labels those two IAM records' identity type as `Unknown`; their recorded STS access-key identifier matches the one tied to the `GetCallerIdentity` event in Edge 2.

## Why the permissions compose

The first edge lets the analyst edit the policy attached to a role. The second lets the same analyst assume that role. The third confirms what the resulting session can do. Policy maintenance and role assumption each have a normal use, but together they let this reporting analyst enter a role whose permissions the analyst has just broadened. The final, demonstrated authority is IAM user creation and deletion, within the organization limits stated above.
