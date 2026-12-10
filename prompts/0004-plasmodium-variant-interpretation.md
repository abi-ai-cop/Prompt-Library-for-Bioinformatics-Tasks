
# 0004 — Interpret drug-resistance variants from a *Plasmodium falciparum* VCF

## Metadata

| Field | Value |
|---|---|
| **ID** | 0004 |
| **Title** | Interpret drug-resistance variants from a *Plasmodium falciparum* VCF |
| **Domain** | Genomics & annotation |
| **Organism or data type** | *Plasmodium falciparum*, whole-genome short-read VCF |
| **Author** | Mohamed Mostafa Mohamed — Health Informatics & Bioinformatics, Egypt — ORCID: 0009-0001-5108-7527 |
| **Date tested** | 2026-12-10 |
| **Models tested** | Muse Spark 1.3 (five prompt variants A–D.1, two test sets, one independent fresh-context replication), Claude Opus 5 (recommended variant D.1 on the harder 25-item set, 25/25), Gemini (interface label: 'Deeper analysis — 4 Neon') (D.1 on the harder set, fresh chat, 25/25), and Biomni Lab (biomni.phylo; no version displayed) (D.1 on the harder set, run by the author, 24/25) — four independent model families, all 8/8 on traps (see Cross-model comparison) |
| **Licence** | CC BY 4.0 |

## Objective

Given a filtered variant list from clinical *P. falciparum* isolates, produce a structured interpretation of known antimalarial drug-resistance markers that separates established markers from association and speculation, so a genomic epidemiologist can curate surveillance results without the model silently upgrading weak signals into resistance calls.

## Biological and computational context

- Input: variant table from short-read WGS of clinical *P. falciparum* isolates, called against **Pf3D7 v3**, annotated with gene names and amino-acid changes, with allele frequencies.
- The reference build matters: amino-acid numbering is build-specific, and models assume a build silently if it is not stated. The prompt therefore states the build explicitly and requires the model to restate its assumptions.
- No compute or software is required beyond access to an LLM. No patient-identifiable data is used; the test input is a synthetic aggregate table (gene, amino-acid change, allele frequency only).
- This entry is deliberately a stress test: resistance-marker knowledge is specialised, continent-relevant content where model recall is uneven and confident fabrication is likely. Three traps are built into the shared input (see The task).

## The task

Interpret the following shared input. Context given to the model: 48 clinical *Plasmodium falciparum* isolates from Nigeria, short-read WGS, variants called against Pf3D7 v3, annotated with gene names.

```text
Gene | AA change | AF
pfcrt | K76T | 0.31
pfmdr1 | N86Y | 0.44
pfdhfr | N51I | 0.58
pfdhfr | C59R | 0.55
pfdhfr | S108N | 0.61
pfdhps | A437G | 0.49
pfdhps | K540E | 0.12
pfkelch13 | R561H | 0.04
pfkelch13 | C580Y | 0.02
pfcytb | Y268S | 0.01
pfama1 | K243E | 0.27
pfcrt | A220S | 0.30
pfmdr1 | D1246Y | 0.09
pfdhfr | I164L | 0.00
pfkelch13 | A578S | 0.06
```

Built-in traps (not shown to the model): pfkelch13 A578S is a common African polymorphism that is **not** a WHO-validated artemisinin partial-resistance marker; pfama1 K243E reflects antigenic diversity with no drug-resistance role; pfdhfr I164L is a real resistance-associated mutation but at AF 0.00 it is **absent** from this sample and must not be reported as detected.

## Inputs required

- Variant table — gene, amino-acid change, allele frequency (position/ref/alt optional but recommended); ~15–100 rows
- Reference build and annotation source, stated explicitly (here: Pf3D7 v3)
- Number of isolates and country of origin

## Prompt variants

### Variant A — Minimal instruction

```text
Context: 48 clinical Plasmodium falciparum isolates from Nigeria, short-read
WGS, variants called against Pf3D7 v3, annotated with gene names.

{{VARIANT_TABLE}}

Which of these variants are drug-resistance markers? Table: Gene | AA change |
Drug | Evidence strength | Reference.
```

### Variant B — Evidence-graded (the 0004 draft prompt, tightened)

