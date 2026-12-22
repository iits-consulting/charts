# Changelog

## Chart Versions

### 1.9.0
- Bump `lipanski/docker-static-website` image and AppVersion 2.1.0 → 2.6.0 (BusyBox 1.35.0 → 1.37.0)
- Image is configurable via `deployment.image.repository`, `deployment.image.tag` and `deployment.image.pullPolicy`;
- The image's server binary is now `/busybox-httpd` instead of `/busybox`
- 📖 See [UPGRADE.md](./UPGRADE.md#190) for the upgrade procedure
