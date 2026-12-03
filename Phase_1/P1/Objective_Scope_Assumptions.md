# 1. Objective, scope and assumptions

## 1.1 Objective

The objective of this project is to design a secure and scalable infrastucture for processing vibration readings submitted by maintenance teams at the end of their shifts. 

The system must be capable of validating incoming batches, classify individual readings according to a predefined vibration threshold and generate a report identifying abnormal readings. Reports must remain accessible to authorised users, and the system must maintain an audit trail covering submissions, processing attempts, retries, report publication and acknowledgements.

The infrastructure must support concurrent submissions from independent maintenance teams and recover from processing interruptions without producing duplicate final reports or losing previously accepted data.

## 1.2 Report users and deadline

The system serves four main operational roles:

- **Night operator:** submits vibration readings on behalf of their maintenance team, monitors batch status, retries failed processing and checks the final report before handover.
- **Processing worker:** automatically validates batches, applies the classification rule and publishes complete reports.
- **Morning reviewer:** examines completed reports, identifies readings requiring attention and acknowledges the results.
- **Auditor:** investigates historical activity and verifies the sequence of events associated with a batch or report.

For this design, the night shift is assumed to operate between 22:00 and 06:00. Valid batches submitted by the end of the shift must have a completed report available by 07:00, allowing an additional hour for processing and recovery before the morning review.

Batches that cannot be processed successfully must have an identifiable failure status and diagnostic information available to the operator. They must not be presented as successfully completed reports.

## 1.3 Scope

The proposed infrastructure covers:

- Batch submission and input validation.
- Concurrent and asynchronous batch processing.
- Classification of vibration readings.
- Report generation, storage and retrieval.
- Recovery and retry mechanisms.
- User authentication and role-based authorisation.
- Team-level data access restrictions.
- Report acknowledgement.
- Audit event generation and retrieval.
- Monitoring and infrastructure scalability.


The system produces information to support maintenance decisions but does not execute those decisions automatically.

## 1.4 Valid batch definition

A batch is identified by the combination of `team_id` and `batch_id`. This composite identifier ensures that different maintenance teams can use the same batch identifier without creating conflicts.

A valid batch must satisfy the following conditions:

- The `team_id` identifies a registered maintenance team.
- The submitting user is authorised to submit batches for that team.
- The `batch_id` is present and non-empty.
- The batch contains a non-empty array of readings.
- Each reading contains a non-empty `reading_id`.
- Each `reading_id` is unique within its batch.
- Each reading contains a finite, non-negative numeric `vibration_mm_s` value.
- All readings satisfy the validation requirements before the batch is processed successfully.

If any reading fails validation, the entire batch is rejected, and diagnostic information is recorded. No successful report is published for a malformed batch.

Submitting the same batch again with identical data must not generate an additional final report. A submission using an existing team and batch identifier with different readings must be rejected as a conflicting submission.

## 1.5 Complete result definition

The processing worker applies classification rule v1:

| Condition | Classification |
|---|---|
| vibration_mm_s < 8.0 | Normal |
| vibration_mm_s ≥ 8.0 | Alert |

A complete report must include:

- Team identifier.
- Batch identifier.
- Classification rule version.
- Runnable processing artifact version.
- Total number of readings processed.
- Number of normal readings.
- Number of alert readings.
- Identifiers of all readings classified as alerts.

The number of normal and alert readings must equal the total number of readings in the validated batch.

A report is considered complete only when the entire batch has been validated and processed and the final result has been successfully persisted in durable storage.


## 1.6 Data retention

For this design, original accepted batches, completed reports, acknowledgements and audit events are retained for 12 months.

This retention period supports historical maintenance reviews, investigation of disputed results and verification of previous processing activity.

Original accepted batch data and published reports must be protected against unauthorised modification. Audit events must be generated exclusively by the system and must not contain credentials, authentication tokens or raw vibration readings.

After the retention period expires, records may be removed.


## 1.7 Local and AWS environments

The infrastructure is designed to support a local development and testing environment and a proposed AWS production environment.

The local environment would contain the following components:

- An API responsible for receiving submissions and handling report requests.
- A queue for pending processing tasks.
- A processing worker responsible for validation and classification.
- Persistent storage for batches, reports, acknowledgements and audit events.
- An authentication and authorisation mechanism.
- Logging and monitoring components.

Docker containers would provide a reproducible environment for developing and testing these components.

The AWS environment would use suitable managed services to provide equivalent functionality with greater operational scalability and availability.

The following behaviours would be compared between the local and AWS environments:

- Correct classification of identical input batches.
- Isolation of data belonging to different maintenance teams.
- Persistence of data after worker replacement.
- Recovery from interrupted processing.
- Prevention of duplicate reports during retries.
- Enforcement of authentication and authorisation requirements.
- Availability and consistency of audit records.


## 1.8 Operational responsibilities

| Role | Responsibility |
|---|---|
| Night operator | Submit batches, monitor processing, initiate authorised retries and check reports. |
| Processing worker | Validate input, classify readings and publish complete reports automatically. |
| Morning reviewer | Review reports and acknowledge results within their authorised scope. |
| Auditor | Examine historical reports, acknowledgements and audit events without modifying them. |
| Infrastructure administrator | Deploy, configure, monitor and maintain the infrastructure, manage backups and respond to technical failures. |
| Identity administrator | Manage user accounts, role assignments and team memberships. |

Infrastructure administration and identity administration are operational responsibilities rather than additional business roles in the batch-processing workflow. They do not automatically grant permission to acknowledge reports or modify historical evidence.

