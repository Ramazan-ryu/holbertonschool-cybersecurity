# Operational cost of the proposed changes

Each change below separates **confirmed dependencies** (observed in the export or the
scan) from **unknown dependencies** (plausible but not establishable from the offline
snapshot), states what it costs operationally, the testing/rollout needed, and its
**status**. None of these changes is cost-free, and no production dependency is assumed
absent. **Every change remains an OPEN finding until it is implemented in production and
validated there; the fixed snapshot is assessment evidence, not a deployed change.**

## 1. Harden `media-processing/transcoder` and enforce `baseline` PSA on `media-processing`

The fixed Deployment removes `privileged: true`, the `SYS_ADMIN` capability, `hostNetwork`,
and the read-write `hostPath: /` volume and its `/host` mount, and adds
`runAsNonRoot: true`, `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`,
`capabilities.drop: [ALL]`, and `seccompProfile: RuntimeDefault`.

- **Confirmed dependencies (from the export):** the `transcoder` Pod template *declared*
  privileged mode, `SYS_ADMIN`, host networking, and the node root filesystem mounted
  read-write. Those are real configuration facts the workload was given.
- **Unknown dependencies:** whether the transcoder process **actually requires** any of
  them at runtime (e.g. a kernel device for hardware transcoding, a FUSE mount, or raw
  host-disk access) cannot be determined offline.
- **Operational cost / does it need a rebuild or reconfigure?** If the process does not
  need host privileges, the hardened template runs as-is. **If it does, it will not start
  under the hardened template and must be reconfigured or rebuilt** — e.g. request a
  specific device through a device plugin and the minimum capability instead of
  `privileged`, mount only the exact host path it needs read-only instead of `/` RW, and
  drop host networking — or, if transcoding genuinely needs node-level access, run it as a
  documented, scoped exception rather than blanket privilege. Separately, enforcing
  `baseline` PSA on `media-processing` means **any** Pod in that namespace that needs a
  privileged/host-level setting (not just `transcoder`) will be rejected at admission, so
  other media-processing workflows that rely on such settings would also need redesign.
- **Testing & rollout:** the media-processing owner confirms the real runtime needs, then
  stage the hardened Deployment (and the namespace label) in a non-prod namespace, confirm
  the transcoder still functions, and roll out in a change window.
- **Status:** OPEN until the hardened workload is validated running in production.

## 2. Break the `build/ci-runner` → `platform/controller-admin` → `cluster-superuser` edge

The fix removes the `create` verb on core Pods from Role `platform-deployer` while keeping
the RoleBinding `ci-runner-platform-deploy` and the Role's `get,list,watch` on Pods and
`get,list` on ConfigMaps/ServiceAccounts (derivation in `5-edge_broken.md`).

- **Confirmed dependency (from the audit record):** `~/trellis-audit.jsonl` records
  `system:serviceaccount:build:ci-runner` successfully creating Pod `debug-shell-x7k2` in
  `platform` (event 826, 2026-10-19). So the Pod-create verb **has been used at least
  once** — it is not unused.
- **Unknown dependency:** whether the **current, ongoing** CI/platform pipeline still needs
  `ci-runner` to create Pods in `platform` (a recurring deploy job, a bootstrap step) cannot
  be established from a one-week audit sample and the offline export.
- **Operational cost:** after the change `ci-runner` can still read in `platform` but can no
  longer create Pods there; any pipeline step that creates Pods under `controller-admin` (or
  any `platform` ServiceAccount) via `ci-runner` stops working until it is migrated to an
  approved, least-privilege deploy mechanism.
- **Testing & rollout:** because the dependency is unknown, do **not** patch blindly — CI and
  platform owners confirm whether the pipeline relies on this verb, migrate it if so, and
  apply the Role change in a change window with the pipeline exercised in staging first.
- **Status:** OPEN until the Role change is applied in production and the pipeline is
  confirmed still working.

## 3. Change `disallow-privileged-binding` from `Audit` to `Deny`

This converts the existing `disallow-privileged` policy (which checks Deployments for
`securityContext.privileged`) from logging-only to actual enforcement.

- **Confirmed (from the export + the kubescape scan):** in the whole exported state the
  **only** Deployment that set `privileged: true` was `media-processing/transcoder`; every
  other Deployment already runs non-privileged (`allowPrivilegeEscalation: false`, no
  `privileged`). Because the fixed snapshot hardens `transcoder`, **no current exported
  Deployment would be rejected by the `Deny` policy** — the enforcement change does not break
  any workload present in the snapshot today.
- **Unknown dependency:** release/CI pipelines may **submit** privileged Deployments that are
  not in this snapshot (occasional debug or infra workloads). Those create/update requests
  would start being rejected at admission once `Deny` is live.
- **Operational cost:** future privileged Deployment create/update requests fail admission;
  any release process that depends on shipping a privileged Deployment would break and would
  need an explicit, reviewed exception or a non-privileged redesign.
- **Testing & rollout:** keep the policy in `Audit` and inventory audit logs for any
  privileged Deployment admission events across a full release cycle; only flip to `Deny`
  once that window is clean or the few offenders have exceptions/fixes agreed.
- **Status:** OPEN until `Deny` is live in production and a release cycle has passed with no
  unexpected rejections.

## 4. Correct the `payments-api-isolation` NetworkPolicy selector

The original `podSelector: app: payments-api` matched **no** pod (no workload carries that
label), so the policy was inert. The fix selects the real payments workloads
`payments-gateway`, `ledger`, and `payments-app-1` (verified against
`workloads/payments/deployments.yaml`).

- **Confirmed (from the export):** those three labels are the actual payments Deployment
  labels, so the corrected selector now matches real, running pods — and the policy's
  `ingress: []` / `egress: []` means **deny all ingress and egress** to them.
- **Unknown dependency:** the legitimate traffic those three services actually need — e.g.
  `payments-gateway` ↔ `ledger`, egress to an external payment processor, ingress from an API
  gateway, DNS — is **not** derivable from the export.
- **Operational cost / can it block legitimate traffic? Yes.** As written, the corrected
  policy will **cut off all legitimate inbound and outbound traffic** to the gateway, ledger,
  and payments-app once the CNI enforces it — a hard payments outage — because no `allow`
  rules accompany the now-effective deny. The selector fix makes the policy real; it must be
  paired with explicit allow rules for each confirmed flow before it is safe.
- **Testing & rollout:** in staging, apply the corrected policy and exercise each payment
  path (gateway→ledger, service→processor egress, external→gateway ingress, DNS), capture
  which connections break, add explicit `ingress`/`egress` allow rules for each verified
  legitimate flow, re-test, and only then roll out — with a rollback (revert to the prior,
  inert selector) ready.
- **Status:** OPEN until the allow rules are defined, the policy is validated in staging, and
  it is rolled out without interrupting payments.

## Namespaces deliberately not changed

No equivalent workload finding was established for `kube-system` or `kube-addons-old`, so
this plan does not add PSA labels there; changing control-plane-adjacent namespaces without a
specific finding carries its own regression risk and is out of scope here.
