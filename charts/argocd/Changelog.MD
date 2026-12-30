# Changelog

## Chart Versions

### 21.3.2
- Bump `argo-cd` chart 10.20.12 → 10.20.15 (Argo CD stays at v3.6.7)
- Removed the `argo-cd.global.image.tag` pin; the image tag now follows the `argo-cd` chart, which ships v3.6.7
- 📖 See [UPGRADE.md](./UPGRADE.md#upgrade-to-version-2132) for the upgrade procedure

### 21.3.1
- Bump `argo-cd` chart 10.20.2 → 10.20.12 and AppVersion to 3.6.7 (Argo CD v3.6.3 → v3.6.7)
- Argo CD image pinned to v3.6.7 via `argo-cd.global.image.tag` (chart 10.20.12 ships v3.6.6); fixes the critical advisories GHSA-32j2-vqvw-hj3m and GHSA-43vj-mr2c-f2gw
- 📖 See [UPGRADE.md](./UPGRADE.md#upgrade-to-version-2131) for the upgrade procedure

### 21.3.0
- Bump `argo-cd` chart 10.3.3 → 10.20.2 and AppVersion to 3.6.3 (Argo CD v3.5.1 → v3.6.3)
- Helm release names (`spec.source.helm.releaseName`) are passed to Helm literally; manifest generation fails for an Application whose release name is not a valid Helm release name or uses template syntax
- `argocd-repo-server` no longer mounts a service account token
- Kyverno `Policy` resources report `Degraded` when `Ready=False`, and Kyverno `DeletingPolicy` resources can become `Healthy`
- Redis image of `redis-ha` changes from `8.2.3-alpine` to `8.6.4-alpine` (`redis-ha` chart stays at 4.38.0); HAProxy image unchanged
- Applications with the sync option `ServerSideApply=true` are now diffed with Server-Side Diff, which also runs validating admission webhooks (e.g. Kyverno `Enforce` policies) during the diff
- All Argo CD workloads now set a pod-level `securityContext.seccompProfile.type: RuntimeDefault`; containers already used `RuntimeDefault`, so the effective seccomp profile does not change
- `helm.sh/chart` is no longer set on pod template labels, and `checksum/*` annotations only hash ConfigMap/Secret data, so a later chart release alone no longer restarts the pods
- New headless Service `argocd-application-controller` (matches the v3.6.0 manifests); the application controller additionally mounts the optional `argocd-tls-certs-cm`
- `argocd-server` ClusterRole gains `update` on `*/finalizers`; `argocd-cm` ignores the `argocd.argoproj.io/refresh-timestamp` and `hydrate-timestamp` annotations on Applications; `ssh.bitbucket.org` added to the default SSH known hosts
- Redis HA sentinel gets a `postStart` hook (`sentinel reset argocd`) against high sentinel CPU after rolling updates
- Workloads read additional optional `argocd-cmd-params-cm` keys as env vars (gRPC TXT config, TLS curve preferences, Redis sentinel/key prefix, OTLP sample ratio, controller metrics labels, ApplicationSet workqueue tuning); none of them is set by this chart
- Argo CD CRDs updated (additive: new fields, changed descriptions only)
- 📖 See [UPGRADE.md](./UPGRADE.md) for the upgrade procedure

### 21.2.0
- Removed default CPU limits from application-controller and repo-server to avoid CPU throttling; set `argo-cd.<component>.resources.limits.cpu` if a limit is wanted

### 21.1.0
- Added `PrometheusRule` template for alerting on ArgoCD applications (disabled by default), with a defaultSet of rules
- Activated metric collection for ArgoCD controller

### 21.0.0
- AppVersion upgrade to 3.5.1
- **Breaking:** New selector on deployment `argocd-redis-ha-haproxy` which cannot be updated in place. Upgrade steps to deal with this:
  1. disable self-heal on ArgoCD
  2. orphan delete the deployment `argocd-redis-ha-haproxy`,
  3. sync the new version of ArgoCD (creates new `argocd-redis-ha-haproxy` deployment and pods for it)
  4. manually delete the OLD replicaset directly on cluster
  5. enable self-heal on ArgoCD```

### 20.1.1
-  AppVersion upgrade to 3.2.12 to fix security issues

### 20.1.0
-  AppVersion upgrade to 3.2.11

### 20.0.0
- **Breaking:** Adjust the default RBAC role settings to match a new keycloak oidc pattern

### 19.0.0

- **Breaking:** HA setup as default, requires at least three different cluster nodes (see [this note](https://argo-cd.readthedocs.io/en/stable/operator-manual/high_availability/) in the ArgoCD docs)
- Enabled Redis HA setup instead of Redis single node deployment
- Run with 2 applicationSet-controller replicas per default


### 18.2.0

- Fixing bugs in the values.yaml which appeared after changing the dependency chart. Because of this, some configs weren't taking effect
- Updating dependency chart to latest 8x. version, specifically 8.6.4 - this updates argocd to 3.1.8

### 18.1.1

- Explicitly set the params `server.insecure: true` and `server.rootpath: "/argocd"` to fix ingress
- Use YAML anchor on `server.rootpath` and `server.ingress.path`
- Removed env `ARGOCD_SERVER_ROOTPATH` and old `insecure: true`

### 18.1.0

- Update Argo-cd helm chart dependency to 8.5.0 which includes ArgoCD in Version 3.1.5

### 18.0.0

- **Breaking:** Switch from Bitnami to Argo Project implementation of ArgoCD
- Converted `values.yaml` to ArgoProj requirements (actual configuration was kept as good as possible)
- Reenabled `policyException` in values

### 17.0.0

- **Breaking:** Split ArgoCD setup and ArgoCD configuration in two different repositories. To get the same setup as before, add the argocd-apps repo in Version 1.0.0 with the same code as additional chart

### 16.3.3

- AppVersion update to 2.14.4

### 16.3.2

- AppVersion update to 2.13.4
- Added the possibility to set the `enableOCI` flag on the helm-registries

Example of oci Helm Charts:

```hcl
infrastructure-charts = {
  helmRegistries = {
    bitnamiCharts = {
      url       = "registry-1.docker.io/bitnamicharts"
      enableOCI = true
    }
  }
  ...
}
```

### 16.3.1

- AppVersion update to 2.12.4
- No other migrations necessary