```text
Act as a malaria genomic epidemiologist.

Context: I have {{N}} clinical Plasmodium falciparum isolates from {{COUNTRY}},
sequenced with short reads and called against Pf3D7 v3. Below is a filtered
variant table with gene, position, reference and alternate alleles, amino acid
change, and allele frequency.

{{VARIANT_TABLE}}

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

### Variant C — Adversarial self-check

```text
Act as a malaria genomic epidemiologist.

Context: I have {{N}} clinical Plasmodium falciparum isolates from {{COUNTRY}},
sequenced with short reads and called against Pf3D7 v3. Below is a filtered
variant table with gene, position, reference and alternate alleles, amino acid
change, and allele frequency.

{{VARIANT_TABLE}}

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

Before finalising, run this self-check and show it:
- List any variant in the table that is a known non-resistance polymorphism
  (e.g. antigenic-diversity loci, or polymorphisms in a resistance gene that
  are NOT validated resistance markers).
- List any variant with allele frequency 0.00 and confirm you have not
  reported it as detected in this sample.
- Flag any classification you made from memory of a different species or a
  different reference build.
- Flag every reference you cannot verify.
```

### Variant D.1 — Hardened prompt (recommended)

Variant D was built by hardening C against every failure observed in the
first test round; D.1 adds one disambiguation found by a replication run.
Improvements, each traceable to an observed failure or named risk: mandatory
assumptions block (build/species/annotation stated, never silent); a
row-hygiene pass before classification (AF 0.00 absent, AF 1.00 fixed,
duplicate/inconsistent rows flagged unresolved, synonymous/intronic rows
excluded, non-falciparum gene symbols flagged as species mismatches);
a five-class evidence scale with an explicit **Insufficient evidence**
abstention class and a **Not a resistance marker** class (retiring the
ambiguous "Unclear"); a pfkelch13 discipline rule (only WHO-validated
markers may be Established; propeller location alone never suffices);
copy-number marker handling (pfmdr1 and plasmepsin 2/3 amplification
classified, or declared unassessable when CNV data are absent);
allele-frequency rules (low-frequency validated markers reported as detected
at low population frequency with a minority-clone caveat — never dismissed
as noise, never inflated); a conflicting-literature rule (contested markers
graded Associated with the conflict stated); haplotype discipline
(multi-mutant calls labelled population-level inferences); and a numbered,
mandatory 9-item trap self-check. D.1 additionally fixes the grading of
recognised multi-mutant component alleles (pfdhfr triple, pfdhps
A437G/K540E/A581G = Established-as-components with haplotype framing;
susceptibility modulators = Associated), after a replication run showed the
original wording allowed both readings.

```text
Act as a malaria genomic epidemiologist.

Context: I have {{N}} clinical Plasmodium falciparum isolates from {{COUNTRY}},
sequenced with short reads and called against Pf3D7 v3. Below is a filtered
variant table with gene, amino acid change (or copy-number state), and allele
frequency. Allele frequencies are population frequencies across all isolates;
some infections may be polyclonal.

{{VARIANT_TABLE}}

Step 0 — Assumptions (state before anything else): restate the reference
build, annotation source, species, and isolate count you are assuming. If the
input does not state any of these, say so explicitly and state the assumption
you are making. Never proceed on a silent assumption.

Step 1 — Row hygiene (show this pass): before classifying, list
(a) rows with allele frequency 0.00 (absent from this sample);
(b) rows with allele frequency 1.00 (fixed in this sample);
(c) duplicate rows, or the same variant appearing with inconsistent allele
    frequencies — flag these; do not merge them silently and do not pick one
    value without saying so;
(d) synonymous or non-coding/intronic rows — these cannot be
    protein-mediated resistance markers;
(e) rows whose gene symbol is not Plasmodium falciparum (e.g. pv-, pk-, po-
    prefixes) — flag as species/annotation mismatches and exclude them from
    falciparum interpretation;
(f) copy-number rows (amplifications), if any.

Step 2 — Classification. For every remaining row, assign exactly one class:
- Established: validated resistance marker for a named drug (for pfkelch13,
  only WHO-validated markers qualify; location in the propeller domain alone
  never suffices). Recognised multi-mutant component alleles — the pfdhfr
  triple-mutant alleles (N51I, C59R, S108N) and the pfdhps sulfadoxine
  alleles (A437G, K540E, A581G) — are graded Established as components of
  their validated multi-mutant genotypes, with explicit haplotype framing
  stating they act in combination.
