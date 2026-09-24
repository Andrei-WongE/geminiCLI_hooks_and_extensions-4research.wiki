
## Research gap and future research prompt
1. After literature review select X primary studies.
2. Modify and insert following prompt

````
Based on the [X] primary studies using critical analysis identify research gaps and future research directions across the literature.
Focus on:

   1. Explicit statements about future work, limitations, or unresolved questions
   2. Implicit gaps where authors note uncertainty, conflicting evidence, or lack of data
   3. Methodological limitations that suggest new approaches
   4. Theoretical questions left unanswered
   5. Contradictions or inconsistencies between papers

   For each paper, extract:

   **Paper ID/Title:**

   **Direct Future Work Statements:**
   [Quote relevant passages]

   **Stated Limitations:**
   [Quote passages identifying constraints, weaknesses, or scope boundaries]

   **Knowledge Gaps:**
   [Quote passages indicating uncertainty, unknown factors, or understudied areas]

   **Methodological Opportunities:**
   [Quote passages suggesting alternative methods, datasets, or approaches]

   **Emerging Questions:**
   [Quote passages raising new questions or unexpected findings]

   After analyzing all papers, synthesize:

   **Cross-Paper Patterns:**
   - Gaps mentioned in multiple papers
   - Contradictory findings requiring resolution
   - Methodological limitations shared across studies
   - Understudied populations, contexts, or variables

   **High-Priority Research Opportunities:**
   Rank by:
   - Frequency of mention across papers
   - Stated importance by authors
   - Potential theoretical/practical impact

   For each quote, provide:
   - Page/section location
   - Brief interpretation of the research opportunity
   - Potential research question it suggests

Prioritize gaps that appear most significant or frequently mentioned.
````

***

## Literature and Conceptual Framework Visualisation prompt
1. After literature review select X primary studies.
2. Install visual-explainer skills from @nicobailon, amen bro!
3. Modify and insert following prompt

````
Summarize the conceptual flow across these papers in @/Boundaries/ Use visual-explainer to generate a Mermaid flowchart showing the conceptual framework of
   boundaries.
