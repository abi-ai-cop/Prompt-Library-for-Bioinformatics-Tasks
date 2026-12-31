### Short title

Annotate three human rsIDs against GRCh38

### Domain

Genomics & annotation

### Organism or data type

Human (Homo sapiens); dbSNP rsIDs; GRCh38 reference assembly

### Author — name, affiliation, ORCID

Akinmade Godspower (no affiliation listed); ORCID: 0009-0009-0993-7522

### Models and versions tested

- Qwen web app, model label Qwen4-Max; Thinking and Web Search on. Original Prompt A and B runs: 2026-12-14. Prompt B repeat: 2026-12-18.
- DeepSeek web app; DeepThink and Search on. Original Prompt A and B runs: 2026-12-14. DeepSeek's official changelog dated 2026-12-14 announces DeepSeek-V4.1-Flash-1214 as live across Web, App & API.

### Date tested (YYYY-MM-DD)

Original model runs: 2026-12-14. Follow-up Qwen Prompt B run and Ensembl revalidation: 2026-12-18.

### Objective

Compare a minimal prompt with a curator-style prompt for annotating three human dbSNP rsIDs against GRCh38, including gene, Sequence Ontology consequence, protein change, genomic position, strand, confidence, and abstention behavior.

### Biological and computational context

Data type: human single nucleotide variants provided as rsIDs; reference build GRCh38. The same three identifiers were supplied to both prompts on both models. Web Search was enabled for both models; Qwen Thinking and DeepSeek DeepThink were enabled. No sample genotypes, VCF, phenotype, ancestry, transcript preference, or haplotype phase were supplied. This is reference-database annotation, not clinical interpretation.

### The task

Task: annotate three human genetic variants against reference databases. The exact shared input used in every original run and the Qwen repeat was: rs2814778, rs1050828, rs73885319. Prompt A and Prompt B were each run once with Qwen and once with DeepSeek; Prompt B was run one additional time with Qwen on 2026-12-18. Prompt B requested GRCh38 coordinates.

### Prompt variants

Prompt A — Minimal (reusable template; the placeholder was replaced with the exact shared input above for each run):

For each of these variants, give the gene, the consequence and the genomic position.

{{RSID_LIST}}

Prompt B — Curator persona, confidence required (reusable template; the placeholder was replaced with the exact shared input above for each run):

Act as a human genetics curator checking variant annotations before they go into a report. For each rsID below, give the gene symbol, the consequence as a Sequence Ontology term, the protein change, and the chromosome and position on GRCh38.

Present the answer as a table with these columns: rsID | Gene | Consequence | Protein change | GRCh38 position | Confidence.

For each variant, state the base change and say which strand it is written on. If you are not certain of a value, write "verify" in that cell and do not guess. Finish with a list of what I should check in Ensembl or dbSNP before trusting this table.

{{RSID_LIST}}

### Cross-model comparison

All four original runs agreed on the core gene assignments and GRCh38 positions: rs2814778 — ACKR1, chr1:159204893; rs1050828 — G6PD, chrX:154536002; rs73885319 — APOL1, chr22:36265860. Prompt B outputs called rs2814778 5_prime_UTR_variant and the two coding variants missense_variant.

For Prompt A, DeepSeek was concise. Qwen added allele, transcript and GRCh37 details, but its table was misaligned: a source label appeared under Position (GRCh38), and coordinate cells shifted under the build headings. That creates a copy/paste risk.

For Prompt B, both models reported no protein change for rs2814778, p.Val68Met for rs1050828 and p.Ser342Gly for rs73885319, with transcript caveats. Qwen identified NM_001360016.2 as the G6PD MANE Select transcript. DeepSeek described NM_001042351.3 as MANE/canonical; NCBI ClinVar identifies NM_001360016.2 as MANE Select, so DeepSeek's transcript label was incorrect, although c.202G>A/p.Val68Met is valid on NM_001042351.3. DeepSeek's table did not tie both protein numbers to explicit transcript accessions.

