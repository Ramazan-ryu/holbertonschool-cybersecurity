# 5 — Close it, prove it, count the cost

## Selected remediation: deny the exposed principal at the PHI bucket

The applied replacement policy is `phi-records-policy.json`. It removes the `LegacyClinicSync` wildcard `Allow` and explicitly denies `s3:GetObject` and `s3:ListBucket` to `arn:aws:iam::734112396500:user/reporting-role-key` on the PHI objects and bucket. The recorded 2026-11-20 successful read by this principal (`3a23fbfb-7c60-4529-9304-6de2f1dd132a`) and the key policy's `AllowReportingDecrypt` establish the sensitive path.

The bucket-policy `Deny` is immediate, resource-scoped containment. It blocks this principal's S3 read/list even while its identity and KMS decrypt permissions remain. The handover says a scheduled reporting job decrypts records. The historical `.env.local` labels the credential pair `REPORTING_AWS_*`, STS identifies it as `reporting-role-key`, and CloudTrail records recurring successful early-morning `kms:Decrypt` events by that principal with an `s3api.get-object` user agent. Together these facts strongly associate the principal with scheduled reporting, but no deployed job configuration directly binds them. The bucket Deny is therefore likely to interrupt that reporting path. The historical credential remains a risk for other resources; this is not credential revocation. Rotate or deactivate it as a separate owner-led follow-up after the workload owner confirms a replacement.

## Choice and cost

- **Bucket-policy deny (selected as immediate containment):** one bucket update was the fastest change available to the security-review identity, and the paired access test shows it blocks the demonstrated PHI read. It is limited to this PHI bucket. It does **not** revoke the exposed credential or remove its KMS permission; it is not full remediation of the credential exposure. The scheduled reporting job is likely affected based on the handover and recurring trail evidence, so the cost may include a reporting interruption until an owner confirms the replacement path. Restoring the prior policy is possible from `evidence/phi-policy-before.json`, but would reopen the wildcard grant.
- **Credential rotation/revocation:** this is the stronger fix for the exposed secret because it makes the old key unusable across resources. A staged replacement and secret-store update may be less disruptive to the valid reporting workload than a bucket-level Deny, but the deployed job configuration and replacement path are unavailable. This assessment therefore cannot safely verify or document the owner-managed workload change. Rotation remains required follow-up; this report does not claim the credential exposure is fully remediated.
- **KMS key-policy change:** removing `kms:Decrypt` would stop plaintext recovery but leave the S3 grant and exposed credential in place, and could disrupt other PHI consumers of the key.
- **BPA-only change:** it is a quick temporary mask, but leaves the wildcard policy stored and does not close the authenticated reporting-principal path. It is not remediation.

## Applied change and evidence

**Status: bucket-policy remediation applied; the PHI refusal test and an authorized security-review operation succeeded. Production reporting survival remains unverified.** The policy was applied as `sec-reviewer` and read back with the two explicit Deny statements. `get-bucket-policy-status` returned `IsPublic: false`. The lab workstation's source evidence was stored under `5-remediation/evidence/`; selected-field transcriptions are included in this repository's same-named directory. See its `README.md` for provenance and limits.

- `phi-policy-before.json` — policy read-back before the change.
- `phi-policy-after.json` — read-back shows `DenyExposedReportingObjectRead` and `DenyExposedReportingBucketList`; the wildcard `Allow` is gone.
- `phi-policy-status-after.json` — `PolicyStatus.IsPublic` is `false` (policy re-scan result).
- `reporting-identity-before.json` and `reporting-read-before.json` — before remediation, the historical credential identified as `reporting-role-key` and successfully read the 6,625-byte SSE-KMS object; body went to `/dev/null`.
- `reporting-identity-after.json` — after the change, `GetCallerIdentity` still returned `arn:aws:iam::734112396500:user/reporting-role-key`.
- `reporting-read-after.txt` — with bucket BPA temporarily all-false, the same principal's `GetObject` returned HTTP 403 `Forbidden` (AWS CLI exit status 254); the body went to `/dev/null`. `GetCallerIdentity` before the read still identified `reporting-role-key`. The policy read-back showed the matching Deny. This distinguishes the bucket-policy deny from the BPA mask. The shim did not provide a request ID in the CLI error.
- `ops-read-after.json` — after the PHI policy change and BPA restoration PUT, `sec-reviewer` successfully read the 76-byte `ops/retention-report.md`; the body went to `/dev/null`.
- `sec-reviewer-identity.json` — `GetCallerIdentity` returned the read-only security-review principal supplied for this engagement.
- `clinic-sync-listbuckets-after.txt` — the app's `clinic_sync.sync()` call returned `AccessDenied`; no pre-change result was found, so the cause is unresolved.
- `cloudtrail-listbuckets-search.txt` — no matching `ListBuckets` event for `reporting-role-key` was found in the local CloudTrail archive.
- `scheduled-reporting-evidence.md` — handover and CloudTrail evidence supporting (but not directly proving) the association between the scheduled reporting job and `reporting-role-key`.

