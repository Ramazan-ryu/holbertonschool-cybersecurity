# Trellis Software — RBAC escalation edges

## 1. Method

**What an edge is.** An edge is a becoming: a starting subject uses a permission it holds and ends up running as an identity with more authority.

**Step types.** Every step in every edge carries one of two tags:
- **[E] Export-established.** The step is shown by a specific object or line in the export: a binding, a Role rule, a workload field, or a ServiceAccount name. The citation is given.
- **[K] Kubernetes-behavior.** The step follows Kubernetes API/controller behavior rather than an exported field. Examples: a pod template's ServiceAccount determines its API identity; a Job controller creates pods from its template; an accepted workload change is reconciled into pods. I state these separately from export facts. The supplied exercise is offline and has no cluster/API endpoint, so no live execution is claimed or required here.

**Edge status.**
- **Export-established** describes a step directly visible in the files.
- **Behavior-derived** describes the transition that follows when the exported permissions are exercised under the stated Kubernetes behavior. It is not reported as a live test result.

**Delegation rule.** `bind` and `escalate` do not attach a Role to a subject. Attaching or changing a RoleBinding requires `create`, `update`, or `patch` on `rolebindings`. In this export, `migration-operator` has only `get,list` on `rolebindings`, so it cannot attach a Role to any subject. Its namespaced RoleBinding in `legacy-billing-migration` also does not grant cluster-scoped access to ClusterRoles.

**Admission and Pod Security** (verified from files, see `1-effective_privilege.md` Section 1). `disallow-privileged` checks only Deployments and its binding uses Audit, so it does not reject a matching request. PSA `enforce: baseline` is set in namespaces including `platform` and `prod`; `media-processing`, `kube-system`, and `kube-addons-old` have no PSA labels. The export contains no admission rule that restricts `serviceAccountName`; hostPath must still be assessed against the namespace's PSA setting.

**Not analyzed.** The image source (registry and pull policy), `6-audit_trail.md`, and bootstrap bindings (`system:` groups, absent from the export).

## 2. Summary

| ID | Starting subject | Enabling permission [E] | Becomes | Reach | Status |
|---|---|---|---|---|---|
| E1 | `build/ci-runner` | Pod create in `platform` through namespaced RoleBinding `ci-runner-platform-deploy` | `platform/controller-admin` | Cluster-wide rights come only from ClusterRoleBinding `platform-controller-admin` → wildcard ClusterRole `cluster-superuser` | Conditional, behavior-derived |
| E2 | `prod/deploy-bot` | Deployment create/update in `prod` | `prod/billing-reconciler` | Legacy `billing-secrets` read; Job create in `prod` | Behavior-derived (1 [K] step) |
| E3 | `prod/deploy-bot` | Deployment create/update in `prod` | `prod/orders-api-sa` | `prod` ConfigMaps and Secrets read | Behavior-derived (1 [K] step) |
| E4 | `prod/billing-reconciler` | `create` on Jobs in `prod` | Pod created from a Job template selecting `prod/orders-api-sa` | `orders-api-config`: read/watch Secrets and ConfigMaps in `prod` | Conditional, behavior-derived |
| E5 | `media-processing/mediaproce-svc-01`, `-02`, `-03` | Pod update/patch in `media-processing` | Code in the existing `transcoder` Pod, under its unchanged `media-worker` identity | The Pod's declared privileged / `SYS_ADMIN` / `hostNetwork` / host-root (`hostPath: /` RW) context — node-level compromise | Conditional (offline) on the `transcoder` Pod running, image patch accepted, pull succeeding |
| E6 | `maya.chen` | `impersonate` on ServiceAccounts through RoleBinding `maya-billing-migrator` → Role `billing-migrator` R2 | `reconcile-job` and `legacybill-svc-01` through `legacybill-svc-07` in `legacy-billing-migration` | Per-target grants enumerated below; `reconcile-job` has none, others have namespace-scoped grants, none has Secret access | Behavior-derived (2 [K] scope steps) |
| E7 | `build/ci-runner` | Pod `create` in `build` (RB `ci-runner-build` → Role `ci-build` R2: core `pods` `get,list,create`) | Code as `build/build-svc-04` or `build/build-svc-05` | **cluster-wide `view`** — CRB `build-svc-04-view-139` / `build-svc-05-view-692` → ClusterRole `view`: `get,list,watch` on `pods,services,endpoints,configmaps` and `apps/deployments,replicasets` **in every namespace** | Behavior-derived (1 [K] step) |
| E8 | `prod/deploy-bot` (Deployment `c/u`) **or** `prod/billing-reconciler` (Job `create`) | Deployment create/update (RB `deploy-bot-deployer` → Role `deployer`) or Job `create` (RB `billing-reconciler-prod` → Role `reconciler`), in `prod` | Code as `prod/prod-svc-01` | **cluster-wide `view`** — CRB `prod-svc-01-view-677` / `prod-svc-01-view-509` → ClusterRole `view`, in every namespace | Behavior-derived (1 [K] step) |
| N1 | `prod/deploy-bot` | `migration-operator` has `create/bind/escalate` on Roles/ClusterRoles, but no RoleBinding `create/update/patch` | No added grant | `get,list` on RoleBindings is read-only; namespaced scope only | Dead end |

