# Workflow Resource Pack (Custom)

This file captures reusable standards for your computational design workflow.
Keep this file short, practical, and frequently updated.

## 1) Project Intake Checklist

- Project type, scale, and phase.
- Required tools and versions (Rhino, Grasshopper, Revit, Dynamo, Python).
- Required exchange formats (IFC, 3DM, DWG, GLB, CSV).
- Performance targets (structural, daylight, energy, fabrication limits).
- Delivery constraints (milestones, QA, client format).

## 2) Decision Defaults

- Geometry tolerance:
  - Concept phase: 5-10 mm.
  - DD/CD phase: 1-2 mm.
- Coordinate system:
  - Define origin and north at kickoff.
  - Lock a single shared project base point.
- Naming conventions:
  - Prefix by discipline (`AR_`, `ST_`, `ENV_`, `FAB_`).
  - Use stable IDs for all exchange-critical objects.

## 3) Prompting Framework

When asking for design or automation support, include:

1. Objective.
2. Inputs available.
3. Constraints and standards.
4. Required output format.
5. Validation criteria.

## 4) Output Standard

For every deliverable generated with skills, request:

- Assumptions and caveats.
- Step-by-step method.
- Tool-specific implementation notes.
- Validation checks and failure modes.
- Next action list.

