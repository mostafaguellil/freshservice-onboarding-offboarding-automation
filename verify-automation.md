# Verify automation and monitor operations

## Acceptance test matrix

| Test | Expected outcome |
| --- | --- |
| Approved onboarding, Microsoft 365 | Identity and approved access verified in correct tenant |
| Approved onboarding, Google Workspace | User, OU and approved groups verified in correct customer |
| Duplicate or rehire | No duplicate identity; verified reconciliation or manual review |
| Unknown client or mismatched tenant | No external mutation; exception recorded |
| Missing approval or future effective date | No premature mutation |
| Cancelled request | Execution stops; partial changes routed for review |
| Repeated event / retry | No duplicate creation or uncontrolled repeated mutation |
| API throttling or timeout | Bounded retries for safe operations and escalation when unresolved |
| Approved offboarding | Correct account blocked/suspended; applicable sessions revoked |
| Retention hold present | No premature license removal or data deletion |
| Privileged / service identity | Manual escalation |
| Partial failure | Ticket stays open until required tasks are verified |

All rows are proposed test cases, not recorded production results.

## Operational record

Track ticket ID, client correlation key, workflow version, action name, immutable target ID (restricted internal logs), timestamp, outcome and remediation owner. Redact personal information, credentials, tokens and sensitive API responses from public documentation.

## Monitoring

- Review failures and pending remediation regularly.
- Measure successful runs, exceptions, completion time and overdue requests from actual Freshservice records.
- Reconcile workflow results against the Microsoft or Google administrative audit records and verify state.
- Alert on client-mapping mismatches and unexpected destructive actions.

## Release checklist

- [ ] Verify mappings, connection scopes and approvals per client.
- [ ] Test both platforms using authorized test identities.
- [ ] Confirm safe timing, cancellation, duplicate and retry behavior.
- [ ] Confirm retention, mailbox/data handover and license rules.
- [ ] Confirm no cross-client mutation or unauthorized access.
- [ ] Validate non-sensitive ticket reporting and failure escalation.
- [ ] Obtain approval and enable a controlled pilot.

Do not claim production success or time savings until supported by actual measurements.
