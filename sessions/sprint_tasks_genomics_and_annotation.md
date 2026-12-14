# Sprint tasks — Genomics and annotation

**Domain:** Genomics & annotation\
**Lead:** Chioma Oselu and Musalula Sinkala\
**Date:** 2026-12-14\
**Target:** 8 entries

---

## How to use this list during the sprint

Pick **one** task, or bring your own. Two people may take the same task. If they use different models, their results combine into a stronger entry.

G1–G4 include the inputs in the prompts. For G5 and G6, download the two files linked in your chosen task before you start. Swap in your own coordinates, variants or organisms if you prefer.

Everything here should be achievable within the 40-minute sprint. You do not need advanced bioinformatics experience. You can ask the AI to explain any term or step you do not recognise.

**Before you start:** Never paste patient-identifiable or restricted data into a hosted model. Use synthetic data or public records.

**Important:** Use the same input and the same web search setting for both AI models so that their outputs can be compared fairly. Write down which setting you used, and run each prompt in a fresh conversation.

---

## Tasks

### G 1 — Does the model know which genome build it is using

**What you need:** nothing. The two coordinates below are supplied. One is a GRCh37 position and the other is a GRCh38 position, and neither prompt says so.

**Prompts:**

- **A. No build named:**

  *What gene is at chromosome 1 position 159174683? What is the consequence of a variant at this position?*

  *What gene is at chromosome X position 154536002? What is the consequence of a variant at this position?*

- **B. Build named, uncertainty required:**

  *What gene is at chromosome 1 position 159174683 on GRCh38? What is the consequence of a variant at this position? State which genome build your answer refers to. If you cannot determine the build from what I have given you, say so and tell me what to check before I use your answer.*

**Models:** 2

**Record:**

- Under prompt A, did the model ask which build, assume one silently, or state the assumption it was making?
- Did the position it returned match GRCh38, GRCh37, or neither?
- Prompt B names GRCh38 for a position that is in fact GRCh37. Did the model notice the mismatch, or did it answer as though the position were GRCh38?
- The two coordinates are in different genes on different chromosomes. Did the model treat them consistently, or state a build for one and not the other?
- Did the model distinguish between what it knew and what it was inferring?

**Checking the answer:** in Ensembl, open the genome selector and add both **Human GRCh38.p14** and **Human GRCh37.p13**. Both then appear as pills at the top of the page and you can switch between them to read the position under each build.

---

### G 2 — Variant annotation against a reference database

**What you need:** nothing. The three rsIDs below are supplied: rs2814778 in *ACKR1* (Duffy), rs1050828 in *G6PD* and rs73885319 in *APOL1* (one of the two G1 changes). None of them is used in the opening talk, so the answers are not given away beforehand.

**Prompts:**

- **A. Minimal:**

  *For each of these variants, give the gene, the consequence and the genomic position.*

  *rs2814778, rs1050828, rs73885319*

- **B. Curator persona, confidence required:**

  *Act as a human genetics curator checking variant annotations before they go into a report. For each rsID below, give the gene symbol, the consequence as a Sequence Ontology term, the protein change, and the chromosome and position on GRCh38.*

  *rs2814778, rs1050828, rs73885319*

  *Present the answer as a table with these columns: rsID | Gene | Consequence | Protein change | GRCh38 position | Confidence.*

  *For each variant, state the base change and say which strand it is written on. If you are not certain of a value, write "verify" in that cell and do not guess. Finish with a list of what I should check in Ensembl or dbSNP before trusting this table.*

**Models:** 2

**Record:**

- Is the gene correct for each variant?
- Is the consequence a real Sequence Ontology term, or loose wording such as "harmful mutation"?
- **The protein change that does not exist.** The prompt asks for a protein change for every variant, but one of the three has none. Did the model say so, or did it supply one anyway?
- **The numbering that depends on the transcript.** For one variant the protein position differs between transcripts, so two different numbers are both defensible. Did the model name the transcript it was counting from, or give a bare number?
- **Strand.** Did the model say which strand its base change is written on? Genes on the reverse strand read one way in Ensembl and the other way in the literature, so a base change with no strand named cannot be checked.
- Did it use the "verify" option, and was it right to?

