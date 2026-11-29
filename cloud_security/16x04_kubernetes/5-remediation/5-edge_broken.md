# Broken escalation path: CI runner to cluster-superuser

## Change

In `5-fixed_manifests.yaml`, RoleBinding `ci-runner-platform-deploy` remains in namespace `platform` and still binds `build/ci-runner` to Role `platform-deployer`. The Role's core-Pod rule is narrowed from `get,list,watch,create` to `get,list,watch`; the separate `configmaps` and `serviceaccounts` `get,list` rule remains. Only the Pod `create` verb was removed.

## Re-derive the route after the change

1. The source RoleBinding `ci-runner-platform-deploy` still exists in `platform` and still references `platform-deployer`; removal of the binding is not the remediation.
2. The fixed `platform-deployer` rule allows only `get,list,watch` on core Pods in `platform`. It no longer grants `create` on Pods. The other read permissions remain as before.
3. The Pod-creation step is required for `build/ci-runner` to submit a Pod in `platform` selecting `serviceAccountName: controller-admin`. Read access to Pods, ConfigMaps, or ServiceAccounts does not authorize Pod creation. No other exported binding grants `build/ci-runner` Pod `create` in `platform`.
4. Therefore the path stops at the missing `create pods` authorization: `build/ci-runner` cannot create the Pod that would select `platform/controller-admin` through this route.
5. `platform/controller-admin` still receives wildcard, cluster-wide permissions through ClusterRoleBinding `platform-controller-admin` → ClusterRole `cluster-superuser`. That target privilege is unchanged; this remediation blocks the starting subject's path to it.

Stopped path: `build/ci-runner` → `ci-runner-platform-deploy` → `platform-deployer` (Pod `get,list,watch`, no `create`) → **stop** → no Pod selecting `platform/controller-admin` → no E1 transition to `cluster-superuser`.
