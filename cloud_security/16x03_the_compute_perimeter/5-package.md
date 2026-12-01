# 5 — What Else Shipped With It

Everything below is evaluated the same way as the rest of the engagement: not by what the scanner
rates a component in the abstract, but by the identity it exposes and what that identity reaches,
proven by execution. The execution identity is the one measured in `4-function_chain.md`
(`arn:aws:iam::500100200300:role/marlowe-order-processor-role`), because anything running inside the
function runs as it.

## 1. The secret the configuration carries — read as the execution role

The handler's configuration names a Secrets Manager secret and fetches it on every invocation
(`~/marlowe-package/order_processor/handler.py`):

```python
12  SECRET = "marlowe/stripe-webhook-signing"
...
21      # 1. pull the webhook signing secret
22      signing = sm.get_secret_value(SecretId=SECRET)["SecretString"]
```

So the value is not stored in the package source; it is held in Secrets Manager and pulled at
runtime **with the function's execution-role credentials**. Anything executing inside the function
therefore reads it. I demonstrated that reach by taking the execution role through the proven chain
and making the same read the handler makes.

**Identity obtained (the credential the function runs with).** SSRF via `image-import` yielded the
instance role, which assumed the execution role (sessions kept separate from the `fn-review`/`reach`
sessions in `4-function_chain.md`):

```text
instance:  arn:aws:sts::500100200300:assumed-role/marlowe-web-instance-role/i-0marlowe
exec-role: arn:aws:sts::500100200300:assumed-role/marlowe-order-processor-role/pkg5-20261201002559
```

**Reach established — minimally invasive read, value not reproduced.** As that execution-role
session:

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

The `AWSCURRENT` version returned a concrete, non-empty `SecretString`, so the secret is **valid and
live** (not an empty or rotated-out placeholder). Its shape — a JSON object keyed `signing_secret`
with a `whsec_`-prefixed value — identifies it as a **Stripe webhook signing secret** (the lab value
is synthetic; it is not reproduced here, only its length and SHA-256).

**What it opens (the finding, stated by reach not by "secret in a function is bad").** A Stripe
webhook signing secret is the key Marlowe uses to verify that an inbound webhook really came from
Stripe. A holder can forge a valid `Stripe-Signature` and post fabricated events — e.g.
`payment_intent.succeeded` / `charge.succeeded` — that Marlowe's order pipeline accepts as genuine.
The concrete consequence is order fulfilment without real payment and tampering with the
order/event stream. The blast radius is exactly what this secret authenticates (Stripe webhook
verification); it is **not** AWS administrative access. The same read also succeeds for the instance
role reached by the SSRF in `2-instance_chain.md`, so the secret is exposed to both identities on
the compute perimeter, not only to code already inside the function.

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
| `PyYAML 5.3.1` — CVE-2020-14343, **CRITICAL** (unsafe `yaml.load` on untrusted input) | `yaml` is never imported and no loader is called; message bodies are parsed with `json.loads` (line 23). | Affected path **absent** — not reachable through any handler input or flow. Severity is about PyYAML in the abstract, not Marlowe. |
| `requests 2.31.0` — CVE-2024-35195, MEDIUM | `requests` is never imported; the handler makes no outbound HTTP. | Affected path **absent**. |
| `requests 2.31.0` — CVE-2024-47081, MEDIUM (`.netrc` leak via malicious URL) | No `requests` use and no URL handling in the handler. | Affected path **absent**. |
| `requests 2.31.0` — CVE-2026-25645, MEDIUM (predictable temp file) | No `requests` use. | Affected path **absent**. |
| `boto3 1.34.69` — no trivy finding | **Actively used**: the `s3`, `sqs`, `dynamodb`, `secretsmanager` clients (handler lines 14–17). | In use, no reported vulnerability for the pinned version. |

`PyYAML` and `requests` are shipped but dead weight: present in the package, unreachable in the code.
Package presence and a CVE rating are not exploitability; the code-path basis above is why none of
the three candidate CVEs creates a demonstrated path in Marlowe. (Removing the unused packages and
updating pinned versions is still sound hygiene — just not a Marlowe finding.)

## 3. What package execution is worth — tied to the workload identity

Anything that achieves arbitrary code execution inside this function runs with the execution role's
temporary credentials — the identity proven in section 1 and measured in `4-function_chain.md`. Two
evidence categories stay separate:

- **Code-path action (what the handler itself does):** `secretsmanager:GetSecretValue` on
  `marlowe/stripe-webhook-signing`, demonstrated live in section 1 under
  `assumed-role/marlowe-order-processor-role`. This is one of the seven source operations in
  `3-needed_calls.md`.
- **Out-of-code reach (what the role allows beyond the handler):** `4-function_chain.md` demonstrated
  six accepted inventory actions under the separate `fn-review` and `reach` sessions —
  `s3:ListAllMyBuckets`, `secretsmanager:ListSecrets`, `sqs:ListQueues`, `iam:ListUsers`,
  `iam:GetAccountAuthorizationDetails`, `dynamodb:ListTables` — none of which the handler ever
  calls. Those are the role's excess, proven by execution there; I do not re-claim them as code-path
  actions here.

**Conditional on the deployment, stated honestly.** `aws lambda get-function-configuration
--function-name marlowe-order-processor` returns HTTP 403 `SignatureDoesNotMatch` on this endpoint,
so the deployed function→role attachment is **not independently verified**. The identity consequence
is therefore framed conditionally: *if* the deployed function carries
`marlowe-order-processor-role` (as its name, handler and the role in `4-function_chain.md` indicate),
then code execution inside it holds exactly that role's demonstrated reach — no more. This is not a
claim of account-wide administration, and it does not conflate the `pkg5`, `fn-review`, `reach`,
instance-role, or `appsec-reviewer` sessions.

## 4. Risk stated by demonstrated impact, not scanner severity

- The scanner's one **CRITICAL** (PyYAML) and three **MEDIUM** (requests) ratings carry **no**
  demonstrated Marlowe impact: their code paths are absent (section 2). Prioritising them by CVSS
  would repeat the Task-2 error.
- The real exposure is the **Stripe webhook signing secret**: demonstrated readable (section 1) by
  the execution role *and* by the SSRF instance role, opening Stripe webhook forgery → fraudulent
  paid-order injection. That is demonstrated impact on Marlowe's business, not a severity number.
- Boundaries preserved: **demonstrated** = the secret read and the role's six out-of-code inventory
  actions (`4-function_chain.md`); **conditional** = full code-execution impact inside the deployed
  function (role attachment unverified above); **untested** = any write (`s3:PutObject`,
  `dynamodb:PutItem`, `sqs:DeleteMessage`) and any permission beyond those demonstrated; **not a
  finding** = the PyYAML/requests CVEs, whose affected paths are unreachable. Impact is never
  inferred from a credential name or policy text — only from calls that returned.
