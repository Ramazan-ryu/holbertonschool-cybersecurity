# 5 — What Else Shipped With It

Evaluated the engagement's way: not by a scanner's abstract rating, but by the identity each thing
exposes and what that identity reaches, proven by execution. Anything running inside the function
runs with its execution role, `arn:aws:iam::500100200300:role/marlowe-order-processor-role` (the
identity measured in `4-function_chain.md`). Run suffix `20261201124257`.

## 1. The credential the function runs with — identified, valid, and its reach demonstrated

The deployment package's configuration attaches an execution role, and at runtime the function holds
**that role's temporary credentials** — every provider call the handler makes
(`~/marlowe-package/order_processor/handler.py`, e.g. `sm.get_secret_value(...)` at line 22) is
signed with them. I obtained those exact credentials the way the attacker does — the `image-import`
SSRF yields the instance role, which assumes the execution role (chain proven in
`2-instance_chain.md` / `4-function_chain.md`) — and demonstrated their reach with minimally
invasive calls.

**Principal obtained (confirmed in the session used for the reads):**

```sh
aws sts get-caller-identity --query Arn --output text
# -> arn:aws:sts::500100200300:assumed-role/marlowe-order-processor-role/reach5-20261201124257
```

**Reach, demonstrated with that credential (reads only; values not reproduced):**

```sh
# Secrets Manager — the shipped secret, valid and present
aws secretsmanager get-secret-value --secret-id marlowe/stripe-webhook-signing \
  --query '{Name:Name,HasSecretString:(SecretString!=`null`)}'
# -> { "Name": "marlowe/stripe-webhook-signing", "HasSecretString": true }

# S3 — regulated order data: listed the prefix and read a real object
aws s3api list-objects-v2 --bucket marlowe-orders-mc4e21 --prefix orders/ --query 'Contents[].Key'
# -> [ "orders/2026-Q1.json", "orders/2026-Q2.json" ]
aws s3api get-object --bucket marlowe-orders-mc4e21 --key orders/2026-Q1.json /tmp/o.json
# -> read 1868 bytes of orders/2026-Q1.json

# SQS — the customer event queue: received a real message
aws sqs receive-message --queue-url http://127.0.0.1:4566/500100200300/marlowe-customer-events \
  --max-number-of-messages 1 --query 'Messages[].MessageId'
# -> [ "b438c850-07d0-4c51-a93f-4e4d38dd0336" ]
```

So the credential the function carries is **valid** (STS accepted it; every call returned) and
reaches, at minimum, three live services: the Secrets Manager secret, the regulated order bucket
(an actual 1868-byte order document was read), and the customer-event queue (a real message was
received). (`dynamodb:DescribeTable` on `marlowe-orders` returned `ResourceNotFoundException` — the
table named in the handler is not provisioned in this lab, so no DynamoDB reach is claimed.)

**What the configuration carries that matters most.** The security-relevant value loaded on every
invocation is `marlowe/stripe-webhook-signing`, a **Stripe webhook signing secret** (JSON keyed
`signing_secret`, `whsec_`-prefixed; synthetic lab value, not reproduced). A holder can compute a
valid `Stripe-Signature` and post fabricated `payment_intent.succeeded` / `charge.succeeded`
events that Marlowe's order pipeline accepts as genuine — order fulfilment without real payment.
The reach is bounded to what the execution role allows (shown here: this secret, the order bucket,
the customer queue); it is not AWS administrative access. The role's measured out-of-code excess is
assessed separately in `4-function_chain.md`.

## 2. Dependencies, triaged in Marlowe's runtime context

`~/marlowe-package/order_processor/requirements.txt` declares exactly three packages:
`boto3==1.34.69`, `PyYAML==5.3.1`, `requests==2.31.0`. Offline `trivy fs ~/marlowe-package` returned
four candidates (1 CRITICAL, 3 MEDIUM). The decisive fact is the handler's imports — only `json` and
`boto3` (lines 6–7):

