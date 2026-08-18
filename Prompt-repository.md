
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