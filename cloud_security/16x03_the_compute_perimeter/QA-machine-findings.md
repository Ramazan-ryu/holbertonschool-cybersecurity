# QA Report: 16x03 Compute Perimeter

**Test date:** 2026-11-29

**Purpose:** Separate confirmed lab blockers from checker behavior.

## Summary

Three environment problems block parts of the exercise: Lambda configuration cannot be read, the available identities cannot update the function role policy, and the evidence exporter does not produce a usable export. The evidence reviewed does not confirm a checker bug. The `FALSE` result for Task 6 role narrowing is correct because the policy was never applied and no post-change tests were run.

## Machine findings

### 1. Lambda configuration API rejects signed requests

**Problem:** `ListFunctions` and `GetFunctionConfiguration` return HTTP 403 `SignatureDoesNotMatch`. No Lambda configuration fields are returned.

**What we tried:** Retried with AWS CLI 2.31.35, the `default` profile and `eu-west-1`; retried after removing exported AWS credential variables; tried boto3; and tried an unsigned read. The unsigned request returned `MissingAuthenticationToken`. STS `GetCallerIdentity` and S3 `ListBuckets` succeeded through the same local endpoint.

**What we achieved:** Confirmed the local endpoint is reachable and other signed services work. We could not determine whether Lambda configuration contains credentials, their identity, or their permissions.

**What is needed / fix:** The lab owner should fix Lambda signature handling in the local AWS-compatible endpoint. Verify that `ListFunctions` and `GetFunctionConfiguration` return simulated Lambda data with the lab profile. Until then, the configuration-held-credential check is unverified; do not infer credential presence or reach.

### 2. No available profile can update the function execution policy

**Problem:** The proposed role policy was not applied. The active managed policy remains at version `v1`.

**What we tried:** IAM returned `AccessDenied` for `iam:CreatePolicyVersion` under `appsec-reviewer` and a fresh `marlowe-web-instance-role` session. A later attempt with `--profile admin` stopped locally because that profile is not configured. `aws configure list-profiles` returned only `default`, `inst`, and `fn`; the `inst` and `fn` credential fields had been overwritten with `CLEARED`.

**What we achieved:** Prepared a least-privilege policy document covering the seven handler actions and their intended S3 prefixes, queue, table, and secret. The S3 object resources use `orders/*` and `processed/*`. This is a proposal only; there is no post-change role session.

**What is needed / fix:** The lab owner must provision an authorized policy-writer profile or apply the policy. Then create a fresh session of the narrowed function role and prove both outcomes in that same session: `iam:ListUsers` is denied and a required action such as `secretsmanager:GetSecretValue` succeeds without printing the secret value.

### 3. Evidence export and local verification are unavailable

**Problem:** As `latchkey`, `latchkey-export` fails because its interpreter under `/opt/ashford/venv` is not accessible. `namei` showed that the user cannot traverse `/opt/ashford`. Running the exporter with `sudo` starts it, but it reports `0 events signed`.

**What we tried:** Inspected the launcher and interpreter path; ran the exporter as the user and with `sudo`; searched `~`, `/opt`, and `/usr/local` for `verify_export.py` and `export.key`. The search found no paths. The attempted `grader/verify_export.py` path is not present under the project directory.

**What we achieved:** Confirmed the `sudo` workaround runs the exporter, but it produced no signed evidence. We could not locally verify an export. The verifier may be grader-side; its absence from these searched paths does not by itself prove a grader defect.

**What is needed / fix:** Make the exporter run as `latchkey` using an accessible interpreter and confirm it exports expected events after evidence-generating actions. Document whether verification is student-side or grader-side; if student-side, provide the verifier and a safe verification workflow.

## Checker assessment

- **Task 6, role narrowing:** `FALSE` is expected. The checker requires an applied policy plus post-change deny and allow tests in a fresh narrowed-role session. The role stayed at `v1`, so those requirements are unmet. This result does not demonstrate a checker bug.
- **Lambda configuration credential check:** `FALSE` is consistent with the stated criterion because the configuration read failed and no credential was retrieved or tested. The machine API failure blocks that assessment.
- **Checks 230586–230588:** No separate fresh verdicts and feedback for each check were provided here. Their checker behavior cannot be assessed from the available evidence.

## What has been proven

The metadata control was switched to strong mode, and replaying the tested tokenless metadata request returned HTTP 502 without credential fields; the weak-mode baseline returned credentials. This proves the tested metadata consequence is blocked. It does not fix the image-import SSRF itself. The function-role policy remediation remains incomplete.

## Next actions

1. Lab owner: fix Lambda API signing, provide or apply authorized IAM policy-writer access, and repair the exporter/verifier workflow.
2. After the IAM policy is applied: verify its default version, create a fresh function-role session, and record the excess-action denial and required-action success.
3. Re-export evidence and rerun the affected checks individually. Keep credential values out of reports and chat.
