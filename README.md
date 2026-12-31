# ABI AI CoP — Shared Prompt Library for Bioinformatics

A community-authored, citable collection of tested prompts for LLM-assisted
bioinformatics, built by the **ABI Community of Practice on AI for Bioinformatics**.

**Status:** v0.1.0 — released 31 December 2026 · 24 entries

| Entry | Domain | State |
|---|---|---|
| [0001](prompts/0001-nextflow-failing-process-debug.md) Nextflow process debugging | Coding & pipelines | **Tested** — 5 variants x 2 models, 3 failure modes confirmed at runtime |
| [0002](prompts/0002-debug-pandas-keyerror.md) pandas KeyError debugging | Coding & pipelines | **Tested** — 3 variants × 2 models, reproducible fixture, 3 failure modes |
| [0003](prompts/0003-literature-synthesis-table.md) Literature synthesis | Literature & writing | **Tested** |
| [0004](prompts/0004-plasmodium-variant-interpretation.md) *P. falciparum* variant interpretation | Genomics & annotation | **Tested** |
| [0005](prompts/0005-human-milk-bank-studies.md) Summarizing peer-reviewed studies | Literature & writing | **Tested**  |
| [0006](prompts/0006-weakly-supervised-hypothesis-driven-machine-learning-pipelines.md) Hypothesis learning and testing | Coding & pipelines | **Tested**  |
| [0007](prompts/0007-interpreting-stable-SNP-signals-in-rheumatoid-arthritis.md) Interpret stable RA SNP signals | Genomics & annotation | **Tested**  |
| [0008](prompts/0008-using-the-wrong-FastQC-input-format.md) Prompt Variants for NGS QC Script Debugging | Coding & pipelines | **Tested**  |
| [0009](prompts/0009-fixing-Trimmomatic-argument-parsing-errors-in-paired-end-NGS-data.md) Prompt Variants for Trimmomatic Bug Fix | Coding & pipelines | **Tested**  |
| [0010](prompts/0010-automatic-machine-learning-model-and-parameter-selection-for-hierarchical-genomic-classifiers.md) Automatic ML model selection for hierarchical genomic classifiers | Coding & pipelines | **Tested**  |
| [0011](prompts/0011-citation-hunting-does-asking-for-honesty-help-and-does-web-search.md) Citation hunting | Literature & writing | **Tested**  |
| [0012](prompts/0012-explain-code-for-counting-categories-of-treatment-outcome-of-a-hospital-in-simple-language.md) Explain code in simple langage | Literature & writing | **Tested**  |
| [0013](prompts/0013-automatic-core-accessory-genome-pathway-analysis.md) Automatic core/accessory genome and pathway analysis | Coding & pipelines | **Tested**  |
| [0014](prompts/0014-comparing-AI-models-for-scientific-conference-slides-using-HIV-prevention-knowledge-survey-data.md) Comparing AI Models for HIV Prevention Research Slides | Literature & writing | **Tested**  |
| [0015](prompts/0015-reference-list-integrity.md) Reference List Formatting and Error Check | Literature & writing | **Tested**  |
| [0016](prompts/0016-verifying-and-formatting-reference-lists.md) Verify and format a supplied APA 7 reference list | Literature & writing | **Tested**  |
| [0017](prompts/0017-comparison-table-without-invention.md) Evaluation of Table Generation Performance of Published Papers | Literature & writing | **Tested**  |
| [0018](prompts/0018-generate-a-working-Manta-command-for-structural-variant-calling-from-a-BAM.md) Generate a working Manta command for structural variant calling from a BAM | Coding & pipelines | **Tested**  |
| [0019](prompts/0019-building-a-reproducible-RNA-seq-pipeline-using-nextflow-DSL2.md) Develop a Nextflow pipeline for paired-end RNA-seq analysis | Coding & pipelines | **Tested**  |
| [0020](prompts/0020-comparing-ai-generated-automated-tests-for-a-bash-based-bacterial-genome-downloader.md) Test a Bash bacterial genome downloader for reliability | Coding & pipelines | **Tested**  |
| [0021](prompts/0021-debugging-a-real-bioinformatics-script.md) Debug a bash script produces empty bed file | Coding & pipelines | **Tested**  |
| [0022](prompts/0022-comparing-human-and-cassava-WGS-genome-resource-recommendations.md) Compare genome resources for human and cassava WGS | Genomics & annotation | **Tested**  |
| [0023](prompts/0023-check-rsID-variant-annotations-against-Ensembl.md) Check rsID variant annotations from a language model against Ensembl | Genomics & annotation | **Tested**  |
| [0024](prompts/0024-variant-annotation-against-reference-databases.md) Annotate three human rsIDs against GRCh38 | Genomics & annotation | **Tested**  |

