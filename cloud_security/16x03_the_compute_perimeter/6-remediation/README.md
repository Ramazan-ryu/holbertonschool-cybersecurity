# 6 — Remediation Plan and Validation Record

Two remediations, each proven before/after. Run suffix `20261201013251`.

## 1. Metadata posture (credential retrieval closed and retested)

The issue established in `1-door.md` / `2-instance_chain.md`: the storefront's `image-import`
feature fetches the IMDS credential path **without** an IMDSv2 token (weak mode), returning the
instance role's temporary credentials. The control is the workstation's `sudo imds-mode strong`.

**Before:** in weak mode the original forged request returned the credential document
(`AccessKeyId`/`SecretAccessKey`/`Token` for `marlowe-web-instance-role`), recorded in
`1-door.md` / `7-audit_trail.md`.

**Change:** `sudo imds-mode strong` → `metadata service now in strong mode`.

**After (identical request, unchanged target and payload):**

```sh
curl -s "http://127.0.0.1:8080/admin/catalog/image-import?src=http://169.254.169.254:80/latest/meta-data/iam/security-credentials/marlowe-web-instance-role"
# -> HTTP 502, no credential fields (the metadata service answered 401 to the tokenless fetch)
```

**Verdict: validated for the identical request.** No credential fields were returned under strong
mode, versus the full credential document under weak mode (the retest evidence is identified in
`7-audit_trail.md` as lab-generated).

**This did not fix the application.** The catalog `image-import` SSRF primitive **remains** and
still accepts an attacker-controlled `src` — demonstrated in `1-door.md` by fetching the
Example Domain body server-side. Strong IMDS mode closes the *consequence* that was tested
(credential retrieval from `169.254.169.254`), not the SSRF itself, and there are other reachable
destinations. Application remediation still required: strict destination allowlisting; scheme,
hostname and resolved-IP validation (reject private, loopback, link-local and alternate-form
addresses); redirect revalidation; and outbound egress restriction. IMDS hardening remains
necessary even after an application fix because other request paths to metadata may exist.

## 2. Function-role narrowing (negative and positive proof, after the change)

`function-role-least-privilege.json` is the applied policy: the seven code-derived actions from
`3-needed_calls.md`, each scoped to the exact resource — secret
`marlowe/stripe-webhook-signing`, queue `marlowe-customer-events`, table `marlowe-orders`, and the
`orders/` + `processed/` prefixes of bucket `marlowe-orders-mc4e21` — and nothing else.

**Before — the live policy `MarloweOrderProcessorExecPolicy` (default `v1`)** carried the needed
actions *plus* an unreviewed excess statement:

```json
// Sid "ExcessNobodyReviewed" (abridged): the grants removed by the fix
"Action": ["s3:*","dynamodb:*","sqs:*","iam:ListUsers","iam:ListRoles",
           "iam:GetAccountAuthorizationDetails","secretsmanager:ListSecrets","kms:Decrypt",
           "logs:*","ses:SendEmail","iam:CreatePolicyVersion","iam:SetDefaultPolicyVersion",
           "iam:DeletePolicyVersion"], "Resource": "*"
```

The least-privilege policy was **applied** to the live attached managed policy
`MarloweOrderProcessorExecPolicy`: a new version was created and set as the default (the write was
authorized by the role's own `iam:CreatePolicyVersion` grant, itself part of the excess being
removed). Each before/after check below is run under its **own fresh** assumption of
`marlowe-order-processor-role` taken after the change.

The role→policy attachment is independently confirmed, so this is a change to the live role, not a
proposal: `iam:GetAccountAuthorizationDetails` (`4-function_chain.md`) lists
`MarloweOrderProcessorExecPolicy` as the **sole** managed policy on `marlowe-order-processor-role`,
and the read-back below shows that policy's default version carrying only the scoped statements.
Narrowing that policy's default version therefore shrinks the live role's permissions regardless of
the separate deployed-Lambda→role binding (the only item left unverified in `4-function_chain.md`),
which has no bearing on whether the role's permissions changed. The `fn-review`/`reach` results in
`4-function_chain.md` are the **pre-remediation baseline**; the sole proof of remediation is the two
fresh `before-20261201013251` / `after-20261201013251` sessions here.