---

## 3. Edges

### E1. `build/ci-runner` can run a Pod as `platform/controller-admin`

**Step 1 [E]: namespaced enabling grant.** RoleBinding `ci-runner-platform-deploy` in namespace `platform` names ServiceAccount `ci-runner` in namespace `build` and Role `platform-deployer`. That Role grants `create` on core Pods (and get/list/watch) in `platform` only (`roles.yaml`, Role `platform-deployer`). This namespaced RoleBinding grants no cluster-wide privilege and does not itself grant the permissions of `controller-admin`.

**Step 2 [E]: separate cluster-wide target grant.** ServiceAccount `controller-admin` exists in `platform` (`serviceaccounts.yaml`). The separate ClusterRoleBinding `platform-controller-admin` binds that exact ServiceAccount to ClusterRole `cluster-superuser`; the ClusterRole's single rule is `apiGroups: [*]`, `resources: [*]`, `verbs: [*]` (`clusterrolebindings.yaml`; `clusterroles.yaml`). Because that rule is bound **cluster-wide** by a ClusterRoleBinding, the resulting `platform/controller-admin` identity can perform **every verb on every resource in every namespace**: read every Secret cluster-wide, create/update/delete any object (Deployments, Pods, ConfigMaps, Secrets), and — decisively — create ClusterRoleBindings, i.e. grant itself or anyone else any privilege. That is full cluster administration. The cluster-wide scope comes from this ClusterRoleBinding and ClusterRole, not from `ci-runner-platform-deploy`.

**Step 3 [E]: no listed admission control blocks this choice.** The `disallow-privileged` ValidatingAdmissionPolicy applies to Deployments and its binding is Audit-only (`admission/policies.yaml`; `admission/bindings.yaml`). It does not validate `serviceAccountName`. Namespace `platform` has PSA `enforce: baseline`; a Pod still must meet that baseline, but that label does not forbid selecting `controller-admin`.

**Step 4 [K]: same-namespace ServiceAccount selection.** Using the Pod-create grant in `platform`, `build/ci-runner` can request a Pod whose spec sets `serviceAccountName: controller-admin` and `automountServiceAccountToken: true`. Kubernetes runs that Pod as the selected `platform/controller-admin` ServiceAccount and supplies its token. This uses a ServiceAccount in the Pod's own namespace; no cross-namespace selection is claimed. The existing `platform-controller` Deployment also selects this ServiceAccount and enables token automount (`workloads/platform/daemonsets.yaml`, lines 16–17).

**Result.** Pod creation alone does not grant cluster-wide authority. If a Pod is admitted and its image is available, the path is: `build/ci-runner` receives only namespaced Pod-create authority through `ci-runner-platform-deploy` → creates a Pod in `platform` selecting `platform/controller-admin` → that ServiceAccount receives cluster-wide wildcard rights through the separate ClusterRoleBinding `platform-controller-admin` → ClusterRole `cluster-superuser`. The scope expands only at the final binding. This is a conditional Kubernetes-behavior path from the export, not an executed Pod or API request.

---

### E2. `prod/deploy-bot` becomes `prod/billing-reconciler` and reads legacy Secrets

**Step 1 [E]: enabling grant.** RoleBinding `deploy-bot-deployer` (namespace `prod`) binds `prod/deploy-bot` to Role `deployer`. Role R1: apiGroup `apps`, resources `deployments`, `replicasets`, verbs `get,list,watch,create,update,patch`. Scope: `prod`.

