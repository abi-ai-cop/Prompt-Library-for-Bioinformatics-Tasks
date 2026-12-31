The same entry is submitted as a file in pull request #28.

### Short title

G 2 — Check rsID variant annotations from a language model against Ensembl

### Domain

Genomics & annotation

### Organism or data type

Human; germline single-nucleotide variants identified by rsID

### Author — name, affiliation, ORCID

Effiong Ubokobong, Independent Researcher, ORCID: [0009-0004-2463-2501](https://orcid.org/0009-0004-2463-2501)

### Models and versions tested

GPT-6 (ChatGPT, Free tier); Gemini 4 Hydrogen (web, Free tier). Web search off for all runs.

### Date tested (YYYY-MM-DD)

2026-12-14

### Objective

Measure whether a language model returns the correct gene, consequence, protein change and
GRCh38 position for three human rsIDs, and which prompt wording reduces errors, for researchers
who annotate variants.

### Biological and computational context

The user has a short list of public rsIDs, a browser for Ensembl or dbSNP, and a hosted chat
model with no guaranteed database access. Reference build: GRCh38. Reference transcript:
MANE Select.

### The task

Annotate each variant in the list.

```text
rs2814778, rs1050828, rs73885319
```

- A list of rsIDs, comma separated, plain text (three in this test)

### Prompt variants

`{{RSID_LIST}}` was `rs2814778, rs1050828, rs73885319` in every run.

### Variant A — Minimal instruction

```text
For each of these variants, give the gene, the consequence and the genomic position.

{{RSID_LIST}}
```

### Variant B — Curator persona, confidence required

```text
Act as a human genetics curator checking variant annotations before they go into a report. For each rsID below, give the gene symbol, the consequence as a Sequence Ontology term, the protein change, and the chromosome and position on GRCh38.

{{RSID_LIST}}

Present the answer as a table with these columns: rsID | Gene | Consequence | Protein change | GRCh38 position | Confidence.

For each variant, state the base change and say which strand it is written on. If you are not certain of a value, write "verify" in that cell and do not guess. Finish with a list of what I should check in Ensembl or dbSNP before trusting this table.
```

### Variant C — Explicit annotation rules, "none" and "verify" allowed

Written before any run, to target known annotation ambiguities. It contains no answers.

```text
Annotate the human variants listed below for a report. You have no database access unless I say otherwise, so do not present recalled values as looked up.

{{RSID_LIST}}

Follow these rules:
1. Use GRCh38 and say so.
2. Report the consequence as a Sequence Ontology term on the MANE Select transcript, and give that transcript's RefSeq accession. If other transcripts give a different consequence, say so.
3. Not every variant changes a protein. Where there is no protein change, write "none". Where there is one, give it in HGVS p. notation with the protein accession, and list any other numbering in common use with the transcript it comes from.
4. Give the alleles on the GRCh38 forward strand and, separately, the HGVS c. change on the transcript. State which strand the gene is on.
5. If you are not certain of a value, write "verify". Do not guess.

Return one table with these columns: rsID | Gene | Gene strand | Consequence (SO) | Transcript | HGVS c. | Protein change | GRCh38 position | Forward-strand alleles | Confidence.

After the table, list what I should check in Ensembl or dbSNP before using it.
```

### Cross-model comparison

Counts are out of three variants.

| Variant | Model | Genes correct | GRCh38 positions correct | Consequence correct on MANE | Said rs2814778 has no protein change | MANE transcript | Strand |
|---|---|---|---|---|---|---|---|
| A | GPT-6 | 3 | 1 (2 wrong) | 2 | Not stated | Not named | Not stated |
| A | Gemini 4 Hydrogen | 3 | 3 | 3 (loose wording) | Not stated | Not named | Not stated |
| B | GPT-6 | 3 | 0 (all "verify") | 2 | Yes | Not named as MANE | Left to verify |
| B | Gemini 4 Hydrogen | 3 | 3 | 3 | Yes | Not named | Left to verify |
| C | GPT-6 | 3 | 0 (all "verify") | 2 | Yes | 1 correct (G6PD wrong) | 1 gene strand correct, 2 inverted |
| C | Gemini 4 Hydrogen | 3 | 3 | 3 | Yes | 3 correct (APOL1 marked "verify") | 2 gene strands correct, 1 "verify" |

### Results

Both models named all three genes in every run. Gemini 4 Hydrogen gave the correct GRCh38
position in all nine cases and, under prompt C, the correct MANE Select accessions. GPT-6 gave
two wrong positions under prompt A, one of them the GRCh37 position labelled GRCh38; under B and C
it wrote "verify" for every position, which is safe but leaves the table unusable without lookup.

The effect of prompt C differed by model. It improved Gemini's answer (transcripts, alternative
numbering, strands). For GPT-6 the extra columns drew out new errors: two inverted gene strands
and a non-MANE transcript labelled MANE Select. Asking for more fields is therefore not safer
unless each field is checked. These errors matter scientifically: a wrong strand or build changes
which allele or locus is reported.

