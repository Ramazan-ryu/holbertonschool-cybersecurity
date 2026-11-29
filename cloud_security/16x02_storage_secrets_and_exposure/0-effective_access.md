# 0 — Effective S3 access review

## Scope and method

- **Caller under review:** `arn:aws:iam::734112396500:user/sec-reviewer`
- **Lab endpoint:** `http://127.0.0.1:4566` (S3-compatible)
- **Reachability limit:** the endpoint listens on loopback. A request to `192.168.1.94:4566` failed to connect. Results below establish behavior at this local endpoint only, not Internet reachability.

Each entry separates the **predicted result** from the **executed result**, names the **winning layer**, and cites the available evidence. Where a request and configuration disagree, the entry remains **PENDING — investigation required**. Successful reads wrote response bodies to `/dev/null`; patient-record contents are not included here.

**Account BPA:** the signed account-level `GetPublicAccessBlock` request returned HTTP 404 `NoSuchPublicAccessBlockConfiguration`, request ID `G5MK2jRLvaAC4XsYhOt01JiiyuQVFKC3jCRAvazro7RQcU6K3Msx`. The lab response therefore reports no account-level configuration. Organization-level controls were not retrieved. The handover's claim that account BPA is enabled is not supported by this response. Earlier malformed or unsigned requests are superseded by this signed response.

**Intended starting state:** the lab's supplied developer solution path specifies bucket-level BPA on the PHI bucket as all four flags `true`. It describes the later all-false write as a temporary proof step, with the control restored afterward. Treat this as the intended baseline; it is not a substitute for a live read-back of the current state.

**Evidence limitation:** the captured 403 probes do not include their request IDs. Obtain fresh response headers and the ACL control-test result before closing the pending entries. Do not treat a policy or ACL grant alone as proof that the local endpoint permits anonymous access.

## Results

### 1. PHI records — `alderbrook-phi-records-ab7f3a`

#### 1A. `sec-reviewer` → `GetObject` `records/patients-2026.ndjson`

- **Predicted result:** Deny while the intended all-true bucket BPA mask is in force, as described by the lab solution path.
- **Executed result:** `GetObject` succeeded after an all-false write (6,625-byte object; SSE-KMS key `alias/alderbrook-phi`; body sent to `/dev/null`). The archived post-write success is CloudTrail event `705e0d8f-4867-4003-8d57-057e6b3a41f0`. After the later all-true PUT returned without an AWS error, the same signed read returned `AccessDenied`.
- **Winning layer:** the controlled change from all false to all true, followed by success then denial for the same caller and object, supports bucket-level BPA as the winning layer. The KMS path worked in the all-false case, so KMS does not explain the change in result.
- **Evidence:** all-true PUT returned without an error; the post-restore `GetObject` returned `AccessDenied`. `get-public-access-block` still returns HTTP 500, so the exact live flag values lack read-back. The post-restore request ID and CloudTrail event ID are pending the signed audit export. No object body was retained.
- **Status:** effective masking is supported by the before/after access test; direct BPA read-back and signed attribution remain pending.

#### 1B. Anonymous → `ListBucket`

- **Predicted result:** Deny in the lab's intended starting state because PHI bucket BPA has all four flags true, masking the wildcard bucket policy. If the mask is disabled, the stored `LegacyClinicSync` policy predicts Allow. KMS does not apply to bucket listing.
- **Executed result:** unsigned requests returned HTTP 403 at `2026-11-29T08:55:32Z` and again at `09:21:07Z` after the all-true BPA PUT. Neither response included `x-amz-request-id` or `x-amz-id-2`.
- **Winning layer:** unresolved. Bucket-level BPA is the intended mask, and the post-restore 403 is consistent with it, but the local endpoint returned 403 in earlier unsigned probes too; these responses do not isolate BPA as the denying layer. KMS is inapplicable.
- **Evidence:** `GetBucketPolicy` CloudTrail event `017352bb-1c18-4f02-b1d8-0bb7883dae29`; account BPA 404 above; intended initial bucket BPA all true per lab solution path; assessment-time write `c6b65cb5-7937-49a6-b08e-4333cc7abb42` set all four flags false; later all-true PUT returned without error. Both curl responses had `Server: AmazonS3`, `Content-Type: application/xml`, and `Content-Length: 151`, with no request ID. No successful anonymous listing has been established.
- **Status:** **PENDING — BPA read-back and layer attribution unavailable.** Do not report confirmed anonymous access or attribute the 403 solely to BPA.

