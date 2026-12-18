# Employee onboarding workflow

## Process

```mermaid
flowchart TD
    A["Approved onboarding request"] --> B["Validate client, role and start date"]
    B --> C{"Matching existing user?"}
    C -->|No| D["Create identity"]
    C -->|Yes| E["Verify rehire or reconcile identity"]
    D --> F["Assign approved access and licenses"]
    E --> F
    F --> G["Enforce authentication and prepare services"]
    G --> H{"Read-back checks pass?"}
    H -->|Yes| I["Notify stakeholders and complete ticket"]
    H -->|No| J["Record exception and assign remediation"]
```

## Execution steps

1. Validate client, manager approval, identity references, start date, approved access profile and required platform(s).
2. Resolve the matching tenant and verified email domain. Check for duplicate or existing identities; route uncertain matches to IT.
3. Create the identity if absent. For a rehire, reconcile the existing immutable identity only after approval.
4. Assign licenses, organizational unit or approved groups based on the client's role mapping. Use direct or policy-based licensing as appropriate.
5. Apply approved mailbox, collaboration and application access. Create separate tickets for equipment preparation and any unavailable integration actions.
6. Apply the client's authentication policy and deliver initial sign-in credentials through an approved secure method, not Freshservice notes or ordinary email.
7. Enable access when authorized at the agreed effective time. Verify identity, licenses, group membership and required authentication controls.
8. Update Freshservice and notify the responsible manager or HR team using non-sensitive status details.

## Exception handling

| Exception | Response |
| --- | --- |
| Duplicate username or ambiguous rehire | Pause; verify employee ID and ownership |
| Insufficient licenses | Notify IT/procurement; do not mark complete |
| Missing access profile | Request manager approval; no default elevated permissions |
| API failure or throttling | Retry only safe, idempotent steps; escalate persistent errors |
| Partly provisioned identity | Keep access appropriately restricted until remediation |
| Cancellation | Stop future actions and route any reversal for review |

## Completion criteria

The account exists in the correct client tenant with approved access, the required security controls are applied, and verification details are recorded. Any unfinished asset or manual access task remains visible in Freshservice.

Platform guides: [Microsoft 365](microsoft-365-integration.md) and [Google Workspace](google-workspace-integration.md).