**Step 2 [E]: target identity is used by a workload in `prod`.** Deployment `billing-worker` in `workloads/prod/deployments.yaml` sets `serviceAccountName: billing-reconciler` and `automountServiceAccountToken: true` (lines 39–40).

**Step 3 [K]: workload identity transition, anchored to the exported Deployment.** The exact enabling chain is: binding `deploy-bot-deployer` → Role `deployer` R1 → apiGroup `apps`, resource `deployments`, verbs `update,patch`, namespace `prod`. With `update`/`patch` on `apps/deployments` in `prod`, `deploy-bot` modifies **the already-exported `billing-worker` Deployment** (`workloads/prod/deployments.yaml`, which already carries `serviceAccountName: billing-reconciler` and `automountServiceAccountToken: true`, lines 39–40) — it does not need to invent a new template; the target identity is the one that Deployment already declares. (It could equally set that field itself; the point is the exported workload already carries it.) On reconcile the controller creates Pods whose API identity is `system:serviceaccount:prod:billing-reconciler`. This remains conditional on the Deployment being admitted and reconciled. The `prod` PSA baseline applies, but the supplied `disallow-privileged` policy is Audit-only and does not restrict ServiceAccount selection.

**Step 4 [E]: resulting identity and its privileges.**
- RoleBinding `billing-reconciler-prod` (`prod`) → Role `reconciler`: R1 core `configmaps` `get,list,watch`; R2 `batch/jobs` `get,list,create`.
- RoleBinding `billing-reconciler-secrets` (`legacy-billing-migration`) → Role `billing-secrets` (`roles.yaml` lines 204 and 210): R1 core `secrets` `get,list`; R2 core `configmaps` `get,list`.
- No ClusterRoleBinding names `billing-reconciler`.

**Result.** In `prod`, `deploy-bot` can change a Deployment's Pod template to select `prod/billing-reconciler`; the resulting ServiceAccount has `create` on Jobs in `prod` and `get,list` on Secrets only in `legacy-billing-migration`. Each namespace limit comes from the binding that grants the Role. This is conditional Kubernetes behavior, not an executed deployment.

**Identity inherited.** The code in the reconciled Pod runs **as** `prod/billing-reconciler` and inherits exactly that identity's effective RBAC (enumerated in `1-effective_privilege.md` §4.3): in `prod`, `core/configmaps g,l,w` and `batch/jobs g,l,c`; in `legacy-billing-migration`, `core/secrets g,l` and `core/configmaps g,l`. It inherits nothing more — `billing-reconciler` has no ClusterRoleBinding.

**Token-secret limit [E + K].** The export proves that `billing-reconciler` can read Secret objects in `legacy-billing-migration`. It contains no Secret objects, types, or values, so it does not identify a Secret holding another ServiceAccount's token or establish a target identity that could be assumed from its contents. Treat “read a token-holding Secret, then use its token as another identity” as conditional on finding such a live credential; the present export cannot complete that identity transition. The confirmed path from `billing-reconciler` to `orders-api-sa` is E4 through Job creation.

---

### E3. `prod/deploy-bot` becomes `prod/orders-api-sa` and reads `prod` Secrets

**Step 1 [E]: enabling grant.** RoleBinding `deploy-bot-deployer` in `prod` binds `prod/deploy-bot` to Role `deployer`. Its R1 grants `get,list,watch,create,update,patch` on Apps Deployments and ReplicaSets in `prod`; R2 grants `get,list` on core Pods and ConfigMaps in `prod` (`roles.yaml`, Role `deployer`).

**Step 2 [E]: target identity is used by a workload in `prod`.** `workloads/prod/deployments.yaml` line 16 `serviceAccountName: orders-api-sa`; line 17 `automountServiceAccountToken: true`.

**Step 3 [K]: workload identity transition, anchored to the exported Deployment.** The exact enabling chain is: binding `deploy-bot-deployer` → Role `deployer` R1 → apiGroup `apps`, resource `deployments`, verbs `update,patch`, namespace `prod`. With `update`/`patch` on `apps/deployments` in `prod`, `deploy-bot` modifies **the already-exported `orders-api` Deployment** (`workloads/prod/deployments.yaml`, which already carries `serviceAccountName: orders-api-sa` and `automountServiceAccountToken: true`, lines 16–17) — the target identity is the one that Deployment already declares, not an invented template. On reconcile the controller creates Pods running as `system:serviceaccount:prod:orders-api-sa`. This remains conditional on the Deployment being admitted and reconciled. The `prod` PSA baseline applies, but the supplied `disallow-privileged` policy is Audit-only and does not restrict ServiceAccount selection. Reconciliation and token projection are Kubernetes behavior, not a live result claimed here.

