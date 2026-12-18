# Employee offboarding workflow

## Process

```mermaid
flowchart TD
    A["Approved offboarding request"] --> B["Validate tenant, identity and departure time"]
    B --> C["Block sign-in or suspend account"]
    C --> D["Revoke sessions and approved access"]
    D --> E["Preserve and hand over business data"]
    E --> F{"Retention and license review complete?"}
    F -->|Yes| G["Remove eligible licenses / archive as approved"]
    F -->|No| H["Keep retention protections and escalate"]
    G --> I["Verify access revocation and assets"]
    I --> J["Complete ticket after checks"]
```

## Execution steps

1. Require documented authorization, departure time and timezone, verified employee ID, client mapping and data handover decisions. Revalidate cancellation and identity before execution.
2. At the approved effective time, disable Microsoft Entra sign-in or suspend the Google Workspace user. For hybrid identities, use the authoritative directory process.
3. Revoke applicable sessions and manage application access. Review privileged roles, groups, delegated access, VPN and third-party SaaS services according to approved policy. Do not assume one API call removes all access immediately.
4. Preserve data subject to organizational retention requirements, holds and approved handover. Convert or delegate a mailbox only when authorized; handle files and ownership using the relevant platform procedures.
5. Remove eligible licenses or adjust archival subscriptions only after confirming data preservation and license/hold requirements. Do not automatically delete the user or release a license needed for retention.
6. Assign asset recovery, mobile/device management and non-integrated application tasks to the responsible teams. Device wiping requires separate approval and scope validation.
7. Verify blocked/suspended status, access removals, retention and approved handover. Escalate unresolved actions and retain the audit trail.

## Controlled account deletion

Permanent deletion is excluded from the automated default. Schedule a separate review after the client-specific retention period and require authorization, verified preservation and hold checks. A failure during retention must never re-enable access or silently delete data.

## Important exception cases

- Shared, service, break-glass and privileged accounts require explicit manual review.
- Guest identities or external accounts may have sessions managed by another tenant.
- If an identity is ambiguous, stop and alert IT rather than modifying another employee.
- If the departure is cancelled, do not automatically restore access after any revocation; require an approved restoration process.

Platform guides: [Microsoft 365](microsoft-365-integration.md) and [Google Workspace](google-workspace-integration.md).
