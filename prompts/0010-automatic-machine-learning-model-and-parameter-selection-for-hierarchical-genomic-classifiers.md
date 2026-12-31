### Short title

Automatic ML model selection for hierarchical genomic classifiers

### Domain

Coding & pipelines

### Organism or data type

Bacteria and Archaea; genome-derived categorical or binary feature matrices with multilevel hierarchical labels.

### Author — name, affiliation, ORCID

Oleg Reva, University of Pretoria (0000-0002-5459-2772)

**Current version:** 2.0  
**Previous version:** [Version 1.0, Issue #9](https://github.com/abi-ai-cop/Prompt-Library-for-Bioinformatics-Tasks/issues/9)  
**Revision date:** 2026-12-29  
**Status:** Revised in response to peer review and cross-model testing of Version 1.0; Version.


### Models and versions tested

GPT-6.2 Sol, Claude Sonnet 5.5, DeepSeek-V4.1-Flash-1214

### Date tested (YYYY-MM-DD)

2026-12-29

### Objective

Develop a reusable Python program that analyses a multilevel labelled genomic feature matrix and automatically selects suitable supervised machine-learning algorithms and their parameter settings for hierarchical classification.

The program should compare several candidate algorithms rather than assuming that one classifier is optimal for all datasets or all nodes. Model selection should account for matrix dimensionality, missing values, class sizes and imbalance, the number of distinct genomic profiles available per class, and the independence of training and validation samples. The program should distinguish computationally feasible model fitting from meaningful model validation and refrain from recommending a classifier as reliable when the available data do not support that conclusion.

### Biological and computational context

Hierarchical genomic classifiers contain decision nodes representing different classification problems. The number of genomes, subordinate classes, class balance and genomic separation can differ substantially among nodes. Consequently, the most appropriate machine-learning algorithm and its parameters may differ among nodes.

Closely related genomes can have identical genomic feature profiles, even when their ecological or phenotypic labels differ. Ordinary stratified cross-validation can then give optimistic estimates if identical or closely related profiles occur in both training and validation folds. Conversely, a node may contain sufficient numbers of genomes to fit a model but insufficient independent profiles to evaluate it. A near-perfect classification of genomic lineages does not necessarily imply that ecological categories within these lineages are predictable. If the lineage or other target labels were themselves inferred from the supplied features, classification of those labels may primarily measure recovery of an existing partition rather than independent biological predictability.

**Assume that:**

- A CSV or TSV genomic feature matrix with a header is available.
- The first column contains hierarchical labels followed by the genome or record identifier, for example: `category_1|category_2|category_3|genome_name`.
- The last field is an identifier, not a classification target. All preceding fields form an ordered, top-down hierarchy; the identifier and all label fields must be excluded from the genomic predictor matrix.
- All remaining columns contain genomic features, whose states may be binary (0/1) or categorical (e.g. nucleotide alleles).
- Missing feature states may occur. The hierarchy delimiter and missing-value conventions should be configurable.
- Repeated category names at different branches represent different decision nodes. A node is identified by its **entire ancestral path**, not merely by the name of its immediate parent.
- Additional sample grouping information (e.g. biological replicates, clonal groups or lineages relevant to the prediction task) may be provided, but is not required.
- Python and standard statistical and machine-learning libraries are available in the intended execution environment; the AI platform itself may or may not have code-execution facilities.

**Candidate supervised algorithms:**

- Logistic Regression (LR);
- Support Vector Classification (SVC);
- Random Forest (RF);
- Decision Tree (DT);
- Multilayer Perceptron (MLP);
- K-Nearest Neighbours (KNN);
- Categorical Naive Bayes (NBayes); and
- XGBoost, when the dependency is available.

A simple dummy classifier should also be evaluated on the same folds as a baseline, but should not be represented as evidence of genomic predictability.



### The task

```text
The following is the common task specification. The prompt variants below are alternative formulations of the task and should be tested independently. To compare variants, submit only the selected executable variant and the same input matrix, without the other variants, worked example or validation history. Do not provide the historical test results as instructions to the model.


Create a reusable Python implementation that reads a multilevel labelled genomic feature matrix and selects a supervised machine-learning algorithm and parameter settings for each supported classification problem.

1. Parse the first column into ordered hierarchy levels and the final genome/record identifier. Validate the input, report malformed paths or duplicate identifiers, and exclude labels and identifiers from the predictors. Compute exact matrix characteristics programmatically.

2. Enumerate the root and all observed nonterminal ancestral paths. At the root predict the first label field; at any lower node restrict the rows to its complete ancestral path and predict its immediate child label. Never pool branches merely because they share a category name. Single-child nodes require no trained classifier; report them as deterministic pass-through nodes, not as validated models.

3. Characterize the matrix and each node by the number of genomes, features, classes, class counts, imbalance, missingness, number of distinct feature profiles, number of varying features, counts of distinct profiles/groups per class and occurrence of identical profiles with different labels. Do not confuse repeated feature profiles with repeated genome identifiers.

4. Use appropriate preprocessing for binary and categorical data; handle missing and previously unseen feature states. Fit imputation, missing-data-based feature filtering, encoding, scaling and any feature selection exclusively inside the training folds. Apply the fitted transformations to validation samples. Report features excluded and preprocessing failures. Never use numeric encodings of nominal alleles as meaningful distances unless justified.

5. Evaluate LR, SVC, RF, DT, MLP, KNN, categorical Naive Bayes and optional XGBoost, plus a dummy baseline. Provide a documented, computationally bounded search of meaningful algorithm-specific parameters. Check parameter validity for each training fold, including the number of neighbours for KNN, categorical encoding for NBayes and label encoding for XGBoost. Clearly distinguish explicitly searched parameters from fixed defaults and heuristic recommendations.

6. Use reproducible stratified cross-validation with at most five folds by default. When identical feature profiles or externally supplied grouping information occur, use stratified group-aware cross-validation as the primary evaluation. Construct groups from the input profiles (before fitted preprocessing) and supplied group information without using target labels to split duplicate profiles; combine grouping constraints if both are supplied. Keep members of each group together in every train/test partition, including nested CV. Record the number of folds, split seed and class/group counts. Verify that all target classes occur in both training and test subsets and that the specified groups never overlap. Reduce the fold count if necessary; if no valid split exists, explicitly report it. An ordinary stratified comparison may be provided separately for diagnostic purposes but must be labelled potentially optimistic and must not be substituted for unavailable group-aware validation.

7. Do not train a classifier for a single-child decision. For a multi-child node with no varying predictors, singleton classes or insufficient independent groups, return an explicit status and reason. A conservative fallback (e.g. leave the classification unresolved at the parent node) may be provided without a measured score. If a heuristic algorithm is proposed, label it as unvalidated. Do not silently discard, merge or relabel rare classes. Any supplementary restricted-class analysis must list excluded classes and samples and must not be compared as if it evaluated the original problem. Do not declare a model impossible solely because a node has only one varying feature or because some, but not all, profiles have conflicting labels.

8. Use balanced accuracy as the primary metric (mean recall across all target classes). Compare all model/parameter candidates on identical valid folds. Report individual fold scores, mean, standard deviation, dummy baseline, number of classes and candidate failures. The theoretical balanced accuracy of a class-independent prediction is 1/K for K classes if all classes are represented in the test set. Use an explicit deterministic tie-breaking rule and retain the tied or near-equivalent models in the report. Do not claim a meaningful winner when all scores are near the baseline, when differences are small relative to variability, or when the data are insufficient.

9. Treat scores used to choose algorithms and parameters as exploratory model-selection scores, not unbiased estimates of generalization. Use nested stratified/group-aware CV for independent outer-fold evaluation of the selection procedure where feasible, or an untouched independent test set when available. If this is impossible, report the limitation and do not relabel selection scores as independent test performance. Flag two-fold results as particularly uncertain. If labels or selected features were derived using the complete dataset, warn about potential circularity/selection bias that cannot be corrected merely by fitting new fold-local transformations.

10. Provide a callable model-selection API that accepts X (feature-only samples), y (immediate-child labels) and optional groups; return candidate rankings, parameter provenance, data/split checks, selected settings or abstention, and warnings. Provide a hierarchy traversal and summary routine. Node-level scores are conditional on correct parent assignment; do not interpret them as end-to-end hierarchical accuracy. Any flat/global benchmark must be separately labelled, with its target and evaluation protocol specified.

11. Provide a matrix-level recommendation, separating node-specific and general-model options and summarizing counts of evaluable, insufficient-data and single-child nodes by level. If comparing a universal algorithm with node-specific selection, use identical nodes, folds and aggregation rule, and acknowledge selection bias; do not infer that one strategy is superior merely by comparing incomparable tasks. Report uncertainty or insufficient evidence when warranted.

12. Use fixed seeds where applicable and provide dependencies, CLI help, training/usage instructions, and human-readable and machine-readable reports. Optional dependencies must not be fatal. Retain logs of failed or skipped candidates and important warnings, including convergence failures. Do not rank configurations with incomplete or invalid scores as successful evaluations.

13. Supply complete executable source code, not pseudocode or partial fragments. If a matrix and a Python runtime are accessible, execute the generated program and provide its actual output, commands, dependency versions, test results and output files. If execution is unavailable or fails, explicitly report the execution status and reason, deliver the runnable code if possible, and provide instructions for an independent run. Never estimate exact data counts by visual inspection when programmatic parsing is possible, invent performance scores, or present an anticipated report as measured output.
```

### Prompt variants

```text
#### Variant A — Minimal instruction (revised)


Given {{HIERARCHICAL_FEATURE_MATRIX}}, write a Python program that automatically evaluates multiple supervised machine-learning algorithms and parameter settings for classification of a multilevel labelled genomic feature matrix. The final field of the first column is a record identifier, not a target; enumerate decision nodes using the complete ancestral label path and predict immediate child classes. Use balanced accuracy, fold-local preprocessing and reproducible stratified cross-validation, keeping identical genomic profiles and any supplied biological groups together. Distinguish single-child nodes, unsupported nodes, heuristic recommendations and measured model-selection results; report uncertainty, the baseline and alternative classifiers. Do not substitute ordinary CV for unavailable group-aware validation without explicitly labelling it as an optimistic diagnostic. Allow node-specific model selection. Supply complete runnable code and, if code execution is available, run it on the supplied matrix and report actual results. If execution is unavailable, say so and do not invent scores.


#### Variant B — Expert machine-learning/bioinformatics persona (revised; not yet tested)


Act as an expert in microbial comparative genomics, statistical learning and Python software development. Given {{HIERARCHICAL_FEATURE_MATRIX}}, develop a reusable Python model-selection module for hierarchical genomic classification.

The first matrix column contains ordered hierarchical labels followed by a genome identifier, while the remaining columns contain binary or categorical genomic features. Exclude the identifier and labels from predictors. Every decision node is specified by its full ancestral path; use only rows within that path and predict the immediate child class. Treat single-child nodes as pass-through decisions without a performance score.

Evaluate LR, SVC, RF, DT, MLP, KNN, categorical Naive Bayes and XGBoost where available, and a dummy baseline. Characterize each node by sample size, dimensionality, class imbalance, missingness, feature variation, number of distinct profiles/groups and conflicting labels of identical profiles. Fit preprocessing exclusively on training folds. Use reproducible stratified group-aware cross-validation whenever profiles repeat or supplied groups exist. Verify train/test class coverage and absence of group overlap. If valid grouping is impossible, abstain from making a validated recommendation; ordinary stratified scores may be reported separately as potentially optimistic diagnostics.

Optimize meaningful algorithm-specific parameters using comparable folds and rank candidates primarily by balanced accuracy, reporting fold variability, ties, baseline and failed candidates. Distinguish heuristic settings from searched settings, exploratory selection from nested or independent validation, and conditional node-level performance from end-to-end hierarchical prediction. Flag small-class limitations, possible circularity of genomic cluster labels and uncertainty of model rankings.

Return complete, documented and executable Python code, a node-specific API, a hierarchy summary and an interpretable report. If execution is available, run the program on the supplied data, verify its behaviour and return actual output. Otherwise state what could not be executed, with run instructions and no invented scores.


#### Variant C — Explicit software specification (revised)


Write a complete Python command-line program and reusable supporting module for automatic supervised-model selection from {{HIERARCHICAL_FEATURE_MATRIX}}.

INPUT AND PARSING
- Accept CSV and TSV matrices with headers and a configurable hierarchy delimiter.
- The first column contains level_1|level_2|...|level_N|genome_name. The last field is an identifier, not a hierarchy level.
- Exclude this entire column from predictor features. Validate missing labels, inconsistent depths, duplicate identifiers and malformed records, and report actionable errors.
- Support binary and categorical genomic feature states, configurable missing-value tokens and an optional missing-data threshold.

HIERARCHY AND DATA CHARACTERIZATION
- Enumerate one root node and every observed full ancestral path of length 1 to N-1. At each node use only the corresponding rows and predict the immediate child label.
- In particular, a node at level 3 must be defined by the pair (level_1, level_2), not level_2 alone. Do not confuse a flat ecological benchmark with a hierarchical node.
- Report the exact number of nodes (including single-child nodes), genomes, features, classes, counts, imbalance, missingness, varying features, distinct feature profiles/groups per class and conflicting labels among identical profiles.
- Treat a single-child node as pass-through (no learned classifier and no CV score). Flag nodes with insufficient class/group support or constant predictors.

CANDIDATES AND PARAMETER SEARCH
- Evaluate LR, SVC, RF, DT, MLP, KNN, categorical Naive Bayes, optional XGBoost and a dummy baseline.
- Use model-appropriate imputation, encoding and scaling; support unseen categories. Fit all data-dependent preprocessing, including optional missingness filtering, inside each training fold. Retain a prediction-compatible preprocessing pipeline.
- Provide a bounded, documented grid or other reproducible search for important parameters (e.g. LR/SVC regularization, RF feature sampling, tree depth, MLP architecture/regularization, KNN neighbourhood size, NB smoothing and XGBoost depth).
- Check valid parameters and label encodings within each fold; report which settings were explicitly evaluated, fixed or heuristically recommended. Report failures and important warnings without silently discarding them.

CROSS-VALIDATION AND MODEL SELECTION
- Default to a maximum of five stratified folds, with a fixed configurable random seed. Group identical input feature profiles together, integrating any supplied biological grouping constraints. Use stratified group-aware CV as the primary protocol whenever grouping is needed, even if this decreases the number of evaluable nodes.
- Limit the number of folds by class and independent-group support and explicitly verify that all classes occur in each training and validation fold and that no group crosses train/validation. Use identical valid splits for all candidates. If no valid split is possible, report that no reliable score is available. Do not silently revert to row-level CV; any such diagnostic comparison must be separate and labelled potentially optimistic.
- Use balanced accuracy as the primary ranking metric; report mean, SD, per-fold scores, a dummy baseline and 1/K chance reference for K classes. Report ties, weak separation from baseline and instability; distinguish a highest-scoring candidate from a reliably superior candidate.
- Do not assign a score to single-child or no-signal/unsupported nodes as if a model had been validated. Provide a conservative fallback (e.g. unresolved at the parent) or an explicitly unvalidated heuristic, without a fabricated score. If analysing reduced class sets, identify excluded classes and keep those results supplementary.
- Where feasible, estimate the model-selection procedure's performance with nested stratified/group-aware CV or an independent holdout. Otherwise label model-selection scores exploratory; flag low sample sizes, duplicated profiles and possible circularity if targets were derived from the same features.
- Provide node-specific and matrix-level summaries with the number of eligible and unsupported nodes per level. Any optional universal-model or flat comparison must specify the task, common evaluation partitions, aggregation and limitations. Conditional node scores are not end-to-end hierarchical classifier performance.

API, CLI AND OUTPUT
- Provide a callable recommend_model(X, y, groups=None, ...) function that handles a single node, and a hierarchy_summary(...) function.
- Provide a documented CLI with configurable delimiter, missingness threshold, seed, maximum folds, optional group input and output directory; provide deterministic results where applicable.
- Produce a text report with input characteristics, node paths, eligibility checks, candidate settings/rankings, fold scores, errors, baseline, warnings and conservative recommendations. Export node summaries, full candidate rankings and a reusable machine-readable training specification, including status and null scores for unvalidated decisions.
- Include an input specification, dependencies/versions, CLI help, example execution commands and a small self-test covering duplicate profiles, incorrect hierarchy pooling, single-child nodes, singleton classes, constant features, categorical alleles, unseen categories, missing values and absent optional dependencies.
- If the supplied matrix can be accessed and Python can be run, execute the program and self-tests, check outputs and report exactly what ran. If execution is not possible, report that fact and the reason, provide the executable source and commands, and mark results not computed. Do not invent data, performance values, dependency checks or testing outcomes. Keep the output complete; avoid lengthy preliminary discussion in place of executable code.
```

### Cross-model comparison

```text
**Test date: 2026-12-29.** The following tests used Version 1.0 of Issue #9 and were undertaken to address the reviewer’s request to test at least one variant on a second model. The reported results informed Version 2.0. They are not validation of the revised variant texts.

The same genomic classification problem was presented to ChatGPT, Anthropic Claude and DeepSeek. The matrix supplied to both ChatGPT runs was byte-identical (SHA-256: `2e0c2e15bef3c3803f3311a12fe2f182dedf8d0651226b6233a27daf2facade1`). The other platform reports describe the same matrix, but their input-file hashes are not recorded.

**Input:** 99 genomes, 100 binary SNP features, zero missing values, 40 distinct feature profiles and three label levels followed by a unique genome identifier. The full hierarchy contains 29 decision nodes: one root, six nodes at the second level and 22 at the third level. Six of the 29 have a single child, leaving 23 genuine multi-child decision problems.

| AI platform | Variant | Test date | Execution and output | Main observation |
|---|---|---|---|---|
| ChatGPT (GPT-6.2 Sol) | A | 2026-12-29 | Executed; source, reports, node summaries and rankings saved | Ordinary CV ranked candidates at 5/23 multi-child nodes; profile-grouped CV at only 2/23. Explicit warnings and pass-through decisions. |
| ChatGPT (GPT-6.2 Sol) | C | 2026-12-29 | Executed; separate CLI and module, reports and rankings saved | Same node eligibility as A; different winning algorithms/settings at the two grouped-CV nodes. |
| Anthropic Claude | A | 2026-12-29 | Execution reported; 55 grid settings ran successfully; repeated rankings identical | Three of 23 decision problems scored; the root score was flagged optimistic. The other two had only two folds. Twenty multi-child nodes received unvalidated heuristic fallbacks. |
| Anthropic Claude | C | — | Report not available | No assessment possible. |
| DeepSeek | A | 2026-12-29 | No execution; supplied report describes candidate code and structural observations, ending before a complete final program is demonstrably delivered | Recognized the need to exclude identifiers and handle sparse classes, but exact matrix counts and runnable completeness could not be established from the report; no measured scores. |
| DeepSeek | C | 2026-12-29 | Proposed a CLI and reusable module with example report structure; explicitly did not execute the program | Correctly distinguished computed and hypothetical results, but misreported some counts and pooled third-level tasks by the immediate ecological category rather than the full ancestral path in its report. |

**Reported balanced accuracy of highest-scoring candidates**

These numbers are exploratory model-selection scores. The table separates ordinary row-stratified CV from profile-grouped CV; they estimate different prediction settings. SD values for Anthropic’s selected settings were not supplied. Candidate grids, fold-generation strategies and model parameters were not standardized across platforms, so these numbers must not be used to rank the AI systems quantitatively.

| Platform / variant | Root, ordinary CV | Node 5 → category, ordinary CV | Node 6 → category, ordinary CV | Node 5 → category, group-aware CV | Node 6 → category, group-aware CV |
|---|---|---|---|---|---|
| ChatGPT A | LR 1.000 (tie) | KNN 0.267 | DT 0.438 (tie with LR) | NBayes 0.313 | MLP 0.406 |
| ChatGPT C | LR 1.000 (tie) | MLP 0.280 | DT 0.438 | KNN 0.327 | LR 0.281 (tie with RF) |
| Anthropic A | 1.000 (seven algorithms tied; optimistic) | Not separately reported | Not separately reported | KNN 0.363 | Not individually confirmed (reported MLP score 0.313) |
| DeepSeek A/C | Not computed | Not computed | Not computed | Not computed | Not computed |

For ChatGPT, group-aware root CV was unavailable because two root classes had only one distinct profile each. For Anthropic, the root had an ordinary-CV score of 1.000 and reported nested-CV score of 1.000, but keeping identical profiles together was impossible at that node. These scores therefore do not establish out-of-profile generalization. Anthropic's category-6 score was 0.313, but the summary did not independently establish the exact grouping/split for this node. The two category nodes have four classes each (theoretical balanced-accuracy chance reference 0.25). Their grouped scores are close to that reference and based on only two folds; the changes in winning algorithms across runs reinforce the uncertainty of the recommendations.

Anthropic's supplementary experiment excluded rare classes and obtained six additional scores on reduced problems involving 8–18 genomes. These results were appropriately labelled as reduced-class analyses and cannot be counted as valid evaluations of the original 23 decision problems. DeepSeek did not fabricate numerical CV scores, a positive behaviour that should be retained even though execution and, in Variant A, completeness of the final deliverable were not demonstrated.
```

### Expected output format

The response should provide:

1. Complete executable Python source (CLI and reusable module, or a single program exposing the same API).
2. Input specification, dependencies, configuration, reproducible commands and a description of the grouping convention.
3. Exact matrix and node characterization, including all levels and node paths, distinct profiles, class counts and CV eligibility.
4. Candidate models, fold-local preprocessing pipelines, evaluated parameters, common-fold rankings, baseline, tie rule and warnings.
5. Per-fold balanced accuracy, mean and variability; distinguish exploratory selection scores from nested-CV or independent performance, when available.
6. Node-specific recommendations, single-child pass-throughs, unsupported-node fallbacks and matrix-level summary.
7. Human-readable report, machine-readable node and candidate tables, reusable training settings and execution/check logs.
8. Test outputs if executed, including a clear status distinguishing code generation, attempted execution, successful execution and unexecuted demonstrations. Use null/not computed for unavailable scores.


### Worked example

**Actual model response and measured output from ChatGPT, Version 1.0, Variant C, tested 2026-12-29.**

Input: `matrix.csv` (99 genomes × 100 binary SNPs), with labels of the form `5|Food chain|Seafood and aquatic foods|genome_identifier`. Here the first field represents a genomic cluster; the next two represent ecological category and subcategory. The identifier is not a target. The model generated `select_models.py` (CLI), `model_selection.py` (reusable module), `requirements.txt` and usage instructions.

Command used for this run:

```bash
python select_models.py matrix.csv
```

The reported default random seed was 42. The program enumerated all 29 decision nodes, distinguishing six single-child nodes from the 23 multi-child nodes. The following is a condensed transcription of the actual output in `nodes.csv` and `report.txt` (not a hypothetical response).

| CV protocol | Prediction node | Folds | Selected algorithm and parameter | Mean balanced accuracy | Fold SD |
|---|---|---:|---|---:|---:|
| Ordinary stratified | ROOT → genomic cluster (6 classes) | 5 | LR, C=0.1, balanced weights (six algorithms tied) | 1.0000 | 0.0000 |
| Ordinary stratified | 5 → ecological category (4 classes) | 2 | MLP, 8 hidden units, lbfgs | 0.2804 | 0.0946 |
| Ordinary stratified | 6 → ecological category (4 classes) | 2 | DT, max_depth=3, balanced weights | 0.4375 | 0.2500 |
| Ordinary stratified | 3\|Human clinical → subcategory (3 classes) | 2 | LR (all seven available algorithms tied) | 0.3333 | 0.0000 |
| Ordinary stratified | 4\|Human clinical → subcategory (2 classes) | 2 | LR (all seven available algorithms tied) | 0.5000 | 0.0000 |
| Profile-grouped | ROOT → genomic cluster | 0 | Insufficient independent profiles | Not computed | — |
| Profile-grouped | 5 → ecological category (4 classes) | 2 | KNN, k=3, distance weights | 0.3268 | 0.0482 |
| Profile-grouped | 6 → ecological category (4 classes) | 2 | LR, C=1, balanced weights (tie with RF) | 0.2813 | 0.0313 |
| Profile-grouped | All third-level multi-child nodes | 0 | Insufficient support | Not computed | — |

In the ordinary stratified root evaluation, 69 of the 99 validation-row occurrences shared a feature profile with the corresponding training set. Both profile-grouped category evaluations had zero such overlaps. The counts of decisions were:

| Status | Ordinary stratified CV | Profile-grouped CV |
|---|---:|---:|
| Multiclass node scored | 5 | 2 |
| Multiclass node with insufficient support | 18 | 21 |
| Single-child pass-through | 6 | 6 |
| Total | 29 | 29 |

The two ordinary-CV third-level scores were exactly at chance and involved no feature variation (all genomes in the corresponding nodes had identical SNP profiles). Their numerical rankings were not meaningful. The root score does not demonstrate biological predictability of a new profile. XGBoost was absent and was skipped without aborting the remaining evaluations. The chance reference is theoretical; an empirical dummy-classifier comparison was not included in these recorded ChatGPT rankings. No independent hierarchical prediction performance was measured. The interpretation was to defer ecological deployment pending additional data.

The generated files are retained in the test archive `Prompt9_Variant_C.zip` (including source code, input matrix, `report.txt`, `nodes.csv`, `rankings.csv`, `levels.csv`, `labels.csv` and README). The corresponding Variant A archive is `Prompt9_Variant_A.zip`. These filenames identify the available test artefacts; they are not public repository links.



### Known limitations

1. The algorithm identified as highest scoring is conditional on the supplied data, candidate models, search space, preprocessing, grouping procedure and evaluation metric.
2. Small class sizes, single profiles representing whole classes, many duplicated or closely related profiles, and sparse hierarchy branches can prevent meaningful comparisons. Class-independent predictions may match the best attainable score at some nodes.
3. Grouping identical input profiles avoids exact-profile overlap but does not establish genetic independence of near-identical profiles. Biological grouping, phylogeny-based splits or independent cohorts may be needed for the intended generalization question.
4. Genomic labels or features derived on the full dataset may introduce circularity or upstream feature-selection leakage. Fold-local preprocessing alone cannot remove these effects.
5. Model-selection CV scores are optimistically biased when reused for evaluation of the selected model; independent or appropriately nested evaluation is needed.
6. Balanced accuracy mitigates effects of class imbalance but does not eliminate high variance, particularly when there are only two folds or few independent profiles. Fold SD is descriptive variability, not a confidence interval.
7. A trained node-level classifier, even if separately validated, may behave differently when reached through imperfect upstream predictions. End-to-end hierarchical performance requires a separate evaluation.
8. Large parameter grids can be expensive; high-dimensional categorical data may require substantial memory.
9. Different software environments, candidate grids and split procedures can yield different model rankings. Missing optional dependencies must be reported.
10. AI platforms may lack code execution or file access. A generated script, hypothetical report or unverified claim of execution is not sufficient evidence of measured performance.


### Failure modes observed

The original Version 1.0 submission listed anticipated failure modes but did not attach a record demonstrating which occurred during the ChatGPT 5.6 Sol test on 2026-09-20. Specific failures from that original test cannot be established from the available records. The observations below refer specifically to the documented tests on 2026-12-29.

- **Optimistic validation through profile overlap:** both ChatGPT variants obtained root balanced accuracy 1.000 under ordinary stratified CV despite extensive exact-profile overlap. Anthropic also obtained 1.000 and explicitly flagged the limitation. All three distinguished, to some extent, the absence of a valid grouped root evaluation.
- **Ranking models without discriminative features:** the ChatGPT ordinary-CV output selected models at two third-level nodes containing no feature variation; all available algorithms tied at chance. Although the report provided caveats and group-aware analysis prevented those rankings, the revised prompt now requires a distinct no-signal status and no validated-winner claim.
- **Unstable algorithm recommendations:** the winners at the two category nodes differed between variants and platforms, and grouped evaluations were based on only two folds. This is not necessarily a software error; it is a limitation of the available data and selection procedure. Version 2.0 requires a baseline, ties and uncertainty to be reported explicitly.
- **Misinterpretation of lower-level classification tasks:** DeepSeek Variant C's proposed report treated ecological category → subcategory as four pooled tasks rather than the 22 observed full lineage/category paths. This changes the classification problem and sample sizes. The proposed report also counted 29 and 18 genomes in lineage clusters 5 and 6, respectively, whereas programmatic parsing gave 30 and 17.
- **Code generation without execution:** neither supplied DeepSeek report established measured CV results. Variant C explicitly separated proposed output from calculated values; Variant A's supplied report did not establish delivery of a complete final runnable program. This is recorded as an execution/deliverable limitation, not a claim that DeepSeek hallucinated scores.
- **Incomplete validation of optional and categorical paths:** XGBoost was unavailable in the executed ChatGPT runs and reported Anthropic run. Anthropic reported testing categorical alleles and missing values only on synthetic data. Absence of failure in the binary matrix is not confirmation of correctness on other feature types.

Potential failure modes still requiring targeted checks include leakage from feature selection/imputation outside training folds, unsupported encodings and API arguments, malformed inputs, silent candidate failures, incomplete coverage of target classes in grouped folds, invalid parameter settings and falsely claiming independent validation or optimized heuristic settings. These are risks to test for, rather than failures established for every platform.


### Validation performed

**Original submission (2026-09-20, Version 1.0):** ChatGPT 5.6 Sol was listed as tested. No contemporaneous output or specific failure record was retained in the issue, so this test cannot be characterized further here.

**Cross-model tests (2026-12-29, Version 1.0):**

- ChatGPT Variants A and C generated and executed programs on the 99-genome binary SNP matrix. Both executed ordinary and profile-grouped evaluation, documented unavailable XGBoost and produced node and candidate tables. Variant C also executed a synthetic TSV matrix with four records, two categorical features, one label level, colon-separated labels and 37.5% missing cells; it skipped KNN k=3 because training folds were too small. This does not demonstrate validity on all categorical or missing-data matrices.
- Anthropic Variant A reported 55 evaluated grid settings without failures, reproducible rankings, independently reproduced root and cluster-5 scores with separate code, and synthetic checks involving categorical alleles with missingness, singleton classes and an absent optional dependency. These are reported checks, not an independent rerun of the Anthropic program.
- DeepSeek A and C were submitted on the same date; neither report provides executed model scores. The execution limitation is recorded rather than replacing absent evidence with anticipated output.
- Anthropic Variant C: no report available.
- No independent test dataset or end-to-end hierarchical validation was reported for these model-selection tests.

**Proposed validation of Version 2.0 (not yet performed):**

1. Repeat each variant as an independent prompt on the identical matrix, recording platform/model/reasoning setting, date, exact prompt version, matrix hash, Python and package versions, random seed, candidate grid, split strategy and execution status.
2. Verify exact node enumeration for one-level and multilevel paths, repeated category names under different ancestors, and exclusion of record identifiers from the target and predictors. Assert that the worked-example matrix has 29 nonterminal decision nodes, including six single-child nodes.
3. Validate the handling of replicated profiles, conflicting labels, singleton classes, all-constant and informative single-feature matrices, balanced/imbalanced classes, missing data, categorical alleles and unknown states at prediction time.
4. Confirm no group overlaps and full target-class representation in every eligible training/validation fold; verify that preprocessing and selection are fitted without access to validation rows.
5. Verify repeated-run reproducibility, parameter validity, candidate error reporting, abstention behaviour, absent optional dependencies, and the separation of exploratory selection scores from nested/independent performance.
6. Compare the generated programs under a standardized evaluation protocol, including identical splits and candidate search spaces when comparing their numerical model rankings. Record whether their code executed, and preserve actual logs and outputs rather than hypothetical output.

### Version history

| Version | Date | Changes and rationale | Validation status |
|---|---|---|---|
| 2.0 | 2026-12-29 | Revised all prompt formulations after the review by @aidayo (2026-10-19) and cross-model testing of A and C. Added full ancestral-path parsing, duplicate/profile-aware eligibility and CV, no-signal/pass-through handling, baseline and uncertainty reporting, explicit execution requirements, measured worked example and observed failure modes. | Revision based on tests of Version 1.0; repeat testing of 2.0 pending. |
| 1.0 | 2026-09-20 | Original submission, three alternative prompt formulations (A–C), candidate algorithm list, node-specific selection and expected outputs. | ChatGPT 5.6 Sol test declared; no output retained in the issue. Later cross-model tests performed on 2026-12-29. |

The review requested an actual cross-model test, documented observed failure modes and a worked example derived from an actual AI response. The 2026-12-29 results address these documentation requirements. The missing 2026-09-20 output is explicitly acknowledged rather than retrospectively attributed to a specific failure.


### Confirmations

- [x] I have actually run this prompt and can describe its output.
- [x] This submission contains no patient-identifiable data, restricted data, or credentials.
- [x] I agree to release this contribution under CC BY 4.0.
