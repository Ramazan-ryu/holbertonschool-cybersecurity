# 5. Who Is Allowed to Assume the Deploy Role

## Trust document

The trust policy for `arn:aws:iam::418274630117:role/ashford-deploy-pipeline` contains this statement:

```json
{
  "Effect": "Allow",
  "Principal": {
    "Federated": "arn:aws:iam::418274630117:oidc-provider/token.actions.githubusercontent.example"
  },
  "Action": "sts:AssumeRoleWithWebIdentity",
  "Condition": {
    "StringEquals": {
      "token.actions.githubusercontent.example:aud": "sts.amazonaws.com"
    }
  }
}
```

The provider is the registered OIDC provider `token.actions.githubusercontent.example` in account `418274630117`. The action is `sts:AssumeRoleWithWebIdentity`. The only condition operator is `StringEquals`; its only key is the provider's `aud` claim, and its required value is exactly `sts.amazonaws.com`.

The live `get-role` response confirms this trust document and reports `PermissionsBoundary: null` for the role. `get-open-id-connect-provider` returns URL `token.actions.githubusercontent.example` and `ClientIDList: ["sts.amazonaws.com"]`, corroborating the registered issuer and audience. CloudTrail event `082fe5d1-3cf1-45b2-9dd3-30272aac6f6a` records a successful `AssumeRoleWithWebIdentity` request for this exact role at `2026-11-09T16:15:46Z`, with session name `gha-fcf47e99c7` and no error. In the exported event, `identityProvider` and `webIdFederationData` are null, so this record confirms that web identity was used but does not reveal the token's `sub`, repository, ref, workflow, or environment claims.

## The condition, evaluated claim by claim

The `Condition` block holds exactly one operator (`StringEquals`) and exactly one key
(`token.actions.githubusercontent.example:aud`). Evaluating each GitHub Actions OIDC claim against
the actual trust statement:

- `iss` (issuer) — **constrained**: fixed to `token.actions.githubusercontent.example` by `Principal.Federated` (the registered provider ARN); not a condition key but a hard match.
- `aud` (audience) — **constrained**: `StringEquals` requires exactly `sts.amazonaws.com`.
- `sub` (subject) — **unconstrained**: the trust has no condition key for it.
- `repository` — **unconstrained**: the trust has no condition key for it.
- `repository_owner` — **unconstrained**: the trust has no condition key for it.
- `repository_id` — **unconstrained**: the trust has no condition key for it.
- `ref` (branch/tag) — **unconstrained**: the trust has no condition key for it.
- `workflow` — **unconstrained**: the trust has no condition key for it.
- `environment` — **unconstrained**: the trust has no condition key for it.

The trust therefore constrains exactly two claims — issuer and `aud` — and places **no condition**
on `sub`, `repository`, `repository_owner`, `repository_id`, `ref`, `workflow`, or `environment`.
There is no `StringLike`, no `sub` prefix pattern, and no repository, owner, branch, workflow, or
environment binding of any kind; none is invented here because none is present.

## Exact admitted external identities

Let `C(P)` be the set of complete claim tuples in tokens that the registered provider actually issues and AWS validates as authentic and unexpired. The exact admitted identity set is:

```text
Admitted = { c in C(P) :
  c.iss = "token.actions.githubusercontent.example" AND
  c.aud = "sts.amazonaws.com"
}
```

That is the full set, not a sample: every tuple in `C(P)` with those two values is admitted, and every tuple with another issuer or audience is excluded by this trust statement. Within an admitted tuple, `sub`, `repository`, `repository_owner`, `repository_id`, `ref`, `workflow`, `environment`, and all other claims retain the values actually issued together in that token. The trust has no test on those fields. It therefore admits every value and combination of those fields that occurs in a token in `C(P)` satisfying the issuer and audience predicate, while making no claim that an unissued combination exists.

