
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

Prepare a compact, traceable reference pack for a later audit of Sections 3
and 7 of the targets pipeline.

This is a PRE-AUDIT preprocessing task only.

Do not perform the substantive statistical audit.
Do not classify model configurations as correct or incorrect.
Do not modify the pipeline, model code, source documentation, renv.lock,
data, or targets store.
Do not run or refit models.
Do not run tar_make() or any other target-building command.

Work only inside the current project root. Do not search parent directories.

# Operating principles

Apply Ponytail full mode:

- inspect the existing project before creating anything;
- reuse existing source documents and project tools;
- prefer deterministic extraction over AI summarisation;
- prefer the QMD/Rmd source over rendered HTML;
- create only artifacts required for the later audit;
- do not install packages or create unnecessary abstractions;
- do not sacrifice traceability, validation or error handling.

This task may write only under:

.ai-context/spatial-models/

# TypeSafe policy

Do not use TypeSafe AI during this pre-audit task.

Reference discovery, heading extraction, file selection and pipeline mapping
should be performed deterministically from project structure and source files.
TypeSafe is reserved for optional atomic verification during the later audit.

# Step 1: identify project files

Locate, without searching above the project root:

- AGENTS.md;
- README.md, README.qmd, README.Rmd or README.m;
- "Spatial Social Boundaries PhD Pipeline: Technical Synthesis.qmd";
- _targets.R;
- scripts and functions directly used by Sections 3 and 7;
- Spatial_bayesian_models.qmd or the equivalent source QMD/Rmd;
- Spatial_bayesian_models.html;
- renv.lock, if present.

Do not assume a file exists merely because it was named in the prompt.

Record exact paths and missing files.

# Step 2: determine reference provenance

Determine whether a QMD or Rmd file is the source of
Spatial_bayesian_models.html.

Compare, where available:

- document title;
- author;
- render date;
- heading hierarchy;
- HTML metadata;
- source references embedded in the HTML;
- file modification times;
- distinctive section anchors.

Use this reference hierarchy:

1. Current QMD/Rmd source that generated the HTML.
2. Extracts produced from that source.
3. Spatial_bayesian_models.html only for:
   - content generated during rendering;
   - equations, tables, code output or callouts absent from source;
   - ambiguous extraction;
   - suspected source/render discrepancies.
4. Current installed-package documentation for function signatures, defaults,
   parameterisations and deprecations during the later audit.

Do not treat the HTML as the primary reference when its current source QMD/Rmd
is available.

If provenance cannot be established, record that limitation without guessing.

# Step 3: choose output directory

Use this stable output directory:

.ai-context/spatial-models/

If it does not exist, create it.

If generated pre-audit files already exist:

1. inspect whether they correspond to the current reference source and current
   pipeline;
2. if they are current and complete, reuse them;
3. if they are stale, move only the previously generated files to:

   .ai-context/spatial-models/archive/YYYYMMDD-HHMMSS/

4. regenerate the stable files in .ai-context/spatial-models/.

Do not move or overwrite original project documentation or pipeline files.

# Step 4: create source status

Create:

.ai-context/spatial-models/SOURCE_STATUS.md

Record:

- project root;
- exact reference QMD/Rmd path;
- exact rendered HTML path;
- reference source selected;
- evidence linking source and HTML;
- modification dates;
- whether source and HTML appear synchronized;
- discrepancies;
- missing context files;
- operating-system and R version;
- renv.lock availability;
- preprocessing limitations.

Keep this factual. Do not audit model validity.

# Step 5: map pipeline implementation

Read these files first:

1. AGENTS.md
2. the actual README file found
3. "Spatial Social Boundaries PhD Pipeline: Technical Synthesis.qmd"
4. _targets.R

Then inspect only the scripts, functions and configuration objects required to
identify the implementation of Sections 3 and 7.

Identify:

- the three Section 3 boundary-detection model types;
- their target names;
- their implementation scripts and functions;
- their direct inputs and outputs;
- the three Section 7 outcome types;
- their target names;
- their implementation scripts and functions;
- the Section 3 outputs used by Section 7;
- shared adjacency, weights, prior, control and configuration objects.