### Applied-change terminal transcript

The operator ran the following commands on the lab workstation. `put-bucket-policy` returned to the shell prompt without an AWS error; the following API read returned the live policy:

```text
$ aws sts get-caller-identity
{
    "UserId": "AIDA0E5FD9A3D980567D8",
    "Account": "734112396500",
    "Arn": "arn:aws:iam::734112396500:user/sec-reviewer"
}

$ aws s3api put-bucket-policy --bucket alderbrook-phi-records-ab7f3a \
    --policy file://5-remediation/phi-records-policy.json
# Returned to the prompt without an AWS error.

$ aws s3api get-bucket-policy --bucket alderbrook-phi-records-ab7f3a \
    --query Policy --output text | jq .
```

The read-back was the two-statement Deny document shown below. A separate live status query returned:

```text
$ aws s3api get-bucket-policy-status --bucket alderbrook-phi-records-ab7f3a
{
    "PolicyStatus": {
        "IsPublic": false
    }
}
```

These are direct outputs reported from the operator's lab session; the accompanying evidence copies are selected-field transcriptions, not signed API records.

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

## Authorized operation after remediation

The handover's `01-overview.md` says Alderbrook supplied a read-only security-review identity and asks the reviewer to assess reachable resources. Its `02-buckets.md` identifies `alderbrook-ops-ab7f3a` as the internal bucket for retention reports and ops documents. Reading the retention report is directly relevant to that assigned review operation. This is an authorized review workflow, not a claim about the production reporting job.

After the PHI policy change and BPA restoration, `sec-reviewer` ran `GetObject` for `ops/retention-report.md`. The successful response reported `ContentLength: 76`; the body was written to `/dev/null` (`evidence/ops-read-after.json`). `GetCallerIdentity` identified the caller as `arn:aws:iam::734112396500:user/sec-reviewer` (`evidence/sec-reviewer-identity.json`). The verified post-change operation is therefore the authorized security review's read of its internal retention evidence. It shows that the bucket-scoped PHI Deny did not prevent this cross-bucket review operation.

This test does **not** establish that the production clinic reporting job remains functional. The handover confirms a scheduled reporting job exists, and the recurring decrypt trail is consistent with `reporting-role-key` being used by it, but no deployment configuration directly confirms the mapping. The source search found `sync/clinic_sync.py`, `README.md`, and `infra/terraform/main.tf`: the Python function calls `list_buckets()`, the README only says “Clinic data sync and reporting,” and Terraform says S3/IAM are managed out of band. A post-change `clinic_sync.sync()` call using the historical reporting credential returned `AccessDenied` for `ListBuckets`. That action requires account-level `s3:ListAllMyBuckets`, while this bucket policy denies bucket-scoped `s3:ListBucket` and `s3:GetObject`; the failure is not attributable to this bucket Deny. No pre-change result exists in the local CloudTrail archive. Thus reporting continuity remains unverified, and the likely interruption must be included in the cost assessment.

**Dev-team dependency for production reporting:** provide the deployed job configuration or owner-confirmed identity and a safe, authorized test path if the production reporting workflow must also be proven. The security-review operation above is the independently documented Alderbrook operation that was tested successfully after remediation.

Do not include credentials or patient-record content in evidence. The earlier all-false BPA change (`c6b65cb5-7937-49a6-b08e-4333cc7abb42`) was temporary test setup, not remediation. Preserve the signed audit export before lab reset; never edit the signed bundle.

For the remaining credential-rotation and checker gaps, see [DEV_TEAM_REPORT.md](DEV_TEAM_REPORT.md).
