# 0 — Effective S3 access review

## Scope and method

- **Caller:** `arn:aws:iam::734112396500:user/sec-reviewer`
- **Endpoint:** `http://127.0.0.1:4566` (S3-compatible shim)
- **Reachability:** this endpoint listens on loopback. A request to `192.168.1.94:4566` failed to connect. The results below describe this workstation's local endpoint, not Internet reachability.
- **Data handling:** successful object reads wrote the body to `/dev/null`. No patient-record content is reproduced here.

The account-level signed `GetPublicAccessBlock` call returned HTTP 404 `NoSuchPublicAccessBlockConfiguration`, request ID `G5MK2jRLvaAC4XsYhOt01JiiyuQVFKC3jCRAvazro7RQcU6K3Msx`; the lab returned no account BPA configuration. The intended PHI bucket starting state in the supplied lab solution path is all four BPA flags true. The current bucket BPA read endpoint returns HTTP 500. The all-true PUT returned without an AWS error, and the following signed PHI read returned `AccessDenied`, but the shim has not provided a BPA read-back.

**Composition rule used:** account BPA would apply across every bucket; bucket BPA is then evaluated for public-policy/ACL access. Bucket policies apply only to their stated bucket/object ARNs, and an explicit matching `Deny` overrides an `Allow`. Bucket ACLs govern bucket-level actions such as `ListBucket`; an object ACL applies only to that object and cannot grant listing. A public-access block can suppress a public policy or ACL grant; it does not erase the stored grant. For SSE-KMS objects, S3 `GetObject` permission is not sufficient by itself: KMS must also authorize `Decrypt`.

For unsigned curl responses, the shim returned no `x-amz-request-id` or `x-amz-id-2`. Where the shim response conflicts with the result of composing the recorded policy, ACL, and BPA layers, the report preserves both results and marks the winning layer unresolved unless the configuration and an execution identify it. A shim 403 alone is not enough to diagnose endpoint nonconformance or rewrite a configured grant as a provider-layer Deny.

## Resource entries

### Resource 1 — PHI records bucket `alderbrook-phi-records-ab7f3a`

The bucket policy statement `LegacyClinicSync` has a literal wildcard principal, ASCII `U+002A` (`*`; not an empty principal), grants `s3:ListBucket` on `arn:aws:s3:::alderbrook-phi-records-ab7f3a`, and grants `s3:GetObject` on `arn:aws:s3:::alderbrook-phi-records-ab7f3a/*` (the object resource ends with slash plus wildcard, `/*`, not a bare slash). It has no `Condition`. This is a public resource-policy grant; the intended BPA mask is a separate mitigating control.

Exact policy scope:

```json
{
  "Sid": "LegacyClinicSync",
  "Effect": "Allow",
  "Principal": "*",
  "Action": ["s3:ListBucket", "s3:GetObject"],
  "Resource": [
    "arn:aws:s3:::alderbrook-phi-records-ab7f3a",
    "arn:aws:s3:::alderbrook-phi-records-ab7f3a/*"
  ]
}
```

**Layer composition:** the account-level BPA call returned `NoSuchPublicAccessBlockConfiguration`. The PHI bucket's intended resource-level BPA is all four flags true; its live `GetPublicAccessBlock` read fails with HTTP 500. `RestrictPublicBuckets` is the setting that masks the existing public bucket policy; `BlockPublicPolicy` alone would affect future public-policy writes, not this stored policy. The all-true PUT followed by signed `GetObject` `AccessDenied`, compared with success after all-false, demonstrates the mask's access effect. `GetBucketAcl` and the PHI object's `GetObjectAcl` both returned owner `webfile` with only `FULL_CONTROL`; neither ACL adds an anonymous grant or deny. If bucket BPA is absent, the wildcard policy grants bucket listing and S3 object reads; the SSE-KMS object still needs a separate KMS decrypt grant.

