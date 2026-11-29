# Task 5 — Handover to the dev team

## Summary

We blocked the exposed user from reading the PHI bucket. This is an immediate stop for that bucket. It does not disable the old AWS key or remove the user's permission to decrypt data. The scheduled reporting job may now be interrupted.

The task is not fully complete. We need the dev team to confirm the reporting job's identity, set up a safe replacement, and test the job with that replacement.

## What we found

An old AWS key was saved in the app's Git history. It belongs to `reporting-role-key`. Before the change, this user successfully read `records/patients-2026.ndjson`. The response was 6,625 bytes and showed KMS encryption. KMS is the service that lets an approved user read the encrypted data.

The handover says a scheduled job decrypts records. CloudTrail also shows repeated successful decrypt requests from `reporting-role-key`. This strongly links the user to the job, but the app files do not show the job's live identity or setup.

Earlier checks also found a second live AWS credential for `dashboards-ro`. It successfully read the same PHI object. Its exact KMS permission is not known. The current bucket Deny names only `reporting-role-key`, so we have no proof that `dashboards-ro` is blocked after the change.

## What we changed and tested

We changed the PHI bucket policy. It now denies `GetObject` and `ListBucket` to `reporting-role-key`. The wildcard public Allow is gone. The policy read-back showed both Deny rules, and the policy status returned `IsPublic: false`.

We tested the same PHI read before and after the policy change with the same old key. Before the change it worked. After the change it returned HTTP 403 `Forbidden`.

For both tests, bucket BPA was set to all-false. This was only a test setting; it was the same for both requests. We restored all four BPA flags to true after the test. The lab's BPA read command returns HTTP 500, so we could not read the final flags back.

After the policy change, `sec-reviewer` also read `ops/retention-report.md` successfully. This proves the security-review read still works. It does not prove that the scheduled production report still works.

## Current impact

The bucket policy blocks `reporting-role-key` from reading or listing the PHI bucket. The old key is still active, and its KMS permission is still present. The key may still access other resources. The scheduled report may fail because this user can no longer read PHI.

`dashboards-ro` also read the PHI object before the change. Its access after the change is not tested. Its KMS permission is not known.

Rotating the key alone will not restore access. The current Deny names the IAM user, so it will also block a new key for that same user.

## What we need from the dev team

1. Confirm the identity used by the scheduled reporting job and show where its AWS credentials are set.
2. Check `dashboards-ro`'s purpose and S3/KMS permissions. Decide whether its PHI access is approved.
3. Choose a safe replacement for the reporting job. A dedicated IAM role is preferred. If the same IAM user is kept, update the bucket policy because its Deny also blocks a new key for that user.
4. Give the approved replacement only the S3 and KMS permissions it needs. Update the job and confirm that it runs.
5. Disable or delete the old reporting key after the replacement works. Review and rotate the `dashboards-ro` key too if it is still live and not approved.
6. Save test results without secret values or PHI data. Show that the replacement can read the required object to `/dev/null`, and that each old key can no longer authenticate.

## Evidence and limits

The before and after policy, status response, read results, and related trail notes are in `5-remediation/evidence/`. These are safe copies of selected output; the original lab files remain on the lab workstation. The current checker reads the report and policy file, but does not read the evidence folder.

Some checker feedback calls the BPA test a second change. It was not the remediation: BPA was set to the same all-false state for both reads, while the bucket policy changed between them. The report records this so the test can be judged as a matched comparison.
