Written on a Friday to unblock a late deploy, the trust got the obvious control right and left one dimension open that isn't visible unless you look. It's a one-condition fix, not a rewrite, and it's yours to make.

**The fix.** Keep the `aud` check; add a `StringEquals` on `sub` (plus `repository_owner`/`repository_id`) bound to your intended production repository and workflow, scope `ashford-deploy-pipeline` to just the deploy job's actions, and test that an unrelated repository is refused.

**Who can assume it today, read from the trust.** On `role/ashford-deploy-pipeline`, `Principal.Federated` is `token.actions.githubusercontent.example` and the whole `Condition` is:

```json
"StringEquals": { "token.actions.githubusercontent.example:aud": "sts.amazonaws.com" }
```

Two claims are constrained — issuer and `aud`. The `Condition` holds no key for `sub`, `repository`, `repository_owner`, `repository_id`, `ref`, `workflow` or `environment`, so the trust tests none of them: the admitted set is every token that provider issues with `aud = sts.amazonaws.com`, at any subject/repository/owner/ref/workflow/environment — not just your pipeline.

**The gap, one sentence:** `aud` correctly proves the token is for AWS STS, but nothing binds the workload identity, so any repository's workflow holding such a token is admitted.

**Why it's worth doing now.** The role carries `AshfordBatchExecAdmin` (`*`/`*`, no boundary; only the SCP blocks access-key/login-profile creation and org changes), so an outside session could alter deployments and regulated reporting data in `ashford-reporting-ap7f3a` — for a regulated fintech that means lost integrity, incident-response and breach-notification duties, audit findings, and regulator scrutiny.
