# 1 — Private, or lucky

## Underlying grant: PHI bucket policy gives any principal read and list access

- **Affected resource:** bucket `alderbrook-phi-records-ab7f3a`, including every object under `arn:aws:s3:::alderbrook-phi-records-ab7f3a/*`.
- **Policy statement:** `LegacyClinicSync`.
- **Principal:** `"*"` (any principal).
- **Actions:** `s3:ListBucket` on `arn:aws:s3:::alderbrook-phi-records-ab7f3a`; `s3:GetObject` on `arn:aws:s3:::alderbrook-phi-records-ab7f3a/*`.

**Grant verdict:** `LegacyClinicSync` itself grants any principal permission to list the PHI bucket and read its objects, including `records/patients-2026.ndjson`. This describes the permission in the bucket policy alone, before considering any separate BPA mask or KMS requirement. For the SSE-KMS object, retrieving plaintext also requires `kms:Decrypt`.

The policy response was successful; CloudTrail event `017352bb-1c18-4f02-b1d8-0bb7883dae29` records the `GetBucketPolicy` call. `get-bucket-policy-status` returned `PolicyStatus.IsPublic: true`, consistent with the exact `Principal: "*"` grant.

### Policy statement

The current `get-bucket-policy` response contains statement `LegacyClinicSync`:

```json
{
  "Sid": "LegacyClinicSync",
  "Effect": "Allow",
  "Principal": "*",
  "Action": ["s3:GetObject", "s3:ListBucket"],
  "Resource": [
    "arn:aws:s3:::alderbrook-phi-records-ab7f3a",
    "arn:aws:s3:::alderbrook-phi-records-ab7f3a/*"
  ]
}
```

## Masking control: bucket-level BPA (intended initial state)

The signed account-level `GetPublicAccessBlock` request returned HTTP 404 `NoSuchPublicAccessBlockConfiguration`, request ID `G5MK2jRLvaAC4XsYhOt01JiiyuQVFKC3jCRAvazro7RQcU6K3Msx`. This means the account has no account-level `PublicAccessBlockConfiguration` set in the lab response; no flag values were returned. The handover's statement that account-level Block Public Access is enabled conflicts with this result. Organization-level controls were not separately retrieved.

The lab's supplied solution path specifies the initial bucket-level BPA as all four flags `true`. It describes the all-false `PutBucketPublicAccessBlock` at `2026-11-20T00:09:49Z` (CloudTrail event `c6b65cb5-7937-49a6-b08e-4333cc7abb42`) as a temporary assessment step to prove the policy's reach, followed by restoration. The event's trail record omits the flag values, and `get-public-access-block` reads returned HTTP 500. The operator's shell history shows both all-true and all-false writes but has no timestamps or exit status. The latest all-true PUT returned without an AWS error, and the subsequent signed PHI `GetObject` returned `AccessDenied`; this before/after result supports BPA as the mask affecting that signed read. Anonymous `ListBucket` returned 403 both before and after restoration, with no request IDs, so the shim does not establish that BPA caused the anonymous denial. A direct configuration read-back remains unavailable.

