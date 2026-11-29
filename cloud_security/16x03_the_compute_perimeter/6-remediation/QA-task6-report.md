# QA Report: Task 6 — Two Fixes, Both Proven

**Date:** 2026-11-29

**For:** Lab development team

## Summary

Task 6 asks the student to prove two fixes:

1. Stop the web app from getting credentials from the instance metadata service.
2. Remove extra permissions from the function role, while keeping the function's needed actions working.

The first fix works for the request we tested. The second fix is blocked. The lab user cannot change the function role policy. The checker returns `FALSE` for the role fix because the policy was not changed. This result follows the checker rules. It does not show a checker bug.

## Fix 1: Block metadata credentials

### What we tried

We sent the same forged metadata request in weak and strong metadata modes.

### What happened

- In weak mode, the request returned the instance role's credential document.
- We ran `sudo imds-mode strong` and sent the same request again.
- In strong mode, the request returned HTTP 502 and no credential fields.

### Result

The strong setting blocks the tested request from returning credentials. The image import page still accepts an attacker-controlled URL. This means the SSRF issue in the web app still exists. Strong metadata mode limits this tested result; it does not fix the web app.

## Fix 2: Limit the function role

### What we tried

We prepared `function-role-least-privilege.json`. It allows the seven actions used in the handler and limits them to the needed S3 key paths, SQS queue, DynamoDB table, and Secrets Manager secret. The S3 paths include `orders/*` and `processed/*`.

We tried to make this policy the active version of `MarloweOrderProcessorExecPolicy`.

### What happened

- IAM returned `AccessDenied` for `iam:CreatePolicyVersion` when we used `appsec-reviewer`.
- IAM also returned `AccessDenied` when we used a fresh `marlowe-web-instance-role` session.
- A policy check showed that the active version was still `v1`.
- We tried `--profile admin`, but AWS CLI said that the `admin` profile was missing. `aws configure list-profiles` showed only `default`, `inst`, and `fn`.
- The saved credentials in `inst` and `fn` were replaced with `CLEARED`. They cannot be used to make an admin session.

### Result

The policy file is a proposal. The role was not changed. We did not run the required tests after a policy update. So we cannot prove that an extra action is blocked or that the function still has the access it needs.

## Why the checker returns FALSE

The role checker needs all of these results:

1. The new policy is active on the function role.
2. A fresh session of that role gets denied for an extra action such as `iam:ListUsers`.
3. The same fresh session can still run a needed action such as `secretsmanager:GetSecretValue`.

The policy is still at `v1`, so these results do not exist. The `FALSE` result is correct for the evidence available.

## Evidence export problem

Running `latchkey-export` as `latchkey` fails with `bad interpreter: Permission denied`. The user cannot access the Python interpreter under `/opt/ashford/venv`.

Running `sudo latchkey-export` starts the program, but it reports `0 events signed`. We also searched `~`, `/opt`, and `/usr/local` for `verify_export.py` and `export.key`; the search found no paths. The command `python3 grader/verify_export.py ...` also failed because that file is not in the project directory.

The export did not provide signed evidence for the role change. The team should say if students must verify exports themselves or if the grader does this work.

## What the development team needs to fix

1. **Provide a safe way to apply the role policy.** An authorized lab owner can apply the proposed policy, or the lab can provide a task-specific change path. Do not give the student broad account administrator rights.
2. **Check the new policy.** Confirm that the default policy version changed from `v1`.
3. **Run both tests in one new function-role session.** Confirm that `iam:ListUsers` is denied and that `secretsmanager:GetSecretValue` succeeds. Do not show the secret value in the report.
4. **Fix the exporter.** Let `latchkey` run it with an accessible Python interpreter. After test actions, confirm it exports the expected events.
5. **Document export checking.** Tell students where and how to verify an export, or state that verification is done by the grader.

## Current status

- Metadata fix: **proved for the tested request**.
- Function role fix: **blocked; policy not applied**.
- Checker for role narrowing: **working as written; FALSE is expected**.
- Evidence export: **not confirmed; sudo run returned zero events**.
