# Upgrade description

Descriptions on actions needed, when upgrading within our chart defaults to the mentioned verions

> [!CAUTION]
> Always consult [the Keycloakx 'Upgrading' section](https://github.com/codecentric/helm-charts/blob/keycloakx-7.4.1/charts/keycloakx/README.md#upgrading) for details these guides here possibly don't cover.

## 7.4.3
- If you override `keycloakx.image.tag`, set it to `26.8.4`
- If you override `keycloakx.startupProbe`, consider pointing it to `/health/started` (new upstream default)
- If you set `keycloakx.metrics.enabled: false`: a readiness probe (`/health/ready`) is now always rendered. Make sure the health endpoint is reachable (`keycloakx.health.enabled`)

## 7.4.2
- If you override `keycloakx.image.tag`, set it to `26.8.3`
- Keycloak now enforces the SAML `OneTimeUse` condition for brokered logins (replayed assertions are rejected). No action needed unless an external SAML IdP intentionally reuses assertions

## 7.4.1
- No changes needed

## 7.4.0

### Before
  1. TF Keycloak provider `>= 5.11.0` (needed for 26.8.2 + `allow_admin_role_mapping`)
  2. Check overrides:
     - `keycloakx.database.port`: int or `null`, strings fail schema
     - `keycloakx.securityContext` / `podSecurityContext`: new defaults (`allowPrivilegeEscalation: false`, `seccompProfile: RuntimeDefault`)
     - `keycloakx.image.tag`, if overridden → `26.8.2`
  3. Backup DB

### Upgrade
  4. Scale StatefulSet to 0 (turn off Auto-Sync and Self-Heal accordingly before scaling)
  5. Upgrade to `7.4.0`, restore replicas

### After
  6. IdP mappers granting admin roles/groups now blocked (default: Azure SSO → `SYSTEM-ADMINISTRATOR`)
     → set `allow_admin_role_mapping = true` in TF, apply. Not in UI, provider resets to `false`
  7. Own clients/service accounts calling Admin REST API need `kc-admin-api` scope (else `401`) → assign in TF (`additional_default_scopes`). TF via `admin-cli` already has it

## 7.3.1

 - Restart the Keycloak pods after `helm upgrade` (`kubectl rollout restart statefulset/<name>`). The flag is set via the `-env` ConfigMap, which does not trigger a restart on its own.
 - If you override `keycloakx.configMapEnv.JAVA_OPTS_APPEND`, add `-XX:-UseBASE64Intrinsics` to your own value. Your override replaces the chart default.
 - Verify per pod: `kubectl exec <pod> -- sh -c "tr '\0' ' ' < /proc/1/cmdline" | grep -o -- '-XX:-UseBASE64Intrinsics'`

## 7.3.0-add-dashboard

- No changes needed

## to 7.3.0

- Deprecation warnings about `WebAuthn policy option 'requireResidentKey'` and `identity-brokering-api:v1, twitter-broker:v1` (coming from 7.1.8, can be ignored in our standard setups)
