# Microsoft 365 integration

## Integration design

Use an authorized Freshservice orchestration connection or a tenant-specific integration service using Microsoft Graph. Use Exchange Online administration for mailbox tasks where required. Do not assume all operations are exposed through Freshservice or Graph.

Before granting consent, identify the least-privilege permission for each operation in the current Microsoft documentation. Use narrowly scoped application identities and approved roles, prefer certificate or managed identity authentication where supported, and protect secrets outside the ticket system. Validate the token tenant and selected connection against the client policy.

## Provisioning operations

| Purpose | Graph v1.0 operation or administration path |
| --- | --- |
| Find and verify user | Read the user by verified ID; reconcile duplicates |
| Create cloud user | `POST /users` |
| Update profile / account state | `PATCH /users/{id}` |
| Assign direct license | `POST /users/{id}/assignLicense` |
| Add group membership | `POST /groups/{id}/members/$ref` where supported |
| Mailbox / delegation | Authorized Exchange Online administration |

Validate verified domains, usage location and license availability before assignment. Where licensing or membership is governed by groups, dynamic rules, or an on-premises directory, use the authoritative process instead of conflicting direct writes.

## Deprovisioning operations

| Purpose | Operation |
| --- | --- |
| Block sign-in | `PATCH /users/{id}` with approved `accountEnabled: false` |
| Revoke refresh tokens and sign-in sessions | `POST /users/{id}/revokeSignInSessions` |
| Remove direct group membership | `DELETE /groups/{id}/members/{user-id}/$ref` for approved static memberships |
| Remove eligible license | `POST /users/{id}/assignLicense` after retention validation |
| Mail and OneDrive data | Authorized preservation, handover, delegation or conversion procedure |

Do not omit the `/$ref` suffix from a membership deletion request. Do not treat dynamic or synchronized groups as ordinary static memberships. Revocation may take time and does not apply to a guest's home-tenant sessions.

## Verify

Read back the immutable user ID, account status, assigned licenses and relevant group memberships. Record separate Exchange/OneDrive checks and exceptions. Hold-sensitive or privileged accounts must be routed to an appropriately authorized administrator.

## Vendor references

- [Microsoft Graph create user](https://learn.microsoft.com/en-us/graph/api/user-post-users?view=graph-rest-1.0)
- [Microsoft Graph remove group member](https://learn.microsoft.com/graph/api/group-delete-members)
- [Microsoft Graph license assignment](https://learn.microsoft.com/en-us/graph/api/user-assignlicense)
- [Microsoft Graph session revocation](https://learn.microsoft.com/en-us/graph/api/user-revokesigninsessions?view=graph-rest-1.0)
- [Microsoft 365 former employee guidance](https://learn.microsoft.com/en-us/microsoft-365/admin/add-users/remove-former-employee)

These operation mappings are documentation examples, not executable scripts or a pre-authorized integration.
