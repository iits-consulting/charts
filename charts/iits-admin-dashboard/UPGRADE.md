# Upgrade description

Actions needed when upgrading within our chart defaults to the mentioned versions.

## 1.9.0

From 1.8.0, static-website image 2.1.0 → 2.6.0. The jump can be done directly.

| Area | Severity | Action |
|------|----------|--------|
| Patched container `command`/`args` | Breaking | Only if you patch them: [step 1](#steps) |
| Private registry / image mirror | Action required | Only if you mirror images: [step 2](#steps) |
| Chart values | None | No action needed, no key was renamed or removed |

### Steps
1. If you patch the container's `command` or `args` (e.g. with Kustomize or Kyverno), replace `/busybox httpd` with `/busybox-httpd`. Action: none with chart defaults.
2. If your cluster pulls from a mirror, mirror `lipanski/docker-static-website:2.6.0` first. Action: none if you pull from Docker Hub.
3. Action: set `targetRevision` to `1.9.0` and sync.

### After
- Both pods are `Ready` and the dashboard loads, including the tile images

### Rollback
- Set `targetRevision` back to `1.8.0` and remove any `deployment.image` overrides, they have no effect there

### References
- [docker-static-website releases](https://github.com/lipanski/docker-static-website/releases)