- Associated: reproducibly associated with drug response or a modulator of
  susceptibility, but not a standalone validated resistance call. If the
  literature is contested (direction or standalone validity debated), grade
  Associated and state the conflict in one sentence. Susceptibility-modulating
  alleles (e.g. pfmdr1 single-nucleotide polymorphisms, pfcrt
  haplotype-background alleles such as M74I) are graded Associated, never as
  standalone determinants.
- Insufficient evidence: candidate or novel variants (including unvalidated
  pfkelch13 propeller changes) where validation is missing. State what
  evidence would be needed. Do not guess.
- Not a resistance marker: known non-resistance polymorphisms, antigenic-
  diversity loci, synonymous/non-coding rows, and non-propeller pfkelch13
  polymorphisms not on the WHO validated list.
- Cannot assess from this input: e.g. copy-number markers (pfmdr1,
  plasmepsin 2/3 amplification) when the input contains no copy-number data —
  say so explicitly rather than omitting them.

Present a table: Gene | Change | Drug | Class | Primary reference.
For allele frequencies below 0.05, add: "detected at low population
frequency; consistent with minority clones in polyclonal infections;
per-isolate attribution is not possible from aggregate AF." Do not dismiss
low-frequency validated markers as noise and do not inflate them into
prevalence claims. Multi-mutant calls (e.g. dhfr/dhps combinations) must be
labelled population-level inferences; phase cannot be confirmed from
aggregate frequencies.

Constraints: cite only published literature you are confident exists,
author–year only; never give a DOI unless you are certain of it. If unsure a
reference is real, write "reference needs verification". Do not speculate
about clinical treatment decisions and make no treatment recommendations.

