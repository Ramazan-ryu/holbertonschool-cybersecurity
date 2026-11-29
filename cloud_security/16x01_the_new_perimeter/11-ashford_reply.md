The exact admitted set is the complete claim tuples in valid, unexpired tokens AWS accepts from OIDC provider `token.actions.githubusercontent.example`, registered as `arn:aws:iam::418274630117:oidc-provider/token.actions.githubusercontent.example`:

```text
{ (iss, aud, sub, repository, repository_owner, repository_id, ref, workflow, environment)
  | actual token from this provider,
    iss = "token.actions.githubusercontent.example",
    aud = "sts.amazonaws.com" }
```

The trust uses `StringEquals` for `aud`. In each admitted tuple, `sub`, repository, owner, repository ID, ref, workflow, and environment have the values in that same actual token; this trust places no condition on them. The set includes only tuples the provider actually issues, not every imaginable combination.

The audience check is correct and limits the token's intended recipient. **It does not prove the token came from Ashford's intended production repository or workflow.** The likely intended workload is the `ashford-fin` production deploy pipeline; this is an assumption, and the exact repository, ref, and workflow must be confirmed from CI.

The role has no permissions boundary. `AshfordBatchExecAdmin` allows `Action: "*"` on `Resource: "*"`; SCPs still deny access-key creation, login-profile creation, leaving the organization, and closing the account. Subject to those and other resource controls, a matching session could read or change financial reports in `ashford-reporting-ap7f3a` or application workloads. That could corrupt reports, interrupt services, require incident response and audit work, and bring regulator scrutiny or notification review.

Please keep the audience check, bind the trust to the verified production subject and repository, reduce the role policy to required deployment actions and resources, and test the approved and an unrelated workflow.
