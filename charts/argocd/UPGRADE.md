# Upgrade to Version 21.3.2

Bumps the `argo-cd` chart 10.20.12 → 10.20.15; Argo CD stays at v3.6.7. No intermediate versions
need to be installed. Coming from a version before 21.3.1, do the
[21.3.1 steps](#upgrade-to-version-2131) first (and the [21.3.0 steps](#upgrade-to-version-2130)
if coming from before 21.3.0).

## Risk summary

| Area | Severity | Action |
|---|---|---|
| Image tag no longer pinned by this chart | low | Only if you set `argo-cd.global.image.tag` yourself: check it, see [step 1](#1-check-your-own-image-tag-override) |
| Argo CD version, pod templates of the Argo CD and Redis workloads | none | No action needed: unchanged with the default values, no pod restart expected |
| Selectors, CRDs, `redis-ha` subchart | none | No action needed: unchanged |
| `redis_exporter` v1.101.1, `argocd-extension-installer` v1.1.1 | none | No action needed: disabled in this chart. If you enabled them, mirror the new images and expect the affected pods to restart |

## Pre-flight checklist

* [ ] Own `argo-cd.global.image.tag` override (if any) is removed or not older than `v3.6.7` ([step 1](#1-check-your-own-image-tag-override))
* [ ] All Applications are `Synced`/`Healthy` before the upgrade

## 1. Check your own image tag override

An `argo-cd.global.image.tag` in your own values still takes precedence over the chart.

**Action:** remove the override, or make sure it is not older than `v3.6.7`. None if you do not set it.

## 2. Roll out chart 21.3.2

Set the `helm_release` (or `targetRevision`) of `argocd` to `21.3.2` and apply.

**Action:** apply, then wait until all pods in the `argocd` namespace are `Ready`.

## Post-upgrade verification

* [ ] The pods run `quay.io/argoproj/argocd:v3.6.7`
* [ ] All Applications are `Synced`/`Healthy`

## Rollback

Set the chart version back to `21.3.1`. It runs the same Argo CD version.

## References

* [argo-cd chart 10.20.15](https://github.com/argoproj/argo-helm/releases/tag/argo-cd-10.20.15)
* [Argo CD v3.6.7](https://github.com/argoproj/argo-cd/releases/tag/v3.6.7)

# Upgrade to Version 21.3.1

Bumps the `argo-cd` chart 10.20.2 → 10.20.12 and Argo CD v3.6.3 → v3.6.7. The `argo-cd` chart
ships v3.6.6, so this chart pins the image to v3.6.7. All versions in between are Argo CD 3.6
patch releases: upgrade directly from 21.3.0 without installing them one by one, and without
changing any values. Coming from a version before 21.3.0, do the
[21.3.0 steps](#upgrade-to-version-2130) first.

## Risk summary

| Area | Severity | Action |
|---|---|---|
| Critical repo-server vulnerabilities GHSA-32j2-vqvw-hj3m and GHSA-43vj-mr2c-f2gw (fixed in v3.6.7) | high | No action beyond the upgrade itself; roll out promptly, see [step 4](#4-roll-out-chart-2131) |
| Helm 4.3.3 (v3.6.6): charts whose JSON schema has a `$ref` to an external URL or file fail manifest generation | medium | Find and work around affected Applications, see [step 3](#3-handle-charts-with-external-json-schema-refs). No chart in this repository is affected |
| Resources that do not match `resource.selectors` are no longer created or updated (v3.6.4, breaking upstream) | low | Check that `argocd-cm` has no `resource.selectors`, see [step 1](#1-check-for-resourceselectors) |
| Negated namespaces in AppProject destinations written with `name:` are now enforced (v3.6.6) | low | Check projects with such entries, see [step 2](#2-check-negated-project-destinations-written-with-name) |
| All Argo CD pods restart once (new image) | low | Plan the rollout outside of deployment windows, see [step 4](#4-roll-out-chart-2131) |
| Selectors / immutable fields | none | No action needed: unchanged in the rendered output |
| Argo CD CRDs, `redis-ha` subchart, Redis/HAProxy images | none | No action needed: identical in 10.20.2 and 10.20.12 |
| New optional upstream values (`<component>.existingVolumes`, `redisSecretInit.*`, controller `k8s.client.qps`/`burst`), `altssh.bitbucket.org` known hosts, redis-exporter tag | none | No action needed: unset or disabled in this chart, or additive |

## Pre-flight checklist

* [ ] Private/mirrored registry (if any) contains `quay.io/argoproj/argocd:v3.6.7`
* [ ] `argocd-cm` has no `resource.selectors`, or every managed resource matches it ([step 1](#1-check-for-resourceselectors))
* [ ] No AppProject relies on an unenforced `name:` deny entry ([step 2](#2-check-negated-project-destinations-written-with-name))
* [ ] Applications that use Helm charts from outside this repository are known ([step 3](#3-handle-charts-with-external-json-schema-refs))
* [ ] All Applications are `Synced`/`Healthy` before the upgrade

## 1. Check for `resource.selectors`

From v3.6.4 a resource of an Application that does not match a `resource.selectors` rule is
dropped from the target state: Argo CD no longer creates or updates it (existing objects stay and
are not pruned) and reports it in an `ExcludedResourceWarning` condition. This chart does not set
the key.

```bash
kubectl -n argocd get configmap argocd-cm -o jsonpath='{.data.resource\.selectors}'
```

**Action:** none if the output is empty. Otherwise make sure every resource that must stay
managed matches a selector rule.

## 2. Check negated project destinations written with `name:`

Before v3.6.6 a deny entry such as `{name: '*', namespace: '!kube-system'}` was ignored, so
Applications could still deploy into that namespace. It is now enforced, and such Applications
fail with `InvalidSpecError`. Entries written with `server:` (as rendered by `argocd-apps`)
behave as before.

```bash
kubectl get appprojects -A -o json | jq -r '.items[]
  | select(any(.spec.destinations[]?; (.name // "") != "" and (.namespace | startswith("!"))))
  | "\(.metadata.namespace)/\(.metadata.name)"'
```

**Action:** none if the output is empty. Otherwise move Applications of the listed projects out
of the denied namespaces, or adjust the project, before the rollout.

## 3. Handle charts with external JSON schema refs

Argo CD v3.6.6 renders charts with Helm 4.3.3, which no longer resolves a `$ref` in
`values.schema.json` that points to an external URL or file. Manifest generation for such a
chart fails with `external schema $ref resolution is not supported`. No chart in this repository
uses one; charts from other sources can. Before the rollout, list the Applications that use Helm
charts from other repositories:

```bash
kubectl get applications -A -o json | jq -r '.items[]
  | . as $app | [.spec.source, (.spec.sources // [])[]][] | select(. != null and .chart != null)
  | "\($app.metadata.namespace)/\($app.metadata.name): \(.repoURL) \(.chart) \(.targetRevision)"'
```

After the rollout, find the ones that fail:

```bash
kubectl get applications -A -o json | jq -r '.items[]
  | select(any(.status.conditions[]?; .type == "ComparisonError" and (.message | contains("external schema $ref resolution is not supported"))))
  | "\(.metadata.namespace)/\(.metadata.name)"'
```

**Action:** for each listed Application set `spec.source.helm.skipSchemaValidation: true` and
track a fix with the chart's authors.

## 4. Roll out chart 21.3.1

Set the `helm_release` (or `targetRevision`) of `argocd` to `21.3.1` and apply. Every Argo CD
pod restarts once for the new image; `redis-ha` and HAProxy pods keep their images.

**Action:** apply, then wait until all pods in the `argocd` namespace are `Ready`.

## Post-upgrade verification

* [ ] All pods in `argocd` are `Ready`
* [ ] The pods run `quay.io/argoproj/argocd:v3.6.7` (`argocd version` or the UI "About" dialog reports v3.6.7)
* [ ] All Applications that were `Synced`/`Healthy` before are `Synced`/`Healthy` again
* [ ] No Application has a new `ExcludedResourceWarning`, `InvalidSpecError` or external `$ref` `ComparisonError` ([step 3](#3-handle-charts-with-external-json-schema-refs))

## Rollback

Set the `argocd` release back to `21.3.0` and apply. All pods restart once more. CRDs are
identical in both versions, so no resource needs migrating. A rollback also reverts the
v3.6.4–v3.6.7 fixes; v3.6.3 is vulnerable to GHSA-32j2-vqvw-hj3m and GHSA-43vj-mr2c-f2gw.

## References

* [Argo CD upgrade guide 3.5 → 3.6](https://argo-cd.readthedocs.io/en/stable/operator-manual/upgrading/3.5-3.6/)
* [Argo CD v3.6.4 release](https://github.com/argoproj/argo-cd/releases/tag/v3.6.4)
* [Argo CD v3.6.6 release](https://github.com/argoproj/argo-cd/releases/tag/v3.6.6)
* [Argo CD v3.6.7 release](https://github.com/argoproj/argo-cd/releases/tag/v3.6.7)
* [GHSA-32j2-vqvw-hj3m: symlinks into .git let a repository run commands on the repo-server](https://github.com/argoproj/argo-cd/security/advisories/GHSA-32j2-vqvw-hj3m)
* [GHSA-43vj-mr2c-f2gw: a Kustomize Helm release name can run commands in the repo-server](https://github.com/argoproj/argo-cd/security/advisories/GHSA-43vj-mr2c-f2gw)
* [Helm v4.3.3 security release: JSON schema no longer supports external refs](https://helm.sh/blog/security-release-v4.3.3-v3.22.2#2-json-schema-no-longer-supports-refs-to-external-urls-or-files)
* [argo-cd#31225: exclude target resources filtered out by resource.selectors](https://github.com/argoproj/argo-cd/pull/31225)
* [argo-cd#31524: apply negated namespaces to project destinations selected by name](https://github.com/argoproj/argo-cd/pull/31524)
* [argo-helm releases (argo-cd chart)](https://github.com/argoproj/argo-helm/releases?q=argo-cd)

# Upgrade to Version 21.3.0

Bumps the `argo-cd` chart 10.3.3 → 10.20.2 (Argo CD v3.5.1 → v3.6.3). The jump crosses the
Argo CD 3.5 → 3.6 boundary; none of the intermediate chart releases needs to be applied
individually. No values have to be changed. What changed is listed in the
[Changelog](./Changelog.MD#2130).

## Risk summary

| Area | Severity | Action |
|---|---|---|
| Server-Side Diff for apps with `ServerSideApply=true` | medium | Inventory affected apps, watch them for new OutOfSync, see [step 1](#1-find-the-applications-that-switch-to-server-side-diff) and [step 5](#5-review-the-applications-on-server-side-diff) |
| Validating webhooks (Kyverno `Enforce`) run during the diff | medium | Expect violations as `ComparisonError` before sync, see [step 6](#6-handle-diff-errors-from-validating-webhooks) |
| Helm release names passed literally (v3.6.3, GHSA-v2hj-322q-6cg4) | medium | Fix Applications with an invalid or templated `releaseName` before the rollout, see [step 3](#3-check-helm-release-names) |
| `ignoreDifferences` (`jqPathExpressions` for webhooks, CRD `caBundle`, Applications, Certificates) | low | No action needed: v3.6.3 applies the same normalizer to the predicted and the live object in Server-Side Diff; verify in [step 5](#5-review-the-applications-on-server-side-diff) |
| Kyverno `Policy` health (`Degraded` when `Ready=False`) | low | Expect apps with not-ready Kyverno policies to turn `Degraded`, see [step 7](#7-kyverno-security-context-policy-and-policy-health) |
| Pod-level `securityContext` vs. Kyverno `enforce-security-context` and the repo-server `PolicyException` | low | No action needed, see [step 7](#7-kyverno-security-context-policy-and-policy-health) |
| All Argo CD pods restart once (new images, label/checksum changes) | low | Plan the rollout outside of deployment windows, see [step 4](#4-roll-out-the-chart) |
| New headless Service `argocd-application-controller` | low | Make sure no hand-made Service with that name exists, see [step 2](#2-check-for-a-hand-made-application-controller-service) |
| `argocd-repo-server` no longer mounts a service account token | none | No action needed: the repo server Role of this chart has no rules and no plugin sidecars are configured |
| Selectors / immutable fields (Deployments, StatefulSets incl. `redis-ha-haproxy`) | none | No action needed: all `selector`s and `serviceName`s render unchanged |
| Argo CD CRDs | none | No action needed: changes are additive and the chart applies them |
| Metrics / `PrometheusRule` (`argocd_app_info`, `argocd_app_sync_total`) | low | No metric changes are announced for 3.6; verify after the upgrade, see [post-upgrade verification](#post-upgrade-verification) |
| OTLP / tracing breaking changes of Argo CD 3.6 | none | No action needed: this chart does not configure OTLP |

## Pre-flight checklist

* [ ] Private/mirrored registry (if any) contains `quay.io/argoproj/argocd:v3.6.3` and `ecr-public.aws.com/docker/library/redis:8.6.4-alpine` (HAProxy `3.3.10-alpine` is unchanged)
* [ ] The list of Applications that switch to Server-Side Diff is known ([step 1](#1-find-the-applications-that-switch-to-server-side-diff))
* [ ] No hand-made Service `argocd-application-controller` exists ([step 2](#2-check-for-a-hand-made-application-controller-service))
* [ ] No Application uses an invalid or templated Helm release name ([step 3](#3-check-helm-release-names))
* [ ] All Applications are `Synced`/`Healthy` before the upgrade, so new OutOfSync or Degraded states can be attributed to it

## 1. Find the Applications that switch to Server-Side Diff

Every Application with the sync option `ServerSideApply=true` is diffed server-side from now on.
This covers `argocd-apps` projects with `serverSideApply` set and child apps such as
`prometheus-stack`. Check the rendered Applications, not the values: in `argocd-apps`,
`serverSideApply: "false"` (a string) also renders `ServerSideApply=true`.

```bash
kubectl get applications -A -o json | jq -r '.items[]
  | select((.spec.syncPolicy.syncOptions // []) | index("ServerSideApply=true"))
  | select(.metadata.annotations["argocd.argoproj.io/compare-options"] // "" | test("ServerSideDiff=false") | not)
  | "\(.metadata.namespace)/\(.metadata.name)"'
```

**Action:** record the list; these are the apps to watch in step 5 and 6.

## 2. Check for a hand-made application controller Service

The chart now creates the headless Service `argocd-application-controller`.

```bash
kubectl -n argocd get service argocd-application-controller
```

**Action:** if it exists and is not managed by Helm, delete it before the rollout.

## 3. Check Helm release names

Argo CD v3.6.3 passes `spec.source.helm.releaseName` (also from `.argocd-source.yaml`) to Helm
literally. A release name must consist of lowercase letters, digits, `-` and `.`, start and end
with a letter or digit, and be at most 53 characters long. Otherwise manifest generation fails.

```bash
kubectl get applications -A -o json | jq -r '.items[]
  | . as $app
  | [.spec.source, (.spec.sources // [])[]] | map(select(. != null) | .helm.releaseName // empty)[]
  | select((test("^[a-z0-9]([-a-z0-9.]*[a-z0-9])?$") and length <= 53) | not)
  | "\($app.metadata.namespace)/\($app.metadata.name): \(.)"'
```

Release names set in `.argocd-source.yaml` files in Git are not visible on the Application; check
those repositories separately.

**Action:** fix every listed release name in Git before the rollout.

## 4. Roll out the chart

Set the `helm_release` (or `targetRevision`) of `argocd` to `21.3.0` and apply. Every Argo CD
pod restarts once, including `redis-ha` server and `haproxy`. The rollout keeps the existing
selectors, so no orphan delete or replica set cleanup is needed.

**Action:** apply, then wait until all pods in the `argocd` namespace are `Ready`.

## 5. Review the Applications on Server-Side Diff

Hard refresh the apps from step 1 and look at the ones that turn `OutOfSync`.

```bash
kubectl get applications -A -o json | jq -r '.items[]
  | select(.status.sync.status != "Synced")
  | "\(.metadata.namespace)/\(.metadata.name) \(.status.sync.status)"'
```

For each remaining diff decide whether it is real (the live state does deviate from Git) or
noise. Pay special attention to `MutatingWebhookConfiguration`, `ValidatingWebhookConfiguration`
and CRD conversion `caBundle` fields: these must stay hidden by the `ignoreDifferences` of this
chart. If an app shows a permanent diff that cannot be fixed in its manifests right away, opt it
back into the legacy diff on the Application:

```yaml
metadata:
  annotations:
    argocd.argoproj.io/compare-options: ServerSideDiff=false
```

**Action:** no app from step 1 stays permanently `OutOfSync`; every opt-out annotation is
tracked as a follow-up.

## 6. Handle diff errors from validating webhooks

Validating webhooks now run in the Server-Side Diff dry-run. A resource that a Kyverno
`Enforce` policy rejects now shows up as a `ComparisonError` on the app before any sync, not
only as a failed sync.

```bash
kubectl get applications -A -o json | jq -r '.items[]
  | select(any(.status.conditions[]?; .type == "ComparisonError"))
  | "\(.metadata.namespace)/\(.metadata.name): \([.status.conditions[] | select(.type == "ComparisonError") | .message] | join("; "))"'
```

**Action:** for each error, fix the manifest or add a `PolicyException`; these resources would
also have failed at sync time before the upgrade.

## 7. Kyverno security context policy and policy health

The chart now sets a pod-level `seccompProfile: RuntimeDefault`. The Kyverno
`enforce-security-context` policy only adds pod-level fields that are missing, and
`RuntimeDefault` is the value it set before. The `argocd-repo-server` `PolicyException`
still matches by name.

Argo CD v3.6.3 reports a Kyverno `Policy` with `Ready=False` as `Degraded` (before it stayed
`Healthy`). Apps that ship such a policy turn `Degraded`, and the `ApplicationDegraded` alert of
this chart fires for them after 30 minutes.

```bash
kubectl get policies.kyverno.io -A -o json | jq -r '.items[]
  | select(any(.status.conditions[]?; .type == "Ready" and .status == "False"))
  | "\(.metadata.namespace)/\(.metadata.name)"'
```

**Action:** fix the listed policies, or accept the resulting `Degraded` state as correct.

## Post-upgrade verification

* [ ] All pods in `argocd` are `Ready`: application controller, repo server, server, applicationset controller, `redis-ha` server and `redis-ha-haproxy`
* [ ] The pods run `quay.io/argoproj/argocd:v3.6.3` (`argocd version` or the UI "About" dialog reports v3.6.3)
* [ ] No sync/apply errors about selectors or immutable fields on the `argocd` resources
* [ ] All Applications that were `Synced`/`Healthy` before are `Synced`/`Healthy` again ([step 5](#5-review-the-applications-on-server-side-diff)), no new `ComparisonError` ([step 6](#6-handle-diff-errors-from-validating-webhooks))
* [ ] Prometheus targets of the ServiceMonitors `argocd-application-controller`, `argocd-repo-server` and `argocd-server` are `up`
* [ ] `argocd_app_info` and `argocd_app_sync_total` return series with the labels `project`, `name`, `namespace`, `health_status`, `sync_status`, `autosync_enabled`, `operation` and `phase` used by the `PrometheusRule` (if `prometheusRule.enabled`)

## Rollback

Set the `argocd` release back to `21.2.0` and apply. All pods restart once more. The CRDs are
rendered by the chart and go back to the v3.5.1 schema; since 21.3.0 only added fields, existing
Applications, ApplicationSets and AppProjects stay valid unless they started using a new field.
`ServerSideDiff=false` annotations added in step 5 can stay; they match the legacy diff that
v3.5.1 uses for these apps anyway. A rollback also reverts the v3.6.3 security fixes.

## References

* [Argo CD upgrade guide 3.5 → 3.6](https://argo-cd.readthedocs.io/en/stable/operator-manual/upgrading/3.5-3.6/)
* [Argo CD v3.6.2 release](https://github.com/argoproj/argo-cd/releases/tag/v3.6.2)
* [Argo CD v3.6.3 release](https://github.com/argoproj/argo-cd/releases/tag/v3.6.3)
* [argo-helm releases (argo-cd chart)](https://github.com/argoproj/argo-helm/releases?q=argo-cd)
* [Argo CD Server-Side Diff](https://argo-cd.readthedocs.io/en/stable/user-guide/diff-strategies/#server-side-diff)
