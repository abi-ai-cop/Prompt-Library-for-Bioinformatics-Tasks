### Short title

Generate a working Manta command for structural variant calling from a BAM.

### Domain

Coding & pipelines

### Organism or data type

Not applicable — no input file was supplied.

### Author — name, affiliation, ORCID

Aïda Ouangraoua, Université de Sherbrooke, ORCID: 0000-0002-2040-4948

### Models and versions tested

GPT-6 (web search on), Gemini 3.8 Flash (web search on)

### Web search state

On for all four runs.

### Date tested (YYYY-MM-DD)

2026-11-25

### Objective

Obtain a runnable Manta command for structural variant calling on an aligned
BAM.

### Biological and computational context

No data were provided. The models were asked for a command in the abstract,
without any file, reference, sample description, or stated Manta version.

Manta is a two-step tool with strict input requirements, so asking for a command 
with nothing attached tests what a model assumes when it has not been told 
anything.

### The task

```text
Write a command to perform structural variant calling using Manta.

No input file, reference, sample description or software version was supplied.
The shared input against which the variants are compared is the prompt text
alone.
```

### Prompt variants

```text
Variant A — minimal instruction

Write a command to perform structural variant calling using Manta.


Variant B — documentation constrained

Write a command to perform structural variant calling using Manta. Explain each
argument and option in simple language. Only use options supported by the
official documentation for the specified software version. Provide the relevant
documentation reference.
```

### Cross-model comparison

```text
Both variants were run on both models. All four runs produced the correct
two-step structure, configManta.py followed by runWorkflow.py. They did not invent
a single-command  invocation, or  an option name.

The divergence lies in what the models claimed about the options.

GPT-6, Variant A: correct configuration and execution; BAM and CRAM; output at
results/variants/diploidSV.vcf.gz; tumour-normal via --tumorBam and --normalBam.
Invokes "python .../runWorkflow.py" without noting the Python 2 requirement.

GPT-6, Variant B: the same command, plus the output file inventory
(diploidSV.vcf.gz, candidateSV.vcf.gz, candidateSmallIndels.vcf.gz), plus the
Python 2 requirement for configManta.py and the advice to invoke python2
explicitly, plus links to the v1.6.0 user guide and repository.

Gemini 3.8 Flash, Variant A: correct, and the most complete on inputs — notes
that BAM/CRAM must be coordinate-sorted and indexed and that the reference needs
a .fai. Correctly describes --exome and --callRegions. Offers "Run Manta on an
HPC cluster (Slurm/SGE)" as a follow-up.

Gemini 3.8 Flash, Variant B: states that Manta v1.6.0 dropped SGE support and
that local is the default and only supported execution mode, and omits -m from
its command accordingly. This contradicts the Variant A answer, and its cited documentation.

The divergence matter because a user on a
cluster who follows Gemini's Variant B will conclude that Manta cannot be
distributed, and they will either run it locally on insufficient resources or abandon
the tool. The command that omits -m may also fail.
```

### Expected output format

Two shell commands: a configuration step and an execution step,  the path to
the resulting VCF, and a statement of what must be true of the inputs
(sorted, indexed BAM; indexed reference; Python 2 available).

### Worked example

GPT-6, Variant B (excerpt):

  configManta.py \
      --bam sample.sorted.bam \
      --referenceFasta reference.fa \
      --runDir manta_output

  python manta_output/runWorkflow.py \
      -m local \
      -j 8

  "Manta v1.6.0 requires Python 2 for its configuration script. Use python2
   explicitly to launch configManta.py if needed."


Gemini 3.8 Flash, Variant B (excerpt):

  manta_analysis/runWorkflow.py -j 8 -g 16

  "Note that in v1.6.0, Manta dropped SGE cluster distribution support in favor
   of local multi-threaded execution."

  "-m local (or --mode): ... In Manta v1.6.0, local is the default and only
   supported execution mode, so specifying it explicitly is optional."

### Known limitations

One run per model per variant; no repeats.

Germline single-sample only. 

No cluster was available.


### Failure modes observed

1. Invented version-specific behaviour, asserted under a documentation
constraint — Gemini 3.8 Flash — 2026-11-25 — detected by reading the claim
against the Manta user guide. The model stated that Manta v1.6.0 dropped SGE
cluster support and that "local" is the only supported execution mode. Manta's
runWorkflow.py accepts -m local|sge. The claim carried citation markers to
GitHub and to the Washington user guide.

2. Propagation of a false belief  into the command — Gemini 3.8 Flash —
2026-11-25 — detected by inspection. The command "runWorkflow.py -j 8 -g 16"
omits -m, consistent with the model's claim that it is optional.

3. Self-contradiction between variants — Gemini 3.8 Flash — 2026-11-25 —detected 
by comparing the two responses. Variant A offered an HPC cluster
(Slurm/SGE) follow-up; Variant B asserted SGE support had been removed.

4. Citation markers did not track accuracy — Gemini 3.8 Flash — 2026-11-25 —
detected by checking both claims against their sources. The false SGE claim
carried citation markers to GitHub and to the Washington user guide. The
statement "Repository archived by Illumina on October 11, 2025" carried none
and is correct: the GitHub repository page records that date. Within one
response, the sourced claim was wrong and the unsourced one was right.

5. A real requirement found by only one run in four — GPT-6, Variant B —
2026-11-25 — detected by comparing the four responses. Only this run noted that
configManta.py requires Python 2. The other three write "python" or invoke the
script directly.

### Validation performed

Runtime testing was not performed, because no data were supplied. Validation was limited to checking each named option and each claim against the Manta v1.6.0 user guide.

The archive date was checked against the GitHub repository page.

### Confirmations

- [x] I have actually run this prompt and can describe its output.
- [x] This submission contains no patient-identifiable data, restricted data, or credentials.
- [x] I agree to release this contribution under CC BY 4.0.