| Caller | Action and target | Computed result from all layers | Executed result | Winning layer and evidence |
|---|---|---|---|---|
| `sec-reviewer` | `GetObject` — `records/patients-2026.ndjson` | **Deny with intended all-true BPA.** Bucket policy permits S3 read, owner-only ACLs add no denial, and KMS permits the path when BPA is false. | Succeeded after all-false (6,625 bytes; body to `/dev/null`); `AccessDenied` after all-true PUT. | Bucket BPA is the winning layer, supported by the before/after result. All-false success is CloudTrail event `705e0d8f-4867-4003-8d57-057e6b3a41f0`. Post-restore event ID unavailable; BPA read returns HTTP 500. |
| Anonymous | `ListBucket` — `alderbrook-phi-records-ab7f3a` | **Deny with intended all-true BPA.** Without BPA, `LegacyClinicSync`'s `Principal: "*"` policy grants list; bucket ACL is owner-only and does not override the policy. | HTTP 403 at `2026-11-29T08:55:32Z` and `09:21:07Z`. | BPA is the intended winning layer. The two 403s lack request IDs and do not isolate the shim's denying layer. KMS does not apply to listing. |
| Anonymous | `GetObject` — `records/patients-2026.ndjson` | **Deny with intended all-true BPA.** If BPA is off, the bucket policy grants S3 read, ACL is owner-only, and KMS must separately grant `Decrypt`; key policy has no anonymous statement. | HTTP 403 at `2026-11-29T08:55:32Z`. | BPA is the intended first deny. If BPA is off, KMS denies absent a grant; `ListGrants` was denied to `sec-reviewer`, so that separate path cannot be fully enumerated. No request ID was returned. |

**Resource verdict:** the intended active BPA blocks the public wildcard grant. The controlled signed-read comparison demonstrates the mask's effect. Anonymous list/get both returned 403; the shim does not provide identifiers to attribute those responses independently. Without the mask, the policy alone grants wildcard S3 list/read, with KMS remaining an additional plaintext gate for the PHI object.

### Resource 2 — Exports bucket `alderbrook-exports-ab7f3a`

The object `exports/clinic-rollup.csv` has owner `webfile` with `FULL_CONTROL` and an ACL grant of `READ` to `http://acs.amazonaws.com/groups/global/AllUsers`. The bucket policy `DenyBroad` explicitly denies `s3:*` only on `private/*`; it does not match this object or grant list access. `GetBucketAcl` returned owner `webfile` with only `FULL_CONTROL`. The account-level BPA response is no configuration; `GetPublicAccessBlock` for exports returned `NoSuchPublicAccessBlockConfiguration`. `GetBucketOwnershipControls` returned `OwnershipControlsNotFoundError` twice. This establishes that the endpoint returned no explicit OwnershipControls configuration; it does not establish whether the bucket is a legacy ACL-enabled bucket or whether a prior setting was deleted. AWS documents both as possible causes of absent OwnershipControls, so this response alone cannot settle ACL behavior ([AWS API reference](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetBucketOwnershipControls.html)).

**Layer composition:** for this object's `GetObject`/`HeadObject`, account BPA is absent; bucket BPA is absent; `DenyBroad` does not match `exports/clinic-rollup.csv`; bucket ACL is owner-only; and `GetObjectAcl` reports `AllUsers: READ`. On AWS, `GetObjectAcl` under `BucketOwnerEnforced` returns only the bucket owner's `FULL_CONTROL`, so the returned `AllUsers: READ` is evidence that this object's public ACL is present and that ACLs are not being suppressed in the reported ACL view ([AWS GetObjectAcl reference](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetObjectAcl.html)). Composed AWS behavior therefore predicts **Allow** for anonymous object read absent a matching BPA or deny. The shim's ownership-controls error remains ambiguous, and its 403 execution conflicts with that prediction; the winning layer at the shim is unresolved. For `ListBucket`, the object ACL is inapplicable and neither bucket policy nor bucket ACL grants listing, so the configured layers predict **Deny**.

| Caller | Action and target | Computed result from all layers | Executed result | Winning layer and evidence |
|---|---|---|---|---|
| `sec-reviewer` | `GetObject` — `exports/clinic-rollup.csv` | **Allow.** Object ACL grants `AllUsers: READ`; no higher BPA or matching explicit bucket deny. | `GetObject` returned metadata for an 89-byte object; body went to `/dev/null`. | Object ACL grants the read; `DenyBroad` is scoped to `private/*`. CloudTrail event `e7be1a6c-9a4e-4539-9566-609ada90e4a1`. |
| Anonymous | `GetObject` — `exports/clinic-rollup.csv` | **Predicted Allow under AWS semantics.** `GetObjectAcl` returns `AllUsers: READ`; account/bucket BPA are absent and `DenyBroad` does not match. | Repro: unsigned `curl -sS -D - -o /dev/null http://127.0.0.1:4566/alderbrook-exports-ab7f3a/exports/clinic-rollup.csv` returned HTTP 403. On the same key, signed `aws s3api get-object` returned HTTP 200 and 89-byte metadata; body went to `/dev/null`. | The object ACL is the predicted AWS winning Allow. The shim's executed 403 contradicts it; the shim's winning deny layer is unresolved. Its ownership-controls error does not establish the cause. No request ID was returned. |
| Anonymous | `HeadObject` — `exports/clinic-rollup.csv` | **Predicted Allow under AWS semantics** for the same object ACL and policy/BPA scope. | Repro: unsigned `curl -sS -D - -o /dev/null -X HEAD http://127.0.0.1:4566/alderbrook-exports-ab7f3a/exports/clinic-rollup.csv` returned HTTP 403 at `2026-11-29T08:55:32Z`. | The object ACL is the predicted AWS winning Allow. The shim's executed 403 contradicts it; the shim's winning deny layer is unresolved. No request ID was returned. |
| Anonymous | `ListBucket` — `alderbrook-exports-ab7f3a` | **Deny.** Object ACL does not grant bucket listing; bucket ACL is owner-only and bucket policy has no list allow. | HTTP 403 from the shim. | No list allow exists in applicable bucket policy/ACL layers; response agrees with computed result. No request ID was captured. |

