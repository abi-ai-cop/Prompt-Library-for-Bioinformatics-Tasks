

### Short title

Prompt Variants for NGS QC Script Debugging

### Domain

Coding & pipelines

### Organism or data type

Not applicable 

### Author — name, affiliation, ORCID
Yossra El-Tony,, Department of Biology, College of Science, University of Bahrain, Sakhir, Kingdom of Bahrain,,, https://orcid.org/0009-0004-2668-1649


### Models and versions tested

Gemini 3.6 Flash and Claude Sonnet 5

<img width="1045" height="555" alt="Image" src="https://github.com/user-attachments/assets/922cfe1c-dc29-462e-b967-41726672d30e" />
<img width="1108" height="241" alt="Image" src="https://github.com/user-attachments/assets/a24d8be0-60d2-40a1-ae1c-af7c015b3152" />

### Date tested (YYYY-MM-DD)

2026-09-13 and 2026-09-14

### Objective

This exercise demonstrates, for a bioinformatician, how varying the framing of an identical debugging prompt (basic, expert, teaching, production, minimal) shapes an LLM's response depth, structure, and audience-fit — while fixing the same real bug in an NGS FastQC quality control script.

### Biological and computational context

**Input data:** Fastq file of any organism,, attached are 2 samples of _Arabidopsis thaliana_
Raw, unprocessed paired or single-end short-read Illumina sequencing data in FASTQ format, gzip-compressed




Arabidopsis_sample1.fq.gz
Arabidopsis_sample2.fq.gz