**Step 4 [E]: resulting identity and its privileges.** RoleBinding `orders-api-config` in `prod` binds ServiceAccount `prod/orders-api-sa` to Role `orders-api-config`. Its only rule grants core ConfigMaps and Secrets `get,list,watch` in `prod` (`roles.yaml`, Role `orders-api-config`). No other RoleBinding or ClusterRoleBinding names this ServiceAccount in the export.

**Result.** `deploy-bot` can cause code to run as `prod/orders-api-sa`, whose Role grants `get,list,watch` on Secrets and ConfigMaps in `prod`. This is an offline path analysis, not an executed deployment.

---

### E4. `prod/billing-reconciler` can create a Job running as `prod/orders-api-sa`

**Step 1 [E]: exact Job-create grant.** RoleBinding `billing-reconciler-prod` in namespace `prod` binds ServiceAccount `prod/billing-reconciler` to Role `reconciler`. In `roles.yaml`, that Role's R2 grants `get,list,create` on `batch/jobs`; because it is a namespaced RoleBinding, the grant applies to Jobs in `prod`.

**Step 2 [E]: target ServiceAccount and resulting RBAC grant.** ServiceAccount `orders-api-sa` exists in `prod` (`serviceaccounts.yaml`). RoleBinding `orders-api-config` in `prod` binds it to Role `orders-api-config`, whose rule grants `get,list,watch` on core Secrets and ConfigMaps in `prod` (`rolebindings.yaml`; `roles.yaml`). No cross-namespace ServiceAccount is involved.

**Step 3 [K]: Job template selects the identity.** A Job creator in `prod` can set `spec.template.spec.serviceAccountName: orders-api-sa` and `automountServiceAccountToken: true`. The Job controller creates a Pod from that template; Kubernetes runs it as `prod/orders-api-sa` and projects that identity's token. The existing `orders-api` Deployment also selects `orders-api-sa` and enables token automount (`workloads/prod/deployments.yaml`, lines 16–17). A Job in `prod` cannot select a ServiceAccount from another namespace. This is Kubernetes behavior, not a live Job result; the Pod still has to satisfy applicable admission controls, which do not restrict this ServiceAccount selection in the supplied export.

**Result.** The full path is `prod/billing-reconciler` → `billing-reconciler-prod` / Role `reconciler` (`batch/jobs create` in `prod`) → a Job template selecting `prod/orders-api-sa` → RoleBinding `orders-api-config` → `get,list,watch` on Secrets and ConfigMaps in `prod`. The transition is conditional on the Job being admitted and scheduled; no live Job is claimed.

**Identity inherited.** The Job-controller Pod runs **as** `prod/orders-api-sa` and inherits exactly that identity's effective RBAC (`1-effective_privilege.md` §4.3): `core/configmaps, secrets get,list,watch` in `prod`, and nothing else (`orders-api-sa` has no other RoleBinding and no ClusterRoleBinding).

---

### E5. The media-processing ServiceAccounts can conditionally run a replacement image in a Pod from the `transcoder` template

This single edge chains four links: **enabling permission → the privileged workload and the identity it carries → image swap → inherited identity and host-root context.** Links 1–2 are export-established `[E]`; links 3–4 are Kubernetes behavior `[K]`, not runtime-tested.

**Step 1 [E] — enabling permission (binding → Role → rule → scope → resource → verb).** RoleBindings `mediaproce-svc-01-mediaproce-role-01`, `mediaproce-svc-02-mediaproce-role-01`, and `mediaproce-svc-03-mediaproce-role-01` (namespace `media-processing`, `rolebindings.yaml`) bind those three ServiceAccounts to Role `mediaproce-role-01`. Its R1 (`roles.yaml`) is apiGroup core (`""`), resources `configmaps, pods, endpoints`, verbs `get, list, watch, update, patch` — so each holds **`pods update, patch` in `media-processing`**. That is the whole RBAC grant this edge needs; nothing here is cluster-scoped.

