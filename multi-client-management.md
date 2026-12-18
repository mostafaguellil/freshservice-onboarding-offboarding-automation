# Multi-client management

The design separates client identity systems while maintaining a consistent operational process in the service desk. Client A and Client B are fictional examples, not actual customer identifiers.

## Configuration model

Use a maintained, access-controlled mapping that associates each trusted Freshservice workspace or company ID with an explicit client policy and permitted tenant connections.

| Attribute | Client A (example) | Client B (example) |
| --- | --- | --- |
| Platform | Microsoft 365 | Google Workspace |
| Domain | client-a.example | client-b.example |
| Connection alias | m365-client-a | workspace-client-b |
| Policy | Staff license/group profile | Staff OU/group profile |
| Approval | Client A HR / IT | Client B HR / IT |
| Retention | Client-specific approved policy | Client-specific approved policy |

See the [example mapping](examples/client-mapping.example.json). All identifiers are placeholders. Keep real mappings and secrets in an authorized configuration/secret store.

## Isolation controls

- Validate the requester's client and ticket workspace/company against the trusted mapping.
- Resolve the tenant/customer, approved domain and integration connection from that mapping, never a free-text destination.
- Verify tenant identity and immutable user ID before each mutation.
- Deny unknown client IDs, mismatches, missing approvals and unauthorized platform requests by default.
- Use distinct app connections, scoped credentials, and client-specific logs and roles.
- Test cross-client negative cases; an event for Client A must not invoke Client B's connector.
- Do not use shared global admin credentials. Restrict elevated or destructive operations to separate review.

## Policy ownership

Each client owns their role/access profiles, approved domains, licensing rules, retention requirements and approval contacts. During a workflow change, review the client mapping, approval logic and identity impact, test with dummy accounts, then enable in a controlled rollout.
