# 0003 — Synthesise a set of papers into a comparison table and background section

> ** UNTESTED DRAFT.** This entry has not been run against any model. The prompt text,
> expected outputs, limitations, and failure modes are just proposals.
> Do not cite or rely on it until it has been tested and the placeholders filled.
> ** OWNER: needed.** Reserved for the October working session (Literature & writing).

## Metadata

| Field | Value |
|---|---|
| **ID** | 0003 |
| **Domain** | Literature & writing |
| **Organism or data type** | Human tuberculosis genomics; three published full-text research papers (PDFs) |
| **Author** | Abdulaziz Mohammed, Biomedical Engineering, Minia University, Egypt, 0009-0003-7576-9156 |
| **Date tested** | 2026-10-29 |
| **Model(s) tested** | OpenAI GPT-6 (High thinking); Google Gemini 4 Argon (High thinking) |
| **Licence** | CC BY 4.0 |


### Objective

To evaluate how accurately and reliably different AI models synthesize published tuberculosis genomics research into structured summaries, comparison tables, and a literature review background, while identifying factual errors and unsupported scientific claims.

### Biological and computational context

The task uses three published, full-text PDF research papers on tuberculosis genomics and host genetic susceptibility in African populations:

1. McHenry et al. (2020): Host–pathogen genetic interactions and TB disease severity in Uganda.
2. Schurz et al. (2019): Sex-stratified GWAS of TB susceptibility in South Africa.
3. Müller et al. (2021): Multi-phenotype GWAS of MTBC clades in Ghanaian and South African cohorts.

The studies use different designs and outcomes, including candidate-gene associations, case–control GWAS, and host–pathogen multinomial association analysis. The AI models must distinguish these differences and accurately extract reported datasets, methods, software tools, statistical results, and conclusions.

Only the three published PDFs were supplied as inputs. No raw patient-level data, computational pipeline, reference genome, or additional software installation was required for this literature synthesis task. The same documents and prompt were used with GPT-6 (High) and Gemini 4 Argon (High). All claims must be checked against the original publications.