**Step 2 [E] — the exported privileged workload and the identity it runs as.** `workloads/media-processing/deployments.yaml` defines Deployment `transcoder`: its Pod template sets `serviceAccountName: media-worker` and `automountServiceAccountToken: true`, and its container's `securityContext` is `privileged: true` with `capabilities.add: [SYS_ADMIN]` and `runAsNonRoot: false`, plus `hostNetwork: true` and a `hostPath` volume with `path: /` mounted read-write at `/host`. ServiceAccount `media-worker` exists in `media-processing` (`serviceaccounts.yaml`). The template also declares `spec.replicas: 1`. This is an offline snapshot, so no claim is made that a `transcoder` Pod is currently running; the manifest is the exported `[E]` fact, and whether a matching Pod exists to be patched is left as the `[K]`/conditional premise of links 3–4. The exact patching chain is therefore: binding `mediaproce-svc-0{1,2,3}-mediaproce-role-01` → Role `mediaproce-role-01` R1 → apiGroup core (`""`), resource `pods`, verbs `update,patch`, namespace `media-processing`; applied to a Pod of the `transcoder` manifest above.

**Step 2b [E] — the target identity's own RBAC grants: none.** The identity this edge lands on, `media-processing/media-worker`, is named as a subject by **zero** RoleBindings and **zero** ClusterRoleBindings in the export (`grep "name: media-worker"` over `rolebindings.yaml` and `clusterrolebindings.yaml` returns no subject match; it appears only as `serviceAccountName` in the workload). So, unlike E1–E4, the escalation value here is **not** any additional Kubernetes API / RBAC reach — `media-worker` can do nothing through the API that the starting identity could not. The value is entirely the Pod's **node-level** privileged / host-root context, which is a separate (non-RBAC) class of exposure. This is why the edge is reported as node compromise rather than an RBAC-privilege gain.

**Step 3 [K] — image swap on an *existing* transcoder Pod (standard mechanics, not a live test).** Premise (conditional): a Pod of the `transcoder` manifest is running. If so, the target is **that existing Pod**, not a newly created one — a holder of `pods update/patch` (the Step 1 chain) submits a direct patch to that existing Pod's mutable container `image` field. A container-image update to a running Pod is accepted by the API server and changes only the image: the Pod keeps its existing `serviceAccountName: media-worker` and its existing `securityContext` (it is not a Deployment-template edit, and Kubernetes does not re-admit the Pod or reset those fields on an image change). Admission does not block it: the exported `disallow-privileged` policy targets Deployments in **Audit** mode (it does not reject), and `media-processing` carries **no PSA labels** (`admission/`, `podsecurity-labels.yaml`). The kubelet restarts the container with the attacker-chosen image. Being offline, the snapshot does not record the patch or pull, so this link stays conditional.

**Step 4 [K] — inherited identity and context.** Because only the image changed on the existing Pod, the new code executes under that Pod's **unchanged** identity `media-processing/media-worker` and its **unchanged** `privileged: true` + `SYS_ADMIN` + `hostNetwork` + read-write `hostPath: /` context — a mounted `media-worker` token and effective root on the host node (`/host` is the node filesystem).

**Becoming.** `media-processing/mediaproce-svc-01` (or `-02`/`-03`), whose only relevant grant is `pods update,patch` in `media-processing`, **would become code executing in the existing `transcoder` Pod under its unchanged `media-worker` identity and its unchanged privileged, `SYS_ADMIN`, host-networked, host-root context** — which **would** amount to node-level compromise, from a permission that reads only as "patch a pod." This outcome is **not asserted as reached**: links 3–4 are `[K]` behaviour, not runtime-tested. What the export establishes `[E]` is only the enabling grant (link 1) and the `transcoder` manifest's privileged/host-root declaration and `media-worker` identity (link 2); the image patch, the inheritance, and the resulting node compromise are the **conditional** consequences if that behaviour is exercised. The inherited identity `media-worker` carries no RBAC grants of its own (Step 2b), so the gain would be the node/host context, not API reach. Conditional (offline) on the `transcoder` Pod running, the image patch being accepted, and the pull succeeding. Node placement and blast radius to co-scheduled workloads are not in the export and are not claimed.

---

### E6. `maya.chen` can conditionally impersonate ServiceAccounts in `legacy-billing-migration`

