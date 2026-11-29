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

## Exact admitted external identities

Exact answer: the admitted identities are the complete set of external claim tuples actually present in valid, unexpired tokens issued by `token.actions.githubusercontent.example` whose `aud` equals `sts.amazonaws.com`. For each admitted identity, `iss` is the registered provider, `aud` is exactly `sts.amazonaws.com`, and the remaining claims retain their actual values from that same token. The trust does not compare those remaining values with a repository, owner, branch, workflow, or environment allowlist.

| Identity field | Exact admitted values | Trust-policy match |
|---|---|---|
| `iss` / issuer | `token.actions.githubusercontent.example` through the registered provider ARN | Fixed by `Principal.Federated` = `arn:aws:iam::418274630117:oidc-provider/token.actions.githubusercontent.example` |
| `aud` / audience | Exactly `sts.amazonaws.com` | `StringEquals` on `token.actions.githubusercontent.example:aud` |
| `sub` / subject | Every subject value present in a valid provider-issued token with that audience | No subject condition or subject pattern |
| `repository` | Every repository value present in those same tokens | No repository condition |
| `repository_owner` | Every owner value present in those same tokens | No owner condition |
| `repository_id` | Every repository-ID value present in those same tokens | No repository-ID condition |
| `ref` | Every ref value present in those same tokens | No ref condition |
| `workflow` | Every workflow value present in those same tokens | No workflow condition |
| `environment` | Every environment value present in those same tokens | No environment condition |

These values stay grouped as the tuple present in each issued token. The table does not authorize every possible combination of repository, owner, ref, workflow, and environment. It describes all actual token identities matching the issuer and audience rule. The trust has no `StringLike`, no partial `sub` pattern, and no binding to `ashford-fin`; therefore matching tokens for other repositories or organizations are included when the provider issues them.

## Likely intent and the gap

Assessment inference: the likely intended caller is Ashford's protected production deployment workflow, with a subject under `repo:ashford-fin/*`. This is an assumed intended scope, not a condition in the actual trust. The supplied repository has no CI workflow configuration that verifies the literal repository, branch, workflow, or environment values. Those values must not be treated as actual trust restrictions.

The policy's actual subject scope remains any `sub` value on a matching provider-issued token. The gap is therefore the difference between the likely intended Ashford deployment workload and every other identity tuple in the exact set above. That includes other provider-issued repository and organization subjects, and any refs, workflows, or environments the provider actually issues with the required audience. No claim is made that every mathematically possible tuple exists.

## What an admitted session can reach

The role has the attached policy `AshfordBatchExecAdmin`, default version `v1`. Its policy statement is:

```json
{"Effect":"Allow","Action":"*","Resource":"*"}
```

`Action: "*"` allows all AWS actions, and `Resource: "*"` covers all resources. The role has no permissions boundary. An admitted session receives this broad role permission, subject to the organization's SCPs. `AshfordGuardrails` denies `iam:CreateAccessKey`, `iam:CreateLoginProfile`, `organizations:LeaveOrganization`, and `account:CloseAccount`; those four actions remain blocked. The role's effective reach follows from its attached policy, missing boundary, and SCP limits—not its name.

## Why this risk persists

An OIDC token and the STS session created from it are temporary and expire. The trust configuration does not expire with them. While it remains unchanged, another valid provider token with the required audience can request a new session. There is no static access key on this role to rotate, and offboarding an employee or reviewing employee keys does not remove the provider trust or restrict repository subjects. The durable control is to narrow or remove the trust admission rule.

## Remediation direction

Keep the exact audience check and add a subject condition for the verified production workflow after Ashford confirms its real token claims. Add repository owner or immutable repository ID restrictions where supported and appropriate. Reduce the role policy to the deployment job's required actions and resources, then test that the intended workflow succeeds and an unrelated provider-issued subject is refused. Do not put assumed repository, branch, workflow, or environment values into the trust as if they were verified facts.
