# Changelog

All notable changes to this chart will be documented in this file.

## [10.0.0] - 2026-11-10

> Breaking change, requires the Kyverno chart 4.0.0 or newer (CEL policies). The chart version is bumped to a new major while `appVersion` stays `9.5.6`.

### Added
- `policyException.namespace`: namespace of the PolicyException, defaults to the release namespace. Kyverno must read exceptions from it (`kyverno.features.policyExceptions.namespace`)
- `policyException.labels` and `policyException.annotations`: labels and annotations of the PolicyExceptions; annotations are merged with the defaults from `values.yaml`

### Changed
- **Breaking:** the PolicyException is now a `policies.kyverno.io/v1` PolicyException (CEL). `kyverno.io/v2` exceptions do not apply to CEL policies. It is created in the release namespace unless `policyException.namespace` is set

## [9.5.9] - 2026-12-01

### Changed
- Extended the default ILM policies: `external-secrets*`, `otc-exporter*`, `postgres-init*`, `trivy*` and `vulnerability-checks*` are added to the `medium` policy (90 days retention)

> **Note:** for an upgrade guide, refer to [UPGRADE.md](UPGRADE.md)

[9.5.9]: https://github.com/iits-consulting/charts/compare/elastic-operator-9.5.8...elastic-operator-9.5.9

## [9.5.8] - 2026-11-20

### Added
- New value `backup.s3ChecksumCompatibility` (default `true`) to turn the S3 checksum flags below off, e.g. for AWS S3

### Fixed
- Fix backups to S3-compatible storage (e.g. T Cloud Public OBS) by adding `-Daws.requestChecksumCalculation=when_required -Daws.responseChecksumValidation=when_required` to the default `ES_JAVA_OPTS` of the Elasticsearch nodes, including the voting-only node. Only applied when `backup.enabled` is `true` and `backup.repoType` is `s3`

> **Note:** for an upgrade guide, refer to [UPGRADE.md](UPGRADE.md)

[9.5.8]: https://github.com/iits-consulting/charts/compare/elastic-operator-9.5.7...elastic-operator-9.5.8

## [9.5.7] - 2026-11-19

### Security
- Mitigate CVE-2026-114938 (Java4Shell) by prepending `-XX:-UseBASE64Intrinsics` to the default `ES_JAVA_OPTS` of the Elasticsearch nodes, including the voting-only node (no Elastic stack or ECK operator update, `appVersion` stays `9.5.6`)

> **Note:** for an upgrade guide, refer to [UPGRADE.md](UPGRADE.md)

[9.5.7]: https://github.com/iits-consulting/charts/compare/elastic-operator-9.5.6...elastic-operator-9.5.7

## [9.5.6] - 2026-11-03

### Changed
- Updated the Elastic stack (`appVersion`) to `9.5.6`.
- Updated the ECK operator (`eck-operator`) to `3.5.0`.

### Fixed
- Changes to `ilm`, `indexPatternInit` or `backup` values now make the ArgoCD application OutOfSync and trigger auto-sync: their ConfigMaps are regular tracked resources instead of hooks (hooks are excluded from the ArgoCD diff)
- The index-pattern-init and backup-init jobs no longer fail silently: their curl calls now fail on HTTP errors (`--fail-with-body`) and the index-pattern-init script aborts on the first error (`set -eu`), failing the ArgoCD sync — same hardening the ilm-init job received in `9.4.8-fix-ilm`

> **Note:** for an upgrade guide, refer to [UPGRADE.md](UPGRADE.md)

[9.5.6]: https://github.com/iits-consulting/charts/compare/elastic-operator-9.4.8-fix-ilm...elastic-operator-9.5.6

## [9.4.8-fix-ilm] - 2026-10-29

### Fixed
- The ilm-init job now deletes its index templates before recreating them
- The ilm-init job fails loudly: Elasticsearch errors now fail the job

### Added
- Render-time validation rejecting the same index pattern under multiple `ilm.policies`.

> **Note:** for an upgrade guide, refer to [UPGRADE.md](UPGRADE.md)

[9.4.8-fix-ilm]: https://github.com/iits-consulting/charts/compare/elastic-operator-9.4.8...elastic-operator-9.4.8-fix-ilm

## [9.4.8] - 2026-10-15

### Added
- `elasticsearch.votingOnly` to add one dedicated voting-only master node as a tiebreaker, forming a valid HA cluster with the default `nodeCount` of 2. Disabled by default.

### Changed
- Updated the Elastic stack (`appVersion`) to `9.4.8`.

> **Note:** for an upgrade guide, refer to [UPGRADE.md](UPGRADE.md)

[9.4.8]: https://github.com/iits-consulting/charts/compare/elastic-operator-9.4.0...elastic-operator-9.4.8

## [9.4.0] - 2026-08-19