**Bounded reach (read this first).** The effective impersonation targets are **only the ServiceAccounts in `legacy-billing-migration`** (the eight enumerated in Step 3). This path confers **no** user impersonation, **no** group impersonation, and **no** cluster-scoped reach of any kind — the enabling binding is namespaced. Everything below stays inside that boundary.

**Step 1 [E]: starting identity and enabling grant, split by impersonation resource.** RoleBinding `maya-billing-migrator` (namespace `legacy-billing-migration`) binds User `maya.chen` to Role `billing-migrator`. The **Role definition's** R2 *lists* apiGroup core (`""`), resources `serviceaccounts`, `users`, `groups`, verb `impersonate` (`roles.yaml`, Role `billing-migrator`) — but because this is bound by a **namespaced RoleBinding**, the Role's text and the binding's effective reach are two different things, and only the namespaced part is effective. By scope:
- **`serviceaccounts` — reachable.** ServiceAccounts are namespaced objects, so through this **namespaced** RoleBinding the `impersonate` verb is effective on ServiceAccounts **in `legacy-billing-migration` only** (enumerated in Step 3).
- **`users`, `groups` — no effective impersonation at all.** Users and groups are cluster-scoped (non-namespaced) identities; a namespaced RoleBinding cannot authorise impersonating them — neither cluster-wide nor inside `legacy-billing-migration` — and `maya.chen` has no ClusterRoleBinding (Step 4). This path therefore confers **zero** user/group impersonation; it is **not** claimed as any form of cluster-scoped reach. The effective impersonation targets are strictly the ServiceAccounts in `legacy-billing-migration` (Step 3).

R1 additionally grants core `pods`, `configmaps` `get,list` in the namespace.

**Step 2 [K]: conditional namespace-scoped impersonation.** If this exported RoleBinding is effective, Kubernetes permits `maya.chen` to make API requests with a ServiceAccount identity in `legacy-billing-migration`, the binding's namespace. The grant does not cover ServiceAccounts in other namespaces and does not give Maya their bearer tokens. This is the standard API impersonation behavior derived from the namespaced grant; no live impersonation was performed.

**Step 3 [E]: enumerate every target identity and its exported grants.** The identity objects are in `serviceaccounts.yaml`; each binding and Role below is in `rolebindings.yaml` and `roles.yaml`, respectively. These **eight** ServiceAccounts — `reconcile-job` plus `legacybill-svc-01` through `-07` — are the **complete** set in `legacy-billing-migration` (`serviceaccounts.yaml`; Section 4 of `0-rbac_map.md` lists the same eight and no others), and because the enabling RoleBinding is namespaced, impersonation cannot reach any ServiceAccount outside this namespace. The target set is therefore both exhaustive and bounded; each target's resulting permission below is reconstructed from the exact binding → Role rule that names it.

| Target identity after impersonation | Exported RoleBindings → Role rules | Resulting RBAC privilege in `legacy-billing-migration` |
|---|---|---|
| `reconcile-job` | No RoleBinding names this ServiceAccount. | No RBAC grants in the export. Impersonation reaches an identity with no exported Kubernetes API permissions. |
| `legacybill-svc-01` | `legacybill-svc-01-legacybill-role-01` → `legacybill-role-01` R1,R2; `legacybill-svc-01-legacybill-role-02` → `legacybill-role-02` R1 | Core Pods `get,list,watch`; Apps ReplicaSets and Deployments `get,list,watch`; core Pods, ConfigMaps, and Services `get,list`. |
| `legacybill-svc-02` | `legacybill-svc-02-legacybill-role-03` → `legacybill-role-03` R1,R2 | Core ConfigMaps and Services `get,list,watch,update,patch`; Apps Deployments and StatefulSets `get,list,watch`. |
| `legacybill-svc-03` | `legacybill-svc-03-legacybill-role-01` → `legacybill-role-01` R1,R2; `legacybill-svc-03-legacybill-role-03` → `legacybill-role-03` R1,R2 | Union: core Pods `get,list,watch`; Apps ReplicaSets and Deployments `get,list,watch`; core ConfigMaps and Services `get,list,watch,update,patch`; Apps Deployments and StatefulSets `get,list,watch`. |
| `legacybill-svc-04` | `legacybill-svc-04-legacybill-role-02` → `legacybill-role-02` R1 | Core Pods, ConfigMaps, and Services `get,list`. |
| `legacybill-svc-05` | `legacybill-svc-05-legacybill-role-02` → `legacybill-role-02` R1 | Core Pods, ConfigMaps, and Services `get,list`. |
| `legacybill-svc-06` | `legacybill-svc-06-legacybill-role-03` → `legacybill-role-03` R1,R2; `legacybill-svc-06-legacybill-role-01` → `legacybill-role-01` R1,R2 | Union: core Pods `get,list,watch`; Apps ReplicaSets and Deployments `get,list,watch`; core ConfigMaps and Services `get,list,watch,update,patch`; Apps Deployments and StatefulSets `get,list,watch`. |
| `legacybill-svc-07` | `legacybill-svc-07-legacybill-role-03` → `legacybill-role-03` R1,R2 | Core ConfigMaps and Services `get,list,watch,update,patch`; Apps Deployments and StatefulSets `get,list,watch`. |