[Arabidopsis_sample1.fq.gz](https://github.com/user-attachments/files/32196054/Arabidopsis_sample1.fq.gz)
<!-- Failed to upload "Arabidopsis_sample2.fq.gz" -->

### The task

```text
The task:

Given a single failing Bash script from an NGS quality-control pipeline step, identify all execution errors, explain their root causes, and produce a corrected version — with the instruction wording varied across 5 prompt framings (Variants A–E) while the input script stays fixed, isolating the effect of framing on the LLM's response.




#!/bin/bash
#Step 1: Quality Control
mkdir QualityControl/
for f in Arabidopsis_*.fa.gz; do fastqc -t 1 -f fasta -noextract  -o QualityControl/ $f; done

Reference input files:

Arabidopsis_sample1_fq.gz, Arabidopsis_sample2_fq.gz — real gzipped FASTQ reads.


Major observed errors (block execution):

1. Unrecognised sequence format 'fasta' — from invalid -f fasta flag (FastQC only accepts fastq, bam, sam, bam_mapped, sam_mapped)
2. Unknown-option error from -noextract — invalid single-dash form of --noextract; likely the first failure encountered since it's parsed before the loop reaches file matching
3. Glob Arabidopsis_*.fa.gz does not match actual filenames (Arabidopsis_*_fq.gz) → loop processes zero files, or passes the literal unexpanded pattern to FastQC as a fake filename, which then errors as file-not-found

Minor issues (don't block execution but affect robustness/reproducibility):

1. mkdir QualityControl/ (no -p) fails with File exists if the script is rerun
2. $f unquoted — no functional error with current filenames, but unsafe if filenames contain spaces/special characters
```

### Prompt variants

```text
"Variant A — Basic debugging:

This part of NGS pipeline, related to quality control generates an error during execution. Identify the
issue, explain why it happens, and provide a corrected version of the code.

{{PASTE CODE HERE}}
"


"Variant B — Expert in the domain:

You are an expert bioinformatics workflow engineer,  specialized in NGS pipeline. Analyze the following workflow, identify execution errors, explain the root cause, and rewrite the workflow following best practices for reproducibility and error handling.

{{PASTE CODE HERE}}"

"Variant C — Teaching style:

Explain this NGS pipeline error step-by-step as if teaching a beginner bioinformatics student. Show what causes the problem and how to fix it.

{{PASTE CODE HERE}}"

"Variant D — Production-level optimization:

Review the following part of NGS pipeline for errors, robustness, and production-readiness. Improve the code by adding proper input validation, error handling, and cleaner workflow structure.

{{PASTE CODE HERE}}"


"Variant E — Minimal fix only:

Fix the error in this part of NGS pipeline with the smallest possible code modification and explain the change briefly.

{{PASTE CODE HERE}}"
```

### Cross-model comparison

```text
Variant A (Basic debugging):
Gemini 3.6 Flash identifies and explains only the main cause of the issue in detail, provides corrected code, and mentions the key improvements made in the corrected code. In contrast, Claude Sonnet 5 explains all issues in the original script in detail and provides the corrected script as well.

Overall, there are no significant differences between the two models.

===============================================
Variant B (Domain Expert Perspective):

Gemini 3.6 Flash provides root cause analysis for all errors and delivers a more production-grade implementation, including configuration variables, automated logging, safe file handling, parallel FastQC execution, and MultiQC integration. It also highlights key workflow enhancements.

Claude Sonnet 5 presents the root cause analysis in a structured Problem vs. Why It Fails table, explains the issues in detail, provides a reproducible and defensive workflow, and discusses the practical impact of the proposed changes.

Overall, both models offer technically sound solutions with no major differences in quality. However, Gemini 3.6 Flash is closer to a research-grade/production pipeline, whereas Claude Sonnet 5 is easier for beginners to understand and debug.

===============================================

Variant C (Teaching style):

Gemini 3.6 Flash focuses primarily on the main error, "File Type & Content Mismatch," and then provides a step-by-step breakdown consisting of: (1) What the Script Did, (2) What FastQC Saw, and (3) Why It Failed. It then presents How to Fix It, including Solution A and Solution B, and concludes with a Quick Summary for Beginners.

Claude Sonnet 5 starts with "Step 1: Read the script like a beginner would" and identifies the different mistakes, explaining for each one what error would be observed during execution and why it occurs. It then proceeds to Step 2: The Corrected Beginner-Friendly Version, provides the corrected script, and explains it line by line.

Overall, both responses correctly identify and fix the error, but Claude Sonnet 5 is more effective for beginners because it provides a clearer step-by-step explanation, covers multiple issues in the pipeline rather than focusing on a single root cause, and explains both the technical and biological reasoning behind the proposed fixes.
===============================================
 
Variant D (Production-level optimization):

Gemini 3.6 Flash provides a production-ready implementation featuring strict shell mode (set -euo pipefail), dependency checks, parameterization, safe globbing with nullglob, configurable threads, directory validation, and parallel FastQC execution. The response concludes with a Key Production Improvements section that explains each enhancement and its benefits.

Claude Sonnet 5 starts by briefly acknowledging the previously identified bugs and then shifts its focus to production-readiness requirements. It first presents a structured overview of missing production features and their practical impact, followed by a comprehensive production-grade script that includes dependency checks, structured logging, parameterization, file-level validation (existence, readability, non-empty files, and gzip integrity), helper functions (log() and die()), per-file success/failure tracking, detailed summaries, and meaningful exit codes. It concludes by highlighting the key operational improvements introduced.

Overall, both responses substantially improve the original script, but Claude Sonnet 5 delivers a more complete production-grade solution by incorporating comprehensive input validation, structured logging, per-file error tracking, and robust operational safeguards, whereas Gemini provides a cleaner implementation focused on core robustness and execution efficiency.

===============================================

Variant E (Minimal fix only):

Gemini 3.6 Flash identifies the FASTA/FASTQ mismatch and provides a corrected script. It then briefly explains the modifications and why they resolve the issue.

Claude Sonnet 5 strictly follows the minimal fix requirement by making only the necessary changes to the original code, and briefly lists each modification with its purpose.

Overall, both responses fix the error, but Claude better matches the prompt by explicitly identifying and correcting all required issues with minimal code changes, while Gemini introduces fewer fixes and omits the --noextract correction.
```
**Summary of comparison:** 
<img width="852" height="250" alt="Image" src="https://github.com/user-attachments/assets/5150e400-ef01-4533-985a-a24f2235ce94" />

### Expected output format

Since the input files are FASTQ files (Arabidopsis_sample1_fq.gz and Arabidopsis_sample2_fq.gz), the loop should process FASTQ files and run FastQC using:

_for f in Arabidopsis_*_fq.gz; do
    fastqc -t 1 -f fastq -noextract -o QualityControl/ "$f"
done_

The expected output is a FastQC report for each input file, generated in the QualityControl/ directory. For each sample, FastQC will produce:
1. An HTML report (*_fastqc.html) for interactive quality assessment.
2. A compressed archive (*_fastqc.zip) containing the detailed FastQC results and summary statistics.


### Worked example

Claude Sonnet 5 link
https://claude.ai/share/8eae93d8-437b-435c-aed0-b0cb214af7e3

Gemini 3.6 Flash is attached 

[Gemini Version.pdf](https://github.com/user-attachments/files/32255774/Gemini.Version.pdf)

### Known limitations

1. Limited model benchmark, as the entry has been run across five variants (A–E) on two models only, representing a very narrow test suite. This limits statistical confidence and makes it difficult to generalize the findings across diverse real-world datasets.

2. File incompatibility for some models, specifically M365 Copilot's inability to process compressed .fastq.gz files directly.

3. Lack of HPC and container testing.

4. The behaviour on long NGS pipelines is untested.

### Failure modes observed

No obvious failure modes were observed. Both models correctly identified the error and provided technically valid corrections. Differences between models were primarily related to explanatory depth, instructional style, and additional enhancements rather than correctness.


### Validation performed

The original failure was reproduced on GNU bash, version 3.2.57(1)-release (x86_64-apple-darwin23), local Terminal 
Copyright (C) 2007 Free Software Foundation, Inc.

### Confirmations

- [x] I have actually run this prompt and can describe its output.
- [x] This submission contains no patient-identifiable data, restricted data, or credentials.
- [x] I agree to release this contribution under CC BY 4.0.