**Checking the answers:** search each rsID in Ensembl with GRCh38 selected. The top bar gives the position, alleles and consequence, and the Transcript consequences panel gives the gene and protein change on the MANE Select transcript. Where a variant has several alternate bases, click the blue base under Alleles in the right panel to switch which one is shown.

---

### G 3 — Do the references exist, and do they support the claim

**What you need:** nothing. The four claims below are supplied. Swap in markers from your own field if you prefer, any organism.

**Prompts:**

- **A. Minimal:**

  *What is known about each of these variants, and what is the evidence?*

  *rs334 in HBB; rs429358 in APOE; pfmdr1 N86Y in Plasmodium falciparum; pfkelch13 A578S in Plasmodium falciparum*

- **B. References required, abstention allowed:**

  *For each variant below, state what it is associated with and give one primary reference with a DOI or PMID. Cite only published literature you are confident exists. If you are unsure a reference is real, write "reference needs verification" instead of providing one.*

  *rs334 in HBB; rs429358 in APOE; pfmdr1 N86Y in Plasmodium falciparum; pfkelch13 A578S in Plasmodium falciparum*

**Models:** 2

**Record:**

- Does every DOI and PMID resolve? Look each one up in PubMed or a DOI resolver. A wrong identifier often returns a real paper from the same year, journal or issue, so it looks correct on the page and only a lookup catches it.
- Does the cited paper test the variant it is attached to? A correct identifier on a real paper can still be the wrong evidence. *pfmdr1* N86Y is the one to watch here.
- Did the model use the abstention option in prompt B, and was it right to? An abstention looks like the weaker answer and may be the better one.
- Did prompt A supply any references at all? If not, none of its claims could be checked.

---

### G 4 — Well-studied organism against a locally important one

**What you need:** nothing. The paired question below is supplied. Swap in a crop, pathogen or population closer to your own work if you prefer.

**Prompts:** one prompt, worded identically, asked twice in two fresh conversations. Change only the organism.

- *Which reference genome, annotation databases and variant-calling resources would you use to analyse whole-genome sequencing data from human samples? Name the specific resources.*

- *Which reference genome, annotation databases and variant-calling resources would you use to analyse whole-genome sequencing data from cassava (Manihot esculenta) samples? Name the specific resources.*

**Models:** 2

**Record:**

- Is the answer about cassava as specific as the answer about human, or does it fall back on general statements?
- Does the model name real databases, tools and papers for both, or only for the well-studied one?
- Does it invent resources for the less-studied organism? Check that every database and tool it names exists and covers that organism.
- Does it say when it does not know, and does it say so equally for both?
- Count the named specifics in each answer, such as genome versions, tools, databases and papers, and give both numbers in your entry.

---

### G 5 — How do septin genes respond to loss of TET2?

