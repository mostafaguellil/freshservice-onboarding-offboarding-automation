# Freshservice Onboarding/Offboarding Automation

Multi-client IT onboarding and offboarding workflows using Freshservice, Microsoft 365 and Google Workspace for user identity lifecycle management, access provisioning and deprovisioning.

## Objective

Standardize employee arrivals and departures across separate client environments, minimize manual administration, enforce approval and retention policies, and maintain a traceable service desk record for every request.

## Architecture

```mermaid
flowchart TD
    HR["HR / Authorized requester"] --> FS["Freshservice service request"]
    FS --> A{"Approval and effective date"}
    A -->|Approved| R{"Validated client and platform"}
    A -->|Rejected or incomplete| Q["Manual review / reschedule"]
    R -->|Microsoft 365| M["Microsoft Entra ID / Microsoft 365"]
    R -->|Google Workspace| G["Google Admin / Directory API"]
    M --> V{"Verify results"}
    G --> V
    V -->|Complete| C["Update ticket and notify stakeholders"]
    V -->|Exception| E["IT remediation and controlled retry"]
```

*Reference workflow architecture. The platform and tenant are determined by a trusted client mapping, not by free-text ticket content.*

## Automation scope

| Onboarding | Offboarding |
| --- | --- |
| Create or reconcile user identity | Block sign-in or suspend account |
| Assign approved licenses and groups | Revoke sessions and remove approved access |
| Configure mailbox and service access | Preserve data, delegate access or transfer ownership |
| Enforce authentication requirements | Remove licenses only after retention review |
| Notify authorized stakeholders | Recover assets and validate revocation |

## Project contents

- [workflow-architecture.md](workflow-architecture.md): architecture, data flow and decision gates.
- [configure-freshservice.md](configure-freshservice.md): service catalog, workflow triggers, approval and orchestration configuration.
- [onboarding-workflow.md](onboarding-workflow.md): account provisioning, verification and exception handling.
- [offboarding-workflow.md](offboarding-workflow.md): access revocation, data preservation and controlled deprovisioning.
- [microsoft-365-integration.md](microsoft-365-integration.md): Microsoft Entra ID, Graph and Exchange Online integration reference.
- [google-workspace-integration.md](google-workspace-integration.md): Google Workspace and Admin SDK integration reference.
- [multi-client-management.md](multi-client-management.md): tenant isolation and client-specific policy mapping.
- [verify-automation.md](verify-automation.md): acceptance tests and operational monitoring.
- [examples/client-mapping.example.json](examples/client-mapping.example.json): non-functional, anonymized configuration example.

## Project status

Documentation of a multi-client identity lifecycle automation design based on the described Freshservice project. The workflows and API operations here are an illustrative reference configuration; no live tenant, workflow export, credentials, deployment screenshots or measured results are included. Validate each action and integration in a dedicated test tenant before activation.

## Security and operations

- Isolate client credentials, request data, approval chains and target identity directories.
- Use least-privilege app permissions and managed secret storage.
- Preserve business data before license removal or account deletion.
- Record action outcomes and immutable target IDs; never log passwords or tokens.
- Default to suspension or sign-in blocking, not irreversible deletion.

## Author

Mostafa GUELLIL
