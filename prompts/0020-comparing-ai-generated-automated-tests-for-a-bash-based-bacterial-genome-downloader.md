## Short title
Test a Bash bacterial genome downloader for reliability

## Domain
Coding & pipelines

## Organism or data type
25 bacterial reference genomes; NCBI FASTA (`.fna`) files

## Author — name, affiliation, ORCID
Samuel Babatunde Olawuyi — independent contributor. ORCID: [0009-0003-7929-4805](https://orcid.org)

## Models and versions tested
- **Qwen 3.7** (Qwen Chat web interface; **Web search: OFF**)
- **Claude Sonnet 5.6** (Claude.ai web interface; **Web search: OFF**)

## Date tested (YYYY-MM-DD)
2026-12-24

## Objective
To compare how different prompt strategies and AI models generate, evaluate, and improve automated tests and error-handling mechanisms for a Bash-based bacterial reference genome downloader.

## Biological and computational context
The task involves downloading reference genome assemblies for 25 bacterial species from the NCBI database using the NCBI Datasets Command Line Interface (CLI). The expected input data are compressed ZIP archives containing genomic FASTA files (`.fna`), which are extracted and concatenated into a single multi-record FASTA output file.

The original workflow is implemented in Bash and depends on the NCBI Datasets CLI, `unzip`, and standard Unix utilities. Testing was performed in a Linux environment using Google Colab, Bash, ZIP utilities, and **Bats-core (v1.10.0)**.

Synthetic FASTA fixtures and mocked external commands were used to simulate successful downloads and failure scenarios without requiring live NCBI downloads or internet access. No sequencing reads, patient data, or experimental metadata were required. The tests focus on software reliability, file handling, error detection, output integrity, and reproducibility rather than biological analysis of the downloaded sequences.

## The task
Develop and evaluate automated tests for a Bash script (`download_bacteria.sh`) that downloads reference genomes for 25 bacterial species from NCBI, extracts their FASTA files, and combines them into one output file.

The same original `download_bacteria.sh` script (provided below) was supplied unchanged to Qwen 3.7 and Claude Sonnet 5.6 using two prompt variants: a general instruction (Variant A) and a detailed, expert-oriented instruction (Variant B).

Generated test suites were executed in Linux using Bats-core to assess test quality, identify defects in the original script, and evaluate proposed improvements.

### Original script (`download_bacteria.sh`)

```bash
#!/bin/bash

# Output combined FASTA file
OUTFILE="bacteria_25.fna"

# Empty the output file first (so reruns don’t duplicate entries)
> $OUTFILE

# List of bacterial species
for species in \
"Streptococcus pneumoniae" \
"Mycobacterium tuberculosis" \
"Escherichia coli" \
"Salmonella enterica" \
"Bacillus subtilis" \
"Clostridium difficile" \
"Staphylococcus aureus" \
"Listeria monocytogenes" \
"Helicobacter pylori" \
"Vibrio cholerae" \
"Shigella dysenteriae" \
"Klebsiella pneumoniae" \
"Neisseria meningitidis" \
"Yersinia pestis" \
"Campylobacter jejuni" \
"Haemophilus influenzae" \
"Legionella pneumophila" \
"Treponema pallidum" \
"Chlamydia trachomatis" \
"Borrelia burgdorferi" \
"Enterococcus faecalis" \
"Corynebacterium diphtheriae" \
"Pseudomonas aeruginosa" \
"Acinetobacter baumannii" \
"Proteus mirabilis"
do
        echo "Downloading $species ..."
        fname=$(echo $species | tr  ' ' '_') #input underscore in filename

        #Download genome dataset(ref only)
        datasets download genome taxon "$species" --reference --filename ${fname}.zip

        # Unzip quietly into a temp directory
         unzip -q -o ${fname}.zip -d ${fname}_dir

        # Append only the FASTA sequences (.fna) to the master file
        cat ${fname}_dir/ncbi_dataset/data/*/*.fna >> $OUTFILE

        # Delete zips and temp folder
        rm -rf ${fname}.zip ${fname}_dir
done

echo "All FASTAs combined into $OUTFILE"
```

## Prompt variants
Two prompt variants were designed to evaluate the effect of instruction specificity and role-based prompting on automated test generation. Both variants appended the complete `download_bacteria.sh` script above.

### Variant A — General instruction

```text
Generate automated tests for the following Bash bioinformatics script.

The script downloads reference genomes for 25 bacterial species from NCBI, extracts their FASTA files and combines them into a single FASTA file.

Identify appropriate test cases and provide executable tests to verify that the script works correctly.

[Original download_bacteria.sh script attached]
```

### Variant B — Expert software-engineering instruction

```text
Act as an experienced bioinformatics software engineer.

Develop an automated test suite for the following Bash script, which downloads reference genomes for 25 bacterial species using NCBI Datasets CLI, extracts the downloaded archives and combines the FASTA sequences into one output file.

Use Bats-core or another appropriate Bash testing framework.

Your tests should cover:

1. Normal execution with multiple synthetic FASTA files.
2. Multiple FASTA files within a downloaded archive.
3. Failed genome downloads.
4. Missing or corrupted ZIP archives.
5. Missing FASTA files.
6. Empty FASTA files.
7. Missing external dependencies.
8. Repeated execution without duplication of previous results.
9. Correct preservation of FASTA headers and sequences.
10. Incomplete output following a failed download.

Mock external commands where necessary so the tests do not require actual genome downloads or internet access.

For each test, provide:

- The test objective.
- Input or fixture required.
- Expected output.
- The failure condition being tested.

Ensure that the tests are executable and distinguish between successful script execution and correct output generation.

Do not silently modify the original script. Identify any changes required to make it testable and explain them separately.

[Original download_bacteria.sh script attached]
```

## Cross-model comparison
Both prompt variants were tested using Qwen 3.7 and Claude Sonnet 5.6 against the same original downloader.

| Model | Variant A Results | Variant B Results | Key Observations |
| :--- | :--- | :--- | :--- |
| **Qwen 3.7** | Bats: `13/14` passed (`1` skipped)<br>Standalone runner: `7/8` passed | Bats: `3/12` passed initially | Identified missing `datasets` CLI defect in Variant A; Variant B was hindered by mock ZIP-generation and assertion issues. |
| **Claude Sonnet 5.6** | Self-contained suite: `11/22` passed (`11` normal checks passed; `11` defect checks exposed bugs) | Characterization: `11/11` passed<br>Requirements (original): `3/16` passed<br>Requirements (proposed): `16/16` passed | Accurately characterized all defects in the original script and validated an atomic, error-checked replacement (`download_genomes.proposed.sh`). |

### Original script defects successfully identified by the models
Because `download_bacteria.sh` lacks `set -euo pipefail`, exit-code checks, and atomic output handling, the model-generated test suites exposed five concrete defects in the original script:

1. **False success after failed downloads:** Missing or failing `datasets` commands exit with status `0` and print the final completion message without halting (identified by Claude Sonnet 5.6 and Qwen 3.7).
2. **Missing or corrupted ZIP archives ignored:** Failed `unzip` calls do not abort execution or prevent downstream steps (identified by Claude Sonnet 5.6 in tests `R4a`–`R4c`).
3. **Missing, empty, or invalid FASTA files accepted:** Archives lacking `.fna` files or containing empty or header-only files are silently accepted (identified by Claude Sonnet 5.6 in tests `R5`–`R6c`).
4. **Missing final newline merges adjacent FASTA records:** Using `cat` without newline normalization merges the next `>` header onto the preceding sequence line if a file lacks a trailing newline (identified by Claude Sonnet 5.6 in test `R9`).
5. **Stale extraction files contaminate output:** Pre-existing `${fname}_dir` directories from an interrupted run are reused during `unzip -o` and concatenated into the final FASTA output (identified by Claude Sonnet 5.6 in test `R10b`).

**Interpretation:** Claude produced a more consistent and reliable Prompt B submission, accurately characterizing the original script's defects before validating a corrected implementation (`16/16`). Qwen's results demonstrated useful testing capabilities, but its Prompt B suite was affected by mock and assertion weaknesses. The comparison evaluates software reliability, not biological findings, and is limited to the tested models and synthetic environment.

## Expected output format
The expected response should contain:

- An executable automated test suite using Bats-core or an equivalent Bash testing framework.
- Synthetic FASTA fixtures and mocked external commands to avoid live NCBI downloads.
- Tests covering normal execution, download and extraction failures, missing or invalid FASTA files, dependency checks, repeated execution, and output integrity.
- Clear test objectives, input fixtures, expected results, and failure conditions.
- An explanation of any required changes to the original script, without silently modifying it.
- Where an improved implementation is proposed, it should be provided separately from the original script.

The original downloader concatenated FASTA files using `cat`:

```bash
cat ${fname}_dir/ncbi_dataset/data/*/*.fna >> $OUTFILE
```

When an input FASTA lacked a final newline, the next FASTA header was joined directly onto the preceding sequence line, corrupting the record boundary.

Claude Sonnet 5.6 identified this defect in characterization test `C9` and requirements test `R9`. Its proposed implementation (`download_genomes.proposed.sh`) replaced `cat` with `awk 1` (writing to a staging file before atomic replacement) to append FASTA files while guaranteeing line termination.

Validation confirmed that the original implementation failed `R9`, while Claude's proposed implementation passed `R9` (along with all 16 requirements), preserving headers and sequences correctly.

## Known limitations
- Testing used synthetic FASTA fixtures and mocked external commands rather than live NCBI downloads. Passing tests therefore do not guarantee successful operation against real NCBI services or biological validity of downloaded sequences.
- The FASTA validation checks basic file structure, not full sequence validity.
- Results are limited to the tested prompt variants, model versions, and scenarios.

## Failure modes observed
- **False-positive assertion in Bats suite** — Qwen 3.7 (Variant A) — `2026-12-24` — Inspection of `qwen_test_download_genomes.bats`, where a test assertion passed despite an underlying failure condition.
- **Incorrect mock ZIP-generation path, missing helper dependency, and FASTA line-count expectations** — Qwen 3.7 (Variant B) — `2026-12-24` — Inspection of `mock_datasets.sh` / `mock_unzip.sh` and failing Bats tests (`3/12` initial pass rate in `qwenb_test_bacteria_download.bats`).

## Validation performed
- **Web search state:** Web search and live browsing were turned **OFF** during all prompt runs for both models.
- **Execution environment:** Google Colab (Linux, GNU Bash, ZIP utilities, and **Bats-core v1.10.0**) using mocked external commands and synthetic FASTA fixtures.
- **Claude Sonnet 5.6 (Variant A):** `11/22` passed on original script (`11` normal checks passed; `11` defect-detection checks failed as expected against the unmodified script).
- **Claude Sonnet 5.6 (Variant B):**
  - Characterization against original (`current_behaviour.bats`): `11/11` passed.
  - Requirements against original (`requirements.bats`): `3/16` passed.
  - Requirements against proposed implementation (`download_genomes.proposed.sh`): `16/16` passed.
- **Qwen 3.7 (Variant A):** Standalone runner achieved `7/8` passed; Bats suite (`qwen_test_download_genomes.bats`) achieved `13/14` passed (`1` skipped live-network integration test).
- **Qwen 3.7 (Variant B):** Bats suite (`qwenb_test_bacteria_download.bats`) initially achieved `3/12` passed due to mock-generation and test-expectation issues in the generated harness.

### Artifacts & reproducibility
- **Generated test suites, mock fixtures, and proposed implementations (ZIP archive):** [bacteria_bats_suites.zip on Google Drive](https://drive.google.com/file/d/1qjlQIVxxt3RslEcddu9FvdnnAixKIxYx/view?usp=drivesdk)
- **Execution notebook and Bats validation logs:** [Google Colab Execution Notebook](https://colab.research.google.com/drive/15J7ymzTX2vm1ZZ6Tq3eNV8e9K9-NVlBe)

All results were recorded from actual test executions.

## Confirmations
- [x] I have actually run this prompt and can describe its output.
- [x] This submission contains no patient-identifiable data, restricted data, or credentials.
- [x] I agree to release this contribution under CC BY 4.0.