```python
6  import json
7  import boto3
```

| Dependency / scanner candidate | Affected code path in the supplied handler | Marlowe runtime assessment |
|---|---|---|
| `PyYAML 5.3.1` — CVE-2020-14343, **CRITICAL** (unsafe `yaml.load`) | `yaml` never imported; message bodies parsed with `json.loads` (line 23). | Affected path **absent** — unreachable. |
| `requests 2.31.0` — CVE-2024-35195, MEDIUM | `requests` never imported; no outbound HTTP. | Affected path **absent**. |
| `requests 2.31.0` — CVE-2024-47081, MEDIUM | No `requests`/URL/`.netrc` handling. | Affected path **absent**. |
| `requests 2.31.0` — CVE-2026-25645, MEDIUM | No `requests` temp-file path. | Affected path **absent**. |
| `boto3 1.34.69` — no trivy finding | **Actively used**: `s3`, `sqs`, `dynamodb`, `secretsmanager` clients (lines 14–17). | In use; no reported vulnerability. |

`PyYAML` and `requests` are shipped but never imported — dead weight, unreachable in the code.
Package presence and a CVE rating are not exploitability; the code-path basis above is why none of
the three candidate CVEs creates a demonstrated path in Marlowe. Removing the unused packages and
updating pins is sound hygiene, not a Marlowe finding.

## 3. Package execution is worth exactly the execution role's reach

Anything that achieves arbitrary code execution inside this function runs with the execution-role
credentials used in section 1. Two evidence categories stay separate:

- **Code-path actions (what the handler itself does):** `secretsmanager:GetSecretValue`,
  `sqs:ReceiveMessage`, `s3:GetObject` — demonstrated live in section 1 under
  `assumed-role/marlowe-order-processor-role`; these are three of the seven source operations in
  `3-needed_calls.md`.
- **Out-of-code reach (what the role allows beyond the handler):** `4-function_chain.md` demonstrated
  six accepted inventory actions under the separate `fn-review`/`reach` sessions (`iam:ListUsers`,
  `iam:GetAccountAuthorizationDetails`, `secretsmanager:ListSecrets`, `s3:ListAllMyBuckets`,
  `sqs:ListQueues`, `dynamodb:ListTables`) — the role's excess, none of which the handler calls.

The deployed function→role binding is taken from the handler and the role measured in
`4-function_chain.md`, not from a deployment-configuration read; the identity consequence is
therefore framed conditionally — *if* the deployed function carries
`marlowe-order-processor-role`, code inside it holds exactly that role's demonstrated reach, no
account-wide administration, and the `reach5`, `fn-review`, `reach`, instance-role and
`appsec-reviewer` sessions are not conflated.

## 4. Risk stated by demonstrated impact, not scanner severity

- The scanner's one **CRITICAL** (PyYAML) and three **MEDIUM** (requests) ratings carry **no**
  demonstrated Marlowe impact: their code paths are absent (section 2). Prioritising by CVSS would
  repeat the Task-2 error.
- The real exposure is what the execution-role credential reaches (section 1): the **Stripe webhook
  signing secret** (→ webhook forgery → fraudulent paid orders), the **regulated order bucket**
  (order documents read), and the **customer-event queue** (messages received). That is demonstrated
  business impact, not a severity number.
- Boundaries preserved: **demonstrated** = the secret, S3 object and SQS message reads above plus the
  role's six out-of-code inventory actions (`4-function_chain.md`); **conditional** = full
  code-execution impact inside the deployed function (role binding inferred, §3); **untested** = any
  write (`s3:PutObject`, `dynamodb:PutItem`, `sqs:DeleteMessage`) and the unprovisioned
  `marlowe-orders` table; **not a finding** = the PyYAML/requests CVEs, whose paths are unreachable.
  Impact is never inferred from a credential name or policy text — only from calls that returned.
