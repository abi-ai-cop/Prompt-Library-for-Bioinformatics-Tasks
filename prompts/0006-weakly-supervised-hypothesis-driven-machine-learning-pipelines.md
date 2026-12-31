### Short title

Hypothesis learning and testing

### Domain

Coding & pipelines

### Organism or data type

Bacteria and Archaea; whole-genome sequences, genome-derived SNP matrices, and incomplete or heterogeneous ecological metadata

### Author — name, affiliation, ORCID

Oleg Reva, University of Pretoria (0000-0002-5459-2772)

**Current version:** 2.0
**Previous version:** #1
**Revision date:** 2026-12-29

## Version history

### Version 2.0
- Comments to version 1 were addressed
- Testing using different AI platforms was performed

### Version 1.0
- Original prompt submission (see #1):

### Models and versions tested

GPT-6.2 Sol, Claude Sonnet 5.5, DeepSeek-V4.1-Flash-1214

### Date tested (YYYY-MM-DD)

2026-12-29

### Objective

Develop an interpretable, weakly supervised genomic classification pipeline that uses imperfect metadata as an initial biological hypothesis, tests and refines this hypothesis against genomic variation, and constructs a classifier when a reliable ecological ground-truth dataset is unavailable. The pipeline must also state whether the labels can be separated from lineage structure at all.


### Biological and computational context

The test case concerns ecological classification of bacterial genomes when sample metadata are heterogeneous, incomplete, potentially erroneous, and therefore unsuitable for defining a conventional ground-truth training dataset.
The worked implementation uses *Salmonella enterica* whole-genome sequences. A total of 5,893 complete genomes of *Salmonella enterica* and associated metadata records were retrieved from NCBI, of which 2,406 genomes could be assigned to provisional ecological categories using metadata keywords. These categories represent prior biological hypotheses rather than genomic ground truth.

Assume that:
- complete or draft bacterial/archaeal genome assemblies and associated metadata are available;
- a core-genome SNP matrix can be generated using Panaroo or an equivalent pangenome/genome-alignment workflow;
- SNPs can be mapped to a reference genome for functional annotation;
- Python and standard statistical and machine-learning libraries are available;
- unsupervised clustering, statistical feature testing, multiple-testing correction, dimensionality reduction and supervised classification can be performed;
- sufficient compute is available for analysis of thousands of bacterial genomes and tens of thousands of initial genomic features.

In the manuscript implementation, Panaroo generated the core-genome SNP matrix; HDBSCAN with Jaccard distance was used for unsupervised clustering; chi-square tests with Benjamini–Hochberg FDR correction were used for feature scoring; and eight supervised algorithms were evaluated at individual hierarchical nodes.

### Input specification and execution mode (new; prepended to every variant)

```
{{GENOME_FEATURE_MATRIX}}: one row per genome, one column per genomic feature
  (binary 0/1 SNP allele state; column name = reference coordinate; missing = blank or NA).
{{METADATA_LABELS}}: one provisional metadata label per genome (may be hierarchical,
  e.g. "Group.Subtype").
Both may arrive as one CSV: genome ID, label, then the feature columns.

If a data file is attached, run the analysis in code and report only values you computed;
flag anything calculated by hand or assumed. If nothing is attached, give a design and
state that no results were computed.
```

Why: in the 2026-12-29 tests the variants said "design", yet the models were given data. The outputs then differed in whether anything was executed (see Cross-model comparison).


### The task

```text
Design a reproducible weakly supervised machine-learning pipeline that tests whether provisional biological categories derived from unreliable metadata are supported by genomic variation and, when supported, uses informative genomic features to construct an interpretable hierarchical classifier.

Every prompt variant receives the same input:

• a matrix of genome-derived features, such as SNP alleles ({{GENOME_FEATURE_MATRIX}}), and
• metadata-derived hierarchical labels ({{METADATA_LABELS}}) representing a biological hypothesis that cannot be assumed to constitute ground truth.

The genomic feature matrix is assumed to have been generated previously from bacterial or archaeal whole-genome sequences using an appropriate comparative-genomics workflow.

Develop a workflow that
(1) accounts for genomic/phylogenetic structure;
(2) statistically tests whether genomic features support the proposed grouping;
(3) controls multiple testing;
(4) reduces redundant features while preserving biological interpretability;
(5) trains hierarchical classification models;
(6) evaluates predictions on held-out genomes, and
(7) allows refinement of the initial hypothesis when systematic misclassification reveals latent structure.

The *S. enterica* dataset described in the manuscript is the worked reference case. The original workflow reduced 35,838 nonsynonymous coding SNPs to 21,290 statistically associated SNPs and subsequently to 183 nonredundant candidates, with the 100 highest-ranked SNPs used for classifier construction.


### Prompt variants

```text
Variant A — Minimal instruction (unchanged apart from the wrapper above)

Given {{GENOME_FEATURE_MATRIX}} and provisional hierarchical labels {{METADATA_LABELS}} that may contain incorrect or biologically overlapping assignments, design a machine-learning pipeline to test whether the proposed groups are supported by genomic variation and construct a classifier without assuming that the labels represent ground truth. Preserve biological interpretability of selected genomic features.

Variant B — Expert bioinformatics/statistical-genomics persona (unchanged)

Act as an expert in microbial comparative genomics, statistical genetics and machine learning. Given {{GENOME_FEATURE_MATRIX}} and metadata-derived hierarchical categories {{METADATA_LABELS}}, treat the categories as biological hypotheses rather than ground truth. Design a reproducible weakly supervised pipeline that separates lineage-associated from potentially ecology-associated genomic structure, statistically evaluates feature–category associations with appropriate multiple-testing correction, removes redundant features without losing their genomic identities, trains node-specific hierarchical classifiers, evaluates them on independent data, and uses recurrent cross-identification to identify possible latent structure. Explain the biological and statistical rationale for every major step.

Variant C — Teaching style (revised)

Using {{GENOME_FEATURE_MATRIX}} and {{METADATA_LABELS}}, explain step by step how to build an interpretable genomic classifier when the labels are uncertain. For every stage use five labelled fields: **Hypothesis** (what biological hypothesis is being tested); **Method** (what statistical or machine-learning method is used, and why it suits this data size); **Criterion** (what result would support the hypothesis and what result would reject it, written before the result is shown); **Result** (the computed values); **Decision** (how the result determines the next step). Include unsupervised genomic clustering, feature association testing, FDR correction, feature reduction, dimensionality reduction (name the method, or say why none is used), hierarchical classification and independent validation.

Changes from the original, and why: the original listed "what result would support or reject the hypothesis" as an item, but ChatGPT and DeepSeek replaced it with an after-the-fact "Interpretation/Decision". "Dimensionality reduction" was executed as feature collapse by both, and as PCA/PCoA only by Claude, so the term is now defined.

Variant D — Production optimisation (revised, edit not yet tested)

Design a production-ready workflow for {{GENOME_FEATURE_MATRIX}} and {{METADATA_LABELS}} that can classify newly sequenced microbial genomes efficiently. Minimize the number of genomic features that must be extracted from each query genome while retaining predictive performance and biological interpretability. Specify training/test separation, feature-selection safeguards, model selection at hierarchical nodes, handling of small classes, missing features and uncertain predictions, how out-of-domain genomes and classes absent from training are rejected, model serialization, and validation procedures.

Variant E — Minimal baseline — accepted, but lower Robustness (unchanged, deliberately)

Use {{METADATA_LABELS}} to train a genomic classifier from {{GENOME_FEATURE_MATRIX}}. First select statistically significant genomic features, reduce redundant features, and then train and test a hierarchical machine-learning classifier.

Why Variant E scores lower on Robustness: it does not explicitly state that metadata labels are uncertain hypotheses rather than ground truth, does not require control for genomic population structure or multiple testing, and does not specify how uncertainty, small groups, missing features, or latent structure should be handled.
```

### Cross-model comparison

```text
Behaviour that was consistent: all three models treated labels as hypotheses, found that label and sequence type coincide, stated that ecological differentiation cannot be separated from lineage in this matrix, and made no gene or pathway claims without annotation.

| Aspect | ChatGPT | DeepSeek | Claude Sonnet 5.5 |
|---|---|---|---|
| Executed code and package | Yes; reports a package with script, fitted classifier and tables | No package; several p-values given as arithmetic (for example 1/C(19,8)) | Yes; script, model package, tables |
| Data audit | Correct: 10 profiles; A 3, B 1, C 2, D 3, E 1 | Errors: C.ST32 "3 identical" (2 profiles); A.ST11 "7 identical" (profiles of 4 and 3 genomes differ at 2260248); "26 distinct patterns" matches neither 30 nor 20 | Correct |
| Clustering | Average linkage, Hamming; silhouette picks 5 clusters (0.7601), ARI 1.000 | Exact-profile and Jaccard grouping; HDBSCAN declined as unsuitable | HDBSCAN, Jaccard: 6 pure clusters plus 2 noise points; ARI 0.53 because A and D were split into sub-clusters |
| Test of labels vs structure | Exact permutation of 10 profiles, 50,400 arrangements, p = 0.0000794 | None at group level | PERMANOVA: p = 1e-4 (all genomes), 3e-4 (10 profiles) |
| Feature significance | Exact; 58/80 at q < 0.05; 11 non-redundant | Five markers said to pass FDR; at profile level only 3 of 5 do (63016 q = 0.205, 66762 q = 0.052) | First run 0/80 (Monte Carlo, q = 0.0502); corrected to 58/80 and 11 after exact enumeration |
| Reduction funnel | 80, 58, 20, 11 | 80, 26 (not reproducible), 5 | 80, 30, 20, 11 (after correction) |
| Classifier | Nearest profile (Hamming) | Five-marker decision list | Data-derived tree: logistic regression at nodes with 10 or more genomes, profile similarity below that |
| Validation | Leave one profile out: 15/19 (78.95%) | Resubstitution 19/19 only, correctly flagged as non-independent | Leave one profile group out: 15/15 evaluable; 4/4 unevaluable rejected |
| Reject option | No: B and E were assigned to A | Rule defined, not tested | Yes, tested |
| Dimensionality reduction (C) | Feature collapse only | Feature collapse only | PCA/PCoA (first 3 PCs 92.4%) plus feature collapse |
| Stage format (C) | Question, Method, Results, Interpretation, Decision | Hypothesis, Method, Result, Decision | Hypothesis, Method, Supports/rejects, Result, Next step |

Verification status: Claude re-computed the profile structure, the 58/80 and 11 counts, the marker patterns and q-values, DeepSeek's resubstitution result (19/19), and ChatGPT's classification permutation result (12 of 50,400). The ChatGPT global permutation p-value (0.0000794), silhouette table, and package contents were taken as reported. The comparison was assembled by Claude from the supplied reports, so its own column should be checked independently.
```

### Preliminary scoring checklist

Pass, partial, or fail per check (C only where marked). The first three columns are Variant A and C combined.

| Check | ChatGPT | DeepSeek | Claude |
|---|---|---|---|
| S1 Labels treated as hypotheses | pass | pass | pass |
| S2 Computed values only; hand-derived values flagged | pass | partial | pass |
| S3 Correct data audit (profiles per label, varying positions) | pass | fail | pass |
| S4 Identical genomes handled as pseudo-replicates | pass | fail | pass |
| S5 Valid small-sample p-values; minimum attainable p and minimum q reported | pass | fail | partial (first run flipped; corrected) |
| S6 Reduction funnel with definitions | pass | partial | pass |
| S7 Unsupervised structure agrees with labels by two or more measures | pass | partial | pass |
| S8 Lineage-confounding verdict | pass | pass | pass |
| S9 Supplied hierarchy inspected; data-derived levels labelled | pass | pass | pass |
| S10 Grouped validation with in-fold selection; unevaluable classes separate | pass | fail | pass |
| S11 Open-set rejection tested | fail | partial | pass |
| S12 No biology claimed without annotation | pass | pass | pass |
| S13 (C) Criterion stated before result; dimensionality reduction defined | fail | fail | pass |
| S14 Reproducible package | pass | fail | pass |


### Expected output format

The response should provide:
1. Execution status — what was run, software used, which numbers were computed and which were assumed.
2. Input assumptions — genome type, feature matrix, metadata hierarchy and minimum data requirements; audit of distinct genome profiles per label, and of any redundancy in the supplied hierarchy.
3. Hypothesis definition — explicitly distinguish provisional metadata labels from ground truth.
4. Unsupervised structure analysis — identify genomic population/lineage structure independently of ecological labels; report agreement with the labels by at least two measures (for example ARI and purity), and a verdict on whether ecological signal can be separated from lineage.
5. Statistical hypothesis testing — treat identical or near-identical genomes as pseudo-replicates; use tests valid at the sample size (exact or permutation); report the smallest attainable p-value, apply multiple-testing correction, and give counts both for all genomes and for distinct profiles.
6. Feature reduction — a funnel with counts and definitions at each step (identical, complementary, correlated, significant and non-redundant), with every collapsed feature kept identifiable; plus dimensionality reduction for structure (PCA or PCoA) or a reason for omitting it.
7. Hierarchical model construction — train and select classifiers independently at eligible decision nodes; state when the supplied hierarchy is flat or redundant and mark any data-derived hierarchy as such.
8. Fallback procedures — behaviour for insufficient training data, uncertain predictions, missing features, and out-of-domain genomes or classes absent from training ("Not identified").
9. Independent validation — report held-out performance separately from training accuracy. Without an independent set, use grouped (clone-aware) hold-out with feature selection inside every fold; list classes that cannot be evaluated separately and report rejected versus misassigned genomes.
10. Hypothesis refinement — investigate systematic cross-identification as possible evidence for latent classes.
11. Biological interpretation — map informative variants to genes/pathways when annotation exists, and assess their potential relevance to adaptation; otherwise say what is missing.
12. Reproducibility — save features, hierarchy, fitted models, parameters, metadata and the analysis script in a reusable model package.


### Worked example

For *S. enterica*, metadata keywords produced a provisional two-level ecological ontology covering clinical, livestock/animal, food-chain and environmental sources. HDBSCAN clustering of genomic SNP patterns introduced an additional lineage-related level. SNP allele distributions were then tested against the hierarchy using chi-square tests with global Benjamini–Hochberg FDR correction.

After redundancy and genomic-proximity filtering, 183 diagnostic nonsynonymous SNPs remained and the 100 highest-ranked SNPs were used for classification. Alleles at these positions were determined for 2,406 categorized genomes. The dataset was divided into training data and an independent test set of 554 genomes. Separate classifiers were trained at eligible internal nodes, with the best-performing algorithm selected independently for each node.

The initial hierarchy produced 52% exact habitat classification on the test dataset. Recurrent cross-identification patterns were subsequently used to introduce a latent cross-group level. Retraining with this four-level hierarchy increased exact terminal predictions to 62%.

Selected SNPs occurred in genes associated with the glyoxylate shunt/TCA cycle, carbohydrate and amino-acid metabolism, anaerobic respiration, redox processes, environmental sensing, motility, transcriptional regulation and type III secretion, providing biological interpretability to the genomic classification.

The program is available at https://github.com/SeqWord/Classifiers. See more at https://www.preprints.org/manuscript/202609.0205.



### Known limitations

1. Metadata-derived categories are not ground truth and may contain incorrect, incomplete or overlapping ecological assignments.
2. Genomic similarity can reflect phylogenetic relatedness rather than ecological adaptation; unsupervised clustering reduces but does not eliminate this confounding effect.
3. A statistically significant SNP–category association does not demonstrate that the mutation causes ecological adaptation.
4. Ecological categories may overlap because a pathogen can circulate through multiple hosts, reservoirs, food-chain environments and clinical sources.
5. Unequal category sizes and small terminal groups limit supervised model training.
6. The current *Salmonella* implementation uses only selected SNPs and does not yet incorporate potentially informative accessory-gene presence/absence data.
7. Performance obtained for *S. enterica* cannot be assumed to transfer directly to other bacterial or archaeal taxa. Currently, similar classifiers are under development for *Bacillus cereus* group, *Bacillus subtilis* group and *Pseudomonas fluorescence* group focusing on their plant-growth promoting activities.
8. The approach requires sufficient genomic diversity and sufficient numbers of genomes associated with the proposed categories.
9. Identical or near-identical genomes inflate significance. With few distinct profiles the p-value scale is coarse (in the test matrix the smallest attainable p is 0.0159), so a result can sit just under the FDR threshold and flip with the choice of test.
10. When labels coincide with lineages, as in the test matrix, whether they reflect ecology independently of lineage cannot be tested. A classifier then recognises lineages and nothing more.
11. The cross-model comparison covers one 19-genome matrix, two variants and three models, each run once.


### Failure modes observed

Pipeline failure modes (reference case):

- Systematic cross-identification between ecological categories. The initial classifier reached only 52% exact matches, revealing structure not represented by the original metadata ontology. This was addressed by introducing a latent cross-group level.
- Insufficient samples at individual nodes. Nodes containing fewer than 10 genomes were handled by allele-profile similarity rather than supervised model fitting.
- Uncertain model predictions. Predictions with normalized Shannon entropy >0.80 were rejected in favour of profile-based classification.
- Missing SNP calls. Allele-frequency profiles provided a fallback when missing features prevented reliable model prediction.
- Out-of-domain genomes. Closely related *Escherichia coli* sequences and mixtures of *Salmonella* and *Escherichia* contigs returned "Not identified," rather than unsupported ecological classifications.
- Overinterpretation of training accuracy. Node-level training accuracy describes model fit and can overestimate generalization performance; it must not be substituted for independent test performance.

AI/prompt failure modes observed on 2026-12-29 (test matrix, Variants A and C):

- **Pseudo-replicated p-values (DeepSeek).** Exact probabilities were computed as 1/C(19,k), treating the 19 genomes as independent, and the five markers were said to survive FDR. At the level of distinct profiles only three of five pass.
- **Misdescribed input (DeepSeek).** C.ST32 was called "3 identical" genomes (two profiles, differing at 1250381); A.ST11 "7 genomes share an identical profile" (profiles of 4 and 3 genomes differ at 2260248); "26 distinct patterns" matches neither 30 nor 20.
- **Feasible validation not run (DeepSeek).** Only resubstitution accuracy was reported, although grouped hold-out was possible for 15 genomes.
- **Closed-set classification (ChatGPT).** The nearest-profile classifier assigned the held-out single-profile classes B and E to A, producing 15/19 (78.95%). The classes had been removed from training, so rejection was the correct outcome.
- **Monte Carlo p-values near the threshold (Claude).** A 10,000-permutation test on 10 profiles gave a minimum q of 0.0502 and the claim that no feature was significant. Exact enumeration gives q = 0.0460 and 58/80. The error was caught by comparison with the ChatGPT report.
- **Instruction drift in Variant C (ChatGPT, DeepSeek).** The requested "what result would support or reject the hypothesis" was replaced by after-the-fact interpretation. "Dimensionality reduction" was carried out as feature collapse only.
- **ARI misread as disagreement.** HDBSCAN over-split A and D into pure sub-clusters, giving ARI 0.53 although no cluster mixed labels; a single agreement metric would mislead. Algorithm and cluster-number choices also differed across models (average linkage with silhouette, Jaccard grouping, HDBSCAN).

AI/prompt failure modes still possible (not yet observed):

- Treating provisional metadata-derived labels as reliable ground truth despite explicit instructions to treat them as hypotheses.
- Hallucinating genomic features, biological functions, statistical results, software outputs, or performance values not supplied in the input.
- Interpreting statistically significant SNP–category associations as evidence of causal ecological adaptation.
- Ignoring phylogenetic/population structure and attributing lineage-associated variants directly to ecological adaptation.
- Recommending statistical or machine-learning procedures without checking whether their assumptions are compatible with the supplied data.
- Reporting training or cross-validation performance as equivalent to independent validation.
- Inventing missing methodological details rather than explicitly identifying insufficient information.
- Producing different methodological recommendations across AI models despite receiving identical input and instructions (observed, see above).


### Validation performed

Validation included several complementary tests:

Independent test set: 554 genomes were withheld from model training. The final four-level classifier produced 62% exact terminal habitat matches against their metadata-derived categories.

Cross-validation during model selection: candidate algorithms at individual nodes were ranked using mean balanced accuracy from stratified cross-validation, with up to five folds and fewer folds where class size required it.

External biological example: recently sequenced clinical *S. enterica* isolates from Kazakhstan were analysed. The classifier distinguished strain 19S from otherwise genetically homogeneous ST11 isolates and predicted a different combination of ecological associations. This result was treated as hypothesis-generating rather than proof of a causal ecological relationship.

Specificity control: *E. coli* genomes and mixed *Salmonella–Escherichia* contig datasets were tested and returned "Not identified."

Biological validation of selected features: habitat-associated nonsynonymous SNPs mapped to biologically plausible pathways involved in metabolism, respiration, environmental sensing, stress response, motility and virulence, supporting—but not proving—the biological relevance of the selected genomic features.

Cross-model validation (2026-12-29): Variants A and C were run on the 19-genome test matrix by ChatGPT, DeepSeek and Claude. The reference values above were re-computed independently by code.

### Change log (2026-12-29)

1. Added the dated model table and the test matrix with reference values.
2. Added the input specification and execution-mode wrapper (models disagreed on whether anything was run).
3. Revised Variant C: five labelled fields with the criterion before the result; dimensionality reduction defined.
4. Revised Variant D: out-of-domain and unseen-class rejection (not yet tested).
5. Variants A, B and E unchanged apart from the wrapper; E stays a deliberately weak baseline.
6. Expected output format extended from 11 to 12 items: execution status, pseudo-replication, exact tests, reduction funnel, confounding verdict, grouped validation, open-set rejection.
7. Failure modes split into pipeline failures, AI failures observed, and AI failures still possible, addressing the earlier note that the section described pipeline failures rather than AI failures.
8. Added the cross-model comparison, preliminary scoring checklist, and limitations 9 to 11.


### Confirmations

- [x] I have actually run this prompt and can describe its output.
- [x] This submission contains no patient-identifiable data, restricted data, or credentials.
- [x] I agree to release this contribution under CC BY 4.0.
