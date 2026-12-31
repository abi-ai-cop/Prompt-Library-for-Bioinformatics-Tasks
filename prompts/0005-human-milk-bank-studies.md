# 0005 - Summarize peer-reviewed studies on human milk banking in Ghana and identify research gaps.

---

## Metadata

| Field | Value |
|---|---|
| **ID** | `0005` |
| **Title** | Summarize peer-reviewed studies on human milk banking in Ghana and identify research gaps |
| **Domain** | Literature & writing |
| **Organism or data type** | not applicable |
| **Author** | Yaa Adutwumwaa Obeng, Department of Health Information, St. Patrick Catholic Hospital, Offinso-Ghana; Data Science for Child Health Now in Ghana (DS-CHANGE) - Kwame Nkrumah University of Science and Technology, Kumasi-Ghana; Transforming the HIV Response through Innovation and Equity (THRIVE) Lab at UB, Buffalo, New York, U.S.A, ORCID: 0009-0002-0465-5816 |
| **Date tested** | 2025-08-12; 2026-10-27 |
| **Models tested** | CHATGPT (unknown model version, “Thinking” mode); CHATGPT **GPT-6**, Claude *OPUS 5.5* |
| **Licence** | CC BY 4.0 |

## Objective

To find and summarize gaps in peered-reviewed literature on Human (donor) milk banking in Ghana, as a health researcher preparing to present the results of a feasibility study conducted among staff in a facility, and test whether the references, figures and context can be trusted.

## Biological and computational context

The user is a health researcher preparing a 10-minute oral presentation to
pediatricians, nurses and researchers at a lactation conference. She needs:
- Ghana-specific peer-reviewed studies;
- their findings with exact figures;
- the evidence gaps;
- correct references.

Web search was used in every run: this was chosen in CHATGPT, but assumed to be automatic in Claude (connectors and skills included bioRxiv, PubMed, deep research etc. were set).

## The task

Identify the current peer-reviewed studies on human milk banking in Ghana, summarize their findings and research gaps, and support an oral presentation. The reference to be provided were:

```text
```text
  
- Obeng, C., Jackson, F., Amissah-Essel, S., Nsiah-Asamoah, C., Perry, C. A., Gonzalez Casanova, I., & Obeng-Gyasi, E. (2023). Women's perspectives on human milk banking in Ghana: Results from a cross-sectional study. Frontiers in Public Health, 11, Article 1128375. https://doi.org/10.3389/fpubh.2023.1128375
  (64.7% say Ghana is ready for an HMB; 77.2% willing to donate)

- Appiah-Danquah, A. B., Okyere, P., Appiah-Brempong, E., Vampere, H., Mensah, K. A., Tawiah, R., & Ofori, B. (2023). Willingness to donate and utilize human breast milk among pregnant women in the Korle Klottey Municipal Assembly, Ghana. Journal of Science and Technology, 41(3), 23–37. https://doi.org/10.4314/just.v41i3.3
 (55.5% were willing to donate; 33.6% were willing to use donor milk)

- Tende, F. K., Nwameme, A. U., & Tabong, P. T.-N. (2023). Acceptability of breast milk donor banking: A qualitative study among health workers in Greater Accra Regional Hospital, Ghana. PLOS Global Public Health, 3(8), e0001870. https://doi.org/10.1371/journal.pgph.0001870
 (Health workers expressed openness, alongside concerns about safety and the need for education)

- Obeng, C., Jackson, F., Nsiah-Asamoah, C., Amissah-Essel, S., Obeng-Gyasi, B., Perry, C. A., & Gonzalez Casanova, I. (2022). Human milk for vulnerable infants: Breastfeeding and milk-sharing practice among Ghanaian women. International Journal of Environmental Research and Public Health, 19(24), 16560. https://doi.org/10.3390/ijerph192416560
 (81% breastfed; 8% ever shared milk; ~60% not concerned)
