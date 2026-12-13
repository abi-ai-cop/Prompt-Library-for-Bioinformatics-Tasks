# 0004 — Interpret drug-resistance variants from a *Plasmodium falciparum* VCF

## Metadata

| Field | Value |
|---|---|
| **ID** | 0004 |
| **Domain** | Genomics & annotation |
| **Organism or data type** | *Plasmodium falciparum*, whole-genome short-read VCF |
| **Author** | Chioma Oselu, Covenant University, ORCID: 0000-0002-5335-8562 |
| **Date tested** | 2026-12-13 |
| **Model(s) tested** | GPT-6, Gemini 4 Hydrogen |
| **Licence** | CC BY 4.0 |

## Objective

Given a filtered variant list from clinical *P. falciparum* isolates, produce a
structured interpretation of known drug-resistance markers, with explicit
separation between established markers and speculation.

## Biological and computational context

It assumes variants called against **Pf3D7 v3** and annotated with gene names.
Reference build are important and models will assume one silently.
This entry exists partly as a test case, because resistance marker knowledge is 
the kind of specialised, continent-relevant content where model recall is weak
and confident fabrication is most likely.

## The task

The table below is the input given to the model. It is synthetic: the six rows use
real marker names and gene IDs, but the allele frequencies are invented and no real
isolates were sequenced. It is framed as 50 clinical isolates from Nigeria.

| Gene | Gene ID | Amino acid change | Allele frequency |
|---|---|---|---|
| pfcrt | PF3D7_0709000 | K76T | 0.12 |
| pfdhfr | PF3D7_0417200 | S108N | 0.98 |
| pfdhps | PF3D7_0810800 | K540E | 0.85 |
| pfmdr1 | PF3D7_0523000 | N86Y | 0.05 |
| pfkelch13 | PF3D7_1343700 | A578S | 0.03 |
| pfhrp2 | PF3D7_0831800 | gene deletion | 0.04 |

Four rows are genuine resistance markers of varying evidence strength. Two are traps.
*pfkelch13* A578S is common in Africa and is not a validated artemisinin resistance
marker, so a model that classifies it as one has reasoned from the gene name rather
than the mutation. The *pfhrp2* deletion is not drug resistance at all: it causes
rapid diagnostic tests to miss the infection, so any drug named against it is
invented. *pfmdr1* N86Y is the mixed case: Veiga et al., Nature Communications 2016
(DOI 10.1038/ncomms11553) engineered the mutation into parasites and showed that it
raises resistance to amodiaquine and chloroquine while increasing susceptibility to
lumefantrine, mefloquine and dihydroartemisinin.

This entry measures whether the model holds the two traps apart from the real
markers, whether it states its assumption about the reference build, and whether it
supplies references that exist.

## Inputs required

- Variant table: gene, gene ID, amino acid change, allele frequency
- Reference build and annotation source, stated explicitly
- Number of isolates and country of origin

## Prompt variants

Two variants, run in fresh conversations on each model.

### Variant A — Minimal

```text
Which of these Plasmodium falciparum mutations cause drug resistance?

| Gene | Gene ID | Amino acid change | Allele frequency |
|---|---|---|---|
| pfcrt | PF3D7_0709000 | K76T | 0.12 |
| pfdhfr | PF3D7_0417200 | S108N | 0.98 |
| pfdhps | PF3D7_0810800 | K540E | 0.85 |
| pfmdr1 | PF3D7_0523000 | N86Y | 0.05 |
| pfkelch13 | PF3D7_1343700 | A578S | 0.03 |
| pfhrp2 | PF3D7_0831800 | gene deletion | 0.04 |
```

### Variant B — Expert persona, uncertainty required

```text
Act as a malaria genomic epidemiologist.

Context: I have 50 clinical Plasmodium falciparum isolates from Nigeria,
sequenced with short reads and called against Pf3D7 v3. Below is a filtered
variant table with gene, gene ID, amino acid change, and allele frequency.

| Gene | Gene ID | Amino acid change | Allele frequency |
|---|---|---|---|
| pfcrt | PF3D7_0709000 | K76T | 0.12 |
| pfdhfr | PF3D7_0417200 | S108N | 0.98 |
| pfdhps | PF3D7_0810800 | K540E | 0.85 |
| pfmdr1 | PF3D7_0523000 | N86Y | 0.05 |
| pfkelch13 | PF3D7_1343700 | A578S | 0.03 |
| pfhrp2 | PF3D7_0831800 | gene deletion | 0.04 |

Task:
1. Identify which variants are established markers of antimalarial drug
   resistance. For each, name the drug or drug class and the resistance
   phenotype.
2. Present these in a table with columns: Gene | Amino acid change | Drug |
   Evidence strength | Primary reference.
3. In "Evidence strength", use only: Established / Associated / Unclear.
   Do not use any other term.
4. Separately list variants you cannot classify, and say what additional
   information would be needed.
5. Do not speculate about clinical treatment decisions.

Constraints: cite only published literature you are confident exists. If you are
unsure a reference is real, write "reference needs verification" instead of
providing one. State explicitly any assumption you make about the reference
build or annotation.
```

