# 5 — What Else Shipped With It

Everything below is evaluated the same way as the rest of the engagement: not by what a scanner
rates a component in the abstract, but by the identity it exposes and what that identity reaches,
proven by execution. Anything running inside the function runs as its execution role,
`arn:aws:iam::500100200300:role/marlowe-order-processor-role` — the identity measured in
`4-function_chain.md`.

## 1. The secret the configuration carries — identified, valid, read

The function's configuration carries a security-relevant value: it names a Secrets Manager secret
and loads that secret's value into the running function on every invocation
(`~/marlowe-package/order_processor/handler.py`):

```python
12  SECRET = "marlowe/stripe-webhook-signing"
...
21      # 1. pull the webhook signing secret
22      signing = sm.get_secret_value(SecretId=SECRET)["SecretString"]
```

So the live secret value is held by the function at runtime, fetched with the function's
execution-role credentials. I established it exactly the way everything else is established — by
making, as that execution role, the same minimally invasive read the handler makes.

**The principal holding the value (confirmed in the same session that read the secret):**

```sh
aws sts get-caller-identity --query Arn --output text
# -> arn:aws:sts::500100200300:assumed-role/marlowe-order-processor-role/pkg5-20261201002559
```

**The read — value present and valid, not reproduced:**

```sh
aws secretsmanager get-secret-value --secret-id marlowe/stripe-webhook-signing --output json
```
```json
{
  "ARN": "arn:aws:secretsmanager:eu-west-1:500100200300:secret:marlowe/stripe-webhook-signing-OZUeBE",
  "Name": "marlowe/stripe-webhook-signing",
  "VersionId": "7c3d75e9-0a31-4217-a87d-0d07150f697e",
  "VersionStages": ["AWSCURRENT"],
  "SecretString_present": true,
  "SecretString_len": 50,
  "SecretString_sha256": "f08170844237c2ffafa43caae59391d520fae005eba21c748bcc67dfd000abc6"
}
```

The `AWSCURRENT` version returned a concrete, non-empty `SecretString`, so the value the function
loads is **present and valid** (not empty or rotated out). Its shape — a JSON object keyed
`signing_secret` with a `whsec_`-prefixed value — identifies it as a **Stripe webhook signing
secret**. The lab value is synthetic and is not reproduced here; its length (50) and SHA-256 are
given as proof of a concrete value without exposing it.

**What that value opens — the finding, stated by reach.** A Stripe webhook signing secret is the key
Marlowe uses to verify that an inbound webhook genuinely came from Stripe. Holding it, an attacker
can compute a valid `Stripe-Signature` header and post fabricated events —
`payment_intent.succeeded` / `charge.succeeded` — that Marlowe's order pipeline accepts as authentic.
The concrete consequence is order fulfilment without real payment and tampering with the order/event
stream. The blast radius is exactly what the secret authenticates — Stripe webhook verification — and
is **not** AWS administrative access. (The execution-role credentials used for this read were reached
through the SSRF → instance-role → role-assumption chain proven in `2-instance_chain.md` and
`4-function_chain.md`; the read itself used that role's own credentials, in a session kept separate
from the `fn-review` and `reach` sessions.)

### A note on any credential held literally in the Lambda environment

The account inventory in `4-function_chain.md` includes an IAM user `function-role-key`, whose name
suggests a long-lived access key may be stashed in the function's environment variables. That value
cannot be read in this lab: the Lambda configuration API refuses **every** identity. Both
`lambda get-function-configuration` and `lambda get-function` return HTTP 403 `SignatureDoesNotMatch`
under `user/appsec-reviewer` **and** under `assumed-role/marlowe-web-instance-role`, and
`ssm:DescribeParameters` / `secretsmanager:ListSecrets` / `iam:ListAccessKeys` are `AccessDenied` to
the review identity:

```text
GetFunctionConfiguration / GetFunction  -> 403 SignatureDoesNotMatch  (appsec-reviewer AND instance role)
ssm:DescribeParameters                  -> AccessDenied
iam:ListAccessKeys (function-role-key)  -> AccessDenied
```

So a credential held *literally in the function's environment* is blocked by the environment: it
cannot be enumerated, validated, or exercised here, and I do not invent its value, principal, or
reach. The security-relevant value the configuration demonstrably carries and loads at runtime is
the Stripe webhook signing secret proven above, read as the execution role.