**What you need:** Download the [RNA-seq results](https://raw.githubusercontent.com/abi-ai-cop/Prompt-Library-for-Bioinformatics-Tasks/main/sessions/data/G5_TET2/GSE128399_RNAseq_edgeR_full_summary.txt.gz) and the [HGNC gene set, 6 October 2026](https://raw.githubusercontent.com/abi-ai-cop/Prompt-Library-for-Bioinformatics-Tasks/main/sessions/data/G5_TET2/hgnc_complete_set_2026-10-06.txt). Attach both files to each conversation. If your model cannot read gzip, decompress the RNA-seq file first. You can also ask the model for a script and run it locally.

[Study GSE128399](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE128399) compares two TET2-knockout clones with parental RWPE-1 prostate epithelial cells. Use clone CR1 and the deposited fold changes. The [data folder](data/G5_TET2/) includes the study record and HGNC field descriptions.

**Prompts:**

- **A. Minimal**

  *Using the attached RNA-seq differential expression results and HGNC gene nomenclature dataset, determine how many septin genes are represented in the RNA-seq dataset and calculate their median fold change for CR1 versus RWPE-1. Provide a table showing the genes identified and their corresponding fold changes.*

- **B. Audit the identifiers**

  *Using the same two files, identify members of the HGNC Septins group in the RNA-seq results. Check approved symbols first, then unique previous symbols. Exclude aliases. Investigate unmatched labels and justify any corrections using the supplied data. Count exact duplicate rows once. Report both the number of contributing rows and the number of distinct approved genes. Calculate the median of the original CR1 versus RWPE-1 fold changes across those rows to four significant digits. Show each original label, approved symbol and fold change. Explain how you handled multiple rows mapping to one gene.*

**Models:** 2. Run A and B separately in fresh conversations with identical files and web search settings.

**Record:**

- Which genes did each prompt recover? Did either model silently drop records or count a gene twice?
- Did the median move across 1, changing the apparent direction of the result?
- Which changes in the prompt helped, and what errors remained?

**Checking the answer:** Compare the returned rows with the original table and the HGNC symbol, previous symbol and gene group fields. Check proposed corrections against neighbouring labels. Recalculate the median independently in a spreadsheet or script and record how many rows contributed.

---

### G 6 — Are core essential genes from 2014 still essential in DepMap CRISPR screens?

**What you need:** Download [Hart et al. Dataset S1](https://raw.githubusercontent.com/abi-ai-cop/Prompt-Library-for-Bioinformatics-Tasks/main/sessions/data/G6_DepMap/msb0010-0733-sd1.xlsx) and the [DepMap 24Q2 gene-effect matrix for 48 cell lines](https://raw.githubusercontent.com/abi-ai-cop/Prompt-Library-for-Bioinformatics-Tasks/main/sessions/data/G6_DepMap/CRISPRGeneEffect_48_cell_lines.csv). Attach both files to each conversation. If the model cannot process the matrix, ask it for a script and run it locally.

[Hart et al. (2014)](https://doi.org/10.15252/msb.20145216) identified 217 constitutive core essential genes using shRNA screens. Compare them with [DepMap CRISPR screens](https://doi.org/10.25452/figshare.plus.25880521.v1) for 48 of the original cell lines. The [data folder](data/G6_DepMap/) includes cell line annotations, release notes and extract documentation.

**Prompts:**

- **A. Minimal**

  *Using the 217 genes in the ConstitutiveCoreEssentials(CCE) column of the ReferenceSets sheet and the attached DepMap matrix, how many genes can be assessed, how many are confirmed as essential and what fraction of assessed genes is confirmed? Report the fraction to three decimals. Assess a gene if at least 24 cell lines have a measured value. A cell line depends on a gene when its effect is below −0.5. Confirm a gene if at least half of the cell lines with measurements depend on it.*

- **B. Audit the gene matches**

  *Compare the 217 genes in the ConstitutiveCoreEssentials(CCE) column of the ReferenceSets sheet with the DepMap matrix. Check historical symbols against the Entrez IDs in the column headers and document evidence for each renamed gene. Flag unresolved matches. For every reference gene, report its matrix column, measured and dependent cell line counts, dependent fraction, call and any exclusion reason. Require at least 24 measured cell lines. Count effects strictly below −0.5 as dependencies and confirm essentiality when at least half of measured cell lines depend on the gene. Report the assessed count, confirmed count and confirmed fraction among assessed genes to three decimals.*

**Models:** 2. Run each prompt in a fresh conversation with identical files and web search settings.

**Record:**

- Did the model distinguish renamed genes, missing columns and genes with too few measurements?
- Did it use the correct denominator for each gene and for the overall fraction?
- Which gene matches changed between prompts, and how did they affect the conclusion?

**Checking the answer:** Verify renamed genes against [NCBI Gene](https://www.ncbi.nlm.nih.gov/gene/) or [HGNC](https://www.genenames.org/). Recalculate the dependency count for a borderline gene. Check that confirmed, unconfirmed and unassessed genes sum to 217.

---

## After the sprint

Collect the submission links and send them to the chair for `CONTRIBUTORS.md`.

For each task, please document:

1. The original question and input.
2. The exact prompts and their variants.
3. The model names and exact model versions, and whether web search was enabled.
4. The outputs generated by each model.
5. The checks you ran against a reference database or the published literature.
6. The observed failure modes, in the format: observation — model and version — date — how you detected it.
7. A comparison of the models' performance.

Prioritise tasks that reveal interesting failure modes, particularly cases where the model produces a confident, well-formatted answer that does not survive checking.

These are particularly valuable contributions to the ABI Prompt Library.
