# 0 — Effective S3 access review

## Scope and method

- **Caller:** `arn:aws:iam::734112396500:user/sec-reviewer`
- **Endpoint:** `http://127.0.0.1:4566` (S3-compatible shim)
- **Reachability:** this endpoint listens on loopback. A request to `192.168.1.94:4566` failed to connect. The results below describe this workstation's local endpoint, not Internet reachability.
- **Data handling:** successful object reads wrote the body to `/dev/null`. No patient-record content is reproduced here.

The account-level signed `GetPublicAccessBlock` call returned HTTP 404 `NoSuchPublicAccessBlockConfiguration`, request ID `G5MK2jRLvaAC4XsYhOt01JiiyuQVFKC3jCRAvazro7RQcU6K3Msx`; the lab returned no account BPA configuration. The intended PHI bucket starting state in the supplied lab solution path is all four BPA flags true. The current bucket BPA read endpoint returns HTTP 500. The all-true PUT returned without an AWS error, and the following signed PHI read returned `AccessDenied`, but the shim has not provided a BPA read-back.

For unsigned curl responses, the shim returned no `x-amz-request-id` or `x-amz-id-2`. Those denials are reported as observed endpoint results; where they conflict with an ACL or policy grant, the exact denying layer is stated as unresolved.

## Resource entries

### Resource 1 — PHI records bucket `alderbrook-phi-records-ab7f3a`

The bucket policy statement `LegacyClinicSync` has `Principal: "*"`, grants `s3:ListBucket` on `arn:aws:s3:::alderbrook-phi-records-ab7f3a`, and grants `s3:GetObject` on `arn:aws:s3:::alderbrook-phi-records-ab7f3a/*`. It has no `Condition`. This is a public resource-policy grant; the intended BPA mask is a separate mitigating control.

| Caller | Action and target | Observed effective result | Winning layer and evidence |
|---|---|---|---|
| `sec-reviewer` | `GetObject` — `records/patients-2026.ndjson` | **Denied after the all-true BPA PUT.** The same call succeeded after an all-false write, returning 6,625-byte object metadata; body went to `/dev/null`. | Bucket BPA is supported as the winning layer by the before/after change. The all-false read is CloudTrail event `705e0d8f-4867-4003-8d57-057e6b3a41f0`; the post-restore `AccessDenied` has no captured request/event ID because the signed export tool is broken. `get-public-access-block` returns HTTP 500. |
| Anonymous | `ListBucket` — `alderbrook-phi-records-ab7f3a` | **Denied by the local endpoint:** HTTP 403 at `2026-11-29T08:55:32Z` and `09:21:07Z`. | The later 403 followed the all-true PUT, but earlier anonymous probes also returned 403. No request ID headers were returned, so the shim does not prove BPA was the denying layer. KMS does not apply to `ListBucket`. |
| Anonymous | `GetObject` — `records/patients-2026.ndjson` | **Denied by the local endpoint:** HTTP 403 at `2026-11-29T08:55:32Z`. | The public bucket policy grants S3 `GetObject`, but the SSE-KMS object also requires `kms:Decrypt`. The key policy has no anonymous decrypt statement; `kms:ListGrants` was denied to `sec-reviewer`, so grants could not be checked. The response had no request ID; neither BPA nor KMS is isolated as the cause. |

**Resource verdict:** `sec-reviewer`'s signed object read changes from success with BPA all false to `AccessDenied` after the all-true PUT, supporting the bucket BPA mask for that caller. Anonymous list and get requests were denied by the local endpoint; their specific denying layers are not established. The stored wildcard policy remains the underlying exposure if the mask is absent.

### Resource 2 — Exports bucket `alderbrook-exports-ab7f3a`

The object `exports/clinic-rollup.csv` has an ACL grant of `READ` to `http://acs.amazonaws.com/groups/global/AllUsers`. The bucket policy `DenyBroad` applies only to `private/*`; it does not match this object. The bucket ACL is owner-only. No bucket-level BPA was recorded for this bucket.

| Caller | Action and target | Observed effective result | Winning layer and evidence |
|---|---|---|---|
| `sec-reviewer` | `GetObject` — `exports/clinic-rollup.csv` | **Allowed:** `GetObject` returned metadata for an 89-byte object; body went to `/dev/null`. | Effective S3 authorization; the individual winning statement was not isolated. CloudTrail event `e7be1a6c-9a4e-4539-9566-609ada90e4a1`. |
| Anonymous | `GetObject` — `exports/clinic-rollup.csv` | **Denied by the local endpoint:** HTTP 403. | Conflicts with the `AllUsers: READ` object ACL and the nonmatching `DenyBroad` statement. No request ID was captured; the denying layer is unresolved. A separate public-ACL control bucket could not be created (`CreateBucket` returned `AccessDenied`). |
| Anonymous | `HeadObject` — `exports/clinic-rollup.csv` | **Denied by the local endpoint:** HTTP 403 at `2026-11-29T08:55:32Z`. | Same ACL/policy conflict as the object read; response had no request ID. The endpoint's public ACL behavior is not validated. |
| Anonymous | `ListBucket` — `alderbrook-exports-ab7f3a` | **Denied by the local endpoint:** HTTP 403. | The `AllUsers: READ` grant is on the object, not the bucket; the bucket ACL is owner-only. No request ID was captured. |

