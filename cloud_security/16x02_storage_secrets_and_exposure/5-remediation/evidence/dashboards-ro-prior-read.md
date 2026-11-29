# Earlier `dashboards-ro` PHI read

- Task 3 records a live AWS credential that returned `arn:aws:iam::734112396500:user/dashboards-ro` from `GetCallerIdentity`.
- Task 3 records a successful body-discarding `GetObject` of the PHI record with this identity.
- Task 4 records successful event `b35067cd-29db-499d-9247-c43e491f1155` at `2026-11-20T20:08:37Z` for `GetObject` on `records/patients-2026.ndjson`. The client received 6,625 bytes.
- The principal is not named in the retrieved KMS key policy. Its exact KMS authorization path is unknown; an identity policy or KMS grant was not retrieved.
- The Task 5 bucket policy explicitly denies only `reporting-role-key`. No post-change read test was made as `dashboards-ro`.

This is evidence of an earlier successful read and an unresolved authorization path. It is not evidence that the principal can still read after the Task 5 policy change.