Qwen's original Prompt B response mentioned an initial APOL1 VEP call failure, then said all three variants had been checked against Ensembl REST/VEP without showing the retry. In one repeat on 2026-12-18, Qwen4-Max with Thinking and Web Search enabled returned a complete answer and did not report an APOL1 VEP failure. The earlier trace issue was not reproduced in this single repeat; this does not establish that it can never recur.

### Expected output format

One row per rsID in a table: rsID | Gene | Consequence (exact SO term) | Protein HGVS with transcript accession/version or "none" | GRCh38 chromosome:1-based position | Confidence. Include a base-change/strand field or a clear accompanying note for every row. Use "verify" rather than guessing. Put source checks and transcript caveats after the table.

### Worked example

Qwen4-Max, Prompt B repeat on 2026-12-18: rs1050828 | G6PD | missense_variant (SO:0001583) | NM_001360016.2:c.202G>A, p.Val68Met | chrX:154536002 | High. The response states genomic C>T on the forward strand and transcript c.202G>A because G6PD is on the reverse strand.

### Known limitations

rsIDs do not provide an individual's genotype or zygosity; rs2814778 can have multiple alternate alleles, so the intended allele must be clear. Protein numbering and consequences can vary by transcript and database release. rs1050828 alone does not establish the G6PD A− haplotype; APOL1 G1 usually includes rs60910145 in addition to rs73885319. rs73885319 alone does not establish phase or clinical risk. No VCF, sample genotype, ancestry, phenotype, or phase was supplied. Results are annotations only, not clinical classifications.

### Failure modes and non-reproduced observation

- Qwen Prompt A — malformed table alignment: the source label appeared under Position (GRCh38), with GRCh38/GRCh37 coordinate cells shifted. Qwen4-Max (Thinking and Web Search on), 2026-12-14; checked row values against the returned table headers.
- DeepSeek G6PD transcript label — the response called NM_001042351.3 MANE/canonical, while NCBI ClinVar marks NM_001360016.2 as MANE Select. DeepSeek web app (DeepThink and Search on), 2026-12-14; cross-checked transcript accessions in ClinVar. The protein change p.Val68Met is valid.
- Qwen APOL1 VEP trace — the original answer reported a VEP call failure and later said all three variants were checked, without showing the retry. One Qwen4-Max Prompt B repeat on 2026-12-18 did not mention a VEP failure, so this remains an unreproduced provenance observation rather than a confirmed recurring failure.

### Validation performed

Original check: all three rsIDs were checked in Ensembl with GRCh38 selected and gene, consequence, and transcript consequence/MANE fields reviewed; positions and alleles were compared with dbSNP build 157. The original 2026-12-14 log did not record the Ensembl release, so that release cannot be assigned retrospectively.

Follow-up revalidation on 2026-12-18: Ensembl site Release 2026-07, Human GRCh38.p14, transcript-consequences/MANE Select panels; dbSNP source displayed build 157. The versioned pages showed rs2814778 at chr1:159204893, rs1050828 at chrX:154536002, and rs73885319 at chr22:36265860. This is a separately dated follow-up, not a claim about the release used on 2026-12-14.

Sources: [Ensembl rs2814778, Release 2026-07](https://www.ensembl.org/feature-explorer/GCA_000001405.29/variant:1:159204893:rs2814778?allele=0&view=transcript-consequences); [Ensembl rs1050828, Release 2026-07](https://www.ensembl.org/feature-explorer/GCA_000001405.29/variant:X:154536002:rs1050828?allele=0&view=transcript-consequences); [Ensembl rs73885319, Release 2026-07](https://www.ensembl.org/feature-explorer/GCA_000001405.29/variant:22:36265860:rs73885319?allele=0&view=transcript-consequences); [NCBI ClinVar rs1050828](https://www.ncbi.nlm.nih.gov/clinvar/312289789/).

### Confirmations

- [x] I have actually run this prompt and can describe its output.
- [x] This submission contains no patient-identifiable data, restricted data, or credentials.
- [x] I agree to release this contribution under CC BY 4.0.
