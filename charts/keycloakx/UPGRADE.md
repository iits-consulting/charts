# Upgrade description

Descriptions on actions needed, when upgrading within our chart defaults to the mentioned verions

> [!CAUTION]
> Before you do a chart upgrade that changes the Keycloak app minor or major version, scale the StatefulSet to 0 before upgrading.
> See [the Keycloakx 'Upgrading' section](https://github.com/codecentric/helm-charts/blob/keycloakx-7.4.0/charts/keycloakx/README.md#upgrading) for details.

## 7.4.0

- `allowAdminRoleMapping` on IdP must be explicitly set to `true` so that their mappers can still assign groups that grant administrative roles
- Keycloak TF provider v5.11.0 or higher must be used to still be able to access realm-management client
- Backup the Keycloak database, otherwise a rollback to Keycloak 26.7 / chart < 7.4.0 is not possible
- The Admin REST API now requires the `kc-admin-api` client scope. Add it to all clients that need touse the Admin API

## 7.3.1

 - Restart the Keycloak pods after `helm upgrade` (`kubectl rollout restart statefulset/<name>`). The flag is set via the `-env` ConfigMap, which does not trigger a restart on its own.
 - If you override `keycloakx.configMapEnv.JAVA_OPTS_APPEND`, add `-XX:-UseBASE64Intrinsics` to your own value. Your override replaces the chart default.
 - Verify per pod: `kubectl exec <pod> -- sh -c "tr '\0' ' ' < /proc/1/cmdline" | grep -o -- '-XX:-UseBASE64Intrinsics'`

## 7.3.0-add-dashboard

- No changes needed

## to 7.3.0

- Deprecation warnings about `WebAuthn policy option 'requireResidentKey'` and `identity-brokering-api:v1, twitter-broker:v1` (coming from 7.1.8, can be ignored in our standard setups)
