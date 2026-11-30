The `aud` check on `role/ashford-deploy-pipeline` is correct and does real work; the part it leaves open is only visible if you go looking for it.

**Who can assume it — the exact set.** Through the registered OIDC provider `token.actions.githubusercontent.example` (fixed by `Principal.Federated`), the trust's only condition is `StringEquals` on `aud`. The admitted identities are exactly:

- **issuer** — constrained to `token.actions.githubusercontent.example`;
- **audience (`aud`)** — constrained to `sts.amazonaws.com`;
- **`sub`, `repository`, `repository_owner`, `repository_id`, `ref`, `workflow`, `environment`** — unconstrained: admitted at any value the provider issues.

Formally: `{ t : t.iss = "token.actions.githubusercontent.example" ∧ t.aud = "sts.amazonaws.com" }`, with no test on subject, repository, owner, ref, workflow, or environment. That is the complete admitted set — not reduced to Ashford's pipeline, and not one example.

**The gap, one sentence:** the `aud` condition proves the token is meant for AWS STS, but nothing binds the subject, repository, or workflow, so any identity the provider issues a token for is admitted — bind assumption with `StringEquals` on `sub` (plus `repository_owner`/`repository_id`) to the exact production repository and workflow.

**What it is worth.** `ashford-deploy-pipeline` carries `AshfordBatchExecAdmin` (`Action:"*"`, `Resource:"*"`, no boundary; only the SCP blocks access-key and login-profile creation and leaving or closing the org). An admitted outside session can change deployments and code and read or alter regulated financial-reporting data in `ashford-reporting-ap7f3a` — for a regulated fintech: lost deployment and data integrity, service disruption, mandatory incident response and breach notification, audit findings, and regulator scrutiny.

**Fix:** keep `aud`; add the `sub`/repository binding above, scope the role to the deploy job's actions, and test that an unrelated repository is refused.
