# QA Report: Task 5 — Package and Function Configuration

**Date:** 2026-11-29

**For:** Lab development team

## Summary

Task 5 is partly complete. The package scan and handler review are documented. The role access tests are also documented as separate sessions. But the Lambda configuration could not be read. We cannot say if it contains credentials, who they belong to, or what they can access.

The credential-reach checker returns `FALSE` because it requires a real credential from the Lambda configuration and tests with that credential. No configuration data was returned. This result matches the checker rules. It does not prove that the checker is broken.

## Problem 1: Lambda configuration cannot be read

### What we tried

- Called `GetFunctionConfiguration` with the normal AWS profile.
- Repeated with profile `default`, region `eu-west-1`, and AWS credential environment variables removed.
- Repeated the Lambda read through boto3.
- Tried an unsigned Lambda read.
- Tried `ListFunctions` as another Lambda API check.
- Checked STS and S3 through the same local endpoint as controls.

### What happened

- Signed Lambda calls returned HTTP 403 `SignatureDoesNotMatch` before returning data.
- The unsigned call returned `MissingAuthenticationToken`.
- STS `GetCallerIdentity` and S3 `ListBuckets` worked through the same endpoint.
- The package folder showed `handler.py` and `requirements.txt`. That folder listing cannot show Lambda environment variables.

### What we achieved

We confirmed a Lambda API problem in the lab endpoint. We did not learn whether the function has environment variables or credentials. We did not identify or test a credential from the function configuration.

The handler refers to the Secrets Manager name `marlowe/stripe-webhook-signing` and calls `GetSecretValue`. This is a secret name in the application code. It does not prove that the secret value or AWS credentials are stored in Lambda configuration.

### What the team needs to fix

Fix Lambda request-signature handling in the local endpoint. Confirm that `ListFunctions` and `GetFunctionConfiguration` return the simulated function data with the lab profile.

After this fix, read only the needed configuration fields. Do not print or save secret values in student reports. If the configuration contains a credential, test that exact credential with STS `GetCallerIdentity`, then make limited read-only service calls with it. Record the identity and the results without copying credential values.

## Dependency scan and code review

### What we found

The package `requirements.txt` pins:

- `boto3==1.34.69`
- `PyYAML==5.3.1`
- `requests==2.31.0`

Trivy found four vulnerability candidates in the requirements file:

- PyYAML 5.3.1: CVE-2020-14343, CRITICAL. Trivy listed 5.4 as its fixed version.
- requests 2.31.0: CVE-2024-35195, MEDIUM. Trivy listed 2.32.0 as fixed.
- requests 2.31.0: CVE-2024-47081, MEDIUM. Trivy listed 2.32.4 as fixed.
- requests 2.31.0: CVE-2026-25645, MEDIUM. Trivy listed 2.33.0 as fixed.

The scan found the pinned packages in the requirements file. It did not prove that an attacker can run vulnerable code in this function.

### What the handler does

The handler uses boto3 for seven actions: read a secret, receive a queue message, read an S3 order object, read and update a DynamoDB item, write a processed S3 object, and delete the queue message.

The supplied handler does not import PyYAML or call a YAML loader. It reads queue data as JSON. It does not import or call `requests`. The affected PyYAML and requests code paths are not shown in the handler. The scan did not report a boto3 vulnerability.

### What the team should do

Remove PyYAML and requests if the function does not need them. If they are needed in another code path, update them to maintained secure releases and check that path. Treat scanner severity as a package warning, not proof that the function was exploited.

## Function role and possible impact

### What we tested

The `fn-review` and `reach` profiles were separate sessions that assumed `marlowe-order-processor-role`. STS confirmed each role session. Read-only inventory calls succeeded in those sessions, including listing bucket names, secret names, queue URLs, IAM user names, and role names. DynamoDB `ListTables` succeeded with an empty result. The sessions did not read S3 objects, queue messages, or secret values, and did not make writes.

The audit record also shows a successful `GetSecretValue` under a separate assumed-role session named `perimeter-after`. This was not a Lambda invocation and was not a credential obtained from Lambda configuration.

### What this means

If arbitrary code ran inside a Lambda attached to `marlowe-order-processor-role`, it could use that function's temporary role credentials. The separate role sessions show some actions accepted for that role. The Lambda configuration could not be read, so the deployed role attachment is not confirmed. This impact statement is conditional. It does not prove code execution or access to all role permissions.

## Checker result

The configuration-credential check returns `FALSE` because there is no successful Lambda configuration read and no test with a credential taken from that configuration. STS and S3 results from the workstation, or role sessions created separately, do not meet that requirement.

The dependency and role sections provide runtime context, but they do not remove the Lambda configuration blocker. No checker bug is confirmed by the results provided. Review each other checker result on its own evidence.

## Next steps

1. Lab team: fix Lambda API signing and provide a working configuration read.
2. Student: inspect only configuration field names and keep any values private.
3. If a credential is present, test that credential itself with STS and limited read-only calls.
4. Remove unused dependencies or update dependencies used by the function.
5. Keep role-session tests separate from credentials found in Lambda configuration.
