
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
This is the task>

# Task: build a compact AI reference pack
Prepare Spatial_bayesian_models.qmd for later comparison with Sections 3 and 7 of the targets pipeline.

This is a preprocessing task only. Do not audit or modify the statistical models yet.

The HTML is large and contains embedded Quarto resources. Do not repeatedly load the complete file into model context.

## Reference-source policy
Use "Spatial_bayesian_models.qmd" as the primary statistical reference.

Do not routinely read "Spatial_bayesian_models.html". The HTML is a rendered, self-contained output and contains substantial presentation infrastructure.

Use the HTML only when:

the QMD is unavailable or incomplete;
a relevant result was generated during rendering and is absent from the QMD;
a table, equation, figure, callout or code output does not appear correctly in the QMD source;
rendered content must be verified;
a discrepancy between source and rendered output is suspected.
When the QMD and HTML disagree:

report the discrepancy;
determine whether the HTML was rendered from the current QMD;
compare file modification times where available;
inspect the relevant QMD code chunk;
do not silently assume either file is current.
Use current documentation for the installed R package version to verify function signatures, defaults, deprecated arguments and prior parameterisations. The QMD remains the methodological reference, but it does not override current package behaviour.

### Step 1: prefer source
Search the project for the source document used to generate:

Spatial_bayesian_models.html

Look for likely files such as:

Spatial_bayesian_models.qmd
Spatial_bayesian_models.Rmd
Spatialbayesianmodels.qmd
Spatialbayesianmodels.Rmd
files named in the HTML metadata or embedded source
If an authoritative .qmd or .Rmd source exists, use it instead of parsing the rendered HTML.

Do not confuse it with:

"Spatial Social Boundaries PhD Pipeline: Technical Synthesis.qmd"

The latter describes the pipeline; it is not necessarily the source of the Bayesian-model reference.

### Step 2: extract main content
If no source document exists, parse Spatial_bayesian_models.html locally.

Reuse installed packages or base R functionality. Do not install a new package unless no existing tool can perform reliable HTML parsing.

Retain only the substantive contents of:

main#quarto-document-content

Remove:

script elements;
style elements;
embedded fonts and base64 resources;
MathJax and Bootstrap assets;
navigation and table-of-contents markup;
copy buttons and tooltips;
headers and footers unrelated to model content;
the Quarto embedded-source modal;
repeated source-code copies;
generated JavaScript;
purely decorative material.
Preserve:

heading hierarchy;
paragraphs;
callout warnings and notes;
equations in readable text or source notation;
model-configuration examples;
tables;
short R code examples where they specify model configuration;
citations and external documentation links;
HTML anchor IDs.
Do not summarise substantive statistical content during extraction.

### Step 3: split by section
Split the cleaned content at level-2 headings, with level-1 headings retained as parent metadata.

Create one Markdown file per substantive section.

Use stable filenames based on the HTML anchor, for example:

proper-car-model.md
sec-leroux.md
bym2-model.md
car-dissimilarity-model.md
locally-adaptive-model.md
general-guidance-for-boundary-models.md
bayesian-model-evaluation-and-prior-sensitivity.md
spatial-confounding-and-model-selection.md
prior-sensitivity-and-robustness.md
software-implementation-and-workflow.md
Store the files under:

.ai-context/spatial-models/

Do not add this folder to the targets pipeline.

### Step 4: create manifest
Create:

.ai-context/spatial-models/manifest.csv

with these columns:

reference_id
parent_section
section_number
heading
html_anchor
output_file
model_family
software_packages
main_topics
warning_count
configuration_example_present
source_character_count
extracted_character_count
Use stable IDs such as:

REF-CAR-PROPER
REF-LEROUX
REF-BYM2
REF-CAR-DISSIMILARITY
REF-LOCAL-ADAPTIVE
REF-WOMBLING-GUIDANCE
REF-MODEL-EVALUATION
REF-SPATIAL-CONFOUNDING
REF-PRIOR-SENSITIVITY
REF-SOFTWARE-WORKFLOW
Do not use an LLM to assign the first-pass section boundaries. Use document structure and anchor IDs.

### Step 5: create concise index
Create:

.ai-context/spatial-models/INDEX.md

For each extracted section, record only:

reference ID;
heading;
HTML anchor;
model family;
principal software/package;
available configuration topics;
warnings or operational notes present;
output filename.
Do not summarise every equation or paragraph.

Keep INDEX.md below 5,000 words.

### Step 6: pipeline relevance map
Inspect only enough of these files to identify the actual Section 3 and Section 7 model names and implementation locations:

AGENTS.md
README.md
"Spatial Social Boundaries PhD Pipeline: Technical Synthesis.qmd"
_targets.R
Create:

.ai-context/spatial-models/PIPELINE_MAP.md

Include:

| Pipeline section | Model/outcome | Target | Function/script | Search terms | Candidate reference IDs |

Do not validate the models yet.

Do not inspect unrelated implementation files during this preprocessing task.

### Step 7: selected reference list
Create:

.ai-context/spatial-models/SELECTED_REFERENCES.md

Include only the reference sections likely to be needed for:

each of the three Section 3 boundary models;
each of the three Section 7 outcome models;
Section 3-to-7 uncertainty propagation;
priors and prior sensitivity;
spatial confounding;
model diagnostics;
package-specific configuration issues.
For each selected section, state why it is relevant in one sentence.

Do not concatenate the full contents of the selected sections into this file.

### Step 8: verify extraction
Report:

original HTML size;
cleaned substantive-text size;
number of extracted sections;
number of selected sections;
percentage reduction;
whether a source .qmd or .Rmd was found;
any equations, tables or code blocks that could not be extracted reliably;
whether content appears duplicated.
Open and inspect at least:

one model section;
one warning/callout section;
one section containing equations;
one section containing R configuration code.
Confirm that the extracted files remain intelligible.

Restrictions
Do not change Spatial_bayesian_models.html.
Do not change the targets pipeline.
Do not install packages without asking.
Do not run model fitting.
Do not perform the substantive audit.
Do not feed the complete HTML to TypeSafe AI.
Do not create TypeSafe questions yet.
Reuse existing project tools in accordance with Ponytail full mode.

Return only:

the extraction statistics;
paths of generated files;
extraction warnings;
recommended reference IDs for the subsequent audit.
````