The entries are marked tested only after they have been run and the results recorded.

---

## Specificity of the library


1. **Anchored in African biological data.** Pathogen genomics, crop genomics,
   populations underrepresented in reference panels, and workflows written for
   constrained compute. 

2. **Failure modes are the most important content.** Every entry records where the model
   hallucinated, what it silently assumed, and how that was detected.    
   Entry 0001 has two: a Nextflow directive that appears not to exist, and a fix
   that makes a pipeline report success on data that was never there.

3. **Versioned and re-tested.** Every entry is stamped with model, version, and
   date. The library is re-validated annually, so behavioural drift is translated into
   longitudinal data.

## Contributing

A first entry takes about twenty minutes. You need a laptop and access to any LLM, no compute cluster, no funding, no prior AI research experience.

Some entries may go much further, such as running a generated workflow and verifying its output over several days. 

1. Read [`CONTRIBUTING.md`](CONTRIBUTING.md) and the reference entry,
   [`prompts/0001`](prompts/0001-nextflow-failing-process-debug.md).
2. Copy [`PROMPT_TEMPLATE.md`](PROMPT_TEMPLATE.md), or open a
   [new prompt issue](../../issues/new?template=new_prompt.yml) if you prefer a form.
3. Fill every field, including **Failure modes observed**.
4. Submit. Two peers will score it with [`SCORING_SHEET.md`](SCORING_SHEET.md).

Extending an existing entry by adding a variant, or running one on a different model, counts as much as a new entry.

The contributors are named in `CONTRIBUTORS.md` and in the Zenodo record.
The authorship on the resource paper follows [`AUTHORSHIP_CRITERIA.md`](AUTHORSHIP_CRITERIA.md).

## Entry design

Each entry consists of one **task**, several **prompt variants** for it, tested 
across **more than one model**. Holding the task constant and varying the prompt 
isolates the effect of the prompt rather than the effect of the problem. This 
design comes from Saifeldeen Elshahawy's original prompt library, on which this 
repository is built.

## Repository structure

```
prompts/           one file per entry, NNNN-short-title.md
sessions/          working session materials — lead kit and sprint task lists
PROMPT_TEMPLATE.md the entry template 
SCORING_SHEET.md   the five-criterion review rubric
CONTRIBUTING.md    how to submit and how review works
AUTHORSHIP_CRITERIA.md
CONTRIBUTORS.md    running list, updated after every session
CITATION.cff
```

## Domains

| Domain | Lead | Working session |
|---|---|---|
| Literature & writing | Yaa Adutwumwaa Obeng | 29 October 2026 |
| Coding & pipelines | Saifeldeen Elshahawy | 25 November 2026 |
| Genomics & annotation | Chioma Oselu and Musalula Sinkala | 14 December 2026 |

## Licence and citation

Prompts and documentation: **CC BY 4.0**. Cite via `CITATION.cff` or the Zenodo DOI.

## Responsible use

Every entry is a starting point requiring human validation. The outputs may contain
fabricated references, incorrect biological claims, or code that fails silently.
Do not paste sensitive or identifiable data into third-party models. Please see the
data-sovereignty guidance in `CONTRIBUTING.md`. Always declare AI use in the
resulting publications.
