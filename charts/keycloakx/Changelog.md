# Changelog

## Chart Versions

### 8.0.0
 - Major version bump without functional changes. No changes to templates or values; the rendered manifests are identical to the previous version.
 - Reason: break the link between this chart's version and the versions of its upstream/dependent charts, so the version break is clearly visible. From now on, this chart's version moves independently.

### 7.3.1
 - Mitigate CVE-2026-114938 (Java4Shell) by adding `-XX:-UseBASE64Intrinsics` to the default `keycloakx.configMapEnv.JAVA_OPTS_APPEND` (no Keycloak or upstream chart update)

### 7.3.0-add-dashboard
 - Add Grafana dashboard, enabled via `.Values.grafanaDashboard.enabled` (disabled by default)
 - Update used upstream chart to 7.2.0 (appVersion 26.6.2)

### 7.3.0
 - Update underlying chart to 7.3.0 (appVersion 26.7.2)

### 7.1.11
 - Add optional Postgres + PostgresUser CRs (`postgresOperator.databases`) for movetokube/postgres-operator integration.
 - Add `postgresOperator.annotations` (global) plus per-database and per-user `annotations` overrides on the Postgres / PostgresUser CRs. Enables pinning CRs to a specific operator instance via `postgres-operator/instance: <name>`.
 - Update underlying chart to 7.1.11 (appVersion 26.5.6)

### 7.1.8
 - Initial release
