# Task 5 blocker report for the dev team

## Problem

The current remediation is a bucket-policy Deny for `arn:aws:iam::734112396500:user/reporting-role-key` on `s3:GetObject` and `s3:ListBucket` for `alderbrook-phi-records-ab7f3a`.

This stops that principal from reading or listing this PHI bucket. It does not revoke the exposed access key or remove the user's KMS `kms:Decrypt` permission. The automated check expects the old key to be revoked and the legitimate reporting job to keep working with a safe replacement.

## What we tried

- Read the PHI policy before the change. It contained the public `LegacyClinicSync` wildcard `Allow`.
- Applied the bucket-policy Deny as `sec-reviewer` and read the policy back. The two Deny statements were present and `get-bucket-policy-status` returned `IsPublic: false`.
- Tested the same historical reporting credential against `records/patients-2026.ndjson` before and after the policy change. The before request succeeded with 6,625 bytes and SSE-KMS key `alias/alderbrook-phi`. The after request returned HTTP 403 `Forbidden` (AWS CLI exit status 254).
- For the before and after object requests, bucket BPA was set to all-false. This was a test condition to check the policy without BPA masking access; the same flags were used for both requests. BPA was restored to all-true afterward. The shim's BPA read-back returns HTTP 500.
- Tested `sec-reviewer` reading `alderbrook-ops-ab7f3a/ops/retention-report.md` after the policy change. The request succeeded and returned 76 bytes. Handover documents this identity as the read-only security-review identity; this is not proof that production reporting works.
- Searched the app, handover, and local CloudTrail files. The handover says the reporting job decrypts records on a schedule. Historical `REPORTING_AWS_*` credentials resolve to `reporting-role-key`, and the trail has recurring successful decrypts by that principal. The deployed job configuration is not present. A post-change app `ListBuckets` test returned `AccessDenied`; no historical matching event was found, so it does not prove the reporting job's required operation or the cause of that refusal.

## What we achieved

- Removed the wildcard `Allow` from the live PHI bucket policy and confirmed that the policy is no longer classified as public.
- Demonstrated that the same reporting principal's PHI object read succeeds before the policy change and is refused afterward while BPA is set to the same test state.
- Confirmed that a separate authorized security-review read still works after the PHI policy change.

The bucket-policy Deny is immediate containment. The historical credential remains active, and the reporting job is likely interrupted. We have not proved production reporting continuity.

## Why the task is blocked

The workspace has no deployed reporting-job configuration, replacement credential, or confirmed IAM rotation procedure. The available CLI session is `sec-reviewer`; no key rotation or new reporting identity has been applied. We cannot safely claim that the old key is revoked or that production reporting works.

The evidence files in this repository are selected-field transcriptions from the lab outputs and local audit archive. The original lab files remain on the lab workstation. The checker reads `README.md` and `phi-records-policy.json`, not the evidence directory, so it cannot inspect those files directly.

## What the dev team needs to provide

1. Confirm the deployed reporting job's identity and how it receives AWS credentials.
2. Provide an authorized IAM operator or a safe lab procedure to migrate the job to a dedicated least-privilege role, or rotate the old key and update the job's secret store.
3. Ensure the replacement identity has only the required PHI `s3:GetObject`/`s3:ListBucket` access and KMS decrypt access. Update the bucket policy to name that replacement identity; the current Deny also blocks `reporting-role-key` if only its access key is rotated.
4. Disable or delete the exposed old access key after the job uses the replacement.
5. Capture raw, secret-free evidence: old key status before/after, `GetCallerIdentity` for the replacement, successful replacement `GetObject` to `/dev/null` with encryption metadata, and a failed request using the old key. Keep the secret value out of logs and report files.

## Checker change requested

The checker should distinguish an applied bucket-policy containment test from credential rotation. For the containment result, it should accept the matched before/after read test when BPA is held at the same all-false setting for both requests and the live policy read-back shows the matching Deny. For the final credential-remediation result, it should require the replacement workflow and old-key revocation evidence listed above. It should read the evidence artifacts or accept the raw command/API outputs included in the report.
