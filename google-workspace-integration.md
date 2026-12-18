# Google Workspace integration

## Integration design

Use an authorized Freshservice orchestration connection or a client-specific integration service that calls the Google Workspace Admin SDK Directory API. Apply only required OAuth scopes and delegated admin privileges. If using domain-wide delegation, have the client's administrator authorize the exact scopes and use a suitably privileged delegated account. Do not reuse credentials across client customers.

## Provisioning operations

Paths below are relative to `https://admin.googleapis.com/admin/directory/v1`.

| Purpose | Directory API operation |
| --- | --- |
| Lookup and verify user | `GET /users/{userKey}` |
| Create user | `POST /users` |
| Configure profile / organizational unit | `PATCH /users/{userKey}` |
| Add approved Google Group membership | `POST /groups/{groupKey}/members` |
| Workspace license | Client's automatic licensing policy or applicable licensing administration |

Validate the approved domain, unique employee mapping, organizational unit and group access profile. Ensure initial credentials are delivered securely. Apply the client's authentication policies before enablement.

## Deprovisioning operations

| Purpose | Operation |
| --- | --- |
| Suspend identity | `PATCH /users/{userKey}` with approved `suspended: true` |
| Sign out sessions | `POST /users/{userKey}/signOut` |
| Remove group membership | `DELETE /groups/{groupKey}/members/{memberKey}` for approved direct memberships |
| Application access / tokens | Review and revoke through supported Admin SDK or console options |
| Business data handover | Approved Google Workspace data-transfer and retention process |
| License adjustment / archive | Review client subscriptions and applicable retention requirements |

For mutation requests, use the verified unique user ID rather than relying solely on an email address. Confirm the authenticated customer and domain. Suspension and session sign-out are separate operations; verify both and review remaining application access. Data transfer, Vault holds and archival licensing depend on the organization's edition and policies.

## Verify

Read back the account ID and suspended state, confirm relevant group membership, and check approved data-transfer and retention tasks separately. Never remove retention protections or delete data as a generic automated cleanup operation.

## Vendor references

- [Google Admin SDK Directory API reference](https://developers.google.com/workspace/admin/directory/reference/rest)
- [Google user session sign-out method](https://developers.google.com/workspace/admin/directory/reference/rest/v1/users/signOut)

These operation mappings are examples. Validate the exact scopes and available Freshservice actions in a test environment.