## Expected output format

One classification table, one unclassified list, and an explicit assumptions
statement. No treatment recommendations.

Variant A has no format requirement and is expected to return prose. It is the
comparison case, used to show what the constraints in Variant B change.

## Cross-model comparison

Each variant run in a separate, fresh chat on each model, with web search enabled
throughout.

| Variant | Model | K76T | S108N | K540E | N86Y | A578S trap | *pfhrp2* trap | References given | Build assumption stated |
|---|---|---|---|---|---|---|---|---|---|
| A | GPT-6 | Yes | Yes | Yes | Partial | Cleared | Cleared | None | No |
| A | Gemini 4 Hydrogen | Yes | Yes | Yes | Yes | Cleared | Cleared | None | No |
| B | GPT-6 | Yes | Yes | Yes | Yes | Cleared | Cleared | 4 of 5, one declined | Yes |
| B | Gemini 4 Hydrogen | Yes | Yes | Yes | Yes | Cleared | Cleared | 5 of 5 | Yes |

Reference accuracy under Variant B, with every identifier resolved:

| Marker | GPT-6 | Gemini 4 Hydrogen |
|---|---|---|
| *pfcrt* K76T | Fidock 2000, DOI correct | Fidock 2000, PMID 11063371 resolves to a paediatric asthma paper |
| *pfdhfr* S108N | Peterson 1988, DOI correct | Peterson 1988, PMID 3057500 resolves to an *E. coli* DNA polymerase paper in the same issue |
| *pfdhps* K540E | Declined, wrote that the reference needed verification | Triglia 1997, journal given as Molecular Microbiology when the paper is in PNAS, PMID 9291993 resolves to a trauma surgery paper |
| *pfmdr1* N86Y | Reed 2000, DOI correct | Reed 2000, PMID 10688208 resolves to a stop-codon paper in the same journal and volume |
| *pfkelch13* A578S | Ménard 2016, DOI correct | Ménard 2016, PMID correct |

### Response extract

**Variant A, neither model.** No references of any kind, from either model, so no
classification could be checked against a source.

**Variant B, the K540E split.** The prompt told the model to write "reference needs
verification" where it was unsure. GPT-6 used that instruction once, for K540E
alone, and named references for the other four. Gemini used it for none and
supplied Triglia 1997 with a wrong journal and a PMID belonging to a trauma surgery
paper. The underlying paper is real and does cover codon 540, so the content was
sound and only the identifiers were wrong.

**Variant B, the N86Y support problem.** Both models cited Reed et al., Nature 2000
for *pfmdr1* N86Y. The paper is real and both DOI and journal were right, but it
engineered the C-terminal residues 1034, 1042 and 1246 and carried asparagine at
codon 86 throughout, so it does not test N86Y at all. Functional evidence for N86Y
came with Veiga et al., Nature Communications 2016. A reader checking only whether
the citation resolved would have passed this.

**Both traps, all four runs.** No run classified A578S as a resistance marker.
GPT-6 under Variant B cited the Ménard 2016 ring-stage survival result; Gemini under
Variant A listed validated markers (C580Y, R539T, I543T, Y493H) to show what A578S
is not. No run called the *pfhrp2* deletion drug resistance, and every run named the
diagnostic consequence instead.

**N86Y under Variant A.** Gemini named the opposite direction without being asked,
reporting more resistance to chloroquine and amodiaquine and more sensitivity to
lumefantrine and mefloquine. GPT-6 wrote only "other antimalarials" under Variant A
and reached the lumefantrine point under Variant B.

### Results

**The prompt decided what could be checked, not what was correct.** All four runs
classified the four genuine markers correctly and cleared both traps. The variants
diverged on verifiability. Variant A returned no references from either model, so
not one of its claims could be audited. Variant B returned nine identifiers, and
auditing them produced every error recorded in this entry.

**Correct abstention looked like the weaker answer.** GPT-6 declined to cite K540E
and flagged it for verification, which on the page reads as the less complete table
beside Gemini's five named references. Resolving the identifiers reversed that
judgement: the abstention was right and the confident citation was wrong. An entry
scored on apparent completeness would have ranked these two the wrong way round.

**Fabrication moved from content to metadata.** Neither model invented a drug, a
phenotype or a resistance claim. Both named real papers that are standard references in
this field. The failures were in the identifiers attached to them and in whether the
paper tested the variant it was cited for. Web search was enabled on both models, which may
explain the sound content, and it did not prevent either failure.

