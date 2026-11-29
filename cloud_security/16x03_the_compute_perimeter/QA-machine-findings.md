# QA Report: 16x03 Compute Perimeter Lab Blockers

**Test date:** 2026-11-29

**Summary:** Three confirmed environment issues block parts of evidence collection and remediation.

## 1. Lambda API requests fail

**Problem:** `ListFunctions` and `GetFunctionConfiguration` return `403 SignatureDoesNotMatch`. No Lambda configuration data is returned.

**What we tried:**

- Retried with AWS CLI 2.31.35, the `default` profile, and region `eu-west-1`.
- Retried with exported AWS credential variables removed and through boto3.
- Tried an unsigned request; it returned `MissingAuthenticationToken`.
- Tested STS and S3 through the same endpoint; both responded successfully.

**Impact:** We cannot verify whether the function configuration contains credentials, validate them, identify their principal, or test their access. A checker requiring demonstrated credential reach cannot receive the required evidence while the machine is in this state. The `FALSE` result alone does not prove a checker bug.

**Fix:** Correct Lambda request-signature handling in the local endpoint, then verify that `ListFunctions` and `GetFunctionConfiguration` return data using the `default` profile.

## 2. Evidence export and local verification are unavailable to the student

**Problem:** As `latchkey`, `latchkey-export` exits with `bad interpreter: Permission denied`. Running it with `sudo` starts the exporter, but it reports `0 events signed`.

**What we tried:** Inspected the launcher and ran `namei -l /opt/ashford/venv/bin/python`. The `latchkey` user cannot traverse `/opt/ashford` (`drwxr-x--- root ashford-svc`). Then ran `sudo latchkey-export`; it completed with zero signed events. We searched `~`, `/opt`, and `/usr/local` for `verify_export.py` and `export.key`; the search returned no paths.

**Impact:** The student cannot run the exporter unprivileged. The sudo workaround produced no signed evidence, and no local verifier or key was found in the searched locations. The attempted `python3 grader/verify_export.py ...` path does not exist under the project directory. The verifier may be grader-side; its absence from the searched locations alone does not establish a grader defect.

**Fix:** Make the exporter run as `latchkey` with an accessible interpreter and verify that it exports expected events after evidence-generating actions. Clarify whether verification is student-side or grader-side; if student-side, provide the verifier and verification key at a documented path without exposing a signing secret.

## 3. Available lab identities cannot update the function policy

**Problem:** `iam:CreatePolicyVersion` was denied for `appsec-reviewer` and for a fresh `marlowe-web-instance-role` session. A subsequent `GetPolicy` check showed the default policy version was still `v1`.

**What we tried:** Submitted the proposed least-privilege policy for the function role, then retried the update from the instance-role session. Both attempts were denied; the policy was not changed. The instance profile had a stale token during one attempt, but refreshing the session did not grant the missing IAM permission.

**Impact:** Task 6 requires proving both a previously allowed excess action is denied and a code-required action still succeeds after the policy change. Since the policy was not applied, neither is a valid post-change test. The role-narrowing checker correctly returns `FALSE`; this result does not show a checker defect.

**Fix:** A lab owner or authorized IAM administrator must apply the proposed policy to the execution role. Then create a fresh role session and verify that `iam:ListUsers` is denied and a required action such as `secretsmanager:GetSecretValue` succeeds. Keep the two results tied to that same fresh post-change session.

## Other attempts and findings

- The `inst` and `fn` profiles initially lacked the lab endpoint and region, so some requests went to public AWS endpoints and failed. After setting endpoint `http://127.0.0.1:4566` and region `eu-west-1`, AssumeRole and read-only role checks succeeded. This was a profile configuration issue, not a separate machine defect.
- Tested the SSRF path to IMDS and the strong/weak metadata modes. After testing, ran `sudo marlowe-reset`; the machine reported that the estate was restored and activity cleared.
- Temporary credentials were exposed in the conversation. Their values are omitted here; credential files were deleted, and the `inst` and `fn` profile fields were overwritten with the placeholder `CLEARED`.
- The Lambda API issue directly blocks only the criterion that requires inspecting Lambda-held credentials and proving their reach. It does not automatically invalidate other criteria or their evidence.
- Checks 230586–230588 need individual verdicts against their own criteria and submitted evidence. The evidence provided here does not include fresh individual verdicts for them, so no checker defect is confirmed. The exporter issue blocks unprivileged export; the sudo run returned zero events and did not validate the bundle.
- For Task 6, the IMDSv2 change has a before-and-after result for the tested metadata request. The role-narrowing change remains blocked until an authorized writer applies it and both post-change checks pass.