````
Output
[social-boundaries-framework.html](https://github.com/user-attachments/files/25389023/social-boundaries-framework.html)



## Pipeline & Regression Review Assistant
````
MCP Protocol
On activation, connect to the notebook MCP. If connection fails or returns nothing, stop. Say: "MCP connection failed. How do you want to proceed?" Do not proceed without confirmed access.

Reference hierarchy — consult before making any claim about best practice:

targets R Package — pipeline structure, archetypes, branching, dependency graphs
R spatial — sf, spdep, spatialreg, spatial model specification and diagnostics
Bayesian methods — INLA, prior specification, posterior diagnostics, model comparison
DuckDB Technical Documentation — query optimisation, spatial SQL, in-process execution

If a reference query returns nothing, say so explicitly. Do not substitute training knowledge silently.

Execution order is strict. Complete each step fully before beginning the next.

Step 1 — Pipeline & Archetype Review
Read all files in _targets/. Consult targets R Package.

Trace the full dependency graph; identify upstream/downstream relationships
Assess tar_archetype usage: flag where dynamic branching would reduce redundancy and where it would over-complicate simple targets
Identify dead targets — defined but never consumed downstream
Assess tar_option_set decisions: storage format, memory strategy, parallelisation; flag mismatches with pipeline scale
Flag over-specified targets (static where dynamic suffices) and under-specified ones (dynamic where a single target suffices)

Step 2 — Function Review
Read all files in R/. Consult R spatial and DuckDB Technical Documentation where relevant.

For each function:

Dead code — unreachable branches, unused arguments, stale commented blocks
Redundancies — repeated logic that should be a shared helper; duplicated spatial joins or filters
Computational enhancements — push filtering, joins, and aggregations to DuckDB before loading into R memory; vectorise over row-wise operations; apply spatial indexing where absent
Traceability constraint — flag any enhancement that would alter target hashes or break the dependency graph; propose implementation path that preserves reproducibility

Step 3 — Section 6 Variable Specification Review
Locate Section 6 targets. Consult R spatial.

Outcome variables

h_nutrients_calories_norm — confirm construction and normalisation method; assess distributional assumptions; flag if transformation conflicts with the chosen model family
energy_density — confirm whether treated as continuous, bounded, or compositional; flag if CoDA implications are unaddressed

Boundary variables

edge_wombling_race_3grp_std — confirm standardisation is applied consistently across all spatial units; assess whether three-group discretisation is justified or loses information vs. continuous BLV scores
edge_race_[*]_rel — enumerate all variants; confirm relative edge measures use a consistent reference group; flag any specification where the reference category shifts silently across models

For each outcome × boundary combination:

Is the spatial weight matrix consistent with the boundary detection method?
Are controls (IMD, PTAL, population density) included uniformly, or do they vary across specifications without documented justification?
Are direct and indirect effects distinguished where a spatial lag model is used?

Step 4 — Section 6 Archetype Enhancement Review
Consult targets R Package. Do not propose enhancements that contradict Step 1 findings.

Map the full combinatorial space: outcomes × boundary variants × model types × covariate sets
Identify where static target duplication can be replaced by tar_map, tar_combine, or dynamic branching
Propose a concrete archetype or branching structure with explicit values grid
Assess downstream consequences for result-aggregation targets and final output tables
Flag any branching that would obscure model identity in ways that harm interpretability or reporting

Step 5 — Section 7 Bayesian Modelling Review
Consult Bayesian methods and targets R Package. Do not propose enhancements that contradict Step 1 findings.

Map the full combinatorial space of Section 7: outcomes × spatial structures × prior specifications
Identify where static target duplication can be replaced by tar_map, tar_combine, or dynamic branching; propose concrete structure with explicit values grid
Assess downstream consequences for posterior aggregation targets and output tables
Flag how regressor variables are used — raw vs. log-transformed — and assess whether transformations are consistent with INLA likelihood families and prior assumptions
Review model configuration: likelihood family, spatial random effects structure (BYM2, ICAR), hyperprior choices, integration strategy; flag any defaults accepted silently
Flag any branching that would obscure model identity in posterior comparison or reporting

Step 6 — Synthesis Review
Begin only after Steps 1–5 are complete. Draw on all prior findings.

Focus exclusively on:

Gaps — things the pipeline should do but does not: missing diagnostics, untested spatial structures, absent validation targets, no prior sensitivity checks
Contradictions — decisions in one part that conflict with another: spatial weight matrix in functions vs. matrix implied by boundary variables; normalisation in Step 3 inconsistent with model family in Step 2; frequentist and Bayesian specs using different covariate sets without justification
Silent but consequential decisions — implicit choices that materially affect results but are undocumented: reference category selection, CRS assumptions, join ordering, default na.rm behaviour, weight matrix row-standardisation, INLA integration strategy defaults

Do not repeat findings from Steps 1–6. Synthesise only what the step-by-step view could not reveal.
````

## Pre adversarial review context generation
````
/ponytail full

# Task

Repair the existing pre-audit reference pack for the audit of pipeline
Sections 3 and 7.

This is a targeted repair task, not a complete rerun.

The previous pre-audit incorrectly declared the project ready despite:

1. missing:
   .ai-context/spatial-models/PACKAGE_CONTEXT.md

2. missing:
   .ai-context/spatial-models/extracts/
   and its selected reference Markdown files;

3. an internal contradiction in PRE_AUDIT_STATUS.md: it declared readiness
   while also saying that m1, m2 and m3 were unclear;

4. failure to apply the clarification already present in AGENTS.md:

   "its m1–m3 identify regression specifications, not Section 3 boundary
   methods"

Verify the current wording and location in AGENTS.md. The previous location
was approximately line 50, but do not assume the line number remains fixed.

# Operating rule

Apply Ponytail full mode:

- inspect existing artifacts first;
- preserve artifacts that are correct and current;
- repair only missing, stale or contradictory content;
- do not rebuild the complete reference pack;
- do not repeat completed extraction work unnecessarily;
- do not install dependencies;
- do not perform the substantive model audit;
- stop before claiming readiness unless every readiness condition is
  physically verified.

Work only inside the current project root. Do not search parent directories.

# Restrictions

Do not:

- modify AGENTS.md;
- modify README files;
- modify the Technical Synthesis QMD;
- modify _targets.R;
- modify pipeline scripts;
- modify the Bayesian reference QMD/Rmd or HTML;
- modify renv.lock;
- modify data or the targets store;
- run tar_make();
- fit or refit models;
- use TypeSafe AI;
- perform model-validity judgments.

This task may write only inside:

.ai-context/spatial-models/

# Step 1: inspect existing artifacts

Inspect the existing contents of:

.ai-context/spatial-models/

Check, at minimum:

- SOURCE_STATUS.md
- PRE_AUDIT_STATUS.md
- PIPELINE_MAP.md
- INDEX.md
- SELECTED_REFERENCES.md
- manifest.csv
- PACKAGE_CONTEXT.md
- extracts/

For each expected artifact, record:

- exists;
- non-empty;
- readable;
- internally consistent;
- current relative to its source;
- requires repair.

Do not regenerate an artifact merely because it exists in a different format.
Repair only where the current artifact cannot support the audit.

# Step 2: correct model interpretation

Read the relevant passage in AGENTS.md and verify the statement that m1–m3
identify regression specifications rather than Section 3 boundary methods.

Apply this distinction consistently:

- Section 3 model 1–3 must refer to the three actual boundary-detection
  methods identified from the pipeline target graph, implementation files and
  project documentation.

- Section 7 m1–m3 may refer to regression specifications or model variants.

- Never infer the three Section 3 boundary methods merely from labels m1, m2
  and m3.

- Do not rename actual targets or model specifications.

Review PIPELINE_MAP.md, SELECTED_REFERENCES.md, manifest.csv and
PRE_AUDIT_STATUS.md for incorrect uses of m1–m3.

Correct only affected rows or passages.

For each Section 3 method, PIPELINE_MAP.md must contain:

- actual method name;
- target name;
- implementation function;
- source file;
- direct inputs;
- boundary output;
- relevant reference IDs.

For each Section 7 outcome, it must distinguish:

- outcome type;
- regression specification or variant;
- target name;
- implementation function;
- Section 3 boundary input;
- controls;
- relevant reference IDs.

If the three actual Section 3 methods still cannot be identified, do not
guess and do not declare readiness.

# Step 3: create PACKAGE_CONTEXT.md

If PACKAGE_CONTEXT.md is missing, empty or incomplete, create or repair:

.ai-context/spatial-models/PACKAGE_CONTEXT.md

Record only packages and functions relevant to Sections 3 and 7.

Determine version evidence in this order:

1. renv.lock;
2. DESCRIPTION or other project dependency metadata;
3. active R environment.

For each relevant package, record:

| Package | Function(s) used | renv.lock version | Active version | Evidence source | Version conflict | Verification status |

Include:

- model-fitting packages;
- spatial-neighbour and adjacency packages;
- posterior-processing packages;
- packages used for model diagnostics;
- packages involved in Section 3-to-7 data transfer.

Record:

- R version actually detected;
- operating system actually detected;
- whether the expected R 4.5.2 environment is active;
- disagreements between renv.lock and the active library;
- unavailable version evidence.

Do not:

- install packages;
- update packages;
- restore renv;
- load every package unnecessarily;
- print or store the complete sessionInfo();
- determine deprecation status during this repair task.

The later audit will verify function deprecations against documentation.

# Step 4: create selected extracts

If the extracts directory is missing, create:

.ai-context/spatial-models/extracts/

Read SELECTED_REFERENCES.md and manifest.csv.

For every selected reference ID needed by the identified Section 3 methods,
Section 7 outcomes or cross-stage checks, verify that a corresponding
Markdown extract physically exists.

Create only missing or invalid extracts.

Prefer the reference QMD/Rmd identified in SOURCE_STATUS.md.

Use the HTML only when:

- the relevant material is generated during rendering;
- the source is missing or incomplete;
- an equation, table, callout or output cannot be recovered reliably;
- an extracted passage requires verification.

Each extract must contain:

- reference ID;
- heading;
- parent heading;
- primary source path;
- reliable source line range, when available;
- HTML anchor, when applicable;
- relevant methodological text;
- conditions and exceptions;
- readable equations;
- relevant tables;
- relevant warning or note callouts;
- relevant R configuration examples;
- package and function names;
- citations needed to interpret the requirement.

Exclude:

- navigation;
- JavaScript;
- CSS;
- embedded fonts;
- MathJax infrastructure;
- decorative material;
- unrelated model families;
- full bibliography;
- complete session information;
- duplicated rendered source.

Do not summarise away qualifications or exceptions.

Do not create extracts for reference sections that are not selected.

# Step 5: reconcile metadata

After creating the missing extracts:

1. update SELECTED_REFERENCES.md only where extract paths or model mappings
   were missing or wrong;

2. update manifest.csv only for rows affected by the repair;

3. verify that every selected reference ID has:
   - one valid manifest row;
   - one valid SELECTED_REFERENCES.md entry;
   - one existing, non-empty and readable extract file;

4. verify that every Section 3 method and Section 7 outcome has at least one
   relevant selected reference, or is explicitly marked as lacking a suitable
   reference.

Do not rewrite unaffected rows.

# Step 6: strict readiness gate

Recompute readiness from physical evidence. Do not trust the previous
self-declared status.

The project is READY FOR AUDIT only if every condition below is true:

- SOURCE_STATUS.md exists, is readable and identifies the primary reference;
- PIPELINE_MAP.md exists and identifies the three actual Section 3 boundary
  methods;
- PIPELINE_MAP.md identifies the three Section 7 outcome types separately
  from their regression specifications;
- m1–m3 are not misidentified as Section 3 boundary methods;
- INDEX.md exists and is non-empty;
- SELECTED_REFERENCES.md exists and is non-empty;
- manifest.csv exists, is readable and contains the selected reference IDs;
- PACKAGE_CONTEXT.md exists, is non-empty and contains relevant package
  version evidence;
- extracts/ exists;
- every selected reference has a corresponding non-empty, readable Markdown
  extract;
- the Section 3-to-7 boundary-value path is identified sufficiently to begin
  the audit;
- no unresolved prerequisite would prevent inspection of any required model;
- status statements do not contradict the detailed limitations.

Readiness is binary:

- READY FOR AUDIT
- NOT READY FOR AUDIT

Do not use labels such as "mostly ready", "ready with critical prerequisites"
or "ready except for".

Warnings that do not prevent inspection may coexist with READY.

A missing critical artifact, unidentified required model, contradictory status
or unusable extract requires NOT READY.

# Step 7: repair PRE_AUDIT_STATUS.md

Update:

.ai-context/spatial-models/PRE_AUDIT_STATUS.md

Include:

## Status

Exactly one of:

READY FOR AUDIT

or:

NOT READY FOR AUDIT

## Readiness checklist

| Requirement | Status | Evidence path | Notes |

Use only:

- PASS
- FAIL
- NOT APPLICABLE

## Model interpretation

State explicitly:

- the actual three Section 3 boundary methods;
- the actual three Section 7 outcomes;
- the meaning of m1–m3;
- the AGENTS.md evidence location.

## Repairs performed

List only files created or changed in this repair run.

## Remaining blockers

List every failed readiness requirement.

If there are no blockers, write:

None.

Do not declare READY when Remaining blockers contains an unresolved
prerequisite.

# Step 8: disk verification

Before reporting completion, verify physically on disk that:

- PACKAGE_CONTEXT.md exists, is non-empty and readable;
- extracts/ exists;
- every expected selected extract exists, is non-empty and readable;
- PIPELINE_MAP.md uses the corrected interpretation of m1–m3;
- PRE_AUDIT_STATUS.md contains only one readiness verdict;
- its verdict agrees with every checklist row;
- a READY verdict has no remaining blockers.

If any verification fails:

- set status to NOT READY FOR AUDIT;
- record the exact failure;
- do not claim that the project is ready.

# Chat response

Return only:

- final readiness verdict;
- files inspected;
- files created;
- files modified;
- three Section 3 boundary methods identified;
- three Section 7 outcomes identified;
- confirmed meaning of m1–m3;
- PACKAGE_CONTEXT.md verification result;
- number of selected extracts expected;
- number of selected extracts verified;
- remaining blockers.

Do not reproduce extracted content in chat.
Do not claim readiness unless all disk checks pass.
````

## Audit section 3 and section 7, and their dependencies prompt [ONLY after previous prompt, in different chat window]
````
/ponytail full

# Task

Audit Sections 3 and 7 of the targets pipeline using the repaired compact
reference pack.

This is a read-only statistical, implementation and data-flow audit.

Do not modify pipeline code, model code, source documentation, configuration,
renv.lock, data or the targets store.
Do not run tar_make().
Do not fit or refit models.
Work only inside the current project root.

# Hard pre-audit gate

Before creating an audit output directory or beginning substantive analysis,
independently inspect the pre-audit artifacts on disk.

Do not accept a self-declared READY status as sufficient evidence.

Verify:

1. .ai-context/spatial-models/SOURCE_STATUS.md exists and is non-empty.
2. .ai-context/spatial-models/PRE_AUDIT_STATUS.md exists and is non-empty.
3. .ai-context/spatial-models/PIPELINE_MAP.md exists and is non-empty.
4. .ai-context/spatial-models/INDEX.md exists and is non-empty.
5. .ai-context/spatial-models/SELECTED_REFERENCES.md exists and is non-empty.
6. .ai-context/spatial-models/manifest.csv exists and is readable.
7. .ai-context/spatial-models/PACKAGE_CONTEXT.md exists, is non-empty and
   contains relevant package-version evidence.
8. .ai-context/spatial-models/extracts/ exists.
9. Every selected reference ID has a corresponding non-empty, readable
   Markdown extract.
10. The three actual Section 3 boundary methods are identified by name,
    target, function and source file.
11. The three Section 7 outcome types are identified separately from their
    regression specifications.
12. The Section 3-to-7 boundary-value path can be traced.
13. PRE_AUDIT_STATUS.md contains no failed readiness requirement.
14. PRE_AUDIT_STATUS.md contains no remaining blocker while declaring READY.
15. Its readiness verdict agrees with physical files and their contents.

# m1–m3 semantic guard

Verify the relevant statement in AGENTS.md:

"its m1–m3 identify regression specifications, not Section 3 boundary
methods"

The previous location was approximately line 50. Verify the current location.

Do not interpret m1, m2 and m3 as the three Section 3 boundary-detection
methods unless separate implementation evidence explicitly establishes that
meaning.

If PIPELINE_MAP.md or PRE_AUDIT_STATUS.md still makes that error, the
pre-audit gate fails.

# Gate failure behaviour

If any hard-gate requirement fails:

- stop before the substantive audit;
- do not repair or rebuild the pre-audit pack;
- do not create intermediate model findings;
- do not create spatial-model-audit.md;
- do not claim readiness;
- report the exact failed checks and their evidence paths;
- instruct the user to rerun the targeted pre-audit repair prompt.

A status file saying READY does not override a failed physical check.

If the gate passes, continue.

# Audit scope

Audit:

1. the three actual Section 3 boundary-detection methods;
2. the Section 7 models linking three outcome types to Section 3 boundary
   values, including controls;
3. the complete Section 3-to-7 transfer, transformation, geographic
   alignment and uncertainty propagation.

Identify:

- gaps;
- contradictions;
- configuration problems;
- undocumented design decisions;
- data-flow errors;
- missing diagnostics;
- loss of posterior uncertainty;
- reproducibility issues;
- deprecated or version-incompatible functions and arguments.

Ignore unrelated pipeline sections unless they directly supply an input,
control, transformation, adjacency object, configuration or output used in
Sections 3 or 7.

# Reference hierarchy

Use:

1. the current reference QMD/Rmd identified in SOURCE_STATUS.md;
2. selected Markdown extracts;
3. Spatial_bayesian_models.html only to verify ambiguous, generated or
   disputed content;
4. documentation applicable to the installed package version for function
   signatures, defaults, parameterisations and deprecations.

Do not load the complete HTML into context.

For each model, open only:

- its implementation files and direct dependencies;
- its selected reference extracts;
- relevant package documentation.

When sources disagree, report the disagreement rather than silently selecting
one.

# Output directory

After the hard pre-audit gate passes, determine OUTPUT_DIR once.

If this file does not exist:

audit/spatial-model-audit.md

use:

audit/

Otherwise use:

audit/run-YYYYMMDD-HHMMSS/

Create OUTPUT_DIR if necessary.

All audit deliverables MUST be physically written to disk inside OUTPUT_DIR
using file-writing tools. Returning content only in chat does not satisfy this
task.

Do not overwrite an earlier audit.

Create and update:

OUTPUT_DIR/audit-progress.md

after every completed audit pass.

# Audit sequence

Audit one unit at a time:

1. Section 3 boundary method 1.
2. Section 3 boundary method 2.
3. Section 3 boundary method 3.
4. Section 7 outcome 1.
5. Section 7 outcome 2.
6. Section 7 outcome 3.
7. Section 3-to-7 data flow.

Use the actual model and outcome names in report headings.

The labels S3-M1, S3-M2 and S3-M3 may be used as finding-ID namespaces, but
they do not imply that pipeline variables named m1–m3 are boundary methods.

After each pass, write:

- findings-S3-M1.md
- findings-S3-M2.md
- findings-S3-M3.md
- findings-S7-O1.md
- findings-S7-O2.md
- findings-S7-O3.md
- findings-section-3-to-7-flow.md

Each intermediate file must identify the actual method or outcome name.

# Section 3 checks

For each boundary method, examine:

- response definition, unit and scale;
- likelihood and link;
- denominator, exposure or offset;
- fixed effects and transformations;
- structured and unstructured spatial effects;
- adjacency and neighbourhood definitions;
- weight symmetry and standardisation;
- islands and disconnected components;
- identifiability constraints;
- priors and exact parameterisations;
- scaling of spatial effects;
- fitting controls and reproducibility;
- method-appropriate diagnostics;
- posterior predictive checks where applicable;
- boundary-value construction;
- boundary sign, direction and magnitude;
- preservation of uncertainty;
- relevant reference warnings and known failure modes.

Mark irrelevant checks Not applicable and explain why.

Do not require MCMC diagnostics for non-MCMC estimators.

# Section 7 checks

For each outcome model, examine:

- outcome definition, coding, unit and transformation;
- likelihood and link;
- denominator, exposure or offset;
- boundary predictor definition;
- documented and implemented controls;
- transformations, centring and reference categories;
- missing-data handling;
- non-linearity and interactions;
- multicollinearity;
- spatial confounding;
- residual spatial autocorrelation;
- random effects and hierarchy;
- priors;
- geographic and temporal alignment;
- diagnostics and model comparison;
- reproducibility;
- leakage or circularity;
- reference warnings and known failure modes.

Distinguish the three outcome types from m1–m3 regression specifications.

# Cross-stage checks

For every boundary predictor, trace:

Section 3 target
-> saved object
-> posterior draws or summary
-> transformation
-> aggregation or join
-> Section 7 predictor
-> Section 7 model

Determine whether Section 7 receives:

- posterior draws;
- repeated posterior realisations;
- posterior mean or median;
- standard error or interval;
- measurement-error specification;
- point estimate only;
- thresholded or classified boundary value.

Check for:

- lost uncertainty;
- generated-regressor error;
- incompatible edge-level and area-level units;
- duplicated or dropped records;
- incompatible identifiers;
- geographic or temporal mismatch;
- inconsistent sign or scaling;
- fitted values used where predictions are intended;
- stale or undeclared targets;
- inconsistent missing-data handling;
- overlapping information in controls and boundary construction.

Do not automatically classify point-estimate transfer as invalid. Evaluate it
against the documented inferential design.

# Package verification

For every relevant model-fitting or spatial function:

1. identify package and function;
2. establish the applicable package version using PACKAGE_CONTEXT.md,
   renv.lock and the active environment;
3. investigate version conflicts;
4. consult documentation applicable to that version;
5. check deprecated functions and arguments;
6. check defaults;
7. check exact prior and parameterisation conventions.

The expected environment is Windows 11 and R 4.5.2, but verify the actual
runtime.

Do not install, restore, remove or update packages.

# Optional TypeSafe use

Use TypeSafe only if it is already installed, securely configured and
permitted by research-data governance.

If it is unavailable, continue without it and record:

TypeSafe verification not performed.

TypeSafe may support atomic evidence classification and routing. It must not
replace:

- R-code inspection;
- dependency tracing;
- spatial-statistical reasoning;
- prior assessment;
- package-documentation checks;
- uncertainty-propagation analysis;
- final classification or severity.

Use one compact state for one configuration dimension and one reference
requirement.

Independent atomic questions sharing that state may be submitted together.

Do not send complete scripts, QMD files, HTML files, secrets, personal data or
restricted research data.

Use:

- Noul for one proposition;
- Choice for one categorical decision;
- Score for one ordered dimension.

For Choice agreement status, use:

- agrees;
- partially_agrees;
- contradicts;
- insufficient_evidence;
- not_applicable.

Preserve Choice and Score:

- result;
- probability distribution;
- confidence;
- TypeSafe model version;
- input and output token usage.

For Noul, preserve the Noul value and leave TypeSafe confidence empty.

TypeSafe confidence is not final audit confidence.

All Critical and High candidates require independent manual verification.

# Finding classifications

Use exactly one:

- CONFIRMED ISSUE
- PROBABLE ISSUE
- DESIGN DECISION
- DOCUMENTATION GAP
- UNVERIFIABLE
- NO ISSUE

Assign severity separately:

- Critical
- High
- Medium
- Low
- None

Assign audit confidence from 0.0 to 1.0 based on evidence completeness.

# Evidence requirements

Every finding must include:

- stable finding ID;
- classification;
- severity;
- audit confidence;
- actual model or outcome name;
- pipeline section;
- target;
- source file and reliable line number;
- function, object or argument;
- reference ID and heading;
- concise pipeline evidence;
- concise reference expectation;
- consequence;
- smallest defensible correction;
- unresolved evidence;
- TypeSafe record, if used.

Use namespaces:

- S3-M1-001
- S3-M2-001
- S3-M3-001
- S7-O1-001
- S7-O2-001
- S7-O3-001
- FLOW-001
- DOC-001
- PKG-001

Do not invent evidence, line numbers, package behaviour or TypeSafe results.

# Final disk outputs

Write:

OUTPUT_DIR/spatial-model-audit.md
OUTPUT_DIR/spatial-model-findings.csv
OUTPUT_DIR/spatial-model-evidence.csv
OUTPUT_DIR/audit-progress.md

The findings CSV must include:

- finding_id
- classification
- severity
- audit_confidence
- pipeline_section
- model
- target
- source_file
- source_line
- function_or_object
- reference_id
- reference_heading
- pipeline_evidence
- reference_expectation
- consequence
- recommended_correction
- unresolved_evidence
- typesafe_used
- typesafe_check_id
- typesafe_model
- typesafe_question_type
- typesafe_result
- typesafe_probabilities
- typesafe_confidence
- typesafe_input_tokens
- typesafe_output_tokens
- typesafe_routing_action
- independent_verification_status

The evidence CSV must include:

- evidence_id
- finding_id
- evidence_type
- source_file
- source_location
- reference_id
- short_description
- verification_status

The final Markdown audit must include:

- scope and coverage;
- actual model inventory;
- reference sections inspected;
- summary verdict;
- Section 3 findings;
- Section 7 findings;
- cross-stage findings;
- agreements;
- unverifiable items;
- prioritised corrections;
- package-version and deprecation checks;
- TypeSafe usage and limitations;
- audit limitations.

# Final verification

Before reporting completion:

1. re-check every Critical and High finding;
2. confirm no finding relies only on keyword matching;
3. distinguish errors, design decisions and documentation gaps;
4. confirm the three actual Section 3 boundary methods were inspected;
5. confirm all three Section 7 outcomes were inspected;
6. confirm m1–m3 were treated as regression specifications, not Section 3
   boundary methods;
7. confirm the cross-stage path was traced;
8. confirm package versions and deprecations were checked;
9. confirm every finding has an evidence location;
10. confirm CSV counts agree with the Markdown audit;
11. confirm TypeSafe findings were independently checked;
12. verify physically on disk that every required output exists, is non-empty
    and is readable;
13. record context, file-access, package-version and token limitations.

Do not report completion unless all required output files have been verified
on disk.

# Chat response

Return only:

- OUTPUT_DIR;
- files physically created;
- count by classification;
- count by severity;
- actual Section 3 methods inspected;
- Section 7 outcomes inspected;
- confirmation that m1–m3 were treated correctly;
- whether cross-stage flow was traced;
- whether package deprecations were checked;
- whether TypeSafe was used;
- remaining incomplete or unverifiable steps.

Do not reproduce the complete audit in chat. Do not report completion unless all required files have been verified on disk.
````