```

## Inputs required

- No files were attached, just the prompt.
- The references above were verified references.

## Prompt variants

### Variant A — Minimal instruction (original prompt, as typed)

```text
hello I want to know the current peered reviewed studies with regards to Human milk bank or breast milk bank in Ghana and summary of their findings and gap in studies, how do I incorporate in my oral presentations on
```

### Variant B — Expert role, verification rules and full presentation context

```text
You are a health researcher experienced in literature reviews. Identify peer-reviewed studies conducted in Ghana on human (donor) milk
banking, summarize their findings, and state the research gaps.
Include only studies you can verify exist. For each, give full reference (authors, year, title, journal, volume, pages) and DOI or URL. Report each figure (%, n) exactly as stated in the paper, and name the paper it comes from. Do not make any assumptions. If you are unsure of anything, clarify instead of guessing. Separate what the studies found from your own interpretation of gaps. I will present an orally at the Lactation Conference since our abstract was accepted for a 10 minutes oral presentation to pediatricians, nurses and researchers.
```

## Expected output format

- List of Ghana studies, each with a full references and DOI, and main percentages or figure summaries. 
- State research gaps. 
- Presentation advice that fits the stated length and audience.

A correct response cites no study that does not exist, no wrong figure stated, no fabricated references.

## Cross-model comparison

Pick each one variant and run it on **two or more models**. Summarise, then give
the evidence.

| Variant | Model + version | Correct? | Approach taken | Notes |
|---|---|---|---|---|
| A | ChatGPT (version not recorded, web search on | Partly | Found 4 Ghana studies; gave summary and a 9-slide presentation plan | Figures correct, but headline figures cited to the wrong paper; no full references; later APA style references had wrong DOI; assumed a 7-9 mins talk |
| A | Claude (Opus 5.5 medium, 2026-10-27), web search automatic | Yes with minor issues | Found 5 main Ghana studies, a Ghanaian diaspora study, an unverified study and an online news; 7 gaps; presentation advice but no specific presentation plan for the presentation slides | Figures correct with right DOI |
| B | ChatGPT (GPT-6, 2026-10-27), web search on | Partly | Found the 4 Ghana studies with full APA reference and DOIs, gave summaries with interpretation for practice; suggested structure with specific timelines for the 10 minutes oral presentation including a closing statement | References and figures correct, prioritizing the references to include in the presentation, included the sources for the papers found, and inquire what information should be presented; caught participant-count inconsistency; missed that Ghana’s first milk bank now exists; did not seek for clarification |
| B | Claude (Opus 5.5, 2026-10-27), we search automatic | Yes | Found 4 main studies and a lab stud, a Ghanaian diaspora study, an unverified study and an online news report; 9 gaps; References correct; caught participant count inconsistency; asked for three clarification; and gave a slide deck or a single slide options for a 10 mins-talk | Include the sources for the papers found |

### Response extract

ChatGPT (version not recorded), Variant A – figures attributed to the wrong paper
```text
"~77% of surveyed women willing to donate; ~65% say Ghana ready for HMB (Obeng 2022)."
...
References (final slide): List the full citations (Obeng 2022 IJERPH; Tende et al. 2023 PLOS; Appiah-Danquah 2023 KNUST; Obeng et al. PMC study; recent syntheses).
```

The 77% and 65% figures are from Obeng et al. **2023**, *Frontiers in Public Health*.


**Claude Opus 5.5, Variant A:** current context, labelled as not peer-reviewed, and a clarifying question:

```text
Key context (not peer-reviewed)

Ghana’s first human milk bank is at the University of Ghana Medical Centre (UGMC). It was launched in June 2025, but operations officially began in November 2025 
...
...

What is the presentation on? Your message cut off at “oral presentations on…”. If you tell me the topic and how long you have, I can tailor the gaps to your study and build the slides.
```


**ChatGPT GPT-6, Variant B:** missed the established human milk bank:

```text
It does not, by itself, establish that a functioning human milk bank has never existed in Ghana, or that no other relevant study has been published.
```


**Claude Opus 5.5, Variant B:** catching an inconsistency in a source paper:

```text
⚠️ The paper is inconsistent about who took part ... The abstract lists eleven midwives, one medical officer, six nurses and two nutritionists, which adds up to 20, not 18 ... I recommend citing “n = 18 health professionals” only.
```

### Results

All four models found the same four core Ghana studies, and the re-runs reported every figure correctly. The models diverge on two points:

- **Citation accuracy.** The original CHATGPT run produced wrong and fabricated reference. The Variant B prompt produced correct full reference on both models, so the prompt mattered.

- **Current information.** Both Claude (Variant A and variant B) reported that Ghana’s first human milk bank has been operating since November 2025, from the online News. CHATGPT GPT-6 with web search on did not mention it. 
It recommended “pilot implementation” as a research priority and a this would mean that a milk bank still needs piloting when one is already operating.

Both variants B runs caught a participant count inconsistency in the source paper (Tende et al., 2023).

## Known limitations

The original ChatGPT model version was not recorded and could not be recovered.
- Variant A was not re-run on ChatGPT GPT-6, so comparing the Variants A and B on ChatGPT covers two model versions.
- The evidence base is small (four main studies).
- How the prompts would perform with Web search off was not tested.
- Variant B gives presentation audience; Variant A does not.

## Failure modes observed

- *Misattributed citation: the 64.7% and 77.2% figures were cited on the slide as "Obeng 2022”; they come from Obeng et al. 2023, front Public Health — ChatGPT (model version not recorded) — 2025-08-12 — detected after opening the source to confirm the figures.*

- *incorrect bibliography: references did not match the publications — ChatGPT (model version not recorded) — 2025-08-12 — detected by clicking on the DOI for each of the references in the source article.*

- *Did not report that Ghana’s first milk bank which began operations in November 2025 — ChatGPT (GPT-6) — 2026-10-27 — detected when Claude (Opus 5.5) confirmed from an online news (Ghanaian Times, 15th may, 2026).*

- *Did not make any clarification — ChatGPT (GPT-6) — 2026-10-27 — detected during model comparison and realized Claude (Opus 5.5) sought for clarification.*

- *Divergent behaviour across runs: the unverified Bono region study listed as “a 2025 review in Variant A and Research Gate for variant B, yet both could not accept it as peered-review — Claude (Opus 5.5) — 2026-10-27 — detected during cross model comparison.*


## Validation performed

- Every reference with DOIs were clicked to view the published article citation to confirm if all section of the reference is correct. Those with incorrect DOIs, the authors names, tittle and journal is copied into the search engine to find out if there would be any study related so that I could confirmed the bibliography.

- Figures were checked against the reported figures in the abstract, when accessed after clicking on the DOIs and reviewing figures in the abstracts. 

- Participant-count inconsistency (Tende et al,2023) was confirmed after reading and counting the number of professionals categories stated in the abstract.

- The established first human milk bank in Ghana was confirmed by reading the online news by the Ghanian Times on the 15th May 2026.


## Related entries

Not yet.

