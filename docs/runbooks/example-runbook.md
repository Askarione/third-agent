# Runbook — Third-Party Platform Scope Upgrade

**Symptom**: After updating OAuth scopes on a third-party platform integration, the application fails to reinstall, or installation completes but the new scopes are not granted.

**Root cause**: Most third-party platforms support in-place reinstall through an existing distribution link or an admin-initiated re-grant flow. Uninstalling the app first triggers tenant-side side effects (orphaned records, lost configuration, broken webhooks) that are far more expensive to recover from than the original scope issue.

**Last triggered**: [YYYY-MM-DD or "never"]

**Confidence**: High

## Procedure

1. **Update scopes in the application configuration** — the manifest file or environment variable that defines the requested scope set. Commit and deploy.
2. **Update scopes in the platform's developer dashboard** — the OAuth configuration on the platform side must match the application's requested scopes.
3. **Deploy the new application version** to your hosting environment. Verify the deployed version is the one with updated scopes.
4. **For each tenant that has the application installed**: use the platform's existing custom distribution link (or equivalent) to reinstall the app in place. The flow should prompt the tenant to approve the new scopes.
5. **Verify on each tenant** that the new scopes are granted (check the platform's installed-apps view or query the platform's API for the granted scope list).

## Do NOT

- **Do not uninstall the app first.** Uninstalling triggers side effects that are not recoverable through reinstall. Tenant configuration, webhook subscriptions, and orphaned platform records can take days to clean up.
- **Do not assume the reinstall will preserve scopes automatically.** The tenant must approve the new scope set; it is not an automatic background grant.
- **Do not skip the deploy step before triggering reinstalls.** Reinstalling against an old application version that does not yet request the new scopes will succeed but grant only the old scopes.

## Verification

For each tenant: query the platform's API for the list of granted OAuth scopes. The list should include all scopes added in step 1. If the new scopes are missing, the tenant did not complete the reinstall flow — repeat step 4 for that tenant.

## Related

- Lesson: [link to lessons.md entry that drove this runbook's creation]
- Decision: [link to decisions.md entry that defines the scope strategy]
