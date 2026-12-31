# ABI AI CoP — Shared Prompt Library for Bioinformatics

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25843995.svg)](https://doi.org/10.5281/zenodo.25843995)

A community-authored, citable collection of tested prompts for LLM-assisted
bioinformatics, built by the **ABI Community of Practice on AI for Bioinformatics**.

**Status:** v0.1.0 — released 31 December 2026 · 24 entries

| Entry | Domain | State |
|---|---|---|
| [0001](prompts/0001-nextflow-failing-process-debug.md) Nextflow process debugging | Coding & pipelines | **Tested** — 5 variants defined, Variant E run on 2 models, 4 failure modes, one confirmed at runtime |
| [0002](prompts/0002-debug-pandas-keyerror.md) pandas KeyError debugging | Coding & pipelines | **Tested** — 3 variants × 2 models, reproducible fixture, 3 failure modes |
| [0003](prompts/0003-literature-synthesis-table.md) Literature synthesis | Literature & writing | **Tested** — 1 variant × 2 models, three published papers as input, 2 failure modes |
| [0004](prompts/0004-plasmodium-variant-interpretation.md) *P. falciparum* resistance-marker interpretation | Genomics & annotation | **Tested** — 2 variants × 2 models, synthetic variant table, 5 failure modes, every identifier resolved |
| [0005](prompts/0005-human-milk-bank-studies.md) Summarizing peer-reviewed studies | Literature & writing | **Tested** — 2 variants × 3 models, two testing dates, 5 failure modes |
| [0006](prompts/0006-weakly-supervised-hypothesis-driven-machine-learning-pipelines.md) Hypothesis learning and testing | Coding & pipelines | **Tested, v2.0** — 5 variants defined, A and C run on 3 models, 7 failure modes, reference values re-computed |
| [0007](prompts/0007-interpreting-stable-SNP-signals-in-rheumatoid-arthritis.md) Interpret stable RA SNP signals | Genomics & annotation | **Tested** — 3 variants defined, Variant 2 run on 2 models, 2 failure modes |
| [0008](prompts/0008-using-the-wrong-FastQC-input-format.md) Prompt variants for NGS QC script debugging | Coding & pipelines | **Tested** — 5 variants × 2 models, no failure modes observed |
| [0009](prompts/0009-fixing-Trimmomatic-argument-parsing-errors-in-paired-end-NGS-data.md) Prompt variants for Trimmomatic bug fix | Coding & pipelines | **Tested** — 5 variants × 2 models, 1 failure mode |
| [0010](prompts/0010-automatic-machine-learning-model-and-parameter-selection-for-hierarchical-genomic-classifiers.md) Automatic ML model selection for hierarchical genomic classifiers | Coding & pipelines | **Tested, v2.0** — 3 variants defined, A and C run on 3 models, 6 failure modes |
| [0011](prompts/0011-citation-hunting-does-asking-for-honesty-help-and-does-web-search.md) Citation hunting | Literature & writing | **Tested** — 5 variants on 1 model, web search off and on as the variable, 7 failure modes |
| [0012](prompts/0012-explain-code-for-counting-categories-of-treatment-outcome-of-a-hospital-in-simple-language.md) Explain code in simple language | Literature & writing | **Tested** — 3 variants defined, Variant A run on 2 models, 2 failure modes |
| [0013](prompts/0013-automatic-core-accessory-genome-pathway-analysis.md) Automatic core/accessory genome and pathway analysis | Coding & pipelines | **Tested, v2.0** — 3 variants defined, A and B run on 2 models, 5 failure modes plus source inspection; no final biological result reached |
| [0014](prompts/0014-comparing-AI-models-for-scientific-conference-slides-using-HIV-prevention-knowledge-survey-data.md) Comparing AI models for HIV prevention research slides | Literature & writing | **Tested** — 2 variants × 2 models, 4 failure modes, four PowerPoint files checksummed |
| [0015](prompts/0015-reference-list-integrity.md) Reference list formatting and error check | Literature & writing | **Tested** — 2 variants × 2 models, six errors seeded into the input, 1 failure mode |
| [0016](prompts/0016-verifying-and-formatting-reference-lists.md) Verify and format a supplied APA 7 reference list | Literature & writing | **Tested** — 1 variant × 2 models, two testing dates fifteen months apart, 4 failure modes |
| [0017](prompts/0017-comparison-table-without-invention.md) Evaluation of table generation performance | Literature & writing | **Tested** — 2 variants × 2 models, three published papers as input, 1 failure mode |
| [0018](prompts/0018-generate-a-working-Manta-command-for-structural-variant-calling-from-a-BAM.md) Generate a working Manta command for structural variant calling | Coding & pipelines | **Tested** — 2 variants × 2 models, web search on, 5 failure modes; runtime check outstanding |
| [0019](prompts/0019-building-a-reproducible-RNA-seq-pipeline-using-nextflow-DSL2.md) Develop a Nextflow pipeline for paired-end RNA-seq analysis | Coding & pipelines | **Tested** — 3 variants defined, Variant B run on 2 models with real data, QC stage verified at runtime, packaging defects traced line by line |
| [0020](prompts/0020-comparing-ai-generated-automated-tests-for-a-bash-based-bacterial-genome-downloader.md) Test a Bash bacterial genome downloader for reliability | Coding & pipelines | **Tested** — 2 variants × 2 models, web search off, 2 model failure modes, 5 defects found in the script under test |
| [0021](prompts/0021-debugging-a-real-bioinformatics-script.md) Debug a Bash script producing an empty BED file | Coding & pipelines | **Tested** — 1 variant × 2 models, 1 failure mode |
| [0022](prompts/0022-comparing-human-and-cassava-WGS-genome-resource-recommendations.md) Compare genome resources for human and cassava WGS | Genomics & annotation | **Tested** — 2 organism conditions × 2 models, web search off, 3 failure modes, every named resource counted |
| [0023](prompts/0023-check-rsID-variant-annotations-against-Ensembl.md) Check rsID variant annotations against Ensembl | Genomics & annotation | **Tested** — 3 variants × 2 models, web search off, ground truth verified by hand and by API, 9 failure modes |
| [0024](prompts/0024-variant-annotation-against-reference-databases.md) Annotate three human rsIDs against GRCh38 | Genomics & annotation | **Tested** — 2 variants × 2 models, web search on, 3 failure modes, one not reproduced on repeat |

The entries are marked tested only after they have been run and the results recorded.
Entries 0023 and 0024 address the same task independently, on different models and by
different contributors.

---

## Specificity of the library

1. **Anchored in African biological data.** Pathogen genomics, crop genomics,
   populations underrepresented in reference panels, and workflows written for
   constrained compute.

2. **Failure modes are the most important content.** Every entry records where the model
   went wrong and how that was detected, or records that nothing was found.
   Entry 0001 has four, among them a Nextflow directive that does not exist, and a fix
   that makes a pipeline report success on data that was never there.

3. **Versioned and re-tested.** Every entry is stamped with model, version, and
   date. Entries are re-tested as models change, so behavioural drift is translated into
   longitudinal data. Entries 0006, 0010 and 0013 are at version 2.0; entry 0016 was run
   fifteen months apart on two model generations.

## Contributing

A first entry takes about twenty minutes. You need a laptop and access to any LLM — no
compute cluster, no funding, no prior AI research experience.

Some entries go much further, such as running a generated workflow and verifying its
output over several days. 

1. Read [`CONTRIBUTING.md`](CONTRIBUTING.md) and the reference entry,
   [`prompts/0001`](prompts/0001-nextflow-failing-process-debug.md).
2. Copy [`PROMPT_TEMPLATE.md`](PROMPT_TEMPLATE.md), or open a
   [new prompt issue](../../issues/new?template=new_prompt.yml) if you prefer a form.
3. Fill every field, including **Failure modes observed** and the web search state.
4. Submit. Two peers will score it with [`SCORING_SHEET.md`](SCORING_SHEET.md).

Extending an existing entry by adding a variant, or running one on a different model, counts as much as a new entry.

The contributors are named in `CONTRIBUTORS.md` and in the Zenodo record.
The authorship on the resource paper follows [`AUTHORSHIP_CRITERIA.md`](AUTHORSHIP_CRITERIA.md).

## Entry design

Each entry consists of one **task**, one or more **prompt variants** for it, tested
across **more than one model** — or across settings of one model where the setting is
itself the variable under test, as in entry 0011. Holding the task constant and varying
the prompt isolates the effect of the prompt rather than the effect of the problem. This
design comes from Saifeldeen Elshahawy's original prompt library, on which this
repository is built.

## Repository structure

```
prompts/           one file per entry, NNNN-short-title.md
fixtures/          input data referenced by entries
sessions/          working session materials — lead kit and sprint task lists
PROMPT_TEMPLATE.md the entry template
SCORING_SHEET.md   the five-criterion review rubric
CONTRIBUTING.md    how to submit and how review works
AUTHORSHIP_CRITERIA.md
CONTRIBUTORS.md    running list, updated after every session
CITATION.cff
```

## Domains

| Domain | Lead | Working session | Entries in v0.1.0 |
|---|---|---|---:|
| Literature & writing | Yaa Adutwumwaa Obeng | 29 October 2026 | 8 |
| Coding & pipelines | Saifeldeen Elshahawy | 25 November 2026 | 11 |
| Genomics & annotation | Chioma Oselu and Musalula Sinkala | 14 December 2026 | 5 |

## Licence and citation

Prompts and documentation: **CC BY 4.0**.

Elshahawy S, El-Tony Y, Fadlelmola FM, Hassan AMA, Obeng YA, Oselu CO, Reva O,
Rockson PA, Sinkala M, Ubokobong E, Ouangraoua A. *ABI AI CoP Shared Prompt Library
for Bioinformatics* (v0.1.0). Zenodo, 2026.
[10.5281/zenodo.25843995](https://doi.org/10.5281/zenodo.25843995)

Cite the version DOI above for v0.1.0, or the concept DOI on the Zenodo record to cite
the library in general. `CITATION.cff` carries the same metadata in machine-readable form.

## Responsible use

Every entry is a starting point requiring human validation. The outputs may contain
fabricated references, incorrect biological claims, or code that fails silently.
Do not paste sensitive or identifiable data into third-party models. Please see the
data-sovereignty guidance in `CONTRIBUTING.md`. Always declare AI use in the
resulting publications.
