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

The trust admits exactly the following external identity tuples:

| Claim | Required value for admission | Effect of the trust statement |
|---|---|---|
| Issuer / `iss` | `token.actions.githubusercontent.example`, through provider ARN `arn:aws:iam::418274630117:oidc-provider/token.actions.githubusercontent.example` | Fixed to this registered provider. A different issuer does not match `Principal.Federated`. |
| Audience / `aud` | `sts.amazonaws.com` | Must equal this exact string under `StringEquals`. A different audience does not match. |
| Subject / `sub` | Any subject value actually present in an otherwise valid token issued by this provider with the required audience | No `sub` condition exists. It is not limited to `repo:ashford-fin/*` or to any other repository pattern. |
| Repository / `repository` | Any value actually present in such a token | Not checked by this trust. |
| Owner / `repository_owner` | Any value actually present in such a token | Not checked by this trust. |
| Repository ID / `repository_id` | Any value actually present in such a token | Not checked by this trust. |
| Ref / `ref` | Any value actually present in such a token | Not checked by this trust. |
| Workflow / `workflow` | Any value actually present in such a token | Not checked by this trust. |
| Environment / `environment` | Any value actually present in such a token | Not checked by this trust. |

In set form, let `P` be the registered provider and let `T(P)` contain only tokens it actually issues that AWS validates as authentic and unexpired. The admitted identities are all tuples `(iss, aud, sub, repository, repository_owner, repository_id, ref, workflow, environment, other claims present)` from `T(P)` where `iss` is `P` and `aud` equals `sts.amazonaws.com`. The remaining tuple fields keep their actual token values; the trust imposes no equality or pattern test on them.

This names the complete provider-issued identity population admitted by the trust. It does not mean every possible repository, owner, ref, workflow, or environment combination exists: a tuple is in the set only if the provider actually issues that valid token. It also means the role is not limited to `ashford-fin`; any other repository or organization represented by a matching token is admitted when the provider issues it.

The principal match is the exact registered OIDC provider ARN. The policy has no `StringLike` or other condition on `sub`, and no partial subject pattern that binds the role to `ashford-fin` or any other owner or repository. `StringEquals` applies only to the `aud` key and compares it to `sts.amazonaws.com` exactly.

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