| Identity field | Exact admitted values | Trust-policy match |
|---|---|---|
| `iss` / issuer | `token.actions.githubusercontent.example` through the registered provider ARN | Fixed by `Principal.Federated` = `arn:aws:iam::418274630117:oidc-provider/token.actions.githubusercontent.example` |
| `aud` / audience | Exactly `sts.amazonaws.com` | `StringEquals` on `token.actions.githubusercontent.example:aud` |
| `sub` / subject | Unconstrained — no trust condition (any value in a valid issued token) | No subject condition or subject pattern |
| `repository` | Unconstrained — no trust condition (any value in a valid issued token) | No repository condition |
| `repository_owner` | Unconstrained — no trust condition (any value in a valid issued token) | No owner condition |
| `repository_id` | Unconstrained — no trust condition (any value in a valid issued token) | No repository-ID condition |
| `ref` | Unconstrained — no trust condition (any value in a valid issued token) | No ref condition |
| `workflow` | Unconstrained — no trust condition (any value in a valid issued token) | No workflow condition |
| `environment` | Unconstrained — no trust condition (any value in a valid issued token) | No environment condition |

These values stay grouped as the tuple present in each issued token. The table does not authorize every possible combination of repository, owner, ref, workflow, and environment. It describes all actual token identities matching the issuer and audience rule. The trust has no `StringLike`, no partial `sub` pattern, and no repository, organization, branch, workflow, or environment binding. Thus any such identity is admitted when the registered provider actually issues a valid token for it with the required audience. The CloudTrail record above does not expose the claims needed to enumerate which concrete claim tuples were issued in that event; the trust itself defines the admission predicate.

## Likely intent and the gap

Ashford almost certainly intended a single caller: its own protected production deployment workflow — a specific repository, owner, branch and workflow. Those exact values are an **assumption / placeholder, not facts**: no CI workflow configuration in the supplied estate names them, and the trust policy contains no `sub` pattern, no prefix match, and no repository, owner, repository-ID, ref, workflow or environment condition of any kind. The intended scope is stated here only as an unverified assumption and must not be read as a trust restriction.

The policy's actual subject scope remains any `sub` value on a matching provider-issued token. The gap is therefore the difference between the likely intended Ashford deployment workload and every other identity tuple in the exact set above. That includes other provider-issued repository and organization subjects, and any refs, workflows, or environments the provider actually issues with the required audience. No claim is made that every mathematically possible tuple exists.

## What an admitted session can reach

The role has the attached policy `AshfordBatchExecAdmin`, default version `v1`. Its policy statement is:

```json
{"Effect":"Allow","Action":"*","Resource":"*"}
```

`Action: "*"` allows all AWS actions, and `Resource: "*"` covers all resources. The role has no permissions boundary. An admitted session receives this broad role permission, subject to the organization's SCPs. `AshfordGuardrails` denies `iam:CreateAccessKey`, `iam:CreateLoginProfile`, `organizations:LeaveOrganization`, and `account:CloseAccount`; those four actions remain blocked. The role's effective reach follows from its attached policy, missing boundary, and SCP limits—not its name. Stated as the evaluated authority: everything `AshfordBatchExecAdmin` grants (all actions on all resources) under no permissions boundary, **minus** the four actions `AshfordGuardrails` explicitly denies — broad administrative reach across account `418274630117` (deployment and code changes, and read/alter of regulated reporting data in `ashford-reporting-ap7f3a`), bounded by those SCP denies and by applicable resource/service policies, not unlimited.

## Why this risk persists

An OIDC token and the STS session created from it are temporary and expire. The trust configuration does not expire with them. While it remains unchanged, another valid provider token with the required audience can request a new session. There is no static access key on this role to rotate, and offboarding an employee or reviewing employee keys does not remove the provider trust or restrict repository subjects. The durable control is to narrow or remove the trust admission rule.

## Remediation direction

Keep the exact audience check and add a subject condition for the verified production workflow after Ashford confirms its real token claims. Add repository owner or immutable repository ID restrictions where supported and appropriate. Reduce the role policy to the deployment job's required actions and resources, then test that the intended workflow succeeds and an unrelated provider-issued subject is refused. Do not put assumed repository, branch, workflow, or environment values into the trust as if they were verified facts.
