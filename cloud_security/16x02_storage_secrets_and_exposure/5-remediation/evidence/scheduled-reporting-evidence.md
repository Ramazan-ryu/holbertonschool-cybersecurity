# Scheduled reporting evidence

This ties together the handover and historical audit evidence without claiming a deployment configuration that is not present.

- `alderbrook-handover/03-open-items.md` says: “The reporting job decrypts records on a schedule; that is expected activity in the trail.”
- `3-secrets_triage.md` records that historical variables named `REPORTING_AWS_ACCESS_KEY_ID` and `REPORTING_AWS_SECRET_ACCESS_KEY` authenticated as `arn:aws:iam::734112396500:user/reporting-role-key`.
- CloudTrail identity event `eab22449-27df-4bb6-8991-ae533ad1b394` at `2026-11-20T19:58:22Z` records `GetCallerIdentity` for `reporting-role-key`.
- CloudTrail event `3a23fbfb-7c60-4529-9304-6de2f1dd132a` at `2026-11-20T20:03:27Z` records a successful PHI `GetObject` by that principal.
- The downloaded trail has repeated successful `kms:Decrypt` events by the same principal on November 2–11, around 02:00–02:55 UTC, from `10.9.2.7`, with user agent `aws-cli/2.17.4 ... s3api.get-object`, and key `alias/alderbrook-phi`. Examples include `8368489b-6b56-4e3e-921b-7efba28112eb` (`2026-11-03T02:03:40Z`) and `e75d12bb-4c30-4a57-a8e4-88bd71e6fe0b` (`2026-11-03T02:35:22Z`).

Together, these facts strongly suggest that `reporting-role-key` serves the scheduled reporting job. They do not directly prove the mapping because the deployed job configuration is absent. The applied bucket Deny blocks this principal's PHI `GetObject` and `ListBucket`, so the scheduled report is likely affected. Owner confirmation and a replacement credential/path are needed to prove continued reporting after remediation.
