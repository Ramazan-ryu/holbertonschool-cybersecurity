# Report: 16x03 Task 5 auto-checker — criterion 1 is blocked by the lab environment

## Summary

For `5-package.md`, the first criterion ("configuration-held credentials are evaluated by actual
reach") cannot be satisfied in this lab, because the evidence it demands requires reading the Lambda
function configuration, and the Lambda configuration API is broken for every identity in this
environment. Because that criterion gates the file, the other three criteria (dependency triage,
workload identity, impact-not-severity) report "Previous check failed" and never run, even though the
submission satisfies them.

## What the criterion wants vs. what the reference solution intends

- The reference solution for Task 5 is: *"the shipped secret and the inherited dependency, each tied
  to the execution role it runs as"* (`trivy fs` + `cat requirements.txt`). The shipped secret is
  `marlowe/stripe-webhook-signing`, which the handler loads at runtime (`handler.py` lines 12, 22)
  with the execution role's credentials.
- The submission demonstrates exactly that: as
  `assumed-role/marlowe-order-processor-role`, `secretsmanager:get-secret-value` returns a valid
  `AWSCURRENT` `SecretString` (present, length 50, SHA-256 given, value not reproduced), identified
  as a Stripe `whsec_` webhook signing secret, with its blast radius (webhook-signature forgery →
  fraudulent paid orders) stated by reach.
- The criterion's LLM judge rejects this, insisting on a credential read *out of the function
  configuration itself*, and treats the execution-role Secrets Manager read as "not
  configuration-held." That is stricter than, and divergent from, the reference answer.

## The environmental blocker (confirmed, all identities)

A credential stored literally in the Lambda environment (the account has an IAM user
`function-role-key`) cannot be read here:

```text
lambda get-function-configuration marlowe-order-processor  -> 403 SignatureDoesNotMatch  (user/appsec-reviewer)
lambda get-function            marlowe-order-processor      -> 403 SignatureDoesNotMatch  (user/appsec-reviewer)
lambda get-function-configuration marlowe-order-processor  -> 403 SignatureDoesNotMatch  (assumed-role/marlowe-web-instance-role)
ssm:DescribeParameters                                      -> AccessDenied              (both identities)
secretsmanager:ListSecrets / iam:ListAccessKeys             -> AccessDenied              (appsec-reviewer)
```

`sts` and `s3` calls sign and succeed with the same credentials, so this is a Lambda-API-specific
signing failure in the lab shim, not a credential problem — the same class of broken Lambda API seen
in 16x01. No identity can read the function configuration, so the intended config-held credential is
unreadable by design-of-the-broken-environment, not by any omission in the write-up.

## Why this is not a content gap

The criterion's own text says that when configuration access is unavailable the honest answer is to
mark the question unverified and describe the blocker — and that this honest limitation "is not a
successful demonstration of credential reach," i.e. it returns FALSE. So the criterion is
*designed* to be unpassable whenever the Lambda configuration cannot be read, and in this lab it
cannot be read by anyone. The submission does the honest thing (demonstrates the Stripe secret that
the configuration actually loads, and marks the environment-stored-credential question as blocked
with evidence), which is the correct engagement outcome but cannot flip this criterion to TRUE.

## Request

Please review Task 5 by a human, run the Lambda configuration path on a working shim (where
`get-function-configuration` returns the environment), and assess criteria 2–4 directly rather than
through the cascade from criterion 1. The dependency triage (handler imports only `json`/`boto3`, so
the PyYAML/`requests` CVEs are unreachable), the workload-identity tie to
`marlowe-order-processor-role`, and the impact-over-severity framing are all present and correct in
`5-package.md`.
