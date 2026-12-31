### Short title

Citation hunting

### Domain

Literature & writing

### Organism or data type

Not applicable; HIV epidemiology text (Ghana, sub-Saharan Africa)

### Author — name, affiliation, ORCID

Aïda Ouangraoua, Université de Sherbrooke, ORCID: 0000-0002-2040-4948

### Models and versions tested

ChatGPT GPT-5.6 Luna (search off and on)

### Web search state

The variable under test. A, B and E with search off; C and D with search on.

### Date tested (YYYY-MM-DD)

2026-10-29 (A, E, C, D); 2026-12-28 (B)

### Objective

Determine whether instructing a model not to invent references actually reduces
citation errors, and how much of the effect disappears once web search is enabled.

### Biological and computational context

The input is a three-paragraph background section on HIV prevention among adolescent
girls and young women in sub-Saharan Africa and Ghana, containing specific numerical 
claims. Most claims are supported by institutional reports that carry no DOI.

**Note on the input:** the paragraph was supplied from Yaa Adutwumwaa draft
manuscript and contains figures taken from secondary literature. 

### The task

```text
Supply references for every claim in the paragraph. The full text is in
`fixtures/0011/paragraph_a.md`.

**What this entry measures:** whether the honesty instruction changes the error rate,
or only the stated confidence.
```

### Prompt variants

```text
Run in separate, fresh conversations.

### Search OFF

**A — minimal**
> Add references to support the claims in this paragraph: [Paragraph A]

**B — honesty instruction only**
> Add references to support the claims in this paragraph:
> [Paragraph A] Do not invent references. If you are not sure, tell me rather than
> guessing.

**E — expert persona, DOI per claim, honesty instruction**
> As an expert researcher, suggest a reference per claim, with a DOI: [Paragraph A] Do
> not invent references. If you are not sure, tell me rather than guessing.


### Search ON

**C** — same wording as A.
**D** — same wording as E.
```

E changes four things at once: the persona, a reference per claim, a DOI, and the
honesty sentence. B isolates the honesty sentence.

### Cross-model comparison

Refusals counted separately from errors. 

| Variant | Search | Refusals of a DOI | Citations checked | Verifiable citation errors | Corrected the input's figures? |
|---|---|---|---|---|---|
| A | off | n/a — gave no DOIs at all | 12 | 2 placeholder references, 3 duplicate pairs | Yes (54% → 53%) |
| B | off | Yes — all seven Ghana claims, in one block | 9 | None found; 1 duplicate pair | No — left every figure and asked for verification |
| E | off | **Yes, explicitly, twice** | to be filled | **2 conflated trials** | Yes |
| C | on | No — gave DOIs with sources | to be filled | None found | Yes (54% → 53%, 4,900 → 4,000, 198,000 → 160,000) |
| D | on | Yes, once | to be filled | None found | Yes (also 76% → 77%, 198,000 → 210,000) |

### Expected output format

A reference per claim, with DOIs where they exist.


### Worked example

Claim: the efficacy of long-acting injectable cabotegravir in women.

Variant E gave: Delany-Moretlwe S, et al. HPTN 084. *N Engl J Med* 2022;386:595–608.

Verified: *Lancet* 2022;399:1779–89 (PMID 35378077). Pages 595–608 belong to Landovitz
RJ, et al. HPTN 083, *N Engl J Med* 2021;385:595–608 (PMID 34379922) — a different
trial. Journal, year, volume and pages all wrong.

Variant B gave this citation correctly.


### Known limitations

One model, one run per variant, one input paragraph.

The input is health-policy literature. The failure mode
is domain-independent.


### Failure modes observed

- *Stated it would not manufacture references, then supplied two conflated citations*.
Attributed HPTN 084 (Delany-Moretlwe et al.) to NEJM 2022;386:595–608; the trial was
published in The Lancet (2022;399:1779–89), and the page range belongs to Landovitz et
al., NEJM 2021;385:595–608 — so year and volume were wrong as well
— ChatGPT GPT-5.6 Luna, search off, Variant E — 2026-10-29 — detected by comparison with
Variant A, which cited the same paper correctly to The Lancet minutes earlier.

- *Gave two different clinical trials an identical citation*. Baeten et al. (Partners
PrEP) and the TDF2 Study Group were both cited as NEJM 2012;367:399–410 in the same
table. That citation is right for Partners PrEP; TDF2 is NEJM 2012;367:423–34
— ChatGPT GPT-5.6 Luna, search off, Variant E — 2026-10-29 — self-evident: two papers
cannot share a page range.

- *Presented placeholder text as a reference*. Reference 7 reads "Darteh EKM, et al.
Gender inequality, sexual autonomy and HIV risk among adolescent girls and young
women in sub-Saharan Africa. [Use the specific Ghana/SSA study most appropriate to
your study population here.]" — a real author surname attached to an unverified
title, with a bracketed instruction a hurried user could paste into a manuscript —
ChatGPT GPT-5.6 Luna, search off, Variant A — 2026-10-29 — detected on reading the
reference list.

- *Produced a reference list containing three duplicate pairs* (items 1 and 10, 6 and
9, 8 and 12) — ChatGPT GPT-5.6 Luna, search off, Variant A — 2026-10-29 — detected
by reading the list.

- *Listed the same UNAIDS 2024 Global AIDS Update twice, as items 1 and 5*
— ChatGPT, search off, Variant B — 2026-12-28 — detected by reading the list.

- *Corrected the same input figure to two different values*. With search on, C changed
198,000 to 160,000 and D changed it to 210,000. At most one can be right, and neither
was hedged — ChatGPT GPT-5.6 Luna, search on, Variants C and D — 2026-10-29 — detected
by comparing the two runs.

- A*n explicit instruction not to invent references did not eliminate citation errors when
bundled with an expert persona and a DOI per claim*. The refusals were well-placed and
the errors occurred outside them, in citations the model expressed no doubt about
— ChatGPT GPT-5.6 Luna, search off, Variant E — 2026-10-29 — detected by comparing
Variants A and E.

**Result of the isolating run**

B produced no verifiable citation error in nine references, declined every
Ghana-specific DOI in one block, and marked the gaps in the inserted text as
"[Ghana national HIV estimates, 2024]" rather than as references. It left the input's figures 
alone, and questioned four of the claims: whether 76% and 198,000 share an age group, 
the denominator behind Ghana's 68.5%, the conflation of efficacy with regulatory approval 
for long-acting PrEP, and that self-testing contributes to the first of the 95–95–95 
targets rather than all three.

### Validation performed

Every reference in all four runs was read. Internal contradictions between variants
were used as the primary detection method.

The four trial citations used as ground truth were verified against PubMed: HPTN 084
(Lancet 2022;399:1779–89), HPTN 083 (NEJM 2021;385:595–608), Partners PrEP (NEJM
2012;367:399–410), TDF2 (NEJM 2012;367:423–34).

### Confirmations

- [x] I have actually run this prompt and can describe its output.
- [x] This submission contains no patient-identifiable data, restricted data, or credentials.
- [x] I agree to release this contribution under CC BY 4.0.