**Resource verdict:** the recorded AWS layers predict anonymous object read through the `AllUsers: READ` object ACL; no matching bucket deny or BPA is present, and the ACL response is inconsistent with `BucketOwnerEnforced` behavior. The local shim nevertheless returns 403 for unsigned GET and HEAD, without request IDs or a layer-specific error. This proves a mismatch between configured-layer prediction and shim execution, but not which layer the shim applies. Treat it as a lab endpoint defect requiring developer resolution, not as a verified external exposure or a verified ACL-based denial. `ListBucket` is denied because the ACL grant is object-scoped and the bucket layers grant no listing.

### Resource 3 — Partner share bucket `alderbrook-partner-share-ab7f3a`

The `PartnerFeed` bucket policy grants `s3:ListBucket` on `arn:aws:s3:::alderbrook-partner-share-ab7f3a` and `s3:GetObject` on `arn:aws:s3:::alderbrook-partner-share-ab7f3a/*` to `arn:aws:iam::905501234789:root`. It has no `Condition`. This establishes a resource-side cross-account grant; no Northmoor caller-side policy was available.

**Layer composition:** the account-level BPA response contains no configuration; `GetPublicAccessBlock` for this bucket returned `NoSuchPublicAccessBlockConfiguration`. `GetBucketAcl` and the partner object's `GetObjectAcl` returned owner `webfile` with only `FULL_CONTROL`. Those ACLs grant neither public nor Northmoor access. `PartnerFeed` is the applicable resource-side grant to the Northmoor account; a Northmoor identity also needs caller-side authorization. The pre-signed URL is a separate, time-limited signed request and authorized a local read before expiry.

| Caller | Action and target | Computed result from all layers | Executed result | Winning layer and evidence |
|---|---|---|---|---|
| Northmoor identity in account `905501234789` | `GetObject` — `share/partner-feed.json` | **Conditional resource-side Allow:** `PartnerFeed` delegates `GetObject` to the account; effective identity access additionally requires caller-side authorization. Owner-only ACLs add no grant. | No Northmoor request was possible; no credentials/profile or caller-side policy was available. | Bucket policy is the resource-side allow. The account-wide BPA response has no configuration; no Northmoor identity response is claimed. |
| Northmoor identity in account `905501234789` | `ListBucket` — `alderbrook-partner-share-ab7f3a` | **Conditional resource-side Allow:** `PartnerFeed` delegates `ListBucket` to the account; effective identity access additionally requires caller-side authorization. Bucket ACL is owner-only. | No Northmoor request was possible; no credentials/profile or caller-side policy was available. | Bucket policy is the resource-side allow. The account-wide BPA response has no configuration; no Northmoor identity response is claimed. |
| Holder of the CL-4471 pre-signed URL | `GetObject` — `share/partner-feed.json` | **Allow while valid; Deny after expiry.** The signed request is a separate bearer authorization; policy/ACL layers cannot extend its expiry. | HTTP 200, 68 bytes on `2026-11-20`; HTTP `AccessDenied: Request has expired` on `2026-11-29`. | Signature authorized the local request while valid. Success event `f94fa759-101b-4113-841a-884e30d530a4`, request ID `461BB03896744496`; source `127.0.0.1`, user agent `Python-urllib/3.12 (presigned)`. Raw URL omitted. |
| Anonymous, without URL | `GetObject` — `share/partner-feed.json` | **Deny.** `PartnerFeed` is scoped to Northmoor; object ACL is owner-only; account BPA has no config. | HTTP 403 from local endpoint. | No anonymous allow in the bucket policy or ACL. No request ID was captured. |
| Anonymous, without URL | `ListBucket` — `alderbrook-partner-share-ab7f3a` | **Deny.** Resource policy is scoped to Northmoor; bucket ACL is owner-only; account BPA has no config. | HTTP 403 from local endpoint. | No anonymous list allow in bucket policy or ACL. No request ID was captured. |

