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

## Exact admitted set

Let `T` be the set of tokens actually issued by this registered provider that AWS validates as authentic and unexpired. The trust admits exactly:

```text
A = { t in T | t.aud equals "sts.amazonaws.com" }
```

In words: every authentic, unexpired token that this provider actually issues with the exact audience `sts.amazonaws.com` satisfies the trust statement. No other claim is tested by this statement.

Therefore, for every token in `A`, the trust places no additional restriction on its `sub`, `repository`, `repository_owner`, `repository_id`, `ref`, `workflow`, or `environment` claim. It does not bind the role to an Ashford repository, an Ashford owner, a protected branch, a particular workflow, or a production environment. Any of those values can accompany an admitted token if the provider actually issues that valid token with the required audience. This defines the full set without claiming that every mathematically possible combination of claims exists.

## Likely intent and the gap

Likely intended workload, inferred from the role name: an Ashford production deployment job in its build pipeline. That is an inference about purpose, not a condition in the trust document.

The repository evidence available for this task contains no CI workflow configuration that establishes the literal repository owner, repository name, protected branch, workflow file, or production environment. I therefore cannot state a verified intended `sub` value. The intended workload must remain separate from the exact admitted set above; it does not narrow that set.

The security gap is that the trust checks provider and audience but does not check which workload the token represents. Other repositories, owners, refs, workflows, or environments are also admitted whenever the provider actually issues a valid token for them with the required audience. The finding is this missing identity binding, not a claim that every conceivable external identity exists or can obtain a token.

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
