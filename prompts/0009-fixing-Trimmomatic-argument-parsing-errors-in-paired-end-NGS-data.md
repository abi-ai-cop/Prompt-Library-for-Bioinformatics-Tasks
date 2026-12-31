### Short title

Prompt Variants for Trimmomatic Bug Fix

### Domain

Coding & pipelines

### Organism or data type

 -Any organism
 -In this entry,  SARS-CoV-2 (WGS) sample was used.

### Author — name, affiliation, ORCID
Yossra El-Tony,, Department of Biology, College of Science, University of Bahrain, Sakhir, Kingdom of Bahrain,,, https://orcid.org/0009-0004-2668-1649

### Models and versions tested

Gemini 3.6 Flash and Claude Sonnet 5

### Date tested (YYYY-MM-DD)

2026-09-17 and 2026-09-18

### Objective

This exercise demonstrates how prompt framing influences an LLM's response depth, structure, and audience-fit while fixing the same bug in an NGS Trimmomatic workflow.

### Biological and computational context

**Input data:** Paired-end (PE) FASTQ files from any organism.
Here, it is a SARS-CoV-2 whole-genome sequencing (WGS) sample:

- ERR5743893_1.fastq.gz (R1/forward reads)
- ERR5743893_2.fastq.gz (R2/reverse reads)

