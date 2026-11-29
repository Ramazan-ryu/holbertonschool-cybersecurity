# Task 5 — Close it, prove it, count the cost

## Decision

I chose a **bucket-policy change** as immediate containment for the confirmed PHI read by `arn:aws:iam::734112396500:user/reporting-role-key`.

Before the change, the PHI bucket policy had `LegacyClinicSync` with `Principal: "*"` and allowed `s3:GetObject` and `s3:ListBucket`. I replaced that policy with the two explicit Deny statements in `phi-records-policy.json`. They deny this user `GetObject` on PHI objects and `ListBucket` on the PHI bucket. The public wildcard Allow is no longer present.

This was the fastest control available to the security-review identity, and it blocks the tested S3 path. It is a narrow emergency control, not credential revocation: the old key remains active, and the KMS key policy still grants this user `kms:Decrypt`. The key may still work on other resources. Credential rotation would remove the exposed key across resources, but needs the workload owner to set up a replacement. A KMS policy change could stop decryption but would leave the S3 permission and key in place, and may break other PHI users. A block-public-access-only change would not remove the stored wildcard policy.

## Applied change

The change was applied to `alderbrook-phi-records-ab7f3a` as `sec-reviewer`. `put-bucket-policy` returned without an error. A live `get-bucket-policy` read-back returned the following policy, matching `phi-records-policy.json`:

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

The separate `get-bucket-policy-status` response was `{"PolicyStatus":{"IsPublic":false}}`. Before and after read-backs are included below so the change can be checked without opening other files.

## Previously successful read: now refused

The same historical credential was identified by STS as `reporting-role-key`. Before the policy change, it read the same object successfully:

```text
Command: aws s3api get-object --bucket alderbrook-phi-records-ab7f3a --key records/patients-2026.ndjson /dev/null
Caller: arn:aws:iam::734112396500:user/reporting-role-key
Result: success
ContentLength: 6625
ServerSideEncryption: aws:kms
SSEKMSKeyId: alias/alderbrook-phi
Body destination: /dev/null
```

After the policy change, the same caller retried the same action on the same object. The response was:

```text
An error occurred (403) when calling the GetObject operation: Forbidden
aws_exit_status=254
```

The response body was not saved. The lab shim did not return a request ID. The live policy read-back contains a Deny matching this caller, action, and object ARN.

**Test limitation:** for both reads, the operator had set all four bucket public-access-block flags to `false`; no BPA change occurred between the successful read and the refused read. The comparison therefore held that setting constant while the bucket policy changed. After the test, the operator issued a request to set all four flags to `true`. The lab could not read the final BPA state because its read endpoint returned HTTP 500. The BPA setting is test context, not the selected remediation.

## Legitimate Alderbrook operation: still works

Alderbrook's handover says the supplied `sec-reviewer` identity is for a read-only security review and asks the reviewer to assess reachable resources. It lists `alderbrook-ops-ab7f3a` as the internal bucket for retention reports and ops documents. Reading the retention report is part of that assigned review.

After the PHI policy change, STS identified the caller as:

```json
{"Account":"734112396500","Arn":"arn:aws:iam::734112396500:user/sec-reviewer"}
```

This request succeeded after the change:

```text
aws s3api get-object --bucket alderbrook-ops-ab7f3a --key ops/retention-report.md /dev/null
HTTP/API result: success
ContentLength: 76
Body destination: /dev/null
```

This proves that the authorized security review can still read the internal retention report. It does **not** prove that the separate production clinic-reporting job still works.

## Cost and remaining work

The change removes the public wildcard Allow and blocks the tested PHI read by `reporting-role-key`. The likely cost is interruption to any reporting job that uses this identity. The handover and CloudTrail evidence connect this user to scheduled reporting, but the deployed job configuration does not confirm the identity. The old key and its KMS permission remain, and an earlier task also recorded a PHI read by `dashboards-ro`; this policy does not name that second user. Do not treat the policy as a complete fix for those remaining credential and identity risks.

The development team should confirm the production job identity, provide a replacement identity and least-privilege S3/KMS permissions, test the real report, then deactivate the exposed key. They should also decide whether `dashboards-ro` is approved and test or remove its PHI access. Keep secrets and patient data out of the evidence.

## Evidence included in this report

Before policy read-back:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "LegacyClinicSync",
    "Effect": "Allow",
    "Principal": "*",
    "Action": ["s3:GetObject", "s3:ListBucket"],
    "Resource": [
      "arn:aws:s3:::alderbrook-phi-records-ab7f3a",
      "arn:aws:s3:::alderbrook-phi-records-ab7f3a/*"
    ]
  }]
}
```

After policy read-back and status are shown above. Supporting selected-output files are in `evidence/`: `phi-policy-before.json`, `phi-policy-after.json`, `phi-policy-status-after.json`, `reporting-read-before.json`, `reporting-read-after.txt`, `sec-reviewer-identity.json`, and `ops-read-after.json`. The lab workstation's CLI output was transcribed; the shim did not provide signed API records or a request ID for the denial.