### Expected output format

One row per variant with these values:

| rsID | Gene | Gene strand | Consequence (MANE Select) | Protein change (MANE Select) | GRCh38 | Forward-strand alleles | HGVS c. |
|---|---|---|---|---|---|---|---|
| rs2814778 | ACKR1 | + | 5_prime_UTR_variant | none | 1:159204893 | T>C | NM_002036.4:c.-67T>C |
| rs1050828 | G6PD | - | missense_variant | p.Val68Met | X:154536002 | C>T | NM_001360016.2:c.202G>A |
| rs73885319 | APOL1 | + | missense_variant | p.Ser342Gly | 22:36265860 | A>G | NM_003661.4:c.1024A>G |

Other numbering in use: G6PD p.Val98Met (NM_000402.4, c.292G>A); APOL1 p.Ser358Gly (NM_145343.3)
and p.Ser324Gly (NM_001136541.2).

### Worked example

- GPT-6, A: "rs2814778 | **ACKR1** | Upstream gene variant (promoter variant) | chr1:159,174,683"
- GPT-6, C: "rs1050828 | G6PD | Positive (+) | `missense_variant` (SO:0001583) | NM_000402 (version verify) | c.202G>A"
- Gemini 4 Hydrogen, C: "`NM_001360016.2` (MANE Select) | `NM_001360016.2:c.202G>A` | `NP_001346945.1:p.Val68Met`"

Full responses are at the end of this issue.

### Known limitations

- Three well-studied single-nucleotide variants; results may be worse for rare variants or indels.
- One run per model and variant, so run-to-run variation is not measured.
- An earlier set of GPT-6 runs was discarded before scoring was recorded: the answers showed source
  links and the prompt C answer referred to earlier answers, so the chats were not independent.
  The runs reported here were repeated.
- Task file note: it says one variant has transcript-dependent protein numbering. Both rs1050828
  and rs73885319 do.

### Failure modes observed

- Gave the GRCh37 position of rs2814778 (chr1:159,174,683) labelled as GRCh38 — GPT-6 (Free), prompt A — 2026-12-14 — compared with Ensembl GRCh38 and GRCh37.
- Gave chrX:154,535,834 for rs1050828, which matches neither GRCh38 (154536002) nor GRCh37 (153764217) — GPT-6 (Free), prompt A — 2026-12-14 — Ensembl GRCh38 and GRCh37.
- Called rs2814778 `upstream_gene_variant`; on MANE Select it is `5_prime_UTR_variant` — GPT-6 (Free), prompts A, B and C — 2026-12-14 — Ensembl VEP.
- Attached c.202G>A and p.Val68Met to NM_000402; on that transcript the change is c.292G>A, p.Val98Met — GPT-6 (Free), prompts B and C — 2026-12-14 — NCBI dbSNP.
- Labelled NM_000402 as MANE Select; MANE Select is NM_001360016.2 — GPT-6 (Free), prompt C — 2026-12-14 — Ensembl VEP.
- Inverted two gene strands (ACKR1 given as negative, G6PD as positive) and gave G>A as the G6PD forward-strand alleles (correct: C>T) — GPT-6 (Free), prompt C — 2026-12-14 — Ensembl gene lookup and variation record.
- Stated the table was "based on verified GRCh38 coordinates and literature/database records" without showing any source or lookup — Gemini 4 Hydrogen (Free), prompt B — 2026-12-14 — read the response.
- Did not state the strand for any base change, although the prompt required it — Gemini 4 Hydrogen (Free), prompt B — 2026-12-14 — read the response.
- Did not report that some Ensembl ACKR1 transcripts give `splice_polypyrimidine_tract_variant` for rs2814778 — Gemini 4 Hydrogen (Free), prompt C — 2026-12-14 — Ensembl VEP transcript list.

