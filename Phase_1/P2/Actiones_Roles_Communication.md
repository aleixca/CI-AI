# 2. Actions, roles and communication

## 2.1 Role–action matrix

| Action | Night operator | Processing worker | Morning reviewer | Auditor |
|---|---|---|---|---|
| Submit batch | Allowed | Denied | Denied | Denied |
| Check batch status | Allowed | Allowed | Allowed | Allowed |
| Retry failed batch | Allowed | Denied | Denied | Denied |
| Validate batch | Denied | Allowed | Denied | Denied |
| Classify readings | Denied | Allowed | Denied | Denied |
| Publish report | Denied | Allowed | Denied | Denied |
| Read report | Allowed | Denied | Allowed | Allowed |
| Acknowledge report | Denied | Denied | Allowed | Denied |
| Read acknowledgement | Allowed | Denied | Allowed | Allowed |
| Read audit history | Denied | Denied | Denied | Allowed |
| Write audit events directly | Denied | Denied | Denied | Denied |

### Permission scope

| Role | Scope |
|---|---|
| Night operator | Batches and reports belonging to their assigned team. |
| Processing worker | Batches assigned to it for processing, regardless of team. |
| Morning reviewer | Batches and reports belonging to their assigned teams. |
| Auditor | Read-only access to historical records across all teams. |

**Justification of denial:** The night operator cannot acknowledge reports because he is the one that published them, and the morning reviewer is in charge of independently verifying the results. This separation is to make sure that the operators can not approve their own submissions.

## 2.2 Communication interfaces

External operations use a REST API over HTTPS. Batch submission and retry operations are asynchronous, allowing operators to continue working without waiting for processing to finish.

I will use, `{batch}` to represent the resource path `/teams/{team_id}/batches/{batch_id}`.

| Action | Caller | Input | Receiving endpoint | Protocol | Response or completion signal | Waits |
|---|---|---|---|---|---|---|
| Submit batch | Operator | Team ID, batch ID, readings | POST /teams/{team_id}/batches | HTTPS | 202 Accepted | No |
| Check status | Authorised role | Team ID, batch ID | GET {batch} | HTTPS | Current status | Yes |
| Retry batch | Operator | Team ID, batch ID | POST {batch}/retry | HTTPS | 202 Accepted | No |
| Validate batch | Worker | Original batch | Validation function | Internal function call | Valid or rejected | Yes |
| Classify readings | Worker | Validated readings | Classification function | Internal function call | Classification results | Yes |
| Publish report | Worker | Complete report | Database | Database protocol | Successful commit | Yes |
| Read report | Operator, reviewer, auditor | Team ID, batch ID | GET {batch}/report | HTTPS | Published report | Yes |
| Acknowledge report | Reviewer | Team ID, batch ID | PUT {batch}/acknowledgement | HTTPS | Acknowledgement confirmed | Yes |
| Read acknowledgement | Operator, reviewer, auditor | Team ID, batch ID | GET {batch}/acknowledgement | HTTPS | Acknowledgement record | Yes |
| Read audit history | Auditor | Team ID, batch ID | GET {batch}/audit | HTTPS | Event history | Yes |
| Write audit event | System | Event metadata | Audit storage | Database protocol | Successful commit | Yes |

For asynchronous operations, the caller waits only for durable acceptance, not for processing to finish. Repeated acknowledgement requests must leave only one acknowledgement.

## 2.3 Audit trail

Audit events are generated exclusively by the system and stored in an append-only audit log. Users cannot directly create, modify or delete events.

Each event contains:

| Field | Description |
|---|---|
| event_id | Unique event identifier |
| timestamp | Date and time in UTC |
| team_id | Team associated with the action |
| actor_id | User or service performing the action |
| action | Operation performed or attempted |
| batch_id | Batch identifier |
| report_id | Report identifier, when applicable |
| outcome | Success, failure or denial |

The following table illustrates the audit history of a batch:

| Time (UTC) | Team | Actor | Action | Batch | Outcome |
|---|---|---|---|---|---|
| 02:15 | team-1 | operator-01 | Submit | shift-01 | Success |
| 02:16 | team-1 | worker-01 | Process | shift-01 | Failure |
| 02:20 | team-1 | operator-01 | Retry | shift-01 | Success |
| 02:21 | team-1 | worker-02 | Publish | shift-01 | Success |
| 05:30 | team-1 | operator-01 | Acknowledge | shift-01 | Denied |
| 05:45 | team-1 | reviewer-01 | Acknowledge | shift-01 | Success |

Audit events are retained for 12 months, following the retention policy established in Section 1.

