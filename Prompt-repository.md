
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