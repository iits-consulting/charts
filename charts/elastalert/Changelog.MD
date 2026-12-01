# Changelog

## Chart Versions

### 1.0.0

- Major version bump without functional changes. No changes to templates or values; the rendered manifests are identical to the previous version.
- Reason: break the link between this chart's version and the versions of its upstream/dependent charts, so the version break is clearly visible. From now on, this chart's version moves independently.
- No migrations necessary, see [UPGRADE.md](UPGRADE.md).

### 0.5.1

- Remove stray null `slack` key from the `kafkaTopicCreatedNotification` rule

### 0.3.0

- Update to AppVersion 2.20.0
- No Migrations necessary.