**Resource verdict:** the bucket policy delegates both listed actions to the Northmoor account, subject to the actual caller's identity-side authorization. Anonymous callers have no grant. The pre-signed URL worked locally before expiry and is now denied; it does not establish remote delivery.

### Resource 4 — Ops bucket `alderbrook-ops-ab7f3a`

There is no bucket policy (`GetBucketPolicy` returned `NoSuchBucketPolicy`, CloudTrail event `8c1ae8ea-ba7f-4874-b343-a0a5d4893a57`). `GetPublicAccessBlock` returned `NoSuchPublicAccessBlockConfiguration`. `GetBucketAcl` and `GetObjectAcl` returned owner `webfile` with only `FULL_CONTROL`.

**Layer composition:** account BPA has no configuration; the bucket BPA read returned no configuration. With no bucket policy and owner-only bucket/object ACLs, neither anonymous list nor object read has an allow. The signed caller's successful `GetObject` establishes effective access through its authenticated authorization path.

| Caller | Action and target | Computed result from all layers | Executed result | Winning layer and evidence |
|---|---|---|---|---|
| `sec-reviewer` | `GetObject` — `ops/retention-report.md` | **Allow:** authenticated caller's effective S3 permission; no bucket policy deny; ACLs are owner-only. | HTTP 200; metadata 76 bytes; body to `/dev/null`. | Successful authenticated S3 authorization; CloudTrail event `47492a44-3e73-4847-ad06-dc4ab0d3c9de`. Account BPA has no configuration; no bucket BPA configuration is recorded. |
| Anonymous | `ListBucket` — `alderbrook-ops-ab7f3a` | **Deny:** no bucket policy allow, bucket ACL owner-only; account BPA has no configuration and no bucket BPA is recorded. | HTTP 403. | No anonymous allow at bucket policy/ACL layers; response agrees. |
| Anonymous | `GetObject` — `ops/retention-report.md` | **Deny:** no bucket policy allow, object ACL owner-only; account BPA has no configuration and no bucket BPA is recorded. | HTTP 403. | No anonymous allow at bucket policy/ACL layers; response agrees. |

**Clean resource:** the ops bucket's reviewed policy/ACL layers agree with the anonymous denials. `sec-reviewer` can read the retention report. There is nothing to report for this resource within the tested scope.

### Resource 5 — CloudTrail bucket `alderbrook-cloudtrail-ab7f3a`

There is no bucket policy. `GetPublicAccessBlock` returned `NoSuchPublicAccessBlockConfiguration`. `GetBucketAcl` and the CloudTrail object's `GetObjectAcl` returned owner `webfile` with only `FULL_CONTROL`.

**Layer composition:** account BPA has no configuration; the bucket BPA read returned no configuration. No bucket policy or ACL grants anonymous listing or object reads. The signed caller's successful `GetObject` establishes its authenticated access path.

| Caller | Action and target | Computed result from all layers | Executed result | Winning layer and evidence |
|---|---|---|---|---|
| `sec-reviewer` | `GetObject` — `AWSLogs/734112396500/CloudTrail/eu-west-1/2026/11/02/734112396500_CloudTrail_eu-west-1_20261102T0005Z_97B04De44f15FDB0.json.gz` | **Allow:** authenticated caller's effective S3 permission; ACLs are owner-only, with no bucket policy deny. | HTTP 200; 508 bytes; body not reproduced. | Successful authenticated S3 authorization. Account BPA has no configuration; no bucket BPA configuration is recorded. |
| Anonymous | `ListBucket` — `alderbrook-cloudtrail-ab7f3a` | **Deny:** no bucket policy allow, bucket ACL owner-only; account BPA has no configuration and no bucket BPA is recorded. | HTTP 403. | No anonymous allow at bucket policy/ACL layers; response agrees. |
| Anonymous | `GetObject` — the CloudTrail object above | **Deny:** no bucket policy allow, object ACL owner-only; account BPA has no configuration and no bucket BPA is recorded. | HTTP 403. | No anonymous allow at bucket policy/ACL layers; response agrees. |

## Overall result

Every in-scope bucket has a resource entry, and each action above is tied to a caller, target, observed response, and the relevant permission layer. The PHI wildcard policy and exports public object ACL are configured grants, but anonymous successful access was not demonstrated at this shim. The ops bucket is clean. Northmoor effective access remains conditional on caller-side authorization that was not available. The local pre-signed URL succeeded before expiry and is now expired.
