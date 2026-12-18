# Configure Freshservice

## 1. Create service request templates

Create employee onboarding and offboarding catalog items or equivalent Freshservice Journeys for the enabled subscription. Keep separate approval conditions and required fields.

| Field | Onboarding | Offboarding |
| --- | --- | --- |
| Client / company | Required | Required |
| Employee reference | Required | Required |
| Name and manager | Required | Required |
| Start / departure date and timezone | Required | Required |
| Department / role | Required | As needed |
| Approved target platform(s) | Required | Required |
| Existing immutable identity ID | If rehire | Required or verified by IT |
| Access profile | Required | Inventory existing access |
| Data handover / retention | Not applicable | Required |
| Asset collection | As needed | Required where applicable |

Use service catalog validation and restrict requester access by client. The client-to-tenant connection is resolved from trusted configuration rather than editable requester data.

## 2. Configure approval and routing

- Onboarding: require manager or HR approval and additional approval for elevated access.
- Offboarding: require authorized HR/manager approval and effective departure time; document any emergency escalation.
- Assign the request to the relevant client support team.
- Recheck approval and the effective date before performing an external action.

## 3. Create workflows

In Freshservice, open Workflow Automator under the administration automation settings. For multi-workspace deployments, confirm whether the global or workspace-level workflow applies. Label the workflows clearly, for example:

- `Employee Onboarding – Client A`
- `Employee Offboarding – Client A`
- `Employee Onboarding – Client B`
- `Employee Offboarding – Client B`

Build each workflow using Event, Condition and Action nodes. Use scheduled workflows where timing is required, with the client's agreed timezone. Filter by catalog item, approved status, client mapping and required attributes.

## 4. Configure integration connections

Choose an appropriate orchestration connection/app action if available for the subscription, or use an approved integration service for operations not supported by the installed app. Scope each connection to its intended tenant and purpose. Store credentials outside the ticket and repository.

For each action, handle success, retryable failures and manual exceptions. Add private notes with ticket correlation IDs, action names, sanitized status and verified results. Close the ticket only after the required verification and handover checks are recorded.

## 5. Pilot

Test in a dedicated test workspace and tenant with dummy users. Confirm the applicable plan, orchestration connector actions, quotas, timing behavior and permissions before enabling the workflow for production.

## Vendor references

- [Freshservice Workflow Automator](https://support.freshservice.com/support/solutions/articles/50000011845-manage-workflows-for-service-desk)
- [Freshservice orchestration workflows](https://support.freshservice.com/support/solutions/articles/50000003284)
- [Scheduled workflows](https://support.freshservice.com/support/solutions/articles/50000004790)
- [Freshservice Journeys](https://support.freshservice.com/support/solutions/articles/50000011371-understand-what-journeys-is-and-how-different-departments-se-it)