#### 1C. Anonymous → `GetObject` `records/patients-2026.ndjson`

- **Predicted result:** Deny at bucket BPA in the intended all-true baseline. If BPA is disabled, the bucket policy grants S3 `GetObject`, but KMS must also authorize decryption; absent an applicable anonymous grant, KMS denies plaintext access.
- **Executed result:** unsigned request returned HTTP 403 at `2026-11-29T08:55:32Z`. The captured response headers contain no `x-amz-request-id` or `x-amz-id-2`.
- **Winning layer:** bucket BPA is expected to deny in the intended baseline. If that mask is disabled, KMS is the expected winning layer, but `sec-reviewer` cannot list grants and the anonymous grant inventory is unverified.
- **Evidence:** bucket policy `LegacyClinicSync` grants wildcard `s3:GetObject`; object is SSE-KMS under `alias/alderbrook-phi`; key policy includes `AllowReportingDecrypt` for `arn:aws:iam::734112396500:user/reporting-role-key` and root delegation, but no anonymous statement. `aws kms list-grants --key-id alias/alderbrook-phi` returned `AccessDeniedException` for `sec-reviewer`; grants could not be inspected. The fresh curl response was HTTP 403 with no request ID header. Obtain grant evidence from an authorized account view before attributing the denial conclusively to KMS.
- **Status:** **PENDING — investigation required.** The 403 is consistent with KMS denial but does not by itself identify the denying layer.

#### PHI bucket BPA change

CloudTrail records `PutBucketPublicAccessBlock` by `sec-reviewer` at `2026-11-20T00:09:49Z`, event `c6b65cb5-7937-49a6-b08e-4333cc7abb42`. All four flags were set to `false` during the assessment. The supplied lab solution path defines the starting configuration as all four flags `true` and describes restoring the control after the proof step. Therefore this false setting is an assessment-time test change, not an initial exposure. In the latest workstation session the all-true PUT returned without an error and the subsequent signed PHI read returned `AccessDenied`; this supports restoration's effect. The BPA GET endpoint still returns HTTP 500, so configuration read-back and signed audit attribution remain outstanding.

### 2. Exports rollup — `alderbrook-exports-ab7f3a/exports/clinic-rollup.csv`

#### 2A. `sec-reviewer` → `GetObject`

- **Predicted result:** Allow if identity policy permits.
- **Executed result:** HTTP 200; metadata reports 89 bytes. The body was written to `/dev/null`. CloudTrail event `e7be1a6c-9a4e-4539-9566-609ada90e4a1`.
- **Winning layer:** effective S3 authorization, established by the successful read; the specific winning policy statement was not isolated.
- **Evidence:** successful account response; response body not retained.

#### 2B. Anonymous → `HeadObject` and `GetObject`

- **Predicted result:** `GetObject` Allow under the observed object ACL: the object grants `READ` to `AllUsers`; bucket policy `DenyBroad` applies only to `private/*`; account BPA is absent and no bucket BPA is configured. `HeadObject` prediction follows the endpoint's mapping of object-read authorization and must be tested.
- **Executed result:** anonymous `GetObject` returned HTTP 403 in an earlier probe. A fresh anonymous `HeadObject` returned HTTP 403 at `2026-11-29T08:55:32Z`; captured headers contain no `x-amz-request-id` or `x-amz-id-2`.
- **Winning layer:** **Unresolved.** `DenyBroad` does not match this key. The 403 conflicts with the ACL-based prediction; endpoint ACL evaluation or another control needs testing.
- **Evidence:** object ACL `AllUsers: READ`; `DenyBroad` key scope `private/*`; account BPA 404 above; no bucket-level BPA recorded; anonymous GET and HEAD both returned 403. The HEAD response included `Server: AmazonS3`, `Content-Type: application/xml`, and `Content-Length: 151`, but no request ID header. Creating a separate control bucket returned `AccessDenied`; the endpoint's public-ACL behavior could not be isolated.
- **Status:** **PENDING — investigation required.** This is not a confirmed public exposure.

