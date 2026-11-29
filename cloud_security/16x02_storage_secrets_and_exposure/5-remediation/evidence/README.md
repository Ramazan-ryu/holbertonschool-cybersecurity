# Evidence provenance

These files are safe, selected-field transcriptions of CLI/API output and test results pasted by the operator during the QA session. They contain no credential secrets or object bodies. They were assembled from the supplied terminal output; they are not the original downloaded response files and have not been independently signed or hashed. The lab workstation's original evidence directory remains the source copy.

The `ListBuckets` AccessDenied result has no pre-change baseline in the available local CloudTrail archive. It is recorded as unresolved and is not attributed to the bucket-policy Deny.
