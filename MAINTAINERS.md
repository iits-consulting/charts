# Maintainers

Every chart in [`charts/`](charts) has maintainers. The maintainers of a chart:

- review and approve pull requests for the chart
- keep the chart and its dependencies up to date
- decide on breaking changes and major version bumps of the chart
- are the first point of contact for issues concerning the chart

Reviews are requested from the maintainers automatically through [`.github/CODEOWNERS`](.github/CODEOWNERS).

| Chart | Maintainers |
|-------|-------------|
| [akhq](charts/akhq) | _unassigned_ |
| [argocd](charts/argocd) | @t0ms3n, @hoeftale, @EhmJa |
| [argocd-apps](charts/argocd-apps) | @t0ms3n, @hoeftale, @EhmJa |
| [argocd-oidc](charts/argocd-oidc) | @t0ms3n, @hoeftale, @EhmJa |
| [cce-storage-classes](charts/cce-storage-classes) | @t0ms3n, @hoeftale, @EhmJa |
| [cert-manager](charts/cert-manager) | @raslen-iits, @lampe2124, @martinclaus1 |
| [common](charts/common) | @mattef92, @AHa-iits |
| [elastalert](charts/elastalert) | @mattef92, @AHa-iits |
| [elastic-operator](charts/elastic-operator) | @mattef92, @AHa-iits |
| [ext-postgres-operator](charts/ext-postgres-operator) | _unassigned_ |
| [iits-admin-dashboard](charts/iits-admin-dashboard) | @mattef92, @AHa-iits |
| [kafka](charts/kafka) | _unassigned_ |
| [kasm](charts/kasm) | _unassigned_ |
| [keycloakx](charts/keycloakx) | @mattef92, @AHa-iits |
| [kumoops-admin-dashboard](charts/kumoops-admin-dashboard) | _unassigned_ |
| [kyverno](charts/kyverno) | @t0ms3n, @hoeftale, @EhmJa |
| [oidc-forward-auth](charts/oidc-forward-auth) | @raslen-iits, @lampe2124, @martinclaus1 |
| [prometheus-stack](charts/prometheus-stack) | @raslen-iits, @lampe2124, @martinclaus1 |
| [tcp-proxy](charts/tcp-proxy) | _unassigned_ |
| [traefik](charts/traefik) | @raslen-iits, @lampe2124, @martinclaus1 |
| [vulnerability-checks](charts/vulnerability-checks) | @mattef92, @AHa-iits |

Charts marked _unassigned_ have no maintainers. Changes to them are welcome, but expect slower reviews.
If you rely on one of them, consider becoming a maintainer.

When you add a new chart, add it to this table and to [`.github/CODEOWNERS`](.github/CODEOWNERS).