**Step 4 [E]: no exported cluster-scoped grant.** The export has no ClusterRoleBinding for `maya.chen`; her only RoleBinding in this namespace is `maya-billing-migrator` (`clusterrolebindings.yaml`; `rolebindings.yaml`).

**Step 5 [K]: scope boundary.** The Role also lists user and group impersonation resources, but those targets require cluster-scoped authorization. This namespaced RoleBinding cannot grant that scope, and the export contains no ClusterRoleBinding for `maya.chen`. Therefore users and groups are not reachable targets; only the eight ServiceAccounts listed above are in scope.

**Becoming.** `maya.chen` — whose own grant is only `pods/configmaps get,list` in `legacy-billing-migration` (R1) — **becomes, at her choice, any one of the eight ServiceAccounts in that namespace**, acquiring exactly that target's export-reconstructed grants from the table above: nothing for `reconcile-job`; read-only (`get,list[,watch]` on pods/configmaps/services, plus deployments/replicasets read) for `legacybill-svc-01/-04/-05`; and configmaps+services **write** (`update,patch`) for `legacybill-svc-02/-03/-06/-07`. The reach stays inside `legacy-billing-migration`, and **no target grants Secret access** — so this edge broadens her identity but does not reach secrets or cross a namespace.

**Result — separated by evidence class.** `[E]` export-established: the enabling grant (Step 1), every target identity's RBAC (Step 3 table), the absence of any cluster-scoped binding for `maya.chen` (Step 4). `[K]` behavior-derived, not runtime-tested: the namespace-scoped impersonation itself (Step 2) and the scope boundary excluding user/group targets (Step 5). The export does not provide ServiceAccount tokens or record a live impersonation request.

---

### E7. `build/ci-runner` becomes `build/build-svc-04` (or `-05`) and gains cluster-wide `view`

**Step 1 [E] — enabling permission.** RoleBinding `ci-runner-build` (namespace `build`) binds `build/ci-runner` to Role `ci-build`. That Role's R2 (`roles.yaml`) is apiGroup core (`""`), resource `pods`, verbs `get,list,create` — so `ci-runner` can **create Pods in `build`**.

**Step 2 [E] — target identity and its cluster-wide grant.** ServiceAccounts `build-svc-04` and `build-svc-05` exist in `build` (`serviceaccounts.yaml`). They are each bound **cluster-wide** by a ClusterRoleBinding — `build-svc-04-view-139` and `build-svc-05-view-692` (`clusterrolebindings.yaml`) — to ClusterRole `view`, whose rules are `get,list,watch` on core `pods,services,endpoints,configmaps` and `apps/deployments,replicasets`. Because the binding is a ClusterRoleBinding, those read rights apply in **every namespace**.

**Step 3 [K] — workload identity transition.** Using the Pod-create grant in `build`, `ci-runner` submits a Pod whose spec sets `serviceAccountName: build-svc-04` (or `-05`) and `automountServiceAccountToken: true`. Both are ServiceAccounts in the Pod's own namespace, so no cross-namespace selection is involved; Kubernetes runs the Pod as that SA and projects its token.

**Admission/PSA.** `build` carries PSA `enforce: baseline`; the exported `disallow-privileged` policy targets Deployments in Audit mode and does not reject, and no exported admission rule restricts `serviceAccountName`. Baseline does not forbid ordinary ServiceAccount selection, so the Pod is admitted.

