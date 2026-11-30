The OIDC trust on `role/ashford-deploy-pipeline` is doing less than it looks, and the part it misses is invisible unless you go looking for it.

**Who can actually assume it.** The trust admits any token the registered provider `token.actions.githubusercontent.example` issues with `aud = sts.amazonaws.com`. That audience check is its only test. Every other claim the token carries — `sub`, `repository`, `repository_owner`, `repository_id`, `ref`, `workflow`, `environment` — is unconstrained. So the admitted set is every GitHub Actions workflow, in any repository and any owner, on any branch, that mints a token for this account — not only Ashford's pipeline.

**The gap, in one sentence:** the `aud` condition correctly proves the token is meant for AWS STS, but nothing in the trust proves it came from Ashford's production repository or workflow, so any repository's workflow can assume the role.

**What it is worth.** `ashford-deploy-pipeline` carries `AshfordBatchExecAdmin` (`Action:"*"`, `Resource:"*"`, no permissions boundary; only the SCP still blocks access-key and login-profile creation and leaving or closing the org). A foreign workflow that assumes it can change deployments and code and can read or alter regulated financial-reporting data in `ashford-reporting-ap7f3a`. For a regulated fintech that is lost deployment and data integrity, service disruption, mandatory incident response and breach notification, audit findings, and unplanned regulator scrutiny.

**Fix:** keep the `aud` check; add `StringEquals` on `sub` (plus `repository_owner`/`repository_id`) bound to the exact production workflow, scope the role to the deploy job's actions and resources, and test that an unrelated repository is refused.
