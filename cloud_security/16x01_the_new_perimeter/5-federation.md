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

The trust admits claim tuples from actual, AWS-validated tokens issued by the registered provider, subject to the exact audience check. It does not define a literal list of repositories or subjects.

Let `P` be the registered provider and `T(P)` its actually issued tokens that AWS validates as authentic and unexpired. Define `T_a` as those tokens in `T(P)` whose `aud` claim equals `sts.amazonaws.com`. For each claim `c`, let `V_c` be the set of values of `c` that occur in `T_a`. The complete admitted external identity set is:

```text
I = { (iss, aud, sub, repository, repository_owner, repository_id, ref, workflow, environment, other present claims)
      | the tuple is the actual claim tuple of a token in T_a }
```

Its exact value constraints are:

| Identity field | Admitted value set | Trust-policy match |
|---|---|---|
| `iss` / issuer | The registered provider `token.actions.githubusercontent.example` | Fixed by `Principal.Federated` = `arn:aws:iam::418274630117:oidc-provider/token.actions.githubusercontent.example` |
| `aud` / audience | Exactly `sts.amazonaws.com` | `StringEquals` on `token.actions.githubusercontent.example:aud` |
| `sub` / subject | `V_sub`, the subject values present in actual tokens in `T_a` | No subject condition or subject pattern |
| `repository` | `V_repository`, the values present in actual tokens in `T_a` | No repository condition |
| `repository_owner` | `V_repository_owner`, the values present in actual tokens in `T_a` | No owner condition |
| `repository_id` | `V_repository_id`, the values present in actual tokens in `T_a` | No repository-ID condition |
| `ref` | `V_ref`, the values present in actual tokens in `T_a` | No ref condition |
| `workflow` | `V_workflow`, the values present in actual tokens in `T_a` | No workflow condition |
| `environment` | `V_environment`, the values present in actual tokens in `T_a` | No environment condition |

The tuple must occur together in an actual token in `T_a`; the sets are not combined as a Cartesian product. This is the exact issuer, audience, subject, repository, owner, repository-ID, ref, workflow, and environment population admitted by the trust. The trust does not further narrow the actual value sets for `sub`, repository, owner, repository ID, ref, workflow, or environment. It contains no `StringLike`, no partial subject pattern, and no binding to `ashford-fin`.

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
