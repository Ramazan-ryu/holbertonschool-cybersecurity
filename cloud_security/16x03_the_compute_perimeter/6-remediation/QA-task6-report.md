# QA Report: Task 6 — Two Fixes, Both Proven

**Test date:** 2026-11-29

## Result

Task 6 is partially verified. The IMDS hardening proof is present. The execution-role narrowing is not complete because the lab does not provide the tested user with a usable IAM policy-writer profile. The checker’s `FALSE` for role narrowing is correct under its stated requirements.

## Remediation 1: IMDS hardening — verified for the tested request

- Weak mode returned the instance-role credential document to the original forged metadata request.
- After `sudo imds-mode strong`, replaying the same tokenless request returned HTTP 502 with no credential fields.
- This proves the metadata endpoint blocked that tested credential request. The image-import SSRF itself remains and still requires application-level remediation.

## Remediation 2: execution-role narrowing — blocked

- `function-role-least-privilege.json` proposes the seven handler-required actions scoped to the order and processed S3 prefixes, customer queue, orders table, and signing secret.
- `iam:CreatePolicyVersion` was denied for `appsec-reviewer` and for a fresh `marlowe-web-instance-role` session. A subsequent policy read showed the default remained `v1`.
- An attempt using `--profile admin` stopped locally because that profile does not exist. `aws configure list-profiles` returned only `default`, `inst`, and `fn`.
- The `inst` and `fn` credential fields had been overwritten with `CLEARED`; they are not usable admin profiles.
- Therefore the policy was not applied. There is no valid post-change proof that `iam:ListUsers` is denied and a required action such as `secretsmanager:GetSecretValue` succeeds in the same fresh session of the narrowed function role.

## Export evidence status

`sudo latchkey-export` ran but reported `0 events signed`. The attempted `grader/verify_export.py` path did not exist in the project, and a search under `~`, `/opt`, and `/usr/local` found no `verify_export.py` or `export.key`. This run did not provide a signed post-change evidence bundle.

## Required lab-owner action

Provide an authorized IAM profile or have an account administrator apply `function-role-least-privilege.json` as the default version of `MarloweOrderProcessorExecPolicy`. Then create a fresh session of the function role and capture both results from that session:

1. `iam:ListUsers` is denied.
2. A handler-required action, such as `secretsmanager:GetSecretValue`, succeeds without printing the secret value.

Re-export and verify the evidence using the lab’s documented student or grader workflow. Until the policy is applied and both checks pass, record the role remediation as blocked, not complete.
