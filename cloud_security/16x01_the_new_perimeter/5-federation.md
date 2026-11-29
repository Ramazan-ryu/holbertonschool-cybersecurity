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

Let `T(P)` be the tokens actually issued by the registered provider `P` that AWS validates as authentic and unexpired. Let `claims(t)` mean the external identity claims present in token `t`. The full admitted identity set is:

```text
I = { claims(t) | t in T(P) and t.aud = "sts.amazonaws.com" }
```

Every member of `I` has issuer `iss` equal to the registered provider `token.actions.githubusercontent.example` and audience `aud` exactly equal to `sts.amazonaws.com`. Its `sub`, `repository`, `repository_owner`, `repository_id`, `ref`, `workflow`, and `environment` fields have whatever values they have in that actual provider-issued token. This trust statement does not compare any of those fields with an Ashford value. Thus every actual provider-issued and AWS-validated identity tuple with the required audience is admitted, and no tuple from another issuer or with a different audience is admitted by this statement.

This is the exact set over identities the provider actually issues. It is not a Cartesian product of every imaginable repository, owner, branch, workflow, and environment value: a claim tuple is included only when it occurs in a valid token actually issued by `P` with the required audience. There is no repository, subject, branch, workflow, or environment allowlist in this trust statement.

## Likely intent and the gap

Assessment inference: the role name suggests its intended workload is Ashford's protected production deployment pipeline. That is a likely purpose, not an identity condition in the trust policy.

The supplied repository has no CI workflow configuration that establishes a literal owner, repository, protected branch, workflow file, or production environment. Those values therefore remain unknown assumptions about the intended workload. They do not narrow `I`: the actual trust does not compare `sub`, repository, ref, workflow, or environment with them.

The gap is the difference between one likely intended Ashford deployment identity and the full set `I`. Any other identity tuple the provider actually issues with the same required audience is also admitted, including tuples for other repositories, owners, refs, workflows, and environments where such tokens are actually issued. This does not claim that every conceivable external identity can obtain a token.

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