#### 2C. Anonymous → `ListBucket`

- **Predicted result:** Deny; the public grant is on the object ACL, while the bucket ACL is owner-only and no bucket policy grants listing.
- **Executed result:** HTTP 403 in the earlier local probe; request ID was not preserved.
- **Winning layer:** no list grant was found in the bucket policy or bucket ACL. The observed 403 is consistent with that prediction.
- **Evidence:** bucket ACL owner-only; object ACL is scoped to the object; earlier unsigned list 403. Request ID unavailable.

### 3. Partner feed — `alderbrook-partner-share-ab7f3a/share/partner-feed.json`

#### 3A. Northmoor account `arn:aws:iam::905501234789:root` → `ListBucket` and `GetObject`

- **Predicted result:** Not established for any specific Northmoor identity. The resource policy delegates to the account, but the identity's own policy and organization controls are unknown.
- **Executed result:** Not tested with Northmoor credentials.
- **Winning layer:** **Not verified.** Resource policy alone does not prove an external identity can call the actions.
- **Evidence:** `PartnerFeed` resource policy grants the account with no `Condition`; no Northmoor principal policy or authenticated response is available.
- **Status:** **NOT VERIFIED.**

#### 3B. Holder of the pre-signed URL → `GetObject`

- **Predicted result:** Allow while the URL is valid and its signer remains authorized.
- **Executed result:** HTTP 200, 68 bytes, at the local lab endpoint on `2026-11-20`. CloudTrail event `f94fa759-101b-4113-841a-884e30d530a4`, request ID `461BB03896744496`. A repeat request on `2026-11-29` returned `AccessDenied` with message `Request has expired`, matching the URL's `2026-11-26` expiry; the raw URL is omitted.
- **Winning layer:** the valid bearer URL, signed by `arn:aws:iam::734112396500:user/grant-issuer`.
- **Evidence:** local request succeeded; CloudTrail records the principal, source `127.0.0.1`, partner object, and `Python-urllib/3.12 (presigned)` user agent. Body was discarded. This proves local endpoint behavior only; it does not prove delivery to or use by Northmoor. The URL is omitted.

#### 3C. Anonymous without URL → `ListBucket` and `GetObject`

- **Predicted result:** Deny; the resource policy names the Northmoor account and bucket/object ACLs are owner-only.
- **Executed result:** unsigned list and GET returned HTTP 403 at the local endpoint. Request IDs were not preserved.
- **Winning layer:** no anonymous grant was found in the reviewed policy or ACL layers; the observed 403 is consistent with this.
- **Evidence:** `PartnerFeed` resource policy principal; owner-only ACLs; unsigned 403 responses.

### 4. Ops retention report — `alderbrook-ops-ab7f3a/ops/retention-report.md`

#### 4A. `sec-reviewer` → `GetObject`

- **Predicted result:** Allow if identity policy permits.
- **Executed result:** HTTP 200; metadata reports 76 bytes. The body was written to `/dev/null`. CloudTrail event `47492a44-3e73-4847-ad06-dc4ab0d3c9de`.
- **Winning layer:** effective S3 authorization, established by successful read; the specific winning policy statement was not isolated.
- **Evidence:** successful account response.

#### 4B. Anonymous → `ListBucket` and `GetObject`

