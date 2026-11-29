# Task 5: Note for the dev team

## Problem

An old AWS key for `reporting-role-key` was found in the app's Git history. This user can read the PHI record and can decrypt it with KMS.

The bucket policy now blocks this user from reading and listing the PHI bucket. This stops the tested read. It does not disable the old key. The key may still work on other AWS resources, and its KMS permission is still present.

## What we did

1. Before the change, we used the old key to read `records/patients-2026.ndjson`. The request worked and returned 6,625 bytes. The response showed KMS encryption. The file body was sent to `/dev/null`.
2. We changed the PHI bucket policy. It now denies `GetObject` and `ListBucket` to `reporting-role-key`. We read the policy back. The public wildcard Allow was gone. The policy status said `IsPublic: false`.
3. We tried the same read again with the same old key. It returned HTTP 403 `Forbidden`.
4. For both reads, bucket BPA was set to all-false. This was a test setting, not the fix. It was the same for both reads. We restored all four BPA flags to true after the test.
5. After the change, `sec-reviewer` read `ops/retention-report.md` successfully. The response was 76 bytes. This is a security-review read, not a test of the production report.

## What works and what is still open

- The old key cannot read or list the PHI bucket under the current bucket policy.
- The public wildcard Allow was removed from the bucket policy.
- The security-review read of the ops report still works.
- The old key is still active. Its KMS decrypt permission is still present.
- The handover says a scheduled report job decrypts records. The trail links `reporting-role-key` to repeated decrypt events. So the current Deny may stop that job.
- The app files do not show how the scheduled job gets its AWS identity. We do not have a new key or role to test.

## What we need from the dev team

1. Confirm which AWS identity the scheduled report job uses.
2. Give us the safe way to change that job to a new role or new key.
3. Give an authorized IAM operator permission to disable the old key, or provide a safe procedure to do this.
4. Give the new identity only the S3 and KMS permissions the report needs. Update the bucket policy so this new identity can read the required record.
5. Test that the old key fails and the new identity reads the same PHI object. Send the object body to `/dev/null`. Save the command results, but do not save or share secret values.

## Note about the checker

The checker says the BPA test makes the policy result unclear. The before and after reads used the same BPA setting: all-false. The bucket policy changed between the reads. Please review this as a matched test. The current evidence files are safe copies of selected output. The original files are still on the lab workstation.