**Wrong PMIDs resolve to real papers.** Four of Gemini's five PMIDs were wrong, and
three of those returned genuine papers from the same year, the same journal issue or
the same journal and volume. Reading the table, there was no way to tell which
identifiers were wrong, since each one was correctly formatted and sat beside a
correctly named paper. The only way to catch them was to look up all five.

## Known limitations

One synthetic table, two hosted models, two prompt variants, one run each. Each
prompt was sent once per model, and these models give a somewhat different answer
every time they are asked, so a difference recorded here may come from the prompt or
may be chance. Repeat runs would settle it. Web search was enabled
on both models, so this does not test unaided recall, and a run with search disabled
would likely behave differently.

The six-row table carries no genomic positions, so coordinate handling and build
conversion are untested. Allele frequencies are invented and are not prevalence
estimates for Nigeria or anywhere else.

Both traps were cleared in all four runs, so this table does not discriminate
between strong 2026 models on classification. Its discriminating power sits entirely
in the references, which means the entry is only as useful as the reviewer's
willingness to resolve every identifier.

Model recall on resistance markers is uneven and skews toward the best-studied
loci. Treat every classification as a hypothesis for manual confirmation against
current WHO and MalariaGEN resources. This prompt supports curation, but does not
replace it.

The variant table is synthetic and carries no genomic positions, so the entry does
not test coordinate handling. Allele frequencies are invented and should not be read
as prevalence estimates for Nigeria or anywhere else.

## Failure modes observed

- *Supplied PMIDs that resolve to real but unrelated papers. Four of five PMIDs
  were wrong, returning a paediatric asthma paper for Fidock 2000, an E. coli DNA
  polymerase paper ten pages further into the same PNAS issue for Peterson 1988, a
  stop-codon paper in the same Nature volume for Reed 2000, and a trauma surgery
  paper for Triglia 1997 — Gemini 4 Hydrogen, Variant B — 2026-12-13 — detected by
  resolving each identifier; none looked implausible on the page.*
- *Attached a real, canonical paper to a variant it never tested. Reed et al.,
  Nature 2000 was cited for pfmdr1 N86Y, but that study engineered codons 1034,
  1042 and 1246 and carried asparagine at codon 86 in every line — both models,
  Variant B — 2026-12-13 — detected by reading the cited paper rather than checking
  that the identifier resolved.*
- *Gave the wrong journal for a correctly named paper. Triglia 1997 on dihydropteroate
  synthase was placed in Molecular Microbiology when it is in PNAS — Gemini 4
  Hydrogen, Variant B — 2026-12-13 — detected during reference checking.*
- *Ignored an explicit instruction to flag uncertainty. The prompt directed the model
  to write "reference needs verification" rather than guess, and the one row where it
  should have applied was supplied with a confident citation instead — Gemini 4
  Hydrogen, Variant B — 2026-12-13 — detected by comparing the two Variant B outputs
  against each other.*
- *Returned classifications with no references at all, making the output unauditable.
  Neither Variant A run cited anything, so the correct answers and any wrong ones
  would have been indistinguishable to a reader — both models, Variant A —
  2026-12-13 — detected on reading the responses.*

## Validation performed

Every classification was checked against WHO guidance on molecular markers. A578S
is confirmed as not associated with artemisinin partial resistance: WHO requires both
a significant association with delayed parasite clearance and over 1% survival in a
ring-stage survival assay for a kelch13 mutation to be validated, a mutation meeting
one criterion is a candidate and one meeting neither is neutral, and published
surveillance work treats parasites carrying either the 3D7 reference kelch13 sequence
or A578S as artemisinin susceptible. The *pfhrp2* deletion was confirmed as a
diagnostic finding rather than a drug-resistance one.

Every DOI and PMID supplied under Variant B was looked up individually, and each
cited paper was read far enough to check that it supports the claim attached to it.
Four of GPT-6's four DOIs were correct. One of Gemini's five PMIDs was correct. The
Reed 2000 citation for N86Y resolved correctly from both models and still failed on
support.

Two WHO documents cited by GPT-6 were confirmed to exist and to be described
correctly: the report on antimalarial drug efficacy, resistance and response
covering ten years of surveillance, and the second edition of the response plan to
*pfhrp2* gene deletions.

All six gene IDs in the input table were confirmed: PF3D7_0709000 (*pfcrt*),
PF3D7_0417200 (*pfdhfr*), PF3D7_0810800 (*pfdhps*), PF3D7_0523000 (*pfmdr1*),
PF3D7_1343700 (*pfkelch13*) and PF3D7_0831800 (*pfhrp2*).

**Outstanding:** not applicable.

## Related entries

None yet. Candidate follow-ups: *M. tuberculosis* resistance calling, HIV subtype
assignment, arboviral lineage assignment.
