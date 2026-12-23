# Changelog

## Chart Versions

### 7.4.3
 - Update underlying chart to 7.4.1 (appVersion 26.8.3)
 - Update Keycloak image tag to 26.8.4 (security and bugfix release), still pinned ahead of the upstream chart appVersion
 - Startup probe path changes from `/health` to `/health/started` (upstream chart default)

### 7.4.2
 - Update Keycloak image tag to 26.8.3 (security and bugfix release; upstream chart unchanged at 7.4.0)

### 7.4.1
- Add common-chart for ESO support

### 7.4.0
 - Update underlying chart to 7.4.0 with image tag overwrite (appVersion 26.8.2)
 - Explicitly set `allowPrivilegeEscalation` to `false` in `securityContext`
 - Explicitly set `seccompProfile` to `RuntimeDefault`
 - Changed default for `keycloakx.database.port`: changed from `""` to `null` due to stricter upstream chart schema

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