### Added
- ESO mode via the IITS `common` chart: setting `common.externalSecret.enabled=true` replaces the bash `generate-passwords` Job and the static basic-auth Secrets with a single ExternalSecrets `Password` generator plus a per-user push/pull round-trip against a configurable secret store (Vault). Disabled by default, so existing installs are unaffected.
- Dependency on the IITS `common` chart `0.4.0`.
- `common.externalSecret.secretStore` to point all ESO resources at a `ClusterSecretStore`/`SecretStore` (defaults to `kind: ClusterSecretStore`, `name: vault`).
- Per-user Vault mapping through `auth.users.<user>.path` and optional `auth.users.<user>.property` (pack multiple users into one Vault secret).
- `generatePasswords.spec` to configure the password generation policy (`length`, `digits`, `symbols`, `noUpper`, `allowRepeat`); `length` also feeds the bash job default.
- `generatePasswords.refreshInterval` to control how often the per-user push/pull secrets reconcile in ESO mode.
- ESO support for backup secure settings via `backup.path`: secure settings are pulled from Vault instead of being inlined.
- `values.schema.json` for values validation, plus template-side `validation.yaml` guarding ESO configuration.
- Helm unit tests covering elasticsearch, elasticsearch-users, external-secrets, generate-passwords, backup secure-settings, and validation.
- `MIGRATION.md` section documenting how to migrate an existing install to ESO mode (pre-seeding Vault, preconditions, verification, and rollback).

### Changed
- The Filebeat/Kibana `checksum/users` annotation that triggers a rollout on user-credential changes now adapts to the mode. In non-ESO mode it keeps the previous behavior (hashes the rendered Kubernetes user Secret). In ESO mode there is no Helm-generated Secret, so it hashes the `auth.users` values instead.
- Moved OTC volume helpers into `_helpers.tpl`.

> **Note:** In ESO mode the `checksum/users` annotation is derived from chart values, not from the live secret content. Because passwords round-trip through Vault, changing a password directly in Vault will **not** roll Filebeat/Kibana. The pods keep using the previously injected value until they are restarted by another means (e.g. a chart value change or a manual rollout).

[9.4.0]: https://github.com/iits-consulting/charts/compare/elastic-operator-9.3.7...elastic-operator-9.4.0

### [9.3.7] - 2026-08-11

### Changed
- elastic stack (appVersion) to version 9.3.7
- Update serverTransport ingress CR to new version

[9.3.7]: https://github.com/iits-consulting/charts/compare/elastic-operator-9.3.5...elastic-operator-9.3.7

## [9.3.5] - 2026-06-23

### Changed
- Updated the ECK operator (`eck-operator`) to `3.4.0`.
- Updated the Elastic stack (`appVersion`) to `9.3.5`.

[9.3.5]: https://github.com/iits-consulting/charts/compare/elastic-operator-9.3.3...elastic-operator-9.3.5

## [9.3.3] - 2026-05-04

### Changed
- Updated the ECK operator (`eck-operator`) to `3.3.2`.
- Updated the Elastic stack (`appVersion`) to `9.3.3`.

[9.3.3]: https://github.com/iits-consulting/charts/compare/elastic-operator-9.0.5-bitnamilegacy...elastic-operator-9.3.3

## [9.0.5-bitnamilegacy] - 2025-10-13

### Changed
- Switched the Bitnami image used by the password-generation job to `docker.io/bitnamilegacy/kubectl` (temporary solution to keep the chart functional; migrate to another image in a later release).

[9.0.5-bitnamilegacy]: https://github.com/iits-consulting/charts/compare/elastic-operator-9.0.1...elastic-operator-9.0.5-bitnamilegacy

## [9.0.1] - 2025-05-28

### Changed
- [BREAKING] Updated the Elastic stack (`appVersion`) to `9.0.1`.

> **Important:** The upgrade to `9.x` requires a specific upgrade path (the latest upgrade path can be found [here](https://www.elastic.co/docs/deploy-manage/upgrade/prepare-to-upgrade#prepare-upgrade-from-8.x)). Before installing `9.0.0`, you must first update to `8.18.1`, otherwise the upgrade will fail. Use version `8.18.1-fb-migr-filestream` from our stack for an easy upgrade.

[9.0.1]: https://github.com/iits-consulting/charts/compare/elastic-operator-8.18.1-fb-migr-filestream...elastic-operator-9.0.1

## [8.18.1-fb-migr-filestream] - 2025-05-28

### Added
- Added the Filebeat `filestream` input and set the `take_over` tag as part of the migration from the deprecated `container` input.

### Changed
- The `container` input for Filebeat was deprecated in `7.16` and is fully disabled in `9.0.0` (see [elastic/beats#42295](https://github.com/elastic/beats/pull/42295)). Following the official [migration guide](https://www.elastic.co/docs/reference/beats/filebeat/migrate-to-filestream), the `take_over` tag lets Filebeat separate logs created by the `container` input from the `filestream` input, avoiding errors and duplicated data. In `9.0.0` the `take_over` tag will be removed to complete the migration.

> **Important:** In preparation for the upgrade to `9.0.0`, this update must be installed as part of the upgrade path. Otherwise Filebeat will not be functional after upgrading to `9.0.0`.

[8.18.1-fb-migr-filestream]: https://github.com/iits-consulting/charts/compare/elastic-operator-8.18.1-fb-tolerations...elastic-operator-8.18.1-fb-migr-filestream

## [8.18.1-fb-tolerations] - 2025-05-14

### Fixed
- Fixed a bug that caused tolerations rendering to fail for Filebeat.

[8.18.1-fb-tolerations]: https://github.com/iits-consulting/charts/compare/elastic-operator-8.18.1...elastic-operator-8.18.1-fb-tolerations

## [8.18.1] - 2025-05-07

### Changed
- Updated the Elastic stack (`appVersion`) to `8.18.1`.
- Updated the Elastic operator to `3.0.0` in preparation for the `appVersion` upgrade to `9.0.0`.

[8.18.1]: https://github.com/iits-consulting/charts/releases/tag/elastic-operator-8.18.1