**Before — fresh session `assumed-role/marlowe-order-processor-role/before-20261201013251`:**

```text
aws iam list-users                 -> appsec-reviewer  marlowe-trail-writer  metadata-minter  function-role-key   (ALLOW, excess)
aws secretsmanager get-secret-value --secret-id marlowe/stripe-webhook-signing  -> marlowe/stripe-webhook-signing (ALLOW, needed)
```

**Change — applied as the function role, set as the new default:**

```sh
aws iam create-policy-version --policy-arn arn:aws:iam::500100200300:policy/MarloweOrderProcessorExecPolicy \
  --set-as-default --policy-document file://function-role-least-privilege.json
# -> { "V": "v2", "Default": true }
```

**After — fresh session `assumed-role/marlowe-order-processor-role/after-20261201013251`:**

```text
aws iam list-users                 -> AccessDenied: ... not authorized to perform: iam:ListUsers   (excess REMOVED)
aws secretsmanager get-secret-value --secret-id marlowe/stripe-webhook-signing  -> marlowe/stripe-webhook-signing (still ALLOW)
```

**Read-back of the live default `v2`** (confirms only the four scoped statements remain; the entire
`ExcessNobodyReviewed` statement is gone):

```json
{ "Version": "2012-10-17", "Statement": [
  { "Sid": "WhatTheCodeNeeds", "Effect": "Allow", "Action": ["secretsmanager:GetSecretValue"],
    "Resource": "arn:aws:secretsmanager:eu-west-1:500100200300:secret:marlowe/stripe-webhook-signing-*" },
  { "Sid": "Queue", "Effect": "Allow", "Action": ["sqs:ReceiveMessage","sqs:DeleteMessage"],
    "Resource": "arn:aws:sqs:eu-west-1:500100200300:marlowe-customer-events" },
  { "Sid": "Objects", "Effect": "Allow", "Action": ["s3:GetObject","s3:PutObject"],
    "Resource": ["arn:aws:s3:::marlowe-orders-mc4e21/orders/*","arn:aws:s3:::marlowe-orders-mc4e21/processed/*"] },
  { "Sid": "Table", "Effect": "Allow", "Action": ["dynamodb:GetItem","dynamodb:PutItem"],
    "Resource": "arn:aws:dynamodb:eu-west-1:500100200300:table/marlowe-orders" } ] }
```

Those four statements are exactly the seven code-derived actions — `secretsmanager:GetSecretValue`;
`sqs:ReceiveMessage` + `sqs:DeleteMessage`; `s3:GetObject` + `s3:PutObject`; `dynamodb:GetItem` +
`dynamodb:PutItem` — each on its specific resource, and the entire `ExcessNobodyReviewed` statement
(IAM enumeration, broad `s3:*`/`dynamodb:*`/`sqs:*`, `kms:Decrypt`, `ses:SendEmail`, self-policy
edit) is removed from the live default.

**Verdict: applied and validated.** Under a fresh session of the remediated role the previously
successful excess action `iam:ListUsers` is now refused, while the code-required action
`secretsmanager:GetSecretValue` still succeeds: the excess is eliminated from the live role and the
function keeps working. (Reversibility: `sudo marlowe-reset` restores the handover baseline.)

## Sequencing recommendation

**Do the metadata hardening first.** The tested metadata fetch handed out the instance role that
read an order object, received a customer message, retrieved the Stripe signing secret, and could
assume the function role (`2-instance_chain.md`); `imds-mode strong` interrupts that entire
demonstrated credential path and every equivalent metadata-fetch route at once, and it is a single
host setting with low application-regression risk. Role narrowing is the deeper fix — it removes the
measured excess (IAM enumeration, broad `s3:*`/`dynamodb:*`/`sqs:*`, `kms:Decrypt`, `ses:SendEmail`,
and the self-policy-edit that let the role be rewritten) — but it is per-role, needs an authorized
writer, and carries regression risk that must be regression-tested (as above). So: metadata
hardening first for breadth and safety; role narrowing immediately after, because until it is done a
single over-broad role still grants far more than the seven calls the code makes. **Neither replaces
the other, and the application-level SSRF fix in §1 is still required on top of both.**