[ERR5743893_1.fastq.gz](https://github.com/user-attachments/files/32397437/ERR5743893_1.fastq.gz)
[ERR5743893_2.fastq.gz](https://github.com/user-attachments/files/32397436/ERR5743893_2.fastq.gz)


### The task

```text
The task:

Given a single failing Bash script from an NGS pipeline, trimming step, identify all execution errors, explain their root causes, and produce a corrected version — with the instruction wording varied across 5 prompt framings (Variants A–E) while the input script stays fixed, isolating the effect of framing on the LLM's response.

Failing script:

#!/bin/bash
#Step 2: Trimming
trimmomatic SE -phred33 \
  ERR5743893_1.fastq.gz ERR5743893_2.fastq.gz \
  ERR5743893_1_paired.fastq.gz ERR5743893_1_unpaired.fastq.gz \
  ERR5743893_2_paired.fastq.gz ERR5743893_2_unpaired.fastq.gz \
  SLIDINGWINDOW:4:33 MINLEN:50
		
		
Reference input files:

ERR5743893_1.fastq.gz, ERR5743893_2.fastq.gz —-- PE reads.


Major observed error (block execution):

1. Mode mismatch (SE vs PE). It should PE
 
Minor issues (Not execution-blocking errors):

1. Using stringent trimming threshold: SLIDINGWINDOW:4:33
2. Missing ILLUMINACLIP
3. Lack of input/output validation
4. Missing logging
5. No verification
```

### Prompt variants

```text
Variant A: Basic debugging:

This part of NGS pipeline, related to trimming generates an error during execution. Identify the
issue, explain why it happens, and provide a corrected version of the code.

{{PASTE CODE HERE}}


================================

Variant B: Domain Expert Perspective:

You are an expert bioinformatics workflow engineer,  specialized in NGS pipeline. Analyze the following part of workflow, identify execution errors, explain the root cause, and rewrite the workflow following best practices for reproducibility.

{{PASTE CODE HERE}}

================================

Variant C: Teaching style:

Explain this part of NGS pipeline error step-by-step as if teaching a beginner bioinformatics
student. Show what causes the problem and how to fix it.

{{PASTE CODE HERE}}

================================

Variant D: Production-level optimization:

Review the following part of NGS pipeline for errors, robustness, and production-readiness. Improve the code by adding proper input validation, error
handling, and cleaner workflow structure.

{{PASTE CODE HERE}}

================================

Variant E: Minimal fix only:

Fix the error in this part of NGS pipeline with the smallest possible code modification and explain the change briefly.

{{PASTE CODE HERE}}
```

### Cross-model comparison

```text
Variant A (Basic debugging):

Overall, both responses correctly identify that paired-end files were mistakenly processed using SE mode and provide the correct PE replacement. However, Gemini 3.6 Flash delivers a more concise, point-by-point response, whereas Claude Sonnet 5 provides a more detailed explanation.

+++++++++++++++++++++++++++++++++++++

Variant B (Domain Expert Perspective):

Both models correctly identify the SE-versus-PE mismatch and provide the appropriate PE-based correction. However, Claude Sonnet 5 is clearly stronger because it not only explains the actual failure mechanism but also incorporates workflow-engineering best practices, including input validation, mate-pair consistency checks, configurable parameters, logging, output verification, fail-fast error handling, and consistent naming conventions. These additions make the workflow more robust, reproducible, and production-ready. In contrast, Gemini 3.6 Flash primarily focuses on correcting the command and adding basic error handling, while incorrectly treating SLIDINGWINDOW:4:33 as an execution-related issue, even though the suitability of this threshold depends on the specific dataset and quality requirements rather than causing the observed execution error.

+++++++++++++++++++++++++++++++++++++

Variant C (Teaching style):

Both models correctly explain that paired-end reads were mistakenly processed using SE mode and provide the correct PE-based command. However, Claude Sonnet 5 is the stronger teaching-oriented response because it walks a beginner through the debugging process step-by-step, showing exactly how Trimmomatic interprets each argument, where the parsing fails, and why the error occurs. In contrast, Gemini 3.6 Flash provides a correct but comparatively more superficial explanation of the mode mismatch and the proper paired-end syntax, making it less effective as a teaching response.

+++++++++++++++++++++++++++++++++++++

Variant D (Production-level optimization):

Both models correctly identify the SE-versus-PE mismatch and provide a corrected PE-based implementation. However, Claude Sonnet 5 is clearly superior because it approaches the task from a production-engineering perspective, incorporating configuration management, comprehensive input validation, structured logging, fail-fast execution, parameterization, idempotency safeguards, tool availability checks, output verification, and workflow extensibility. These enhancements directly address the prompt's focus on robustness, maintainability, and production readiness. In contrast, Gemini 3.6 Flash primarily improves the command through basic input/output validation and additional trimming recommendations, such as quality-threshold tuning and adapter trimming, which are workflow optimizations rather than core production-readiness requirements.


+++++++++++++++++++++++++++++++++++++

Variant E (Minimal fix only):

Both models are correct and apply the required one-word fix (SE → PE).
```

Summary of comparison:

<img width="258" height="218" alt="Comparison" src="https://github.com/user-attachments/assets/4c469add-b8f6-480b-b95c-978a57f32d80" />

### Expected output format

 In the case of correct PE mode, Trimmomatic produces four files:
1. ERR5743893_1_paired.fastq.gz ==> Forward reads that survived trimming and still have their mates
2. ERR5743893_1_unpaired.fastq.gz ==> Forward reads whose mate was discarded
3. ERR5743893_2_paired.fastq.gz ==> Reverse reads that survived trimming and still have their mates
4. ERR5743893_2_unpaired.fastq.gz ==> Reverse reads whose mate was discarded


### Worked example

Claude Sonnet 5 link
https://claude.ai/share/5f423751-8a96-415d-9d20-4141313b902b

Gemini 3.6 Flash is attached

[Entry 2- Gemini Version.pdf](https://github.com/user-attachments/files/32398768/Entry.2-.Gemini.Version.pdf)

### Known limitations

1. Limited model benchmark, as the entry has been run across five variants (A–E) on two models only, representing a very narrow test suite. This limits statistical confidence and makes it difficult to generalize the findings across diverse real-world datasets.

2. Lack of HPC and container testing.

3. The behaviour on long NGS pipelines is untested.

### Failure modes observed
Variant B was incorrectly interpreted by the Gemini model. The parameter SLIDINGWINDOW:4:33 was flagged as an execution-related error and described as a non-standard or corrupted quality score. However, this parameter is a valid Trimmomatic trimming option specifying a sliding window of four bases and a quality threshold of 33. Therefore, its classification as an execution-related fault represents a model misinterpretation.


### Validation performed

The original failure was reproduced on:

 GNU bash, version 3.2.57(1)-release (x86_64-apple-darwin23), local Terminal
Copyright (C) 2007 Free Software Foundation, Inc.

### Confirmations

- [x] I have actually run this prompt and can describe its output.
- [x] This submission contains no patient-identifiable data, restricted data, or credentials.
- [x] I agree to release this contribution under CC BY 4.0.
