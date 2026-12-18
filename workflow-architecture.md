# Workflow architecture

## Scope

Freshservice is the service desk and orchestration layer. Microsoft 365 and Google Workspace are the identity and collaboration platforms. The design supports clients using either platform or both, with an explicit approved target list for each employee.

```mermaid
flowchart LR
    subgraph Intake["Service desk"]
        HR["HR request"] --> T["Service catalog ticket"]
        T --> A["Approval"]
    end
    A --> P["Policy and tenant resolver"]
    subgraph ClientA["Client A (example)"]
        M["Microsoft 365 tenant"]
    end
    subgraph ClientB["Client B (example)"]
        G["Google Workspace customer"]
    end
    P --> M
    P --> G
    M --> W["Verification and audit record"]
    G --> W
    W --> T
```

## Control flow

| Stage | Responsibility |
| --- | --- |
| Request intake | Capture required employee and policy attributes |
| Approval | Confirm manager/HR authorization and effective date |
| Routing | Resolve the client from trusted workspace/company mapping |
| Orchestration | Execute permitted actions using the matching tenant connection |
| Validation | Read back account state, groups and applicable licenses |
| Completion | Document non-sensitive outcomes and close only when checks pass |

## Workflow states

`Requested → Awaiting approval → Scheduled → In progress → Verification → Completed`

Exception states: `Rejected`, `Cancelled`, `Needs information`, `Manual remediation`.

A delayed or retried event must revalidate approval, cancellation status and effective date. Protect a ticket against concurrent processing. Use a unique execution key and record each successful step so retries cannot duplicate identities or trigger an incorrect offboarding.

## Integration model

Use Freshservice orchestration App Actions where the installed connector supports the operation. For unsupported operations, route an authorized task to an approved integration service or IT technician. The integration performs tenant and identity validation before making API calls. Do not send secrets or temporary passwords in ticket fields.

See [Freshservice configuration](configure-freshservice.md) and [client isolation](multi-client-management.md).