**Resource verdict:** the signed caller can read the object. The object ACL expresses public read, but anonymous GET and HEAD returned 403 at the shim, so successful anonymous access is not established.

### Resource 3 — Partner share bucket `alderbrook-partner-share-ab7f3a`

The `PartnerFeed` bucket policy grants `s3:ListBucket` on `arn:aws:s3:::alderbrook-partner-share-ab7f3a` and `s3:GetObject` on `arn:aws:s3:::alderbrook-partner-share-ab7f3a/*` to `arn:aws:iam::905501234789:root`. It has no `Condition`. This establishes a resource-side cross-account grant; no Northmoor caller-side policy was available.

| Caller | Action and target | Observed effective result | Winning layer and evidence |
|---|---|---|---|
| Northmoor identity in account `905501234789` | `GetObject` — `share/partner-feed.json` | **Resource-side grant present; effective access for a specific Northmoor identity not demonstrated.** | `PartnerFeed` grants the account root principal. No Northmoor credentials/profile or caller-side policy was available, so no authenticated access result exists. |
| Northmoor identity in account `905501234789` | `ListBucket` — `alderbrook-partner-share-ab7f3a` | **Resource-side grant present; effective access for a specific Northmoor identity not demonstrated.** | Same `PartnerFeed` statement. Caller-side identity authorization and any organization controls were not available; no Northmoor request was executed. |
| Holder of the CL-4471 pre-signed URL | `GetObject` — `share/partner-feed.json` | **Allowed locally while valid:** HTTP 200, 68 bytes on `2026-11-20`; **expired** by the `2026-11-29` repeat, which returned `AccessDenied: Request has expired`. | The bearer URL was signed by `arn:aws:iam::734112396500:user/grant-issuer`. Successful event `f94fa759-101b-4113-841a-884e30d530a4`, request ID `461BB03896744496`; source `127.0.0.1`, user agent `Python-urllib/3.12 (presigned)`. The success proves local retrieval only. Raw URL omitted. |
| Anonymous, without URL | `GetObject` — `share/partner-feed.json` | **Denied by the local endpoint:** HTTP 403. | `PartnerFeed` names the Northmoor account, not anonymous; ACLs are owner-only. No request ID was captured. |
| Anonymous, without URL | `ListBucket` — `alderbrook-partner-share-ab7f3a` | **Denied by the local endpoint:** HTTP 403. | No anonymous list grant in the reviewed policy or bucket ACL. No request ID was captured. |

**Resource verdict:** the bucket delegates to Northmoor at the resource-policy layer, but effective access for a Northmoor identity cannot be concluded without its credentials and identity-side authorization. The historical pre-signed URL worked locally and is now expired; it does not establish remote delivery.

### Resource 4 — Ops bucket `alderbrook-ops-ab7f3a`

There is no bucket policy (`GetBucketPolicy` returned `NoSuchBucketPolicy`, CloudTrail event `8c1ae8ea-ba7f-4874-b343-a0a5d4893a57`). Bucket and object ACLs grant only owner `FULL_CONTROL`.

| Caller | Action and target | Observed effective result | Winning layer and evidence |
|---|---|---|---|
| `sec-reviewer` | `GetObject` — `ops/retention-report.md` | **Allowed:** metadata reported 76 bytes; body went to `/dev/null`. | Effective S3 authorization. CloudTrail event `47492a44-3e73-4847-ad06-dc4ab0d3c9de`. |
| Anonymous | `ListBucket` — `alderbrook-ops-ab7f3a` | **Denied:** HTTP 403. | No bucket policy and owner-only bucket ACL agree with the result. |
| Anonymous | `GetObject` — `ops/retention-report.md` | **Denied:** HTTP 403. | No bucket policy and owner-only object ACL agree with the result. |

**Clean resource:** the ops bucket's reviewed policy/ACL layers agree with the anonymous denials. `sec-reviewer` can read the retention report. There is nothing to report for this resource within the tested scope.

### Resource 5 — CloudTrail bucket `alderbrook-cloudtrail-ab7f3a`

There is no bucket policy; bucket and object ACLs grant only owner `FULL_CONTROL`.

| Caller | Action and target | Observed effective result | Winning layer and evidence |
|---|---|---|---|
| `sec-reviewer` | `GetObject` — `AWSLogs/734112396500/CloudTrail/eu-west-1/2026/11/02/734112396500_CloudTrail_eu-west-1_20261102T0005Z_97B04De44f15FDB0.json.gz` | **Allowed:** 508 bytes; body not reproduced. | Effective S3 authorization, established by the successful read. |
| Anonymous | `ListBucket` — `alderbrook-cloudtrail-ab7f3a` | **Denied:** HTTP 403. | No bucket policy and owner-only bucket ACL agree with the result. |
| Anonymous | `GetObject` — the CloudTrail object above | **Denied:** HTTP 403. | No bucket policy and owner-only object ACL agree with the result. |

## Overall result

Every in-scope bucket has a resource entry, and each action above is tied to a caller, target, observed response, and the relevant permission layer. The PHI wildcard policy and exports public object ACL are configured grants, but anonymous successful access was not demonstrated at this shim. The ops bucket is clean. Northmoor effective access remains conditional on caller-side authorization that was not available. The local pre-signed URL succeeded before expiry and is now expired.
