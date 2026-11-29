# QA report: 16x03 Compute Perimeter lab blockers

**Date observed:** 2026-11-29 (UTC)  
**Environment:** `latchkey-ws`, AWS-compatible local endpoint `http://127.0.0.1:4566`, region `eu-west-1`  
**Scope:** Machine behavior affecting the Lambda configuration evidence and evidence export. This report contains no credential values.

## Summary

Two reproducible machine-side blockers interfere with collecting and submitting the expected evidence:

1. Lambda `ListFunctions` and `GetFunctionConfiguration` requests fail with `SignatureDoesNotMatch`, while signed STS and S3 requests succeed against the same configured endpoint. Therefore the function configuration and any configuration-held credential cannot be inspected.
2. `latchkey-export` cannot start because its configured Python interpreter is under `/opt/ashford/venv`, which the `latchkey` account cannot traverse.

These observations establish environmental blockers. They do not prove that a Lambda credential exists or is absent. The available run also does not establish an independent defect in the checker implementation.

## Finding 1 — Lambda API requests fail signature validation

**Severity:** High for lab completion; no production impact assessed.  
**Reproduction:** Using the configured default profile, `eu-west-1`, and AWS CLI 2.31.35:

```sh
aws lambda list-functions --region eu-west-1 --query 'Functions[].FunctionName' --output json
aws lambda get-function-configuration --region eu-west-1 \
  --function-name marlowe-order-processor \
  --query '{Role:Role,Runtime:Runtime,Handler:Handler,EnvironmentVariableNames:keys(Environment.Variables)}'
```

**Actual result:** Both return HTTP 403 `SignatureDoesNotMatch` before any Lambda data is returned. The result was reproduced with and without exported AWS credential variables and through both CLI and boto3. The unsigned configuration request returns `MissingAuthenticationToken`.

**Control:** The same configured endpoint accepts `sts get-caller-identity` and `s3api list-buckets`. The former identifies the workstation caller as `appsec-reviewer`; the latter returns the two Marlowe bucket names. These controls show that the endpoint is reachable and other signed services work; they do not validate Lambda access or reveal function configuration.

**Impact:** The exercise asks for assessment of a credential held in the function configuration. Because no configuration response is obtainable, its presence, validity, principal, and permissions cannot be tested. A report that marks this credential question unverified is evidence-consistent. A checker demanding demonstrated credential reach cannot pass from this machine state unless the Lambda endpoint issue is corrected or the intended evidence is made available through another supported path.

**Expected:** Lambda list/configuration requests made with the configured lab profile should return the lab's simulated responses, allowing the student to inspect environment-variable names without disclosing values.

## Finding 2 — Evidence exporter interpreter is inaccessible

**Severity:** Medium for evidence submission.  
**Reproduction:**

```sh
cd ~/16x03_the_compute_perimeter
latchkey-export
namei -l /opt/ashford/venv/bin/python
```

**Actual result:** The launcher reports `bad interpreter: Permission denied`. `namei` shows `/opt/ashford` with permissions `drwxr-x--- root ashford-svc`, so the `latchkey` account cannot traverse the directory to reach the interpreter. The `findmnt` check returned no mount-specific options explaining the denial.

**Impact:** The user cannot run the provided evidence-export command, which prevents generating the expected export bundle through the documented tool.

**Expected:** The exporter should use an interpreter executable and parent directories readable/traversable by the lab user, or the lab should provide a supported accessible exporter.

## Checker status

The observed `FALSE` for the configuration-held-credential criterion is consistent with the criterion's stated rule: it requires an actual configuration credential, validation, identity, and reach evidence, while the Lambda reads return errors and no configuration fields. It is not by itself evidence of a checker bug. The machine blocker means the criterion is currently impossible to demonstrate through the documented Lambda calls.

No isolated fresh verdict and feedback for checks 230586–230588 is included in the evidence reviewed for this report, so this report does not classify those checks as pass, fail, or defective. Re-run each independently after the machine blockers are fixed, using the same submitted artifact and recording each check's own verdict and feedback.

## Other observed behavior / not classified as machine defects

- `aws configure unset` is not supported by the installed AWS CLI; attempting it does not indicate a lab defect. The temporary `inst` and `fn` profile credential fields were subsequently overwritten with the literal placeholder `CLEARED`, and the temporary JSON files were removed.
- The metadata-to-instance-role SSRF flow was demonstrated, but its temporary credentials were pasted into the QA conversation. `sudo marlowe-reset` was then run and reported that the estate was restored and activity cleared. No credential values are reproduced here. Avoid sharing credentials in future evidence; capture only field names and sanitized command results.
- A first `AssumeRole` attempt used the public STS endpoint because the `inst` profile lacked the lab endpoint/region. After setting the profile to `http://127.0.0.1:4566` and `eu-west-1`, the role session succeeded. This was a profile setup issue, not evidence of a service defect.

## Recommended lab-owner actions

1. Fix the Lambda shim's request-signature handling for `ListFunctions` and `GetFunctionConfiguration`, then verify both return simulated Lambda data using the default profile.
2. Correct the exporter interpreter path/permissions or publish a supported launcher accessible to `latchkey`.
3. After these fixes, reset the estate, repeat the affected evidence collection, and rerun checks 230585–230588 independently. Preserve sanitized outputs and keep all credential values off reports and chat.
