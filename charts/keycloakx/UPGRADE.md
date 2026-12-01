# Upgrade description

Descriptions on actions needed, when upgrading within our chart defaults to the mentioned verions

## 8.0.0

 - No changes needed
 - Hint: this major version only makes the version break visible; the chart version is no longer tied to the upstream keycloakx chart version. Templates and values are unchanged

## 7.3.1

 - Restart the Keycloak pods after `helm upgrade` (`kubectl rollout restart statefulset/<name>`). The flag is set via the `-env` ConfigMap, which does not trigger a restart on its own.
 - If you override `keycloakx.configMapEnv.JAVA_OPTS_APPEND`, add `-XX:-UseBASE64Intrinsics` to your own value. Your override replaces the chart default.
 - Verify per pod: `kubectl exec <pod> -- sh -c "tr '\0' ' ' < /proc/1/cmdline" | grep -o -- '-XX:-UseBASE64Intrinsics'`

## 7.3.0-add-dashboard

- No changes needed

## to 7.3.0

 - Deprecation warnings about `WebAuthn policy option 'requireResidentKey'` and `identity-brokering-api:v1, twitter-broker:v1` (coming from 7.1.8, can be ignored in our standard setups)