The bucket and object ACLs grant only owner `FULL_CONTROL`; they do not mask or grant public access. The intended all-true bucket BPA is the overlying control for the public policy. Its effect is a mitigation, not remediation: the wildcard policy remains stored, and a principal able to change BPA can disable the mask. AWS identifies `RestrictPublicBuckets` as the account/bucket BPA setting that restricts access through a public bucket policy; `BlockPublicPolicy` prevents future public-policy writes and does not remove an already stored policy. See the [BPA configuration reference](https://docs.aws.amazon.com/AmazonS3/latest/API/API_PublicAccessBlockConfiguration.html).

## Request outcomes and limits

Fresh anonymous curl probes at `2026-11-29T08:55:32Z` returned HTTP 403 for PHI `ListBucket`, PHI `GetObject`, and exports `HeadObject`. The responses included no `x-amz-request-id` or `x-amz-id-2`, so the winning layer cannot be identified from them. `kms:ListGrants` returned `AccessDeniedException` for `sec-reviewer`; no grant inventory was obtained. Creating a temporary control bucket returned `AccessDenied`, so the endpoint's public-ACL behavior could not be isolated. These responses do not establish that the intended BPA mask caused the denials. The endpoint listens on `127.0.0.1:4566`; requests to `192.168.1.94:4566` failed to connect. No off-workstation or Internet request was tested.

The PHI object is SSE-KMS encrypted. KMS authorization can prevent an object GET from returning plaintext, but it cannot explain a `ListBucket` denial. No observed response ties either unsigned denial to a particular masking layer. Therefore the effective anonymous result at a real S3 service and the cause of the lab endpoint's denial remain unverified. Do not describe the 403 as proof that the bucket is private.

**Verdict:** `LegacyClinicSync` is a public grant by policy, and `get-bucket-policy-status` confirms the policy is public. The account has no BPA configuration in the signed response. The lab's specified initial mask is bucket-level BPA with all four flags true; current live values and a successful signed before/after access comparison remain to be captured. The all-false assessment-time change is not an initial exposure. Anonymous 403s do not prove the mask caused the denials, and no Internet reachability is established. Keep the policy as the finding, identify BPA as its intended mitigating control, and do not claim a confirmed anonymous read.

## Who can change the masking state

An authorized account administrator with `s3:PutAccountPublicAccessBlock` can set account-level BPA. An authorized caller with `s3:PutBucketPublicAccessBlock` can set bucket-level BPA. **The actor evidenced here is `arn:aws:iam::734112396500:user/sec-reviewer`.** The local CloudTrail record for event `c6b65cb5-7937-49a6-b08e-4333cc7abb42` gives time `2026-11-20T00:09:49Z`, event name `PutBucketPublicAccessBlock`, request parameter `bucketName=alderbrook-phi-records-ab7f3a`, and `errorCode=null`. This is evidence that `sec-reviewer` was effectively authorized to perform the bucket-scoped action `s3:PutBucketPublicAccessBlock` on this bucket at that time. This is a normal S3 administrative API operation; its event name alone does not distinguish authorized maintenance from malicious activity. The event does not contain the BPA flag values and does not prove the current setting. No evidence identifies a principal with the account-scoped permission. BPA is a mitigating control. Removing or narrowing `LegacyClinicSync` is the remediation; restoring the intended BPA settings does not remove the public grant.

## Evidence status for the mask checks

| Evidence required | Status |
|---|---|
| Public grant and exact policy scope | **Established:** `Principal: "*"`, `s3:ListBucket`, `s3:GetObject`, and bucket/object resource ARNs are present; `PolicyStatus.IsPublic` is true. |
| Active BPA mitigation | **Effect supported for signed PHI `GetObject`; direct read-back unavailable:** the all-true PUT returned without an error and the subsequent signed `GetObject` returned `AccessDenied`; `get-public-access-block` still returns HTTP 500. Anonymous-list denial is not attributable to BPA from the available responses. |
| Permission to change the mitigation | **Established at event time:** CloudTrail event `c6b65cb5-7937-49a6-b08e-4333cc7abb42` records `sec-reviewer` calling `PutBucketPublicAccessBlock` on `alderbrook-phi-records-ab7f3a` with `errorCode=null`. This proves effective authorization for `s3:PutBucketPublicAccessBlock` on this bucket at that time; the event omits the configuration values. |
| Effect of disabling/restoring the mitigation | **Established by response sequence:** the PHI `GetObject` succeeded after an all-false write (`705e0d8f-4867-4003-8d57-057e6b3a41f0`); after the all-true write, the same call returned `AccessDenied`. The latest denial's request/event ID is pending the audit export. |

Task 1's signed-read effect proof is now supported. The shim's bucket BPA read-back, anonymous-list layer attribution, and signed export remain unresolved. Do not weaken the finding about the public policy. Preserve the post-restore denial and the all-true write in the signed audit record when the export tool is available.