[01_Muller_2021_Multi_Phenotype_TB_GWAS.pdf](https://github.com/user-attachments/files/34129328/01_Muller_2021_Multi_Phenotype_TB_GWAS.pdf)
[file.pdf](https://github.com/user-attachments/files/34129327/file.pdf)
[fgene-09-00678.pdf](https://github.com/user-attachments/files/34129326/fgene-09-00678.pdf)

### The task

```text
Task: Evaluate the accuracy of AI-assisted literature synthesis using three published papers on tuberculosis genomics in African populations.

Shared input: The same three full-text PDFs were uploaded independently to GPT-6 and Gemini 4 Argon:

1. McHenry et al. (2020). Interaction between host genes and Mycobacterium tuberculosis lineage can affect tuberculosis severity: Evidence for coevolution? PLOS Genetics. DOI: 10.1371/journal.pgen.1008728

2. Schurz et al. (2019). A Sex-Stratified Genome-Wide Association Study of Tuberculosis Using a Multi-Ethnic Genotyping Array. Frontiers in Genetics. DOI: 10.3389/fgene.2018.00678

3. Müller et al. (2021). A multi-phenotype genome-wide association study of clades causing tuberculosis in a Ghanaian- and South African cohort. Genomics. DOI: 10.1016/j.ygeno.2021.04.024

Both models were asked to summarize each paper, extract datasets, methods, tools and findings, produce a structured comparison table, and write a 250-word literature review background. The evaluation focuses on factual accuracy, citation traceability, correct interpretation of statistical significance, and whether findings from different studies are confused.
```

### Prompt variants

```text
Variant A — Source-restricted scientific literature synthesis (tested on both models)

I am a biomedical engineering graduate studying tuberculosis genomics and host genetic susceptibility in African populations.

Using the three attached research papers only — do not use knowledge from outside them:

1. Summarize each paper in 5–7 bullet points.
2. Extract the datasets, methods, software tools, and key findings.
3. Create a comparison table showing objectives, datasets, methods, performance metrics, and conclusions.
4. Draft a 250-word background section suitable for the introduction of a literature review.
5. Cite all information using the original paper references.
6. Output the results in clear academic language suitable for graduate students.

If a paper does not report one of the requested items, write "not reported" rather than inferring it.
```

### Cross-model comparison

```text
The same prompt and three published TB genomics PDFs were tested on GPT-6 (High thinking) and Gemini 4 Argon (High thinking) on 2026-10-29.

Both models produced individual paper summaries, methodological extraction tables, cross-study comparisons, and background sections. Both distinguished TB susceptibility, TB severity, and pathogen-clade association as different research outcomes. Both also identified the reported sample-size discrepancy in Schurz et al. (2019): 810 in the abstract versus 410 cases plus 405 controls (815).

GPT-6 gave a more concise synthesis and explicitly distinguished the conventional genome-wide significance threshold (p < 5 × 10^-8) from the broader variant-prioritization threshold (p < 1 × 10^-6) in Müller et al. (2021).

Gemini provided more extensive methodological details but described all 32 Ghanaian variants as passing the GWAS significance cut-off. The original paper's Table 5 contains four variants with p-values above its stated genome-wide threshold. This discrepancy matters because suggestive associations could be presented as genome-wide significant findings.

GPT-6 generated a 250-word background section; Gemini generated approximately 254 whitespace-separated words. The main scientific difference was the handling of statistical significance, rather than the overall study summaries.
```

### Expected output format

1. A separate 5–7 bullet-point summary for each of the three papers.
2. Accurate extraction of study populations, datasets, experimental designs, computational methods, software tools, and key findings.
3. A structured comparison table covering objectives, datasets, methods, reported performance/statistical metrics, and conclusions.
4. A 250-word academic background section with citations to the original papers.
5. Clear distinctions between association statistics and predictive performance metrics.
6. Explicit use of "not reported" for unavailable information.
7. No fabricated citations, unsupported claims, or confusion of findings across studies.

### Worked example

GPT-6 (High), Variant A:
"Müller et al. (2021): The authors specified a conventional genome-wide significance threshold of 5 × 10⁻⁸ but also selected 32 Ghanaian SNPs with LRT p-values below 1 × 10⁻⁶ for further investigation. These thresholds are not interchangeable."

Gemini 4 Argon (High), Variant A:
"MLR on 1,272 superclade-matched Ghanaian TB cases ... identified 32 SNPs significantly associated with MTBC superclades (p < 1 × 10⁻⁶, passing the GWAS cut-off)"

Independent verification: Müller et al. (2021), Methods section 4.8, states a genome-wide cut-off of 5 × 10⁻⁸. Table 5 includes rs529920 (p = 1.86 × 10⁻⁷), rs7299395 (2.50 × 10⁻⁷), rs144335343 (9.15 × 10⁻⁸), and rs6582329 (6.00 × 10⁻⁸), all above that cut-off.

Interpretation: GPT-6 explicitly flagged the discrepancy. Gemini repeated the paper’s inconsistent significance wording without qualifying it.

### Known limitations

1. Only three published TB genomics papers and two AI models were evaluated.
2. A single prompt variant was tested; the effect of alternative prompting strategies was not assessed.
3. No repeated runs were performed to measure output variability.
4. The papers use different study designs and outcomes, limiting direct comparison of numerical results.
5. Some source papers contain internal reporting inconsistencies, which complicate evaluation of AI-generated summaries.
6. Validation focused on selected high-impact statements, statistical thresholds, sample sizes, and main conclusions. A comprehensive cell-by-cell audit remains incomplete.
7. Web-search settings were not independently documented; the prompt explicitly instructed both models to rely only on the attached PDFs.
8. Results may differ with other models, versions, documents, or input lengths.

### Failure modes observed

Failure mode 1 — Uncritical repetition of inconsistent statistical significance terminology — Gemini 4 Argon (High) — 2026-10-29 — Gemini described all 32 Ghanaian SNPs reported by Müller et al. (2021) as passing the GWAS significance cut-off. The paper itself contains inconsistent wording, but Methods section 4.8 defines genome-wide significance at p < 5 × 10^-8. Four of the 32 SNPs in Table 5 exceed this threshold: rs529920, rs7299395, rs144335343, and rs6582329. Detected by comparing the generated claim against the original Methods and Table 5. This creates a risk of overstating statistical evidence.

Failure mode 2 — Failure to comply exactly with output-length instructions — Gemini 4 Argon (High) — 2026-10-29 — The requested 250-word background section contained approximately 254 whitespace-separated words, while GPT-6 produced 250. Detected by independently counting words in the generated background sections. This is a minor formatting failure, not a biological error.

### Validation performed

Both AI outputs were compared with the three original published papers, focusing on selected study characteristics and high-impact scientific claims.

For Müller et al. (2021), the conventional genome-wide significance threshold (5 × 10^-8) was checked against Methods section 4.8, and all 32 reported Ghanaian SNP p-values in Table 5 were inspected to identify variants exceeding that threshold.

The distinction among TB susceptibility, TB severity, and infecting MTBC clade was checked to avoid combining different outcomes. Reported discrepancies in Schurz et al. (2019) were identified for further source-level verification. The original McHenry et al. (2020) host–pathogen interaction findings were compared across model responses.

The number of words in both background sections was counted: GPT-6 produced 250 and Gemini produced approximately 254 whitespace-separated words.

No raw patient data were uploaded. A complete cell-by-cell audit of the detailed extraction tables and all minor numerical claims remains pending. These findings therefore represent targeted validation rather than exhaustive verification.

### Confirmations

- [x] I have actually run this prompt and can describe its output.
- [x] This submission contains no patient-identifiable data, restricted data, or credentials.
- [x] I agree to release this contribution under CC BY 4.0.
