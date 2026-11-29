# 5 — Close it, prove it, count the cost

## Selected remediation: deny the exposed principal at the PHI bucket

The applied replacement policy is `phi-records-policy.json`. It removes the `LegacyClinicSync` wildcard `Allow` and explicitly denies `s3:GetObject` and `s3:ListBucket` to `arn:aws:iam::734112396500:user/reporting-role-key` on the PHI objects and bucket. The recorded 2026-11-20 successful read by this principal (`3a23fbfb-7c60-4529-9304-6de2f1dd132a`) and the key policy's `AllowReportingDecrypt` establish the sensitive path.

The bucket-policy `Deny` is immediate, resource-scoped containment. It blocks this principal's S3 read/list even while its identity and KMS decrypt permissions remain. The historical credential remains a risk for other resources; this is not credential revocation. Rotate or deactivate it as a separate owner-led follow-up after the workload owner confirms the replacement. The repository does not identify a production reporting job, so this report does not claim `reporting-role-key` is confirmed as the production workload identity.

## Choice and cost

- **Bucket-policy deny (selected):** one bucket update is the fastest immediate cut and removes the wildcard grant. It is limited to this PHI bucket, but the reporting process using this principal can no longer list or read PHI here. Restoring the prior policy is possible from `evidence/phi-policy-before.json`, but would reopen the wildcard grant.
- **Credential rotation/revocation:** this removes the exposed credential as a usable secret across every resource it can access. A staged replacement and secret-store update would likely be less disruptive to a valid reporting workload, but the production job configuration and replacement path are absent, so they cannot be verified here. Rotation remains required follow-up for the credential exposure itself.
- **KMS key-policy change:** removing `kms:Decrypt` would stop plaintext recovery but leave the S3 grant and exposed credential in place, and could disrupt other PHI consumers of the key.
- **BPA-only change:** it is a quick temporary mask, but leaves the wildcard policy stored and does not close the authenticated reporting-principal path. It is not remediation.

## Applied change and evidence

**Status: bucket-policy remediation applied; the PHI refusal test passed. The legitimate-workflow survival test remains unverified.** The policy was applied as `sec-reviewer` and read back with the two explicit Deny statements. `get-bucket-policy-status` returned `IsPublic: false`. The lab workstation's source evidence was stored under `5-remediation/evidence/`; selected-field transcriptions are included in this repository's same-named directory. See its `README.md` for provenance and limits.

- `phi-policy-before.json` — policy read-back before the change.
- `phi-policy-after.json` — read-back shows `DenyExposedReportingObjectRead` and `DenyExposedReportingBucketList`; the wildcard `Allow` is gone.
- `phi-policy-status-after.json` — `PolicyStatus.IsPublic` is `false` (policy re-scan result).
- `reporting-identity-before.json` and `reporting-read-before.json` — before remediation, the historical credential identified as `reporting-role-key` and successfully read the 6,625-byte SSE-KMS object; body went to `/dev/null`.
- `reporting-identity-after.json` — after the change, `GetCallerIdentity` still returned `arn:aws:iam::734112396500:user/reporting-role-key`.
- `reporting-read-after.txt` — with bucket BPA temporarily all-false, the same principal's `GetObject` returned HTTP 403 `Forbidden` (AWS CLI exit status 254); the body went to `/dev/null`. `GetCallerIdentity` before the read still identified `reporting-role-key`. The policy read-back showed the matching Deny. This distinguishes the bucket-policy deny from the BPA mask. The shim did not provide a request ID in the CLI error.
- `ops-read-after.json` — after the PHI policy change and BPA restoration PUT, `sec-reviewer` successfully read the 76-byte `ops/retention-report.md`; the body went to `/dev/null`.
- `clinic-sync-listbuckets-after.txt` — the app's `clinic_sync.sync()` call returned `AccessDenied`; no pre-change result was found, so the cause is unresolved.
- `cloudtrail-listbuckets-search.txt` — no matching `ListBuckets` event for `reporting-role-key` was found in the local CloudTrail archive.

### Verbatim policy before/after evidence

Before change, `aws s3api get-bucket-policy --bucket alderbrook-phi-records-ab7f3a --query Policy --output text | jq .` returned:

```json
{
  "Version": "2012-10-17",
  "Statement": [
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
  ]
}
```

