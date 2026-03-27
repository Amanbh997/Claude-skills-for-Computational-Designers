# Computational Design Skills Benchmark Prompts

Use this set to benchmark the plugin in a consistent way before and after customization.
Run prompts in the same order and compare output quality, routing quality, and actionability.

## Scoring Rubric (0-5)

- 0: Off-topic or incorrect.
- 1: Mostly generic; weak technical grounding.
- 2: Partially useful; misses constraints or method detail.
- 3: Solid response with practical steps.
- 4: Strong, domain-aware, production-usable guidance.
- 5: Excellent, precise, workflow-ready output with caveats and alternatives.

## Prompt Set

### 1) Parametric Modeling
`Design a Grasshopper workflow for a climate-responsive facade on a south-facing office tower in Phoenix. Include parameter schema, data tree strategy, and feedback metrics.`

Expected primary skills:
- `cd-foundations`
- `parametric-modeling`
- `facade-computation`
- `environmental-simulation`

### 2) Generative + Optimization
`Set up a multi-objective optimization for a mixed-use floorplate: maximize daylight and leasable area, minimize structural weight. Use NSGA-II and explain objective normalization.`

Expected primary skills:
- `generative-design`
- `optimization-methods`
- `structural-computation`
- `environmental-simulation`

### 3) BIM Automation
`Give me a pyRevit automation recipe to batch-map shared parameters to all door families and produce a QA report of failures.`

Expected primary skills:
- `bim-scripting`
- `design-automation`
- `interoperability`

### 4) Interoperability
`I need a robust Rhino/Grasshopper to Revit exchange workflow that preserves GUID-level traceability and parameter fidelity.`

Expected primary skills:
- `interoperability`
- `bim-scripting`
- `scripting-reference`

### 5) Structural Computation
`Outline a form-finding and FEA workflow for a 35m timber gridshell, including early-stage sizing checks and stability concerns.`

Expected primary skills:
- `structural-computation`
- `cd-calculator`

### 6) Environmental Simulation
`Build a daylight and annual radiation study workflow for a university studio building, including target thresholds and reporting outputs.`

Expected primary skills:
- `environmental-simulation`
- `parametric-modeling`
- `cd-calculator`

### 7) Digital Fabrication
`Propose a CNC fabrication workflow for doubly-curved plywood formwork with nesting strategy, tolerance assumptions, and QA checkpoints.`

Expected primary skills:
- `digital-fabrication`
- `facade-computation`
- `design-automation`

### 8) Mesh + Geometry Robustness
`How should I preprocess a noisy triangulated facade mesh before structural simulation to avoid numerical instability?`

Expected primary skills:
- `mesh-processing`
- `computational-geometry`
- `structural-computation`

### 9) Data-Driven Design
`Use occupancy sensor and CO2 trend data to propose a parametric retrofit strategy for classroom ventilation and layout adjustment.`

Expected primary skills:
- `data-driven-design`
- `environmental-simulation`
- `design-automation`

### 10) Calculator Invocation Check
`Run a quick structural check for a 12m steel beam under 15 kN/m UDL and report pass/fail with assumptions.`

Expected primary skills:
- `cd-calculator`
- `structural-computation`

## Evaluation Table Template

| Prompt # | Skill routing quality (0-5) | Technical depth (0-5) | Actionability (0-5) | Accuracy confidence (0-5) | Notes |
|---|---:|---:|---:|---:|---|
| 1 |  |  |  |  |  |
| 2 |  |  |  |  |  |
| 3 |  |  |  |  |  |
| 4 |  |  |  |  |  |
| 5 |  |  |  |  |  |
| 6 |  |  |  |  |  |
| 7 |  |  |  |  |  |
| 8 |  |  |  |  |  |
| 9 |  |  |  |  |  |
| 10 |  |  |  |  |  |

