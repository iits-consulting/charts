# Changelog

All notable changes to this chart will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this chart adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-12-01

### Changed
- Major version bump without functional changes. No changes to templates or values; the rendered manifests are identical to the previous version.
- Reason: break the link between this chart's version and the versions of its upstream/dependent charts, so the version break is clearly visible. From now on, this chart's version moves independently.

[1.0.0]: https://github.com/iits-consulting/charts/compare/elastalert-0.5.1...elastalert-1.0.0

## [0.5.1] - 2026-10-16

### Fixed
- Remove stray null `slack` key from the `kafkaTopicCreatedNotification` rule

[0.5.1]: https://github.com/iits-consulting/charts/compare/elastalert-0.5.0...elastalert-0.5.1

## [0.3.0] - 2024-10-14

### Changed
- Update to AppVersion 2.20.0

> **Note:** no migrations necessary

[0.3.0]: https://github.com/iits-consulting/charts/compare/elastalert-0.2.0...elastalert-0.3.0