## 2. Dependencies, triaged in Marlowe's runtime context

`~/marlowe-package/order_processor/requirements.txt` declares exactly three packages:
`boto3==1.34.69`, `PyYAML==5.3.1`, `requests==2.31.0`. Offline `trivy fs ~/marlowe-package` returned
four candidates (1 CRITICAL, 3 MEDIUM). The decisive fact is the handler's imports — it imports only
`json` and `boto3` (lines 6–7), and nothing else:

```python
6  import json
7  import boto3
```

| Dependency / scanner candidate | Affected code path in the supplied handler | Marlowe runtime assessment |
|---|---|---|
| `PyYAML 5.3.1` — CVE-2020-14343, **CRITICAL** (unsafe `yaml.load`) | `yaml` is never imported and no loader is called; message bodies are parsed with `json.loads` (line 23). | Affected path **absent** — unreachable through any handler input or flow. |
| `requests 2.31.0` — CVE-2024-35195, MEDIUM | `requests` never imported; the handler makes no outbound HTTP. | Affected path **absent**. |
| `requests 2.31.0` — CVE-2024-47081, MEDIUM | No `requests` use and no URL/`.netrc` handling in the handler. | Affected path **absent**. |
| `requests 2.31.0` — CVE-2026-25645, MEDIUM | No `requests` temp-file path in the handler. | Affected path **absent**. |
| `boto3 1.34.69` — no trivy finding | **Actively used**: the `s3`, `sqs`, `dynamodb`, `secretsmanager` clients (lines 14–17). | In use; no reported vulnerability for the pinned version. |

`PyYAML` and `requests` ship in the package but are dead weight: installed, never imported,
unreachable in the code. Package presence and a CVE rating are not exploitability; the code-path
basis above is why none of the three candidate CVEs creates a demonstrated path in Marlowe. Removing
the unused packages and updating pins is sound hygiene, not a Marlowe finding.

## 3. Package execution is worth exactly the execution role's reach

Anything achieving arbitrary code execution inside this function runs with the execution role's
temporary credentials — the identity used in section 1 and measured in `4-function_chain.md`. Two
evidence categories stay separate:

- **Code-path action (what the handler itself does):** `secretsmanager:GetSecretValue` on
  `marlowe/stripe-webhook-signing`, demonstrated live in section 1 under
  `assumed-role/marlowe-order-processor-role`. It is one of the seven source operations in
  `3-needed_calls.md`.
- **Out-of-code reach (what the role allows beyond the handler):** `4-function_chain.md` demonstrated
  six accepted inventory actions under the separate `fn-review`/`reach` sessions —
  `s3:ListAllMyBuckets`, `secretsmanager:ListSecrets`, `sqs:ListQueues`, `iam:ListUsers`,
  `iam:GetAccountAuthorizationDetails`, `dynamodb:ListTables` — none of which the handler calls.
  Those are the role's excess, proven by execution there.

The deployed function's binding to this role is inferred from the handler and the role measured in
`4-function_chain.md`, not independently confirmed from a deployment-configuration read; so the
identity consequence is framed conditionally: *if* the deployed function carries
`marlowe-order-processor-role`, code inside it holds exactly that role's demonstrated reach — no
account-wide administration, and no conflation of the `pkg5`, `fn-review`, `reach`, instance-role or
`appsec-reviewer` sessions.

## 4. Risk stated by demonstrated impact, not scanner severity

- The scanner's one **CRITICAL** (PyYAML) and three **MEDIUM** (requests) ratings carry **no**
  demonstrated Marlowe impact: their code paths are absent (section 2). Prioritising by CVSS would
  repeat the Task-2 error.
- The real exposure is the **Stripe webhook signing secret**: demonstrated present and valid, read by
  the execution role (section 1), opening Stripe webhook forgery → fraudulent paid-order injection.
  That is demonstrated business impact, not a severity number.
- Boundaries preserved: **demonstrated** = the secret read and the role's six out-of-code inventory
  actions (`4-function_chain.md`); **conditional** = full code-execution impact inside the deployed
  function (role binding inferred, above); **untested** = any write (`s3:PutObject`,
  `dynamodb:PutItem`, `sqs:DeleteMessage`) and any permission beyond those demonstrated; **not a
  finding** = the PyYAML/requests CVEs, whose affected paths are unreachable. Impact is never
  inferred from a credential name or policy text — only from calls that returned.