Create:

.ai-context/spatial-models/PIPELINE_MAP.md

Use this table:

| Pipeline section | Model/outcome | Target | Function | Source file | Direct inputs | Outputs | Reference search terms | Candidate reference IDs |

Also include a compact dependency path for each model.

Do not judge whether the implementation is correct.

# Step 6: create reference index

Extract the heading hierarchy from the selected source QMD/Rmd.

Use HTML headings and anchors only when:

- no source QMD/Rmd is available;
- an HTML-only generated section is relevant;
- an anchor must be mapped to source content.

Create:

.ai-context/spatial-models/INDEX.md

For each potentially relevant section, record:

- stable reference ID;
- section number;
- heading;
- parent heading;
- source file;
- source line range, when reliable;
- HTML anchor, when available;
- model family;
- software packages mentioned;
- topics covered;
- whether it contains equations;
- whether it contains configuration code;
- whether it contains warnings or known issues.

Use stable IDs such as:

- REF-CAR-PROPER
- REF-LEROUX
- REF-BYM2
- REF-CAR-DISSIMILARITY
- REF-LOCAL-ADAPTIVE
- REF-WOMBLING-GUIDANCE
- REF-MULTIVARIATE-BOUNDARIES
- REF-MODEL-EVALUATION
- REF-SPATIAL-CONFOUNDING
- REF-PRIOR-SENSITIVITY
- REF-COMPUTATION
- REF-SOFTWARE-WORKFLOW
- REF-TWO-STAGE-UNCERTAINTY

Create IDs from actual content. Do not create an ID for a topic that is absent.

Do not copy the full reference text into INDEX.md.

# Step 7: select relevant reference sections

Using PIPELINE_MAP.md and INDEX.md, select only sections relevant to:

- each of the three Section 3 models;
- each of the three Section 7 outcome models;
- boundary-value construction;
- adjacency and spatial weights;
- priors and hyperpriors;
- model fitting and diagnostics;
- spatial confounding;
- prior sensitivity;
- two-stage modelling;
- generated regressors;
- uncertainty propagation from Section 3 to Section 7;
- software configuration and known issues.

Create:

.ai-context/spatial-models/SELECTED_REFERENCES.md

Use this table:

| Reference ID | Heading | Relevant pipeline model/outcome | Reason selected | Source location | Extract file |

Give one concise reason for each selection.

Do not include the complete bibliography unless a particular citation is
necessary to understand a selected requirement.

# Step 8: create selected extracts

Create:

.ai-context/spatial-models/extracts/

Create one Markdown extract per selected reference section.

Do not extract every section in the reference document.

Each extract must contain:

- reference ID;
- original heading;
- parent heading;
- source file;
- source line range or HTML anchor;
- model family;
- substantive methodological text relevant to the audit;
- equations in readable source notation;
- relevant tables;
- relevant warning and note callouts;
- relevant R configuration examples;
- package and function names;
- citations required to interpret the extracted requirement.

Remove or exclude:

- navigation;
- table-of-contents markup;
- JavaScript;
- CSS;
- fonts and embedded resources;
- MathJax infrastructure;
- copy buttons and tooltips;
- decorative material;
- unrelated examples;
- the full bibliography;
- unrelated session information;
- duplicated rendered source;
- unrelated model families.

Do not paraphrase a requirement if paraphrasing could alter its statistical
meaning. Preserve enough surrounding context to retain conditions and
exceptions.

Keep copied passages focused and as short as possible while preserving their
meaning.

# Step 9: create manifest

Create:

.ai-context/spatial-models/manifest.csv

Use these columns:

- reference_id
- parent_section
- section_number
- heading
- source_file
- source_start_line
- source_end_line
- html_anchor
- extract_file
- model_family
- software_packages
- main_topics
- warning_count
- equation_present
- configuration_example_present
- selected_for_model
- source_character_count
- extracted_character_count
- extraction_status

# Step 10: record package context

Create:

.ai-context/spatial-models/PACKAGE_CONTEXT.md

Use, in order:

1. renv.lock;
2. project dependency metadata;
3. active R environment.

Record only packages relevant to Sections 3 and 7:

- package name;
- available version evidence;
- functions used;
- source of the version information;
- disagreement between renv.lock and active environment.

Do not include the complete sessionInfo() output.
Do not install, update or restore packages.
Do not yet determine whether a function is deprecated.

# Step 11: verify extraction

Verify at least:

1. one selected model section;
2. one section containing an equation;
3. one warning or callout;
4. one R configuration example;
5. one section relevant to Section 3-to-7 uncertainty propagation.

Check that:

- equations remain readable;
- code is not duplicated;
- warnings retain their conditions;
- source locations are recoverable;
- extracts do not silently change model terminology;
- selected extracts correspond to PIPELINE_MAP.md;
- no complete HTML file has been copied into context artifacts.

Calculate:

- original reference size;
- selected source size;
- total extracted size;
- number of indexed sections;
- number of selected sections;
- number of created extracts;
- approximate character reduction;
- missing or failed extractions.

# Step 12: write completion record

Create:

.ai-context/spatial-models/PRE_AUDIT_STATUS.md

Record:

- preprocessing date and time;
- selected primary reference;
- whether QMD/Rmd-to-HTML provenance was established;
- generated files;
- Section 3 models identified;
- Section 7 outcomes identified;
- selected reference IDs;
- extraction statistics;
- package-version evidence status;
- warnings and unresolved issues;
- whether the project is ready for the audit.

# Restrictions

- Do not modify source files.
- Do not modify pipeline files.
- Do not modify renv.lock.
- Do not modify the targets store.
- Do not run models.
- Do not run the pipeline.
- Do not install packages.
- Do not use TypeSafe.
- Do not perform the statistical audit.
- Do not create findings about model correctness.
- Do not search outside the current project root.
- Do not load the complete HTML into conversational context.

# Chat response

After writing the files, return only:

- selected primary reference;
- whether source provenance was established;
- files created or reused;
- three Section 3 models identified;
- three Section 7 outcomes identified;
- number of selected reference extracts;
- approximate character reduction;
- missing files;
- unresolved extraction issues;
- whether the project is ready for Prompt 2.

Do not reproduce the extracted reference content in chat.
````

## Audit section 3 and section 7, and their dependencies prompt [ONLY after previous prompt, in different chat window]
````
# Task

Audit Sections 3 and 7 of the targets pipeline using the compact reference
pack created by the pre-audit task.

This is a read-only statistical, implementation and data-flow audit.

Do not modify pipeline code, model code, configuration files, source
documentation, renv.lock, data or the targets store.
Do not run or refit models.
Do not run tar_make().

Work only inside the current project root. Do not search parent directories.

# Audit scope

Audit:

1. Section 3:
   the three model types used for boundary detection.

2. Section 7:
   the models linking three outcome types to boundary values produced by
   Section 3, including controls.

3. Section 3 -> Section 7:
   the complete transfer, transformation, alignment and uncertainty
   propagation of boundary estimates.

Identify:

- implementation gaps;
- contradictions between documentation and implementation;
- potentially invalid model configurations;
- undocumented design decisions;
- data-flow errors;
- missing or inadequate diagnostics;
- loss of posterior uncertainty;
- reproducibility problems;
- deprecated or version-incompatible functions and arguments.

Ignore unrelated pipeline sections except where they directly provide an
input, transformation, control, adjacency object, configuration or output
used by Sections 3 or 7.

# Ponytail requirements

Apply Ponytail full mode to the audit and proposed corrections:

- trace the existing implementation before judging it;
- reuse existing project structures;
- do not propose new abstractions or dependencies unnecessarily;
- recommend the smallest defensible correction;
- preserve statistical validation, diagnostics, error handling and
  reproducibility.

Ponytail minimises proposed implementation changes. It must not reduce the
depth of evidence inspection.

# Pre-audit gate

Before beginning, verify that these files exist:

1. .ai-context/spatial-models/SOURCE_STATUS.md
2. .ai-context/spatial-models/PRE_AUDIT_STATUS.md
3. .ai-context/spatial-models/PIPELINE_MAP.md
4. .ai-context/spatial-models/INDEX.md
5. .ai-context/spatial-models/SELECTED_REFERENCES.md
6. .ai-context/spatial-models/manifest.csv
7. .ai-context/spatial-models/PACKAGE_CONTEXT.md
8. selected files under .ai-context/spatial-models/extracts/

Also verify that PRE_AUDIT_STATUS.md states whether the project is ready.

If required artifacts are missing, stale, or do not cover all three Section 3
models and all three Section 7 outcomes:

- do not silently rebuild the complete reference pack;
- stop before the substantive audit;
- report exactly which pre-audit artifacts must be regenerated.

# Initial context

Read these files first:

1. AGENTS.md
2. the actual README identified during pre-audit
3. "Spatial Social Boundaries PhD Pipeline: Technical Synthesis.qmd"
4. _targets.R
5. .ai-context/spatial-models/SOURCE_STATUS.md
6. .ai-context/spatial-models/PIPELINE_MAP.md
7. .ai-context/spatial-models/INDEX.md
8. .ai-context/spatial-models/SELECTED_REFERENCES.md
9. .ai-context/spatial-models/PACKAGE_CONTEXT.md

For each model, open only:

- its implementing script and direct dependencies;
- its selected reference extracts;
- relevant package documentation.

Do not load every implementation script or reference extract simultaneously.

# Reference hierarchy

Use sources in this order:

1. Current source QMD/Rmd identified in SOURCE_STATUS.md.
2. Selected extracts under .ai-context/spatial-models/extracts/.
3. Spatial_bayesian_models.html only when:
   - generated output is absent from source;
   - extraction is ambiguous;
   - an equation, table, warning or callout needs verification;
   - a source/render discrepancy is suspected.
4. Current documentation applicable to the installed R package version for:
   - function signatures;
   - defaults;
   - prior parameterisations;
   - fitting controls;
   - deprecated functions or arguments.

Do not load the complete HTML into context.

When sources disagree:

- report the disagreement;
- identify the competing sources;
- determine whether they address the same model and conditions;
- do not silently choose one;
- distinguish a stale document from a substantive methodological
  contradiction.

# Output directory

All audit deliverables MUST be physically written to disk inside OUTPUT_DIR using file-writing tools; returning content only in chat does not satisfy this task.

Determine OUTPUT_DIR once at the beginning.

If this file does not exist:

audit/spatial-model-audit.md

use:

audit/

If an earlier audit already exists, use:

audit/run-YYYYMMDD-HHMMSS/

Write every intermediate and final output from this run into the same
OUTPUT_DIR.

Do not overwrite an earlier audit.

Create:

OUTPUT_DIR/audit-progress.md

Update it after every completed model pass with:

- pass completed;
- models remaining;
- files written;
- unresolved dependencies;
- next required step.

# Phase 1: implementation inventory

Before evaluating model validity:

1. Confirm all Section 3 and Section 7 targets.
2. Trace their direct dependencies through _targets.R.
3. Identify implementing scripts, functions and configuration objects.
4. Trace:

   source data
   -> preprocessing
   -> Section 3 model
   -> boundary output
   -> transformation or aggregation
   -> Section 7 predictor
   -> Section 7 model
   -> diagnostics and output

Record for each model:

- response variable;
- observational unit;
- likelihood;
- link function;
- offset, denominator or exposure;
- predictors;
- controls;
- transformations and standardisation;
- spatial effects;
- non-spatial and hierarchical effects;
- adjacency or weights object;
- priors and hyperpriors;
- fitting package and function;
- fitting controls;
- diagnostic thresholds;
- saved objects;
- downstream targets.

Verify implementation rather than relying only on documentation.

# Phase 2: model-by-model audit

Audit in this order:

1. Section 3 model 1.
2. Section 3 model 2.
3. Section 3 model 3.
4. Section 7 outcome 1.
5. Section 7 outcome 2.
6. Section 7 outcome 3.
7. Section 3-to-7 data flow.

After each pass:

- write the intermediate audit file;
- update audit-progress.md;
- release unrelated source material from working context;
- open only the evidence needed for the next pass.

Use these intermediate filenames:

- findings-S3-M1.md
- findings-S3-M2.md
- findings-S3-M3.md
- findings-S7-O1.md
- findings-S7-O2.md
- findings-S7-O3.md
- findings-section-3-to-7-flow.md

Each intermediate file must contain:

- model identity;
- target, function and source location;
- reference sections inspected;
- configuration comparison;
- findings;
- agreements;
- unverifiable checks;
- evidence locations.

# Section 3 checks

For each boundary-detection model, check:

1. Response definition, unit and scale.
2. Likelihood and link function.
3. Exposure, denominator or offset.
4. Fixed effects and transformations.
5. Structured spatial effects.
6. Unstructured or hierarchical effects.
7. Adjacency and neighbourhood definitions.
8. Symmetry and standardisation of spatial weights.
9. Islands and disconnected components.
10. Identifiability and sum-to-zero constraints.
11. Prior distributions and exact parameterisations.
12. Scaling of structured effects.
13. Initialisation and fitting controls.
14. Chains, iterations, warm-up and thinning, where applicable.
15. adapt_delta, max_treedepth or equivalents, where applicable.
16. Seeds and reproducibility.
17. Rhat, ESS, divergences and treedepth, where applicable.
18. Approximation-specific diagnostics for non-MCMC methods.
19. Posterior predictive checks.
20. Boundary-value construction.
21. Boundary direction and sign.
22. Preservation of boundary magnitude and uncertainty.
23. Reference warnings and known failure modes.

Mark a check "Not applicable" when it does not apply and explain why.

Do not require MCMC diagnostics from a non-MCMC estimator.

# Section 7 checks

For each outcome model, check:

1. Outcome definition, coding, unit and transformation.
2. Likelihood and link.
3. Exposure, denominator or offset.
4. Boundary predictor definition.
5. Controls documented.
6. Controls implemented.
7. Control transformations, centring and reference categories.
8. Missing-data handling.
9. Non-linearity and interactions.
10. Multicollinearity.
11. Spatial confounding.
12. Residual spatial autocorrelation.
13. Random effects and hierarchy.
14. Priors and model-family compatibility.
15. Geographic and temporal alignment.
16. Diagnostics and posterior predictive checks.
17. Model comparison.
18. Seeds and reproducibility.
19. Leakage or circularity.
20. Reference warnings and known failure modes.

# Cross-stage checks

For every Section 3 boundary value used by Section 7, trace:

Section 3 target
-> saved object
-> posterior summary or draws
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
- thresholded or classified boundary indicator.

Check for:

- loss of Section 3 uncertainty;
- generated-regressor error;
- edge-level values incorrectly joined to area-level observations;
- duplicated or dropped observations;
- incompatible identifiers;
- geographic-unit mismatch;
- temporal mismatch;
- inconsistent sign or direction;
- inconsistent scaling;
- fitted values used where predictions are intended;
- missing or stale targets;
- undeclared target dependencies;
- inconsistent missing-data handling;
- controls derived from overlapping information.

Do not automatically classify point-estimate transfer as invalid. Compare it
with the documented inferential design and report its likely consequences.

# Package verification

For every relevant model-fitting or spatial function:

1. Identify the package and function.
2. Determine the package version from:
   - renv.lock;
   - project metadata;
   - active R environment.
3. Identify disagreements between those sources.
4. Consult documentation for the applicable version.
5. Check whether the function or argument is deprecated.
6. Check defaults used by the pipeline.
7. Check the exact prior or parameterisation expected.
8. Check whether reference guidance applies to that version.

The target environment is Windows 11 and R 4.5.2, but verify the actual
runtime rather than assuming it.

If the applicable package version cannot be established, mark version-specific
claims Unverifiable.

Do not install, remove, restore or update packages.

# TypeSafe AI role

Use TypeSafe only if all of these conditions are met:

- the TypeSafe skill is already installed and available;
- TYPESAFE_API_KEY is already configured securely;
- the API is accessible without changing project dependencies;
- sending the compact evidence does not violate research-data governance.

