# Changelog

All notable changes to this chart will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this chart adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [8.0.0] - 2026-12-01

### Changed
- Major version bump without functional changes. No changes to templates or values; the rendered manifests are identical to the previous version.
- Reason: break the link between this chart's version and the versions of its upstream/dependent charts, so the version break is clearly visible. From now on, this chart's version moves independently.

> **Note:** for an upgrade guide, refer to [UPGRADE.md](UPGRADE.md)

[8.0.0]: https://github.com/iits-consulting/charts/compare/keycloakx-7.3.1...keycloakx-8.0.0

## [7.3.1] - 2026-11-19

### Security
- Mitigate CVE-2026-114938 (Java4Shell) by adding `-XX:-UseBASE64Intrinsics` to the default `keycloakx.configMapEnv.JAVA_OPTS_APPEND` (no Keycloak or upstream chart update)

[7.3.1]: https://github.com/iits-consulting/charts/compare/keycloakx-7.3.0-add-dashboard...keycloakx-7.3.1

## [7.3.0-add-dashboard] - 2026-08-31

### Added
- Add Grafana dashboard, enabled via `.Values.grafanaDashboard.enabled` (disabled by default)

### Changed
- Update used upstream chart to 7.2.0 (appVersion 26.6.2)

[7.3.0-add-dashboard]: https://github.com/iits-consulting/charts/compare/keycloakx-7.3.0...keycloakx-7.3.0-add-dashboard

## [7.3.0] - 2026-08-25

### Changed
- Update underlying chart to 7.3.0 (appVersion 26.7.2)

[7.3.0]: https://github.com/iits-consulting/charts/compare/keycloakx-7.1.11...keycloakx-7.3.0

## [7.1.11] - 2026-06-12

### Added
- Add optional Postgres + PostgresUser CRs (`postgresOperator.databases`) for movetokube/postgres-operator integration.
- Add `postgresOperator.annotations` (global) plus per-database and per-user `annotations` overrides on the Postgres / PostgresUser CRs. Enables pinning CRs to a specific operator instance via `postgres-operator/instance: <name>`.

### Changed
- Update underlying chart to 7.1.11 (appVersion 26.5.6)

[7.1.11]: https://github.com/iits-consulting/charts/compare/keycloakx-7.1.8...keycloakx-7.1.11

## [7.1.8] - 2026-03-03

### Added
- Initial release

[7.1.8]: https://github.com/iits-consulting/charts/releases/tag/keycloakx-7.1.8
