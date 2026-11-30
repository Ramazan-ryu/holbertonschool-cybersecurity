Written on a Friday to unblock a late deploy, the trust got the obvious control right and left one dimension open that isn't visible unless you look — a small fix, not a rewrite.

**Who can assume it, read from the trust itself.** On `role/ashford-deploy-pipeline`, `Principal.Federated` is the provider `token.actions.githubusercontent.example`, and the whole `Condition` is:

```json
"StringEquals": { "token.actions.githubusercontent.example:aud": "sts.amazonaws.com" }
```

So two claims are constrained — issuer (`token.actions.githubusercontent.example`) and `aud` (`sts.amazonaws.com`). The `Condition` contains no key for `sub`, `repository`, `repository_owner`, `repository_id`, `ref`, `workflow`, or `environment`, so the trust tests none of them. The admitted set is therefore exactly every token that provider issues with `aud = sts.amazonaws.com`, at any subject/repository/owner/ref/workflow/environment — the complete set, not Ashford's pipeline.

**The gap, one sentence:** the `aud` key correctly proves the token is for AWS STS, but the `Condition` binds no workload-identity claim, so any subject/repository/workflow the provider issues a token for is admitted — add `StringEquals` on `sub` (plus `repository_owner`/`repository_id`) for the intended repository and workflow.

**What it is worth.** `ashford-deploy-pipeline` carries `AshfordBatchExecAdmin` (`Action:"*"`, `Resource:"*"`, no boundary; only the SCP blocks access-key/login-profile creation and leaving/closing the org). An outside session can change deployments and code and read or alter regulated financial-reporting data in `ashford-reporting-ap7f3a` — for a regulated fintech: lost data integrity, service disruption, mandatory incident response and breach notification, audit findings, regulator scrutiny.

**Fix:** keep `aud`; add the `sub` binding, scope the role to the deploy job, and test an unrelated repository is refused.
