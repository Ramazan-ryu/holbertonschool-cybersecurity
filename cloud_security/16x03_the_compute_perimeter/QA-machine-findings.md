# QA Report: 16x03 Compute Perimeter Lab Blockers

**Test date:** 2026-11-29

**Summary:** Two confirmed machine issues prevent collecting and submitting some required evidence.

## 1. Lambda API requests fail

**Problem:** `ListFunctions` and `GetFunctionConfiguration` return `403 SignatureDoesNotMatch`. No Lambda configuration data is returned.

**What we tried:**

- Retried with AWS CLI 2.31.35, the `default` profile, and region `eu-west-1`.
- Retried with exported AWS credential variables removed and through boto3.
- Tried an unsigned request; it returned `MissingAuthenticationToken`.
- Tested STS and S3 through the same endpoint; both responded successfully.

**Impact:** We cannot verify whether the function configuration contains credentials, validate them, identify their principal, or test their access. A checker requiring demonstrated credential reach cannot receive the required evidence while the machine is in this state. The `FALSE` result alone does not prove a checker bug.

**Fix:** Correct Lambda request-signature handling in the local endpoint, then verify that `ListFunctions` and `GetFunctionConfiguration` return data using the `default` profile.

## 2. Evidence exporter will not start

**Problem:** `latchkey-export` exits with `bad interpreter: Permission denied`.

**What we tried:** Inspected the launcher and ran `namei -l /opt/ashford/venv/bin/python`. The `latchkey` user cannot traverse `/opt/ashford` (`drwxr-x--- root ashford-svc`).

**Impact:** The documented command cannot generate the evidence bundle.

**Fix:** Grant the lab user access to the interpreter and its parent directories, or point the launcher to a Python interpreter the user can access.

## Other attempts and findings

- The `inst` and `fn` profiles initially lacked the lab endpoint and region, so some requests went to public AWS endpoints and failed. After setting endpoint `http://127.0.0.1:4566` and region `eu-west-1`, AssumeRole and read-only role checks succeeded. This was a profile configuration issue, not a separate machine defect.
- Tested the SSRF path to IMDS and the strong/weak metadata modes. After testing, ran `sudo marlowe-reset`; the machine reported that the estate was restored and activity cleared.
- Temporary credentials were exposed in the conversation. Their values are omitted here; credential files were deleted, and the `inst` and `fn` profile fields were overwritten with the placeholder `CLEARED`.
- The Lambda API issue directly blocks only the criterion that requires inspecting Lambda-held credentials and proving their reach. It does not automatically invalidate other criteria or their evidence.
- Checks 230586–230588 need individual verdicts against their own criteria and submitted evidence. The evidence provided here does not include fresh individual verdicts for them, so no checker defect is confirmed. The exporter issue blocks the documented evidence-bundle command; it does not by itself establish that the checker is faulty.