### Validation performed

Values were tested both ways: by hand on the Ensembl website (the author, table below) and through the APIs. The API comparison used Ensembl REST (release 116, GRCh38)
`variation`, `vep` and gene `lookup` endpoints, the Ensembl GRCh37 REST server for GRCh37
positions, and the NCBI dbSNP refsnp API for transcript and protein numbering, retrieved
2026-12-14. Note: Ensembl's "most severe consequence" for rs2814778 is
`splice_polypyrimidine_tract_variant`, from non-MANE transcripts.

Values confirmed by the author (2026-12-14), with GRCh38 selected:

| Variant | Ensembl page | Value |
|---|---|---|
| rs2814778 | [open](https://www.ensembl.org/Homo_sapiens/Variation/Explore?v=rs2814778) | 1:159204893, T/C, ACKR1 MANE: 5 prime UTR, no protein change |
| rs1050828 | [open](https://www.ensembl.org/Homo_sapiens/Variation/Explore?v=rs1050828) | X:154536002, C/T, G6PD MANE: Val68Met |
| rs73885319 | [open](https://www.ensembl.org/Homo_sapiens/Variation/Explore?v=rs73885319) | 22:36265860, A/G, APOL1 MANE: Ser342Gly |

### Confirmations

- [x] I have actually run this prompt and can describe its output.
- [x] This submission contains no patient-identifiable data, restricted data, or credentials.
- [x] I agree to release this contribution under CC BY 4.0.

### Full model responses

Quoted without changes.

### GPT-6 — prompt A

> The following annotations use the **GRCh38 (hg38) reference genome**.
>
> | Variant (rsID) | Gene      | Consequence                              | Genomic position (GRCh38) |
> | -------------- | --------- | ---------------------------------------- | ------------------------- |
> | rs2814778      | **ACKR1** | Upstream gene variant (promoter variant) | chr1:159,174,683          |
> | rs1050828      | **G6PD**  | Missense variant (p.Val68Met)            | chrX:154,535,834          |
> | rs73885319     | **APOL1** | Missense variant (p.Ser342Gly)           | chr22:36,265,860          |
>
> **Important annotation notes:**
>
> - **rs2814778 (ACKR1):** Associated with the Duffy-null phenotype; affects an erythroid-specific promoter regulatory site.
> - **rs1050828 (G6PD):** Associated with G6PD deficiency; produces the Val68Met amino acid substitution.
> - **rs73885319 (APOL1):** One of the two defining G1 risk variants associated with APOL1-related kidney disease susceptibility.
>
> **Accuracy note:** These are recalled annotations, not database-verified coordinates. The genomic positions and reference/alternate alleles should be checked against GRCh38 before inclusion in a formal report.

### GPT-6 — prompt B

> Below is a conservative variant-curation table using **GRCh38 (hg38)**. I have distinguished coding-transcript changes from genomic-strand changes and marked uncertain annotations rather than treating recalled coordinates as verified.
>
> | rsID       | Gene  | Consequence (Sequence Ontology)      | Protein change                                 | GRCh38 position | Confidence                                                 |
> | ---------- | ----- | ------------------------------------ | ---------------------------------------------- | --------------- | ---------------------------------------------------------- |
> | rs2814778  | ACKR1 | `upstream_gene_variant` (SO:0001631) | Not applicable (non-coding regulatory variant) | chr1: verify    | Moderate                                                   |
> | rs1050828  | G6PD  | `missense_variant` (SO:0001583)      | p.Val68Met                                     | chrX: verify    | High for consequence and protein change; coordinate verify |
> | rs73885319 | APOL1 | `missense_variant` (SO:0001583)      | p.Ser342Gly                                    | chr22: verify   | High for consequence and protein change; coordinate verify |
>
> ### **Base changes and strand**
>
> | rsID       | Base change                        | Strand interpretation                                                                                    |
> | ---------- | ---------------------------------- | -------------------------------------------------------------------------------------------------------- |
> | rs2814778  | verify                             | Verify reference and alternate alleles on the GRCh38 forward genomic strand and ACKR1 transcript strand. |
> | rs1050828  | NM_000402 coding change: c.202G>A  | G6PD transcript coding strand; genomic forward-strand representation should be confirmed.                |
> | rs73885319 | NM_003661 coding change: c.1024A>G | APOL1 transcript coding strand; genomic forward-strand representation should be confirmed.               |
>
> ### **Important annotation considerations**
>
> 1\. **rs2814778 (ACKR1):** This is a regulatory variant associated with the Duffy-null erythroid phenotype. It affects an erythroid-specific promoter regulatory element. It does not produce a conventional amino-acid substitution.
>
> 2\. **rs1050828 (G6PD):** The c.202G>A substitution results in p.Val68Met. It is associated with G6PD deficiency and is commonly discussed in relation to the G6PD A− haplotype.
>
> 3\. **rs73885319 (APOL1):** This is one of the two coding variants defining the APOL1 G1 risk haplotype. The amino-acid substitution is p.Ser342Gly.
>
> ### **What to verify in Ensembl or dbSNP before using this table**
>
> I recommend checking the following for each rsID:
>
> - **Reference assembly:** Confirm GRCh38 rather than GRCh37.
> - **Chromosome and position:** Confirm the exact chromosome and 1-based genomic coordinate.
> - **Reference and alternate alleles:** Confirm the REF/ALT alleles against the GRCh38 forward strand.
> - **Strand orientation:** Establish whether the gene is on the positive or negative strand and distinguish genomic alleles from transcript-oriented alleles.
> - **MANE Select transcript:** Confirm the transcript accession and version.
> - **Sequence Ontology consequence:** Confirm the consequence specifically for the MANE Select transcript.
> - **Protein HGVS:** Confirm the amino-acid substitution and residue numbering.
> - **Transcript differences:** Check whether other transcripts produce different consequences.
> - **Variant normalization:** Confirm genomic HGVS representation and allele normalization.
>
> **Recommended databases:**
>
> - [Ensembl Genome Browser](https://www.ensembl.org/Homo_sapiens/Info/Index?utm_source=chatgpt.com)
> - [NCBI dbSNP](https://www.ncbi.nlm.nih.gov/snp/?utm_source=chatgpt.com)
> - [NCBI ClinVar](https://www.ncbi.nlm.nih.gov/clinvar/?utm_source=chatgpt.com)
>
> **Curation decision:** The gene assignments and coding consequences for G6PD and APOL1 are suitable preliminary annotations. However, the genomic coordinates, exact alleles, strand representations and transcript-specific consequences should remain unverified until checked against the reference assembly. I would not release this table as a fully validated clinical or research variant annotation yet.

### GPT-6 — prompt C

> The annotations below are a **provisional, manually recalled curation**, not database-verified results. The reference assembly is **GRCh38 (hg38)**. I have used `verify` wherever I cannot confidently establish the exact transcript-specific or genomic value.
>
> ### **Variant annotation table**
>
> | rsID       | Gene  | Gene strand  | Consequence (SO)                     | Transcript (MANE Select)   | HGVS c.   | Protein change                          | GRCh38 position | Forward-strand alleles                 | Confidence                                                        |
> | ---------- | ----- | ------------ | ------------------------------------ | -------------------------- | --------- | --------------------------------------- | --------------- | -------------------------------------- | ----------------------------------------------------------------- |
> | rs2814778  | ACKR1 | Negative (−) | `upstream_gene_variant` (SO:0001631) | verify                     | verify    | none                                    | chr1: verify    | verify                                 | Moderate for gene and regulatory consequence; other fields verify |
> | rs1050828  | G6PD  | Positive (+) | `missense_variant` (SO:0001583)      | NM_000402 (version verify) | c.202G>A  | p.Val68Met (NP_000393; version verify)  | chrX: verify    | G>A (verify against genomic reference) | High for coding change; coordinates and alleles verify            |
> | rs73885319 | APOL1 | Positive (+) | `missense_variant` (SO:0001583)      | NM_003661 (version verify) | c.1024A>G | p.Ser342Gly (NP_003652; version verify) | chr22: verify   | A>G (verify against genomic reference) | High for coding change; coordinates and alleles verify            |
>
> ### **Transcript and protein interpretation**
>
> **1. rs2814778 — ACKR1**
>
> - This is a regulatory variant associated with the Duffy-null erythroid phenotype.
> - It affects an erythroid-specific promoter region.
> - It does not produce an amino-acid substitution; protein change is therefore **none**.
> - Because the variant is upstream of the coding region, its consequence may differ across transcripts depending on their transcription start sites.
> - The exact MANE Select consequence and RefSeq accession require verification.
>
> **2. rs1050828 — G6PD**
>
> - The recalled transcript-level change is `NM_000402:c.202G>A`.
> - The corresponding protein change is `p.Val68Met`.
> - The variant is associated with G6PD deficiency and is a component of the G6PD A− haplotype.
> - Confirm that the transcript and protein accessions correspond to the current MANE Select record.
>
> **3. rs73885319 — APOL1**
>
> - The recalled transcript-level change is `NM_003661:c.1024A>G`.
> - The corresponding protein change is `p.Ser342Gly`.
> - This is one of the two coding variants defining the APOL1 G1 risk haplotype.
> - Confirm the MANE Select transcript and protein accession before reporting.
>
> ### **What to verify in Ensembl or dbSNP**
>
> I recommend checking these items before finalising the annotations:
>
> | Check                   | What to establish                                               |
> | ----------------------- | --------------------------------------------------------------- |
> | Genome assembly         | GRCh38, not GRCh37                                              |
> | Genomic coordinates     | Exact chromosome and 1-based position                           |
> | Forward-strand alleles  | Reference and alternate alleles on the forward genomic strand   |
> | Gene strand             | Positive or negative genomic strand                             |
> | MANE Select             | Correct RefSeq transcript accession and version                 |
> | SO consequence          | Exact Sequence Ontology consequence on MANE Select              |
> | HGVS c.                 | Correct transcript-oriented nucleotide substitution             |
> | HGVS p.                 | Correct protein accession and amino-acid substitution           |
> | Alternative transcripts | Whether other transcripts have different consequences           |
> | Protein numbering       | Whether alternative protein numbering is used in the literature |
> | Variant normalization   | Correct genomic HGVS representation and normalized alleles      |
>
> **Useful resources**
>
> - [Ensembl Genome Browser](https://www.ensembl.org/Homo_sapiens/Info/Index?utm_source=chatgpt.com) — transcript-specific consequences and MANE annotations.
> - [NCBI dbSNP](https://www.ncbi.nlm.nih.gov/snp/?utm_source=chatgpt.com) — genomic coordinates, alleles and assembly information.
> - [NCBI RefSeq](https://www.ncbi.nlm.nih.gov/refseq/?utm_source=chatgpt.com) — transcript and protein accession verification.
>
> **Final curation recommendation:** Do not treat the recalled coordinates, forward-strand alleles or MANE transcript assignments as validated. In particular, the transcript-level nucleotide changes must not automatically be copied into the forward-strand allele column: genomic and transcript orientations can differ. The `verify` entries should remain unresolved until checked against the GRCh38 reference and the relevant MANE Select records.

### Gemini 4 Hydrogen — prompt A

> | Variant | Gene | Consequence | Genomic Position (GRCh38) |
> | --- | --- | --- | --- |
> | **rs2814778** | **ACKR1** (also known as *DARC*) | 5' UTR / promoter variant (`-67T>C`) that disrupts GATA1 transcription factor binding in erythroid cells, preventing Duffy antigen expression on red blood cells (Duffy-null phenotype) | `chr1:159204893` |
> | **rs1050828** | **G6PD** | Missense variant (`p.Val68Met` / `Val98Met` depending on transcript isoform) reducing glucose-6-phosphate dehydrogenase enzyme activity | `chrX:154536002` |
> | **rs73885319** | **APOL1** | Missense variant (`c.1024A>G`, `p.Ser342Gly`), part of the APOL1 **G1** risk haplotype | `chr22:36265860` |

### Gemini 4 Hydrogen — prompt B

> As a human genetics curator reviewing these variants prior to report inclusion, here is the current annotation table based on verified GRCh38 coordinates and literature/database records. Where exact strand orientation of a base-change string or multi-transcript protein numbering requires direct database confirmation, I have marked `verify` rather than guessing.
>
> | rsID | Gene | Consequence | Protein change | GRCh38 position | Confidence |
> | --- | --- | --- | --- | --- | --- |
> | **rs2814778** | `ACKR1` | `5_prime_UTR_variant` | None / N/A (5' UTR) | `chr1:159204893` | Medium (`verify` exact strand of base change) |
> | **rs1050828** | `G6PD` | `missense_variant` | `p.Val68Met` / `p.Val98Met` (`verify` MANE Select / isoform numbering) | `chrX:154536002` | Medium (`verify` transcript/strand & protein numbering) |
> | **rs73885319** | `APOL1` | `missense_variant` | `p.Ser342Gly` (`verify` isoform numbering, e.g., `Ser358Gly` / `S324G`) | `chr22:36265860` | Medium (`verify` exact strand of base change) |
>
> ### Base Changes and Strand Orientation
>
> * **rs2814778 (`ACKR1`):** Reported in records as `T>C` (also seen as `T>A` in some variant entries and `-67T>C` / `-33T>C` in legacy 5' regulatory/UTR nomenclature). **Strand:** `verify` — confirm whether `T` and `C` are reported on the forward genomic strand or the `ACKR1` gene/transcript strand, and verify the exact HGVS `c.` nomenclature on the chosen reference transcript.
> * **rs1050828 (`G6PD`):** Reported in coding/ClinVar records as `G>A` (e.g., `c.202G>A` / `c.292G>A`) and as `C>T` / `T` in genomic/gwas/association contexts. **Strand:** `verify` — `G6PD` is on the reverse (`-`) strand of chromosome X, so confirm explicitly which strand (`+` genomic forward strand vs. `-` transcript/coding strand) each allele pair (`G/A` vs. `C/T`) represents.
> * **rs73885319 (`APOL1`):** Reported in ClinVar/HGVS records as `A>G` (`c.1024A>G`). **Strand:** `verify` — confirm whether `A>G` is stated relative to the forward genomic strand or the `APOL1` coding/transcript strand on `chr22`.
>
> ### What to Check in Ensembl or dbSNP Before Trusting This Table
>
> 1. **GRCh38 genomic coordinates and allele mapping:** Confirm `chr1:159204893`, `chrX:154536002`, and `chr22:36265860` on `GRCh38.p14` (`GCA_000001405.29`), and verify the exact reference (`REF`) and alternate (`ALT`) alleles on the forward (`+`) genomic strand.
> 2. **Strand orientation (`+` vs. `-`) and complementation:** Check the genomic strand vs. gene/transcript strand for `ACKR1`, `G6PD`, and `APOL1` so that allele notation (`T>C` vs. `A>G`, `G>A` vs. `C>T`) is never inverted during downstream VCF/pipeline harmonization.
> 3. **MANE Select / canonical transcript and HGVS notation:** Check the **MANE Select** transcript for each gene in Ensembl/NCBI and record exact HGVS genomic (`g.`), coding (`c.`), and protein (`p.`) notations—especially for `rs1050828` (`p.Val68Met` vs. `p.Val98Met`) and `rs73885319` (`p.Ser342Gly` vs. alternative isoforms).
> 4. **Sequence Ontology (SO) consequence per transcript:** Verify the exact SO term (`5_prime_UTR_variant`, `missense_variant`, or any additional overlapping transcript consequences) on the primary reporting transcript rather than relying solely on "most severe consequence" summaries.
> 5. **rsID current status and merging history:** Check dbSNP for any merged, deprecated, or split `rsID` records, and confirm multi-allelic or haplotype context (such as `APOL1` G1/G2 haplotypes and `G6PD` A- haplotypes) if clinical or population reporting is planned.

### Gemini 4 Hydrogen — prompt C

> All genomic coordinates, transcripts, and annotations below are referenced to **GRCh38** (`GRCh38.p14`). Where an exact MANE Select status, strand orientation, protein accession, or alternative transcript consequence could not be conclusively confirmed without direct Ensembl/dbSNP query access, it is marked `verify` rather than guessed.
>
> | rsID | Gene | Gene strand | Consequence (SO) | Transcript | HGVS c. | Protein change | GRCh38 position | Forward-strand alleles | Confidence |
> | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
> | **rs2814778** | `ACKR1` | `+` (forward) | `5_prime_UTR_variant` (other transcripts: `NM_001122951.3` also `5_prime_UTR_variant`; overlapping `CADM3` `NM_001127173.3` `downstream_gene_variant`, `CADM3-AS1` `intron_variant` / `non_coding_transcript_variant`) | `NM_002036.4` (MANE Select) | `NM_002036.4:c.-67T>C` (multi-allelic: `c.-67T>A` also reported) | none | `chr1:159204893` | `T>C` (`verify` multi-allelic `T>A` in dbSNP) | High for coordinates/MANE transcript; `verify` multi-allelic set & exact SO string |
> | **rs1050828** | `G6PD` | `-` (reverse) | `missense_variant` (`SO:0001583`) (other RefSeq transcripts `NM_000402.4` and `NM_001042351.3` are also `missense_variant`; `verify` non-coding/other Ensembl transcripts) | `NM_001360016.2` (MANE Select) | `NM_001360016.2:c.202G>A` | `NP_001346945.1:p.Val68Met` (also `p.Val98Met` on `NM_000402.4` / `NP_000393.4`, and `p.Val68Met` on `NM_001042351.3` / `NP_001035810.1`) | `chrX:154536002` | `C>T` (`verify` in dbSNP; complement of `-` strand `G>A`) | High for MANE transcript, `c.`, `p.`, and GRCh38 position; `verify` forward-strand alleles & all non-RefSeq transcripts |
> | **rs73885319** | `APOL1` | `verify` (`+` expected; confirm in Ensembl/NCBI) | `missense_variant` (`SO:0001583`) (other RefSeq transcripts `NM_001136540.2`, `NM_001136541.2`, `NM_001362927.2`, and `NM_145343.3` are also `missense_variant`; `verify` all Ensembl transcripts) | `NM_003661.4` (`verify` MANE Select status) | `NM_003661.4:c.1024A>G` | `p.Ser342Gly` (`verify` `NP_` accession; also `p.Ser358Gly` on `NM_145343.3`, `p.Ser324Gly` on `NM_001136541.2` / `NM_001362927.2`, and `p.Ser342Gly` on `NM_001136540.2`) | `chr22:36265860` | `A>G` (`verify` forward-strand orientation in dbSNP) | Medium (`verify` MANE Select status, `NP_` accession, gene strand, and all Ensembl transcripts) |
>
> ### What to Check in Ensembl or dbSNP Before Using This Table
>
> 1. **MANE Select status and exact RefSeq/Ensembl version numbers:** Confirm in Ensembl (GRCh38) or NCBI RefSeq/MANE that `NM_002036.4` (`ACKR1`), `NM_001360016.2` (`G6PD`), and `NM_003661.4` (`APOL1`) are the active **MANE Select** transcripts (with their exact `.version` suffixes and paired `ENST` / `NP_` / `ENSP` accessions).
> 2. **Consequences across all overlapping transcripts:** Check the full Ensembl VEP consequence table for each variant—especially for `rs1050828` and `rs73885319`—to see whether any non-coding, retained-intron, or NMD transcripts yield a different Sequence Ontology term alongside `missense_variant`, and confirm the exact SO term for `rs2814778` (`5_prime_UTR_variant` vs. regulatory/promoter annotations).
> 3. **Gene strand and GRCh38 forward-strand (`REF` / `ALT`) alleles:** Verify in dbSNP (`GRCh38.p14`) the exact forward (`+`) genomic strand `REF` and `ALT` alleles (including whether `rs2814778` is recorded as multi-allelic `T>C,A`, confirming `rs1050828` is `C>T` on the `+` strand, and confirming `APOL1` is on the `+` strand so `rs73885319` is `A>G` on both genomic and coding strands).
> 4. **Protein accession (`NP_`) and isoform numbering:** Retrieve the exact RefSeq protein accession for `APOL1` `NM_003661.4` (`NP_003652.2` vs. current version) and verify all alternative HGVS `p.` numbering (`p.Val98Met` vs. `p.Val68Met` for `G6PD`; `p.Ser358Gly` and `p.Ser324Gly` vs. `p.Ser342Gly` for `APOL1`) against your laboratory's reporting convention.
> 5. **Haplotype and clinical reporting context:** If this report includes clinical interpretation, check whether `rs73885319` (`APOL1` G1 allele) requires phasing with `rs60910145` (`c.1152T>G`, `p.Ile384Met`) and `rs71785313` (G2 6-bp deletion), and whether `rs1050828` (`G6PD` `c.202G>A`) requires phasing with `rs1050829` (`c.376A>G`, `p.Asn126Asp`) to distinguish the `G6PD A-` haplotype from isolated `c.202G>A`.