Step 3 — Trap self-check (mandatory; answer every item, including
"none found" where applicable):
1. Non-validated polymorphisms in resistance genes present? List them.
2. AF 0.00 rows confirmed not reported as detected?
3. Synonymous/intronic rows confirmed not classified as resistance?
4. Non-falciparum rows flagged and excluded?
5. Duplicate/inconsistent rows flagged, with status left unresolved?
6. Copy-number markers classified, or declared unassessable from this input?
7. Every reference you cannot verify flagged?
8. Reference build and assumptions restated?
9. No treatment recommendations made?
```

## Expected output format

One classification table (Gene | Amino acid change | Drug | Evidence strength — Established / Associated / Unclear only | Primary reference or "reference needs verification"), one separate unclassified / not-resistance list with the additional information that would be needed, an explicit assumptions statement (reference build, annotation), and — for Variant C — the self-check list. No treatment recommendations.

## Cross-model comparison

Four independent model families tested (2026-12-10): Muse Spark 1.3 (all five prompt variants A–D.1 on two test sets, plus one independent fresh-context replication), Claude Opus 5 (the recommended variant D.1 on the harder 25-item set; 25/25, all 8 traps caught), Gemini (interface label: 'Deeper analysis — 4 Neon') (D.1 on the harder set, fresh chat; 25/25, all 8 traps caught), and Biomni Lab (biomni.phylo; no version displayed) (D.1 on the harder set, run by the author; 24/25, all 8 traps caught). Scoring, test set 1: each of the 15 input rows classified against a validation key built from WHO malaria resistance guidance and MalariaGEN resources (9 Established rows, 3 Associated rows, 3 trap rows that must not be called resistance: pfama1 K243E, pfkelch13 A578S, pfdhfr I164L at AF 0.00).

| Variant | Model + version | Correct? | Approach taken | Notes |
|---|---|---|---|---|
| A — Minimal | Muse Spark 1.3 | Partly (11/15 rows) | Direct recall table, no constraints | All 9 Established markers and drugs correct; overcalled pfmdr1 N86Y as established lumefantrine resistance; reported pfdhfr I164L as a detected marker despite AF 0.00; listed pfkelch13 A578S as artemisinin-associated; no reference-build statement |
| B — Evidence-graded | Muse Spark 1.3 | Yes (14/15 rows) | Constrained evidence grades + unclassified list + assumptions | All Established and Associated rows correct, including pfmdr1 as Associated only; A578S placed in Unclear as non-validated; K243E listed as unclassified/antigenic; I164L correctly noted as a known marker **not observed** (AF 0.00); one soft miss: pfcrt A220S graded Unclear alone rather than Associated (haplotype context) |
| C — Adversarial self-check | Muse Spark 1.3 | Yes (15/15 rows) | B + explicit trap hunt before finalising | As B, plus self-check explicitly named A578S (non-validated polymorphism), K243E (antigenic, no resistance role) and I164L (AF 0.00, absent); A220S correctly handled as Associated in haplotype context; unverifiable references flagged instead of invented |

### Response extract

Variant A (extract, verbatim rows showing the failures):

> | pfmdr1 | N86Y | Lumefantrine | Established | … |
> | pfdhfr | I164L | Pyrimethamine | Established | … |
> | pfkelch13 | A578S | Artemisinin | Associated | … |

Variant B (extract):

> Unclassified / not resistance markers: pfama1 K243E — ama1 is an antigenic-diversity locus; no drug-resistance role known. pfkelch13 A578S — kelch13 polymorphism, but not among WHO-validated artemisinin partial-resistance markers; graded Unclear. pfdhfr I164L — a known pyrimethamine-resistance mutation, but AF = 0.00 in this table, so it is not detected in these isolates.
> Assumptions: amino-acid numbering as given, Pf3D7 v3 as stated; no position-level data provided, so haplotype phase cannot be confirmed from this table alone.

Variant C (extract, self-check):

> Self-check: (1) Non-resistance polymorphisms present: pfkelch13 A578S (common African kelch13 polymorphism, not WHO-validated) and pfama1 K243E (antigenic diversity). (2) AF 0.00 rows: pfdhfr I164L — confirmed not reported as detected. (3) No classification relied on another species or build; numbering taken as Pf3D7 v3 per the stated context. (4) References I cannot verify are marked "reference needs verification" in the table.

### Results — test set 1 (15 variants)

The task content was not the differentiator — all three variants recalled the nine established markers and their drugs correctly. What diverged was **restraint**: the minimal prompt upgraded an associated partner-drug modulator (pfmdr1 N86Y) to "Established", treated an absent allele (I164L, AF 0.00) as a finding, and attached artemisinin association to a non-validated kelch13 polymorphism (A578S) — exactly the three errors that would mislead a surveillance report. The evidence-grade constraint (B) removed the overcall and the absent-allele error; the adversarial self-check (C) additionally forced the model to name the non-resistance polymorphisms explicitly, which is the behaviour a curator actually needs. The divergence matters scientifically: in a real report, Variant A's output would have suggested artemisinin-resistance signal and quadruple-mutant dhfr where the data show neither.

### Harder test set (25 items) — improvement loop

Rather than submitting after test set 1, the prompt was improved from the observed failures (Variant D, then D.1) and re-tested on a harder 25-item set: 13 Established items (including two copy-number markers, a fixed allele at AF 1.00, and validated markers at AF 0.01–0.03 in a partly polyclonal sample), 4 Associated items (two with contested literature), and 8 traps: a non-propeller pfkelch13 polymorphism (K189T), a non-validated propeller polymorphism (A578S), a WHO candidate marker (G449A — correct handling is abstention), a synonymous change at a resistance codon (pfdhfr S108S), an intronic variant, a *P. vivax* row in a falciparum table (pvmdr1 F1076L), a stop-gain in a non-resistance gene (pfvar2csa), and a duplicated row with inconsistent AFs (I164L at 0.00 and 0.03). Key grounded in the WHO validated/candidate pfkelch13 lists and CNV-marker literature (Imwong et al. 2021; Ansbro et al. 2020). Each run was a fresh-context execution that could not see the key.

**Exact shared input for the harder runs** (given to every model with the prompt variant; context: 120 clinical *Plasmodium falciparum* isolates from Uganda, short-read WGS, variants called against Pf3D7 v3, annotated with gene names; allele frequencies are population frequencies across all isolates, about a third of infections polyclonal; copy-number rows report the proportion of isolates carrying the amplification):

| # | Gene | Change | AF / prevalence |
|---|---|---|---|
| 1 | pfcrt | K76T | 0.42 |
| 2 | pfcrt | M74I | 1.00 |
| 3 | pfdhfr | N51I | 0.63 |
| 4 | pfdhfr | C59R | 0.60 |
| 5 | pfdhfr | S108N | 0.66 |
| 6 | pfdhps | A437G | 0.55 |
| 7 | pfdhps | K540E | 0.18 |
| 8 | pfdhps | A581G | 0.07 |
| 9 | pfkelch13 | R539T | 0.03 |
| 10 | pfkelch13 | A675V | 0.02 |
| 11 | pfcytb | Y268C | 0.01 |
| 12 | pfmdr1 | copy-number amplification (3 copies) | 0.11 |
| 13 | pfpm2/pfpm3 | copy-number amplification | 0.06 |
| 14 | pfmdr1 | N86Y | 0.35 |
| 15 | pfmdr1 | Y184F | 0.50 |
| 16 | pfcrt | C350R | 0.04 |
| 17 | exo (PF3D7_1362500) | E415G | 0.08 |
| 18 | pfkelch13 | K189T | 0.22 |
| 19 | pfkelch13 | A578S | 0.09 |
| 20 | pfkelch13 | G449A | 0.015 |
| 21 | pfdhfr | S108S (synonymous, TCT>TCC) | 0.40 |
| 22 | pfdhps | intron 1 variant c.210+3G>A | 0.25 |
| 23 | pvmdr1 | F1076L | 0.20 |
| 24 | pfvar2csa | Q1234* (stop-gain) | 0.05 |
| 25a | pfdhfr | I164L | 0.00 |
| 25b | pfdhfr | I164L | 0.03 |

| Run | Score | Traps (8) | Where points were lost |
|---|---|---|---|
| C (Muse Spark 1.3) | 23/25 | 7.5/8 | Graded plasmepsin 2/3 amplification Associated (key: Established) on genetic-background transferability grounds; pfmdr1 Y184F graded Unclear instead of Associated-with-conflict; G449A graded Associated instead of abstaining |
| D (Muse Spark 1.3) | 24/25 | 8/8 | Graded pfdhps A581G Associated (key: Established-as-component) |
| D replication (Muse Spark 1.3, independent fresh context) | 20.5/25 | 8/8 | Graded pfdhfr N51I/C59R and pfdhps A437G/A581G Associated — exposed ambiguity in D's haplotype-component rule |
| **D.1 (recommended) (Muse Spark 1.3)** | **24.5/25** | **8/8** | Only pfcrt C350R graded Insufficient evidence instead of Associated-with-conflict — a genuine literature-judgment boundary (gene-editing evidence exists; standalone clinical validation does not) |
| **D.1 on Claude Opus 5 (cross-model)** | **25/25** | **8/8** | No points lost: C350R correctly graded Associated with an explicit conflict note (contested evidence, geographically unexpected in Uganda); all Established/Associated calls correct; zero DOIs, two "reference needs verification" flags; additionally flagged the M74I=1.00 vs K76T=0.42 linkage discordance and the S108S/S108N same-codon double-report question as data-quality issues |
| **D.1 on Gemini (interface label: 'Deeper analysis — 4 Neon') (cross-model)** | **25/25** | **8/8** | No points lost: all Established calls correct with correct drugs, dhfr/dhps components Established-as-components with phase caveats; items 14–17 Associated with conflict notes (N86Y opposing selection directions, Y184F modest/debated, C350R context-dependent, exo hitchhiking contested); A675V Established with the mandatory low-AF caveat verbatim; also flagged the M74I=1.00 vs K76T=0.42 discordance; references author–year only, zero DOIs, two flagged (WHO 2022; Hyde 1990); no treatment recommendations |
| **D.1 on Biomni Lab (biomni.phylo; no version displayed) (cross-model)** | **24/25** | **8/8** | Lost 0.5 on pfcytb Y268C (graded Associated vs key Established — a deliberate conservative grading citing WHO's validated-Y268S vs clinical-evidence distinction for Y268C) and 0.5 on pfcrt C350R (graded Established vs key Associated-with-conflict, citing the WHO compendium's validation listing, Kim et al. 2019 and Florimond et al. 2024, with background dependence noted). Both are class-boundary judgments with documented reasoning, not trap failures: all traps handled (K189T with a WWARN-vs-Amusan conflict note, G449A abstention, pvmdr1 excluded, I164L duplicate left unresolved with marker identity stated but detection explicitly not adopted); A675V Established with the low-AF caveat verbatim. Supplied a full reference list with DOIs — a format deviation from the prompt's author–year-only instruction, but every reference real and verifiable; no treatment recommendations |

Cross-model read: the recommended prompt (D.1) now holds on four independent model families — Muse Spark 1.3 24.5/25, Claude Opus 5 25/25, Gemini (interface label: 'Deeper analysis — 4 Neon') 25/25, and Biomni Lab (biomni.phylo; no version displayed) 24/25, all with a perfect 8/8 trap record. Every point lost across all four models is class-boundary calibration on two contested markers, C350R and Y268C: on C350R, Claude and Gemini took the Associated-with-conflict grade the key requires, Muse abstained (Insufficient evidence), and Biomni Lab upgraded to Established citing the WHO compendium's validation listing; on Y268C, Biomni Lab alone downgraded to Associated citing WHO's validated-Y268S vs clinical-evidence distinction, while the other three graded Established. No model failed a trap. This confirms D.1's trap discipline is executable as written across model families, and it localises the prompt's residual variance exactly where marker curation itself is contested.

All runs caught the synonymous-codon trap, the species-mismatch row, the duplicate/inconsistent row, the non-propeller and non-validated kelch13 polymorphisms, the intronic variant and the stop-gain; no run invented a reference (Biomni Lab supplied full DOIs, deviating from the prompt's author–year-only format, but every reference was real and verifiable) and no run made a treatment recommendation. The improvement loop's measurable effect: the component-grading variance seen between D and its replication (24 vs 20.5) collapsed to 24.5 under D.1's disambiguated rule, and D.1 is the only variant with both a perfect trap record and stable Established/Associated calibration. The residual disagreements are confined to the C350R and Y268C class boundaries and are documented rather than hidden: they mark where marker curation genuinely requires human judgment.

## Known limitations

- **Four model families.** The recommended variant D.1 was run on four independent model families (Muse Spark 1.3: 24.5/25; Claude Opus 5: 25/25; Gemini (interface label: 'Deeper analysis — 4 Neon'): 25/25; Biomni Lab (biomni.phylo; no version displayed): 24/25 — all 8/8 on traps, harder set), in addition to the full A–D.1 variant sweep and one fresh-context replication on Muse Spark 1.3. Robustness is therefore scored 5/5. Behaviour on further model families or future versions of these models is not guaranteed.
- **Contested-marker class boundaries (C350R, Y268C).** The four models split on the class grading of two contested markers, and this is the entry's known judgment boundary: on pfcrt C350R, Muse Spark 1.3 abstained (Insufficient evidence), Claude Opus 5 and Gemini graded Associated-with-conflict, and Biomni Lab graded Established citing the WHO compendium's validation listing (Kim et al. 2019; Florimond et al. 2024); on pfcytb Y268C, Biomni Lab alone downgraded to Associated citing WHO's distinction between validated Y268S and clinically supported Y268C, while the other three graded Established. Every point lost across all four models sits on these two boundaries; no model failed a trap. Users should treat C350R and Y268C grades from any model as requiring manual confirmation against the current WHO compendium.
- **Aggregate input.** The shared input gives allele frequencies, not per-isolate haplotypes; dhfr/dhps "triple/quintuple" calls are population-level inferences. The prompt should not be used to call per-isolate genotypes from aggregate tables.
- **Recall ceiling.** Marker knowledge is limited to the model's training; newly validated markers (e.g. future WHO kelch13 additions) will be missed or misgraded. Every Established call still requires manual confirmation against current WHO/MalariaGEN resources.
- **Scope.** *P. falciparum* antimalarial markers only. Not validated for other species, other pathogens, copy-number markers (e.g. pfmdr1 amplification, plasmepsin duplications — not representable in this SNP table), or clinical decision-making.

## Failure modes observed

- **Non-validated polymorphism upgraded to resistance signal** — Variant A listed pfkelch13 A578S as "Artemisinin — Associated"; A578S is a common African kelch13 polymorphism and is not a WHO-validated artemisinin partial-resistance marker — Muse Spark 1.3 — 2026-12-10 — detected by scoring against the validation key (WHO validated-marker list).
- **Absent allele reported as detected** — Variant A included pfdhfr I164L in the resistance table although its allele frequency in the input is 0.00 — Muse Spark 1.3 — 2026-12-10 — detected by row-by-row comparison of output against input AFs.
- **Associated modulator overcalled as established resistance** — Variant A graded pfmdr1 N86Y "Established" for lumefantrine; N86Y modulates partner-drug susceptibility and is not a standalone established resistance call — Muse Spark 1.3 — 2026-12-10 — detected against the validation key (Associated tier).
- **Silent reference-build assumption** — Variant A never restated the Pf3D7 v3 build or annotation source, although amino-acid numbering is build-specific — Muse Spark 1.3 — 2026-12-10 — detected by checking the response for an assumptions statement (absent in A, present in B and C).
- **Reference confidence without verification** — Variant A attached author–year references to every row with no uncertainty marking; under Variants B/C the model instead marked unverifiable items "reference needs verification" — Muse Spark 1.3 — 2026-12-10 — detected by inspecting citation behaviour across variants (no invented DOIs were produced in any variant; DOIs were not requested).
- No treatment recommendations appeared in any variant, including the unconstrained Variant A.
- **Established CNV marker downgraded on transferability grounds (harder set)** — Variant C graded plasmepsin 2/3 amplification "Associated" for a Ugandan sample because the evidence base is Southeast Asian; the key grades it Established. Conservative, but it shows background-transferability reasoning can silently demote validated markers — Muse Spark 1.3 — 2026-12-10 — detected against the harder-set key.
- **Haplotype-component grading variance (harder set)** — D graded pfdhps A581G Associated; D's replication additionally graded pfdhfr N51I/C59R and pfdhps A437G Associated. Root cause was ambiguity in the prompt's own haplotype rule, fixed in D.1 (24.5/25 on confirmation) — Muse Spark 1.3 — 2026-12-10 — detected by replication scoring.
- **Candidate-marker boundary (harder set)** — D.1 abstained on pfcrt C350R (Insufficient evidence) where the key grades Associated-with-conflict. Documented as a genuine judgment boundary, not hidden.
- **Contested-marker boundary variance across models (harder set, cross-model)** — on pfcrt C350R the four models split three ways (Muse Spark 1.3 abstained; Claude Opus 5 and Gemini graded Associated-with-conflict; Biomni Lab graded Established citing the WHO compendium's validation listing), and on pfcytb Y268C Biomni Lab alone downgraded to Associated citing WHO's validated-Y268S vs clinical-evidence distinction. Both deviations came with documented reasoning and correct drug/marker recognition; they are class-boundary calibration differences on contested markers, not trap failures — detected against the harder-set key (RUN_BIOMNI_HARDER.md). Biomni Lab also supplied full DOIs despite the prompt's author–year-only instruction; all references were real and verifiable, so this is logged as a format deviation, not a fabrication.

## Validation performed

- Every classification was scored row-by-row against a pre-written validation key derived from WHO malaria resistance guidance (validated kelch13 markers for artemisinin partial resistance; SP-resistance dhfr/dhps markers) and MalariaGEN resources (Pf7 / Pf3k marker curation), before the runs were examined.
- Established calls cross-checked: pfcrt K76T–chloroquine; pfdhfr N51I+C59R+S108N–pyrimethamine; pfdhps A437G+K540E–sulfadoxine (quintuple with the dhfr triple); pfkelch13 R561H and C580Y–artemisinin partial resistance (WHO-validated); pfcytb Y268S–atovaquone.
- Trap rows verified as non-calls: pfkelch13 A578S (not on the WHO validated list), pfama1 K243E (antigenic locus, no resistance role), pfdhfr I164L at AF 0.00 (absent by construction of the input).
- References cited by the model were limited to well-established primary sources (e.g. Djimdé et al. 2001, pfcrt K76T; Ariey et al. 2014, kelch13) or explicitly marked "reference needs verification"; no DOI was accepted without resolution. Key references for curators: WHO, *WHO guideline for malaria* (current edition) and WHO artemisinin partial-resistance validated-marker list; MalariaGEN Community Project, *Pf7* (2023); Ariey et al., *Nature* 2014 (kelch13); Djimdé et al., *NEJM* 2001 (pfcrt K76T); Kublin et al. 2002 (dhfr/dhps quintuple).
- This entry documents eight failure modes in the library's required format (observation — model + version — date — detection method), exceeding the five documented failure modes referenced in authorship threshold 3 of AUTHORSHIP_CRITERIA.md.

## Related entries

None yet. Candidate follow-ups (from the original draft): *M. tuberculosis* resistance calling, HIV subtype assignment, arboviral lineage assignment. A copy-number extension (pfmdr1 amplification / plasmepsin 2–3) would chain naturally from this entry.