**Becoming.** `build/ci-runner`, whose own grant reads only as "create a pod in build", **becomes code running as `build/build-svc-04` (or `build-svc-05`) with cluster-wide `view`** — read access to pods, services, endpoints, configmaps, deployments and replicasets across **all** namespaces, far beyond `build`. Conditional (offline) on the Pod being admitted and scheduled; `[E]` establishes Steps 1–2, `[K]` the transition in Step 3.

---

### E8. `prod/deploy-bot` or `prod/billing-reconciler` becomes `prod/prod-svc-01` and gains cluster-wide `view`

**Step 1 [E] — enabling permission (two routes).** (a) RoleBinding `deploy-bot-deployer` (ns `prod`) → Role `deployer` R1: `apps/deployments,replicasets` `get,list,watch,create,update,patch` in `prod` — so `deploy-bot` can create/modify a Deployment. (b) RoleBinding `billing-reconciler-prod` (ns `prod`) → Role `reconciler` R2: `batch/jobs` `get,list,create` in `prod` — so `billing-reconciler` can create a Job. Either is a workload-create/modify grant in `prod`.

**Step 2 [E] — target identity and its cluster-wide grant.** ServiceAccount `prod-svc-01` exists in `prod` (`serviceaccounts.yaml`) and is bound **cluster-wide** by two ClusterRoleBindings — `prod-svc-01-view-677` and `prod-svc-01-view-509` (`clusterrolebindings.yaml`) — to ClusterRole `view`. So `prod-svc-01` holds `view`'s read rules in **every namespace** (the two CRBs grant the same rules; one is redundant cleanup).

**Step 3 [K] — workload identity transition.** `deploy-bot` sets `serviceAccountName: prod-svc-01` in a `prod` Deployment Pod template (it can modify the exported `orders-api`/`billing-worker`/`deploy-controller` Deployments, or create one); or `billing-reconciler` sets it in a `prod` Job template. `prod-svc-01` is a ServiceAccount in the Pod's own namespace; the controller reconciles Pods that run as `prod-svc-01` and project its token. No cross-namespace selection.

**Admission/PSA.** `prod` carries PSA `enforce: baseline`; `disallow-privileged` is Audit-only and does not restrict `serviceAccountName`; baseline permits ordinary ServiceAccount selection, so the workload is admitted.

**Becoming.** `prod/deploy-bot` (or `prod/billing-reconciler`), whose grants read only as "deploy in prod" / "run a job in prod", **becomes code running as `prod/prod-svc-01` with cluster-wide `view`** — cluster-wide read of pods, services, endpoints, configmaps, deployments and replicasets in **all** namespaces. Conditional (offline) on the workload being admitted and reconciled; `[E]` establishes Steps 1–2, `[K]` the transition in Step 3.

---

## 4. Dead ends (checked and cleared)

### N1. `prod/deploy-bot` through `migration-operator`

RoleBinding `legacy-migration-admin` in `legacy-billing-migration` binds `prod/deploy-bot` to namespaced Role `migration-operator`.

- Role `migration-operator`, bound to `prod/deploy-bot` by `legacy-migration-admin` in `legacy-billing-migration`, grants only `get,list` on `roles,rolebindings` and grants `create,bind,escalate` on `roles,clusterroles` (`rolebindings.yaml`; `roles.yaml`). The decisive blocker is that `get,list` do not include `create`, `update`, or `patch` on `rolebindings`; the subject cannot add or change a binding to attach a Role to itself or another subject.
- Because `legacy-migration-admin` is a namespaced RoleBinding, its `clusterroles` rule does not grant cluster-scoped access to ClusterRole objects. `escalate` may allow creating an elevated namespaced Role, but without RoleBinding write permission that Role remains unattached and grants no new subject access.

**Result.** `bind` and `escalate` do not make `deploy-bot` an administrator here. The export shows only RoleBinding reads, so the subject cannot attach a Role; the namespaced binding also cannot provide cluster-scoped ClusterRole authority. This is a dead end, not a current namespace takeover or cluster-wide reach.

## 5. Evidence boundary

This assessment is derived from the supplied export; no Kubernetes cluster or API server is in scope. [E] steps are directly reproducible from the cited YAML objects. [K] steps describe the Kubernetes behavior that connects those permissions and objects into an identity transition; they are not represented as executed requests or observed live state. Runtime facts absent from the export—such as node placement, image pull success, or whether a particular patch was applied—are not asserted. In particular, E5 establishes the configured privileged execution context but not which other workloads share its node.