If any condition is not met:

- continue without TypeSafe;
- record "TypeSafe verification not performed";
- do not install, configure or troubleshoot TypeSafe.

TypeSafe is an optional semantic verifier and router. It is not the primary
statistical auditor.

The Posit Assistant retains responsibility for:

- targets dependency tracing;
- interpretation of R code;
- spatial-statistical reasoning;
- assessment of priors and parameterisations;
- package-documentation verification;
- uncertainty-propagation analysis;
- final classification;
- final severity;
- recommended corrections.

# Appropriate TypeSafe uses

TypeSafe may be used to determine:

- whether concise pipeline evidence agrees with a concise reference
  requirement;
- whether cited evidence supports a proposed finding;
- whether evidence is missing or not applicable;
- which predefined finding category best fits an evidence pair;
- whether a finding should be escalated for deeper Assistant review;
- which selected reference extract is most relevant.

Do not use TypeSafe to:

- derive or verify equations;
- interpret complete R functions or scripts;
- select scientifically appropriate priors;
- assess causal validity;
- assess an entire model in one question;
- assess the complete Section 3-to-7 design in one question;
- generate corrections;
- replace package documentation;
- automatically confirm Critical or High findings.

# TypeSafe evidence state

Create one compact state for one pipeline configuration and one reference
requirement.

Include only:

- check ID;
- pipeline section;
- model name;
- target;
- package and function;
- package version or "unknown";
- concise pipeline configuration;
- precise pipeline location;
- concise reference requirement;
- conditions under which the requirement applies;
- reference ID and location;
- concise package-documentation evidence when relevant.

Never send:

- the complete QMD;
- the complete HTML;
- a complete script or function;
- unrelated settings;
- bibliography material not required for the check;
- secrets, API keys, personal data or restricted research data.

# TypeSafe questions

Each question must test one atomic dimension.

For the same compact evidence state, send all useful independent questions in
one request rather than one request per question.

Do not batch unrelated models or configuration dimensions merely to reduce
request count.

Use:

- Noul for one proposition;
- Choice for one category from a fixed set;
- Score for one genuinely ordered dimension.

Suitable Noul propositions include:

- "The reference requirement applies to this model."
- "The pipeline likelihood matches the reference."
- "The pipeline link matches the reference."
- "The cited pipeline evidence supports the proposed finding."
- "The evidence demonstrates propagation of Section 3 uncertainty."
- "The available evidence is sufficient to decide this configuration."

Suitable Choice options for agreement status are:

- agrees;
- partially_agrees;
- contradicts;
- insufficient_evidence;
- not_applicable.

Define each Choice option clearly with:

- what it includes;
- what it excludes;
- examples only when they improve the category boundary.

Use Score only for one ordered dimension such as evidence strength:

0. Insufficient.
1. Limited.
2. Substantial.
3. Direct.

Do not combine agreement, severity, evidence strength and inferential impact
in one question.

# TypeSafe interpretation

For Choice and Score, preserve:

- selected choice or score;
- full probability distribution;
- returned confidence;
- exact TypeSafe model version;
- input-token usage;
- output-token usage.

For Noul, preserve the Noul value.

Noul does not return a separate Choice/Score confidence value. Leave
typesafe_confidence empty for Noul.

Do not treat:

- TypeSafe confidence as final audit confidence;
- selected probability as the probability that the complete finding is true;
- high confidence as proof of scientific correctness;
- a Noul value as a separate confidence statistic.

Do not impose universal confidence thresholds.

Use TypeSafe outputs as routing signals:

- clear agreement with direct evidence:
  candidate NO ISSUE, subject to normal verification;

- clear contradiction with direct evidence:
  detailed Assistant review;

- split probabilities or limited evidence:
  inspect more context;

- insufficient evidence:
  retrieve missing evidence or classify UNVERIFIABLE;

- Critical or High candidate:
  always re-check manually regardless of TypeSafe result.

The audit must remain understandable and defensible if TypeSafe results are
removed.

# Finding classifications

Assign exactly one classification:

- CONFIRMED ISSUE:
  direct contradiction or demonstrable implementation error.

- PROBABLE ISSUE:
  strong evidence of a problem, but one material dependency or assumption
  remains unresolved.

- DESIGN DECISION:
  implementation differs from reference guidance but may be defensible if
  documented and justified.

- DOCUMENTATION GAP:
  documentation and implementation are inconsistent or incomplete without
  evidence that the implementation is invalid.

- UNVERIFIABLE:
  available evidence is insufficient.

- NO ISSUE:
  implementation agrees with the applicable requirement.

# Severity

Assign severity separately:

- Critical:
  likely invalidates inference, interpretation or cross-stage data flow.

- High:
  likely changes estimates, uncertainty or substantive conclusions
  materially.

- Medium:
  weakens reliability, diagnostics, robustness or reproducibility.

- Low:
  documentation, traceability or maintainability issue.

- None:
  agreement, not applicable, or no demonstrated adverse consequence.

# Audit confidence

Assign final audit confidence from 0.0 to 1.0 based on:

- directness of pipeline evidence;
- completeness of reference evidence;
- package-version certainty;
- dependency tracing;
- remaining assumptions.

Do not copy TypeSafe confidence into audit confidence.

# Evidence requirements

Every finding must include:

- stable finding ID;
- classification;
- severity;
- audit confidence;
- pipeline section;
- model;
- target;
- source file;
- reliable line number, where available;
- function, object or argument;
- reference ID;
- reference heading;
- concise pipeline evidence;
- concise reference expectation;
- consequence;
- smallest defensible correction;
- unresolved evidence;
- TypeSafe record, if used.

Use stable IDs:

- S3-M1-001
- S3-M2-001
- S3-M3-001
- S7-O1-001
- S7-O2-001
- S7-O3-001
- FLOW-001
- DOC-001
- PKG-001

Do not invent line numbers, reference requirements, package behaviour or
TypeSafe results.

# Final outputs

Write:

OUTPUT_DIR/spatial-model-audit.md

Use these sections:

1. Audit scope and coverage
2. Model inventory
3. Reference sections inspected
4. Summary verdict, maximum five bullets
5. Section 3 findings
6. Section 7 findings
7. Section 3-to-7 data-flow findings
8. Important agreements
9. Unverifiable items
10. Prioritised corrections
11. Package-version and deprecation checks
12. TypeSafe usage and limitations
13. Audit limitations

Write:

OUTPUT_DIR/spatial-model-findings.csv

Use these columns:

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

Write:

OUTPUT_DIR/spatial-model-evidence.csv

Use these columns:

- evidence_id
- finding_id
- evidence_type
- source_file
- source_location
- reference_id
- short_description
- verification_status

The final audit must consolidate the intermediate files without copying their
complete contents unnecessarily.

# Final verification


Before completion:

1. Re-check every Critical and High finding manually.
2. Confirm no finding relies only on a keyword match.
3. Separate statistical errors from documentation gaps and defensible design
   decisions.
4. Confirm all three Section 3 models were inspected.
5. Confirm all three Section 7 outcomes were inspected.
6. Confirm Section 3-to-7 data flow was traced.
7. Confirm package versions were checked where relevant.
8. Confirm deprecated functions and arguments were checked.
9. Confirm every finding has an evidence location.
10. Confirm CSV counts agree with the Markdown audit.
11. Confirm TypeSafe results were independently verified.
12. Record file-access, package-version, context and token limitations.
13. Do not claim complete coverage when a required source or model could not
    be inspected.
14. Verify on disk that every required output file exists, is non-empty, and is readable before reporting completion.

# Chat response

After writing all files, return only:

- OUTPUT_DIR;
- files created;
- count by classification;
- count by severity;
- whether all three Section 3 models were inspected;
- whether all three Section 7 outcomes were inspected;
- whether Section 3-to-7 data flow was traced;
- whether package deprecations were checked;
- whether TypeSafe was used;
- TypeSafe token usage, if used;
- incomplete or unverifiable steps.

Do not reproduce the complete audit in chat. Do not report completion unless all required files have been verified on disk.
````