After `aws s3api put-bucket-policy --bucket alderbrook-phi-records-ab7f3a --policy file://5-remediation/phi-records-policy.json`, the same read-back returned:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyExposedReportingObjectRead",
      "Effect": "Deny",
      "Principal": {"AWS": "arn:aws:iam::734112396500:user/reporting-role-key"},
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::alderbrook-phi-records-ab7f3a/*"
    },
    {
      "Sid": "DenyExposedReportingBucketList",
      "Effect": "Deny",
      "Principal": {"AWS": "arn:aws:iam::734112396500:user/reporting-role-key"},
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::alderbrook-phi-records-ab7f3a"
    }
  ]
}
```

The post-change status read-back was `{"PolicyStatus":{"IsPublic":false}}`.

### Controlled before/after access test

The comparison held the public-access-block setting constant. Before the bucket-policy change, the operator successfully submitted `PutBucketPublicAccessBlock` with all four flags `false`, then used the historical reporting credential. `GetCallerIdentity` returned `arn:aws:iam::734112396500:user/reporting-role-key`, and `GetObject` for `records/patients-2026.ndjson` succeeded with `ContentLength: 6625`, `ServerSideEncryption: aws:kms`, and `SSEKMSKeyId: alias/alderbrook-phi`. The body was written to `/dev/null`.

After applying and reading back the bucket-policy Deny, the operator again successfully submitted the same all-false BPA configuration. No BPA write occurred between that successful PUT and the following read. `GetCallerIdentity` again returned the same principal, and the same object request returned:

```text
An error occurred (403) when calling the GetObject operation: Forbidden
aws_exit_status=254
```

This is the same authenticated principal, credential, action, and object as the successful baseline. In both test runs, the latest successful BPA write set all flags to `false`; the one material authorization change between the successful and refused reads was the bucket policy. The post-change live policy read-back contains an explicit Deny matching this principal, `s3:GetObject`, and the object ARN. Therefore the paired result supports the bucket-policy Deny as the cause, not BPA. The shim's `GetPublicAccessBlock` read endpoint returned HTTP 500, so it could not independently read back the flags; the report does not claim that read-back exists. No request ID was returned by the shim.

After the explicit all-true BPA PUT, `aws s3api get-object --bucket alderbrook-ops-ab7f3a --key ops/retention-report.md /dev/null` succeeded as `sec-reviewer`:

```json
{
  "AcceptRanges": "bytes",
  "LastModified": "2026-11-19T23:49:25+00:00",
  "ContentLength": 76,
  "ETag": "\"204e47f1ef2dac8acfe79ea06d6070da\"",
  "ChecksumCRC32": "gBQiPg==",
  "ContentType": "binary/octet-stream",
  "Metadata": {}
}
```

The body was written to `/dev/null`.

The validation block stopped after the expected denial because it checked for the literal text `AccessDenied`, while this shim returned `Forbidden`. Its subshell exit trap attempted to restore all four BPA flags to `true`; an explicit all-true `PutBucketPublicAccessBlock` was then issued successfully. The shim's `GetPublicAccessBlock` read still returns HTTP 500, so flag values cannot be independently read back. The remediation result is established by testing the same reporting principal while BPA was all-false, then observing its denial under the matching bucket-policy Deny.

## Legitimate-workflow survival: evidence gap

The handover says `alderbrook-ops-ab7f3a` contains retention reports and ops documents and is internal-only. After the PHI policy change and BPA restoration, `sec-reviewer` successfully ran `GetObject` for `ops/retention-report.md`; the response was 76 bytes and its body went to `/dev/null` (`evidence/ops-read-after.json`). This proves that this caller can still read that ops object after the PHI change.

It does **not** prove that a named Alderbrook production workflow requires this read, or that `sec-reviewer` is that workflow's authorized production identity. The source search found the following relevant app files: `sync/clinic_sync.py`, `README.md`, and `infra/terraform/main.tf`. The Python file only creates a Boto3 S3 client and calls `list_buckets()`; it does not identify a runtime principal or show a PHI/reporting read. The README says “Clinic data sync and reporting” but contains no job or identity configuration. Terraform says S3 buckets and IAM are managed out of band. The handover identifies the ops bucket's contents but names no reporting job, service identity, or required operation. A post-change run of `clinic_sync.sync()` using the historical reporting credential returned `AccessDenied` for `ListBuckets`. This is not proof that the PHI bucket policy caused the failure: `ListBuckets` requires account-level `s3:ListAllMyBuckets`, while the remediation Deny covers bucket-scoped `s3:ListBucket` and `s3:GetObject`. A read-only search of the available CloudTrail archive found no matching `ListBuckets` event for `reporting-role-key`, so there is no historical baseline for this app call. The failure's cause and whether the operation previously worked are unresolved. The separate successful ops-object read is only a scoped regression check; neither test satisfies the checker's requirement for a verified production workflow and principal. Do not claim that reporting survives or that the criterion passed.

**Dev-team dependency:** provide the reporting workflow's configuration or owner-confirmed identity and its required post-remediation operation, plus an authorized credential/path for a test; alternatively, revise the checker to accept the documented ops-object read as a generic unaffected-operation check. Until one is supplied, the task's positive half cannot be proven from the available lab evidence. The policy deny intentionally blocks `reporting-role-key` from PHI, so its PHI read cannot also serve as the surviving-operation test.

Do not include credentials or patient-record content in evidence. The earlier all-false BPA change (`c6b65cb5-7937-49a6-b08e-4333cc7abb42`) was temporary test setup, not remediation. Preserve the signed audit export before lab reset; never edit the signed bundle.