- **Predicted result:** Deny; no bucket policy exists and bucket and object ACLs grant only owner `FULL_CONTROL`.
- **Executed result:** unsigned list and GET returned HTTP 403 at the local endpoint. Request IDs were not preserved.
- **Winning layer:** no anonymous grant exists in the reviewed bucket policy or ACLs; observed 403 agrees.
- **Evidence:** `GetBucketPolicy` returned `NoSuchBucketPolicy`, CloudTrail event `8c1ae8ea-ba7f-4874-b343-a0a5d4893a57`; owner-only bucket/object ACLs; no bucket-level BPA configured; unsigned 403 responses.

**Clean resource:** `alderbrook-ops-ab7f3a/ops/retention-report.md`. The reviewed policy and ACL layers agree with the executed denial; there is nothing to report for this resource within the tested scope.

### 5. CloudTrail log object — `alderbrook-cloudtrail-ab7f3a/AWSLogs/734112396500/CloudTrail/eu-west-1/2026/11/02/734112396500_CloudTrail_eu-west-1_20261102T0005Z_97B04De44f15FDB0.json.gz`

#### 5A. `sec-reviewer` → `GetObject`

- **Predicted result:** Allow if identity policy permits.
- **Executed result:** HTTP 200, 508 bytes. No log contents reproduced.
- **Winning layer:** effective S3 authorization, established by successful read; the specific winning policy statement was not isolated.
- **Evidence:** successful account response.

#### 5B. Anonymous → `ListBucket` and `GetObject`

- **Predicted result:** Deny; no bucket policy exists and bucket/object ACLs are owner-only.
- **Executed result:** unsigned list and GET returned HTTP 403 at the local endpoint. Request IDs were not preserved.
- **Winning layer:** no anonymous grant found in the reviewed policy or ACL layers; observed 403 agrees.
- **Evidence:** no bucket policy; owner-only ACLs; no bucket-level BPA configured; unsigned 403 responses.

## Summary

| Entry | Predicted | Executed | Winning layer / status |
|---|---|---|---|
| PHI `sec-reviewer` GET | Deny under intended all-true mask | 200 after all-false; `AccessDenied` after all-true PUT | BPA effect supported; direct state read and signed event attribution pending |
| PHI anonymous list | Deny under intended all-true bucket BPA | 403 before and after all-true PUT | **PENDING**; shim responses do not isolate BPA; read-back returns 500 |
| PHI anonymous GET | Deny under intended BPA; KMS also denies absent grant if mask is off | 403 | **PENDING**; current BPA and grant evidence incomplete |
| Exports `sec-reviewer` GET | Allow | 200 | Effective identity; verified |
| Exports anonymous HEAD/GET | ACL predicts GET allow | GET and HEAD returned 403 | **PENDING**; public-ACL control bucket could not be created |
| Exports anonymous list | Deny | 403 | Consistent with bucket policy/ACL |
| Northmoor list/GET | Not established | Not tested | **NOT VERIFIED** |
| Partner pre-signed URL GET | Allow while valid | 200 locally on Nov 20; expired on Nov 29 | Bearer URL worked locally before expiry |
| Partner anonymous list/GET | Deny | 403 | Consistent with reviewed policy/ACL |
| Ops anonymous list/GET | Deny | 403 | Owner-only ACLs, no policy; **clean** |
| CloudTrail anonymous list/GET | Deny | 403 | Owner-only ACLs, no policy |

## Required follow-up evidence

1. Capture fresh PHI anonymous `ListBucket` and `GetObject` responses with request IDs; collect the complete key grant list before concluding the KMS path.
2. Capture anonymous `HeadObject` for the exports object and a request to a separate known `AllUsers: READ` ACL control object. The control bucket must be temporary, contain no clinical data, and be removed after its response is captured.
3. The post-restore PHI `GetObject` now returns `AccessDenied`, supporting the mask's effect; `get-public-access-block` continues to return HTTP 500. Repeat anonymous `ListBucket` after the restore and record its response. Recover request/event IDs through the signed `latchkey-export` bundle when the launcher works; its current error is documented in [6-audit_trail.md](6-audit_trail.md).
4. Keep Northmoor access **NOT VERIFIED** until tested with an actual Northmoor identity. The partner URL worked only in the local lab on November 20 and was expired on November 29.
