### Short title

Debug a bash script produces empty bed file

### Domain

Coding & pipelines

### Organism or data type

Human

### Author — name, affiliation, ORCID

Saifeldeen Elshahawy, University of Cape Town, https://orcid.org/0000-0003-0143-2596

### Models and versions tested

GPT-6 (ChatGpt), sonnet 5.5 medium (Claude AI)

### Date tested (YYYY-MM-DD)

2026-11-25

### Objective

To debug a small error in a bash script that takes a GFF file and genes list in a text File and generates a bed file with genes coordinates. The error is causing an empty BED file with no coordinates

### Biological and computational context

The user is assumed to have a GFF annotation file, and a text file with the genes of interest

### The task

```text
Debug a small error in a bash script {Paste the Script} that takes a GFF file and genes list in a text File and generates a bed file with genes coordinates.
```

### Prompt variants

```text
Variant - A: detailed instructions 
{Paste the Code here}
This code takes a GFF file and a genes list in a text file and outputs a bed file with genes coordinates. The output is empty file. check for the bug in this code and fix it
```

### Cross-model comparison

```text
Variant - A: 
- sonnet 5.5 medium (Claude AI):
Sonnet model detected the exact bug and fixed it. it suggested to add an assignment parameter at the end of the script to allow the output to be stored in the BED file

- GPT-6 (ChatGpt):
It generated a modified script, but it failed to check for the possible bug inside the script. It has one failure mode detected as this script didn't produce an output
```

### Expected output format

A BED file with the genes coordinates

### Worked example

**Sonnet 5.5 medium (Claude AI):**

```
The bug is that the awk output never goes into the file. You write the header to "$out.bed", but the awk block prints to stdout, so the file only ever gets the header line (or looks empty if you only checked the file for data). The awk command needs >> "$out.bed" after its closing quote:

bash
zcat -f "$GFFFile" | awk -F'\t' -v OFS='\t' -v genesfile="$GenesList" '
...
}' >> "$out.bed"

The last lines of the script become:

bash
    for (gi = 1; gi <= ng; gi++) {
        ...
        print txchrom[best], minStart[best], maxEnd[best], g
    }
}' >> "$out.bed"

```
**ChatGpt GPT-6:**

```
The main issue is likely in the filtering conditions: your script assumes that the GFF file contains specific chromosome accession formats and specific attribute names (gene= and transcript_id=). If either differs from the actual GFF structure, all records will be skipped, resulting in an empty BED file.

I also identified a bug in how the transcript list is constructed and split.
1. Issues in the original script
1. Strict chromosome matching: The regex only accepts RefSeq accessions matching NC_0000XX. It skips chromosomes represented as chr1, 1, or other accession formats.
2. GFF attribute parsing: The script assumes that gene= and transcript_id= are always present. It does not account for alternative attribute names.
3. Transcript collection: txs[gene] starts with a leading space, which introduces an empty element when using split().
4. No diagnostic information: The script does not report how many exon records pass each filtering stage, making debugging difficult.
2. Corrected script
I recommend replacing the original script with the following version.

It preserves your original approach:
- Reads a GFF or GFF.GZ file.
- Reads the requested genes from a text file.
- Collects exons belonging to NM_ transcripts.
- Selects the transcript with the highest number of exons for each gene.
- Calculates the complete genomic span of that transcript.
- Generates a BED file.

```


### Known limitations

No limitations Observed with Claude AI. ChatGpt Failed to detect the exact bug, didn't produce the output

### Failure modes observed

No output produced - ChatGPT GPT-6 - 2026-11-25

### Validation performed

The Scripts tested and validated on a GFF file and a genes list file from my own work



- [x] I have actually run this prompt and can describe its output.
- [x] This submission contains no patient-identifiable data, restricted data, or credentials.
- [x] I agree to release this contribution under CC BY 4.0.
