# BIM QA Playbook (Custom)

Use this checklist when generating BIM automation scripts or Dynamo/pyRevit routines.

## 1) Model Hygiene

- Worksharing and central model status confirmed.
- Levels, grids, and coordinates validated.
- Required shared parameters present and correctly typed.

## 2) Script Safety

- Dry-run mode before write operations.
- Transaction boundaries explicit.
- Rollback strategy documented for failures.

## 3) Data Integrity

- Parameter map includes source, target, and expected type.
- Null and type-cast behavior defined.
- Unit conversion rules explicit (internal units vs display units).

## 4) Audit Outputs

- Count of elements processed.
- Count of successful updates.
- Structured list of failed updates with reason.
- Timestamped summary for traceability.

## 5) Handover

- Include usage notes for non-developers.
- Include limitations and known edge cases.
- Include re-run and recovery instructions.

